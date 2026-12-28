---
title: En küçük derece
source: content/C3-numerical-linear-algebra/08-sparse-direct/06-spm-min-degree.md
source_hash: "20e1cda7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:spm-rcm kısmındaki sıralamalar bütün çizgeye bakar. Farklı bir fikir yalnızca bir sonraki adıma bakar. $d$ komşusu olan bir köşeyi yok etmek en çok $d(d - 1)/2$ dolgu ayrıtı oluşturur ve $d^{2}$ flop tutar. Açgözlü bir sıralama her adımda bu sayıyı küçük tutan bir köşeyi yok eder.

## Markowitz, Tinney ve Walker

H. M. Markowitz bu problemle 1957'de, doğrusal programlamanın seyrek matrislerinde karşılaştı [@markowitz1957]. LU'nun her adımında $(r_i - 1)(c_j - 1)$ değerini küçük yapan $a_{ij}$ pivotunu seçti. Burada $r_i$ ve $c_j$, kalan matrisin $i$ satırındaki ve $j$ sütunundaki sıfır olmayan eleman sayılarıdır. Çarpım, adımın dolgusunu sınırlar. Bu, [Markowitz kuralı]{.idx}dır ve seyrek LU'nun kuralı olmaya devam eder.

Simetrik pozitif tanımlı bir matriste pivotlar köşegende kalır ve $r_i = c_i = d_i + 1$ olur. Burada $d_i$, $i$ köşesinin yok etme çizgesindeki derecesidir. Böylece kural şu olur: en küçük dereceli bir köşeyi yok edin. W. F. Tinney ve J. W. Walker bu sıralamayı 1967'de güç şebekeleri için kullandı [@tinneywalker1967]. Bu kuralın, eşitlik durumları için bir kural eklenerek verdiği sıralamaya **en küçük derece sıralaması** (minimum degree ordering) denir.

::: algorithm alg:spm-min-degree (Yok etme çizgesinde en küçük derece)
1. $G \leftarrow G(A)$
2. $t = 1, \dots, n$ için
3. | $v \leftarrow$ $G$'nin en küçük dereceli bir köşesi, eşitlikte en düşük numaralı
4. | $v$'ye $t$ numarasını verin
5. | $v$'nin komşularını ikişer ikişer birleştirin ve $v$'yi $G$'den çıkarın
:::

Paketin `MinDegree` programı, yok etme çizgesini her köşe için bir komşu kümesiyle ve (derece, köşe) ikililerinden oluşan bir yığınla tutar. Eski ikililer yığından çıktığında onları atlar.

Örnek: @fig:spm-graph içindeki çizgeyi alın. 1 ve 5 köşelerinin derecesi 3, diğerlerinin derecesi 2'dir. Kural 2'yi alır ve 1 ile 3'ü birleştirir, sonra 3'ü alır ve 1 ile 4'ü birleştirir. Sonra 4'ün komşuları 1 ve 5'tir ve bunlar zaten birleşiktir. Kural 1, 5, 6, 7, 8 ile devam eder. $2, 3, 4, 1, 5, 6, 7, 8$ sıralamasında 4 dolgu ayrıtı vardır ve $L$'nin 21 sıfır olmayan elemanı vardır. Doğal sıralamada bu sayı 24'tür.

::: proposition prop:spm-arrow (Ok matrisi) {lean="none: the counts of fill assume no cancellation, and the statement about minimum degree is about an algorithm in pseudocode"}
$A$, $n \ge 3$ mertebeli simetrik pozitif tanımlı bir matris olsun. Köşegeninde ve bir satır ile bir sütununda sıfır olmayan elemanlar bulunsun, başka yerde sıfır olsun. Yoğun satır ve sütun ilk gelirse $L$ doludur ve $(n - 1)(n - 2)/2$ dolgu elemanı vardır. Bunlar son gelirse $L$, $A$'nın alt üçgeninin $2n - 1$ sıfır olmayan elemanına sahiptir ve dolgu yoktur. En küçük derece, dolgusuz bir sıralama verir.
:::

::: proof
Çizge, merkezi $h$ olan bir yıldızdır. $h = 1$ ise her $i > j \ge 2$ ikilisi $i, 1, j$ dolgu yoluyla birleşir. Bunlar $\binom{n - 1}{2}$ dolgu elemanıdır. $h = n$ ve $j < i < n$ ise $i$'den $j$'ye giden her yol $n > j$ üzerinden geçer, bu yüzden $l_{ij} = 0$ olur. Son madde için $h$ dışındaki her köşenin derecesi 1'dir. Bunlardan birini yok etmek dolgu oluşturmaz ve daha küçük bir yıldız bırakır. Böylece kural, iki köşe kalana kadar diğer köşeleri önce çıkarır.
:::

@fig:spm-arrow içindeki resim iki uç sıralamayı gösterir.

::: figure fig:spm-arrow {fig=c3-spm-arrow width=0.95}
8 mertebeli ok matrisi. (a) Yoğun satır ve sütun önce: $L$ doludur, 36 sıfır olmayan elemanı vardır ve bunların 21'i dolgudur (vurgulu). Yok etme ağacı $1, 2, \dots, 8$ yoludur. (b) Yoğun satır ve sütun sonda: $L$, $A$'nın 15 sıfır olmayan elemanına sahiptir ve dolgu yoktur. Yok etme ağacı bir yıldızdır ve 8, diğer her köşenin ebeveynidir.
:::

\(a) resmindeki yol hiçbir paralel işe izin vermez. (b) resmindeki yıldız ilk yedi sütunun aynı anda hesaplanmasına izin verir. Bir ağaçta en küçük derece dolgu oluşturmaz: bir yaprağın derecesi 1'dir ve çıkarılması bir ağaç bırakır. Izgarada her sıralama dolgu oluşturur ve en küçük derece bir sezgisel yöntemdir. $30 \times 30$ ızgarada 10 351 sıfır olmayan eleman verir. Bu, dört sıralamamız arasındaki en azdır (@fig:spm-orderings). $100 \times 100$ ızgarada 221 032 sıfır olmayan eleman ve 15 328 720 flop verir. Bu da yine dördünün en iyisidir.

## Bölüm çizgeleri ve yaklaşık dereceler

Yukarıdaki programın, kötü büyüyen iki maliyeti vardır. Yok etme çizgesi dolgu ayrıtlarını kazanır, bu yüzden bellek ihtiyacı büyür. Ayrıca her adımdan sonra bütün komşuların dereceleri değişir.

Yok edilen bir köşenin komşuları bir klik oluşturur. $d$ köşeli bir kliğin $d(d - 1)/2$ ayrıtı vardır ama onu $d$ köşelik bir liste tanımlar. Bölüm çizgesi, eleman adı verilen bu tür listeleri tutar. İki köşe, $G(A)$ içinde birleşikse ya da bir eleman paylaşıyorsa birleşiktir. Bölüm çizgesi hiçbir zaman $G(A)$'dan fazla bellek gerektirmez [@georgeliu1981, Bölüm 5].

P. Amestoy, T. Davis ve I. Duff'ın yaklaşık en küçük derece yöntemi, her dereceyi güncellemesi ucuz olan bir üst sınırla değiştirir [@amestoy1996]. Aynı komşulara sahip köşeleri de birlikte yok eder. Sıralamaları neredeyse tam en küçük dereceninkiler kadar iyidir ve çok daha hızlıdır. AMD ve türevleri, birçok seyrek çözücünün varsayılan sıralamalarıdır.

En iyi sıralama neden hesaplanmıyor? M. Yannakakis 1981'de bu problemin NP-tam olduğunu ispatladı: bir desen ve bir $m$ sayısı verilince, en çok $m$ dolgu elemanı olan bir sıralama var mı [@yannakakis1981]? Bu yüzden seyrek çözücüler sezgisel yöntemler kullanır. Sonraki kısım, ızgara için ispatlanabilir biçimde iyi olan bir yöntem verir.

::: check chk:spm-min-degree
1. En küçük derece, $3 \times 3$ ızgarada hangi köşeyi ilk alır ve hangi dolgu ayrıtını oluşturur?
2. Markowitz çarpımı $(r_i - 1)(c_j - 1)$ değerinin, LU'nun bir adımındaki dolgu elemanı sayısını sınırladığını gösterin.
3. En küçük derece, @fig:spm-graph içindeki çizgede ilk olarak 2 köşesini alır. İlk olarak 1 köşesini alsaydı hangi dolgu ayrıtlarını oluştururdu?
:::
