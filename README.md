# DIYMap

《胡闹厨房2》DIY 地图（自定义关卡集）的发布仓库。

## 地图集

| 项目 | 值 |
|---|---|
| 关卡集名 | Akie |
| 场景 | s_akie、s_akie2 |
| 作者 | Ak |
| 当前版本 | 0.2.1 |

## 依赖

需要先安装 OC2 DIY Level 运行时：`OC2DIYLevel`，版本 >= 4.2.0。

## 安装

1. 用 [OC2 MOD Manager](https://gitee.com/ch3ngyz/Overcooked-2-MOD-Manager) 打开「地图安装」，添加本仓库的 Release 作为地图源后一键安装。
2. 或手动解压：把压缩包里的 `OC2DIYLevel` 目录合并到游戏根目录（与游戏 exe 同级）。

## 发布包结构

```
OC2DIYLevel/levels/akie/
  info_akie
  s_akie
  s_akie2
  requires.txt
  stub_levels.txt
  akie_custom_runtime
```

`akie_custom_runtime` 是本关卡集自带的运行时程序集，包含平台整组旋转、食材抛接接取、上菜口盘子回收等自定义逻辑，必须随包分发，缺失会导致关卡无法正常运行。

## 版本记录

- **0.2.1** — 上菜口新增阻挡判定：被食材箱平台挡住时停在半路，食材箱让开后继续滑到终点；随包运行时程序集同步更新
- **0.2** — 更新关卡信息（关卡音乐换成 StarSteal、补充关卡截图），随包运行时程序集同步更新
- **0.1.4** — 修复上菜口盘子回收到错误脏盘台的问题；食材箱与搅拌器恢复对玩家的阻挡
- **0.1.3** — 首次公开版本

## 说明

本仓库仅用于发布地图压缩包，源码不在此仓库维护。关卡内容仅供《胡闹厨房2》自定义关卡游玩使用。
