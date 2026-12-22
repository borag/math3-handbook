---
title: Aykırı değerler ve 1.5 × IQR kuralı
source: content/S13-data-and-chance/05-box-plots/03-box-outliers.md
source_hash: "5a3cd699"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3'te bir [[outlier|aykırı değer]], diğer değerlerden uzak bir değerdi. Ama ne kadar uzak, uzak sayılır? İki kişi aynı nokta grafiğine bakıp farklı düşünebilir. Bu kısımda herkese aynı cevabı veren bir kural öğreneceksiniz. Kural, kutudan olan uzaklığı çeyrekler açıklığı adımlarıyla ölçer.

## Sınırlar

::: definition def:box-fences (Sınırlar ve 1.5 × IQR kuralı) {lean="none: the school rule that marks the values more than one and a half interquartile ranges beyond the quartiles"}
$Q_1$ ve $Q_3$, nicel verinin çeyrekleri olsun ve çeyrekler açıklığı $Q_3 - Q_1$ olsun. Alt **sınır** $Q_1 - 1.5 \times (Q_3 - Q_1)$, üst sınır ise $Q_3 + 1.5 \times (Q_3 - Q_1)$ değeridir. 1.5 × IQR kuralına göre, alt sınırın altında ya da üst sınırın üstünde kalan bir değer aykırı değerdir.
:::

IQR harfleri “interquartile range”, yani çeyrekler açıklığının kısaltmasıdır. Verinin kurala göre aykırı değerleri varsa kutu grafiğini yeni bir biçimde çizeriz. Her bıyık, sınırların içindeki son değerde durur ve her aykırı değer ayrı bir nokta olur. Sınırlar son resimde çizilmez. @fig:box-outlier bunları yalnızca kuralı açıklamak için gösteriyor.

::: example ex:box-puzzle (Bir bulmaca için dakikalar)
On iki öğrenci aynı bulmacayı çözüyor. Sırasıyla 7, 5, 22, 6, 8, 4, 10, 7, 9, 5, 6 ve 8 dakikaya ihtiyaç duyuyorlar. Aykırı değerleri kurala göre bulun ve kutu grafiğini çizin.

Adım 1. Sıralayalım: 4, 5, 5, 6, 6, 7, 7, 8, 8, 9, 10, 22.

Adım 2. Ortanca $(7 + 7) \div 2 = 7$'dir. Alt yarı 4, 5, 5, 6, 6, 7 olduğundan $Q_1 = (5 + 6) \div 2 = 5.5$ olur. Üst yarı 7, 8, 8, 9, 10, 22 olduğundan $Q_3 = (8 + 9) \div 2 = 8.5$ olur.

Adım 3. Çeyrekler açıklığı $8.5 - 5.5 = 3$ ve $1.5 \times 3 = 4.5$'tir. Alt sınır $5.5 - 4.5 = 1$, üst sınır $8.5 + 4.5 = 13$'tür.

Adım 4. 1'in altında değer yok. 22 değeri 13'ün üstünde, bu yüzden aykırı değerdir. Sınırların içindeki en büyük değer 10'dur, bu yüzden sağ bıyık 10'da durur ve 22 ayrı bir nokta olarak çizilir.
:::

::: figure fig:box-outlier {fig=s13-box-outlier width=1}
12 öğrencinin bulmaca süreleri. Sınırlar 1 ve 13 dakikadır. Sağ bıyık, sınırların içindeki son değer olan 10'da durur ve aykırı değer 22 ayrı bir noktadır.
:::

::: example ex:box-not-outlier (Örnek olmayan bir durum: uzak ama sınırların içinde)
Veri 2, 4, 6, 8, 10, 12, 20 olsun. Bir nokta grafiğinde 20, diğerlerinden uzak görünür. Ortanca 8, $Q_1 = 4$ ve $Q_3 = 12$'dir. Çeyrekler açıklığı 8 ve $1.5 \times 8 = 12$'dir. Üst sınır $12 + 12 = 24$'tür. 20 değeri 24'ün altında olduğundan kurala göre aykırı değer değildir.
:::

## Kural birime bağlı değildir

Leo bulmaca sürelerini dakika yerine saniye olarak ölçüyor. Kural başka değerleri işaretler mi? İşaretlemez.

::: proposition prop:box-units (Birim değişimi aykırı değerleri korur)
$c > 0$ ve $k$ birer sayı olsun. Bir verinin her $x$ değerini $c \times x + k$ ile değiştirin. O zaman bir değer 1.5 × IQR kuralına göre eski verinin aykırı değeriyse yeni değeri de yeni verinin aykırı değeridir. Bunun tersi de doğrudur.
:::

::: proof
@prop:box-scale iki kez kullanılırsa yeni çeyrekler $c \times Q_1 + k$ ve $c \times Q_3 + k$ olur. Yeni çeyrekler açıklığı $(c \times Q_3 + k) - (c \times Q_1 + k) = c \times (Q_3 - Q_1)$ olur. Böylece yeni alt sınır $c \times Q_1 + k - 1.5 \times c \times (Q_3 - Q_1)$ olur ve bu, $L$ eski alt sınır olmak üzere $c \times L + k$ değeridir. Aynı biçimde yeni üst sınır, $U$ eski üst sınır olmak üzere $c \times U + k$ olur. $c > 0$ olduğundan $x < L$ olması ancak ve ancak $c \times x + k < c \times L + k$ olmasına denktir. Aynı biçimde $x > U$ olması ancak ve ancak $c \times x + k > c \times U + k$ olmasına denktir.
:::

Yani saniye cinsinden 22 dakika 1320 saniye olur ve yine tek aykırı değerdir. Kural, santimetre ya da metre cinsinden atlayışlar için, gram ya da kilogram cinsinden kütleler için de aynı cevabı verir.

::: pitfall pit:box-delete (Aykırı değer bir hata değildir)
Mai 22 aykırı değerini bulur ve yanlış olduğunu düşündüğü için siler. Kural bir değerin yanlış olduğunu söylemez. Yalnızca yeniden bakılması gereken değerleri işaretler. 22, 2 yerine yapılmış bir yazım hatasıysa düzeltin. Bir öğrencinin gerçekten 22 dakikaya ihtiyacı olduysa değeri tutun. O, verinin hikâyesinin bir parçasıdır.
:::

::: check chk:box-outliers
1. Bir verinin $Q_1 = 10$ ve $Q_3 = 16$ değerleri var. İki sınırı bulun.
2. 1\. sorudaki veri için 0, 3, 24 ve 30 değerlerinden hangileri aykırı değer olurdu?
3. 3, 5, 6, 6, 7, 8, 9, 30 verisinin sınırlarını ve aykırı değerlerini bulun. Sağ bıyık nerede durur?
4. Bir verinin çeyrekler açıklığı 0'dır. Kurala göre hangi değerler aykırı değerdir?
:::
