# 反常积分敛散性笔记
> **学习目标**：掌握两类反常积分的定义，熟练运用各种判别法判断敛散性，避开常见陷阱。
## 一、两类反常积分
定积分 $\int_a^b f(x)\,dx$ 有两个前提：**区间有限**、**函数有界**。突破任一前提即得反常积分：

|    类型    |  别称  |        "病态"所在         |
| :------: | :--: | :-------------------: |
| 无穷限反常积分  | 无穷积分 |        积分区间无限         |
| 无界函数反常积分 | 瑕积分  | 被积函数在区间内某些点无界（**瑕点**） |
### 1.1 无穷限反常积分
**定义** 设 $f$ 在 $[a,+\infty)$ 的任一有限子区间上可积，若极限
$$\lim_{b\to+\infty}\int_a^b f(x)\,dx$$
存在，则称 $\int_a^{+\infty}f(x)\,dx$ **收敛**，极限值即积分值；否则**发散**。
类似地定义 $\int_{-\infty}^{b}f(x)\,dx=\lim\limits_{a\to-\infty}\int_a^b f(x)\,dx$。
对双边无穷，任取 $c$，规定：
$$\int_{-\infty}^{+\infty}f(x)\,dx=\int_{-\infty}^{c}f(x)\,dx+\int_c^{+\infty}f(x)\,dx$$
> ⚠️ **两侧都收敛才收敛**，不能用对称极限 $\lim\limits_{A\to\infty}\int_{-A}^{A}$ 代替（那只是柯西主值）！
### 1.2 瑕积分
若 $f$ 在 $x_0$ 的任意邻域内无界，称 $x_0$ 为**瑕点**。设 $b$ 为瑕点：
$$\int_a^{b}f(x)\,dx=\lim_{\varepsilon\to0^+}\int_a^{b-\varepsilon}f(x)\,dx$$
> ⚠️ **瑕点在区间内部**时必须拆开：$\int_a^b f=\int_a^c f+\int_c^b f$，两段都收敛才收敛。
### 1.3 计算方法
牛顿–莱布尼茨公式 + 取极限。若 $F'=f$，则 $\int_a^{+\infty}f(x)\,dx=F(+\infty)-F(a)$，其中 $F(+\infty)=\lim\limits_{x\to+\infty}F(x)$。换元、分部积分照常使用。

---
## 二、三大"标尺"积分（必背！）
判敛的实质是**在"病态点"处与标尺比阶**。

| 标尺积分 | 收敛条件 | 发散条件 | 收敛值 |
|:---|:---:|:---:|:---:|
| $\displaystyle\int_1^{+\infty}\frac{dx}{x^p}$ | $p>1$ | $p\le1$ | $\dfrac{1}{p-1}$ |
| $\displaystyle\int_0^{1}\frac{dx}{x^p}$（$0$ 为瑕点） | $p<1$ | $p\ge1$ | $\dfrac{1}{1-p}$ |
| $\displaystyle\int_2^{+\infty}\frac{dx}{x\ln^p x}$ | $p>1$ | $p\le1$ | $\dfrac{1}{(p-1)\ln^{p-1}2}$ |
**推导示例**（第一个）：
$$\int_1^{b}\frac{dx}{x^p}=\begin{cases}\dfrac{b^{1-p}-1}{1-p}, & p\neq1\\[2mm]\ln b, & p=1\end{cases}$$
当且仅当 $1-p<0$（即 $p>1$）时 $b\to+\infty$ 极限存在。
**记忆口诀**：
- 无穷远处：衰减要**快**（$p>1$）才收敛；
- 瑕点附近：爆炸要**慢**（$p<1$）才收敛。
方向**恰好相反**，切勿记混！
---
## 三、敛散性判别法
### 3.1 定义法（万能但费劲）
原函数易求时直接计算。例：$\int_0^{+\infty}e^{-x}dx=\lim\limits_{b\to\infty}(1-e^{-b})=1$。
### 3.2 绝对收敛 ⟹ 收敛
- 若 $\int|f|$ 收敛，则 $\int f$ 收敛（称**绝对收敛**）；
- 若 $\int f$ 收敛而 $\int|f|$ 发散，称**条件收敛**（经典例子见例 4）。
### 3.3 比较判别法（非负函数）
**不等式形式**：在 $[a,+\infty)$ 上 $0\le f(x)\le g(x)$，则
- $g$ 收敛 $\Rightarrow f$ 收敛（**大收小必收**）
- $f$ 发散 $\Rightarrow g$ 发散（**小发大必发**）
**极限形式**：设 $f,g\ge0$，$\lim\limits_{x\to+\infty}\dfrac{f(x)}{g(x)}=l$：
- $0<l<+\infty$：**同敛散**
- $l=0$：$g$ 收 $\Rightarrow f$ 收
- $l=+\infty$：$g$ 散 $\Rightarrow f$ 散
> 💡 **实战技巧**：在 $x\to+\infty$（或瑕点处）抓阶，$f(x)\sim\dfrac{C}{x^p}$，看 $p$ 是否大于 1。**有限段的取值不影响敛散性。**
### 3.4 柯西判别法（p-极限版）
设 $f\ge0$，$\lim\limits_{x\to+\infty}x^p f(x)=l$：

| 条件 | 结论 |
|:---|:---:|
| $p>1$ 且 $0\le l<+\infty$ | 收敛 |
| $p\le1$ 且 $0<l\le+\infty$ | 发散 |
**瑕积分版**：瑕点 $a$ 处，$\lim\limits_{x\to a^+}(x-a)^p f(x)=l$：$p<1$ 收敛；$p\ge1$（$l>0$）发散。
### 3.5 Dirichlet 与 Abel 判别法（变号函数利器）
**Dirichlet**：若 ① $F(A)=\int_a^A f\,dx$ **有界**；② $g$ **单调**且 $g(x)\to0$，则 $\int_a^{+\infty}fg\,dx$ 收敛。
**Abel**：若 ① $\int_a^{+\infty}f\,dx$ **收敛**；② $g$ **单调有界**，则 $\int_a^{+\infty}fg\,dx$ 收敛。
> 💡 记忆：Dirichlet = **有界 × 趋零**；Abel = **收敛 × 有界**。典型应用：$\dfrac{\sin bx}{x^p}$ 型（$\sin bx$ 的原函数有界）。
---
## 四、典型例题
### 例 1（混合型）讨论 $\displaystyle\int_0^{+\infty}\frac{dx}{x^p}$ 的敛散性
**解**：拆 $\int_0^1+\int_1^{+\infty}$：$x=0$ 是瑕点，收敛需 $p<1$；$+\infty$ 处收敛需 $p>1$。两者不能同时成立 ⟹ **对一切 $p$ 都发散**。
### 例 2（比较判别法）判断 $\displaystyle\int_1^{+\infty}\frac{\sqrt{x}}{1+x^2}\,dx$
**解**：$x\to+\infty$ 时被积函数 $\sim x^{-3/2}$，$p=\frac32>1$，收敛。
### 例 4（经典：条件收敛）讨论 $\displaystyle\int_1^{+\infty}\frac{\sin x}{x^p}\,dx$
- $p>1$：$\left|\dfrac{\sin x}{x^p}\right|\le\dfrac{1}{x^p}$ ⟹ **绝对收敛**；
- $0<p\le1$：$\int_1^A\sin x\,dx=\cos1-\cos A$ 有界，$\dfrac{1}{x^p}$ 单调趋零，由 Dirichlet **收敛**；又因 $|\sin x|\ge\sin^2x=\dfrac{1-\cos2x}{2}$，而 $\int\dfrac{dx}{x^p}$（$p\le1$）发散、$\int\dfrac{\cos2x}{x^p}$ 收敛，故 $\int\dfrac{|\sin x|}{x^p}$ 发散 ⟹ **条件收敛**；
- $p\le0$：振荡不衰减，由柯西准则**发散**。
### 例 5（隐藏瑕点陷阱）$\displaystyle\int_{-1}^{1}\frac{dx}{x^2}$
**解**：$x=0$ 是内部瑕点，必须拆分：$\int_{-1}^{0}\frac{dx}{x^2}=\lim\limits_{\varepsilon\to0^+}\left(\frac{1}{\varepsilon}-1\right)=+\infty$ ⟹ **发散**。
> ⚠️ 若机械套牛顿–莱布尼茨得 $[-\frac1x]_{-1}^{1}=-2<0$，与被积函数恒正矛盾——错误根源是漏掉内部瑕点。
### 例 6（多瑕点）$\displaystyle\int_0^{1}\frac{dx}{\sqrt{x}\,(1-x)}$
**解**：$0$ 与 $1$ 都是瑕点，拆成 $\int_0^{1/2}+\int_{1/2}^{1}$：
- $x\to0^+$：$\sim x^{-1/2}$，$p=\frac12<1$，收敛；
- $x\to1^-$：$\sim(1-x)^{-1}$，$p=1\ge1$，发散。
⟹ 整体**发散**。
---
## 五、常见误区
1. **动笔前先找瑕点**：分母含 $x$、含 $\ln$ 的积分要特别小心内部瑕点。
2. **对称区间陷阱**：$\int_{-\infty}^{+\infty}x\,dx$ 发散，尽管"主值"为 0。
3. **"收敛则被积函数趋 0"是假命题**：反例——在 $[n,\,n+2^{-n}]$ 上造高为 1 的尖峰，总面积有限（收敛），但 $f\not\to0$。
4. **拆分需谨慎**：$\int(f+g)=\int f+\int g$ 要求右边**各自收敛**；两个发散积分之和可能收敛（如 $f=\frac1x,\ g=-\frac1x$）。
5. **换元改变瑕点位置**：如 $t=\frac1x$ 会把 $0$ 与 $\infty$ 互换，换元后需重新检查。
---
## 六、一页速查
```
判断 ∫f 的敛散性
│
├── 原函数易求 ───────────► 定义法：N–L 公式 + 取极限
│
├── f ≥ 0（或恒号）
│     ├── 在病态点（∞ 或瑕点）处抓阶
│     ├── 找等价量 f ~ C/x^p 或 C/(x-a)^p
│     └── 对照标尺表看 p
│
└── f 变号
      ├── 先试 |f| ──► 绝对收敛？
      ├── 否 ──► Dirichlet / Abel 试条件收敛
      └── 振荡不消失 ──► 发散
```

| 常用结论                                    | 敛散性                                  |
| :-------------------------------------- | :----------------------------------- |
| $\int_1^{+\infty}\dfrac{dx}{x^p}$       | $p>1$ 收敛；$p\le1$ 发散                  |
| $\int_0^{1}\dfrac{dx}{x^p}$             | $p<1$ 收敛；$p\ge1$ 发散                  |
| $\int_2^{+\infty}\dfrac{dx}{x\ln^p x}$  | $p>1$ 收敛；$p\le1$ 发散                  |
| $\int_1^{+\infty}\dfrac{\sin x}{x^p}dx$ | $p>1$ 绝对收敛；$0<p\le1$ 条件收敛；$p\le0$ 发散 |
| $\int_0^{+\infty}e^{-ax}dx\ (a>0)$      | 收敛，值为 $\dfrac1a$                     |
| $\int_0^{+\infty}x^ne^{-x}dx$           | 收敛，值为 $n!$（Gamma 函数）                 |
![](assets/反常积分pro/IMG-20261231220445817.png)