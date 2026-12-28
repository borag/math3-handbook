---
title: Retraksiyonlar ve deformasyon retraksiyonları
source: content/G5-algebraic-topology/01-homotopy/04-htpy-retraction.md
source_hash: "98dff996"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:htpy-equivalence içindeki her örnekte bir uzay bir alt uzaya büzülür ve alt uzayın noktaları yerinden oynamaz. Bu kısım bu durumu adlandırır ve onu delinmiş simit, tarak uzayı ve teta çizgesi üzerinde kullanır.

## Retraksiyonlar

::: definition def:htpy-retraction (Alt uzaya retraksiyon)
$A \subseteq X$ olsun. Her $a \in A$ için $r(a) = a$ olan bir $r \colon X \to A$ dönüşümüne $A$ üzerine bir **alt uzaya retraksiyon** (retraction onto a subspace) denir. Böyle bir dönüşüm varsa $A$, $X$'in bir retraktıdır.
:::

::: lean def:htpy-retraction
:::

$i \colon A \to X$ içerme dönüşümüyle koşul $r i = \mathrm{id}_A$ demektir. $X$'in her noktası, sabit dönüşümle $X$'in bir retraktıdır. $S^{n-1}$ küresi, $x \mapsto x / |x|$ ile $\mathbb{R}^n \setminus \{ 0 \}$ kümesinin bir retraktıdır. Her $[a, b]$ kapalı aralığı, $x < a$ noktalarını $a$'ya ve $x > b$ noktalarını $b$'ye gönderen dönüşümle $\mathbb{R}$'nin bir retraktıdır. Sonraki önerme gereğince $[0, 1)$ aralığı $\mathbb{R}$'nin bir retraktı değildir.

::: proposition prop:htpy-retract-closed (Retraktlar kapalıdır)
Bir Hausdorff uzayının retraktı kapalıdır.
:::

::: lean prop:htpy-retract-closed
:::

İspat @exr:htpy-retract-closed alıştırmasındadır: $A$ retraktı, $r(x) = x$ olan $x$ noktalarının kümesidir. Daha zor bir soru, $S^1$'in $D^2$ diskinin bir retraktı olup olmadığıdır. Bölüm 2 böyle olmadığını gösterir. Dolayısıyla $S^1$'in birim dönüşümü $D^2$'ye genişletilemez ve sıfıra homotop değildir (@prop:htpy-nullhomotopic-extends).

::: definition def:htpy-deformation-retraction (Deformasyon retraksiyonu)
$A \subseteq X$ olsun. $H_0 = \mathrm{id}_X$, $H_1(X) \subseteq A$ ve her $a \in A$ ile her $t$ için $H(a, t) = a$ olan bir $H \colon X \times I \to X$ homotopisine $X$'in $A$ üzerine bir **deformasyon retraksiyonu** (deformation retraction) denir. Böyle bir homotopi varsa $A$, $X$'in bir deformasyon retraktıdır.
:::

::: lean def:htpy-deformation-retraction
:::

$A$'nın noktaları yalnızca sonda değil, homotopinin tamamı boyunca sabit kalır. Bazı kitaplar buna güçlü deformasyon retraksiyonu der ve daha kısa adı $A$'yı yalnızca $t = 1$ anında sabit tutan homotopi için kullanır.

::: lemma lem:htpy-deformation-equivalence (Deformasyon retraktları aynı homotopi tipine sahiptir)
$H$, $X$'in $A$ üzerine bir deformasyon retraksiyonu ise $r = H_1$, $A$ üzerine bir retraksiyondur ve $i \colon A \to X$ içerme dönüşümü, homotopi tersi $r$ olan bir homotopi denkliğidir.
:::

::: proof
$H_1$, $X$'i $A$'ya gönderir ve $A$'nın her noktasını sabit tutar. Bu yüzden bir retraksiyondur ve $r i = \mathrm{id}_A$ olur. $H$ homotopisi $\mathrm{id}_X$'ten $i r$'ye gider.
:::

::: lean lem:htpy-deformation-equivalence
:::

@prop:htpy-punctured-space ve @ex:htpy-mobius içindeki ispatlar deformasyon retraksiyonları kurar: $\mathbb{R}^n \setminus \{ 0 \}$'ın $S^{n-1}$ üzerine ve Möbius şeridinin orta çemberi üzerine. @sec:htpy-equivalence içindeki $P$ tarak uzayı için $t \le \tfrac12$ olduğunda $H((x, y), t) = (x, (1 - 2t) y)$ alın; bu, her dişi tabana doğru indirir. $t \ge \tfrac12$ olduğunda $H((x, y), t) = ((2 - 2t) x, 0)$ alın; bu da tabanı $(0, 0)$ noktasına taşır. İki formül de $P$ içinde kalır, $t = \tfrac12$ anında aynı değeri verir ve $(0, 0)$ noktasını sabit tutar. Böylece yapıştırma lemması gereğince $H$, $P$'nin $(0, 0)$ üzerine bir deformasyon retraksiyonudur ve $P$ büzülebilirdir.

## Delinmiş simit

::: example ex:htpy-punctured-torus (Bir noktası çıkarılmış simit ve Klein şişesi)
$a b a^{-1} b^{-1}$ kelimesiyle $Q = [-1, 1]^2$ karesini alın ve simitte $0$ merkezinden gelen $p$ noktasını çıkarın. $\| x \| = \max(|x_1|, |x_2|)$ olsun; böylece $Q$'nun sınırı $\| x \| = 1$ kümesidir. Şu homotopi
$$ J(x, t) = (1 - t) x + t \frac{x}{\| x \|} $$
$Q \setminus \{ 0 \}$'ın her noktasını ışını boyunca dışarı, sınıra iter ve her sınır noktasını her $t$ için sabit tutar (@fig:htpy-punctured-torus). Kelime yalnızca sınır noktalarını yapıştırır, bu yüzden $J$ yapıştırmaya uyar.

@cor:htpy-quotient-homotopy sonucunu uygulamak için $T^2 \setminus \{ p \}$ üzerine bir bölüm dönüşümü gerekir. $q \colon Q \to T^2$ bölüm dönüşümü olsun. $U = Q \setminus \{ 0 \} = q^{-1}(T^2 \setminus \{ p \})$ kümesi $Q$'da açıktır ve $q^{-1}(y)$ kümelerinin bir birleşimidir. Bu yüzden $q$'nun $U$'ya kısıtlaması $q(U)$ üzerine bir bölüm dönüşümüdür: $V \subseteq q(U)$ ise ve $q^{-1}(V)$, $U$'da açıksa, $q^{-1}(V)$ $Q$'da açıktır, dolayısıyla $V$ açıktır. Böylece $J$, $T^2 \setminus \{ p \}$'ın $\partial Q$ sınırının görüntüsü üzerine bir deformasyon retraksiyonunu verir.

$\partial Q$ kümesi $Q$'da kapalıdır ve $q^{-1}(y)$ kümelerinin bir birleşimidir. Aynı argüman kapalı kümelerle uygulanınca $q$'nun $\partial Q$'ya kısıtlamasının $q(\partial Q)$ üzerine bir bölüm dönüşümü olduğunu gösterir. $\partial Q$'yu $S^1 \vee S^1$ üzerine götüren dönüşüm, iki $a$ kenarını birinci çemberin çevresinde bir kez, iki $b$ kenarını ikinci çemberin çevresinde bir kez dolaştırsın. Kelime dört köşeyi tek bir noktaya yapıştırdığı için bu dönüşüm $q$ ile aynı noktaları yapıştırır. Böylece sürekli ve birebir örten bir $q(\partial Q) \to S^1 \vee S^1$ dönüşümü elde edilir (@thm:spq-quotient-universal). Bu dönüşüm kompakt bir uzaydan Hausdorff bir uzaya gittiği için @thm:tcpt-homeomorphism gereğince bir homeomorfizmadır. Demek ki $T^2 \setminus \{ p \} \simeq S^1 \vee S^1$ olur. Klein şişesinin $a b a b^{-1}$ kelimeli karesi de dört köşesini tek bir noktaya yapıştırır. Bu yüzden aynı ispat, bir noktası çıkarılmış Klein şişesinin de $S^1 \vee S^1$ homotopi tipine sahip olduğunu gösterir.
:::

::: figure fig:htpy-punctured-torus {fig=g5-htpy-punctured-torus width=0.9}
(a) Merkezi çıkarılmış simit karesi. Delik çizim için büyütülmüştür. Oklar her noktayı ışını boyunca dışarı, sınıra iter. (b) $a b a^{-1} b^{-1}$ kelimesiyle sınır. Dört köşenin hepsi tek bir noktaya yapıştırılır, bu yüzden iki $a$ kenarı ve iki $b$ kenarı, tek ortak noktası olan iki çember, yani sekiz şekli $S^1 \vee S^1$ olur.
:::

Böylece bir noktası çıkarılmış simit ile bir noktası çıkarılmış Klein şişesi, iki yüzey farklı olduğu hâlde aynı homotopi tipine sahiptir. Projektif düzlemde $abab$ karesinin iki köşe sınıfı vardır ve sınırın görüntüsü tek bir çemberdir (@exr:htpy-projective-minus-point).

## Tarak uzayına yeniden bakış

Büzülebilir bir uzayın bazı noktaları üzerine bir deformasyon retraksiyonu vardır, ama belki hepsi üzerine yoktur.

::: proposition prop:htpy-comb-no-retraction (Tarak uzayı ve (0, 1) noktası) {lean="none: this library has not stated it yet"}
$P$ tarak uzayının $(0, 1)$ noktası üzerine bir deformasyon retraksiyonu yoktur.
:::

::: proof
$H$ böyle bir retraksiyon olsun ve $c = (0, 1)$ alalım. $U$, $P$'nin ikinci koordinatı $\tfrac12$'den büyük olan noktalarının kümesi olsun (@fig:htpy-comb). $U$, $P$'de açıktır ve $c$'yi içerir. Her $t$ için $H(c, t) = c$ olduğundan, $P \times I$'nın $H^{-1}(U)$ açık kümesi $\{ c \} \times I$'yı içerir. $I$ kompakt olduğundan tüp lemması (@thm:tcpt-tube) gereğince $P$'nin $c \in W$ ve $H(W \times I) \subseteq U$ olan bir $W$ açık kümesi vardır. $x_n \to c$ olduğundan $W$, bir $n$ için $x_n = (1/n, 1)$ noktasını içerir. O zaman $t \mapsto H(x_n, t)$, $U$ içinde $x_n$'den $H_1(x_n) = c$'ye giden bir yoldur.

Ama $S = \{ 1/n \} \times (\tfrac12, 1]$ kümesi, yani $x_n$ içinden geçen dişin üst kısmı, $U$'da hem açık hem kapalıdır. $U$'da kapalıdır, çünkü $U$'nun birinci koordinatı $1/n$ olan noktalarının kümesidir. $U$'da açıktır, çünkü $U$'nun birinci koordinatı $1/(n + 1)$'den büyük ve $1/(n - 1)$'den küçük olan noktalarının kümesidir; burada $1/0$, $2$ demektir. $S$ kümesi $x_n$'yi içerir, $c$'yi içermez. Bir yolun görüntüsü bağlantılı olduğundan, $U$ içinde $x_n$'yi $c$'ye bağlayan hiçbir yol yoktur.
:::

::: figure fig:htpy-comb {fig=g5-htpy-comb width=0.75}
$x = 0$ ve $n = 1, \dots, 12$ için $x = 1/n$ konumlarında dişleri olan tarak uzayı. Taralı bant, $y > 1/2$ olan noktaların $U$ açık kümesidir. $x = 1/n$ konumundaki her diş ucu $U$'da hem açık hem kapalıdır. $x_n = (1/n, 1)$ noktaları $(0, 1)$'e yaklaşır, ama $(0, 1)$'i sabit tutan bir homotopinin onları $U$ içinde $(0, 1)$'e taşıması gerekirdi ve $U$ içinde bunu yapan bir yol yoktur.
:::

Yani tarak uzayı büzülebilirdir ve $(0, 0)$ üzerine bir deformasyon retraksiyonu vardır, ama $(0, 1)$ üzerine yoktur. Bunun nedeni, uzayın $(0, 1)$ yakınında yerel yol bağlantılı olmamasıdır. Kesim II'deki hücre kompleksleri için bu olamaz: @sec:htpy-extension bunların homotopi genişleme özelliğine sahip olduğunu belirtir ve bu durumda büzülebilir bir kompleksin her köşesi üzerine bir deformasyon retraksiyonu vardır (@prop:htpy-hep-retract).

## Teta çizgesi

$\Theta$ teta çizgesinin $p$ ve $q$ olmak üzere iki köşesi ve $p$'den $q$'ya giden $a$, $b$, $c$ olmak üzere üç ayrıtı vardır. Bir uzay olarak, üç $0$ noktasının $p$'ye ve üç $1$ noktasının $q$'ya gittiği, $I$'nın üç kopyasının bölüm uzayıdır.

::: proposition prop:htpy-theta (Teta çizgesi ve sekiz şekli) {lean="none: this library has no graphs as spaces yet"}
Teta çizgesi ile sekiz şekli aynı homotopi tipine sahiptir.
:::

$c$ ayrıtını bir noktaya çökerten $\varphi \colon \Theta \to S^1 \vee S^1$ dönüşümü bir homotopi denkliğidir. Bunu ve onunla birlikte @prop:htpy-theta ifadesini, @sec:htpy-extension kısmı $(\Theta, c)$ çiftinin bir özelliğiyle ispatlar.

::: check chk:htpy-retraction
1. $\{ 0, 1 \}$ kümesi $[0, 1]$'in bir retraktı mıdır? $\mathbb{R} \setminus \{ \tfrac12 \}$'nin bir retraktı mıdır?
2. $S^1 \times I$ silindirinin $S^1 \times \{ 0 \}$ çemberi üzerine bir deformasyon retraksiyonunu yazın.
3. $T = [-1, 1] \times \{ 1 \} \cup \{ 0 \} \times [0, 1]$ harfinin $\{ 0 \} \times [0, 1]$ gövdesi üzerine bir deformasyon retraksiyonunu yazın.
:::
