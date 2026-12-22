---
title: Çözümler
source: content/G2-classical-geometry/03-space-isometries/solutions.md
source_hash: "d42a4d23"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:isp-space
1. $P = (1, 1, 1)$ ve $\mathbf{n} = (1, 1, 1)/\sqrt{3}$ alın. O zaman $\sigma(x, y, z) = (x, y, z) - \tfrac{2}{3}(x + y + z - 3)(1, 1, 1)$.
2. Matrisi, $I$ matrisinin iki sütununun yer değiştirmesiyle elde edilir, bu yüzden determinantı $-1$'dir ve dönüşüm yön değiştirendir. $x = y$ düzleminin her noktasını sabit bırakır, bu yüzden o düzleme göre yansımadır.
3. $x \mapsto (2, 4, 6) - x$. Bu, $C$ noktasından geçen ve $z$ eksenine paralel olan doğru etrafında $\pi$ kadar dönmenin ardından $z = 3$ düzlemine göre yansımadır.
:::

::: answer chk:isp-rotations
1. İz $1$'dir, bu yüzden $\cos\theta = 0$ ve $\theta = \pi/2$. @prop:isp-trace-angle içindeki vektör $(0, 0, 2)$'dir, bu yüzden dönme ekseni $z$ eksenidir ve dönme, $(0, 0, 1)$ noktasından bakıldığında saat yönünün tersinedir.
2. O zaman $\cos\theta = -1$, yani $\theta = \pi$ ve matris bir yarım dönüştür. Karesi $I$'dır.
3. Bir vida hareketi. Matrisi, $z$ ekseni etrafında $\pi/2$ kadar dönmedir ve $(0, 0, 1)$ ötelemesi bu eksen boyuncadır.
:::

::: answer chk:isp-platonic
1. $1/3 + 1/5 = 8/15 = 1/2 + 1/30$, yani $E = 30$.
2. $\{3, 5\}$, yani yirmiyüzlü.
3. $p = 6$ ile $(p - 2)(q - 2) < 4$ eşitsizliği $q < 3$ verir. Açılarla söylersek, bir köşede üç altıgen zaten $2\pi$'yi doldurur.
:::

::: answer chk:isp-solid-groups
1. $24$. @prop:isp-dual-group gereğince sekizyüzlünün dönme grubu küpün dönme grubudur, yani sekizyüzlü grubu $\mathcal{O} \cong S_4$.
2. Mertebesi $3$'tür. @thm:act-orbit-stabilizer gereğince bir köşenin sabitleyeni $12 / 4 = 3$ elemanlıdır.
3. $\mathcal{I}$ grubunun bir yarım dönüşü mertebesi $2$ olan bir dönmedir ve @thm:isp-icosahedral ispatındaki listede yalnızca karşılıklı ayrıtların orta noktalarından geçen eksenler etrafındaki yarım dönüşler vardır. $30$ ayrıt $15$ böyle eksen verir.
:::

::: answer chk:isp-finite-subgroups
1. Sol taraf $2(1 - 1/12) = 11/6$, sağ taraf $1/2 + 2/3 + 2/3 = 11/6$'dır.
2. Yörüngeler $12$, $8$ ve $6$ kutuptan oluşur, yani toplam $26$ kutup vardır.
3. $D_1$ grubunda birim eleman ve bir yarım dönüş vardır. Bu, mertebesi $2$ olan devirli bir gruptur ve $C_2$ ile eşleniktir.
:::

::: answer chk:isp-finite-o3
1. $C_1 \times \{\pm I\}$.
2. Kutunun dönme grubu $D_2$'dir, bu yüzden tam grubu mertebesi $8$ olan $D_2 \times \{\pm I\}$ grubudur.
3. $\mathcal{I} \times \{\pm I\}$ grubunun merkezi $-I$ elemanını içerir ve $S_5$'in merkezi aşikârdır.
:::

::: answer chk:isp-generate
1. İz $-1$'dir, bu yüzden $c = -1$ ve 3. adım uygulanır. $A + I$ matrisi $\operatorname{diag}(0, 0, 2)$'dir ve sıfırdan farklı sütunu $(0, 0, 2)$'dir. Demek ki dönme, $z$ ekseni etrafında bir yarım dönüştür.
2. Mertebesi $3$ olan $\{I, C, C^2\}$ devirli grubu.
3. Sonlu bir grupta mertebesi $k$ olan bir $s$ üreteci için $s^{-1} = s^{k - 1}$'dir ve bu, üreteçlerin bir çarpımıdır.
:::

## Alıştırmalar

::: solution exr:isp-permutation-axis
1. Dönüşüm $(x, y, z) \mapsto (y, z, x)$'tir. İz $0$'dır, bu yüzden $\theta = 2\pi/3$. @prop:isp-trace-angle içindeki vektör $(0 - 1, 0 - 1, 0 - 1) = (-1, -1, -1)$'dir. Demek ki dönme ekseni $(1, 1, 1)$ noktasından geçen doğrudur ve dönüşüm, $-(1, 1, 1)/\sqrt{3}$ etrafında $2\pi/3$ kadar dönmedir. Bu, $C^2 = C^{-1}$'dir.
2. Determinant $1$ ve iz $-1$'dir, bu yüzden dönüşüm bir yarım dönüştür. $A + I$ matrisinin satırları $(1, 1, 0)$, $(1, 1, 0)$, $(0, 0, 0)$'dır, bu yüzden eksen $(1, 1, 0)$ noktasından geçen doğrudur.
:::

::: solution exr:isp-tetra-dual
$v_1$'in karşısındaki yüzün köşeleri $v_2$, $v_3$, $v_4$'tür ve dört köşenin toplamı $0$ olduğundan merkezi $(v_2 + v_3 + v_4)/3 = -v_1/3$'tür. Aynı biçimde merkezler $i = 1, \ldots, 4$ için $-v_i/3$'tür. Demek ki $x \mapsto -x/3$ dönüşümü dörtyüzlüyü yeni dörtyüzlünün üzerine götürür: çarpan $1/3$'tür ve matris, noktaya göre yansıma olan $-I$'dır. Düzgün bir dörtyüzlünün bir benzerlik altındaki görüntüsü düzgündür.
:::

::: solution exr:isp-icosahedron-edges
$a = (0, 1, \varphi)$ alın ve $\varphi^2 = \varphi + 1$ eşitliğini kullanın. $a$'dan uzaklıkların kareleri şöyledir: $(0, -1, \varphi)$, $(\pm 1, \varphi, 0)$ ve $(\pm\varphi, 0, 1)$ noktalarına $4$; $(0, 1, -\varphi)$, $(\pm 1, -\varphi, 0)$ ve $(\pm\varphi, 0, -1)$ noktalarına $4\varphi^2$; $(0, -1, -\varphi)$ noktasına $4\varphi^2 + 4$. $C$ matrisi ve işaret değişimleri köşe kümesini kendisine götürür ve $a$'yı her köşeye taşır, bu yüzden her köşenin uzaklıkları aynıdır. Ayrıtlar, uzaklığı $2$ olan köşeleri birleştirir, yani $E = 12 \cdot 5/2 = 30$. $a$'nın beş komşusu, adımları $2$ uzunluğunda olan bir döngü oluşturur, örneğin $(1, \varphi, 0)$ ve $(\varphi, 0, 1)$. Bu yüzden $a$'da beş üçgen buluşur. Her yüz bir üçgendir ve her ayrıt iki yüz üzerindedir, bu yüzden $F = 2E/3 = 20$. O zaman $V - E + F = 12 - 30 + 20 = 2$.
:::

::: solution exr:isp-two-reflections
$\sigma_1(x, y, z) = (x, -y, z)$, yani $y = 0$ düzlemine göre yansıma, ve $\sigma_2(x, y, z) = (y, x, z)$, yani $x = y$ düzlemine göre yansıma olsun. Düzlemler $z$ ekseninde $\pi/4$ açısıyla kesişir ve $\sigma_2\sigma_1(x, y, z) = \sigma_2(x, -y, z) = (-y, x, z)$.

$\sigma_3$ ve $\sigma_4$, $z = 0$ ve $z = 1$ düzlemlerine göre yansımalar olsun. O zaman $\sigma_4\sigma_3(x, y, z) = (x, y, z + 2)$, yani vida hareketi $\sigma_4 \sigma_3 \sigma_2 \sigma_1$'dir. Üç yansıma yön değiştiren bir izometri verir, vida hareketi ise yön korur. @prop:isp-two-reflections gereğince iki yansıma bir dönme ya da bir öteleme verir. Vida hareketi $z$'yi $2$ artırır, bu yüzden hiçbir noktayı sabit bırakmaz ve bir öteleme değildir. Demek ki en az sayı dörttür.
:::

::: solution exr:isp-types
1. Matris, $(1, 1, 1)$ etrafında $2\pi/3$ kadar dönme olan $C$'dir ve $b = (1, 1, 1)$ eksen boyuncadır. Demek ki dönüşüm, ekseni $0$ ve $(1, 1, 1)$ noktalarından geçen, açısı $2\pi/3$ ve ötelemesi $(1, 1, 1)$ olan bir vida hareketidir.
2. Matris $-I$'dır, bu yüzden dönüşüm, $c = (1, 0, 0)$ ile $x \mapsto 2c - x$ noktaya göre yansımasıdır.
3. $z = 0$ düzlemine göre yansıma ve ardından bu düzleme paralel olan $(1, 0, 0)$ ötelemesi. Bu bir kayan yansımadır.
4. $z$ ekseni etrafında $\pi/2$ kadar dönme ve ardından $z = 0$ düzlemine göre yansıma. Bu, merkezi $0$ olan bir dönel yansımadır.
:::

::: solution exr:isp-prism
Kutunun merkezini $0$'a koyun ve uzun ayrıtlarını $z$ eksenine paralel alın. Kutunun bir dönmesi iki kare yüzü kendilerine götürür ya da bunların yerini değiştirir. Dönmeler, $z$ ekseni etrafında $0$, $\pi/2$, $\pi$, $3\pi/2$ kadar dönmeler ve yatay doğrular etrafında dört yarım dönüştür. Bu doğrulardan ikisi karşılıklı yan yüzlerin merkezlerinden, ikisi karşılıklı düşey ayrıtların orta noktalarından geçer. Bu, $8$ elemanlı $D_4$'tür. $-I$ noktaya göre yansıması kutuyu kendisine götürür, bu yüzden tam grup $16$ elemanlı $D_4 \times \{\pm I\}$'dir. Birincisi @thm:isp-finite-o3 teoreminin 1. maddesindeki tiptendir, ikincisi 2. maddesindeki tiptendir.
:::

::: solution exr:isp-octahedral-classes
@lem:isp-conjugate gereğince $R_{\mathbf{u}, \theta}$'nın bir eşleniği $R_{g\mathbf{u}, \theta}$'dır. $\mathcal{O}$ grubu her yüz merkezini, her köşeyi ve her ayrıt orta noktasını kendi türünden herhangi başka birine taşır ve her durumda $\mathbf{u}$'yu $-\mathbf{u}$'ya götürür. Demek ki sınıflar şunlardır: $\{I\}$, yüz eksenleri etrafındaki $3$ yarım dönüş ve yüz eksenleri etrafındaki $\pm\pi/2$ kadar $6$ dönme. Diğer ikisi, köşegenler etrafındaki $\pm 2\pi/3$ kadar $8$ dönme ve ayrıt eksenleri etrafındaki $6$ yarım dönüştür. Bir yüz yarım dönüşü ile bir ayrıt yarım dönüşü eşlenik değildir, çünkü $\mathcal{O}$ bir yüz eksenini bir ayrıt eksenine götürmez. $\mathcal{O} \cong S_4$ altında bu sınıflar birim eleman, iki ayrık transpozisyonun çarpımı olan $3$ eleman, $6$ tane $4$-devir, $8$ tane $3$-devir ve $6$ transpozisyondur. Örneğin $(1, -1, 0)$ etrafındaki ayrıt yarım dönüşü, $v_2$ ve $v_3$'ten geçen köşegenlerin yerini değiştirir ve diğer ikisini sabit bırakır.
:::

::: solution exr:isp-rodrigues-111
$N$, satırları $(0, -1, 1)$, $(1, 0, -1)$, $(-1, 1, 0)$ olan matris ve $J$ bütün elemanları $1$ olan matris olsun. O zaman $K = N/\sqrt{3}$ ve $K^2 = \mathbf{u}\mathbf{u}^{\mathsf{T}} - I = J/3 - I$. $\sin\theta = \sqrt{3}/2$ ve $1 - \cos\theta = 3/2$ ile şu bulunur:
$$R = I + \tfrac{1}{2} N + \tfrac{3}{2}\Bigl(\tfrac{1}{3} J - I\Bigr) = \tfrac{1}{2}(J + N - I).$$
Satırlar $(0, 0, 1)$, $(1, 0, 0)$, $(0, 1, 0)$'dır, yani $R = C$. $-2\pi/3$ kadar dönme $C^{-1} = C^2 = C^{\mathsf{T}}$'dir.
:::

::: solution exr:isp-cube-48
Küpün bir simetrisi $0$ merkezini sabit bırakır, bu yüzden $G$ grubu $O(3)$'ün bir alt grubudur ve $H = G \cap SO(3) = \mathcal{O}$. $-I$ noktaya göre yansıması $(\pm 1, \pm 1, \pm 1)$ noktalarını kendilerine götürür. @thm:isp-finite-o3 gereğince $G = \mathcal{O} \cup (-\mathcal{O}) \cong \mathcal{O} \times \{\pm I\}$ ve $48$ elemanlıdır. Yön değiştiren elemanlar, $\mathcal{O}$ içindeki $g$ için $-g$'dir. $g$ bir yarım dönüşse $-g$, eksenine dik olan düzleme göre yansımadır. Bu, $x = 0$, $y = 0$, $z = 0$ ve $x = \pm y$, $y = \pm z$, $x = \pm z$ düzlemlerine göre $3 + 6 = 9$ yansıma verir. Diğer $15$ yön değiştiren eleman dönel yansımadır: $-I$, çeyrek dönüşler $g$ için $6$ tane $-g$ ve mertebesi $3$ olan dönmeler için $8$ tane $-g$.
:::

::: hint exr:isp-euler-eigen
Karmaşık bir $\mathbf{z} \ne 0$ vektörü için $A\mathbf{z} = \lambda\mathbf{z}$ ise $|\lambda|^2\, \overline{\mathbf{z}}^{\mathsf{T}}\mathbf{z} = \overline{(A\mathbf{z})}^{\mathsf{T}} A\mathbf{z} = \overline{\mathbf{z}}^{\mathsf{T}} \mathbf{z}$, yani $|\lambda| = 1$. Gerçek katsayılı bir üçüncü derece polinomun gerçek bir kökü vardır ve gerçek olmayan kökler $\mu$, $\overline{\mu}$ çiftleri hâlinde gelir. @thm:trace-det-eigenvalues gereğince özdeğerlerin çarpımı $\det A = 1$'dir. Kökler $\lambda$, $\mu$, $\overline{\mu}$ ise $\lambda |\mu|^2 = \lambda = 1$. Üçü de gerçekse, çarpımı $1$ olan $\pm 1$'lerdir, bu yüzden en az biri $1$'dir.
:::

::: hint exr:isp-five-solids-unique
Bir $v$ köşesinde $q$ ayrıtın uzunluğu $1$'dir, ardışık ayrıtlar $(1 - 2/p)\pi$ açısı yapar ve dihedral açılar eşittir. Bu verilerin $v$'deki $q$ ayrıtı ve $q$ yüzü izometri farkıyla belirlediğini gösterin. $f$, birinci cismin bu yıldızını ikinci cismin bir köşesinin yıldızına götüren izometri olsun. $f$ bir $F$ yüzünü bir yüze götürüyorsa, $F$'ye komşu her yüzü de bir yüze götürür, çünkü dihedral açı ve yüz bellidir. Yüzler ayrıtlar yoluyla bağlantılıdır, bu yüzden $f$ her yüzü bir yüze götürür.
:::

::: hint exr:isp-pole-icosahedron
$r$, $p$ etrafında mertebesi $5$ olan bir dönme olsun. $\pm p$ dışındaki noktaların $\langle r \rangle$ altındaki yörüngeleri $5$ elemanlıdır ve $12 = 1 + 1 + 5 + 5$. Demek ki $-p$, $\Omega$ içindedir ve diğer on nokta, $x \cdot p = h_1$ ve $x \cdot p = h_2$ düzlemlerinde iki düzgün beşgen oluşturur. $-\Omega = \Omega$ olduğundan $h_2 = -h_1$. $h = h_1 > 0$ olsun. $\Omega$'nın her noktasının diğerlerine uzaklıkları aynıdır, çünkü $G$ onu herhangi başka bir noktaya taşır. $p$'nin en yakın beş komşusunu üstteki beşgenin bir noktasının komşularıyla karşılaştırın ve $h = 1/\sqrt{5}$ olduğunu ve iki beşgenin birbirine göre $\pi/5$ kadar döndüğünü gösterin. Bir köşesi $p$'de olan yirmiyüzlü bu biçimdedir.
:::

::: hint exr:isp-trace-class
İz, @prop:isp-trace-angle gereğince $[0, \pi]$ içindeki $\theta$ açısını belirler. İki dönme $R_{\mathbf{u}, \theta}$ ve $R_{\mathbf{u}', \theta}$ için $g\mathbf{u} = \mathbf{u}'$ olan bir $g \in SO(3)$ seçin ve @lem:isp-conjugate lemmasını kullanın. $\mathcal{O}$ içinde bir yüz yarım dönüşü ile bir ayrıt yarım dönüşünün ikisinin de izi $-1$'dir ama eşlenik değildirler. $\mathcal{I}$ içinde sınıfı iz belirler, bunu @sec:isp-generate içindeki tablodan görürsünüz.
:::

::: hint exr:isp-full-groups
`Generate` yalnızca sonlu bir grup ister, bu yüzden $O(3)$ içindeki matrisler için çalışır. @sec:isp-generate içindeki üreteçlere $-I$ için `Ints` ekleyin. İzi $1$ olan yön değiştiren bir elemanın özdeğerleri $-1$, $1$, $1$'dir, bu yüzden bir yansımadır ve $I - A$ matrisinin sıfırdan farklı bir sütunu aynasına normaldir. $\mathcal{I} \times \{\pm I\}$ grubunun $15$ aynası, yarım dönüşlerin $15$ eksenine diktir.
:::

::: hint exr:isp-euler-sphere
$A = B$ ise $A$'dan geçen çap yerinde kalır. Değilse, $AB$ kirişini ikiye bölen düzlem ve $BC$ kirişini ikiye bölen düzlem $O$ merkezinden geçer. Farklılarsa bir çapta kesişirler. $P$ bunun bir ucu olsun, yani $|PA| = |PB| = |PC|$. $P$'nin görüntüsünün $B$'ye uzaklığı $|PA|$, $C$'ye uzaklığı $|PB|$'dir, tıpkı $P$'nin olduğu gibi. Kürenin bu uzaklıklara sahip iki noktası vardır ve bunlar $OBC$ düzlemine göre birbirinin yansımasıdır. Bir hareket $PAB$ üçgeninin yönünü korur, bu yüzden görüntü $P$'dir. Düzlemlerin eşit olduğu durumu ayrıca ele alın.
:::

::: hint exr:isp-klein-vertices
Bir köşeyi $(0, 0, 1)$ noktasına koyun. Beş komşu $1/\sqrt{5}$ yüksekliğindedir ve sonraki beşi $-1/\sqrt{5}$ yüksekliğindedir, $\pi/5$ kadar dönmüş olarak. $(0, 0, 1)$ noktasından yapılan stereografik izdüşüm, $h$ yüksekliğindeki ve $\alpha$ boylamındaki bir noktayı $\sqrt{(1 + h)/(1 - h)}\, e^{i\alpha}$ noktasına götürür. İki yarıçap $\varphi$ ve $1/\varphi$'dir. Şimdi $\varepsilon + \varepsilon^4 = 2\cos(2\pi/5) = 1/\varphi$ ve $\varepsilon^2 + \varepsilon^3 = 2\cos(4\pi/5) = -\varphi$ eşitliklerini kullanın.
:::

::: hint exr:isp-dihedral-angle
Ayrıtları $1$ uzunluğunda alın. $w_1, \ldots, w_q$, bir $v$ köşesinin döngüsel sırayla komşuları olsun. İki ardışık komşu bir yüz üzerindedir ve aralarındaki uzaklık $2\cos(\pi/p)$'dir, bu yüzden bu kenar uzunluğuyla düzgün bir $q$-gen oluştururlar. $v w_2$ ayrıtına ve $w_1$ ile $w_3$'ten geçen yüzlere bakın. $w_1$ ve $w_3$'ten $v w_2$ doğrusuna inen dikmelerin ayağı aynıdır, uzunlukları $\sin(2\pi/p)$'dir ve aralarındaki açı $\delta$'dır. Demek ki $|w_1 w_3| = 2\sin(2\pi/p)\sin(\delta/2)$. $q$-genin bir köşegeni $|w_1 w_3| = 4\cos(\pi/p)\cos(\pi/q)$ verir. Açılar $\{3, 3\}$, $\{4, 3\}$, $\{3, 4\}$, $\{5, 3\}$ ve $\{3, 5\}$ için yaklaşık $70.53^\circ$, $90^\circ$, $109.47^\circ$, $116.57^\circ$ ve $138.19^\circ$'dir.
:::
