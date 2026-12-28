---
title: "Alıştırmalar"
source: content/G5-algebraic-topology/05-cw-complexes-surfaces/exercises.md
source_hash: "f5eabf72"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:cw-product-cells {level=1}
Bir çembere $m$ köşeli ve $m$ ayrıtlı yapıyı, ikinci bir çembere $n$ köşeli ve $n$ ayrıtlı yapıyı verin. $S^1 \times S^1$ üzerindeki çarpım yapısının her boyutta kaç hücresi vardır? Alterne sayımın $0$ olduğunu kontrol edin. $m$ ve $n$'nin hangi değerleri @fig:cw-skeleta içindeki yapıyı verir?
:::

::: exercise exr:cw-genus-two-word {level=1}
@prop:cw-sum-words ile $M_2$ yüzeyi için bir sekizgen kelimesi yazın. Sekiz köşenin hepsinin tek bir sınıfta olduğunu ve $\chi = -2$ olduğunu @alg:cw-word ile kontrol edin. Sonra @prop:cw-presentation ile $\pi_1(M_2)$'nin bir sunumunu yazın.
:::

::: exercise exr:cw-rp2-cells {level=1}
$\mathbb{R}P^2$'ye @prop:cw-projective önermesindeki yapıyı verin. Üç hücresini, $\mathbb{R}^3$'ün başlangıç noktasından geçen doğruların kümeleri olarak betimleyin. $\mathbb{R}P^1$'i $[\cos \theta, \sin \theta] \mapsto e^{2 i \theta}$ ile $S^1$'e özdeşleştirin ve $2$-hücrenin yapıştırma dönüşümünü bir $S^1 \to S^1$ dönüşümü olarak yazın. @prop:cw-presentation önermesinden $\pi_1(\mathbb{R}P^2)$'yi bulun.
:::

::: exercise exr:cw-lean-closed-cell {level=1 lean=true}
Bir CW kompleksinin her kapalı hücresinin kompakt olduğunu Lean'de ispatlayın. Mathlib'de bir CW kompleksi, bir topolojik uzayda, `CWComplex C` örneği olan bir `C` kümesidir. `cell C n` tipi $n$-hücrelerini indeksler ve `closedCell n i`, `i` hücresinin kapalı hücresidir.

```lean
import Mathlib.Topology.CWComplex.Classical.Basic

open Topology RelCWComplex

example {X : Type*} [TopologicalSpace X] (C : Set X) [CWComplex C] (n : ℕ) (i : cell C n) :
    IsCompact (closedCell n i) := by
  sorry
```
:::

::: lean exr:cw-lean-closed-cell
:::

::: exercise exr:cw-sphere-word {level=2}
$a a^{-1}$ kelimesinin çokgenini, köşeleri $1$ ve $-1$ olan $D^2$ kapalı diski olarak alın; böylece yapıştırma, $z \in S^1$ için $z$ ile $\bar{z}$'yi özdeşleştirir. $(x, y) \in D^2$ için $\rho = \sqrt{1 - x^2}$ olsun ve şu dönüşümü alın:
$$ f(x, y) = \bigl( x, \ \rho \cos(\pi y / \rho), \ \rho \sin(\pi y / \rho) \bigr) \quad (\rho > 0) , \qquad f(\pm 1, 0) = (\pm 1, 0, 0) . $$
$f$'nin $S^2$ üzerine, tam olarak $S^1$'in $z$ ve $\bar{z}$ noktalarını yapıştıran sürekli bir dönüşüm olduğunu gösterin. $X_{a a^{-1}} \cong S^2$ sonucunu çıkarın.
:::

::: exercise exr:cw-cpn-cells {level=2}
$\mathbb{C}P^1 \to S^2 \subseteq \mathbb{C} \times \mathbb{R}$ dönüşümü şöyle verilsin:
$$ [z_0, z_1] \mapsto \frac{\bigl( 2 z_0 \bar{z}_1, \ |z_0|^2 - |z_1|^2 \bigr)}{|z_0|^2 + |z_1|^2} $$
Bu dönüşümün iyi tanımlı ve bir homeomorfizma olduğunu gösterin. $\mathbb{C}P^2$'nin $4$-hücresinin @prop:cw-projective önermesindeki yapıştırma dönüşümünü bir $S^3 \to S^2$ dönüşümü olarak yazın ve örten olduğunu kontrol edin.
:::

::: exercise exr:cw-s-infinity {level=2}
Bu alıştırma, $S^\infty$'un büzülebilir olduğunun ikinci bir ispatını verir.

1. $S^\infty$'daki her ilmeğin bir $S^n$ içinde olduğunu göstermek için @thm:cw-compact-finite teoremini kullanın. $S^\infty$'un basit bağlantılı olduğunu çıkarın.
2. $O(x) = (0, x_1, 0, x_2, 0, x_3, \ldots)$ olsun. $x \in S^\infty$ ve $t \in I$ için $(1 - t) x + t O(x) \neq 0$ olduğunu ve $\cos(\pi t / 2) O(x) + \sin(\pi t / 2) e_1$'in bir birim vektör olduğunu gösterin.
3. Bu iki formülü kullanarak $S^\infty$'un bir büzülmesini kurun ve @prop:cw-s-infinity önermesinin ispatındaki gibi sürekli olduğunu kontrol edin.
:::

::: exercise exr:cw-name-words {level=2}
$a b c d a^{-1} b^{-1} c^{-1} d^{-1}$, $a b c a^{-1} c b$ ve $a b a c b c$ kelimelerinin $V$'sini, $\chi$'sini ve türünü @alg:cw-word ile, elle bulun. Yüzeylerini @thm:cw-classification ile adlandırın. Sonra cevapları `examples/G5/surfaces/surfaces.go` dosyasındaki `Classify` fonksiyonuyla kontrol edin.
:::

::: exercise exr:cw-rpn-subcomplexes {level=2}
@prop:cw-projective önermesindeki yapıyla $\mathbb{R}P^n$'nin bütün alt komplekslerini bulun. Sonra her boyutta iki hücreli yapıyla $S^n$'nin bütün alt komplekslerini bulun ve sayın.
:::

::: exercise exr:cw-compute-words {level=2 compute=true}
`examples/G5/surfaces/surfaces.go` dosyasındaki `NormalForm` ve `Words` fonksiyonlarını kullanın.

1. @exr:cw-name-words alıştırmasındaki üç kelime ve @exr:cw-reduce-by-hand alıştırmasındaki kelime için `NormalForm` fonksiyonunun adımlarını yazdırın.
2. $n \le 4$ için, harfleri ilk kez alfabe sırasıyla ve $+1$ üssüyle geçen $n$ çiftli kelimeleri yüzeylerine göre ayırarak sayın.
3. Kürenin sayıları $1, 2, 5, 14$'tür. Bu listedeki $S^2$ kelimelerinin, hiçbir iki çiftin çaprazlaşmadığı yönlendirilebilir kelimeler olduğunu gösterin. Kelime $a \ldots b \ldots a^{-1} \ldots b^{-1}$ biçimindeyse $a$ ve $b$ çiftleri çaprazlaşır.
:::

::: exercise exr:cw-earring {level=2}
$C_n$, $\mathbb{R}^2$'nin $(1/n, 0)$ noktasının çevresindeki $1/n$ yarıçaplı çember ve $H = \bigcup_{n \ge 1} C_n$ olsun. Bu, Hawaii küpesidir. $H \setminus \{ 0 \}$'ın sonsuz sayıda bileşeni olduğunu gösterin. Bir noktası çıkarılmış sonlu bir CW kompleksinin yalnızca sonlu sayıda bileşeni olduğunu gösterin. @thm:cw-compact-finite teoreminden $H$'nin bir CW kompleksine homeomorf olmadığını çıkarın.
:::

::: exercise exr:cw-hep-deformation {level=3}
$A$, bir $X$ CW kompleksinin bir alt kompleksi ve $R = X \times \{ 0 \} \cup A \times I$ olsun. $R$'nin $X \times I$'nın bir deformasyon retraktı olduğunu ispatlayın. Önce, @thm:htpy-disc-hep teoremindeki $r$ retraksiyonuna giden doğru homotopisiyle, $D^n \times \{ 0 \} \cup S^{n-1} \times I$'nın $D^n \times I$'nın bir deformasyon retraktı olduğunu gösterin. Sonra $n$-hücrelerin deformasyonunu $[2^{-n-1}, 2^{-n}]$ zaman aralığında yapın.
:::

::: exercise exr:cw-reduce-by-hand {level=3}
$w = a b a^{-1} c b^{-1} c^{-1}$ olsun. Köşelerinin sınıflarını bulun. $w$'yi @thm:cw-classification teoreminin ispatındaki adımlarla normal biçime indirgeyin. Her hamle için adımı ve kullandığı @lem:cw-moves maddesini belirtin.
:::

::: exercise exr:cw-step-four {level=3}
Bu alıştırma @thm:cw-classification teoreminin ispatının 4. adımını tamamlar. $w$, $V = 1$ olan ve her bükülmüş çifti bir $x x$ bloğu olan bir kelime olsun. $a$, bir $c d c^{-1} d^{-1}$ bloğunun parçası olmayan bükülmemiş bir çift olsun ve $w = a P a^{-1} Q$ yazın.

1. $w$'nin her bloğunun ya $P$'nin ya da $Q$'nun içinde olduğunu gösterin.
2. Hiçbir çiftin bir kenarının $P$'de ve öteki kenarının $Q$'da olmadığını varsayın. $a$'nın bitişinden $a^{-1}$'in başlangıcına kadar olan köşelerin, $a$'nın başlangıcını içermeyen bir sınıflar birleşimi oluşturduğunu gösterin. Adım 4'teki gibi bir $b$ çiftinin var olduğunu çıkarın.
3. Kulp hamlesinin $V = 1$'i ve bütün blokları koruduğunu ve adım 4'ün en çok $E / 2$ kulp hamlesinden sonra bittiğini gösterin.
4. Adım 4'ü ve adım 5'i $x x a b c d a^{-1} b^{-1} c^{-1} d^{-1}$ kelimesine uygulayın ve sonucu $\chi$ ile kontrol edin.
:::

::: exercise exr:cw-klein-diagonal {level=3}
$K$'nin $a b a b^{-1}$ karesini, birinci $a$'nın başlangıcından $b$'nin bitişine giden $c$ köşegeni boyunca kesin. İki üçgenden birini ters çevirin ve onları @lem:cw-cut-paste ile $a$ boyunca yapıştırın. Sonucun $x x y y$ biçiminde bir kelime olduğunu gösterin. @prop:cw-sum-words önermesinden @prop:cw-klein-rp2 önermesini çıkarın.
:::

::: exercise exr:cw-handle-crosscap {level=3}
1. $g \ge 1$ için $M_g \# \mathbb{R}P^2 \cong N_{2g+1}$ olduğunu göstermek için @prop:cw-three-crosscaps ve @prop:cw-sum-words önermelerini kullanın.
2. $g, h \ge 1$ için $M_g \# N_h \cong N_{2g+h}$ olduğunu çıkarın.
3. Madde 2'nin yanıtını $\chi$ ve @thm:cw-classification ile kontrol edin.
:::

::: exercise exr:cw-dehn1907 {level=4 source=dehn1907}
Dehn ve Heegaard [@dehn1907] bir yüzeyin çokgenini kesme ve yapıştırmayla bir normal biçime indirgedi. Yönlendirilemez bir yüzeyin kulplarını koruyan bir normal biçim, bir ya da iki bükülmüş blok kullanır. $H_g$, $c_1 d_1 c_1^{-1} d_1^{-1} \cdots c_g d_g c_g^{-1} d_g^{-1}$ kelimesini göstersin.

1. Her $N_h$'nin, $g \ge 0$ olan $X_{x x H_g}$ ve $X_{x x y y H_g}$ yüzeylerinden tek bir tanesine homeomorf olduğunu gösterin.
2. Bu yüzeylerin $\pi_1$'ini kelimelerden bulun ve değişmelileştirmenin bağıntıdan görülebildiğini gösterin.
3. $g \ge 1$ için $X_{x x y y H_g} \cong K \# M_g$ olduğunu gösterin.
:::

::: exercise exr:cw-brahana1921 {level=4 source=brahana1921}
Brahana [@brahana1921], her çokgen kelimesinin bir normal biçime indirgendiğinin ilk tam ispatını verdi. Üçgenlere bölünmüş bir yüzeyden başladı. $W$, yüzeyi bağlantılı olan, uzunluğu $3$ olan $F$ kelimelik bir aile olsun.

1. Üçgenlerin, birinciden sonraki her üçgenin önceki bir üçgenin bir kenarına yapıştırılan bir kenarı olacak biçimde sıralanabildiğini gösterin.
2. Onları bu sırayla yapıştırın. Sonucun, uzunluğu $F + 2$ olan tek bir kelime olduğunu gösterin.
3. Bu kelimenin köşe sınıflarının $V$ sayısının $W$'ninkiyle aynı olduğunu gösterin ve $\chi$'sinin $\chi(W)$'ye eşit olduğunu kontrol edin.
4. @fig:cw-triangulation içindeki üçgenleme için kelimenin uzunluğu nedir ve hangi yüzeyi elde edersiniz?
:::
