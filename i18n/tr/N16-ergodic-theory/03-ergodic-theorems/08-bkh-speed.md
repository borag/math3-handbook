---
title: "Ne kadar hızlı?"
source: content/N16-ergodic-theory/03-ergodic-theorems/08-bkh-speed.md
source_hash: "c416c77a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ergodik teoremler $A_N f$'nin bir limiti olduğunu söyler. $N$'nin ne kadar büyük olması gerektiğini söylemezler. Bu kısımda sistem ergodiktir ve $\int f \, d\mu = 0$'dır, dolayısıyla $A_N f \to 0$ olur.

@prop:bkh-coboundary gereğince, bütün $N$ için $\lVert A_N f \rVert_2 \le \frac CN$ olan bir $C$ ancak ve ancak $f$, $L^2$ içinde bir eş sınır ise vardır. Hiçbir fonksiyon bundan iyisini yapmaz.

::: proposition prop:bkh-best-rate (Hiçbir şey $\frac1N$'den hızlı değildir)
$f \in L^2(\mu)$ ve $N \lVert A_N f \rVert_2 \to 0$ ise hemen her yerde $f = 0$'dır.
:::

::: proof
@eq:bkh-cocycle gereğince $S_{N+1} f = f + (S_N f) \circ T$'dir. Demek ki $\lVert f \rVert_2 \le \lVert S_{N+1} f \rVert_2 + \lVert S_N f \rVert_2$ olur ve sağ taraf $0$'a yakınsar.
:::

Tablo, Bölüm 1'deki dört sistemin her birinde temel bir fonksiyon için normu verir. Burada $k \ne 0$'dır ve $e_k$, $e^{2 \pi i k \cdot x}$ dalgasıdır.

| Sistem | $f$ | $\lVert A_N f \rVert_2$ |
| --- | --- | --- |
| irrasyonel bir $\alpha$ kadar dönme | $e_k$ | $\frac{\lvert \sin \pi N k \alpha \rvert}{N \lvert \sin \pi k \alpha \rvert}$ |
| ikiye katlama dönüşümü | $e_k$ | $\frac{1}{\sqrt N}$ |
| kedi dönüşümü | $e_k$ | $\frac{1}{\sqrt N}$ |
| $(\frac12, \frac12)$'nin Bernoulli kaydırması | $x_0 - \frac12$ | $\frac{1}{2 \sqrt N}$ |

İlk satır, @eq:erg-rotation-sum içindeki gibi bir geometrik toplamdır. Diğer satırlarda $f, f \circ T, f \circ T^2, \dots$ fonksiyonları ortogonaldir ve normları eşittir. Demek ki $\lVert S_N f \rVert_2^2 = N \lVert f \rVert_2^2$ olur. Para atışları için hemen hemen her noktadaki büyüklüğü de biliriz; bunu, P3'ün ispatsız ifade ettiği yinelenmiş logaritma yasası (@prop:slaw-lil) verir. $b_N = \sqrt{\frac{\log \log N}{2N}}$ olsun. O zaman sonsuz çoklukta $N$ için $\lvert A_N f \rvert > (1 - \varepsilon) b_N$ ve bir $N$'den itibaren $\lvert A_N f \rvert < (1 + \varepsilon) b_N$ olur.

@fig:bkh-speed üç durumu karşılaştırır.

::: figure fig:bkh-speed {fig=n16-bkh-speed width=0.95}
Logaritmik ölçeklerde $\lvert A_N f \rvert$ hatası, $N \le n < 2N$ için en büyük değer olarak. Uzunluğu $\alpha$ olan bir aralıkla (bir eş sınır) ve uzunluğu $\frac12$ olan bir aralıkla $\frac{\sqrt5 - 1}{2}$ kadar dönme ve hilesiz para atışları. Kesikli çizgilerin eğimleri $-1$ ve $-\frac12$'dir.
:::

## Bütün fonksiyonlar için bir hız yoktur

İstediğimiz kadar yavaş, öyle bir $a_N \to 0$ dizisi var mıdır ki bütün $f$ için $\lvert A_N f \rvert \le C_f \, a_N$ olsun? Hayır. Krengel bunun sürekli fonksiyonlar için bile geçersiz olduğunu ispatladı. Teoremini ispatsız ifade ediyoruz.

::: theorem thm:bkh-krengel (Krengel teoremi, ispatsız)
$T$, $[0, 1]$'in Lebesgue ölçüsünü koruyan tersinir ergodik bir dönüşümü olsun ve $a_N \to 0$ olan $a_N > 0$ sayıları verilsin. O zaman şu koşulu sağlayan sürekli bir $f : [0, 1] \to \mathbb{R}$ vardır:
$$ \limsup_{N \to \infty} \frac{1}{a_N} \Big\lvert A_N f(x) - \int_0^1 f \, dm \Big\rvert = \infty \qquad \text{hemen hemen her nokta için: } x . $$
:::

Kaynak [@krengel1978] makalesidir. İrrasyonel bir dönme için doğrudan bir inşa işe yarar ve üst limit her noktada sonsuzdur (@exr:bkh-no-rate). Bunun nedeni tabloda görülür. $k\alpha$ bir tam sayıya yakınsa $e_k$ bir yörünge boyunca hemen hemen hiç değişmez ve $A_N e_k$ uzun süre $e_k$'nin yakınında kalır. Küçük katsayılı böyle dalgaların bir toplamı, sonsuz çoklukta anda geç kalan sürekli bir fonksiyondur.

Demek ki hız üzerine bir önerme, $f$ ve sistem üzerine bir varsayım gerektirir.

## Bütün frekanslar için tek bir sıfır ölçülü küme

$\theta \in \mathbb{R}$ alın ve dönen bir çarpanlı $\frac1N \sum_{n<N} e^{2 \pi i n \theta} f(T^n x)$ ortalamalarına bakın. Bunlar, yörünge boyunca değerlerin $\theta$ frekansını içerip içermediğini ölçer. Sabit tutulan tek bir $\theta$ için hemen her yerde yakınsarlar. Bunu görmek için @thm:bkh-birkhoff teoremini, $\mu \times m$'yi koruyan $(x, y) \mapsto (Tx, y + \theta)$ dönüşümüyle $X \times \mathbb{T}$ üzerindeki $F(x, y) = f(x) \, e^{2 \pi i y}$ fonksiyonuna uygulayın. $e^{2 \pi i y}$ çarpanı toplamların dışına çıkar ve limit hemen hemen her $x$ için vardır. Ama sıfır ölçülü küme $\theta$'ya bağlıdır ve sayılamaz çoklukta $\theta$ vardır. Sonraki teorem bu engeli kaldırır. Onu ispatsız ifade ediyoruz.

::: theorem thm:bkh-wiener-wintner (Wiener ve Wintner teoremi, ispatsız)
$f \in L^1(\mu)$ olsun. $\mu(X') = 1$ olan öyle bir $X' \in \mathcal{B}$ kümesi vardır ki her $x \in X'$ ve her $\theta \in \mathbb{R}$ için $\frac1N \sum_{n=0}^{N-1} e^{2 \pi i n \theta} f(T^n x)$ ortalamaları yakınsar.
:::

Kaynak [@wienerwintner1941] makalesidir. @exr:bkh-wiener-wintner teoremi ikiye katlama dönüşümü için ispatlar.

::: check chk:bkh-speed
1. Çember üzerinde $f = e_1 + e_2$ olsun ve irrasyonel $\alpha$ ile $T = R_\alpha$ olsun. $\lVert A_N f \rVert_2$ ne kadar hızlı $0$'a yakınsar?
2. İkiye katlama dönüşümü için $f = e_2 - e_1$ olsun. $\lVert A_N f \rVert_2$'yi bulun.
3. Bir program, $10^5$ ile $10^6$ arasındaki bütün $N$ için $\lvert A_N f(x) \rvert < 10^{-3}$ olduğunu gösteriyor. $\lvert f \rvert \le 1$ ise $N = 10^7$ hakkında ne biliriz?
:::
