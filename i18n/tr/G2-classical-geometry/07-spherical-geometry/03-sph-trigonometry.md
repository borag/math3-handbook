---
title: Küresel trigonometri
source: content/G2-classical-geometry/07-spherical-geometry/03-sph-trigonometry.md
source_hash: "428edc20"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Küre üzerindeki bir üçgenin üç kenarı ve üç açısı vardır. Gökbilimciler yıldızların konumlarını hesaplamak için bunları birbirine bağlayan bağıntılara ihtiyaç duydu. Bu bağıntıları standart iç çarpım ve vektörel çarpım ile ispatlayacağız.

## Üçgenler ve açıları

::: definition def:sph-triangle (Küresel üçgen)
Bir $ABC$ **küresel üçgen**i (spherical triangle), $S^2$'nin aynı büyük çember üzerinde olmayan üç $A$, $B$, $C$ noktasıyla verilir. Kenarları $BC$, $CA$, $AB$ yaylarıdır ve uzunlukları şunlardır:
$$a = d(B, C), \quad b = d(C, A), \quad c = d(A, B).$$
$C$ köşesindeki açı, $CA$ ve $CB$ yaylarının $C$ noktasındaki teğet vektörleri arasındaki açıdır. $A$, $B$, $C$ harflerini açılar için de kullanırız.
:::

::: lean def:sph-triangle
:::

Köşeler doğrusal bağımsızdır, bu yüzden hiçbir ikisi eşit ya da antipodal değildir ve bütün kenarlar ile açılar $(0, \pi)$ aralığındadır.

$CA$ yayının $C$ noktasındaki teğet vektörü, $A - \langle A, C \rangle C$ yönündeki $t_A$ birim vektörüdür. @sec:sph-great-circles kısmındaki gibi şunu yazarız:
$$A = \cos b \, C + \sin b \, t_A, \qquad B = \cos a \, C + \sin a \, t_B,$$
Burada $t_B$, $CB$ yayının teğet vektörüdür ve $\cos C = \langle t_A, t_B \rangle$ eşitliği geçerlidir. $v \mapsto C \times v$ dönüşümü, $C$'ye ortogonal düzlemi bir dik açı kadar döndürür ve $t_A$'yı $C \times A$'nın bir katına götürür. Bu yüzden $C$ köşesindeki açı, iki kenarın düzlemlerinin normalleri olan $C \times A$ ve $C \times B$ arasındaki açıdır.

::: theorem thm:sph-law-cosines (Kosinüs teoremi)
Bir küresel üçgende şu eşitlik sağlanır:
$$\cos c = \cos a \cos b + \sin a \sin b \cos C.$$
:::

::: proof
Yukarıdaki $A$ ve $B$ formüllerinin iç çarpımını alın. $t_A$ ve $t_B$, $C$'ye ortogonal olduğundan şu bulunur:
$$\cos c = \langle A, B \rangle = \cos a \cos b + \sin a \sin b \, \langle t_A, t_B \rangle = \cos a \cos b + \sin a \sin b \cos C.$$
:::

::: lean thm:sph-law-cosines
:::

Kosinüs teoremi, iki kenar ve aralarındaki açıdan üçüncü kenarı verir; üç kenardan da her açıyı verir.

## Kutupsal üçgen

Bir üçgenin kenarlarının kutupları ikinci bir üçgen oluşturur; @fig:sph-polar içindeki resme bakın.

::: definition def:sph-polar-triangle (Kutupsal üçgen)
$ABC$ bir küresel üçgen olsun. $A'$, $B$ ve $C$'ye ortogonal olan ve $\langle A', A \rangle > 0$ koşulunu sağlayan birim vektör olsun; $B'$ ve $C'$ de aynı biçimde tanımlansın. $A'B'C'$ üçgenine $ABC$'nin **kutupsal üçgen**i (polar triangle) denir.
:::

::: lean def:sph-polar-triangle
:::

Yani $A'$, $BC$ büyük çemberinin $A$ ile aynı tarafta kalan kutbudur. $\det(A, B, C) > 0$ ise $A' = (B \times C)/|B \times C|$ olur; $B'$ ve $C'$ harflerin devirli kaydırılmasıyla bulunur.

::: figure fig:sph-polar {fig=g2-sph-polar width=0.5}
Bir $ABC$ üçgeni ve onun $A'B'C'$ kutupsal üçgeni. $A'$ köşesi, $BC$ kenarının $A$ tarafındaki kutbudur. Resmi çizen program, $A'B'C'$ üçgeninin kenarlarının $\pi - A$, $\pi - B$ ve $\pi - C$ olduğunu kontrol eder.
:::

::: proposition prop:sph-polar-duality (Kutupsal dualite) {lean="none: this library has not stated it yet"}
$A'B'C'$, $ABC$'nin kutupsal üçgeni olsun; kenarları $a'$, $b'$, $c'$ ve açıları $A'$, $B'$, $C'$ olsun.

1. $A'B'C'$ bir küresel üçgendir ve kutupsal üçgeni $ABC$'dir.
2. Her üçgenin kenarları, $\pi$ eksi öbür üçgenin açılarıdır:
$$a' = \pi - A, \quad b' = \pi - B, \quad c' = \pi - C, \qquad a = \pi - A', \quad b = \pi - B', \quad c = \pi - C'.$$
:::

::: proof
(1) $M$, satırları $A'$, $B'$, $C'$ olan matris ve $N$, sütunları $A$, $B$, $C$ olan matris olsun. $MN$ çarpımının köşegeninde $\langle A', A \rangle$, $\langle B', B \rangle$, $\langle C', C \rangle$ elemanları vardır ve bunların hepsi pozitiftir; öbür elemanlar $0$'dır. Bu yüzden $M$ tersinirdir ve $A'$, $B'$, $C'$ doğrusal bağımsızdır. Ayrıca $A \perp B', C'$ ve $\langle A, A' \rangle > 0$ olduğundan $A$, $A'B'C'$ üçgeninin kutupsal üçgeninin birinci köşesidir.

(2) $t_B$ ve $t_C$, $AB$ ve $AC$ yaylarının $A$ noktasındaki teğet vektörleri olsun; bunlar $A$'ya ortogonal olan $P$ düzlemindedir. $B'$ noktası $A$'ya ve $C$'ye ortogonaldir, bu yüzden $P$ içindedir ve $t_C$'ye ortogonaldir. $B = \cos c \, A + \sin c \, t_B$ eşitliğinden $\langle B', t_B \rangle > 0$ çıkar. Aynı biçimde $C' \in P$, $C' \perp t_B$ ve $\langle C', t_C \rangle > 0$ olur.

$P$ içinde $t_B = (1, 0)$ ve $t_C = (\cos A, \sin A)$ olacak şekilde koordinatlar alın. $t_C$'ye ortogonal birim vektörler $\pm(\sin A, -\cos A)$'dır ve $\langle B', t_B \rangle > 0$ koşulu $B' = (\sin A, -\cos A)$ verir. Aynı biçimde $C' = (0, 1)$ olur. Böylece $\cos a' = \langle B', C' \rangle = -\cos A$ ve $a' = \pi - A$ bulunur. Öbür iki kenar da aynı biçimde bulunur. 1. madde gereğince $A'B'C'$'nin kutupsal üçgeni $ABC$'dir, bu yüzden aynı akıl yürütme $A'B'C'$'ye uygulanınca $a = \pi - A'$, $b = \pi - B'$ ve $c = \pi - C'$ bulunur.
:::

Kutupsal üçgen, kenarlarla ilgili önermeleri açılarla ilgili önermelere çevirir.

::: theorem thm:sph-dual-law-cosines (Dual kosinüs teoremi) {lean="none: the proof needs polar duality, which this library has not stated yet"}
Bir küresel üçgende şu eşitlik sağlanır:
$$\cos C = -\cos A \cos B + \sin A \sin B \cos c.$$
:::

::: proof
@thm:sph-law-cosines teoremini kutupsal üçgene uygulayın: $\cos c' = \cos a' \cos b' + \sin a' \sin b' \cos C'$. @prop:sph-polar-duality gereğince $c' = \pi - C$, $a' = \pi - A$, $b' = \pi - B$ ve $C' = \pi - c$ olur. $\cos(\pi - x) = -\cos x$ ve $\sin(\pi - x) = \sin x$ olduğundan bu eşitlik $-\cos C = \cos A \cos B - \sin A \sin B \cos c$ biçimini alır.
:::

Dual kosinüs teoremi her kenarı üç açıdan verir, bu yüzden küre üzerinde açılar bir üçgenin büyüklüğünü belirler (@cor:sph-no-similar).

## Sinüs teoremi

::: theorem thm:sph-law-sines (Sinüs teoremi) {lean="none: this library has not stated it yet"}
Bir küresel üçgende şu eşitlik sağlanır:
$$\frac{\sin A}{\sin a} = \frac{\sin B}{\sin b} = \frac{\sin C}{\sin c}.$$
:::

::: proof
@thm:sph-law-cosines gereğince $\sin a \sin b \cos C = \cos c - \cos a \cos b$ olur. Böylece şunu buluruz:
$$\sin^2 a \sin^2 b \sin^2 C = (1 - \cos^2 a)(1 - \cos^2 b) - (\cos c - \cos a \cos b)^2 = \Delta,$$
burada $\Delta$ şu sayıdır:
$$\Delta = 1 - \cos^2 a - \cos^2 b - \cos^2 c + 2 \cos a \cos b \cos c.$$
O zaman $\sin^2 C / \sin^2 c = \Delta / (\sin^2 a \sin^2 b \sin^2 c)$ olur. $a$, $b$, $c$'nin yerleri değiştirildiğinde sağ taraf değişmez, bu yüzden $\sin^2 A / \sin^2 a$, $\sin^2 B / \sin^2 b$, $\sin^2 C / \sin^2 c$ oranlarının üçü de eşittir. Bütün sinüsler pozitiftir, bu yüzden karekök alabiliriz.
:::

$\Delta$ sayısı, $A$, $B$, $C$'nin iç çarpımlarından oluşan matrisin determinantıdır, yani $\Delta = \det(A, B, C)^2$ olur (@exr:sph-law-sines).

## Küçük üçgenler

Kürenin küçük bir parçası düz görünür ve düzlemdeki kosinüs teoremi küresel olanın limitidir.

::: proposition prop:sph-small-triangles (Küçük üçgenler) {lean="none: this library has not stated it yet"}
Yarıçapı $R$ olan kürede bir üçgenin kenar uzunlukları $a$, $b$, $c$ ve $c$'nin karşısındaki açı $C$ olsun. Sabit $a$, $b$ ve $C$ için şu sağlanır:
$$c^2 = a^2 + b^2 - 2ab \cos C + O(1/R^2) \quad \text{şu durumda: } R \to \infty.$$
:::

::: proof
Birim kürede kenarlar $a/R$, $b/R$, $c/R$'dir, bu yüzden @thm:sph-law-cosines şunu verir:
$$\cos \frac{c}{R} = \cos \frac{a}{R} \cos \frac{b}{R} + \sin \frac{a}{R} \sin \frac{b}{R} \cos C.$$
Üçgen eşitsizliği gereğince $c \le a + b$ olur, bu yüzden $c$ sınırlı kalır. Küçük $x$ için $\cos x = 1 - x^2/2 + O(x^4)$ ve $\sin x = x + O(x^3)$ eşitliklerini kullanın. Sol taraf $1 - c^2/(2R^2) + O(R^{-4})$, sağ taraf ise $1 - (a^2 + b^2)/(2R^2) + ab \cos C / R^2 + O(R^{-4})$ olur. $1$'i çıkarın ve $-2R^2$ ile çarpın.
:::

::: check chk:sph-trigonometry
1. Eşkenar bir küresel üçgenin kenarı $a = \pi/3$'tür. Kosinüs teoremiyle $\cos A$ değerini bulun.
2. Bir üçgenin kutupsal üçgeninin açıları $\pi/2$, $\pi/2$, $\pi/3$'tür. Üçgenin kenarları nelerdir?
3. Bir küresel üçgenin açıları $A = B = \pi/2$'dir. Dual kosinüs teoremini kullanarak $a$ ve $b$ kenarlarını bulun.
:::
