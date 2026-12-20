---
title: Sonlu tipte alt kaydırmalar
source: content/N10-dynamical-systems/08-symbolic-dynamics/03-symb-sft.md
source_hash: "7bf2a8b2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Girişteki lojistik dönüşüm $0$ ve $1$ dizilerinin hepsini kullanır. Başka dönüşümler yalnızca bazı dizileri kullanır: @sec:symb-markov içindeki bölüntüyle çadır dönüşümünde $2$ sembolünden sonra her zaman $3$ gelir. Bu kısım, yasak kelimelerin bir listesiyle tanımlanan dizi kümelerini inceler ve periyodik noktalarını sayar.

## Alt kaydırmalar

::: definition def:symb-sft (Sonlu tipte alt kaydırma)
$\sigma(X) \subseteq X$ koşulunu sağlayan kapalı bir $X \subseteq \Sigma_N$ kümesine **alt kaydırma** (subshift) denir; $X$'in kaydırması, $\sigma$'nın $X$'e kısıtlamasıdır. Bir $F$ kelime kümesi için $X_F$, içinde $F$'nin hiçbir kelimesi görünmeyen dizilerin kümesi olsun. $F$ sonluysa $X_F$'e **sonlu tipte alt kaydırma** (subshift of finite type) denir.

Elemanları $0$ ve $1$ olan $N \times N$ türünde bir $A$ matrisi için $\Sigma_A$ şöyle olsun:
$$ \Sigma_A = \{ s \in \Sigma_N : A_{s_i s_{i+1}} = 1 \text{ şu değerlerin her biri için: } i \ge 0 \} . $$ {#eq:symb-sigma-a}
Bu, $A_{ij} = 0$ olan $2$ uzunluğundaki $ij$ kelimelerinden oluşan $F$ kümesi için $X_F$ kümesidir.
:::

$X_F$ kümesi her $F$ için bir alt kaydırmadır. $F$'nin hiçbir kelimesi $s$ içinde görünmüyorsa $\sigma(s)$ içinde de görünmez. $X_F$'nin tümleyeni ise $w \in F$ ve $k \ge 0$ için $\sigma^{-k}([w])$ açık kümelerinin birleşimidir. Yasak kelimelerinin uzunluğu en çok $m + 1$ olan bir sonlu tipte alt kaydırma alın. Sembolleri, izin verilen $m$ uzunluğundaki kelimeleri olarak alınırsa bu alt kaydırma bir $\Sigma_A$ olur. Dolayısıyla $A$ matrisleri bütün sonlu tipte alt kaydırmaları betimler. Biz $\Sigma_A$ ile çalışırız ve $A$'nın her satırında ve her sütununda bir $1$ bulunduğunu her zaman varsayarız. Böylece her sembolden sonra bir sembol ve her sembolden önce bir sembol gelebilir.

Bir matris bir çizge olarak çizilir. Köşeleri sembollerdir. $A_{ij} = 1$ olduğunda, yani $i$'den sonra $j$ gelebildiğinde $i$'den $j$'ye bir ayrıt vardır. $\Sigma_A$'nın noktaları, çizgedeki sonsuz yürüyüşlerdir ve köşelerinin dizileri olarak okunur. A2'nin çizgesinde $A_{ij} > 0$ olduğunda $j$'den $i$'ye bir ayrıt vardır. Bu çizge, ayrıtları ters çevrilmiş $A^{\mathsf T}$ devrik matrisinin çizgesidir ve aynı yolları geriye doğru okur. Özellikle $A$, ancak ve ancak bizim çizgemizde her köşeden her köşeye bir yol varsa @def:man-irreducible anlamında indirgenemezdir, ve ancak ve ancak bir $m$ için $A^m > 0$ ise ilkeldir.

En basit örnek tek bir kelimeyi yasaklar.

::: example ex:symb-golden-mean (Altın oran kaydırması)
Şu matrisi alın:
$$ A = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix} , $$
$\Sigma_2$'nin bu matrisle verilen $\Sigma_A$ alt kaydırmasına, yani içinde $11$ kelimesi görünmeyen dizilerin kümesine **altın oran kaydırması** (golden mean shift) denir. Çizgesinde $0$'da bir ilmek, $0$'dan $1$'e bir ayrıt ve geri dönen bir ayrıt vardır (@fig:symb-graphs). $A$'nın karakteristik polinomu $t^2 - t - 1$'dir; kökleri altın oran $\varphi = (1 + \sqrt5)/2$ ile $-1/\varphi$'dir. Ad buradan gelir.
:::

@fig:symb-graphs içindeki ikinci örnek şu matristir:
$$ B = \begin{bmatrix} 1 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & 0 & 0 \end{bmatrix} , $$ {#eq:symb-matrix-b}
Bu matrisin çizgesinde $0$'da bir ilmek ve $0 \to 1 \to 2 \to 0$ çevrimi vardır. $\Sigma_B$ içinde $1$'den sonra her zaman $2$, $2$'den sonra her zaman $0$ gelir. $B$'nin karakteristik polinomu $t^3 - t^2 - 1$'dir.

::: figure fig:symb-graphs {fig=n10-symb-graphs panels=2 width=1.0}
İki sonlu tipte alt kaydırmanın çizgeleri. (a) @ex:symb-golden-mean içindeki $A$ matrisiyle altın oran kaydırması: $11$ kelimesi yasaktır. (b) @eq:symb-matrix-b içindeki $B$ matrisinin kaydırması. Her köşe bir semboldür ve $i$'den $j$'ye bir ayrıt, $i$'den sonra $j$'nin gelebileceği anlamına gelir. İki matris de ilkeldir: $A^2 > 0$ ve $B^4 > 0$.
:::

## Matrislerle sayım

$0 \le i < n - 1$ için $A_{w_i w_{i+1}} = 1$ ise, yani kelime çizgede $n - 1$ ayrıtlı bir yürüyüşse, $w_0 \ldots w_{n-1}$ kelimesine $\Sigma_A$ içinde izin verilir. Her köşeden çıkan bir ayrıt olduğu için izin verilen her kelime, $\Sigma_A$'nın bir noktasının başlangıcıdır. $(A^k)_{ij}$ elemanı, bütün $v_1, \ldots, v_{k-1}$ köşeleri üzerinden $A_{i v_1} A_{v_1 v_2} \cdots A_{v_{k-1} j}$ çarpımlarının toplamıdır. Bu yüzden $i$'den $j$'ye $k$ ayrıtlı yürüyüşleri sayar. Böylece izin verilen $n$ uzunluğundaki kelimelerin sayısı $W_n$, $A^{n-1}$'in elemanlarının toplamıdır.

::: theorem thm:symb-trace (Periyodik noktalar ve izler)
$A$, $0$ ve $1$'lerden oluşan bir matris olsun. Her $n \ge 1$ için $\sigma^n(s) = s$ olan $s \in \Sigma_A$ noktalarının sayısı şudur:
$$ N_n = \operatorname{tr} A^n . $$ {#eq:symb-trace}
:::

::: proof
@thm:symb-shift teoreminin ispatından, $\sigma^n(s) = s$ olan bir nokta $s = \overline{s_0 \ldots s_{n-1}}$ biçimindedir. Bu nokta ancak ve ancak ardışık bütün çiftlerine izin veriliyorsa $\Sigma_A$ içindedir: $A_{s_0 s_1} = \cdots = A_{s_{n-2} s_{n-1}} = 1$ ve $A_{s_{n-1} s_0} = 1$. Bunlar $n$ ayrıtlı $s_0 \to s_1 \to \cdots \to s_{n-1} \to s_0$ kapalı yürüyüşleridir. $i$'den yine $i$'ye dönen kapalı yürüyüşlerin sayısı $(A^n)_{ii}$'dir ve $i$ üzerinden toplam $\operatorname{tr} A^n$ olur.
:::

Altın oran kaydırması için $A^n$'nin izleri $n = 1, \ldots, 7$ için $1, 3, 4, 7, 11, 18, 29$ olur; bunlar Lucas sayılarıdır. Kelime sayıları ise Fibonacci sayıları olan $W_n = F_{n+2}$ değerleridir: $2, 3, 5, 8, 13, \ldots$. Sabit nokta $\overline{0}$'dır ve $2$ periyotlu üç nokta $\overline{0}$, $\overline{01}$ ve $\overline{10}$ noktalarıdır. @eq:orb-divisor-sum gereğince $n$ asal periyotlu $P_n = \sum_{d \mid n} \mu_M(n/d) \operatorname{tr} A^d$ nokta vardır.

Sayımlar, $N^n$ kelimenin hepsini listeleyip her çifti deneyen doğrudan bir aramayla kontrol edilebilir. Arama yaklaşık $n N^n$ adım sürer. $A$'nın kuvvetleri ardışık kare alma ile $O(N^3 \log n)$ adım sürer; program da bunu yapar.

::: algorithm alg:symb-count (Sonlu tipte bir alt kaydırmanın kelimeleri ve periyodik noktaları)
1. girdi: $0$ ve $1$'lerden oluşan $N \times N$ türünde bir $A$ matrisi ve bir $n \ge 1$ uzunluğu
2. $A^{n-1}$ ve $A^n$'yi ardışık kare alma ile hesaplayın
3. $W_n \leftarrow$ $A^{n-1}$'in elemanlarının toplamı, yani izin verilen $n$ uzunluğundaki kelimeler
4. $N_n \leftarrow \operatorname{tr} A^n$, yani $\sigma^n(s) = s$ olan noktalar
5. küçük $n$ için kontrol edin: $n$ uzunluğundaki bütün $w$ kelimelerini listeleyin, $i < n - 1$ için $A_{w_i w_{i+1}} = 1$ olanları sayın ve bunlardan $A_{w_{n-1} w_0} = 1$ olanları ayrıca sayın
6. $W_n$ ve $N_n$ değerlerini döndürün
:::

Go paketi `shift` içindeki `Periodic` fonksiyonu $N_n$'yi 4. adımla, `Words` fonksiyonu $W_n$'yi hesaplar. `Search` ise 5. adımı yapar. `Prime` fonksiyonu @eq:orb-divisor-sum içindeki Möbius ters çevirmesini uygular.

```go file=examples/N10/shift/shift.go region=count
var t int64
p := Pow(a, n)
for i := range p {
    t += p[i][i]
}
return t
```

@eq:symb-matrix-b içindeki $B$ matrisi için iki yol da $n = 1, 2, \ldots$ için $N_n = 1, 1, 4, 5, 6, 10, 15, 21, \ldots$ verir. Cayley-Hamilton teoremi $B^3 = B^2 + I$ verir, dolayısıyla $n \ge 4$ için $N_n = N_{n-1} + N_{n-3}$ olur.

::: check chk:symb-sft
1. $\Sigma_3$'ün, hiçbir sembolden sonra kendisinin gelmediği alt kaydırmasının matrisini yazın ve sabit noktalarının sayısını bulun.
2. @eq:symb-matrix-b içindeki $B$ matrisi için $\sigma^3(s) = s$ olan $\Sigma_B$ noktalarını listeleyin.
3. $\Sigma_2$'nin $11$ kelimesini içeren dizilerinin kümesi neden bir alt kaydırma değildir?
:::
