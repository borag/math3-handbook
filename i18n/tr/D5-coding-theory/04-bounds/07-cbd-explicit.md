---
title: "Yazılabilen iyi kodlar"
source: content/D5-coding-theory/04-bounds/07-cbd-explicit.md
source_hash: "d3966c89"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Doğrusal kodların büyük bölümü iyidir, ama kısa bir formülle yazabildiğimiz aileler çoğu zaman başarısız olur. Bu kısım önce ilk ailelere, sonra daha iyileri hakkında bilinenlere bakar.

::: proposition prop:cbd-hamming-not-good (Hamming kodları iyi değildir) {lean="none: rests on thm:hgol-hamming-perfect"}
$q$ bir asal kuvveti olsun. $r \ge 2$ için $H_r$, sütunları $\mathbb{F}_q^r$'de 0'dan geçen her doğrudan alınmış, sıfırdan farklı birer vektör olan bir matris olsun.

1. Denetim matrisleri $H_r$ olan kodlar $q$'lu Hamming kodlarıdır. Bunlarda $n = (q^r - 1)/(q - 1)$, $k = n - r$ ve $d = 3$'tür. Oranları 1'e, göreli uzaklıkları 0'a yakınsar.
2. Üreteç matrisleri $H_r$ olan kodların boyutu $r$'dir ve $d = q^{r-1}$'dir. Göreli uzaklıkları $\theta$'dan büyüktür ve oranları 0'a yakınsar.

İki ailenin hiçbiri asimptotik olarak iyi değildir ve hiçbir alt aileleri de iyi değildir.
:::

::: proof
Sıfırdan farklı $q^r - 1$ vektör vardır ve her doğruda bunlardan $q - 1$ tane bulunur, dolayısıyla $n = (q^r - 1)/(q - 1)$'dir. Sütunlar her birim vektörün bir katını içerir, dolayısıyla $H_r$'nin rankı $r$'dir.

1. İki sütun farklı doğrulardadır, dolayısıyla bağımsızdırlar. İki $u$ ve $v$ sütunu için $u + v$'nin bir katı üçüncü bir sütundur ve üçü bağımlıdır. @thm:lcod-columns gereğince $d = 3$'tür. Demek ki $\delta = 3/n \to 0$'dır ve $n \ge q^{r-1}$ olduğu için $R = 1 - r/n \to 1$ olur.
2. $m \in \mathbb{F}_q^r$ sıfırdan farklı olsun. $m H_r$ kod kelimesinin, $H_r$'nin $h$ sütununun konumundaki harfi $m \cdot h$'dir. $m \cdot x = 0$ olan $x$ vektörleri $q^{r-1}$ elemanlı bir alt uzay oluşturur. Demek ki $q^r - q^{r-1}$ vektör için $m \cdot x \ne 0$'dır ve bunlar, 0 çıkarılmış $(q^r - q^{r-1})/(q - 1) = q^{r-1}$ doğruyu doldurur. Demek ki sıfırdan farklı her kod kelimesinin ağırlığı $q^{r-1}$'dir. O zaman $\delta = q^{r-1}(q - 1)/(q^r - 1) > (q - 1)/q = \theta$'dır ve $R = r/n \to 0$ olur.

Uzunlukları sonsuza ıraksayan bir alt ailede aynı limitler geçerlidir, dolayısıyla birinci aile için hiçbir $\delta_0 > 0$, ikincisi için hiçbir $R_0 > 0$ iş görmez.
:::

Birinci ailenin ikili durumu A1'in ailesidir; ikinci aile ise Bölüm 3'ün simpleks kodlarından oluşur. Birinci aile için akıl yürütme geneldir. Bir ailedeki en küçük uzaklıklar sınırlı kalırsa $\delta \to 0$ olur ve aile iyi değildir. Bu yüzden her uzunlukta sabit sayıda hatayı düzelten bir aile iyi olamaz.

## Açık olarak verilen iyi kodlar

@prop:cbd-random-good gereğince iyi kodlar arayabilirdik, ama doğrusal kodların sayısı bunun için fazla hızlı büyür. Uzunluğu $n$ olan kodu, $n$'ye göre polinom zamanda veren bir kural istiyoruz. J. Justesen 1972'de böyle bir kural verdi: Reed-Solomon kodlarından, $0 < R < 1$ olan her $R$ oranı için, göreli uzaklığı 0'dan uzak kalan ikili kodlar kurdu [@justesen1972]. Kısım 7.6 bunları kurar ve iyi olduklarını ispatlar. Kesim IV'te genişletici kodlar, doğrusal zamanda çalışan bir çözücüsü olan iyi kodlar verir.

## Alt sınır gerçeğin kendisi mi?

Üst sınırlar ile Gilbert-Varshamov eğrisi, $0 < \delta < 1/2$ olan her $\delta$ için bir boşluk bırakır. İkili kodlar için, limitte $1 - h(\delta)$ eğrisini geçen hiçbir aile bilinmiyor. $\alpha_2(\delta) = 1 - h(\delta)$ olduğu iyi bilinen bir sanıdır [@jiang2004]. Ne bir ispat ne de bir karşı örnek biliyoruz.

Daha büyük alfabeler için yanıt farklıdır. M. A. Tsfasman, S. G. Vlăduţ ve T. Zink, çok noktası olan cebirsel eğrilerden kodlar kurdu [@tsfasman1982]. Kare olan bir $q \ge 49$ için bu kodlar şu doğruya ulaşır:
$$ R + \delta = 1 - \frac{1}{\sqrt{q} - 1} , $$ {#eq:cbd-tvz}
ve bazı $\delta$'lar için bu doğru $1 - h_q(\delta)$ eğrisinin üstündedir. $q = 49$ için bu, $\delta$ yaklaşık $0.365$ ile $0.625$ arasındayken olur ve orandaki en büyük kazanç yaklaşık $0.009$'dur. $q = 256$ için en büyük kazanç yaklaşık $0.058$'dir. Demek ki bu $q$'lar için açgözlü sınır gerçeğin kendisi değildir. İspat cebirsel eğriler teorisini gerektirir ve bu cilt onu vermez.

## Bu bölümün ele almadıkları

$A_2(n, d)$ tablosu için bizimkilerden daha iyi üst sınırlar vardır. Küçük $n$ için en iyileri, Bölüm 10'un hazırladığı doğrusal programlamadan gelir. Sabit bir kanal için kodları da ele almadık. Shannon teoremi (@thm:chan-shannon-bsc) rastgele hatalar için $1 - h(p)$'ye yakın oranları güvence altına alır; $pn$ hatanın bütün örüntülerini düzelten bir kodun ise $\delta > 2p$ koşuluna ihtiyacı vardır. Bu bölümün sınırları, $0 < p < 1/4$ için böyle bir kodun oranının daha küçük olduğunu gösterir, çünkü $\delta = 2p$'de Elias-Bassalygo eğrisi $1 - h(p)$'nin altındadır.

## Silmeyle elde edilen kodlar {#sec:cbd-link-d4 link=D4}

D4, ikili kodlar için aynı türden bir sınırı silme yöntemiyle ispatlar (@thm:altr-codes). Rastgele kelimeler alır ve birbirine fazla yakın olan her ikiliden bir kelimeyi siler. Sonuç $2^{n-1}/V_2(n, d - 1)$'dir, yani açgözlü sınırın yarısıdır. Doğrusal kodlarda tek tek kelimeler silinemez. Orada @prop:cbd-random-linear, rastgele bir kodun içerdiği, ağırlığı düşük, sıfırdan farklı kelimeleri sayar; bunlardan hiçbirini içermeyen bir kodun onarıma ihtiyacı yoktur.

::: check chk:cbd-explicit
1. Bir ikili kod ailesinde her uzunluk için $d = 101$'dir. Bu aile asimptotik olarak iyi olabilir mi?
2. @eq:cbd-tvz eşitliğinin sağ tarafını $q = 4$ ve $q = 9$ için hesaplayın. Bu, $\mathbb{F}_4$ üzerindeki kodlar hakkında ne söyler?
3. Bütün çift ağırlık kodlarının ailesi asimptotik olarak iyi midir?
:::
