---
title: Çözümler
source: content/G2-classical-geometry/11-disc-half-plane/solutions.md
source_hash: "c38c3939"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pdh-inversion
1. $1/(2 - 2i) = (1 + i)/4$.
2. $(1, -2, 3)$ üçlüsü $(3, -2, 1)$ üçlüsüne gider; bu, $|z - 2/3|^2 = 1/9$, yani merkezi $2/3$ ve yarıçapı $1/3$ olan çemberdir. $1$ ve $3$ noktaları $1$ ve $1/3$ noktalarına gider.
3. Evet: merkezler arasındaki uzaklığın karesi $4 = 1 + 3$'tür.
:::

::: answer chk:pdh-inversive-group
1. Üçlü $(1, -1, 0)$'dır, bu yüzden $M$'nin matrisinin satırları $(1, 0)$ ve $(1, -1)$'dir ve evirtim $z \mapsto \overline{z}/(\overline{z} - 1)$'dir.
2. $T(z) = (iz + 1)/(-iz + 1)$. Bu dönüşüm $0$'ı $1$'e, $\infty$'u $i/(-i) = -1$'e ve $1$'i $(1 + i)/(1 - i) = i$'ye götürür.
3. Hayır. Çapraz oran $(2i, 1; i, -1) = 2i/(3 + i) = (1 + 3i)/5$ gerçek değildir. Ayrıca $1$, $i$ ve $-1$ noktalarından geçen tek çember birim çemberdir.
:::

::: answer chk:pdh-disc
1. $\ln(1.9/0.1) = \ln 19 \approx 2.944$ ve $\ln 199 \approx 5.293$.
2. $\langle n, n \rangle = 2 - 1 = 1$. Üçlü $(-1, \sqrt{2}, -1)$'dir, bu da $|z - \sqrt{2}|^2 = 1$, yani merkezi $\sqrt{2}$ ve yarıçapı $1$ olan çemberdir. $2 = 1 + 1$ olduğundan birim çemberi dik açıyla keser.
3. $z \mapsto (z - 1/2)/(1 - z/2) = (2z - 1)/(2 - z)$; $1$'in $1$'e gitmesi gerektiğinden $\theta = 0$'dır.
:::

::: answer chk:pdh-half-plane
1. $\cosh d = 1 + 1/2 = 3/2$, dolayısıyla $d = \ln((3 + \sqrt{5})/2) \approx 0.962$ olur.
2. Uçları $\pm \sqrt{2}$ olan $|z| = \sqrt{2}$ yarım çemberi.
3. Matrisin satırları $(0, -1)$ ve $(1, 0)$'dır; matris gerçektir ve determinantı $1$'dir. Sabit noktalar $z^2 = -1$ denkleminin çözümleridir ve $\mathbb{U}$ içindeki $i$'dir.
:::

::: answer chk:pdh-metric
1. Uzunluk $\int_0^1 dt = 1$'dir, oysa bir önceki "Kendinizi sınayın" kutusu gereğince $d(i, 1 + i) \approx 0.962$'dir. Yatay doğru parçası bir doğru değildir.
2. $\pi - \pi/2 - \pi/4 - \pi/8 = \pi/8$.
3. Merkez $i \cosh(\ln 2) = 5i/4$, yarıçap $\sinh(\ln 2) = 3/4$'tür.
:::

::: answer chk:pdh-tilings
1. $0$ noktası dışında $|z - i/2| = 1/2$ çemberi.
2. $\{3, 7\}$ ve $\{5, 4\}$ hiperboliktir; karo alanları $\pi - 6\pi/7 = \pi/7$ ve $3\pi - 10\pi/4 = \pi/2$'dir. $\{4, 4\}$ ve $\{3, 6\}$ için $1/p + 1/q = 1/2$ olur; bunlar Öklid düzlemini döşer.
3. $s_3 s_2 (z) = 1/\overline{(1 - \overline{z})} = 1/(1 - z)$. Bunu üç kez uygulamak $z \mapsto 1/(1 - z) \mapsto (z - 1)/z \mapsto z$ verir. Bu, $\omega$ etrafında $2\pi/3$ kadar dönmedir.
:::

::: answer chk:pdh-compute
1. $\lambda(0) = (1, 0, 0)$ ve $\lambda(1/2) = (5/4, 1, 0)$ olur, vektörel çarpımları $(0, 0, 1)$'dir. $(0, i, 0)$ üçlüsü $2 \operatorname{Im} z = 0$ doğrusu, yani gerçek çaptır.
2. $\lambda(1/2) = (5/4, 1, 0)$ ve $\lambda(i/2) = (5/4, 0, 1)$ olur, vektörel çarpımları $(1, -5/4, -5/4)$'tür. $(1, -5(1 + i)/4, 1)$ üçlüsünün merkezi $5(1 + i)/4$, yarıçapı $\sqrt{50/16 - 1} = \sqrt{34}/4 \approx 1.458$'dir.
:::

## Alıştırmalar

::: solution exr:pdh-invert-line
$z + \overline{z} - 2 = 0$ doğrusunun üçlüsü $(0, 1, -2)$'dir ve görüntüsü $(-2, 1, 0)$'dır; bu, $|z|^2 = \operatorname{Re} z$, yani $|z - 1/2| = 1/2$ çemberidir. Bu çemberin merkezi $1/2$, yarıçapı $1/2$'dir ve çember $\infty$'un görüntüsü olan $0$'dan geçer.
:::

::: solution exr:pdh-distance-disc
$d(0, 1/2) = \ln((1 + 1/2)/(1 - 1/2)) = \ln 3$. İkincisi için $\cosh d = 1 + 2 \cdot 1 / (9/16) = 41/9$ ve $\cosh(2 \ln 3) = (9 + 1/9)/2 = 41/9$ olur, dolayısıyla $d = 2 \ln 3$'tür. $0$ noktası $-1/2$'den $1/2$'ye giden doğru parçası üzerindedir ve $\pi$ kadar dönme onun orta nokta olduğunu gösterir.
:::

::: solution exr:pdh-distance-half
$d(i, 2i) = \ln 2$. İkincisi için $\cosh d = 1 + 4/2 = 3$, dolayısıyla $d = \ln(3 + 2\sqrt{2}) \approx 1.763$'tür.
:::

::: solution exr:pdh-cross-ratio-conjugate
$M$ bir Möbius dönüşümü olmak üzere $\iota(z) = M(\overline{z})$ yazın. Çapraz oran, farkların çarpımlarının bir oranıdır; bu yüzden $z \mapsto \overline{z}$ eşlemesi onu eşleniğine dönüştürür, $M$ ise onu korur (@thm:pmap-cross-ratio-invariant). Noktalardan biri $\infty$ ise @lem:pmap-cross-ratio-coordinates lemmasındaki formülü $\infty$'un çarpanlarını atarak kullanın; aynı akıl yürütme geçerlidir.
:::

::: solution exr:pdh-half-turn
$h = e^{i\pi} \varphi_a$ olduğundan @thm:pdh-disc-isometries gereğince $h$ birinci türden bir izometridir ve $h(0) = a$, $h(a) = 0$'dır. Ayrıca şu eşitlik geçerlidir:
$$h(h(z)) = \frac{a - (a - z)/(1 - \overline{a} z)}{1 - \overline{a}(a - z)/(1 - \overline{a} z)} = \frac{(1 - |a|^2) z}{1 - |a|^2} = z.$$
$h$ dönüşümü $0$ ve $a$'dan geçen doğruyu korur ve iki noktanın yerini değiştirir, dolayısıyla doğru parçasının $m$ orta noktasını sabit tutar. Bu, $m$ etrafında $\pi$ kadar dönme, yani yarım dönüştür.
:::

::: solution exr:pdh-orthogonal-through-two
$z$'den geçen $K$ çemberi birim çembere dik ise $\iota_{0,1}$ evirtimi $K$'yi kendi üzerine götürür (@thm:pdh-orthogonal-fixed), dolayısıyla $1/\overline{z}$ noktası $K$ üzerindedir. Tersine, $K$ çemberi $z$'den geçiyorsa ve $1/\overline{z} \ne z$ ise @thm:pdh-orthogonal-fixed teoreminin 2. maddesi $K$'nin birim çembere dik olduğunu gösterir. $1/2$ ve $(1 + i)/2$ için çember $2$'den de geçer. Merkezi $\operatorname{Re} z = 5/4$ üzerindedir ve $1/2$ ile $(1 + i)/2$'ye eşit uzaklıkta olması merkezin $5/4 + i/4$, yarıçapın $\sqrt{10}/4$ olduğunu verir. $(1, -(5 + i)/4, 1)$ üçlüsünde, olması gerektiği gibi, $A = C$'dir.
:::

::: solution exr:pdh-circumference-half
$|z'(t)| = \sinh r$ ve $\operatorname{Im} z = \cosh r + \sinh r \sin t$ olduğundan şu eşitlik geçerlidir:
$$L = \int_0^{2\pi} \frac{\sinh r \, dt}{\cosh r + \sinh r \sin t} = \frac{2 \pi \sinh r}{\sqrt{\cosh^2 r - \sinh^2 r}} = 2\pi \sinh r.$$
:::

::: solution exr:pdh-triangle-area
Alan $\pi - \pi/2 - \pi/4 - \pi/6 = \pi/12$'dir. $\cosh c = \cosh a \cosh b$ olduğundan en uzun kenar $c$ hipotenüsüdür. Dik açı $\gamma$ olmak üzere @thm:hyb-dual-law-cosines gereğince $\cosh c = \cot(\pi/4) \cot(\pi/6) = \sqrt{3}$ olur, dolayısıyla $c \approx 1.146$'dır.
:::

::: solution exr:pdh-classify-half
Üç matrisin de determinantı $1$'dir. $(2z + 1)/(z + 1)$ dönüşümünün sabit noktaları $z^2 - z - 1 = 0$ denklemini sağlar, yani sınır üzerindeki $(1 \pm \sqrt{5})/2$ noktalarıdır. Bu dönüşüm, bu iki nokta arasındaki yarım çember boyunca bir ötelemedir ve izi olan $3$, $2$'den büyüktür. $(z - 1)/z$ dönüşümü için $z^2 - z + 1 = 0$ olur, yani sabit nokta $\mathbb{U}$ içindeki $\omega = (1 + i\sqrt{3})/2$'dir. Bu dönüşüm eliptiktir: @ex:pdh-two-inversions örneğindeki, $\omega$ etrafında $3$ mertebeli dönmedir. $z/(z + 1)$ dönüşümü için $z^2 = 0$ olur, yani yalnızca $0$ ideal noktası vardır. Bu dönüşüm paraboliktir ve izi $2$'dir.
:::

::: solution exr:pdh-horocycle-length
Yay üzerinde $\operatorname{Im} z = 1$'dir, dolayısıyla uzunluk $\int |dx| = |t|$'dir. @thm:pdh-distance-half-plane gereğince $\cosh d = 1 + t^2/2$ olur, yani $2 \sinh^2(d/2) = t^2/2$ ve $\sinh(d/2) = |t|/2$'dir. Büyük $t$ için $d \approx 2 \ln |t|$ olur ve bu, $|t|$'den çok küçüktür.
:::

::: solution exr:pdh-inversion-circles-proof
$C$'nin merkezi $O$, yarıçapı $r$ olsun ve $k \ne 0$, $O$'nun $K$'ye göre kuvveti olsun. $K$ üzerindeki bir $P$ için $P^*$, $OP$ doğrusunun $K$'yi kestiği ikinci nokta olsun (teğet için $P^* = P$). @prop:cir-power gereğince, işaret $k$'nin işareti olmak üzere $\overrightarrow{OP^*} = (k / OP^2) \, \overrightarrow{OP}$ olur. Evirtim $\overrightarrow{O \iota(P)} = (r^2/OP^2) \, \overrightarrow{OP} = (r^2/k) \, \overrightarrow{OP^*}$ verir. $P$, $K$ üzerinde dolaşırken $P^*$ da dolaşır; bu yüzden $\iota(K)$, $K$'nin $O$ merkezli $r^2/k$ oranlı homoteti altındaki görüntüsüdür ve bir çemberdir.
:::

::: solution exr:pdh-disc-isometric-proof
$x = \sigma^{-1}(z)$ ile $k = 2 \operatorname{Re}(\overline{B} z) - n_3 (1 + |z|^2)$ olur. $r_n x = x - 2 \langle x, n \rangle n$ vektörünün koordinatlarını $1 - |z|^2$ ile çarpın: ilk ikisi karmaşık biçimde $2z - 2kB$ verir, $1 + x_3$ de $2 - 2k n_3$ verir. Dolayısıyla $\sigma(r_n x) = (z - kB)/(1 - k n_3)$ olur. $C_n = (-n_3, B, -n_3)$'ye göre evirtim $(n_3 - B \overline{z})/(\overline{B} - n_3 \overline{z})$'dir. İçler dışlar çarpımı yapın:
$$(z - kB)(\overline{B} - n_3 \overline{z}) - (n_3 - B \overline{z})(1 - k n_3) = 2 \operatorname{Re}(\overline{B} z) - n_3(1 + |z|^2) - k(|B|^2 - n_3^2) = k - k = 0.$$
:::

::: solution exr:pdh-area-gauss
$P$'den üç köşeye giden doğru parçaları ideal üçgeni, her biri iki ideal köşeli üç üçgene böler. Bunların $P$'deki açılarının toplamı $2\pi$'dir; bu açılar $\pi - \theta_i$ ise $\theta_1 + \theta_2 + \theta_3 = \pi$ olur ve alanların toplamı $\pi$'dir (@prop:pdh-ideal-area). $P$ kaydırılarak böyle her üçlü elde edilir. $\theta_3 \to 0$ alın: o zaman $f(\theta) + f(\pi - \theta) = \pi$ olur. Bunu geri koyun: $f(\theta_1) + f(\theta_2) = \pi - f(\pi - \theta_1 - \theta_2) = f(\theta_1 + \theta_2)$. Sürekli ve toplamsal bir fonksiyon $c\theta$ biçimindedir ve $f(\theta) + f(\pi - \theta) = \pi$ eşitliği $c = 1$ verir.
:::

::: solution exr:pdh-tiling-angles
$\alpha(s)$ köşe açısı $\mathbb{D}$ içinde bir Öklid açısıdır ve $s$'ye sürekli olarak bağlıdır. Küçük $s$ için kenarların çemberlerinin yarıçapları $\infty$'a yakınsar, bu yüzden çokgen, açısı $(p - 2)\pi/p$ olan bir Öklid düzgün $p$-genine yakınsar. $s \to 1$ iken köşeler ideal noktalara yakınsar ve ortak bir ucu olan iki doğru orada $0$ açısıyla buluşur, dolayısıyla $\alpha(s) \to 0$ olur. $1/p + 1/q < 1/2$ ise $0 < 2\pi/q < (p - 2)\pi/p$ olur ve ara değer teoremi $\alpha(s) = 2\pi/q$ olan bir $s$ verir.
:::

::: solution exr:pdh-tiling-count
$\{7, 3\}$ için $0$'dan $5$'e kadar olan derinliklere kadarki sayılar $1, 8, 29, 85, 232, 617$'dir. $\{5, 4\}$ için $1, 6, 21, 61, 166, 441$, $\{4, 5\}$ için $1, 5, 17, 45, 109, 257$'dir. Katmanlar $\{7, 3\}$ ve $\{5, 4\}$ için yaklaşık $2.6$, $\{4, 5\}$ için yaklaşık $2.3$ çarpanıyla büyür. Derinlik $0$'dan olan uzaklık gibi büyür, bu yüzden sayılar da $4\pi \sinh^2(r/2) \approx \pi e^r$ alanı gibi üstel olarak büyür. Öklid düzleminde $k$ derinliğine kadarki sayı $k^2$ gibi büyür.
:::

::: solution exr:pdh-fuchsian
Ortak köşeyi $\mathbb{D}$ içinde $0$'a taşıyın. İki kenar aralarındaki açı $\pi/l$ olan çaplardır, bunlara göre yansımalar Öklid yansımalarıdır ve çarpımları $2\pi/l$ kadar, $l$ mertebeli dönmedir (@prop:ipl-two-reflections). $(2, 3, 7)$ üçgeninin alanı $\pi - \pi/2 - \pi/3 - \pi/7 = \pi/42$'dir. $\{7, 3\}$'ün bir karosunun alanı $\pi/3 = 14 \cdot \pi/42$'dir ve karo, @thm:pdh-tilings ispatındaki, açıları $\pi/7$, $\pi/2$ ve $\pi/3$ olan $14$ tane $O M V$ üçgeninden oluşur.
:::

::: solution exr:pdh-beltrami
$L_n$ doğrusu $0$'dan geçen $n^{\perp}$ düzlemindedir ve $0$'dan izdüşüm onu, $n^{\perp}$'nin $x_3 = 1$ düzlemini kestiği doğrunun içine götürür. $x_1^2 + x_2^2 < x_3^2$ olduğundan görüntü birim diskin içindedir ve $L_n$'nin uçları birim çemberin iki noktasına gider. Dolayısıyla görüntü bir kiriştir. $\mathbb{D}$ içinde $x = \sigma^{-1}(z)$ ile $(x_1 + i x_2)/x_3 = 2z/(1 + |z|^2)$ olur. Bu, Bölüm 12'deki Klein modelidir.
:::

::: solution exr:pdh-circle-limit
Doğruyu $\mathbb{U}$'nun sanal eksenine taşıyın. Eşuzaklık eğrileri $\arg z = \varphi$ ışınlarıdır; bunlar gerçek ekseni $\varphi$ açısıyla keser ve $\cosh h = 1/\sin \varphi$ olur. Möbius dönüşümleri açıları korur, dolayısıyla aynısı $\mathbb{D}$ içinde de geçerlidir. Burada $\cos \omega \approx 0.1742$ olur, dolayısıyla $\omega \approx 79.97^\circ$ ve $\cosh h = 1/\sin \omega \approx 1.0155$, yani $h \approx 0.176$ bulunur.
:::
