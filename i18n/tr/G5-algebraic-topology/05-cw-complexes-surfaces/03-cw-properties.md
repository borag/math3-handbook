---
title: "CW komplekslerinin özellikleri"
source: content/G5-algebraic-topology/05-cw-complexes-surfaces/03-cw-properties.md
source_hash: "666ef8b6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, CW kompleksleri hakkında cildin geri kalanının kullandığı olguları ispatlar. Kompakt kümeler yalnızca sonlu sayıda hücreyle kesişir. Sonlu kompleksler kompakt ve Hausdorff'tur. CW çiftleri, Bölüm 1'in vaat ettiği gibi, homotopi genişleme özelliğine sahiptir ve bu yüzden büzülebilir bir alt kompleks bir noktaya çökertilebilir. Kısım, büzülebilir $S^\infty$ uzayıyla biter.

## Kompakt kümeler ve sonlu kompleksler

::: theorem thm:cw-compact-finite (Kompakt kümeler sonlu sayıda hücreyle kesişir) {lean="none: this library has not stated it yet"}
$X$ bir CW kompleksi olsun.

1. $X$'in her kompakt $C$ alt kümesi yalnızca sonlu sayıda açık hücreyle kesişir. Özel olarak $C$ bir $X^n$ iskeletinin içindedir.
2. Her kapalı hücre yalnızca sonlu sayıda açık hücreyle kesişir.
3. $X$, ancak ve ancak sonlu ise kompakttır.
:::

::: proof
Madde 1 için, $C$ ile kesişen her $e_\alpha$ açık hücresi için bir $x_\alpha \in C \cap e_\alpha$ noktası seçin ve $P$ bu noktaların kümesi olsun. Her $T \subseteq P$ alt kümesinin $X$ içinde kapalı olduğunu gösteriyoruz. @def:cw-complex tanımının 3. koşulu gereğince, $T \cap X^n$'nin $X^n$ içinde kapalı olduğunu $n$ üzerinde tümevarımla göstermek yeter. $n = 0$ için bu sağlanır, çünkü $X^0$ ayrık topolojilidir. $n \ge 1$ ve $\alpha \in J_n$ olsun. $T$ kümesinin $e_\alpha$'da en çok bir noktası vardır. Bu yüzden $T \cap X^n$'nin $D^n_\alpha$ içindeki ters görüntüsü $\varphi_\alpha^{-1}(T \cap X^{n-1})$ ile $\operatorname{int} D^n_\alpha$'nın en çok bir noktasının birleşimidir. $\varphi_\alpha$ sürekli olduğundan ilk küme tümevarım gereğince kapalıdır. @lem:cw-attach lemmasının 3. maddesi gereğince $T \cap X^n$ kapalıdır.

Böylece $P$, $X$ içinde kapalıdır ve $P$'nin her alt kümesi $P$ içinde kapalıdır, bu yüzden $P$ ayrık topolojili bir uzaydır. Kompakt $C$ uzayının kapalı bir alt kümesi olarak kompakttır (@thm:tcpt-closed-subset). Ayrık topolojili kompakt bir uzay sonludur. Demek ki $C$ sonlu sayıda açık hücreyle kesişir ve bu hücrelerin en büyük $n$ boyutu için $C$, $X^n$ içindedir.

Madde 2 için, bir kapalı hücre $D^n$'nin görüntüsü olarak kompakttır. Madde 3 için, @lem:cw-topology lemmasının 2. maddesi gereğince sonlu bir kompleks, sonlu sayıdaki kapalı hücresinin birleşimidir. Her kapalı hücre kompakttır, bu yüzden birleşimleri kompakttır. Tersine, $X$ kompakt ise $C = X$ ile madde 1, $X$'in sonlu sayıda hücresi olduğunu gösterir.
:::

Madde 2, "kapanışı sonlu" özelliğidir. Bir uzayın açık hücrelere bazı parçalanışları bu özelliğe sahip değildir. $D^2$ kapalı diski, açık disk ile $S^1$'in noktalarının birleşimidir. Bu bir CW yapısı değildir, çünkü kapalı $2$-hücre sonsuz sayıda $0$-hücreyle kesişir. Bir CW kompleksinde her hücrenin yapıştırma dönüşümü, daha düşük boyutlu yalnızca sonlu sayıda hücreden geçer.

Kompakt bir uzayın hücre yapısı büyük olabilir. Simidin $1$, $2$ ve $1$ hücreli yapısı ve @fig:cw-skeleta içindeki $4$, $8$ ve $4$ hücreli daha ince yapısı vardır. Ama madde 3 gereğince simit üzerindeki her yapı sonludur.

::: proposition prop:cw-finite-hausdorff (Sonlu kompleksler Hausdorff'tur) {lean="none: the statement uses a CW complex as a space of its own, which Mathlib does not have"}
Sonlu bir CW kompleksi kompakt bir Hausdorff uzayıdır.
:::

::: proof
Kompaktlık, @thm:cw-compact-finite teoreminin 3. maddesidir. $X^n$'nin Hausdorff olduğunu $n$ üzerinde tümevarımla gösteriyoruz. Ayrık topolojili $X^0$ uzayı Hausdorff'tur. $n \ge 1$ ve $X^{n-1}$ Hausdorff olsun. $Y$, $X^{n-1}$ ile sonlu sayıdaki $D^n_\alpha$ yuvarlarının ayrık birleşimi ve $q \colon Y \to X^n$ bölüm dönüşümü olsun. $Y$ uzayı kompakt Hausdorff'tur, çünkü $X^{n-1}$ sonlu bir komplekstir; @thm:cw-compact-finite teoreminin 3. maddesi gereğince kompakt, tümevarım gereğince Hausdorff'tur.

Önce, $q$ bir kapalı dönüşümdür. $C \subseteq Y$ kapalı olsun ve $C_0 = C \cap X^{n-1}$ ve $C_\alpha = C \cap D^n_\alpha$ olsun. Her $\varphi_\alpha(C_\alpha \cap S^{n-1})$ kümesi kompakttır, bu yüzden Hausdorff olan $X^{n-1}$ uzayında kapalıdır (@thm:tcpt-compact-closed). $B$, $C_0$ ile bu sonlu sayıdaki kümenin birleşimi olsun; bu, $X^{n-1}$'in kapalı bir alt kümesidir. $q^{-1}(q(C))$ kümesinin $X^{n-1}$ ile kesişimi $B$, $D^n_\alpha$ ile kesişimi $C_\alpha \cup \varphi_\alpha^{-1}(B)$'dir. İki küme de kapalıdır, bu yüzden $q(C)$ kapalıdır. Özel olarak $X^n$'nin her noktası, bir noktanın görüntüsü olarak kapalıdır.

Şimdi $u \neq w$, $X^n$'nin noktaları olsun. $q^{-1}(u)$ ve $q^{-1}(w)$ lifleri $Y$'nin ayrık kapalı alt kümeleridir. Kompakt bir Hausdorff uzayı normaldir (@thm:sax-compact-normal), bu yüzden ayrık $U \supseteq q^{-1}(u)$ ve $W \supseteq q^{-1}(w)$ açık kümeleri vardır. $q$ kapalı olduğundan $U' = X^n \setminus q(Y \setminus U)$ ve $W' = X^n \setminus q(Y \setminus W)$ kümeleri açıktır. $u$'yu ve $w$'yi içerirler. İkisinde de olan bir $z$ noktasının lifi $U \cap W = \emptyset$ içinde olurdu; bu, görüntünün bir noktası için olanaksızdır. Demek ki $U'$ ve $W'$, $u$ ile $w$'yi ayırır.
:::

Her CW kompleksi Hausdorff'tur, hatta normaldir. Buna ihtiyacımız yok ve ispat için Hatcher'a gönderiyoruz [@hatcher2002, Önerme A.3]. Bu bölümün bütün yüzeyleri sonlu komplekslerdir, bu yüzden onlar için @prop:cw-finite-hausdorff yeterlidir.

## Homotopi genişleme özelliği

Kısım 1.6, homotopi genişleme özelliğini bir disk ve sınırı için (@thm:htpy-disc-hep) ve bir çizge ve onun bütün köşeleri içeren bir alt çizgesi için (@lem:htpy-graph-hep) ispatladı. Aynısını bütün CW çiftleri için vaat etti. Aşağıdaki ispat, @lem:htpy-hep-retraction lemmasındaki retraksiyonu, her hücre üzerinde @thm:htpy-disc-hep teoreminin formülüyle, her seferinde bir boyut olmak üzere kurar.

::: theorem thm:cw-hep (CW çiftlerinin homotopi genişleme özelliği vardır) {lean="none: the proof needs the homotopy extension property of a disc and its boundary sphere, which this library has not stated yet"}
$A$, bir $X$ CW kompleksinin bir alt kompleksi olsun. O zaman $X \times \{ 0 \} \cup A \times I$, $X \times I$'nın bir retraktıdır, bu yüzden $(X, A)$ çiftinin homotopi genişleme özelliği vardır.
:::

::: proof
$A^n = A \cap X^n$ yazın ve $R_n = X^n \times \{ 0 \} \cup A^n \times I$ olsun. $X^{n-1} \times I$ üzerinde $\rho_n$, $\rho_{n-1}$ ile çakışacak biçimde $\rho_n \colon X^n \times I \to R_n$ retraksiyonları kuruyoruz.

$n = 0$ için, $x \in A^0$ ise $\rho_0(x, t) = (x, t)$, $x \notin A^0$ ise $\rho_0(x, t) = (x, 0)$ olsun. $X^0$ ayrık topolojili olduğundan süreklidir.

$n \ge 1$ olsun ve $\rho_{n-1}$ verilsin. $X^{n-1} \times I$ üzerinde $\rho_n = \rho_{n-1}$ olsun. $A$'nın bir $\alpha$ $n$-hücresinin kapalı hücresi üzerinde $\rho_n$ birim dönüşüm olsun. $A$'da olmayan bir $\alpha$ $n$-hücresi için $r$, $D^n \times I$'nın $D^n \times \{ 0 \} \cup S^{n-1} \times I$ üzerine @thm:htpy-disc-hep teoremindeki retraksiyonu olsun. $D^n \times \{ 0 \} \cup S^{n-1} \times I$ üzerinde $\sigma_\alpha$'yı şöyle tanımlayın:
$$ \sigma_\alpha(y, 0) = (\Phi_\alpha(y), 0) , \qquad \sigma_\alpha(y, s) = \rho_{n-1}(\varphi_\alpha(y), s) \quad (y \in S^{n-1}) . $$
$\rho_{n-1}$, $X^{n-1} \times \{ 0 \}$'ı sabit bıraktığından iki formül $S^{n-1} \times \{ 0 \}$ üzerinde uyuşur. Demek ki iki kapalı küme için yapıştırma lemması gereğince (@thm:tmap-pasting) $\sigma_\alpha$ süreklidir. $x \in \operatorname{int} D^n$ için $\rho_n(\Phi_\alpha(x), t) = \sigma_\alpha(r(x, t))$ olsun.

$X^n \times I$'nın her noktası $X^{n-1} \times I$ ve $e_\alpha \times I$ kümelerinden tek bir tanesinin içindedir, bu yüzden $\rho_n$ iyi tanımlıdır. $x \in S^{n-1}$ için $r(x, t) = (x, t)$ olur, bu yüzden $S^{n-1} \times I$ üzerinde $\sigma_\alpha r$, $\rho_{n-1} (\Phi_\alpha \times \mathrm{id})$ ile çakışır. Böylece $D^n \times I$'nın tamamı üzerinde $\rho_n (\Phi_\alpha \times \mathrm{id}) = \sigma_\alpha r$ olur ve bu süreklidir. $X^{n-1} \sqcup \bigsqcup_\alpha D^n_\alpha \to X^n$ bölüm dönüşümü, $I$ ile çarpımdan sonra da bir bölüm dönüşümüdür (@lem:htpy-quotient-product). Demek ki $\rho_n$ süreklidir (@thm:spq-quotient-universal).

$\rho_n$'nin değerleri $R_n$ içindedir. $A$'nın bir hücresi üzerinde bu açıktır. $A$'da olmayan bir hücre üzerinde $\sigma_\alpha$ dönüşümü $X^n \times \{ 0 \}$'da ve $\rho_{n-1}$'in görüntüsünde değer alır; bu görüntü $R_{n-1} \subseteq R_n$'dir. $\rho_n$ dönüşümü $R_n$'yi sabit bırakır. $r(x, 0) = (x, 0)$ olduğundan bir $(\Phi_\alpha(x), 0)$ noktası sabit kalır. $A^n \times I$'nın bir noktası ya $A$'nın bir hücresinin kapalı hücresinde, yani $\rho_n$'nin birim dönüşüm olduğu yerdedir, ya da $\rho_{n-1}$'in sabit bıraktığı $A^{n-1} \times I$ içindedir.

Şimdi $\rho \colon X \times I \to X \times I$ dönüşümünü $X^n \times I$ üzerinde $\rho = \rho_n$ ile tanımlayın. Dönüşümler uyuştuğundan bu iyi tanımlıdır. $n$ boyutlu her $\alpha$ hücresi için $\rho (\Phi_\alpha \times \mathrm{id}) = \rho_n (\Phi_\alpha \times \mathrm{id})$ dönüşümü süreklidir. Demek ki @lem:cw-topology lemmasının 3. maddesi ve @lem:htpy-quotient-product gereğince $\rho$ süreklidir. Görüntüsü $X \times \{ 0 \} \cup A \times I$'dır ve bu kümeyi sabit bırakır. $A$ kapalı olduğundan @lem:htpy-hep-retraction homotopi genişleme özelliğini verir.
:::

İspat hiçbir zaman sonsuz sayıda dönüşümün bileşkesini almaz. $X \times I$'nın her noktası bir $X^n \times I$ içindedir ve orada $\rho$, sonlu $\rho_n$ kuruluşudur. Bir çizge ve onun bütün köşeleri içeren bir alt çizgesi için $\rho_0$ birim dönüşümdür ve $\rho_1$, @lem:htpy-graph-hep lemmasındaki retraksiyondur. @exr:cw-hep-deformation, $\rho$'yu bir deformasyon retraksiyonuna dönüştürmenizi ister.

## Büzülebilir bir alt kompleksi çökertmek

::: proposition prop:cw-quotient-contractible (Büzülebilir bir alt kompleksi çökertmek) {lean="none: the proof needs the homotopy extension property of a CW pair, which this library has not stated yet"}
$A$, bir $X$ CW kompleksinin büzülebilir bir alt kompleksi olsun. O zaman $q \colon X \to X/A$ bölüm dönüşümü bir homotopi denkliğidir.
:::

::: proof
@thm:cw-hep gereğince $(X, A)$ çiftinin homotopi genişleme özelliği vardır. O zaman @thm:htpy-collapse uygulanır.
:::

$X/A$ bölüm uzayı yine bir CW kompleksidir. Hücreleri, $X$'in $A$ dışındaki hücreleri ile bir $0$-hücredir; bu $0$-hücre $A$'nın görüntüsüdür. Yapıştırma dönüşümleri, $X$'inkiler ile ardından gelen $q$'nun bileşkeleridir [@hatcher2002, Bölüm 0]. Bağlantılı bir çizge ve bir maksimal ağaç için sonuç, @prop:htpy-graph-wedge önermesindeki bukettir.

İkinci bir örnek, simit üzerinde @fig:cw-skeleta içindeki yapıyı kullanır. $1$-iskeletinin $4$ köşesi ve $8$ ayrıtı vardır. $4$ köşeden geçen bir yol oluşturan üç ayrıt bir $A$ ağacı oluşturur ve bu ağaç @lem:htpy-tree gereğince büzülebilirdir. $T^2/A$ bölüm uzayının $1$ köşesi, $5$ ayrıtı ve $4$ karesi vardır ve simidin homotopi tipine sahiptir. Alterne sayım $1 - 5 + 4 = 0$ olarak kalır. $k$ ayrıtlı bir ağacı çökertmek $k$ köşeyi ve $k$ ayrıtı kaldırır, bu yüzden bu sayımı hiçbir zaman değiştirmez.

## Sonsuz küre

Çember büzülebilir değildir, çünkü grubu $\mathbb{Z}$'dir (@thm:fgrp-circle). Hiçbir $S^n$ küresi büzülebilir değildir; bu, $n \ge 2$ için homolojiye ihtiyaç duyan bir olgudur. Bütün kürelerin birleşimi olan $S^\infty$ farklıdır.

::: proposition prop:cw-s-infinity (Sonsuz küre büzülebilirdir) {lean="none: Mathlib has no infinite sphere"}
$S^\infty$ uzayı büzülebilirdir.
:::

::: proof
@sec:cw-complexes kısmından hatırlayın: $S^\infty$, sonlu sayıda terimi sıfırdan farklı olan $x = (x_1, x_2, \ldots)$ birim vektörlerinin kümesidir. $s(x) = (0, x_1, x_2, \ldots)$ kaydırma ve $e_1 = (1, 0, 0, \ldots)$ olsun. $t \in I$ için şunları alın:
$$ F(x, t) = \frac{(1 - t) x + t s(x)}{|(1 - t) x + t s(x)|} , \qquad G(x, t) = \frac{(1 - t) s(x) + t e_1}{|(1 - t) s(x) + t e_1|} . $$
Paydalar hiçbir zaman $0$ değildir. $x_k$, $x$'in sıfırdan farklı ilk terimi olsun. $s(x)$'in $k$. terimi $x_{k-1} = 0$'dır, $k = 1$ ise de $0$'dır. Demek ki $(1 - t) x + t s(x)$'in $k$. terimi $(1 - t) x_k$'dir; bu, $t < 1$ için sıfırdan farklıdır, $t = 1$ için ise vektör $s(x) \neq 0$'dır. İkinci formülde ilk terim $t$, geri kalanı $(1 - t) s(x)$'tir, bu yüzden vektör sıfırdan farklıdır.

İki dönüşüm de süreklidir. @def:cw-complex tanımının 3. koşulu gereğince $S^n$ kürelerinin ayrık birleşiminden $S^\infty$ üzerine giden dönüşüm bir bölüm dönüşümüdür ve @lem:htpy-quotient-product gereğince onun $I$ ile çarpımı da öyledir. $S^n \times I$ üzerinde iki formül de $S^{n+1}$'e giden sürekli dönüşümler ile ardından gelen, $S^{n+1}$'in içerme dönüşümünün bileşkesidir; bu içerme dönüşümü @lem:cw-topology lemmasının 1. maddesi gereğince süreklidir. Demek ki $F$, birim dönüşümden $s$'ye bir homotopidir ve $G$, $s$'den $e_1$'deki sabit dönüşüme bir homotopidir. Birleştirildiklerinde $S^\infty$'u büzerler.
:::

İspat, hiçbir sonlu kürede bulunmayan bir yeri kullanır: kaydırma $S^n$'yi daha büyük $S^{n+1}$ küresinin içine, $e_1$ noktasından uzağa taşır. $\mathbb{R}P^\infty$ uzayı, $S^\infty$'un $x \mapsto -x$'e göre bölüm uzayıdır ve @sec:cw-fundamental-group, grubunun $\mathbb{Z}/2$ olduğunu gösterir. Demek ki $\mathbb{R}P^\infty$ büzülebilir değildir.

::: check chk:cw-properties
1. $\mathbb{Z}$ köşeleriyle ve $[k, k+1]$ ayrıtlarıyla gerçek doğru bir CW kompleksidir. Hangi açık hücreler $[-\frac12, \frac52]$ kompakt kümesiyle kesişir?
2. $X$, iki köşeli ve iki ayrıtlı çember ve $A$ bir kapalı ayrıt olsun. $A$ büzülebilir midir? $X/A$ hangi uzaydır ve @prop:cw-quotient-contractible hangi dönüşümün bir homotopi denkliği olduğunu söyler?
3. @prop:cw-s-infinity önermesinin ispatındaki $F(x, \frac12)$'yi $x = e_1$ için hesaplayın.
:::
