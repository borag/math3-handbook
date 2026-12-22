---
title: Çözümler
source: content/G2-classical-geometry/06-conics-quadrics/solutions.md
source_hash: "f87a31dc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cnq-conics
1. $a = 5$, $b = 3$, bu yüzden $e = \sqrt{1 - 9/25} = 4/5$. Odaklar $(\pm 4, 0)$ ve doğrultmanlar $x = \pm 25/4$'tür.
2. Düzlem, koninin doğrularından daha az diktir, çünkü $60° > 45°$. Bu yüzden kesit bir elipstir ve $e = \cos 60° / \cos 45° = 1/\sqrt2$.
3. $a = 3$ ve $c = 5$, bu yüzden $b^2 = 16$ ve hiperbol $x^2/9 - y^2/16 = 1$'dir.
:::

::: answer chk:cnq-matrices
1. $\hat A$ matrisinin satırları $(0, 1, -2)$, $(1, 0, 3)$ ve $(-2, 3, -1)$'dir.
2. Evet: $\det \hat A = -\det A = 0$. Konik $(x + 2y - 1)(x + 2y + 1)$'dir, yani iki paralel doğru.
3. Değişmez, çünkü bir ötelemenin $\hat M$ matrisi için $\det \hat M = 1$'dir.
:::

::: answer chk:cnq-euclidean
1. $\operatorname{tr} A = 0$, $\det A = -1/4$ ve $\det \hat A = 1/4$.
2. $\lambda = \pm 1/2$ ve $k = -1$, bu yüzden $x^2/2 - y^2/2 - 1$ olur ve $a = b = \sqrt2$.
3. $\operatorname{tr} A = 1$ ve $\det \hat A = -1/4$, bu yüzden $p^2 = 1/4$ ve $p = 1/2$.
:::

::: answer chk:cnq-affine
1. $\det A = -3$ ve $\det \hat A = 3 \ne 0$: bir hiperbol.
2. $\det A = 0$ ve $\det \hat A = -1/4 \ne 0$: bir parabol.
3. Sanal elipsin ve iki sanal paralel doğrunun hiç gerçek noktası yoktur. Nokta türünün ise tek bir gerçek noktası vardır.
:::

::: answer chk:cnq-quadrics
1. Bu, $x^2 + y^2 - (z + 1)^2 + 1$'dir, yani iki kanatlı hiperboloit.
2. $x = 1$, $z = y$ doğruları ve $y = 1$, $z = x$ doğruları.
3. 2, 3 ve 8. satırlar. Bunlarda $\hat A$ matrisinin negatif özdeğerlerinin sayısı çifttir ve hiçbir özdeğeri sıfır değildir.
:::

::: answer chk:cnq-five-points
1. $A P + b = (2, 4)$, bu yüzden teğet doğru $2(x - 2) + 4(y - 1) = 0$, yani $x + 2y = 4$'tür.
2. Evet, $y(y - 1)$. Noktalardan hiçbir dördü bir doğru üzerinde değildir, bu yüzden konik tektir. Üç nokta $y = 0$ üzerinde olduğundan dejeneredir.
3. $x(x - 1)$, $y(y - 1)$ ve $(x - y)(x + y - 1)$.
:::

::: answer chk:cnq-compute
1. Bütün köşegen elemanları $0$'dır, bu yüzden 2. satırı ve sütunu 1. satıra ve sütuna ekleyin. Bu, $(2, 1)$ ve $(1, 0)$ satırlarını verir. $2$ pivotu pozitiftir ve satırı ile sütununu temizlemek $-1/2$ bırakır. İmza $(1, 1)$'dir.
2. $A$ matrisinin imzası $(0, 2)$'dir, bu yüzden program işaretlerin yerini değiştirir ve $(2, 0)$ ile $(2, 1)$ bulur: bir elips.
3. $\alpha = 1$, $\beta = 0$, $\gamma = -1$ ve $\beta^2 - \alpha \gamma = 1 > 0$. Doğru, parabolle $(\pm 1, 1)$ noktalarında, yani iki noktada kesişir.
:::

## Alıştırmalar

::: solution exr:cnq-type-ellipse
$A$ matrisinin satırları $(3, 1)$ ve $(1, 3)$'tür. $(1, 1)/\sqrt2$ üzerinde özdeğeri $4$, $(1, -1)/\sqrt2$ üzerinde özdeğeri $2$'dir. Bu koordinatlarda konik $4 s_1^2 + 2 s_2^2 = 1$'dir, merkezi $0$ olan bir elips. Eksenleri $y = x$ ve $y = -x$ doğrularıdır. Yarı eksenleri $y = x$ boyunca $1/2$, $y = -x$ boyunca $1/\sqrt2$'dir.
:::

::: solution exr:cnq-ecc-axes
$e = \sqrt{1 - b^2/a^2} = \sqrt{1 - 25/169} = 12/13$ ve $(\pm e a, 0) = (\pm 12, 0)$ odakları birbirinden $24$ uzaktadır. $e = 1/2$ ancak ve ancak $b^2 / a^2 = 3/4$, yani $b = (\sqrt3/2) a$ ise sağlanır.
:::

::: solution exr:cnq-parabola-matrix
Konik $q = x^2 + 2x - y$'dir, bu yüzden $A = \operatorname{diag}(1, 0)$, $b = (1, -1/2)$ ve $c = 0$. $\hat A$ matrisinin satırları $(1, 0, 1)$, $(0, 0, -1/2)$ ve $(1, -1/2, 0)$'dır. $\det A = 0$ ve $\det \hat A = -1/4$. $A$ matrisinin imzası $(1, 0)$, $\hat A$ matrisinin imzası ise $(2, 1)$'dir, çünkü $\det \hat A < 0$ ve $a_{11} > 0$. Bu, tablodaki paraboldür.
:::

::: solution exr:cnq-degenerate-family
$\hat A$ matrisinin satırları $(1, 0, 1)$, $(0, -1, 0)$, $(1, 0, t)$'dir ve $\det \hat A = 1 - t$. Bu yüzden konik $t = 1$ için dejeneredir. O zaman $(x + 1)^2 - y^2 = (x + 1 - y)(x + 1 + y)$ olur: $(-1, 0)$ noktasında birbirini kesen $y = x + 1$ ve $y = -x - 1$ doğruları.
:::

::: solution exr:cnq-normal-form
$A$ matrisinin satırları $(1, 2)$ ve $(2, 1)$'dir. $(1, 1)/\sqrt2$ üzerinde özdeğeri $3$, $(1, -1)/\sqrt2$ üzerinde özdeğeri $-1$'dir. Merkez $A t = (3, 3)$ denkleminin çözümüdür, yani $t = (1, 1)$ ve $q(t) = 2$. Böylece $q = 3 s_1^2 - s_2^2 + 2$. $-1/2$ ile çarpın ve eksenlerin yerini değiştirin: normal biçim $x^2/2 - y^2/(2/3) - 1$'dir. Bu, merkezi $(1, 1)$ olan ve odak ekseni $(1, -1)$ boyunca uzanan bir hiperboldür. Kontrol: $\operatorname{tr} A = 2 = 3 - 1$, $\det A = -3$ ve $\det \hat A = -6$, bu yüzden $k = -6 / -3 = 2$.
:::

::: solution exr:cnq-five-concrete
$q = a x^2 + h xy + a' y^2 + d x + e y + c$ yazın. $(0, 0)$ noktası $c = 0$ verir, sonra $(1, 0)$ noktası $d = -a$ ve $(0, 1)$ noktası $e = -a'$ verir. $(2, 1)$ ve $(1, 2)$ noktaları $2a + 2h = 0$ ve $2a' + 2h = 0$ verir. Böylece $a = a' = -h$ olur ve $a = 1$ için konik $x^2 - xy + y^2 - x - y$'dir. $\det A = 3/4 > 0$ ve $\det \hat A = -3/4$'tür; işareti $a_{11}$'in işaretinin tersidir, bu yüzden konik bir elipstir.
:::

::: solution exr:cnq-hyperboloid-lines
Burada $w = (1, 1)$, $z = 1$ ve $J w = (-1, 1)$'dir, bu yüzden $u_\pm = ((1, 1) \pm (-1, 1))/2$, yani $u_+ = (0, 1)$ ve $u_- = (1, 0)$. Doğrular $(1, 1 + t, 1 + t)$ ve $(1 + t, 1, 1 + t)$'dir. Birincisinde $1 + (1 + t)^2 - (1 + t)^2 = 1$ olur, ikincisi de $x$ ile $y$ yer değiştirerek aynıdır.
:::

::: solution exr:cnq-hyperbola-reflect
$|PF_1| - |PF_2| = 2a$ olsun, $\ell$ de $F_1 P F_2$ açısının açıortayı olsun ve $F_2'$ de $F_2$ noktasının $\ell$'ye göre yansıması olsun. Bu nokta $P F_1$ doğru parçası üzerindedir ve $|F_1 F_2'| = 2a$'dır. $X \ne P$ olan $X \in \ell$ için üçgen eşitsizliği $|XF_1| - |XF_2| = |XF_1| - |XF_2'| < 2a$ verir. Standart koordinatlarda, $F_2 = (c, 0)$ ile, $x > 0$ yarı düzleminde $|XF_1| - |XF_2| > 2a$ olan noktalar, @thm:cnq-two-foci gereğince $g = x^2/a^2 - y^2/b^2 - 1 > 0$ olanlardır. Böylece $P$ yakınında $\ell$ üzerinde $g \le 0$ olur ve $\ell$ boyunca bir $v$ yönü için $t = 0$, $g(P + t v)$ fonksiyonunun çift katlı köküdür. Demek ki $\ell$, $P$ noktasındaki teğettir.
:::

::: hint exr:cnq-two-spheres
İkinci küre $\Pi$ düzleminin öbür yüzüne $F_2$ noktasında değer ve $K$ konisine bir $C_2$ çemberi boyunca değer. Elips üzerindeki $P$ için $|PF_1| = |PQ_1|$ ve $|PF_2| = |PQ_2|$ olur, çünkü bir noktadan bir küreye çizilen iki teğet doğru parçası eşittir. Burada $Q_1$, $Q_2$, $VP$ doğrusunun $C_1$ ve $C_2$ ile kesiştiği noktalardır. $P$, $Q_1$ ile $Q_2$ arasındadır.
:::

::: hint exr:cnq-invariant-shape
$x^2/a^2 + y^2/b^2 - 1$ elipsi için $\det A = 1/(a^2 b^2)$ ve $\det \hat A = -1/(a^2 b^2)$'dir. Değişmezlik için @prop:cnq-invariants kullanın. @ex:cnq-euclidean için $1296 / 36^{3/2} = 6 = 3 \cdot 2$.
:::

::: hint exr:cnq-ruling-meet
Bel çemberinden geçen doğruları kullanın: birinci doğrular ailesinden $(\cos\varphi, \sin\varphi, 0)$ noktasından geçen doğrunun yönü $(-\sin\varphi, \cos\varphi, 1)$, ikinci aileden aynı noktadan geçen doğrunun yönü $(\sin\varphi, -\cos\varphi, 1)$'dir. Ortak bir nokta için çözün. Birinci doğrular ailesinden $\varphi$ açısına karşılık gelen doğru ile ikinci doğrular ailesinden $\varphi + \pi$ açısına karşılık gelen doğru paraleldir.
:::

::: hint exr:cnq-no-lines
$p + t v$ ifadesini denklemde yerine koyun ve $t^2$'nin katsayısına bakın. Hiperboloitte $|z| \ge 1$'dir, bu yüzden $v_3 \ne 0$ olan bir doğru hiperboloitten çıkar ve $v_3 = 0$ olan bir doğru için $v_1^2 + v_2^2 = 0$ gerekir. Paraboloitte $v_1^2 + v_2^2$ katsayısı $0$ olmalıdır, bu yüzden doğru düşeydir.
:::

::: hint exr:cnq-compute-five
Bir noktası tekrarlanan çekilişleri atlayın. Bir çalıştırmada çekilişlerin yaklaşık $\%63$'ü hiperbol, $\%27$'si elips ve $\%8$'i dejenere konik verdi. Dejenere konikler çoğunlukla üç noktanın bir doğru üzerine düşmesinden doğdu. Hiç parabol çıkmadı: bir parabol $\det A = 0$ gerektirir, bu da bir denklem daha demektir. $P_1$ noktasındaki teğet doğrunun yönü $J(A P_1 + b)$'dir.
:::

::: hint exr:cnq-cylinder
Silindirin içindeki $r$ yarıçaplı her küre ona yatay bir çember boyunca değer. $P$ noktasından küreler için çizilen iki teğet doğru parçası, silindirin $P$ noktasından geçen doğrusu boyunca uzanır ve toplamları iki değme çemberi arasındaki $2r / \sin\beta$ uzaklığına eşittir. Küçük eksen yataydır ve uzunluğu $2r$'dir.
:::

::: hint exr:cnq-apollonius
Elips için $X^2/a^2 + y^2/b^2 = 1$ denkleminde $x = X + a$ yazın. O zaman $y^2 = (2b^2/a) x - (b^2/a^2) x^2$ olur. Yunanca parabolē, elleipsis ve hyperbolē sözcükleri uygulama, eksik kalma ve fazlalık anlamına gelir.
:::

::: hint exr:cnq-sylvester
$\sum_i d_i y_i^2$ formunun $r$ pozitif katsayısı, $\sum_i e_i z_i^2$ formunun $r' < r$ pozitif katsayısı olsun. Pozitif $e_i$ için $z_i = 0$ olan $r'$ denklem ile $d_j \le 0$ olan $n - r$ katsayı için $y_j = 0$ denklemlerinin birlikte sıfırdan farklı bir çözümü vardır, çünkü bunların sayısı $r' + n - r < n$'dir. İki formu da bu çözümde değerlendirin.
:::
