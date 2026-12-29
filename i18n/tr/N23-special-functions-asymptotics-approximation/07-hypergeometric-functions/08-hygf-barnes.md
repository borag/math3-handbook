---
title: Mellin ve Barnes integralleri
source: content/N23-special-functions-asymptotics-approximation/07-hypergeometric-functions/08-hygf-barnes.md
source_hash: "726b0684"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Barnes integrali

Euler integrali parametreler üzerinde koşullar gerektirir. $F$ için, neredeyse hiç koşul gerektirmeyen başka bir integral vardır. İntegrandı gama fonksiyonlarının bir çarpımıdır ve yolu düşey bir doğrudur. Gama fonksiyonlarının kutupları, serinin terimlerini rezidüler olarak verir. Gama fonksiyonlarının çarpımlarının bir oranı çarpı $x^s$'nin böyle bir yol boyunca integraline **Mellin-Barnes integrali** (Mellin-Barnes integral) denir.

$a$, $b$, $c$'nin hiçbiri $\{0, -1, -2, \dots\}$ içinde olmasın ve şöyle olsun:
$$ \Phi(s) = \frac{\Gamma(a + s) \, \Gamma(b + s) \, \Gamma(-s)}{\Gamma(c + s)} \, (-z)^s , \qquad z \in \mathbb{C} \setminus [0, \infty) . $$ {#eq:hygf-barnes-integrand}
$\Gamma(a + s) \Gamma(b + s)$'nin kutupları, $n \ge 0$ ile sola giden $-a - n$ ve $-b - n$ dizilerindedir. $\Gamma(-s)$'nin kutupları $0, 1, 2, \dots$'dir. Hiçbir sayı iki kümede birden değildir. @fig:hygf-poles bunları $a$ ve $b$'nin bir seçimi için gösteriyor. $L$ yolu $-i\infty$'dan $i\infty$'a gider. Birinci kümeyi solunda, ikinci kümeyi sağında bırakır.

Kesin olarak söylersek, $\delta \in (0, 1)$'i, gerçek kısmı $-\delta$ olan hiçbir kutup olmayacak şekilde seçeriz. Birinci kümenin yalnızca sonlu sayıda $p$ kutbu için $\operatorname{Re} p > -\delta$'dır. $L$ yolu, yukarı yönlü $\operatorname{Re} s = -\delta$ doğrusu ile bu $p$'lerin her birinin çevresindeki pozitif yönlü küçük bir çemberden oluşur. Rezidü teoremi gereğince, iki kümeyi ayıran ve sınırlı bir kümenin dışında düşey bir doğru olan başka her yol aynı integrali verir. $\operatorname{Re} a > 0$ ve $\operatorname{Re} b > 0$ ise, küçük $\delta$ için doğru yeter.

::: figure fig:hygf-poles {fig=n23-hygf-poles width=0.85}
$a = \frac12 + \frac{3i}{10}$ ve $b = -\frac{7}{10} - \frac{3i}{10}$ için Barnes yolu. Dolu noktalar $\Gamma(a + s) \Gamma(b + s)$'nin kutupları, içi boş noktalar $\Gamma(-s)$'nin kutuplarıdır. $-b$ kutbu 0'ın sağındadır ve yol onun sağ yanından geçer. Kesikli doğru, ispattaki $N = 3$ ile $\operatorname{Re} s = N + \frac12$'dir.
:::

::: theorem thm:hygf-barnes (Barnes integrali) {lean="none: Mathlib has no integrals of this kind"}
$a$, $b$, $c$'nin hiçbiri $\{0, -1, -2, \dots\}$ içinde olmasın. $\Phi$'nin $L$ boyunca integrali $z \in \mathbb{C} \setminus [0, \infty)$ için mutlak yakınsar ve
$$ \frac{\Gamma(a) \, \Gamma(b)}{\Gamma(c)} \, F(a, b; c; z) = \frac{1}{2\pi i} \int_L \frac{\Gamma(a + s) \, \Gamma(b + s) \, \Gamma(-s)}{\Gamma(c + s)} \, (-z)^s \, ds . $$ {#eq:hygf-barnes}
:::

::: proof
$|z| < 1$ için yolu $0, 1, \dots, N$ kutuplarının üzerinden sağa kaydırır ve $N \to \infty$ yaparız. Rezidüler serinin terimleridir. Öteki $z$'ler için holomorf devamı kullanırız.

*$\Phi$'nin büyüklüğü.* Yansıma formülü gereğince $\Gamma(-s) = -\frac{\pi}{\sin(\pi s) \, \Gamma(1 + s)}$'dir, dolayısıyla
$$ \Phi(s) = -\frac{\pi}{\sin \pi s} \, Q(s) \, (-z)^s , \qquad Q(s) = \frac{\Gamma(a + s) \, \Gamma(b + s)}{\Gamma(c + s) \, \Gamma(1 + s)} . $$
@cor:eums-ratio gereğince, $\kappa = \operatorname{Re}(a + b - c) - 1$ olmak üzere, $|s| \ge r_0$ ve $|\operatorname{Arg} s| \le \frac{3\pi}{4}$ için $|Q(s)| \le C |s|^\kappa$ olan $r_0$ ve $C$ vardır. $s = \sigma + it$ ve $\omega = |\operatorname{Arg}(-z)| < \pi$ olsun. O zaman
$$ |\sin \pi s| \ge \sinh \pi |t| , \qquad |(-z)^s| = |z|^\sigma e^{-t \operatorname{Arg}(-z)} \le |z|^\sigma e^{\omega |t|} . $$
Bir düşey doğru üzerinde, büyük $|t|$ için bu şunu verir:
$$ |\Phi(\sigma + it)| \le C_1 \, |z|^\sigma \, |t|^{\kappa} \, e^{-(\pi - \omega) |t|} , $$ {#eq:hygf-barnes-bound}
ve $C_1$, sınırlı bir aralıktaki bütün $\sigma$'lar için aynı olabilir. Demek ki integral mutlak yakınsar. $\mathbb{C} \setminus [0, \infty)$'un kompakt bir alt kümesindeki $z$'ler için sınır düzgündür ve @lem:gmfn-parameter gereğince doğru boyunca integral $z$'ye göre holomorftur. Küçük çemberler boyunca integraller de holomorftur.

*Yol sağa kayar.* $0 < |z| < 1$ olsun ve $N \ge 0$, çemberi olan $p$ kutuplarının her biri için $\operatorname{Re} p < N + \frac12$ olacak kadar büyük olsun. @eq:hygf-barnes-bound gereğince, $\operatorname{Re} s = -\delta$ ile $\operatorname{Re} s = N + \frac12$ arasındaki yatay doğru parçaları boyunca integraller $|t| \to \infty$ iken 0'a yakınsar. Rezidü teoremi şunu verir:
$$ \frac{1}{2\pi i} \int_L \Phi(s) \, ds = -\sum_{n=0}^{N} \operatorname{Res}_{s=n} \Phi + \frac{1}{2\pi i} \int_{N + 1/2 - i\infty}^{N + 1/2 + i\infty} \Phi(s) \, ds , $$
çünkü $p$ kutuplarının çevresindeki çemberler tam olarak bu $p$'lerdeki rezidüleri götürür. $\Gamma$'nın $-n$'deki rezidüsü $\frac{(-1)^n}{n!}$'dir (@prop:gz-gamma-residues), dolayısıyla $\Gamma(-s)$'nin $s = n$'deki rezidüsü $-\frac{(-1)^n}{n!}$'dir ve
$$ -\operatorname{Res}_{s=n} \Phi = \frac{\Gamma(a + n) \, \Gamma(b + n)}{\Gamma(c + n)} \cdot \frac{(-1)^n}{n!} \, (-z)^n = \frac{\Gamma(a) \, \Gamma(b)}{\Gamma(c)} \cdot \frac{(a)_n (b)_n}{(c)_n \, n!} \, z^n . $$

*Geri kalan 0'a yakınsar.* $\operatorname{Re} s = N + \frac12$ doğrusu üzerinde $|\sin \pi s| = \cosh \pi t \ge \frac12 e^{\pi |t|}$'dir. Demek ki büyük $N$ için son integral en çok şudur:
$$ C_2 \, |z|^{N + 1/2} \int_{-\infty}^{\infty} (N + 1 + |t|)^{|\kappa|} \, e^{-(\pi - \omega) |t|} \, dt \le C_3 \, |z|^{N + 1/2} (N + 1)^{|\kappa|} . $$
Son adımda $N + 1 + |t| \le (N + 1)(1 + |t|)$'yi kullandık. $|z| < 1$ olduğundan sınır 0'a yakınsar.

Bu, @eq:hygf-barnes eşitliğini $0 < |z| < 1$, $z \notin [0, 1)$ için ispatlar. İki taraf da bağlantılı $\mathbb{C} \setminus [0, \infty)$ kümesi üzerinde holomorftur ve özdeşlik teoremi ispatı tamamlar.
:::

$|z| > 1$ için yol sola kaydırılabilir. $a - b$ bir tam sayı değilse $-a - n$ ve $-b - n$ kutupları basittir ve rezidüler, @eq:hygf-connection-infinity içindeki $\frac1z$'ye göre iki seriyi verir. Demek ki tek bir integral iki açılımı da içerir ve aralarındaki bağlantı ek bir çalışma gerektirmez. $a - b$ bir tam sayıysa bazı kutuplar çift katlıdır. Rezidüdeki, $(-z)^s$'nin türevi logaritmanın kaynağıdır.

## Barnes'ın birinci lemması

Sonraki teorem, Gauss teoreminin integraller için bir benzeridir.

::: theorem thm:hygf-barnes-lemma (Barnes'ın birinci lemması) {lean="none: Mathlib has no integrals of this kind"}
$a$, $b$, $c$, $d$'nin gerçek kısımları pozitif olsun. O zaman
$$ \frac{1}{2\pi i} \int_{-i\infty}^{i\infty} \Gamma(a + s) \Gamma(b + s) \Gamma(c - s) \Gamma(d - s) \, ds = \frac{\Gamma(a + c) \, \Gamma(a + d) \, \Gamma(b + c) \, \Gamma(b + d)}{\Gamma(a + b + c + d)} . $$ {#eq:hygf-barnes-lemma}
:::

::: proof
Gama fonksiyonlarının bir çiftini bir Beta integrali olarak yazıyoruz. Öteki çift o zaman, Barnes integrali gereğince bir kuvvet verir. $s$ üzerinden bütün integraller sanal eksen boyuncadır.

*İki gama fonksiyonu.* $x > 0$ olsun. @eq:hygf-barnes eşitliğini $b + d$, $1$, $1$ parametreleriyle ve $z = -x$ ile kullanırız. Orada $F(b + d, 1; 1; -x) = (1 + x)^{-b-d}$'dir. $\operatorname{Re} s = -\operatorname{Re} d$ doğrusu, $\Gamma(b + d + s)$'nin kutuplarını $\Gamma(-s)$'ninkilerden ayırır. Paydaki ve paydadaki $\Gamma(1 + s)$ çarpanları birbirini götürür, dolayısıyla onların kutupları önemsizdir. $s$ yerine $s - d$ koyar ve şunu elde ederiz:
$$ \frac{1}{2\pi i} \int_{-i\infty}^{i\infty} \Gamma(b + s) \, \Gamma(d - s) \, x^s \, ds = \Gamma(b + d) \, x^d (1 + x)^{-b-d} . $$ {#eq:hygf-barnes-two}

*Öteki ikisi.* $\operatorname{Re} s = 0$ için, Beta integralindeki $t = \frac{x}{1 + x}$ değişken değiştirmesi şunu verir:
$$ \Gamma(a + s) \, \Gamma(c - s) = \Gamma(a + c) \int_0^\infty x^{a + s - 1} (1 + x)^{-a-c} \, dx . $$
Bunu @eq:hygf-barnes-lemma eşitliğinin sol tarafına koyarız. Çift katlı integral mutlak yakınsar, çünkü $|x^s| = 1$'dir ve @cor:eums-vertical gereğince $|\Gamma(b + s) \Gamma(d - s)|$ eksen üzerinde integrallenebilirdir. Demek ki sırayı değiştirebiliriz (@thm:fub-fubini) ve @eq:hygf-barnes-two gereğince sol taraf şudur:
$$ \Gamma(a + c) \, \Gamma(b + d) \int_0^\infty x^{a + d - 1} (1 + x)^{-a-b-c-d} \, dx = \Gamma(a + c) \, \Gamma(b + d) \, \frac{\Gamma(a + d) \, \Gamma(b + c)}{\Gamma(a + b + c + d)} . $$
:::

::: example ex:hygf-barnes-integral (Dört gama fonksiyonunun çarpımının bir integrali)
$a = b = c = d = 1$ ve $s = it$ olsun. Yansıma formülü gereğince $\Gamma(1 + it) \Gamma(1 - it) = \frac{\pi t}{\sinh \pi t}$'dir. Lemma $\frac{1}{2\pi} \int (\frac{\pi t}{\sinh \pi t})^2 \, dt = \frac{1}{\Gamma(4)}$, yani şunu verir:
$$ \int_{-\infty}^{\infty} \Big( \frac{\pi t}{\sinh \pi t} \Big)^2 dt = \frac\pi3 . $$
Dört parametrenin hepsi $\frac12$'ye eşitse $\Gamma(\frac12 + it) \Gamma(\frac12 - it) = \frac{\pi}{\cosh \pi t}$'dir. O zaman lemma $\int \frac{dt}{\cosh^2 \pi t} = \frac2\pi$ olduğunu söyler. Bu, $\frac1\pi \tanh \pi t$ ters türeviyle uyuşur.
:::

::: check chk:hygf-barnes
1. $a = 2$ ve $b = 3$ için, $\operatorname{Re} s = -\delta$ doğrusunun kutupları ayırması için $\delta$ hangi aralıkta olabilir?
2. $e^{-x}$ fonksiyonu $x > 0$ için $\frac{1}{2\pi i} \int \Gamma(-s) \, x^s \, ds$ biçimindedir. Yol nereden geçer ve rezidüler nedir?
3. $\int_{-\infty}^{\infty} |\Gamma(1 + it)|^2 \, |\Gamma(2 + it)|^2 \, dt$'yi hesaplayın.
:::
