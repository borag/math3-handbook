---
title: Asalları saymak
source: content/T1-elementary-number-theory/10-chebyshev-bertrand/01-cheb-counting.md
source_hash: "c9e5ec00"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: definition def:cheb-prime-counting (Asal sayma fonksiyonu)
$x$ gerçek sayısı için **asal sayma fonksiyonu** (prime-counting function) $\pi(x)$, $p \leq x$ olan asalların sayısıdır.
:::

::: lean def:cheb-prime-counting
:::

Böylece $\pi(10) = 4$ ve $\pi(100) = 25$ olur. Burada $\pi$, $3.14159\ldots$ sayısı değildir. Bağlam ikisini her zaman ayırır. Bir dizüstü bilgisayarda bir kalbur, yaklaşık $10^{10}$'a kadar olan $x$ için $\pi(x)$ değerini hesaplar. Daha büyük değerler için, asalları listelemeden sayan daha akıllı yöntemler gerekir.

| $x$ | 10 | $10^2$ | $10^3$ | $10^4$ | $10^6$ | $10^9$ | $10^{12}$ |
| ---- | --- | --- | ---- | ---- | ----- | -------- | ----------- |
| $\pi(x)$ | 4 | 25 | 168 | 1229 | 78 498 | 50 847 534 | 37 607 912 018 |
| $x/\pi(x)$ | 2.5 | 4.0 | 6.0 | 8.1 | 12.7 | 19.7 | 26.6 |

Son satır, $x$ her 1000 katına çıktığında yaklaşık $6.9$, her 10 katına çıktığında ise $6.9/3 \approx 2.3$ artar. $\log 10 = 2.30\ldots$ olduğundan bu, $x/\pi(x)$ değerinin $\log x$'e yakın olduğunu, yani $\pi(x)$ değerinin $x/\log x$'e yakın olduğunu söyler.

## Gauss ve Legendre'ın tahminleri

Gauss, üç milyona kadar uzanan tablolardan yararlanarak asalları 1000 sayılık bloklar hâlinde saydı. 1849 tarihli bir mektubunda, yaklaşık 1792'de, on beş yaşındayken, asalların $x$ civarındaki yoğunluğunun yaklaşık $1/\log x$ olduğunu bulduğunu anımsadı. @fig:cheb-gauss-table içindeki resim onun sayımını $100\,000$'e kadar yineliyor.

::: figure fig:cheb-gauss-table {fig=t1-cheb-gauss-table width=0.85}
100 000'e kadar her 1000 sayılık blokta bulunan asalların sayısı (noktalar) ve $1000/\log x$ yoğunluğu (eğri). İlk blokta 168, yüzüncü blokta 87 asal vardır.
:::

Legendre, $\pi(x) \approx x/(A \log x + B)$ tahminini 1798'de yayımladı ve 1808'de $A = 1$ ve $B = -1.08366$ değerlerini verdi [@legendre1798; @legendre1808]. İkisi de $\pi(x) \log x / x$ ifadesinin sınırlı kaldığını bile ispatlayamadı. Chebyshev bunu 1852'de, bu bölümün elementer yöntemiyle ispatladı [@chebyshev1852].

## Chebyshev fonksiyonları

Her asalı $\log p$ ağırlığıyla saymak, toplamları ele almayı kolaylaştırır.

::: definition def:cheb-theta-psi (Chebyshev fonksiyonları)
$x > 0$ gerçek sayısı için **Chebyshev fonksiyonları** (Chebyshev functions) şunlardır:
$$
\theta(x) = \sum_{p \leq x} \log p, \qquad \psi(x) = \sum_{n \leq x} \Lambda(n) = \sum_{p^k \leq x} \log p ,
$$
burada $p$ asallar üzerinde dolaşır ve $\Lambda$, Bölüm 5'teki von Mangoldt fonksiyonudur.
:::

::: lean def:cheb-theta-psi
:::

Böylece $\theta(x)$, $x$'e kadar olan asalların çarpımının logaritmasıdır. $\psi(x)$ ise $1, 2, \dots, \lfloor x \rfloor$ sayılarının en küçük ortak katının logaritmasıdır (@exr:cheb-lcm). Örneğin $\theta(10) = \log 210$ ve $\psi(10) = \log 2520$ olur. $k \geq 2$ için $p^k$ asal kuvvetleri çok az ekler: $p^k \leq x$ koşulu $p \leq \sqrt x$ olmasını gerektirdiğinden şu eşitlik vardır:
$$
\psi(x) = \theta(x) + \theta(x^{1/2}) + \theta(x^{1/3}) + \cdots ,
$$
bu toplam sonludur, çünkü $y < 2$ için $\theta(y) = 0$ olur. $\pi$ ve $\theta$ fonksiyonları birbirini sınırlar. $x$'e kadar her $p$ asalı için $\log p \leq \log x$ olduğundan $\theta(x) \leq \pi(x) \log x$ olur. Öbür yön @sec:cheb-bounds kısmındadır.

## Asallar arasındaki boşluklar

Ortalama olarak, $x$ civarındaki asallar birbirinden $\log x$ uzaktadır. Bazı boşluklar çok daha uzundur. F1'deki @prop:pc-prime-gaps gereğince $n! + 2, \dots, n! + n$ sayılarının hepsi bileşiktir, dolayısıyla her uzunlukta boşluk vardır. Bu kurulum bileşik sayı dizilerini çok uzağa yerleştirir. 13 bileşik sayıdan oluşan ilk dizi, $14!$ civarında değil, 114'te başlar. Uzunluğu en az 100 olan ilk boşluk ise 370 261 asalının ardından gelir. Öbür yönde, @sec:cheb-bertrand kısmı bir $p$ asalından sonraki boşluğun her zaman $p$'den küçük olduğunu gösterir.

::: check chk:cheb-counting
1. $\pi(50)$, $\theta(12)$ ve $\psi(12)$ değerlerini hesaplayın.
2. @prop:pc-prime-gaps önermesiyle ardışık beş bileşik sayı bulun, sonra beş bileşik sayıdan oluşan en küçük diziyi bulun.
3. $x \geq 1$ için $\psi(x) - \theta(x) \leq \sqrt x \log x$ olması neden doğrudur?
:::
