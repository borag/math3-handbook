---
title: "Chebyshev sınırları ve Bertrand postulatı"
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/index.md
source_hash: "d5923bc5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1000'in altında 168 asal, 100 000'in altında 9592 asal vardır. Öklid asalların hiç bitmediğini ispatladı ama ispatı, verilen bir sınıra kadar kaç asal olduğu konusunda hiçbir fikir vermez. @fig:cheb-opening içindeki resim, 1000'e kadar $\pi(x)$ sayısını gösteriyor. Bu sayı $x$'ten biraz daha yavaş büyür ve $x/\log x$ ile $1.26\, x/\log x$ arasında kalır.

::: figure fig:cheb-opening {fig=t1-cheb-opening width=0.85}
$x \leq 1000$ için $x$'e kadar olan asalların sayısı $\pi(x)$. $x = 17$'den itibaren basamaklı çizgi $x/\log x$ (alttaki eğri) ile $1.26\, x/\log x$ (üstteki eğri) arasında yer alır.
:::

Bu bölüm, sabit çarpanlar farkıyla $\pi(x)$'in $x/\log x$ büyüklüğünde olduğunu ispatlar. Araçlar elementerdir: bir asalın $n!$ içindeki üssü ve $4^n$'ye yakın olan, $2n$'ye kadar olan asallardan oluşan merkezî binom katsayısı $\binom{2n}{n}$. Aynı araçlar, $n$ ile $2n$ arasında her zaman bir asal bulunduğunu söyleyen Bertrand postulatını da ispatlar. Sonra bölüm, asallar üzerinden alınan $1/p$ toplamının sınırlı olmadığını gösterir ve $\equiv 1 \pmod n$ olan sonsuz sayıda asal bulur. Bölüm, ispatları T3'te verilecek olan Dirichlet teoremiyle ve Hadamard ile de la Vallée Poussin teoremiyle sona erer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- küçük $x$ için $\pi(x)$, $\theta(x)$ ve $\psi(x)$ değerlerini hesaplamak ve Gauss ile Legendre'ın $x/\log x$ tahminini açıklamak;
- bir asalın $n!$ içindeki üssünü Legendre formülüyle, bir binom katsayısındaki üssünü Kummer teoremiyle hesaplamak;
- $\binom{2n}{n}$ için ve $n$'ye kadar olan asalların çarpımı için sınır bulmak ve $\pi(x)$ için Chebyshev sınırlarını çıkarmak;
- Bertrand postulatını Erdős yöntemiyle ispatlamak;
- $\sum 1/p$ toplamının ıraksadığını ve $\equiv 1 \pmod n$ olan sonsuz sayıda asal bulunduğunu ispatlamak;
- Dirichlet teoremini ve asal sayı teoremini ifade etmek.

## Ön koşullar

F1'den Öklid'in asallar teoremi (@thm:infinitely-many-primes), [[binomial-coefficient|binom katsayıları]] ve binom teoremi (@thm:binomial-theorem) ile [[sieve-of-eratosthenes|Eratosthenes kalburu]] gerekir. Bu ciltten bir tersinir elemanın mertebesi (@def:ord-order, @prop:ord-divides), @prop:qres-primes-4k1 önermesindeki $\equiv 1 \pmod 4$ olan asallar ve Bölüm 5'ten von Mangoldt fonksiyonu $\Lambda$, Möbius ters çevirme formülü ve harmonik toplam (@lem:arf-harmonic) gerekir. Logaritma, her yerde doğal logaritmadır.
