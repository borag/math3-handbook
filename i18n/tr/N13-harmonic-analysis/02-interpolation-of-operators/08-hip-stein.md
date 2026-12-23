---
title: "$z$'ye bağlı operatörler"
source: content/N13-harmonic-analysis/02-interpolation-of-operators/08-hip-stein.md
source_hash: "1ef5158e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:hip-riesz-thorin teoreminin ispatında $f_z$ ve $h_z$ fonksiyonları $z$ ile birlikte hareket etti, $T$ etmedi. Stein, $T$'nin de $z$'ye analitik olarak bağlı olabileceğini gördü.

::: definition def:hip-analytic-family (Analitik aile) {lean="none: Mathlib has no families of operators on simple functions"}
$S$ şeridindeki her $z$ için $T_z$, $S(\mu)$'den, $Y$ üzerinde, ölçüsü sonlu olan her küme üzerinde integrallenebilir olan fonksiyonlara doğrusal bir dönüşüm olsun. Bütün $f \in S(\mu)$ ve $h \in S(\nu)$ için $H(z) = \int_Y (T_z f) \, h \, d\nu$ fonksiyonu $S$ üzerinde sürekli ve $S$'nin içinde holomorf ise ve $|H(z)| \le \exp( A e^{a |\operatorname{Im} z|} )$ ise $T_z$ dönüşümleri, büyümesi kabul edilebilir olan bir **analitik operatör ailesi** (analytic family of operators) oluşturur. $A \ge 0$ ve $0 \le a < \pi$ sabitleri $f$ ve $h$'ye bağlı olabilir.
:::

Büyüme koşulu @prop:hip-growth önermesininkidir.

::: theorem thm:hip-stein (Stein interpolasyon teoremi) {lean="none: Mathlib has no interpolation theorem for operators"}
$\nu$ $\sigma$-sonlu, $1 \le p_0, p_1, q_0, q_1 \le \infty$ ve $(T_z)$, büyümesi kabul edilebilir olan bir analitik aile olsun. Bir $c \ge 0$ bulunduğunu, bununla bütün $f \in S(\mu)$ ve $y \in \mathbb{R}$ için
$$ \lVert T_{iy} f \rVert_{q_0} \le M_0 \, e^{c|y|} \lVert f \rVert_{p_0} , \qquad \lVert T_{1 + iy} f \rVert_{q_1} \le M_1 \, e^{c|y|} \lVert f \rVert_{p_1} $$
olduğunu varsayın. O zaman $0 < \theta < 1$ ve @eq:hip-theta içindeki gibi $p, q$ için
$$ \lVert T_\theta f \rVert_q \le e^{c \sqrt{\theta (1 - \theta)}} \, M_0^{1-\theta} M_1^{\theta} \, \lVert f \rVert_p \qquad (f \in S(\mu)) . $$ {#eq:hip-stein}
:::

Yeni olan nokta, kenarlardaki $e^{c|y|}$ çarpanıdır (@fig:hip-strip). Onu, büyük $|y|$ için küçük olan ve $\theta$'daki değeri $1$ olan bir fonksiyonla kaldırırız.

::: figure fig:hip-strip {fig=n13-hip-strip width=0.8}
Stein teoreminin şeridi ve iki kenarındaki sınırlar. $e^{\kappa (z - \theta)^2}$ çarpanı $\theta$ noktasında $1$'dir ve gölgeleme, modülünün büyük $|y|$ için nasıl azaldığını gösterir.
:::

::: proof
$\lVert f \rVert_p = \lVert h \rVert_{q'} = 1$ olan $f \in S(\mu)$ ve $h \in S(\nu)$ olsun. $f_z$ ve $h_z$, @thm:hip-riesz-thorin teoreminin ispatındaki gibi, $p = \infty$ ise $f_z = f$ olsun. Şunu koyun:
$$ F(z) = \int_Y (T_z f_z) \, h_z \, d\nu = \sum_{k,l} |a_k|^{P(z)} |b_l|^{Q(z)} e^{i(\alpha_k + \beta_l)} \int_{B_l} T_z 1_{A_k} \, d\nu . $$
Her terim, sınırlı bir üstel fonksiyon ile tanımdaki bir fonksiyonun çarpımıdır. Demek ki $F$, $S$ üzerinde süreklidir, içinde holomorftur ve @eq:hip-growth koşulunu bir $A$ ve bir $a < \pi$ ile sağlar. İki kenarda Hölder eşitsizliği, önceki gibi, $|F(iy)| \le M_0 e^{c|y|}$ ve $|F(1 + iy)| \le M_1 e^{c|y|}$ verir.

$\kappa > 0$ ve $G(z) = F(z) \, e^{\kappa (z - \theta)^2}$ olsun. $z = x + iy$ için yeni çarpanın modülü $e^{\kappa (x - \theta)^2 - \kappa y^2} \le e^{\kappa}$'dır, dolayısıyla $G$ de büyüme koşulunu sağlar. $c|y| - \kappa y^2 \le \frac{c^2}{4\kappa}$ olduğundan
$$ |G(iy)| \le M_0 \, e^{\kappa \theta^2 + \frac{c^2}{4\kappa}} , \qquad |G(1 + iy)| \le M_1 \, e^{\kappa (1 - \theta)^2 + \frac{c^2}{4\kappa}} . $$
@prop:hip-growth ve $(1 - \theta) \theta^2 + \theta (1 - \theta)^2 = \theta (1 - \theta)$ gereğince
$$ |F(\theta)| = |G(\theta)| \le M_0^{1-\theta} M_1^\theta \, \exp\Big( \kappa \, \theta (1 - \theta) + \frac{c^2}{4\kappa} \Big) . $$
$c > 0$ için üs, $\kappa = \frac{c}{2 \sqrt{\theta(1 - \theta)}}$'da en küçüktür ve orada $c \sqrt{\theta (1 - \theta)}$'dır. $c = 0$ için $\kappa \to 0$ olsun. Şimdi $F(\theta) = \int (T_\theta f) h \, d\nu$'dür ve @lem:hip-converse, @eq:hip-stein eşitsizliğini verir.
:::

Bu, **Stein interpolasyon teoremi**dir (Stein interpolation theorem). Çarpan en çok $e^{c/2}$'dir.

::: example ex:hip-bessel (Bir çarpanın kuvvetleri)
$\mathbb{R}$ üzerinde $T_z f$, dönüşümü $(1 + \xi^2)^{-z} \hat f(\xi)$ olan fonksiyon olsun. $f, h \in S(\mu)$ için Plancherel teoremi $\int (T_z f) \overline{h} \, dx = \int (1 + \xi^2)^{-z} \hat f \, \overline{\hat h} \, d\xi$ verir. $z$'nin bu fonksiyonu $S$ üzerinde $\lVert f \rVert_2 \lVert h \rVert_2$ ile sınırlıdır, baskın yakınsaklık gereğince süreklidir ve Fubini teoremi ile @thm:cif-morera gereğince $S$'nin içinde holomorftur.

$\operatorname{Re} z = 0$ için çarpanın modülü $1$'dir, dolayısıyla $\lVert T_{iy} f \rVert_2 = \lVert f \rVert_2$'dir. $\operatorname{Re} z = 1$ için $T_{1+iy} f$ fonksiyonu, $f$'nin, modülü en çok $\int \frac{d\xi}{1 + \xi^2} = \pi$ olan bir fonksiyonla evrişimidir. Demek ki $\lVert T_{1+iy} f \rVert_\infty \le \pi \lVert f \rVert_1$'dir. $c = 0$ ile teorem, $\frac1p = \frac{1 + \theta}{2}$ için $\lVert T_\theta f \rVert_{p'} \le \pi^\theta \lVert f \rVert_p$ verir. $\theta = \frac12$ için $L^{4/3}$'ten $L^4$'e norm en çok $\sqrt\pi = 1.7725$'tir.
:::

::: check chk:hip-stein
1. $T$'nin $L^2$ üzerindeki normu $1$ olmak üzere $T_z = e^{z^2} T$ olsun. $c = 0$ ile en iyi $M_0$, $M_1$'i bulun ve $T_\theta$ için sınırı onun normuyla karşılaştırın.
2. $T_z = \exp(-i e^{\pi i z}) \, T$ ailesi teoremde neden kullanılamaz?
:::
