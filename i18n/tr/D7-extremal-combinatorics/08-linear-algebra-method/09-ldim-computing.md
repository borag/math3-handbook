---
title: Rankları ve küçük durumları hesaplamak
source: content/D7-extremal-combinatorics/08-linear-algebra-method/09-ldim-computing.md
source_hash: "f78702d2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Asal cisim üzerinde rank

Yöntem, kümelerle ilgili bir soruyu bir ranka dönüştürür ve bir rankı hesaplamak kolaydır. $\mathbb{F}_p$ üzerinde yuvarlama hatası yoktur ve bütün sayılar $p$'nin altında kalır. Bu kısmın kodu `linalg` paketindedir.

::: algorithm alg:ldim-rank (Bir asal modülünde rank)
*Girdi:* bir $p$ asalı ve elemanları $\mathbb{F}_p$ içinde olan $m \times n$ boyutlu bir $A$ matrisi.

1. $r = 0$ olsun. İlk $r$ satır tamamlanmıştır.
2. Her $c = 1, \dots, n$ sütunu için: $A_{ic} \ne 0$ olan bir $i > r$ satırı arayın. Böyle bir satır yoksa sonraki sütuna geçin.
3. Varsa $i$ ve $r + 1$ satırlarının yerlerini değiştirin ve $r$'yi 1 artırın. Her $i > r$ satırından, $r$ satırının $A_{ic} A_{rc}^{-1}$ katını çıkarın.

*Çıktı:* $r$ sayısı, yani $A$'nın $\mathbb{F}_p$ üzerindeki rankı.
:::

*Bu neden doğrudur.* Adımlar satırların germesini değiştirmez. $c$ sütunundan sonra, $r$ satırının altındaki bütün satırların $1, \dots, c$ sütunlarında sıfırlar vardır. Sonunda bu satırlar 0 olur. İlk $r$ satırın sıfırdan farklı ilk elemanları farklı sütunlardadır, bu yüzden bu satırlar bağımsızdır. $\mathbb{F}_p$ içindeki işlemlerin sayısı en çok bir sabit çarpı $m n \min(m, n)$ kadardır ve tamamlanan her satır için bir ters alınır. Fermat'nın küçük teoremi gereğince $x$'in tersi $x^{p-2}$'dir.

```go file=examples/D7/linalg/linalg.go region=rank
r := 0 // the rows a[0], ..., a[r-1] are finished
for c := 0; c < len(a[0]) && r < len(a); c++ {
    i := r
    for i < len(a) && a[i][c] == 0 {
        i++
    }
    if i == len(a) {
        continue // no pivot in column c
    }
    a[r], a[i] = a[i], a[r]
    inv := power(a[r][c], p-2, p)
    for i := r + 1; i < len(a); i++ {
        f := a[i][c] * inv % p
        for j := c; j < len(a[i]); j++ {
            a[i][j] = (a[i][j] + (p-f)*a[r][j]) % p
        }
    }
    r++
}
```

$p = 2$ için, en çok 64 elemanlı bir satır bir makine kelimesidir ve bir satırı çıkarmak bir `^` işlemidir. Program, olası her en yüksek bit için bir kelime tutar. Yeni bir kelime, 0 olana ya da en yüksek biti henüz kullanılmamış bir bit olana kadar indirgenir.

```go file=examples/D7/linalg/linalg.go region=ranktwo
var pivot [64]uint64 // pivot[b] is 0 or a word with highest bit b
r := 0
for _, w := range words {
    for w != 0 {
        b := bits.Len64(w) - 1
        if pivot[b] == 0 {
            pivot[b] = w
            r++
            break
        }
        w ^= pivot[b]
    }
}
```

::: example ex:ldim-rank-j (Bir matris, birçok rank)
$A = J - I$, köşegeninde 0, diğer bütün yerlerinde 1 olan $n \times n$ matris olsun. $\mathbb{Q}$ üzerinde determinantı $(-1)^{n-1} (n - 1)$'dir, bu yüzden $n \ge 2$ için rank $n$'dir. $n - 1$'i bölen bir $p$ asalı modülünde bütün satırların toplamı 0'dır ve rank $n - 1$'dir. Buna göre $\mathbb{F}_2$ üzerinde rank, çift $n$ için $n$, tek $n$ için $n - 1$'dir. $\mathbb{F}_p$ üzerindeki rank hiçbir zaman $\mathbb{Q}$ üzerindeki ranktan büyük değildir, çünkü $p$ modülünde 0 olmayan bir tam sayı determinantı 0 değildir. Böylece $p$ modülünde bir hesap, rasyonel rank için güvenli bir alt sınır verir. @thm:ldim-frankl-wilson için verilen ispat da aynısını yapar.
:::

## Küçük $n$ için en büyük aileler

Bir sınırı test etmek için en büyük ailenin kendisine ihtiyacımız vardır. Köşeleri izin verilen kümeler olan bir çizge kurun ve kural iki kümenin birlikte bulunmasına izin veriyorsa bu iki kümeyi birleştirin. O zaman bir aile bir kliktir ve en büyük bir klik ararız. `MaxClique` fonksiyonu köşeleri birer birer dener. Kalan adaylar o ana kadarki en iyi kliği geçmek için çok azsa erken durur.

```go file=examples/D7/linalg/linalg.go region=clique
var grow func(clique, cand uint64)
grow = func(clique, cand uint64) {
    if bits.OnesCount64(clique) > bits.OnesCount64(best) {
        best = clique
    }
    // each round takes one vertex v: first all cliques with v, then v leaves cand
    for cand != 0 && bits.OnesCount64(clique)+bits.OnesCount64(cand) > bits.OnesCount64(best) {
        v := bits.TrailingZeros64(cand)
        grow(clique|1<<v, cand&adj[v])
        cand &^= 1 << v
    }
}
```

Tek ya da çift olmayla ilgili kuralların dört biçimi vardır. Tablo, $n \le 6$ için farklı kulüplerin en büyük sayısını programın bulduğu biçimde verir.

| büyüklükler | kesişimler | $n = 1$ | 2 | 3 | 4 | 5 | 6 | değer |
|---|---|---|---|---|---|---|---|---|
| tek | çift | 1 | 2 | 3 | 4 | 5 | 6 | $n$ |
| çift | çift | 1 | 2 | 2 | 4 | 4 | 8 | $2^{\lfloor n/2 \rfloor}$ |
| tek | tek | 1 | 1 | 2 | 2 | 4 | 4 | $2^{\lfloor (n-1)/2 \rfloor}$ |
| çift | tek | 1 | 1 | 3 | 3 | 5 | 5 | $2 \lceil n/2 \rceil - 1$ |

İlk iki satır @thm:ldim-oddtown ve @thm:ldim-eventown ile verilir. Üçüncü satır @exr:ldim-odd-odd alıştırmasıdır. Son satır için, yeni bir kişiyi, büyüklüğü çift olan her kulübe ekleyin. Bu, $n + 1$ kişiyle tek kuralına uyan kulüpler verir, bu yüzden bunların sayısı en çok $n + 1$'dir. Tablo, bu basit sınırın kesin olmadığını gösterir. Son satırdaki değeri ispatsız veriyoruz.

## Bölümün sayıları

@thm:ldim-ramsey içindeki $G_2$ çizgesinin 56 köşesi vardır, bu yüzden her komşu kümesi bir kelimedir. Program, 7 köşeli en büyük bir kliği ve 8 köşeli en büyük bir bağımsız kümeyi bir saniyeden kısa sürede bulur. $p = 3$ için $2\,220\,075$ köşe vardır ve bu yöntemle en büyük bir klik aramak umutsuzdur. Teorem, hiçbir arama yapmadan 351 sınırını verir.

$p = 19$'dan başlayarak, @eq:ldim-parts içindeki $\binom{4p-1}{2p-1}$ sayısı 64 bitten uzundur. Go'nun `math/big` paketi bu sayıları kesin olarak hesaplar, bu yüzden hiçbir yuvarlama 1562 ile 1326'nın karşılaştırmasını değiştiremez.

```go file=examples/D7/linalg/linalg.go region=parts
all := new(big.Int).Binomial(4*p-1, 2*p-1)
part := new(big.Int).Binomial(4*p-1, p-1)
m, rest := new(big.Int).DivMod(all, part, new(big.Int))
if rest.Sign() > 0 {
    m.Add(m, big.NewInt(1))
}
```

Son fonksiyon zayıf doygunluğu test eder. Hiçbir şey değişmeyene kadar, bir $K_r$ tamamlayan her ayrıtı ekler. Adımların sırası önemli değildir: şimdi izin verilen bir ayrıta daha sonra da izin verilir, çünkü çizge yalnızca büyür. Bu yüzden son çizge her sıra için aynıdır.

```go file=examples/D7/linalg/linalg.go region=close
for again := true; again; {
    again = false
    for u := range g {
        for v := range u {
            if g[u]>>v&1 == 0 && hasClique(g, g[u]&g[v], r-2) {
                g[u] |= 1 << v
                g[v] |= 1 << u
                again = true
            }
        }
    }
}
```

Sonra, ayrıt sayısı verilen bütün çizgeler üzerinde bir döngü, @cor:ldim-weak-saturation sonucunu $r = 3, 4, 5$ ve $n \le 6$ için doğrular. $r = 4$ ve $n = 7$ için program, en çok 10 ayrıtlı $2^{20}$ çizgenin hepsini denedikten sonra 11 ayrıt değerini de bulur.

::: check chk:ldim-computing
1. $n = 7$ için $J - I$ matrisinin $\mathbb{F}_2$ üzerindeki, $\mathbb{F}_3$ üzerindeki ve $\mathbb{F}_5$ üzerindeki rankı nedir?
2. $p$ modülünde bir rank, tam sayı vektörlerinin bağımsız olduğunu neden ispatlayabilir de bağımlı olduğunu ispatlayamaz?
3. Bir çizgeyi kapatan fonksiyonda ihtiyacımız olan şey neden ikişer ikişer komşu olan $r - 2$ ortak komşudan oluşan bir kümedir?
:::
