---
title: Alıştırmalar
source: content/G2-classical-geometry/07-spherical-geometry/exercises.md
source_hash: "aa1b9e6d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:sph-new-york-madrid {level=1}
New York'un enlemi $40.7128^\circ$ K, boylamı $74.0060^\circ$ B'dir. Madrid'in enlemi $40.4168^\circ$ K, boylamı $3.7038^\circ$ B'dir. Yarıçapı $6371$ km olan bir kürede aralarındaki uzaklığı bulun.
:::

::: exercise exr:sph-three-right {level=1}
Bir küresel üçgenin üç açısı da dik açıdır. Kenarlarını ve alanını bulun. Üçgen kürenin hangi kesrini örter?
:::

::: exercise exr:sph-polar-octant {level=1}
Köşeleri $e_1$, $e_2$, $e_3$ olan oktant üçgeninin kutupsal üçgenini bulun. Bu üçgen için @prop:sph-polar-duality önermesini kontrol edin.
:::

::: exercise exr:sph-cosines-dot {level=2}
$\mathbb{R}^3$ içindeki vektörler için $\langle p \times q, r \times s \rangle = \langle p, r \rangle \langle q, s \rangle - \langle p, s \rangle \langle q, r \rangle$ eşitliğini ispatlayın. Bunu $C \times A$ ve $C \times B$ normallerine uygulayın ve @thm:sph-law-cosines teoremini yeniden ispatlayın.
:::

::: exercise exr:sph-law-sines {level=2}
$ABC$ bir küresel üçgen olsun. $\Delta$, @thm:sph-law-sines teoreminin ispatındaki sayı olsun. $\Delta$'nın, $A$, $B$, $C$ vektörlerinin iç çarpımlarından oluşan matrisin determinantı olduğunu gösterin. Buradan $|\det(A, B, C)| = \sin a \sin b \sin C$ eşitliğini çıkarın.
:::

::: exercise exr:sph-small-cosines {level=2}
Bir eşkenar küresel üçgenin kenarı $a$, açısı $A$'dır. $\cos A = \cos a / (1 + \cos a)$ olduğunu gösterin. $a \to 0$ iken $A$'nın limitini, $A = \pi/2$ olduğu kenarı ve $a \to 2\pi/3$ iken $A$'nın limitini bulun.
:::

::: exercise exr:sph-stereo-angles {level=2}
1. $C$, $N$'den geçmeyen bir büyük çember olsun. $s(C)$ görüntüsünün birim çemberle çapça karşıt iki noktada kesiştiğini gösterin.
2. $x_1 = x_3$ büyük çemberinin görüntüsünü bulun.
3. Bir meridyenin ve bir enlem çemberinin görüntülerinin, @thm:sph-stereographic-conformal teoreminin öngördüğü gibi dik açıyla kesiştiğini gösterin.
:::

::: exercise exr:sph-pentagon {level=2}
Düzgün bir küresel beşgenin beş eşit kenarı ve beş eşit $\alpha$ açısı vardır; beşgen bir yarım kürenin içinde kalır. $\alpha = 2\pi/3$ iken alanını bulun. Her düzgün küresel beşgen için $\alpha > 3\pi/5$ olduğunu gösterin. Düzlemle karşılaştırın.
:::

::: exercise exr:sph-stereo-antipode {level=2}
@sec:sph-stereographic kısmının sonundaki iki formülü ispatlayın: $s(-x) = -1/\overline{s(x)}$ ve ekvatora göre yansıma $z \mapsto 1/\bar{z}$ olur. $z \mapsto -1/\bar{z}$ dönüşümünün sabit noktası olmadığını gösterin ve bunu küreyle açıklayın.
:::

::: exercise exr:sph-fix-three {level=3}
1. Kürenin, aynı büyük çember üzerinde olmayan üç noktayı sabit tutan bir izometrisinin özdeşlik dönüşümü olduğunu ispatlayın.
2. $x$ ve $y$, $S^2$'nin $y \ne \pm x$ koşulunu sağlayan noktaları olsun. $x$ ve $y$'yi sabit tutan bir izometrinin özdeşlik dönüşümü ya da $x$ ile $y$'den geçen büyük çembere göre yansıma olduğunu ispatlayın. $A \in \mathrm{O}(3)$ için $A(p \times q) = \det(A) \, (Ap \times Aq)$ eşitliğini kullanın.
:::

::: exercise exr:sph-twelve-pentagons {level=3}
Küre, kenarları boyunca kesişen $F$ tane eş düzgün küresel beşgenle örtülmüştür ve her köşede üç beşgen vardır. $F = 12$ olduğunu iki yolla ispatlayın: @thm:sph-girard ile ve @thm:sph-legendre-euler ile. Hangi çokyüzlü böyle bir örtü verir?
:::

::: exercise exr:sph-angle-sum-range {level=3}
Her küresel üçgenin açı toplamının $(\pi, 3\pi)$ açık aralığında olduğunu ispatlayın. Bu aralıktaki her değerin ortaya çıktığını göstermek için eşkenar üçgenleri kullanın.
:::

::: exercise exr:sph-two-reflections {level=3}
İki büyük çember $u$ ve $-u$ noktalarında $\theta$ açısıyla kesişiyor. Bu çemberlere göre yansımaların çarpımının, $u$'dan geçen eksen etrafında $2\theta$ açısı kadar bir dönme olduğunu ispatlayın. Buradan kürenin her dönmesinin iki yansımanın çarpımı olduğunu çıkarın.
:::

::: exercise exr:sph-solve-sas {level=3 compute=true}
İki kenarı $b$, $c$ ve aralarındaki $A$ açısı verilen bir küresel üçgeni çözen bir program yazın. Program $a$, $B$, $C$ ve alanı döndürsün. $b = 60^\circ$, $c = 80^\circ$ ve $A = 50^\circ$ olan üçgeni çözün. Sinüs teoremi burada $B$ ve $C$'yi bulmak için neden kötü bir yoldur?
:::

::: exercise exr:sph-girard-invention {level=4 source=girard1629}
Albert Girard teoremini 1629'da bir orantı olarak ifade etti: bir küresel üçgenin alanının yarım kürenin alanına oranı, açı toplamının iki dik açıyı aşan kısmının dört dik açıya oranına eşittir.

1. Bu orantının @thm:sph-girard teoremi olduğunu gösterin.
2. Bir yarım kürenin içinde kalan $n$ kenarlı dışbükey bir küresel çokgen için aynı orantıyı ifade edin ve ispatlayın.
3. Bunu kullanarak köşeleri $(\pm 1, \pm 1, 1)/\sqrt{3}$ olan küresel karenin alanını bulun.
:::

::: exercise exr:sph-legendre-euler {level=4 source=legendre1794}
Legendre'ın @thm:sph-legendre-euler için verdiği ispat, çokyüzlüyü içindeki bir $O$ noktasından izdüşürür.

1. $O$'dan çıkan her ışının sınırı tek bir noktada kestiği ve hiçbir yüzün $O$'dan geçen bir düzlemde olmadığı bir $O$ noktası bulunan her çokyüzlü için ispatın işlediğini gösterin.
2. Bir resim çerçevesi, kare biçimli bir deliği olan ve kalın yapılmış bir karenin oluşturduğu çokyüzlüdür. Her yüz bir dörtgen olduğunda $V = 16$, $E = 32$ ve $F = 16$ olduğunu gösterin. İspatın hangi adımı bozulur?
:::

::: exercise exr:sph-euler-trig {level=4 source=euler1782}
Leonhard Euler 1782'de küresel trigonometrinin formüllerini birkaç temel ilkeden türetti. $ABC$, $C = \pi/2$ olan ve kenarları $\pi/2$'den küçük olan bir küresel üçgen olsun. Dik üçgenler için şu formülleri ispatlayın:
$$\cos c = \cos a \cos b, \quad \sin a = \sin c \sin A, \quad \tan b = \tan c \cos A, \quad \tan a = \sin b \tan A.$$
Sonra $a$ ile $b$'nin ve $A$ ile $B$'nin yerlerini değiştirerek her türden öbür formülleri bulun.
:::

## Konuşalım

- Kürede bir üçgenin açı toplamı onun alanını ölçer. $\pi$'den küçük bir açı toplamı neye işaret ederdi? Bölüm 10 ile karşılaştırın.
- Dünya'nın hangi haritaları büyük çemberleri düz doğrular olarak gösterir? Hangileri loksodromları düz doğrular olarak gösterir? Tek bir harita ikisini birden yapabilir mi?
