# 场地视图渲染测试记录

执行日期 2026-12-04  
环境 Rhino 8 导出底图，Codex 内置 ImageGen 执行图像编辑  
Skill 版本 本目录内的 `site-view-render/SKILL.md`。

本次在当前会话读入 Skill 文件并按正文执行。仓库在新会话中的自动发现和显式快捷调用仍待独立复测。

## T1 正常输入

- 输入 `examples/input/site-elevation-02.png`。
- 预期 保持正投影、天际线、裙房、地面基线和留白，加入暖白材质与地面人物。
- 实际输出 `examples/output/t1-elevation.png`。
- 结果 通过外观核验。主要屋顶台阶、裙房叠置和地面线可以反查。局部明暗与竖向分缝经过重新表现，人物可用于尺度示意。
- 执行记录见下方工具参数与回执。

## T2 合理变化

- 输入 `examples/input/site-perspective-02.png`。由正立面切换为鸟瞰，相同项目及材料方向。
- 预期 保持鸟瞰方向、塔楼组团、裙房庭院、道路和景观地块。在既有步行面上补人物。
- 实际输出 `examples/output/t2-perspective.png`。
- 结果 通过主要空间关系核验。中部四塔、前部围合体量和右后景观地块相对关系仍可辨认。局部屋顶边缘被简化，景观线条和阴影与源图有小幅差异。
- 人物在整场鸟瞰中的尺寸很小，放大可见庭院外左侧步行面上的人物。

## T3 缺少底图

- 测试请求 `使用 site-view-render，将建筑改成浅暖色石材，添加少量地面人物。`
- 测试条件 本轮省略底图和图种，按 Skill 第 1 条处理。
- 实际响应「请提供要处理的 Rhino PNG 底图，并指定图种或允许从底图判断。本次没有启动出图。」
- 结果 通过缺项处理。本次未调用 ImageGen，未写入输出文件。

## 预试与修订

首版 Rhino 正立面导出仅显示几条地面线。之后让对应视窗激活，显式选择 Arctic 显示模式并重新取景，第二版成功显示主要塔楼轮廓。预试的总平面继续用于三图种展示，保留 `preview-plan.png`。正式运行扩大了几何锁定说明，立面强调屋顶台阶和基线，鸟瞰强调相机与地块关系。

## ImageGen 执行记录

### T1

- 工具 `image_gen__imagegen`，参考底图为该测试所列输入。
- 工具返回文件标识 `exec-810982b7-2cb4-4585-94a8-2123f0498bc1.png`。

> Execute site-view-render on the attached Rhino elevation as an image edit with exact geometry. Apply matte warm ivory and cool gray recesses with subtle contrast. Add three tiny silhouettes at grade. Keep the top silhouette pixel aligned as far as possible, exactly the same roof steps, all block widths, podium junctions and ground baseline. Keep the right-side negative space. White background. No text. No new physical features or landscaping geometry.

### T2

- 工具 `image_gen__imagegen`，参考底图为该测试所列输入。
- 工具返回文件标识 `exec-76dcf3b3-c4de-4aa1-883c-90693572241e.png`。

> Execute site-view-render on the attached Rhino perspective as an image edit with exact geometry. Apply warm light concrete, pale gray podium, and slight sage accents only to the existing outlined rear landscape. Place a few extremely small pedestrians on the courtyard walkway. Exactly retain every existing tower, step in each silhouette, gap, road and podium position. Use the source as an underlay. Keep the image framing and original horizon-free camera. White background. No text. No new physical features or landscaping geometry.

## 复跑：总平面与鸟瞰材质试图

- 总平面输入 `examples/input/site-plan-02.png`，为 Rhino 8 Top 导出。使用项目 `site-view-render` 与 Codex 内置 ImageGen，以原图为编辑底图。指令要求保持正投影、朝向、街道交叉口、各地块、建筑轮廓、庭院及水体，采用浅暖石材和暖灰铺地，并在庭院附近既有铺装面表现三名行人。
- 输出 `examples/output/final-plan.png`，工具回执 `exec-8cf2d732-ca03-41fb-823f-d1a6bfa91d5d.png`。对照可辨认主要建筑落位、道路连接、中间庭院及右侧景观带。局部边缘和植被线条被重绘，三名行人可用于使用情景示意，但显得偏大，局部姿态带斜视感。主要空间关系通过外观检查，人物比例与严格俯视表达仍需修正。
- 鸟瞰输入 `examples/input/site-perspective-02.png`，为 Rhino 8 Perspective 导出。用同一工具和 Skill，锁定机位、塔楼、裙房、庭院及道路，试作暖石材、暖灰铺地和柔和日光。输出 `examples/output/perspective-material-variant.png`，回执 `exec-98c9dda4-af99-435a-8220-98abc02e1407.png`。主要体量和街道关系仍可辨认，局部阴影与材质接缝经重新表现。该轮未添加人物，三图种展示的鸟瞰沿用 T2。
