---
title: Alıştırmalar
source: content/G9-differential-topology/01-sard-theorem/exercises.md
source_hash: "cb5c3e27"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:msrd-cubic {level=1}
$f(x, y) = x^3 - 3x + y^2$ fonksiyonunun kritik noktalarını ve kritik değerlerini bulun. Hangi $c$ değerleri için $f \leq c$ kümesi @prop:msrd-sublevel gereğince sınırı olan bir manifolddur?
:::

::: exercise exr:msrd-constant {level=1}
$f \colon M \to N$ sabit olsun, $M \neq \varnothing$. Kritik noktaları ve kritik değerleri bulun, $\dim N = 0$ durumunda da bulun. $f$, @thm:msrd-morse-sard ile istenen sınıftan mıdır?
:::

::: exercise exr:msrd-saddle {level=1}
$f(x, y) = x^2 - y^2$ fonksiyonunun regüler değerlerini bulun ve her seviye kümesini betimleyin. Kritik değerin seviyesi bir manifold mudur?
:::

::: exercise exr:msrd-determinant {level=1}
$\det \colon \mathbb{R}^{2 \times 2} \to \mathbb{R}$ dönüşümünü alalım. Kritik noktaları ve kritik değerleri bulun. Hangi $c$ değerleri için $\det^{-1}(c)$, regüler seviye kümesi teoremi gereğince bir altmanifolddur ve boyutu kaçtır?
:::

::: exercise exr:msrd-line {level=2}
$f \colon \mathbb{R} \to \mathbb{R}$ her noktada türevlenebilir olsun. Türevin sürekli olması gerekmez. $f'(x) = 0$ koşulunu sağlayan $x$ noktalarındaki $f(x)$ değerlerinin sıfır ölçülü bir küme oluşturduğunu gösterin.
:::

::: exercise exr:msrd-square-curve {level=2}
1. $\gamma \colon [0, 1] \to \mathbb{R}^2$, $C^1$ sınıfından olsun. Kareleri sayarak görüntüsünün sıfır ölçülü olduğunu gösterin.
2. $\sum_j 2b_j 3^{-j} \in K$ noktasını $\bigl( \sum_j b_{2j-1}2^{-j}, \sum_j b_{2j}2^{-j} \bigr)$ noktasına gönderin. Bu dönüşümü, $[0, 1]$ aralığından $[0, 1]^2$ üzerine örten ve sürekli bir dönüşüme genişletin.
:::

::: exercise exr:msrd-middle-parts {level=2}
$0 < r < \frac12$ olsun. $[0, 1]$ ile başlayın ve uzunluğu $\ell$ olan her aralığın, uzunluğu $r\ell$ olan ilk ve son parçasını tutun. Geriye kalan Cantor kümesi $K_r$ olsun; böylece $K_{1/3} = K$ olur. $K_r + K_r = [0, 2]$ eşitliğinin $r \geq \frac13$ ise doğru olduğunu, $K_r + K_r$ kümesinin ise $r < \frac13$ ise sıfır ölçülü olduğunu gösterin.
:::

::: exercise exr:msrd-onto {level=2}
$\dim M < \dim N$ ve $N \neq \varnothing$ olsun. $M \to N$ dönüşümlerinden $C^1$ sınıfından olan hiçbirinin örten olmadığını gösterin. $M$ ikinci sayılabilir değilse bunun yanlış olduğunu gösteren bir örnek verin.
:::

::: exercise exr:msrd-polynomial {level=2}
Derecesi $d \geq 1$ olan tek değişkenli gerçek bir polinomun en çok $d - 1$ kritik değeri olduğunu gösterin. Hangi $d$ değerleri için derecesi $d$ olan her polinomun bir kritik değeri vardır? Derecesi $4$ olan ve üç kritik değeri bulunan bir polinom bulun.
:::

::: exercise exr:msrd-shifts {level=2}
$f_j \colon M_j \to \mathbb{R}^n$, $j = 1, 2, \dots$, pürüzsüz manifoldlardan pürüzsüz dönüşümler olsun. Öyle bir $a \in \mathbb{R}^n$ bulunduğunu gösterin ki $a + q$, bütün $f_j$ dönüşümlerinin bütün $q \in \mathbb{Q}^n$ için bir regüler değeri olsun. Bu, bir fonksiyon ve onun $j \in \mathbb{Z}$ olmak üzere $a + j$ seviyeleri hakkında ne söyler?
:::

::: exercise exr:msrd-sum-of-m {level=3}
$m \geq 2$ olsun. $0 \leq i \leq m - 1$ için $K_i$, $\varepsilon_n \in \{0, 1\}$ olmak üzere $\sum_{n \geq 1} \varepsilon_n 2^{i - mn}$ toplamlarının kümesi olsun.

1. $K_0 + K_1 + \dots + K_{m-1} = [0, 1]$ olduğunu gösterin.
2. $C$, @sec:msrd-sharp kısmındaki küme olsun. $C^{m-1}$ sınıfından, $g_i(C) = K_i$ eşitliğini sağlayan ve $1, \dots, m - 1$ mertebelerinden türevleri $C$ üzerinde $0$ olan artan bir $g_i \colon \mathbb{R} \to \mathbb{R}$ fonksiyonu kurun.
3. $\mathbb{R}^m$ üzerinde $C^{m-1}$ sınıfından, kritik değerleri $[0, 1]$ aralığını içeren bir fonksiyon bulun.
:::

::: exercise exr:msrd-planes {level=3}
$S \subseteq \mathbb{R}^3$ gömülü pürüzsüz bir yüzey olsun. Bir düzlem, $(a, c) \in S^2 \times \mathbb{R}$ olmak üzere $x \cdot a = c$ denklemiyle verilir.

1. $a$'yı sabit tutun. Hemen her $c$ için düzlemin $S$'yi pürüzsüz bir eğri boyunca kestiğini ya da hiç kesmediğini gösterin.
2. Düzlemi $S$'ye bir noktada teğet olan $(a, c)$ ikililerinin $S^2 \times \mathbb{R}$ içinde sıfır ölçülü olduğunu gösterin.
:::

::: exercise exr:msrd-one-more {level=3}
1. $F \colon M \to \mathbb{R}^N$ birebir bir daldırma olsun. $M$'nin $\mathbb{R}^{N+1}$ içine, görüntüsü kapalı olan ve ilk $N$ koordinatı $F$ olan bir gömmesi bulunduğunu gösterin.
2. $\mathbb{R}^2 \setminus \{0\}$ kümesinin $\mathbb{R}^2$ içine bir gömmesinin bulunduğunu, ama görüntüsü kapalı olan hiçbir gömmesinin bulunmadığını gösterin.
:::

::: exercise exr:msrd-dense-embeddings {level=3}
$M$ kompakt pürüzsüz bir $n$-manifold, $N \geq 2n + 1$, $f \colon M \to \mathbb{R}^N$ pürüzsüz ve $\varepsilon > 0$ olsun. Öyle bir pürüzsüz $F \colon M \to \mathbb{R}^N$ gömmesi bulunduğunu gösterin ki $|F(p) - f(p)| < \varepsilon$ eşitsizliği bütün $p$ noktaları için sağlansın.
:::

::: exercise exr:msrd-connected {level=3}
$U \subseteq \mathbb{R}^m$ açık, $f \colon U \to \mathbb{R}$ bir fonksiyon ve $A \subseteq U$, $f$'nin kritik noktalarından oluşan bağlantılı bir küme olsun.

1. $f$, $m \geq 1$ olmak üzere $C^m$ sınıfından olsun. $f$'nin $A$ üzerinde sabit olduğunu gösterin.
2. $f$ yalnızca $C^1$ sınıfından olsun ve $A$, sonlu uzunluklu sürekli bir eğrinin görüntüsü olsun. $f$'nin $A$ üzerinde sabit olduğunu gösterin.
:::

::: exercise exr:msrd-hoelder {level=4 source=norton1986}
$k \geq 1$ ve $0 < \beta \leq 1$ olsun. Bir fonksiyon $C^k$ sınıfından ise ve her noktanın, mertebesi $k$ olan her $D$ kısmi türevi için bir $c$ sabitiyle $|D(x) - D(y)| \leq c|x - y|^\beta$ eşitsizliğinin sağlandığı bir komşuluğu varsa, bu fonksiyon $C^{k,\beta}$ sınıfındandır. $f \colon U \to \mathbb{R}$, açık bir $U \subseteq \mathbb{R}^m$ kümesi üzerinde $C^{k,\beta}$ sınıfından olsun ve $A$, $f$'nin kritik noktalarından oluşan bir küme olsun. Her $\varepsilon > 0$ için $A$'yı örten ve $\sum_j (\operatorname{diam} D_j)^{k+\beta} < \varepsilon$ eşitsizliğini sağlayan sayılabilir sayıda $D_j$ kümesi bulunduğunu varsayalım. $f(A)$ kümesinin sıfır ölçülü olduğunu gösterin.
:::

::: exercise exr:msrd-random {level=2 compute=true}
$f(x, y)$, $a_{kl} \cos(kx + ly) + b_{kl} \sin(kx + ly)$ terimlerinin, $0 < |k| + |l| \leq 3$ koşulunu sağlayan $k, l$ tam sayıları üzerinden toplamı olsun; $(k, l)$ ve $(-k, -l)$ ikililerinden yalnız biri alınır. Buradaki $24$ katsayı bağımsız normal rastgele sayılardır. Simit üzerinde böyle $100$ fonksiyon için @alg:msrd-critical-values ile verilen algoritmayı kullanın.

1. Fonksiyonların kaç kritik noktası vardır?
2. Aynı fonksiyonun iki kritik değeri arasındaki en küçük fark nedir?
3. Kritik noktaların hepsi yozlaşmamışsa sayıları neden çifttir?
:::

::: exercise exr:msrd-lean {level=2 lean=true}
Mathlib, @thm:msrd-morse-sard teoreminin $m = n$ durumunu `addHaar_image_eq_zero_of_det_fderivWithin_eq_zero` adıyla içerir. Bunu kullanarak tek değişkenli bir fonksiyonun, türevinin sıfırlarını sıfır ölçülü bir kümeye gönderdiğini ispatlayın.

```lean
open MeasureTheory in
example {f : ℝ → ℝ} {s : Set ℝ} (h : ∀ x ∈ s, HasDerivWithinAt f 0 s x) :
    volume (f '' s) = 0 := by
  sorry
```
:::

## Konuşalım

1. Kalkülüs bilen bir arkadaşınıza, bir patikanın yatay olduğu yüksekliklerin neden hiçbir aralığı doldurmadığını açıklayın. Kısa adımlar içeren bir çizim kullanın.
2. Kritik noktaların kümesi büyük olabilir, kritik değerlerin kümesi ise her zaman küçüktür. Bu bölümün hangi örnekleri bu farkı en iyi gösterir?
3. Whitney'nin fonksiyonu, kritik noktalardan oluşan bir yay boyunca yükselir (@fig:msrd-whitney-arc). Grafik üzerinde bu yay boyunca yürüyen bir kişi bunu fark eder miydi? Yayın uzunluğu ne söyler?

Proje: @fig:msrd-whitney-arc içindeki yolları adım $6$'ya kadar çizen ve fonksiyonun değerine göre renklendiren bir program yazın. Farklı karelerdeki nokta çiftleri için $|f(x) - f(y)|/|x - y|$ oranlarını ölçün ve bunları @sec:msrd-sharp kısmındaki sınırla karşılaştırın.
