---
title: Alıştırmalar
source: content/G4-manifolds/03-submersions-immersions/exercises.md
source_hash: "398b3a63"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:sie-rank-square {level=1}
$F \colon \mathbb{C} \to \mathbb{C}$, $F(z) = z^2$ olsun ve $F$'yi $\mathbb{R}^2$ üzerinde bir dönüşüm olarak düşünün. $F$'nin $z = x + iy$ noktasındaki Jacobi matrisini ve $F$'nin her noktadaki rankını bulun. $F$'nin $\mathbb{C} \setminus \{0\}$ üzerinde bir yerel difeomorfizma olduğunu ve tek kritik değerinin $0$ olduğunu gösterin. Her $F^{-1}(w)$ seviye kümesinin kaç noktası vardır?
:::

::: exercise exr:sie-torus-critical {level=1}
$h$, @ex:sie-torus-height örneğindeki dik simit üzerindeki yükseklik fonksiyonu olsun. Açıların karesinde $(2 + \cos v)\sin u = c$ denklemini çözerek $h^{-1}(0)$ kümesinin iki çemberin birleşimi, $h^{-1}(2)$ kümesinin ise tek bir çember olduğunu gösterin. Hangi $c$ değerleri için seviye kümesi gömülü bir altmanifold değildir?
:::

::: exercise exr:sie-sl2 {level=1}
Bir $2 \times 2$ matrisi $(a, b, c, d) \in \mathbb{R}^4$ olarak yazın. $ad - bc$ ifadesinin gradyanını hesaplayarak $SL(2, \mathbb{R}) = \{ ad - bc = 1 \}$ kümesinin $\mathbb{R}^4$ içinde boyutu $3$ olan kapalı bir gömülü altmanifold olduğunu gösterin. Teğet uzayını $I$ noktasında ve $\begin{pmatrix} 2 & 0 \\ 0 & 1/2 \end{pmatrix}$ noktasında bulun. $SL(2, \mathbb{R})$ kompakt mıdır?
:::

::: exercise exr:sie-curve-immersion {level=1}
$c(t) = (t^3 - t, t^2)$ olsun. $c$'nin $\mathbb{R}$, $(-1, \infty)$ ve $(-1, 1)$ aralıklarının her birinde bir daldırma mı, birebir bir daldırma mı yoksa pürüzsüz bir gömme mi olduğuna nedenleriyle karar verin. Aynısını $\mathbb{R}$ üzerinde $t \mapsto (t^3, t^2)$ için yapın.
:::

::: exercise exr:sie-eight-not-submanifold {level=2}
@prop:sie-figure-eight içindeki $E$ sekiz şeklinin $\mathbb{R}^2$ içinde hiçbir boyutta gömülü bir altmanifold olmadığını gösterin. @sec:sie-level-sets kısmında koni için yapılan ispattaki gibi, @sec:sie-immersed kısmındaki $\beta$ ve $\tilde\beta$ eğrilerinden ve @prop:sie-tangent-subspace içindeki sonuçtan yararlanın. $E \setminus \{(0, 0)\}$ kümesinin gömülü bir altmanifold olduğunu gösterin.
:::

::: exercise exr:sie-tangent-on {level=2}
$A \in O(n)$ olsun. $T_A O(n) = \{ AB : B^{\mathsf{T}} = -B \}$ eşitliğini iki yolla gösterin: @prop:sie-orthogonal-group içindeki $dF_A$ dönüşümünün çekirdeğinden ve $O(n)$ içinde $I$'dan geçen $\gamma$ eğrileri için $t \mapsto A\,\gamma(t)$ eğrilerinden. $A = \operatorname{diag}(1, -1)$ yansıması için $T_A O(2)$ uzayını bulun.
:::

::: exercise exr:sie-graph-saddle {level=2}
$S = \{ (x, y, z) : z = xy \}$ olsun. $S$'nin tamamını kaplayan bir dilim haritası verin. Ayrıca $S$'nin $F(x, y, z) = z - xy$ fonksiyonunun regüler seviye kümesi olduğunu gösterin. $p = (1, 2, 2)$ noktasında $T_pS$ uzayını iki yolla, @prop:sie-tangent-subspace ile ve @eq:sie-kernel ile bulun ve cevapların aynı olduğunu kontrol edin.
:::

::: exercise exr:sie-cone {level=2}
$C = \{ x^2 + y^2 = z^2 \}$ ve $C_+ = C \cap \{ z \ge 0 \}$ olsun.

1. $C \setminus \{\mathbf{0}\}$ kümesinin $\mathbb{R}^3$ içinde boyutu $2$ olan gömülü bir altmanifold olduğunu gösterin.
2. $(x, y, z) \mapsto (x, y)$ izdüşümünün $C_+$ kümesini $\mathbb{R}^2$ üzerine bir homeomorfizma ile götürdüğünü gösterin. Böylece $C_+$ bir topolojik manifolddur.
3. $C_+$ kümesinin gömülü bir altmanifold olmadığını gösterin. Olduğunu varsayın, $\mathbf{0}$ noktasındaki teğet düzlemini $P$ alın ve $C_+$ kümesini, $P$'nin izdüşümünün birebir olduğu bir koordinat düzlemine izdüşürün.
:::

::: exercise exr:sie-hopf-fibre {level=2}
$H(1/\sqrt{2}, 1/\sqrt{2}) = (1, 0, 0)$ olduğunu gösterin. Hopf dönüşümünün $(1, 0, 0)$ üzerindeki lifini ve bu lifin $(x_1, x_2, x_3, x_4) \mapsto (x_1, x_2, x_3)/(1 - x_4)$ stereografik izdüşümü altındaki görüntüsünü bulun. Bu görüntünün $x_1 = x_3$ düzleminde olduğunu ve $x_3$ eksenini hiçbir yerde kesmediğini gösterin.
:::

::: exercise exr:sie-rank-normal-form {level=3}
$\mathbb{R}^2$ üzerinde $F(x, y) = \big( x + y, (x + y)^2 \big)$ olsun. $F$'nin sabit rankının $1$ olduğunu gösterin. @thm:sie-rank-theorem ispatını izleyerek, her biri $\mathbb{R}^2$'nin tamamında tanımlı olan ve $\psi \circ F \circ \varphi^{-1}(u, v) = (u, 0)$ eşitliğini sağlayan $\varphi$ ve $\psi$ haritalarını açıkça bulun. $F$'nin görüntüsünü ve seviye kümelerini betimleyin.
:::

::: exercise exr:sie-level-set-chart {level=3}
$f(x, y, z) = x^2 + y^2 + z^2$ olsun. $\varphi(x, y, z) = (x, y, f(x, y, z) - 1)$ dönüşümünün $\{ z > 0 \}$ yarı uzayını $\mathbb{R}^3$'ün açık bir kümesi üzerine götüren bir difeomorfizma olduğunu ve koordinatlar yeniden sıralandıktan sonra $S^2$ için bir dilim haritası olduğunu gösterin. $\varphi^{-1}$ dönüşümünü bulun. Bu, $S^2$'nin hangi haritasını verir? Bu haritayı @prop:sie-graph içindeki grafik haritasıyla karşılaştırın.
:::

::: exercise exr:sie-dense-not-embedded {level=3}
$L = \gamma(\mathbb{R})$, @prop:sie-dense-line içindeki yoğun doğru olsun. $L$'nin $T^2$ içinde hiçbir boyutta gömülü bir altmanifold olmadığını gösterin. Önce gömülü bir altmanifoldun yerel kapalı olduğunu gösterin: her noktanın, $U \cap S$ kümesinin $U$ içinde kapalı olduğu bir $U$ komşuluğu vardır. Sonra yoğun ve yerel kapalı bir kümenin açık olduğunu ve $T^2 \setminus L$ kümesinin yoğun olduğunu gösterin.
:::

::: exercise exr:sie-hopf-cpn {level=3}
Karmaşık projektif uzay $\mathbb{C}P^n$, $\mathbb{C}^{n+1}$ içinde $0$'dan geçen karmaşık doğruların kümesidir. Haritaları, Bölüm 1'deki $\mathbb{R}P^n$ ile aynı biçimde, $\{ z_j \ne 0 \}$ üzerinde $[z] \mapsto (z_0/z_j, \dots, \widehat{z_j/z_j}, \dots, z_n/z_j)$ dönüşümleridir. $\pi \colon S^{2n+1} \to \mathbb{C}P^n$, $\pi(z) = [z]$ dönüşümünün, lifleri $\{ \lambda z : |\lambda| = 1 \}$ çemberleri olan örten bir batırma olduğunu gösterin. $n = 1$ için $\pi$'yi @eq:sie-hopf-chart ile Hopf dönüşümüne bağlayın.
:::

::: exercise exr:sie-compact-no-submersion {level=3}
$M$ kompakt ve boş olmayan, $N$ bağlantılı olsun, $\dim M = \dim N$ olsun ve $F \colon M \to N$ bir daldırma olsun. $F$'nin örten olduğunu, $N$'nin kompakt olduğunu ve her $F^{-1}(q)$ lifinin sonlu olduğunu gösterin. $S^2$'nin $\mathbb{R}^2$ içine hiçbir daldırması olmadığını ve $T^2$'nin $S^1 \times \mathbb{R}$ içine hiçbir daldırması olmadığını sonuç olarak çıkarın.
:::

::: exercise exr:sie-hopf {level=4 source=hopf1931}
Hopf, $H$'nin herhangi iki lifinin birbirine halka gibi geçmiş olduğunu gösterdi. @fig:sie-hopf içindeki stereografik resimde çalışın. $D$, $x_3 = 0$ düzleminde, $N$ üzerindeki lifin sınırladığı açık birim disk olsun.

1. Güney kutbu üzerindeki lifin $D$'yi yalnızca bir kez, orijinde kestiğini gösterin.
2. $q$, ne $N$ ne de güney kutbu olsun ve $\varphi_N(q) = a$ olsun. $q$ üzerindeki lif $t \mapsto e^{it}(a, 1)/\sqrt{1 + |a|^2}$ eğrisidir. Bu lifin $x_3 = 0$ düzlemini $t = \pm\pi/2$ için kestiğini ve bu iki noktadan tam olarak birinin $D$ içinde olduğunu gösterin.
3. $\mathbb{R}^3$ içinde iki ayrık çemberin bağlanma sayısı, bunlardan birinin, ötekinin sınırladığı bir yüzeyi kestiği noktaları işaretleriyle sayar. Madde 2'deki kesişimin transversal olduğunu gösterin ve $q$ üzerindeki lifle $N$ üzerindeki lifin bağlanma sayısının $\pm 1$ olduğu sonucuna varın.
:::

::: exercise exr:sie-whitney {level=4 source=whitney1944b}
Whitney şemsiyesi, $\mathbb{R}^2$'den $\mathbb{R}^3$'e giden $W(x, y) = (x^2, xy, y)$ dönüşümüdür.

1. $W$'nin orijin dışında her noktada bir daldırma olduğunu gösterin.
2. $W$'nin görüntüsünün $\{ (X, Y, Z) : Y^2 = XZ^2, X \ge 0 \}$ kümesi olduğunu gösterin.
3. $p \ne p'$ olmak üzere $W(p) = W(p')$ eşitliğinin yalnızca $p = (x, 0)$ ve $p' = (-x, 0)$ için sağlandığını gösterin. Böylece görüntü, $X > 0$ yarı ekseni boyunca kendini keser.
4. Whitney, bir yüzeyin $\mathbb{R}^3$ içine giden bir dönüşümünün, daldırma olmadığı her noktanın yakınında uygun haritalarda bu biçimi alacak şekilde küçük bir miktar değiştirilebileceğini gösterdi. Hiçbir küçük değişiklik böyle bir noktayı neden ortadan kaldıramaz? Bu noktanın yakınındaki çift nokta sayısını düşünün.
:::

::: exercise exr:sie-compute {level=2 compute=true}
`examples/G4/rank` paketini kullanın.

1. @eq:sie-upright-torus içindeki $X$ parametrizasyonu üzerinde, açıların karesinden seçilen $1000$ rastgele noktada, $h = 10^{-5}$ ve $\tau = 10^{-6}$ ile `RankAt` kullanın. $dX$'in tekil değerlerinin $2 + \cos v$ ve $1$ olduğunu elle gösterin ve `SingularValues` ile karşılaştırın.
2. `TorusHeight` üzerinde, her kenarda $n = 20$, $50$ ve $200$ noktalı ızgaralarla `Critical` çalıştırın. Kritik noktaların listesi $n$'ye bağlı mıdır?
3. Yüksekliğe $0.3\cos u$ terimini ekleyin: $\hat{h}(u, v) = (2 + \cos v)\sin u + 0.3\cos u$. `Critical` kaç kritik nokta buluyor ve kritik değerler nelerdir?
:::

::: exercise exr:sie-lean {level=2 lean=true}
Mathlib, boyutu $n + 1$ olan gerçek bir iç çarpım uzayı $E$'nin birim küresinin, stereografik haritalarla, boyutu $n$ olan pürüzsüz bir manifold olduğunu ispatlar. Küreden $E$ içine içerme dönüşümünün pürüzsüz olduğunu gösterin.

```lean
open Metric Module in
open scoped Manifold ContDiff in
example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E] {n : ℕ}
    [Fact (finrank ℝ E = n + 1)] :
    ContMDiff (𝓡 n) 𝓘(ℝ, E) ∞ ((↑) : sphere (0 : E) 1 → E) := by
  sorry
```
:::

::: lean exr:sie-lean
:::
