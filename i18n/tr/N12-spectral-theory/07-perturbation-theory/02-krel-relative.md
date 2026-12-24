---
title: "Göreli sınırlar"
source: content/N12-spectral-theory/07-perturbation-theory/02-krel-relative.md
source_hash: "c55aaaf8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:krel-relatively-bounded (Göreli sınırlı operatör)
$A$ ve $B$, $\mathcal{H}$'de $D(A) \subset D(B)$ olan operatörler olsun. Şunu sağlayan $a, b \ge 0$ sayıları varsa $B$'ye $A$'ya göre **göreli sınırlı** (relatively bounded) ya da $A$-sınırlı denir:
$$ \lVert B x \rVert \le a \lVert A x \rVert + b \lVert x \rVert \qquad (x \in D(A)) . $$ {#eq:krel-relative}
Bir $b$ ile @eq:krel-relative eşitsizliğini sağlayan $a$ sayılarının infimumuna $B$'nin $A$'ya göre **göreli sınır**ı (relative bound) denir.
:::

Daha küçük bir $a$ genellikle daha büyük bir $b$ gerektirir. Sınırlı bir $B$'nin göreli sınırı $0$'dır (@exr:krel-bounded).

::: proposition prop:krel-relative-resolvent (Rezolvent yoluyla göreli sınırlar)
$A$ öz-eşlenik ve $D(A) \subset D(B)$ olsun. Gerçek $\mu \ne 0$ için $B (A - i\mu)^{-1}$, $\mathcal{H}$'nin tümü üzerinde tanımlıdır; normu $c(\mu) \in [0, \infty]$ olsun.

1. @eq:krel-relative geçerliyse $c(\mu) \le a + b/|\mu|$'dür.
2. $c(\mu) < \infty$ ise @eq:krel-relative, $a = c(\mu)$ ve $b = c(\mu) |\mu|$ ile geçerlidir.
3. $|\mu|$ büyürken $c(\mu)$ artmaz ve göreli sınır $\lim_{|\mu| \to \infty} c(\mu)$'dür.

Demek ki $B$, ancak ve ancak bütün büyük $|\mu|$ için $c(\mu) < 1$ ise göreli sınırı $1$'den küçük olacak biçimde $A$-sınırlıdır.
:::

::: proof
$x \in D(A)$ için $\langle A x, x \rangle$ gerçektir, dolayısıyla şurada çapraz terimler birbirini götürür:
$$ \lVert (A - i\mu) x \rVert^2 = \lVert A x \rVert^2 + \mu^2 \lVert x \rVert^2 . $$ {#eq:krel-pythagoras}
$A - i\mu$ operatörü $D(A)$'yı $\mathcal{H}$ üzerine götürür (@thm:sadj-basic-criterion), dolayısıyla $(A - i\mu)^{-1}$, $\mathcal{H}$'yi $D(A) \subset D(B)$ üzerine götürür.

*Madde 1.* Gerçek $X, Y \ge 0$ için $a X \le a \sqrt{X^2 + \mu^2 Y^2}$ ve $b Y = \frac{b}{|\mu|} |\mu| Y \le \frac{b}{|\mu|} \sqrt{X^2 + \mu^2 Y^2}$'dir. $X = \lVert A x \rVert$, $Y = \lVert x \rVert$ ve @eq:krel-pythagoras ile
$$ \lVert B x \rVert \le a X + b Y \le \Big( a + \frac{b}{|\mu|} \Big) \lVert (A - i\mu) x \rVert . $$
$y \in \mathcal{H}$ için $x = (A - i\mu)^{-1} y$ alın. O zaman $\lVert B (A - i\mu)^{-1} y \rVert \le (a + b/|\mu|) \lVert y \rVert$ olur.

*Madde 2.* $x \in D(A)$ için $\lVert B x \rVert = \lVert B (A - i\mu)^{-1} (A - i\mu) x \rVert \le c(\mu) (\lVert A x \rVert + |\mu| \lVert x \rVert)$'dir.

Madde 3, @exr:krel-relative-resolvent alıştırmasıdır. Son iddia için: @eq:krel-relative bir $a < 1$ ile geçerliyse madde 1, $|\mu| > b/(1 - a)$ için $c(\mu) < 1$ verir; tersine, bir $\mu$ için $c(\mu) < 1$ olması, madde 2 gereğince, @eq:krel-relative eşitsizliğini $a = c(\mu) < 1$ ile verir.
:::

Göreli sınırlar genellikle bir öz tanım kümesi üzerinde ispatlanır. $D$, kapalı bir $A$'nın bir öz tanım kümesi olsun (@def:ubd-core), $B$ kapalı olsun ve @eq:krel-relative, $x \in D$ için geçerli olsun. $x \in D(A)$ için $x_n \to x$ ve $A x_n \to A x$ olan $x_n \in D$ seçin. @eq:krel-relative gereğince $(B x_n)$ bir Cauchy dizisidir, dolayısıyla $B$ kapalı olduğundan $x \in D(B)$ ve $B x_n \to B x$'tir. Demek ki $D(A) \subset D(B)$'dir ve @eq:krel-relative, $D(A)$ üzerinde geçerlidir.

::: example ex:krel-oscillator-x (Salınıcıya göre konum)
$A$, $C_c^\infty(\mathbb{R})$ üzerindeki $-\frac{d^2}{dx^2} + x^2$ salınıcısının kapanışı olsun; bu kapanış öz-eşleniktir (@ex:sadj-oscillator). $B = M_x$, maksimal tanım kümesi üzerinde $x$ ile çarpma olsun; bu operatör kapalıdır. $u \in C_c^\infty(\mathbb{R})$ için bir kısmi integrasyon, her $\varepsilon > 0$ için şunu verir:
$$ \lVert x u \rVert^2 \le \lVert u' \rVert^2 + \lVert x u \rVert^2 = \langle u, A u \rangle \le \lVert A u \rVert \lVert u \rVert \le \Big( \frac{\varepsilon}{2} \lVert A u \rVert + \frac{1}{2\varepsilon} \lVert u \rVert \Big)^2 $$
çünkü $\sqrt{X Y} \le \frac12 (\varepsilon X + Y / \varepsilon)$'dur. Yukarıdaki kapanış argümanı gereğince $D(A) \subset D(M_x)$'tir ve $D(A)$ üzerinde $\lVert x u \rVert \le \frac\varepsilon2 \lVert A u \rVert + \frac{1}{2\varepsilon} \lVert u \rVert$ geçerlidir. Demek ki $x$ sınırlı olmadığı hâlde göreli sınırı $0$'dır.
:::

Hidrojen için $V = -1/|x|$'i Gauss fonksiyonları üzerinde test edin. $\mathbb{R}^3$'te $u = e^{-r^2/2s^2}$ için $\Delta u = (r^2 s^{-4} - 3 s^{-2}) u$ olduğundan kutupsal koordinatlar $\lVert u \rVert^2 = \pi^{3/2} s^3$, $\lVert V u \rVert^2 = 2\pi^{3/2} s$ ve $\lVert \Delta u \rVert^2 = \frac{15}{4} \pi^{3/2} s^{-1}$ verir. Demek ki
$$ \frac{\lVert V u \rVert}{\lVert u \rVert} = \frac{\sqrt 2}{s} \to \infty , \qquad \frac{\lVert V u \rVert}{\lVert \Delta u \rVert} = \sqrt{\frac{8}{15}} \, s \to 0 \qquad (s \to 0) , $$ {#eq:krel-gaussian-ratios}
dolayısıyla $V$ sınırlı değildir, ama dar tümsekler üzerinde $-\Delta$'nın yanında küçüktür (@fig:krel-relative). @thm:krel-kato göreli sınırının $0$ olduğunu ispatlar.

::: figure fig:krel-relative {fig=n12-krel-relative width=0.95}
(a) $s = 1$, $\frac12$ ve $\frac14$ için $L^2(\mathbb{R}^3)$'te normalleştirilmiş $u = e^{-r^2/2s^2}$ Gauss fonksiyonları, $r$'ye göre. (b) @eq:krel-gaussian-ratios içindeki oranlar, logaritmik ölçeklerde $s$'ye göre: $\lVert V u \rVert / \lVert u \rVert$, $s^{-1}$ gibi büyür ve $\lVert V u \rVert / \lVert \Delta u \rVert$, $s$ gibi düşer.
:::

::: check chk:krel-relative
1. $A$ öz-eşlenik olsun ve sınırlı olmasın; $\lambda > 0$ ile $B = \lambda A$ olsun. $c(\mu)$'yü ve $B$'nin göreli sınırını bulun.
2. $L^2(\mathbb{R})$ üzerinde $A = M_t$ ve $B = M_{|t|^{1/2}}$ olsun. $c(\mu) = (2|\mu|)^{-1/2}$ olduğunu, dolayısıyla göreli sınırın $0$ olduğunu gösterin.
:::
