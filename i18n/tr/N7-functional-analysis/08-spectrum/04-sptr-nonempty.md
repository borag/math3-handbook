---
title: "Spektrum boş değildir"
source: content/N7-functional-analysis/08-spectrum/04-sptr-nonempty.md
source_hash: "1ec62bf5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Karmaşık bir matrisin, karakteristik polinomunun bir kökü olduğundan, bir özdeğeri vardır. Bir operatörün karakteristik polinomu yoktur ve @ex:sptr-shift-no-eigenvalue bir özdeğeri olmak zorunda olmadığını gösterir. Bu kısım, spektrumunun yine de boş olmadığını ispatlar. İspatın dört adımı vardır ve karmaşık analizden yalnızca N2'nin Green teoremini kullanır. Bu kısımda $X \ne \{0\}$ karmaşık bir Banach uzayıdır ve $T \in B(X)$'tir.

## Adım 1: rezolvent özdeşliği

::: proposition prop:sptr-resolvent-identity (Rezolvent özdeşliği)
$z$ ve $w$, $T$'nin rezolvent kümesinde olsun. O zaman şu geçerlidir:
$$ R(z) - R(w) = (w - z) \, R(z) R(w) , $$ {#eq:sptr-resolvent-identity}
ve $R(z) R(w) = R(w) R(z)$ olur.
:::

::: proof
Sağa $(w - T) R(w) = I$'yı, sola $R(z) (z - T) = I$'yı yerleştirin:
$$ R(z) - R(w) = R(z) \big( (w - T) - (z - T) \big) R(w) = (w - z) \, R(z) R(w) . $$
$z$ ile $w$'nin yerlerini değiştirin. Bu, $R(w) - R(z) = (z - w) R(w) R(z)$ verir. İki özdeşliğin toplamı $0 = (w - z) \big( R(z) R(w) - R(w) R(z) \big)$'dir, dolayısıyla $z \ne w$ için iki çarpım aynıdır. $z = w$ için ispatlanacak bir şey yoktur.
:::

::: lean prop:sptr-resolvent-identity
:::

@eq:sptr-resolvent-identity eşitliğini $z - w$ ile bölün ve $z \to w$ alın. Rezolvent sürekli olduğundan (@thm:sptr-closed-bounded) şu geçerlidir:
$$ \frac{R(z) - R(w)}{z - w} = - R(z) R(w) \to - R(w)^2 . $$
Demek ki rezolventin, değerleri $B(X)$ içinde olan karmaşık bir türevi vardır.

## Adım 2: Cauchy-Riemann denklemleri

Operatörleri sayılara dönüştürüyoruz. $x \in X$'i ve sınırlı bir $f \in X^*$ fonksiyonelini sabitleyin ve rezolvent kümesi üzerinde $g(z) = f(R(z) x)$ koyun. $s, t$ gerçek olmak üzere $z = s + i t$ yazın. $z$'nin bir $h$ fonksiyonu için $\partial h/\partial t = i \, \partial h/\partial s$ ise $h$ Cauchy-Riemann denklemlerini sağlar.

::: lemma lem:sptr-cauchy-riemann (Rezolvent Cauchy-Riemann denklemlerini sağlar)
1. $g(z) = f(R(z) x)$ fonksiyonunun, $T$'nin rezolvent kümesi üzerinde sürekli kısmi türevleri vardır ve şunlar geçerlidir:
$$ \frac{\partial g}{\partial s} = - f \big( R(z)^2 x \big) , \qquad \frac{\partial g}{\partial t} = - i \, f \big( R(z)^2 x \big) = i \, \frac{\partial g}{\partial s} . $$
2. $h$'nin, açık bir $\Omega$ kümesi üzerinde $\partial h/\partial t = i \, \partial h/\partial s$ olan sürekli kısmi türevleri olsun. $0 < r_1 < r_2$ olsun ve $\Omega$, $r_1 \le |z| \le r_2$ kapalı dairesel halkasını içersin. O zaman
$$ m(r) = \frac{1}{2 \pi} \int_0^{2\pi} h(r e^{i\theta}) \, d\theta $$
ortalamaları $r = r_1$ ve $r = r_2$ için eşittir.
:::

::: proof
Madde 1 için $f$'yi, gerçek $\tau \to 0$ ile $z = w + \tau$ ve $z = w + i \tau$ noktalarında @eq:sptr-resolvent-identity eşitliğine uygulayın:
$$ \frac{g(w + \tau) - g(w)}{\tau} = - f \big( R(w + \tau) R(w) x \big) , \qquad \frac{g(w + i \tau) - g(w)}{\tau} = - i \, f \big( R(w + i \tau) R(w) x \big) . $$
$R$'nin sürekliliği gereğince bunlar $- f(R(w)^2 x)$'e ve $- i f(R(w)^2 x)$'e yakınsar. $|f(R(z)^2 x) - f(R(w)^2 x)| \le \lVert f \rVert \lVert R(z)^2 - R(w)^2 \rVert \lVert x \rVert$ olduğundan kısmi türevler süreklidir.

Madde 2 için, açık $\Omega' = \Omega \setminus \{0\}$ kümesi $\Gamma = \{ z : r_1 \le |z| \le r_2 \}$ dairesel halkasını içerir. $\Omega'$ üzerinde $\varphi(z) = h(z)/z$ olsun. $1/z$ fonksiyonu Cauchy-Riemann denklemlerini sağlar ve çarpım kuralı $\partial_t \varphi = (\partial_t h)/z + h \, \partial_t (1/z) = i \, \partial_s \varphi$ verir. $\Omega'$ üzerinde $(P, Q) = (- i \varphi, \varphi)$ alanını alın. Rotasyoneli şudur:
$$ \frac{\partial Q}{\partial s} - \frac{\partial P}{\partial t} = \partial_s \varphi + i \, \partial_t \varphi = \partial_s \varphi - \partial_s \varphi = 0 . $$
Saat yönünün tersine dolaşılan $C_r$ çemberi üzerinde $z = r e^{i\theta}$, $ds = - r \sin\theta \, d\theta$ ve $dt = r \cos\theta \, d\theta$ olur. Demek ki $P \, ds + Q \, dt = - i \varphi (ds + i \, dt) = - i \varphi \cdot i z \, d\theta = h \, d\theta$'dır. Green teoremini (@thm:green-general), @eq:green-annulus eşitliğindeki gibi, dairesel halka üzerinde alanın gerçek ve sanal kısımlarına uygulayın:
$$ 2 \pi \, m(r_2) - 2 \pi \, m(r_1) = \int_{C_{r_2}} P \, ds + Q \, dt - \int_{C_{r_1}} P \, ds + Q \, dt = \iint_\Gamma 0 \, dA = 0 . $$
:::

::: lean lem:sptr-cauchy-riemann
:::

$m(r)$, $h$'nin çember üzerinde $\theta$ açısına göre ortalamasıdır. N5'in $\int h \, dz$ kontur integrali değildir, ama dairesel halka üzerindeki Cauchy teoreminin kontur integralleri için oynadığı rolü, ortalamalar için 2. madde oynar. @fig:sptr-circles içindeki resim çemberleri bir matris için gösteriyor.

::: example ex:sptr-means-diagonal (Köşegen bir matris için ortalamalar)
$T$, köşegen elemanları $1$ ve $2$ olan köşegen matris, $x = (1, 1)$ ve $f(y) = y_1 + y_2$ olsun. O zaman $g(z) = \frac{1}{z - 1} + \frac{1}{z - 2}$ olur. $|z| = r > |a|$ için $\frac{1}{z - a} = \sum_{n \ge 0} a^n z^{-n-1}$ geometrik serisi $\theta$'ya göre düzgün yakınsar ve her terimin ortalaması $0$'dır. $r < |a|$ için $\frac{1}{z - a} = - \sum_{n \ge 0} z^n a^{-n-1}$'dir ve ortalaması $-1/a$'dır. Demek ki $0 < r < 1$ için $m(r) = -\frac32$, $1 < r < 2$ için $m(r) = -\frac12$ ve $r > 2$ için $m(r) = 0$ olur. Ortalama yalnızca çemberin spektrumla kesiştiği yerde değişir.
:::

::: figure fig:sptr-circles {fig=n7-sptr-circles width=0.95}
Solda: @ex:sptr-means-diagonal örneğindeki köşegen matrisin $\{1, 2\}$ spektrumu (noktalar), $0$ merkezli ve $\frac12$, $\frac32$ ve $\frac52$ yarıçaplı çemberler ve boyalı $\frac54 \le |z| \le \frac74$ dairesel halkası. Sağda: $g$'nin $r$ yarıçaplı çember üzerindeki $m(r)$ ortalaması. $r$'nin, dairesel halkanın spektrumdan hiçbir nokta içermediği her aralığında sabittir.
:::

## Adım 3 ve 4: ortalamanın limitleri

::: theorem thm:sptr-nonempty (Spektrum boş değildir)
$X \ne \{0\}$ karmaşık bir Banach uzayı ve $T \in B(X)$ olsun. O zaman $\sigma(T)$ boş değildir.
:::

::: proof
$\sigma(T)$'nin boş olduğunu, yani rezolvent kümesinin $\mathbb{C}$ olduğunu varsayın. $x \in X$ ve $f \in X^*$'ı sabitleyin ve $g(z) = f(R(z) x)$ olsun. @lem:sptr-cauchy-riemann gereğince $g$'nin $r$ yarıçaplı çember üzerindeki $m(r)$ ortalaması, her $r > 0$ için aynı $m$ sayısıdır.

$r \to 0$ alın. $g$ fonksiyonu süreklidir, dolayısıyla $|z| \le 1$ diski üzerinde düzgün süreklidir ve $\theta$'ya göre düzgün olarak $g(r e^{i\theta}) \to g(0)$ olur. Demek ki $m = g(0) = f(R(0) x)$'tir. Burada $R(0) = (-T)^{-1} = - T^{-1}$'dir, dolayısıyla $m = - f(T^{-1} x)$ olur.

$r \to \infty$ alın. $r \ge 2 \lVert T \rVert$ ve $|z| = r$ için @eq:sptr-neumann, $\lVert R(z) \rVert \le 1/(r - \lVert T \rVert) \le 2/r$ verir. Demek ki her büyük $r$ için $|m| \le 2 \lVert f \rVert \lVert x \rVert / r$ ve $m = 0$ olur.

Demek ki her $x \in X$ ve $f \in X^*$ için $f(T^{-1} x) = 0$'dır. $x \ne 0$ alın; $X \ne \{0\}$ olduğundan böyle bir $x$ vardır. O zaman $T^{-1} x \ne 0$ olur. Kısım 4.3'ün normlayan bir fonksiyoneli, karmaşık biçimiyle (@exr:hahn-complex-real), $f(T^{-1} x) = \lVert T^{-1} x \rVert \ne 0$ olan bir $f \in X^*$ verir. Bu bir çelişkidir.
:::

::: lean thm:sptr-nonempty
:::

İspat karmaşık skalerleri iki kez gerektirir. Cauchy-Riemann denklemleri $1$ ve $i$ yönlerindeki türevleri karşılaştırır ve $r e^{i\theta}$ çemberleri karmaşık düzlemdedir. Kısım 8.1'deki dönme, teoremin gerçek skalerler için bozulduğunu gösterir. Kısım 8.7, N5'in Liouville teoremiyle daha kısa bir ispat verir.

::: check chk:sptr-nonempty
1. $X = \mathbb{C}$ üzerinde $T = 0$ için rezolvent özdeşliğini kontrol edin.
2. @ex:sptr-means-diagonal örneğindeki matris için $x = (1, 0)$ ve $f(y) = y_1$ alın. $r \ne 1$ için $m(r)$'yi bulun.
3. @thm:sptr-nonempty teoreminin ispatı $X \ne \{0\}$ varsayımını nerede kullanır? $X = \{0\}$ üzerindeki tek operatör için $\sigma(T)$ nedir?
:::
