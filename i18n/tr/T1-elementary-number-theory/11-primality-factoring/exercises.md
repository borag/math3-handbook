---
title: Alıştırmalar
source: content/T1-elementary-number-theory/11-primality-factoring/exercises.md
source_hash: "6750846b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:prt-fermat-91 {level=1}
91 için Fermat testini 2 ve 3 tabanlarıyla çalıştırın. Hesapları 7 ve 13 modülünde yapın. Hangi taban 91'in bileşik olduğunu ispatlar? 91, öbür tabana göre bir sahte asal mıdır?
:::

::: exercise exr:prt-fermat-6077 {level=1}
$6077$ sayısını Fermat yöntemiyle çarpanlarına ayırın. @alg:prt-fermat-factor algoritmasının denediği $x$ değerlerini listeleyin.
:::

::: exercise exr:prt-561-direct {level=1}
Korselt ölçütünü kullanmadan, 3, 11 ve 17 modüllerinde çalışarak 561 ile aralarında asal olan her $a$ için $a^{560} \equiv 1 \pmod{561}$ olduğunu gösterin.
:::

::: exercise exr:prt-carmichael-small {level=2}
$1105$ ve $1729$ sayılarının Carmichael sayısı olduğunu gösterin. 1729 için Miller-Rabin testinin onu ele verdiği, $a \geq 2$ olan en küçük tabanı bulun.
:::

::: exercise exr:prt-carmichael-shape {level=2}
@thm:prt-korselt teoremini kullanarak bir Carmichael sayısının tek sayı olduğunu ve en az üç asal çarpanı bulunduğunu gösterin. İkinci kısım için $n = pq$ ve $p < q$ olduğunu varsayın, sonra $n - 1$ sayısına $q - 1$ modülünde bakın.
:::

::: exercise exr:prt-chain-2047 {level=2}
$n = 2047$ ve $a = 3$ için @alg:prt-miller-rabin algoritmasının zincirini hesaplayın. 2047, 3 tabanına göre bir sahte asal mıdır? Güçlü bir sahte asal mıdır?
:::

::: exercise exr:prt-pepin-small {level=2}
@prop:prt-pepin önermesiyle $F_3 = 257$ sayısının asal olduğunu elle ispatlayın. $k = 0, \dots, 7$ için $3^{2^k} \bmod 257$ değerlerini listeleyin. Sonra aynısını $F_4 = 65\,537$ için bir bilgisayarla yapın.
:::

::: exercise exr:prt-chain-prime {level=2}
$n$ tek sayı olan bir asal olsun, $d$ tek sayı olmak üzere $n - 1 = 2^s d$ ve $1 \leq a \leq n - 1$ olsun. $a^d \equiv 1$ olduğunu ya da bir $r < s$ için $a^{2^r d} \equiv -1$ olduğunu gösterin. Bundan, bir asalın hiçbir zaman güçlü sahte asal olmadığını çıkarın.
:::

::: exercise exr:prt-chernick {level=3}
$k \geq 1$, $6k + 1$, $12k + 1$ ve $18k + 1$ sayılarının üçü de asal olacak biçimde seçilsin. Çarpımlarının bir Carmichael sayısı olduğunu gösterin. Böyle ilk iki $k$ değerini bulun.
:::

::: exercise exr:prt-ll-converse {level=3}
@thm:prt-lucas-lehmer teoreminin öbür yarısını ispatlayın: $M = M_p$ asal ise $M \mid s_{p-2}$ olur. İspatındaki $X$ halkasını $q = M$ ile kullanın ve sırayla şunları gösterin: $\left(\frac{3}{M}\right) = -1$, $X$ içinde $(a + b\sqrt 3)^M = a - b\sqrt 3$, $\omega = (1 + \sqrt 3)^2/2$ ve $\omega^{(M+1)/2} = -1$.
:::

::: exercise exr:prt-order-factor {level=3}
$n = pq$ olsun, burada $p \neq q$ tek sayı olan asallardır. $k$, $\lambda_C(n)$ sayısının bir katı olsun, örneğin bir RSA anahtarı için $ed - 1$. $t$ tek sayı olmak üzere $k = 2^s t$ yazın. Bir tersinir eleman $a$ için $a^t, a^{2t}, \dots, a^{2^s t}$ zincirinin 1'de bittiğini gösterin. Ayrıca tersinir elemanların en az yarısı için ilk 1'den önceki terimin, $\pm 1$ dışında 1'in bir karekökü olduğunu gösterin. Gizli $d$ sayısının $n$'nin çarpanlarını ortaya çıkardığı sonucuna varın ve bunu @ex:pc-rsa-small örneğindeki anahtar için deneyin.
:::

::: exercise exr:prt-miller-source {level=4 source=miller1976}
Miller'ın makalesini okuyun. Makale hangi testi veriyor ve genelleştirilmiş Riemann hipotezi, bileşik bir sayıyı ele veren en küçük tabanı nasıl sınırlıyor?
:::

::: exercise exr:prt-rabin-source {level=4 source=rabin1980}
Rabin'in makalesini okuyun. Yalancıların payını nasıl sınırlıyor ve algoritmalarda rastgele seçimlerin kullanımı hakkında ne söylüyor?
:::

::: exercise exr:prt-aks-source {level=4 source=agrawal2004}
Agrawal, Kayal ve Saxena'nın makalesini okuyun. Testlerinin denetlediği özdeşliği yazın ve bu özdeşliğin neden asal $n$ için geçerli, bileşik $n$ için geçersiz olduğunu açıklayın.
:::

::: exercise exr:prt-carmichael-source {level=4 source=alford1994}
Alford, Granville ve Pomerance'ın makalesini okuyun. $p - 1$ sayısı sabit bir $L$ sayısını bölen $p$ asallarından çok sayıda Carmichael sayısını nasıl oluşturuyorlar?
:::

::: exercise exr:prt-rsa250-source {level=4 source=boudot2020}
RSA-240 ve RSA-250 raporunu okuyun. Sayı cismi kalburunun hangi adımları en çok zaman aldı ve her çarpanlara ayırma ne kadar bilgisayar zamanı gerektirdi?
:::

::: exercise exr:prt-compute-test {level=2 compute=true}
Go paketi `primality` ile $10^{100} + 1, \dots, 10^{100} + 1000$ sayılarını `ProbablyPrime` ile test edin ve sonuçları standart kütüphanenin `big.ProbablyPrime` fonksiyonuyla karşılaştırın. Kaç asal var ve asal sayı teoremi kaç asal öngörüyordu?
:::

::: exercise exr:prt-compute-rho {level=2 compute=true}
$2^{59} - 1$ sayısını `factor` paketinin `Rho` fonksiyonuyla çarpanlarına ayırın. Sonra `Rho` fonksiyonunu `math/big` ile yeniden yazın ve $2^{67} - 1$ sayısını çarpanlarına ayırın. Her çarpanlara ayırma kaç adım sürüyor ve bu sayı, küçük çarpanın kareköküne göre nasıldır?
:::
