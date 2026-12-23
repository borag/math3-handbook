---
title: Alıştırmalar
source: content/P3-probability-theory/01-measure-foundations/exercises.md
source_hash: "9f6b0013"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:pspace-two-tosses {level=1}
Kısım 1.1'deki üç modelin her birinde, ilk iki atışın $(d_1, d_2)$ ikilisinin dağılımını bulun. İkili basamaklar modelinde $\{ d_1 = a, d_2 = b \}$ olaylarının dördünü de $[0, 1)$ içinde birer aralık olarak yazın. Sonra $d_1 + d_2$ değişkeninin dağılımını bulun.
:::

::: exercise exr:pspace-sigma-heads {level=1}
Bir madenî parayı iki kez atın, $\Omega = \{ HH, HT, TH, TT \}$ olsun ve $X$ tura sayısı olsun. $\sigma(X)$'in hücrelerini ve olaylarını listeleyin. “İlk atış turadır” olayı $\sigma(X)$ içinde midir? $\mathbf{1}\{X = 1\}$, $X$'in bir fonksiyonu mudur?
:::

::: exercise exr:pspace-mixture-cdf {level=1}
$F_1, F_2, F_3$ dağılım fonksiyonları olsun ve $p_1, p_2, p_3 \ge 0$ için $p_1 + p_2 + p_3 = 1$ olsun.

1. $F = p_1 F_1 + p_2 F_2 + p_3 F_3$ fonksiyonunun bir dağılım fonksiyonu olduğunu gösterin. $X_i$ değişkeninin dağılımı $F_i$ ise, dağılımı $F$ olan $X$ için ve sınırlı her Borel $g$ için ya da her $g \ge 0$ için $\mathbb{E}[g(X)] = \sum_i p_i \mathbb{E}[g(X_i)]$ olduğunu gösterin.
2. Kısım 1.5'teki karışık dağılım için $F(1.5)$, $F(2.5)$, ortalamayı ve varyansı bulun.
:::

::: exercise exr:pspace-function-measurable {level=2}
$X$ bir rastgele değişken ve $g \colon \mathbb{R} \to \mathbb{R}$ bir Borel fonksiyonu olsun.

1. $\sigma(g(X)) \subseteq \sigma(X)$ olduğunu gösterin.
2. $g$ birebir ise ve $g^{-1}$, $g$'nin görüntü kümesi üzerinde Borel ise eşitliğin geçerli olduğunu gösterin.
3. $\sigma(g(X)) = \sigma(X)$ olacak şekilde, birebir olmayan bir Borel $g$ ve bir $X$ verin.
:::

::: exercise exr:pspace-intervals {level=2}
$\mu$ ve $\nu$, $\mathbb{R}$'nin Borel kümeleri üzerinde olasılıklar olsun ve tüm $a < b$ için $\mu((a, b]) = \nu((a, b])$ olsun. $\mu = \nu$ olduğunu gösterin. Bu iki ölçünün yalnızca $a$ ve $b$ rasyonel olan $(a, b]$ aralıklarında uyuşması yeterli midir? Tüm gerçek $a$ için $(a, a + 1]$ aralıklarında uyuşması yeterli midir?
:::

::: exercise exr:pspace-exp-quantile {level=2}
$\lambda > 0$ olmak üzere $x \ge 0$ için $F(x) = 1 - e^{-\lambda x}$ olsun.

1. $F^{-1}$ fonksiyonunu bulun ve $U$, $(0, 1)$ üzerinde düzgün ise $-\lambda^{-1} \log U$ değişkeninin dağılımının $F$ olduğunu gösterin.
2. $\lceil -\lambda^{-1} \log U \rceil$ değişkeninin geometrik bir dağılıma sahip olduğunu gösterin ve parametresini bulun.
3. Bir program, $0$ döndürebilen ama hiçbir zaman $1$ döndürmeyen bir üreteçten gelen $U$ ile $-\log(1 - U)$ kullanıyor. İki formülden hangisi güvenlidir?
:::

::: exercise exr:pspace-cantor-no-density {level=2}
$C$ değişkeni Cantor dağılımına sahip olsun ve dağılım fonksiyonu $G$ olsun.

1. Her $\varepsilon > 0$ için, toplam uzunluğu $\varepsilon$'dan küçük olan ve Cantor dağılımı altında olasılığı $1$ olan sonlu bir aralıklar birleşimi bulun. @def:pspace-singular-law tanımından yararlanarak bu dağılımın mutlak sürekli olmadığını gösterin.
2. $G(3^{-k}) = 2^{-k}$ olduğunu gösterin. $|G(x) - G(y)| \le L |x - y|$ eşitsizliğini tüm $x, y$ için sağlayan bir $L$ sabiti bulunmadığı sonucuna varın. Böylece dağılımın sınırlı bir yoğunluğu yoktur.
3. $G$'nin sürekliliğinden her $x$ için $\mathbb{P}(C = x) = 0$ olduğunu gösterin.
:::

::: exercise exr:pspace-limits-measurable {level=2}
$X_1, X_2, \ldots$ rastgele değişkenler olsun.

1. $\sup_n X_n$ ve $\limsup_n X_n$ değişkenlerinin $[-\infty, \infty]$ değerli rastgele değişkenler olduğunu gösterin.
2. $T(\omega)$, $X_n(\omega) > 0$ koşulunu sağlayan en küçük $n$ olsun; böyle bir $n$ yoksa $T(\omega) = \infty$ olsun. $T$'nin $\{1, 2, \ldots, \infty\}$ değerli bir rastgele değişken olduğunu gösterin.
3. $\{ T = \infty \}$ üzerinde $0$'a eşitlenen $X_T$'nin bir rastgele değişken olduğunu gösterin.
:::

::: exercise exr:pspace-cantor-self-similar {level=2}
$C$ değişkeni Cantor dağılımına sahip olsun.

1. $C$'nin dağılımının $\tfrac12 \mu_0 + \tfrac12 \mu_1$ olduğunu gösterin. Burada $\mu_0$, $C/3$'ün dağılımı ve $\mu_1$, $(2 + C)/3$'ün dağılımıdır.
2. Madde 1'i kullanarak seri yazmadan $\mathbb{E}[C]$ ve $\mathbb{E}[C^2]$ değerlerini bulun ve $\operatorname{Var}(C) = 1/8$ olduğunu kontrol edin.
3. $\mathbb{E}[C^3]$ değerini aynı yolla bulun.
:::

::: exercise exr:pspace-completion {level=2}
$(\Omega, \mathcal{F}, \mathbb{P})$ tam olsun. $X$ bir rastgele değişken ve $Y \colon \Omega \to \mathbb{R}$, sıfır olasılıklı bir olayın dışında $Y = X$ olan bir dönüşüm olsun. $Y$'nin bir rastgele değişken olduğunu gösterin. Sonra $\Omega = \{1, 2, 3\}$, $\mathcal{F} = \{ \emptyset, \{1\}, \{2, 3\}, \Omega \}$ ve $\mathbb{P}(\{1\}) = 1$ olsun. Sıfır olasılıklı bir olayın dışında $X = 0$ değişkenine eşit olan ama rastgele değişken olmayan bir $Y$ dönüşümü bulun.
:::

::: exercise exr:pspace-doob-dynkin-vector {level=3}
@thm:pspace-doob-dynkin teoremini $\mathbb{R}^n$ değerli $Y$ için ispatlayın: $Y$'nin her koordinatı $\sigma(X)$-ölçülebilir ise, ölçülebilir bir $g \colon E \to \mathbb{R}^n$ ile $Y = g(X)$ olur. Sonra $X$ ve $Y$, $\sigma(Y) = \sigma(X)$ olan rastgele değişkenler olsun. Borel $g$ ve $h$ ile $Y = g(X)$ ve $X = h(Y)$ olduğunu gösterin. $g$'nin tüm $\mathbb{R}$ üzerinde birebir olması gerekir mi?
:::

::: exercise exr:pspace-decomposition-unique {level=3}
@thm:pspace-lebesgue-decomposition-law teoreminin teklik kısmını ispatlayın. $\mu_d + \mu_{ac} + \mu_{sc} = \mu_d' + \mu_{ac}' + \mu_{sc}'$ olsun ve parçalar üç türden olsun.

1. İki tarafın atomlarına bakarak $\mu_d = \mu_d'$ olduğunu gösterin.
2. $N$ ve $N'$, sırasıyla $\mu_{sc}$ ve $\mu_{sc}'$ ölçülerinin yaşadığı sıfır ölçülü kümeler olsun. İki tarafı $N \cup N'$ kümesinin ve onun tümleyeninin Borel alt kümelerinde karşılaştırın. $\mu_{sc} = \mu_{sc}'$ ve $\mu_{ac} = \mu_{ac}'$ olduğunu gösterin.
:::

::: exercise exr:pspace-cylinder-sigma {level=3}
$\Omega = \{0, 1\}^{\mathbb{N}}$ olsun ve silindir kümelerinin ürettiği çarpım σ-cebiri $\mathcal{C}$ olsun.

1. Silindir kümelerinin boş kümeyle birlikte bir π-sistemi oluşturduğunu gösterin.
2. $\mathbb{P}$ ve $\mathbb{Q}$, $\mathcal{C}$ üzerinde, tüm silindir kümelerinde uyuşan olasılıklar olsun. $\mathbb{P} = \mathbb{Q}$ olduğunu gösterin.
3. $D \colon [0, 1) \to \Omega$ ikili basamaklara giden dönüşüm olsun. Bir $A \subseteq \Omega$ kümesinin ancak ve ancak $D^{-1}(A)$ bir Borel kümesi ise $\mathcal{C}$ içinde olduğunu gösterin. İpucu: $D$, $[0, 1)$ kümesinden, sonu hep birlerden oluşmayan dizilerin $\Omega'$ kümesine giden bir birebir örten dönüşümdür ve $\Omega \setminus \Omega'$ sayılabilirdir.
:::

::: exercise exr:pspace-flip-vitali {level=3}
$\Omega = \{0, 1\}^{\mathbb{N}}$ olsun. Sonlu bir $J \subseteq \mathbb{N}$ kümesi için $\phi_J$, $J$ içindeki koordinatlarda $0$ ile $1$'in yerini değiştirsin. $\Omega$'nın tüm alt kümeleri üzerinde tanımlı ve $\mathbb{P}(\phi_J(A)) = \mathbb{P}(A)$ eşitliğini tüm $A$ ve tüm sonlu $J$ için sağlayan bir $\mathbb{P}$ olasılığının bulunmadığını gösterin. İpucu: sonlu sayıda yerde farklı olan iki diziye denk deyin ve P1, @thm:no-uniform-all-subsets içindeki Vitali argümanını izleyin.
:::

::: exercise exr:pspace-kolmogorov-grundbegriffe {level=4 source=kolmogorov1933}
Kolmogorov'un 1933 tarihli *Grundbegriffe der Wahrscheinlichkeitsrechnung* kitabının Bölüm 1 ve Bölüm 2'sini okuyun. Bölüm 1, sonlu bir olaylar cebiri için aksiyomları verir; Bölüm 2 süreklilik aksiyomunu ekler. Bir küme cebiri üzerindeki bir olasılık için süreklilik aksiyomunun sayılabilir toplamsallığa denk olduğunu gösterin. Sonsuz bir deneme dizisinin rastgele değişkenlerinden söz etmek için Kolmogorov'un neden yalnızca bir cebire değil, bir σ-cebire ihtiyaç duyduğunu açıklayın.
:::

::: exercise exr:pspace-borel-block {level=4 source=borel1909}
Borel 1909'da, $[0, 1)$ içindeki hemen hemen her sayının 2 tabanında normal olduğunu ispatladı: $k$ basamaklı her blok $2^{-k}$ limit sıklığıyla görünür. $1$ bloğu durumunu, yani basamaklar için güçlü yasayı, dördüncü moment sınırıyla ve P1, Bölüm 10'daki gibi Borel ve Cantelli'nin birinci lemmasıyla ispatlayın. Sonra ispatı $11$ bloğuna genişletin; burada bloğun $j$ ve $j + 1$ yerlerindeki gösterge değişkenleri bağımsız değildir. İpucu: yerleri çift ve tek olarak ikiye ayırın.
:::

::: exercise exr:pspace-cantor-compute {level=2 compute=true}
@alg:pspace-cantor örnekleyicisi $k$ atış kullanır, yani $2^k$ atomlu kesikli bir dağılımdan örnek çeker. `examples/P3/laws` içindeki `CantorSample` ve `SupDistance` fonksiyonlarıyla $k = 3, 5, 8, 30$ için $n = 100\,000$ değer çekin. $D_n$ değerini $2^{-k}$ ve $1/\sqrt{n}$ ile karşılaştırın. $k$ sabitken $n$ büyüdükçe $D_n$'nin neden $0$'a yakınsamadığını ve $n$ büyüklüğünde bir örneklem için $k$'nin ne kadar büyük olması gerektiğini açıklayın.
:::

::: exercise exr:pspace-lean {level=2 lean=true}
Mathlib'de `MeasurableSpace.comap X inferInstance`, bir $X \colon \Omega \to \mathbb{R}$ fonksiyonunun $\sigma(X)$ σ-cebiridir ve `Measurable[m] Y`, $Y$'nin $\Omega$ üzerindeki `m` σ-cebirine göre ölçülebilir olduğunu söyler. @thm:pspace-doob-dynkin teoreminin iki yönünü de gerçek değerli değişkenler için ispatlayın.

```lean
open MeasureTheory

example {Ω : Type*} (X Y : Ω → ℝ)
    (hY : Measurable[MeasurableSpace.comap X inferInstance] Y) :
    ∃ g : ℝ → ℝ, Measurable g ∧ Y = g ∘ X := by
  sorry

example {Ω : Type*} (X : Ω → ℝ) {g : ℝ → ℝ} (hg : Measurable g) :
    Measurable[MeasurableSpace.comap X inferInstance] (g ∘ X) := by
  sorry
```
:::
