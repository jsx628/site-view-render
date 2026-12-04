# 场地视图渲染 Skill

`site-view-render` 将同一 Rhino 场地模型的正立面、鸟瞰透视或总平面处理成材质和人物表现图。保留原投影、地块、主要建筑体量、道路关系和庭院。浅色体量、暖灰铺地与少量步行人物是本次表现的暂定设定。

## 复跑

1. 在能提供本地图像编辑工具的 Codex 会话中打开本目录。Skill 路径为 `.agents/skills/site-view-render/SKILL.md`。工具需要能读取本地 PNG 并生成实际图片。本项目使用 Codex 内置 ImageGen。
2. 可直接使用 `examples/input/` 内的 Rhino PNG。输入来自 Rhino 8 对 `1(1).3dm` 的 Top、Front 与 Perspective 视图，以 Arctic 模式重新导出。使用现有 PNG 时无需安装 Rhino。
3. 显式请求 `使用 $site-view-render。读取 examples/input/site-elevation-02.png，将立面改为浅暖色石材，补充少量地面人物。锁定原正立面投影、屋顶高差、裙房和基线。输出新的 PNG。`
4. 打开输出，与源图的体量、投影和位置逐项比对，将工具输出与审查记录写入 `tests/test-log.md`。换用鸟瞰底图可复跑 T2。省略底图可复跑 T3。

## 文件与限制

- `examples/input/` 包含三张由 Rhino 导出的底图。
- `examples/output/` 包含实际 ImageGen 输出。文件名以 `preview-` 开头的图是流程准备阶段的预试。
- `tests/test-log.md` 包含测试及偏差。
- 生成式图像用于课程表现比选。局部材质、阴影、线条、补景以及人物比例可能出现差异，尺寸与几何判断请回到 Rhino 原模型。
- 图像可以在具备相应工具的环境复跑，具体像素会随生成改变。原始 3DM 和课堂任务书保留在本机项目外层目录。
