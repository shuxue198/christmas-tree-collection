# 🎄 圣诞树合集

两个可以直接在浏览器里打开的单文件 3D 圣诞树，基于 Three.js。

## 在线演示

<https://shuxue198.github.io/christmas-tree-collection/>

## 1. 星尘圣诞树（推荐）

[`christmas-tree-particles.html`](./christmas-tree-particles.html)

参考「手势交互圣诞树」效果制作的粒子版本：46000 个粒子由着色器聚成冷杉树形，点击「绽放星尘」后粒子错峰扩散成满天星云，照片卡片同步飞散，点击底部按钮重新聚合。

![聚合状态](./particles_tree.png)

![绽放状态](./particles_burst.png)

**操作**
- 「绽放星尘 / 重新聚合」按钮，或快速挥动鼠标触发绽放
- 鼠标拖拽旋转、滚轮缩放、自动旋转开关
- 支持 `?burst=1` 参数直接以绽放状态打开

## 2. 写实冷杉圣诞树

[`christmas-tree.html`](./christmas-tree.html)

写实风格版本：14 层独立木质枝条，每枝布 170 簇细针叶，末端自然下垂；彩灯缠绕枝干、枝上覆薄雪、顶部发光星星、雪地与飘雪。点击按钮时枝条从收拢姿态逐层展开。

![写实版](./final_preview.png)

**操作**
- 「收拢 / 展开」按钮、自动旋转、彩灯闪烁开关
- 鼠标拖拽旋转、滚轮缩放

## 运行

直接用浏览器打开对应的 HTML 文件即可。页面通过 CDN 加载 Three.js r160，因此首次打开需要联网（可访问 `cdn.jsdelivr.net`）。

## 技术

- Three.js r160 + OrbitControls
- 粒子版：自定义 GLSL ShaderMaterial，GPU 端完成聚合/绽放插值
- 写实版：InstancedMesh + instanceColor，CatmullRom 曲线枝条
- 程序化生成的柔光粒子纹理、拍立得卡片纹理与光晕
