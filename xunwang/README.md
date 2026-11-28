# 寻王 v0.5 网页试玩

适合 iPhone Safari。Godot 4.7.2 导出，兼容渲染、关闭多线程，不需要特殊响应头。

[打开试玩](https://qizi19990909-lgtm.github.io/xiuxian-squad-play/xunwang/)

源码在私有仓库 [xunwang-source](https://github.com/qizi19990909-lgtm/xunwang-source) 的 `feat/archers-integration` 分支，对应 [PR #4](https://github.com/qizi19990909-lgtm/xunwang-source/pull/4)，尚未合并到 main。

## 在游戏里看新内容

- 弓箭手1「羽翼追光」：投掷手默认就是「洞察」方向，开局点「冒险」即可看到。
- 弓箭手2「镇岳钉」：主城点「突破」，选投掷手，选「箭雨」，再选「选择方向」。
- 此前已接入的三项技能同样可用：战士选「冲锋」看剑花·落英斩；法师默认「圣者」是灵丝牵引，改「潜能」是星宿天罡阵。

## 构建说明

- 版本：config/version 0.5
- 包体：`index.pck` 约 56.3 MiB，`index.wasm` 约 37.7 MiB（均低于 GitHub 单文件 100 MB 上限）
- 根目录的修仙小队 / 寻王旧试玩未改动
