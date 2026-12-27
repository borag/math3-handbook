---
title: Alıştırmalar
source: content/G4-manifolds/01-smooth-manifolds/exercises.md
source_hash: "9145773a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:smf-circle-graph {level=1}
$S^1$ çemberinin dört grafik haritası var: $y > 0$ üzerinde $\gamma_2^+(x, y) = x$, $y < 0$ üzerinde $\gamma_2^-(x, y) = x$, $x > 0$ üzerinde $\gamma_1^+(x, y) = y$ ve $x < 0$ üzerinde $\gamma_1^-(x, y) = y$. $\gamma_1^+ \circ (\gamma_2^+)^{-1}$ geçiş dönüşümünü, tanım kümesini ve türevini bulun. Bu dönüşümün görüntüsü üzerine bir difeomorfizma olduğunu kontrol edin.
:::

::: exercise exr:smf-circle-one-chart {level=1}
$S^1$ için tanım kümesi $S^1$ olan bir harita bulunmadığını gösterin. İki ispat verin: biri kompaktlıkla, biri de bir nokta çıkarıldıktan sonra bağlantılılıkla.
:::

::: exercise exr:smf-gr-small {level=1}
$\mathrm{Gr}(2, \mathbb{R}^4)$, $\mathrm{Gr}(3, \mathbb{R}^5)$ ve $k = n - 1$ için $\mathrm{Gr}(k, \mathbb{R}^n)$ uzaylarının boyutlarını bulun. Her birinin kaç koordinat haritası var?
:::

::: exercise exr:smf-odd-powers {level=2}
$k \ge 1$ bir tek sayı olmak üzere $\psi_k(t) = t^k$ olsun; bu, $\mathbb{R}$'nin tanım kümesi $\mathbb{R}$ olan bir haritasıdır. Hangi $k$ ve $m$ tek sayıları için $\psi_k$ ve $\psi_m$ pürüzsüz uyumludur? Bu haritalar $\mathbb{R}$ üzerinde kaç farklı pürüzsüz yapı verir?
:::

::: exercise exr:smf-stereo-sn {level=2}
$S^n$ için @eq:smf-stereo-n ile verilen iki stereografik haritanın geçiş dönüşümünün $\mathbb{R}^n \setminus \{ \mathbf{0} \}$ üzerinde $\mathbf{u} \mapsto \mathbf{u}/\lVert \mathbf{u} \rVert^2$ olduğunu gösterin. Jacobi matrisinin $\lVert \mathbf{u} \rVert^{-2} \big( I - 2\mathbf{u}\mathbf{u}^{\mathsf T}/\lVert \mathbf{u} \rVert^2 \big)$ ve Jacobi determinantının $-\lVert \mathbf{u} \rVert^{-2n}$ olduğunu gösterin.
:::

::: exercise exr:smf-circle-charts {level=2}
$S^1$ için $\alpha_\pi$ açı haritasının ($(-\pi, \pi)$ üzerinde $\theta \mapsto (\cos\theta, \sin\theta)$ dönüşümünün tersi) ve $\varphi_N(x, y) = x/(1 - y)$ stereografik haritasının pürüzsüz uyumlu olduğunu gösterin. $\varphi_N(\cos\theta, \sin\theta) = \cos\theta/(1 - \sin\theta)$ eşitliğini ve $\cos\theta/(1 - \sin\theta) = \tan(\pi/4 + \theta/2)$ özdeşliğini kullanın.
:::

::: exercise exr:smf-rp1 {level=2}
$Q[x : y] = \big( (x^2 - y^2), \ 2xy \big)/(x^2 + y^2)$ olsun.

1. $Q$'nun $\mathbb{R}P^1$'den $S^1$ üzerine iyi tanımlı bir birebir örten dönüşüm olduğunu gösterin. $x + iy = re^{i\theta}$ yazın ve $Q$'yu $\theta \mapsto 2\theta$ olarak betimleyin.
2. $\varphi_1[x : y] = y/x$ ve $\varphi_2[x : y] = x/y$ afin haritalar olsun. $\sigma_-(x, y) = y/(1 + x)$ ve $\sigma_+(x, y) = y/(1 - x)$ de $S^1$'in $(-1, 0)$ ve $(1, 0)$ noktalarından alınan stereografik haritaları olsun. $\sigma_- \circ Q \circ \varphi_1^{-1}(s) = s$ ve $\sigma_+ \circ Q \circ \varphi_2^{-1}(s) = s$ olduğunu gösterin.
3. $Q$'nun $\mathbb{R}P^1$'in pürüzsüz yapısını $S^1$'in pürüzsüz yapısına taşıdığı sonucuna varın.
:::

::: exercise exr:smf-torus-quotient {level=2}
$T = \mathbb{R}^2/\mathbb{Z}^2$ olsun ve bölüm dönüşümü $q$ olsun. Bir $\mathbf{a} \in \mathbb{R}^2$ noktası için $W_{\mathbf{a}}$, merkezi $\mathbf{a}$ olan ve kenarı $1$ olan açık kare olsun. $\chi_{\mathbf{a}}$ da $q|_{W_{\mathbf{a}}}$ dönüşümünün tersi, yani $q(W_{\mathbf{a}})$ kümesinden $W_{\mathbf{a}}$ kümesine giden dönüşüm olsun.

1. $\chi_{\mathbf{a}}$ haritalarının $T$ için bir pürüzsüz atlas oluşturduğunu gösterin. Bu atlasın geçiş dönüşümleri, tanım kümelerinin her parçasında $\mathbb{Z}^2$ vektörleriyle ötelemelerdir.
2. $E(q(s, t)) = (e^{2\pi i s}, e^{2\pi i t})$ dönüşümünün $T$'den $S^1 \times S^1$ üzerine birebir örten olduğunu ve bu haritaları açı haritalarının çarpımlarıyla uyumlu haritalara taşıdığını gösterin. Demek ki $T$ ve $S^1 \times S^1$ aynı pürüzsüz manifolddur.
:::

::: exercise exr:smf-hemisphere {level=2}
$H = \{ (x, y, z) \in S^2 : z \ge 0 \}$ olsun. Ekvator noktalarında $H$'nin $\mathbb{H}^2$ içine giden haritalarını bulun. Bunların ve $\gamma_3^+$ grafik haritasının bir pürüzsüz atlas oluşturduğunu gösterin ve $\partial H$'nin ekvator olduğunu gösterin.
:::

::: exercise exr:smf-two-subspaces {level=2}
$V$ gerçek bir vektör uzayı, $A, B$ de onun has alt uzayları olsun. $A \cup B \ne V$ olduğunu gösterin. $\mathbf{a} \in V \setminus A$ alın. $\mathbf{a} \notin B$ ise işiniz biter. Aksi hâlde uygun bir $\mathbf{b}$ için $\mathbf{a} + \mathbf{b}$ vektörüne bakın.
:::

::: exercise exr:smf-gr-dual {level=2}
$\mathbb{R}^3$ içinde $0$'dan geçen bir $S$ düzlemi için $D(S) = S^\perp$ olsun. $D$'nin $\mathrm{Gr}(2, \mathbb{R}^3)$'ten $\mathbb{R}P^2$ üzerine birebir örten olduğunu gösterin. $P$'nin $xy$-düzlemi, $Q$'nun $z$-ekseni olduğu ayrışımdan gelen $z = ax + by$ düzlemlerinin haritasını kullanın. $D$'yi $\varphi_3$ afin haritasında ifade edin ve $D$'nin pürüzsüz olduğunu, tersinin de pürüzsüz olduğunu gösterin.
:::

::: exercise exr:smf-chart-lemma-conditions {level=3}
@thm:smf-chart-lemma teoremindeki koşul 4 ve koşul 5'in atılamayacağını gösterin.

1. İki $\mathbb{R}$ kopyasını, iki orijinli doğrudaki gibi, $\mathbb{R} \setminus \{ 0 \}$ boyunca birim dönüşümle yapıştırın. Koşul 1'den 4'e kadarını kontrol edin ve koşul 5'in bozulduğunu gösterin.
2. İki kopyayı bu kez $\mathbb{R} \setminus \{ 0 \}$ boyunca $t \mapsto 1/t$ dönüşümüyle yapıştırın. İki haritadan oluşan aile için koşul 5'in yine bozulduğunu, ama iki haritanın $(-1, 1)$ aralığının ters görüntülerine kısıtlamalarını eklediğinizde sağlandığını gösterin. Sonucun, stereografik haritalarıyla birlikte $S^1$ olduğunu gösterin.
3. Koşul 1, 2, 3 ve 5'i sağlayan ama koşul 4'ü sağlamayan haritaları olan bir küme bulun.
:::

::: exercise exr:smf-gr-atlas {level=3}
$\mathrm{Gr}(2, \mathbb{R}^4)$ içinde $I = \{ 1, 2 \}$ ve $J = \{ 1, 3 \}$ olan koordinat haritalarını alın. $I$ haritası, $X = \begin{pmatrix} 1 & 0 \\ 0 & 1 \\ a & b \\ c & d \end{pmatrix}$ matrisinin sütunlarının gerdiği düzlemi $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$ matrisine götürür. Bu koordinatlarda $I$ haritasından $J$ haritasına geçiş dönüşümünün tanım kümesini bulun ve geçiş dönüşümünü hesaplayın.
:::

::: exercise exr:smf-gr-compact {level=3}
$\mathcal{V}$, $X^{\mathsf T} X = I$ koşulunu sağlayan $n \times k$ matrislerin kümesi olsun ve $\pi(X)$, $X$'in sütun uzayı olsun. $\mathcal{V}$'nin kompakt olduğunu, $\pi$'nin onu $\mathrm{Gr}(k, \mathbb{R}^n)$ üzerine gönderdiğini ve $\pi$'nin koordinat haritalarında sürekli olduğunu gösterin. $\mathrm{Gr}(k, \mathbb{R}^n)$'nin kompakt olduğu sonucuna varın.
:::

::: exercise exr:smf-log-chart {level=3}
$B$ yarıçapı $\pi$ olan açık yuvar, $F$ de @prop:smf-so3-ball içindeki dönüşüm olsun. $F$'nin $B$'den, açısı $\pi$'den küçük dönmelerin $V$ kümesi üzerine bir homeomorfizma olduğunu ve $c \circ F(\mathbf{v}) = -\tan(\lVert \mathbf{v} \rVert/2) \, \mathbf{v}/\lVert \mathbf{v} \rVert$ olduğunu gösterin. Bu dönüşümün $B$'den $\mathbb{R}^3$ üzerine bir difeomorfizma olduğunu gösterin. $(V, F^{-1})$'in $SO(3)$ için bir pürüzsüz harita olduğu sonucuna varın.
:::

::: exercise exr:smf-product-boundary {level=3}
$M$ sınırı olmayan pürüzsüz bir $n$-manifold olsun. $M \times [0, 1]$'in, $\partial(M \times [0, 1]) = M \times \{ 0, 1 \}$ olan, sınırı olan pürüzsüz bir manifold olduğunu gösterin. Sonra aynı çarpım haritalarının $[0, 1] \times [0, 1]$'i neden sınırı olan pürüzsüz bir manifold yapmadığını açıklayın.
:::

::: exercise exr:smf-riemann {level=4 source=riemann1868}
Riemann'ın 1854 tarihli geometrinin hipotezleri üzerine dersinin birinci kısmını okuyun [@riemann1868]. Daha az boyutlu bir manifolddan $n$ katlı yayılmış bir manifoldu nasıl kurar ve bir konumun belirlenmesini nasıl $n$ sayıya indirger? @def:smf-smooth-manifold tanımının hangi kısımları onda yoktur? Riemann ayrıca, bir konumun sonsuz sayıda sayı gerektirdiği manifoldlardan da söz eder. Onun örneklerini verin.
:::

::: exercise exr:smf-whitney {level=4 source=whitney1936}
Whitney'in 1936 tarihli makalesinin girişini ve birinci kısmını okuyun [@whitney1936]. Whitney, $C^r$ sınıfından bir manifoldu bir $M$ kümesi ve açık birim yuvarın $M$ içine giden $\phi_i$ dönüşümleri ile tanımlar ve dört varsayım kullanır: $(\alpha)$-$(\delta)$. Varsayımlarını @thm:smf-chart-lemma teoreminin koşullarıyla eşleştirin ve $(\gamma)$ varsayımının rolünü açıklayın. “Birinci temel teorem” diye neyi adlandırır ve bir dipnotta bu bölümün hangi örneğini anar?
:::

::: exercise exr:smf-compute {level=2 compute=true}
`examples/G4/atlas` paketinde @thm:smf-sphere teoreminin $S^2$ için sekiz haritası var.

1. Kuzey haritası $\varphi_N$'den üst grafik haritası $\gamma_3^+$'ya geçiş dönüşümünün $\lVert \mathbf{u} \rVert > 1$ kümesi üzerinde $\mathbf{u} \mapsto 2\mathbf{u}/(\lVert \mathbf{u} \rVert^2 + 1)$ olduğunu ve Jacobi determinantının $4(1 - \lVert \mathbf{u} \rVert^2)/(1 + \lVert \mathbf{u} \rVert^2)^3$ olduğunu gösterin.
2. Bu kapalı formülleri, $[-3, 3]^2$ içindeki $1000$ rastgele noktada `Transition` ve `Jacobian` ile karşılaştırın ve `Transition` işlevinin kesişimi ancak ve ancak $\lVert \mathbf{u} \rVert > 1$ ise bildirdiğini test edin. $\mathbf{u} = (2, 0)$ noktasında determinant nedir?
3. `Check` işlevini sekiz haritanın bütün sıralı çiftleri üzerinde çalıştırın. Hangi çiftler örtüşmez?
:::

::: exercise exr:smf-lean {level=2 lean=true}
Mathlib, `EuclideanSpace ℝ (Fin 3)` uzayının birim küresini, stereografik haritalarla $\mathbb{R}^2$ üzerinde modellenmiş pürüzsüz bir manifold yapar. İki ispatı tamamlayın: küre pürüzsüz bir manifolddur ve her nokta kendi `chartAt` haritasının tanım kümesindedir.

```lean
open Manifold in
example : IsManifold (𝓡 2) ⊤ (Metric.sphere (0 : EuclideanSpace ℝ (Fin 3)) 1) := by
  sorry

example (p : Metric.sphere (0 : EuclideanSpace ℝ (Fin 3)) 1) :
    p ∈ (chartAt (EuclideanSpace ℝ (Fin 2)) p).source := by
  sorry
```
:::

::: lean exr:smf-lean
:::
