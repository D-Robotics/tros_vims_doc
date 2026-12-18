---
title: SLAM 模式与子图管理深度指南
layout: default
---

# SLAM 模式与子图管理深度指南

> 本页原为 [FAQ 第 9 章](../faq.html#9-slam-模式与子图管理说明)，是探索节点内置 SLAM 自维护机制（模式自动切换 + 子图自动管理）的完整说明与调参参考。快速了解见主手册 [1.6 自主探索](../index.html#16-自主探索)。


**SLAM 模式与子图管理**是探索节点内置的长时 SLAM 自维护机制，属于**默认关闭、按需开启**的可选能力：开启后可在无人干预下自动在"建图/定位"两种模式间切换、自动新建与删除子图，控制长期运行中的关键帧冗余与子图膨胀。它针对的是机器人长期使用后地图越用越歪、定位越来越漂、冗余子图越积越多导致导航跑偏的问题；通过"熟悉区域转定位避免关键帧冗余、陌生区域转建图补覆盖、低价值子图自动清理"的自动调度，让机器人用得越久越熟悉环境，保持稳定可靠的陪伴导航体验。

产品默认采用**先建图再定位**的使用方式：SLAM 模式由启动参数 `localization` 决定并全程保持，移动过程中不自动切换模式、不自动新建/删除子图（建图与定位的启动命令见主手册 [7.3 VSLAM建图](../index.html#73-vslam建图) 与 [7.4 导航和避障](../index.html#74-导航和避障)）。

> **默认配置与门控边界**
> - 四个模式管理参数在 `params.yaml` 中集中放置（SLAM Mode Management 段），默认值为：总开关 `explore_en_longterm_update_map: False`、未闭环轨迹新建子图开关 `en_unlc_trigger_new_map: False`、定位→建图切换上限 `slam_loc_to_map_switch_limit: 0`、建图→定位切换上限 `slam_map_to_loc_switch_limit: 0`。
> - 默认关闭时，以下自动行为**均不生效**：全部 SLAM 模式自动切换（含定位模式下重定位失败后切回建图）、主动新建子图、子图自动删除。
> - 默认配置下**保留**的行为：① 定位模式下未闭环轨迹超过阈值时，临时调密关键帧间隔以辅助被动回环（不切模式、不新建子图，回环后自动恢复原参数）；② 建图模式下发生劫持（kidnap）/VIO 恢复或里程计归零时，仍由 `slam_relocalization_helper` / `rtabmap` 新建子图，防止里程计归零撕裂地图（定位模式下同样情形走重定位，不新建子图）。
> - 切回自动模式管理：将上述四个参数一并改为 `True / True / -1 / -1`（启动命令见 5.1「启动」，调参见 6「调参建议」）。

## 1. 这些功能解决什么问题

长期探索过程中，视觉 SLAM 会面临两类不可避免的退化：

- **累积漂移**：随着探索范围扩大、轨迹长时间不闭合，位姿误差持续累积，地图逐渐"扭曲"。
- **子图膨胀 / 冗余**：SLAM 会不断切分新的子图（submap），其中部分子图可能规模过小、与主图断连，或因优化异常而质量下降，拖累整体定位与地图质量。

探索节点内置的 **SLAM 模式自动切换** 与 **子图自动管理** 即用于在无人干预的情况下抑制这两类退化，保持长时探索的地图与定位稳定性。两项能力均**默认关闭**，需按本页 5.1「启动」显式开启。

> 以上两类自动行为都受同一总开关 `explore_en_longterm_update_map`（默认 `False`）控制；关闭后下述所有自动行为均不生效，默认即先建图再定位的使用模式。

## 2. SLAM 模式自动切换

SLAM 有两种工作模式：

| 模式 | 作用 |
|------|------|
| **建图（MAPPING）** | 持续向地图中新增观测，扩展覆盖范围 |
| **定位（LOCALIZATION）** | 在已有地图上仅做定位，不再新增关键帧、不再扩展地图，避免关键帧冗余、降低内存占用 |

**开启自动模式管理后**，探索期间模式切换自动进行，用户无需手动干预，核心规则如下（默认配置下不发生任何自动切换，模式全程保持启动时设定的模式）：

### 2.1 定位 → 建图

触发条件有以下几类（共 6 个触发点），任一满足即切回建图：

| # | 触发场景 | 涉及参数（默认值） | 说明 |
|---|----------|-------------------|------|
| 1 | 关键帧过稀 | `explore_check_kf_radius`（**0.75 m**）内关键帧数 < `explore_kf_check_num_thr`（**4**），连续 `explore_check_kf_count_thr`（**2**）次确认；每次检查需移动 ≥ `explore_kf_check_activating_move_dist_thr`（**1.0 m**），命中后减半（1.0→0.5→0.25…，查得"足够"即恢复） | 机器人当前位置关键帧密度过稀时，切回建图补齐观测；子图未连通（`cached_all_maps_connected_ == false`）**仅上报不切换**（状态发布 `maps not fully connected, staying in localization (report only)`） |
| 2 | 工作内存关键帧过少 | `wm_state` 关键帧数 < `relocating_min_keyframes_thr`（**10**） | SLAM 工作内存层面的关键帧不足（与 #1 的"位置附近关键帧密度"是不同维度） |
| 3 | 无地图 / 子图丢失 | `current_map_id < 0` 且 `connected_map_component_values` 为空 | 当前没有可用地图，切回建图并原地旋转补图 |
| 4 | 未闭环轨迹过长 / 累积误差 | 未闭环轨迹长度 ≥ `search_loop_closure_thr`（**5.0**）× `unlc_traj_high_scale`（**4.0**）= 20 | 累积误差有放大风险，切回建图重置误差起点 |
| 5 | 重定位失败或超时 | 重定位失败，或耗时超过 `relocating_timeout`（**60.0 s**） | 定位模式下重定位失败意味着现有地图无法匹配当前观测，切回建图重建；需在超时窗口内 0 次 accepted 回环才切。受总开关与 `slam_loc_to_map_switch_limit` 门控，默认关闭时不切、停在重定位失败态 |
| 6 | 当前子图优化误差过大 | 优化误差比 > `slam_opt_error_thr`（**20.0**）立即删，或在 warn band（> `slam_opt_warn_thr`，默认 **0.0 即禁用**）连续累计 ≥ `delete_cur_map_opt_warn_count_thr`（**5**）次删 | 删除当前子图前会先切回建图重建该区域（详见 4.2「删除子图」） |

> **与"建图→定位"的区别**：这 6 个触发点是**任一满足即切换**（OR 关系），而"建图→定位"的 11 个条件需**全部满足**（AND 关系）。因此"定位→建图"更容易触发——只要任一异常出现就切回建图补齐，这是保守策略（宁可多建图也不要漂移）。
>
> **触发后的共同行为**：切回建图后会刷新 `mapping_start_time_`（重置"建图→定位"的计时器），即每次切回建图后要重新累计 `auto_localize_mapping_duration_thr`（180s）才可能再切定位。

### 2.2 建图 → 定位

当满足"已建图足够久、地图面积足够大、当前位置与目标点附近关键帧密度达标、子图已连通"等条件时，自动切回定位模式以避免在已熟悉区域继续新增关键帧造成冗余、降低内存占用。具体需**同时满足以下 11 个条件**（缺一不可，任一不满足则**不切换**，部分条件不满足还会**重置建图计时器**导致"一直切不回定位"）：

| # | 条件 | 涉及参数（默认值） | 不满足时的处理 |
|---|------|-------------------|----------------|
| 1 | 当前处于建图模式 | `current_slam_mode_ == MAPPING` | 非 MAPPING 不触发 |
| 2 | 进入建图已持续超过时长阈值 | `auto_localize_mapping_duration_thr`（**180.0 s**） | 未超时则不切换 |
| 3 | 代价地图物理面积 ≥ 阈值 | `auto_localize_map_area_thr`（**50.0 m²**，面积 = `getSizeInMetersX() × getSizeInMetersY()`） | 面积不够则不切换 |
| 4 | 当前子图 id 有效 | `cached_current_map_id_ >= 0` | 无有效子图则不切换 |
| 5 | 所有子图已全连通 | `cached_all_maps_connected_ == true` | 有子图断连则不切换（子图未连通在"定位→建图"侧仅上报不切换，见 2.1 #1） |
| 6 | 当前位置半径内关键帧数达标 | `explore_check_kf_radius`（**0.75 m**）内关键帧数 ≥ `explore_kf_check_num_thr + 2`（**4+2=6**） | **不满足会重置 `mapping_start_time_ = now()`**，计时器归零，永远切不了 |
| 7 | 导航 goal 附近关键帧数达标 | goal 位置 `explore_check_kf_radius`（**0.75 m**）内关键帧数 ≥ `explore_kf_check_num_thr + 1`（**4+1=5**） | **同样重置 `mapping_start_time_`** |
| 8 | 不在重定位中 | `state_ != RELOCATING` | 重定位期间不切换 |
| 9 | 不在回环检测中 | `state_ != LOOPCLOSING` | 回环期间不切换 |
| 10 | 无进行中的模式切换请求 | `pending_slam_mode_ == UNKNOWN` | 有 pending 请求则不切换 |
| 11 | 长期地图管理总开关开启且未触达切换上限 | `explore_en_longterm_update_map`（**False**）且 `slam_map_to_loc_switch_limit`（**0**；0 = 禁止建图→定位切换，-1 = 不限次，>0 = 最多 N 次）未触达 | 总开关关闭或切换上限为 0 则全部自动切换不生效（默认配置即如此） |

> **最容易卡住的点**：条件 6/7（关键帧密度）。若机器人长期停留在关键帧稀疏区域，这两条会反复**重置 `mapping_start_time_`**，使条件 2 的"建图已持续 180s"永远从头算起，导致一直停在 MAPPING 切不回定位。排查见 5.3「什么时候该留心」。
>
> **`mapping_start_time_` 的额外重置点**：从回环/重定位退出进入其它状态时，若当前在建图，也会重置 `mapping_start_time_`——即"建图→定位"的计时从上一次回环/重定位结束时刻起算。
>
> **WM 迟滞门**：除上述 11 个条件外，还要求工作内存关键帧数 ≥ `relocating_min_keyframes_thr + auto_localize_wm_hysteresis_margin`（**10+5=15**）才切定位——切定位会冲刷工作内存，若不预留余量会在切换后立刻因"工作内存关键帧过少"被拉回建图，形成固定周期的 map→loc→map 振荡。该门不满足时**不重置**建图计时器，关键帧数回升后下一次评估即可切换。

相关可调参数：

| 参数 | 默认 | 调参作用 |
|------|------|----------|
| `explore_en_longterm_update_map` | False | 总开关。**默认关闭**：不进行任何自动模式切换与子图新建/删除（先建图再定位）。开启自动模式管理时置 `True`（需与下方三个参数一并设置） |
| `en_unlc_trigger_new_map` | False | 建图模式下未闭环轨迹超过高档阈值时，是否主动新建子图（独立于总开关的档开关，两者同时为 `True` 才生效）。开启自动模式管理时置 `True` |
| `slam_loc_to_map_switch_limit` | 0 | 每次运行"定位→建图"自动切换次数上限：`0` = 禁止一切定位→建图切换（默认），`-1` = 不限次，`>0` = 最多 N 次。开启自动模式管理时置 `-1` |
| `slam_map_to_loc_switch_limit` | 0 | 每次运行"建图→定位"自动切换次数上限：`0` = 禁止一切建图→定位切换（默认），`-1` = 不限次，`>0` = 最多 N 次。开启自动模式管理时置 `-1` |
| `auto_localize_mapping_duration_thr` | 180.0 | 建图多久后**允许**自动切定位（秒）。增大→更长时间停留在建图、地图更完整但关键帧更冗余；减小→更早切定位、关键帧不冗余但地图扩展更慢 |
| `auto_localize_map_area_thr` | 50.0 | 地图面积下限（m²），低于此值不切定位。场地较小可下调，避免一直达不到阈值而无法切定位 |
| `auto_localize_wm_hysteresis_margin` | 5 | 建图→定位的工作内存迟滞余量（帧）：需 `relocating_min_keyframes_thr + 该值`（10+5=15）才切定位，防止切换冲刷工作内存后被立刻拉回建图形成振荡 |
| `explore_check_kf_radius` | 0.75 | 关键帧密度检测半径（m），定位→建图与建图→定位双向共用 |
| `explore_kf_check_activating_move_dist_thr` | 1.0 | 定位→建图密度检查的移动距离门（m）：距上次检查点移动超过此值才做一次检查；每次查得"过稀"后有效距离减半（越稀疏查得越频），查得"足够"即恢复原值 |
| `explore_kf_check_num_thr` | 4 | 半径内关键帧数低于此值判定为"过稀"，触发切回建图 |
| `explore_check_kf_count_thr` | 2 | 连续多少次判定过稀才真正触发切回建图，避免偶发稀疏误触发 |
| `relocating_timeout` | 60.0 | 重定位总超时（秒）。超时且窗口内 0 次 accepted 回环判定为重定位失败；仅在自动模式管理开启时触发"定位→建图"切回建图重建，默认关闭时停在重定位失败态（可调 `/slam_helper/start_relocating` 重试） |
| `relocating_min_keyframes_thr` | 10 | 工作内存关键帧数下限，低于此值触发"定位→建图"；重定位过程中低于此值会中止重定位 |
| `search_loop_closure_thr` | 5.0 | 未闭环轨迹长度基础阈值。定位模式下轨迹超过 `阈值 × unlc_traj_high_scale` 触发"定位→建图"重置误差 |
| `unlc_traj_high_scale` | 4.0 | 未闭环轨迹长度的高档倍数。轨迹达 `search_loop_closure_thr × 该倍数` 时切回建图 |

## 3. 模式稳定条件与稳态

**默认配置下不进行任何自动切换**：四个模式管理参数保持默认（`explore_en_longterm_update_map=False`、`en_unlc_trigger_new_map=False`、`slam_loc_to_map_switch_limit=0`、`slam_map_to_loc_switch_limit=0`）时，SLAM 模式完全由启动参数 `localization` 决定并全程保持——以 `localization=False` 启动则始终为建图模式（移动中不主动新建子图），以 `localization=True` 启动则始终为定位模式（重定位失败也不切回建图，停留在重定位失败态，可将机器人移到视觉特征明显的区域后调用 `/slam_helper/start_relocating` 重试或重启）。

**开启自动模式管理后**（四参数置 `True / True / -1 / -1`），SLAM 模式是否"稳定"（长时间停留在某一模式而不频繁切换）才取决于环境熟悉度与所处阶段，稳态如下表所示：

| 阶段 / 环境状态 | 模式表现 | 稳定状态 |
|------|------|------|
| 环境已充分探索、机器人活动在已建图区域 | "地图足够大、子图已连通、当前位置与目标点附近关键帧密度充足、建图已持续足够久"等条件持续满足，自动切到定位并长期停留 | **稳定在定位（LOCALIZATION）** |
| 正在探索新区域 / 关键帧密度时稀时密 | 关键帧过稀时切回建图，补齐后再尝试切定位，来回切换（子图未连通仅上报，不触发切换） | 不稳定，在建图与定位间往返 |
| 地图面积或建图时长始终达不到阈值，或关键帧长期过稀 | 无法满足切定位条件，持续建图 | **稳定在建图（MAPPING）**（持续建图、尚未收敛到定位稳态） |

**通常的稳态是定位模式**：当家庭环境已被充分探索后，机器人大部分时间稳定在定位模式——地图不再显著增长，定位精度稳定，仅偶尔进入陌生或关键帧稀疏区域时短暂切回建图补齐观测，随后自动恢复定位。这是长时运行期望达到的状态。

**探索期不稳定是正常的**：首次建图与探索新区域阶段，模式会在建图与定位间往返，这是覆盖新区域、又在已覆盖区域避免关键帧冗余的正常过程，无需干预；随着探索完成会自然收敛到定位稳态。

**无法切到定位的情况**：若场地很小、地图面积始终达不到 `auto_localize_map_area_thr`，或机器人长期停留在关键帧稀疏区域，SLAM 会持续停留在建图模式而无法切换到定位——这属于场地/参数不匹配，可参照本节 5「使用」与 6「调参建议」下调面积阈值或调整关键帧密度参数。

## 4. 子图自动管理

子图管理包含两类自动行为，均仅在**建图模式**下生效（优化误差删除除外），且**需开启自动模式管理**（总开关 `explore_en_longterm_update_map` 默认 `False`）才会发生：

### 4.1 新建子图（解决累积误差）

当某段轨迹长时间未能闭环、累积误差有增大风险时，自动新建一个子图，相当于"在此处重置累积误差的起点"，防止误差继续放大（仅在开启自动模式管理后生效）。触发条件如下：

| # | 触发场景 | 涉及参数（默认值） | 说明 |
|---|----------|-------------------|------|
| 1 | 未闭环轨迹长度超高档阈值 | 未闭环轨迹长度 ≥ `search_loop_closure_thr`（**5.0**）× `unlc_traj_high_scale`（**4.0**）= 20 | 累积误差有放大风险，新建子图重置误差起点 |
| 2 | 冷却期门控 | 距上次新建子图 ≥ `trigger_new_map_cooldown`（**30.0 s**） | 冷却期内不重复触发，避免频繁切子图 |
| 3 | 建图模式门控 | `current_slam_mode_ == MAPPING` 且 `explore_en_longterm_update_map_`（默认 **False**）且 `en_unlc_trigger_new_map_`（默认 **False**） | 仅建图模式 + 总开关开启 + 未闭环新建子图开关开启时生效；默认配置下两个开关均为 False，不触发 |

> **与"定位→建图 #4（未闭环轨迹过长）"的关系**：两者用同样的阈值（`search_loop_closure_thr × unlc_traj_high_scale`），但作用不同——"定位→建图"是**切模式**（LOCALIZATION→MAPPING）来重新建图；"新建子图"是在**已是 MAPPING 时**新建一个子图重置误差起点。常配合发生：轨迹过长先切回建图，随后新建子图。
>
> **冷却机制**：`trigger_new_map_cooldown` 防止短时间内反复新建子图（每次新建后 30s 内不再触发），避免子图碎片化。

### 4.2 删除子图（清理冗余 / 异常子图）

自动删除两类"低价值"子图，触发条件如下：

| # | 删除对象 | 触发场景 | 涉及参数（默认值） | 说明 |
|---|----------|----------|-------------------|------|
| 1 | 当前子图（优化误差过大） | 优化误差比超 error 阈值立即删；或在 warn band 连续累计达标删 | 优化误差比 > `slam_opt_error_thr`（**20.0**）立即删；或 > `slam_opt_warn_thr`（**0.0，即默认禁用 warn band 路径**）且连续 ≥ `delete_cur_map_opt_warn_count_thr`（**5**）次删 | 删除前若 `!is_mapping` 会先切回建图重建该区域。**不受启动宽限期约束** |
| 2 | 非当前子图（规模过小） | 已连通子图关键帧数或面积低于阈值 | `kf < delete_submap_kf_thr`（**5**）或 `area < delete_submap_area_thr`（**5.0 m²**） | 清理规模过小的冗余子图 |
| 3 | 非当前子图（断连超时） | 与主图断连超过一定时长，且规模不够大 | 断连时长 ≥ `submap_disconnect_delete_timeout`（**300.0 s**）且 `kf > 0` 且 `area/kf > 2.0` | 强制删除断连子图，无视 kf/area 阈值；`submap_disconnect_delete_timeout ≤ 0` 禁用强制删 |
| 4 | 门控条件 | 建图模式 + 总开关 + 启动宽限期 | `is_mapping == true` 且 `explore_en_longterm_update_map_`（**False**，默认关闭）且超过 `submap_delete_delay`（**10.0 s**，运行时固定）宽限期 | 仅 #1（当前子图优化误差）不受宽限期约束；总开关默认关闭时全部删除均不生效 |

> **并发保护**：同一时刻只允许一个删除请求在飞（`delete_submap_inflight_ids_` 互斥），删除期间拒绝切到定位模式（避免竞争）。删除失败会 `break` 本轮，等下一帧 slamInfo 重试。
>
> **调参方向**：子图频繁被删 → 增大 `delete_cur_map_opt_warn_count_thr`/减小 `delete_submap_kf_thr`/`delete_submap_area_thr` 让删除更难；断连子图残留 → 调小 `submap_disconnect_delete_timeout`（或置 0 关闭强制删，让断连子图靠规模判定保留）。详见 6「调参建议」。

## 5. 使用 SLAM 模式与子图管理功能

SLAM 模式切换和子图管理默认关闭，需按 5.1「启动」显式开启自动模式管理；开启后两者都由探索节点自动完成，用户只需启动运行，然后用下面这些手段去"看"它在做什么。**以下为开启自动模式管理后的观察方法。**

### 5.1 启动

打开RDK X5终端，运行如下命令，包含环境感知，VSLAM，导航，自主探索建图，rviz可视化，并通过四个环境变量开启自动模式管理（`True / True / -1 / -1`，默认为 `False / False / 0 / 0`）：

```bash
source /opt/tros/humble/local_setup.bash
source /userdata/vims/install/local_setup.bash
mkdir -p /userdata/rtabmap/ 
# 删除旧地图文件（重建地图时执行；明确列出三个文件，避免 office.db* 连带删除备份）
rm -f /userdata/rtabmap/office.db /userdata/rtabmap/office.db-shm /userdata/rtabmap/office.db-wal
YAML_CONFIG_FILE=`ros2 pkg prefix tros_vision_nav --share`/params/params.yaml \
explore_en_longterm_update_map=True en_unlc_trigger_new_map=True \
slam_loc_to_map_switch_limit=-1 slam_map_to_loc_switch_limit=-1 \
run_rviz=True run_foxglove=False \
bash `ros2 pkg prefix tros_vision_nav --share`/launch/run_launch.sh
```

通过键盘或者导航控制机器人开始在场地里移动。**从这一刻起，模式切换和子图管理就在后台自动进行，用户无需任何手动操作。**

> 启动时使用`en_search_loop_closure=False`参数启动，可关闭探索时自动回环功能，通过自主探索进行测试。

### 5.2 看 SLAM 当前在哪个模式 + 子图在怎么变化

SLAM 模式、子图连通、地图面积等信息发布在 `/tros_diagnostics` 上。订阅它就能一眼看全：

```bash
ros2 topic echo /tros_diagnostics
```

输出里关注 key 为 `stat_traj` 的那条 value，它长这样：

```
unlc traj: 0.00, slam: LOCALIZATION | 9 connected 6/6 | wm: 621, map known area: 159.86 ㎡, free 138.89 ㎡ | cpu 509.1 | mem 25.3 % | bpu 49 % |
```

逐段解读（与 SLAM 模式 / 子图管理直接相关的加粗）：

| 片段 | 含义 |
|------|------|
| `unlc traj: 0.00` | 未闭环轨迹长度，是累积误差的指标；数值持续增长到阈值会触发新建子图或切回建图（详见 4.1「新建子图」） |
| `unlc all traj max: 0.00m` | 本次运行（节点启动以来）**跨子图**无回环距离的历史峰值，只增不减：回环、子图切换都不清零，节点重启归零。**从首个回环/近邻检测之后才开始统计**：定位模式启动先重定位（map 帧在首个回环被接受时才跳到真实变换），之前的量未锚定、不计入；建图模式空库起步时，首个回环前那段真实行驶同样不计入 |
| **`slam: LOCALIZATION`** | **SLAM 当前模式**，`MAPPING`=建图（地图还在长、还在新增关键帧），`LOCALIZATION`=定位（已熟悉区域不再新增关键帧，降低内存占用） |
| **`9 connected 6/6`** | **当前子图 id=9**，已全连通；`6/6` = 连通子图数 / 子图组件总数。若显示 `not connected` 说明子图尚未全部连通：此时仅上报（不触发切回建图），但会阻止"建图→定位"自动切换（条件 5） |
| `wm: 621` | 工作内存关键帧数，反映当前子图观测密度 |
| `map known area: 159.86 ㎡, free 138.89 ㎡` | 已知总面积 / 可通行面积；面积达到 `auto_localize_map_area_thr` 是自动切定位的条件之一 |
| `cpu/mem/bpu` | 板端系统资源占用，与 SLAM 本身无关，用于判断是否资源吃紧 |

**模式会来回切换是正常的**（开启自动模式管理后；详见 3「模式稳定条件与稳态」）：探索新区域时 `slam:` 是 `MAPPING`，区域成熟后切 `LOCALIZATION`，遇到陌生角落又切回 `MAPPING` 补齐。**看到 `slam:` 在两个值之间来回变不要以为出错了。** 跑久之后（环境已充分探索），它通常会**长期停在 `LOCALIZATION`**，偶尔短暂切回 `MAPPING` 又恢复——这就是期望的稳态。

**子图会增减也是正常的**：探索跑久了你会看到 `9 connected 6/6` 这段里的子图 id 变化、`6/6` 的分母（总子图数）有时变小——那就是自动删除在清理规模过小或断连的冗余子图（详见 4.2「删除子图」），是正常维护行为。

> 想看每个子图的逐项明细（map_id / 关键帧数 / 面积），可直接 `ros2 topic echo /rtabmap/info --field submap_info`，每条对应一个子图。

**看模式切换的原因**：`/tros_diagnostics` 只告诉你当前 `slam:` 是哪个模式，**为什么切换**要看 `/explore/status`：

```bash
ros2 topic echo /explore/status
```

每当模式切换（或子图删除、重定位等关键事件）发生时，探索节点会在这里发布一条带原因的字符串，常见几类：

| 消息示例 | 含义 |
|---|---|
| `kf count is less than thr 4, switching to MAPPING @ts: 1785240683` | 当前位置/目标点附近关键帧数 < `explore_kf_check_num_thr`(4)，触发"定位→建图"（关键帧过稀，补建图） |
| `[ModeSwitch] maps not fully connected, staying in localization (report only, cur_map_id=..., conn=.../...)` | 子图未全连通——**仅上报，不触发切换**（保持当前模式，但会阻止"建图→定位"自动切换） |
| `slam mode is not mapping, switching to mapping @ts: ...` | 需要 mapping 但当前不在 mapping（如删子图前要先切建图） |
| `set to mapping mode (wm count) @ts: ...` | 工作内存关键帧数 < `relocating_min_keyframes_thr`，切建图 |
| `set to mapping mode (unlc traj) @ts: ...` | 未闭环轨迹过长（累积误差），切建图重置 |
| `set to mapping mode success @ts: ...` | 切换成功回执 |
| `delete submap 3 for optimization error @ts: ...` | 删除子图（优化误差/规模/断连，map_id 在消息里） |

> `@ts:` 后是时间戳（Unix 秒），便于和 `/tros_diagnostics` 的采样对齐。排查"为什么一直 MAPPING 切不回定位"或"为什么频繁切回建图"时，先 `ros2 topic echo /explore/status` 看最近几条原因，再对照本节 5.3 表格定位。

### 5.3 什么时候该留心

绝大多数情况下用户什么都不用做。留心以下几种"现象对不上预期"的情况，可对照下文 6「调参建议」：

| 现象 | 通常意味着 | 怎么办 |
|------|-----------|--------|
| 探索跑很久，`slam:` 一直是 `MAPPING`，从不切定位 | 自动切定位需建图→定位的 11 个判定条件**全部满足**，常见卡点：① 地图面积/建图时长没到阈值（`auto_localize_map_area_thr`/`auto_localize_mapping_duration_thr`）；② 当前位置或导航 goal 附近关键帧长期过稀（条件 6/7 不满足会**重置** `mapping_start_time_`，计时器永远归零，永远切不了）；③ `all_maps_connected_==false`（有子图断连）；④ 卡在 `RELOCATING`/`LOOPCLOSING`/有 pending 切换 | 先看 `/tros_diagnostics` 的 `all_maps_connected` 是否 true、`kf` 密度是否够；若是关键帧过稀导致计时器反复重置，下调 `explore_kf_check_num_thr` 或检查是否总在稀疏区域打转；场地太小可下调 `auto_localize_map_area_thr`/`auto_localize_mapping_duration_thr` |
| **地图频繁被删除**（`delete submap` 日志密集，子图数忽减忽增） | 删除阈值偏松：① 当前子图因优化误差超 `slam_opt_error_thr_` 或 warn 计数达标被删（当前子图优化误差删除）；② 非当前子图规模过小（kf<`delete_submap_kf_thr_` 或 area<`delete_submap_area_thr_`）或断连超时被强制删（非当前子图规模/断连删除） | 让删除更难触发：增大 warn 计数阈值 `delete_cur_map_opt_warn_count_thr`（连续累计更久才删当前子图）；减小 `delete_submap_kf_thr`/`delete_submap_area_thr` 让小子图也保留；断连超时删得太狠可调大 `submap_disconnect_delete_timeout_`（或置 0 关闭强制删）。对照 `/tros_diagnostics` 的 `delete submap` 日志确认是哪类删除 |
| **地图错误**（地图扭曲/漂移/与实际不符、定位错位） | 多为 SLAM 累积误差或回环失败：① 长期 MAPPING 未切定位，误差累积；② 当前子图优化误差比持续高（`Loop/Optimization_max_error_ratio` > warn 阈值）却没删/没新建子图；③ 回环检测失败（loop_closure_rejection_reason 非 success）；④ 子图断连导致跨子图位姿不一致 | 先看 `/tros_diagnostics` 的 `opt_error_ratio`、`loop_closure` 是否 success；若误差持续高，确认是否触发了当前子图删除或新建子图；若是累积误差，按下文 6「调参建议」下调 `auto_localize_mapping_duration_thr` 更早切定位；严重错误建议删库重建（`office.db`） |

## 6. 调参建议

默认配置为关闭自动模式管理（先建图再定位）。开启后，默认阈值适用于多数中等规模室内场景；如遇以下情况可按方向调整：

| 现象 | 可能原因 | 调整方向 |
|------|----------|----------|
| 地图越探索越"歪"、漂移明显 | 长期停留在建图、未及时切定位 | 适当**减小** `auto_localize_mapping_duration_thr`，或下调 `auto_localize_map_area_thr` 使其更早切定位 |
| 地图覆盖不全、探索后期没新区域 | 过早切定位、地图扩展受限 | 适当**增大** `auto_localize_mapping_duration_thr` / `auto_localize_map_area_thr` |
| 频繁切回建图、行为抖动 | 关键帧密度阈值偏高或确认次数偏低 | 适当**减小** `explore_kf_check_num_thr`，或**增大** `explore_check_kf_count_thr` 提高触发门槛 |
| 子图被频繁删除 / 地图碎片化 | 删除阈值偏低，过多子图被判为"规模过小" | 适当**减小** `delete_submap_kf_thr`、`delete_submap_area_thr`，让删除更难触发，保留更多子图 |
| 累积误差大却迟迟不新建子图 | `unlc_traj_high_scale` 偏大 | 适当**减小** `unlc_traj_high_scale`，更早新建子图 |
| 想开启自动模式管理 | — | 四参数一并置 `True / True / -1 / -1`（`explore_en_longterm_update_map=True`、`en_unlc_trigger_new_map=True`、`slam_loc_to_map_switch_limit=-1`、`slam_map_to_loc_switch_limit=-1`，启动命令见 5.1） |
| 保持默认 | — | 四参数保持 `False / False / 0 / 0`（即默认关闭：不自动切换模式、不自动新建/删除子图，先建图再定位） |

> 调参原则：一次只改一个参数，观察一轮探索效果后再决定是否继续调整。子图相关阈值改动对地图连贯性影响较大，建议小步调整。

## 7. 小结

核心认知只需三点：

1. **默认关闭**：产品默认采用「先建图再定位」——SLAM 模式由启动参数 `localization` 决定并全程保持，不自动切换模式、不自动新建/删除子图。
2. **按需开启**：将 `explore_en_longterm_update_map` / `en_unlc_trigger_new_map` / `slam_loc_to_map_switch_limit` / `slam_map_to_loc_switch_limit` 四参数置为 `True / True / -1 / -1` 后，SLAM 模式切换与子图新建/删除才在探索期间自动进行，无需手动操作。
3. **可调参**：通过本节所列 launch 参数调整触发阈值，以适配不同场地规模与精度需求。

---
