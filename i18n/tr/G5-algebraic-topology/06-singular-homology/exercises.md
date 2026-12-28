---
title: "Alıştırmalar"
source: content/G5-algebraic-topology/06-singular-homology/exercises.md
source_hash: "e9326704"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:shom-dd-triangle {level=1}
$X$, $\{ 0, 1, 2 \}$'nin boş olmayan bütün alt kümelerinin sıralı simpleksel kompleksi olsun.

1. $\partial [0, 1, 2]$ ve $\partial \partial [0, 1, 2]$'yi terim terim yazın ve her köşenin zıt işaretlerle iki kez geçtiğini kontrol edin.
2. $\partial_1$ ve $\partial_2$'nin @ex:shom-triangle örneğindeki tabanlara göre $D_1$ ve $D_2$ matrislerini yazın ve $D_1 D_2 = 0$ olduğunu kontrol edin.
3. $X$'in homolojisini bulun ve cevabı @cor:shom-contractible ile açıklayın.
:::

::: exercise exr:shom-three-points {level=1}
$X = \{ p, q, r \}$ ayrık topolojiyle verilsin.

1. $X$'in bütün tekil $n$-simplekslerini betimleyin ve $C(X)$'in, bir noktanın kompleksinin üç kopyasının direkt toplamı olduğunu gösterin.
2. Bütün $n$ için $H_n(X)$ ve $\tilde{H}_n(X)$'i bulun.
3. $\mathbb{Q}$, $\mathbb{R}$'nin alt uzay topolojisiyle verilmek üzere $H_0(\mathbb{Q})$'yu bulun.
:::

::: exercise exr:shom-triangle-boundary {level=1}
Bir üçgenin sınırı bir çemberdir.

1. Köşeleri $0$, $1$, $2$ ve ayrıtları $[0, 1]$, $[0, 2]$, $[1, 2]$ olan kompleksin simpleksel homolojisini @alg:shom-homology ile hesaplayın.
2. Çemberin bir köşeli ve bir ayrıtlı Delta kompleksi için hesaplayın.
3. İki köşesi $u$, $w$ ve ikisi de $u$'dan $w$'ye giden iki ayrıtı olan Delta kompleksi için hesaplayın. Her durumda $H^\Delta_1$'in bir üretecini verin.
:::

::: exercise exr:shom-euler-count {level=1}
Yirmiyüzlü için ve $6$ köşeyle $6$ üçgene bölünmüş $S^1 \times I$ silindiri için $V - E + F$'yi hesaplayın. $S^2$'nin ve $S^1$'in Betti sayılarını ve @eq:shom-euler eşitliğini kullanarak iki değeri de açıklayın.
:::

::: exercise exr:shom-lean-triangle {level=1 lean=true}
$[0, 1, 2]$ üçgeninin sınırı için $D_1 D_2 = 0$ olduğunu Lean'de ispatlayın. `d1`'in satırları $0$, $1$, $2$ köşeleri, sütunları $[0, 1]$, $[0, 2]$, $[1, 2]$ ayrıtlarıdır. `d2` sütunu $\partial [0, 1, 2] = [1, 2] - [0, 2] + [0, 1]$'dir.

```lean
import Mathlib.LinearAlgebra.Matrix.Notation

def d1 : Matrix (Fin 3) (Fin 3) ℤ := !![-1, -1, 0; 1, 0, -1; 0, 1, 1]

def d2 : Matrix (Fin 3) (Fin 1) ℤ := !![1; -1; 1]

example : d1 * d2 = 0 := by
  sorry
```
:::

::: lean exr:shom-lean-triangle
:::

::: exercise exr:shom-wedge {level=2}
$S^1 \vee S^1$'e, bir $v$ köşesi ile $a$ ve $b$ diye iki ayrıtı olan Delta kompleksi yapısını verin.

1. Simpleksel homolojisini hesaplayın.
2. Ona, olabildiğince az köşeyle bir simpleksel kompleks yapısı verin ve @alg:shom-homology ile yeniden hesaplayın.
3. @cor:shom-h1-examples sonucunu kullanarak $H_1$'i kontrol edin. $\pi_1$'in hangi elemanları Hurewicz homomorfizmasının çekirdeğindedir?
:::

::: exercise exr:shom-klein-again {level=2}
Klein şişesi aynı zamanda $a a b b$ kelimesiyle karedir (@prop:cw-klein-rp2 onun $\mathbb{R}P^2 \# \mathbb{R}P^2$ olduğunu gösterir).

1. Karenin tek bir köşegenle bölünmesinin bir Delta kompleksi vermediğini gösterin: iki üçgenden birinin üç oku bir çevrim boyunca döner. Bunun yerine kareyi, merkezde yeni bir köşeyle, iki köşegenle dört üçgene bölün ve her üçgende merkezi sona koyun.
2. Simpleksel homolojisini hesaplayın ve @prop:shom-klein ile karşılaştırın.
3. Sınıfının mertebesi $2$ olan bir $1$-çevrim bulun ve onu kare üzerinde çizin.
:::

::: exercise exr:shom-chain-homotopic {level=2}
$C$ ve $D$ zincir kompleksleri olsun.

1. Zincir homotopisinin, $C \to D$ zincir dönüşümleri üzerinde bir denklik bağıntısı olduğunu gösterin.
2. $s$ ile $f \simeq f'$ ise ve $g \colon D \to E$ bir zincir dönüşümü ise $g s$ ile $g f \simeq g f'$ olduğunu gösterin.
3. $C$, $1$ ve $0$ derecelerinde $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to 0$ olsun. $H_1(C) = 0$ üzerinde ikisi de aynı dönüşümü indüklediği hâlde, $C$'nin birim dönüşümünün $0$'a zincir homotop olmadığını gösterin. $H_0(C)$ üzerinde hangi dönüşümleri indüklerler?
:::

::: exercise exr:shom-reduced-point {level=2}
1. Bir noktanın genişletilmiş zincir kompleksini yazın ve tam olduğunu doğrudan gösterin.
2. Bütün $n$ için $\tilde{H}_n(X) = 0$ olmasının, ancak ve ancak $X$ yol bağlantılı ise ve bütün $n \ge 1$ için $H_n(X) = 0$ ise geçerli olduğunu gösterin.
3. $x_0 \in X$ olsun. $\tilde{H}_n(X)$'in, $C(X) / C(\{ x_0 \})$ bölüm kompleksinin homolojisine izomorf olduğunu gösterin. Bir retraksiyon olan $X \to \{ x_0 \}$ sabit dönüşümünü kullanın.
:::

::: exercise exr:shom-mobius {level=2}
Möbius şeridi, $(0, t) \sim (1, 1 - t)$ ile $[0, 1]^2$ karesidir.

1. Onu iki üçgene bölün ve ona bir Delta kompleksi yapısı verin.
2. Simpleksel homolojisini hesaplayın.
3. $S^1$'in, @thm:shom-homotopy-invariance ve @cor:shom-h1-examples ile verilen homolojisiyle karşılaştırın. Şeridin kenarı boyunca giden hangi $1$-çevrim bir üretecin iki katına homologdur?
:::

::: exercise exr:shom-dunce-hat {level=2}
Soytarı şapkası (dunce hat), üç ayrıtı $a a a^{-1}$ kelimesiyle yapıştırılmış üçgendir.

1. Üçgeni, sonuç bir Delta kompleksi olacak biçimde üçgenlere bölün. Olabildiğince az üçgen kullanın.
2. Simpleksel homolojisini hesaplayın.
3. @thm:shom-hurewicz ve @prop:cw-presentation ile $H_1$'i kontrol edin. Soytarı şapkası büzülebilirdir. Bu, cevabınızla tutarlı mı?
:::

::: exercise exr:shom-compute-snf {level=2 compute=true}
`examples/G5/homology/homology.go` dosyasındaki `Boundary`, `SNF` ve `Homology` fonksiyonlarını kullanın.

1. @fig:cw-triangulation içindeki $7$ köşeli simidin, @sec:shom-simplicial kısmındaki $6$ köşeli projektif düzlemin ve $4$-simpleksin sınırının homolojisini hesaplayın.
2. Her sınır matrisinin değişmez çarpanlarını yazdırın ve her durumda @eq:shom-euler eşitliğini kontrol edin.
3. $7$ köşeli simitten bir üçgen çıkarın ve yeniden hesaplayın. $b_1$ değeri $2$ olarak kalırken $b_2$'nin neden $0$'a düştüğünü açıklayın.
:::

::: exercise exr:shom-prism-proof {level=3}
Bu alıştırma, @thm:shom-homotopy-invariance teoremini düşük derecelerde prizmayla kontrol eder.

1. $n = 1$ için $P \sigma$'yı iki tekil $2$-simpleks olarak yazın ve sınırlarının altı ayrıtını işaretleriyle listeleyin. $\partial P \sigma + P \partial \sigma = g \circ \sigma - f \circ \sigma$ olduğunu kontrol edin.
2. $n = 2$ için $P \sigma$'yı üç tekil $3$-simpleks olarak yazın ve aynı özdeşliği kontrol edin. On iki yüzü @fig:shom-prism üzerinde çizin.
3. @prop:shom-prism önermesini kullanmadan, madde 1 ve 2'den $H_1$ için @thm:shom-homotopy-invariance teoremini çıkarın.
:::

::: exercise exr:shom-hurewicz-proof {level=3}
$X$ yol bağlantılı olsun ve $\Phi$ ile $\gamma_x$, @thm:shom-hurewicz teoreminin ispatındaki gibi olsun.

1. $\Phi$'nin $Z_1(X)$'e kısıtlamasının bir $\bar{\Phi} \colon H_1(X) \to \pi_1(X, x_0)^{\mathrm{ab}}$ homomorfizması indüklediğini gösterin.
2. $\bar{h}$, $h$'nin değişmelileştirme üzerinde indüklediği dönüşüm olmak üzere, $\bar{\Phi} \circ \bar{h}$'nin birim dönüşüm olduğunu gösterin.
3. $h$'nin örten olduğunun ispatındaki hesapla, $\bar{h} \circ \bar{\Phi}$'nin birim dönüşüm olduğunu gösterin.
4. $\bar{\Phi}$'nin $\gamma_x$ yollarının seçimine bağlı olmadığını gösterin.
:::

::: exercise exr:shom-torus-ranks {level=3}
$X$, $7$ modülünde $\{ i, i+1, i+3 \}$ ve $\{ i, i+2, i+3 \}$ üçgenleriyle @fig:cw-triangulation içindeki $7$ köşeli simit olsun.

1. $1$-iskelet $7$ köşeli bağlantılı bir çizge olduğundan $r_1 = 6$ olduğunu gösterin.
2. $2$-çevrimlerin, rankı $1$ olan bir grup oluşturduğunu gösterin: bir $2$-çevrimin bir üçgendeki katsayısı $m$ ise komşularındaki katsayısı $\pm m$'dir. $r_2 = 13$ sonucuna varın.
3. $b_1 = 2$ olduğunu çıkarın ve @thm:shom-simplicial-singular ve @cor:shom-h1-examples ile $H_1$'de burulma olmadığını gösterin.
:::

::: exercise exr:shom-genus-two {level=3}
$M_2$ yüzeyi, $a_1 b_1 a_1^{-1} b_1^{-1} a_2 b_2 a_2^{-1} b_2^{-1}$ kelimesiyle sekizgendir.

1. Sekizgeni, aynı köşeden çıkan köşegenlerle $6$ üçgene bölün. Bir köşesi, $9$ ayrıtı ve $6$ üçgeni olan sonucun, her üçgenin köşelerinin uygun bir sırası için bir Delta kompleksi olduğunu gösterin.
2. Simpleksel homolojisini hesaplayın.
3. $\chi = -2$ olduğunu kontrol edin ve @sec:shom-comparison kısmındaki tabloyla karşılaştırın.
:::

::: exercise exr:shom-poincare1900 {level=4 source=poincare1900}
Poincaré [@poincare1900] Betti sayılarını asal modüllerdeki geliş matrislerinden hesapladı ve farklı asal modüllerdeki sayımlar uyuşmadığında burulma katsayılarını buldu. $C$, $C_n = \mathbb{Z}^{c_n}$ olan bir zincir kompleksi ve $p$ bir asal olsun. Sınır matrislerini $p$ modülünde indirgeyin ve $b_n^{(p)}$, $\mathbb{Z}/p$ cismi üzerindeki homolojinin boyutu olsun.

1. $t_n(p)$, $H_n(C)$'nin $p$'ye bölünen burulma katsayılarının sayısı olmak üzere, $b_n^{(p)} = b_n + t_n(p) + t_{n-1}(p)$ olduğunu gösterin.
2. $\mathbb{R}P^2$ ve Klein şişesi için $b_n^{(2)}$ ve $b_n^{(3)}$'ü bulun.
3. Her $p$ asalı için $\sum_n (-1)^n b_n^{(p)} = \sum_n (-1)^n b_n$ olduğunu gösterin.
4. Projektif düzlemin ve bir noktanın $\mathbb{Q}$ üzerindeki Betti sayıları aynıdır. Hangi asal onları birbirinden ayırır?
:::

::: exercise exr:shom-noether1925 {level=4 source=noether1925}
Noether [@noether1925], Betti sayılarının ve burulma katsayılarının bir grubun değişmezleri olduğuna ve grupların sayılardan daha fazla bilgi taşıdığına dikkat çekti. İşte bu ek bilginin üç örneği.

1. $S^1$'in $z \mapsto z^2$ dönüşümünün $H_1(S^1) \cong \mathbb{Z}$ üzerinde $2$ ile çarpmayı indüklediğini gösterin. İki çemberin Betti sayıları bu dönüşümü görebilir mi?
2. $i \colon S^1 \to T^2$, @fig:shom-torus-delta içindeki $a$ çemberinin içerme dönüşümü ve $q \colon T^2 \to S^1$, $a$ çemberi üzerine izdüşüm olsun. $H_1$ üzerinde $i_*$ ve $q_*$'ı hesaplayın.
3. $f \colon K \to S^1$ bir dönüşüm olsun. $H_1(K)$'nin burulması üzerinde $f_*$'ın $0$ olduğunu gösterin. Klein şişesinin çember demeti yapısını kullanarak, $f_*$'ı örten olan bir $K \to S^1$ dönüşümünün var olduğunu gösterin.
4. $H_1(X) \cong \pi_1(X, x_0)^{\mathrm{ab}}$ gibi bir ifadenin neden yalnızca Betti sayıları ve burulma katsayılarıyla ifade edilemeyeceğini açıklayın.
:::
