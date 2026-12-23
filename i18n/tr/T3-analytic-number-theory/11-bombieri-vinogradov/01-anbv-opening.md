---
title: "Ortalama olarak hipotez"
source: content/T3-analytic-number-theory/11-bombieri-vinogradov/01-anbv-opening.md
source_hash: "f761224b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x = 100$ ile başlıyoruz. 100'e kadar 25 asal vardır ve $\operatorname{li}(100) = 29.08$'dir.

| $q$ | $q$ ile aralarında asal sınıflardaki asallar | $\frac{\operatorname{li}(100)}{\varphi(q)}$ | En büyük hata |
| --- | --- | --- | --- |
| 1 | 25 | 29.08 | 4.08 |
| 2 | 24 | 29.08 | 5.08 |
| 3 | 11, 13 | 14.54 | 3.54 |
| 4 | 11, 13 | 14.54 | 3.54 |
| 5 | 5, 7, 7, 5 | 7.27 | 2.27 |

Bu beş modülün en büyük hatalarının toplamı 18.51'dir. Bu, 25 asalın çoğudur; demek ki $x = 100$ bir şey göstermek için fazla küçüktür.

## Bir milyon için aynı tablo

Şimdi $x = 10^6$ olsun. Her $q \le Q$ için sınıflar üzerinden en büyük hatayı alır ve bu sayıları toplarız.

| $Q$ | $q \le Q$ için en büyük hataların toplamı | $\pi(x) = 78\,498$ içindeki payı |
| --- | --- | --- |
| 10 | 875 | $\%1.1$ |
| 100 | 4612 | $\%5.9$ |
| 316 | 11 237 | $\%14.3$ |
| 1000 | 27 510 | $\%35.0$ |

Bin modülün hatası, hepsi birlikte, asalların sayısının yaklaşık üçte biridir.

@fig:anbv-opening içindeki işaretlerin bir nedeni vardır. Bir sınıftaki hata, $\varphi(q)$ karakter üzerinden bir ortalamadır ve hipotez altında tek bir karakterin katkısı yaklaşık $\frac{\sqrt x}{\varphi(q)}$'dir. $q > 90$ için bütün noktalar işaretlerin yukarısındadır, çünkü birçok karakterin katkıları toplanır. Bunlar rastgele sayılar gibi toplanıyorsa, bir sınıftaki hatanın büyüklüğü en çok yaklaşık $\sqrt{\pi(x) / \varphi(q)}$'dir. Bu, $q = 100$ için 44'tür.

## Tek bir modül ve birçok modül

$y \ge 1$ ve $\gcd(a, q) = 1$ için şu tanımları yapalım:
$$ E(y; q, a) = \psi(y; q, a) - \frac{y}{\varphi(q)} , \qquad E^*(x, q) = \max_{1 \le y \le x} \ \max_{\gcd(a, q) = 1} |E(y; q, a)| . $$ {#eq:anbv-error}
Burada $y$ gerçek bir sayıdır ve $y$ üzerinden maksimum, en küçük üst sınır demektir. Bir $p^j$ asal kuvvetine, Bölüm 8'deki gibi, $\log p$ ağırlığını veririz, çünkü karakterlere uyan $\psi$'dir. Kısım 11.5, $\pi$'ye geri döner.

Tek bir modül için $E^*(x, q)$ hakkında ne biliyoruz? Siegel-Walfisz teoremi iyi bir sınır verir, ama yalnızca $q \le (\log x)^A$ için. $x = 10^{20}$ ve $A = 2$ için bu, $q = 2120$'de biter; $\sqrt x$ ise $10^{10}$'dur. Genelleştirilmiş Riemann hipotezi, bütün $q \le y$ için $E(y; q, a) = O(\sqrt y \log^2 y)$ verir (@cor:anxf-grh-progressions). $q > y$ için bir sınıf en çok bir $n \le y$ içerir ve $\frac{y}{\varphi(q)} \le \frac{q}{\varphi(q)} = O(\log 2q)$'dur. O zaman şu bulunur:
$$ \sum_{q \le Q} E^*(x, q) = O\big( Q \sqrt x \, \log^2 x \big) \qquad (1 \le Q \le x, \ x \ge 2) . $$ {#eq:anbv-under-grh}
Bu, $\sqrt x$ bölü $\log x$'in bir kuvvetine kadar olan $Q$'lar için $\frac{x}{(\log x)^A}$'dan küçüktür.

**Amaç:** son vargıyı hipotez olmadan elde etmek. Her $A > 0$ için, şunu sağlayan bir $B$ arıyoruz:
$$ \sum_{q \le Q} E^*(x, q) = O_A\Big( \frac{x}{(\log x)^A} \Big) \qquad \text{şu değer için: } Q = \frac{\sqrt x}{(\log x)^B} . $$ {#eq:anbv-goal}
O zaman $Q$'ya yakın tek bir $q$ modülünün hatası yine de büyük olabilir, ama bu, ancak az sayıda modülde olabilir.

## Yalnızca toplama kimin gereksinimi var?

$d$, $p - 1$'i ne sıklıkta böler? $p \le x$ için yanıt $\pi(x; d, 1)$'dir. Demek ki bütün $p - 1$ sayılarının bütün bölenleri üzerine bir soru, $\pi(x; d, 1)$'in $d$ üzerinden toplamına götürür ve farklı $d$'lerin hataları toplanır (Kısım 11.7). $p + 2$ sayıları için bir elek, birçok $d$'nin katlarını atar ve hatası yine $d$ üzerinden bir toplamdır.

::: check chk:anbv-opening
1. $x = 100$ ve $q = 6$ için en büyük hatayı bulun.
2. $e(a) = \pi(x; q, a) - \frac{\operatorname{li}(x)}{\varphi(q)}$ olsun. $e(a)$ sayılarının, $q$ ile aralarında asal sınıflar üzerinden toplamının $\pi(x) - \operatorname{li}(x) - \#\{ p \le x : p \mid q \}$ olduğunu gösterin.
:::
