---
title: Çizge olarak modelleyin
source: content/D11-olympiad-combinatorics/09-olympiad-graphs/01-ogr-models.md
source_hash: "ce36d944"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çizgeler hakkındaki bir olimpiyat problemi nadiren “çizge” der. Birbirini tanıyan insanlardan, uçuşları olan şehirlerden, karşılaşan oyunculardan ya da üyeleri ortak olan komitelerden söz eder. İlk adım bir seçimdir: hangi nesneler köşe olacak ve hangi bağıntı ayrıtları verecek. İyi bir seçim problemi dereceler, yollar ya da döngüler hakkında bir soruya dönüştürür ve D1'de bunlar için araçlar vardır. Kötü bir seçim yapıyı gizler. Bu kısım bu adımı dört problem üzerinde gösteriyor.

## Köşeler, ayrıtlar ve dereceler

Bir [[simple-graph|çizge]], bir köşe kümesine ve bir ayrıt kümesine sahiptir ve her ayrıt iki farklı köşeyi birleştirir. Bir $v$ köşesinin [[vertex-degree|derecesi]] $\deg(v)$, $v$ köşesindeki ayrıtların sayısıdır. El sıkışma lemması (@thm:handshake), bir köşeden ve o köşedeki bir ayrıttan oluşan ikilileri iki yoldan sayar:
$$ \sum_{v} \deg(v) = 2e , $$ {#eq:ogr-handshake}
Burada $e$ ayrıt sayısıdır. Demek ki derecelerin toplamı çifttir ve derecesi tek sayı olan köşelerin sayısı çift sayıdır (@thm:odd-degree-even). Bu parite çoğu zaman çözümün tamamıdır.

::: example ex:ogr-nine-people (Dokuz kişi, her birinin üç arkadaşı)
Bir partideki dokuz kişinin her biri, diğerlerinden tam olarak üçünü tanıyabilir mi? Kişileri köşe alın ve birbirini tanıyan iki kişiyi birleştirin. Her derece 3 olurdu ve derecelerin toplamı $9 \cdot 3 = 27$ olurdu. Bu toplam tek sayıdır, bu yüzden @eq:ogr-handshake bunu olanaksız kılar. Dokuz kişinin her biri diğerlerinden tam olarak dördünü tanıyabilir: onları yuvarlak bir masaya oturtun ve her kişi iki yanındaki ikişer kişiyi tanısın.
:::

Köşelerin insanlar olması gerekmez. Bazen insanlar ayrıtlardır.

::: example ex:ogr-committees (Bir ortak üyesi olan komiteler)
Bir kulübün beş komitesi var. Herhangi iki komitenin tam olarak bir ortak üyesi var ve her üye tam olarak iki komitede yer alıyor. Kulübün kaç üyesi var? Komiteleri köşe alın ve her üye için, o üyenin iki komitesi arasında bir ayrıt çizin. İki komite tam olarak bir üyeyi paylaştığı için herhangi iki köşe tam olarak bir ayrıtla birleşir. Çizge [[complete-graph|tam çizge]] $K_5$'tir ve kulübün $\binom{5}{2} = 10$ üyesi vardır. Her komitenin $\deg(v) = 4$ üyesi vardır. $k$ komite için aynı model $\binom{k}{2}$ üye ve her komitede $k - 1$ üye verir.
:::

Üyeler köşe alınırsa ikinci koşul yalnızca her üyenin beş kümeden ikisinde bulunduğunu söyler ve sayım daha zor görülür. Komitelerin köşe olduğu modelde ise problemin her koşulu çizgenin bir özelliğidir.

## Dört at

Sıradaki bulmaca birkaç yüzyıllıktır. Hamleleri tahtada karışık görünür ve bir çizge onları çözer.

::: example ex:ogr-knights (Küçük bir tahtada dört at)
Üç çarpı üç hücrelik bir tahtada iki beyaz at üst köşelerde, iki siyah at alt köşelerde duruyor; @fig:ogr-model içindeki sol resimde görüldüğü gibi. Bir hamle, bir atı at hareketiyle boş bir hücreye götürür. Beyaz atlarla siyah atların yerlerini değiştirmek için kaç hamle gerekir?
:::

Dokuz hücreyi köşe alın ve at hareketi kadar uzaklıktaki iki hücreyi birleştirin. Merkez hücredeki $(1, 1)$ bir atın tahtada kalan hiçbir hamlesi yoktur, yani merkez ayrıtsız bir köşedir. Sekiz dış hücrenin her birinin tam olarak iki at hamlesi vardır ve hamleler tek bir döngü oluşturur:
$$ (0, 0) \to (1, 2) \to (2, 0) \to (0, 1) \to (2, 2) \to (1, 0) \to (0, 2) \to (2, 1) \to (0, 0) . $$
@fig:ogr-model içindeki sağ taraf bu döngüyü düzgün bir sekizgen olarak çiziyor. Hücreleri bu sırayla $0, 1, \dots, 7$ diye numaralayın. Siyah atlar $0$ ve $2$'de, beyaz atlar $4$ ve $6$'da durur.

::: figure fig:ogr-model {fig=d11-ogr-model}
Solda: beyaz atların (içi boş) üst köşelerde, siyah atların (içi dolu) alt köşelerde durduğu tahta. Çizgiler, at hareketi kadar uzaktaki hücrelerin merkezlerini birleştirir. Sağda: aynı çizge, sekiz hücrelik bir döngü olarak çizilmiş. Atlar birer hücre arayla, siyah, siyah, beyaz, beyaz sırasıyla durur.
:::

Döngüde bir hamle, bir atı komşu bir hücreye götürür ve yalnızca o hücre boşsa mümkündür. Bu yüzden iki at birbirini hiçbir zaman geçemez ve dört atın döngü etrafındaki sırası hiç değişmez. Atlara $0, 2, 4, 6$ hücrelerinde duran $k_1, k_2, k_3, k_4$ deyin. Sonda siyah atlar $k_1$ ve $k_2$, $4$ ve $6$ hücrelerinde durur. Döngü etrafındaki sıra $k_1, k_2, k_3, k_4$ olarak kalır, bu yüzden $k_1$, $4$'te, $k_2$, $6$'da, $k_3$, $0$'da ve $k_4$, $2$'de biter. Her at döngü boyunca dört hücre gider; bu, uzunluğu 8 olan bir döngüde en büyük uzaklıktır. Demek ki en az $4 \cdot 4 = 16$ hamle gerekir.

On altı hamle yeter. $k_4$'ü bir hücre ileri, $6$'dan $7$'ye götürün, sonra $k_3$'ü $4$'ten $5$'e, sonra $k_2$'yi, sonra $k_1$'i. Her at, önündeki atın bir hamle önce bıraktığı hücreye gider. Böyle dört tur, her atı dört hücre ileri götürür. @fig:ogr-model arkasındaki program iki sınırı da genişlik öncelikli arama ile doğrular. İki beyaz ve iki siyah atın dış hücrelerdeki 420 konumundan 280'ine ulaşılabilir ve yer değiştirme 16 hamle ister.

## İki adım yeter

Bu kısmın son modeli ekstremal bir yapıya sahiptir. Bir $G$ çizgesinin en küçük derecesini $\delta(G)$ ile gösterin.

::: proposition prop:ogr-close (Bir aktarma)
Bir ülkede $n \ge 2$ şehir var. Her şehirden, iki yönde de, en az $(n - 1)/2$ başka şehre doğrudan uçuş var. O zaman herhangi iki şehir, doğrudan bir uçuşla ya da tek bir aktarmalı bir güzergâhla birleşir.
:::

::: proof
Şehirleri köşe, doğrudan uçuşları ayrıt alın; böylece $\delta(G) \ge (n - 1)/2$ olur. $u$ ve $v$, aralarında doğrudan uçuş olmayan iki şehir olsun. $u$ ve $v$ birbirinin komşusu olmadığı için $u$'nun komşuları ile $v$'nin komşuları, diğer $n - 2$ şehrin arasında yer alır. Birlikte en az $(n - 1)/2 + (n - 1)/2 = n - 1 > n - 2$ tanedirler. Güvercin yuvası ilkesine göre bir $w$ şehri her ikisinin de komşusudur. $u \to w \to v$ güzergâhında bir aktarma vardır.
:::

::: lean prop:ogr-close
:::

Sınır pek azaltılamaz. Çift $n$ için şehirleri $n/2$ şehirlik iki gruba ayırın; aynı gruptaki herhangi iki şehir arasında doğrudan uçuş olsun, gruplar arasında olmasın. Her şehrin $n/2 - 1$ uçuşu vardır ve iki grubu birleştiren hiçbir güzergâh yoktur. D1'in diliyle @prop:ogr-close, çizgenin [[connected-graph|bağlantılı]] olduğunu ve herhangi iki köşe arasındaki uzaklığın en çok 2 olduğunu söyler.

Aynı türden bir sayım D1'deki bir olguyu ispatlar: $n \ge 2$ köşeli her çizgede iki köşe aynı dereceye sahiptir (@exr:graph-same-degree). Her iki ispat da olası değerlerin sayısını, bu değerleri alması gereken nesnelerin sayısıyla karşılaştırır.

::: check chk:ogr-models
1. Yedi kişinin her biri tam olarak üç kişiyi tanıyabilir mi? Peki sekiz kişinin her biri?
2. @ex:ogr-committees içinde altı komite olsaydı kulübün kaç üyesi olurdu ve her komitede kaç üye bulunurdu?
3. @ex:ogr-knights içinde, döngüde $(0, 0)$ hücresinin yanındaki iki hücre hangileridir? Hiçbir at neden merkez hücrede durmaz?
4. $C_6$ döngüsünün her biri 2 dereceli altı köşesi vardır. Uzaklığı 3 olan iki köşe bulun. Bu neden @prop:ogr-close ile çelişmez?
:::
