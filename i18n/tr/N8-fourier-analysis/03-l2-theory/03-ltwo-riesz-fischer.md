---
title: "Riesz-Fischer teoremi"
source: content/N8-fourier-analysis/03-l2-theory/03-ltwo-riesz-fischer.md
source_hash: "52ce1d8c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\ell^2(\mathbb{Z})$, $\sum_n |c_n|^2 < \infty$ olan karmaşık $c = (c_n)_{n \in \mathbb{Z}}$ dizilerinin uzayı olsun. Bu, $\langle a, c \rangle = \sum_n \overline{a_n} c_n$ ile bir Hilbert uzayıdır: $\mathbb{Z}$ üzerindeki sayma ölçüsünün $L^2$ uzayıdır ve @thm:lsp-riesz-fischer gereğince tamdır. Bessel eşitsizliği gereğince $f \in L^2(\mathbb{T})$ fonksiyonunun katsayıları bir $\hat f \in \ell^2(\mathbb{Z})$ dizisi oluşturur. $\ell^2(\mathbb{Z})$'nin her dizisi bu yolla elde edilir mi?

::: theorem thm:ltwo-riesz-fischer (Çember için Riesz-Fischer teoremi)
$c \in \ell^2(\mathbb{Z})$ olsun. Öyle bir $f \in L^2(\mathbb{T})$ vardır ki her $n$ için $\hat f(n) = c_n$ olur; hemen her yerde eşit olan fonksiyonlar bir sayılırsa böyle yalnız bir $f$ vardır. $\sum_{|n| \le N} c_n e_n$ kısmi toplamları $L^2(\mathbb{T})$ içinde $f$'ye yakınsar. $f \mapsto \hat f$ dönüşümü, $L^2(\mathbb{T})$'den $\ell^2(\mathbb{Z})$ üzerine üniter bir izomorfizmadır.
:::

::: proof
$P_N = \sum_{|n| \le N} c_n e_n$ olsun. $M > N$ için ortonormallik $\lVert P_M - P_N \rVert_2^2 = \sum_{N < |n| \le M} |c_n|^2$ verir; $\sum |c_n|^2$ yakınsadığından bu, $N \to \infty$ iken $0$'a yakınsar. Demek ki $(P_N)$ bir Cauchy dizisidir. $L^2(\mathbb{T})$ uzayı tamdır (@thm:lsp-riesz-fischer), dolayısıyla bir $f \in L^2(\mathbb{T})$ için $P_N \to f$ olur. Sabit bir $m$ ve $N \ge |m|$ için $\langle e_m, P_N \rangle = c_m$ ve $|\langle e_m, f - P_N \rangle| \le \lVert f - P_N \rVert_2 \to 0$ olur. Demek ki $\hat f(m) = c_m$'dir. Teklik, @thm:ltwo-parseval-fejer teoreminin 3. maddesidir.

$f \mapsto \hat f$ dönüşümü doğrusaldır. @thm:ltwo-parseval-fejer gereğince normları, @prop:ltwo-polarized gereğince iç çarpımları korur ve ilk iddia gereğince örtendir. Demek ki üniterdir.
:::

::: lean thm:ltwo-riesz-fischer
:::

Bu teoreme **çember için Riesz-Fischer teoremi** (Riesz-Fischer theorem for the circle) denir [@riesz1907a; @fischer1907]. @thm:lsp-riesz-fischer teoreminin adı buradan gelir: $f$'yi üreten adım $L^2$'nin tamlığıdır. @thm:hilb-parseval ile birlikte bu teorem, $L^2(\mathbb{T})$ ile $\ell^2(\mathbb{Z})$'nin aynı Hilbert uzayının iki biçimi olduğunu söyler. @fig:ltwo-isometry içindeki resmin gösterdiği gibi, bir uzaydaki bir hesap öbüründe yapılabilir.

::: figure fig:ltwo-isometry {fig=n8-ltwo-isometry width=0.95}
(a) $L^2(\mathbb{T})$ içinde, enerjisi $\lVert f \rVert_2^2 = 1$ olan $f$ kare dalgası. (b) $|n| \le 15$ için $\ell^2(\mathbb{Z})$ içindeki $|\hat f(n)|$ dizisi; tek sayı olan $n$'ler için $|\hat f(n)| = \frac{2}{\pi |n|}$'dir. Bu sayıların karelerinin toplamı $1$'dir. Sayıların kendilerinin toplamı ise ıraksar.
:::

Kare dalga, teoremin Bölüm 1'e ne eklediğini gösterir. Tek sayı olan $n$'ler için $\frac{2}{\pi i n}$ olan katsayıları $\sum |\hat f(n)| = \infty$ verir, dolayısıyla @thm:fser-absolute-convergence uygulanamaz. Katsayılar karesi toplanabilirdir ve @eq:ltwo-slope gereğince $\sum |\hat f(n)|^2 = 1$'dir. Demek ki seri kare dalgaya $L^2(\mathbb{T})$ içinde, @fig:ltwo-fejer içindeki $\lVert f - S_N f \rVert_2$ hatasıyla yakınsar. Noktalardaki yakınsaklık için Bölüm 2 gerekir.

İzometri, serilerin toplamını da verir. $(-\pi, \pi)$ üzerindeki $f(\theta) = \theta^2$ fonksiyonu $\mathbb{T}$ üzerinde sürekli ve parçalı $C^1$'dir. $(-\pi, \pi)$ üzerindeki $f'(\theta) = 2\theta$ eğiminin $n \ne 0$ için katsayıları $2 (-1)^n i / n$'dir (@ex:fser-jumps). @prop:fser-derivative gereğince, hiç kısmi integrasyon yapmadan, $n \ne 0$ için $\hat f(n) = 2 (-1)^n / n^2$ olur; ayrıca $\hat f(0) = \frac{\pi^2}{3}$'tür.

::: corollary cor:ltwo-zeta-four (Dördüncü kuvvetlerin toplamı)
$$ \zeta(4) = \sum_{n \ge 1} \frac{1}{n^4} = \frac{\pi^4}{90} \approx 1.0823232 . $$
:::

::: proof
Bu katsayılarla, $\theta^2$ için @eq:ltwo-parseval, @exr:hilb-basel-four alıştırmasındaki hesaptır: $\frac{\pi^4}{5} = \frac{\pi^4}{9} + 8 \zeta(4)$.
:::

::: lean cor:ltwo-zeta-four
:::

Kısım 3.7 bütün $\zeta(2k)$ değerlerini bir kerede bulur.

::: check chk:ltwo-riesz-fischer
1. Her $n$ için $\hat f(n) = 1$ olan bir $f \in L^2(\mathbb{T})$ var mıdır?
2. $n \ne 0$ için $\hat f(n) = \frac{1}{|n|}$ ve $\hat f(0) = 0$ olan bir $f \in L^2(\mathbb{T})$ bulunduğunu, bu $f$'nin gerçek değerli bir çift fonksiyon olduğunu gösterin.
3. @thm:ltwo-riesz-fischer teoreminin ispatı neden $L^2(\mathbb{T})$'nin tamlığını gerektirir?
:::
