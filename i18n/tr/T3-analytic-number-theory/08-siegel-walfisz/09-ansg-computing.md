---
title: "Hesaplama"
source: content/T3-analytic-number-theory/08-siegel-walfisz/09-ansg-computing.md
source_hash: "f22be600"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sınıf sayılarından bütün L-değerleri

Sınıf sayısı formülü $L(1, \chi_D)$ değerlerini üçlülerin bir sayımına dönüştürür ve bir çalıştırma onları bir sınıra kadar olan bütün diskriminantlar için bulur.

::: algorithm alg:ansg-class-number (Sınıf sayıları ve 1'deki değerler)
**Girdi:** bir $X \ge 3$ sınırı.

1. $0 \le n \le X$ için $h(n) = 0$ koyun.
2. $a \ge 1$ ve $n = 4ac - b^2 \le X$ olan bütün $0 \le b \le a \le c$ tam sayıları için:
   | $0 < b < a < c$ ise $h(n)$'ye, $b$'li ve $-b$'li formlar için, $2$ ekleyin.
   | Değilse $h(n)$'ye $1$ ekleyin.
3. Her $D = -n$ temel diskriminantı için $L(1, \chi_D) = \frac{2 \pi h(n)}{w \sqrt n}$'yi hesaplayın; burada $D = -3$ için $w = 6$, $D = -4$ için $w = 4$, bunların dışında $w = 2$'dir.

**Çıktı:** $-X \le D < 0$ olan bütün temel diskriminantlar için $h(D)$ ve $L(1, \chi_D)$.
:::

```go file=examples/T3/siegel/classnumber.go region=classnumbers
h := make([]int32, X+1)
for a := 1; 3*a*a <= X; a++ {
    for b := 0; b <= a; b++ {
        for c := a; 4*a*c-b*b <= X; c++ {
            if 0 < b && b < a && a < c {
                h[4*a*c-b*b] += 2 // the forms with b and with -b
            } else {
                h[4*a*c-b*b]++
            }
        }
    }
}
return h
```

Döngü yaklaşık $X^{3/2}$ adım atar. $X = 10^6$ için $303\,968$ temel diskriminant vardır. `examples` klasöründeki `go test -v ./T3/siegel -args -long` komutu tam listeyi çalıştırır. Bu, yaklaşık $10$ saniye işlemci süresi alır. Olağan testler $X = 10^5$'te durur.

$-163$'ten sonraki ilk daha küçük değer $L(1, \chi_{-85507}) = 0.2364$'tür ve $h = 22$'dir. $10^6$'ya kadar en küçük değer $L(1, \chi_{-991027}) = 0.1988$'dir ve $h = 63$'tür. @fig:ansg-l-one küçük $|D|$'leri gösterir.

::: figure fig:ansg-l-one {fig=t3-ansg-l-one width=0.95}
$|D| \le 1000$ olan temel diskriminantlar için $L(1, \chi_D)$ değerleri; solda $D < 0$, sağda $D > 0$. Çemberler her yandaki en küçük değeri, $D = -163$'te ve $D = 437$'de, işaretler.
:::

$-991027$'deki değer hâlâ $\frac{1}{2 \log \log |D|}$'den büyüktür. Siegel teoremi büyük $|D|$ için $e^{-\sqrt{\log |D|}}$ gibi çok daha küçük değerlere izin verirdi. @exr:ansg-compute bu ölçeğe bakar. $1, 2, 3, 4, 5$ sınıf sayıları listede son kez $D = -163$, $-427$, $-907$, $-1555$ ve $-2683$'te ortaya çıkar.

## Gösterimleri saymak

::: algorithm alg:ansg-representations (Bir asal artı bir karesiz sayı)
**Girdi:** bir $n \ge 3$ tam sayısı.

1. Bütün $m \le n$'leri karesiz olarak işaretleyin. $d^2 \le n$ olan her $d \ge 2$ için $d^2$'nin bütün katlarının işaretini kaldırın.
2. $R = 0$ koyun. Her $p < n$ asalı için, $n - p$'nin işareti hâlâ duruyorsa $R$'ye $1$ ekleyin.

**Çıktı:** $R(n)$, $n$'yi bir asal artı bir karesiz sayı olarak yazmanın yollarının sayısı.
:::

```go file=examples/T3/siegel/representations.go region=representations
free, count := PowerFree(n, k), 0
progressions.EachPrime(n-1, func(p int) {
    if free[n-p] {
        count++
    }
})
return count
```

Burada $k = 2$'dir. $k = 3$ ile program, @exr:ansg-cubefree alıştırmasındaki gibi, küp çarpanı olmayan sayıları sayar.

## Teoremin aralığındaki hata

$A = 2$ ve verilen bir $x$ için bütün $q \le \log^2 x$'leri ve $q$ ile aralarında asal bütün sınıfları alırız ve $\big| \psi(x; q, a) - \frac{x}{\varphi(q)} \big|$'nun en büyük değerini ararız.

| $x$ | en büyük $q$ | en büyük hata | hangi $q$ ve $a$'da | $\sqrt x$ | $x e^{-\sqrt{\log x}}$ |
|---|---|---|---|---|---|
| $10^3$ | $47$ | $20.2$ | $34$, $33$ | $31.6$ | $72.2$ |
| $10^4$ | $84$ | $63.0$ | $16$, $5$ | $100$ | $480.8$ |
| $10^5$ | $132$ | $186.8$ | $53$, $29$ | $316.2$ | $3360.5$ |
| $10^6$ | $190$ | $726.9$ | $34$, $13$ | $1000$ | $24308.7$ |

En büyük hata $\sqrt x$'in altında kalır. Son sütun teoremdeki sınırın biçimindedir, ama çok küçük $\kappa$ sabitinin yerinde $1$ vardır. Demek ki teorem gördüğümüzden çok daha zayıftır. Değeri, bütün $x$'ler ve aralıktaki bütün $q$'lar için hiçbir hipotez olmadan geçerli olmasıdır.

::: check chk:ansg-computing
1. $X = 8$ için @alg:ansg-class-number algoritmasını izleyin. Hangi $(a, b, c)$ üçlüleri ortaya çıkar ve hangi sınıf sayıları elde edilir?
2. Programın ilk döngüsü neden $3a^2 \le X$'te durur?
3. $-991027$'nin sınıf sayısı $63$'tür. $L(1, \chi_D)$, $1$ olsaydı yaklaşık olarak kaç olurdu?
:::
