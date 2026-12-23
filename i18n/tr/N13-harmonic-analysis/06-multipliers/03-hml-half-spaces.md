---
title: "Yarı doğrular ve çokgenler"
source: content/N13-harmonic-analysis/06-multipliers/03-hml-half-spaces.md
source_hash: "b0e788dd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hilbert dönüşümünün sembolü $-i \operatorname{sgn} \xi$'dir. Demek ki $\frac12 (I + iH)$'nin sembolü $\frac12 (1 + \operatorname{sgn} \xi)$'dir ve bu, $\xi > 0$ için $1$, $\xi < 0$ için $0$'dır (@ex:hht-half-line). Kurallar bu kesimi her yöndeki her yere taşır ve kesimlerin çarpımları çokgenleri verir.

::: proposition prop:hml-polygon (Yarı uzaylar, aralıklar, çokgenler) {lean="none: new; Mathlib has no bound for the Hilbert transform on Lp"}
$1 < p < \infty$ olsun ve $N_p$, $H$'nin $L^p(\mathbb{R})$ üzerindeki normu olsun.

1. $a \in \mathbb{R}^n$, $a \ne 0$ ve $r \in \mathbb{R}$ olan bir $\{\xi : a \cdot \xi > r\}$ yarı uzayının gösterge fonksiyonunun $\mathcal{M}_p(\mathbb{R}^n)$'deki normu en çok $\frac12 (1 + N_p)$'dir.
2. Sınırlı bir aralığın gösterge fonksiyonunun $\mathcal{M}_p(\mathbb{R})$'deki normu en çok $N_p$'dir. $\mathbb{R}^n$'de kenarları eksenlere paralel bir kutu için norm en çok $N_p^n$'dir.
3. $k$ yarı uzayın kesişimi olan bir kümenin gösterge fonksiyonunun normu en çok $\big( \frac12 (1 + N_p) \big)^k$'dir.

Kümelerin sınır noktaları onlara ait olabilir de olmayabilir de.
:::

::: proof
Kümelerin sınırlarının ölçüsü $0$'dır ve bu, son iddiayı ispatlar.

*Madde 1.* $L\xi$'nin birinci koordinatı $a \cdot \xi$ olacak biçimde tersinir bir $L$ matrisi vardır. Demek ki sembol, $m(\eta) = 1_{(0, \infty)}(\eta_1)$ ile $m(L\xi - (r, 0, \dots, 0))$'dır. @prop:hml-rules önermesinin 4. kuralı gereğince normu, doğru üzerindeki $1_{(0, \infty)}$'unkinden büyük değildir. $\frac12 (I + iH)$ operatörünün normu en çok $\frac12 (1 + N_p)$'dir.

*Madde 2.* $c \in \mathbb{R}$ için $M_c H M_{-c}$ operatörünün sembolü $-i \operatorname{sgn}(\xi - c)$, normu $N_p$'dir. Uç noktaları $c < d$ olan bir aralık için hemen her yerde
$$ 1_{(c, d)}(\xi) = \tfrac12 \big( \operatorname{sgn}(\xi - c) - \operatorname{sgn}(\xi - d) \big) , \qquad T_{1_{(c, d)}} = \tfrac i2 \big( M_c H M_{-c} - M_d H M_{-d} \big) . $$ {#eq:hml-interval}
Üçgen eşitsizliği $\frac12 (N_p + N_p) = N_p$ verir. Bir kutunun gösterge fonksiyonu, birer koordinata bağlı $n$ fonksiyonun çarpımıdır, dolayısıyla kural 1 ve 4 $N_p^n$ verir.

*Madde 3.* Gösterge fonksiyonu, 1. maddedeki gibi $k$ gösterge fonksiyonunun çarpımıdır. Kural 1'i kullanın.
:::

Bulunan sınırlar aralığın uzunluğuna ya da yerine, çokgenin de büyüklüğüne ve biçimine bağlı değildir. @fig:hml-polygon, sınırı $\big( \frac12 (1 + N_p) \big)^6$ olan bir altıgeni gösteriyor.

::: figure fig:hml-polygon {fig=n13-hml-polygon width=0.75}
Solda: tek bir yarı düzlemdeki frekanslar. Bu kesimin $\mathcal{M}_p$'deki normu en çok $\frac12 (1 + N_p)$'dir. Sağda: bir altıgen altı yarı düzlemin kesişimidir, dolayısıyla sembolü altı kesimin çarpımıdır.
:::

::: pitfall
Kenar sayısı ise işe karışır. $k$ kenarlı düzgün çokgenler $k \to \infty$ iken bir diske yaklaşır, ama $p \ne 2$ için $N_p > 1$'dir ve 3. maddenin sınırı sonsuza gider. Demek ki kural 5 disk için hiçbir şey vermez.
:::

Doğru üzerinde kesimleri çarpmak yerine toplayabiliriz. $\mathbb{R}$ üzerindeki bir $m$ fonksiyonu için $V(m)$, gerçek sayıların bütün sonlu $t_0 < \dots < t_N$ listeleri üzerinden $\sum_{i=1}^N |m(t_i) - m(t_{i-1})|$'in en küçük üst sınırı olsun. $V(m) < \infty$ ise $m(-\infty)$ ve $m(\infty)$ limitleri vardır. Bu durumda $m$'nin gerçek ve sanal kısımları her aralıkta @def:bv-bounded-variation anlamında sınırlı değişimlidir. @thm:bv-jordan gereğince bunlar monoton fonksiyonların farklarıdır, dolayısıyla $m$ sayılabilir bir kümenin dışında süreklidir.

::: proposition prop:hml-bounded-variation (Sınırlı değişim) {lean="none: new; Mathlib has no bound for the Hilbert transform on Lp"}
$1 < p < \infty$ olsun ve $m$, $\mathbb{R}$ üzerinde $V(m) < \infty$ olan bir fonksiyon olsun. O zaman
$$ \lVert m \rVert_{\mathcal{M}_p} \le \tfrac12 \, |m(-\infty) + m(\infty)| + \tfrac12 \, N_p \, V(m) . $$ {#eq:hml-bounded-variation}
:::

::: proof
$k \ge 1$ için, $|i| \le 4^k$ iken $t_i = i 2^{-k}$ olsun. $m_k$, ilk noktanın solunda $m(-\infty)$, $[t_i, t_{i+1})$ üzerinde $m(t_i)$ ve son noktanın sağında, bu nokta da içinde olmak üzere, $m(\infty)$ olsun. $m$, $\xi$'de sürekliyse $m_k(\xi) \to m(\xi)$'dir. Öteki $\xi$'ler sayılabilir çokluktadır. Demek ki hemen her yerde $m_k \to m$'dir ve $m$'nin sıçrama noktalarındaki değerlerinin bir rolü yoktur.

$\delta_i$, $m_k$'nin $t_i$'deki sıçraması olsun. O zaman $\sum_i |\delta_i| \le V(m)$ ve $\sum_i \delta_i = m(\infty) - m(-\infty)$'dur. Hemen her yerde $1_{[t, \infty)}(\xi) = \frac12 + \frac12 \operatorname{sgn}(\xi - t)$'dir. Buradan
$$ m_k(\xi) = m(-\infty) + \sum_i \delta_i \, 1_{[t_i, \infty)}(\xi) = \tfrac12 \big( m(-\infty) + m(\infty) \big) + \tfrac12 \sum_i \delta_i \operatorname{sgn}(\xi - t_i) . $$
Her $\operatorname{sgn}(\xi - t_i)$ fonksiyonunun normu $N_p$'dir. Demek ki bütün $k$'ler için $\lVert m_k \rVert_{\mathcal{M}_p}$, en çok @eq:hml-bounded-variation eşitsizliğinin sağ tarafıdır. Kural 5 iddiayı verir.
:::

Bir aralık için $V(m) = 2$'dir ve limitler $0$'dır. Demek ki @eq:hml-bounded-variation yine $N_p$ verir. $m$'nin sürekli bir türevi varsa $V(m) = \int |m'| \, d\xi$'dir.

$V(m) < \infty$ koşulu gerekli değildir. Sıradaki sembolün modülü $1$, değişimi sonsuzdur ve doğru üzerinde bir çarpandır.

::: example ex:hml-wave (Dalga denkleminin sembolü)
$m(\xi) = e^{i|\xi|}$ ve $\tau = \frac{1}{2\pi}$ olsun. Doğru üzerinde $m(\xi) = \cos \xi + i \operatorname{sgn} \xi \, \sin \xi$'dir. $\cos \xi$ ve $\sin \xi$ sembolleri $\frac12 (e^{2\pi i \tau \xi} + e^{-2\pi i \tau \xi})$ ve $\frac{1}{2i} (e^{2\pi i \tau \xi} - e^{-2\pi i \tau \xi})$'dir ve $i \operatorname{sgn} \xi$, $H$'nin sembolünün $-1$ katıdır. Demek ki
$$ T_m f(x) = \tfrac12 \big( f(x + \tau) + f(x - \tau) \big) - \tfrac{1}{2i} \big( Hf(x + \tau) - Hf(x - \tau) \big) . $$ {#eq:hml-wave}
Buradan $1 < p < \infty$ için $\lVert T_m f \rVert_p \le (1 + N_p) \lVert f \rVert_p$ çıkar. $n \ge 2$ olan $\mathbb{R}^n$'de $e^{i|\xi|}$ sembolü yalnızca $p = 2$ için bir çarpandır [@peral1980]. Bunu ispatsız ifade ediyoruz; Peral'ın makalesi dalga denklemi için kesin üsleri bulur. Bir kürenin bütün noktalarından gelen dalgalar aynı anda kürenin merkezinde buluşur ve orada çözüm büyüktür.
:::

::: check chk:hml-half-spaces
1. $[0, 1)$ üzerinde $m = 2$, $[1, 3)$ üzerinde $m = 5$ ve başka yerde $m = 0$ olsun. @eq:hml-bounded-variation ile verilen sınırı bulun.
2. $1_{[c, d]}$'nin $\mathcal{M}_p(\mathbb{R})$'deki normu neden bütün $c < d$ için aynıdır?
3. Düzlemdeki bir üçgenin ve düzlemden bir üçgen çıkarılınca kalan kümenin gösterge fonksiyonlarının normlarını sınırlayın.
:::
