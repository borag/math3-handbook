---
title: Çözümler
source: content/G2-classical-geometry/01-hilbert-axioms/solutions.md
source_hash: "e819d174"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hax-euclid
1. Hayır. Ortak bir noktada $y = x$ ve $2x^2 = 1$ olur, yani $x^2 = 1/2$. Hiçbir rasyonel sayının karesi bu değildir.
2. Bir $\ell$ doğrusu ve $\ell$ üzerinde olmayan bir $P$ noktası vardır ki $P$'den geçen ve $\ell$'ye paralel olan en az iki doğru vardır.
3. Birincisi: aynı şeye eşit olan şeyler birbirine eşittir. $AC = AB$ ve $BC = AB$ eşitliklerinden $AC = BC$ sonucunu çıkarır.
:::

::: answer chk:hax-incidence
1. Evet. $\{ 1, 2, 3 \}$ kümesinden alınan ikililer ilk doğru üzerindedir; $4$'ü içeren ikililerin her biri de öbür üç doğrudan tek biri üzerindedir. Her doğrunun iki noktası vardır ve $1$, $2$, $4$ doğrusal değildir. Paralel doğru yoktur: ilk doğru öbür her doğruyla kesişir, öbür üç doğru da $4$'te kesişir.
2. $\{ B, C \}$ doğrusu.
3. I1. Kutuplar gibi iki antipodal nokta, sonsuz sayıda büyük çember üzerinde bulunur.
:::

::: answer chk:hax-betweenness
1. $(1, 1)$ ve $(3, 3)$ noktaları. $(-1, -1)$ noktası ışın üzerinde değildir, çünkü $(0, 0)$ bu nokta ile $(2, 2)$ arasındadır.
2. $\mathbb{R}^2$ içinde $A = (0, 0)$, $B = (2, 0)$, $C = (0, 2)$ ve $y = x$ doğrusunu alın. Doğru, $AB$ ve $AC$ ile $A$'da, $BC$ ile $(1, 1)$'de kesişir. Lemma, doğrunun hiçbir köşeden geçmediğini varsayar.
3. Aynı taraftadırlar, çünkü bir doğrunun yalnızca iki tarafı vardır.
:::

::: answer chk:hax-congruence
1. C1. Işın üzerinde, $C$'den farklı, böyle tek bir nokta verir.
2. $AB \cong AC$ ve $BM \cong CM$ olur. $B$ ve $C$ açıları @thm:hax-isosceles gereğince eştir ve bunlar $\angle ABM$ ve $\angle ACM$ açılarıdır. Böylece KAK, $ABM \cong ACM$ sonucunu verir.
3. $C$'deki dış açı bir dik açının bütünleridir, yani bir dik açıdır. @thm:hax-exterior-angle gereğince $A$'daki açıdan büyüktür.
:::

::: answer chk:hax-neutral
1. Ölçüsü en çok $180 - 40 - 75 = 65$ olur. $\mathbb{R}^2$ içinde tam $65$'tir.
2. $A$'daki açı $\angle CAM = 30$, $E$'deki açı $\angle BAM = 30$ açısına eştir ve $C$'deki açı $60 + 60 = 120$ olur.
3. $\alpha / 2^n < \varepsilon$ olacak şekilde bir $n$ doğal sayısı gerekir. Pozitif gerçek sayılar için böyle bir $n$ vardır. Sonsuz küçük pozitif elemanları olan bir cisimde böyle bir $n$ bulunmayabilir.
:::

::: answer chk:hax-cartesian
1. $d_T = 3 + 2 = 5$ olur, Öklid uzaklığı ise $\sqrt{9 + 4} = \sqrt{13}$'tür.
2. $f(x, y) = 2x - y - 1$ ile $f(0, 0) = -1$ ve $f(2, 1) = 2$ olur. İşaretler zıttır, yani evet. Ortak nokta $(2/3, 1/3)$'tür.
3. Işın $(s, 2s)$ ($s \ge 0$) biçimindedir ve $d_T = 3s = 6$ eşitliği $(2, 4)$ noktasını verir.
:::

::: answer chk:hax-finite-models
1. $25$ nokta, $30$ doğru ve her noktadan geçen $6$ doğru.
2. Paralel doğrunun eğimi $3$'tür, yani $y = 3x + b$ ve $2 = 3 + b$ olur. Böylece $b = -1 = 4$ ve doğru $y = 3x + 4$'tür.
3. $a \cdot a = a + 1$. Sonra $(a + 1)^2 = a^2 + 2a + 1 = a^2 + 1 = a$. Son olarak $a(a + 1) = 1$, yani $a$'nın tersi $a + 1$'dir.
:::

## Alıştırmalar

::: solution exr:hax-four-point
$\{ X, Y \}$ bir doğru, $P$ bu doğru üzerinde olmayan bir nokta ve $Q$ dördüncü nokta olsun. $P$'den geçen doğrular $PX$, $PY$ ve $PQ$'dur. İlk ikisi $\{ X, Y \}$ ile kesişir, $\{ P, Q \}$ ise kesişmez. Yani tek bir paralel vardır. Paralel doğru sınıfları $\{ AB, CD \}$, $\{ AC, BD \}$ ve $\{ AD, BC \}$'dir.
:::

::: solution exr:hax-two-lines
Farklı iki doğrunun $A \ne B$ olan iki ortak noktası olsaydı, hem $A$'yı hem $B$'yi içeren iki doğru bulunurdu. Bu, I1'deki tekliğe aykırıdır.
:::

::: solution exr:hax-point-two-lines
$P$ bir nokta olsun. I3 gereğince $Q \ne P$ olan bir nokta vardır ve I1 bize $PQ$ doğrusunu verir. I3 gereğince bütün noktalar $PQ$ üzerinde değildir, yani bu doğrunun dışında bir $R$ noktası vardır. $PR$ doğrusu $PQ$'dan farklıdır ve ikisi de $P$'den geçer.
:::

::: solution exr:hax-f3-plane
$(0, 0)$'dan geçen doğrular şunlardır: $(0, 0)$, $(1, 0)$, $(2, 0)$ noktalarıyla $y = 0$; $(0, 0)$, $(1, 1)$, $(2, 2)$ noktalarıyla $y = x$; $(0, 0)$, $(1, 2)$, $(2, 1)$ noktalarıyla $y = 2x$; $(0, 0)$, $(0, 1)$, $(0, 2)$ noktalarıyla $x = 0$. İkinci madde için $m = (0 - 1)/(2 - 1) = -1 = 2$ ve $b = 1 - 2 = 2$ olur. Doğru $y = 2x + 2$'dir ve noktaları $(0, 2)$, $(1, 1)$, $(2, 0)$'dır.
:::

::: solution exr:hax-seven-points
$P$ bir nokta olsun. $P$'den geçmeyen bir $\ell$ doğrusu vardır. Gerçekten, doğrusal olmayan üç $A$, $B$, $C$ noktası alın. $AB$ ve $AC$ doğrularının ikisi de $P \ne A$ noktasını içerseydi eşit olurlardı. Yani $AB$, $AC$, $BC$ doğrularından biri $P$'den geçmez, ya da $P = A$ olur ve $BC$, $P$'den geçmez.

$P$'den geçen her doğru $\ell$ ile bir noktada kesişir ve $P$'den geçen iki doğru $\ell$ ile farklı noktalarda kesişir, çünkü aksi hâlde eşit olurlardı. $\ell$ üzerindeki her $Q$ noktası $PQ$ doğrusunu verir. Yani $P$'den tam üç doğru geçer. $P$ dışındaki her nokta bunlardan tek birinin üzerindedir ve her birinin $P$ dışında iki noktası vardır. Böylece $1 + 3 \cdot 2 = 7$ nokta vardır. Her nokta üç doğru üzerindedir ve her doğrunun üç noktası vardır, bu yüzden doğru sayısı $L$ için $3L = 7 \cdot 3$ olur ve $L = 7$'dir.
:::

::: solution exr:hax-isosceles-converse
$ABC$ üçgenini, $ACB$ diye okunan aynı üçgenle karşılaştırın. $BC$ kenarı $CB$'ye, $B$'deki açı $C$'deki açıya, $C$'deki açı $B$'deki açıya karşılık gelir. Bu çiftler eştir, bu yüzden AKA, $ABC \cong ACB$ sonucunu verir. Özel olarak $AB \cong AC$ olur.
:::

::: solution exr:hax-summit-angles
$DAB$ ve $CBA$ üçgenlerinde $AD \cong BC$, ortak kenar $AB$ ve $A$ ile $B$'de dik açılar vardır. KAK gereğince $BD \cong AC$ olur. Sonra $ADC$ ve $BCD$ üçgenlerinde $AD \cong BC$, ortak kenar $CD$ ve $AC \cong BD$ vardır. KKK gereğince eştirler, yani $\angle ADC \cong \angle BCD$ olur.
:::

::: solution exr:hax-taxicab-circle
1. Küme $\lvert x \rvert + \lvert y \rvert = 1$ olur. Birinci bölgede $(1, 0)$ ile $(0, 1)$ arasındaki $x + y = 1$ doğru parçasıdır, öbür bölgeler öbür üç kenarı verir. Köşeleri $(1, 0)$, $(0, 1)$, $(-1, 0)$, $(0, -1)$ olan bir karedir.
2. Merkezleri $(0, 0)$ ve $(1, 1)$ alın. İki çember de $0 \le x \le 1$ için $x + y = 1$ doğru parçasını içerir: birincisi 1. madde gereğince, ikincisi de orada $\lvert x - 1 \rvert + \lvert y - 1 \rvert = 2 - x - y = 1$ olduğundan.
:::

::: solution exr:hax-n-squared
$P$ bir nokta olsun. 2. madde gereğince $P$'den $n + 1$ doğru geçer ve 1. madde gereğince her birinin $P$ dışında $n - 1$ noktası vardır. Bu doğrulardan ikisi yalnızca $P$'yi paylaşır ve $Q \ne P$ olan her nokta $PQ$ doğrusu üzerindedir. Böylece $1 + (n + 1)(n - 1) = n^2$ nokta vardır.
:::

::: solution exr:hax-crossbar-proof
B2 gereğince $A$'nın $C$ ile $E$ arasında olduğu bir $E$ noktası vardır. $AD$ doğrusu $E$, $B$, $C$ noktalarının hiçbirinden geçmez, çünkü $AC$ ve $AB$ doğrularıyla yalnızca $A$'da kesişir. $EC$ doğru parçasıyla $A$'da kesişir. Pasch aksiyomu gereğince $EB$ doğru parçasıyla ya da $BC$ doğru parçasıyla kesişir. $r$, $A$'dan çıkıp $D$'den geçen ışın, $r'$ de zıt ışın olsun.

$r$ üzerindeki $A$ dışındaki noktalar, $AB$ doğrusunun $D$'yi, dolayısıyla $C$'yi içeren tarafındadır. $EB$ doğru parçasının $B$ dışındaki noktaları, $AB$'nin $E$'yi içeren tarafındadır ve bu öbür taraftır. Yani $r$, $EB$ ile kesişmez. $r'$ üzerindeki $A$ dışındaki noktalar, $AB$'nin $C$'ye göre öbür tarafındadır ve $BC$'nin $B$ dışındaki noktaları $C$'nin tarafındadır. Yani $r'$, $BC$ ile kesişmez. Aynı biçimde $AC$ doğrusuna göre $r'$, $B$'nin öbür tarafındadır, $EB$ doğru parçasının $E$ dışındaki noktaları ise $B$'nin tarafındadır. Yani $r'$, $EB$ ile kesişmez.

Demek ki $AD$ doğrusu $BC$ ile $r$ üzerindeki bir noktada kesişir. Bu nokta $B$ ya da $C$ değildir, çünkü ikisi de $AD$ doğrusu üzerinde değildir. Dolayısıyla $B$ ile $C$ arasındadır.
:::

::: solution exr:hax-summit-obtuse
$AC$ köşegeni $ABCD$'yi $ABC$ ve $ACD$ üçgenlerine böler. Köşegen $A$ ve $C$'deki açıların iç bölgesinde kaldığı için $ABCD$'nin dört açısının toplamı, iki üçgenin altı açısının toplamına eşittir. @thm:hax-saccheri-legendre gereğince bu toplam en çok $360$'tır. $A$ ve $B$'deki açılar $90$'dır ve üst açılar @exr:hax-summit-angles gereğince eştir, ölçüleri $\gamma$ olsun. Böylece $180 + 2\gamma \le 360$ ve $\gamma \le 90$.
:::

::: solution exr:hax-rectangle
1. @exr:hax-summit-obtuse alıştırmasındaki gibi, dörtgenin açı toplamı iki üçgenin toplamıdır, burada $360$. Yani $180 + 2\gamma = 360$ ve üst açılar diktir.
2. Bir köşegen dikdörtgeni iki üçgene böler. Açı toplamlarının her biri en çok $180$'dir ve toplamları $360$ eder, yani ikisi de $180$'dir. Anılan olgu gereğince her üçgenin açı toplamı $180$'dir.
:::

::: solution exr:hax-pasch-independent
1. Noktalar ve doğrular $\mathbb{R}^2$'ninkilerdir, yani I1, I2 ve I3 geçerlidir. Her doğru üzerinde arasında olma, bir bire bir örten fonksiyon yoluyla $\mathbb{R}$'nin sıralamasından gelir: alışılmış doğrularda parametre, $m$ üzerinde ise $s \mapsto \varphi(s)$. B1 ve B3, farklı üç gerçek sayı hakkında olgulardır. $m$ üzerinde B2 için $P(r) \ne P(s)$ verildiğinde $\varphi(u) = 2\varphi(s) - \varphi(r)$ olan bir $u$ alın. $\varphi$ bire bir örten olduğundan böyle bir $u$ vardır.
2. $\ell$ doğrusu $A$, $B$, $C$ noktalarının hiçbirinden geçmez ve $AB$ ile $(0, 0)$'da kesişir. $BC$ doğrusu $y = -1$'dir ve $\ell$ ile kesişmez. $AC$ doğrusu $m$'dir, $A = P(0)$ ve $C = P(2)$'dir ve $\ell$ ile $P(1)$'de kesişir. Ancak $\varphi(1) = 3$ sayısı $\varphi(0) = 0$ ile $\varphi(2) = 2$ arasında değildir, yani $P(1)$ noktası $AC$ doğru parçasında değildir.
:::

::: solution exr:hax-separation-collinear
@thm:hax-plane-separation teoreminin ispatındaki gibi $\sim$ yazın. Orada olduğu gibi, $\ell$ üzerinde $m$ dışında bir $D$ noktası ve $A$'nın $D$ ile $E$ arasında olduğu bir $E$ noktası seçin. O zaman $A \sim E$ ve $E$, $m$ üzerinde değildir. $A \not\sim B$ ve $A \sim E$ olduğundan geçişkenlik $E \not\sim B$ sonucunu verir. $E$, $B$, $C$ noktaları doğrusal değildir ve $\ell$, $EB$ ve $BC$ ile kesişir. Bu yüzden @lem:hax-pasch-two-sides gereğince $EC$ ile kesişmez ve $E \sim C$ olur. Sonra $A \sim E \sim C$ ifadesinden $A \sim C$ çıkar.
:::

::: hint exr:hax-affine-search
Mertebesi $3$ olan bir afin düzlem $3$ noktalı $12$ doğru içerir. Doğruları birer birer ekleyin: sonraki doğru, henüz hiçbir doğrunun içermediği ilk nokta çiftini içerir ve bir çifti iki kez içerecek doğru reddedilir. Arama, $0$ ile $8$ arası noktalar üzerinde $840$ düzlem bulur ve hepsi $\mathbb{F}_3$ üzerindeki düzleme izomorftur. Mertebe $4$ için önce $0$'dan geçen beş doğruyu ve bir paralel sınıfını sabitleyin. Arama, mertebesi $4$ olan her düzlemin dört elemanlı cisim üzerindeki düzleme izomorf olduğunu gösterir.
:::

::: hint exr:hax-pasch-interior
@thm:hax-crossbar gereğince $A$'dan çıkıp $D$'den geçen ışın $BC$ ile bir $F$ noktasında kesişir ve $D$, $A$ ile $F$ arasındadır. $F$ doğru üzerindeyse doğru $BC$ ile kesişir. Aksi hâlde Pasch aksiyomunu $ABF$ üçgenine uygulayın. Sonra @lem:hax-pasch-two-sides lemmasını kullanın.
:::

::: hint exr:hax-saccheri-acute
$DAM$ ve $CBM$ için KAK, sonra $DNM$ ve $CNM$ için KKK, $MN$'nin $CD$'ye ve ayrıca $AB$'ye dik olduğunu gösterir. Yani $AMND$ dörtgeninin $A$, $M$, $N$ köşelerinde dik açıları ve $D$ köşesinde bir dar açısı vardır. $ND \cong MA$ ise $AMND$, tabanı $MN$ olan bir Saccheri dörtgenidir ve $A$ ile $D$'deki açıları eştir, bu yanlıştır. $ND$ daha kısaysa $M$ ile $A$ arasında $MA' \cong ND$ olan bir $A'$ alın. $MNDA'$ Saccheri dörtgeninde $A'$'deki açı, $AA'D$ üçgeninin bir dış açısıdır, yani dik açıdan büyüktür. Ama bu açı $\angle NDA'$'ye eştir ve o, $D$'deki dar açıdan küçüktür.
:::

::: hint exr:hax-non-archimedean
1. $n$ doğru parçası $(n, 0)$'da biter ve her $n$ için $n < t$.
2. $s_1 = 1/t$ ile tümevarım kullanın. $s_k \le 2k/t$ eşitsizliğinden $s_{k+1} \le 2(k + 1)/t$ eşitsizliğine geçiş, $4k(k + 1) \le t^2$ eşitsizliğine indirgenir.
3. Bir derece ölçüsü, $\alpha$'ya $x > 0$ ölçüsünü verirdi. 2. maddedeki açıların tanjantları $1$'den küçüktür, yani açılar $45$'ten küçüktür ve her $k$ için $kx < 45$ olur. Hiçbir pozitif gerçek sayı bunu sağlamaz.
:::
