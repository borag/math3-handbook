---
title: Öndeki sabit
source: content/N20-geometric-measure-theory/01-hausdorff-coverings/02-hcov-normalized.md
source_hash: "ff6d4d15"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım N6'daki toplamların önüne bir sabit koyar. Ayrıca yalnızca yuvarları kullanan bir ölçü tanımlar.

## Sabitli Hausdorff ölçüsü

$\mathbb{R}^n$ içinde $r$ yarıçaplı yuvarın hacmi $\omega_n r^n$'dir; burada $\omega_n = \pi^{n/2} / \Gamma(\frac n2 + 1)$. Formül her $s \ge 0$ gerçek sayısı için anlamlıdır, bu yüzden şöyle tanımlarız:
$$ \omega_s = \frac{\pi^{s/2}}{\Gamma(\frac s2 + 1)} , \qquad \text{örneğin} \quad \omega_0 = 1 , \quad \omega_1 = 2 , \quad \omega_2 = \pi , \quad \omega_3 = \tfrac{4\pi}{3} . $$ {#eq:hcov-omega}
Artık çapı $d$ olan bir kümeye, çapı $d$ olan bir yuvarın hacmi, yani $\omega_s 2^{-s} d^s$ yüklenir.

::: definition def:hcov-hausdorff (Sabitli Hausdorff ölçüsü)
$s \ge 0$, $0 < \delta \le \infty$ ve $A \subset \mathbb{R}^n$ olsun. Şöyle tanımlayalım:
$$ \mathcal{H}^s_\delta(A) = \inf \Big\{ \frac{\omega_s}{2^s} \sum_j (\operatorname{diam} U_j)^s : A \subset \bigcup_j U_j , \ \operatorname{diam} U_j \le \delta \Big\} , \qquad \mathcal{H}^s(A) = \sup_{\delta > 0} \mathcal{H}^s_\delta(A) , $$ {#eq:hcov-hausdorff}
burada $U_j$'ler $\mathbb{R}^n$'nin sayılabilir sayıda boş olmayan alt kümesidir ve $(\operatorname{diam} U)^0 = 1$'dir. $\mathcal{H}^s_\infty(A)$ sayısı, $A$'nın $s$ boyutlu *içeriğidir*.
:::

Demek ki $\mathcal{H}^s$, @def:haus-measure ile verilen ölçünün $\omega_s 2^{-s}$ katıdır. *Buradan itibaren $\mathcal{H}^s$ her zaman bu sabiti içerir.* Bu çarpan sıfır kümeleri, sonsuz ölçü ya da boyut hakkındaki hiçbir önermeyi değiştirmez. Özellikle aşağıdaki olgular geçerli kalır.

- $\mathcal{H}^s_\delta$ ve $\mathcal{H}^s$ dış ölçülerdir, her Borel kümesi $\mathcal{H}^s$ için ölçülebilirdir ve kapalı $U_j$ kümeleri yeterlidir (@thm:haus-properties).
- $f$, $A$ üzerinde $L$ sabitiyle Lipschitz ise $\mathcal{H}^s(f(A)) \le L^s \, \mathcal{H}^s(A)$ olur (@prop:haus-lipschitz) ve $\mathcal{H}^s(rA) = r^s \, \mathcal{H}^s(A)$ eşitliği $r > 0$ için geçerlidir (@prop:haus-scaling).
- $\mathcal{H}^0$ sayma ölçüsüdür, çünkü $\omega_0 = 1$'dir (@prop:haus-counting).

$s = 1$ için sabit $\omega_1 / 2 = 1$'dir ve hiçbir şey değişmez: $\mathcal{H}^1$, doğru üzerindeki uzunluktur (@prop:haus-lebesgue-line). $s = 2$ için sabit $\pi/4$'tür, yani çapı $1$ olan bir diskin alanıdır. @fig:hcov-constant sabiti $s$'nin başka değerleri için gösterir.

::: figure fig:hcov-constant {fig=n20-hcov-constant width=0.8}
$\omega_s 2^{-s}$ sabiti, $0 \le s \le 6$ için. $s$ bir doğal sayı ise bu sabit, çapı $1$ olan bir yuvarın hacmidir. $s = 0$ ve $s = 1$ noktalarında $1$'dir, bunların arasında ise en çok $1.039$'dur. Bundan sonra hızla azalır.
:::

::: example ex:hcov-cantor-value (Cantor kümesi)
$C$, ortadaki üçte birlerin atılmasıyla elde edilen Cantor kümesi ve $s = \log 2 / \log 3 = 0.6309$ olsun. N6'daki ölçü $C$'ye $\frac12$ ile $1$ arasında bir değer verir (@prop:haus-cantor) ve @exr:haus-hausdorff bu değerin $1$ olduğunu gösterir. Sabitle birlikte $\mathcal{H}^s(C) = \omega_s 2^{-s} = 1.0351$ elde ederiz.
:::

## Yuvarlarla örtüler

Bir örtü yalnızca yuvarları kullanabilirse ne değişir?

::: definition def:hcov-spherical (Küresel Hausdorff ölçüsü)
$s \ge 0$, $0 < \delta \le \infty$ ve $A \subset \mathbb{R}^n$ olsun. $\mathcal{S}^s_\delta(A)$, $\omega_s \sum_j r_j^s$ toplamının, $A$'nın $\overline{B}(x_j, r_j)$ kapalı yuvarlarından oluşan ve $2 r_j \le \delta$ koşulunu sağlayan bütün sayılabilir örtüleri üzerinden en büyük alt sınırı olsun. $A$'nın **küresel Hausdorff ölçüsü** (spherical Hausdorff measure) $\mathcal{S}^s(A) = \sup_{\delta > 0} \mathcal{S}^s_\delta(A)$ sayısıdır.
:::

Merkezlerin $A$ içinde olması gerekmez. @thm:haus-properties için verilen ispat kelimesi kelimesine geçerlidir, dolayısıyla $\mathcal{S}^s$ bir dış ölçüdür ve Borel kümeleri üzerinde bir ölçüdür.

::: proposition prop:hcov-spherical (İki ölçünün karşılaştırılması)
Her $s \ge 0$ ve her $A \subset \mathbb{R}^n$ için $\mathcal{H}^s(A) \le \mathcal{S}^s(A) \le 2^s \, \mathcal{H}^s(A)$ olur.
:::

::: proof
$r$ yarıçaplı bir kapalı yuvarın çapı $2r$, yükü $\omega_s 2^{-s} (2r)^s = \omega_s r^s$'dir. Demek ki yuvarlarla yapılan her örtü, aynı toplamla $\mathcal{H}^s_\delta$ için de kullanılabilir. Bu, birinci eşitsizliktir.

İkincisi için $\varepsilon > 0$ olsun ve $d_j = \operatorname{diam} U_j \le \frac\delta2$ koşulunu sağlayan boş olmayan $U_j$ kümeleri $A$'yı örtsün. $x_j \in U_j$ seçelim. $d_j > 0$ ise $U_j \subset \overline{B}(x_j, d_j)$ olur, bu yuvarın çapı en çok $\delta$'dır ve yükü $\omega_s d_j^s = 2^s \cdot \omega_s 2^{-s} d_j^s$'dir. $d_j = 0$ ise $U_j = \{ x_j \}$ olur. $s > 0$ için $x_j$ çevresinde, yükü $2^{-j} \varepsilon$'dan küçük olan bir yuvar alırız. $s = 0$ için yuvarın da noktanın da yükü $1$'dir. $j$ üzerinden toplam $\mathcal{S}^s_\delta(A) \le 2^s \, \mathcal{H}^s_{\delta/2}(A) + \varepsilon$ verir. Önce $\varepsilon \to 0$, sonra $\delta \to 0$ alalım.
:::

Demek ki iki ölçünün sıfır kümeleri aynıdır, sonsuz ölçülü kümeleri de aynıdır. $2^s$ çarpanı en iyi çarpan değildir. Çapı $d$ olan bir küme, @exr:hcov-jung gereğince yarıçapı $d \sqrt{n/(2n+2)}$ olan bir yuvarın içinde kalır ve bu, $2^s$ yerine $\big( \frac{2n}{n+1} \big)^{s/2}$ koymamızı sağlar. $s = n$ için ise, Kısım 1.4'ün gösterdiği gibi, hiçbir çarpan gerekmez.

::: check chk:hcov-normalized
1. $\omega_s 2^{-s}$ sabitini $s = 2$ ve $s = 3$ için hesaplayın. Tek bir noktanın $\mathcal{H}^2$ ve $\mathcal{H}^3$ değerleri nedir?
2. $A$, aralarındaki uzaklık $1$ olan iki noktadan oluşan bir küme olsun. $\mathcal{H}^0(A)$ değerini, $\mathcal{H}^0_\delta(A)$ değerini ($\delta < 1$ için) ve $\mathcal{H}^0_\infty(A)$ değerini bulun.
3. N6, $\mathcal{H}^s$ ölçüsünü sabitsiz tanımlar. Şu önermelerden hangisi değişir: $\mathcal{H}^s(A) = 0$, $\mathcal{H}^s(A) < \infty$, $\mathcal{H}^s(A) \le 1$, $\dim_H A = s$?
:::
