# PHAS0038 Electromagnetic Theory — Predicted (Mock) Paper 2025–26

> **说明 / Disclaimer.** 这是一份**学生自制的复习预测卷**，不是官方试题。它根据本课程现任出题老师在 **2023-24（他出的 Q1a–c、Q3）** 和 **2024-25（整卷）** 两份卷子里表现出的风格、顺序与高频考点，并参照 2013–2018 PHAS3201（同一风格传承）的题库仿照而成。目的是帮助针对性复习，**不保证命中**。

---

## 预测依据（为什么是这三道、这个顺序）

他的卷子稳定是 **3 道必做大题、3 小时**，且呈现固定的"三支柱"结构：

| 槽位 | 他的 2023-24 | 他的 2024-25 | → 2025-26 预测 |
|---|---|---|---|
| **Q1** | 静电：均匀带电球 高斯→E→V（+介质） | 辐射：磁偶极子/赫兹偶极子 + 坡印廷 | **静电/静磁（高斯→E→V + 介质）**（去年是辐射，今年"轮到"静电）|
| **Q2** | （那年这块是别的老师） | 介质中波传播 / 色散（等离子体、良导体、Drude） | **色散 / 介质中波传播**（他必考的一支柱）|
| **Q3（招牌）** | 相对论：平面波洛伦兹变换、α=√((1−β)/(1+β)) | 相对论：带电柱四矢量 jᵅ/aᵅ、场变换、∇×A | **相对论：平面波 + 四矢量 Kᵅ + 多普勒**（按"平面波↔带电源"交替，今年轮到平面波）|

**风格指纹**（每道都尽量体现）：题干极短直奔物理；大量"Show that"给目标结果；大量"explain / comment / physical significance"定性小问；一题两解互相验证；用 booklet 实数四矢量约定、沿 z boost。

> ⚠️ **两个主要替代可能**（也务必练）：
> 1. **Q1 可能是"偶极子辐射"**（像 24-25 Q1）。若如此，按 24-25 Q1 + 2014 Q8(d) 复习。
> 2. **Q3 可能是"带电源四矢量"**（像 24-25 Q3 / 2014 Q9）而非平面波。两类都练。

---

## 试卷正文

**Answer ALL THREE questions. Time allowed: THREE hours. A module materials booklet is attached at the end of the paper.**
The numbers in square brackets show the provisional allocation of maximum marks per part of question. Please clearly show and describe your full working. *[Part marks]*

---

### Question 1 — Electrostatics, dielectrics, fields and potentials

A solid sphere of radius $a$ carries a uniform **free** charge density $\rho$. It is surrounded by a concentric shell of linear, isotropic, homogeneous dielectric of relative permittivity $\epsilon_r$ ($\epsilon_r>1$), occupying $a \le r \le b$. The region $r>b$ is vacuum. The total free charge of the sphere is $Q=\tfrac{4}{3}\pi a^3 \rho$.

**(a)** Starting from $\nabla\cdot\mathbf D = \rho_f$, use the divergence theorem to prove that over any closed surface $S$,
$$\oint_S \mathbf D\cdot \mathbf n\, dS = Q_{f,\text{enc}}.$$
State clearly what $Q_{f,\text{enc}}$ represents. **[3]**

**(b)** Using the symmetry of the system, show that the field is everywhere radial, and find the electric field $\mathbf E$ in all three regions: $r<a$, $a<r<b$, and $r>b$. **[6]**

**(c)** Derive the electric potential $V(r)$ in all three regions. Your expressions must be continuous at $r=a$ and $r=b$, and satisfy $V(\infty)=0$. **[7]**

**(d)** Show that the bound (polarization) surface charge density on the **outer** boundary $r=b$ is
$$\sigma_b = \frac{(\epsilon_r-1)\,Q}{4\pi\,\epsilon_r\, b^2},$$
and find the **total** bound charge of the dielectric shell. Comment on the result. **[5]**

**(e)** Does the electric field in the region $r>b$ depend on the polarization charge that accumulates on the dielectric? Explain *why* or *why not*. **[3]**

**(f)** Show that the electrostatic energy stored in the vacuum region $r>b$ is $U = \dfrac{Q^2}{8\pi\epsilon_0 b}$. **[4]**

---

### Question 2 — Electromagnetic waves in media; dispersion

In this question we consider transverse electromagnetic plane waves propagating into a variety of media.

**(a)** The dispersion relation for a plasma is
$$k^2 = \frac{\omega^2}{c^2}\left(1-\frac{\omega_p^2}{\omega^2}\right).$$
Explain what happens to the wave for $\omega<\omega_p$ and for $\omega>\omega_p$, referring explicitly to the phase of the wave. **[4]**

**(b)** Show that for this plasma the product of the phase and group velocities is $v_p\,v_g = c^2$. **[4]**

**(c)** The dispersion relation for a conductor is
$$k^2 = \frac{\omega^2}{c^2}\left(1+\frac{i\sigma}{\epsilon\omega}\right).$$
Give the criterion for a "good" conductor, and show that for a good conductor
$$k = \sqrt{\frac{\mu\sigma\omega}{2}}\,(1+i).$$ **[4]**

**(d)** Hence show that the amplitude of the wave is attenuated as $e^{-z/\delta}$, where the skin depth is $\delta=\sqrt{\dfrac{2}{\mu\sigma\omega}}$, and define the skin depth physically. **[4]**

**(e)** Copper has conductivity $\sigma=5.9\times10^{7}\ \mathrm{S\,m^{-1}}$ and $\mu\approx\mu_0$. Estimate the skin depth at a frequency of $1\ \mathrm{GHz}$. **[3]**

**(f)** Now consider a dielectric with a resonant relative permittivity (with $\omega_0>0$)
$$\epsilon_r(\omega) = 1 + \frac{\omega_p^2}{\omega_0^2-\omega^2}.$$
Describe the value of $\epsilon_r$ and the behaviour of the phase velocity in each of the cases $\omega\to 0$, $\omega\to\infty$, and $\omega$ just below and just above $\omega_0$. Identify the frequency band in which the wave cannot propagate, and state what general type of material this models. **[6]**

---

### Question 3 — Special relativity and electromagnetism

A plane electromagnetic wave of angular frequency $\omega$ propagates along the $+z$ direction in a vacuum, in inertial frame $S$. Its electric field is
$$\mathbf E = E_0\cos(kz-\omega t)\,\hat{\mathbf x}.$$
A second inertial frame $S'$ moves with velocity $v$ along the $+z$ direction relative to $S$; the axes and origins coincide at $t=t'=0$. Let $\beta=v/c$ and $\gamma=1/\sqrt{1-\beta^2}$.

**(a)** Using one of Maxwell's equations, show that the magnetic field of the wave is
$$\mathbf B = \frac{E_0}{c}\cos(kz-\omega t)\,\hat{\mathbf y},$$
giving attention to both **direction** and **magnitude**. **[4]**

**(b)** Define the wave four-vector $K^\alpha=(k_x,k_y,k_z,\omega/c)$. Explain why the phase $(kz-\omega t)$ is a Lorentz invariant, and hence, by transforming $K^\alpha$ to frame $S'$, show that
$$\omega' = \gamma(\omega - v k), \qquad k' = \gamma\!\left(k-\frac{v\omega}{c^2}\right). $$ **[6]**

**(c)** Hence show that
$$\frac{\omega'}{\omega} = \sqrt{\frac{1-\beta}{1+\beta}} \equiv \alpha,$$
and find $k'/k$. **[4]**

**(d)** Using the field transformation equations, show that in $S'$
$$\mathbf E' = \alpha E_0\cos(k'z'-\omega' t')\,\hat{\mathbf x}, \qquad \mathbf B' = \alpha\frac{E_0}{c}\cos(k'z'-\omega' t')\,\hat{\mathbf y}.$$ **[6]**

**(e)** What is the phase velocity of the wave in $S'$? Comment on the physical significance of your result. **[3]**

**(f)** Show that the quantity $E^2-c^2B^2$ takes the same value in both $S$ and $S'$, and that it is zero for this wave. Explain what this implies about whether any inertial observer can transform the wave away (i.e. see only an electric field, or only a magnetic field). **[3]**

---
---

## 答案要点 / Key results (供自查)

**Q1**
- (b) $r<a:\ E=\dfrac{\rho r}{3\epsilon_0}$;  $a<r<b:\ E=\dfrac{Q}{4\pi\epsilon_0\epsilon_r r^2}$;  $r>b:\ E=\dfrac{Q}{4\pi\epsilon_0 r^2}$ (radial).
- (c) $r>b:\ V=\dfrac{Q}{4\pi\epsilon_0 r}$;  $a<r<b:\ V=\dfrac{Q}{4\pi\epsilon_0 b}+\dfrac{Q}{4\pi\epsilon_0\epsilon_r}\!\left(\dfrac1r-\dfrac1b\right)$;  $r<a:\ V=V(a)+\dfrac{\rho(a^2-r^2)}{6\epsilon_0}$.
- (d) Inner surface $\sigma_b(a)=-\dfrac{(\epsilon_r-1)Q}{4\pi\epsilon_r a^2}$; total bound charge $=0$（介质整体中性，束缚电荷内外抵消）。
- (e) 不依赖。$r>b$ 内净束缚电荷为零，由高斯定律外场只由总自由电荷 $Q$ 决定。
- (f) $U=\dfrac{Q^2}{8\pi\epsilon_0 b}$.

**Q2**
- (a) $\omega<\omega_p$: $k^2<0$，$k$ 虚 → 倏逝波、不传播（被反射），振幅指数衰减、无实相位传播。$\omega>\omega_p$: $k$ 实 → 传播，$v_p=c/\sqrt{1-\omega_p^2/\omega^2}>c$。
- (b) $v_p=\omega/k$, $v_g=d\omega/dk=kc^2/\omega$ → $v_pv_g=c^2$。
- (c) 良导体判据 $\sigma/(\epsilon\omega)\gg1$（传导电流 ≫ 位移电流）；$k^2\approx i\mu\sigma\omega$，取 $\sqrt{i}=(1+i)/\sqrt2$。
- (d) $k=(1+i)/\delta$；$e^{ikz}$ 含 $e^{-z/\delta}$；$\delta$ = 振幅衰减到 $1/e$ 的距离。
- (e) $\delta=\sqrt{2/(\mu_0\sigma\omega)}\approx 2.1\ \mu\mathrm{m}$（$\omega=2\pi\times10^9$）。
- (f) $\omega\to0:\ \epsilon_r=1+\omega_p^2/\omega_0^2>1$，$v_p<c$；$\omega\to\infty:\ \epsilon_r\to1^-$，$v_p\to c$；$\omega\to\omega_0^-:\ \epsilon_r\to+\infty$，$v_p\to0$；$\omega_0<\omega<\sqrt{\omega_0^2+\omega_p^2}:\ \epsilon_r<0$ → 倏逝、不传播（阻带）。模型 = 共振介质 / 束缚电子（Lorentz 振子），$\omega_0$ 附近为反常色散。

**Q3**
- (a) 由 $\nabla\times\mathbf E=-\partial\mathbf B/\partial t$ 得 $\mathbf B=(E_0/c)\cos(kz-\omega t)\hat{\mathbf y}$；$\mathbf E\times\mathbf B$ 沿 $+z$（传播方向）。
- (b) 相位 = 数波峰，所有观察者一致 → 不变；$K^\alpha$ 按四矢量沿 z 变换得 $\omega',k'$。
- (c) 真空 $\omega=ck$ 代入 → $\omega'=\omega\gamma(1-\beta)=\omega\sqrt{(1-\beta)/(1+\beta)}=\alpha\omega$；$k'/k=\alpha$。
- (d) 用 booklet 场变换（沿 z）$E_x'=\gamma(E_x-vB_y)$、$B_y'=\gamma(B_y-vE_x/c^2)$，代入得 $\mathbf E',\mathbf B'$ 各乘 $\alpha$。
- (e) $v_p'=\omega'/k'=c$。意义：光速在任何惯性系都是 $c$（相对性原理）。
- (f) $E^2-c^2B^2=0$ 在两系都成立（$E=cB$）；同时 $\mathbf E\cdot\mathbf B=0$。两不变量皆为零 → 无法 boost 到"只有 E"或"只有 B"的系，即电磁波不能被变换掉（null 场）。

---

## 复习对照表（每道对应哪些往年题练手）

| 预测题 | 老师原型 | 同风格旧卷（2013–2018）|
|---|---|---|
| **Q1 静电高斯→E→V+介质** | 23-24 Q1(a–d) | 2013 Q7、2014 Q5（介质束缚电荷）|
| **Q2 色散** | 24-25 Q2 | 2016-17 Q9、2014 Q10+Q7、2017-18 Q7 |
| **Q3 相对论平面波** | 23-24 Q3 | 2016-17 Q10(d,e)；带电源型则 2014 Q9、2013 Q10 |
| *(替代) Q1 偶极子辐射* | 24-25 Q1 | 2014 Q8(d)、2013 Q9(d) |

**冲刺优先级**：Q3（相对论，铁律）≥ Q2（色散，必考）> Q1（高斯→E→V，高概率）；外加把 24-25 Q1 偶极子辐射当 Q1 的替补练熟。
