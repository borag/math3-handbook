---
title: "Laplasyenden bütün ikinci türevler"
source: content/N13-harmonic-analysis/04-singular-integrals/01-hcz-opening.md
source_hash: "c16d6b4d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$u \in \mathcal{S}(\mathbb{R}^n)$ olsun. @prop:fpde-laplacian-multiplier gereğince $\Delta u$ ve $\partial_i \partial_j u$'nun dönüşümleri $-4\pi^2 |\xi|^2 \hat u$ ve $-4\pi^2 \xi_i \xi_j \hat u$'dur. Demek ki birinden ötekine $u$ olmadan geçebiliriz:
$$ \widehat{\partial_i \partial_j u}(\xi) = \frac{\xi_i \xi_j}{|\xi|^2} \, \widehat{\Delta u}(\xi) \qquad (\xi \ne 0) . $$ {#eq:hcz-second-symbol}
$\xi_i \xi_j / |\xi|^2$ oranının mutlak değeri en çok $1$'dir. Plancherel teoremi gereğince
$$ \lVert \partial_i \partial_j u \rVert_2 \le \lVert \Delta u \rVert_2 . $$ {#eq:hcz-second-l2}
$T_{ij}$, $L^2(\mathbb{R}^n)$ üzerinde [[fourier-multiplier|çarpanı]] $\xi_i \xi_j / |\xi|^2$ olan operatör olsun. O zaman @eq:hcz-question, $T_{ij}$'nin $L^p$ normunda sınırlı olup olmadığını sorar. Plancherel teoremi bu norm hakkında hiçbir şey söylemez, bu yüzden çekirdeğe bakarız.

Düzlemde $f \in \mathcal{S}(\mathbb{R}^2)$ olsun. $N(x) = \frac{1}{2\pi} \log |x|$ fonksiyonu $\Delta (N * f) = f$'yi sağlar (N9 bunu Bölüm 4'ünde ispatlar). $\partial_1 \partial_2 (N * f)$'nin iki türevini de $N$'ye taşırsak, biçimsel olarak, $f$'nin şununla evrişimini elde ederiz:
$$ \partial_1 \partial_2 N(x) = - \frac1\pi \cdot \frac{x_1 x_2}{|x|^4} . $$ {#eq:hcz-mixed-kernel}
Kısım 4.5, $T_{12}$'nin çekirdeğinin bu olduğunu ispatlar. @fig:hcz-kernel çekirdeği $-\frac1\pi$ çarpanı olmadan gösteriyor.

::: figure fig:hcz-kernel {fig=n13-hcz-kernel width=0.72}
Düzlemde $K(x) = \frac{x_1 x_2}{|x|^4}$ çekirdeği, mavi çeyrek düzlemlerde pozitif, kırmızı olanlarda negatif. Renk $\pm\frac14, \pm1, \pm4, \pm16$ yüksekliklerinde değişir. $K(rx) = r^{-2} K(x)$ olduğundan her yüksekliğin eğrileri aynı biçimdedir. $0$ çevresindeki her çember üzerinde $K$'nin ortalaması $0$'dır.
:::

Böyle bir çekirdeğin büyüklüğü $|x|^{-n}$'dir ve bu, en kötü büyüklüktür. Kutupsal koordinatlar gereğince
$$ \int_{r < |x| < R} \frac{dx}{|x|^n} = n \omega_n \log \frac Rr , $$ {#eq:hcz-log}
ve bunun ne $r \to 0$ için ne de $R \to \infty$ için limiti vardır. Demek ki çekirdek ne $0$'ın yakınında ne de $0$'dan uzakta integrallenebilirdir ve Young eşitsizliği hiçbir sınır vermez. $\int K(x - y) f(y) \, dy$ integrali, $f(x) \ne 0$ olan noktalarda mutlak yakınsamaz bile. Bir sınır varsa $K$'nin işaretlerinden gelmelidir.

::: example ex:hcz-no-cancellation (İşareti değişmeyen bir çekirdek)
Doğru üzerinde $K(x) = \frac{1}{|x|}$ ve $f = 1_{[0, 1]}$ olsun. $\varepsilon < x < 1 - \varepsilon$ için integralin $|x - y| > \varepsilon$ üzerindeki parçası şudur:
$$ \int_{|x - y| > \varepsilon} \frac{f(y)}{|x - y|} \, dy = \log \frac x\varepsilon + \log \frac{1 - x}{\varepsilon} = \log \frac{x (1 - x)}{\varepsilon^2} . $$
$\varepsilon \to 0$ iken bu, bloğun her noktasında $\infty$'a büyür ve her $L^p$'deki normu da öyle. $\frac1x$ çekirdeğinin büyüklüğü aynıdır. Orada iki logaritma çıkarılır ve $\log \frac{x}{1 - x}$ limiti sonludur.
:::

İspatın üç adımı vardır. $L^2$ üzerinde, @eq:hcz-second-l2 eşitsizliğindeki gibi, sonucu Fourier dönüşümü belirler (Kısım 4.4). $L^1$ üzerinde hiçbir güçlü sınır geçerli değildir. Bir zayıf sınır $L^2$ üzerindeki sınırdan çıkar, çünkü her $f$, $L^2$'deki bir fonksiyonun ve integrali $0$ olan küçük parçaların toplamıdır (Kısım 4.2 ve 4.3). $1 < p < 2$ için interpolasyon yaparız, $p > 2$ için dualiteyi kullanırız.

::: check chk:hcz-opening
1. $i \ne j$ için @eq:hcz-second-l2 eşitsizliğindeki sabitin yerine $\frac12$ konabileceğini gösterin.
2. $u(x) = v(x_1) w(x_2)$ ile, düzlemde $\lVert \partial_1^2 u \rVert_2 \le C \lVert \Delta u \rVert_2$'nin her $C < 1$ için bozulduğunu gösterin.
3. $\mathbb{R}^n$ üzerinde hangi $|x|^{-a}$ kuvvetleri $k(rx) = r^{-n} k(x)$'i sağlar? Hangileri $0$'ın yakınında, hangileri $0$'dan uzakta integrallenebilirdir?
:::
