---
title: "Çözümler"
source: content/G7-algebraic-varieties/09-blowing-up/solutions.md
source_hash: "186d7a3d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:blw-opening
1. $x^2y_1^2 = x^3$, yani $x^2(y_1^2 - x) = 0$ elde ederiz. Yeni eğri $x = y_1^2$ parabolüdür. $x = 0$ doğrusunu yalnızca orijinde keser.
2. $y \ne 0$ olan $(0, y)$ noktaları. $x \ne 0$ olan bir nokta $(x, y/x)$'in görüntüsüdür ve orijin bütün $(0, y_1)$ noktalarının görüntüsüdür.
3. $xy_1 = cx$ denklemi, $x \ne 0$ için $y_1 = c$ verir. Demek ki orijinden geçen doğrular $y_1 = c$ yatay doğruları olur. Bunlar paraleldir ve $x = 0$ doğrusunu farklı noktalarda keserler.
:::

::: answer chk:blw-point
1. Birinci harita $u \ne 0$ kümesidir, dolayısıyla $[0 : 1]$ noktası eksiktir. Bu nokta $x = 0$ doğrusuna aittir.
2. $p$'nin dışında dönüşüm bir izomorfizmadır. $p$ bir afin uzayın orijini olsun ve $t$, $X$'in $p$'deki bir yerel üreteci olsun. O zaman $p$ yakınında regüler $a_i$ fonksiyonlarıyla $x_i = ta_i$'dir. $x_i$'ler maksimal ideali ürettiğinden $a_i(p)$'lerin hepsi birden $0$ değildir. Demek ki $p$ yakınında $\pi_p = [a_1 : \dots : a_n]$ izdüşümü, $p$'de de, bir morfizmadır. Grafiği kapalıdır (@prop:mrat-graph) ve $p$'nin üzerinde tek bir nokta içerir. Bu grafik $\widetilde{X}$'tir ve $\sigma$ bir izomorfizmadır.
3. $X$, $x = 0$ düzlemi ile $y = z = 0$ doğrusunun birleşimidir. Düzlem, $\mathbb{P}^2$'nin $x = 0$ doğrusunu, doğru ise $[1 : 0 : 0]$ noktasını verir. Demek ki $E$, bir doğru ile onun üzerinde olmayan bir noktanın birleşimidir.
:::

::: answer chk:blw-strict
1. $E$'nin birinci haritada eksik olan noktası $x = 0$'ın yönüdür. İkinci haritada kullanılan @prop:blw-strict gereğince öz dönüşük yalnızca $f$'nin teğet doğrularının yönlerini içerir.
2. İki noktada, $x = 0$'ın ve $y = 0$'ın yönlerinde. $y = 0$ teğet doğrusunun katlılığı $1$'dir, dolayısıyla noktası pürüzsüzdür. $x = 0$ teğet doğrusunun katlılığı $2$'dir, dolayısıyla noktasının katlılığı $1$ ya da $2$'dir.
3. $y$ bir kare olmadığından polinom indirgenemezdir. Demek ki $I(X)$'in her elemanı onun bir katıdır ve onun en düşük dereceli kısmı teğet koniyi tanımlar. Orijinde bu $z^2$'dir ve koni $z = 0$ düzlemidir. $(0, 1, 0)$'da $y = 1 + v$ koyar ve en düşük dereceli kısmı $z^2 - x^2$ olan $z^2 - x^2 - x^2v$'yi elde ederiz. Koni $z = x$ ve $z = -x$ düzlemlerinin birleşimidir. Karakteristik $2$'de koni tek bir düzlemdir, $z = x$.
:::

::: answer chk:blw-resolution
1. Katlılık $2$'dir ve öz dönüşük pürüzsüzdür. Demek ki $\delta = 1$'dir. $k[t^2, t^3]$'te eksik olan biricik üs $1$'dir, yani yine bir tanedir.
2. Öz dönüşüğün $p$'nin üzerinde, her teğet doğru için bir tane olmak üzere, $m$ farklı noktası vardır. Her teğet doğrunun katlılığı $1$'dir, dolayısıyla bu noktalar @prop:blw-strict gereğince pürüzsüzdür. O hâlde $\delta(p) = m(m - 1)/2$'dir.
3. $f = x$ için $x$ elemanı $\mathcal{O} = R/(x)$'te $0$'dır, dolayısıyla $\mathcal{O}[1/x]$ sıfır halkasıdır ve $\mathcal{O}$'yu içermez. $x = 0$ eğrisi pürüzsüzdür, ama öz dönüşüğünün birinci haritada noktası yoktur.
:::

::: answer chk:blw-noether
1. Orijinde katlılıklar $2$ ve $1$'dir. Öz dönüşükler $x = y_1^2$ ve $y_1 = 0$'dır. Birinci haritanın orijininde kesişirler, ikisinin de katlılığı orada $1$'dir ve oradaki teğetleri farklıdır. Demek ki tek bir ortak sonsuz yakın nokta vardır ve $i = 2 \cdot 1 + 1 \cdot 1 = 3$'tür. Bu, $y = t^3$'ün sivri noktalı eğri üzerindeki mertebesidir.
2. $(y - x^2, x^5)$ ideali $i = 5$ verir. İki eğri de pürüzsüzdür, dolayısıyla katlılıkların bütün çarpımları $1$'dir ve beş ortak nokta vardır: orijin ve dört sonsuz yakın nokta.
3. $E$ üzerinde, her teğet doğru için bir tane olmak üzere, $m$ ortak nokta vardır ve iki eğrinin de oradaki katlılığı $1$'dir. Demek ki @eq:blw-noether içindeki toplam $m \cdot m$'yi ve her biri $1$'e eşit olan $m$ terim daha içerir.
:::

::: answer chk:blw-genus
1. @prop:blw-double gereğince $\delta = 2$'dir. Demek ki $g = 3 - 2 = 1$'dir.
2. Birincisi, cins en çok $3 - 3 - 1 < 0$ olurdu. İkincisi, $L$ iki noktadan geçen doğru olsun. Kuartikle en az $3 + 2 = 5$ kez kesişir, dolayısıyla Bézout teoremi gereğince bir bileşendir.
3. Burada $d = 3$'tür ve biricik tekil nokta olan $[0 : 0 : 1]$'in katlılığı $2$, sonra $1$'dir. Demek ki $g = 1 - 1 = 0$'dır.
:::

::: answer chk:blw-maps
1. $\sigma$, $E_1, E_2, E_3$'ü, $\tau$, $L_1, L_2, L_3$'ü büzer. $c \ne 0$ olan bir $y = cx$ doğrusunun öz dönüşüğünü alın. $\sigma$ dönüşümü onu bu doğru üzerine, $\tau$ ise $x' = cy'$ doğrusu üzerine gönderir.
2. $z = 1$ afin düzleminde morfizma, $B \to \mathbb{P}^1$ ikinci izdüşümüdür. $[u : v]$'nin üzerindeki lifi, $p_3$'ten geçen, yönü bu olan doğrunun öz dönüşüğüdür. Öz dönüşük doğruya izomorftur, dolayısıyla bütün lifler $\mathbb{P}^1$'e izomorftur. $E$ eğrisi bunların her biriyle tek bir noktada kesişir.
:::

::: answer chk:blw-classes
1. Sınıf $(3; 2)$'dir, dolayısıyla sayı $9 - 4 = 5$'tir.
2. Böyle bir doğrunun sınıfı $(1; 1)$'dir. Bu sınıflardan ikisinin çarpımı $1 - 1 = 0$'dır, dolayısıyla @thm:blw-classes gereğince iki farklı doğru ayrık eğriler verir.
3. İki sınıf da $(2; 1, 1, 1, 1)$'dir ve çarpımları $4 - 4 = 0$'dır. Koniklerin ortak bileşeni yoksa öz dönüşüklerin ortak noktası yoktur.
:::

## Alıştırmalar

::: solution exr:blw-two-charts
Birinci haritada $y = xy_1$, $x^2y_1 = x^3 + x^3y_1^3$ verir. $x^2$'ye böleriz:
$$ y_1 = x(1 + y_1^3) . $$
$x = 0$ için $y_1 = 0$ elde ederiz. Demek ki harita, teğet doğrusu $y = 0$ olan dalı gösterir.

İkinci haritada $x = x_1y$, aynı yolla $x_1 = y(1 + x_1^3)$ verir. $y = 0$ olan $E$ ile $x_1 = 0$ noktasında kesişir ve teğet doğrusu $x = 0$ olan dalı gösterir. Bu iki noktanın yakınında iki denklemin de doğrusal bir kısmı vardır, $y_1 - x$ ve $x_1 - y$; dolayısıyla öz dönüşük orada pürüzsüzdür.
:::

::: solution exr:blw-cone-point
$f = x^2 + y^2 - z^2 - z^3$ olsun. $x$'in bir polinomu olarak $x^2 - (z^3 + z^2 - y^2)$'dir. Parantezin derecesi, tek sayı olan $3$'tür, dolayısıyla $k[y, z]$'de bir kare değildir. O hâlde $f$ indirgenemezdir ve $I(X) = (f)$'dir. $gf$'nin en düşük dereceli kısmı $g_*f_*$'dir. Demek ki $C_0X$, $x^2 + y^2 = z^2$ konisidir.

Karakteristik $2$'de $x^2 + y^2 - z^2 = (x + y + z)^2$'dir. $f$ polinomu hâlâ indirgenemezdir ve teğet koni $x + y + z = 0$ düzlemidir.
:::

::: solution exr:blw-seven
$y = xy_1$ ile $y^2 = x^7$ denklemi $y_1^2 = x^5$ olur. Sonraki adımlar $y_2^2 = x^3$ ve $y_3^2 = x$ verir. Son eğri pürüzsüzdür. Her adımda orijinin üzerinde tek bir nokta vardır. Demek ki katlılığı $2$ olan noktalarda üç patlatma gerekir ve $\delta = 1 + 1 + 1 = 3$'tür.

$x = t^2$ ve $y = t^7$ ile eğrinin halkası $k[t^2, t^7]$, tam kapanışı $k[t]$'dir. Ortaya çıkmayan üsler $1, 3, 5$'tir. Bunlar üç tanedir.
:::

::: solution exr:blw-line-class
$L$ doğrusunun derecesi $1$, $p_1, p_2, p_3$'teki katlılığı $1$'dir. Demek ki öz dönüşüğünün sınıfı $(1; 1, 1, 1, 0)$, öz kesişim sayısı $1 - 3 = -2$'dir. $L$ ve $M$'nin ortak noktası yalnızca $p_1$ olduğundan $M$ doğrusu $p_1$ ve $p_4$'ü içerir, ama $p_2$ ve $p_3$'ü içermez. Demek ki öz dönüşüğünün sınıfı $(1; 1, 0, 0, 1)$, sayısı $1 - 2 = -1$'dir. Çarpım $1 - 1 = 0$'dır. $L$ ve $M$, $p_1$'de kesiştiği hâlde, @thm:blw-classes gereğince öz dönüşükler ayrıktır.
:::

::: solution exr:blw-ordinary
$p$ bir afin düzlemin orijini olsun ve koordinatları, $x = 0$ bir teğet doğru olmayacak biçimde seçin. O zaman öz dönüşüğün $p$'nin üzerindeki bütün noktaları birinci haritadadır. Bunlar $f_m(1, y_1)$'in sıfırlarıdır. $f_m$'deki $y^m$'nin katsayısı $0$ olmadığından bu polinomun derecesi $m$'dir. $c$ sıfırları, aynı katlılıklarla, $y = cx$ teğet doğrularına karşılık gelir. Demek ki $p$'nin üzerinde ancak ve ancak $m$ farklı teğet doğru varsa $m$ farklı nokta vardır.

Bu durumda her teğet doğrunun katlılığı $r = 1$'dir. @prop:blw-strict önermesinin 3. maddesi gereğince onun $q$ noktası $f_1$ üzerinde pürüzsüzdür ve $E$, $f_1$'e $q$'da teğet değildir. Demek ki bütün bu noktalar için $\delta(q) = 0$'dır ve @eq:blw-delta, $\delta(p) = m(m - 1)/2$ verir.
:::

::: solution exr:blw-near-34
1. $f = y^3 - x^4$'ün en düşük dereceli kısmı $y^3$'tür. Demek ki katlılık $3$'tür ve biricik yön $y_1 = 0$'dır. $f_1 = y_1^3 - x$ elde ederiz. Bu eğri pürüzsüzdür, dolayısıyla sonraki bütün katlılıklar $1$ ya da $0$'dır. O hâlde $\delta = 3$'tür. $x = t^3$ ve $y = t^4$ ile $k[t^3, t^4]$ halkasını buluruz. Eksik üsler $1, 2, 5$'tir, yani üç tanedir.

2. *$y = 0$ doğrusu.* Orijindeki katlılıklar $3$ ve $1$'dir. $y_1^3 = x$ ve $y_1 = 0$ öz dönüşükleri birinci haritanın $q_1$ orijininde kesişir ve oradaki teğet doğruları olan $x = 0$ ve $y_1 = 0$ farklıdır. Demek ki sayı $3 \cdot 1 + 1 \cdot 1 = 4$'tür.

*$x = 0$ doğrusu.* $f$'ye teğet değildir. Demek ki $E$'nin hiçbir noktası iki öz dönüşüğün ikisinde birden bulunmaz ve sayı $3 \cdot 1 = 3$'tür.

*$y^2 = x^3$ sivri noktalı eğrisi.* Orijindeki katlılıklar $3$ ve $2$'dir. Öz dönüşükler $y_1^3 = x$ ve $y_1^2 = x$'tir. İkisi de $q_1$'de, teğet doğrusu $x = 0$ olmak üzere, pürüzsüzdür. $x = x_1y_1$ koyar ve $y_1^2 = x_1$ ve $y_1 = x_1$ elde ederiz. Bu eğriler bu haritanın $q_2$ orijininde pürüzsüzdür ve teğet doğruları farklıdır. Demek ki sayı $3 \cdot 2 + 1 \cdot 1 + 1 \cdot 1 = 8$'dir. Bunu $x = t^2$, $y = t^3$ ile sivri noktalı eğri üzerinde kontrol edebiliriz. Orada $f = t^9 - t^8$'in mertebesi $8$'dir.
:::

::: solution exr:blw-not-affine
$B$'nin afin olduğunu varsayın. O zaman kapalı $E$ alt kümesi de afindir. Ama $E$, $\mathbb{P}^1$'e izomorftur, dolayısıyla projektiftir ve sonsuzdur. Bu, @cor:mrat-affine-projective ile çelişir.

Şimdi $h$, $B$ üzerinde bir regüler fonksiyon olsun. Birinci haritada $x$ ve $y_1 = y/x$'in bir polinomu, ikincide $y$ ve $x_1 = x/y$'nin bir polinomudur. İkisini $k(x, y)$ cisminde karşılaştırırız. Birincisi, $a, b \ge 0$ olan $x^{a - b}y^b$ tek terimlilerinin bir doğrusal bileşimidir. Demek ki $h$'nin her tek terimlisinde $y$'nin üssü en az $0$'dır. İkincisi, $c, e \ge 0$ olan $x^cy^{e - c}$ tek terimlilerinin bir doğrusal bileşimidir. Demek ki $x$'in üssü de en az $0$'dır. $i, j \in \mathbb{Z}$ olan farklı $x^iy^j$ tek terimlileri doğrusal bağımsızdır, dolayısıyla iki doğrusal bileşim terim terim eşittir. O hâlde $h$ bir $f(x, y)$ polinomudur. Bu, $k(x, y) = k(B)$ içinde bir eşitliktir ve böylece $B$ üzerinde $h = f \circ \sigma$'dır.
:::

::: solution exr:blw-a6
1. @prop:blw-double gereğince $A_6$ tipinde bir nokta için $\delta = 3$'tür. Bir kuartik için $(d - 1)(d - 2)/2 = 3$'tür. Demek ki @thm:blw-genus, $s \ge 0$, $\delta$'nın öteki tekil noktalar üzerinden toplamı olmak üzere, $g = 3 - 3 - s$ der. $g \ge 0$ olduğundan $s = 0$ ve $g = 0$ elde ederiz. Her tekil nokta için $\delta \ge 1$'dir, dolayısıyla başka tekil nokta yoktur. @prop:cdiv-low-genus gereğince pürüzsüz model $\mathbb{P}^1$'e izomorftur. O zaman kuartiğin fonksiyon cismi $k(t)$'dir ve kuartik rasyoneldir.

2. $z = 1$ parçasında denklem, çift katlı teğet doğrusu $y = 0$ olan $(y - x^2)^2 = xy^3$'tür. $y = xy_1$ ile $(y_1 - x)^2 = x^2y_1^3$ elde ederiz. Bunun orijinin üzerindeki biricik noktası $y_1 = 0$'dır ve en düşük dereceli kısmı $(y_1 - x)^2$'dir. $y_1 = x(1 + w)$ ile $w^2 = x^3(1 + w)^3$ elde ederiz; bunun, en düşük dereceli kısmı $w^2$ olan çift katlı bir noktası vardır. $w = xw_1$ ile $w_1^2 = x(1 + xw_1)^3$ elde ederiz ve bu orijinde pürüzsüzdür. Demek ki katlılıklar $2, 2, 2$ ve sonra $1$'dir ve $\delta = 3$'tür.

İkinci iddia için $x = c^2$, $y = c^4$ ve $z = 1 + c^3$ koyun. O zaman
$$ yz - x^2 = c^4(1 + c^3) - c^4 = c^7 , \qquad (yz - x^2)^2 = c^{14} = c^2 \cdot c^{12} = xy^3 . $$
$c \ne 0$ için $c^7$'yi $xy = c^6$'ya böler ve şunu buluruz:
$$ c = \frac{yz - x^2}{xy} . $$
$c = 0$ için nokta, $A_6$ tipindeki nokta olan $[0 : 0 : 1]$'dir.
:::

::: solution exr:blw-conics
Bir konik ancak ve ancak denkleminde $x^2$ terimi yoksa $p_1$'i içerir; $p_2$ ve $p_3$ için de benzerdir. $\kappa$'nın $xyz \ne 0$ kümesi üzerinde kendi tersi olduğunu kullanırız.

*Üç noktanın hepsinden geçen konikler.* Denklem $ayz + bxz + cxy = 0$'dır. $[x' : y' : z'] = [yz : xz : xy]$ ile bu, $ax' + by' + cz' = 0$ der. Konik ancak ve ancak $abc \ne 0$ ise indirgenemezdir. Gerçekten de $a = 0$ ise $x$ denklemi böler; $b$ ve $c$ için de benzerdir. Tersine, denklem, katsayıları $l_i$ ve $m_i$ olan iki doğrusal formun bir çarpımı olsun. O zaman $i = 1, 2, 3$ için $l_im_i = 0$'dır. Demek ki formlardan birinin iki katsayısı $0$'dır ve bu form bir koordinatın bir katıdır. O zaman $a, b, c$'den biri $0$'dır. İndirgenemez bir konik bir koordinat doğrusu değildir, dolayısıyla $xyz \ne 0$ olan sonsuz sayıda noktası vardır. Bunların görüntüleri $ax' + by' + cz' = 0$ doğrusunun üzerindedir ve bu kümenin kapanışı bu doğrudur. Doğru ancak ve ancak $a = 0$ ise $p_1$'i içerir, ve benzeri ötekiler için geçerlidir. Demek ki üç noktanın hiçbirini içermeyen, $abc \ne 0$ olan doğruları elde ederiz ve bunların her biri ortaya çıkar.

*Yalnızca $p_1$ ve $p_2$'den geçen konikler.* Denklem şudur:
$$ \alpha z^2 + ayz + bxz + cxy = 0 , \qquad \alpha \ne 0 . $$
$x = y'z'$, $y = x'z'$ ve $z = x'y'$ koyun ve $x'y'$'ye bölün:
$$ \alpha x'y' + ax'z' + by'z' + cz'^2 = 0 . $$
$c = 0$ ise $z$ birinci denklemi böler, dolayısıyla indirgenemez bir konik için $c \ne 0$'dır. İki denklem aynı $\alpha c = ab$ koşulu altında doğrusal formların çarpımlarıdır. Birincisi için çarpımlar, bir çarpan farkıyla, $(cx + az)(cy + bz)$'dir. İkincisi için $(\alpha x' + bz')(\alpha y' + az')$'dür. Başkalarının olmadığını görmek için $x^2$ ve $y^2$ terimlerinin ortaya çıkmadığına dikkat edin. Bir çarpan ne $x$'i ne $y$'yi içerseydi $z$'nin bir katı olurdu ve o zaman $c$ ya da $\alpha$, $0$ olurdu. Demek ki bir çarpan $x$'i içerir ama $y$'yi içermez, öteki $y$'yi içerir ama $x$'i içermez. O hâlde bu koniklerin görüntüleri, $p_1$ ve $p_2$'den geçen ama $p_3$'ten geçmeyen indirgenemez koniklerdir. $\kappa \circ \kappa = \mathrm{id}$ olduğundan $\kappa$ dönüşümü bu aileyi permüte eder.
:::

::: solution exr:blw-quadric
*Birinci izdüşüm.* $\mathbb{P}^2$'nin $X = 1$, $Y = 1$ ve $Z = 1$ düzlemlerini kullanırız. $Z = 1$ üzerinde birinci denklem $Xb = a$'dır. Demek ki $[a : b] = [X : 1]$'i nokta belirler. İkinci denklem $Xd = Yc$'dir ve bu, $x, y$ yerine $X, Y$ ve $[u : v]$ yerine $[c : d]$ ile @eq:blw-plane'dir. Demek ki bu düzlem üzerinde $B_2$, $p_3$ olan $X = Y = 0$ noktasının patlatmasıdır. $Y = 1$ üzerinde $[c : d] = [X : 1]$ ve $Xb = Za$, yani $p_2$'nin patlatmasını elde ederiz. $X = 1$ üzerinde $[a : b] = [1 : Z]$ ve $[c : d] = [1 : Y]$ elde ederiz, dolayısıyla izdüşüm orada bir izomorfizmadır. Bu, birinci iddiayı ispatlar. Özel olarak $B_2$ indirgenemezdir.

*Öteki izdüşüm.* Ona $\rho$ deyin. $([a : b], [c : d]) \ne o$ için $[X : Y : Z] = [ac : ad : bc]$ noktası iki denklemi de sağlar ve koordinatlarının hepsi birden $0$ değildir: $ac = ad = 0$'dan $a = 0$ çıkar ve o zaman $bc = 0$, $c = 0$ verir. Bunun biricik nokta olduğunu gösteriyoruz. $a = c = 1$ ise $Z = Xb$ ve $Y = Xd$'dir. $a = 1$ ve $c = 0$ ise $d \ne 0$'dır, dolayısıyla $X = 0$ ve $Z = 0$'dır. $a = 0$ ve $c = 1$ ise $X = 0$ ve $Y = 0$'dır. Demek ki $o$'nun tümleyeni üzerinde $B_2$ kümesi $[ac : ad : bc]$ morfizmasının grafiğidir. Koordinatları $[ac : ad : bc : bd]$ olan Segre gömmesinde $o$ noktası $[0 : 0 : 0 : 1]$'dir ve bu morfizma $\pi_o$ izdüşümüdür. $B_2$ kapalı ve indirgenemez olduğundan bu grafiğin kapanışıdır. @def:blw-variety gereğince kuadriğin $o$'daki patlatmasıdır.

*Eğriler.* $o$'nun üzerinde $a = c = 0$'dır ve denklemler $X = 0$ der. Demek ki istisnai eğri $\{ X = 0 \} \times \{ o \}$'dur. $X = 0$ doğrusunun $Y \ne 0$ ve $Z \ne 0$ olan bir noktasının üzerinde denklemler $a = 0$ ve $c = 0$ verir. Demek ki bu doğrunun öz dönüşüğü istisnai eğrinin içindedir. İkisi de indirgenemez eğrilerdir ve eşittirler.

Kuadriğin $a = 0$ doğrusunun $o$'dan başka bir noktası $[0 : 0 : bc] = p_3$'e gider. $B_2$'nin $p_3$'ün üzerindeki noktaları $Za = 0$'ı sağlar, dolayısıyla $a = 0$'dır ve $[c : d]$ serbesttir. O hâlde $p_3$'ün üzerindeki eğri, $a = 0$ doğrusunun öz dönüşüğüdür. Aynı yolla $p_2$'nin üzerindeki eğri $c = 0$ doğrusunun öz dönüşüğüdür.
:::

::: solution exr:blw-cone-resolved
$C = V(F) \subseteq \mathbb{P}^2$ olsun. $y = xy_1$ ve $z = xz_1$ olmak üzere, koordinatları $x, y_1, z_1$ olan haritada çalışırız. Öteki iki harita benzerdir. Şu geçerlidir:
$$ F(x, xy_1, xz_1) = x^dF(1, y_1, z_1) . $$
$C_1 \subseteq \mathbb{A}^2$, $F(1, y_1, z_1) = 0$ eğrisi, yani $C$'nin $x \ne 0$ parçası olsun. $0$'dan izdüşümün grafiği bu haritada $\mathbb{A}^1 \times C_1$'in $x \ne 0$ olan noktalarından oluşur. $\mathbb{A}^1 \setminus \{ 0 \}$, $\mathbb{A}^1$ içinde yoğun olduğundan kapanışı $\mathbb{A}^1 \times C_1$'dir. $C_1$ eğrisi pürüzsüzdür, dolayısıyla $\mathbb{A}^1 \times C_1$ pürüzsüzdür: onu, türevlerinin onun üzerinde ortak sıfırı olmayan $F(1, y_1, z_1)$ polinomu verir. Demek ki $\widetilde{X}$ pürüzsüzdür ve boyutu $2$'dir.

$E$ kümesi bu haritada $x = 0$ ile verilir, dolayısıyla $\{ 0 \} \times C_1$'dir. Üç harita birlikte $E = \{ 0 \} \times C$ verir.

$d = 1$ ise $X$ bir düzlemdir ve pürüzsüzdür. $d \ge 2$ olsun. Pürüzsüz bir formun katlı çarpanı yoktur, dolayısıyla $F$, $I(X)$'i üretir. $F$'nin bütün türevleri $0$'da sıfır olur, dolayısıyla $T_0X$'in boyutu $3$, $X$'in boyutu $2$'dir. O hâlde $X$ yalnızca $d = 1$ için $0$'da pürüzsüzdür.
:::

::: solution exr:blw-hyperelliptic
Farklı $a_i$'lerle $f = \alpha\prod_i(x - a_i)$ olsun. $f$ bir kare olmadığından $y^2 - f(x)$ polinomu indirgenemezdir. Afin eğrinin tekil bir noktası $2y = 0$ ve $f'(x) = 0$'ı sağlardı ve $x$ katlı bir kök olurdu. Demek ki afin eğri pürüzsüzdür. $z = 0$ için projektif eğrinin denklemi $x = 0$ verir, dolayısıyla biricik öteki nokta $[0 : 1 : 0]$'dır. Orada $y = 1$ ile $x, z$ koordinatlarını kullanırız.

*Derece $5$.* Denklem $z^3 = \alpha\prod(x - a_iz)$'dir. Katlılık $3$'tür ve biricik teğet doğru $z = 0$'dır. $z = xz_1$ ile şunu elde ederiz:
$$ z_1^3 = \alpha x^2\prod(1 - a_iz_1) . $$
Birincinin üzerindeki biricik nokta orijindir. Katlılığı $2$, teğet doğrusu $x = 0$'dır. $x = x_1z_1$ ile $z_1 = \alpha x_1^2\prod(1 - a_iz_1)$ elde ederiz ve bu orijinde pürüzsüzdür. Demek ki
$$ g = 6 - 3 - 1 = 2 . $$

*Derece $6$.* Şimdi katlılığı $4$ ve teğet doğrusu $z = 0$ olmak üzere $z^4 = \alpha\prod(x - a_iz)$'dir. $z = xz_1$ ile $z_1^4 = \alpha x^2\prod(1 - a_iz_1)$'i, katlılığı $2$ ve teğet doğrusu $x = 0$ olan bir noktayı elde ederiz. $x = x_1z_1$ ile $z_1^2 = \alpha x_1^2\prod(1 - a_iz_1)$ elde ederiz. Bu bir düğümdür ve sonraki patlatma iki pürüzsüz nokta verir. Demek ki
$$ g = 10 - 6 - 1 - 1 = 2 . $$

@ex:cdiv-double-covering örneğinde $2m + 1$ ve $2m + 2$ dereceleri için, burada $m = 2$ ile, $m$ cinsini bulduk. Sonsuzun üzerindeki noktalar da uyuşur: derece $5$ için tek bir nokta, derece $6$ için iki nokta.
:::

::: solution exr:blw-dual-cubic
*Dönüşüm birebirdir.* $\gamma : C \to C^*$, koordinatları $[F_x(p) : F_y(p) : F_z(p)]$ olan $p \mapsto T_pC$ dönüşümü olsun. $C$ pürüzsüz olduğundan bir morfizmadır ve görüntüsü kapalıdır. Demek ki görüntü $C^*$'dır. $L$ doğrusu hem $p$'deki hem de $q \ne p$'deki teğet doğruysa $i_p(F, L) + i_q(F, L) \ge 4 > 3$'tür ve $L$, $C$'nin bir bileşenidir. Ama $C$ indirgenemezdir. Demek ki $\gamma$ birebirdir ve $C^*$ indirgenemez bir eğridir.

*Çözülme.* $\nu : C' \to C^*$, @thm:blw-resolution teoremindeki çözülme olsun. @prop:cdiv-extend gereğince $\nu^{-1} \circ \gamma$ rasyonel dönüşümü bir $\gamma' : C \to C'$ morfizmasıdır ve $\nu \circ \gamma' = \gamma$'dır. Demek ki $\gamma'$ birebirdir. @thm:cdiv-hurwitz gereğince yalnızca sonlu sayıda noktada dallanmıştır. Böyle noktaları olmayan bir lif $\deg \gamma'$ noktadan oluşur (@thm:cdiv-degree). O hâlde $\deg \gamma' = 1$'dir ve $\gamma'$ bir izomorfizmadır (@cor:cdiv-fields). Demek ki $\gamma$, $C^*$'ın bir çözülmesidir.

*Kesişim sayıları.* $M$, dual düzlemin bir doğrusu olsun. $\mathbb{P}^2$'nin bir $[a : b : c]$ noktasından geçen doğrulardan oluşur. Denkleminin $\gamma$ ile bileşkesi, derecesi $2$ olan $G = aF_x + bF_y + cF_z$ formudur. $0$ değildir: aksi hâlde $F$ uygun koordinatlarda yalnızca iki değişkene bağlı olurdu ve $C$'nin tekil bir noktası olurdu. Demek ki $F$, $G$'yi bölmez ve $M$, $C^*$'ın bir bileşeni değildir. $P = \gamma(p)$ olsun. @lem:blw-ring lemmasının 4. maddesini $P$'nin üzerindeki bütün patlatmalar için kullanırız. Sonunda $P$'nin üzerindeki biricik nokta olan $p$'nin halkasını elde ederiz. Demek ki $i_P(C^*, M)$, $M$'nin denkleminin $\gamma$ ile bileşkesinin $p$'deki mertebesidir.

*Derece.* @prop:bzt-order ve Bézout teoremi gereğince
$$ \deg C^* = \sum_P i_P(C^*, M) = \sum_{p \in C}i_p(F, G) = 3 \cdot 2 = 6 . $$

*Tekil noktalar.* $p$, teğet doğrusu $v = 0$ olmak üzere, $u, v$ afin koordinatlarının orijini olsun. $u$ fonksiyonu bir yerel üreteçtir ve $C$ üzerinde $v = au^2 + bu^3 + \cdots$'dır. $(u, v)$ noktasındaki teğet doğru, $v' = dv/du$ türeviyle $V - v = v'(U - u)$'dur. Katsayıları $[-v' : 1 : uv' - v]$'dir ve
$$ v' = 2au + 3bu^2 + \cdots , \qquad uv' - v = au^2 + 2bu^3 + \cdots . $$
$P$ noktası $[0 : 1 : 0]$'dır. Demek ki $P$'den geçen $M$ doğruları, $(\lambda, \mu) \ne 0$ olmak üzere $\lambda v' + \mu(uv' - v)$ fonksiyonlarını verir. @prop:bzt-multiplicities gereğince $m_P(C^*)$, bu fonksiyonların en küçük mertebesidir.

$p$ bir büküm noktası değilse $a \ne 0$'dır. En küçük mertebe $1$'dir ve $P$, $C^*$'ın pürüzsüz bir noktasıdır. $p$ bir büküm noktasıysa $i_p(F, T_pC) \le 3$ olduğundan $a = 0$ ve $b \ne 0$'dır. O zaman $v'$'nün mertebesi $2$, $uv' - v$'nin mertebesi $3$'tür. Demek ki $P$ çift katlı bir noktadır. $\lambda \ne 0$ olan bütün $M$ doğruları için sayı $2$'dir. Demek ki bu doğrular teğet değildir ve $\lambda = 0$ olan doğru biricik teğet doğrudur. Onun sayısı $3$'tür ve @exr:pcrv-one-tangent gereğince $P$ bir sivri noktadır.

@cor:bzt-flexes gereğince $i_p(F, T_pC) - 2$ sayılarının toplamı $9$'dur. Her büküm noktası $1$ verir, dolayısıyla dokuz büküm noktası vardır. $\gamma$ birebir olduğundan $C^*$'ın dokuz sivri noktası vardır. Cins formülü $5 \cdot 4/2 - 9 = 1$ verir ve bu, $C$'nin cinsidir.
:::

::: solution exr:blw-total
$s, t$, $p$'de yerel parametreler olsun. Bunlar $\mathfrak{m}_p$'yi üretir, dolayısıyla
$$ f = \sum_{i = 0}^m a_is^{m - i}t^i , \qquad a_i \in \mathcal{O}_{S, p} . $$
$f \notin \mathfrak{m}_p^{m + 1}$ olduğundan $a_i$'lerin hepsi birden $\mathfrak{m}_p$'de değildir. $E$'nin bir $q = (p, [1 : c])$ noktasında @prop:blw-local önermesini kullanırız. Orada $e = s$, $E$'nin bir denklemidir ve $b = t/s$ regüler bir fonksiyondur, $E$ üzerinde bir koordinattır. Şunu elde ederiz:
$$ f \circ \sigma = s^mf' , \qquad f' = \sum_{i = 0}^m (a_i \circ \sigma)\,b^i . $$
$E$ üzerinde $f' = \sum_i a_i(p)b^i$'dir ve bu, $b$'nin $0$ olmayan bir polinomudur. Demek ki $f'$, $E$ üzerinde özdeş olarak $0$ değildir. $q = (p, [0 : 1])$ için $s$ ile $t$'nin yerlerini değiştiririz. Demek ki $E$ toplam dönüşükte tam olarak $m$ katlılığıyla ortaya çıkar.

O zaman, derecesi $d$ olan bir düzlem eğrisi için toplam dönüşüğün sınıfı @eq:blw-total-class gereğince $(d; 0, \dots, 0)$'dır. $E_i$'nin $(0; 0, \dots, -1, \dots, 0)$ sınıfıyla çarpımı $d \cdot 0 - 0 \cdot (-1) = 0$'dır.
:::

::: solution exr:blw-noether-ordinary
$C = V(F)$ indirgenemez olsun ve derecesi $d$ olsun. $N(C)$, $\delta(p)$'nin, $C$'nin adi olmayan katlı noktaları üzerinden toplamı olsun. $p$'nin, $m = m_p(F) \ge 2$ olan böyle bir nokta olduğunu varsayın. Demek ki $d \ge 2$'dir ve $C$ hiçbir doğruyu içermez. Yeni $D$ eğrisi için $N(D) < N(C)$ olan bir dönüşüm buluyoruz. O zaman iddia tümevarımla çıkar.

*Genel doğrular.* $q$, $\mathbb{P}^2$'nin $\mu = m_q(F) \ge 0$ olan bir noktası olsun. $q$'dan geçen, sonlu sayıda doğru dışında bütün doğruların $C$'yi $q$'nun dışında, her birinde kesişim sayısı $1$ olan $d - \mu$ farklı noktada kestiğini ve $C$'ye $q$'da teğet olmadığını iddia ediyoruz. $q$'yu orijin, $f = F(x, y, 1)$ ve doğruları $y = cx$ olarak alın. @eq:blw-strict gereğince $f(x, cx) = x^\mu f_1(x, c)$'dir. $f_1(x, y_1)$ polinomu indirgenemezdir: $\mu \ge 1$ için bu @prop:blw-strict'tir ve $\mu = 0$ için ispat aynıdır. $x$'e göre derecesi $d - \mu$'dür. Bu $0$ değildir, çünkü aksi hâlde $f$ bir form olur ve $C$ doğrulardan oluşur. Karakteristik $0$'da indirgenemez $f_1$ polinomu $k(y_1)$ üzerinde ayrılabilirdir, dolayısıyla diskriminantı $y_1$'in sıfırdan farklı bir polinomudur. Bunun sıfırlarının dışındaki ve $f_\mu(1, c)$'nin ve $f_d(1, c)$ başkatsayısının sıfırlarının dışındaki bütün $c$'ler için $f_1(x, c)$ polinomunun, hiçbiri $0$ olmayan $d - \mu$ farklı kökü vardır.

*Koordinatlar.* $p = [0 : 0 : 1]$ alın ve $p$'den geçen, bu anlamda genel iki doğruyu $x = 0$ ve $y = 0$ doğruları olarak seçin. $y = 0$ üzerinde, $C$ üzerinde olmayan bir $p_1$ noktası seçin. Şimdi $p_1$'den geçen, aynı anlamda genel olan ve $x = 0$ doğrusunu $C$'nin dışındaki bir $p_2 \ne p$ noktasında kesen bir doğru alın. $p_1$'den geçen doğruların yalnızca sonlu sayıda olanı dışarıda bırakılır. Bu, $z = 0$ doğrusu olsun. Demek ki $C$, $p = p_3$'ü içerir ama $p_1$ ve $p_2$'yi içermez. Her koordinat doğrusu $C$'yi $p$'nin dışında, kesişim sayısı $1$ olan farklı noktalarda keser: $x = 0$ ve $y = 0$ doğruları $d - m$ noktada, $z = 0$ doğrusu $d$ noktada.

*Yeni eğri.* @prop:blw-cremona önermesindeki $\sigma$ ve $\tau$'yu kullanırız. $\widetilde{C} \subseteq G$, $C$'nin $\sigma$ altındaki öz dönüşüğü ve $D = \tau(\widetilde{C})$ olsun. Bu, $C$'nin $\kappa$ altındaki görüntüsüdür. $\widetilde{C}$ eğrisi aynı zamanda $D$'nin $\tau$ altındaki öz dönüşüğüdür. $E_1$ ve $E_2$ ile kesişmez. $\tau$ dönüşümü $L_1, L_2, L_3$ eğrilerinin dışında bir izomorfizmadır ve onları üç $p_1', p_2', p_3'$ noktasına büzer. Demek ki $D$'nin üç tür noktası vardır.

Birincisi, $p_1', p_2', p_3'$'nün dışındaki, $E_3$'ten gelmeyen noktalar. Bunların yakınında $\kappa$, $C$ ile $D$ arasında bir izomorfizma verir. Demek ki adi noktalar adi kalır ve $\delta$ değişmez.

İkincisi, $\widetilde{C}$'nin $E_3$ üzerindeki noktaları. $x = 0$ ve $y = 0$, $C$'ye $p$'de teğet olmadığından $p$'nin üzerindeki bu noktalar $L_1$ ya da $L_2$ üzerinde değildir. $L_3$ ve $E_3$ ayrık olduğundan $L_3$ üzerinde de değildirler. Demek ki $\tau$ bunların yakınında bir izomorfizmadır. @eq:blw-delta gereğince bunların $\delta$'larının toplamı $\delta(p) - m(m - 1)/2$'dir.

Üçüncüsü, $p_i'$ noktaları. $D$'nin $\widetilde{C}$ öz dönüşüğü, $p_1'$'nün üzerindeki $L_1$ istisnai eğrisiyle, $C$'nin $x = 0$ doğrusu üzerinde, $p$'nin dışında sahip olduğu $d - m$ noktada kesişir. Bunların her birinde kesişim sayısı $1$'dir. $D$'nin $p_1'$'ndeki katlılığı bu sayıların toplamıdır (@thm:blw-classes), dolayısıyla $d - m$'dir. Bu, $p_1'$'nün üzerindeki noktaların sayısına eşittir. Demek ki @exr:blw-ordinary gereğince $p_1'$ noktası $D$'nin adi bir noktası ya da pürüzsüz bir noktasıdır. Aynısı $p_2'$ için ve $d$ noktayla $p_3'$ için doğrudur.

Hepsi birlikte $N(D) \le N(C) - m(m - 1)/2 < N(C)$'dir.
:::

::: solution exr:blw-double-points
Bir yüzeyin denklemi $h = 0$ olsun. Bir patlatmanın her haritasında $h$'de yerine koyar ve, @eq:blw-strict eşitliğindeki gibi, $E$'nin koordinatının en yüksek kuvvetine böleriz. Sonuç, öz dönüşüğün denklemidir. Gerçekten de sıfır kümesinin her bileşeninin boyutu $2$'dir. Demek ki merkezin üzerindeki bir bileşen, $E$'nin koordinatının $0$ olduğu düzlemin tamamı olurdu. O zaman bu koordinat sonucu bölerdi, ama onun en yüksek kuvvetine bölmüştük.

1. $n \ge 0$ için $X_n$, $xy = z^{n + 1}$ yüzeyi olsun. $X_0$ yüzeyi bir düzleme izomorftur. $n \ge 1$ için biricik tekil nokta $0$'dır, çünkü $y$ ve $x$ türevleri yalnızca $x = y = 0$ için sıfır olur ve o zaman $z = 0$'dır. $A$, $X_n$ üzerindeki $x = z = 0$ doğrusu ve $B$, $y = z = 0$ doğrusu olsun. $n \ge 1$ için tümevarımla iki ifade ispatlıyoruz. İstisnai eğriler, $\mathbb{P}^1$'e izomorf eğrilerin bir $C_1, \dots, C_n$ zincirini oluşturur ve kesişen eğrilerin tek bir ortak noktası vardır. $A$ ve $B$'nin öz dönüşükleri ayrıktır, $A$'nınki yalnızca $C_1$ ile, $B$'ninki yalnızca $C_n$ ile kesişir.

*Tek bir patlatma.* $x$'in haritasında $y_1 = x^{n - 1}z_1^{n + 1}$ elde ederiz. Bu yüzey bir grafiktir, dolayısıyla pürüzsüzdür. $y$'nin haritası benzerdir. $z$'nin haritasında şunu elde ederiz:
$$ x_1y_1 = z^{n - 1} . $$
@thm:blw-tangent-cone gereğince $E$, $n = 1$ için $\mathbb{P}^2$ içindeki $xy = z^2$ koniğidir, $n \ge 2$ için ise $\mathbb{P}^2$'nin $E' = \{ x = 0 \}$ ve $E'' = \{ y = 0 \}$ iki doğrusunun birleşimidir. $A$ ve $B$'nin öz dönüşükleri $E$ ile $[0 : 1 : 0]$ ve $[1 : 0 : 0]$ noktalarında kesişir ve ayrıktır.

*$n = 1$ durumu.* $z$'nin haritasındaki yüzey, pürüzsüz olan $x_1y_1 = 1$'dir. $E$ koniği $\mathbb{P}^1$'e izomorftur ve iki noktayı da içerir. Bu, tek bir nokta ile iddiadır.

*$n \ge 2$ durumu.* $z$'nin haritasındaki yüzey $X_{n - 2}$'dir. Onun üzerinde $E'$, $x_1 = z = 0$ doğrusu, $E''$ ise $y_1 = z = 0$ doğrusudur. Bunlar $X_{n - 2}$'nin $A$ ve $B$ doğrularıdır. $n = 2$ için yeni yüzey pürüzsüzdür ve iki eğri, $E'$ ve $E''$, tek bir noktada kesişir. $n \ge 3$ için biricik tekil nokta bu haritanın orijinidir. Tümevarımla onun çözülmesi bir $C_1, \dots, C_{n - 2}$ zinciri verir. $E'$'nün öz dönüşüğü yalnızca $C_1$ ile, $E''$'nünki yalnızca $C_{n - 2}$ ile kesişir ve ikisi ayrıktır. Demek ki $E', C_1, \dots, C_{n - 2}, E''$, $n$ eğriden oluşan bir zincirdir. Bir doğrunun bir noktasındaki patlatması doğruya izomorftur (@chk:blw-point), dolayısıyla $E'$ ve $E''$, $\mathbb{P}^1$'e izomorf kalır. $[0 : 1 : 0] \in E'$ ve $[1 : 0 : 0] \in E''$ noktaları $z$'nin haritasında değildir. Demek ki $A$'nın öz dönüşüğü yalnızca $E'$ ile, $B$'ninki yalnızca $E''$ ile kesişir.

2. $h = x^2 + yz(y + z)$ olsun. Tekil bir noktada $2x = 0$'dır, dolayısıyla $x = 0$ ve $yz(y + z) = 0$'dır. Bu, $x = 0$ düzleminde üç farklı doğrunun denklemidir ve bütün türevler yalnızca bunların ortak noktası olan $0$'da sıfır olur. $h$'nin en düşük dereceli kısmı $x^2$'dir. Demek ki $E$, $\mathbb{P}^2$'nin $x = 0$ doğrusudur ve $x$'in haritası onun hiçbir noktasını içermez. $x = yx_1$, $z = yz_1$ haritasında
$$ x_1^2 + yz_1(1 + z_1) = 0 , $$
elde ederiz ve $E$, $x_1 = y = 0$ doğrusudur. $E$ üzerinde $x_1$'e ve $z_1$'e göre türevler $0$'dır ve $y$'ye göre türev $z_1(1 + z_1)$'dir. Demek ki tekil noktalar $z_1 = 0$ ve $z_1 = -1$'dir. Simetri gereğince $z$'nin haritasının $y_1 = 0$ ve $y_1 = -1$ tekil noktaları vardır ve sonuncusu yine $z_1 = -1$'dir. Demek ki $E$ üzerinde, $y = 0$, $z = 0$ ve $y + z = 0$ doğrularının her biri için bir tane olmak üzere, üç tekil nokta vardır.

$z_1 = 0$'da en düşük dereceli kısım $q = x_1^2 + yz_1$'dir. $z_1 = -1$'de $z_1 = -1 + w$ koyar ve en düşük dereceli kısım olarak $x_1^2 - yw$ elde ederiz. Üçüncü nokta birincisi gibidir. Her durumda $q$ pürüzsüz bir koniktir. Böyle bir noktayı patlatırız. Bir haritada yeni denklem $q(1, v, w) + x_1(\cdots) = 0$'dır ya da $x_1$'in yerinde başka bir koordinatla aynısıdır. İstisnai eğri olan $q = 0$ koniği üzerinde $q(1, v, w)$'nin bir türevi $0$ değildir. Demek ki yeni yüzey orada pürüzsüzdür ve yeni istisnai eğri $\mathbb{P}^1$'e izomorftur. $E$ doğrusunun öz dönüşüğü konikle tek bir noktada, $E$'nin yönünde kesişir. Üç konik farklı noktaların üzerindedir, dolayısıyla ayrıktır. Diyagramın dört noktası vardır ve $E$'nin noktası öteki üçüne bağlıdır.
:::

::: solution exr:blw-compute
$x^b + 1$ polinomunun $b$ basit kökü vardır. Demek ki $k[x][y]$'de Eisenstein ölçütü gereğince $y^a - (x^b + 1)$ indirgenemezdir ve afin eğri pürüzsüzdür. $\lvert a - b \rvert \le 1$ ise projektif eğri sonsuzda da pürüzsüzdür. $b \ge a + 2$ ise biricik tekil nokta, denklemi $z^{b - a} = x^b + z^b$ olan $[0 : 1 : 0]$'dır. $a \ge b + 2$ ise denklemi $y^a = z^{a - b} + z^a$ olan $[1 : 0 : 0]$'dır. Program aşağıdaki sayıları bulur. $a = 1$ ya da $b = 1$ için cins $0$'dır.

| $a$ | $b = 2$ | $b = 3$ | $b = 4$ | $b = 5$ | $b = 6$ | $b = 7$ |
| --- | --- | --- | --- | --- | --- | --- |
| $2$ | $0$ | $1$ | $1$ | $2$ | $2$ | $3$ |
| $3$ | $1$ | $1$ | $3$ | $4$ | $4$ | $6$ |
| $4$ | $1$ | $3$ | $3$ | $6$ | $7$ | $9$ |
| $5$ | $2$ | $4$ | $6$ | $6$ | $10$ | $12$ |
| $6$ | $2$ | $4$ | $7$ | $10$ | $10$ | $15$ |
| $7$ | $3$ | $6$ | $9$ | $12$ | $15$ | $15$ |

*Formül.* $C$ pürüzsüz model olsun ve $e = \gcd(a, b)$, $a = ea'$, $b = eb'$ olsun. $x : C \to \mathbb{P}^1$ fonksiyonunun derecesi $a$'dır. $x^b + 1$'in bir kökünün üzerinde $a \operatorname{ord}_P y = e_P$'dir. Demek ki, dallanma indeksi $a$ olan tek bir nokta vardır. $k$'nin öteki noktalarının üzerinde $y$'nin $a$ farklı değeri vardır ve indeks $1$'dir. $P$, $\infty$'un üzerinde bir nokta olsun. O zaman $a \operatorname{ord}_P y = -be_P$'dir, dolayısıyla $a'$, $e_P$'yi böler ve $\infty$'un üzerinde en çok $e$ nokta vardır. $w = y^{a'}/x^{b'}$ fonksiyonu $w^e = 1 + x^{-b}$'yi sağlar, dolayısıyla $w(P)$ bir $e$. birim köktür. $\varepsilon^a = 1$ olan $y \mapsto \varepsilon y$ otomorfizmaları $w$'yi $\varepsilon^{a'}$ ile çarpar ve bunlar bütün $e$. birim köklerdir. Demek ki $e$ değerin hepsi ortaya çıkar. O hâlde $\infty$'un üzerinde, her birinin indeksi $a'$ olan, tam olarak $e$ nokta vardır. Riemann-Hurwitz formülü şunu verir:
$$ 2g - 2 = -2a + b(a - 1) + (a - e) , \qquad g = \frac{(a - 1)(b - 1) + 1 - \gcd(a, b)}{2} . $$
Bu, tabloyla uyuşur.
:::

::: solution exr:blw-lean
Birinci ifade değişmeli bir halkada bir özdeşliktir. İkincisinde, paydayı kaldırdıktan sonra iki denklem $x^2$ çarpanıyla birbirinden ayrılır.

```lean
import Mathlib.Tactic.LinearCombination
import Mathlib.Tactic.Ring

example {R : Type*} [CommRing R] (x s : R) :
    (x * s) ^ 2 - x ^ 3 - x ^ 2 = x ^ 2 * (s ^ 2 - x - 1) := by
  ring

example {k : Type*} [Field k] {x y : k} (hx : x ≠ 0) :
    y ^ 2 = x ^ 3 + x ^ 2 ↔ (y / x) ^ 2 = x + 1 := by
  rw [div_pow, div_eq_iff (pow_ne_zero 2 hx)]
  constructor <;> intro h <;> linear_combination h
```
:::
