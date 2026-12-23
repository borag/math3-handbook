---
title: "En iyi yaklaşım"
source: content/N7-functional-analysis/02-hilbert-spaces/01-hilb-examples.md
source_hash: "edd04d54"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölümün girişi, $[-1, 1]$ üzerinde $f(x) = |x|$ fonksiyonuna en yakın ikinci dereceden polinomu sormuştu. Bu kısım iki cevabı verir, sonra bölümün Hilbert uzaylarını bir araya getirir.

## En iyi ikinci dereceden iki polinom

@fig:hilb-opening içindeki resim $f$'yi iki ikinci dereceden polinomla birlikte gösteriyor. Birincisi olan $q(x) = x^2 + \frac18$ sup normu için en iyisidir. İkincisi olan $p(x) = \frac{3}{16} + \frac{15}{16} x^2$, $L^2[-1, 1]$ normu için en iyisidir. Sağdaki resim $f - q$ ve $f - p$ hatalarını gösteriyor.

::: example ex:hilb-sup-best (Sup normunda en iyi ikinci dereceden polinom)
$e = f - q$ olsun. $[0, 1]$ üzerinde $e(x) = x - x^2 - \frac18$ olur; bu fonksiyon $x = 0$ noktasındaki $-\frac18$ değerinden $x = \frac12$ noktasındaki $\frac18$ değerine yükselir ve $x = 1$ noktasında yeniden $-\frac18$'e iner. $e$ çift olduğundan $[-1, 1]$ üzerinde $|e| \le \frac18$ olur ve $e$, $-1, -\frac12, 0, \frac12, 1$ noktalarında $-\frac18, \frac18, -\frac18, \frac18, -\frac18$ değerlerini alır.

Derecesi en çok $2$ olan bir $r$ polinomu için $[-1, 1]$ üzerinde $|f - r| < \frac18$ olduğunu varsayalım. O zaman $r - q = (f - q) - (f - r)$ farkı, beş noktada $f - q$'nun işaretini taşır. Demek ki $r - q$ dört kez işaret değiştirir ve dört sıfırı vardır. Derecesi en çok $2$ olan ve dört sıfırı bulunan bir polinom $0$'dır, oysa $r - q$ bu beş noktada $0$ değildir. Demek ki böyle bir $r$ yoktur ve $\lVert f - q \rVert_\infty = \frac18$ en küçük sup hatasıdır.
:::

Bu akıl yürütme, başka fonksiyonlar için bir yöntem vermez. $L^2$ cevabı ise bir yöntemden gelir. $\lVert g \rVert_2 = \big( \int_{-1}^{1} |g|^2 \big)^{1/2}$ olsun. O zaman $\lVert f - p \rVert_2^2$, $p$'nin üç katsayısının ikinci dereceden bir fonksiyonudur ve en küçük değerini bir doğrusal denklem sisteminin çözümünde alır. @ex:hilb-best-quadratic örneği bu sistemi çözer ve şunu bulur:
$$ \lVert f - p \rVert_2 = \frac{1}{\sqrt{96}} \approx 0.1021 , \qquad \lVert f - q \rVert_2 = \sqrt{\frac{7}{480}} \approx 0.1208 . $$
$p$'nin sup hatası $\frac{3}{16} = 0.1875$'tir ve $x = 0$ noktasındadır. İki polinomun her biri kendi normunda kazanır. $p$ için kullanılan yöntem işe yarar, çünkü $L^2$ normu $\langle g, h \rangle = \int_{-1}^{1} \overline{g} h$ iç çarpımından gelir ve en iyi $p$, $f$'nin derecesi en çok $2$ olan polinomlar üzerine ortogonal izdüşümüdür.

## Hilbert uzayları

Bir iç çarpım uzayı, üzerinde A1'deki gibi gerçek (@def:inner-product-space) ya da A2'deki gibi karmaşık (@def:cip-hermitian-inner-product) bir iç çarpım bulunan bir vektör uzayıdır. Normu $\lVert x \rVert = \langle x, x \rangle^{1/2}$'dir ve $|\langle x, y \rangle| \le \lVert x \rVert \lVert y \rVert$ Cauchy-Schwarz eşitsizliği geçerlidir (@thm:cip-cauchy-schwarz). N6, Kısım 8.7'deki gibi, bu norma göre tam olan bir iç çarpım uzayına [[hilbert-space|Hilbert uzayı]] denir. Bu bölümün örnekleri şunlardır.

1. $\langle x, y \rangle = \sum_{k=1}^{n} \overline{x_k} y_k$ ile $\mathbb{K}^n$. Bu uzay tamdır, çünkü bir Cauchy dizisinin her koordinatı bir Cauchy dizisidir.
2. $\langle x, y \rangle = \sum_{k \ge 1} \overline{x_k} y_k$ ile $\ell^2$, yani $\sum |x_k|^2 < \infty$ koşulunu sağlayan $x = (x_1, x_2, \ldots)$ skaler dizileri. Bu uzay @thm:bsp-ellp-complete gereğince tamdır; bu teoremin ispatı karmaşık skalerler için de geçerlidir.
3. Bir $\mu$ ölçüsü için $\langle f, g \rangle = \int \overline{f} g \, d\mu$ ile $L^2(\mu)$. Bu uzay @thm:lsp-riesz-fischer gereğince tamdır. $\ell^2$ uzayı, $\{1, 2, \ldots\}$ üzerindeki sayma ölçüsünün durumudur.

Her iç çarpım uzayı tam olmak zorunda değildir. Sonlu dizilerin $c_{00}$ uzayı, $\ell^2$'nin iç çarpımıyla, $\ell^2$ içinde yoğundur ve ona eşit değildir, dolayısıyla tam değildir. @sec:hilb-riesz kısmı, böyle bir uzayda neyin bozulduğunu gösterir.

## Türevli fonksiyonların bir uzayı

Üçüncü örneğin normu türevi ölçer. $H_0^1$, $f' \in L^2[0, 1]$ ve $f(0) = f(1) = 0$ koşullarını sağlayan mutlak sürekli (@def:ldiff-absolutely-continuous) $f : [0, 1] \to \mathbb{R}$ fonksiyonlarının kümesi olsun. $H_0^1$ üzerinde şunları tanımlayın:
$$ \langle f, g \rangle = \int_0^1 f'(x) g'(x) \, dx , \qquad \lVert f \rVert = \Big( \int_0^1 f'(x)^2 \, dx \Big)^{1/2} . $$
$f'$ ve $g'$, $L^2[0, 1]$ içinde olduğundan integral vardır.

::: example ex:hilb-h01-tent ($H_0^1$ içinde iki fonksiyon)
$f(x) = x (1 - x)$ olsun. O zaman $f'(x) = 1 - 2x$ ve $\lVert f \rVert^2 = \int_0^1 (1 - 2x)^2 \, dx = \frac13$ olur. $g(x) = \sin \pi x$ olsun. O zaman $g'(x) = \pi \cos \pi x$, dolayısıyla $\lVert g \rVert^2 = \frac{\pi^2}{2}$ ve $\langle f, g \rangle = \int_0^1 \pi (1 - 2x) \cos \pi x \, dx = \frac{4}{\pi}$ olur. Bu, $\lVert f \rVert \lVert g \rVert = \frac{\pi}{\sqrt6} \approx 1.283$ değerine yakındır, yani iki fonksiyon neredeyse aynı yönü gösterir.
:::

$H_0^1$'in normu, $f$'nin değerlerini denetler. $f = x(1 - x)$ için aşağıdaki sınır $\frac14 = f(\frac12) \le \frac{1}{2 \sqrt3} \approx 0.289$ verir.

::: proposition prop:hilb-h01 ($H_0^1$ uzayı)
1. $\langle f, g \rangle = \int_0^1 f' g'$ formu, $H_0^1$ üzerinde bir iç çarpımdır.
2. Her $f \in H_0^1$ ve $a \in [0, 1]$ için $|f(a)| \le \sqrt{a (1 - a)} \, \lVert f \rVert$ ve $\int_0^1 f^2 \le \frac16 \lVert f \rVert^2$ olur.
3. $H_0^1$ tamdır, dolayısıyla gerçek bir Hilbert uzayıdır.
:::

::: proof
@thm:ldiff-ftc gereğince her $f \in H_0^1$, $f(0) = 0$ olduğundan $f(x) = \int_0^x f'$ eşitliğini sağlar.

1. Form çift doğrusal ve simetriktir, $\langle f, f \rangle \ge 0$ olur. $\langle f, f \rangle = 0$ ise hemen her yerde $f' = 0$, dolayısıyla her $x$ için $f(x) = \int_0^x f' = 0$ olur.
2. $f(a) = \int_0^a f'$ ve $f(a) = -\int_a^1 f'$ olur. $L^2$'deki Cauchy-Schwarz eşitsizliği $f(a)^2 \le a \int_0^a f'^2$ ve $f(a)^2 \le (1 - a) \int_a^1 f'^2$ verir. $0 < a < 1$ için birinci sınırı $a$'ya, ikincisini $1 - a$'ya bölün ve toplayın:
$$ f(a)^2 \Big( \frac1a + \frac{1}{1 - a} \Big) \le \int_0^1 f'^2 , \qquad \text{yani} \qquad f(a)^2 \le a (1 - a) \lVert f \rVert^2 . $$
$a = 0$ ve $a = 1$ için iki taraf da $0$'dır. Sınırın $a \in [0, 1]$ üzerinden integralini $\int_0^1 a (1 - a) \, da = \frac16$ ile alın.
3. $(f_n)$, $H_0^1$ içinde bir Cauchy dizisi olsun. O zaman $(f_n')$, $L^2[0, 1]$ içinde bir Cauchy dizisidir ve @thm:lsp-riesz-fischer gereğince bir $g$ limiti vardır. $L^2[0, 1] \subseteq L^1[0, 1]$ olduğundan $f(x) = \int_0^x g$ yazabiliriz. Cauchy-Schwarz eşitsizliği $|f_n(x) - f(x)| \le \int_0^1 |f_n' - g| \le \lVert f_n' - g \rVert_2$ verir, dolayısıyla $f_n \to f$ düzgün olarak yakınsar ve $f(1) = \lim f_n(1) = 0$ olur. @thm:ldiff-ftc gereğince $f$ mutlak süreklidir ve hemen her yerde $f' = g$ olur. Demek ki $f \in H_0^1$ ve $\lVert f_n - f \rVert = \lVert f_n' - g \rVert_2 \to 0$ olur.
:::

::: lean prop:hilb-h01
:::

Madde 2'deki nokta sınırı en iyisidir: @sec:hilb-riesz kısmı, her $a$ için eşitliği sağlayan bir fonksiyon bulur.

## $\mathbb{C}^n$'den sonsuz boyuta

$\mathbb{C}^n$ içinde her alt uzay kapalıdır, her doğrusal fonksiyonel sınırlıdır ve her ortonormal liste bir ortonormal tabana genişler. Sonsuz boyutta bunların yerini kapalı alt uzaylar, sınırlı fonksiyoneller ve tam ortonormal sistemler alır ve bir vektör, bir serinin toplamı olur. A2, Kısım 14.6 bu adımın sözünü vermişti. Oradaki spektral teorem Bölüm 10'da gelir.

::: check chk:hilb-examples
1. $x = (2^{-k})_{k \ge 1}$ için $\ell^2$ içinde $\lVert x \rVert$ değerini ve $y = (1, 0, 0, \ldots)$ için $\langle x, y \rangle$ değerini bulun.
2. $[0, \frac12]$ üzerinde $f(x) = x$ ve $[\frac12, 1]$ üzerinde $f(x) = 1 - x$ olsun. $H_0^1$ içinde $\lVert f \rVert$ değerini bulun. @prop:hilb-h01 önermesinin 2. maddesindeki sınırı $a = \frac12$ için kontrol edin.
3. $f(x) = x$ neden $H_0^1$ içinde değildir?
:::
