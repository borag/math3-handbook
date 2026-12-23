---
title: "Uzunluğu çarpanlara ayırmak"
source: content/C6-signal-processing/03-discrete-fourier-transform/03-fftp-factoring.md
source_hash: "b2108cf9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:fftp-dft $N^2$ çarpma gerektirir. @thm:fagr-fft teoremindeki hızlı dönüşüm, kaydı indisi çift sayı ve indisi tek sayı olan örneklerine ayırır; bunun için uzunluk çift sayı olmalıdır. Aynı düşünce $N$'nin her çarpanı için işler.

$N = N_1 N_2$ olsun. Zamanı ve kutuyu ikişer basamakla, ama ters sıralarda yazın:
$$ n = n_1 + N_1 n_2 , \qquad k = k_2 + N_2 k_1 , \qquad 0 \le n_1, k_1 < N_1 , \quad 0 \le n_2, k_2 < N_2 . $$ {#eq:fftp-digits}
Kalanlı bölme, $0$'dan $N - 1$'e kadar her $n$'nin ve her $k$'nin böyle tek bir yazılışı olduğunu gösterir.

::: theorem thm:fftp-cooley-tukey (Cooley ve Tukey)
$N_1, N_2 \ge 1$ herhangi tam sayılar ve $N = N_1 N_2$ olsun; @eq:fftp-digits ile verilen basamakları kullanın. O zaman şu geçerlidir:
$$ X[k_2 + N_2 k_1] = \sum_{n_1 = 0}^{N_1 - 1} e^{-2\pi i n_1 k_1/N_1} \bigg( e^{-2\pi i n_1 k_2/N} \sum_{n_2 = 0}^{N_2 - 1} x[n_1 + N_1 n_2]\, e^{-2\pi i n_2 k_2/N_2} \bigg) . $$ {#eq:fftp-split}
Demek ki $N$ uzunluğunda bir dönüşüm, $N_2$ uzunluğunda $N_1$ dönüşümden, sonra $e^{-2\pi i n_1 k_2/N}$ sayılarıyla $N$ çarpmadan, sonra $N_1$ uzunluğunda $N_2$ dönüşümden oluşur.
:::

::: proof
İki indisin çarpımı şudur:
$$ nk = (n_1 + N_1 n_2)(k_2 + N_2 k_1) = n_1 k_2 + N_2 n_1 k_1 + N_1 n_2 k_2 + N n_2 k_1 . $$
$N$'ye bölün. Son terim bir tam sayı olur ve 1 çarpanını verir. Öbür üçü $\frac{n_1 k_2}{N}$, $\frac{n_1 k_1}{N_1}$ ve $\frac{n_2 k_2}{N_2}$ verir. Bunu @eq:fftp-dft içinde yerine koyun ve önce $n_2$ üzerinden toplayın. Her $n_1$ için içteki toplam, $k_2$'ye göre $N_2$ uzunluğunda bir dönüşümdür. Her $k_2$ için dıştaki toplam, $k_1$'e göre $N_1$ uzunluğunda bir dönüşümdür.
:::

::: lean thm:fftp-cooley-tukey
:::

$e^{-2\pi i n_1 k_2/N}$ çarpanları [döndürme çarpanları]{.idx}dır. Teorem $N_1$ ile $N_2$'nin ortak böleninin olmamasını istemez, bu yüzden $12$ kadar $1024$ ve $9$'u da ayırır. Döndürme çarpanlarını unutursanız aralarında hiçbir ilişki olmayan iki dönüşüm kümesi elde edersiniz: bütün $N_1, N_2 \ge 2$ için sonuç yanlıştır. @thm:fagr-fft, $N_1 = 2$ durumudur. @fig:fftp-factoring, $N = 12$ için iki sırayı gösterir.

::: figure fig:fftp-factoring {fig=c6-fftp-factoring width=0.95}
$N = 12 = 3 \cdot 4$ için indisler. Solda: $n = n_1 + 3n_2$ zamanı. Her satır, 4 uzunluğuyla dönüştürülür. Ortada: $e^{-2\pi i n_1 k_2/12}$ döndürme çarpanlarının $n_1 k_2$ üsleri. Sağda: sütunların 3 uzunluğundaki dönüşümlerinden sonra $k = k_2 + 4k_1$ kutuları. Boyalı: bir satır ve sonucun bir sütunu.
:::

Resimde zaman sütunlar boyunca aşağı doğru, kutular satırlar boyunca ilerler.

::: example ex:fftp-length-six (2 ve 3 uzunluklarından 6 uzunluğu)
$x = (0, 1, 2, 3, 4, 5)$, $N_1 = 2$ ve $N_2 = 3$ olsun. İndisi çift sayı olan $(0, 2, 4)$ örneklerinin dönüşümü $E = (6, -3 + \sqrt3\, i, -3 - \sqrt3\, i)$'dir. İndisi tek sayı olan örnekler 1 daha büyüktür, dolayısıyla yalnızca 0. kutudaki eleman değişir: $O = (9, -3 + \sqrt3\, i, -3 - \sqrt3\, i)$.

$n_1 = 1$ için döndürme çarpanları $1$, $e^{-\pi i/3} = \frac{1 - \sqrt3\, i}{2}$ ve $e^{-2\pi i/3} = \frac{-1 - \sqrt3\, i}{2}$'dir. $O$ ile çarpımlar $9$ ve şunlardır:
$$ (-3 + \sqrt3\, i)\, \tfrac{1 - \sqrt3\, i}{2} = 2\sqrt3\, i , \qquad (-3 - \sqrt3\, i)\, \tfrac{-1 - \sqrt3\, i}{2} = 2\sqrt3\, i . $$
2 uzunluğunda bir dönüşüm, bir toplam ve bir farktır. Demek ki $X[k_2]$ ve $X[k_2 + 3]$; $6 \pm 9$, $-3 + \sqrt3\, i \pm 2\sqrt3\, i$ ve $-3 - \sqrt3\, i \pm 2\sqrt3\, i$'dir. Sırasıyla yazılırsa şu elde edilir:
$$ X = (15,\ -3 + 3\sqrt3\, i,\ -3 + \sqrt3\, i,\ -3,\ -3 - \sqrt3\, i,\ -3 - 3\sqrt3\, i) . $$
@prop:fftp-bins önermesinin (c) maddesinin istediği gibi, $k$ ve $6 - k$ elemanları eşleniktir.
:::

## Bütün asal çarpanlar

$N_2$ uzunluğundaki dönüşümler yeniden ayrılabilir ve böylece asallara kadar inilebilir. Buna **karışık tabanlı hızlı Fourier dönüşümü** (mixed-radix fast Fourier transform) denir: çarpanlar, yani tabanlar, farklı olabilir.

::: algorithm alg:fftp-mixed (Karışık tabanlı dönüşüm)
Girdi: $N \ge 1$ olmak üzere $x[0], \dots, x[N-1]$.

1. $N$, $1$ ya da asalsa @eq:fftp-dft toplamlarını döndürün; değilse $p$, $N$'nin en küçük asal çarpanı olsun
2. $m \leftarrow N/p$
3. $a = 0, \dots, p - 1$ için: $x[a], x[a + p], \dots, x[a + p(m-1)]$'i bu algoritmayla dönüştürün, sonuç $Y_a$
4. $k = 0, \dots, m - 1$ için
5. | $a = 0, \dots, p - 1$ için $c_a \leftarrow e^{-2\pi i ak/N}\, Y_a[k]$
6. | $X[k], X[k + m], \dots, X[k + (p-1)m] \leftarrow$ $c_0, \dots, c_{p-1}$'in @eq:fftp-dft ile dönüşümü
7. $X$'i döndürün
:::

```go file=examples/C6/fft/fft.go region=mixed
N, p := len(x), factor(len(x))
if p == N {
    return DFT(x)
}
m := N / p
parts := make([][]complex128, p)
for a := range parts {
    s := make([]complex128, m)
    for b := range s {
        s[b] = x[a+p*b]
    }
    parts[a] = Mixed(s)
}
X, c := make([]complex128, N), make([]complex128, p)
for k := range m {
    for a := range c {
        c[a] = root(a*k, N) * parts[a][k]
    }
    for j, v := range DFT(c) {
        X[k+m*j] = v
    }
}
return X
```

Bunun maliyeti nedir? $C(N)$, 1 çarpanıyla olanlar da içinde olmak üzere karmaşık çarpmaların sayısı olsun. Asal bir uzunluk için $C(p) = p^2$'dir. Ayırma $C(N) = p\, C(m) + N + m p^2$ verir, dolayısıyla $\frac{C(N)}{N} = \frac{C(m)}{m} + 1 + p$ olur. $p_i$'ler asal olmak üzere $N = p_1 p_2 \cdots p_r$ için şunu elde ederiz:
$$ C(N) = N (p_1 + p_2 + \dots + p_r + r - 1) . $$ {#eq:fftp-cost}
Aynı özyineleme toplamaların sayısını $N \sum_i (p_i - 1)$ olarak verir. Demek ki maliyet $N(p_1 + \dots + p_r)$ mertebesindedir. $N = 1000 = 2^3 \cdot 5^3$ için bu, bir milyon yerine $26\,000$ çarpmadır. $1009$ asalı için $1009^2 = 1\,018\,081$'dir ve hiçbir şey kazanılmaz. @fig:fftp-costs maliyetin bir uzunluktan sonrakine nasıl sıçradığını gösterir.

## Gerçek sinyaller ve bölünmüş taban

Gerçek bir kayıtta, karmaşık bir kayıttakinin yarısı kadar sayı vardır ve iş de yarıya indirilebilir.

::: proposition prop:fftp-real (Gerçek sinyaller) {lean="none: the two half-length transforms for a real signal need the discrete Fourier transform on Fin N with a split into even and odd indices, which Mathlib does not have in this form"}
$N$ çift sayı ve $x$ gerçek olsun. $0 \le n < \frac N2$ için $z[n] = x[2n] + i\, x[2n+1]$ alın; bunun $\frac N2$ uzunluğundaki dönüşümü $Z$ ve $Z[\frac N2] = Z[0]$ olsun. $0 \le k < \frac N2$ için şunları alın:
$$ E[k] = \tfrac12 \big( Z[k] + \overline{Z[\tfrac N2 - k]} \big) , \qquad O[k] = \tfrac{1}{2i} \big( Z[k] - \overline{Z[\tfrac N2 - k]} \big) . $$
O zaman $X[k] = E[k] + e^{-2\pi i k/N}\, O[k]$ ve $X[k + \frac N2] = E[k] - e^{-2\pi i k/N}\, O[k]$'dir.
:::

Bunu @exr:fftp-real alıştırmasında ispatlarsınız. Uzunluğu yarısı kadar olan tek bir karmaşık dönüşüm ve $N$ mertebesinde ek işlem yeter.

2'nin kuvvetleri için sayı daha da düşebilir. Bir karmaşık çarpma için altı, bir karmaşık toplama için iki alarak gerçek işlemleri sayın. $\frac N2 \log_2 N$ çarpma ve $N \log_2 N$ toplama yapan 2 tabanlı dönüşümde bunlardan $5N \log_2 N$ tane vardır; bu, $N = 1024$ için $51\,200$'dür. Bazı çarpmalar $1$ ya da $-i$ iledir ve iş gerektirmez; $\frac{\pm 1 \pm i}{\sqrt2}$ ile olanlar ise dört işlem gerektirir. Bu tasarruflarla 2 tabanı, $N \ge 4$ için $5N \log_2 N - 10N + 16$ işlem gerektirir; burada bu $40\,976$'dır.

[Bölünmüş tabanlı]{.idx} dönüşüm, indisi çift sayı olan örnekleri tek parça olarak, indisi tek sayı olanları ise $\frac N4$ uzunluğunda iki parça olarak ayırır. $N = 2^t \ge 2$ için $4N \log_2 N - 6N + 8$ işlem gerektirir [@duhamelhollmann1984]. $N = 1024$ için bu $34\,824$'tür; aynı tasarrufları kullanan 2 tabanından $\%15$ azdır. Türetmesi @exr:fftp-split-radix alıştırmasıdır.

::: check chk:fftp-factoring
1. @eq:fftp-cost, $N = 12$ için kaç karmaşık çarpma verir? $N^2$ ile karşılaştırın.
2. @eq:fftp-split içinde $N_1 = 4$ ve $N_2 = 2$ olsun. Hangi döndürme çarpanları $1$ değildir?
3. Bir kayıtta $N = 1009$ örnek vardır. Son örneği atar ve yerine $N = 1008 = 2^4 \cdot 3^2 \cdot 7$ kullanırsanız dönüşüm ne gösterir? Kaç çarpma gerektirir?
:::
