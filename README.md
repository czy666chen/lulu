# 水豚噜噜（Lulu）

一个为 Codex 制作的非像素风 3D 动画桌宠。111

水豚噜噜是一只戴着小橘子帽、穿橙色短裤的软萌黄色水豚，包含完整的标准行为动画和 16 向环视动作。

![水豚噜噜动画总览](contact-sheet.png)

## 功能

- 非像素 3D 玩具风格
- Codex v2 桌宠格式
- 9 组标准动画：待机、左右移动、挥手、跳跃、失败、等待、执行任务和审核
- 16 个顺时针环视方向
- 透明背景 WebP 精灵图
- 已通过尺寸、透明度、动画结构和方向语义 QA

## 安装

1. 下载本仓库中的 `pet.json` 和 `spritesheet.webp`。
2. 创建目录：

   ```text
   ~/.codex/pets/shuijun-lulu/
   ```

3. 将两个文件放入该目录：

   ```text
   ~/.codex/pets/shuijun-lulu/
   ├── pet.json
   └── spritesheet.webp
   ```

4. 重新打开 Codex 的桌宠选择界面，选择“水豚噜噜”。

Windows 默认目录通常是：

```text
C:\Users\<用户名>\.codex\pets\shuijun-lulu\
```

## 技术规格

| 项目 | 规格 |
| --- | --- |
| Sprite version | 2 |
| 图集尺寸 | 1536 × 2288 |
| 网格 | 8 列 × 11 行 |
| 单元尺寸 | 192 × 208 |
| 格式 | WebP（RGBA） |
| 标准动画行 | 9 |
| 环视方向 | 16 |

## 文件

- `pet.json`：Codex 桌宠清单
- `spritesheet.webp`：完整 v2 动画图集
- `contact-sheet.png`：全部动画帧预览
- `look-directions.png`：16 向环视 QA 预览
- `validation.json`：确定性图集验证结果

## 许可证

本项目使用 [MIT License](LICENSE)。

如果你基于此项目制作衍生桌宠，欢迎保留项目链接或署名。
