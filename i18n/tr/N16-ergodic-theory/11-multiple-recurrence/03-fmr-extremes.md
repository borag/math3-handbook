---
title: İki kolay durum
source: content/N16-ergodic-theory/11-multiple-recurrence/03-fmr-extremes.md
source_hash: "401476f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:fmr-positive koşulunu her sistem için ispatlamamız gerekiyor. Sistemi seçebiliriz: standart uzaylar üzerindeki ergodik sistemleri ele almak yeterlidir. İki tür ergodik sistem için ispat kısadır.

## Ergodik sistemlere indirgeme

::: proposition prop:fmr-ergodic-reduction (Ergodik sistemler yeter)
$k \ge 1$ olsun. @eq:fmr-positive koşulunun, her standart tersinir ergodik sistemde ölçüsü pozitif olan her küme için sağlandığını varsayalım. O zaman bu koşul, her sistemde ölçüsü pozitif olan her küme için sağlanır.
:::

::: proof
$(X, \mathcal{B}, \mu, T)$ bir sistem ve $\mu(A) > 0$ olsun.

*Standart bir uzay.* $\varphi(x) = \big( 1_A(T^n x) \big)_{n \ge 0}$ olsun. Bu, $Y = \{0, 1\}^{\mathbb{N}}$ uzayına ölçülebilir bir dönüşümdür ve $\sigma$ kaydırması için $\varphi(Tx) = \sigma \varphi(x)$'tir. Demek ki $\sigma$, $\nu = \varphi_* \mu$ ölçüsünü korur. $C = \{ y : y_0 = 1 \}$ olsun. O zaman her $m \ge 0$ için $T^{-m}A = \varphi^{-1}(\sigma^{-m}C)$'dir. Demek ki $A$, $\mu$ ve $T$ yerine $C$, $\nu$ ve $\sigma$ koyarsak $\mu(A \cap T^{-n}A \cap \dots \cap T^{-(k-1)n}A)$ değişmez. Yeni sistem standarttır.

*Bir ters.* @thm:mps-natural-extension gereğince, standart tersinir bir sistemden $(Y, \nu)$ üzerindeki kaydırmaya bir çarpan dönüşümü vardır. Önceki gibi, $C$'nin ters görüntüsü aynı sayıları verir. Demek ki $(X, \mathcal{B}, \mu, T)$'nin kendisinin standart ve tersinir olduğunu varsayabiliriz.

*Ergodik parçalar.* $\mu_x$, $\mu$'nün ergodik parçaları olsun (@thm:edc-ergodic-decomposition). Hemen hemen her $x$ için $(X, \mathcal{B}, \mu_x, T)$ sistemi standart, tersinir ve ergodiktir. $a_N(x)$, $\mu_x$ ölçüsü için @eq:fmr-positive içindeki ortalama olsun. Varsayım gereğince, $\mu_x(A) > 0$ olan hemen hemen her $x$ için $\liminf_N a_N(x) > 0$'dır. $\int \mu_x(A) \, d\mu(x) = \mu(A) > 0$ olduğundan bu $x$'ler ölçüsü pozitif olan bir küme oluşturur. @eq:edc-decomposition gereğince $\mu$ için ortalama $\int a_N \, d\mu$'dür. Fatou lemması (@thm:mct-fatou) şunu verir:
$$ \liminf_{N \to \infty} \int a_N \, d\mu \ge \int \liminf_{N \to \infty} a_N \, d\mu > 0 . $$
:::

## Zayıf karıştırıcı durum

$T$ zayıf karıştırıcı olsun. O zaman @eq:wmx-szemeredi, @eq:fmr-positive içindeki ortalamaların $\mu(A)^k$'ye yakınsadığını söyler. Bu, $k$ bağımsız olay için olan değerdir. Demek ki teorem burada doğrudur ve limit bilinir.

## Kompakt durum

Öbür uçta, yörüngesi neredeyse başlangıcına dönen fonksiyonlar vardır. O zaman bir iyi $n$ anı için $T^{-jn}A$ kümelerinin hepsi $A$'ya yakındır. Çarpımları, burada ve @thm:fmr-weak-mixing-extension ispatında, aşağıdaki sınırla karşılaştırırız.

::: lemma lem:fmr-telescope (Yakın fonksiyonların çarpımları)
$\rho$ bir olasılık ölçüsü olsun; $f_1, \dots, f_k, g_1, \dots, g_k$ de $\lvert f_j \rvert \le 1$ ve $\lvert g_j \rvert \le 1$ olan ölçülebilir fonksiyonlar olsun. O zaman $L^2(\rho)$ normunda
$$ \Big\lVert \prod_{j=1}^{k} f_j - \prod_{j=1}^{k} g_j \Big\rVert \le \sum_{j=1}^{k} \lVert f_j - g_j \rVert . $$ {#eq:fmr-telescope}
Özel olarak iki çarpımın integralleri arasındaki fark en çok sağ taraf kadardır.
:::

::: proof
Çarpımların farkı, $g_1 \cdots g_{j-1} \, (f_j - g_j) \, f_{j+1} \cdots f_k$ ifadesinin $j$ üzerinden toplamıdır, çünkü komşu terimler birbirini götürür. Her terimde öbür çarpanlar mutlak değerce en çok $1$'dir. İntegraller için $\lvert \int h \, d\rho \rvert \le \lVert h \rVert$ kullanın.
:::

Bir metrik uzaydaki bir küme, her $\varepsilon > 0$ için $\varepsilon$ yarıçaplı sonlu sayıda yuvarla örtülüyorsa *tümüyle sınırlıdır*. $f$'nin yörüngesi, $n \ge 0$ olmak üzere $U^n f = f \circ T^n$ fonksiyonlarının kümesidir.

::: theorem thm:fmr-compact (Kompakt durum)
$(X, \mathcal{B}, \mu, T)$ herhangi bir sistem olsun ve $f : X \to [0, 1]$, $\int f \, d\mu > 0$ olan ölçülebilir bir fonksiyon olsun. $f$'nin yörüngesinin $L^2(\mu)$'de tümüyle sınırlı olduğunu varsayalım. O zaman her $k \ge 1$ için, şu koşulu sağlayan $n \ge 1$ sayılarının kümesi sindetiktir:
$$ \int f \cdot U^n f \cdot U^{2n} f \cdots U^{(k-1)n} f \, d\mu > \frac12 \int f^k \, d\mu $$ {#eq:fmr-compact}
Demek ki sol tarafın $0 \le n < N$ üzerinden ortalamalarının alt limiti pozitiftir.
:::

::: proof
*İyi anlar.* $\varepsilon > 0$ olsun. $\frac\varepsilon2$ yarıçaplı sonlu sayıda yuvar yörüngeyi örter. Yörüngenin bir noktasını içeren her yuvardan yörüngenin bir noktasını alın. Bu öyle $n_1, \dots, n_r \ge 0$ sayıları verir ki $m \ge 0$ olan her $U^m f$'nin $U^{n_i} f$'lerden birine uzaklığı $\varepsilon$'dan küçüktür. $L$, $n_i$'lerin en büyüğü olsun. $M \ge 1$ olsun ve $m = M + L$ için $i$'yi seçin. $n = M + L - n_i$ sayısı $[M, M + L]$ içindedir. $U$ bir izometri olduğundan $\lVert U^n f - f \rVert = \lVert U^{M + L} f - U^{n_i} f \rVert < \varepsilon$'dur. Demek ki ardışık herhangi $L + 1$ pozitif tam sayı arasında $\lVert U^n f - f \rVert < \varepsilon$ olan bir $n$ vardır.

*Çarpımlar.* Böyle bir $n$ için $\lVert U^{jn} f - f \rVert \le \sum_{i<j} \lVert U^{in}(U^n f - f) \rVert \le j \varepsilon$'dur. @lem:fmr-telescope gereğince @eq:fmr-compact eşitsizliğinin sol tarafının $\int f^k \, d\mu$'den farkı en çok $\sum_{j<k} j \varepsilon = \frac{k(k-1)}{2} \varepsilon$'dur. Hölder eşitsizliği gereğince $\int f^k \, d\mu \ge ( \int f \, d\mu )^k > 0$'dır. Demek ki $\varepsilon = \frac{1}{k^2} \int f^k \, d\mu$ almak @eq:fmr-compact eşitsizliğini verir.

*Ortalamalar.* @eq:fmr-compact eşitsizliğinin sol tarafı hiçbir zaman negatif değildir. $L + 1$ ardışık pozitif tam sayıdan oluşan bir blok bir iyi an içerir, dolayısıyla ortalamaların alt limiti en az $\frac{1}{2(L+1)} \int f^k \, d\mu$'dür.
:::

Hangi fonksiyonların yörüngesi tümüyle sınırlıdır? $f$, özfonksiyonların $H_d$ kapalı germesinde olsun ve $\varepsilon > 0$ olsun. Özfonksiyonların, $\lVert f - g \rVert < \varepsilon$ olan sonlu bir $g = \sum_i c_i e_i$ toplamı vardır. $g$'nin yörüngesi, $\lvert z_i \rvert = 1$ olmak üzere $\sum_i c_i z_i e_i$ fonksiyonlarının kümesinde yatar ve bu küme kompakttır. Demek ki $\varepsilon$ yarıçaplı sonlu sayıda yuvar $g$'nin yörüngesini örter. $\lVert U^n f - U^n g \rVert < \varepsilon$ olduğundan aynı merkezli, $2\varepsilon$ yarıçaplı yuvarlar $f$'nin yörüngesini örter. Böylece @thm:fmr-compact, değerleri $[0, 1]$'de olan bütün $f \in H_d$ için geçerlidir. Özel olarak bu, ayrık spektrumlu her sistem için @eq:fmr-positive koşulunu ispatlar.

::: example ex:fmr-two-cases (Bir dönme ve bir Markov kaydırması)
$T$, çemberin irrasyonel bir $\alpha$ kadar dönmesi, $m$ uzunluk ve $A = [0, 0.1)$ olsun. $t$'nin en yakın tam sayıya uzaklığı için $\lVert t \rVert$ yazın. $x$, $x + t$ ve $x + 2t$ noktalarının hepsinin $A$'da olduğu $x$'lerin kümesinin ölçüsü şudur:
$$ c(t) = m\big( A \cap (A - t) \cap (A - 2t) \big) = \max(0, \; 0.1 - 2 \lVert t \rVert) . $$ {#eq:fmr-rotation}
$n\alpha$ katları eşit dağılımlıdır (@thm:erg-weyl). Demek ki $c(n\alpha)$'nın ortalamaları şu sayıya yakınsar:
$$ \int_0^1 c(t) \, dt = 2 \int_0^{0.05} (0.1 - 2t) \, dt = 0.005 . $$ {#eq:fmr-rotation-mean}
Zayıf karıştırıcı bir dönüşüm ve ölçüsü $0.1$ olan bir küme için limit $0.1^3 = 0.001$'dir. Üç küme yerine iki küme için iki limit de $0.01$'dir. Demek ki farkı yalnızca üçlü dönüşler görür. @fig:fmr-two-cases sayıları her $n$ için gösterir.
:::

::: figure fig:fmr-two-cases {fig=n16-fmr-two-cases width=0.95 panels=2}
Ölçüsü $0.1$ olan kümeler için $A \cap T^{-n}A \cap T^{-2n}A$ kümesinin ölçüsü. Solda: $\sqrt2 - 1$ kadar dönme. Sağda: iki durumlu, karıştırıcı bir Markov kaydırması. Kesikli çizgiler ortalamaların limitleridir: $0.005$ ve $0.001$.
:::

## İspatın planı

Genel bir sistem ne kompakttır ne de zayıf karıştırıcıdır. @ex:kpm-skew içindeki $F(x, y) = (x + \alpha, y + x)$ çarpık çarpımında $x$'in fonksiyonlarının yörüngeleri tümüyle sınırlıdır, $e^{2\pi i y}$ dalgası ise $F^n$ altındaki, $n \ne 0$ olan görüntülerinin her birine ortogonaldir. Ama sabit tutulan her $x$ üzerinde $e^{2\pi i y}$'nin görüntüleri tek bir fonksiyonun katlarıdır. Demek ki $F$, birinci koordinatına göre kompakttır. Furstenberg'in fikri, her sistemi, bir önceki basamağa göre kompakt ya da zayıf karıştırıcı olan basamaklarla kurmaktır (@fig:fmr-tower).

::: figure fig:fmr-tower {fig=n16-fmr-tower width=0.8}
Kule. Tek noktalı çarpanla başlar. $\mathcal{Y}$'den $\mathcal{B}$'ye genişleme zayıf karıştırıcı olmadığı sürece $\mathcal{Y}$'nin kompakt bir $\mathcal{Z}$ genişlemesi vardır. Bir limit basamağında zincirin ürettiği σ-cebiri alırız.
:::

Bundan sonra sistem standart, tersinir ve ergodik olsun. Çarpan dönüşümleri yerine değişmez $\mathcal{Y} \subseteq \mathcal{B}$ σ-cebirleriyle çalışırız (@thm:edc-factors). @eq:fmr-positive, ölçüsü pozitif olan her $A \in \mathcal{Y}$ ve her $k$ için sağlanıyorsa $\mathcal{Y}$'ye şimdilik *iyi* diyelim. İspatın altı adımı vardır.

1. Aşikâr σ-cebir iyidir.
2. İyi σ-cebirlerden oluşan bir zincirin birleşimi iyi bir σ-cebir üretir (@lem:fmr-chain).
3. $\mathcal{B}$, iyi bir $\mathcal{Y}$'nin zayıf karıştırıcı bir genişlemesiyse $\mathcal{B}$ iyidir (@thm:fmr-weak-mixing-extension).
4. İyi bir $\mathcal{Y}$'nin kompakt bir genişlemesi iyidir (@thm:fmr-compact-extension).
5. $\mathcal{B}$, $\mathcal{Y}$'nin zayıf karıştırıcı bir genişlemesi değilse, $\mathcal{Y}$'nin kompakt bir genişlemesi olan daha büyük bir $\mathcal{Z}$ vardır (@thm:fmr-dichotomy).
6. Zorn lemması gereğince maksimal bir iyi σ-cebir vardır. 3, 4 ve 5. adımlar gereğince bu, $\mathcal{B}$'dir.

Bunu yapmadan önce üç terimi ele alıyoruz. Orada tek bir kompakt çarpan yeterlidir.

::: check chk:fmr-extremes
1. $T$ birim dönüşüm olsun. @eq:fmr-positive içindeki ortalamalar nedir?
2. @ex:fmr-two-cases içinde $0.1$ yerine $\delta \le \frac13$ koyun. Dönme için limit nedir?
3. $T$, ağırlıkları eşit $q$ noktalı bir döngü, $A$ da tek bir nokta olsun. Bütün $k \ge 2$ için @eq:fmr-positive içindeki limiti hesaplayın.
:::
