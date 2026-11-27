# 上游来源与本地改动

本仓库是 Lunar-Grotto-Walker 项目的 **Point-LIO 前端**，由上游 ROS2 移植版加上
我们在 Go2 + Livox Mid360S 上的适配构成。

单独成仓库的原因是**许可证隔离**：本包是 **GPL-2.0**，而主仓库的其余代码是
BSD-3-Clause（`simple_loop_closure_ros2`）与团队自写代码。两者不能放进同一个
仓库分发。主仓库通过 `deps.repos` 引用本仓库的固定 commit，不复制代码。

## 上游

| 项 | 值 |
|---|---|
| 直接上游 | https://github.com/dfloreaa/point_lio_ros2 — 原作者 Daniel Florea 的 ROS2 移植，含 Unitree Unilidar L1/L2 支持 |
| 更上游 | https://github.com/hku-mars/Point-LIO — 原始 Point-LIO 算法（HKU MaRS Lab） |
| 基线 commit | `a8e2d0d`（2025-08-14，`main` 分支 tip） |
| 本仓库对应提交 | `ee405a7`（基线树去掉 `image/` 后的重写版本，见下） |
| 同步方式 | `git fetch upstream` + 手工对比（见文末） |
| License | GNU GPL v2（`LICENSE` 全文） |

> 上游 `package.xml` 里写的是 `<license>BSD</license>`，与 `LICENSE` 不一致，
> 是 ROS2 移植时带进来的。以 `LICENSE` 文件（GPL-2.0）为准，本仓库不改它，
> 以免掩盖上游元数据问题。

### 关于仓库体积：历史里的 250 MB 示例图片

上游在 `image/` 下提交了 4 个 gif + 2 个 png，合计约 250 MB（`example3.gif`
一个就 94 MB）。README 里引用的是 `hku-mars/Point-LIO` 的 raw 链接，本地副本
无人使用。

本仓库导入时用 `git filter-branch --index-filter 'git rm -r --cached image'`
把这 6 个文件从**全部历史**中剔除，仓库因此只有 284 KB。代价是上游 12 个提交的
SHA 全部变了，对应关系只保留在本表：**上游 `a8e2d0d` == 本仓库 `ee405a7`**。

## 本地改动

按功能分组，对应提交：

| # | 主题 | 提交 | 文件 |
|---|---|---|---|
| 1 | 解禁 Livox Mid360S 的 CustomMsg 通路 | `ee5b715` | `CMakeLists.txt`、`package.xml`、`src/preprocess.{h,cpp}`、`src/laserMapping.cpp` |
| 2 | `avia_handler` 近距过滤（blind）优先级修复 | `ee5b715` | `src/preprocess.cpp` |
| 3 | 高度截断 `z_max` | `ee5b715` | `src/preprocess.cpp`、`config/mid360.yaml` |
| 4 | 自身点过滤（self filter）与机械臂遮挡盒（manip box） | `ee5b715` | `src/preprocess.{h,cpp}`、`src/parameters.h`、`config/mid360.yaml` |
| 5 | 建图起始门控 `/start_mapping` | `ee5b715` | `src/laserMapping.cpp` |
| 6 | Mid360S 适配参数 | `bd806a8` | `config/mid360.yaml` |
| 7 | launch 增加 `rviz` / `wait_for_start` | `bd806a8` | `launch/mapping_mid360.launch.py` |

1–5 合成一个提交（`ee5b715`），因为它们改的是同一批文件、共享同一组函数
（`preprocess.cpp` 里 Livox 解禁与自过滤在同一个 handler 里），按 hunk 拆开
既无法独立回退也读不出意义。6–7 是配置层，独立成提交。

### 1. 解禁 Livox CustomMsg 通路

上游默认把整条 Livox 路径注释掉，只支持通用 `sensor_msgs/PointCloud2`。

| 文件 | 改动 |
|---|---|
| `CMakeLists.txt` | 解禁 `find_package(livox_ros_driver2)` + `Boost::date_time`（Livox 驱动透传时间戳，缺它链接失败） |
| `package.xml` | 解禁 `<depend>livox_ros_driver2</depend>`，新增 `std_msgs` / `std_srvs` |
| `src/preprocess.h/.cpp` | 解禁 `process(CustomMsg)` 与 `avia_handler` 实现 |
| `src/laserMapping.cpp` | 解禁 `livox_pcl_cbk`，按 `lidar_type == AVIA` 分支订阅 |

`avia_handler` 把每点 `offset_time`（μs）写进 `curvature` 字段供后续去畸变使用。

### 2. `avia_handler` 近距过滤优先级修复

上游把 FAST-LIO2 的两个嵌套 `if` 合并成单表达式，`&&` 优先级高于 `||`，
导致 blind 近距过滤只在 z 变化且 x/y 完全不变时才生效。实测 0.5 m 内有
17% 的点漏进 `pl_surf`。已补括号。

### 3. 高度截断 `z_max`

`avia_handler` 中按雷达系 z 丢点（`preprocess.z_max`，默认 2.0 m），丢掉天花板
等无用点。**这是观感取舍**：离线测得会丢掉约 31% 的原始点。

### 4. 自身点过滤与机械臂遮挡盒

| 文件 | 改动 |
|---|---|
| `src/preprocess.h/.cpp` | `set_self_filter()` / `set_manip_box()` / `set_manip_active()`；两个轴对齐盒子 + `r_max` 快速剔除 |
| `src/parameters.h` | `extern std::string manipulation_topic;` |
| `config/mid360.yaml` | `self_filter_en`、盒子尺寸、雷达安装位姿、`manip_timeout_s` |

- **self filter**：剔除机身/雷达自身返回点，盒子定义在 `base_link` 系。
- **manip box**：更大的盒子，只在机械臂动作时生效，由 `/manipulation_mode`
  （`std_msgs/Bool`）动态开关，超时自动关闭。

### 5. 建图起始门控

`src/laserMapping.cpp` 新增 `wait_for_start` 与 `/start_mapping`（`std_srvs/Empty`）：

- `wait_for_start=false`（默认）：行为与上游一致。
- `wait_for_start=true`：节点照常初始化（地图、TF、参数就绪），但在收到
  `/start_mapping` 之前，`imu_cbk` / `standard_pcb_cbk` / `livox_pcl_cbk`
  丢弃全部输入。服务幂等，重复调用无害。

用途：真机上先暖机（A/B/C 全栈起来），等机器人摆到期望原点再触发建图。
验证协议与实测结果见主仓库 `docs/slam/warmup-start-verification.md`。

### 6–7. Mid360S 参数与 launch

`lidar_type: 1`（AVIA）、`scan_line: 4`、`blind: 0.35`、`point_filter_num: 1`、
`filter_size_surf: 0.15`、`filter_size_map: 0.2`、`gravity_align: true`、
`extrinsic_est_en: false`。密度链的取值理由见主仓库
`docs/slam/pointlio-user-log.md`（两级体素网格必须同步）。

## GPL-2.0 §2(a) 的改动声明

GPL-2.0 要求在修改过的文件里「带有说明你改动了哪些文件及改动日期的显著通知」。
本仓库在所有被改动的源文件头部加了一行：

```
[Lunar-Grotto-Walker] Modified Nov 2026 - see UPSTREAM.md (GPL-2.0 2(a) change notice).
```

纯注释，不影响构建。

## 构建

```bash
# 依赖：livox_ros_driver2（见 Lunar-Grotto-Walker-Vendor）
colcon build --packages-select point_lio
source install/setup.bash
ros2 launch point_lio mapping_mid360.launch.py wait_for_start:=true
```

## 跟上游更新

```bash
git fetch upstream
git log --oneline HEAD..upstream/main      # 上游新增了什么
git diff ee405a7 upstream/main --stat      # 与我们的合并基线对比
```

注意两点：

1. 上游 `image/` 会再次出现在 diff 里（我们剔除了它们），忽略即可；
2. 我们的改动集中在 `preprocess.*` / `laserMapping.cpp` / `parameters.*` /
   `config/mid360.yaml` / `launch/mapping_mid360.launch.py`，上游若动了这些文件
   需要手工合并——尤其 `avia_handler`，它同时承载 Livox 解禁、blind 修复、
   z_max 和两个盒子。
