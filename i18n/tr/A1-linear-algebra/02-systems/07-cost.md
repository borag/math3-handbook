---
title: Maliyet ve kesinlik
source: content/A1-linear-algebra/02-systems/07-cost.md
source_hash: "fbbfea64"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kurşun kalem üç denklemi birkaç dakikada çözer. Bir hava durumu modeli, bir köprü analizi ya da bir istatistiksel modelin eğitimi binlerce ya da milyonlarca bilinmeyenli sistemleri çözer. Bu durumda kalemin hiç karşılaşmadığı iki soru ortaya çıkar. Bu ne kadar sürecek? Ve her sayı bir bilgisayarın tuttuğu 16 kadar basamağa yuvarlandığında cevap ne kadar yanlış olacak? Bu kısım birinci soruyu yok etme için cevaplar ve ikinci sorunun ilk örneklerini gösterir.

## İşlemleri saymak

Bir algoritmanın işini, yaptığı aritmetik işlemlerin sayısıyla ölçeriz: sayıların toplanması, çıkarılması, çarpılması ve bölünmesi. Bilgisayarda bunlar kayan noktalı sayılar üzerindeki işlemlerdir ve her birine **flop** denir. Flop saymak, sayıları bellekte taşımak için harcanan zamanı yok sayar. Bu zaman gerçek makinelerde çok önemlidir. Yine de sayım, sürenin problemin boyutuyla nasıl büyüdüğünü öngörür.

::: proposition prop:elimination-count (Yok etmenin maliyeti)
$n \times n$ bir sistemde, sağ taraf dâhil, ileri doğru yok etme hiçbir pivot sıfır olmadığında $(n - 1)n(4n + 7)/6$ aritmetik işlem kullanır. Geriye doğru yerine koyma ise $n^2$ işlem kullanır.
:::

::: proof
Bir pivot için yapılan işi sayalım. Pivotun altında $j$ satır varsa, pivot matriste sağında $j$ sütun daha olan bir sütunda durur ve sağ taraf için bir sütun daha vardır. Altındaki $j$ satırın her biri için yok etme çarpanı hesaplar (bir bölme). Sonra çarpan çarpı pivot satırını, pivotun sağındaki $j$ elemandan (her biri için bir çarpım ve bir fark, yani $2j$ işlem) ve sağ taraftan (2 işlem) çıkarır. Pivotun altındaki eleman tasarım gereği 0 olur ve hiçbir işlem gerektirmez. Böylece her satır $2j + 3$ işlem tutar ve pivot $j(2j + 3)$ işlem tutar. Pivotların altında sırasıyla $j = n - 1, n - 2, \dots, 1, 0$ satır vardır ve

$$ \sum_{j=1}^{n-1} j(2j + 3) = 2 \cdot \frac{(n - 1)n(2n - 1)}{6} + 3 \cdot \frac{(n - 1)n}{2} = \frac{(n - 1)n\,(4n + 7)}{6}, $$

olur. Bu, ilk $n - 1$ karenin toplamı ve ilk $n - 1$ sayının toplamı formüllerinden çıkar. Geriye doğru yerine koymada, $i$. satır için @alg:back-substitution algoritmasının 2. adımı $n - i$ çarpım ve $n - i$ fark kullanır, 3. adım da bir bölme kullanır. Toplam $2(n - i) + 1$ işlemdir. $i = 1, \dots, n$ üzerindeki toplam $2(0 + 1 + \dots + (n - 1)) + n = (n - 1)n + n = n^2$ olur.
:::

Lean iki sayımı ispattaki toplamlarla tanımlar ve iki formülü kontrol eder:

::: lean prop:elimination-count
:::

Ana örnek için, $n = 3$ olduğunda, yok etme $2 \cdot 3 \cdot 19/6 = 19$ işlem, geriye doğru yerine koyma 9 işlem kullanır. Bunları @ex:elimination-three içinde sayabilirsiniz. Büyük $n$ için yok etmenin sayısı baş terimi olan $\frac{4}{6}n^3 = \frac{2}{3}n^3$'e yakındır ve geriye doğru yerine koymanın $n^2$ işlemi onun yanında küçüktür. Çözmenin maliyeti boyutun küpü gibi büyür: bilinmeyen sayısı iki katına çıkınca maliyet yaklaşık sekiz katına çıkar. 1000 bilinmeyenli bir sistem yaklaşık 670 milyon işlem ister, bir milyon bilinmeyenli bir sistem ise yaklaşık $7 \times 10^{17}$ işlem. Uygulamadaki büyük sistemlerin matrisleri çoğunlukla sıfırlardan oluşur ve sıfırları atlayan yöntemler C3 Sayısal Doğrusal Cebir cildinin konusudur.

@fig:elimination-cost sayımı bir ölçümün yanına koyar. Sağ panel, örneklerdeki Go fonksiyonu `Solve`'un rastgele $n \times n$ sistemler için harcadığı zamanı gösterir. Ölçüm, başka işlerin de kullandığı bir sunucunun tek çekirdeğinde yapılmıştır. $n = 400$ ile $n = 800$ arasında süre 0.12 saniyeden 1.07 saniyeye çıkar, yani yaklaşık 9 kat artar. $n = 800$ için sayım $3.4 \times 10^8$ işlemdir, yani makine her saniye bunlardan yaklaşık $3 \times 10^8$ tanesini yapmıştır. İşi makinenin belleği çevresinde düzenleyen kütüphane rutinleri aynı sayıda işlemi çok daha hızlı yapar; küpü değiştirmezler.

::: figure fig:elimination-cost {fig=a1-elimination-cost width=0.8}
$n$ denklemi yok etme ve geriye doğru yerine koymayla çözmenin maliyeti, logaritmik ölçeklerde. (a) İşlemlerin kesin sayısı, $(n - 1)n(4n + 7)/6 + n^2$, noktalarla ve $\frac{2}{3}n^3$ doğruyla gösterilmiştir. (b) Go fonksiyonu `Solve`'un paylaşılan bir sunucuda ölçülen süresi, eğimi 3 olan bir doğruyla birlikte: $n$ iki katına çıkınca süre yaklaşık 8 katına çıkar.
:::

## Kesin aritmetik

Bu bölümdeki her sistemin katsayıları tam sayıydı ve kesirlerle hiç hata yapmadan hesap yaptık. Bir bilgisayar da aynısını yapabilir. Go fonksiyonu `RREFRat`, `math/big` paketinin sayılarıyla yazılmış @alg:gauss-jordan algoritmasıdır. Bu sayılar, payları ve paydaları gerektiği kadar büyüyen kesin kesirlerdir. Hiçbir eleman yuvarlanmadığı için elemanları sıfırla kesin olarak karşılaştırır ve sıfırdan farklı her eleman pivot olabilir. Bunun dışında `rref_rat.go` içindeki kodu, satır satır `RREF` fonksiyonunun koduyla aynıdır.

Kesin aritmetiğin bir bedeli vardır. Bir kesir iki tam sayıdır ve yok etmede bunların basamakları her adımda büyüyebilir. Bu yüzden hesap ilerledikçe her işlem yavaşlar. Aşağıda bir test örneği olarak ele alınan Hilbert matrisinde, $13 \times 13$ bir sistem üzerindeki kesin yok etme, payları ya da paydaları 16 basamaklı kesirlerden geçer. Oysa matrisin elemanları $1/25$ gibi kesirlerdir. Kesin yok etme, cebirin küçük sistemleri için ve cevapları kontrol etmek için doğru araçtır. Bu bölümün testleri kayan noktalı kodu böyle kontrol eder. Elemanları baştan kesin olmayan, ölçülmüş verilerden gelen büyük sistemler için araç kayan noktadır.

## Yuvarlama

Bir `float64` sayısı yaklaşık 16 anlamlı ondalık basamak tutar. Her işlemin sonucu bu türden en yakın sayıya yuvarlanır ve aradaki fark bir **yuvarlama hatası**dır (round-off error). Tek bir yuvarlama zararsızdır: on altıncı basamakta bir hatadır. Tehlike, yok etmenin hataları büyütebilmesidir.

İşte en küçük örnek. Şu sistemi çözün:

$$ \begin{aligned} 10^{-20}\,x_1 + x_2 &= 1 \\ x_1 + x_2 &= 2 \end{aligned} $$

Kesin çözüm $(1, 1)$'e yakındır: $x_1 = 1/(1 - 10^{-20})$ ve $x_2 = (1 - 2 \cdot 10^{-20})/(1 - 10^{-20})$. Çok küçük $10^{-20}$ pivotuyla yok etme, $10^{20}$ çarpanını kullanır ve ikinci satırı $(0,\; 1 - 10^{20} \mid 2 - 10^{20})$ olarak üretir. `float64` içinde hem $1 - 10^{20}$ hem de $2 - 10^{20}$, $-10^{20}$'ye yuvarlanır. Bu yüzden geriye doğru yerine koyma $x_2 = 1$ verir ve sonra $10^{-20}x_1 = 1 - x_2 = 0$ olur, yani $x_1 = 0$. $(0, 1)$ cevabının ilk elemanı yanlıştır, hem de her basamağıyla. İkinci denklemin 1'i ve 2'si, kendilerinden $10^{20}$ kat büyük bir sayıya eklendiklerinde kayboldu.

Şimdi önce satırların yerini değiştirin, böylece pivot 1 olsun. Çarpan $10^{-20}$ olur, ikinci satır $(0,\; 1 - 10^{-20} \mid 1 - 2 \cdot 10^{-20})$ olur ve bu $(0, 1 \mid 1)$'e yuvarlanır. Geriye doğru yerine koyma $x_2 = 1$ ve $x_1 = 2 - 1 = 1$ verir ve 16 basamağın hepsi doğrudur. Bu yer değiştirmenin arkasındaki kural **kısmi pivotlama**dır (partial pivoting): her sütunda, pivot olarak o anki satırda ya da altında mutlak değeri en büyük olan elemanı alın ve satırını yukarı taşıyın. O zaman her çarpanın mutlak değeri en çok 1 olur ve hiçbir satır bir başkasına çok büyük bir katıyla eklenmez. `RREF`'in `pivot` bölgesi bu seçimi yapar ve `Solve`, `pivoting` argümanı doğru olduğunda bunu yapar. Paketin testi bu örneği iki yolla da çalıştırır ve $(0, 1)$ ile $(1, 1)$ elde eder. Kısmi pivotlama bir garanti değildir, ama uygulamada karşılaşılan matrisler için kararlıdır ve standart kütüphane rutinleri onu kullanır [@trefethenbau1997, Ders 20 ile 22 arası].

Pivotlama, kendi içinde duyarlı olan bir problemi kurtaramaz. Neredeyse paralel iki doğru, bir doğru biraz kaydığında çok uzağa giden bir noktada kesişir. $x + y = 2$ ve $x + 1.2y = 2.2$ doğruları $(1, 1)$ noktasında kesişir. İkinci sağ tarafı yüzde 2 hatayla $2.25$ yapın, doğrular $(0.75, 1.25)$ noktasında kesişir, yani hata yüzde 25 olur. @fig:roundoff bunun nedenini gösterir. Her sağ taraf yalnızca $0.1$ doğrulukla biliniyorsa, iki denklemi de bu doğrulukla sağlayan noktalar, yaklaşık $(-0.1, 2)$ noktasından $(2.1, 0)$ noktasına uzanan uzun ve ince bir bölgeyi doldurur. Bölgedeki her nokta $(1, 1)$ kadar iyi bir cevaptır ve hiçbir yöntem, kesin olsun olmasın, bunları birbirinden ayıramaz.

::: figure fig:roundoff {fig=a1-roundoff width=0.8}
Her sağ tarafta $0.1$ hatayla iki denklemi sağlayan noktalar. (a) Geniş bir açıyla kesişen doğrularda bölge küçüktür ve $(1, 1)$ çözümü iyi belirlenmiştir. (b) Neredeyse paralel olan $x + y = 2$ ve $x + 1.2y = 2.2$ doğrularında bölge yaklaşık $(-0.1, 2)$ noktasından $(2.1, 0)$ noktasına uzanır.
:::

Daha büyük sistemlerde aynı şey, bizi uyaracak bir resim olmadan olur. Hilbert, elemanları $h_{ij} = 1/(i + j - 1)$ olan $H$ matrisini 1894'te Legendre polinomları üzerine bir makalede inceledi [@hilbert1894] ve bu matris o zamandan beri sayısal yöntemler için bir test olarak kullanıldı [@higham2002, Bölüm 28]. @fig:roundoff içindeki resmin (b) panelinde iki doğru paralel olmaya nasıl yakınsa, bu matrisin sütunları da birbirinin bileşimi olmaya öyle yakındır. @fig:hilbert-digits, $H\mathbf{x} = \mathbf{b}$ sistemini çözer. Burada $\mathbf{b}$, kesin çözüm $(1, 1, \dots, 1)$ olacak biçimde seçilmiştir ve çözüm `float64` içinde kısmi pivotlu yok etmeyle bulunur. Sonra cevabın doğru basamakları sayılır. $n = 2$ için yaklaşık 15 basamak doğrudur. $n$ her bir arttığında bir basamaktan fazla kaybedilir. $n = 10$ için üç basamak kalır ve $n = 13$ için hiç kalmaz. Kesin aritmetik her boyutta her basamağı bulur. Bölüm 13, bir sistemin duyarlılığını koşul sayısı denen bir sayıyla ölçer ve C3 bunu daha da ileri götürür.

::: figure fig:hilbert-digits {fig=a1-hilbert-digits width=0.55}
$n \times n$ Hilbert matrisi için $H\mathbf{x} = \mathbf{b}$ çözümündeki doğru ondalık basamaklar. Hesap `float64` içinde, kısmi pivotlamayla yapılmıştır. Kesin çözüm $(1, \dots, 1)$'dir. Kesin aritmetik bütün basamakları bulur. Kayan noktalı aritmetik ise $n$'deki her adım için yaklaşık bir basamak kaybeder ve $n = 13$ için hiç basamak kalmaz.
:::

::: pitfall pit:tolerance
Kayan noktada, sıfır olması gereken bir eleman çoğu zaman $10^{-17}$ gibi küçük bir sayıdır. Onu pivot olarak almak $10^{17}$ civarında çarpanlar ve anlamsız sonuçlar verir. `RREF`'in bir tolerans alıp küçük elemanları sıfır saymasının nedeni budur. Kayan noktada hesaplanan bir rankın bu toleransa bağlı olmasının nedeni de budur.
:::

::: pitfall pit:exact-is-not-true
Kesin aritmetik, yazdığınız sistemin kesin çözümünü verir. Katsayılar ölçümlerden geldiyse, @fig:roundoff içindeki (b) panelinin gösterdiği gibi bu çözüm istediğiniz çözümden uzak olabilir. Hiçbir yöntem, veride hiç bulunmayan basamakları geri getiremez.
:::

::: check chk:cost
1. $n = 2$ için ileri doğru yok etme kaç işlem kullanır? Bunları $ax + by = e$, $cx + dy = f$ üzerinde sayın.
2. 500 denklemli bir sistemi çözmek 0.1 saniye sürüyor. Aynı yöntemle 2000 denklemli bir sistem yaklaşık ne kadar sürer?
3. Kısmi pivotlama, $\left[\begin{smallmatrix} 1 & 2 \\ -3 & 1 \end{smallmatrix}\right]$ matrisinin ilk pivotu olarak hangi elemanı seçer?
4. $x + y = 2$ ve $x + 1.01y = 2.01$ doğruları $(1, 1)$ noktasında kesişir. İkinci sağ taraf $2.02$ olursa nerede kesişirler?
:::
