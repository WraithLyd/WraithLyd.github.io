---
search:
  exclude: true
unlisted: true
---

# 初三数学“教师回血速通手册”（浙教版·浙江中考标准）

<p class="nb-noindent" markdown>[← 速通目录](index.md) · **数学** · [科学·化学](chem.md) · [科学·物理](phys.md) · [科学·生物](bio.md) · [防超纲红线](boundary.md)</p>

> **适用对象**：具备理工科功底、需快速对齐**浙教版（九上+九下）**术语规范、初中辅助线套路与**浙江省中考统考（满分120分：10选30分 + 6填18分 + 8解答72分）**阅卷采分标准的辅导老师。

---

## 一、 二次函数（浙教版九上第 1 章）

### 1.1 三种解析式与适用场景速查表

| 解析式名称 | 标准形式（均要求 $a \neq 0$） | 适用已知条件 | 对称轴与顶点 |
| :--- | :--- | :--- | :--- |
| **一般式** | $y = ax^2 + bx + c$ | 已知抛物线上任意三点（尤其含纵截距 $(0, c)$ 时最快） | 对称轴：$x = -\dfrac{b}{2a}$<br>顶点：$\left(-\dfrac{b}{2a}, \dfrac{4ac - b^2}{4a}\right)$ |
| **顶点式** | $y = a(x - h)^2 + k$ | 已知**顶点** $(h, k)$、**对称轴** $x = h$ 或**函数最值** $k$ | 对称轴：$x = h$<br>顶点：$(h, k)$ |
| **交点式**<br>*(两根式)* | $y = a(x - x_1)(x - x_2)$ | 已知抛物线与 $x$ 轴两个交点 $(x_1, 0)$、$(x_2, 0)$ | 对称轴：$x = \dfrac{x_1 + x_2}{2}$<br>代入 $x = \dfrac{x_1+x_2}{2}$ 求纵坐标 |

> **易错提醒（中考阅卷扣分点）**：
>
> 1. 解答题若用**顶点式**或**交点式**求出解析式，题目未指定形式时，**最后一行务必展开合并为一般式 $y = ax^2 + bx + c$**（部分年份评分细则按一般式给结论分）。
> 2. **对称点秒杀对称轴（省去求 $a, b$）**：若抛物线上两点 $(x_A, y_A)$ 与 $(x_B, y_B)$ 满足 $x_A \neq x_B$ 且 $y_A = y_B$，大题可直接写：“$\because$ 点 $A, B$ 纵坐标相等，$\therefore$ 抛物线的对称轴为直线 $x = \dfrac{x_A + x_B}{2}$”。（注意：必须加**“直线”**二字，只写 $x=2$ 有时在填空题“对称轴是\_\_\_\_”会被挑刺，填“直线 $x=2$”最稳！）

---

### 1.2 系数 $a, b, c$ 与图象特征、平移规律

#### （1）系数符号与特殊代数式判定（选填高频）

* **$a$ 定开口大小与方向**：$a > 0$ 开口向上（有最小值）；$a < 0$ 开口向下（有最大值）；$|a|$ 越大开口越窄。
* **$a, b$ 联动定对称轴（口诀：“左同右异”）**：
    * 对称轴在 $y$ 轴左侧 $\iff -\dfrac{b}{2a} < 0 \iff ab > 0$（$a, b$ 同号）；
    * 对称轴在 $y$ 轴右侧 $\iff -\dfrac{b}{2a} > 0 \iff ab < 0$（$a, b$ 异号）；
    * 对称轴即为 $y$ 轴 $\iff b = 0$。

* **$c$ 定纵截距**：与 $y$ 轴交点为 $(0, c)$（过原点 $\iff c = 0$）。
* **$\Delta = b^2 - 4ac$ 定 $x$ 轴交点个数**：$\Delta > 0$（2个交点）；$\Delta = 0$（1个公共点/顶点在 $x$ 轴上）；$\Delta < 0$（无交点）。
* **特殊代数式赋值替换法**：
    * 看 $x = 1 \implies a + b + c$；看 $x = -1 \implies a - b + c$；
    * 看 $x = 2 \implies 4a + 2b + c$；看 $x = -2 \implies 4a - 2b + c$；
    * 若已知对称轴 $x = 1 \implies -\dfrac{b}{2a} = 1 \implies b = -2a$，立刻代入消去 $b$（如判断 $2a + b = 0$、$3a + c = a + b + c + 2a - b$ 等）。

#### （2）抛物线平移规律（严禁直接对一般式的 $x$ 硬套）

* **标准两步法**：① **先配方成顶点式** $y = a(x - h)^2 + k$；② **再对顶点 $(h, k)$ 平移**（或套口诀**“左加右减自变量，上加下减常数项”**）。
* **公式**：将 $y = a(x - h)^2 + k$ 向左平移 $m\ (m>0)$ 个单位、向下平移 $n\ (n>0)$ 个单位，得：

    $$y = a(x - h + m)^2 + k - n$$

---

### 1.3 含参区间最值与代数推理套路（浙江统考压轴核心）

设二次函数 $y = a(x - h)^2 + k$，自变量限制在闭区间 $x \in [m, n]$，记**区间中点**为 $x_{\text{中}} = \dfrac{m + n}{2}$。  
（以下以 **$a > 0$ 开口向上** 为例；若 $a < 0$，将“最小”与“最大”互换即可。）
{: .nb-noindent }

#### 套路 A：求“靠近顶点侧”的最值（$a > 0$ 求最小值 $y_{\min}$）——【三段论】
按对称轴 $x = h$ 在区间的 **左、中、右** 分类讨论：
{: .nb-noindent }

1. **当 $h < m$ 时**：在 $[m, n]$ 上 $y$ 随 $x$ 的增大而增大，$\therefore x = m$ 时，$y_{\min} = f(m)$；
2. **当 $m \le h \le n$ 时**：顶点落在区间内，$\therefore x = h$ 时，$y_{\min} = k$；
3. **当 $h > n$ 时**：在 $[m, n]$ 上 $y$ 随 $x$ 的增大而减小，$\therefore x = n$ 时，$y_{\min} = f(n)$。

#### 套路 B：求“远离顶点侧”的最值（$a > 0$ 求最大值 $y_{\max}$）——【区间中点一刀切】

* **底层逻辑（浙教版代数推理最常考）**：当 $a > 0$ 时，**点离对称轴水平距离越远，函数值越大**，即 $|x_1 - h| > |x_2 - h| \iff y_1 > y_2$。

1. **当 $h \le \dfrac{m + n}{2}$ 时**：右端点 $n$ 离对称轴更远（相等时两端同取最大），$\therefore x = n$ 时，$y_{\max} = f(n)$；
2. **当 $h > \dfrac{m + n}{2}$ 时**：左端点 $m$ 离对称轴更远，$\therefore x = m$ 时，$y_{\max} = f(m)$。

#### 套路 C：已知区间最值差 $y_{\max} - y_{\min} = d$ 求参数——【四段论】
把 $h$ 的数轴被 $m, \dfrac{m+n}{2}, n$ 三个分界点切为 **4 段**（同时锁定最大与最小）：
{: .nb-noindent }

1. $h < m$：$y_{\min} = f(m),\ y_{\max} = f(n)$；
2. $m \le h \le \dfrac{m+n}{2}$：$y_{\min} = k,\ y_{\max} = f(n)$；
3. $\dfrac{m+n}{2} < h \le n$：$y_{\min} = k,\ y_{\max} = f(m)$；
4. $h > n$：$y_{\min} = f(n),\ y_{\max} = f(m)$。

> **易错提醒**：每一段解出参数（如 $h$ 或 $a$）后，**必须回代检验是否满足该段的前提不等式**！漏检验多留废根必扣 2 分。

---

### 1.4 【实战母题 1】二次函数含参代数推理与区间最值（浙江中考压轴难度）

**【原题】**  
已知二次函数 $y = x^2 - 2mx + m^2 - 1$（$m$ 为常数）。  
（1）求证：不论 $m$ 取何值，该二次函数的图象与 $x$ 轴总有两个公共点；  
（2）已知点 $A(m - 2, y_1)$、$B(2m + 1, y_2)$ 在该函数图象上，若 $y_1 > y_2$，求 $m$ 的取值范围；  
（3）当 $-1 \le x \le 2$ 时，该函数的最大值与最小值之差为 $5$，求 $m$ 的值。
{: .nb-noindent }

**【初中标准满分解析】**  
**解：**  
（1）令 $y = 0$，得一元二次方程 $x^2 - 2mx + m^2 - 1 = 0$。
{: .nb-noindent }

$$\Delta = (-2m)^2 - 4 \times 1 \times (m^2 - 1) = 4m^2 - 4m^2 + 4 = 4 > 0$$

$\therefore$ 不论 $m$ 取何值，方程总有两个不相等的实数根，即该二次函数的图象与 $x$ 轴总有两个公共点。
{: .nb-noindent }

（2）将函数配方得顶点式：$y = (x - m)^2 - 1$。  
$\therefore$ 抛物线开口向上（$a = 1 > 0$），对称轴为直线 $x = m$，顶点坐标为 $(m, -1)$。  
$\because a = 1 > 0$，抛物线上的点离对称轴越远，对应的函数值越大。  
点 $A(m - 2, y_1)$ 到对称轴直线 $x = m$ 的距离为 $|(m - 2) - m| = 2$；  
点 $B(2m + 1, y_2)$ 到对称轴直线 $x = m$ 的距离为 $|(2m + 1) - m| = |m + 1|$。  
$\because y_1 > y_2$，  
$\therefore 2 > |m + 1|$，即 $-2 < m + 1 < 2$，  
解得 $-3 < m < 1$。  
*（注：初中若对绝对值不等式不熟，也可作差因式分解：$y_1 - y_2 = [(m-2-m)^2 - 1] - [(2m+1-m)^2 - 1] = 4 - (m+1)^2 > 0 \implies (m+3)(m-1) < 0$，但初中未正式学一元二次不等式，在草稿纸算出后卷面上写“点到对称轴距离关系”或分段讨论最符合浙教版评分标准！）*
{: .nb-noindent }

（3）区间为 $[-1, 2]$，区间中点为 $\dfrac{-1 + 2}{2} = \dfrac{1}{2}$，对称轴为直线 $x = m$。分四种情况讨论：
{: .nb-noindent }

* **① 当 $m < -1$ 时**：在 $-1 \le x \le 2$ 内，$y$ 随 $x$ 的增大而增大。  
    $y_{\min} = (-1 - m)^2 - 1 = m^2 + 2m$，$y_{\max} = (2 - m)^2 - 1 = m^2 - 4m + 3$。  
    由 $y_{\max} - y_{\min} = 5$，得 $(m^2 - 4m + 3) - (m^2 + 2m) = 5$，解得 $m = -\dfrac{1}{3}$。  
    $\because -\dfrac{1}{3} > -1$，不符合 $m < -1$，**舍去**。

* **② 当 $-1 \le m \le \dfrac{1}{2}$ 时**：  
    $x = m$ 时取最小值 $y_{\min} = -1$；$x = 2$ 离对称轴更远，取最大值 $y_{\max} = (2 - m)^2 - 1$。  
    由 $y_{\max} - y_{\min} = 5$，得 $[(2 - m)^2 - 1] - (-1) = 5$，即 $(2 - m)^2 = 5$，  
    解得 $m_1 = 2 - \sqrt{5}$，$m_2 = 2 + \sqrt{5}$（舍去）。  
    $\because 2 < \sqrt{5} < 3$，$\therefore -1 < 2 - \sqrt{5} < 0 \le \dfrac{1}{2}$，符合题意。

* **③ 当 $\dfrac{1}{2} < m \le 2$ 时**：  
    $x = m$ 时取最小值 $y_{\min} = -1$；$x = -1$ 离对称轴更远，取最大值 $y_{\max} = (-1 - m)^2 - 1$。  
    由 $y_{\max} - y_{\min} = 5$，得 $[(-1 - m)^2 - 1] - (-1) = 5$，即 $(m + 1)^2 = 5$，  
    解得 $m_3 = \sqrt{5} - 1$，$m_4 = -\sqrt{5} - 1$（舍去）。  
    $\because 2.2 < \sqrt{5} < 2.3$，$\therefore \dfrac{1}{2} < \sqrt{5} - 1 < 2$，符合题意。

* **④ 当 $m > 2$ 时**：在 $-1 \le x \le 2$ 内，$y$ 随 $x$ 的增大而减小。  
    $y_{\min} = m^2 - 4m + 3$，$y_{\max} = m^2 + 2m$。  
    由 $y_{\max} - y_{\min} = 5$，得 $(m^2 + 2m) - (m^2 - 4m + 3) = 5$，解得 $m = \dfrac{4}{3}$。  
    $\because \dfrac{4}{3} < 2$，不符合 $m > 2$，**舍去**。

综上所述，$m$ 的值为 $2 - \sqrt{5}$ 或 $\sqrt{5} - 1$。
{: .nb-noindent }

---

## 二、 圆与切线（浙教版九上第 3 章 + 九下第 2 章）

### 2.1 核心定理与计算公式速查

| 定理/模块 | 浙教版标准表述与核心公式 | 阅卷规范与高频“踩坑点” |
| :--- | :--- | :--- |
| **垂径定理**<br>及推论 | 垂直于弦的直径平分这条弦，并且平分弦所对的弧。<br>勾股核心式：$R^2 = d^2 + \left(\dfrac{a}{2}\right)^2$（$R$ 半径，$d$ 弦心距，$a$ 弦长） | **大坑**：推论“平分弦（**不是直径**）的直径垂直于弦”中，漏掉“不是直径”四个字必错（两条直径互相平分但不一定垂直）！ |
| **圆周角定理**<br>及推论 | 1. 一条弧所对的圆周角等于它所对圆心角的一半：$\angle_{\text{周}} = \dfrac{1}{2}\angle_{\text{心}}$。<br>2. 同弧或等弧所对的圆周角相等。<br>3. **半圆（或直径）所对的圆周角是直角；$90^\circ$ 的圆周角所对的弦是直径**。<br>4. **圆内接四边形的对角互补**（$\angle A + \angle C = 180^\circ$）。 | **无图多解坑**：已知半径 $R=2$、弦 $AB=2\sqrt{3}$，求弦 $AB$ 所对的圆周角 $\implies$ 圆心角 $120^\circ$，顶点在优弧上为 **$60^\circ$**，在劣弧上为 **$120^\circ$**！无图必有两个解！ |
| **切线的性质**<br>与**判定** | **性质**：圆的切线垂直于经过切点的半径。<br>**判定定理**：经过半径的外端并且垂直于这条半径的直线是圆的切线。 | **弦切角定理课标已删**！不能直接写“由弦切角定理得 $\angle PAB = \angle C$”，必须连过切点的直径作 $90^\circ$ 互余导角证出！ |
| **切线长与**<br>**内切圆** | 1. 圆外一点引圆的两条切线，切线长相等，这点与圆心连线平分两切线夹角。<br>2. 三角形面积与内切圆半径：$S_{\triangle} = \dfrac{1}{2}(a + b + c)r$。<br>3. 直角三角形内切圆半径：$r = \dfrac{a + b - c}{2}$（$c$ 为斜边）。 | 切线长定理在 2022 课标中标 `*`（选学）。解答题建议连两条半径，用 $\mathrm{Rt}\triangle PAO \cong \mathrm{Rt}\triangle PBO\ (\mathrm{HL})$ 写两行证出，零扣分风险！ |
| **弧长、扇形**<br>**与圆锥** | 弧长：$l = \dfrac{n\pi R}{180}$<br>扇形面积：$S_{\text{扇}} = \dfrac{n\pi R^2}{360} = \dfrac{1}{2}lR$<br>圆锥（底面半径 $r$，母线 $l$）：$S_{\text{侧}} = \pi r l$，展开圆心角 $n^\circ = \dfrac{r}{l} \times 360^\circ$ | 区分圆锥的**高 $h$** 与**母线 $l$**：$l^2 = r^2 + h^2$！求弓形（阴影）面积口诀：**割补法**（$S_{\text{扇形}} \pm S_{\triangle}$）。 |

---

### 2.2 圆中最常用的 5 种辅助线构造口诀

1. **【口诀一】见弦作垂线（弦心距），连半径构勾股**
    * 只要题目给弦长、求半径或圆心到弦距离，立刻过圆心作 `OH ⊥ AB`，连 `OA`，锁定 $\mathrm{Rt}\triangle OAH$。

2. **【口诀二】见直径，找圆周，立得直角 $90^\circ$**
    * 看到“$AB$ 是 $\odot O$ 的直径”，第一反应在圆上找点 $C$ 连接 $AC, BC$，标出 $\angle ACB = 90^\circ$（常结合等腰三角形“三线合一”或三角函数）。

3. **【口诀三】证切线，分有无：有交点“连半径、证垂直”；无交点“作垂直、证半径”**
    * **有明确公共点 $T$**：连接 $OT$，证 $\angle OTP = 90^\circ$。高频证垂直三招：① **角平分线+等腰导平行**（$OA=OT \implies \angle 1 = \angle 2$，结合角平分线得 $OT \parallel AC \implies OT \perp PT$）；② **互余导角**（$\angle 1 + \angle 2 = 90^\circ$）；③ **全等转直角**。
    * **无明确公共点**（如证某条直线与圆相切）：过圆心 $O$ 作 $OH \perp l$ 于 $H$，通过角平分线性质或面积法证 $OH = R$。

4. **【口诀四】见切线，连切点，半径切线成直角（兼破“弦切角”）**
    * 已知 $PA$ 切 $\odot O$ 于 $A$，立刻连 $OA$ 得 $\angle OAP = 90^\circ$。若需导角（替代已删的弦切角定理），**延长 $AO$ 交 $\odot O$ 于 $D$，连 $BD$**，则 $\angle PAB + \angle BAD = 90^\circ$，且 $\angle D + \angle BAD = 90^\circ \implies \angle PAB = \angle D = \angle C$！

5. **【口诀五】求圆中三角函数，“同弧转移”进直角**
    * 要求圆周角 $\sin \angle C$，而 $\angle C$ 不在直角三角形里 $\implies$ **作直径 $AD$，连 $BD$**，利用同弧所对圆周角 $\angle C = \angle D$，在 $\mathrm{Rt}\triangle ABD$ 中直接算 $\sin \angle D = \dfrac{AB}{AD}$！

---

### 2.3 【实战母题 2】切线证明与圆中三角函数/相似综合（杭州中考第 21/22 题母题）

**【原题】**  
如图，$AB$ 为 $\odot O$ 的直径，$C$ 为 $\odot O$ 上一点，$AD$ 和过点 $C$ 的切线互相垂直，垂足为 $D$，$AD$ 交 $\odot O$ 于点 $E$。  
（1）求证：$AC$ 平分 $\angle DAB$；  
（2）若 $\odot O$ 的半径为 $5$，$\sin \angle DAC = \dfrac{3}{5}$，求 $CD$ 和 $AE$ 的长。
{: .nb-noindent }

```text
          D
         /|
        E |
       /  |______ C (切点)
      /  / \    /
     /  /   \  /
    A--/-----O--------B (直径)
```

**【初中标准满分解析】**  
**（1）证明：** 连接 $OC$。  
$\because CD$ 是 $\odot O$ 的切线，$C$ 为切点，  
$\therefore OC \perp CD$（圆的切线垂直于经过切点的半径）。  
又 $\because AD \perp CD$，  
$\therefore OC \parallel AD$，  
$\therefore \angle OCA = \angle DAC$。  
$\because OA = OC$，  
$\therefore \angle OCA = \angle OAC$，  
$\therefore \angle DAC = \angle OAC$，即 $AC$ 平分 $\angle DAB$。
{: .nb-noindent }

**（2）解：** 连接 $BC$，过点 $O$ 作 $OH \perp AE$ 于点 $H$。  
$\because AB$ 为 $\odot O$ 的直径，$\odot O$ 的半径为 $5$，  
$\therefore AB = 10$，$\angle ACB = 90^\circ$。  
由（1）知 $\angle CAB = \angle DAC$，  
$\therefore \sin \angle CAB = \sin \angle DAC = \dfrac{3}{5}$。  
在 $\mathrm{Rt}\triangle ABC$ 中，$BC = AB \cdot \sin \angle CAB = 10 \times \dfrac{3}{5} = 6$，  
由勾股定理得 $AC = \sqrt{AB^2 - BC^2} = \sqrt{10^2 - 6^2} = 8$。  
在 $\mathrm{Rt}\triangle ADC$ 中，$\angle ADC = 90^\circ$，  
$\therefore CD = AC \cdot \sin \angle DAC = 8 \times \dfrac{3}{5} = \dfrac{24}{5}$。
{: .nb-noindent }

又 $\because OH \perp AE$，$CD \perp AE$，$OC \perp CD$，  
$\therefore \angle OHD = \angle HDC = \angle OCD = 90^\circ$，  
$\therefore$ 四边形 $OHDC$ 是矩形，  
$\therefore OH = CD = \dfrac{24}{5}$。  
在 $\mathrm{Rt}\triangle OAH$ 中，$AH = \sqrt{OA^2 - OH^2} = \sqrt{5^2 - \left(\dfrac{24}{5}\right)^2} = \dfrac{7}{5}$。  
$\because OH \perp AE$，$OH$ 过圆心 $O$，  
$\therefore AE = 2AH = \dfrac{14}{5}$（垂径定理）。
{: .nb-noindent }

---

## 三、 相似三角形与解直角三角形（浙教版九上第 4 章 + 九下第 1 章）

### 3.1 相似三角形判定定理（浙教版规范写法）

1. **预备定理**：平行于三角形一边的直线和其他两边（或两边的延长线）相交，所构成的三角形与原三角形相似。（卷面直接写：`∵ DE ∥ BC，∴ △ADE ∽ △ABC`）
2. **AA 判定（占中考 75% 以上）**：有两个角对应相等的两个三角形相似。
3. **SAS 判定**：两边对应成比例，且**夹角**相等的两个三角形相似。
4. **SSS 判定**：三边对应成比例的两个三角形相似。

* **性质提醒**：相似比为 $k$ $\implies$ 对应高、中线、角平分线、**周长之比等于 $k$**；**面积之比等于 $k^2$**！（大坑：面积比忘平方是填空题头号杀手！）

---

### 3.2 四大核心相似模型图解与比例式写法

#### 模型 1：A 字型（正 A 字 & 反 A 字/斜交型）
```text
      【正 A 字：DE ∥ BC】               【反 A 字：∠ADE = ∠C】
              A                                   A
             / \                                 / \
            D---E                               D   \
           /     \                             /  \  E
          B-------C                           B-----C
```

* **正 A 字**：$DE \parallel BC \implies \triangle ADE \sim \triangle ABC \implies \dfrac{AD}{AB} = \dfrac{AE}{AC} = \dfrac{DE}{BC}$。（注意：若只用平行线分线段成比例求左右腰，可写 $\dfrac{AD}{DB} = \dfrac{AE}{EC}$；但**只要涉及底边 $\dfrac{DE}{BC}$，绝不能写 $\dfrac{AD}{DB}$，必须是 $\dfrac{AD}{AB}$**！）
* **反 A 字**：$\angle A$ 公共 + $\angle ADE = \angle C \implies \triangle ADE \sim \triangle ACB \implies \dfrac{AD}{AC} = \dfrac{AE}{AB} = \dfrac{DE}{CB}$。

#### 模型 2：8 字型（平行沙漏型 & 斜交蝴蝶型）
```text
      【平行 8 字：AB ∥ CD】             【斜交蝴蝶型：∠A = ∠D】
          A-------B                           A       B
           \     /                             \     /
            \   /                               \   /
              O                                   O
            /   \                               /   \
           /     \                             C     \
          C-------D                                   D
```

* **平行 8 字**：$AB \parallel CD \implies \triangle AOB \sim \triangle DOC \implies \dfrac{OA}{OD} = \dfrac{OB}{OC} = \dfrac{AB}{DC}$。
* **斜交蝴蝶型**：对顶角 $\angle AOB = \angle DOC$，再配一组 $\angle A = \angle D$（常由**同弧所对圆周角相等**提供！）$\implies \triangle AOB \sim \triangle DOC$。
* **逆向构造（蝴蝶翅膀）**：若已知无平行的共顶角两边成比例 $\dfrac{OA}{OD} = \dfrac{OB}{OC}$，连 $AC, BD$ 可证 $\triangle AOC \sim \triangle DOB$（SAS）！

#### 模型 3：母子型（共角共边型 & 双垂直“射影”型）
```text
      【一般母子型：∠ACD = ∠B】         【双垂直母子型：∠ACB=90°, CD⊥AB】
              A                                   C
             /|\                                 /|\
            / | \                               / | \
           B--D--C                             A--D--B
         (看 △ACD 与 △ABC)                (△ACD ∽ △ABC ∽ △CBD)
```

* **一般母子型**：公共角 $\angle A$ + $\angle ACD = \angle B \implies \triangle ACD \sim \triangle ABC \implies \dfrac{AC}{AB} = \dfrac{AD}{AC} \implies \mathbf{AC^2 = AD \cdot AB}$（共边平方等于短乘长！）。
* **双垂直母子型**：$\angle ACB = 90^\circ, CD \perp AB \implies$ 三个直角三角形两两相似，核心乘积式：

    $$AC^2 = AD \cdot AB, \quad BC^2 = BD \cdot BA, \quad CD^2 = AD \cdot BD$$

    *(外加等面积公式：$AC \cdot BC = AB \cdot CD$)*

> **防扣分铁律**：**“射影定理”不在初中课标直接定理目录内**！选填直接秒杀；**解答题必须老老实实写 3 行 AA 相似证明**（如：$\because \angle A = \angle A, \angle ADC = \angle ACB = 90^\circ, \therefore \triangle ACD \sim \triangle ABC, \therefore \frac{AC}{AB} = \frac{AD}{AC}$，即 $AC^2 = AD \cdot AB$），直接写“由射影定理得”会被扣 2 分过程分！

#### 模型 4：一线三等角（K 字型——一线三垂直 & 一般等角 $\alpha$）
```text
【一线三垂直（矩形/正方形/坐标系高频）】      【一般一线三等角：∠B = ∠ACE = ∠E = α】
 A                       D                     A                 D
 |\                     /|                    / \               / \
 | \                   / |                   /   \             /   \
 |  \                 /  |                  /     \           /     \
 |90°\      90°      /90°|                 / α     \   α     /     α \
 B----C-------------E                    B---------C-------E---------
```

* **识别特征**：一条直线上依次有三个点，三个相等的角（$90^\circ$、$60^\circ$、$45^\circ$ 或任意等角 $\alpha$）顶点都在这条直线上（其中中间那个角的两边向两侧张开）。
* **万能导角三行模板（利用三角形外角定理）**：

    $$\because \angle ACE + \angle ECD = \angle B + \angle BAC \quad (\text{同为 }\angle ADC\text{ 或平角 }180^\circ - \angle ACB)$$

    $$\text{更标准写法：}\because \angle AEC\text{ 侧平角 } \angle ACB + \angle ACE + \angle DCE = 180^\circ,\quad \angle B + \angle BAC + \angle ACB = 180^\circ,$$

    $$\text{又 }\because \angle B = \angle ACE,\quad \therefore \angle BAC = \angle DCE \implies \triangle ABC \sim \triangle CDE \implies \dfrac{AB}{CD} = \dfrac{BC}{DE} = \dfrac{AC}{CE}$$

* **坐标系“K 字全等”特例**：在平面直角坐标系中遇到**等腰直角三角形（$90^\circ$ 旋转）或正方形**，过直角顶点作水平/铅垂线构造**一线三垂直全等**，可直接写出旋转后点的坐标！（初中替代复数旋转/旋转矩阵的神器！）

---

### 3.3 解直角三角形与特殊角三角函数值表（浙教版九下第 1 章）

* **定义**（在 $\mathrm{Rt}\triangle ABC$ 中，$\angle C = 90^\circ$）：

    $$\sin A = \dfrac{\angle A\text{的对边}}{\text{斜边}} = \dfrac{a}{c}, \quad \cos A = \dfrac{\angle A\text{的邻边}}{\text{斜边}} = \dfrac{b}{c}, \quad \tan A = \dfrac{\angle A\text{的对边}}{\angle A\text{的邻边}} = \dfrac{a}{b}$$

    _(注：浙教版**不学余切 $\cot$**，也**不学正割/余割**！)_

| 锐角 $\alpha$ | $30^\circ$ | $45^\circ$ | $60^\circ$ | 锐角增减性<br>（$0^\circ < \alpha < 90^\circ$） |
| :--- | :---: | :---: | :---: | :--- |
| **$\sin\alpha$** | $\dfrac{1}{2}$ | $\dfrac{\sqrt{2}}{2}$ | $\dfrac{\sqrt{3}}{2}$ | 随 $\alpha$ 增大而**增大**（$0 < \sin\alpha < 1$） |
| **$\cos\alpha$** | $\dfrac{\sqrt{3}}{2}$ | $\dfrac{\sqrt{2}}{2}$ | $\dfrac{1}{2}$ | 随 $\alpha$ 增大而**减小**（$0 < \cos\alpha < 1$） |
| **$\tan\alpha$** | $\dfrac{\sqrt{3}}{3}$ | $1$ | $\sqrt{3}$ | 随 $\alpha$ 增大而**增大**（$\tan\alpha > 0$） |

* **应用题三大高频概念避坑**：
    1. **仰角、俯角**：视线与**水平线**所成的锐角（千万别标在视线与铅垂线之间！）。
    2. **坡度（坡比）$i$**：斜坡的**铅直高度 $h$ 与水平宽度 $l$ 之比**，即 $i = \dfrac{h}{l} = \tan\alpha$（通常写成 $1 : m$ 的形式）。**大坑**：给“坡度 $i = 1:\sqrt{3}$，斜坡路面长 $20\ \mathrm{m}$”，斜坡长是**斜边**，不是水平宽度 $l$！
    3. **见非直角三角形求边角（$30^\circ, 45^\circ, 60^\circ, 120^\circ, 135^\circ$）**：**严禁用正弦定理/余弦定理**！统一**作高构造双直角三角形**（“保留特殊角，劈开非特殊角”），设高为 $x$ 列方程求解！

---

### 3.4 【实战母题 3】一线三等角（K 字型）与折叠几何综合（浙江中考经典题）

**【原题】**  
如图，在等边 $\triangle ABC$ 中，边长为 $6$，点 $D$ 是 $BC$ 边上一点，且 $BD = 2$。将 $\triangle ABC$ 折叠，使点 $A$ 落在 $BC$ 边上的点 $D$ 处，折痕分别交 $AB, AC$ 于点 $E, F$。  
（1）求证：$\triangle BDE \sim \triangle CFD$；  
（2）求 $\dfrac{BE}{CF}$ 的值及线段 $BE$ 的长。
{: .nb-noindent }

```text
              A
             / \
            E---F  (折痕)
           / \ / \
          B---D---C
         (BD=2, DC=4)
```

**【初中标准满分解析】**  
**（1）证明：**  
$\because \triangle ABC$ 是等边三角形，  
$\therefore \angle A = \angle B = \angle C = 60^\circ$。  
由折叠的性质可知，$\angle EDF = \angle A = 60^\circ$。  
在 $\triangle BDE$ 中，$\angle B + \angle BED = 180^\circ - \angle BDE = 120^\circ$；  
又 $\because B, D, C$ 三点共线，$\angle EDF = 60^\circ$，  
$\therefore \angle BDE + \angle CDF = 180^\circ - \angle EDF = 120^\circ$。  
$\because \angle B = 60^\circ$，即 $\angle BED + \angle BDE = 120^\circ$，  
$\therefore \angle BED = \angle CDF$。  
在 $\triangle BDE$ 和 $\triangle CFD$ 中，
{: .nb-noindent }

$$\because \begin{cases} \angle B = \angle C = 60^\circ \\ \angle BED = \angle CDF \end{cases}$$

$\therefore \triangle BDE \sim \triangle CFD$。
{: .nb-noindent }

**（2）解：**  
$\because BC = AB = AC = 6$，$BD = 2$，  
$\therefore CD = BC - BD = 6 - 2 = 4$。  
设 $BE = x$，则 $AE = 6 - x$。  
由折叠的性质得 $DE = AE = 6 - x$。  
在 $\triangle BDE$ 中，过点 $E$ 作 $EH \perp BC$ 于点 $H$。（*注：无余弦定理时的初中标准作高法！*）  
在 $\mathrm{Rt}\triangle BEH$ 中，$\angle B = 60^\circ$，  
$\therefore BH = BE \cdot \cos 60^\circ = \dfrac{1}{2}x$，$EH = BE \cdot \sin 60^\circ = \dfrac{\sqrt{3}}{2}x$。  
则 $DH = |BD - BH| = \left|2 - \dfrac{1}{2}x\right|$。  
在 $\mathrm{Rt}\triangle EDH$ 中，由勾股定理得 $EH^2 + DH^2 = DE^2$，即：
{: .nb-noindent }

$$\left(\dfrac{\sqrt{3}}{2}x\right)^2 + \left(2 - \dfrac{1}{2}x\right)^2 = (6 - x)^2$$

化简得：$\dfrac{3}{4}x^2 + 4 - 2x + \dfrac{1}{4}x^2 = 36 - 12x + x^2$，  
整理得：$10x = 32$，解得 $x = \dfrac{16}{5}$，即 $BE = \dfrac{16}{5}$。  
则 $DE = 6 - \dfrac{16}{5} = \dfrac{14}{5}$。  
由（1）知 $\triangle BDE \sim \triangle CFD$，  
$\therefore \dfrac{BE}{CD} = \dfrac{BD}{CF} = \dfrac{DE}{FD}$，其相似比为 $k = \dfrac{BE}{CD} = \dfrac{\frac{16}{5}}{4} = \dfrac{4}{5}$。  
$\therefore CF = \dfrac{BD}{k} = 2 \div \dfrac{4}{5} = \dfrac{5}{2}$，  
$\therefore \dfrac{BE}{CF} = \dfrac{\frac{16}{5}}{\frac{5}{2}} = \dfrac{32}{25}$。  
*（注：也可由相似周长比 $\dfrac{C_{\triangle BDE}}{C_{\triangle CFD}} = \dfrac{BE + DE + BD}{CF + DF + CD} = \dfrac{AB + BD}{AC + CD}$ 选填秒杀：$C_{\triangle BDE} = (BE + AE) + BD = 6 + 2 = 8$，$C_{\triangle CFD} = (CF + AF) + CD = 6 + 4 = 10$，$\therefore$ 相似比 $k = \dfrac{8}{10} = \dfrac{4}{5}$！直接得 $\dfrac{BE}{CD} = \dfrac{4}{5} \implies BE = \dfrac{16}{5}$，连勾股都省了！这就是初中相似周长转化神技！）*
{: .nb-noindent }

---

<p class="nb-noindent" markdown>[← 速通目录](index.md) · **数学** · [科学·化学](chem.md) · [科学·物理](phys.md) · [科学·生物](bio.md) · [防超纲红线](boundary.md)</p>
