# ComfyUI ControlNet 图像生成实践

[日本語](README.ja.md)

本项目包含两个在本地运行的 ComfyUI 工作流。一个从照片提取人体骨架，用于生成水彩角色插画；另一个提取照片边缘，用于保留构图并生成复古太空海报。两个工作流均已在 Windows 11、AMD Radeon 780M、ROCm PyTorch 和 ComfyUI 0.31.0 环境成功出图。

## 工作流

| 文件 | 处理流程 | 实际生成结果 |
| --- | --- | --- |
| [Pose_Watercolor.json](Pose_Watercolor.json) | 瑜伽照片 → OpenPose 骨架 → 水彩角色 | 生成了翠绿色的森林守护者。双臂平伸的动作清楚，斗篷遮住了部分腿部，因此弓步没有原照明显。 |
| [Space_Poster.json](Space_Poster.json) | 宇航员照片 → Canny 边缘图与原图编码 → 复古海报 | 将照片转成橙蓝配色的插画，保留了左侧旗帜、右侧火箭和右下方头盔的大致布局。 |

## 成品展示

| OpenPose · 水彩角色插画 | Canny · 复古太空海报 |
| --- | --- |
| ![水彩森林守护者](Illustration_00001_.png) | ![复古太空海报](Poster_00001_.png) |

## 准备环境

安装 ComfyUI。运行 OpenPose 工作流还需安装 [comfyui_controlnet_aux](https://github.com/Fannovel16/comfyui_controlnet_aux)，并准备其 OpenPose 身体检测权重。Canny 使用 ComfyUI 内置节点。将下列模型放到 ComfyUI 对应目录，重启后在节点中确认文件名。

| 目录 | 文件 | 用途 |
| --- | --- | --- |
| `models/checkpoints/` | `AnythingV5.safetensors` | 两套流程的 SD1.5 基础模型 |
| `models/loras/` | `Watercolor Clipart.safetensors` | 水彩插画的风格 LoRA，海报流程默认旁路 |
| `models/controlnet/` | `control_v11p_sd15_openpose_fp16.safetensors` | 姿势控制 |
| `models/controlnet/` | `control_v11p_sd15_canny_fp16.safetensors` | 边缘控制 |

## 复现示例

1. 下载对应的工作流 JSON，拖入 ComfyUI 画布。准备下面的参考图，通过左上角的加载图片节点上传。
2. **水彩角色**使用 [Warrior II 原图来源](https://commons.wikimedia.org/wiki/File:Warrior_II.jpg) 的 [缩放示例 JPG](https://raw.githubusercontent.com/jreinjr/yoga-pose-photos/main/warrior-2.jpg)，文件名为 `warrior-2.jpg`。保持默认提示词和 512 × 768 画布，点击运行。骨架显示在 **Check detected skeleton**，成品保存在 `output/Pose_Watercolor/`。
3. **太空海报**使用 [scikit-image 的 astronaut 示例图](https://scikit-image.org/docs/stable/api/skimage.data.html#skimage.data.astronaut)。将 NASA 的 Eileen Collins 照片以 `demo_astronaut.png` 保存并上传，示例为 512 × 512。点击运行后，边缘图显示在 **Preview extracted edges**，成品保存在 `output/Space_Poster/`。
4. 如果要换角色或风格，修改 **Describe your character** 或 **Poster design**。两套流程都可以直接用参考图运行，无需绘制遮罩。

## 参数与验证

| 设置 | 水彩角色 | 太空海报 |
| --- | --- | --- |
| 种子 | 9468123 | 771049 |
| ControlNet 强度 / 生效区间 | 0.90 / 0–0.85 | 0.65 / 0–0.80 |
| 降噪 | 1.00，从空白潜空间生成 | 0.78，从原图编码开始 |
| 采样 | 24 步，CFG 6，DPM++ 2M / Karras | 24 步，CFG 6，DPM++ 2M / Karras |

想观察 ControlNet 的作用，可保持参考图、种子、提示词和降噪相同，只将控制强度改为 0，再比较两次输出。如果水彩角色的腿部动作不清楚，可先在骨架预览确认检测结果，再尝试短斗篷和露出双腿的服装提示词。若海报保留太多照片细节，可以小幅降低 Canny 强度或提高降噪，每次只改一项。

## 实践成果

完成了两套可重复运行的本地图像生成流程，并验证了从参考图提取姿势或边缘、将控制条件接入采样、预览中间结果及保存成品的完整过程。示例用于展示 ControlNet 对姿势和画面结构的不同约束。

参考图片与模型来源见上文。模型权重需要另行准备，使用和再分发时请遵循原作者的授权条款。

