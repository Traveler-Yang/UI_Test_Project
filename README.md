# Unity UI 测试工程说明文档

## 一、项目基本信息
- 项目名称：UI_Test_Project
- 引擎版本：Unity 2022.3.53f1c1
- 目标平台：PC
- 参考分辨率：2560 x 1440
- UI 适配方式：Canvas Scaler（Scale With Screen Size）

- ## 二、工程打开说明
- 使用 Unity Hub 打开 Project 目录
- Unity 版本选择 Unity 2022.3.53f1c1
- 打开 Scenes/Main.scene 即可查看 UI 效果

- ## 三、工程目录结构说明
Assets/
├── Art
│ └── UI # UI 切图资源（PNG）
├── Resources
│ └── UI
│   └── Bag
│     └── Prefab # 预制体
├── Scenes # 场景文件

- ## 四、UI 资源规范说明
- 资源格式：PNG
- 命名规则：T_系统名称_类型等_状态
- 示例：
  - T_Bag_Bg_Background_Normal.png
  - T_Bag_Icon_Home_Normal.png
  - T_Bag_Icon_Star_Highlight.png
  - T_Bag_Icon_Star_Disable.png
 
- ## 五、UI 适配与规范说明
- 使用 Canvas Scaler 进行分辨率适配
- Reference Resolution：2560 x 1440
- Screen Match Mode：Match Width Or Height（Match = 0.5）
- UI 结构采用 Background 作为父节点统一管理

- ## 六、资源来源说明
- UI 切图资源由 PSD 文件导出
- 本工程仅用于测试展示，不涉及商业用途

- ## 七、说明
本工程按常规 Unity UI 项目规范搭建，注重资源命名、目录结构与分辨率适配，重点展示基础 UI 工程能力。
