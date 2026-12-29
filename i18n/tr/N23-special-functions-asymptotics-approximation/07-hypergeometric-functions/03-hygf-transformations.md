---
title: Dönüşümler
source: content/N23-special-functions-asymptotics-approximation/07-hypergeometric-functions/03-hygf-transformations.md
source_hash: "512d0c52"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Vandermonde toplamı

$a = -n$, $\le 0$ olan bir tam sayıysa seri sonlu bir toplamdır ve her $b$ için $z = 1$'de anlamlıdır. Burada $c$'nin yalnızca bir paydayı 0 yapan sayılardan kaçınması gerekir.

::: corollary cor:hygf-vandermonde (Vandermonde toplamı) {lean="none: Mathlib has the identity for natural numbers as Nat.add_choose_eq; the form with parameters is new"}
$n \ge 0$ bir tam sayı, $b \in \mathbb{C}$ ve $c \in \mathbb{C} \setminus \{0, -1, \dots, -(n - 1)\}$ olsun. O zaman
$$ F(-n, b; c; 1) = \sum_{k=0}^{n} \frac{(-n)_k (b)_k}{(c)_k \, k!} = \frac{(c - b)_n}{(c)_n} . $$ {#eq:hygf-vandermonde}
:::

::: proof
$\operatorname{Re} c > |\operatorname{Re} b|$ için @thm:hygf-gauss, $\frac{\Gamma(c) \, \Gamma(c + n - b)}{\Gamma(c + n) \, \Gamma(c - b)} = \frac{(c - b)_n}{(c)_n}$ değerini verir. Sabit $b$ için @eq:hygf-vandermonde eşitliğinin iki tarafı da $c$'nin rasyonel fonksiyonlarıdır ve olası kutupları yalnızca $0, -1, \dots, -(n - 1)$'dir. Bir yarı düzlemde uyuşan iki rasyonel fonksiyon eşittir.
:::

Bu sonuç, binom katsayılarının birçok toplamını hesaplar. Yöntemin üç adımı vardır. Toplamı $\sum_k t_k$ olarak yazın ve $t_0$'ı hesaplayın. $\frac{t_{k+1}}{t_k}$'yi hesaplayın, payını ve paydasını $k + {}$sabit biçiminde çarpanlara ayırın. Sonra parametreleri okuyun. $k + 1$ çarpanı paydada olmalıdır; yoksa payı ve paydayı onunla çarpın.

::: example ex:hygf-squares (Binom katsayılarının karelerinin toplamı)
$t_k = \binom nk^2$ olsun. O zaman $t_0 = 1$'dir ve
$$ \frac{t_{k+1}}{t_k} = \bigg( \frac{n - k}{k + 1} \bigg)^2 = \frac{(k - n)(k - n)}{(k + 1)(k + 1)} . $$
Demek ki toplam $F(-n, -n; 1; 1)$'dir ve Vandermonde toplamı şunu verir:
$$ \sum_{k=0}^{n} \binom nk^2 = \frac{(n + 1)_n}{(1)_n} = \frac{(2n)!}{(n!)^2} = \binom{2n}{n} . $$
$n = 3$ için bu, $1 + 9 + 9 + 1 = 20$'dir.
:::

## İki dönüşüm

Euler integralindeki $t \to 1 - t$ değişken değiştirmesi integralin biçimini değiştirmez. $z$ değişkenini değiştirir.

::: theorem thm:hygf-pfaff-euler (Pfaff ve Euler dönüşümleri) {lean="none: Mathlib has no transformation of the hypergeometric function"}
$a, b \in \mathbb{C}$, $c \in \mathbb{C} \setminus \{0, -1, -2, \dots\}$ ve $z \in \mathbb{C} \setminus [1, \infty)$ olsun. O zaman $\frac{z}{z - 1}$, $[1, \infty)$ içinde değildir ve
$$ F(a, b; c; z) = (1 - z)^{-a} \, F \Big( a, c - b; c; \frac{z}{z - 1} \Big) , $$ {#eq:hygf-pfaff}
$$ F(a, b; c; z) = (1 - z)^{c - a - b} \, F(c - a, c - b; c; z) . $$ {#eq:hygf-euler}
:::

::: proof
*Yeni değişken.* $w = \frac{z}{z - 1}$ olsun. O zaman $1 - w = \frac{1}{1 - z}$'dir. $1 - z$ sayısı yarıklı düzlemdedir, dolayısıyla $1 - w$ de oradadır ve $w \notin [1, \infty)$'dur. $\frac{w}{w - 1} = z$ olduğundan aynı formül geri götürür.

*$\operatorname{Re} c > \operatorname{Re} b > 0$ için Pfaff dönüşümü.* @eq:hygf-euler-integral içinde $t$ yerine $1 - t$ koyarız:
$$ F(a, b; c; z) = \frac{\Gamma(c)}{\Gamma(b) \, \Gamma(c - b)} \int_0^1 t^{c-b-1} (1 - t)^{b-1} (1 - z + zt)^{-a} \, dt . $$
Şimdi $1 - z + zt = (1 - z)(1 - wt)$'dir. Logaritmalar için $\operatorname{Log}(1 - z + zt) = \operatorname{Log}(1 - z) + \operatorname{Log}(1 - wt)$'dir. Gerçekten de iki taraf $t \in [0, 1]$'e göre süreklidir, farkları $2 \pi i$'nin bir katıdır ve bu fark $t = 0$'da 0'dır. Demek ki $(1 - z + zt)^{-a} = (1 - z)^{-a} (1 - wt)^{-a}$'dır. Geriye kalan integral, $F(a, c - b; c; w)$ için Euler integralidir.

*Bütün parametreler.* $z$ ve $a$'yı sabit tutarız. $\operatorname{Re} c > 0$ olan sabit $c$ için, @eq:hygf-pfaff eşitliğinin iki tarafı da @thm:hygf-continuation gereğince $b \in \mathbb{C}$'ye göre holomorftur. $0 < \operatorname{Re} b < \operatorname{Re} c$ için uyuşurlar, dolayısıyla bütün $b$'ler için uyuşurlar. Sabit $b$ için iki taraf da $c \in \mathbb{C} \setminus \{0, -1, -2, \dots\}$'ye göre holomorftur ve $\operatorname{Re} c > 0$ için uyuşur. Demek ki bütün $c$'ler için uyuşurlar.

*Euler dönüşümü.* @eq:hygf-pfaff dönüşümünü $F(c - b, a; c; w)$ için bir kez daha kullanırız. $\frac{w}{w - 1} = z$ ve $1 - w = (1 - z)^{-1}$ olduğundan
$$ F(a, c - b; c; w) = (1 - w)^{-(c - b)} F(c - b, c - a; c; z) = (1 - z)^{c - b} F(c - a, c - b; c; z) . $$
$(1 - z)^{-a}$ çarpanıyla birlikte bu, @eq:hygf-euler eşitliğidir.
:::

$|\frac{z}{z - 1}| < 1$ koşulu, $z$'nin 0'a 1'den daha yakın olduğunu, yani $\operatorname{Re} z < \frac12$ olduğunu söyler. Bu yarı düzlemde Pfaff dönüşümü $F$'yi yakınsak bir seriyle hesaplar.

::: example ex:hygf-far-left (Çok solda bir değer)
$z = -9$ olsun. O zaman $\frac{z}{z - 1} = 0.9$'dur ve $a = b = 1$, $c = 2$ ile @eq:hygf-pfaff şunu verir:
$$ F(1, 1; 2; -9) = \frac{1}{10} \, F(1, 1; 2; 0.9) = \frac{1}{10} \sum_{n=0}^{\infty} \frac{0.9^n}{n + 1} . $$
Seri yakınsar, ama yavaş: 150 terim son değerde $10^{-9}$'un altında bir hata verir. Kesin değer $\frac{\ln 10}{9} = 0.2558427881$'dir. $u = \frac{1}{1 - z} = 0.1$ ile aynı fonksiyonu şöyle yazabiliriz:
$$ F(1, 1; 2; z) = -\frac{\operatorname{Log}(1 - z)}{z} = \frac{u \ln u}{u - 1} = -u \ln u \, (1 + u + u^2 + \cdots) . $$
Burada dokuz terim yeter. Bu seri bir logaritma içerir. @sec:hygf-connection onun nereden geldiğini açıklar.
:::

::: example ex:hygf-closed-form (Kapalı bir biçim)
$c - a$, $\le 0$ olan bir tam sayıysa, @eq:hygf-euler eşitliğinin sağ tarafı bir kuvvet çarpı bir polinomdur. $a = 2$, $b = 3$, $c = 1$ için şunu verir:
$$ \sum_{n=0}^{\infty} \frac{(n + 1)^2 (n + 2)}{2} \, z^n = F(2, 3; 1; z) = (1 - z)^{-4} F(-1, -2; 1; z) = \frac{1 + 2z}{(1 - z)^4} . $$
:::

Euler dönüşümü, Gauss teoremi uygulanmadığında 1'deki büyümeyi de betimler. $\operatorname{Re}(c - a - b) < 0$ olsun. O zaman $c - (c - a) - (c - b)$'nin gerçek kısmı pozitiftir ve @thm:hygf-gauss, @eq:hygf-euler eşitliğinin sağındaki fonksiyona uygulanır:
$$ \lim_{z \to 1} \, (1 - z)^{a + b - c} F(a, b; c; z) = F(c - a, c - b; c; 1) = \frac{\Gamma(c) \, \Gamma(a + b - c)}{\Gamma(a) \, \Gamma(b)} , $$ {#eq:hygf-growth-one}
Burada $z$, $|z| < 1$ diskinde kalır. $\operatorname{Re}(c - a - b) = 0$ durumu sınırdadır. $c = a + b$ için büyüme, @fig:hygf-members içinde $K$ için görüldüğü gibi logaritmiktir.

::: check chk:hygf-transformations
1. $\sum_k \binom{10}{k} \binom 5k$'yi üç adımla bulun.
2. $x \to 1^-$ iken $F(1, 1; \frac12; x)$'in büyümesini $1 - x$'in hangi kuvveti, hangi çarpanla betimler?
3. $z = -1$'de Pfaff dönüşümünü kullanarak $\ln 2$ için terimleri $\frac{1}{(n + 1) \, 2^{n+1}}$ olan bir seri elde edin.
:::
