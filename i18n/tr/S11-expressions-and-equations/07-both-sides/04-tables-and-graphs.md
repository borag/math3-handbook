---
title: Tablolar ve grafikler
source: content/S11-expressions-and-equations/07-both-sides/04-tables-and-graphs.md
source_hash: "26f03659"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Ayşe'nin kumbarasında 4 avro var ve her hafta 3 avro biriktiriyor. Eren'in 10 avrosu var ve her hafta 1 avro biriktiriyor. $x$ hafta sonra Ayşe'nin $3x + 4$ avrosu, Eren'in $x + 10$ avrosu olur. Ne zaman aynı miktarda paraları olur? Bu, yine $3x + 4 = x + 10$ sorusudur, Mia'nın bilyelerinin denklemi. @fig:bot-table bu soruyu bir [[table-of-values|değer tablosu]] ile cevaplar.

::: figure fig:bot-table {fig=s11-bot-table width=0.85}
Ayşe ve Eren'in hafta hafta birikimleri. 3. haftada ikisinin de 13 avrosu var. Son satır, Ayşe'nin parasının Eren'inkinden farkını gösterir: fark her hafta 2 artar, bu yüzden yalnızca 3. haftada 0 olur.
:::

Tabloyu soldan sağa okuyun. Başlangıçta Eren'in 6 avro fazlası var. Ayşe her hafta Eren'den 2 avro daha fazla biriktirdiği için fark 2 azalır. 3 hafta sonra fark 0 olur ve ikisinin de 13 avrosu olur. Ondan sonra Ayşe'nin daha fazla parası olur. Böylece $x = 3$ çözümdür ve son satır başka bir çözüm olmadığını gösterir.

## Tablo yöntemi

İki tarafın değer tablosu, tarafların aynı değeri aldığı sütunda bir çözüm bulur. Çözüm küçük bir doğal sayı olduğunda iyi bir ilk denemedir.

::: example ex:bot-table (Tabloyla çözme)
$5x - 3 = 2x + 9$ denklemini bir tabloyla çözün.

Adım 1. Her taraf için bir satır oluşturun ve $x = 1, 2, 3, 4, 5$ değerleri için tabloyu doldurun.

Adım 2. Satırların aynı değeri aldığı sütunu arayın. @fig:bot-sign-table içinde satırlar $x = 4$ için aynı değeri alır; bu sütunda iki taraf da 17'dir.

Adım 3. Satırlar arasındaki farka bakın. Fark, bir sütundan sonrakine geçerken 3 değişir, bu yüzden satırlar yalnızca bir sütunda aynı değeri alır. Çözüm $x = 4$ olur.
:::

## Grafik yöntemi

$3x + 4 = x + 10$ denkleminin her iki tarafını da birer doğru olarak çizebiliriz. Ayşe için $(x, 3x + 4)$ noktalarını, Eren için $(x, x + 10)$ noktalarını alın. Her nokta kümesi, @fig:bot-graph içindeki gibi bir doğru üzerinde durur. İki doğru tek bir noktada kesişir.

::: figure fig:bot-graph {fig=s11-bot-graph width=0.7}
$y = 3x + 4$ ve $y = x + 10$ doğruları $(3, 13)$ noktasında kesişir. $x = 3$ çözümünü okumak için kesişme noktasından $x$ eksenine bir doğru indirin.
:::

Kesişme noktasında iki doğrunun da yüksekliği aynıdır. Bu yüzden kesişme noktasının birinci koordinatı denklemin bir çözümü, ikinci koordinatı da iki tarafın ortak değeridir.

::: remark rem:bot-graph (Çözümler kesişme noktalarıdır)
Bir $s$ sayısı, $y = A$ ve $y = B$ grafikleri birinci koordinatı $s$ olan bir noktada kesiştiğinde ve yalnızca bu durumda $A = B$ denkleminin bir çözümüdür. Birinci dereceden denklem için grafikler doğrulardır. Eğimleri farklı iki doğru tam olarak bir noktada kesişir. Bu, @prop:bot-one-solution ile örtüşür.
:::

Bir doğrunun eğimi, $x$'in katsayısıdır. Ayşe'nin doğrusu sağa doğru her 1 adımda 3 yükselir, Eren'in doğrusu ise 1 yükselir. Bölüm 12 ve sonraki ciltler eğimi daha ayrıntılı anlatır.

## Tablo cevabı kaçırdığında

Doğal sayılarla yapılan bir tablo bir çözümü kaçırabilir. $6x + 5 = 2x + 7$ denkleminin çözümü $\frac{1}{2}$'dir ve bu çözüm $x = 0$ ile $x = 1$ sütunlarının arasında kalır. $x = 0$'da sol taraf daha küçük, $x = 1$'de daha büyüktür. Bu yüzden bu iki değer arasında tarafların büyüklük sırası değişir. @fig:bot-between, 0 ile 1 arasındaki sütunları ekler.

::: figure fig:bot-between {fig=s11-bot-between width=0.7}
$6x + 5 = 2x + 7$ denkleminin iki tarafının, $x$ 0'dan 1'e $\frac{1}{4}$'lik adımlarla ilerlerken aldığı değerler. Taraflar $x = \frac{1}{2}$ için aynı değeri alır; burada ikisi de 8'dir.
:::

Grafik de aynı şeyi gösterir: doğrular, ızgara çizgilerinin arasında kesişir. Yaklaşık olarak nerede kesiştiklerini görebilirsiniz ama tam değeri göremezsiniz. Bu yüzden bir tablo ya da grafik tahmin etmenize yardımcı olur; @sec:moving-terms içindeki işlemler ise tam cevabı bulur.

## Hiç kesişmeyen doğrular

İşte olumsuz bir örnek: hiçbir tablonun ve hiçbir grafiğin çözemeyeceği bir denklem. $x + 2 = x + 5$ denklemini alın. Sağ taraf her zaman sol taraftan 3 fazladır. @fig:bot-parallel, $y = x + 5$ ve $y = x + 2$ doğrularını gösterir.

::: figure fig:bot-parallel {fig=s11-bot-parallel width=0.7}
$y = x + 5$ ve $y = x + 2$ doğrularının eğimleri aynıdır. Aralarındaki fark her $x$ için 3'tür, bu yüzden hiçbir zaman kesişmezler.
:::

Doğrular hiç kesişmediği için denklemin çözümü yoktur. Aynı şeyi işlemlerle de görürsünüz: iki taraftan da $x$ çıkarınca $2 = 5$ elde edersiniz ve bu yanlıştır. Bu durum, $ax + b = cx + d$ denkleminde $a = c$ olduğunda ortaya çıkar ve Bölüm 12 bunu inceler.

::: pitfall pit:bot-read-graph (Grafik bir tahmin verir)
$6x + 5 = 2x + 7$ denkleminin doğruları $x = 0.5$ yakınında kesişir. Bunu $x = 0.4$ ya da $x = 0.6$ diye yanlış okuyabilirsiniz. Grafikten okunan bir değeri tahmin olarak kabul edin ve yerine koyarak kontrol edin: $6 \cdot 0.4 + 5 = 7.4$ ve $2 \cdot 0.4 + 7 = 7.8$, bu yüzden $0.4$ bir çözüm değildir.
:::

::: check chk:bot-tables
1. $x = 0$ ile $5$ arasında $2x + 1$ ve $x + 4$ için bir tablo yapın. Satırlar nerede aynı değeri alır?
2. Çizim yapmadan: $y = 4x - 1$ ve $y = 2x + 5$ doğruları nerede kesişir?
3. $y = 2x + 1$ ve $y = 2x - 3$ doğruları kesişir mi? $2x + 1 = 2x - 3$ denklemiyle açıklayın.
:::
