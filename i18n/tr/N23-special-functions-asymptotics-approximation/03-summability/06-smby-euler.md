---
title: "Hızlandırıcı olarak Euler yöntemi"
source: content/N23-special-functions-asymptotics-approximation/03-summability/06-smby-euler.md
source_hash: "f8cf96b9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Binom ağırlıklı ortalamalar

::: definition def:smby-euler (Euler ortalamaları) {lean="none: Mathlib has no Euler summation"}
$q > 0$ bir gerçek sayı olsun. Kısmi toplamları $s_n$ olan $\sum a_n$ serisinin $(E, q)$ ortalamaları şunlardır:
$$ t_n = \frac{1}{(1 + q)^n} \sum_{k=0}^{n} \binom nk q^{n-k} s_k . $$ {#eq:smby-euler-means}
$t_n \to s$ ise seri *$(E, q)$ toplanabilirdir* ve $s$'ye serinin **Euler toplamı** (Euler sum) denir.
:::

Bu adın bununla hiç ilgisi olmayan ikinci bir kullanımı vardır: sayı teorisi $\sum_n \frac{1}{n^2} (1 + \frac12 + \dots + \frac1n)$ gibi serilere Euler toplamı der.

Ortalamalar her $q > 0$ için düzenlidir. Ağırlıklar $\ge 0$'dır ve toplamları $(1 + q)^{-n} (1 + q)^n = 1$'dir. $k$ sütununda ağırlık en çok $n^k q^{-k} \big( \frac{q}{1 + q} \big)^n$'dir ve bu 0'a yakınsar. Demek ki @thm:smby-silverman-toeplitz uygulanabilir. Ağırlıklar, $n$ denemeli ve $\frac{1}{1 + q}$ olasılıklı binom dağılımının ağırlıklarıdır. Ağırlığın çoğu $k = \frac{n}{1 + q}$ yakınındadır, dolayısıyla büyük bir $q$ baştaki kısmi toplamlara bakar.

::: proposition prop:smby-euler-geometric (Geometrik serinin Euler ortalamaları) {lean="none: Mathlib has no Euler summation"}
$q > 0$ olsun. $\sum_{n \ge 0} z^n$ serisi ancak ve ancak $|z + q| < 1 + q$ ise $(E, q)$ toplanabilirdir ve o zaman toplamı $\frac{1}{1 - z}$'dir.
:::

::: proof
$z \ne 1$ olsun. O zaman $s_k = \frac{1 - z^{k+1}}{1 - z}$'dir ve binom teoremi şunu verir:
$$ t_n = \frac{1}{1 - z} \Big( 1 - z \Big( \frac{z + q}{1 + q} \Big)^n \Big) . $$ {#eq:smby-euler-geometric}
$r = \frac{z + q}{1 + q}$ olsun. $|r| < 1$ ise $t_n \to \frac{1}{1 - z}$ olur. $|r| \ge 1$ ise $z \ne 0$'dır; $z \ne 1$ olduğundan $r \ne 1$'dir de. Demek ki $r^n$'nin limiti yoktur, $t_n$'nin de yoktur.

$z = 1$ noktası $|z + q| < 1 + q$ diskinin sınırı üzerindedir. Orada $s_k = k + 1$'dir ve $t_n = 1 + \frac{n}{1 + q} \to \infty$ olur.
:::

Diskin merkezi $-q$'dur ve sınırı 1'den geçer. $q \to 0$ için birim disktir ve $q$ büyüdükçe diskler büyür. $|z + q| < 1 + q$ ancak ve ancak $|z|^2 - 1 < 2q \, (1 - \operatorname{Re} z)$ ise geçerlidir. Demek ki $\operatorname{Re} z < 1$ olan her $z$, bütün büyük $q$'lar için diskin içindedir ve disklerin birleşimi Borel'in yarı düzlemidir. Üstelik $(E, q)$ toplanabilir olan her seri aynı toplama Borel toplanabilirdir (@exr:smby-euler-borel).

$z = -2$ ve $q = 1$ için $r = -\frac12$'dir ve $t_n = \frac13 + \frac23 (-\frac12)^n$ ortalamaları $1, 0, \frac12, \frac14, \dots$'tür. $q = 2$ için $r = 0$'dır ve $n \ge 1$ olan bütün ortalamalar tam olarak $\frac13$'tür.

## Kısmi toplamlardan terimlere

Euler kısmi toplamların ortalamalarını almadı. Bir serinin terimlerini yeni terimlere dönüştürdü. $\sum c_n$ bir seri olsun ve şu tanımlansın:
$$ b_n = \frac{1}{(1 + q)^{n+1}} \sum_{k=0}^{n} \binom nk q^{n-k} c_k , \qquad n \ge 0 . $$ {#eq:smby-euler-transform}
$\sum b_n$ serisi, $\sum c_n$'nin $q$ parametreli *Euler dönüşümüdür*. Kısmi toplamları nedir? Kısmi toplamları bir yer kaydırın: $u_0 = 0$ ve $k \ge 1$ için $u_k = c_0 + \dots + c_{k-1}$ olsun, ayrıca şu olsun:
$$ T_n = \frac{1}{(1 + q)^n} \sum_{k=0}^{n} \binom nk q^{n-k} u_k . $$
Pascal kuralı $\binom{n+1}{k} = \binom nk + \binom{n}{k-1}$ şunu verir:
$$ T_{n+1} = \frac{1}{(1 + q)^{n+1}} \sum_{k=0}^{n} \binom nk q^{n-k} \big( q \, u_k + u_{k+1} \big) . $$
$T_n = \frac{1}{(1 + q)^{n+1}} \sum_k \binom nk q^{n-k} (1 + q) u_k$'yi çıkarır ve $u_{k+1} - u_k = c_k$ eşitliğini kullanırız. Sonuç $T_{n+1} - T_n = b_n$'dir. $T_0 = 0$ olduğundan
$$ b_0 + b_1 + \dots + b_{n-1} = T_n . $$ {#eq:smby-euler-partial}
Demek ki dönüşümün kısmi toplamları, başına bir sıfır konmuş kısmi toplamların $(E, q)$ ortalamalarıdır.

Sıfır, limitte hiçbir şeyi değiştirmez. $c_0, c_0 + c_1, \dots$ dizisinin $(E, q)$ ortalamaları $t_n$, $(1 + q)^{-n} \sum_k \binom nk q^{n-k} u_{k+1}$'dir. $T_{n+1}$ formülü gereğince bu şudur:
$$ t_n = (1 + q) \, T_{n+1} - q \, T_n . $$
$T_n \to s$ ise $t_n \to s$ olur. Tersine, $T_{n+1} = \frac{q}{1 + q} T_n + \frac{1}{1 + q} t_n$'dir. Demek ki $T_n$, $t_j$'lerin $\frac{1}{1 + q} \big( \frac{q}{1 + q} \big)^{n-1-j}$, $0 \le j \le n - 1$ ağırlıklarıyla bir toplamıdır. Bu matris düzenlidir ve $t_n \to s$, $T_n \to s$ verir.

## Alterne seriler için bir hata sınırı

Şimdi $q = 1$ ve $c_k = (-1)^k a_k$ olsun. Dönüşümün terimleri $b_m = 2^{-m-1} \delta_m$'dir; buradaki farklar şunlardır:
$$ \delta_m = \sum_{k=0}^{m} (-1)^k \binom mk a_k . $$ {#eq:smby-differences}
Demek ki $\delta_0 = a_0$, $\delta_1 = a_0 - a_1$ ve $\delta_2 = a_0 - 2 a_1 + a_2$'dir. $a_k = \frac{1}{k + 1}$ gibi yavaşça azalan bir dizi için bu sayılar küçüktür ve $2^{-m-1}$ çarpanları terimleri daha da küçültür. Sonraki teorem bunu bir sınıra dönüştürür. Teorem, $w \ge 0$ ile $a_k = \int_0^1 x^k w(x) \, dx$ biçimindeki diziler içindir. $\frac{1}{k + 1}$ için $w = 1$, $\frac{1}{2k + 1}$ için $w(x) = \frac{1}{2 \sqrt x}$ alırız.

::: theorem thm:smby-euler-acceleration (Alterne bir serinin Euler dönüşümü) {lean="none: Mathlib has no Euler transform of a series"}
$w \ge 0$, $(0, 1)$ üzerinde integrallenebilir olsun ve $k \ge 0$ için $a_k = \int_0^1 x^k w(x) \, dx$ olsun. O zaman $\sum (-1)^k a_k$ yakınsar. Toplamı $s$ ve $E_n = \sum_{m=0}^{n-1} 2^{-m-1} \delta_m$ ile şu geçerlidir:
$$ 0 \le s - E_n \le \frac{a_0}{2^n} , \qquad n \ge 0 . $$ {#eq:smby-euler-bound}
$E_n$ sayısı yalnızca $a_0, \dots, a_{n-1}$'i kullanır.
:::

::: proof
$0 \le x \le 1$ için $\sum_{k < n} (-1)^k x^k = \frac{1 - (-x)^n}{1 + x}$'tir. $w$ ile çarpar ve integral alırız:
$$ \Big| \sum_{k=0}^{n-1} (-1)^k a_k - \int_0^1 \frac{w(x)}{1 + x} \, dx \Big| \le \int_0^1 x^n w(x) \, dx = a_n . $$
$(0, 1)$ üzerinde $x^n w(x)$ fonksiyonları 0'a yakınsar ve en çok $w$'dir. Demek ki baskın yakınsaklık (@thm:mct-dominated) gereğince $a_n \to 0$'dır. Seri yakınsar ve $s = \int_0^1 \frac{w(x)}{1 + x} \, dx$'tir.

Binom teoremi gereğince $\delta_m = \int_0^1 (1 - x)^m w(x) \, dx$'tir. Oranı $\frac{1 - x}{2}$ olan sonlu geometrik seriyi toplarız. $1 - \frac{1 - x}{2} = \frac{1 + x}{2}$ olduğundan
$$ E_n = \int_0^1 w(x) \sum_{m=0}^{n-1} \frac{(1 - x)^m}{2^{m+1}} \, dx = \int_0^1 \frac{w(x)}{1 + x} \Big( 1 - \Big( \frac{1 - x}{2} \Big)^n \Big) \, dx . $$
Demek ki
$$ s - E_n = \int_0^1 \frac{w(x)}{1 + x} \Big( \frac{1 - x}{2} \Big)^n \, dx . $$ {#eq:smby-euler-error}
$0 < x < 1$ için $w(x)$'in çarpanı 0 ile $2^{-n}$ arasındadır. Bu, @eq:smby-euler-bound sınırını verir.
:::

::: example ex:smby-ln2 (On bir terimden ln 2 ve π/4 sayıları)
$a_k = \frac{1}{k + 1}$ ve $s = \ln 2 = 0.6931471806$ alın. Tablo, $n$ terimin kısmi toplamını $E_n$ ile karşılaştırır. Bütün hatalar, Bölüm 2'deki gibi, $s$ eksi yaklaşık değerdir.

| $n$ | Kısmi toplamın hatası | $E_n$'nin hatası | $2^{-n}$ sınırı |
| --- | --- | --- | --- |
| 1 | $-0.307$ | $0.193$ | $0.5$ |
| 2 | $0.193$ | $0.0681$ | $0.25$ |
| 5 | $-0.0902$ | $4.61 \cdot 10^{-3}$ | $3.1 \cdot 10^{-2}$ |
| 8 | $0.0586$ | $3.97 \cdot 10^{-4}$ | $3.9 \cdot 10^{-3}$ |
| 11 | $-0.0434$ | $3.79 \cdot 10^{-5}$ | $4.9 \cdot 10^{-4}$ |
| 20 | $0.0244$ | $4.35 \cdot 10^{-8}$ | $9.5 \cdot 10^{-7}$ |

On bir terimin kısmi toplamı $0.7365$'tir. Aynı on bir sayı $E_{11} = 0.6931092$ verir. $\frac\pi4 = 1 - \frac13 + \frac15 - \cdots$ için on bir terimin kısmi toplamının hatası $-0.0227$, $E_{11}$'in hatası $1.22 \cdot 10^{-4}$'tür. @fig:smby-euler, $\ln 2$ için hataları 25 terime kadar gösterir.
:::

::: figure fig:smby-euler {fig=n23-smby-euler width=0.85}
$\ln 2 = 1 - \frac12 + \frac13 - \cdots$ için hatalar, logaritmik ölçekte, terim sayısı $n$'ye göre, $1 \le n \le 25$. Çemberler: kısmi toplamlar. Noktalar: $E_n$ Euler dönüşümü. Kesikli doğru $2^{-n}$ sınırıdır.
:::

Bir programın binom katsayılarına ihtiyacı yoktur. $T_n$ sayıları, kısmi toplamlardan komşuların ortalamaları yinelenerek elde edilir: $u_0 = 0, u_1, \dots, u_n$ sayılarını bir sıraya koyun ve sıranın yerine $\frac{u_k + u_{k+1}}{2}$ biçimindeki $n$ ortalamayı yazın. $n$ turdan sonra bir sayı kalır ve bu sayı $T_n = E_n$'dir.

```go file=examples/N23/summability/euler.go region=euler
u := make([]float64, len(c)+1) // the partial sums, u[0] = 0
for k, x := range c {
    u[k+1] = u[k] + x
}
for n := len(c); n > 0; n-- {
    for k := 0; k < n; k++ {
        u[k] = (u[k] + u[k+1]) / 2
    }
}
return u[0]
```

::: pitfall pit:smby-euler-slow (Dönüşüm bir seriyi yavaşlatabilir)
Kazanç alterne işaretlerden gelir. $c_k = z^k$ için dönüşümün terimleri $b_n = \frac{1}{1 + q} \big( \frac{z + q}{1 + q} \big)^n$'dir. $q = 1$ alın. $z = -1$ için oran 0'dır ve bir terim yeter. $z = \frac12$ için oran $\frac34$'tür, dolayısıyla $1 + \frac12 + \frac14 + \cdots$ serisinin dönüşümü serinin kendisinden daha yavaş yakınsar.
:::

::: check chk:smby-euler
1. $\ln 2$ için $E_1, E_2, E_3$'ü, $0, 1, \frac12, \frac56$ kısmi toplamlarından komşuların ortalamalarıyla hesaplayın.
2. $\sum z^n$, gerçek doğru üzerindeki hangi $z$'ler için $(E, 1)$ toplanabilirdir? $\sum (-4)^n$, $(E, 1)$ toplanabilir midir, $(E, 2)$ toplanabilir midir?
3. @thm:smby-euler-acceleration teoreminde Euler dönüşümünü $q = \frac12$ ile kullanın. @eq:smby-euler-error eşitliğindeki $\frac{1 - x}{2}$ çarpanının $\frac{1 - 2x}{3}$'e dönüştüğünü gösterin ve yeni sınırı verin.
:::
