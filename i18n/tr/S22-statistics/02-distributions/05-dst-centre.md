---
title: "Ortalama mı, ortanca mı?"
source: content/S22-statistics/02-distributions/05-dst-centre.md
source_hash: "10a39361"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

New York'ta 1973 yılındaki ozon ölçümlerinin ortalaması 42.1 ppb, [[data-median|ortancası]] 31.5 ppb'dir [@chambers1983]. Her iki sayı da merkezi anlatmak istiyor ama aralarında üçte bire yakın bir fark var. Bir rapor hangisini vermelidir? Cevap, dağılımın biçimine ve sayının hangi soruyu cevaplaması gerektiğine bağlıdır. Bu kısımda her sayının en iyi neyi yaptığını görürüz.

## Ortanca neyi en küçük yapar

Ortalama denge noktasıdır. Ortancanın kendine özgü bir özelliği vardır: uzaklıkların toplamı bakımından veriye en yakın sayıdır.

::: proposition prop:dst-median-min (Ortanca uzaklıkların toplamını en küçük yapar)
$x_1 \leq x_2 \leq \cdots \leq x_n$ sıralı bir liste olsun. Her $c$ sayısı için şu toplamı tanımlayalım:
$$ S(c) = \sum_{i=1}^{n} |x_i - c| $$
$n$ tek sayıysa $S(c)$ en küçük değerini yalnızca ortanca olan $c = x_{(n+1)/2}$ noktasında alır. $n$ çiftse $S(c)$ en küçük değerini $x_{n/2}$ ile $x_{n/2+1}$ arasındaki $c$ sayılarında (uçlar dâhil) ve yalnızca onlarda alır; ortanca bunlardan biridir.
:::

::: proof
Önce $a \leq b$ olan iki sayıyı ve herhangi bir $c$ sayısını alalım. $a \leq c \leq b$ ise $|a - c| + |b - c| = (c - a) + (b - c) = b - a$ olur. $c < a$ ise $|a - c| + |b - c| = (b - a) + 2(a - c) > b - a$ olur. $c > b$ ise aynı biçimde toplam $(b - a) + 2(c - b) > b - a$ olur. Demek ki iki uzaklığın toplamı en az $b - a$ kadardır ve eşitlik ancak ve ancak $c$, $a$ ile $b$ arasındaysa sağlanır.

Şimdi değerleri dıştan içe doğru eşleştirelim: $x_1$ ile $x_n$, $x_2$ ile $x_{n-1}$ ve böyle devam edelim. $n$ çiftse $\frac{n}{2}$ çift vardır ve ilk adıma göre şu eşitsizlik geçerlidir:
$$ S(c) \geq (x_n - x_1) + (x_{n-1} - x_2) + \cdots + (x_{n/2+1} - x_{n/2}) . $$
Sağ taraf $c$'ye bağlı değildir. Eşitlik ancak ve ancak $c$, $x_i$ ile $x_{n+1-i}$ arasındaki her aralıkta bulunuyorsa sağlanır. Bu aralıklar iç içedir, dolayısıyla bu koşul $c$'nin en içteki aralıkta, yani $x_{n/2}$ ile $x_{n/2+1}$ arasında olması demektir. Bu iki değerin ortalaması olan ortanca da bu aralıktadır.

$n$ tek sayıysa ortadaki $m = x_{(n+1)/2}$ değerinin eşi yoktur. O zaman $S(c)$, $\frac{n-1}{2}$ çiftin toplamı ile $|m - c|$ değerinin toplamıdır. Çiftlerin toplamı, $m$'yi içeren en içteki aralıktaki her $c$ için en küçüktür. $|m - c| \geq 0$ ise yalnızca $c = m$ için en küçüktür. Demek ki $S(c)$ en küçük değerini yalnızca $c = m$ noktasında alır.
:::

@fig:dst-absdev, 1, 2, 4, 7, 11 listesi için $S(c)$ değerini gösteriyor. Grafik, köşeleri verilerde olan doğru parçalarından oluşur. En alçak noktası ortanca olan 4'tedir ve $S(4) = 15$ olur. Ortalama olan 5'te toplam 16'dır. Bölüm 3, ortalamanın başka bir toplamı en küçük yaptığını gösterir: sapmaların karelerinin toplamını.

::: figure fig:dst-absdev {fig=s22-dst-absdev width=0.85}
1, 2, 4, 7, 11 listesinden $c$ sayısına olan uzaklıkların toplamı $S(c)$. Ortanca olan 4'te en küçüktür.
:::

## Uzun bir kuyruğun çekimi

Bu iki özellik, iki sayının uzak değerlere nasıl tepki verdiğini açıklar. Bir listenin en büyük değerini sağa doğru çok uzağa taşıyın. S13'teki @prop:mid-outlier gereğince ortanca yerinde kalır, değer $d$ kadar kayarsa ortalama $\frac{d}{n}$ kadar kayar. Aynısı herhangi bir değer kaydığında da ortalama için geçerlidir.

::: proposition prop:dst-move-one (Bir değeri kaydırmak)
$n$ değerli bir listenin bir değeri $d$ kadar artar ve öteki değerler aynı kalırsa ortalama $\frac{d}{n}$ kadar artar.
:::

::: proof
Değerlerin toplamı $d$ kadar artar ve değer sayısı $n$ olarak kalır. Dolayısıyla toplamın $n$'ye bölümü olan ortalama $\frac{d}{n}$ kadar artar.
:::

Yani tek bir değer yeterince uzağa giderse ortalamayı istediğimiz kadar kaydırabilir. $n \geq 3$ değerli bir listenin ortancası ise tek bir değerle komşularının ötesine kaydırılamaz. Bu özelliğe bir ad verelim.

::: definition def:dst-resistant (Dirençli)
Verinin birkaç uç değeri, ne kadar uzakta olurlarsa olsunlar, bir istatistiği fazla değiştiremiyorsa o istatistik **dirençli**dir.
:::

Ortanca ve çeyrekler dirençlidir. Ortalama değildir. Sağa çarpık bir dağılımda uzun kuyruk ortalamayı kendine doğru çeker ve ortalama genellikle ortancadan büyük olur. @fig:dst-skew bunu ozon için gösteriyor. Sola çarpık bir dağılımda ortalama genellikle ortancadan küçüktür. Simetrik bir dağılımda ikisi eşittir (@prop:mid-symmetric).

::: figure fig:dst-skew {fig=s22-dst-skew width=1}
New York'ta 1973 yılında 116 günün ozon ölçümleri, yoğunluk ölçeğinde [@chambers1983]. Dağılım sağa çarpıktır ve ortalama ortancanın sağındadır.
:::

::: pitfall pit:dst-skew-rule (Çarpıklık kuralı bir teorem değildir)
“Sağa çarpık, o hâlde ortalama ortancadan büyük” sözü genellikle doğru olan bir kuraldır, teorem değildir. 0, 0, 0, 0, 1, 1, 1, 1, 1, 3 listesini alın. Uzun kuyruğu sağdadır, 3'tedir. Ama ortancası 1, ortalaması 0.8'dir. Bu pratik kural en sık, çok sayıda değerin ortancaya eşit olduğu, az değerli sayım verilerinde başarısız olur [@vonhippel2005].
:::

## Hangi sayı verilmeli

Soruyu cevaplayan sayıyı seçin. Ortanca, çarpık bir liste için “tipik bir değer nedir?” sorusunu cevaplar. Değerlerin yarısı ondan küçük ya da ona eşittir, yarısı büyük ya da ona eşittir. Kuyruk ne yaparsa yapsın bu böyledir. Gelirler ve ev fiyatları hakkındaki raporların ortancayı vermesinin nedeni budur. Ortalama toplamlarla ilgili soruları cevaplar, çünkü listenin toplamı $n \bar{x}$ kadardır. Bütün evlerinin suyunu ödemesi gereken bir şehir, ortanca kullanıma değil ortalama kullanıma ihtiyaç duyar. İki sayı birbirinden çok farklıysa ikisini de verin, mümkünse histogramı da verin.

::: check chk:dst-centre
1. 2, 3, 3, 8, 20 listesi için $c = 3$ ve ortalama olan $c = 7.2$ noktalarında $S(c)$ değerini hesaplayın.
2. 50 değerli bir listenin ortalaması 12'dir. En büyük değer olan 40 bir hataydı ve 90 olmalıydı. Doğru ortalama kaçtır?
3. Bir firmada ayda 40 000 lira kazanan 9 işçi ve 400 000 lira kazanan bir firma sahibi var. Ortalamayı ve ortancayı verin ve hangisinin firmadaki tipik bir kişinin maaşını anlattığını söyleyin.
:::
