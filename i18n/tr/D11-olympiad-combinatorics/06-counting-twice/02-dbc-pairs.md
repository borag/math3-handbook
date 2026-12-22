---
title: İkililer ve üçlüler
source: content/D11-olympiad-combinatorics/06-counting-twice/02-dbc-pairs.md
source_hash: "98181fe8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 1'de sayımlar kesindi. Olimpiyat problemlerinin çoğunda @eq:dbc-pairs eşitliğinin bir tarafı yalnızca bir sınır olarak bilinir. Her nokta ikilisi en çok $\lambda$ kümede yer alıyorsa sağ taraf en çok $\lambda \binom{n}{2}$ olur, sol taraf da öyle. Kümeler büyükse sol taraf büyüktür ve bu iki olgu birbiriyle çekişir. Bu kısım “büyük” sözünü kesinleştirir.

## En çok bir kez kesişen kümeler

::: example ex:dbc-packing (En çok bir noktayı paylaşan üçlüler)
7 elemanlı bir kümenin 3 elemanlı kaç alt kümesini, herhangi ikisi en çok bir eleman paylaşacak biçimde seçebiliriz? En çok bir eleman paylaşan iki alt kümenin ortak bir nokta ikilisi yoktur. Bu yüzden $\binom{7}{2} = 21$ ikilinin her biri seçilen kümelerin en çok birinde yer alır. @eq:dbc-pairs eşitliğinden $3m \le 21$ bulunur, yani $m \le 7$. Fano düzleminin yedi doğrusu birbirleriyle en çok bir noktayı paylaşır, bu yüzden cevap 7'dir.
:::

Burada her kümenin büyüklüğü aynıydı, bu yüzden @eq:dbc-pairs eşitliğinin sol tarafı bilinen bir sayıydı. Büyüklükler farklıysa ya da bilinmeyenler büyüklüklerse, $x_i$ sayılarının toplamı bilinirken $\binom{x_i}{2}$ toplamı için bir alt sınıra ihtiyacımız olur. $x \mapsto \binom{x}{2} = x(x - 1)/2$ fonksiyonu giderek daha hızlı büyür, bu yüzden toplam en küçük değerini $x_i$ sayıları eşit olduğunda alır. Sonraki lemma bunu gerçek sayılar için söyler.

::: lemma lem:dbc-convex ($\binom{x}{2}$ toplamı)
$x_1, \dots, x_n$ gerçek sayılar olsun, aritmetik ortalamaları $\bar{x} = (x_1 + \dots + x_n)/n$ olsun ve $\binom{x}{2} = x(x - 1)/2$ yazalım. O zaman
$$ \sum_{i=1}^{n} \binom{x_i}{2} \ge n \binom{\bar{x}}{2} , $$
ve eşitlik ancak ve ancak bütün $x_i$ sayıları eşitse sağlanır.
:::

::: proof
$(x_i - \bar{x})^2$ kareleri en az 0'dır ve toplamları
$$ \sum_{i=1}^{n} (x_i - \bar{x})^2 = \sum_{i=1}^{n} x_i^2 - 2 \bar{x} \sum_{i=1}^{n} x_i + n \bar{x}^2 = \sum_{i=1}^{n} x_i^2 - n \bar{x}^2 , $$
çünkü $\sum x_i = n \bar{x}$. Böylece $\sum x_i^2 \ge n \bar{x}^2$ olur ve eşitlik ancak ve ancak her $x_i$ sayısı $\bar{x}$'e eşitse sağlanır. İki taraftan $\sum x_i = n \bar{x}$ çıkarın ve 2'ye bölün.
:::

::: lean lem:dbc-convex
:::

Aynı eşitsizliğin $\sum x_i^2 \ge (\sum x_i)^2 / n$ biçimi Kısım 4'te yeniden karşımıza çıkar. Tam sayılar için daha keskin bir ifade vardır: toplam sabitken $\sum \binom{x_i}{2}$ ifadesinin en küçük değeri, herhangi iki $x_i$ sayısı en çok 1 farklı olduğunda elde edilir (@exr:dbc-balanced). Çoğu problem için gerçek sayı biçimi yeter.

::: example ex:dbc-overlap (Üç ortak üyesi olan iki komite)
On kişilik bir kulübün her biri beş üyeli yedi komitesi var. O zaman en az üç ortak üyesi olan iki komite vardır. $x_p$, $p$ kişisinin üye olduğu komite sayısı olsun. @eq:dbc-rows-columns gereğince $\sum x_p = 7 \cdot 5 = 35$ olur, yani aritmetik ortalama $3.5$'tir. (kişi, o kişinin iki komitesi) üçlülerini sayın. Kişilere göre sayı $\sum \binom{x_p}{2}$ olur ve @lem:dbc-convex bunu $10 \binom{3.5}{2} = 43.75$ ile alttan sınırlar. Komite ikililerine göre ise sayı, $\binom{7}{2} = 21$ kesişimin büyüklüklerinin toplamıdır. Her kesişimin en çok 2 üyesi olsaydı toplam en çok $42 < 43.75$ olurdu.
:::

İspat o iki komiteyi hiç bulmadı. Kesişimlerin ortalamada, hepsi birden küçük olamayacak kadar büyük olduğunu gösterdi. Bu, Bölüm 5'teki güvercin yuvası ilkesinin “sayılardan en az biri en az ortalama kadardır” biçimidir ve ortalamayı iki yoldan sayma hesapladı.

## Jüri üyeleri

IMO 1998 jüri üyeleri problemi nokta ikililerini değil jüri üyesi ikililerini sayar ve dışbükeylik her yarışmacı üzerinden devreye girer.

::: proposition prop:dbc-judges (IMO 1998, Problem 2)
Bir yarışmada $a$ yarışmacı ve $b$ jüri üyesi vardır; burada $b \ge 3$ olup $b$ tek sayıdır. Her jüri üyesi her yarışmacıyı “geçti” ya da “kaldı” diye değerlendirir. $k$, şu özelliği taşıyan bir sayı olsun: herhangi iki jüri üyesinin değerlendirmeleri en çok $k$ yarışmacı üzerinde aynıdır. O zaman
$$ \frac{k}{a} \ge \frac{b - 1}{2b} $$
[@imo1998].
:::

@fig:dbc-judges problemin tablosunu gösteriyor: her jüri üyesi için bir satır, her yarışmacı için bir sütun. İspat, (yarışmacı, o yarışmacı üzerinde aynı değerlendirmeyi yapan jüri üyesi ikilisi) üçlülerini iki yoldan sayar.

::: figure fig:dbc-judges {fig=d11-dbc-judges}
Beş jüri üyesi sekiz yarışmacıyı değerlendiriyor; gölgeli hücre “geçti” demektir. Bir türden iki, öbür türden üç değerlendirmesi olan bir sütunda, o sütun üzerinde aynı değerlendirmeyi yapan $\binom{2}{2} + \binom{3}{2} = 4$ jüri üyesi ikilisi vardır. Sekiz sütun 32 uyum verir ve bunlar $\binom{5}{2} = 10$ jüri üyesi ikilisine dağılır, bu yüzden bir ikili en az 4 yarışmacı üzerinde uyuşur. Burada $k = 4$, $k \ge 8 \cdot 4/10 = 3.2$ sınırını sağlar.
:::

::: proof
$b = 2m + 1$ yazın, burada $m \ge 1$. $N$, $(c, \{J, J'\})$ üçlülerinin sayısı olsun; burada $c$ bir yarışmacı, $J \ne J'$ ise $c$ için aynı değerlendirmeyi yapan jüri üyeleridir.

Jüri üyesi ikililerine göre sayın. $\binom{b}{2} = m(2m + 1)$ ikili vardır ve her ikili en çok $k$ yarışmacı üzerinde uyuşur. Böylece $N \le k m (2m + 1)$.

Yarışmacılara göre sayın. $x$ jüri üyesi $c$ yarışmacısını geçirsin, $b - x$ jüri üyesi de kaldırsın. İki jüri üyesi, ikisi de geçirdiğinde ya da ikisi de kaldırdığında $c$ üzerinde uyuşur. Bu yüzden $c$, $\binom{x}{2} + \binom{b - x}{2}$ üçlü verir. Açın:
$$ \binom{x}{2} + \binom{b - x}{2} = x^2 - bx + \frac{b^2 - b}{2} = \Bigl( x - \frac{b}{2} \Bigr)^2 + \frac{b^2 - 2b}{4} . $$
$b = 2m + 1$ tek sayı, $x$ ise tam sayı olduğundan $\lvert x - b/2 \rvert \ge \frac12$ olur, yani kare en az $\frac14$'tür. O zaman sağ taraf en az $\frac{1 + b^2 - 2b}{4} = \frac{(b - 1)^2}{4} = m^2$ olur. Böylece $N \ge a m^2$.

İkisini birleştirince $a m^2 \le k m (2m + 1)$ elde edilir. Pozitif olan $a m (2m + 1)$ ile bölün:
$$ \frac{k}{a} \ge \frac{m}{2m + 1} = \frac{b - 1}{2b} . $$
:::

Her sütun için bulunan sınır, @lem:dbc-convex lemmasındaki dışbükeyliğin $x$ ve $b - x$ sayıları için uygulanmasıdır; tam sayılarla çalışmak buna bir kazanç ekler. Lemmanın gerçek sayı biçimi her sütun için yalnızca $\frac{(b - 1)^2 - 1}{4} = m^2 - \frac14$ verir. Bu da burada yeter. Bir sütunda uyuşan ikililerin sayısı bir tam sayıdır ve en az $m^2 - \frac14$ olan bir tam sayı en az $m^2$'dir.

Sınır keskin mi? $b = 3$ ve $a = 4$ için $k \ge \frac43$ yani $k \ge 2$ bulunur ve @exr:dbc-judges-small $k = 2$ olan bir tablo bulur. $b = 3$ ve $a \le 7$ olan bütün tablolar üzerinde yapılan bir arama, her seferinde en küçük $k$ değerinin $\lceil a/3 \rceil$ olduğunu, yani sınırın kendisi olduğunu bulur. examples/D11/doublecount içindeki `Agreement` fonksiyonu bir tablo için $k$ değerini hesaplar. Testler onu 2000 rastgele tablo üzerinde çalıştırır ve her birinde eşitsizliği kontrol eder. @exr:dbc-random-judges ise rastgele tabloların sınıra ne kadar yaklaştığını sorar.

::: check chk:dbc-pairs
1. @ex:dbc-packing örneğinde 7 yerine 9 yazın. İkişer ikişer en çok bir eleman paylaşan 3 elemanlı alt kümelerin sayısı için sayım hangi sınırı verir? Kısım 1'deki hangi örnek bu sınıra ulaşır?
2. $x = 0, 1, \dots, 7$ için $\binom{x}{2} + \binom{7 - x}{2}$ değerini hesaplayın ve en küçük değerin $m^2 = 9$ olduğunu kontrol edin.
3. @fig:dbc-judges içinde 10 jüri üyesi ikilisini ve her ikilinin uyuştuğu yarışmacı sayısını listeleyin. Toplamın 32 olduğunu kontrol edin.
:::
