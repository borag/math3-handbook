---
title: "Bağlantı: Poisson dağılımını veri üzerinde sınamak"
source: content/P4-stochastic-processes/05-poisson-processes/08-ppp-link-p2.md
source_hash: "0c2567b2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım P2'nin ki-kare testini bombalar ve depremler üzerinde kullanır. Sonraki bölümler buna bağlı değildir.

## Sayılar Poisson dağılımını izler mi? {#sec:ppp-count-test link=P2}

P2'nin [[goodness-of-fit-test|uyum iyiliği testi]], $k$ hücredeki gözlenen $O_1, \ldots, O_k$ sayılarını beklenen $E_1, \ldots, E_k$ sayılarıyla, Pearson'ın $X^2 = \sum_j (O_j - E_j)^2 / E_j$ istatistiğiyle karşılaştırır. Hücre olasılıkları verildiğinde, model altında $X^2$'nin dağılımı yaklaşık olarak $\chi^2(k - 1)$'dir (@prop:hyt-pearson-lr). Sayılardan en çok olabilirlikle kestirilen her parametre bir serbestlik derecesi daha eksiltir (@prop:hyt-pearson-df).

::: example ex:ppp-clarke-test (Clarke'ın kareleri)
Model, @def:ppp-poisson gereğince, $576$ sayının bağımsız ve $\operatorname{Poisson}(\lambda)$ dağılımlı olduğunu söyler. $6$ sınıf vardır ve $\lambda$ veriden kestirilir, dolayısıyla serbestlik derecelerinin sayısı $6 - 1 - 1 = 4$'tür. Açılıştaki tablo $X^2 = 1.17$ verir. $\chi^2(4)$ altında daha büyük bir değerin olasılığı, $x = 1.169$'da $e^{-x/2}(1 + x/2)$'dir ve bu $0.883$'tür. $\lambda$ biliniyormuş gibi $5$ serbestlik derecesiyle $0.948$ olurdu.

İki ayrıntıya dikkat etmek gerekir. Son sınıfın beklenen sayısı $1.57$'dir ve bu, limit dağılımı için küçüktür. Son iki sınıf birleştirildiğinde “$4$ ya da daha çok” sınıfının sayıları $8$ ve $8.71$'dir. O zaman $5 - 1 - 1 = 3$ serbestlik derecesiyle $X^2 = 1.018$'dir ve p-değeri $0.797$'dir. Ayrıca @prop:hyt-pearson-df, gruplanmış sayılardan kestirimi ister. Burada o $0.929$'dur ve ham sayıların $0.932$ olan ortalamasına yakındır.
:::

Depremler için kestirilen parametresi olmayan bir test vardır. Zamanlar homojen bir Poisson süreci oluşturuyorsa, @prop:ppp-conditional gereğince $457$ nokta, sayıları verildiğinde, bağımsız ve düzgün dağılımlıdır. Demek ki $30$ yılın sayılarının dağılımı, artık yıllarla öteki yıllar arasındaki küçük fark dışında, eşit $\frac{1}{30}$ olasılıklı multinom dağılımıdır.

::: example ex:ppp-quake-test (Yıllara göre depremler)
Bütün beklenen sayılar $457/30 = 15.23$'tür, dolayısıyla $X^2 = 29 \, s^2 / 15.23 = 24.51$'dir; burada $s^2 = 12.87$, $30$ sayının örneklem varyansıdır. $29$ serbestlik derecesiyle p-değeri $0.703$'tür. İstatistik, bir Poisson dağılımı için eşit olan varyans ile ortalamayı karşılaştırır.

Büyüklükler işaret olarak sınanabilir (@ex:ppp-quake-marks). Kaydı $2005$'in başında ikiye bölün. İlk $15$ yılda büyüklüğü $8$ ya da daha fazla olan $11$ ve daha küçük $217$ deprem, son $15$ yılda $19$ ve $210$ deprem vardır. İşaretler zamanlardan bağımsız ve ortak bir dağılımlı ise bu, iki bağımsız etkenin bir tablosudur. @prop:hyt-independence-test bir serbestlik derecesiyle $X^2 = 2.246$ ve $0.134$ p-değerini verir.
:::

Bu testlerin hiçbiri Poisson modelini reddetmez. Büyük bir p-değeri, iki nedenden, modelin bir ispatı değildir.

Birinci neden güçtür. Hızın iki yılda bir $15.23 - d$, aradaki yıllarda $15.23 + d$ olduğunu varsayın. Go testi her $d$ için $30$ yıllık $10^4$ kaydı, $7$ tohumuyla simüle eder ve yüzde $5$ düzeyinde sınar. Yıllık test, çalıştırmaların $d = 2$ için $0.257$, $d = 3$ için $0.620$ ve $d = 4$ için $0.918$ oranındaki bir kısmında reddeder.

İkinci neden, bütün yılların sayılarının günler içinde olanı görememesidir. Katalogda, komşu depremler arasındaki $456$ boşluktan $36$'sı bir günden kısadır. Go testi, $8$ tohumuyla $20\,000$ kez, $10\,957$ güne $457$ bağımsız düzgün nokta koyar. Böyle boşlukların ortalama sayısı $18.62$ ve standart sapması $4.10$'dur. Yalnızca bir çalıştırmada $36$ ya da daha çok vardır. Demek ki büyük depremler, homojen bir Poisson sürecinin izin verdiğinden daha sık, birbirine yakın çiftler hâlinde gelir. Bir açıklama, büyük bir depremin kısa bir süre için başkalarını, artçı sarsıntılar olarak, daha olası kılmasıdır. O zaman ayrık aralıkların sayıları bağımsız değildir. Poisson modeli yılları betimler, saatler için ise başarısız olur.

Bir günlük boşluğu veriye baktıktan sonra seçtik, dolayısıyla tam $1/20\,000$ oranı bir p-değeri olarak okunmamalıdır.

::: check chk:ppp-link-p2
1. Clarke'ın $0.93$ hızını saymadan önce ilan etmiş olduğunu varsayın. $6$ sınıflı testin kaç serbestlik derecesi olurdu?
2. Yıllık test $29$ serbestlik derecesiyle $X^2 = 24.51$ verir. $5$ gibi bir değer neyi düşündürürdü?
3. @ex:ppp-quake-test örneğinin yıllık testi, her yaz her kıştakinin iki katı olan bir hızı neden saptayamaz?
:::
