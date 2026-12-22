---
title: Çözümler
source: content/G2-classical-geometry/09-projective-maps/solutions.md
source_hash: "116bdb40"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pmap-transformations
1. $[2 : 3 : 1] \mapsto [2 : 3 : 3]$, haritanın $(2/3, 1)$ noktası.
2. Evet, çünkü $2I$, $I$'nın bir katıdır. Yine evet, çünkü $\operatorname{diag}(-1, -1, 1) = -\operatorname{diag}(1, 1, -1)$.
3. $27 \cdot 26 \cdot 8 = 5616$.
:::

::: answer chk:pmap-frames
1. Hayır. İlk üç nokta $z = 0$ doğrusu üzerindedir.
2. $\operatorname{diag}(1, 2, 3)$. Bu matris $e_1$, $e_2$, $e_3$'ü kendilerine, $(1, 1, 1)$'i ise $(1, 2, 3)$'e götürür.
3. Bir kolineasyon tanım gereği her doğruyu bir doğrunun üzerine götürür, bu yüzden $f(\ell_\infty)$ bir doğrudur.
:::

::: answer chk:pmap-cross-ratio
1. $(0, \infty; 1, 3) = (1 - 0)/(3 - 0) = 1/3$ ve $(1, 2; 3, 4) = (2 \cdot 2)/(1 \cdot 3) = 4/3$.
2. $(A, C; B, D) = 1 - 3 = -2$ ve $(B, A; C, D) = 1/3$.
3. $\infty$, @ex:pmap-midpoint örneği gereğince, çünkü $0$, $1$ ile $-1$'in orta noktasıdır.
:::

::: answer chk:pmap-perspectivities
1. Evet, $\ell \ne m$ olduğunda. Bu @exr:pmap-perspectivity-fixed alıştırmasıdır.
2. $x \mapsto 1/(1 - x)$.
3. Tek bir tane. @thm:pmap-three-points gereğince $A \mapsto A$, $B \mapsto B$, $C \mapsto D$ olan tek bir projektif dönüşüm vardır. Bu dönüşüm $D$'yi, $(A, B; D, D') = (A, B; C, D) = -1$ olan $D'$ noktasına götürür. $(A, B; D, C) = 1/(-1) = -1$ de olduğundan $D' = C$ olur.
:::

::: answer chk:pmap-conics
1. $xz - y^2$ ifadesinin matrisinin satırları $(0, 0, \tfrac12)$, $(0, -1, 0)$, $(\tfrac12, 0, 0)$'dır ve determinantı $\tfrac14$'tür.
2. Hayır. $I$ matrisi tersinirdir ama $(x, y, z) \ne 0$ için $x^2 + y^2 + z^2 > 0$ olduğundan küme boştur.
3. Altı nokta: $[0 : 1 : 1]$, $[0 : 4 : 1]$, $[1 : 0 : 1]$, $[4 : 0 : 1]$, $[1 : 2 : 0]$ ve $[1 : 3 : 0]$.
:::

::: answer chk:pmap-pascal
1. $3y = 1$ doğrusu, yani $y = 1/3$.
2. $xz - y^2$ için $Sp = (p_3/2, -p_2, p_1/2)$ olur. Bu vektör yalnızca $P = [1 : 0 : 0]$ için $(0, 0, 1)$'in bir katıdır; bu nokta $x = y^2$ parabolünün sonsuzdaki noktasıdır.
3. Koniğin $6$ noktası vardır, bu yüzden $6! = 720$ sıralı altıgen vardır.
:::

::: answer chk:pmap-compute
1. Burada $d = 2$ ve $a = b = c = 1$ olduğundan matrisin sütunları $(1, 1, 0)$, $(0, 1, 1)$, $(1, 0, 1)$'dir. Matris $(1, 1, 1)$'i $(2, 2, 2)$'ye götürür, bu da $[1 : 1 : 1]$ noktasıdır.
2. Noktalar $0$, $\infty$, $1$, $3$'tür, bu yüzden çapraz oran $(1 - 0)/(3 - 0) = 1/3$ olur. Bu da $\mathbb{F}_7$ içinde $5$'tir.
3. $\mathbb{F}_3$ üzerindeki koniğin yalnızca $4$ noktası vardır. $\mathbb{F}_5$ üzerinde $6$ noktası vardır ve test $720$ altıgeni kontrol ederdi.
:::

## Alıştırmalar

::: solution exr:pmap-cross-ratio-example
$C = \infty$ iken $c$ içeren çarpanları atın: $(0, 1; \infty, 2) = (2 - 1)/(2 - 0) = 1/2$. $(D - 1)/D = -1$ denklemi $D = 1/2$ verir, bu da $0$ ile $1$'in orta noktasıdır.
:::

::: solution exr:pmap-diagonal
Bir sabit nokta, bir özvektörün sınıfıdır. $1$, $2$, $3$ özdeğerleri farklı olduğundan sabit noktalar $[1 : 0 : 0]$, $[0 : 1 : 0]$ ve $[0 : 0 : 1]$'dir. $[A]$ dönüşümü $[l]$ doğrusunu $[A^{-\mathsf T} l]$ doğrusuna götürür ve $A^{-\mathsf T} = \operatorname{diag}(1, \tfrac12, \tfrac13)$'tür. Bu yüzden sabit doğrular $x = 0$, $y = 0$ ve $z = 0$ doğrularıdır; bunlar sabit noktaların oluşturduğu üçgenin kenarlarıdır.
:::

::: solution exr:pmap-polar-example
$S = \operatorname{diag}(1, 1, -1)$ ve $p = (2, 0, 1)$ ile kutup doğrusu $2x - 1 = 0$, yani $x = 1/2$ doğrusudur. Bu doğru çemberi $T_{\pm} = (1/2, \pm\sqrt3/2)$ noktalarında keser. $T_+$ noktasındaki teğet doğru, $T_+$'nın kutup doğrusudur, yani $x/2 + (\sqrt3/2)y = 1$. $(2, 0)$ noktası bu denklemi sağlar, $T_-$ için de aynısı geçerlidir.
:::

::: solution exr:pmap-six-values-example
Altı değerden ikisi eşitse, altı dönüşümden birini uygulamak $\lambda$'nın diğer beş değerden birine eşit olduğunu gösterir. Denklemler $\lambda = 1/\lambda$, $\lambda = 1 - \lambda$, $\lambda = \lambda/(\lambda - 1)$, $\lambda = 1/(1 - \lambda)$ ve $\lambda = (\lambda - 1)/\lambda$'dır. $\lambda \ne 0, 1$ ile bunlar $\lambda = -1$, $\tfrac12$, $2$ ve $\lambda^2 - \lambda + 1 = 0$ denkleminin kökleri olan $(1 \pm i\sqrt3)/2$ değerlerini verir. İlk üçü harmonik değerlerdir ve her biri $-1$, $\tfrac12$, $2$ üç değerini verir. İki karmaşık kök yalnızca $\lambda$ ve $\bar\lambda$ değerlerini verir. Gerçek değerler $-1$, $\tfrac12$ ve $2$'dir.
:::

::: solution exr:pmap-fourth-harmonic
$P$ ve $R$ noktaları $\ell$ üzerinde değildir. $Q$ ve $S$ de $\ell$ üzerinde değildir, çünkü $PA$ ve $RB$ doğruları $\ell$'yi farklı noktalarda keser. $P$, $Q$, $R$, $S$ noktalarından hiçbir üçü doğrusal değildir: örneğin $P$, $Q$, $R$ doğrusal olsaydı $R$, $PQ = PA$ üzerinde ve $PC$ üzerinde olurdu, yani $R = P$ olurdu. Diğer durumlar aynıdır. Şimdi $PQ \cap RS = PA \cap RA = A$, $PS \cap QR = PB \cap RB = B$, $PR \cap \ell = C$ ve $QS \cap \ell = D$ olur. Böylece @prop:pmap-complete-quadrilateral, $(A, B; C, D) = -1$ verir. Çapraz oran $\ell$ üzerinde bir koordinattır, bu yüzden $D$ bütün seçimler için aynıdır.
:::

::: solution exr:pmap-three-fixed
Üç nokta, $u$, $v$, $w$ özvektörlerinin sınıflarıdır ve $u$, $v$ bağımsızdır, özdeğerleri $\lambda$, $\mu$'dür. $\alpha, \beta \ne 0$ olmak üzere $w = \alpha u + \beta v$ yazın. O zaman $Aw = \alpha\lambda u + \beta\mu v = \nu w$ eşitliği $\lambda = \nu = \mu$ verir, yani $A = \lambda I$ olur. $t = [t : 1]$ ve $\infty = [1 : 0]$ alındığında $\infty$'u sabit bırakan bir dönüşümün matrisinde sol alt eleman $0$'dır, yani dönüşüm $a \ne 0$ olmak üzere $x \mapsto ax + b$ biçimindedir. Bu dönüşüm $b = 0$ iken $0$'ı sabit bırakır: $x \mapsto ax$ dönüşümleri. $ax + b = x$ denkleminin çözümü yoksa, yani $a = 1$ ve $b \ne 0$ ise hiçbir sonlu noktayı sabit bırakmaz: ötelemeler.
:::

::: solution exr:pmap-affine-types
$[x : y : z] \mapsto [z : y : x]$ dönüşümü çemberi $z^2 + y^2 = x^2$ eğrisine, yani $x^2 - y^2 = z^2$ eğrisine götürür. $x = 0$ doğrusunu sonsuzdaki doğruya götürür ve $x = 0$ çemberi $(0, \pm 1)$ olan $2$ noktada keser. $[x : y : z] \mapsto [z - x : y : z + x]$ dönüşümü çemberi $xz = y^2$ eğrisine götürür, çünkü $(z - x)(z + x) = y^2$. $x + z = 0$ doğrusunu sonsuzdaki doğruya götürür. Haritada bu doğru $x = -1$'dir, yani $(-1, 0)$ noktasındaki teğet doğrudur ve çemberi $1$ noktada keser.
:::

::: solution exr:pmap-pappus
$a_3 \ne 0$ olmak üzere $A = [0 : a_2 : a_3]$ için $A_\varepsilon = [\varepsilon a_2^2/a_3 : a_2 : a_3]$ alın ve $b_1 \ne 0$ olmak üzere $B = [b_1 : b_2 : 0]$ için $B_\varepsilon = [b_1 : b_2 : \varepsilon b_2^2/b_1]$ alın. Diğerleri için de aynısını yapın. Bu noktalar, matrisinin determinantı $\varepsilon/4 \ne 0$ olan $xz = \varepsilon y^2$ koniği üzerindedir ve küçük $\varepsilon$ için birbirinden farklıdır. @thm:pmap-pascal gereğince $\det(X_\varepsilon, Y_\varepsilon, Z_\varepsilon) = 0$ olur; burada $X_\varepsilon = (A_\varepsilon \times B_\varepsilon) \times (D_\varepsilon \times E_\varepsilon)$ ve diğerleri benzer biçimdedir. Bu vektörler $\varepsilon$'un polinomlarıdır. $\varepsilon = 0$ iken bunlar $X = AB \cap DE$, $Y$, $Z$ noktalarının vektörleridir ve karşılıklı kenarlar farklı doğrular olduğundan sıfır değildir. Yani $\det(X, Y, Z) = 0$ olur. Bu, $A_1, A_2, A_3 = A, C, E$ ve $B_1, B_2, B_3 = D, F, B$ ile @thm:rpp-pappus teoremidir, çünkü bu durumda $X = C_{13}$, $Y = C_{23}$ ve $Z = C_{12}$ olur.
:::

::: solution exr:pmap-conjugation
$\sigma$ dönüşümü standart çatının dört noktasını sabit bırakır, çünkü bu noktaların koordinatları gerçektir. $\sigma$ projektif olsaydı, @thm:pmap-frame gereğince birim dönüşüm olurdu. Ama $\sigma([i : 0 : 1]) = [-i : 0 : 1]$ ve bu farklı bir noktadır.
:::

::: solution exr:pmap-pgl-count
Düzlemin $q^2 + q + 1$ noktası vardır. İlk nokta herhangi biridir, ikinci nokta ondan farklı herhangi biridir, üçüncü nokta ilk ikisinin doğrusu dışındaki herhangi bir noktadır ve bu $q^2$ seçenek bırakır. Dördüncü nokta, ilk üç noktanın ikişer ikişer belirlediği üç doğrunun dışında olmalıdır. Bu doğrular $3(q + 1) - 3 = 3q$ noktayı kaplar, bu yüzden $(q - 1)^2$ nokta kalır. Çarpım $(q^2 + q + 1)(q^2 + q)\,q^2 (q - 1)^2 = q^3(q^3 - 1)(q^2 - 1)$ olur. $\mathrm{GL}_3(\mathbb{F}_q)$ için sütunlar şöyle seçilir: sıfırdan farklı herhangi bir vektör, sonra onun gerdiği alt uzayın dışında herhangi bir vektör, sonra ilk ikisinin düzleminin dışında herhangi bir vektör: $(q^3 - 1)(q^3 - q)(q^3 - q^2)$. @prop:pmap-pgl-kernel önermesindeki çekirdek $q - 1$ skaler matristen oluşur ve bölmenin sonucu $q^3(q^3 - 1)(q^2 - 1)$'dir.
:::

::: solution exr:pmap-perspectivity-fixed
$\ell$ üzerinde $X_0$'dan ve birbirinden farklı $A$, $B$ noktaları seçin ve $A' = \varphi(A)$, $B' = \varphi(B)$ olsun. Bunlar $X_0$ değildir, bu yüzden $\ell$ üzerinde değildir. $AA'$ ve $BB'$ doğruları farklıdır, çünkü $A$ ve $B$'den geçen doğru $\ell$'dir. $O = AA' \cap BB'$ olsun. O zaman $O$, $\ell$ üzerinde değildir: aksi hâlde $O = A$ ve $O = B$ olurdu. Aynı biçimde $O$, $m$ üzerinde değildir. $\ell$'den $m$'ye $O$ merkezli $\pi$ perspektivitesi, $\varphi$ gibi, $A \mapsto A'$, $B \mapsto B'$ ve $X_0 \mapsto X_0$ yapar. @thm:pmap-three-points gereğince $\varphi = \pi$ olur.
:::

::: solution exr:pmap-five-points
Noktalara $P$, $Q$, $A$, $B$, $C$ deyin. $PA$, $PB$, $PC$ doğruları farklıdır ve $PQ$'dan farklıdır; aynısı $Q$ için de geçerlidir. Bir demet dual düzlemin bir doğrusudur, bu yüzden @thm:pmap-three-points gereğince demetler arasında $PA \mapsto QA$, $PB \mapsto QB$ ve $PC \mapsto QC$ olan tek bir $\varphi$ projektif dönüşümü vardır. $\varphi(PQ) = PQ$ olsaydı, @exr:pmap-perspectivity-fixed alıştırmasının duali, $\ell \cap \varphi(\ell)$ noktalarının bir doğru üzerinde olduğunu söylerdi. O zaman $A$, $B$, $C$ doğrusal olurdu ve bu yanlıştır. Böylece @thm:pmap-steiner beş noktadan geçen bir konik verir. $C'$ bu noktalardan geçen herhangi bir konik olsun. @thm:pmap-steiner teoremindeki karşıt gereğince $C'$ bir $\varphi'$ dönüşümünden gelir. $X = A$ için $\varphi'(PA)$ doğrusu $A$ ve $Q$'dan geçer, yani $QA$'dır. Aynısı $B$ ve $C$ için de geçerlidir. Böylece $\varphi' = \varphi$ ve $C' = C$ olur.
:::

::: solution exr:pmap-polar-ruler
$t \ne 0$ olmak üzere $A = [a]$, $B = [b]$ ve $P = [a + tb]$ yazın. O zaman $a^{\mathsf T} S b \ne 0$ olur, çünkü aksi hâlde $A$, $B$ noktasındaki teğet doğru üzerinde olurdu. $[a + sb]$ noktası, $(a + tb)^{\mathsf T} S (a + sb) = (s + t)\, a^{\mathsf T} S b = 0$ olduğunda, yani $s = -t$ iken $P$'nin kutup doğrusu üzerindedir. $a$, $b$ tabanında noktalar $(1, 0)$, $(0, 1)$, $(1, t)$, $(1, -t)$'dir ve çapraz oran $(-t \cdot 1)/(1 \cdot t) = -1$ olur. Böylece kutup doğrusu $AB$'yi $P$'nin harmonik eşleniği olan $H$ noktasında, $C'D'$'yi de $P$'nin harmonik eşleniği olan $K$ noktasında keser.

$E = AC' \cap BD'$ ve $F = AD' \cap BC'$ olsun, ayrıca $H' = EF \cap AB$ ve $K' = EF \cap C'D'$ olsun. $E$ merkezli perspektivite, $AB$ üzerindeki $A, B, P, H'$ noktalarını $C', D', P, K'$ noktalarına götürür. $F$ merkezli perspektivite $C', D', P, K'$ noktalarını $B, A, P, H'$ noktalarına götürür. Böylece $x = (A, B; P, H')$ için $x = (B, A; P, H') = 1/x$ olur. $P$ noktası $EF$ üzerinde değildir, çünkü @prop:pmap-complete-quadrilateral önermesinin ispatının gösterdiği gibi, $1 + 1 \ne 0$ iken $AC'BD'$ dörtgeninin üç köşegen noktası doğrusal değildir. Yani $x \ne 1$ ve $x = -1$ olur. Böylece $H' = H$ ve aynı biçimde $K' = K$ olur. $EF$ doğrusu $HK$'dır, yani $P$'nin kutup doğrusudur.
:::

::: solution exr:pmap-rectify
Tabaka için 1. adım $(a, b, c, d) = (2, -2, 2, 2)$ verir, fotoğraf için $(4, -4, 8, 8)$ verir. 4. adım şu matrisin bir katını verir:
$$H = \begin{pmatrix} 2 & 2 & 0 \\ 0 & 4 & 0 \\ 0 & 1 & 1 \end{pmatrix}, \qquad (x, y) \mapsto \Big(\frac{2x + 2y}{y + 1}, \frac{4y}{y + 1}\Big).$$
Ters dönüşüm, ek matrisin bir katıdır: $(u, v) \mapsto \big((2u - v)/(4 - v), v/(4 - v)\big)$. Merkez $(1, \tfrac12)$, $(2, \tfrac43)$ noktasına gider. $(0, 0)$'dan $(3, 2)$'ye giden köşegen ile $(4, 0)$'dan $(1, 2)$'ye giden köşegen, ikisi de uzunluklarının $\tfrac23$'sinde $(2, \tfrac43)$ noktasından geçer. $[x : y : 0]$ noktası $[2x + 2y : 4y : y]$ noktasına gider, bu yüzden ufuk $v = 4$ doğrusudur. Bu doğru, $x = 0$ ve $x = 2$ kenarlarının görüntülerinin kesiştiği $(2, 4)$ noktasından geçer.
:::

::: solution exr:pmap-pascal-hexagram
$720$ sıra, $12$'şerli sınıflara ayrılır: $6$ dönme ve bunların ters çevrilmişleri. Böylece $60$ altıgen vardır. Genel konumda altı nokta için çalıştırdığımız program, dört doğru üzerinde $45$ nokta ve tam üç doğru üzerinde $80$ nokta buldu. $45$ nokta, ortak ucu olmayan iki kirişin $AB \cap DE$ kesişimleridir: bu tür her nokta dört altıgende karşılıklı kenarların kesişimidir. $80$ nokta, on dokuzuncu yüzyılda bulunmuş $20$ ve $60$ noktalık iki aileye ayrılır. İki Pascal doğrusunun diğer bütün kesişimleri yalnızca iki doğru üzerindedir.
:::

::: solution exr:pmap-von-staudt
$f(\infty) = \infty$ ve $m$ orta noktası için $(x, y; m, \infty) = -1$ olduğundan, $f(m)$ noktası $f(x)$ ile $f(y)$'nin orta noktasıdır. $y = 0$ ile bu $f(x/2) = f(x)/2$ verir, sonra $f(x + y) = 2f((x + y)/2) = f(x) + f(y)$ olur. Yani $f(-x) = -f(x)$. $x > 0$, $x \ne 1$ için $(x, -x; 1, x^2)$ dörtlüsü harmoniktir ve $(f(x), -f(x); 1, f(x^2))$ dörtlüsü de öyledir. $(f(x), -f(x); 1, f(x)^2) = -1$ de olduğundan $f(x^2) = f(x)^2$ olur. Böylece $f$ kareleri karelere götürür ve $y > x$ için $f(y) - f(x) = f(y - x) \ge 0$ olur. Sırayı koruyan ve $1$'i sabit bırakan toplamsal bir dönüşüm her rasyonel sayıyı, dolayısıyla her gerçek sayıyı sabit bırakır.
:::

::: solution exr:pmap-poncelet-reciprocal
$S = \operatorname{diag}(1, 1, -1)$ olsun ve $T$, satırları $(1, 0, -c)$, $(0, 1, 0)$, $(-c, 0, c^2 - r^2)$ olan matris, yani $K$'nin matrisi olsun. $[p]$'nin kutup doğrusu $l = Sp$ olan $[l]$'dir, bu yüzden $p = Sl$ olur ve $[p] \in K$ ifadesi $l^{\mathsf T} STS\, l = 0$ demektir. Böylece kutup doğruları, dual düzlemde $M = STS$ olmak üzere $C_M$ koniğini oluşturur. $M$'nin satırları $(1, 0, c)$, $(0, 1, 0)$, $(c, 0, c^2 - r^2)$'dir ve $\det M = -r^2$'dir. @thm:pmap-brianchon teoreminden önceki metin gereğince bu doğrular, $N = M^{-1} = \operatorname{adj}(M)/\det M$ olmak üzere $C_N$ koniğinin teğet doğrularıdır. $\operatorname{adj}(M)$'in sol üst bloğu $\operatorname{diag}(c^2 - r^2, -r^2)$'dir. Böylece $C_N$, $z = 0$ doğrusunu $(r^2 - c^2)x^2 + r^2 y^2 = 0$ olan noktalarda keser. Bu denklemin $[x : y]$ çözümlerinin sayısı $|c| < r$, $|c| = r$ ya da $|c| > r$ iken sırasıyla $0$, $1$ ya da $2$'dir. Yani $C_N$ bir elips, bir parabol ya da bir hiperboldür.
:::
