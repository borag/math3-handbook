---
title: "Mayer-Vietoris dizisi"
source: content/G5-algebraic-topology/07-exact-sequences-excision/05-exc-mayer-vietoris.md
source_hash: "c4da20f2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 7.1, $S^2$'nin bir çevrimini, her kalotta bir tane olmak üzere iki parçaya ayırdı. Mayer-Vietoris dizisi bu fikri, iki açık kümenin birleşimi olan her uzay için bir tam diziye dönüştürür. Bölüm 3'teki van Kampen teoreminin homolojideki benzeridir ve homolojiyi elle hesaplamanın alışılmış yoludur.

## Dizi

::: theorem thm:exc-mayer-vietoris (Mayer-Vietoris dizisi) {lean="none: the proof needs barycentric subdivision, which Mathlib does not have"}
1. $A, B \subseteq X$, içleri $X$'i örten alt uzaylar olsun. $i \colon A \cap B \to A$, $j \colon A \cap B \to B$, $k \colon A \to X$ ve $l \colon B \to X$ içerme dönüşümleri olsun. Öyle $\partial \colon H_n(X) \to H_{n-1}(A \cap B)$ homomorfizmaları vardır ki
$$ \cdots \to H_n(A \cap B) \xrightarrow{\Phi} H_n(A) \oplus H_n(B) \xrightarrow{\Psi} H_n(X) \xrightarrow{\partial} H_{n-1}(A \cap B) \to \cdots \to H_0(X) \to 0 $$
dizisi, $\Phi(x) = (i_* x, -j_* x)$ ve $\Psi(y, z) = k_* y + l_* z$ ile tamdır. $A \cap B$ boş değilse aynısı indirgenmiş homoloji için geçerlidir.
2. $X = A \cup B$ olmak üzere $A, B \subseteq X$ olsun. $A$ ve $B$'nin, $U$ ve $V$ açık kümelerinin deformasyon retraktları olduğunu ve $A \cap B$'nin $U \cap V$'nin bir deformasyon retraktı olduğunu varsayın. O zaman madde 1'deki dizi $A$ ve $B$ için tamdır.
:::

::: proof
1. $\mathcal{U} = \{ A, B \}$ olsun. $C^{\mathcal{U}}_n(X)$'in bir zinciri, $A$'nın bir $a$ zinciri ile $B$'nin bir $b$ zincirinin $a + b$ toplamıdır. Demek ki
$$ 0 \to C_\bullet(A \cap B) \xrightarrow{x \mapsto (x, -x)} C_\bullet(A) \oplus C_\bullet(B) \xrightarrow{(a, b) \mapsto a + b} C^{\mathcal{U}}_\bullet(X) \to 0 $$
dizisi sağda tamdır. $a + b = 0$ ise $a = -b$ hem $A$'nın hem $B$'nin bir zinciridir, dolayısıyla $A \cap B$'nin bir zinciridir. Demek ki dizi ortada tamdır ve solda da tamdır. Dönüşümler $\partial$ ile değişmelidir. @thm:exc-long-exact gereğince bir uzun tam dizi elde ederiz ve @prop:exc-small-chains $H^{\mathcal{U}}_n(X)$'in yerine $H_n(X)$'i koyar. İndirgenmiş homoloji için $-1$ derecesinde $\mathbb{Z}$, $\mathbb{Z} \oplus \mathbb{Z}$ ve $\mathbb{Z}$ üzerine genişletme dönüşümlerini ekleyin. Bu grupların satırı tamdır ve aynı argüman uygulanır.
2. $A \cup B$, $X$ olduğundan $U \cup V$ de $X$'tir ve $U$ ile $V$'nin içleri $X$'i örter. Madde 1, $U$ ve $V$ için diziyi verir. $A$, $B$ ve $A \cap B$'nin içerme dönüşümleri homotopi denklikleridir, dolayısıyla @thm:shom-homotopy-invariance gereğince izomorfizmalar indüklerler. $\Phi$ ve $\Psi$ ile değişmelidirler. Dizinin her grubunun yerine $A$, $B$ ya da $A \cap B$ için ona izomorf olan grubu koyun; dizi tam kalır.
:::

Bu, **homolojide Mayer-Vietoris dizisi**dir (Mayer-Vietoris sequence in homology). $\partial$ dönüşümü @fig:exc-zigzag içindeki zigzagdan gelir. $z$, $X$'in bir çevrimi olsun ve onu, altbölüntüden sonra, $u$ $A$'da ve $v$ $B$'de olmak üzere $z = u + v$ olarak yazın. O zaman $\partial [z] = [\partial u]$ olur. $\partial u = -\partial v$ zinciri $A \cap B$'dedir. Bu, Kısım 7.1'in hesabıdır. $n \ge 1$ olmak üzere $S^n$ için @fig:exc-opening içindeki $U = \{ x_{n+1} > -\frac{1}{2} \}$ ve $V = \{ x_{n+1} < \frac{1}{2} \}$ kalotlarını alın. Bunlar büzülebilirdir ve $U \cap V$'nin $S^{n-1}$ ekvatoru üzerine bir deformasyon retraksiyonu vardır. Demek ki indirgenmiş dizi $\tilde{H}_k(S^n) \cong \tilde{H}_{k-1}(S^{n-1})$ verir; bu, @thm:exc-spheres teoreminin ikinci bir ispatıdır.

Madde 2 açık kümeler gerektirmez ve alt komplekslere uygulanır. $A$ ve $B$, $X = A \cup B$ olan bir $X$ Delta kompleksinin alt kompleksleri ise simpleksel zincirleri, ispattaki gibi, altbölüntü olmadan bir kısa tam dizi verir. Demek ki dizi simpleksel homoloji için de geçerlidir. $U$ ve $V$'yi madde 2'deki gibi alın ve $\mathcal{U} = \{ U, V \}$ olsun. @thm:shom-simplicial-singular teoremindeki $\theta$ dönüşümü $A \cap B$, $A$, $B$ ve $X$'in simpleksel zincirlerini $C_\bullet(U \cap V)$, $C_\bullet(U)$, $C_\bullet(V)$ ve $C^{\mathcal{U}}_\bullet(X)$'in içine gönderir. @thm:exc-long-exact teoreminin 2. maddesi gereğince simpleksel diziyi tekil diziye gönderir ve $\partial$ ile değişmelidir. $A \cap B$, $A$ ve $B$'nin grupları üzerinde bir izomorfizmadır, dolayısıyla beş lemması (@prop:exc-five-lemma) onu $X$'inkiler üzerinde de bir izomorfizma yapar. Demek ki iki dizi aynıdır.

## İki parçadan yüzeyler

::: example ex:exc-mv-torus (Simit)
$T^2 = S^1 \times S^1$ yazın. $U$, $S^1 \times \{ -1 \}$ çemberi çıkarılmış $T^2$ ve $V$, $S^1 \times \{ 1 \}$ çıkarılmış $T^2$ olsun (@fig:exc-mv-torus). Her biri $S^1$ ile bir açık yayın çarpımıdır, dolayısıyla bir $S^1 \times \{ y \}$ çemberi üzerine bir deformasyon retraksiyonu vardır. $H_1$ grubu @thm:shom-hurewicz gereğince $\mathbb{Z}$'dir. $U \cap V$ örtüşmesi $S^1$ ile iki yayın çarpımıdır, dolayısıyla $\alpha$ ve $\beta$ gibi iki çemberin homotopi tipine sahiptir. İkisi de $U$'da orta çembere homotoptur ve aynısı $V$'de geçerlidir. İndirgenmiş dizi şöyledir:
$$ 0 \to H_2(T^2) \to \mathbb{Z}^2 \xrightarrow{\Phi} \mathbb{Z} \oplus \mathbb{Z} \xrightarrow{\Psi} H_1(T^2) \xrightarrow{\partial} \tilde{H}_0(U \cap V) \to 0 , $$
çünkü $H_2(U) = H_2(V) = 0$ ve $\tilde{H}_0(U) = \tilde{H}_0(V) = 0$'dır. $[\alpha], [\beta]$ tabanı ve iki orta çember ile $\Phi(s, t) = (s + t, -(s + t))$'dir. Çekirdeğini $(1, -1)$ üretir, dolayısıyla $H_2(T^2) \cong \mathbb{Z}$'dir. Koçekirdeği $\mathbb{Z}^2 / \langle (1, -1) \rangle \cong \mathbb{Z}$'dir ve $\tilde{H}_0(U \cap V) \cong \mathbb{Z}$'dir. Demek ki $0 \to \mathbb{Z} \to H_1(T^2) \to \mathbb{Z} \to 0$ tamdır. $\mathbb{Z}$ serbest olduğundan parçalanır ve $H_1(T^2) \cong \mathbb{Z}^2$ olur.
:::

::: figure fig:exc-mv-torus {fig=g5-exc-mv-torus width=0.85}
İki silindir olarak simit. (a) $U$ açık silindiri, iç çemberi çıkarılmış simittir ve $V$ açık silindiri, dış çemberi çıkarılmış simittir. (b) $U \cap V$ örtüşmeleri, orta çemberleri $\alpha$ ve $\beta$ olan iki açık banttır: üst yarı ve alt yarı. Her silindirde hem $\alpha$ hem $\beta$ orta çembere homotoptur.
:::

$H_2(T^2)$'nin üreteci $[\alpha] - [\beta]$'ya gider. Zigzagda bu üreteç, $u$, $U$'nun, sınırı $\alpha - \beta$ olan bir zinciri olmak üzere, bir $u + v$ $2$-çevrimidir. $\partial$ dönüşümü $z = \{ x \} \times S^1$ çemberinin sınıfını bir üretece gönderir. Burada $u$, $z$'nin $U$'daki, bir bandın bir $p$ noktasından öteki bandın bir $q$ noktasına giden yayıdır ve $\partial u = q - p$'dir.

::: example ex:exc-mv-klein (Klein şişesi)
$K$'yi iki açık Möbius şeridine, $U$ ve $V$'ye kesin (@fig:exc-mv-klein). Her şerit kendi orta çemberinin homotopi tipine sahiptir (@ex:htpy-mobius). $U \cap V$ örtüşmesi, orta çemberi $\gamma$ olan bir açık dairesel halkadır. Bir Möbius şeridinin sınır çemberi şeridin çevresinde iki kez dolanır. Demek ki uygun üreteçlerle $H_1(U) \cong \mathbb{Z}$'de $i_* [\gamma] = 2$ ve $H_1(V)$'de $j_* [\gamma] = 2$'dir. Şimdi $\Phi(1) = (2, -2)$ birebirdir, dolayısıyla $H_2(K) = 0$'dır. Koçekirdeği $\mathbb{Z}^2 / \langle (2, -2) \rangle$'dir. $\mathbb{Z}^2$'nin $(1, -1)$ ve $(0, 1)$ tabanıyla bu $\mathbb{Z}/2 \oplus \mathbb{Z}$'dir. Burada $\tilde{H}_0(U \cap V) = 0$'dır, dolayısıyla $H_1(K) \cong \mathbb{Z} \oplus \mathbb{Z}/2$'dir.
:::

::: figure fig:exc-mv-klein {fig=g5-exc-mv-klein width=0.85}
İki Möbius şeridi olarak Klein şişesi. (a) Klein şişesinin karesi: sol ve sağ kenarlar doğrudan, üst ve alt kenarlar ters çevrilerek yapıştırılır. Yapıştırılan yan kenarların çevresindeki $U$ şeridi ile ortadaki düşey doğrunun çevresindeki $V$ şeridi Möbius şeritleridir, çünkü ters çevirme ikisini de ters yüz eder. (b) Örtüşme, ters çevirmenin tek bir dairesel halkada birleştirdiği iki düşey şerittir. Onun orta çemberi $\gamma$, her şeridin orta çemberinin çevresinde iki kez dolanır.
:::

İki sonuç da, hiç matris kullanılmadan, @prop:shom-torus ve @prop:shom-klein önermelerindeki Delta kompleksleriyle uyuşur. Aynı yöntem, bir $X$ uzayından, bir $\varphi$ ilmeği boyunca bir $2$-hücre yapıştırılarak elde edilen her $Y$ uzayı için işler. $c$ hücrenin merkezi olsun. @thm:svk-attach-cell teoreminin ispatındaki gibi, $U$'yu $c$ çıkarılmış uzay, $V$'yi açık hücre alın. O zaman $U$'nun $X$ üzerine bir deformasyon retraksiyonu vardır, $V$ büzülebilirdir ve $U \cap V$, merkezi çıkarılmış bir açık disktir. $c$'nin çevresindeki bir çember $U$'da $\varphi$'ye homotoptur, dolayısıyla @thm:shom-hurewicz gereğince $H_1(X)$'teki $[\varphi]$ sınıfına gider. $H_2(X) = 0$ ise indirgenmiş dizi şunu verir:
$$ 0 \to H_2(Y) \to \mathbb{Z} \xrightarrow{1 \mapsto [\varphi]} H_1(X) \to H_1(Y) \to 0 . $$ {#eq:exc-two-cell}

## Kama toplamları

$x_0 \in X$ ve $y_0 \in Y$, $(X, \{ x_0 \})$ ve $(Y, \{ y_0 \})$ iyi çiftler olacak biçimde noktalar olsun. O zaman $(X \sqcup Y, \{ x_0, y_0 \})$ bir iyi çifttir ve bölüm uzayı $X \vee Y$ kama toplamıdır (@def:spq-wedge). @prop:exc-good-pair-quotient, @prop:exc-pair-sequence ve bir ayrık birleşimin zincirlerinin direkt toplamı gereğince
$$ \tilde{H}_n(X \vee Y) \cong H_n(X \sqcup Y, \{ x_0, y_0 \}) \cong H_n(X, x_0) \oplus H_n(Y, y_0) \cong \tilde{H}_n(X) \oplus \tilde{H}_n(Y) . $$ {#eq:exc-wedge}
Tümevarımla, $k$ çemberin kama toplamı için $H_1 \cong \mathbb{Z}^k$ ve $n \ge 2$ için $H_n = 0$'dır; boyutları $n_1, \dots, n_k$ olan kürelerin kama toplamının ise her $n_i$ derecesinde $\mathbb{Z}$'nin bir kopyası vardır. İzomorfizma, $X$ ve $Y$'nin $X \vee Y$'ye içerme dönüşümlerinden gelir.

## Cinsi g olan yüzeyler

@lem:svk-polygon ve @prop:svk-surfaces gereğince $M_g$ yüzeyi, $2 g$ çemberlik bir $X$ buketine $w = a_1 b_1 a_1^{-1} b_1^{-1} \cdots a_g b_g a_g^{-1} b_g^{-1}$ kelimesi boyunca bir $2$-hücre yapıştırılarak elde edilir. @eq:exc-wedge gereğince $H_1(X)$ harfler üzerinde serbesttir ve $n \ne 1$ için $\tilde{H}_n(X) = 0$'dır. $[\varphi]$ sınıfı, $w$'nin, serbest grubun değişmelileştirmesindeki görüntüsüdür ve bu, her harfi işaretleriyle sayar. Her harf her işaretle bir kez geçer, dolayısıyla $[\varphi] = 0$'dır ve @eq:exc-two-cell şunu verir:
$$ H_2(M_g) \cong \mathbb{Z} , \qquad H_1(M_g) \cong \mathbb{Z}^{2 g} . $$
$N_h$ için kelime $a_1 a_1 \cdots a_h a_h$'dir, dolayısıyla $[\varphi] = 2 (a_1 + \cdots + a_h)$'dir ve bu $0$ değildir. Demek ki $H_2(N_h) = 0$'dır. $\mathbb{Z}^h$'nin $a_1, \dots, a_{h-1}, a_1 + \cdots + a_h$ tabanıyla bölüm grubu şudur:
$$ H_1(N_h) \cong \mathbb{Z}^{h-1} \oplus \mathbb{Z}/2 . $$
Her durumda, dizi gereğince $n \ge 3$ için $H_n = 0$'dır. Homoloji $M_g$ ile $N_h$'yi birbirinden ayırır: $H_2$ iki aileyi ayırır, $H_1$ ise $g$ ve $h$'yi verir. Bu, @prop:svk-surfaces önermesinin homolojideki biçimidir ve $H_1$'in serbest kısmı Kısım 6.7'deki Betti sayılarıyla uyuşur.

## Dört noktalı çember

$S$, Kısım 1.7'deki, $a$ ve $b$ açık noktaları, $c$ ve $d$ kapalı noktaları olan ve $a, b < c, d$ olan dört noktalı çember olsun. $c$ ve $d$'nin en küçük açık kümeleri $U_c = \{ a, b, c \}$ ve $U_d = \{ a, b, d \}$'dir. $S$'yi örterler ve açıktırlar, dolayısıyla @thm:exc-mayer-vietoris teoreminin 1. maddesi uygulanır. $U_c$'de $c$ noktası en büyük elemandır. $c$'deki sabit dönüşüm birim dönüşümün üstündedir, dolayısıyla iki dönüşüm @lem:htpy-finite-order-homotopy gereğince homotoptur ve $U_c$ büzülebilirdir. Aynısı $U_d$ için geçerlidir. $U_c \cap U_d = \{ a, b \}$ örtüşmesi iki açık noktadır, yani ayrık topolojili bir uzaydır. İndirgenmiş dizi şunu verir:
$$ 0 \to H_1(S) \xrightarrow{\partial} \tilde{H}_0(\{ a, b \}) \cong \mathbb{Z} \to 0 , $$
ve $n \ne 1$ için $\tilde{H}_n(S) = 0$'dır. Demek ki, hiçbir $S \to S^1$ dönüşümü bir homotopi denkliği olmadığı hâlde, $S$, Kısım 1.7'nin vaat ettiği gibi, $S^1$'in homolojisine sahiptir. McCord daha fazlasını ispatladı [@mccord1966]. Her sonlu $T_0$ $X$ uzayı için, simpleksleri $X$'in zincirleri olan bir $\mathcal{K}_X$ simpleksel kompleksi ve bütün homotopi grupları ile bütün homoloji grupları üzerinde izomorfizmalar indükleyen bir $|\mathcal{K}_X| \to X$ dönüşümü vardır. Dört noktalı çember için $\mathcal{K}_S$ bir karedir (@exr:htpy-mccord).

## Diziyle hesaplamak

Dizi hesapları kontrol etmeye de yarar. $A$ ve $B$, $X = A \cup B$ olmak üzere, sonlu bir simpleksel kompleksin alt kompleksleri olsun. Rasyonel katsayılı simpleksel zincirlerle bütün gruplar $\mathbb{Q}$ üzerinde vektör uzaylarıdır ve @thm:exc-long-exact teoremindeki uzun tam dizi, vektör uzaylarının bir tam dizisidir. Sonlu bir kompleksin $n$-inci grubunun boyutu $c_n - r_n - r_{n+1}$, yani @def:shom-betti tanımındaki $b_n$ Betti sayısıdır. $\Phi$'nin $n$ derecesindeki rankı için $\varphi_n$ yazın. $H_n(X)$'in çevresindeki üç grupta tamlık ve @cor:quo-alternating-sum şunu verir:
$$ b_n(X) = b_n(A) + b_n(B) - \varphi_n + b_{n-1}(A \cap B) - \varphi_{n-1} . $$ {#eq:exc-mv-ranks}
$\varphi_n$ terimlerinin alterne toplamı sadeleşir, dolayısıyla $\chi(X) = \chi(A) + \chi(B) - \chi(A \cap B)$'dir. Bu, simpleksleri saymaktan da çıkar.

::: algorithm alg:exc-subdivide (Bir simpleksel kompleksin barisentrik altbölüntüsü)
1. girdi: her biri bir köşe kümesi olan maksimal yüzlerin listesi olarak bir $\mathcal{K}$ simpleksel kompleksi
2. bütün maksimal yüzlerin bütün yüzlerini tekrarsız listeleyin; bunlar $\operatorname{Sd} \mathcal{K}$'nin köşeleridir
3. her $\tau$ maksimal yüzü için, $\dim \sigma_i = i$ olan yüzlerin $\sigma_0 \subset \sigma_1 \subset \cdots \subset \sigma_d = \tau$ zincirlerini listeleyin
4. bu zincirleri $\operatorname{Sd} \mathcal{K}$'nin maksimal yüzleri olarak döndürün
:::

Boyutu $d$ olan bir maksimal yüzün, köşelerinin her sırası için bir tane olmak üzere, böyle $(d + 1)!$ zinciri vardır. $f_0$ köşesi, $f_1$ ayrıtı ve $f_2$ üçgeni olan, boyutu $2$ olan bir kompleks için altbölüntünün $f_0 + f_1 + f_2$ köşesi, $2 f_1 + 6 f_2$ ayrıtı ve $6 f_2$ üçgeni vardır. Tek bir üçgen için bunlar, @fig:exc-subdivision içindeki gibi, $7$, $12$ ve $6$'dır.

::: algorithm alg:exc-mv (Bir Mayer-Vietoris dizisinin rankları)
1. girdi: maksimal yüzlerin listeleri olarak iki sonlu $A$ ve $B$ simpleksel kompleksi
2. $X = A \cup B$'yi ve ikisinde de bulunan yüzler olan $A \cap B$'yi oluşturun
3. $A \cap B$, $A$, $B$ ve $X$'in $b_n$ Betti sayılarını, sınır matrislerinin $\mathbb{Q}$ üzerindeki ranklarından hesaplayın
4. her $n$ için $A \cap B$'nin $n$-çevrimlerinin $\mathbb{Q}$ üzerinde bir $z_1, \dots, z_m$ tabanını bulun
5. $\varphi_n$, $(z_i, -z_i)$ vektörlerinin $A$'nın ve $B$'nin sınırlarıyla birlikte rankı eksi bu sınırların rankı olsun
6. $b_n(X)$'i @eq:exc-mv-ranks ile öngörün, adım 3 ile karşılaştırın ve bütün sayıları döndürün
:::

`examples/G5/mayervietoris` paketi iki algoritmayı da izler. `Subdivide` fonksiyonu bir üçgenin ikinci altbölüntüsü için $25$, $60$ ve $36$ simpleks verir. `Sequence` fonksiyonu $7$ köşeli simidi (@fig:cw-triangulation) bir köşenin yıldızına ve geri kalanına ayırır. Kısım 6.3, simit için en küçük köşe sayısının $7$ olduğunu gösterir. Program parçalardan $1$, $2$ ve $1$ Betti sayılarını bulur.

Bir köşenin $A$ yıldızı, $6$ üçgene kesilmiş bir altıgendir, yani bir disktir. Geri kalan $B$, bir açık diski çıkarılmış simittir ve $S^1 \vee S^1$'in homotopi tipine sahiptir. Köşenin linkinde, $6$ ayrıtlı bir çevrimde kesişirler. Bu çevrimin sınıfı $H_1(B)$'de $0$'a gider, çünkü $a b a^{-1} b^{-1}$ sınır kelimesidir; dolayısıyla $\varphi_1 = 0$'dır.

| $n$ | $b_n(A \cap B)$ | $b_n(A)$ | $b_n(B)$ | $\varphi_n$ | @eq:exc-mv-ranks ile $b_n(X)$ |
| --- | --- | --- | --- | --- | --- |
| $0$ | $1$ | $1$ | $1$ | $1$ | $1 + 1 - 1 = 1$ |
| $1$ | $1$ | $0$ | $2$ | $0$ | $0 + 2 - 0 + 1 - 1 = 2$ |
| $2$ | $0$ | $0$ | $0$ | $0$ | $0 + 0 - 0 + 1 - 0 = 1$ |

::: check chk:exc-mayer-vietoris
1. $S^1$'i, iki yayda kesişen iki açık yayla örtün. İndirgenmiş dizi $H_1(S^1)$ için ne verir?
2. Projektif düzlem, bir $1$-hücresi ve $a a$ ilmeği boyunca yapıştırılmış bir $2$-hücresi olan bir noktadır. @eq:exc-two-cell ne verir?
3. $S^1 \vee S^2$'nin homolojisi nedir?
:::
