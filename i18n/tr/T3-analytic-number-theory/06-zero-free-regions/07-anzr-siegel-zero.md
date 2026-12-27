---
title: "Bir istisnai sıfır ne kadar yaklaşabilir"
source: content/T3-analytic-number-theory/06-zero-free-regions/07-anzr-siegel-zero.md
source_hash: "b1377be2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Etkin bir sınır

$1$'in yakınındaki bir $\beta$ sıfırı $L(1, \chi)$'yi küçültür, çünkü fonksiyonun $\beta$ ile $1$ arasında büyüyecek yeri yoktur. Kısım 5.4'e göre $L(1, \chi)$ çok küçük değildir. Demek ki $\beta$, $1$'e çok yakın değildir.

::: proposition prop:anzr-effective (Gerçek bir sıfır için etkin sınır)
Hesaplanabilen öyle bir $c_1 > 0$ sabiti vardır ki, $q$ modülündeki her gerçek $\chi \neq \chi_0$ karakteri için $L(s, \chi)$'nin her gerçek $\beta$ sıfırı şunu sağlar:
$$ \beta \le 1 - \frac{c_1}{\sqrt q \, \log^3 q} . $$ {#eq:anzr-effective}
$q \ge 8$ için $c_1 = \frac{1}{355}$ alınabilir.
:::

::: proof
*Türev.* $q \ge 8$ ve $q$ modülündeki her $\chi \neq \chi_0$ karakteri için şunu gösteriyoruz:
$$ |L'(\sigma, \chi)| \le 3 \log^2 q \qquad \Big( \sigma \ge 1 - \frac{1}{\log q} \Big) . $$ {#eq:anzr-derivative-l}
$-L'(\sigma, \chi) = \sum_n \chi(n) \, n^{-\sigma} \log n$'dir. $n \le q$ için $n^{-\sigma} \le \frac1n n^{1/\log q} \le \frac en$'dir. @eq:anzr-pole sınırının ispatındaki gibi, $\frac{\log n}{n}$'nin $n \le q$ üzerinden toplamı en çok $\frac12 \log^2 q + \frac1e$'dir. $n > q$ için $n^{-\sigma} \log n$ fonksiyonu azalandır, çünkü $\sigma \log q \ge \log q - 1 > 1$'dir. @eq:anch-trivial-sum gereğince $\chi(n)$'nin aralıklar üzerinden toplamları mutlak değerce en çok $q$'dur. Demek ki kısmi toplamayla, $n > q$ olan terimler en çok $q \cdot q^{-\sigma} \log q \le e \log q$ ekler. Birlikte bu en çok $e \big( \frac12 \log^2 q + \frac1e + \log q \big)$'dur. $\log^2 q$'ya bölün. Elde edilen oran $q = 8$ için en büyüktür ve orada $2.90$'dır.

*Ortalama değer teoremi.* $q \ge 8$ olsun. $\beta < 1 - \frac{1}{\log q}$ ise iddia geçerlidir. Aksi hâlde $\beta$ ile $1$ arasındaki bir $\xi$ için $L(1, \chi) = L(1, \chi) - L(\beta, \chi) = (1 - \beta) L'(\xi, \chi)$'dir. @thm:anpr-lower-bound gereğince $L(1, \chi) \ge \frac{1}{16 e^2 \sqrt q \, \log q}$'dur. Bunu $3 \log^2 q$'ya bölün. $48 e^2 < 355$ olduğundan iddiayı elde ederiz. $q < 8$ olan sonlu sayıda karakter vardır ve her biri için $L(1, \chi) \neq 0$'dır. Demek ki daha küçük bir $c_1$ bütün $q$'lar için işler.
:::

$q = 163$ için sınır $1 - \beta \ge 1.67 \cdot 10^{-6}$'dır. Büyük $q$ için sınır, bölgenin $\frac{c}{\log 2q}$ genişliğinin çok altındadır. Kısım 8.5 çok daha iyisini, her $\varepsilon > 0$ için $1 - \beta \ge C(\varepsilon) q^{-\varepsilon}$ sınırını ispatlar, ama bunun sabiti etkin değildir: ispat onu hesaplamanın bir yolunu vermez.

## İstisnai sıfırı olan bir dünya

$q$ modülündeki $\chi_1$ için $L(s, \chi_1)$'in $1$'e yakın bir $\beta_1$ sıfırı olsaydı ne görürdük? Bölüm 8, $\gcd(a, q) = 1$ olan $a$ sınıfındaki asallar için bir formül ispatlar. Formülün ilk iki terimi şudur:
$$ \frac{x}{\varphi(q)} \Big( 1 - \chi_1(a) \frac{x^{\beta_1 - 1}}{\beta_1} \Big) . $$ {#eq:anzr-two-terms}
$x^{\beta_1 - 1}$, $1$'e yakın olduğu sürece $\chi_1(a) = 1$ olan sınıflar hemen hemen hiç asal almaz, $\chi_1(a) = -1$ olan sınıflar ise paylarının iki katını alır. $1 - \beta_1 = 10^{-6}$ ve $x = 10^{100}$ için $x^{\beta_1 - 1}$ sayısı $0.99977$'dir. Asallar ancak, $434\,295$ basamağı olan $x = e^{1/(1 - \beta_1)}$'den sonra eşitlenirdi.

Küçük modüller bunun zayıf bir biçimini gösterir. Tablo, $p \le x$ asallarını $\chi_{-163}(p)$'nin işaretine göre sayar.

| $x$ | $100$ | $10^3$ | $10^4$ | $10^5$ | $10^6$ |
|---|---|---|---|---|---|
| $\chi_{-163}(p) = -1$ | $17$ | $96$ | $631$ | $4804$ | $39199$ |
| $\chi_{-163}(p) = 1$ | $8$ | $71$ | $597$ | $4787$ | $39298$ |

$41$'den küçük bütün asalların işareti $-1$'dir, dolayısıyla $\prod_p (1 - \chi(p) p^{-1})^{-1}$ çarpımları küçük çarpanlarla başlar ve $L(1, \chi_{-163}) = 0.2461$ küçüktür. Ama etki erken biter (@exr:anzr-small-l-one alıştırmasına da bakın).

::: check chk:anzr-siegel-zero
1. $q = 10^6$ olsun. @prop:anzr-effective sınırını $\frac{1}{\log q}$ ile karşılaştırın.
2. Son ispatta $L'(\xi, \chi)$ neden pozitiftir?
:::
