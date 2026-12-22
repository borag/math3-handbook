---
title: Gauss binom katsayıları
source: content/D2-combinatorics/04-q-analogues/02-qan-gaussian-binomial.md
source_hash: "f51c1540"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\binom{n}{k}$ binom katsayısı $n!/(k!\,(n - k)!)$ ile verilir. Her faktöriyeli bir $q$-faktöriyel ile değiştirirseniz onun $q$-analogunu elde edersiniz. Bu kısım, katsayıların neyi saydığını bularak sonucun negatif olmayan tam sayı katsayılı bir polinom olduğunu gösterir.

## Tanım

::: definition def:qan-gaussian-binomial (Gauss binom katsayısı)
$0 \le k \le n$ tam sayıları için **Gauss binom katsayısı** (Gaussian binomial coefficient) şudur:
$$ \binom{n}{k}_q = \frac{[n]_q!}{[k]_q! \, [n - k]_q!} . $$ {#eq:qan-gaussian}
$k < 0$ ya da $k > n$ için $\binom{n}{k}_q = 0$ alırız.
:::

::: lean def:qan-gaussian-binomial
:::

Gauss binom katsayılarına $q$-binom katsayıları ya da Gauss polinomları da denir. Tanım gereği bunlar polinomların oranlarıdır. Örneğin,
$$ \binom{4}{2}_q = \frac{[4]_q \, [3]_q}{[2]_q \, [1]_q} = \frac{(1 + q)(1 + q^2)(1 + q + q^2)}{1 + q} = 1 + q + 2q^2 + q^3 + q^4 , $$
@fig:qan-opening içindeki polinom. Burada $1 + q$, $[4]_q = (1 + q)(1 + q^2)$ polinomunu böler ve sonuç bir polinomdur. Bu kısmın ilk teoremi, bunun her zaman olduğunu gösterir. İki durum hemen görülür: $\binom{n}{0}_q = \binom{n}{n}_q = 1$ ve $\binom{n}{1}_q = [n]_q!/[n - 1]_q! = [n]_q$.

## Kelimelerin inversiyonları

$W(n, k)$, $k$ tane 1 harfi ve $n - k$ tane 0 harfi içeren $u = u_1 u_2 \cdots u_n$ kelimelerinin kümesi olsun. Bu kümenin $\binom{n}{k}$ elemanı vardır, birlerin yerlerinin her seçimi için bir tane. @def:pst-inversion içindeki permütasyonlarda olduğu gibi, bir $u$ kelimesinin bir [inversiyon]{.idx}u, $u_i > u_j$ olan bir $i < j$ yer ikilisidir. Sıfır ve birlerden oluşan bir kelimede inversiyon, bir 0'dan önce duran bir 1'dir. İnversiyon sayısını $\operatorname{inv}(u)$ ile yazarız. $0^{n-k} 1^k$ kelimesinin hiç inversiyonu yoktur, $1^k 0^{n-k}$ kelimesinin ise en çok inversiyonu vardır: $k (n - k)$.

::: theorem thm:qan-inversions-of-words (Kelimelerin inversiyonları)
$0 \le k \le n$ için
$$ \sum_{u \in W(n, k)} q^{\operatorname{inv}(u)} = \binom{n}{k}_q . $$ {#eq:qan-words}
:::

::: proof
$S_n$ kümesinden, $u \in W(n, k)$, $w' \in S_k$ ve $w'' \in S_{n-k}$ olan $(u, w', w'')$ üçlülerine bir $\Phi$ eşlemesi kuralım. $n - k + 1, \dots, n$ değerlerine büyük, $1, \dots, n - k$ değerlerine küçük diyelim. $w \in S_n$ için:

- $w_i$ büyükse $u_i = 1$, $w_i$ küçükse $u_i = 0$ olur;
- $w'$, $w$'nin büyük değerlerinin $w$ içindeki sırasıyla yazılmış, her biri $n - k$ azaltılmış dizisidir ve $[k]$'nin bir permütasyonudur;
- $w''$, $w$'nin küçük değerlerinin $w$ içindeki sırasıyla yazılmış dizisidir ve $[n - k]$'nin bir permütasyonudur.

Örneğin $n = 5$ ve $k = 2$ iken $w = 41523$ permütasyonu $u = 10100$, $w' = 12$ ve $w'' = 123$ verir. Üçlü verildiğinde $w$'yi geri buluruz. $w'$'nün elemanlarını $n - k$ artırarak sırayla $u$'nun birlerinin yerlerine, $w''$'nün elemanlarını da sıfırlarının yerlerine koyarız. Böylece $\Phi$ bir eşlemedir.

Şimdi $w$'nin $(i, j)$ inversiyonlarını $w_i$ ve $w_j$'nin büyüklüğüne göre ayıralım. İkisi de büyükse ikili $w'$'nin bir inversiyonudur ve $w'$'nin her inversiyonu bu yolla bir kez ortaya çıkar. İkisi de küçükse ikili $w''$'nin bir inversiyonudur. Biri büyük, biri küçükse ikili ancak ve ancak büyük değer önce geliyorsa, yani $u_i = 1$ ve $u_j = 0$ ise bir inversiyondur. Böylece
$$ \operatorname{inv}(w) = \operatorname{inv}(u) + \operatorname{inv}(w') + \operatorname{inv}(w'') . $$
$S_n$ üzerinde $q^{\operatorname{inv}(w)}$ toplamını $\Phi$ eşlemesi aracılığıyla alın. Üçlüler üzerindeki toplam çarpanlara ayrılır ve @eq:qan-factorial-inversions şunu verir:
$$ [n]_q! = \Bigl( \sum_{u \in W(n, k)} q^{\operatorname{inv}(u)} \Bigr) \, [k]_q! \, [n - k]_q! . $$
Sıfır polinomu olmayan $[k]_q! \, [n - k]_q!$ çarpımına bölün.
:::

::: lean thm:qan-inversions-of-words
:::

Teorem, @exr:pst-maj-q-binomial alıştırmasının 1. maddesini yanıtlar. 2. madde, majör indeksin $W(n, k)$ üzerinde aynı polinomu verdiğini söyler. Dolayısıyla Gauss binom katsayıları kelimeler üzerinde de Mahonian'dır.

::: proposition prop:qan-polynomial (Gauss binomları polinomdur)
$0 \le k \le n$ için $\binom{n}{k}_q$, $q$ cinsinden derecesi $k (n - k)$ olan bir polinomdur. Katsayıları negatif olmayan tam sayılardır, sabit terimi ve baş katsayısı 1'dir ve $q^i$'nin katsayısı, $W(n, k)$ içinde $i$ inversiyonu olan kelimelerin sayısıdır.
:::

::: proof
@thm:qan-inversions-of-words gereğince $q^i$'nin katsayısı, $i$ inversiyonu olan kelimeleri sayar. Hiç inversiyonu olmayan tek kelime $0^{n-k} 1^k$, $k (n - k)$ inversiyonu olan tek kelime ise $1^k 0^{n-k}$'dir ve bu, olabilecek en büyük inversiyon sayısıdır.
:::

::: lean prop:qan-polynomial
:::

::: corollary cor:qan-q-to-one (q = 1 değeri)
$q = 1$ için $[n]_1 = n$, $[n]_1! = n!$ ve $\binom{n}{k}_1 = \binom{n}{k}$.
:::

::: proof
İlk ikisi terim terim sağlanır. Üçüncüsü için, @prop:qan-polynomial gereğince $\binom{n}{k}_q$ polinomunun katsayılarının toplamı $|W(n, k)| = \binom{n}{k}$'dir.
:::

::: lean cor:qan-q-to-one
:::

## q-Pascal kuralları

$\binom{n}{k} = \binom{n-1}{k-1} + \binom{n-1}{k}$ Pascal kuralının iki $q$-analogu vardır. Bunlar $q$'nun kuvvetinde ayrılır, $q = 1$ için ise aynıdır.

::: theorem thm:qan-pascal (q-Pascal kuralları)
$1 \le k \le n - 1$ için
$$ \binom{n}{k}_q = \binom{n-1}{k-1}_q + q^k \binom{n-1}{k}_q , $$ {#eq:qan-pascal-1}
$$ \binom{n}{k}_q = q^{n-k} \binom{n-1}{k-1}_q + \binom{n-1}{k}_q . $$ {#eq:qan-pascal-2}
:::

::: proof
$u \in W(n, k)$ kelimelerini son harflerine göre ayırın. $u_n = 1$ ise son harf hiçbir inversiyonda yer almaz ve $u_1 \cdots u_{n-1}$, aynı sayıda inversiyonu olan, $W(n - 1, k - 1)$ içindeki herhangi bir kelimedir. $u_n = 0$ ise son harf $k$ tane birin her biriyle bir inversiyon oluşturur ve $u_1 \cdots u_{n-1}$, $W(n - 1, k)$ içindeki herhangi bir kelimedir. İki türün üzerinde $q^{\operatorname{inv}(u)}$ toplamını alın ve @thm:qan-inversions-of-words teoremini kullanın: bu, @eq:qan-pascal-1 eşitliğini verir. Bunun yerine ilk harfe göre ayırın. İlk harf 1 ise $n - k$ tane sıfırın her biriyle bir inversiyon oluşturur, ilk harf 0 ise hiçbir inversiyonda yer almaz. Bu da @eq:qan-pascal-2 eşitliğini verir.
:::

::: lean thm:qan-pascal
:::

Cebirle de bir ispat vardır. @eq:qan-pascal-1 eşitliğinin sağ tarafından $[n - 1]_q! / ([k]_q! \, [n - k]_q!)$ ortak çarpanını dışarı alın. Geriye kalan $[k]_q + q^k [n - k]_q$ ifadesi, @eq:qan-q-add gereğince $[n]_q$'dur. @eq:qan-pascal-2 için $[n]_q = [n - k]_q + q^{n-k} [k]_q$ eşitliğini kullanın. Kurallardan herhangi biri, $\binom{n}{0}_q = \binom{n}{n}_q = 1$ sınır değerleriyle birlikte, bütün Gauss binom katsayılarını $n$ üzerinden tümevarımla belirler.

İlk kural, @fig:qan-q-pascal içinde Pascal üçgenine benzeyen bir üçgen verir. Her eleman, sol üstündeki eleman ile sağ üstündeki elemanın $q^k$ katının toplamıdır. Renkli elemanlar $\binom{5}{2}_q = \binom{4}{1}_q + q^2 \binom{4}{2}_q$ eşitliğini gösterir: $1122211$ dizisi, $1111$ ile iki yer sağa kaydırılmış $11211$ dizisinin toplamıdır.

::: figure fig:qan-q-pascal {fig=d2-qan-q-pascal width=1.0}
$0 \le k \le n \le 6$ için $\binom{n}{k}_q$ Gauss binom katsayıları. Her eleman, soldan sağa $q^0, q^1, q^2, \dots$ katsayılarını sıralar, yani $11211$ dizisi $1 + q + 2q^2 + q^3 + q^4$ demektir. Renkli elemanlar @eq:qan-pascal-1 eşitliğinin bir örneğidir.
:::

`examples/D2/qbinom` içindeki `Gaussian` programı, `examples/D2/poly` içindeki polinomlarla satırları @eq:qan-pascal-1 eşitliğine göre oluşturur. $q^j$ ile çarpma, katsayıları $j$ yer yukarı kaydırır.

```go file=examples/D2/qbinom/qbinom.go region=pascal
row := []poly.Poly{poly.New(1)} // row 0 of the q-Pascal triangle
for m := 1; m <= n; m++ {
    next := make([]poly.Poly, m+1)
    next[0], next[m] = poly.New(1), poly.New(1)
    for j := 1; j < m; j++ {
        // [m j] = [m-1 j-1] + q^j [m-1 j]
        shifted := poly.Mul(poly.Monomial(1, j), row[j])
        next[j] = poly.Add(row[j-1], shifted)
    }
    row = next
}
```

Testler her elemanı, polinom bölmesiyle hesaplanan @eq:qan-gaussian oranıyla ve $n \le 12$ için $W(n, k)$ içindeki bütün kelimelerin inversiyonlarıyla karşılaştırır.

## Simetri ve tek tepelilik

::: proposition prop:qan-symmetry (Simetri)
$0 \le k \le n$ için
$$ \binom{n}{k}_q = \binom{n}{n - k}_q \qquad \text{ve} \qquad q^{k(n-k)} \binom{n}{k}_{1/q} = \binom{n}{k}_q . $$ {#eq:qan-symmetry}
:::

::: proof
@eq:qan-gaussian tanımı $k$ ve $n - k$ bakımından simetrik olduğu için ilk eşitlik sağlanır. İkincisi için $\binom{n}{k}_q = \sum_i a_i q^i$ yazın. Burada $a_i$, $W(n, k)$ içinde $i$ inversiyonu olan kelimelerin sayısıdır. Harflerin sırasını ters çevirmek $W(n, k)$ kümesini kendi içine götürür. Bir kelimede bir 1 ve bir 0'dan oluşan $k(n - k)$ ikili vardır. Böyle bir ikili, ancak ve ancak karşılık gelen ikili $u$'nun bir inversiyonu değilse ters çevrilmiş kelimenin bir inversiyonudur. Bu yüzden $i$ inversiyon, $k(n - k) - i$ inversiyona dönüşür. Dolayısıyla $a_i = a_{k(n-k)-i}$ olur ve bu ikinci eşitliktir.
:::

::: lean prop:qan-symmetry
:::

İkinci eşitlik, katsayıların baştan ve sondan okunduğunda aynı olduğunu söyler: polinom palindromiktir. @fig:qan-coefficients içindeki resim $\binom{8}{4}_q$ polinomunun katsayılarını gösterir. Katsayılar ortaya kadar yükselir, sonra alçalır.

::: figure fig:qan-coefficients {fig=d2-qan-coefficients width=1.0}
$\binom{8}{4}_q$ polinomunun katsayıları, $q^0$'dan $q^{16}$'ya. Toplamları $\binom{8}{4} = 70$'tir, iki yönde de aynı okunurlar ve 8 olan ortadaki terimden önce hiç azalmazlar.
:::

$a_0, a_1, \dots, a_m$ dizisi, bir maksimuma kadar yükselip sonra alçalıyorsa [tek tepeli]{.idx}dir: $a_0 \le a_1 \le \dots \le a_j \ge a_{j+1} \ge \dots \ge a_m$ olacak şekilde bir $j$ vardır. Binom katsayılarının satırları, $\binom{n}{k+1} / \binom{n}{k} = (n - k)/(k + 1)$ oranı sayesinde tek tepelidir. Bir Gauss binomunun katsayıları için böyle bir oran yoktur ve tek tepeliliklerinin bilinen ispatları uzundur.

::: theorem thm:qan-unimodal (Sylvester teoremi) {lean="none: Sylvester's theorem needs sl2 representations or O'Hara's proof, long"}
$0 \le k \le n$ için $\binom{n}{k}_q$ polinomunun katsayıları tek tepeli bir dizi oluşturur.
:::

@thm:qan-unimodal teoremini ispatlamıyoruz. J. J. Sylvester onu 1878'de ikili formların değişmezleriyle ispatladı [@sylvester1878b]. Sonraki ispatlar bir Lie cebirinin temsillerini kullanır. K. O'Hara ise 1990'da bölüntüler arasında açıkça kurulan dönüşümlerle bir ispat buldu [@ohara1990]. @exr:qan-unimodal alıştırması doğrusal cebirle yapılan ispatın ana hatlarını verir. `examples/D2/qbinom` testleri teoremi $n \le 12$ için kontrol eder.

::: check chk:qan-gaussian-binomial
1. $\binom{5}{2}_q$ polinomunu @eq:qan-gaussian ve @eq:qan-pascal-2 eşitliklerinden hesaplayın.
2. $W(5, 2)$ içinde 3 inversiyonu olan kelimeleri listeleyin.
3. $1 \le k \le n - 1$ için $\binom{n}{k}_q$ içinde $q$'nun katsayısı kaçtır?
:::
