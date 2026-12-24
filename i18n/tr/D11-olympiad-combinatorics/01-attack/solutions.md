---
title: Çözümler
source: content/D11-olympiad-combinatorics/01-attack/solutions.md
source_hash: "23cdc088"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:atk-read
1. On kişi var. Bir kişi kendi elini ya da eşinin elini sıkmaz, bu yüzden en çok $10 - 2 = 8$ el kalır. 9 el sıkmak için bir kişinin eşinin elini sıkması gerekirdi.
2. Bayan Smith 3 el sıkmıştır, @prop:atk-handshake ile $n = 3$ için. Cevaplar $0, 1, \dots, 6$'dır. İspattaki gibi, 6 ile 0 eştir. Onlar eve gidince 5 ile 1, daha küçük partinin 4'ü ve 0'ı olur, yani onlar da eştir. Böylece 6'nın eşi 0, 5'in eşi 1'dir.
3. Hayır. Davetli tek bir çift olan Ayşe ve Bob varsa ve eşlerle ilgili bir kural yoksa, her kişi en çok 3 el sıkabilir. Ayşe, Bob'un ve Bay Smith'in elini sıkarsa Bayan Smith, Ayşe ve Bob'un cevapları $0, 2, 1$ olur. Bunun yerine herkes herkesin elini sıkarsa, yalnızca Ayşe ile Bob sıkmaz ve Bay Smith Bob'un elini sıkmazsa cevaplar $3, 2, 1$ olur. Bayan Smith ilk partide 0, ikinci partide 3 demiştir, bu yüzden sorunun tek bir cevabı yoktur. Eşlerle ilgili kural ispatta “8 ile 0 eştir” adımında kullanılır.
:::

::: answer chk:atk-small-cases
1. $16 = 2^4 + 0$ için $J(16) = 1$; $17 = 2^4 + 1$ için $J(17) = 3$; $31 = 2^4 + 15$ için $J(31) = 31$; $32 = 2^5 + 0$ için $J(32) = 1$. 16 ya da 32 kişilik bir oyunda çemberin her turu kişilerin yarısını eler ve sıra, hiç elenmeyen 1 numaralı kişiye geri gelir.
2. Dört nokta 4 kenar ve bir kez kesişen 2 köşegen verir: $1 + 6 + 1 = 8$ bölge. Genel konumda beş nokta, kısımda verilen kurala göre $1 + 10 + 5 = 16$ verir.
3. $n = 1, \dots, 5$ için $n!$ sayısının bölen sayıları $1, 2, 4, 8, 16$'dır ve bu, $n = 6$ için 32 olduğunu düşündürür. Ama $720 = 2^4 \cdot 3^2 \cdot 5$ sayısının $(4 + 1)(2 + 1)(1 + 1) = 30$ böleni vardır. Altıncı elemanda duran bir örüntü daha.
:::

::: answer chk:atk-guess-to-proof
1. $J(20) = 2J(10) - 1 = 9$ ve $J(21) = 2J(10) + 1 = 11$. Formül uyuyor: $20 = 16 + 4$ ve $21 = 16 + 5$.
2. 1 ağırlığı 3 konuma yerleştirilebilir. Önce, sola gitmesi gereken yerde: “1 sola, 4 sola, 2 sağa”. 4'ten sonra: “4 sola, 1 sola, 2 sağa” ve “4 sola, 1 sağa, 2 sağa”. Sonda: “4 sola, 2 sağa, 1 sola” ve “4 sola, 2 sağa, 1 sağa”. Bunların her birinde sol kefe, 4 konulduğu andan itibaren 4'ü taşır ve sağ kefe hiçbir zaman $2 + 1 = 3$'ten çok taşımaz. 4 konulmadan önce sol kefede yalnızca 1 ağırlığı vardır. Yani beşi de geçerlidir.
3. Üç. 1 ağırlığı sola gider. Sıradaki 2 ise, terazideki en ağır ağırlık odur, bu yüzden sola gider ve sonra 4 de sola gider: 1 yol. Sıradaki 4 ise sola gider ve 2 her iki kefeye de gidebilir: 2 yol.
:::

::: answer chk:atk-change
1. 11'e bölündüğünde kalanı 1 olan $1, 12, 23, \dots, 89, 100$ toplamlarını söylemek istiyorsunuz. Rakip bu toplamları söylediği sürece siz birini söyleyemezsiniz. Rakibin bu biçimde olmayan bir $t$ toplamını söylediğini varsayın. Bu biçimdeki sonraki toplam $t$'den en çok 10 fazladır, yani siz onu söyleyebilirsiniz. Bundan sonra birinci oyuncunun stratejisini oynar ve kazanırsınız.
2. $2^5 = 32$ dizgi vardır ve art arda iki 1 içermeyen $F_7 = 13$ dizgi vardır, bu yüzden $32 - 13 = 19$ dizgi 11 bloğunu içerir. 13 dizgi şunlardır: 00000; bir tane 1 içeren beş dizgi; birbirinden ayrık iki 1 içeren altı dizgi: 10100, 10010, 10001, 01010, 01001, 00101; ve 10101.
3. @prop:atk-consecutive-product ile $k = 4$ için çarpım $4! = 24$'e bölünür. $5 \cdot 6 \cdot 7 \cdot 8 = 1680$ için ispat bunu $24 \binom{8}{4} = 24 \cdot 70$ biçiminde yazar.
:::

::: answer chk:atk-generalize
1. $t(n) = \frac{7}{4} - \frac{1}{n}$ olsun. $n = 2$ için $s(2) = \frac{5}{4} = t(2)$. $s(n) \le t(n)$ ise $s(n + 1) \le \frac{7}{4} - \frac{1}{n} + \frac{1}{(n+1)^2}$ olur ve bu, $t(n + 1)$'den büyük değildir, çünkü $\frac{1}{(n+1)^2} < \frac{1}{n(n+1)} = \frac{1}{n} - \frac{1}{n+1}$. Böylece $n \ge 2$ için $s(n) \le \frac{7}{4} - \frac{1}{n} < \frac{7}{4}$ ve $s(1) = 1 < \frac{7}{4}$.
2. Yedi. $m = 3$ kiriş ve $c = 3$ kesişim vardır, bu yüzden @lem:atk-chords $1 + 3 + 3 = 7$ verir.
3. $R(7) = 1 + 21 + 35 = 57$ ve $R(8) = 1 + 28 + 70 = 99$.
:::

::: answer chk:atk-write
1. $A = \{1, 4, 5, 8, 9, 12\}$ ve $B = \{2, 3, 6, 7, 10, 11\}$. İki toplam da 39'dur, yani $78 = 1 + \dots + 12$ sayısının yarısı.
2. “Sol taraf daha hızlı büyür” iddiası bütün zorluktur ve ispatı yoktur. Bu iddia kesin hâle getirilmelidir, örneğin bir tümevarım adımı olarak: eşitsizlik $n$ için doğruysa $n + 1$ için de doğrudur. Kontrol edilmiş üç değer buna bir şey katmaz.
3. “Bayan Smith 4 el sıkmıştır. Bu koşullara uyan bir parti vardır: @fig:atk-handshake içinde çizilmiştir. Böyle her partide Bayan Smith 4 el sıkmıştır: @prop:atk-handshake ile $n = 4$ için, ispatı ...” ve ardından tümevarım gelir. Önce cevap, sonra varlık, sonra başka hiçbir sayının mümkün olmadığının ispatı gelir.
:::

## Alıştırmalar

::: solution exr:atk-josephus-values
$n = 2^m + l$ yazın. $n = 17, \dots, 24$ için $m = 4$ ve $l = 1, \dots, 8$ olur, bu yüzden $J(n) = 3, 5, 7, 9, 11, 13, 15, 17$. $100 = 64 + 36$ için $J(100) = 73$. $1000 = 512 + 488$ için $J(1000) = 977$. 18 kişi için ilk tur $2, 4, \dots, 18$'i eler ve atlanan 1'e geri gelir. Sonra $3, 7, 11, 15, 1, 9, 17, 13$ bu sırayla ayrılır ve 5 kalır: $J(18) = 5$. 19 kişi için ilk tur $2, 4, \dots, 18$'i eler, sonra 19 atlanır ve 1 ayrılır. Sonra $5, 9, 13, 17, 3, 11, 19, 15$ bu sırayla ayrılır ve 7 kalır: $J(19) = 7$.
:::

::: solution exr:atk-handshake-small
Bayan Smith $n = 3$ el sıkmıştır. Uyan bir parti: çiftler $6$ ile $0$, $5$ ile $1$, $4$ ile $2$ ve 3 ile işaretli Bayan Smith ile Bay Smith'tir. İki kişi, eş değillerse ve işaretlerinin toplamı en az 7 ise el sıkışır, Bay Smith 3 sayılır. O zaman 6, $5, 4, 3, 2, 1$ ve Bay Smith ile; 5, $6, 4, 3, 2$ ve Bay Smith ile; 4, $6, 5, 3$ ve Bay Smith ile el sıkışır. Bayan Smith $6, 5, 4$ ile, 2 numaralı kişi $6$ ve $5$ ile, 1 numaralı kişi $6$ ile el sıkışır, 0 numaralı kişi kimseyle el sıkışmaz. Sayılar işaretlendiği gibi $6, 5, 4, 3, 2, 1, 0$'dır ve Bay Smith 3 el sıkmıştır: 6'nın, 5'in ve 4'ün elleri.
:::

::: solution exr:atk-complement-digits
1. $10^4$ kod vardır ve bunların $9^4 = 6561$ tanesinde 7 yoktur. Böylece $10000 - 6561 = 3439$ kod 7 içerir.
2. Dört farklı basamaklı kodların sayısı $10 \cdot 9 \cdot 8 \cdot 7 = 5040$'tır, bu yüzden $10000 - 5040 = 4960$ kodda iki eşit basamak vardır.
3. 3 içermeyen kodlar: $9^4$; 7 içermeyen kodlar: $9^4$; ikisini de içermeyenler: $8^4$. 3'ü ya da 7'yi içermeyen kodların sayısı $2 \cdot 6561 - 4096 = 9026$'dır, çünkü ikisini de içermeyenler iki kez sayılmıştır. Böylece $10000 - 9026 = 974$ kod ikisini de içerir.
:::

::: solution exr:atk-bachet-small
30'u söyleyen oyuncu kazanır. 26'dan her hamle 27, 28 ya da 29'a götürür ve bunların her birinden sonraki oyuncu 30'u söyleyebilir. 4'er 4'er geriye giderek kazanan $30, 26, 22, \dots, 6, 2$ toplamlarını söyler: bunlar 4'e bölündüğünde kalanı 2 olan toplamlardır. Birinci oyuncu kazanır: 2'yi söyler ve her $a$ hamlesine $4 - a$ ekleyerek karşılık verir.
:::

::: solution exr:atk-josephus-binary
1. $n = 2^m + l$ ve $0 \le l < 2^m$ ise $n$'nin ikili basamakları, bir 1 ve ardından $l$'nin, başına sıfırlar eklenerek $m$ basamağa tamamlanmış yazılışıdır. 1'i sona taşımak, $l$'nin basamaklarının ardından bir 1 verir ve bu $2l + 1 = J(n)$'dir.
2. $J(n) = 2l + 1 \le 2^m + l = n$, çünkü $l + 1 \le 2^m$. Eşitlik ancak ve ancak $l = 2^m - 1$, yani $n = 2^{m+1} - 1$ ise geçerlidir.
3. $100 = (1100100)_2$ için $(1001001)_2 = 73$, sonra $(0010011)_2 = 19$, sonra $(00111)_2 = 7$ ve $J(7) = 7$. Her adım basamaklar arasındaki 1'lerin sayısını korur ve sayıyı artırmaz. Sıfırlar öne gelince basamak kaybeder ve kaybedecek bir şey kalmadığında durur, bu da yalnızca bütün basamaklar 1 olduğunda olur. Yani $n$'nin ikili basamaklarındaki 1'lerin sayısı $k$ ise $2^k - 1$'de durur.
:::

::: solution exr:atk-balance-orders
1. @lem:atk-heaviest ile yerleştirme, ancak ve ancak her adımda terazideki en ağır ağırlık solda olduğunda geçerlidir. Bir rekor, konulduğu anda terazideki en ağır ağırlıktır, bu yüzden sola gitmelidir. Rekor olmayan bir ağırlık, solda olan daha ağır bir ağırlıktan sonra gelir ve onu hangi kefeye koyarsanız koyun en ağır ağırlık değişmez. Bu yüzden her iki kefeye de gidebilir. Diğer $n - r$ ağırlığın seçimleri serbesttir, bu da $2^{n - r}$ yerleştirme verir.
2. $1, 2, 4$ sıralamasının rekorları 1, 2 ve 4'tür ve 1 yerleştirmesi vardır. $1, 4, 2$ (rekorlar 1 ve 4), $2, 1, 4$ ve $2, 4, 1$ (rekorlar 2 ve 4) sıralamalarının her birinin 2 yerleştirmesi, $4, 1, 2$ ve $4, 2, 1$ (rekor yalnızca 4) sıralamalarının her birinin 4 yerleştirmesi vardır. Toplam $1 + 2 + 2 + 2 + 4 + 4 = 15$.
:::

::: solution exr:atk-consecutive-square
1. $n(n + 3) = n^2 + 3n$ ve $(n + 1)(n + 2) = n^2 + 3n + 2$. $x = n^2 + 3n + 1$ ile çarpım $(x - 1)(x + 1) = x^2 - 1$ olur, yani çarpıma 1 eklenince $x^2$ elde edilir.
2. $n \ge 1$ için çarpım, $x = n^2 + 3n + 1 \ge 5$ olmak üzere $x^2 - 1$'dir. $(x - 1)^2 = x^2 - 2x + 1$ ile $x^2$ arasında kesin olarak yer alır, çünkü $2x - 1 > 1$. Birbirine komşu iki karenin kesin olarak arasında bir kare yoktur, bu yüzden çarpım bir kare değildir.
:::

::: solution exr:atk-bachet-general
@ex:atk-bachet içindeki gibi geriye doğru çalışın. $N$'yi söyleyen oyuncu kazanır. $N - k - 1$'den her hamle $N - k$ ile $N - 1$ arasında bir toplama götürür ve oradan sonraki oyuncu $N$'yi söyler. $k + 1$'er $k + 1$'er geriye giderek söylenecek toplamlar, $k + 1$ modülünde $N$'ye denk olanlardır. Bir $a$ hamlesine, yine 1 ile $k$ arasında olan $k + 1 - a$ ile karşılık veren bir oyuncu, böyle bir toplamı söylediyse sonrakini de söyleyebilir.

$k + 1$, $N$'yi bölmüyorsa $r$, $N$'nin $k + 1$'e bölümünden kalan olsun, yani $1 \le r \le k$. Birinci oyuncu $r$'yi söyler, $N$'ye denk toplamlara bağlı kalır ve kazanır. $k + 1$, $N$'yi bölüyorsa işaretli toplamlar $0, k + 1, 2(k + 1), \dots, N$'dir. 0 toplamı zaten söylenmiştir, bu yüzden ikinci oyuncu aynı stratejiyi izleyip kazanabilir. Birinci oyuncu hiçbir zaman işaretli bir toplamı söyleyemez, çünkü bunlar birbirinden $k + 1$ uzaktadır ve bir hamle en çok $k$ ekler.
:::

::: solution exr:atk-induction-gap
1. $2n^2 > (n + 1)^2$ adımının bir gerekçesi yoktur. Bu, $n^2 > 2n + 1$ ile, yani $(n - 1)^2 > 2$ ile denktir; bu $n \ge 3$ için geçerlidir ve $n = 1, 2$ için geçerli değildir.
2. $2^3 = 8 < 9 = 3^2$ ve $2^4 = 16 = 4^2$, bu yüzden iddia $n = 3$ ve $n = 4$ için yanlıştır. $2 > 1$ olduğu için doğru olan $n = 1$'den başlarsa aynı metin, $n \ge 1$ olan her $n$ için $2^n > n^2$ sonucuna varırdı ve bu yanlıştır. Metin adımın hiçbir yerinde $n \ge 5$ koşulunu kullanmaz ve boşluğun işareti budur.
3. **İddia.** $n \ge 5$ olan her tam sayı için $2^n > n^2$. **İspat.** $n$ üzerinden tümevarımla. $n = 5$ için $32 > 25$. $n \ge 5$ olsun ve $2^n > n^2$ varsayalım. O zaman $2^{n+1} > 2n^2 = n^2 + n^2 \ge n^2 + 5n > n^2 + 2n + 1 = (n + 1)^2$; burada $n^2 \ge 5n$ için $n \ge 5$, $5n > 2n + 1$ için $n \ge 1$ kullanılır.
:::

::: solution exr:atk-strengthen-product
1. $P_n \le \frac{1}{\sqrt{3n}}$ olsun. O zaman $P_{n+1} = P_n \frac{2n + 1}{2n + 2} \le \frac{2n + 1}{(2n + 2)\sqrt{3n}}$ olur ve adım bunun en çok $\frac{1}{\sqrt{3n + 3}}$ olmasını ister, yani $(2n + 1)^2 (3n + 3) \le (2n + 2)^2 \cdot 3n$. 3'e bölünce sol taraf $4n^3 + 8n^2 + 5n + 1$, sağ taraf $4n^3 + 8n^2 + 4n$ olur. Sol taraf $n + 1$ kadar büyüktür, bu yüzden adım her $n$ için başarısız olur.
2. $n = 1$ için $P_1 = \frac12 = \frac{1}{\sqrt4}$. $P_n \le \frac{1}{\sqrt{3n + 1}}$ ise $P_{n+1} \le \frac{2n + 1}{(2n + 2)\sqrt{3n + 1}}$ olur ve bu, $(2n + 1)^2 (3n + 4) \le (2n + 2)^2 (3n + 1)$ olduğunda en çok $\frac{1}{\sqrt{3n + 4}}$'tür. Sol taraf $12n^3 + 28n^2 + 19n + 4$, sağ taraf $12n^3 + 28n^2 + 20n + 4$'tür, bu yüzden eşitsizlik $n$ payıyla geçerlidir. Son olarak $\frac{1}{\sqrt{3n + 1}} < \frac{1}{\sqrt{3n}}$. Kısım 5'teki gibi, daha güçlü önerme tümevarıma çalışması için daha güçlü bir hipotez verir.
:::

::: solution exr:atk-greedy-split
$d$, $A$'nın toplamı eksi $B$'nin toplamı olsun. $a \ge 1$ olmak üzere $a + 3, a + 2, a + 1, a$ sayılarından önce $d = 0$ olsun. Toplamlar eşittir, bu yüzden $a + 3$, $A$'ya girer ve $d = a + 3 > 0$ olur. Sonra $a + 2$, $B$'ye girer ve $d = 1 > 0$ olur. Sonra $a + 1$, $B$'ye girer ve $d = -a < 0$ olur. Sonra $a$, $A$'ya girer ve $d = 0$ olur. Yani her dört sayılık bloktan sonra toplamlar yine eşittir.

$n = 4q$ ise $n$'den 1'e kadar olan sayılar, $a = n - 3, n - 7, \dots, 1$ olan $q$ böyle blok oluşturur ve toplamlar eşit biter. $n = 4q + 3$ ise $a = n - 3, \dots, 4$ olan $q$ blok önce gelir ve $d = 0$ bırakır. Sonra 3, $A$'ya girer ($d = 3$), 2, $B$'ye girer ($d = 1$) ve 1, $B$'ye girer ($d = 0$). Her iki durumda da toplamlar eşittir. Açgözlü bölme, @prop:atk-equal-split içindeki bölmenin öbür uçtan okunmuş hâlidir.
:::

::: solution exr:atk-balance-code
$2^i$ ağırlıklarını bir `w` diliminin elemanlarıyla değiştirin ve geri kalanı koruyun: kullanılmamış ağırlıklar üzerindeki özyineleme, iki kefe ve sağ kefenin daha ağır olmadığının kontrolü. Sayılar $1, 2, 3$ için 17; $1, 3, 9$ için 15; $1, 2, 3, 4$ için 115; $1, 3, 9, 27$ için 105'tir. $1, 3, 9$ ve $1, 3, 9, 27$ listeleri, 2'nin kuvvetleri gibi $1 \cdot 3 \cdots (2n - 1)$ verir. Bu listelerde her ağırlık, daha hafif olanların hepsinin toplamından ağırdır, bu yüzden @lem:atk-heaviest içindeki gibi terazideki en ağır ağırlık belirleyicidir. @exr:atk-balance-superincreasing bu koşulun yeterli olduğunu ispatlar.
:::

::: solution exr:atk-lean
Yarılama indirgeme bağıntısıyla yapılan bir tanım, $n \ge 2$ için $n / 2 < n$ olduğunun ispatını ister ve bunu `omega`, bir `decreasing_by` tümcesinde sağlar. Sonra `m` üzerindeki tümevarım, @prop:atk-josephus ispatındaki gibi `l`'nin çift ya da tek olmasına göre ayrılır ve `2 ^ (m + 1) + l` ifadesini `2 ^ m + l / 2` ifadesinin iki katı ya da bunun 1 fazlası olarak yazar. $n \le 10$ için $R(n)$ değerleri sonlu bir hesaptır, bu yüzden `decide` bunları kontrol eder. Teraziyle ilgili sayım `f n = (2 * n - 1)‼` olarak ifade edilir.
:::

::: solution exr:atk-euler-regions
$n = 1$ için kiriş yoktur ve 1 bölge vardır, bu yüzden $n \ge 2$ olsun. Her kesişim noktası tam olarak iki kirişin üzerindedir ve $n$ noktanın 4'lü her kümesi, onların gerdiği dörtgenin iki köşegeninin kesişimi olan tek bir kesişim verir. Yani $V = n + \binom{n}{4}$.

Üzerinde $c$ kesişim noktası olan bir kiriş $c + 1$ parçaya bölünür. Her kesişim iki kirişin üzerindedir, bu yüzden bütün kirişlerdeki kesişim noktaları toplam $2\binom{n}{4}$ eder ve kirişler $\binom{n}{2} + 2\binom{n}{4}$ ayrıt verir. Çember $n$ yay verir. Uçları aynı olan iki ayrıttan kaçınmak için her yayın ortasına fazladan bir köşe koyun. Bu, $V$'ye $n$ ve $E$'ye $n$ ekler ve $V - E$'yi değiştirmez. Fazladan köşeler olmadan,
$$ V - E = n + \binom{n}{4} - n - \binom{n}{2} - 2\binom{n}{4} = -\binom{n}{2} - \binom{n}{4} . $$
Çizge bağlantılıdır, çünkü yaylar çemberin bütün noktalarını birleştirir ve her kesişim, bu noktalardan ikisi arasındaki bir kirişin üzerindedir. Euler formülü $F = 2 - V + E = 2 + \binom{n}{2} + \binom{n}{4}$ verir. Yüzlerden biri çemberin dışıdır, bu yüzden diskin $1 + \binom{n}{2} + \binom{n}{4}$ bölgesi vardır.
:::

::: solution exr:atk-josephus-three
1. Bir kişi varsa o kişi hayatta kalır. $n \ge 2$ olsun. Çemberde $1, 2, 3$ diye sayarken ayrılan ilk kişi $q = (2 \bmod n) + 1$'dir: $n \ge 3$ ise 3 numaralı kişi, $n = 2$ ise 1 numaralı kişi. Sayma, $q$'dan sonraki kişiden devam eder. Kalan $n - 1$ kişiye, $q$'dan sonraki kişiden başlayarak çember boyunca sırayla $1, \dots, n - 1$ yeni adlarını verin. Oyun, tam olarak $n - 1$ kişilik bir oyun gibi sürer ve $i$ yeni adı, $((q + i - 1) \bmod n) + 1$ eski kişisine aittir. $q - 1 = 2 \bmod n$ olduğu için bu, $((i + 2) \bmod n) + 1$ olur. Küçük oyunun hayatta kalanının yeni adı $J_3(n - 1)$'dir, bu yüzden $J_3(n) = ((J_3(n - 1) + 2) \bmod n) + 1$.
2. $n = 1, \dots, 12$ için $J_3(n) = 1, 2, 2, 1, 4, 1, 4, 7, 1, 4, 7, 10$. 7 kişiyle ayrılma sırası $3, 6, 2, 7, 5, 1$'dir ve 4 kalır.
3. $J_3(n - 1) \le n - 3$ ise $J_3(n - 1) + 2 < n$ olur, bu yüzden kalan $J_3(n - 1) + 2$'dir ve $J_3(n) = J_3(n - 1) + 3$. $J_3(n - 1) \le n - 1$ olduğundan diğer durumlar, $J_3(n) = 1$ veren $J_3(n - 1) = n - 2$ ve $J_3(n) = 2$ veren $J_3(n - 1) = n - 1$'dir. Yani değerler yapabildikleri sürece 3'er 3'er artar ve 1 ya da 2'ye geri düşer.
:::

::: hint exr:atk-josephus-three
İlk kişi ayrıldıktan sonra, kalan kişilere, ayrılan kişiden sonraki kişiden başlayarak $1, \dots, n - 1$ yeni adlarını verin. $i$ yeni adı, çember boyunca sayıldığında $i + 3$ eski kişisine aittir.
:::

::: solution exr:atk-three-sets
**Cevap.** $n \equiv 0$ ya da $2 \pmod 3$ olan $n \ge 5$ tam sayıları.

**Başka hiçbiri olmaz.** Üç kümenin toplamı aynı $s$ ise $3s = n(n + 1)/2$ olur, bu yüzden 3, $n(n + 1)$'i böler ve $n \equiv 0$ ya da $2 \pmod 3$ olur. $n$'yi içeren kümenin toplamı en az $n$'dir, bu yüzden $n(n + 1)/6 \ge n$ ve $n \ge 5$.

**Bu değerler olur.** $n = 5$ için: $\{5\}, \{1, 4\}, \{2, 3\}$. $n = 6$ için: $\{1, 6\}, \{2, 5\}, \{3, 4\}$. $n = 8$ için: $\{1, 3, 8\}, \{2, 4, 6\}, \{5, 7\}$, her birinin toplamı 12. $n = 9$ için: $\{6, 9\}, \{7, 8\}, \{1, 2, 3, 4, 5\}$, her birinin toplamı 15. $\{1, \dots, n\}$ böyle ayrılabiliyorsa $\{1, \dots, n + 6\}$ de ayrılabilir: yeni sayılar $(n + 1, n + 6)$, $(n + 2, n + 5)$, $(n + 3, n + 4)$ ikililerini oluşturur, her birinin toplamı $2n + 7$'dir ve her kümeye bir ikili ekleriz. $n \equiv 0$ ya da $2 \pmod 3$ olan $n \ge 5$ sayıları 6'ya bölündüğünde 5, 0, 2 ya da 3 kalanını verir ve her türün en küçükleri 5, 6, 8 ve 9'dur. Bunlardan başlayarak tekrar tekrar 6 eklemek hepsine ulaşır.
:::

::: hint exr:atk-three-sets
$n(n + 1)/2$ toplamı 3'e bölünmelidir ve her kümenin toplamı en az $n$ olmalıdır. Kurulum için, $n = 5, 6, 8, 9$ durumlarındaki ayırmaları elle bulun ve her seferinde altı ardışık sayıyı, toplamları eşit olan üç ikili hâlinde ekleyin.
:::

::: solution exr:atk-balance-superincreasing
1. @lem:atk-heaviest ispatı yalnızca her ağırlığın daha hafif olanların hepsinin toplamından ağır olmasını kullandı. Bu yüzden lemma bu ağırlıklar için de geçerlidir: bir yerleştirme, ancak ve ancak terazideki en ağır ağırlık her zaman solda olduğunda geçerlidir. Şimdi @prop:atk-balance ispatını 1 ağırlığının yerine $w_1$ ile tekrarlayın. $w_2, \dots, w_n$ ağırlıkları yine koşulu sağlar, bu yüzden $n$ üzerinden tümevarımla (bütün bu listeler için aynı anda) $1 \cdot 3 \cdots (2n - 3)$ yolla yerleştirilebilirler. $w_1$ ağırlığı ilk olarak sola, ya da diğer $n - 1$ adımdan herhangi birinden sonra her iki kefeye de eklenebilir, bu da $2n - 1$ yol verir ve onu silmek ters işlemdir. Yani sayı $1 \cdot 3 \cdots (2n - 1)$'dir.
2. 17 yerleştirme vardır. 3 ilk konulursa sola gider ve sağ kefe hiçbir zaman $1 + 2 = 3$'ten çoğunu taşımaz, bu yüzden diğer iki ağırlık her iki sırayla, her iki kefeye de gidebilir: 8 yerleştirme. 2 ilk ise sola gider. O zaman “1 sola, 3 sola”, “1 sola, 3 sağa” (3'e karşı 3), “1 sağa, 3 sola”, “3 sola, 1 sola” ve “3 sola, 1 sağa” geçerlidir: 5 yerleştirme. Ama “1 sağa, 3 sağa” geçerli değildir, “3 sağa” ile başlayan hiçbir yerleştirme de geçerli değildir. 1 ilk ise sola gider. O zaman “2 sola, 3 sola”, “2 sola, 3 sağa”, “3 sola, 2 sola” ve “3 sola, 2 sağa” geçerlidir: 4 yerleştirme. Toplam $8 + 5 + 4 = 17$'dir, 15 değil. “1 sola, 2 sola, 3 sağa” yerleştirmesi en ağır ağırlık sağda olduğu hâlde geçerlidir, bu yüzden @lem:atk-heaviest bu ağırlıklar için bozulur.
:::

::: hint exr:atk-balance-superincreasing
Birinci madde için, @lem:atk-heaviest ve @prop:atk-balance ispatlarının 2'nin kuvvetleri hakkında hangi bilgileri kullandığını kontrol edin. İkinci madde için: sağ kefe sol kefeye eşit olabilir.
:::

::: solution exr:atk-circle-multiplicity
1. Kirişleri tek tek çizin. Bir kiriş çizildiğinde, daha önce çizilen kirişlerle kesiştiği noktalar onu parçalara böler. @lem:atk-chords ispatındaki gibi, her parça bir bölgeyi ikiye böler, çünkü bölgeler dışbükeydir. Yeni kiriş eskilerle $t$ farklı noktada kesişirse $t + 1$ parçası vardır ve $t + 1$ bölge ekler. Yani bölge sayısı $1 + \sum (t + 1) = 1 + m + \sum t$ olur; burada toplam kirişler üzerinden alınır. Şimdi $\sum t$'yi noktalar üzerinden sayın: $k_P$ kirişin üzerinde bulunan bir $P$ noktası, bu kirişlerin her biri için bir kez sayılır, ama üzerinden ilk çizilen kiriş hariç, yani $k_P - 1$ kez. Dolayısıyla $\sum t = \sum_P (k_P - 1)$. Hiçbir noktada üç kiriş kesişmediğinde her $k_P = 2$ olur ve formül @lem:atk-chords olur.
2. Düzgün altıgenin $m = 15$ kirişi vardır. Üç uzun köşegen merkezde kesişir, yani orada $k_P = 3$. Kesişen diğer her kiriş çifti kendi noktasında kesişir: kiriş çiftlerinin $\binom{6}{4} = 15$ kesişiminden üçü merkezdedir ve diğer 12'si 12 farklı noktadadır. Yani $\sum_P (k_P - 1) = 2 + 12 = 14$ ve $1 + 15 + 14 = 30$ bölge vardır.
:::

::: hint exr:atk-circle-multiplicity
@lem:atk-chords ispatını tekrarlayın, ama yeni kirişin kestiği kirişleri değil, yeni kirişin eskilerle kesiştiği noktaları sayın.
:::

::: solution exr:atk-circle-polynomial
1. Pascal kuralıyla $\binom{n}{2} = \binom{n-1}{1} + \binom{n-1}{2}$ ve $\binom{n}{4} = \binom{n-1}{3} + \binom{n-1}{4}$ ve $1 = \binom{n-1}{0}$. Toplamak özdeşliği verir.
2. $2^{n-1} = \sum_{k=0}^{n-1} \binom{n-1}{k}$. $n \le 5$ için toplamda $k > 4$ olan terim yoktur ve toplam, 1. maddedeki toplama eşittir. $n \ge 6$ için ek pozitif terimler $k = 5, \dots, n - 1$ vardır, bu yüzden $2^{n-1} > R(n)$.
3. $R(n)$, $n$'nin 4. dereceden bir polinomudur ve 2. maddeye göre $1, 2, 4, 8, 16$ değerlerini alır. Bu değerleri alan derecesi en çok 4 olan başka bir $q$ polinomu varsa $R - q$'nun derecesi en çok 4'tür ve $1, 2, 3, 4, 5$ olmak üzere beş kökü vardır, bu yüzden sıfır polinomudur.
:::

::: hint exr:atk-circle-polynomial
$\binom{n}{k} = \binom{n-1}{k-1} + \binom{n-1}{k}$ Pascal kuralını ve $2^{n-1} = (1 + 1)^{n-1}$ için binom teoremini kullanın. Derecesi en çok 4 olan sıfırdan farklı bir polinomun en çok 4 kökü vardır.
:::

::: solution exr:atk-no-prime-polynomial
Her pozitif $n$ tam sayısı için $p(n)$'nin asal olduğunu varsayın. $q = p(1)$ asalını alın. Her $k \ge 1$ tam sayısı için $1 + kq$ sayısı $q$ modülünde 1'e denktir ve tam sayı katsayılı bir polinom denklikleri koruduğu için $p(1 + kq) \equiv p(1) \equiv 0 \pmod q$. Yani $p(1 + kq)$, $q$ ile bölünen bir asaldır, yani her $k \ge 1$ için $p(1 + kq) = q$. O zaman $p(x) - q$ polinomunun $1 + q, 1 + 2q, \dots$ olmak üzere sonsuz sayıda kökü vardır, bu yüzden sıfır polinomudur ve $p$ sabittir. Bu, varsayımla çelişir.
:::

::: hint exr:atk-no-prime-polynomial
$q = p(1)$ olsun ve $p(1 + kq)$ sayısına $q$ modülünde bakın.
:::

::: hint exr:atk-josephus-general
Cevap, $A$, $B$, $C$ fonksiyonları $\alpha, \beta, \gamma$'ya bağlı olmamak üzere $f(n) = \alpha A(n) + \beta B(n) + \gamma C(n)$ biçimindedir. $\beta = \gamma = 0$ ile indirgeme bağıntısı $A(n) = 2^m$ verir. $f(n) = 1$ fonksiyonu indirgeme bağıntısını $\alpha = 1$, $\beta = \gamma = -1$ ile, $f(n) = n$ fonksiyonu ise $\alpha = 1$, $\beta = 0$, $\gamma = 1$ ile sağlar. Bu, $B$ ve $C$ için iki denklem verir. Sonra formülü @prop:atk-josephus içindeki gibi $m$ üzerinden tümevarımla ispatlayın.
:::
