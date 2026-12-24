---
title: Taşıma
source: content/P8-high-dimensional-probability/05-entropy-method/08-lsi-transport.md
source_hash: "2bea2086"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yoğunlaşma, dağılımların karşılaştırılmasından da çıkar. $S$, $S \times S$ üzerinde ölçülebilir olan bir $d$ metriğiyle donatılmış ölçülebilir bir uzay olsun. $S$ üzerindeki iki dağılım $\nu$ ve $\mu$'nün bir bağlaşımı, $S \times S$ üzerinde marjinalleri $\nu$ ve $\mu$ olan bir $\pi$ dağılımıdır. $\pi$'yi, $\nu$'nün kütlesini $\mu$'ye taşıyan bir plan olarak görürüz ve $d(x, y)$, bir birimi $x$'ten $y$'ye taşımanın maliyetidir. En küçük maliyet şudur:
$$ W_1(\nu, \mu) = \inf_\pi \int d(x, y) \, d\pi(x, y) . $$ {#eq:lsi-w1}
@fig:lsi-coupling en küçük maliyetli bir planı gösteriyor.

::: figure fig:lsi-coupling {fig=p8-lsi-coupling width=0.95 panels=2}
$1, \ldots, 5$ noktaları üzerinde, $d(x, y) = \lvert x - y \rvert$ ile iki dağılım. Sol: $\nu$'nün kütleleri (her çiftin sol sütunu) ve $\mu$'nün kütleleri (sağ sütun). Sağ: en küçük maliyetli, $W_1(\nu, \mu) = 0.75$ olan bir bağlaşım. $(x, y)$ noktasındaki diskin alanı, $x$'ten $y$'ye giden kütledir ve köşegen (ince çizgi) üzerindeki kütle yerinde kalır.
:::

::: proposition prop:lsi-transport-concentration (Taşıma maliyetinden yoğunlaşmaya) {lean="none: planned for finite sets only"}
$\mu$, $S$ üzerinde bir olasılık ölçüsü ve $v > 0$ olsun ve şu sağlansın:
$$ W_1(\nu, \mu)^2 \le 2v \, D(\nu \Vert \mu) \qquad \text{bütün olasılık ölçüleri için } \nu . $$ {#eq:lsi-transport}
$f$ ölçülebilir, $1$-Lipschitz ve $\mu$ için integrallenebilir olsun. O zaman $\lambda \in \mathbb{R}$ ve $t \ge 0$ için şunlar geçerlidir:
$$ \int e^{\lambda(f - \int f d\mu)} \, d\mu \le e^{\lambda^2 v/2} , \qquad \mu\Big( f \ge \int f \, d\mu + t \Big) \le e^{-t^2/(2v)} . $$ {#eq:lsi-transport-tail}
:::

@eq:lsi-transport gibi bir sınıra **taşıma maliyeti eşitsizliği** (transportation cost inequality) denir.

::: proof
$\lambda > 0$ olsun ve $f$ önce sınırlı olsun. Bir $\pi$ bağlaşımı için $\int f \, d\nu - \int f \, d\mu = \int (f(x) - f(y)) \, d\pi \le \int d \, d\pi$ olur. $\pi$ üzerinden infimum ve $2\sqrt{ab} \le a + b$ eşitsizliği şunu verir:
$$ \int f \, d\nu - \int f \, d\mu \le \sqrt{2v \, D(\nu \Vert \mu)} \le \frac{\lambda v}{2} + \frac{D(\nu \Vert \mu)}{\lambda} . $$
Böylece her $\nu$ için $\lambda \int f \, d\nu - D(\nu \Vert \mu) \le \lambda \int f \, d\mu + \frac{\lambda^2 v}{2}$ olur. @thm:lsi-variational gereğince sol tarafın supremumu $\log \int e^{\lambda f} d\mu$'dür. Bu, birinci sınırdır. Genel bir $f$ için, $1$-Lipschitz olan sınırlı $\max(\min(f, k), -k)$ fonksiyonlarını kullanın ve $k \to \infty$ alın; ortalamaları için baskın yakınsaklığı, üstel ortalamalar için Fatou lemmasını kullanın. $\lambda < 0$ için $-f$'yi kullanın. Kuyruk sınırı, $\lambda = t/v$ ile Chernoff sınırıdır.
:::

Sergey Bobkov ve Friedrich Götze, karşıtını tam ve ayrılabilir bir metrik uzayda ispatladı. @eq:lsi-transport-tail içindeki birinci sınırın bütün sınırlı $1$-Lipschitz $f$ fonksiyonları için geçerli olması, @eq:lsi-transport eşitsizliğini gerektirir [@bobkovgotze1999].

Katalin Marton çarpımlar için böyle eşitsizlikler ispatladı. Metrik, farklı olan koordinatları ağırlıklarla sayar.

::: theorem thm:lsi-marton (Marton eşitsizliği) {lean="none: not in Mathlib"}
$S_1, \ldots, S_n$, Borel kümeleriyle birlikte ayrılabilir metrik uzaylar, $\mu = \mu_1 \otimes \cdots \otimes \mu_n$ olasılık ölçülerinin bir çarpımı ve $c_1, \ldots, c_n > 0$ olsun. $d(x, y) = \sum c_i \mathbf{1}_{x_i \ne y_i}$ metriği ve çarpım üzerindeki her $\nu$ olasılık ölçüsü için şu geçerlidir:
$$ W_1(\nu, \mu)^2 \le \frac12 \sum_{i=1}^n c_i^2 \; D(\nu \Vert \mu) . $$ {#eq:lsi-marton}
:::

İspat, koordinatları birbiri ardına taşır. Her adımda kütlenin olabildiğince büyük bir kısmını olduğu yerde tutar ve Pinsker eşitsizliği geri kalanı sınırlar.

::: proof
*Bir koordinat.* $p \ge 0$, bir $\mu_i$ olasılık ölçüsü için bir yoğunluk olsun ve $a = \int (p - 1)^+ d\mu_i = \int (1 - p)^+ d\mu_i$ koyalım. O zaman $a = d_{TV}(p\mu_i, \mu_i)$ olur: $\{p > 1\}$ kümesi @eq:lsi-tv içinde $a$ değerini verir ve hiçbir küme daha fazlasını vermez. $a > 0$ ise $S_i \times S_i$ üzerinde bir dağılımı şöyle tanımlayalım:
$$ \pi_p(B) = \int \mathbf{1}_B(x, x) \min(p(x), 1) \, d\mu_i(x) + \frac1a \iint \mathbf{1}_B(x, y) (p(x) - 1)^+ (1 - p(y))^+ \, d\mu_i(x) \, d\mu_i(y) . $$
$a = 0$ için ikinci terimi atın. Birinci marjinalin yoğunluğu $\min(p, 1) + (p - 1)^+ = p$, ikincisinin yoğunluğu $\min(p, 1) + (1 - p)^+ = 1$'dir. $x \ne y$ olan kütle en çok $a$'dır.

*Bütün koordinatlar.* $D(\nu \Vert \mu) < \infty$ olsun, $h$, $\nu$'nün yoğunluğu olsun ve $h_k(x_1, \ldots, x_k)$, onun $\mu$ için öteki koordinatlar üzerinden ortalaması olsun. $0 < h_{k-1} < \infty$ olan yerde $p_k = h_k / h_{k-1}$, başka yerlerde $p_k = 1$ koyalım. $x_k$'nin bir fonksiyonu olarak bu, $\mu_k$ için bir yoğunluktur. $\nu$ altında $1$ olasılıkla $0 < h_{k-1} < \infty$ olur ve $p_k$, verilen $x_1, \ldots, x_{k-1}$ için $x_k$'nin $\nu$ altındaki dağılımının yoğunluğudur. Rastgele bir $(X, Y)$ çiftini adım adım kuralım: verilen $X_1, \ldots, X_{k-1}$ ve $Y_1, \ldots, Y_{k-1}$ için $(X_k, Y_k)$ çiftinin dağılımı $\pi_{p_k}$'dir. O zaman $X$'in dağılımı $\nu$'dür. $Y_k$'nin dağılımı her geçmiş için $\mu_k$'dir, bu yüzden $Y$'nin dağılımı $\mu$'dür. $D_k$, $p_k \mu_k$'nin $\mu_k$'ye göre göreli entropisi olsun; bu, $X_1, \ldots, X_{k-1}$'in bir fonksiyonudur. @thm:lsi-pinsker gereğince $\mathbb{P}(X_k \ne Y_k) \le \mathbb{E} \sqrt{D_k/2}$ olur ve Cauchy-Schwarz eşitsizliği şunu verir:
$$ \mathbb{E} \, d(X, Y) \le \sum_{k=1}^n c_k \, \mathbb{E} \sqrt{D_k/2} \le \Big( \sum_{k=1}^n c_k^2 \Big)^{1/2} \Big( \frac12 \sum_{k=1}^n \mathbb{E} D_k \Big)^{1/2} . $$
Son olarak $\log h(X) = \sum_k \log p_k(X_k)$ olur, çünkü $h_0 = 1$ ve $h_n = h$'dir. $k$ teriminin ortalaması $\mathbb{E} D_k$'dir, bu yüzden $\sum_k \mathbb{E} D_k = D(\nu \Vert \mu)$ olur.
:::

Sınırlı farkları $c_i$ olan bir fonksiyon, $d$ metriği için $1$-Lipschitz'dir. Böylece ayrılabilir $S_i$ metrik uzayları ve $c_i > 0$ için, @prop:lsi-transport-concentration $v = \frac14 \sum c_i^2$ ile @thm:lsi-bounded-differences sonucunu ikinci kez ispatlar. Bağlaşım, $X_k$'nin dağılımı geçmişle az değişiyorsa, bağımlı değişkenler için de işe yarar [@marton1996].

Öklid uzayları için uzaklığın karesi daha iyi bir maliyettir. $W_2(\nu, \mu)^2$, $\int \lvert x - y \rvert^2 d\pi$'nin $\pi$ bağlaşımları üzerinden infimumu olsun.

::: theorem thm:lsi-otto-villani (Otto ve Villani teoremi) {lean="none: not in Mathlib; the statement is quoted"}
$\mu$, $\mathbb{R}^n$ üzerinde ikinci momentleri sonlu ve yoğunluğu $e^{-V}$ olan bir olasılık ölçüsü olsun. $V$ iki kez sürekli türevlenebilir ve ikinci türevleri alttan sınırlı olsun. Bir yuvarın dışında $0$ olan bütün pürüzsüz $f$ fonksiyonları için $\operatorname{Ent}_\mu(f^2) \le 2v \int \lvert \nabla f \rvert^2 d\mu$ ise şu geçerlidir:
$$ W_2(\nu, \mu)^2 \le 2v \, D(\nu \Vert \mu) \qquad \text{bütün olasılık ölçüleri için } \nu . $$ {#eq:lsi-otto-villani}
:::

Teorem [@ottovillani2000] kaynağındandır. @thm:lsi-gauss gereğince standart Gauss dağılımı $\gamma^n$, @eq:lsi-otto-villani eşitsizliğini $v = 1$ ile sağlar. Michel Talagrand bu durumu daha önce ispatlamıştı [@talagrand1996c]. $W_1 \le W_2$ olduğundan, @prop:lsi-transport-concentration bu durumda @thm:lsi-herbst sonucunu yeniden verir.

::: check chk:lsi-transport
1. $x$ ve $y$ noktalarındaki iki nokta kütlesi için $W_1$'i hesaplayın.
2. Neden $W_1 \le W_2$'dir?
:::
