---
title: "Van der Corput lemması"
source: content/N13-harmonic-analysis/10-oscillatory-integrals/03-hos-van-der-corput.md
source_hash: "f0f612fe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tek bir türevden bir sınır

@thm:hos-nonstationary içindeki sabit $\varphi$'nin birçok türevine bağlıdır. Fazın parametreleri varsa, sabit tutulan tek bir sabitle bir sınır hızlı azalmadan daha değerli olabilir. Doğru üzerinde tek bir türev için bir alt sınır yeter.

::: theorem thm:hos-van-der-corput (Van der Corput lemması) {lean="none: new; Mathlib has no van der Corput lemma"}
$k \ge 1$ olsun ve $\varphi \colon [a, b] \to \mathbb{R}$ fonksiyonunun, $[a, b]$ üzerinde $|\varphi^{(k)}| \ge 1$ olmak üzere, $k$ sürekli türevi olsun. $k = 1$ ise ayrıca $\varphi'$ monoton olsun. O zaman
$$ \Big| \int_a^b e^{i\lambda\varphi(x)} \, dx \Big| \le c_k \, \lambda^{-1/k} , \qquad c_k = 5 \cdot 2^{k-1} - 2 \qquad (\lambda > 0) . $$
:::

Demek ki $c_1 = 3$, $c_2 = 8$ ve $c_3 = 18$'dir. $\varphi$ ve $[a, b]$ hakkında başka hiçbir bilgi işe karışmaz. Bu, **van der Corput lemması**dır (van der Corput lemma). $k \ge 2$ için ispat, $k - 1$ mertebeli türevin küçük olduğu kısa bir aralığı kesip çıkarır (@fig:hos-van-der-corput).

::: figure fig:hos-van-der-corput {fig=n13-hos-van-der-corput width=0.8}
$\varphi'' \ge 1$ olan bir faz için $k = 1$'den $k = 2$'ye adım. En alçak $c$ noktasının çevresindeki, uzunluğu $2\delta$ olan aralıkta (gölgeli) integrali $2\delta$ ile sınırlarız. Dışarıda $|\varphi'| \ge \delta$'dır ve $k = 1$ durumu uygulanır.
:::

::: proof
*$k = 1$ durumu.* $\varphi'$ fonksiyonu süreklidir ve hiçbir yerde $0$ değildir, dolayısıyla tek bir işareti vardır. Buradan $g = \frac{1}{\varphi'}$ monotondur, $|g| \le 1$'dir ve değişimi $|g(b) - g(a)| \le 1$'dir. $H = \frac{1}{i\lambda} \, e^{i\lambda\varphi}$ olsun. O zaman $H' = \varphi' \, e^{i\lambda\varphi}$ ve $|H| = \frac1\lambda$'dır. $H$'nin gerçek ve sanal kısımları için @thm:bv-parts gereğince
$$ \int_a^b e^{i\lambda\varphi} \, dx = \int_a^b g \, H' \, dx = g(b) H(b) - g(a) H(a) - \int_a^b H \, dg . $$
Üç terimin her biri en çok $\frac1\lambda$'dır. Bu, $c_1 = 3$ verir.

*$k$'den $k + 1$'e.* $|\varphi^{(k+1)}| \ge 1$ olsun. $\varphi^{(k+1)} \ge 1$ olduğunu varsayabiliriz, çünkü $-\varphi$ karmaşık eşlenik integrali verir. O zaman $\varphi^{(k)}$ artar ve $x \ge y$ için $\varphi^{(k)}(x) - \varphi^{(k)}(y) \ge x - y$'dir. $c$, $[a, b]$'nin $|\varphi^{(k)}|$'nin en küçük olduğu noktası olsun. Ya $\varphi^{(k)}(c) = 0$'dır ya da $c$ bir uç noktadır ve $\varphi^{(k)}$'nin $[a, b]$ üzerinde tek bir işareti vardır. Her iki durumda da bütün $x \in [a, b]$ için $|\varphi^{(k)}(x)| \ge |x - c|$'dir.

$\delta > 0$ olsun. $[a, b]$'nin $|x - c| \ge \delta$ olan noktaları en çok iki aralık oluşturur ve orada $|\varphi^{(k)}| \ge \delta$'dır. $k$ durumunu bu aralıkların her birinde, $\lambda\delta$ parametresiyle, $\frac\varphi\delta$ fazına uygularız. $k = 1$ için $\varphi'$ fonksiyonu, bu durumun gerektirdiği gibi, monotondur. $[a, b]$'nin geri kalanının uzunluğu en çok $2\delta$'dır ve orada $|e^{i\lambda\varphi}| = 1$'i kullanırız. Hepsi birlikte, $[a, b]$ üzerindeki integral en çok $2 c_k \, (\lambda\delta)^{-1/k} + 2\delta$'dır. İki terim $\delta = \lambda^{-1/(k+1)}$ için aynı mertebededir. O zaman $\lambda\delta = \lambda^{k/(k+1)}$'dir ve her iki kuvvet de $\lambda^{-1/(k+1)}$'dir. Demek ki $k + 1$ durumu $c_{k+1} = 2 c_k + 2$ ile geçerlidir.

*Sabit.* $5 - 2 = 3$ ve $2 (5 \cdot 2^{k-1} - 2) + 2 = 5 \cdot 2^k - 2$'dir.
:::

$|\varphi^{(k)}| \ge \mu > 0$ ise lemmayı $\frac\varphi\mu$ ve $\lambda\mu$'ye uygularız ve sınır şudur:
$$ \Big| \int_a^b e^{i\lambda\varphi(x)} \, dx \Big| \le c_k \, (\lambda\mu)^{-1/k} . $$ {#eq:hos-mu}
$k = 1$ için lemma, monoton olmayan bazı $\varphi'$'ler için yanlıştır (@exr:hos-monotone).

::: example ex:hos-constant ($x^2$ için sabit)
$[-1, 1]$ üzerinde $\varphi(x) = x^2$ için $\varphi'' = 2$'dir. @eq:hos-mu gereğince $\lambda^{1/2} |I(\lambda)| \le \frac{8}{\sqrt2} = 5.657$'dir. @eq:hos-fresnel gereğince $\lambda^{1/2} |I(\lambda)| = 2 |F(\sqrt\lambda)|$'dır. Bir hesap, bunun en büyük değerinin $2.379$ olduğunu ve bu değere $\lambda = 2.30$'da ulaşıldığını gösterir. $\lambda \to \infty$ için limit $\sqrt\pi = 1.772$'dir (@fig:hos-constant).
:::

::: figure fig:hos-constant {fig=n13-hos-constant width=0.8}
$[-1, 1]$ üzerinde $x^2$ fazı için $\lambda^{1/2} \, |I(\lambda)|$ sayısı. En büyük değeri $\lambda = 2.30$'dadır ve $2.379$'dur; sayı, küçülen dalgalarla $\sqrt\pi$'ye (kesikli) yakınsar.
:::

## Bir genlik

::: proposition prop:hos-amplitude (Bir genlikle van der Corput lemması) {lean="none: new; Mathlib has no van der Corput lemma"}
$\varphi$, @thm:hos-van-der-corput içindeki gibi olsun ve $g \colon [a, b] \to \mathbb{C}$'nin sınırlı değişimi $V(g)$ olsun. O zaman
$$ \Big| \int_a^b e^{i\lambda\varphi(x)} \, g(x) \, dx \Big| \le c_k \, \lambda^{-1/k} \, \big( |g(b)| + V(g) \big) . $$
$g$'nin sürekli bir türevi varsa $V(g) = \int_a^b |g'| \, dx$'tir.
:::

İspat @exr:hos-amplitude içindedir: $x \mapsto \int_a^x e^{i\lambda\varphi} \, dt$ ile kısmi integrasyon yaparız ve bu fonksiyon $[a, x]$ üzerindeki lemma gereğince sınırlıdır. $g$'nin sınırlı olması yetmez. $g = e^{-i\lambda\varphi}$ için hiçbir şey birbirini götürmez.

## Sonu olmayan aralıklar

$k \ge 2$ olsun ve $\varphi$, $\mathbb{R}$ üzerinde $\varphi^{(k)} \ge 1$ olan pürüzsüz bir fonksiyon olsun. $e^{i\lambda\varphi}$'nin $\mathbb{R}$ üzerindeki integrali has olmayan integral olarak yakınsar. $x \ge 0$ için $\varphi^{(k-1)}(x) \ge \varphi^{(k-1)}(0) + x$'tir. Demek ki büyük $u$ ve $v > u$ için $k - 1$ mertebeli türev $[u, v]$ üzerinde en az $\frac u2$'dir ve monotondur. $k - 1$ için @eq:hos-mu gereğince $[u, v]$ üzerindeki integral en çok $c_{k-1} (\frac{\lambda u}{2})^{-1/(k-1)}$'dir ve bu, $u \to \infty$ için $0$'a yakınsar. Öteki uç aynıdır. $c_k \lambda^{-1/k}$ sınırı her aralıkta geçerlidir, dolayısıyla limit için de geçerlidir.

::: example ex:hos-airy-bound (Airy fonksiyonu için bir sınır)
Airy fonksiyonu her gerçek $x$ için bir has olmayan integralle tanımlanır:
$$ \operatorname{Ai}(x) = \frac1\pi \int_0^\infty \cos\big( \tfrac{t^3}{3} + xt \big) \, dt = \frac{1}{2\pi} \int_{-\infty}^\infty e^{i(t^3/3 + xt)} \, dt . $$ {#eq:hos-airy}
Her $x$ için fazın üçüncü türevi $2$'dir. Demek ki integral yakınsar ve bütün $x$'ler için $|{\operatorname{Ai}(x)}| \le \frac{18}{2\pi} \, 2^{-1/3} < 2.28$'dir. Fazın $x < 0$ için iki kritik noktası vardır, $x > 0$ için ise hiç yoktur. Lemma bu farkı görmez.
:::

::: check chk:hos-van-der-corput
1. $k = 1$ durumunda $|g(a)| + |g(b)| + |g(b) - g(a)| = 2 \max(|g(a)|, |g(b)|)$ olduğunu gösterin. Bu, hangi $c_k$ sabitlerini verir?
2. @eq:hos-mu, $\int_0^1 e^{i\lambda x^3} \, dx$ için hangi sınırı verir?
3. Lemma, $[-1, 1]$ üzerinde $\varphi(x) = |x|$ için $k = 2$ durumunda geçerli midir?
:::
