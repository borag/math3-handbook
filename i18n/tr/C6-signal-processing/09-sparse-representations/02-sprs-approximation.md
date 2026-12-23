---
title: "İki tabanda sıçramalar"
source: content/C6-signal-processing/09-sparse-representations/02-sprs-approximation.md
source_hash: "ff42dff4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birçok sinyal, birkaç sıçrama dışında pürüzsüzdür. Bir resmin bir satırı nesnelerin kenarlarında sıçrar. Haar tabanında ve Fourier tabanında hatanın ne kadar hızlı düştüğünü karşılaştırıyoruz.

Bir $f \in L^2[0,1]$'in bir ortonormal tabandaki en iyi bir $f_k$ yaklaşımı, @sec:sprs-opening kısmındaki gibi, büyüklüğü en büyük olan $k$ katsayıyı tutar. Haar sistemi $L^2[0,1]$'in bir ortonormal tabanıdır (@prop:hilb-haar-complete). $\psi_{j,l}$ fonksiyonunun yüksekliği $[l 2^{-j}, (l+1) 2^{-j})$ aralığının sol yarısında $2^{j/2}$, sağ yarısında $-2^{j/2}$'dir.

::: proposition prop:sprs-piecewise (Sıçramaları olan fonksiyonlar) {lean="none: the best k-term Haar approximation of a function with jumps needs the Haar basis of L^2 of the interval as an orthonormal basis, which Mathlib does not have"}
$f : [0,1) \to \mathbb{R}$'nin sonlu sayıda sıçraması olsun ve $f$, bunların arasındaki her aralıkta Lipschitz sürekli olsun.

1. Öyle bir $C$ sabiti vardır ki $f$'nin $k$ Haar terimiyle en iyi yaklaşımının hatası her $k \ge 1$ için en çok $\frac Ck$'dir.
2. $f$'yi $1$ periyoduyla genişletin ve bir periyottaki sıçramaların yükseklikleri $s_1, \dots, s_r$ olsun. O zaman frekansları $|n| \le K$ olan Fourier terimlerinin $f_K$ toplamı şunu sağlar:
$$ K \, \lVert f - f_K \rVert^2 \longrightarrow \frac{1}{2\pi^2} \sum_{l=1}^{r} s_l^2 \quad (K \to \infty) . $$ {#eq:sprs-fourier-jump}
:::

Demek ki bir sıçrama varken Fourier hatası $K^{-1/2}$ gibi düşer, daha hızlı düşmez. $f$'nin iki uçtaki değerleri farklı olduğunda periyodik fonksiyon $0$'da da sıçrar.

::: proof
Madde 1. $|f| \le M$ olsun, $L$ bütün parçalar için bir Lipschitz sabiti ve $J$, $(0,1)$'in içindeki sıçramaların sayısı olsun. $\psi_{j,l}$'nin aralığında hiçbir sıçrama yoksa sol yarının her $t$ noktasını $t + 2^{-j-1}$ ile karşılaştırın:
$$ |\langle \psi_{j,l}, f \rangle| \le 2^{j/2} \cdot 2^{-j-1} \cdot L \, 2^{-j-1} = \tfrac14 L \, 2^{-3j/2} . $$ {#eq:sprs-smooth-coefficient}
Aralıkta bir sıçrama varsa elimizde yalnızca $|\langle \psi_{j,l}, f \rangle| \le M 2^{j/2} \cdot 2^{-j} = M 2^{-j/2}$ vardır. Bu, her $j$ düzeyinde en çok $J$ aralıkta olur.

Şimdi $n \ge 0$ olsun. Sabiti ve $j < n$ düzeylerinin bütün terimlerini tutun. Bunlar $2^n$ terimdir. $n \le j < 2n$ için, aralığı bir sıçrama içeren terimleri de tutun; bunlar en çok $nJ \le 2^n J$ terimdir. Öteki katsayıların karelerinin toplamı en çok şudur:
$$ \sum_{j \ge n} 2^j \cdot \tfrac{1}{16} L^2 2^{-3j} + \sum_{j \ge 2n} J M^2 2^{-j} = \big( \tfrac{1}{12} L^2 + 2 J M^2 \big) 4^{-n} . $$ {#eq:sprs-haar-tail}
Demek ki en çok $C_1 2^{-n}$'lik bir hata için $(1 + J) 2^n$ terim yeter. $k \ge 1 + J$ için $(1 + J) 2^n \le k < (1 + J) 2^{n+1}$ olan $n$'yi seçin. O zaman $2^{-n} < \frac{2(1+J)}{k}$ olur. $k < 1 + J$ için hata en çok $\lVert f \rVert \le M \le M\frac{1+J}{k}$'dir.

Madde 2. $t_1, \dots, t_r$ bir periyottaki sıçramaların yerleri olsun. Bunların arasında $f$, sınırlı bir $f'$ türeviyle mutlak süreklidir (@def:ldiff-absolutely-continuous). Her parçada kısmi integral alarak $n \ne 0$ için şunu elde ederiz:
$$ \hat f(n) = \int_0^1 f(t) e^{-2\pi i n t} \, dt = \frac{1}{2\pi i n} \Big( P(n) + \widehat{f'}(n) \Big) , \qquad P(n) = \sum_{l=1}^{r} s_l e^{-2\pi i n t_l} . $$ {#eq:sprs-parts}
Burada $s_l$, $t_l$'nin sağındaki değer eksi solundaki değerdir. Bessel eşitsizliği gereğince $\widehat{f'}(n) \to 0$'dır, dolayısıyla $|P(n) + \widehat{f'}(n)|^2 = |P(n)|^2 + o(1)$ olur. $|P(n)|^2$'nin ardışık $R$ tane $n$ tam sayısı üzerinden ortalaması $R \to \infty$ iken $\sum_l s_l^2$'ye yakınsar, çünkü $s_l s_m e^{-2\pi i n (t_l - t_m)}$ karışık terimleri toplamları sınırlı olan geometrik dizilerdir. Kısmi toplamayla, şu toplamda $|P(n)|^2$'nin yerine ortalamasını koyabiliriz:
$$ \lVert f - f_K \rVert^2 = \sum_{|n| > K} |\hat f(n)|^2 = \frac{1}{4\pi^2} \sum_{|n| > K} \frac{|P(n)|^2 + o(1)}{n^2} . $$
$K \sum_{|n| > K} n^{-2} \to 2$ olduğundan $K$ ile bu toplamın çarpımı $\frac{1}{2\pi^2} \sum_l s_l^2$'ye yakınsar.
:::

Bir sıçrama her düzeyde yalnız bir Haar aralığına değer, dolayısıyla düzey başına tek bir büyük katsayıya mal olur. Sinüzoitler bütün aralığa yayılmıştır ve sıçrama hepsini etkiler (@fig:sprs-jump).

::: example ex:sprs-step (İki tabanda bir basamak)
$[0, \frac13)$ üzerinde $f = 1$ ve $[\frac13, 1)$ üzerinde $f = 0$ olsun. O zaman $\lVert f \rVert^2 = \frac13$'tür ve sabit terimin katsayısı $\frac13$'tür. Her $j$ düzeyinde tek bir aralık $\frac13$'ü içerir. Sıçrama bu aralığı $1 : 2$ ya da $2 : 1$ oranında böler, çünkü $2^j \cdot \frac13$'ün kesirli kısmı $\frac13$ ya da $\frac23$'tür. İki durumda da katsayının büyüklüğü $2^{j/2} \cdot \frac13 2^{-j}$, karesi $\frac19 2^{-j}$'dir. Demek ki en iyi $k \ge 1$ terim, sabit ve $0, \dots, k-2$ düzeyleridir ve $\lVert f - f_k \rVert^2 = \sum_{j \ge k - 1} \frac19 2^{-j} = \frac49 \, 2^{-k}$ olur. Fonksiyonun hiç eğimi yoktur, dolayısıyla hata $\frac1k$'den çok daha hızlı düşer. $k = 4, 8, 16$ için karesi $0.027778$, $0.0017361$ ve $0.0000068$'dir.

Fourier tabanında $|\hat f(n)|^2 = \frac{\sin^2(\pi n/3)}{\pi^2 n^2}$'dir. $|n| \le 4, 8, 16$ için, yani $9$, $17$ ve $33$ terim için hataların kareleri $0.02275$, $0.01119$ ve $0.00615$'tir. Yüksekliği $1$ olan iki sıçramayla @eq:sprs-fourier-jump, $\frac{1}{\pi^2 K}$ öngörür ve bu, $K = 16$ için $0.00633$'tür. En düşük frekansların yerine en büyük katsayıları almak sabiti iyileştirir, mertebeyi iyileştirmez: en iyi $17$ terimin hatasının karesi $0.01119$ yerine $0.00841$'dir.
:::

::: figure fig:sprs-jump {fig=c6-sprs-jump width=0.95}
$\frac13$'teki basamak, $8$ Haar terimiyle (solda) ve $17$ Fourier terimiyle (sağda). Haar toplamı basamaktan yalnızca $\frac1{128}$ uzunluğundaki bir aralıkta farklıdır.
:::

Pürüzsüz parçalar için doğru mertebe $\frac1k$'dir. $f(t) = t$ fonksiyonu $L = 1$ ile @eq:sprs-smooth-coefficient içinde eşitliği sağlar ve $k = 2^n$ terimli en iyi yaklaşımının hatası $\frac{1}{\sqrt{12} \, k}$'dir. Haar tabanının eğimleri yoktur. Bölüm 7'deki gibi, $p$ tane sıfır olan momenti bulunan dalgacıkların katsayıları, $f$'nin yeterince pürüzsüz olduğu yerde $2^{-j(p + 1/2)}$ mertebesindedir.

Bir resimde kenar bir eğridir ve daha çoğa mal olur. $j$ düzeyinde bu eğri, kenar uzunluğu $2^{-j}$ olan karelerin bir tanesiyle değil, yaklaşık $2^j$ tanesiyle karşılaşır. Aynı sayım o zaman karenin bir Haar tabanının $k$ terimi için $k^{-1/2}$ mertebesinde bir hata verir.

::: check chk:sprs-approximation
1. $\frac12$'deki basamağın hangi Haar katsayıları $0$ değildir?
2. $1$ periyotlu bir fonksiyon Lipschitz süreklidir ve hiç sıçraması yoktur. @prop:sprs-piecewise önermesinin 2. maddesi ne söyler?
3. Bölümün açılış örneğinde sinyalin aralığın içinde $4.4$ ve $5$ yüksekliğinde sıçramaları vardır. Fourier tabanı başka hangi sıçramayı görür?
:::
