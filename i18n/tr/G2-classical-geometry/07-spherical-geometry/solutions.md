---
title: Çözümler
source: content/G2-classical-geometry/07-spherical-geometry/solutions.md
source_hash: "8e39c608"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sph-great-circles
1. $\arccos(1/\sqrt{2}) = \pi/4$ ve $\arccos(-1) = \pi$.
2. $(1, 0, 0) \times (0, 0, 1) = (0, -1, 0)$, bu yüzden kutuplar $\pm(0, 1, 0)$'dır ve $x_2 = 0$.
3. Kutuplar $e_3$ ve $e_1$'dir ve $e_3 \times e_1 = e_2$. Çemberler $(0, \pm 1, 0)$ noktalarında kesişir.
:::

::: answer chk:sph-isometries
1. Kutup $n = (1, -1, 0)/\sqrt{2}$'dir ve $\sigma(x_1, x_2, x_3) = (x_2, x_1, x_3)$. Ayna, $x_1 = x_2$ büyük çemberidir.
2. Hayır, çünkü $-I$ hiçbir noktayı sabit tutmaz. $-I$, $x_1 = 0$, $x_2 = 0$ ve $x_3 = 0$ büyük çemberlerine göre yansımaların çarpımıdır ve $\det(-I) = -1$ olduğu için üç yansıma gerekir.
3. Ekvatora göre yansımadır; @thm:sph-three-reflections teoreminin ispatındaki gibi.
:::

::: answer chk:sph-trigonometry
1. $\cos(\pi/3) = \cos^2(\pi/3) + \sin^2(\pi/3) \cos A$ eşitliği $1/2 = 1/4 + (3/4) \cos A$ verir, bu yüzden $\cos A = 1/3$ ve $A \approx 70.5^\circ$.
2. @prop:sph-polar-duality gereğince kenarlar $\pi - \pi/2 = \pi/2$, $\pi/2$ ve $\pi - \pi/3 = 2\pi/3$'tür.
3. $A$ köşesindeki dual kosinüs teoremi $0 = \sin C \cos a$ verir, bu yüzden $a = \pi/2$ ve aynı yolla $b = \pi/2$.
:::

::: answer chk:sph-area
1. Alanı $2\pi/3$'tür, bu da $4\pi$'nin altıda biridir.
2. $\pi/2 + \pi/3 + \pi/4 - \pi = \pi/12$.
3. Hayır. Açı toplamı $\pi$ olurdu, bu yüzden @thm:sph-girard gereğince alan $0$ olurdu.
:::

::: answer chk:sph-stereographic
1. $(1, 0)$, $(0, 0)$ ve $(0, 3)$, çünkü $1 - 4/5 = 1/5$.
2. Ekvator birim çembere gider. Bir meridyen $N$'den geçen bir çember olduğu için $0$'dan geçen bir doğruya gider.
3. $r^2 = 2$ ile $(2, 2, 1)/3$ bulunur.
:::

::: answer chk:sph-elliptic
1. İç çarpım $-1/\sqrt{2}$'dir, mutlak değeri $1/\sqrt{2}$'dir ve uzaklık $\pi/4$'tür.
2. $(1, 0, 0)$ ve $(0, 1, -1)$ kutuplarının vektörel çarpımı $\pm (0, 1, 1)/\sqrt{2}$ çiftini verir.
3. En büyük uzaklık $\pi/2$'dir, örneğin $e_1$ ve $e_2$ noktaları için.
:::

::: answer chk:sph-compute
1. Arccos, $0$ ve $\pi$'ye yakın açılarda duyarlığını kaybeder ve teğet vektörlerin normalleştirilmesi gerekirdi.
2. Ekvator hem bir büyük çember hem de yön açısı $90^\circ$ olan bir loksodromdur, bu yüzden iki uzaklık da $6371 \cdot \pi/2 \approx 10\,008$ km'dir.
3. Orta noktalar $(1, 1, 0)/\sqrt{2}$, $(0, 1, 1)/\sqrt{2}$ ve $(1, 0, 1)/\sqrt{2}$'dir ve herhangi ikisi arasındaki uzaklık $1$'dir.
:::

## Alıştırmalar

::: solution exr:sph-new-york-madrid
İki noktanın iç çarpımı $0.6174$'tür, bu yüzden uzaklık $\arccos 0.6174 = 0.9054$'tür. Bu $51.87^\circ$, yani $6371 \cdot 0.9054 \approx 5768$ km eder.
:::

::: solution exr:sph-three-right
@thm:sph-dual-law-cosines gereğince $\cos a = (\cos A + \cos B \cos C)/(\sin B \sin C) = 0$, bu yüzden $a = b = c = \pi/2$. @thm:sph-girard gereğince alan $3\pi/2 - \pi = \pi/2$'dir, yani kürenin sekizde biri.
:::

::: solution exr:sph-polar-octant
$e_2$ ve $e_3$'e ortogonal olan ve $\langle A', e_1 \rangle > 0$ koşulunu sağlayan birim vektör $e_1$'dir. Yani oktant üçgeni kendi kutupsal üçgenidir ve gerçekten de $\pi - \pi/2 = \pi/2$.
:::

::: hint exr:sph-cosines-dot
$\langle p \times q, r \times s \rangle = \langle p, q \times (r \times s) \rangle$ yazın ve $q \times (r \times s) = \langle q, s \rangle r - \langle q, r \rangle s$ açılımını kullanın. Normaller için $\langle C \times A, C \times B \rangle = \cos c - \cos a \cos b$, ayrıca $|C \times A| = \sin b$, $|C \times B| = \sin a$ ve normaller arasındaki açı $C$'dir.
:::

::: hint exr:sph-law-sines
Köşegeninde $1$, başka yerlerde $\cos a$, $\cos b$, $\cos c$ bulunan matrisin determinantını açın. Bu matris $N^{\mathsf{T}} N$'dir; burada $N$'nin sütunları $A$, $B$, $C$'dir, bu yüzden $\Delta = \det(N)^2$. @thm:sph-law-sines teoreminin ispatı $\Delta = \sin^2 a \sin^2 b \sin^2 C$ verir.
:::

::: hint exr:sph-small-cosines
Kosinüs teoremi $\cos a = \cos^2 a + \sin^2 a \cos A$ verir ve $\sin^2 a = (1 - \cos a)(1 + \cos a)$. Limitler $\pi/3$ ve $\pi$'dir ve $a = \pi/2$ için $A = \pi/2$.
:::

::: solution exr:sph-stereo-angles
1. $C$ çemberi ekvatoru $\pm w$ antipodal noktalarında keser ve $s$ ekvatoru sabit tutar.
2. Burada $\alpha = 1/\sqrt{2}$, $\beta = 0$, $\gamma = -1/\sqrt{2}$, $h = 0$. @thm:sph-stereographic-circles gereğince görüntü, merkezi $(1, 0)$ ve yarıçapı $\sqrt{2}$ olan çemberdir. Bu çember $(0, \pm 1)$ noktalarından geçer.
3. Bir meridyen $0$'dan geçen bir doğruya, bir $x_3 = h$ enlem çemberi ise merkezi $0$ olan bir çembere gider. Bunlar dik açıyla kesişir.
:::

::: solution exr:sph-pentagon
Beşgeni bir köşeden çıkan yaylarla üç üçgene bölün. @thm:sph-girard gereğince alanı $5\alpha - 3\pi$'dir ve bu, $\alpha = 2\pi/3$ için $\pi/3$ eder. Alan pozitiftir, bu yüzden $\alpha > 3\pi/5 = 108^\circ$ olur; bu da düzlemdeki düzgün beşgenin açısıdır.
:::

::: hint exr:sph-stereo-antipode
$|z|^2 = (1 + x_3)/(1 - x_3)$ eşitliğini kullanın, bu yüzden $1/\bar{z} = z/|z|^2 = (x_1 + i x_2)/(1 + x_3)$. $z \mapsto -1/\bar{z}$ dönüşümünün bir sabit noktası $|z|^2 = -1$ koşulunu sağlamak zorunda olurdu ve antipodal dönüşümün de sabit noktası yoktur.
:::

::: hint exr:sph-fix-three
(1) @thm:sph-isometries gereğince izometri, bir tabanı sabit tutan bir $A$ matrisidir, bu yüzden $A = I$. (2) $w = x \times y$ olsun. O zaman $A w = \det(A) \, w$. $\det A = 1$ ise 1. maddeyi kullanın. $\det A = -1$ ise $A$, $x$, $y$, $w$ üzerinde kutbu $w/|w|$ olan yansımayla aynıdır.
:::

::: hint exr:sph-twelve-pentagons
Her açı $2\pi/3$'tür, bu yüzden @exr:sph-pentagon gereğince her beşgenin alanı $\pi/3$'tür ve $F \pi/3 = 4\pi$. Euler formülü için sayarak $E = 5F/2$ ve $V = 5F/3$ bulun; bu yüzden $F/6 = 2$ olur. Düzgün dodekahedron örtüyü verir.
:::

::: hint exr:sph-angle-sum-range
$\langle x, A' \rangle \ge 0$ yarım küresi, @thm:sph-girard teoreminin ispatındaki $T$, $T_B$, $T_C$ ve $-T_A$'nın birleşimidir, bu yüzden $\operatorname{area}(T) < 2\pi$. Değerler için @exr:sph-small-cosines kullanın: kenarı $a$ olan bir eşkenar üçgen $0 < a < 2\pi/3$ için vardır ve açısı $(\pi/3, \pi)$ aralığını tarar.
:::

::: hint exr:sph-two-reflections
İki yansıma da $u$'yu sabit tutar ve $u$'ya ortogonal $P$ düzlemini kendisine götürür. $P$ içinde bunlar, $0$'dan geçen ve aralarındaki açı $\theta$ olan iki doğruya göre yansımalardır ve çarpımları $2\theta$ kadar dönmedir. Karşıtı için eksenden geçen ve aralarındaki açı bunun yarısı olan iki büyük çember alın.
:::

::: hint exr:sph-solve-sas
$a$'yı @thm:sph-law-cosines ile bulun. Sonra aynı teoremi $\cos B$ ve $\cos C$ için çözün ve $B$ ile $C$'yi arccos ile bulun. Üçgenin $a = 50.58^\circ$, $B = 59.18^\circ$, $C = 102.42^\circ$ ve alanı $0.5516$'dır. Sinüs teoremi yalnızca $\sin C$ verir ve arcsin $C = 77.58^\circ$ verir, çünkü $C$ ile $\pi - C$'nin sinüsü aynıdır. Gerçek $C$ açısı geniştir.
:::

::: hint exr:sph-girard-invention
(1) Yarım kürenin alanı $2\pi$'dir ve dört dik açı $2\pi$ eder. (2) Çokgeni $n - 2$ üçgene bölün: alanı açı toplamı eksi $(n - 2)\pi$'dir. (3) Kare, küpün bir yüzünün küpün merkezinden izdüşümüdür; alanı $4\pi/6$'dır ve dört açısı $2\pi/3$'tür.
:::

::: hint exr:sph-legendre-euler
(1) Her yüz dışbükey bir küresel çokgene gider ve görüntüler küreyi bir kez örter. (2) Çerçevenin $8 + 8$ köşesi, $16$ dörtgen yüzü ve $12 + 12 + 8$ ayrıtı vardır. Hiçbir $O$ noktası sınırın tamamını, sınırı birer kez kesen ışınlar boyunca göremez.
:::

::: hint exr:sph-euler-trig
İlk ikisi için kosinüs ve sinüs teoremlerine $\cos C = 0$ ve $\sin C = 1$ koyun. Üçüncüsü için $\cos a = \cos c / \cos b$ ifadesini $A$ köşesindeki kosinüs teoremine koyun ve $1 - \cos^2 b = \sin^2 b$ eşitliğini kullanın. Dördüncüsü için $\tan A = \sin A / \cos A$ yazın ve ilk üçünü kullanın.
:::
