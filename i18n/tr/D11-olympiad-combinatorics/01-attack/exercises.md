---
title: Alıştırmalar
source: content/D11-olympiad-combinatorics/01-attack/exercises.md
source_hash: "551a3b24"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:atk-josephus-values {level=1}
@prop:atk-josephus ile $n = 17, 18, \dots, 24$ için $J(n)$ değerlerini, ayrıca $J(100)$ ve $J(1000)$ değerlerini hesaplayın. $J(18)$ ve $J(19)$ değerlerini oyunu oynayarak kontrol edin.
:::

::: exercise exr:atk-handshake-small {level=1}
Smith'ler üç çifti davet ediyor ve Bay Smith dışındaki yedi kişi yedi farklı cevap veriyor. Bayan Smith'in kaç el sıktığını bulmak için @prop:atk-handshake sonucunu kullanın. Sonra koşullara uyan bir parti çizin ve her kişiyi, @fig:atk-handshake içindeki gibi, sıktığı el sayısıyla işaretleyin. Sizin partinizde Bay Smith kaç el sıktı?
:::

::: exercise exr:atk-complement-digits {level=1}
Bir kod, 0000 ile 9999 arasında 4 ondalık basamaktan oluşan bir dizgidir.

1. Kaç kod en az bir 7 basamağı içerir?
2. Kaç kod en az iki eşit basamak içerir?
3. Kaç kod hem bir 3 hem de bir 7 içerir? (3 içermeyen kodları, 7 içermeyen kodları ve ikisini de içermeyen kodları sayın.)
:::

::: exercise exr:atk-bachet-small {level=1}
İki oyuncu 0'dan başlar ve sırayla bir toplama 1, 2 ya da 3 ekler. 30'u söyleyen oyuncu kazanır. @ex:atk-bachet içindeki gibi sondan başa doğru çalışarak kazananın söylediği toplamları bulun. Hangi oyuncu kazanır ve ilk hamle nedir?
:::

::: exercise exr:atk-josephus-binary {level=2}
$n$ sayısını 2 tabanında yazın.

1. $J(n)$ değerinin, $n$'nin 1 olan ilk ikili basamağını sona taşıyarak bulunduğunu gösterin. Örneğin $n = 10 = (1010)_2$ için $(0101)_2 = 5$ bulunur.
2. $J(n) \le n$ olduğunu ve $J(n) = n$ eşitliğinin ancak ve ancak bir $k \ge 1$ için $n = 2^k - 1$ ise sağlandığını gösterin.
3. $n = 100$ ile başlayın ve $J$ işlemini defalarca uygulayın. İşlem nerede durur ve neden her zaman $2^k - 1$ biçimindeki bir tam sayıda durur?
:::

::: exercise exr:atk-balance-orders {level=2}
Terazi probleminde $1, 2, \dots, 2^{n-1}$ ağırlıklarının yerleştirilme sırasını sabitleyin ve bir ağırlık, kendinden önce konan bütün ağırlıklardan ağırsa ona rekor deyin. İlk ağırlık bir rekordur.

1. Sıranın $r$ rekoru varsa bu sıranın tam olarak $2^{n - r}$ geçerli yerleştirmeye tamamlanabileceğini gösterin.
2. $n = 3$ için 6 sırayı rekorlarıyla birlikte listeleyin ve sayıların toplamının $f(3) = 15$ ettiğini kontrol edin.
:::

::: exercise exr:atk-consecutive-square {level=2}
1. Her $n$ tam sayısı için $n(n + 1)(n + 2)(n + 3) + 1 = (n^2 + 3n + 1)^2$ olduğunu gösterin. (Önce dıştaki iki çarpanı, sonra içteki iki çarpanı çarpın.)
2. Dört ardışık pozitif tam sayının çarpımının hiçbir zaman bir tam kare olmadığı sonucunu çıkarın.
:::

::: exercise exr:atk-bachet-general {level=2}
İki oyuncu 0'dan başlar ve sırayla bir toplama 1'den $k$'ye kadar (1 ve $k$ dahil) bir tam sayı ekler. $N$'yi söyleyen oyuncu kazanır. İlk oyuncunun kazanmayı ancak ve ancak $k + 1$, $N$'yi bölmüyorsa garantileyebildiğini gösterin ve her durumda kazananın stratejisini anlatın.
:::

::: exercise exr:atk-induction-gap {level=2}
Bir öğrenci, $n \ge 5$ için $2^n > n^2$ olduğunu şöyle ispatlıyor.

“$n = 5$ için: $32 > 25$. $2^n > n^2$ olsun. O zaman $2^{n+1} = 2 \cdot 2^n > 2n^2 > (n + 1)^2$. Demek ki iddia bütün $n$ için doğrudur.”

1. Gerekçesi olmayan adımı bulun ve hangi $n$ değerleri için geçerli olduğunu belirterek gerekçesini verin.
2. Son cümle “bütün $n$ için” diyor. İddianın $n = 3$ ve $n = 4$ için yanlış olduğunu gösterin ve aynı ispat $n = 1$'den başlasaydı neden yanlış bir önermeyi “ispatlamış” olacağını açıklayın.
3. Kısım 6'daki biçimde doğru bir ispat yazın.
:::

::: exercise exr:atk-strengthen-product {level=2}
$P_n = \frac{1}{2} \cdot \frac{3}{4} \cdots \frac{2n - 1}{2n}$ olsun.

1. $P_n \le \frac{1}{\sqrt{3n}}$ eşitsizliğini $n$ üzerinden tümevarımla ispatlamaya çalışın ve tümevarım adımının başarısız olduğunu gösterin.
2. Daha güçlü $P_n \le \frac{1}{\sqrt{3n + 1}}$ sınırını tümevarımla ispatlayın ve ilk sınırı çıkarın.
:::

::: exercise exr:atk-greedy-split {level=2}
$\{1, 2, \dots, n\}$ kümesinden iki küme açgözlü biçimde kurun: sayıları $n, n - 1, \dots, 1$ sırasıyla alın ve her birini şimdiye kadar toplamı daha küçük olan kümeye koyun, toplamlar eşitse $A$'ya koyun. $n \equiv 0$ ya da $3 \pmod 4$ olan her $n$ için iki toplamın eşit çıktığını gösterin. (Her dört sayılık bloktan sonra toplamların farkına bakın.)
:::

::: exercise exr:atk-balance-code {level=2 compute=true}
Kısım 3'teki `Balance` programını, herhangi bir ağırlık listesini alacak biçimde değiştirin. $1, 2, 3$ için, $1, 3, 9$ için, $1, 2, 3, 4$ için ve $1, 3, 9, 27$ için geçerli yerleştirmeleri sayın. Bu listelerden hangileri $1 \cdot 3 \cdots (2n - 1)$ sayısını verir ve bunların ortak özelliği nedir?
:::

::: exercise exr:atk-lean {level=2 lean=true}
Mathlib'li Lean 4'te, hayatta kalan fonksiyonunu @lem:atk-josephus-rec içindeki indirgeme bağıntısıyla tanımlayın ve @prop:atk-josephus önermesini `l < 2 ^ m` için `J (2 ^ m + l) = 2 * l + 1` olarak yazın. Bunu `m` üzerinden tümevarımla ispatlayın. Sonra @prop:atk-circle-regions içindeki $R(n) = 1 + \binom{n}{2} + \binom{n}{4}$ değerlerini $n \le 10$ için `Nat.choose` kullanarak `decide` ile kontrol edin ve @prop:atk-balance önermesini `(2 * n - 1)‼` biçiminde yazılan çift faktöriyel `Nat.doubleFactorial` ile ifade edin.
:::

::: exercise exr:atk-euler-regions {level=3}
@prop:atk-circle-regions önermesini bağlantılı düzlem çizgeleri için geçerli olan $V - E + F = 2$ Euler formülüyle (@thm:euler-formula) yeniden ispatlayın. Köşeler olarak çember üzerindeki $n$ noktayı ve $\binom{n}{4}$ kesişim noktasını, ayrıtlar olarak da komşu noktalar arasındaki çember yaylarını ve köşeler arasındaki kiriş parçalarını alın. $V$ ve $E$ değerlerini sayın ve $F$ değerini bulun.
:::

::: exercise exr:atk-josephus-three {level=3}
Yeni bir oyunda her üçüncü kişi ayrılıyor: 1 ve 2'yi atlıyoruz, 3'ü çıkarıyoruz, 4 ve 5'i atlıyoruz, 6'yı çıkarıyoruz ve çember boyunca böyle sürdürüyoruz. Hayatta kalan kişi $J_3(n)$ olsun.

1. $J_3(1) = 1$ ve $n \ge 2$ için $J_3(n) = \big((J_3(n - 1) + 2) \bmod n\big) + 1$ olduğunu gösterin. Burada $a \bmod n$, $a$'nın $n$'ye bölümünden kalandır.
2. $n \le 12$ için $J_3(n)$ değerlerini hesaplayın ve $J_3(7)$ değerini oyunu oynayarak kontrol edin.
3. Tabloda değerler bir süre 3'er artıyor, sonra düşüyor. İndirgeme bağıntısından, $J_3(n - 1) \le n - 3$ olduğunda $J_3(n) = J_3(n - 1) + 3$ olduğunu gösterin ve diğer durumlarda $J_3(n)$ değerini bulun.
:::

::: exercise exr:atk-three-sets {level=3}
$\{1, 2, \dots, n\}$ kümesinin toplamları eşit olan üç kümeye ayrılabildiği bütün pozitif $n$ tam sayılarını bulun. Çözümü Kısım 6'daki üç parça hâlinde yazın.
:::

::: exercise exr:atk-balance-superincreasing {level=3}
1. $w_1 < w_2 < \dots < w_n$ ağırlıkları, her ağırlık kendinden hafif olanların toplamından ağır olacak biçimde verilsin: $k \ge 2$ için $w_k > w_1 + \dots + w_{k-1}$. @ex:atk-balance-problem örneğindeki kurala göre ağırlıkların tam olarak $1 \cdot 3 \cdots (2n - 1)$ yolla yerleştirilebileceğini gösterin.
2. Bu koşulu sağlamayan $1, 2, 3$ ağırlıklarının geçerli yerleştirmelerini elle sayın. Yerleştirmeleri ilk konan ağırlığa göre ayırın.
:::

::: exercise exr:atk-circle-multiplicity {level=3}
@lem:atk-chords içindeki “hiçbir üç kiriş aynı noktadan geçmez” koşulunu kaldırın. Bir çemberin $m$ kirişi çizilmiş olsun ve diskin içinde iki ya da daha fazla kirişin buluştuğu her $P$ noktası için $k_P$, $P$'den geçen kiriş sayısı olsun.

1. Kirişlerin diski $1 + m + \sum_P (k_P - 1)$ bölgeye ayırdığını gösterin.
2. Bunu @fig:atk-circle-six içindeki düzgün altıgene uygulayın ve 30 sayısını doğrulayın.
:::

::: exercise exr:atk-circle-polynomial {level=3}
1. $n \ge 1$ için $1 + \binom{n}{2} + \binom{n}{4} = \binom{n-1}{0} + \binom{n-1}{1} + \binom{n-1}{2} + \binom{n-1}{3} + \binom{n-1}{4}$ olduğunu gösterin.
2. $n \le 5$ için $R(n) = 2^{n-1}$ ve $n \ge 6$ için $R(n) < 2^{n-1}$ olduğunu çıkarın.
3. $n = 1, 2, 3, 4, 5$ için $1, 2, 4, 8, 16$ değerlerini alan, $n$ cinsinden ve derecesi en çok 4 olan yalnızca bir polinom bulunduğunu ve bunun $R(n)$ olduğunu gösterin. Yani beş değere uyan basit kurallar arasında doğru cevap, yanlış cevap kadar doğaldır.
:::

::: exercise exr:atk-no-prime-polynomial {level=3}
$p$, sabit olmayan, tam sayı katsayılı bir polinom olsun. $p(n)$ değerinin asal olmadığı bir pozitif $n$ tam sayısı bulunduğunu gösterin.
:::

::: exercise exr:atk-josephus-general {level=4 source=graham1994}
$n \ge 1$ için $f(1) = \alpha$, $f(2n) = 2f(n) + \beta$ ve $f(2n + 1) = 2f(n) + \gamma$ olsun. $0 \le l < 2^m$ olmak üzere $n = 2^m + l$ için $f(n) = 2^m \alpha + (2^m - 1 - l) \beta + l \gamma$ olduğunu gösterin ve bunun @prop:atk-josephus sonucunu verdiğini kontrol edin. ($\alpha$, $\beta$ ve $\gamma$ ile çarpılan üç $n$ fonksiyonunu, $f(n) = 1$ ve $f(n) = n$ gibi basit $f$ seçimlerini deneyerek bulun.)
:::

## Konuşalım

- Pólya'nın dört aşaması @fig:atk-polya-loop içinde bir döngü olarak çizilmiştir. Matematikte ya da başka bir yerde sizi bir saatten çok uğraştıran son problemi düşünün ve bir arkadaşınızla döngüde nerede döndüğünüzü, hangi aşamayı atladığınızı konuşun.
- $R(n)$ tablosu pek çok kişiyi yanılttı, $J(n)$ tablosu yanıltmadı. Herhangi bir ispattan önce bir örüntüye ötekinden daha çok güvenmenizi neyin sağlayabileceğini tartışın: eleman sayısı, örüntünün arkasındaki bir gerekçe ya da yeni bir elemanda yapılan bir deneme.
- Kısım 6, bir jürinin yalnızca sayfayı okuduğunu söyler. Yazılı bir çözümü bir arkadaşınızla değiş tokuş edin, birbirinizin çözümünü bir jüri gibi okuyun ve gerekçesi olmayan her adımı işaretleyin.
- El sıkışma bulmacasını onu görmemiş birine öğretin. Önce on dakika denemesine izin verin. Sonra onu yalnızca sorularla, Kısım 1'deki sırayla cevaba götürün: verilen nedir, cevap hangi biçimi alır ve uç cevaplar bize ne söyler.
- Küçük bir proje: bir çember üzerinde $n$ rastgele nokta çizen, bölgeleri `examples/D11/smallcases` içindeki `CircleRegions` ile sayan ve sayıyı $1 + \binom{n}{2} + \binom{n}{4}$ ile karşılaştıran bir program yazın. Sonra noktaları düzgün bir $n$-genin köşelerine koyun ve $n$ sayısının 6'dan 12'ye kadar olan değerleri için kaç bölgenin kaybolduğunu gösteren bir tablo yapın.
