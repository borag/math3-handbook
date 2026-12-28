---
title: Kısmi, kale ve tam pivotlama
source: content/C3-numerical-linear-algebra/03-lu-cholesky/03-luc-pivoting.md
source_hash: "719eec7a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

C1 iki pivotlama stratejisi tanımladı (@sec:dls-pivoting). Kısmi pivotlama her adımda tek bir sütunu tarar, toplamda yaklaşık $n^{2}/2$ karşılaştırma yapar ve büyüme çarpanı $\rho_n$, $2^{n - 1}$ değerine ulaşabilir (@prop:dls-growth-bound). [[complete-pivoting|Tam pivotlama]], bütün etkin bloğu tarar, yaklaşık $n^{3}/3$ karşılaştırma yapar ve Wilkinson sınırı
$$ \rho_n \le f(n) = n^{1/2} \bigl( 2 \cdot 3^{1/2} \cdot 4^{1/3} \cdots n^{1/(n - 1)} \bigr)^{1/2} $$ {#eq:luc-complete-bound}
büyümeyi sınırlar [@wilkinson1961]. Bu sınır $f(10) = 19.3$, $f(100) = 3570$ ve $f(1000) = 8.65 \cdot 10^{6}$ verir. Bu kısım ikisinin arasında yer alan bir strateji ekler ve üçünü karşılaştırır.

## Kale pivotlama

::: definition def:luc-rook (Kale pivotlama)
Yok etmenin $k$. adımında **kale pivotlama** (rook pivoting), pivot olarak etkin bloğun, hem kendi satırında hem de kendi sütununda mutlak değerce en büyük olan bir elemanını alır. Bunu sütunlarla satırlar arasında gidip gelen bir aramayla bulur. $k$. sütundan ve onun en büyük elemanından başlayın. Sonra bu elemanın satırındaki en büyük elemanı, sonra da yeni elemanın sütunundaki en büyük elemanı alın. Bir eleman hem satırında hem sütununda en büyük olana kadar böyle sürdürün. Pivotu $(k, k)$ konumuna getirmek için satırların ve sütunların yeri değiştirilir. Sonuç, tam pivotlamada olduğu gibi $PAQ = LU$ olur.
:::

::: lean def:luc-rook
:::

Ad satrançtan gelir: arama bir kale gibi hareket eder. Pivotun bloğun en büyük elemanı olması gerekmez. Yine de pivotun sütunundaki çarpanlar, kısmi pivotlamadaki gibi $\lvert l_{ik} \rvert \le 1$ koşulunu sağlar ve satırındaki $u_{kj}/u_{kk}$ oranlarının büyüklüğü de en çok 1'dir.

Her hareket, bir öncekinden kesinlikle daha büyük bir elemana gider. Bu yüzden arama, taradığı bir satıra ya da sütuna bir daha dönmez. $k$. adımda bloğun en çok $n - k + 1$ satırını ve $n - k + 1$ sütununu tarar ve en kötü durumda toplam yaklaşık $\frac{2}{3} n^{3}$ karşılaştırma yapılır. Bu, tam pivotlamanın mertebesidir. Uygulamada arama birkaç taramadan sonra durur.

`TestRandomGrowth` testi, bağımsız standart normal elemanlı rastgele matrisleri ayrıştırır. Ortalama olarak kale pivotlama adım başına $n = 10$ için 2.53, $n = 50$ için 2.86, $n = 100$ için 3.02 ve $n = 200$ için 3.14 satır ve sütun tarar. Kısmi pivotlama adım başına tek bir sütun tarar. Kale pivotlama ise her zaman en az sütunu ve bir satırı tarar. Yani kale pivotlama, kısmi pivotlamanın yaklaşık üç katı karşılaştırmaya mal olur.

Wilkinson matrisinde kale pivotlama büyümeyi durdurur. 1. adımda 1. sütunun her elemanının büyüklüğü 1'dir ve satır araması daha büyük bir eleman bulamaz, bu yüzden pivot $w_{11}$ olur. 2. adımda son sütun, 1. adımın oluşturduğu büyüklüğü 2 olan elemanları taşır, bu yüzden satır araması pivotu oraya taşır. Bundan sonra ikiye katlanma durur ve @fig:luc-growth-wilkinson, tam pivotlamada olduğu gibi her $n$ için büyümenin 2 olduğunu gösterir.

Kale pivotlamada en kötü durum diğer ikisinin arasında yer alır. $\rho_n \le 1.5 \, n^{\frac{3}{4} \ln n}$ sınırı 1997'de ispatlandı [@foster1997]. Bu sınırın üssü, Wilkinson sınırı @eq:luc-complete-bound için olanın üç katıdır; $n = 100$ için 3570'e karşı $1.2 \cdot 10^{7}$ eder. Ama $2^{n - 1}$'den çok daha yavaş büyür.

## Uygulamada büyüme

::: proposition prop:luc-growth-order (Üç stratejinin büyümesi) {lean="none: the bounds for complete and rook pivoting rest on analyses that the text quotes without proof, and Mathlib has no elimination with pivoting"}
Her matris ve her $k$ için üç stratejinin çarpanları da $\lvert l_{ik} \rvert \le 1$ koşulunu sağlar. Bu yüzden etkin blok, her adımda en büyük elemanını en çok iki katına çıkarır ve $\rho_n \le 2^{n - 1}$ olur. Tam pivotlama @eq:luc-complete-bound sınırını, kale pivotlama ise $\rho_n \le 1.5 \, n^{\frac{3}{4} \ln n}$ sınırını sağlar.
:::

::: proof
İlk iddia doğrudur, çünkü her pivot etkin bloğun kendi sütunundaki en büyük elemandır ve @prop:dls-growth-bound ispatı yalnızca bunu kullanır. Tam pivotlamanın sınırı Wilkinson'ındır [@wilkinson1961]: her pivotu kalan blokların determinantlarının oranı olarak yazar ve determinantları Hadamard eşitsizliğiyle sınırlar. C1 bu ispatı alıştırmalarında ister. Kale pivotlamanın sınırı, kale pivotunun daha zayıf özelliğiyle aynı fikri kullanır ve bunun için makaleye başvuruyoruz [@foster1997].
:::

Sınırlar, uygulamadaki matrisler hakkında az şey söyler. @fig:luc-growth-random, rastgele matrisler için üç stratejinin ortalama büyüme çarpanını gösterir. Her strateji kendi sınırının çok altında kalır ve sıra her $n$ için aynıdır: kısmi pivotlama en çok, tam pivotlama en az büyür; kale pivotlama ikisinin arasında yer alır.

::: figure fig:luc-growth-random {fig=c3-luc-growth-random width=0.9}
Bağımsız standart normal elemanlı rastgele matrislerde yok etmenin ortalama büyüme çarpanı; $n$ 10 ile 500 arasında, logaritmik ölçekte. Kısmi pivotlama (renkli noktalar) 1.49'dan 12.1'e, kale pivotlama (gri daireler) 1.17'den 6.88'e, tam pivotlama (siyah noktalar) 1.07'den 4.84'e büyür. Uydurulan doğruların eğimleri 0.55, 0.46 ve 0.39'dur.
:::

Logaritmik ölçekte ortalamalar doğrulara yakın durur, bu yüzden büyüme bir $n^{\alpha}$ kuvveti gibi davranır. Bu aralıkta $\alpha \approx 0.55$ kısmi, $0.46$ kale ve $0.39$ tam pivotlama içindir. L. N. Trefethen ve R. S. Schreiber daha büyük matrisleri ölçtü ve kısmi pivotlama için yaklaşık $n^{2/3}$, tam pivotlama için yaklaşık $n^{1/2}$ hızını buldu [@trefethenschreiber1990]. Bu hızlar gözlemdir, teorem değildir. `TestRandomGrowth` testi kendi rastgele matrisleriyle üç stratejinin aynı sırasını bulur; örneğin $n = 100$ için ortalamalar 5.5, 3.25 ve 2.29'dur.

Yoğun bir sistem için seçim bu nedenle kısmi pivotlamadır. Kale pivotlama küçük bir maliyetle güvence verir. Tam pivotlama ise ayrıca rankı da ortaya çıkarır. Bu kullanımı Bölüm 4 QR ile ele alır.

::: check chk:luc-pivoting
1. $\begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$ matrisinin büyüme çarpanlarını kısmi ve tam pivotlama altında hesaplayın.
2. $\begin{pmatrix} 1 & 3 \\ 2 & 1 \end{pmatrix}$ matrisinde kale pivotlama ilk pivot olarak hangi elemanı alır ve kaç taramadan sonra?
3. @eq:luc-complete-bound içindeki $f(3)$ değerini hesaplayın.
:::
