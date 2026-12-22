---
title: Çokgensel bölgeler ve alan aksiyomları
source: content/S16-euclidean-geometry/10-area-of-polygons/01-ara-axioms.md
source_hash: "945a444c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kitapta bir üçgen, üç doğru parçasıdır. Alanı, doğru parçalarının çevrelediği düzlem parçasına aittir. Bu yüzden önce o parçaya ad veririz. Bir nokta, şu üç koşul sağlandığında $ABC$ üçgeninin içindedir. Nokta $BC$ doğrusunun $A$'nın bulunduğu tarafında, $CA$ doğrusunun $B$'nin bulunduğu tarafında ve $AB$ doğrusunun $C$'nin bulunduğu tarafında yer alır (Aksiyom 3, @def:prf-axiom-plane). Üçgen ve içindeki noktalar birlikte $ABC$ *üçgensel bölgesini* oluşturur.

::: definition def:ara-polygonal-region (Çokgensel bölge)
Sonlu sayıda üçgensel bölgeye, bu bölgelerden herhangi ikisi en çok ortak bir köşede ya da ortak bir kenarın bir parçasında kesişecek biçimde kesilebilen şekle **çokgensel bölge** denir. İki bölgenin içinde birlikte bulunan hiçbir nokta yoksa bu bölgeler *çakışmaz*. Kenarlarındaki noktaları paylaşabilirler.
:::

Dışbükey bir çokgenin bölgesi çokgensel bir bölgedir: bir köşeden çıkan köşegenler onu üçgenlere böler, @thm:pll-polygon-sum ispatındaki gibi. @fig:ara-regions, girintili bir bölgeyi iki yolla üçgenlere kesilmiş olarak gösteriyor. @fig:ara-opening içindeki L çokgensel bir bölgedir. Yalnızca bir köşede değen iki kareden oluşan şekil de öyledir. Bir daire çokgensel bölge değildir, çünkü sonlu sayıda üçgen onu tam olarak dolduramaz.

::: figure fig:ara-regions {fig=s16-ara-regions width=0.7}
Bir çokgensel bölge, iki yolla üçgenlere kesilmiş. (a) Beş üçgen. (b) Dört üçgen. Alan aksiyomları, hangi kesimi kullanırsak kullanalım bölge için tek bir sayı verir.
:::

## Aksiyomlar

$R$ bölgesinin alanını $\operatorname{area}(R)$ ile, bir üçgenin ya da çokgenin bölgesinin alanını $\operatorname{area}(ABC)$ veya $\operatorname{area}(ABCD)$ ile yazarız.

::: definition def:ara-axiom-area (Aksiyom 7: alan)
Her $R$ çokgensel bölgesine, bölgenin alanı olan bir $\operatorname{area}(R)$ sayısı karşılık gelir ve bu sayının şu özellikleri vardır.

(a) $\operatorname{area}(R) \ge 0$.

(b) $\triangle ABC \cong \triangle DEF$ ise $\operatorname{area}(ABC) = \operatorname{area}(DEF)$.

(c) $R$, çakışmayan iki çokgensel bölgeden, $R_1$ ve $R_2$'den oluşuyorsa $\operatorname{area}(R) = \operatorname{area}(R_1) + \operatorname{area}(R_2)$.

(d) Kenarları $a$ ve $b$ olan bir dikdörtgenin bölgesinin alanı $ab$'dir.
:::

\(d) özelliği $a = b = 1$ için birim karenin alanının 1 olduğunu söyler. Aksiyom 2'deki cetvel santimetreyle ölçüyorsa birim kare bir santimetrekaredir ve alanlar cm² olarak çıkar. (c) özelliği hemen istenen sayıda parçaya genişler: parçaları birer birer ayırın. (b) özelliği yalnızca üçgenlerden söz eder. Eş iki çokgenin alanları da eşittir, çünkü aynı üçgenlere kesim ikisi için de işe yarar ve karşılıklı üçgenler eştir.

Aksiyomu dikkatle okuyun. Bir bölgenin alanının nasıl bulunacağını söylemez. Her bölgenin bir alanı, yani tek bir sayısı olduğunu ve dört kuralın geçerli olduğunu söyler. Bu yüzden @fig:ara-regions içindeki (a) ve (b) aynı toplamı vermelidir. Bu bir tehlike midir? Bir bölgenin iki kesimi iki farklı toplam verebilir mi, öyle ki böyle bir sayı hiç olmasın? @sec:ara-polygons içindeki @rem:ara-safe bu soruya döner.

::: example ex:ara-l-shape (Açılıştaki L)
@fig:ara-opening (a) içindeki L, çakışmayan iki parçadan oluşur: kenarları 2 ve 1 olan bir dikdörtgen ve bir birim kare. (d) ve (c) ile alanı $2 \cdot 1 + 1 = 3$ olur. (b) içindeki karenin alanı (d) ile $\sqrt3 \cdot \sqrt3 = 3$'tür. Aksiyom, açılıştaki ilk soruyu cevaplar: kenarı $\sqrt3$ olan karenin alanı 3'tür, çünkü Aksiyom 7 (d) öyle der.
:::

::: proposition prop:ara-parts (Bir parçanın alanı bütününkinden büyük değildir)
Bir $S$ çokgensel bölgesi, çakışmayan $R$ ve $T$ çokgensel bölgelerinden oluşuyorsa $\operatorname{area}(R) \le \operatorname{area}(S)$ olur ve $\operatorname{area}(T) = \operatorname{area}(S) - \operatorname{area}(R)$ olur.
:::

::: proof
\(c) ile $\operatorname{area}(S) = \operatorname{area}(R) + \operatorname{area}(T)$ olur ve (a) ile $\operatorname{area}(T) \ge 0$ olur.
:::

## Dikdörtgen neden bir aksiyomdur

::: remark rem:ara-rectangle-axiom ((d) özelliğini ispatlayabilir miydik?)
(a), (b) ve (c) özelliklerini koruyalım ve (d) yerine, birim karenin alanının 1 olduğunu söyleyen daha zayıf kuralı koyalım. Ne kadar ilerleriz? Kenarı 1 olan kareler eştir, bu yüzden alanları eşittir (her birini eş iki üçgene kesin). Kenarları 3 ve 2 olan bir dikdörtgen, @fig:ara-rectangle (a) içindeki gibi 6 birim kareden oluşur, bu yüzden alanı 6'dır. Aynısı bütün doğal sayılar için işe yarar. Sonra birim kare, kenarı $\tfrac1q$ olan $q^2$ küçük kareden oluşur, bu yüzden her birinin alanı $\tfrac1{q^2}$'dir. Kenarları $\tfrac pq$ ve $\tfrac rq$ olan bir dikdörtgen $pr$ küçük kareden oluşur, bu yüzden alanı $\tfrac{pr}{q^2} = \tfrac pq \cdot \tfrac rq$'dir (@fig:ara-rectangle (b)). İki kesir her zaman ortak paydayla yazılabilir, bu yüzden iki kenar da kesir olduğunda (d) geçerlidir.

$\sqrt2$ gibi bir kenar için sayma yöntemi çöker. Kenarları $\sqrt2$ ve $1$ olan $R$ dikdörtgenini alın. $R$, kenarları $1.41$ ve $1$ olan bir dikdörtgeni içerir ve kenarları $1.42$ ve $1$ olan bir dikdörtgenin parçasıdır. @prop:ara-parts ile $1.41 \le \operatorname{area}(R) \le 1.42$ olur. $\sqrt2$'nin daha çok ondalık basamağıyla sınırlar yaklaşır ve hepsinin arasındaki tek sayı $\sqrt2$'dir. Yani (d) burada da geçerlidir, ama ispat bu sıkıştırmaya, bir limite ve arkasındaki gerçek sayılara ihtiyaç duyar. Öklid de oranlarla aynı sorunla karşılaştı, @rem:smr-not-fractions bunu anlatmıştı. Biz (d) özelliğini aksiyom olarak alırız ve emeği geometriye harcarız. @exr:ara-fractions, kesirler için adımları yazmanızı ister.
:::

::: figure fig:ara-rectangle {fig=s16-ara-rectangle width=0.62}
(a) Kenarları 3 ve 2 olan bir dikdörtgen 6 birim kareden oluşur. (b) Birim kare, kenarı $\tfrac13$ olan 9 kareden oluşur. Kenarları $\tfrac23$ ve $\tfrac13$ olan boyalı dikdörtgen bunlardan 2'sinden oluşur, bu yüzden alanı $\tfrac29$'dir.
:::

::: pitfall pit:ara-perimeter (Eşit çevre uzunlukları, farklı alanlar)
Sık yapılan bir hata, çevre uzunlukları eşit olan şekillerin alanlarının da eşit olduğunu düşünmektir. Kenarları 9 cm ve 1 cm olan bir dikdörtgenin ve kenarı 5 cm olan bir karenin çevre uzunluğu 20 cm'dir. Alanları 9 cm² ve 25 cm²'dir. Parçaları kesip taşımak alanı korur ama çevre uzunluğunu istenen miktarda değiştirebilir.
:::

::: check chk:ara-axioms
1. Bir bölge, kenarı 4 cm olan bir kareden ve kenarları 4 cm ile 3 cm olan, bir kenarı ortak bir dikdörtgenden oluşuyor. Alanını Aksiyom 7'nin hangi özellikleri verir ve alan kaçtır?
2. Yalnızca bir köşeyi paylaşan iki üçgenden oluşan şekil çokgensel bir bölge midir?
3. Aksiyom 7 (b) neden bütün çokgenlerden değil yalnızca üçgenlerden söz eder?
:::
