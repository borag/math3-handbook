---
title: Euler'in phi fonksiyonu
source: content/D1-discrete-mathematics/05-inclusion-exclusion/05-euler-totient.md
source_hash: "826e0999"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$1 \le m \le 12$ olmak üzere $m/12$ kesirlerinden hangileri zaten en sade biçimdedir? $\gcd(m, 12) = 1$ olanlar: payları 1, 5, 7 ve 11 olan kesirler. Böyle $m$'lerin sayısı sayı teorisinin temel bir fonksiyonudur ve içerme ve dışlama onun için bir formül verir.

## Fonksiyon

F1 Bölüm 9, [[euler-phi|Euler phi fonksiyonunu]] tanımlar (@def:euler-phi): $n \ge 1$ bir tam sayı olmak üzere $\varphi(n)$, $1 \le m \le n$ ve $\gcd(m, n) = 1$ koşullarını sağlayan $m$ tam sayılarının sayısıdır. Buna Euler'in totient fonksiyonu da denir. Yani $\varphi(n)$, $[n]$ içinde $n$ ile [[coprime|aralarında asal]] olan sayıları sayar. $\varphi(1) = 1$ olur ve bir $p$ [[prime|asalı]] için $\varphi(p) = p - 1$ olur. İlk değerler aşağıdadır.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $\varphi(n)$ | 1 | 1 | 2 | 2 | 4 | 2 | 6 | 4 | 6 | 4 | 10 | 4 |

F1 Bölüm 9, $\varphi$ fonksiyonunu Çin kalan teoremiyle hesaplar: $\gcd(m, n) = 1$ olduğunda $\varphi(mn) = \varphi(m) \varphi(n)$ olur (@prop:pc-phi-multiplicative). İçerme ve dışlama ise doğrudan $n$'nin asal bölenlerinden bir formül verir.

## Çarpım formülü

Tek bir olguya ihtiyacımız var: $d \ge 2$ ise $d$'yi bölen bir asal vardır. Gerçekten, $d$'nin $q \ge 2$ olan en küçük $q$ böleni bir asaldır, çünkü $q$'nun 2 ile $q - 1$ arasındaki bir böleni, $d$'nin daha küçük bir böleni olurdu.

::: theorem thm:totient-formula (Çarpım formülü)
$n \ge 1$ ve $p_1, \dots, p_r$, $n$'yi bölen birbirinden farklı asalların hepsi olsun. O zaman
$$ \varphi(n) = n \prod_{i=1}^{r} \left( 1 - \frac{1}{p_i} \right) . $$ {#eq:ie-totient}
:::

::: proof
$U = [n]$, $A_i$ de $[n]$ içindeki $p_i$'nin katlarının kümesi olsun. Önce, $m \in [n]$, ancak ve ancak $A_i$ kümelerinin hiçbirinde değilse $n$ ile aralarında asaldır. $p_i \mid m$ ise $p_i$, $m$ ile $n$'nin 1'den büyük bir ortak bölenidir, dolayısıyla $\gcd(m, n) \ne 1$ olur. $\gcd(m, n) = d \ge 2$ ise $d$'yi bir $p$ asalı böler; bu yüzden $p$, $n$'yi böler ve $p_i$'lerden biridir, ayrıca $m$'yi de böler.

Sonra, $J \subseteq [r]$ için $d_J = \prod_{i \in J} p_i$ ve $d_\varnothing = 1$ olsun. $i \in J$ olan her $p_i$'ye bölünen bir tam sayı, farklı asallar aralarında asal olduğundan, @cor:div-coprime-product sonucunun tekrar tekrar uygulanmasıyla $d_J$'ye bölünür. Yani $A_J$, $[n]$ içindeki $d_J$'nin katlarının kümesidir. $d_J$, $n$'yi böldüğü için bunlardan tam $n / d_J$ tane vardır. @thm:inclusion-exclusion gereğince şu olur:
$$ \varphi(n) = \sum_{J \subseteq [r]} (-1)^{\lvert J \rvert} \frac{n}{d_J} = n \sum_{J \subseteq [r]} \prod_{i \in J} \left( -\frac{1}{p_i} \right) = n \prod_{i=1}^{r} \left( 1 - \frac{1}{p_i} \right) . $$
Son adım çarpımı açar: açılımın her terimi her $1 - 1/p_i$ çarpanından ya 1'i ya da $-1/p_i$'yi seçer; $J$ kümesi de $-1/p_i$'nin seçildiği çarpanları kaydeder.
:::

::: lean thm:totient-formula
:::

$n = 30 = 2 \cdot 3 \cdot 5$ için formül $\varphi(30) = 30 \cdot \frac12 \cdot \frac23 \cdot \frac45 = 8$ verir. @fig:ie-totient-sieve içindeki resim aynı sayımı bir kalbur olarak gösterir: her asal çarpanın katlarının üstünü çizin ve geriye kalanları sayın.

::: figure fig:ie-totient-sieve {fig=d1-totient-sieve width=0.85}
1'den 30'a kadar sayılar; 2'nin, 3'ün ve 5'in katlarının üstü, her asal için ayrı bir çizgiyle çizilmiştir. Geriye kalan, boyalı sekiz sayı 30 ile aralarında asal olan sayılardır, yani $\varphi(30) = 8$ olur. İki ya da üç çizgisi olan bir sayının üstü birden çok kez çizilmiştir; üstü çizilen sayıları saymak için içerme ve dışlamanın gerekmesinin nedeni budur.
:::

::: example ex:ie-totient-values (Asal kuvvetler ve diğerleri)
$p$ asal ve $a \ge 1$ olmak üzere $n = p^a$ ise tek asal çarpan $p$'dir ve F1 Bölüm 9'daki doğrudan sayımın da verdiği gibi $\varphi(p^a) = p^a (1 - 1/p) = p^a - p^{a-1}$ olur. Yani $\varphi(8) = 4$ ve $\varphi(81) = 54$ olur. $n = 100 = 2^2 \cdot 5^2$ için $\varphi(100) = 100 \cdot \frac12 \cdot \frac45 = 40$ olur.
:::

Formül yalnızca asal çarpanların kümesine ve $n$'ye bağlıdır, üslere bağlı değildir. Formül @prop:pc-phi-multiplicative için ikinci bir ispat verir: $\gcd(m, n) = 1$ olduğunda $mn$'nin asal bölenleri, $m$'ninkilerle $n$'ninkilerin birleşimidir ve ortak asalları yoktur. Ayrıntılar @exr:ie-totient-product alıştırmasında istenir.

## Kalburlar

F1 Bölüm 9'daki Eratosthenes kalburu (@alg:sieve) $n$'ye kadar olan asalları listeler: üstü henüz çizilmemiş her sayıyı tutun ve onun daha büyük katlarının üstünü çizin. Aynı fikir, her $m$'yi çarpanlarına ayırmadan, $m \le n$ olan bütün $m$'ler için $\varphi(m)$'yi bir kerede hesaplar. $\varphi(m) = m$ ile başlayın ve $m$'yi bölen her asal $p$ için bir kez $1 - 1/p$ ile çarpın.

::: algorithm alg:totient-sieve (Totient kalburu)
Girdi: bir $n \ge 1$ tam sayısı. Çıktı: $1 \le m \le n$ için $\varphi(m)$.

1. Her $m \le n$ için $t(m) = m$ olsun.
2. $p = 2, 3, \dots, n$ için: $t(p) = p$ ise $p$'nin $m \le n$ olan her $m$ katı için $t(m)$ yerine $t(m) - t(m)/p$ yazın.
3. $t$'yi döndürün.
:::

::: lean alg:totient-sieve
:::

Bu neden doğrudur? $p$ işlenmeden hemen önce, çarpım $m$'yi bölen $q < p$ asalları üzerinden alınmak üzere $t(m) = m \prod (1 - 1/q)$ olur; dolayısıyla ancak ve ancak $p$'den küçük hiçbir asal $p$'yi bölmüyorsa, yani $p$ asalsa $t(p) = p$ olur. Bir $p$ asalı $m$'yi böldüğünde $t(m)$ hâlâ $p$ ile bölünür: $t(m) = (m / \prod q) \prod (q - 1)$ olur ve $p$, $m / \prod q$ sayısını böler. Yani $t(m) - t(m)/p = t(m) (1 - 1/p)$ bir tam sayıdır ve adımlar kesin kalır. Sonunda $m$'nin her asal çarpanı bir kez kullanılmıştır ve @eq:ie-totient gereğince $t(m) = \varphi(m)$ olur.

```go file=examples/D1/sieve/sieve.go region=totient
phi := make([]int, n+1)
for m := range phi {
    phi[m] = m
}
for p := 2; p <= n; p++ {
    if phi[p] != p {
        continue // p is not prime: a prime below p has already changed phi[p]
    }
    for m := p; m <= n; m += p {
        phi[m] -= phi[m] / p // multiply phi[m] by (1 - 1/p), exactly
    }
}
return phi
```

Testler kalburu, her $n \le 2000$ için $\gcd(m, n) = 1$ olan $m$'lerin bir sayımıyla karşılaştırır. Paketin örneği, yukarıdaki tablodaki gibi $n \le 12$ için değerleri yazdırır:

```text
[1 1 2 2 4 2 6 4 6 4 10 4]
```

::: check chk:ie-totient
1. $\varphi(36)$, $\varphi(49)$ ve $\varphi(210)$ değerlerini hesaplayın.
2. $n \ge 3$ asal değilse $\varphi(n) \le n - 2$ olduğunu gösterin.
3. $1 \le m \le 60$ olmak üzere $m/60$ kesirlerinden kaç tanesi en sade biçimdedir?
:::
