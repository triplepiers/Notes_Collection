---
date: 2026-11-30
categories:
  - Games
---

# Games104 HW2

1. 实现 ColorGrading Shader Core
2. 生成自己风格的 ColorGrading Result
3. 添加一个新的 Post-process Pass

<!-- more -->

## 1 Color Grading Core 色彩分级

- 核心目标：**主动改变颜色，赋予画面特定的艺术风格、情绪和叙事倾向**
- 常见操作：调整饱和度、对比度，分别调整暗部、中间调和高亮区域，为明暗区域赋予不同色调，将特定颜色映射为其他颜色，单独调整特定颜色饱和度 ...

### LUT (Look-Up Table)

Color Grading 的本质是 $f(R,G,B) \Rightarrow (R',G',B')$ 的映射。但由于 <u>逐像素</u> 独立计算调色公式的成本极高，通常会将颜色变换结果作为 Texture 进行存储、在运行时进行采样。

**纹理存储**

- $(R,G,B)$ 有三个分量、需使用 3D-LUT 进行存储。但在实际应用中，通常将其拆分为 $N$ 个相连的方形 Texture

- ![16-16-LUT](../../images/blogs/Games104/HW2/16-16-LUT.png) 这是一张 $16 \times 16 \times 16$ 的 3D-LUT 纹理
    - 不同程度的 $B$ 分量将其横向切分为 16 块
    - 在每一块中，$R$ 分量 $0 \rightarrow 1$、$G$ 分量 $\uparrow_0^1$ 渐变

**采样实现**

> 由于相邻 Block 间存在 $B$ 的跳变，一般会与 <u>右侧</u> Block 的采样结果进行混合

1. 通过 $B$ 确定具体方块下标 $idx$
2. 基于 *块中* 的 $R$ 偏移，得到 $u = idx*N + R$、基于 $G$ 偏移，得到 $v = G$

    我们需要将 $(u, v) + 0.5$ 将其对齐至 Texel（存储 Texture 的最小大单位，不是 Block）中心，使 $R,G \in (0, max)$ 时不会采到边界上

```glsl
highp vec3 sampleLUT(
highp sampler2D lut, // N × N² 的 3D LUT, RGB 取值为 [0, 1]
highp vec3 rgb       // 原始 RGB
)
{
    // 获取第 0 级 mip 的纹理尺寸，通常为 (N², N)
    highp vec2 size = vec2(textureSize(lut, 0));
    highp float n = size.y; // 得到 N

    // 将 RGB 限制在 [0, 1]，再映射到采样网格坐标 [0, N-1]
    highp vec3 grid = clamp(rgb, 0.0, 1.0) * (n - 1.0);
    // 找到 B 方向上的两个相邻 Block
    highp float lower = floor(grid.b);
    highp float upper = min(lower + 1.0, n - 1.0); // 防止 lower 最大时溢出

    // Block 内 (R,G) => 完整 3D-LUT 中的 UV，/size 用于重新归一化至 [0,1]
    highp vec2 uv_lower =
        (vec2(lower * n + grid.r, grid.g) + 0.5) / size;
    highp vec2 uv_upper = // 在右侧 Block 中进行相同计算
        (vec2(upper * n + grid.r, grid.g) + 0.5) / size;

    // 1. 分别采样两个 Block，Block 内完成 R+G 方向的双线性插值
    // 2. 基于 B 的小数部分进行跨 Block 插值
    return mix(
        textureLod(lut, uv_lower, 0.0).rgb,
        textureLod(lut, uv_upper, 0.0).rgb,
        fract(grid.b)
    );
}
```

## 2 赛博朋克风 ColorGrading

![Cyberpunk-LUT](../../images/blogs/Games104/HW2/Cyberpunk-LUT.png)

### 原始调色曲线

赛博朋克风格可概括为：青蓝阴影、洋红高光，同时具备强饱和度

- 对比度：分别对 R、G、B 应用平滑的 S 形对比度曲线
	- `c < 0.5` ：修正项为负、压暗通道
	- `c > 0.5` ：修正项为正、提亮该通道
	- `c = 0, 0.5, 1` ：保持不变
- 饱和度：以同亮度灰色 `(luma, luma, luma)` 为基准，将各通道偏离灰色的差值放大至 1.25x 进行增强
- 阴影染色权重：`luma=0,1` 时为 0，在 `luma=1/3` 时达到最大 => 主要影响偏暗的中间调，保留纯黑
- 高光染色权重：`luma=0,1` 时为 0，在 `luma=2/3` 时达到最大 => 主要影响偏亮的中间调，保留纯白

```py
def cyberpunk_color(rgb):
    # 增强对比度
    ## - 0.65：   控制对比度增强幅度
    ## - c*(1-c)：去除对黑白色的修正
    contrasted = [
        c + 0.65 * c * (1.0 - c) * (2.0 * c - 1.0)
        for c in rgb
    ]

    # 加权求和增强对比度后的 RGB ，用于后续计算亮度参考值
    luma = sum(
        c * w
        for c, w in zip(contrasted, (0.2126, 0.7152, 0.0722))
    )

    # 提高饱和度
    saturated = [
        luma + 1.25 * (c - luma)
        for c in contrasted
    ]

    # 阴影染色权重
    shadow = 4.0 * luma * (1.0 - luma) ** 2
    # 高光染色权重
    highlight = 4.0 * luma ** 2 * (1.0 - luma)

    # 分别处理三个通道：原通道值 + 阴影权重×阴影偏色 + 高光权重×高光偏色
    return tuple(
        clamp(c + shadow * cool + highlight * neon)
        for c, cool, neon in zip(
            saturated,
            (-0.20, 0.12, 0.30),  # 阴影：减少 R、增加 G/B，偏青蓝
            (0.30, -0.18, 0.18)   # 高光：增加 R/B、减少 G，偏洋红
        )
    )
```

### 风格化 LUT 纹理生成 (N=16)

```py
N = 16

def make_lut(
  path: str = "cyberpunk_lut.png",
  transform = cyberpunk_color     # 可替换为任意调色函数
):
		# 1 遍历网格，应用调色函数进行采样
    width, height = N * N, N
    pixels = bytearray()

    for g in range(N):      # 纵向遍历
        for b in range(N):  # 横向遍历
            for r in range(N):
								 # 应用调色函数
                output_rgb = transform((r / (N - 1), g / (N - 1), b / (N - 1),))
                # 限制为 8-bi t
                pixels.extend(
                    round(max(0.0, min(1.0, c)) * 255)
                    for c in output_rgb
                )

    # 2 保存为 N² × N 的 PNG 图片
    image = Image.frombytes("RGB", (width, height), bytes(pixels))
    image.save(Path(path), format="PNG")
```

---

此外，该 HW 的实现中还支持在下拉列表中选择多种 LUT 预设、并通过滑块调节其强度

![Multi-LUT](../../images/blogs/Games104/HW2/multiple-LUT.png)

## 3 暗角 (Vignette) Pass

![Vignette](../../images/blogs/Games104/HW2/Vignette.png)

本 HW 实现了 “边缘暗角（Vignette）” 效果，其在 Piccolo 渲染流程中所处的位置如下：

```
场景光照 → Tone Mapping → Color Grading → FXAA → 「Vignette」 → UI 合成
```

主要函数逻辑 "根据到游戏视口中心距离，平滑压暗边缘" 的实现如下：

```glsl
void vignette()
{
    // 读取当前片元对应的上一阶段颜色
    highp vec4 color = subpassLoad(in_color);
    // 读取游戏视口的宽高 (单位为 px)
    highp vec2 size = max(settings.viewport.zw, vec2(1.0));

    // gl_FragCoord.xy 为当前片元在 framebuffer 中的位置
    // 1.  - viewport.xy：framebuffer 坐标 => 游戏视口内坐标
    // 2.  - 0.5 * size：将原点从视口角落移至视口中心
    // 3.  / 视口较短边：将距离转换为与分辨率无关的相对值
    highp vec2 centered =
        (gl_FragCoord.xy - settings.viewport.xy - 0.5 * size)
        / min(size.x, size.y);

    // length(centered)：当前像素到游戏视口中心的归一化距离
    // - <= 0.25：edge = 0，中心区域、不变暗
    // - >= 0.85：edge = 1，达到最强暗角效果
    // - 中间区域：平滑地从 0 -> 1
    highp float edge = smoothstep(0.25, 0.85, length(centered));

    // 计算颜色系数：factor = 1 - strength * edge (factor->0 时，呈现黑色)
    // - 中心 edge=0：factor=1，颜色不变。
    // - 外围 edge=1：factor=1-strength。
    color.rgb *= 1.0 - clamp(settings.controls.x, 0.0, 1.0) * edge;

    // 输出处理后的颜色 (不修改 alpha)
    out_color = color;
}
```

## Rerferences

[1] [Unity  Shader 学习：较色（Color Grading）](https://zhuanlan.zhihu.com/p/413391375)by YakShaver@知乎