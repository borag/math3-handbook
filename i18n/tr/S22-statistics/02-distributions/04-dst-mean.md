---
title: "Ortalama ve denge noktası"
source: content/S22-statistics/02-distributions/04-dst-mean.md
source_hash: "3fd64391"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S8 ve S13'te bir listenin ortalamasını, değerleri toplayıp sayılarına bölerek bulduk. Bu kitapta ortalama, aritmetik ortalama demektir. Şimdi bunu S20'deki $\Sigma$ işaretiyle yazıyoruz. Böylece ortalamanın özelliklerini her liste için aynı anda ispatlayabiliriz.

## Sigma gösterimiyle ortalama

::: definition def:dst-mean (Bir listenin ortalaması)
$x_1, x_2, \ldots, x_n$, $n$ sayıdan oluşan bir liste olsun. Bu listenin **liste ortalaması** şudur:
$$ \bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_i . $$
$x_i$ değerinin ortalamadan **sapma**sı $x_i - \bar{x}$ sayısıdır.
:::

$\bar{x}$ sembolünü “x bar” diye okuruz. $i$ indisi listenin üyeleri üzerinde dolaşır, bu yüzden $x_i$, $i$ numaralı üyenin değeridir. Sapma, ortalamanın üstündeki bir değer için pozitif, altındaki bir değer için negatiftir.

::: example ex:dst-small (Küçük bir liste)
1, 2, 4, 7, 11 listesinde $n = 5$ ve $\sum_i x_i = 25$ olduğundan $\bar{x} = 5$ olur. Sapmalar $-4, -3, -1, 2$ ve $6$'dır. Toplamları $-8 + 8 = 0$'dır.
:::

Örnekteki sapmaların toplamı 0'dır. Bu bir rastlantı değildir.

::: proposition prop:dst-deviations (Sapmaların toplamı 0'dır)
Her $x_1, \ldots, x_n$ listesi için
$$ \sum_{i=1}^{n} (x_i - \bar{x}) = 0 . $$ {#eq:dst-deviations}
Üstelik $\sum_{i=1}^{n} (x_i - c) = 0$ eşitliğini sağlayan tek $c$ sayısı $\bar{x}$ sayısıdır.
:::

::: proof
Her $c$ sayısı için S20'deki toplamların farkı kuralı (@prop:sig-add) ve sabit terim kuralı (@prop:sig-constant) şunu verir:
$$ \sum_{i=1}^{n} (x_i - c) = \sum_{i=1}^{n} x_i - nc = n\bar{x} - nc = n(\bar{x} - c) . $$
$n \geq 1$ olduğundan bu ifade ancak ve ancak $c = \bar{x}$ ise 0 olur. İki iddia da buradan çıkar.
:::

Bu, S8'deki “ortalamanın üstündeki miktarlar, altındaki miktarlara eşittir” özelliğidir (@prop:fsh-balance). Şimdi her liste için bir ispatı vardır. Fizikten bir resmi de vardır. Hafif bir çubuğun $x_1, \ldots, x_n$ noktalarına eşit ağırlıklar koyun. Çubuk, $c$ noktasındaki bir desteğin üzerinde ancak ve ancak iki yandaki döndürme etkileri birbirini götürürse, yani $\sum_i (x_i - c) = 0$ ise dengede durur. Demek ki ortalama denge noktasıdır. @fig:dst-balance bunu gösteriyor.

::: figure fig:dst-balance {fig=s22-dst-balance width=1}
1, 2, 4, 7, 11 listesi, bir çubuğun üzerindeki ağırlıklar olarak. Sapmaların toplamı 0 olduğu için çubuk 5 olan ortalamada dengede durur.
:::

Resim, tek bir uzak değerin ortalamayı neden bu kadar çok oynattığını da açıklar. Destekten uzaktaki bir ağırlığın döndürme etkisi büyüktür ve çubuğu dengelemek için desteğin ona doğru kayması gerekir.

## Birimleri değiştirmek

Veriyi çoğu zaman yeni birimlere çevirmek ya da her değere sabit bir miktar eklemek gerekir. Ortalama bu değişikliği izler.

::: proposition prop:dst-linear (a + bx değerlerinin ortalaması)
$a$ ve $b$ birer sayı olsun ve $i = 1, \ldots, n$ için $y_i = a + b x_i$ olsun. O zaman $\bar{y} = a + b \bar{x}$ olur.
:::

::: proof
İki toplamın toplamı, sabit terim ve ortak çarpan kurallarına (@prop:sig-add, @prop:sig-constant, @prop:sig-factor) göre
$$ \bar{y} = \frac{1}{n} \sum_{i=1}^{n} (a + b x_i) = \frac{1}{n} \Big( na + b \sum_{i=1}^{n} x_i \Big) = a + b \bar{x} . $$
:::

Örneğin gayzerin ortalama bekleme süresi 72.3 dakikadır. Bu, $72.3 \div 60 \approx 1.21$ saattir. Bir tur otobüsü bir püskürmeden 10 dakika sonra geliyorsa, bir sonraki püskürme için ortalama bekleme süresi $72.3 - 10 = 62.3$ dakikadır. Bölüm 3 aynı soruyu yayılım için sorar ve oradaki cevap farklıdır.

## Ağırlıklı ortalamalar

Bir sıklık tablosu her değeri sıklığıyla birlikte verir. S13'te ortalamayı, değerlerle sıklıkların çarpımlarının toplamının $n$'ye bölünmesi olarak bulduk (@prop:mid-table). Bu, daha genel bir fikrin özel bir durumudur.

::: definition def:dst-weighted (Ağırlıklı ortalama)
$v_1, \ldots, v_k$ birer sayı olsun. $w_1, \ldots, w_k$ de en az 0 olan ve toplamı pozitif olan sayılar olsun. $v_j$ sayılarının $w_j$ ağırlıklarıyla **ağırlıklı ortalama**sı şudur:
$$ \frac{\sum_{j=1}^{k} w_j v_j}{\sum_{j=1}^{k} w_j} . $$
:::

Ağırlıklar eşitse ağırlıklı ortalama, $v_1, \ldots, v_k$ sayılarının aritmetik ortalamasıdır. Ağırlığı daha büyük olan değer, ağırlıklı ortalamayı kendine doğru çeker. Ağırlıkların toplamının 1 olması gerekmez. Ama 1 olduğunda payda 1'dir ve ağırlıklı ortalama $\sum_j w_j v_j$ olur.

::: proposition prop:dst-groups (Bir listenin ortalaması, gruplarının ortalamalarından)
$n$ üyeli bir liste, birbiriyle kesişmeyen ve birlikte her üyeyi içeren $1, \ldots, k$ gruplarına ayrılıyor. $j$ grubunun $n_j$ üyesi ve $\bar{x}_j$ ortalaması var. O zaman bütün listenin ortalaması, grup ortalamalarının grup büyüklükleriyle alınmış ağırlıklı ortalamasıdır:
$$ \bar{x} = \frac{\sum_{j=1}^{k} n_j \bar{x}_j}{n} = \sum_{j=1}^{k} \frac{n_j}{n}\, \bar{x}_j . $$
:::

::: proof
$\bar{x}_j$ tanımına göre $j$ grubundaki değerlerin toplamı $n_j \bar{x}_j$'dir. Her üye tek bir gruptadır, bu yüzden bütün $n$ değerin toplamı $\sum_j n_j \bar{x}_j$'dir ve grup büyüklüklerinin toplamı $n$ eder. $n$'ye bölün.
:::

Her grup yalnızca aynı $v_j$ değerine sahip üyeleri içeriyorsa grup ortalaması $v_j$ olur ve sıklık tablosundan ortalamayı elde ederiz. $p_j = \frac{n_j}{n}$ göreli sıklıklarıyla bu, $\bar{x} = \sum_j p_j v_j$ biçiminde okunur.

::: example ex:dst-geyser-groups (İki bekleme grubu)
Bir püskürmeden sonraki 298 beklemenin 104'ünün ortalaması 55.6 dakika, 194'ünün ortalaması 81.2 dakikaydı. @prop:dst-groups gereğince 298 beklemenin hepsinin ortalaması şudur:
$$ \frac{104 \cdot 55.6 + 194 \cdot 81.2}{298} \approx 72.3 \text{ dakika}. $$
İki grup ortalamasının aritmetik ortalaması olan $\frac{55.6 + 81.2}{2} = 68.4$ yanlıştır, çünkü ikinci grup neredeyse iki katı büyüklüktedir.
:::

Aynı fikir, tek tek değerler kaybolduğunda gruplandırılmış bir tablodan ortalamayı tahmin etmeyi de sağlar. Her grup aralığının ortasını, o aralıktaki bütün üyelerin değeri olarak alın. @ex:dst-geyser-table örneğindeki 10 dakikalık aralıklar için orta değerler 45, 55, ..., 105'tir ve tahmin $\frac{16 \cdot 45 + 60 \cdot 55 + \cdots + 1 \cdot 105}{299} = \frac{21\,735}{299} \approx 72.7$ dakikadır. Gerçek ortalama 72.3'tür. Hata, aralıklarının ortasında yer almayan değerlerden gelir.

::: pitfall pit:dst-mean-of-means (Ortalamaların ortalaması)
Grup ortalamalarının ortalaması, listenin ortalamasına ancak grupların büyüklüğü eşitse eşittir. 10 kişilik bir sınıfı ve 30 kişilik bir sınıfı olan bir okul, ortalama notunu iki sınıf ortalamasının aritmetik ortalaması olarak bulamaz. Her sınıf ortalamasını sınıfın büyüklüğüyle ağırlıklandırın.
:::

::: check chk:dst-mean
1. 3, 3, 5, 9 listesinin ortalamasını ve sapmalarını bulun ve sapmaların toplamının 0 olduğunu kontrol edin.
2. Bir sınav 40 üzerinden notlandırılıyor ve ortalama not 26. Öğretmen her $x$ notunu $y = 2.5x + 5$ puanına çeviriyor. Ortalama puan kaçtır?
3. 12 kişilik bir sınıfın not ortalaması 70, 18 kişilik bir sınıfın not ortalaması 60. 30 öğrencinin hepsinin not ortalamasını bulun.
:::
