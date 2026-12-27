---
title: Alıştırmalar
source: content/G4-manifolds/04-partitions-whitney/exercises.md
source_hash: "a6fd9144"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:pou-flat-bump {level=1}
$g$, @eq:pou-flat ile verilen fonksiyon olsun. $f(t) = g(t) \, g(1 - t)$ fonksiyonunun $\mathbb{R}$ üzerinde pürüzsüz olduğunu, $(0, 1)$ aralığında pozitif ve bu aralığın dışında $0$ olduğunu gösterin. $0 < t < 1$ için $f(t)$'yi tek bir üstel ifade olarak yazın ve $f$'nin en büyük değerini bulun.
:::

::: exercise exr:pou-line-partition {level=1}
$\mathbb{R}$'yi $U_k = (k - 1, k + 1)$, $k \in \mathbb{Z}$ aralıklarıyla örtün. $S(x) = h(2x + 1/2)$ olsun; burada $h$, @eq:pou-step ile verilen basamaktır. $\psi_k(x) = S(x - k + 1/2) - S(x - k - 1/2)$ fonksiyonlarının bu örtüye bağlı pürüzsüz bir birimin ayrışımı olduğunu gösterin. $\psi_k$ nerede $1$'e eşittir?
:::

::: exercise exr:pou-cube-map {level=1}
$F(z) = z^3$ olsun ve $F$'yi $S^1 \subseteq \mathbb{C}$ birim çemberi üzerinde düşünün. Bir $w$ değerinin bütün ters görüntülerini bulun ve her değerin regüler olduğunu gösterin. $\deg_2 F$ ve @sec:pou-degree-mod-2 içindeki işaretli sayım nedir? Aynı soruları $G(z) = \bar{z}^3$ için yanıtlayın.
:::

::: exercise exr:pou-height-squared {level=1}
$S^2$ üzerinde $f(x, y, z) = z^2$ fonksiyonunun kritik noktalarını ve kritik değerlerini bulun. $c < 0$, $c = 0$, $0 < c < 1$, $c = 1$ ve $c > 1$ için $f^{-1}(c)$ seviye kümelerini betimleyin. Bunlardan hangileri pürüzsüz altmanifolddur?
:::

::: exercise exr:pou-graph-null {level=1}
$f \colon [0, 1] \to \mathbb{R}$ sürekli bir fonksiyon ise grafiğinin $\mathbb{R}^2$ içinde sıfır ölçülü olduğunu gösterin. Buradan, sürekli bir $\mathbb{R} \to \mathbb{R}$ fonksiyonunun grafiğinin de sıfır ölçülü olduğunu çıkarın.
:::

::: exercise exr:pou-proper-maps {level=2}
Bu dönüşümlerden hangileri hastır: $\mathbb{R}$'den $\mathbb{R}$'ye $x \mapsto x^2$; $\mathbb{R}$'den $\mathbb{R}$'ye $x \mapsto e^x$; $S^1$'in $\mathbb{R}^2$ içine içerme dönüşümü; $\mathbb{R}^2$'den $\mathbb{R}$'ye $(x, y) \mapsto x$ izdüşümü? $\mathbb{R}$'ye giden dönüşümlerden hangileri tüketme fonksiyonudur?
:::

::: exercise exr:pou-homotopy-relation {level=2}
Pürüzsüz homotop olmanın, $M \to N$ pürüzsüz dönüşümleri üzerinde bir denklik bağıntısı olduğunu gösterin. Geçişkenlik için, her iki homotopiyi de @sec:pou-transversality içindeki gibi uçlarına yakın yerlerde durağan yaptıktan sonra, $F$'den $G$'ye giden bir pürüzsüz homotopiyle $G$'den $K$'ya giden bir pürüzsüz homotopiyi birleştirin.
:::

::: exercise exr:pou-veronese {level=2}
$V \colon S^2 \to \mathbb{R}^6$, $V(x, y, z) = (x^2, y^2, z^2, xy, xz, yz)$ olsun.

1. Ancak ve ancak $\mathbf{q} = \pm \mathbf{p}$ ise $V(\mathbf{p}) = V(\mathbf{q})$ olduğunu gösterin.
2. $dV_{\mathbf{p}}$ dönüşümünün birebir olduğunu gösterin. İpucu: $V(\mathbf{p})$, $\mathbf{p} \mathbf{p}^{\mathsf T}$ matrisinin elemanlarını tutar ve $\mathbf{v} \perp \mathbf{p}$ olduğunda $\mathbf{v} \mathbf{p}^{\mathsf T} + \mathbf{p} \mathbf{v}^{\mathsf T}$ matrisi $\mathbf{p}$'yi $\mathbf{v}$'ye gönderir.
3. $V$'nin, $\mathbb{R}P^2$'nin $\mathbb{R}^6$ içine pürüzsüz bir gömmesini verdiğini ve görüntüsünün bir hiperdüzlem içinde kaldığını çıkarın.
:::

::: exercise exr:pou-degree-powers {level=2}
$k \in \mathbb{Z}$ için $S^1$ üzerinde $F_k(z) = z^k$ olsun. Her $k$ için $\deg_2 F_k$ değerini hesaplayın. $F_2$'nin birim dönüşüme pürüzsüz homotop olmadığını ve $F_3$'ün sabit bir dönüşüme pürüzsüz homotop olmadığını gösterin. $\deg_2$ neden $F_3$ ile birim dönüşümün homotop olmadığını göstermez?
:::

::: exercise exr:pou-torus-curves {level=2}
$T^2 = S^1 \times S^1$ simidi üzerinde $Z = S^1 \times \{ 1 \}$ olsun ve $k \in \mathbb{Z}$ için $\gamma_k(t) = (e^{it}, e^{ikt})$ olsun; bu, $t$ açısına bağlı bir $S^1 \to T^2$ dönüşümüdür. Hangi $k$ için $\gamma_k \pitchfork Z$ olur? Bu durumda $\gamma_k^{-1}(Z)$ kümesinin kaç noktası olduğunu bulun.
:::

::: exercise exr:pou-compute {level=2 compute=true}
`examples/G4/whitney` paketinde yonca düğümü $\gamma(t) = (\sin t + 2 \sin 2t, \ \cos t - 2 \cos 2t, \ -\sin 3t)$, onun birim teğeti, `NearTangentFraction` fonksiyonu ve `Crossings` fonksiyonu vardır.

1. `NearTangentFraction` fonksiyonunu $0.1$, $0.05$ ve $0.025$ toleranslarıyla çalıştırın. Bir teğet doğrunun $\varepsilon$ açısı içinde kalan yönler, @fig:pou-whitney-projection içindeki $\pm \gamma'/\lVert \gamma' \rVert$ eğrilerinin çevresinde yaklaşık $2\varepsilon$ genişliğinde bir bant oluşturur. Bunu kullanarak her eğrinin $L$ uzunluğunu tahmin edin.
2. İzdüşümlerin kesişmelerini $200$ rastgele yön boyunca sayın. Gördüğünüz en küçük sayı nedir? Hiçbir yön neden $0$ veremez?
3. @fig:pou-degree içindeki `Folded` dönüşümü için `Count` fonksiyonunu kullanarak $1$ ve $3$ ters görüntüsü olan değerler bulun.
:::

::: exercise exr:pou-lean {level=2 lean=true}
Mathlib'de @prop:pou-cutoff içindeki pürüzsüz Urysohn lemması `exists_contMDiffMap_zero_one_of_isClosed` adını taşır. Bunu kullanarak, $\mathbb{R}$'nin ayrık $s$ ve $t$ kapalı kümeleri için $s$ üzerinde $0$, $t$ üzerinde $1$ olan ve değerlerini $[0, 1]$ içinde alan pürüzsüz bir fonksiyon bulunduğunu gösterin.

```lean
open Manifold Set ContDiff in
example {s t : Set ℝ} (hs : IsClosed s) (ht : IsClosed t) (hd : Disjoint s t) :
    ∃ f : C^∞⟮𝓘(ℝ, ℝ), ℝ; 𝓘(ℝ, ℝ), ℝ⟯, EqOn f 0 s ∧ EqOn f 1 t ∧ ∀ x, f x ∈ Icc 0 1 := by
  sorry
```
:::

::: lean exr:pou-lean
:::

::: exercise exr:pou-sard-line {level=3}
Sard teoremini $C^1$ sınıfından bir $f \colon \mathbb{R} \to \mathbb{R}$ fonksiyonu için doğrudan ispatlayın. $C$, $[0, 1]$ içindeki kritik noktaların kümesi olsun. $\varepsilon > 0$ verildiğinde, $f'$ fonksiyonunun $[0, 1]$ üzerindeki düzgün sürekliliğini kullanarak $f(C)$ kümesini toplam uzunluğu en çok $\varepsilon$ olan aralıklarla örtün.
:::

::: exercise exr:pou-algebra {level=3}
$p$, derecesi $d \ge 1$ olan karmaşık katsayılı bir polinom olsun. $S^2$'nin stereografik haritaları aracılığıyla $p$, $F(\infty) = \infty$ olan pürüzsüz bir $F \colon S^2 \to S^2$ dönüşümü verir.

1. $F$'nin yalnızca sonlu sayıda kritik noktası olduğunu gösterin.
2. $F$'nin regüler değerlerinin kümesinin bağlantılı olduğunu ve bu küme üzerinde $F^{-1}(y)$ kümesinin nokta sayısının yerel olarak sabit olduğunu gösterin.
3. $F$'nin örten olduğunu, dolayısıyla $p$'nin bir kökü olduğunu çıkarın.
:::

::: exercise exr:pou-perron {level=3}
$K \subseteq \mathbb{R}^k$ kompakt ve dışbükey olsun ve bir iç noktası bulunsun.

1. $K$'nın, bir iç noktaya göre radyal olan bir dönüşümle $\bar{B}^k$'ye homeomorf olduğunu gösterin. Buradan, her sürekli $K \to K$ dönüşümünün bir sabit noktası olduğunu çıkarın.
2. $A$, elemanları pozitif olan $n \times n$ bir matris ve $\Delta = \{ \mathbf{x} \in \mathbb{R}^n : x_i \ge 0, \ \sum_i x_i = 1 \}$ olsun. Madde 1'i $\Delta$ üzerinde $\mathbf{x} \mapsto A\mathbf{x} / \sum_i (A\mathbf{x})_i$ dönüşümüne uygulayın ve $A$'nın, pozitif bir özdeğer için elemanları pozitif bir özvektörü olduğunu çıkarın.
:::

::: exercise exr:pou-intersection-mod-2 {level=3}
$M$ kompakt, $Z \subseteq N$ kapalı bir gömülü altmanifold olsun ve $\dim M + \dim Z = \dim N$ olsun. $F \pitchfork Z$ olan pürüzsüz bir $F \colon M \to N$ dönüşümü için $I_2(F, Z)$, $F^{-1}(Z)$ kümesinin nokta sayısının $2$ modülüne göre değeri olsun.

1. $F^{-1}(Z)$ kümesinin sonlu olduğunu gösterin.
2. $F$ ve $G$ pürüzsüz homotop ve ikisi de $Z$'ye transversal olduğunda $I_2(F, Z) = I_2(G, Z)$ olduğunu göstermek için @thm:pou-mod2-degree ispatını izleyin.
3. @exr:pou-torus-curves içindeki eğrileri kullanarak $\gamma_1$'in sabit bir $S^1 \to T^2$ dönüşümüne pürüzsüz homotop olmadığını gösterin.
:::

::: exercise exr:pou-sard-paper {level=4 source=sard1942}
Sard'ın 1942 tarihli makalesini okuyun [@sard1942]. Hangi dönüşüm sınıfını ele alıyor ve bir $\mathbb{R}^m \to \mathbb{R}^n$ dönüşümü için hangi pürüzsüzlüğü varsayıyor? Ana teoremini kendi sözlerinizle ifade edin. $r$ çok küçük olduğunda $C^r$ sınıfından dönüşümler için ne söylüyor ve bunun için hangi örneği anıyor?
:::

::: exercise exr:pou-brouwer-paper {level=4 source=brouwer1911}
Brouwer'in manifoldların dönüşümleri üzerine 1911 tarihli makalesini okuyun [@brouwer1911]. Bir dönüşümün derecesini nasıl tanımlıyor ve hangi dönüşümler için tanımlıyor? Sabit nokta teoreminin hangi biçimini ispatlıyor ve bunun için dereceyi nasıl kullanıyor? Sürekli bir dönüşüme yaptığı yaklaştırmayı, @thm:pou-brouwer ispatındaki yaklaştırmayla karşılaştırın.
:::
