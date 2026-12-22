---
title: Sıralamalar
source: content/D1-discrete-mathematics/02-permutations-combinations/01-arrangements.md
source_hash: "b5d0bff0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dizilim, bazı nesneleri bir sıraya dizer; aynı nesnelerin farklı bir düzende dizildiği iki sıra farklı sayılır. Açılıştaki podyum, 8 koşucu arasından 3 koşucunun bir dizilimidir. Bu kısım dizilimleri Bölüm 1'deki çarpma ilkesiyle sayar ve onları listeleyen bir program verir.

## Permütasyonlar ve azalan faktöriyeller

::: definition def:permutation (Permütasyon)
$A$ sonlu bir küme olsun. $A$'dan $A$'ya birebir örten bir fonksiyona $A$'nın bir **permütasyon**u (permutation) denir. $A = [n]$ için $\sigma$ permütasyonunu, $[n]$'nin her elemanını tam bir kez içeren $\sigma(1)\sigma(2)\cdots\sigma(n)$ kelimesi olarak yazarız. Daha genel olarak, $0 \le k \le \lvert A \rvert$ için $A$ üzerinde $k$ harfinin hepsi farklı olan $k$ uzunluğunda bir kelimeye $A$'nın bir $k$-[dizilim]{.idx}i denir.
:::

::: lean def:permutation
:::

$[3]$ kümesinin permütasyonları 123, 132, 213, 231, 312 ve 321 kelimeleridir. Bunlar, $1, 2, 3$ yerine $a, b, c$ yazılmış @fig:permutations-tree içindeki yapraklardır. 121 kelimesi $[3]$ üzerinde 3 uzunluğunda bir kelimedir ama bir permütasyon değildir: 1 harfi iki kez, 3 harfi hiç geçmez. Bölüm 1'deki kelimelerle fonksiyonlar arasındaki birebir eşleme sayesinde, bir $k$-dizilim $[k]$'den $A$'ya giden birebir bir fonksiyonla aynı şeydir.

::: definition def:falling-factorial (Azalan faktöriyel)
$n$ ve $k \ge 0$ tam sayıları için **azalan faktöriyel** (falling factorial), $n$'den başlayıp 1'er azalan $k$ çarpanın şu çarpımıdır:
$$ n^{\underline{k}} = n (n - 1) (n - 2) \cdots (n - k + 1) , $$
$k = 0$ için çarpım boştur ve $n^{\underline{0}} = 1$ olur.
:::

::: lean def:falling-factorial
:::

Örneğin $8^{\underline{3}} = 8 \cdot 7 \cdot 6 = 336$, $5^{\underline{5}} = 120$ ve $3^{\underline{5}} = 3 \cdot 2 \cdot 1 \cdot 0 \cdot (-1) = 0$ olur. Genel olarak $n^{\underline{n}} = n!$ olur ve $0 \le n < k$ iken $n^{\underline{k}} = 0$ olur, çünkü bu durumda çarpanlardan biri 0'dır. Üssün altına çizgi konan bu gösterim [@graham1994] kaynağından gelir. Başka kitaplar $(n)_k$ ya da $P(n, k)$ yazar.

::: theorem thm:count-injections (Birebir fonksiyonları saymak)
$A$ ve $B$ sonlu kümeler olsun ve $\lvert A \rvert = k$, $\lvert B \rvert = n$ olsun. $A$'dan $B$'ye birebir fonksiyonların sayısı $n^{\underline{k}}$'dir. Özel olarak $B$'nin $k$ uzunluğunda $n^{\underline{k}}$ dizilimi vardır.
:::

::: proof
$A$'nın elemanlarını $a_1, \dots, a_k$ diye sıralayın. @thm:count-functions ispatındaki gibi, bir $f$ fonksiyonu $(f(a_1), \dots, f(a_k))$ listesidir ve $f$ ancak ve ancak listenin bileşenlerinin hepsi farklıysa birebirdir. Bileşenleri soldan sağa seçin. $i - 1$ farklı bileşenden sonra $f(a_i)$ bileşeni, bu $i - 1$ eleman dışında $B$'nin herhangi bir elemanı olabilir. Önceki bileşenler ne olursa olsun, bunun $n - (i - 1)$ seçeneği vardır. $k \le n$ ise bu sayıların hepsi en az 1'dir ve çarpma ilkesi (@thm:product-rule) $n (n - 1) \cdots (n - k + 1) = n^{\underline{k}}$ liste verir. $k > n$ ise $n + 1$. adımın hiç seçeneği yoktur ve sayı 0'dır; bu da yine $n^{\underline{k}}$'dir.
:::

::: lean thm:count-injections
:::

$k > n$ durumu, daha büyük bir sonlu kümeden daha küçük bir sonlu kümeye birebir fonksiyon olmadığını söyler. Bu, Bölüm 4'ün konusu olan güvercin yuvası ilkesidir; burada sıfıra eşit bir sayım olarak karşımıza çıkar.

::: theorem thm:count-permutations (Permütasyonları saymak)
$n$ elemanlı sonlu bir kümenin tam $n!$ permütasyonu vardır.
:::

::: proof
$\lvert A \rvert = n$ olsun. $A$'dan $A$'ya birebir örten bir fonksiyon birebirdir, bu yüzden @thm:count-injections gereğince bunların sayısı en çok $n^{\underline{n}} = n!$'dir. Tersine, $f \colon A \to A$ birebir olsun. O zaman $f$, $A$'dan kendi görüntüsü $f(A)$ üzerine birebir örten bir fonksiyondur, dolayısıyla @prop:cnt-same-size gereğince $\lvert f(A) \rvert = n$ olur. $f(A)$ ve $A \setminus f(A)$ kümeleri ayrıktır ve birleşimleri $A$'dır, bu yüzden toplama ilkesi $\lvert A \setminus f(A) \rvert = n - n = 0$ verir. Böylece $f(A) = A$ olur ve $f$ örtendir. Demek ki $A$'nın permütasyonları tam olarak $A$'dan $A$'ya birebir fonksiyonlardır ve bunların sayısı $n!$'dir.
:::

::: lean thm:count-permutations
:::

::: example ex:sel-podium (Podyumlar ve dizilişler)
Açılıştaki podyum, {altın, gümüş, bronz} kümesinden 8 koşucuya giden birebir bir fonksiyondur, dolayısıyla $8^{\underline{3}} = 336$ podyum vardır. Beraberlik yoksa koşucular çizgiyi $8! = 40\,320$ farklı sırayla geçebilir. Fotoğraf için 5 çocuğun dizilişi bu 5 çocuğun bir permütasyonudur, dolayısıyla $5! = 120$ diziliş vardır.
:::

::: example ex:sel-distinct-letters (Farklı harfli kelimeler)
MATHS kelimesinin 5 farklı harfi vardır, bu yüzden kendisi dahil $5! = 120$ anagramı vardır. 26 harf üzerinde üç harfi birbirinden farklı, 3 uzunluğunda kelimelerin sayısı $26^{\underline{3}} = 15\,600$'dür; bu, @ex:cnt-plates örneğindeki sayımın basamaksız hâlidir.
:::

$n!$ sayıları hızla büyür: $10! = 3\,628\,800$ ve $20!$ yaklaşık $2.4 \cdot 10^{18}$'dir. 20 nesnenin bütün sıralarını deneyen bir program, saniyede bir milyar sıra denese bile yaklaşık 77 yıl çalışır. Bir sayım, bütün durumlar üzerinde arama yapmanın mümkün olup olmadığını önceden söyler.

::: pitfall pit:sel-repetition (Tekrarlı ya da tekrarsız)
“$n$ harf üzerinde $k$ uzunluğunda kelimeler” ile “$n$ nesneden $k$ tanesinin dizilimleri” kulağa benzer gelir ama farklıdır. Birincisinde harf tekrarına izin vardır ve sayı $n^k$'dir. İkincisinde izin yoktur ve sayı $n^{\underline{k}}$'dir. $n = 26$ ve $k = 3$ için sayılar 17 576 ve 15 600'dür. Çarpmadan önce şunu sorun: bir kez kullanılan seçenek yeniden kullanılabilir mi?
:::

## Permütasyonları listelemek

Sözlük sırası, iki kelimeyi bir sözlüğün yaptığı gibi karşılaştırır: farklı oldukları ilk yerde küçük harfi olan kelime önce gelir. @fig:permutations-tree içindeki yapraklar bu sıradadır. $[n]$'nin bütün permütasyonlarını bu sırayla listelemek için $12 \cdots n$ ile başlayın ve her permütasyondan bir sonrakine aşağıdaki kuralla geçin.

::: algorithm alg:next-permutation (Sözlük sırasında sonraki permütasyon)
Girdi: bir $a_1 a_2 \cdots a_n$ permütasyonu.

1. $a_i < a_{i+1}$ olacak şekilde en büyük $i$'yi bulun. Böyle bir $i$ yoksa permütasyon $n \cdots 21$'dir, yani sonuncusudur: durun.
2. $a_j > a_i$ olacak şekilde en büyük $j$'yi bulun.
3. $a_i$ ile $a_j$'nin yerini değiştirin.
4. $a_{i+1}, \dots, a_n$ elemanlarının sırasını ters çevirin.
:::

::: lean alg:next-permutation
:::

2431 için adım 1, $i = 1$'i bulur, çünkü $2 < 4$ ve 431 kuyruğu azalandır. Adım 2, 2'den büyük son eleman olan $a_3 = 3$'ü bulur. Değiştirme 3421 verir ve kuyruğun ters çevrilmesi 3124 verir. Sözlük sırasında 2431 ile 3124 arasında hiçbir permütasyon yoktur: 2 ile başlayan permütasyonlar, bunların en büyüğü olan 2431'de biter ve 3124, 3 ile başlayanların en küçüğüdür.

Bu örnekteki akıl yürütme, kuralın her permütasyon için doğru olduğunu gösterir. $a_{i+1} \cdots a_n$ kuyruğu azalandır, yani harflerinin en büyük dizilimidir ve $a_1 \cdots a_i$ başlangıcı değişmek zorundadır. En küçük değişiklik, $i$. yere kuyruğun bir sonraki büyük harfini koyar ve geri kalanı artan sırada, yani en küçük dizilimle dizer. $a_i$ ile $a_j$'nin yerini değiştirmek kuyruğu azalan bırakır, bu yüzden onu ters çevirmek artan yapar.

```go file=examples/D1/permutations/permutations.go region=next
n := len(a)
i := n - 2
for i >= 0 && a[i] >= a[i+1] { // find the last ascent a[i] < a[i+1]
    i--
}
if i < 0 {
    return false // a is decreasing: the last permutation
}
j := n - 1
for a[j] <= a[i] { // the rightmost entry larger than a[i]
    j--
}
a[i], a[j] = a[j], a[i]
for l, r := i+1, n-1; l < r; l, r = l+1, r-1 { // reverse the tail
    a[l], a[r] = a[r], a[l]
}
return true
```

`examples/D1/permutations` testleri, her $n \le 7$ için listenin $n!$ elemanı olduğunu, elemanların hepsinin farklı ve artan sırada olduğunu kontrol eder. Aynı pakette Heap yöntemi [@heap1963] da vardır. Bu yöntem permütasyonları, her biri bir öncekinden iki elemanın tek bir yer değiştirmesiyle elde edilecek biçimde listeler. Paket ayrıca $[n]$'nin $k$ elemanlı alt kümelerini sözlük sırasında listeler. [@knuth2011, Kısım 7.2.1.2] bu yöntemleri ve daha birçok yöntemi inceler.

::: check chk:sel-arrangements
1. 10 üyeli bir kulüp, farklı kişiler olması gereken bir başkanı ve bir sekreteri kaç farklı biçimde seçebilir?
2. $6^{\underline{3}}$ ve $7!/4!$ değerlerini hesaplayın. Her biri neyi sayar?
3. Sözlük sırasında 1432'den sonra hangi permütasyon gelir?
:::
