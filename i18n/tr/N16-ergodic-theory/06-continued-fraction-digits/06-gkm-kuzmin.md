---
title: "Gauss'un problemi"
source: content/N16-ergodic-theory/06-continued-fraction-digits/06-gkm-kuzmin.md
source_hash: "2fbd33cf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gauss başka bir soru sordu: $x$ düzgün dağılımla rastgeleyse, sabit tutulan tek bir $n$ zamanında $G^n x$'in dağılımı nedir? Büyük $n$ için $\mu$'ye yakın olmalıdır. $m\{ x : G^n x < t \}$ ile $\log_2(1 + t)$ arasındaki farkların $t$ üzerinden en büyükleri şunlardır:

| $n$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ |
| --- | --- | --- | --- | --- | --- | --- |
| en büyük hata | 0.0861 | 0.0305 | 0.0087 | 0.0027 | 0.0008 | 0.0002 |

Her hata, kendinden öncekinin yaklaşık $0.3$ katıdır.

## Sabit fonksiyonlu operatör

@prop:mps-transfer gereğince, $x$'in dağılımının yoğunluğu $g$ ise $G^n x$'in dağılımının yoğunluğu $\mathcal{L}^n g$'dir. $\rho$, $\mu$'nün yoğunluğu olsun. $\mu$'ye göre yoğunluk olan ve limiti $1$ sabiti olması gereken $f = \frac{g}{\rho}$ ile çalışırız. Bu yüzden normalleştirilmiş $Pf = \frac{1}{\rho} \mathcal{L}(\rho f)$ operatörünü kullanırız. $x$'in ters görüntüleri $\frac{1}{k + x}$'tir ve bu şunu verir:
$$ Pf(x) = \sum_{k=1}^\infty \pi_k(x) \, f\Big( \frac{1}{k + x} \Big) , \qquad \pi_k(x) = \frac{1 + x}{(k + x)(k + 1 + x)} . $$ {#eq:gkm-operator}
Ağırlıklar pozitiftir ve
$$ \pi_1 + \dots + \pi_k = \frac{k}{k + 1 + x} . $$ {#eq:gkm-weights}
Bu, tümevarımla çıkar. Demek ki bütün ağırlıkların toplamı $1$'dir ve $Pf(x)$, $f$'nin değerlerinin bir ortalamasıdır. Demek ki $P$, $f$'yi daha düz yapmalıdır ve bunu türevle ölçeriz. $C^1$, $[0, 1]$ üzerinde türevi sürekli olan fonksiyonların uzayı, $\lVert f \rVert_\infty$ de $\lvert f \rvert$'nin maksimumu olsun.

::: lemma lem:gkm-contraction (Operatör fonksiyonları daha düz yapar)
$f \in C^1$ ise $Pf \in C^1$ ve
$$ \lVert (Pf)' \rVert_\infty \le \theta \, \lVert f' \rVert_\infty , \qquad \theta = 2 \zeta(3) - \zeta(2) = 0.7592 , $$ {#eq:gkm-contraction}
olur; burada $\zeta(s) = \sum_{k \ge 1} k^{-s}$'dir.
:::

::: proof
*Türev.* $f_k = f(\frac{1}{k + x})$ yazın. @eq:gkm-operator içindeki $k$ numaralı terimin türevi $\pi_k' f_k - \pi_k \frac{f'(1/(k + x))}{(k + x)^2}$'dir. $0 < \pi_k \le \frac{2}{k^2}$ ve $\lvert \pi_k' \rvert \le \frac{5}{k^2}$'dir. Demek ki bu türevler, bir sabit çarpı $k^{-2}$ ile sınırlıdır. @cor:fs-termwise gereğince toplamın altında türev alabiliriz ve sonuç süreklidir.

*Birinci kısım.* $s_k = \pi_1 + \dots + \pi_k$ olsun. @eq:gkm-weights gereğince $s_k' = - \frac{k}{(k + 1 + x)^2}$'dir ve bu $0$'a yakınsar. Kısmi toplama $\sum_k \pi_k' f_k = \sum_k s_k' (f_k - f_{k+1})$ verir. $\frac{1}{k + x}$ ile $\frac{1}{k + 1 + x}$ noktaları arasındaki uzaklık $\frac{1}{(k + x)(k + 1 + x)}$'dir. Demek ki
$$ \Big\lvert \sum_k \pi_k' f_k \Big\rvert \le \lVert f' \rVert_\infty \sum_k \frac{k}{(k + x)(k + 1 + x)^3} . $$
*İkinci kısım* en çok $\lVert f' \rVert_\infty \sum_k \pi_k (k + x)^{-2}$'dir. $(k + x)^{-2} - (k + 1 + x)^{-2} = \frac{2k + 1 + 2x}{(k + x)^2 (k + 1 + x)^2}$ ile yeniden kısmi toplama yaparız:
$$ \sum_k \frac{\pi_k}{(k + x)^2} = \sum_k \frac{k \, (2k + 1 + 2x)}{(k + x)^2 (k + 1 + x)^3} . $$
*Maksimum.* Birinci toplamın her terimi $x$'e göre azalır. $\frac{2k + 1 + 2x}{k + x} = 2 + \frac{1}{k + x}$ azaldığından ikincinin her terimi de azalır. Demek ki her iki toplam da en büyük değerini, $\pi_k = \frac{1}{k(k + 1)}$ olan $x = 0$'da alır. Bu değerler şunlardır:
$$ \sum_k \frac{1}{(k + 1)^3} = \zeta(3) - 1 \qquad \text{ve} \qquad \sum_k \frac{1}{k^3 (k + 1)} = \sum_k \Big( \frac{1}{k^3} - \frac{1}{k^2} + \frac{1}{k(k + 1)} \Big) = \zeta(3) - \zeta(2) + 1 . $$
Birlikte $\theta$'yı verirler.
:::

::: theorem thm:gkm-kuzmin (Gauss-Kuzmin teoremi)
$\nu$, $[0, 1)$ üzerinde, $\mu$'ye göre $f_0 \in C^1$ yoğunluğu olan bir olasılık ölçüsü olsun. O zaman bütün $n \ge 0$ ve bütün $E$ Borel kümeleri için
$$ \lvert \nu(G^{-n}E) - \mu(E) \rvert \le \theta^n \, \lVert f_0' \rVert_\infty \, \mu(E) . $$ {#eq:gkm-kuzmin}
Lebesgue ölçüsü için bu şudur:
$$ \lvert m(G^{-n}E) - \mu(E) \rvert \le \theta^n \log 2 \cdot \mu(E) . $$ {#eq:gkm-kuzmin-m}
:::

::: proof
$\nu$'nün $G^n$ altındaki görüntüsünün $\mu$'ye göre yoğunluğu $f_n = P^n f_0$'dır. Demek ki $\int f_n \, d\mu = 1$'dir. $f_n$ fonksiyonu süreklidir, dolayısıyla bir $z$ için $f_n(z) = 1$ olur. @lem:gkm-contraction ve ortalama değer teoremi gereğince her $x$ için $\lvert f_n(x) - 1 \rvert \le \lVert f_n' \rVert_\infty \le \theta^n \lVert f_0' \rVert_\infty$ olur. Bunun $E$ üzerinde $\mu$'ye göre integralini alın. $\nu = m$ için $f_0(x) = (1 + x) \log 2$ ve $f_0' = \log 2$'dir.
:::

Basamakların limit yasasını **Gauss-Kuzmin teoremi** (Gauss-Kuzmin theorem) verir. $E = I(k)$ ile, $a_{n+1} = k$ olma olasılığı $c_k$'den en çok $\theta^n c_k \log 2$ farklıdır. Teoremin vardığı sonuç, $G$'nin koruduğu, $[0; 1, 1, 1, \dots]$'deki nokta kütlesi için yanlıştır.

Gerçek çarpan $\theta$'dan küçüktür. Wirsing 1974'te, hatanın $\lambda = 0.3036630028\dots$ ile $(-\lambda)^n$ çarpı $n$'ye bağlı olmayan bir fonksiyon gibi davrandığını ispatladı [@wirsing1974]. Bunu ispatlamıyoruz (@fig:gkm-kuzmin).

::: figure fig:gkm-kuzmin {fig=n16-gkm-kuzmin width=0.75}
$n \le 8$ için $m\{ G^n x < t \}$'nin $\log_2(1 + t)$'ye göre en büyük hatası, logaritmik ölçekte. Düz çizginin eğimi Wirsing sabitininkidir, kesikli çizgi ise @eq:gkm-kuzmin-m içindeki $\theta^n \log 2$ sınırıdır.
:::

## Dönüşüm karıştırıcıdır

::: corollary cor:gkm-mixing (Karıştırma)
$([0, 1), \mu, G)$ sistemi karıştırıcıdır.
:::

::: proof
$I = I(w)$, mertebesi $r$ olan bir aralık olsun ve $\nu(E) = \frac{\mu(I \cap E)}{\mu(I)}$ olsun. $\nu$'nün $G^r$ altındaki $\nu'$ görüntüsünün $\mu$'ye göre yoğunluğu $\frac{\rho(\psi_w(t)) \, \lvert \psi_w'(t) \rvert}{\mu(I) \, \rho(t)}$'dir. Bu fonksiyon $C^1$'dedir. Demek ki @thm:gkm-kuzmin her $B$ Borel kümesi için $\nu'(G^{-n}B) \to \mu(B)$, yani $n \to \infty$ iken $\mu(I \cap G^{-(r + n)}B) \to \mu(I) \, \mu(B)$ verir. Bütün mertebelerden aralıklar, $\emptyset$ ile birlikte ve sıfır ölçülü kümeler farkıyla, Borel kümelerini üreten bir π-sistemi oluşturur (@eq:gkm-open). @lem:wmx-pi-dense gereğince $1_I$ fonksiyonlarının gergisi $L^2(\mu)$'de yoğundur ve @prop:wmx-dense-family $G$'nin karıştırıcı olduğunu verir.
:::

::: check chk:gkm-kuzmin
1. $f(x) = \frac{1}{1 + x}$ için $Pf$'yi $x = 0$'da hesaplayın ve $\zeta(2)$ ile yazın.
2. @eq:gkm-kuzmin-m, $10^{-3}$'ün altında bir hatayı kaç adımdan sonra güvence altına alır? Tabloyla karşılaştırın.
:::
