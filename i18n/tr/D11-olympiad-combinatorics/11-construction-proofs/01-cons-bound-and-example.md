---
title: Bir sınır ve bir örnek
source: content/D11-olympiad-combinatorics/11-construction-proofs/01-cons-bound-and-example.md
source_hash: "8ce9a866"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Belirli bir özelliğe sahip en büyük sayıyı soran bir problemin iki yarısı vardır. Cevabın $N$ olduğunu varsayalım. Sınır, hiçbir nesnenin $N$'den çok olamayacağını gösterir. Örnek, tam olarak $N$ tane olan bir nesnedir. Biri olmadan öbürü yetmez. Örneği olmayan bir sınır fazla cömert olabilir, sınırı olmayan bir örnek ise fazla küçük olabilir. İki yarı çoğu zaman farklı fikirler kullanır ve bir deneme ikisinden birinde başarısız olabilir.

## Satranç tahtasında şahlar

::: example ex:cons-kings (Birbirine saldırmayan şahlar)
Bir şah, kendi hücresinin çevresindeki sekiz hücreye saldırır. $8 \times 8$ bir tahtaya hiçbir şah bir başkasına saldırmayacak biçimde en çok kaç şah koyabiliriz?

*Sınır.* Tahtayı $2 \times 2$ hücrelik 16 bloğa bölün. Bir bloğun herhangi iki hücresi, bir kenarda ya da bir köşede birbirine değer. Bu yüzden her blokta en çok bir şah bulunur. Demek ki en çok 16 şah sığar.

*Örnek.* Satırı ve sütunu 1'den başlayarak sayıldığında ikisi de tek olan her hücreye bir şah koyun. Böyle iki hücre, satırda ya da sütunda en az 2 fark eder. Bu yüzden bu 16 şahtan hiçbir ikisi birbirine saldırmaz.

Cevap 16'dır. Sınır ile örnek buluşur. Sınırdaki bloklar, bir örneğin nasıl görünmesi gerektiğini de gösterir: her blokta bir şah.
:::

Yukarıdaki örneği tahmin etmek kolaydı. Olimpiyat örneklerinin çoğu öyle değildir. İyi bir yöntem, sınıra bakmak ve onun ne zaman kesin olduğunu sormaktır. Sınırın bir şey kaybedebileceği her adım, iyi bir örneğin neyi sağlaması gerektiğini söyler. Burada hiçbir blok boş kalmamalıdır.

## 2014'ün kaleleri

$n \times n$ bir tahtaya $n$ kalenin yerleştirilmesinde, her satırda ve her sütunda tam olarak bir kale varsa yerleşime barışçıl diyelim. Satırları yukarıdan aşağıya, sütunları soldan sağa numaralandırırız.

::: proposition prop:cons-rooks (IMO 2014, Problem 2)
$n \ge 2$ bir tam sayı olsun. $n^2$ birim kareden oluşan $n \times n$ bir satranç tahtası düşünün. Bu tahtadaki $n$ kalelik bir dizilim, her satırda ve her sütunda tam olarak bir kale varsa barışçıldır. $n$ kalenin her barışçıl dizilimi için, $k^2$ birim karesinin hiçbirinde kale bulunmayan bir $k \times k$ kare bulunacak şekildeki en büyük pozitif tam sayı $k$'yı bulun.

Bu, Cape Town'da yapılan olimpiyatın 2. problemidir [@imo2014]. Cevap $k = \lfloor \sqrt{n - 1} \rfloor$'dir.
:::

İspattan önce küçük durumlara bakalım. $n = 2$ ve $n = 3$ için cevap 1'dir ve her zaman boş bir hücre vardır. $n = 4$ için cevap yine 1'dir, yani 4 kalelik bazı yerleşimlerde boş $2 \times 2$ kare kalmaz. $n = 5$ için cevap 2 olur. Sıçramalar $n = 2, 5, 10, 17, \dots$ değerlerinde gelir, yani karelerden bir fazlasında. Demek ki cevap ancak ve ancak $k^2 + 1 \le n \le (k + 1)^2$ ise $k$'dır.

::: proof
$k = \lfloor \sqrt{n - 1} \rfloor$ olsun. Bu durumda $k \ge 1$, $k^2 \le n - 1$ ve $(k + 1)^2 \ge n$ olur.

*Sınır: her barışçıl yerleşim boş bir $k \times k$ kare bırakır.* 1. sütunun kalesi $r$ satırında dursun. $r$ satırını içeren ardışık $k$ satır seçin. $k \le n$ olduğu için bu mümkündür. Bu satırlarda $k$ kale vardır. Bunlardan biri 1. sütundadır, diğer $k - 1$ kale başka sütunlardadır. $k^2 + 1 \le n$ olduğundan $2, 3, \dots, k^2 + 1$ sütunları vardır. Bunlar, ardışık $k$ sütundan oluşan $k$ blok oluşturur. $k - 1$ kale bu blokların en çok $k - 1$ tanesine rastlar. Yani bir blokta, seçilen satırlarda hiç kale yoktur ve seçilen satırlarla bu blok boş bir $k \times k$ kare oluşturur. @fig:cons-opening solda bunu gösteriyor.

*Örnek: bazı barışçıl yerleşimler boş bir $(k + 1) \times (k + 1)$ kare bırakmaz.* $m = k + 1$ yazalım, böylece $m^2 \ge n$ olur. Önce $n = m^2$ olsun ve bu adım için satırları ve sütunları 0'dan $m^2 - 1$'e kadar numaralandıralım. Her satır, $0 \le i, j \le m - 1$ olmak üzere $im + j$ biçimindedir. $im + j$ satırının kalesini $jm + i$ sütununa koyun. $(i, j)$'den $(j, i)$'ye giden fonksiyon bire bir eşlemedir, dolayısıyla her sütunda bir kale bulunur.

Ardışık $m$ satır alın. Bunlar bir $i$ ve $j_0$ için, $j = j_0, \dots, m - 1$ olmak üzere $im + j$ satırları ve ardından $j = 0, \dots, j_0 - 1$ olmak üzere $(i + 1)m + j$ satırlarıdır. Bu satırların kaleleri şu sütunlarda durur:

$$
i + 1, \ m + i + 1, \ \dots, \ (j_0 - 1)m + i + 1, \quad j_0 m + i, \ \dots, \ (m - 1)m + i.
$$

Bu listede komşular $m$ ya da $m - 1$ kadar fark eder. İlk sütun en çok $m - 1$'dir. $j_0 = 0$ ise ilk sütun $i \le m - 1$'dir. $j_0 \ge 1$ ise $(i + 1)m$ satırı var olduğundan $i \le m - 2$ ve $i + 1 \le m - 1$ olur. Son sütun $(m - 1)m + i \ge m^2 - m$'dir. Şimdi $0 \le c \le m^2 - m$ olmak üzere ardışık $m$ sütun alın: $c, c + 1, \dots, c + m - 1$. Kalelerin bulunduğu ilk sütun en çok $c + m - 1$, sonuncusu en az $c$'dir. Bu $m$ sütunun hiçbiri kale sütunu olmasaydı, listede iki komşu $m$'den çok fark ederdi. Bu imkânsızdır. Demek ki her $m \times m$ kare bir kale içerir.

Şimdi $n < m^2$ olsun. $m^2$ için kurulan tahtanın sol üst $n \times n$ köşesini, kaleleriyle birlikte alın. Köşenin bazı satırları ve bazı sütunları kalesini kaybeder. Köşedeki kalelerin sayısı, $n$ eksi boş satır sayısına eşittir ve $n$ eksi boş sütun sayısına da eşittir. Yani köşede boş satır sayısı boş sütun sayısına eşittir. Bunları ikişer ikişer eşleyin ve her ikilinin kesiştiği kareye yeni bir kale koyun. Sonuç, $n$ kalelik barışçıl bir yerleşimdir. Bu yerleşimin her $m \times m$ karesi büyük tahtanın da bir $m \times m$ karesidir ve büyük tahtanın, koruduğumuz bir kalesini içerir. Burada $m \le n$ gerekir. Bu doğrudur, çünkü $m - 1 = k \ge 1$ ve $n > (m - 1)^2 \ge m - 1$.
:::

@fig:cons-opening sağ tarafta $m = 3$ için örneği gösteriyor. Kaleler üçer sütunluk adımlarla yükselir ve üçer satırlık her grup, üçer sütunluk her bloğa rastlar. Sınır bize neyi hedefleyeceğimizi söyledi: sınırdaki $k$ bloğun hepsi hiçbir zaman boş olmamalıdır, bu yüzden ardışık herhangi $m$ satırın kaleleri dağınık durmalıdır.

$n = m^2$ durumu, bir örneğin nasıl bulunacağını da gösterir. Sınırın ispatı ardışık $k$ satırı ve $k$ sütunluk blokları kullandı. Sınırın kesin olduğu bir örnekte, ardışık $m$ satırın her kümesi, ardışık $m$ sütunluk her bloğa rastlamalıdır. Satırlar ve sütunlar aynı rolü oynar, bu da $i$ ile $j$'nin yer değiştirmesini akla getirir.

::: check chk:cons-bound-and-example
1. $8 \times 8$ bir tahtadaki, hiçbiri birbirine saldırmayan 16 şahın, @ex:cons-kings içindeki 16 bloğun her birini bir kez kullanması gerektiğini gösterin.
2. $n = 9$, $10$ ve $17$ için $\lfloor \sqrt{n - 1} \rfloor$ kaçtır?
3. $m = 2$ için, örnekteki $0, 1, 2, 3$ satırlarının her birinin kalesini yazın ve her $2 \times 2$ karenin bir kale içerdiğini kontrol edin.
4. Sınırın ispatı $k^2 \le n - 1$ koşulunu, yalnızca $k^2 \le n$ yerine nerede kullanır?
:::
