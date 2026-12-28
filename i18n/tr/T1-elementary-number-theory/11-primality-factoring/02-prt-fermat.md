---
title: Fermat testi ve başarısızlıkları
source: content/T1-elementary-number-theory/11-primality-factoring/02-prt-fermat.md
source_hash: "2ee3c2da"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Fermat'nın küçük teoremi (@thm:fermat-little) gereğince, $n$ asal ise $1 \leq a \leq n - 1$ olan her $a$ için $a^{n-1} \equiv 1 \pmod n$ olur. Bu yüzden $a^{n-1} \not\equiv 1$ olan tek bir $a$ tabanı, bir çarpan bulmadan $n$'nin bileşik olduğunu ispatlar.

::: algorithm alg:prt-fermat (Fermat testi)
1. girdi: $n \geq 5$ ve $t$ tur sayısı
2. $t$ kez tekrarlayın:
3. | $2 \leq a \leq n - 2$ olan rastgele bir $a$ seçin
4. | $a^{n-1} \bmod n \neq 1$ ise “bileşik” döndürün
5. “muhtemelen asal” döndürün
:::

```go file=examples/T1/primality/primality.go region=fermat
// Fermat reports whether n >= 2 passes the Fermat test to the base a, that
// is, whether a^(n-1) ≡ 1 (mod n). A prime n passes for every a with
// gcd(a, n) = 1. A composite n that passes is a pseudoprime to the base a.
func Fermat(n, a uint64) bool {
    return modarith.PowMod(a, n-1, n) == 1
}
```

“Bileşik” cevabı her zaman doğrudur. “Muhtemelen asal” cevabı yanlış olabilir. Bu kısmın geri kalanı bunun nasıl olduğunu gösterir.

## Sahte asallar

::: definition def:prt-pseudoprime (Sahte asal)
$a \geq 2$ olsun. $a^{n-1} \equiv 1 \pmod n$ olan bileşik bir $n$ sayısına $a$ tabanına göre **sahte asal** (pseudoprime) denir.
:::

::: lean def:prt-pseudoprime
:::

1820'de Sarrus, $341 = 11 \cdot 31$ sayısının 2 tabanına göre sahte asal olduğunu fark etti [@sarrus1820]. Gerçekten $2^{10} = 1024 = 3 \cdot 341 + 1$ olduğundan $2^{340} = (2^{10})^{34} \equiv 1 \pmod{341}$ olur. 3 tabanı bu sayıyı ele verir, çünkü $3^{340} \equiv 56 \pmod{341}$. Sahte asallar seyrektir. @fig:prt-pseudoprimes içindeki resmin gösterdiği gibi, $10^6$'nın altında 78 498 asal sayı varken 2 tabanına göre yalnızca 245 sahte asal vardır.

::: figure fig:prt-pseudoprimes {fig=t1-prt-pseudoprimes width=0.85}
$10^2 \leq x \leq 10^6$ için $x$'e kadar olan asalların, 2 tabanına göre sahte asalların ve Carmichael sayılarının sayısı, logaritmik ölçeklerle. $10^6$'ya kadar bu sayılar 78 498, 245 ve 43'tür. 2 tabanına göre ilk sahte asal 341'dir ve $10^4$'ün altında bunlardan 22 tane vardır.
:::

$n$ bir $b$ tersinir elemanı için testi geçemiyorsa, tersinir elemanların en az yarısı için de geçemez. Gerçekten, $a$ bir yalancı ise, yani $a^{n-1} \equiv 1$ ise, $(ab)^{n-1} \equiv b^{n-1} \not\equiv 1$ olur. Böylece $a \mapsto ab$ yalancıları öbür tersinir elemanlara birebir gönderir ve en çok $\varphi(n)/2$ yalancı vardır. O zaman @alg:prt-fermat algoritmasının her turu yanlış cevap olasılığını yarıya indirirdi. Sorun şudur: bazı bileşik sayılarda böyle bir $b$ yoktur.

## Carmichael sayıları

::: definition def:prt-carmichael (Carmichael sayısı)
$\gcd(a, n) = 1$ olan her $a$ için $a^{n-1} \equiv 1 \pmod n$ sağlayan bileşik bir $n$ sayısına **Carmichael sayısı** (Carmichael number) denir.
:::

::: lean def:prt-carmichael
:::

@def:ord-carmichael gereğince, bileşik bir $n$ sayısı ancak ve ancak $\lambda_C(n) \mid n - 1$ ise Carmichael sayısıdır. Korselt, 1899'da henüz hiçbir örnek bilinmezken aşağıdaki testi, yani **Korselt ölçütü**nü (Korselt's criterion) buldu [@korselt1899].

::: theorem thm:prt-korselt (Korselt ölçütü)
Bileşik bir $n$ sayısı ancak ve ancak $n$ karesizsa ve $n$'yi bölen her $p$ asalı için $p - 1 \mid n - 1$ ise Carmichael sayısıdır.
:::

::: proof
@prop:ord-carmichael-formula gereğince $\lambda_C(n)$, $n$'nin asal çarpanlara ayrılışındaki $p^e$ asal kuvvetleri üzerinden $\lambda_C(p^e)$ sayılarının en küçük ortak katıdır. Bu yüzden ancak ve ancak her $\lambda_C(p^e)$ sayısı $n - 1$'i bölüyorsa $\lambda_C(n) \mid n - 1$ olur.

$n$ çift olsun. Bileşik çift bir $n$, ya 4'e ya da tek sayı olan bir $p$ asalına bölünür ve o zaman $\lambda_C(4) = 2$, $e \geq 3$ için $\lambda_C(2^e) = 2^{e-2}$ ya da $\lambda_C(p^e) = p^{e-1}(p - 1)$ çifttir. Dolayısıyla $\lambda_C(n)$ çifttir ve tek sayı olan $n - 1$'i bölmez, yani $n$ Carmichael sayısı değildir. Korselt koşulu da sağlanmaz, çünkü ya $n$ karesiz değildir ya da $p - 1$ çifttir ve $n - 1$'i bölmez.

$n$ tek sayı olsun. Her $\lambda_C(p^e) = p^{e-1}(p - 1)$ sayısı, ancak ve ancak $e = 1$ ve $p - 1 \mid n - 1$ ise $n - 1$'i böler, çünkü $n$'yi bölen $p$, $n - 1$'i bölemez.
:::

::: lean thm:prt-korselt
:::

$561 = 3 \cdot 11 \cdot 17$ sayısı karesizdir ve $2$, $10$ ve $16$ sayıları $560$'ı böler. Yani 561 bir Carmichael sayısıdır, hem de en küçüğü. Carmichael bunu 1910'da yayımladı [@carmichael1910]; sonrakiler $1105 = 5 \cdot 13 \cdot 17$ ve $1729 = 7 \cdot 13 \cdot 19$'dur. Korselt ölçütü ayrıca bir Carmichael sayısının tek sayı olduğunu ve en az üç asal çarpanı bulunduğunu gösterir (@exr:prt-carmichael-shape). $10^6$'nın altında bunlardan 43 tane vardır. 1994'te Alford, Granville ve Pomerance bunların sonsuz sayıda olduğunu, hatta yeterince büyük her $x$ için $x$'in altında $x^{2/7}$'den fazla olduğunu ispatladı [@alford1994].

Bir Carmichael sayısında Fermat testi “bileşik” cevabını yalnızca $\gcd(a, n) > 1$ olan bir $a$ tabanı için verir. $n$'nin asal çarpanları büyükse böyle tabanlar seyrektir ve test hemen hemen her zaman “muhtemelen asal” der. Sonraki iki kısım bunu düzeltir.

::: check chk:prt-fermat
1. 15, 4 tabanına göre sahte asal mıdır? 2 tabanına göre?
2. $2821 = 7 \cdot 13 \cdot 31$ sayısının Carmichael sayısı olup olmadığına Korselt ölçütüyle karar verin.
3. $\lambda_C(561)$ değerini hesaplayın ve 560'ı böldüğünü kontrol edin.
:::
