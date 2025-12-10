# HDR 环境贴图本地化指南

## 📋 问题说明

原项目使用 `@react-three/drei` 的 `Environment` 组件，默认从 GitHub CDN 加载 HDR 文件：
```
https://raw.githack.com/pmndrs/drei-assets/.../hdri/potsdamer_platz_1k.hdr
```

如果网络无法访问该 CDN，会导致加载失败。

## 🎯 解决方案：使用本地 HDR 文件

### 步骤 1：下载免费 HDR 文件

推荐使用 **Poly Haven**（完全免费，CC0 许可）：

1. 访问：https://polyhaven.com/hdris
2. 选择一个适合的 HDR 环境：
   - **Urban（城市）**: 适合城市场景
   - **Studio（工作室）**: 适合产品展示
   - **Night（夜景）**: 适合夜晚场景
   - **Sunset（日落）**: 适合温暖氛围

3. 推荐下载（适合圣诞树项目）：
   - **studio_small_09** - 柔和的工作室光照
   - **christmas_photo_studio_07** - 圣诞主题工作室
   - **urban_alley_01** - 城市夜景

4. 点击 HDR 图片，选择 **1K HDR** 格式下载（文件约 2-5MB）

### 步骤 2：保存 HDR 文件

将下载的 `.hdr` 文件重命名为 `environment.hdr`，并放到此文件夹：
```
public/hdri/environment.hdr
```

### 步骤 3：启用本地 HDR

打开 `src/components/Experience.tsx`，找到第 75-89 行，取消注释：

```tsx
// 将这段代码取消注释：
<Environment 
  files="/hdri/environment.hdr" 
  environmentIntensity={0.5} 
  background={false}
/>

// 并注释掉临时背景色：
// <color attach="background" args={['#000814']} />
```

## 🎨 可选：使用多个 HDR 文件

如果你想切换不同的环境，可以下载多个 HDR 文件：

```
public/hdri/
  ├── city.hdr          # 城市环境
  ├── studio.hdr        # 工作室环境
  ├── night.hdr         # 夜景环境
  └── sunset.hdr        # 日落环境
```

然后在代码中切换：
```tsx
<Environment files="/hdri/studio.hdr" environmentIntensity={0.5} />
```

## 📦 备选方案：使用其他 HDR 资源

如果无法访问 Poly Haven，可以尝试：

1. **HDRI Haven**（Poly Haven 旧版）
   - https://hdrihaven.com/

2. **国内镜像资源**
   - 搜索 "免费 HDRI 下载"
   - 确保文件格式为 `.hdr` 或 `.exr`

3. **使用简单背景色**（当前方案）
   - 不需要下载任何文件
   - 性能最好，但视觉效果较简单

## ⚙️ Environment 组件参数说明

```tsx
<Environment 
  files="/hdri/environment.hdr"  // HDR 文件路径
  environmentIntensity={0.5}      // 环境光强度 (0-1)
  background={false}              // 是否作为背景显示
  blur={0}                        // 背景模糊程度 (0-1)
/>
```

## 🚀 性能优化建议

- 使用 **1K 分辨率** HDR（足够用，文件小）
- 避免使用 4K 或 8K HDR（文件大，加载慢）
- 设置 `background={false}` 避免覆盖星空背景
- 调整 `environmentIntensity` 控制光照强度

## ✅ 验证是否成功

启动项目后：
1. 打开浏览器开发者工具（F12）
2. 查看 Console 是否有 HDR 加载错误
3. 如果没有错误，说明本地 HDR 加载成功！

---

**当前状态**: 使用简单背景色方案，避免 CDN 加载失败
**推荐操作**: 下载 HDR 文件到本地，获得更好的光照效果

