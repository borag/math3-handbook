---
title: "Maliyetlerle Edmonds algoritması"
source: content/C7-combinatorial-optimization/05-weighted-matchings/05-wmat-blossom.md
source_hash: "a71f343b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Macar yöntemi fiyatlar tutar, yalnızca sıkı çiftlere bakar ve takıldığında fiyatları değiştirir. Çiçek algoritması herhangi bir çizgede artırıcı yollar arar ve uzunluğu tek sayı olan döngüleri büzer. Edmonds ikisini birleştirdi [@edmonds1965a]. Sıkı ayrıtlardan oluşan bir mükemmel eşlemeyi ve aynı anda çemberleri ve hendekleri arıyoruz.

## Algoritma ne bilir?

Bir *düğüm*, bir köşe ya da bir çiçektir. Bir $B$ *çiçeği*, ortak köşesi olmayan en az üç düğümden oluşan, düğüm sayısı tek olan bir döngüdür; döngüde komşu olan herhangi iki düğümün arasında $G$'nin sıkı bir ayrıtı vardır. Döngünün düğümlerinin kendileri de çiçek olabilir. $B$'deki bütün köşelerin kümesine $V(B)$ yazarız. Bu, tek sayıda tek sayının toplamı kadar köşedir, bu yüzden $\lvert V(B) \rvert$ tek sayıdır. Çiçeğin dual değişkeni $y_B = y_{V(B)}$, yani hendeğinin genişliğidir.

Her an her köşe tam olarak bir *en dıştaki* düğümdedir; bu, daha büyük bir çiçeğin parçası olmayan bir düğümdür. Algoritma, köşeleri en dıştaki düğümler olan küçük çizgeyle çalışır. Bu küçük çizgede bir $M$ eşlemesi tutar. Her an üç değişmez geçerlidir:

- (I1) $y$, @eq:wmat-dual kısıtlarını sağlar ve yalnızca o andaki çiçeklerin $S = V(B)$ kümeleri için $y_S > 0$'dır;
- (I2) her çiçeğin döngüsündeki ayrıtlar sıkıdır;
- (I3) $M$'nin ayrıtları sıkıdır.

Bir çiçeğin içindeki ayrıtlardan hangilerinin eşlemede olduğuna henüz karar vermiyoruz. Bu karar çiçek açıldığında verilir. Eşlemenin $B$'deki ayrıtının, döngünün $B_1$ düğümünde bittiğini varsayın. Döngünün öbür düğümleri çift sayıdadır ve bir sıra hâlinde dururlar. Bu yüzden ikinciyi üçüncüyle, dördüncüyü beşinciyle ve bu biçimde devam ederek döngünün ayrıtlarıyla eşleriz. Sonra aynısını, ardından açılan her çiçeğin içinde yaparız. Dışarıdan gelen bir ayrıt $B$'nin herhangi bir köşesinde bitebilir ve geri kalanı eşlemenin her zaman bir yolu vardır.

Başlangıçta çiçek yoktur, $M$ boştur ve bütün $y_v$'ler en küçük maliyetin yarısına eşittir. Demek ki (I1) geçerlidir ve en az bir ayrıt sıkıdır.

## Dual çözümün değişmesi

Bir evre, en dıştaki bütün serbest düğümlerden ağaçlar büyütür. Ağaçların bütün ayrıtları sıkıdır. Kısım 5.3'teki gibi ağaçların düğümleri dış ya da içtir, kökler dıştır ve her iç düğümün tam olarak bir çocuğu, yani eşi vardır. Hiçbir ağaçta olmayan bir düğüme *ağaçsız* deriz.

Hiçbir sıkı ayrıt işe yaramadığında bir $\varepsilon \ge 0$ sayısı alırız ve en dıştaki düğümlerin değişkenlerini değiştiririz: her dış düğüm için $+\varepsilon$, her iç düğüm için $-\varepsilon$. Tek bir $v$ köşesi için bu, $y_v$ değişkenidir; bir $B$ çiçeği için $y_B$'dir. Çiçeklerin içindeki bütün değişkenler olduğu gibi kalır. @fig:wmat-dual-change içindeki resme bakın.

::: figure fig:wmat-dual-change {fig=c7-wmat-dual-change width=0.95}
Değişimin işaretleriyle iki ağaç. Dış düğümler dolu, iç düğümler beyazdır, kalın ayrıtlar eşlemededir ve büyük düğüm bir iç çiçektir. Kesikli ayrıtlar $\varepsilon$'u sınırlayabilir: 1 numaralı ayrıt ağaçların dışındaki bir düğüme gider, 2 numaralı ayrıt iki dış düğümün arasındadır. Üçüncü sınır, iç çiçeğin hendeğinin genişliğidir.
:::

Bir ayrıtın gevşekliğine ne olur? Uçları aynı en dıştaki düğümdeyse hiçbir şey değişmez. Değilse ayrıt, en dıştaki iki düğümün de değişkenleri için öder. Gevşekliğin değişimi şu tablodadır.

| ayrıtın uçları | dış | iç | ağaçsız |
| --- | --- | --- | --- |
| dış | $-2\varepsilon$ | 0 | $-\varepsilon$ |
| iç | 0 | $+2\varepsilon$ | $+\varepsilon$ |
| ağaçsız | $-\varepsilon$ | $+\varepsilon$ | 0 |

Ağaçların ayrıtları dış düğümlerle iç düğümleri birleştirir, bu yüzden sıkı kalırlar. $M$'nin ağaçların dışındaki ayrıtları değişmez. Demek ki (I2) ve (I3) korunur. (I1) için üç sınıra ihtiyacımız var:

1. $\varepsilon \le$ bir dış düğümle ağaçsız bir düğüm arasındaki her ayrıtın gevşekliği;
2. $\varepsilon \le$ farklı iki dış düğüm arasındaki her ayrıtın gevşekliğinin yarısı;
3. her $B$ iç çiçeği için $\varepsilon \le y_B$, çünkü bir hendeğin genişliği negatif değildir.

Tek köşeler bir sınır vermez, çünkü $y_v$ serbesttir. İzin verilen en büyük $\varepsilon$'u alırız. Bu 0 olabilir. O zaman sınırlardan birine ulaşılır ve yeni bir şey mümkün olur.

## Dört olay

*Büyütme.* Bir dış düğümle ağaçsız bir $X$ düğümü arasındaki bir ayrıt sıkıdır. O zaman $X$ iç, eşi de dış düğüm olur. Bu eş vardır, çünkü serbest düğümler köktür.

*Büzme.* Aynı ağacın iki dış düğümü arasındaki bir ayrıt sıkıdır. Köke giden iki yolla birlikte, uzunluğu tek sayı olan bir döngüyü kapatır. Bu döngü en dıştaki yeni bir düğüm, $y_B = 0$ olan bir çiçek olur. Bu bir dış düğümdür ve iki yolun buluştuğu düğümün yerini alır.

*Artırma.* İki ağacın dış düğümleri arasındaki bir ayrıt sıkıdır. O zaman köklere giden iki yol ve bu ayrıt, küçük çizgede bir artırıcı yol oluşturur. Onun boyunca ayrıtları değiştiririz ve evre biter. Çiçekler hendekleriyle birlikte kalır, bütün etiketler ise silinir.

*Açma.* Bir $B$ iç çiçeği için $y_B = 0$'dır. Hendeğinde su kalmamıştır ve onu açarız. @fig:wmat-expand bunun nasıl yapıldığını gösteriyor. Ebeveyne giden ayrıt döngünün bir $p$ düğümünde, eşlemenin ayrıtı ise bir $q$ düğümünde biter. Döngünün öbür düğümleri yukarıda anlatıldığı gibi eşlenir. Döngü boyunca $p$'den $q$'ya giden iki yoldan birinin ayrıt sayısı çifttir. Bu yol ağaçta kalır ve düğümleri iç, dış, iç diye, kendisi de iç olan $q$'ya kadar sürer. Öbür yoldaki düğümler ağaçtan ayrılır. Bunlar ağaçsızdır ve ikişer ikişer eşlenmiştir.

::: figure fig:wmat-expand {fig=c7-wmat-expand width=0.95}
Beş düğümlü bir iç çiçek, açılmadan önce ve açıldıktan sonra. Ebeveyn ayrıtı $p$'den girer, eşlemenin ayrıtı $q$'dan çıkar. Dış düğümler dolu, iç düğümler beyazdır; kenarı kesikli iki gri düğüm, eşlenmiş bir çift olarak ağaçtan ayrılır.
:::

Macar yönteminde çiçek yoktur, bu yüzden böyle bir olay da yoktur.

::: algorithm alg:wmat-weighted-blossom (En ucuz mükemmel eşleme) {lean="none: checked by the Go tests"}
1. her köşe için $y_v = \frac12 \min_e c_e$, hiç ayrıt yoksa 0 koyun; çiçeksiz ve $M = \emptyset$ ile başlayın
2. en dıştaki bir düğüm serbest olduğu sürece: bir evre başlatın; en dıştaki her serbest düğüm bir ağacın köküdür ve dıştır, bütün öbür düğümler ağaçsızdır
3. $\quad$ üç sınırla en büyük $\varepsilon$'u bulun; hiçbir sınır yoksa bütün iç düğümlerin $A$ kümesini döndürün: mükemmel eşleme yoktur
4. $\quad$ her dış düğümde $\varepsilon$ ekleyin, her iç düğümde $\varepsilon$ çıkarın
5. $\quad$ sınır 1'e bir ayrıtla ulaşılırsa: büyütün ve 3. adıma gidin
6. $\quad$ sınır 2'ye aynı ağacın içindeki bir ayrıtla ulaşılırsa: büzün ve 3. adıma gidin
7. $\quad$ sınır 3'e bir iç çiçekle ulaşılırsa: onu açın ve 3. adıma gidin
8. $\quad$ değilse sınır 2'ye iki ağaç arasındaki bir ayrıtla ulaşılmıştır: artırın ve 2. adıma gidin
9. bütün çiçekleri, dıştakilerden başlayarak açın ve her döngünün düğümlerini eşleyin; eşlemeyi ve $y$'yi döndürün
:::

Buna **ağırlıklı çiçek algoritması** (weighted blossom algorithm) denir. İki sınıra aynı anda ulaşılırsa herhangi birini alın. Öbürü hâlâ varsa bir sonraki turda $\varepsilon = 0$ ile gelir. Bir dış düğümle bir iç düğüm arasındaki sıkı bir ayrıta hiçbir zaman ihtiyaç yoktur.

## Elle bir çalıştırma

::: example ex:wmat-net (Gelip giden bir çiçek)
Bir $a, b, c$ üçgeni ve her köşesinden bir ayrıt daha alın: $ad$, $be$, $cf$. Maliyetler şunlardır:
$$ c_{ab} = 3, \quad c_{ac} = 2, \quad c_{bc} = 1, \quad c_{ad} = 7, \quad c_{be} = 4, \quad c_{cf} = 6 . $$
Çizgeyi çizin ve tabloyu kalemle izleyin. Başlangıçta her $y_v$ değişkeni $1/2$'dir. Her satır, değişkenleri değişimden sonraki hâliyle gösterir.

| evre | $\varepsilon$ | olay | $y_a$ | $y_b$ | $y_c$ | $y_B$ | $y_d$ | $y_e$ | $y_f$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0 | $bc$ ile artırma | 1/2 | 1/2 | 1/2 | | 1/2 | 1/2 | 1/2 |
| 2 | 1 | $ac$ üzerinden büyütme | 3/2 | 1/2 | 1/2 | | 3/2 | 3/2 | 3/2 |
| 2 | 1/2 | $ab$ ile büzme | 2 | 1 | 0 | 0 | 2 | 2 | 2 |
| 2 | 1/2 | $be$ ile artırma | 2 | 1 | 0 | 1/2 | 5/2 | 5/2 | 5/2 |
| 3 | 2 | $ad$ üzerinden büyütme | 2 | 1 | 0 | 1/2 | 9/2 | 5/2 | 9/2 |
| 3 | 1/2 | $B$'yi açma | 2 | 1 | 0 | 0 | 5 | 3 | 5 |
| 3 | 1/2 | $cf$ ile artırma | 3/2 | 1/2 | 1/2 | | 11/2 | 7/2 | 11/2 |

Evre 2'de $a, d, e, f$ köşeleri serbesttir. İlk turdan sonra $c$ iç, $b$ dış köşedir. $ab$ ayrıtı üçgeni kapatır ve $B = \{a, b, c\}$ bir dış düğümdür. Sonra $be$, $B$ ile $e$ kökü arasında sıkı olur. Şimdi $B$, $be$ ile eşlenmiştir ve bu yüzden içeride $a$ ile $c$ eştir.

Evre 3'te yalnızca $d$ ve $f$ serbesttir. $ad$ ayrıtı $B$'yi iç, $e$'yi dış düğüm yapar. $B$'nin hendeğinin genişliği $1/2$'dir ve bir sonraki değişim onu tüketir. Ebeveyn ayrıtı $p = a$'da, eşlemenin ayrıtı $q = b$'de biter. Ayrıt sayısı çift olan yol $a, c, b$'dir. Demek ki $a$ iç, $c$ dış, $b$ iç düğümdür. Şimdi $c$ dıştır ve $cf$ sıkı olabilir. $f, c, a, d$ yolu, maliyeti 17 olan $ad$, $be$, $cf$ eşlemesini verir. Son satırdaki değişkenlerin toplamı da 17'dir.
:::

Bu çizgenin yalnızca bir mükemmel eşlemesi vardır, çünkü $d$, $e$ ve $f$'nin her birinin bir komşusu vardır. Ama algoritma çiçeği açmak zorundadır, çünkü $B$ iç düğümü, $cf$ için gereken $c$ köşesini gizler.

::: pitfall pit:wmat-inner-vertices (Hangi değişkenler değişir?)
$B$ bir iç çiçek olsun. O zaman $y_B$, $\varepsilon$ kadar azalır ve $B$'deki köşelerin $y_v$ değişkenleri *değişmez*. Onları da değiştirirseniz $B$'nin döngüsündeki ayrıtlar artık sıkı olmaz ve $B$'yi sonra açamazsınız.
:::

::: check chk:wmat-blossom
1. Örnekte sonda hangi ayrıtlar sıkıdır? Dual çözüm tek optimal çözüm müdür?
2. Sınır 2'de neden yarım çarpanı vardır da sınır 1'de yoktur?
3. Beş düğümlü bir çiçek açılıyor ve $p = q$. Hangi düğümler ağaçta kalır?
4. $y_B = 0$ olan bir dış çiçek hemen açılabilir mi? Örnekte ne ters giderdi?
:::
