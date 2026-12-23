---
title: Bir deseni tanımak
source: content/G2-classical-geometry/04-wallpaper-groups/06-wpg-recognize.md
source_hash: "d1314bcd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir duvardaki desen verildiğinde, onun grubu on yedi gruptan hangisidir? @thm:wpg-seventeen teoreminin ispatı, bakarak cevaplayabileceğimiz bir dizi soru verir: bir dönmenin en büyük mertebesi, aynaların olup olmadığı ve kayan yansıma eksenleriyle dönme merkezlerinin nerede durduğu. Bunları @fig:wpg-flowchart içindeki resimde bir şema olarak düzenliyoruz. Sonra her grup için ikinci bir adla tanışıyoruz. Bu ad, desenin parçalara nasıl kesilebileceğini de söyler.

::: figure fig:wpg-flowchart {fig=g2-wpg-flowchart width=1}
Bir duvar kâğıdı deseninin grubunu adlandıran şema. Bir dönmenin en büyük mertebesi $n$ ile başlayın ve en çok üç soruyu cevaplayın. Her yaprak, uluslararası adı ve orbifold imzasını verir.
:::

@fig:wpg-flowchart içindeki her sorunun cevabı, @thm:wpg-seventeen teoreminin ispatındaki gibi, afin denk gruplar için aynıdır ve yapraklar on yedi satırdır. Yani şema doğrudur. Onu kullanmak için önce dönme merkezlerini arayın. $n$ mertebeli bir dönmenin merkezi, bir motifin $n$ kopyasının o noktanın çevresinde döndürülmüş olarak buluştuğu noktadır. Ayna, desenin iki yanında ters çevrilmiş olarak aynı göründüğü bir doğrudur. Kayma ekseni ise desenin yalnızca bir kaydırmadan sonra aynı göründüğü bir doğrudur.

::: example ex:wpg-chessboard-chart (Satranç tahtası)
@ex:wpg-chessboard içindeki karoları alın. Satranç tahtasında karelerin merkezleri çevresinde çeyrek dönüşler vardır. Köşeler çevresinde yalnızca yarım dönüşler vardır, çünkü bir köşe çevresindeki çeyrek dönüş renklerin yerini değiştirir. Yani $n = 4$. Karelerin merkezlerinden geçen ve kenarlara ya da köşegenlere paralel olan doğrular aynadır. Kenar doğruları değildir, çünkü onlara göre yansıma renklerin yerini değiştirir. Çeyrek dönüşlerin her merkezi bir ayna üzerindedir ve şema p4m verir. @fig:wpg-opening içindeki resimle karşılaştırın: orada çeyrek dönüşlerin merkezleri hiçbir ayna üzerinde değildir ve şema p4g verir.
:::

Şimdi bir deseni en küçük parçalarına keselim.

::: definition def:wpg-fundamental-domain (Temel bölge) {lean="none: Mathlib has fundamental domains for a measure, but not domains bounded by finitely many arcs"}
Sonlu sayıda yayla sınırlanmış kapalı bir $D$ kümesi için $g \in G$ olmak üzere $g(D)$ kümeleri düzlemi örtüyorsa, $D$'ye $G$ duvar kâğıdı grubunun bir **temel bölge**si (fundamental domain) denir. Ayrıca $g \ne g'$ için $g(D)$ ile $g'(D)$ kümelerinin içleri ayrık olmalıdır.
:::

Hücre, yalnızca ötelemelerden oluşan bir grubun, yani p1 grubunun temel bölgesidir. Satranç tahtası için temel bölge, köşeleri $(1/2, 1/2)$, $(3/2, 1/2)$ ve $(1, 1)$ olan üçgendir: komşu iki karenin merkezleri ve ikisinin paylaştığı bir köşe. Kenarları üç ayna üzerindedir. @fig:wpg-domains içindeki resim dört örnek daha gösteriyor.

::: figure fig:wpg-domains {fig=g2-wpg-domains width=1}
p1, p2, p4m ve p6m gruplarının gölgeli temel bölgeleri. Alanları, bir hücrenin alanının $1$, $2$, $8$ ve $12$'ye bölünmesiyle bulunur.
:::

::: proposition prop:wpg-domain-area (Bir temel bölgenin alanı) {lean="none: the statement uses fundamental domains bounded by finitely many arcs, which this library has not defined yet"}
$D$, bir $G$ duvar kâğıdı grubunun temel bölgesi olsun. O zaman $D$'nin alanı, $\Lambda$'nın alanının $\lvert G_0 \rvert$'a bölünmesine eşittir.
:::

::: proof
$k = \lvert G_0 \rvert$ olsun ve $g_1, \ldots, g_k$, $G_0$'ın her matrisi için bir tane olmak üzere $G$'nin elemanları olsun. $G$'nin her elemanı, tek bir $i$ ve tek bir $\tau \in T$ için $\tau g_i$ biçimindedir. Bu yüzden $g_i(D)$ kümelerinin birleşimi olan $D'$'nin alanı, $D$'nin alanının $k$ katıdır ve $D'$'nin $T$ altındaki görüntüleri düzlemi, içleri ayrık olacak biçimde örter. $D'$'yi $\Lambda$ hücrelerinin ızgarasının doğruları boyunca kesin ve her parçayı, $\Lambda$'nın bir vektörüyle $O$ noktasındaki $Q$ hücresine taşıyın. Taşınan parçalar $Q$'yu örter, çünkü $D'$'nin görüntüleri düzlemi örter. Birbirleriyle çakışmazlar, çünkü görüntülerin içleri ayrıktır. Yani $D'$'nin alanı $Q$'nun alanına eşittir.
:::

Bir temel bölgenin çokgen olmayabilir. @fig:wpg-tiling, p3 grubunun temel bölgesi olan eşkenar dörtgenden başlar, bir kenarını büker ve $O$ çevresindeki dönmenin o kenarın üzerine götürdüğü kenarı aynı biçimde büker. Diğer iki kenar için de aynısını yapar. Sonuç yine bir temel bölgedir ve kopyaları düzlemi döşer. Escher'in döşemelerinin yöntemi budur.

::: figure fig:wpg-tiling {fig=g2-wpg-tiling width=0.95}
p3 için bir karo. (a) $OC_1C_2C_1'$ eşkenar dörtgeni bir temel bölgedir. $OC_1$ kenarı $f$ eğrisine bükülür ve $O$ çevresindeki $120^\circ$'lik dönme $f$'yi $OC_1'$ kenarı üzerine kopyalar. $C_2C_1'$ kenarı $g$'ye bükülür ve $C_2$ çevresindeki dönme $g$'yi $C_2C_1$ üzerine kopyalar. (b) Karonun kopyaları düzlemi doldurur. Her renk, nokta grubunun bir matrisine aittir.
:::

Kenarları grup tarafından yapıştırılmış bir temel bölge, bazı özel noktaları olan bir yüzeydir. Conway bu yüzeyi kısa bir sözcükle anlatır [@conway2008].

::: definition def:wpg-orbifold-signature (Orbifold imzası) {lean="none: the definition uses classes of rotation centres and of mirror lines, which this library has not defined yet"}
Bir duvar kâğıdı grubunun **orbifold imzası** (orbifold signature), şu parçalardan bu sırayla oluşan bir sözcüktür. Bir ayna üzerinde olmayan dönme merkezlerinin her sınıfı için dönmenin mertebesi. Sonra, bir parçayı sınırlayan aynaların her sınıfı için bir yıldız $*$ ve ardından, o doğru üzerinde aynaların buluştuğu noktalardaki dönmelerin mertebeleri. Sonra, bir aynayı kesmeden bölgeyi ters çeviren kayan yansımaların her sınıfı için bir çarpı $\times$; ya da hiç dönme, ayna ve kayan yansıma yoksa $\mathrm{o}$. İki nokta ya da iki doğru, grubun bir elemanı birini diğerine gönderiyorsa aynı sınıftadır.
:::

@fig:wpg-seventeen-a içindeki gruplar için imzalar şunlardır: o (p1), 2222 (p2), ${*}{*}$ (pm), $\times\times$ (pg), ${*}\times$ (cm), ${*}2222$ (pmm), $22{*}$ (pmg), $22\times$ (pgg), $2{*}22$ (cmm). Mertebesi en az $3$ olan dönmeleri olanlar için imzalar 442 (p4), ${*}442$ (p4m), $4{*}2$ (p4g), 333 (p3), ${*}333$ (p3m1), $3{*}3$ (p31m), 632 (p6) ve ${*}632$ (p6m) olur. p4g için çeyrek dönüşler bir ayna üzerinde değildir ve bu 4'ü verir. Yarım dönüşler aynaların köşelerinde durur ve bu ${*}2$'yi verir.

::: theorem thm:wpg-cost (Bir imzanın bedeli) {lean="none: the statement uses orbifold signatures, which this library has not defined yet"}
Bir imzanın her parçasına bir bedel verin: $\mathrm{o}$ için $2$, $*$ ve $\times$ için $1$, ilk yıldızdan önceki bir $n$ rakamı için $(n - 1)/n$ ve ilk yıldızdan sonraki bir $n$ rakamı için $(n - 1)/(2n)$. O zaman her duvar kâğıdı grubunun imzasının toplam bedeli $2$'dir. Tersine, bedeli $2$ olan bu türden her sözcük bir duvar kâğıdı grubunun imzasıdır.
:::

Bu teoremi burada ispatlamıyoruz. Teorem, yüzeyin Euler karakteristiğinden gelir ve ispatı [@conway2008] içindedir. Listede kontrol edelim: p4g için $\frac{3}{4} + 1 + \frac{1}{4} = 2$, p6 için $\frac{5}{6} + \frac{2}{3} + \frac{1}{2} = 2$.

::: pitfall pit:wpg-domain-cell
Kafesin bir hücresi yalnızca p1 için temel bölgedir. Başka her grup için hücre $\lvert G_0 \rvert$ temel bölge içerir. Kafesi bulmak için bir hücredeki motif kopyalarını saymayın: bir kopyanın ötelenmişleri olan kopyaları sayın.
:::

::: check chk:wpg-recognize
1. Bir desenin $3$ mertebeli dönmeleri var ve ayna yok ama kayan yansıma eksenleri var. Bu mümkün mü?
2. $\Lambda_6$ kafesli p6m grubunun bir temel bölgesinin alanı nedir?
3. @thm:wpg-cost teoremini $2{*}22$ için kontrol edin.
:::
