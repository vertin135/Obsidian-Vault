# LaTeX 数学公式入门教程

LaTeX 是科学文档排版的事实标准，而它的数学公式语法也被广泛借用到 Markdown 中。借助 **MathJax**、**KaTeX** 等渲染引擎，我们可以在笔记、博客、论文中轻松编写漂亮的公式。本教程将带你快速上手 LaTeX 数学公式的核心语法。

---

## 1. 基础：行内公式与块级公式

### 行内公式
用单个美元符号 `$` 包裹，公式会嵌入行内。

**源码：**
```latex
质能方程 $E=mc^2$ 非常著名。
```

**效果：** 质能方程 $E=mc^2$ 非常著名。

### 块级公式
用双美元符号 `$$` 包裹，公式单独成行并居中。

**源码：**
```latex
$$
\int_a^b f(x)\,dx = F(b)-F(a)
$$
```

**效果：**
$$
\int_a^b f(x)\,dx = F(b)-F(a)
$$

> **提示：** 在 Markdown 中，块级公式的 `$$` 建议前后各留一个空行，以免解析出错。

---

## 2. 字母与符号

### 希腊字母
通过英文名称加反斜杠输入，首字母大写得到大写希腊字母（部分大写字母与拉丁字母相同，如 Alpha `A` 就是普通的 A）。

| 输入        | 小写        | 输入        | 大写        |
| --------- | --------- | --------- | --------- |
| `\alpha`  | $\alpha$  | `\Gamma`  | $\Gamma$  |
| `\beta`   | $\beta$   | `\Delta`  | $\Delta$  |
| `\gamma`  | $\gamma$  | `\Theta`  | $\Theta$  |
| `\theta`  | $\theta$  | `\Lambda` | $\Lambda$ |
| `\pi`     | $\pi$     | `\Pi`     | $\Pi$     |
| `\sigma`  | $\sigma$  | `\Sigma`  | $\Sigma$  |
| `\omega`  | $\omega$  | `\Omega`  | $\Omega$  |
| `\phi`    | $\phi$    | `\Phi`    | $\Phi$    |
| `\varphi` | $\varphi$ | `\Phi`    | $\Phi$    |

### 其他常见符号
| 符号 | 输入 | 符号 | 输入 |
|------|------|------|------|
| ± | `\pm` | · | `\cdot` |
| × | `\times` | ÷ | `\div` |
| ≤ | `\leq` | ≥ | `\geq` |
| ≠ | `\neq` | ≈ | `\approx` |
| ∞ | `\infty` | ∀ | `\forall` |
| ∃ | `\exists` | ∈ | `\in` |
| ⊂ | `\subset` | ∪ | `\cup` |
| ∩ | `\cap` | ∅ | `\emptyset` |
| → | `\rightarrow` | ← | `\leftarrow` |
| ⇒ | `\Rightarrow` | ⇔ | `\Leftrightarrow` |

---

## 3. 上下标与堆叠

- **上标**：`^`  
- **下标**：`_`  
- 多字符上下标用花括号 `{ }` 分组。

**源码：**
```latex
x^{2} + y_{1} = z_{i,j}^{n+1}
```

**效果：** $x^{2} + y_{1} = z_{i,j}^{n+1}$

> 如果只跟一个字符，花括号可省略：`x^2`、`a_i`。

---

## 4. 分式与根式

### 分式
`\frac{分子}{分母}`

**源码：**
```latex
\frac{a}{b} + \frac{1}{2} = \frac{2a+b}{2b}
```

**效果：** $\frac{a}{b} + \frac{1}{2} = \frac{2a+b}{2b}$

### 根式
- 平方根：`\sqrt{内容}`
- n次方根：`\sqrt[n]{内容}`

**源码：**
```latex
\sqrt{x^2+y^2} \quad \sqrt[3]{8}=2
```

**效果：** $\sqrt{x^2+y^2} \quad \sqrt[3]{8}=2$

（`\quad` 用于插入一个宽空格，后面会讲到。）

---

## 5. 大型运算符

### 求和、乘积、积分
- 求和：`\sum_{下标}^{上标}`
- 乘积：`\prod_{下标}^{上标}`
- 积分：`\int_{下限}^{上限}`  
- 重积分：`\iint`、`\iiint`

**源码：**
```latex
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
\prod_{k=1}^{\infty} \frac{1}{k^2}
\int_{0}^{1} x^2\,dx = \frac{1}{3}
\iint_D f(x,y)\,dx\,dy
```

**效果：**
$$
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
$$
$$
\prod_{k=1}^{\infty} \frac{1}{k^2}
$$
$$
\int_{0}^{1} x^2\,dx = \frac{1}{3}
$$
$$
\iint_D f(x,y)\,dx\,dy
$$

> 在行内公式中 (`$...$`)，上下标会显示在右侧；在块级公式中 (`$$...$$`)，会显示在正上/下方。

### 极限
`\lim_{变量 \to 值}`

**源码：**
```latex
\lim_{x \to 0} \frac{\sin x}{x} = 1
\lim\limits_{x \to 0} \frac{\sin x}{x} = 1
```

**效果：** 
$\lim_{x \to 0} \frac{\sin x}{x} = 1$
$\lim\limits_{x \to 0} \frac{\sin x}{x} = 1$
### 偏导
- 一阶偏导：`\frac{\partial f}{\partial x}`
- 二阶混合偏导：`\frac{\partial^2 f}{\partial x \partial y}`
- 高阶偏导：`\frac{\partial^n f}{\partial x^n}`
**效果：** 
$$
\frac{\partial f}{\partial x}
$$
$$
\frac{\partial^2 f}{\partial x \partial y}
$$
$$
\frac{\partial^n f}{\partial x^n}
$$
---

## 6. 括号与定界符

LaTeX 会自适应括号大小，使用 `\left` 和 `\right` 前缀。

**源码：**
```latex
\left( \frac{a}{b} \right)
\left[ \int_0^\infty e^{-x^2} dx \right]
\left\{ \frac{1}{2}, \frac{2}{3} \right\}
```

**效果：**
$$
\left( \frac{a}{b} \right)
\left[ \int_0^\infty e^{-x^2} dx \right]
\left\{ \frac{1}{2}, \frac{2}{3} \right\}
$$

> 使用 `\right.` 可以省略一边的定界符（常用于多行对齐）。

**绝对值和范数** 常用 `\lvert ... \rvert` 或 `\lVert ... \rVert`，但也可用 `\left| ... \right|` 等。

---

## 7. 矩阵与行列式

使用 `matrix`、`pmatrix`、`bmatrix`、`Bmatrix`、`vmatrix`、`Vmatrix` 环境。列用 `&` 分隔，行用 `\\` 分隔。

**源码：**
```latex
\begin{pmatrix}
a & b \\
c & d
\end{pmatrix}
\quad
\begin{bmatrix}
x_1 & x_2 \\
y_1 & y_2
\end{bmatrix}
\quad
\begin{vmatrix}
1 & 2 \\
3 & 4
\end{vmatrix}
```

**效果：**
$$
\begin{pmatrix}
a & b \\
c & d
\end{pmatrix}
\quad
\begin{bmatrix}
x_1 & x_2 \\
y_1 & y_2
\end{bmatrix}
\quad
\begin{vmatrix}
1 & 2 \\
3 & 4
\end{vmatrix}
$$

---

## 8. 多行公式与对齐

使用 `aligned` 环境（嵌套在 `$$...$$` 中）或 `align` 环境（部分平台支持），用 `&` 指定对齐点，`\\` 换行。

**源码（aligned）：**
```latex
$$
\begin{aligned}
f(x) &= (x+1)^2 \\
     &= x^2 + 2x + 1
\end{aligned}
$$
```

**效果：**
$$
\begin{aligned}
f(x) &= (x+1)^2 \\
     &= x^2 + 2x + 1
\end{aligned}
$$

**带编号的对齐（align 环境，需平台支持）：**
```latex
\begin{align}
a &= b + c \label{eq:1} \\
d &= e - f \label{eq:2}
\end{align}
```

> 多数 Markdown 数学环境默认支持 `aligned` 且不会给每行编号，更实用。

---

## 9. 特殊结构与技巧

### 分段函数
用 `cases` 环境。

**源码：**
```latex
f(x) =
\begin{cases}
x^2, & x \ge 0 \\
-x,  & x < 0
\end{cases}
```

**效果：**
$$
f(x) =
\begin{cases}
x^2, & x \ge 0 \\
-x,  & x < 0
\end{cases}
$$

### 空格调整
LaTeX 默认忽略普通空格，需使用命令：
- `\,` 窄空格（常用）
- `\:` 中等空格
- `\;` 宽空格
- `\quad` 一个 em 空格
- `\qquad` 两个 em 空格
- `\!` 负空格（缩小间距）

**示例：** `\int_a^b f(x)\,dx`（在 dx 前加窄空格）

### 上下方加注
- 上标文本：`\stackrel{上方内容}{下方符号}` 或 `\overset{}{}`
- 下标文本：`\underset{}{}`
- 上下同时：`\underbrace{式子}_{文字}`, `\overbrace{式子}^{文字}`

**源码：**
```latex
\overset{\text{def}}{=} \quad \underbrace{a + b + c}_{3\text{项}}
```

**效果：** $\overset{\text{def}}{=} \quad \underbrace{a + b + c}_{3\text{项}}$

### 特殊字体
- 粗体：`\mathbf{...}` 或 `\bm{}`（需 `\usepackage{bm}`，在 MathJax 中可用）
- 黑板粗体（表示数集）：`\mathbb{R}` → $\mathbb{R}$
- 花体：`\mathcal{L}` → $\mathcal{L}$
- 罗马体：`\mathrm{d}` 常用于微分符号

**源码：**
```latex
\mathbb{R}, \mathbb{C}, \mathcal{O}
\mathbf{A} = \mathrm{e}^{i\theta}
```

**效果：** $\mathbb{R}, \mathbb{C}, \mathcal{O} \quad \mathbf{A} = \mathrm{e}^{i\theta}$

---

## 10. 注意事项

- **转义字符**：`#`、`$`、`%`、`&`、`\`、`_`、`^`、`{ }` 等在公式中有特殊含义，普通文本中使用需加反斜杠，如 `\$`、`\%`。
- **多行公式**：在 Markdown 中，`$$` 内直接使用 `\begin{aligned}` 是兼容性最好的方式；`\begin{align}` 可能在某些平台无法正确识别。
- **环境支持差异**：GitHub、Typora、Notion、Obsidian 等对 LaTeX 公式的支持程度略有不同，遇到无法渲染的语法时，优先使用基础命令。
- **行内公式慎用大型结构**：像 `\frac` 或 `\sum` 在行内会被压缩，影响美观，可改用 `$\sum_{i=1}^n$` 或块级。

---

## 11. 实战小练习

试着用学到的语法写出下面几个公式：

1. 牛顿-莱布尼茨公式：
   $$
   \int_a^b f(x)\,dx = F(b) - F(a)
   $$
2. 二次方程求根公式：
   $$
   x = \frac{-b \pm \sqrt{b^2-4ac}}{2a}
   $$
3. 正态分布概率密度函数：
   $$
   f(x|\mu,\sigma) = \frac{1}{\sqrt{2\pi}\sigma} e^{-\frac{(x-\mu)^2}{2\sigma^2}}
   $$

如果都能顺利写出，恭喜你已经掌握了 LaTeX 公式的基本写法。

---

## 结束语

LaTeX 数学公式的语法非常丰富，本教程仅涵盖最常用的部分。日常撰写笔记、论文、博客时，这些语法足够应对 90% 的场景。遇到不熟悉的符号，可查阅符号表（比如 Detexify 工具）或 MathJax 文档。多加练习，很快你就能用 LaTeX 写出优雅的数学来了！