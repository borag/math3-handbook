---
title: "Dört son basamak"
source: content/T3-analytic-number-theory/05-primes-in-progressions/01-anpr-opening.md
source_hash: "14d9942d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

5'ten büyük bir asal 1, 3, 7 veya 9 ile biter. Tablo, $x$'e kadar olan asalları son basamaklarına göre sayar.

| $x$ | son basamak 1 | son basamak 3 | son basamak 7 | son basamak 9 |
| --- | --- | --- | --- | --- |
| $10^4$ | 306 | 310 | 308 | 303 |
| $10^5$ | 2387 | 2402 | 2411 | 2390 |
| $10^6$ | 19 617 | 19 665 | 19 621 | 19 593 |

2 ve 5 sayılmazsa $10^6$'ya kadar olan asalların dörtte biri $19\,624$'tür ve son satırdaki her sayının bundan farkı en çok 41'dir.

Son basamak, 10 modülündeki sınıftır. Bir $q \ge 1$ modülü ve bir $a$ tam sayısı için şunlar olsun:
$$ \pi(x; q, a) = \sum_{\substack{p \le x \\ p \equiv a \, (q)}} 1 , \qquad \theta(x; q, a) = \sum_{\substack{p \le x \\ p \equiv a \, (q)}} \log p , \qquad \psi(x; q, a) = \sum_{\substack{n \le x \\ n \equiv a \, (q)}} \Lambda(n) . $$ {#eq:anpr-counts}
$\gcd(a, q) = d > 1$ ise sınıftaki her sayı $d$'nin bir katıdır, dolayısıyla sınıf en çok bir asal içerir. Demek ki $q$'yu bölmeyen asallar, $\gcd(a, q) = 1$ olan $\varphi(q)$ sınıftadır. T1, bu sınıfların her birinin sonsuz sayıda asal içerdiği teoremini (@thm:cheb-dirichlet) ve bunların limitte eşit paylar aldığını ifade eder. Şimdi ikisini de ispatlıyoruz.

## Öklid'in akıl yürütmesinin işlediği yer

Bazı sınıflar için Öklid'in akıl yürütmesinde küçük bir değişiklik yeterlidir.

::: example ex:anpr-euclid (4 modülündeki 3 sınıfı)
$p_1, \dots, p_k$, $p_i \equiv 3 \pmod 4$ olan asallar ve $N = 4 p_1 \cdots p_k - 1$ olsun. O zaman $N \equiv 3 \pmod 4$ ve $N \ge 3$ olur. 1 sınıfındaki sayıların bir çarpımı 1 sınıfındadır. Demek ki $N$'nin $p \equiv 3 \pmod 4$ olan bir $p$ asal çarpanı vardır. Bu, $p_i$'lerden biri değildir, çünkü $p_i$, $N + 1$'i böler. Demek ki hiçbir sonlu liste bu sınıfın bütün asallarını içermez. $3, 7, 11$ listesi için $N = 923 = 13 \cdot 71$ buluruz ve yeni asal $71$'dir.
:::

$q$ modülündeki 1 sınıfı başka bir fikir gerektirir. $f(n) = n^4 + n^3 + n^2 + n + 1$ polinomunu alın. İlk değerleri $5$, $31$, $11^2$, $11 \cdot 31$ ve $11 \cdot 71$'dir. Her asal çarpan 5'tir veya 1 ile biter. Bu, bütün $n$'ler için geçerlidir, çünkü $f$ beşinci siklotomik polinomdur ve T1 böyle polinomlardan, $q$ modülündeki her 1 sınıfının sonsuz sayıda asal içerdiğini çıkarır (@thm:cheb-primes-one-mod-n).

## Durduğu yer

Şimdi 5 modülündeki 2 sınıfını alın. $N \equiv 2 \pmod 5$ olan bir sayı, başka sınıflardaki asalların bir çarpımı olabilir; örneğin $57 = 3 \cdot 19$ veya $87 = 3 \cdot 29$. Demek ki $N$'nin sınıfı bize 2 sınıfından bir asalın $N$'yi böldüğünü söylemez.

::: pitfall pit:anpr-euclid
$a$ sınıfındaki her sayının $a$ sınıfından bir asal çarpanı olduğu genel olarak yanlıştır. 4 modülündeki 3 sınıfı için doğrudur, çünkü tek sayılardan oluşan başka yalnızca bir sınıf vardır ve o, çarpma altında kapalıdır.
:::

Demek ki tek bir sınıfı gören bir araca ihtiyacımız var. @eq:anch-class-sum formülü, bir sınıf üzerinden toplamı, bütün $n$'ler üzerinden $\varphi(q)$ toplamın, katsayıları karakterler olan bir bileşimi olarak yazar. $q = 4$ için bu, Bölüm 4'ün ilk örneğiydi: @ex:anch-two-classes, tek sayılardan oluşan iki sınıfın her birinin sonsuz sayıda asal içerdiğini gösterir. Sonraki kısım aynısını bütün $q$'lar için yapar ve hâlâ neyin eksik olduğunu bulur.

::: check chk:anpr-opening
1. 9 modülündeki 3 sınıfında kaç asal vardır, 9 modülündeki 6 sınıfında kaç asal vardır?
2. $N \equiv 5 \pmod 6$ olan bir sayının $p \equiv 5 \pmod 6$ olan bir asal çarpanı olduğunu gösterin. Bu adım $N \equiv 5 \pmod{12}$ ve 12 modülündeki 5 sınıfı için neden yanlıştır?
3. $\psi(30; 5, 1)$'i logaritmaların toplamı olarak bulun.
:::
