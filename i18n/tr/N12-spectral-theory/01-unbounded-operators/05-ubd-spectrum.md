---
title: "Spektrum ve rezolvent"
source: content/N12-spectral-theory/01-unbounded-operators/05-ubd-spectrum.md
source_hash: "8048596b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sınırlı bir operatör için spektrum boş olmayan kompakt bir kümedir (@thm:sptr-closed-bounded, @thm:sptr-nonempty). Sınırsız bir operatör için tanım aynı biçimde okunur, ama iki olgu da geçersizdir. $[0, 1]$ üzerindeki türevin spektrumu, bir sınır koşuluyla boş, hiç koşul olmadan $\mathbb{C}$'dir.

## Tanım

::: definition def:ubd-spectrum (Kapalı bir operatörün spektrumu)
$A$, $\mathcal{H}$'de bir operatör olsun. $z - A$, $D(A)$'dan $\mathcal{H}$ üzerine birebir örten bir dönüşümse ve tersi sınırlıysa, $z \in \mathbb{C}$ sayısı $\rho(A)$ rezolvent kümesindedir; bu ters şudur:
$$ R(z) = (z - A)^{-1} \colon \mathcal{H} \to D(A) \subset \mathcal{H} . $$ {#eq:ubd-resolvent}
$\sigma(A) = \mathbb{C} \setminus \rho(A)$ tümleyeni $A$'nın spektrumudur. $A$ kapalı olduğunda, kapalı $z - A$ operatörüne uygulanan @prop:ubd-closed-inverse gereğince ters var olur olmaz sınırlıdır. Demek ki $A$ gibi bir **kapalı operatörün spektrumu** (spectrum of a closed operator), $z - A$'nın $D(A)$'dan $\mathcal{H}$ üzerine birebir örten olmadığı $z$'lerin kümesidir.
:::

Burada $z - A$, $D(A)$ üzerindeki $x \mapsto z x - A x$ operatörüdür. Özdeğerler, $z - A$'nın birebir olmadığı $z$'lerdir ve $\sigma(A)$'nın nokta, sürekli ve artık kısımları @def:sptr-parts tanımındaki gibi tanımlanır.

::: proposition prop:ubd-not-closed (Kapalı olmayan operatörler)
$\rho(A)$ boş değilse $A$ kapalıdır. Demek ki kapalı olmayan bir operatör için $\sigma(A) = \mathbb{C}$'dir.
:::

::: proof
$z \in \rho(A)$ olsun. $\mathcal{H}$ üzerindeki sınırlı $R(z)$ operatörü kapalıdır, dolayısıyla tersi $z - A$'nın, $R(z)$'nin grafiğinin koordinatları yer değiştirmiş hâli olan grafiği kapalıdır. $x_n \in D(A)$, $x_n \to x$ ve $A x_n \to y$ ise $(z - A) x_n \to z x - y$ olur, dolayısıyla $x \in D(A)$ ve $z x - A x = z x - y$, yani $A x = y$'dir.
:::

@ex:ubd-cc-not-closed gereğince $C_c^\infty(0, 1)$ üzerindeki $A_c$ türevi kapalı olmadığından $\sigma(A_c) = \mathbb{C}$'dir. Bu yüzden kapatılabilir bir operatör, kapanışı üzerinden incelenir.

## Rezolvent

::: theorem thm:ubd-resolvent-analytic (Rezolvent analitiktir)
$A$ kapalı ve $w \in \rho(A)$ olsun.

1. $|z - w| < 1 / \lVert R(w) \rVert$ ise $z \in \rho(A)$'dır ve şu geçerlidir:
$$ R(z) = \sum_{k=0}^{\infty} (w - z)^k R(w)^{k+1} . $$ {#eq:ubd-resolvent-series}
Demek ki $\rho(A)$ açıktır, $\sigma(A)$ kapalıdır ve $\lVert R(w) \rVert \ge 1 / \operatorname{dist}(w, \sigma(A))$ olur.
2. $z, w \in \rho(A)$ için rezolvent özdeşliği geçerlidir:
$$ R(z) - R(w) = (w - z) R(z) R(w) , $$ {#eq:ubd-resolvent-identity}
ve $R(z) R(w) = R(w) R(z)$ olur.
3. $z \mapsto R(z)$ dönüşümü $\rho(A)$ üzerinde analitiktir ve türevi $R'(z) = -R(z)^2$'dir.
:::

::: proof
1. $D(A)$ üzerinde şu geçerlidir:
$$ z - A = (z - w) + (w - A) = \big( I - (w - z) R(w) \big) (w - A) . $$
$T = (w - z) R(w)$ operatörü sınırlıdır ve $\lVert T \rVert < 1$'dir, dolayısıyla $I - T$, $\mathcal{H}$'nin, tersi $\sum_k T^k$ olan birebir örten bir dönüşümüdür ($z = 1$ ile @thm:sptr-closed-bounded). $w - A$ da $D(A)$'dan $\mathcal{H}$ üzerine birebir örtendir. Demek ki $z - A$, $D(A)$'dan $\mathcal{H}$ üzerine birebir örtendir ve sınırlı tersi $R(w) (I - T)^{-1} = \sum_k (w - z)^k R(w)^{k+1}$'dir. $w$ merkezli, $1 / \lVert R(w) \rVert$ yarıçaplı açık disk $\rho(A)$'nın içindedir; bu, kümenin açık olduğunu ve uzaklık üzerindeki sınırı verir.

2. @prop:sptr-resolvent-identity önermesindeki gibi: $R(w)$, $\mathcal{H}$'yi $D(A)$'nın içine götürür ve $x \in D(A)$ için $R(z) (z - A) x = x$'tir. Demek ki şu elde edilir:
$$ R(z) - R(w) = R(z) \big( (w - A) - (z - A) \big) R(w) = (w - z) R(z) R(w) . $$
$z$ ile $w$'nin yerlerini değiştirmek $R(w) - R(z) = (z - w) R(w) R(z)$ verir ve iki özdeşliği toplamak $z \ne w$ iken $R(z) R(w) = R(w) R(z)$ verir.

3. @eq:ubd-resolvent-series gereğince $R$, katsayıları sınırlı operatörler olan ve her $w$'nin yakınında normda yakınsayan, $z - w$'nin bir kuvvet serisidir. $(z - w)^1$'in katsayısı $-R(w)^2$'dir.
:::

$w - A$'nın tersi bir bütün olarak alındığından ispat $A$ üzerinde hiçbir sınır gerektirmez. Geçersiz olan, N7'nin, spektrumu sınırlı ve boş olmayan bir küme yapan $\lVert R(z) \rVert \le 1/(|z| - \lVert A \rVert)$ sınırıdır.

## Üç türev

::: proposition prop:ubd-spectrum-examples (Boş, ayrık ve tam spektrum)
$L^2(0, 1)$ üzerinde @eq:ubd-four-domains ile verilen operatörler için şunlar geçerlidir:

1. $\sigma(A_0) = \varnothing$ ve her $z \in \mathbb{C}$ için
$$ R(z) f(x) = - \int_0^x e^{z (x - s)} f(s) \, ds . $$ {#eq:ubd-volterra-resolvent}
2. $\sigma(A_{max}) = \mathbb{C}$ ve her $z$, özvektörü $e^{z x}$ olan bir özdeğerdir.
3. $\sigma(A_{per}) = 2 \pi i \mathbb{Z}$ ve her $2 \pi i k$, özvektörü $e^{2 \pi i k x}$ olan bir özdeğerdir.
4. $\sigma(A_c) = \mathbb{C}$.
:::

::: proof
1. $f \in L^2(0, 1)$ olsun ve $u = R(z) f$, @eq:ubd-volterra-resolvent ile verilsin. O zaman $u(x) = -e^{z x} \int_0^x e^{-z s} f(s) \, ds$ mutlak süreklidir, $u(0) = 0$'dır ve @thm:ldiff-ftc gereğince hemen her yerde şu geçerlidir:
$$ u'(x) = -f(x) + z u(x) $$
Demek ki $u' \in L^2$, $u \in D(A_0)$ ve $(z - A_0) u = f$ olur. $u \in D(A_0)$ için $(z - A_0) u = 0$ ise $(e^{-z x} u)' = 0$'dır, dolayısıyla $e^{-z x} u$ sabittir ve $u(0) = 0$'a eşittir. Buradan $z - A_0$ birebir örtendir ve $A_0$ kapalı olduğundan (@ex:ubd-derivative-closed) $z \in \rho(A_0)$'dır.

2. $e^{z x}$ fonksiyonu $H^1(0, 1)$'dedir ve $(e^{z x})' = z e^{z x}$'tir, dolayısıyla $(z - A_{max}) e^{z x} = 0$ olur.

3. $e^{z x}$ fonksiyonu, ancak ve ancak $e^z = 1$, yani $z \in 2 \pi i \mathbb{Z}$ ise $u(0) = u(1)$ koşulunu sağlar. $u' = z u$ denkleminin her çözümü $e^{z x}$'in bir katıdır, dolayısıyla özdeğerler bunlardır. $e^z \ne 1$ ve $f \in L^2(0, 1)$ olsun. $R_0$, 1. maddenin rezolventi olsun. $(z - A_{max}) u = f$ denkleminin çözümleri birbirinden $z - A_{max}$'ın çekirdeğinin elemanlarıyla ayrılır, dolayısıyla çözümler $c \in \mathbb{C}$ olmak üzere $u = R_0 f + c e^{z x}$ fonksiyonlarıdır. Böyle bir $u$, ancak ve ancak $u(0) = c$, $u(1) = (R_0 f)(1) + c e^z$'ye eşitse, yani şu geçerliyse $D(A_{per})$'dedir:
$$ c (1 - e^z) = (R_0 f)(1) , $$
bunun tek bir $c$ çözümü vardır. Demek ki $z - A_{per}$ birebir örtendir ve $A_{per}$ kapalı olduğundan $z \in \rho(A_{per})$'dir.

4. $A_c$ kapalı değildir (@ex:ubd-cc-not-closed), dolayısıyla bu, @prop:ubd-not-closed önermesidir.
:::

Dört operatör yalnızca tanım kümeleriyle birbirinden ayrılır. $u(0) = 0$ koşulu $A_{max}$'ın bütün özdeğerlerini yok eder, $u(0) = u(1)$ ise ayrık bir kümeyi geri getirir. @exr:ubd-boundary-spectrum, bu kümeyi $u(0) = \alpha u(1)$ koşuluyla hareket ettirir.

## Rezolvent ne kadar büyüktür

$A_0$'ın spektrumu boştur, ama rezolventi küçük değildir. $z = a + i b$ olsun ve $U$, $L^2(0, 1)$ üzerinde üniter olan, $e^{i b x}$ ile çarpma olsun. @eq:ubd-volterra-resolvent formülünden $R(z) = U R(a) U^{-1}$ çıkar, dolayısıyla $\lVert R(z) \rVert$ yalnızca $a = \operatorname{Re} z$'ye bağlıdır. $a = 0$'da $-R(0)$, normu $2/\pi$ olan (@ex:bop-volterra-norm) $f \mapsto \int_0^x f$ Volterra operatörüdür (@def:bop-volterra). $a < 0$ için çekirdek azalır ve norm $1/|a|$ gibi $0$'a yakınsar. $a > 0$ için $e^{a (x - s)}$ çekirdeği $x = 1$, $s = 0$ köşesinde $e^{a}$'ya ulaşır ve şu geçerlidir:
$$ \lVert R(z) \rVert \sim \frac{e^{a}}{2 a} \qquad (a = \operatorname{Re} z \to \infty) , $$ {#eq:ubd-resolvent-growth}
bunu @exr:ubd-resolvent-norm gösterir (@fig:ubd-resolvent). Demek ki spektrum boş olduğu hâlde $\lVert R(z) \rVert$ çok büyüktür. Sınırlı bir normal operatör için ve Bölüm 4'ün öz-eşlenik operatörleri için $\lVert R(z) \rVert = 1 / \operatorname{dist}(z, \sigma(A))$'dır.

::: figure fig:ubd-resolvent {fig=n12-ubd-resolvent width=0.85}
$A_0$'ın $R(z)$ rezolventinin normu, $a = \operatorname{Re} z$'ye karşı, logaritmik ölçekte. Kesikli eğriler $e^{a}/(2a)$ ve $1/|a|$'dır; nokta, Volterra operatörünün $2/\pi$ normudur.
:::

::: check chk:ubd-spectrum
1. Kapatılabilir olmayan her $A$ operatörü için neden $\sigma(A) = \mathbb{C}$'dir?
2. $A$ kapalı ve $\rho(A) \ne \varnothing$ olsun. $R(z)$'nin birebir olduğunu ve görüntüsünün $D(A)$ olduğunu gösterin.
3. $\sigma(A_0 + 5)$ nedir; burada $A_0 + 5$, $D(A_0)$ üzerindeki $u \mapsto u' + 5 u$ operatörüdür?
:::
