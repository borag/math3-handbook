---
title: "Bağlantı: periyodik noktalar ve zeta fonksiyonları"
source: content/G5-algebraic-topology/12-lefschetz/07-lef-link-n10.md
source_hash: "5589a30b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N10 kedi dönüşümünü bir dinamik sistem olarak inceler ve periyodik noktalarını bir determinantla sayar. Bu kısım o sayıyı bir Lefschetz sayısı olarak okur ve sayıları bir zeta fonksiyonuna dönüştürür. G5'in sonraki hiçbir yeri buna dayanmaz.

## Kedi dönüşümünün periyodik noktaları {#sec:lef-link-periodic link=N10}

N10, $\det A = \pm 1$ olduğunda ve $A$'nın hiçbir özdeğerinin modülü $1$ olmadığında $f_A$'ya hiperbolik tor otomorfizması der; kedi dönüşümü @eq:sst-cat-matrix durumudur (@def:sst-cat-map). Bir nokta, $f_A^n = f_{A^n}$ onu sabit bıraktığında, $n$'yi bölen periyotlu periyodik bir noktadır. @thm:lef-torus gereğince bunların sayısı $|L(f_A^n)|$'dir ve
$$ L(f_A^n) = \det(I - A^n) = 1 - \operatorname{tr} A^n + \det A^n = 2 - (\lambda^n + \lambda^{-n}) , $$
burada $\lambda = \frac{3 + \sqrt{5}}{2}$ ve $\lambda^{-1}$, $A$'nın özdeğerleridir. $n \ge 1$ için $\lambda^n + \lambda^{-n} > 2$ olduğundan $f_A^n$'nin sabit bıraktığı noktaların sayısı şudur:
$$ N_n = \lambda^n + \lambda^{-n} - 2 , $$
bu, @prop:sst-cat-periodic önermesindeki @eq:sst-cat-count formülüdür. N10 bunu, $2 \times 2$ matrisler için @thm:lef-torus teoreminin 2. maddesi olan @lem:sst-lattice-count lemmasının kafes sayımıyla ispatlar. Burada Lefschetz sayısı bir işaret de verir: $L(f_A^n) = -N_n$'dir, dolayısıyla her periyodik noktanın indeksi $-1$'dir.

$\lambda^n + \lambda^{-n}$ sayıları tam sayıdır; $A^n$'nin izleridir. $\phi = \frac{1 + \sqrt{5}}{2}$ altın oranıyla $\lambda = \phi^2$'dir. Demek ki $\operatorname{tr} A^n = \phi^{2n} + \phi^{-2n}$, $\ell_0 = 2$, $\ell_1 = 1$ ve $\ell_{m+1} = \ell_m + \ell_{m-1}$ olmak üzere, $\ell_{2n}$ Lucas sayısıdır. $\ell_2, \ell_4, \ldots, \ell_{10}$ değerleri $3, 7, 18, 47, 123$'tür ve $N_n = \ell_{2n} - 2$, $1, 5, 16, 45, 121$ verir. Sayılar $\lambda^n$ gibi büyür, dolayısıyla $\frac{1}{n} \log N_n \to \log \lambda = 2 \log \phi$'dir (@fig:lef-counts).

::: figure fig:lef-counts {fig=g5-lef-counts width=0.8}
Kedi dönüşümünün, $n = 1, \ldots, 20$ için $N_n = |\det(I - A^n)|$ sayıları, logaritmik ölçekte. Noktalar, $\lambda = \phi^2$ olmak üzere eğimi $\log \lambda$ olan $\lambda^n$ doğrusuna yakındır ve $N_{20} = \ell_{40} - 2 = 228\,826\,125$'tir.
:::

## Zeta fonksiyonu {#sec:lef-link-zeta link=N10}

Artin ve Mazur bir dönüşümün sayılarını tek bir fonksiyonda topladı [@artin1965]; bu, @def:symb-zeta tanımındaki $\zeta_f(t) = \exp \big( \sum_{n \ge 1} N_n t^n / n \big)$ zeta fonksiyonudur. Kedi dönüşümü için $\sum_n \lambda^n t^n / n = - \log(1 - \lambda t)$'dir, dolayısıyla
$$ \zeta_{f_A}(t) = \frac{(1 - t)^2}{(1 - \lambda t)(1 - \lambda^{-1} t)} = \frac{(1 - t)^2}{1 - 3 t + t^2} . $$
Bu, @thm:symb-zeta teoremindeki sonlu tipte bir alt kaydırmanın zeta fonksiyonu gibi, rasyonel bir fonksiyondur.

Lefschetz sayıları rasyonelliği açıklar. Sonlu bir CW kompleksinin herhangi bir $f$ dönüşümü için $\zeta^L_f(t) = \exp \big( \sum_n L(f^n) t^n / n \big)$ alın. $f_{*k}$, $H_k(X; \mathbb{Q})$ üzerindeki dönüşüm olsun. O zaman $L(f^n) = \sum_k (-1)^k \operatorname{tr} f_{*k}^n$'dir ve bir $B$ kare matrisi için $\sum_n \operatorname{tr}(B^n) t^n / n = - \log \det(I - t B)$'dir. Demek ki
$$ \zeta^L_f(t) = \prod_k \det(I - t f_{*k})^{(-1)^{k+1}} , $$
ve bu her zaman rasyoneldir. Kedi dönüşümü için $L(f^n) = - N_n$ ve $\zeta^L_{f_A} = 1 / \zeta_{f_A}$'dır; bu, $\det(I - t A) / (1 - t)^2$'dir. Smale, Aksiyom A'sını sağlayan her difeomorfizmanın zeta fonksiyonunun rasyonel olup olmadığını sordu [@smale1967] ve Manning rasyonel olduğunu ispatladı [@manning1971]. Orada periyodik noktaların işareti iki türlü de olabilir ve ispat, Lefschetz sayılarından fazlasını gerektirir.
