---
title: "Örnekler"
source: content/N12-spectral-theory/02-self-adjointness/04-sadj-examples.md
source_hash: "0cf45d6d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uygulamadaki öz-eşlenik operatörlerin çoğu, kılık değiştirmiş çarpma operatörleridir. $U : \mathcal{H} \to \mathcal{K}$ üniter ve $A$, $\mathcal{H}$'de yoğun tanımlı olsun ve $D(B) = U D(A)$ üzerinde $B = U A U^{-1}$ olsun. O zaman şu geçerlidir:
$$ B^* = U A^* U^{-1} , $$ {#eq:sadj-unitary-adjoint}
çünkü $\langle y, B x \rangle = \langle U^{-1} y, A U^{-1} x \rangle$'tir ve $x$, $D(B)$'yi dolaşırken $U^{-1} x$, $D(A)$'yı dolaşır. Demek ki $A$ simetrik, öz-eşlenik ya da esasen öz-eşlenik olduğunda $B$ de öyledir ve $\sigma(B) = \sigma(A)$'dır.

## Çarpma operatörleri

@ex:sadj-multiplication-adjoint gereğince, $g$ gerçek olduğunda $M_g$ maksimal tanım kümesi üzerinde öz-eşleniktir ve @thm:ubd-multiplication-spectrum gereğince spektrumu $g$'nin esas görüntüsüdür; bu, $\mathbb{R}$'nin kapalı bir alt kümesidir. Köşegen bir operatör, $\mathbb{Z}$ üzerindeki sayma ölçüsünün durumudur.

## Bütün uzay üzerinde momentum ve Laplasyen

$\mathcal{F}$, $L^2(\mathbb{R}^n)$ üzerindeki Fourier dönüşümü olsun; Plancherel teoremi (@thm:plch-plancherel) gereğince üniterdir. @def:tdis-sobolev gereğince $\mathcal{F}$, $H^m(\mathbb{R}^n)$'yi, $(1 + |\xi|^2)^{m/2} \varphi \in L^2$ olan $\varphi \in L^2$ fonksiyonlarının kümesi üzerine götürür. @prop:tdis-sobolev-integer gereğince $u \in H^m(\mathbb{R}^n)$'nin $|\beta| \le m$ mertebeli $\partial^\beta u$ türevleri $L^2$'dedir ve @prop:fpde-laplacian-multiplier gereğince bunların dönüşümleri $(2\pi i \xi)^\beta \hat u$'dur.

$n = 1$ için, $H^1(\mathbb{R})$ üzerinde $P = -i \frac{d}{dx}$ olsun. O zaman $\widehat{P u} = 2\pi \xi \, \hat u$'dur ve $\mathcal{F}$, $H^1(\mathbb{R})$'yi $M_{2\pi\xi}$'nin tanım kümesi üzerine götürür. Demek ki $P = \mathcal{F}^{-1} M_{2\pi\xi} \mathcal{F}$'dir ve @eq:sadj-unitary-adjoint gereğince $P$ öz-eşleniktir ve $\sigma(P) = \mathbb{R}$'dir. Bütün doğru üzerinde momentum hiçbir sınır koşuluna ihtiyaç duymaz.

::: proposition prop:sadj-laplacian (Laplasyen)
1. $H^2(\mathbb{R}^n)$ üzerindeki $-\Delta$ öz-eşleniktir ve $\sigma(-\Delta) = [0, \infty)$'dur.
2. $C_c^\infty(\mathbb{R}^n)$ üzerindeki $-\Delta$ esasen öz-eşleniktir ve kapanışı 1. maddedeki operatördür.
:::

::: proof
Yukarıdaki olgular gereğince $u \in H^2(\mathbb{R}^n)$ için $\widehat{-\Delta u} = 4\pi^2 |\xi|^2 \hat u$'dur ve $\mathcal{F}$, $H^2(\mathbb{R}^n)$'yi, $(1 + |\xi|^2) \varphi \in L^2$ olan $\varphi \in L^2$ fonksiyonlarının kümesi üzerine götürür; bu küme $M_{4\pi^2 |\xi|^2}$'nin tanım kümesidir. Demek ki $-\Delta = \mathcal{F}^{-1} M_{4\pi^2 |\xi|^2} \mathcal{F}$, @ex:sadj-multiplication-adjoint ve @eq:sadj-unitary-adjoint gereğince öz-eşleniktir ve spektrumu, $4\pi^2 |\xi|^2$'nin $[0, \infty)$ esas görüntüsüdür (@thm:ubd-multiplication-spectrum).

@prop:ubd-laplacian-core gereğince $C_c^\infty(\mathbb{R}^n)$, 1. maddedeki operatörün bir öz tanım kümesidir, dolayısıyla $C_c^\infty(\mathbb{R}^n)$ üzerindeki $-\Delta$'nın kapanışı o operatördür ve bu operatör öz-eşleniktir. Kısıtlama, öz-eşlenik bir operatörün kısıtlaması olarak simetriktir.
:::

## Rezolvent kümesinin gerçek bir noktası

Temel ölçüt $\pm i$'yi kullanır, ama görüntünün uzayın tamamı olduğu herhangi bir gerçek nokta da iş görür.

::: proposition prop:sadj-real-point (Gerçek bir nokta)
$A$ simetrik olsun ve bir gerçek $\lambda$ için $\operatorname{ran}(A - \lambda) = \mathcal{H}$ olduğunu varsayalım. O zaman $A$ öz-eşleniktir.
:::

::: proof
$y \in D(A^*)$ olsun. $(A - \lambda) x = (A^* - \lambda) y$ olan bir $x \in D(A)$ seçin. $A \subset A^*$ olduğundan $(A^* - \lambda)(y - x) = 0$'dır. @prop:sadj-sum-product ve @prop:sadj-kernel-range gereğince $\ker(A^* - \lambda) = \operatorname{ran}(A - \lambda)^\perp = 0$'dır, dolayısıyla $y = x \in D(A)$ olur.
:::

::: example ex:sadj-dirichlet (Dirichlet koşulu)
$A_D = -\frac{d^2}{dx^2}$, $u(0) = u(1) = 0$ olan $u \in H^2(0, 1)$ fonksiyonları üzerinde tanımlansın. İki kısmi integrasyon $A_D$'nin simetrik olduğunu gösterir, çünkü $\big[ \bar v u' - \bar v' u \big]_0^1$ sınır terimleri sıfırdır. $f \in L^2(0, 1)$ için $u(x) = (1 - x) \int_0^x t f(t) \, dt + x \int_x^1 (1 - t) f(t) \, dt$ olsun. O zaman $u(0) = u(1) = 0$'dır, $u'(x) = - \int_0^x t f + \int_x^1 (1 - t) f$, $H^1(0, 1)$'dedir ve $u'' = -x f - (1 - x) f = -f$'dir. Demek ki $\operatorname{ran} A_D = L^2(0, 1)$'dir ve $\lambda = 0$ ile @prop:sadj-real-point gereğince $A_D$ öz-eşleniktir. Özdeğerleri, $\sin k\pi x$ özfonksiyonlarıyla, $k \ge 1$ için $(k\pi)^2$'dir.
:::

## Salınıcı

$C_c^\infty(\mathbb{R})$ üzerindeki $T = -\frac{d^2}{dx^2} + x^2$ operatörü simetriktir. Bir Fourier çarpanı değildir, ama özfonksiyonlardan oluşan bir tam ortonormal sistemi vardır ve bu yeter. $e_n$, @thm:plch-hermite-basis teoremindeki normlanmış Hermite fonksiyonları ve $g_n(x) = (2\pi)^{-1/4} e_n(x / \sqrt{2\pi})$ olsun. $y = x / \sqrt{2\pi}$ değişken değişikliği, @prop:uncp-oscillator önermesindeki, özdeğerleri $2\pi(2n + 1)$ olan $-\frac{d^2}{dy^2} + 4\pi^2 y^2$ operatörünü $2\pi T$'ye dönüştürür, dolayısıyla şu elde edilir:
$$ -g_n'' + x^2 g_n = (2n + 1) \, g_n . $$ {#eq:sadj-oscillator-eigen}
Ölçekleme $L^2(\mathbb{R})$ üzerinde üniterdir, dolayısıyla $g_n$'ler bir tam ortonormal sistem oluşturur.

::: example ex:sadj-oscillator (Salınıcı)
$g_n$ fonksiyonları $\mathcal{S}(\mathbb{R})$'dedir ama $C_c^\infty(\mathbb{R})$'de değildir, dolayısıyla önce $D(\bar T)$'de olduklarını gösterelim. $\chi \in C_c^\infty(\mathbb{R})$, $[-1, 1]$ üzerinde $\chi = 1$ olan bir fonksiyon ve $\chi_R(x) = \chi(x / R)$ olsun. O zaman $\chi_R g_n \in C_c^\infty(\mathbb{R})$'dir, $L^2$'de $\chi_R g_n \to g_n$ olur ve baskın yakınsaklık gereğince $R \to \infty$ iken $L^2$'de $T(\chi_R g_n) = \chi_R \, T g_n - \frac{2}{R} \chi'(x / R) \, g_n' - \frac{1}{R^2} \chi''(x / R) \, g_n \to T g_n$ olur. Demek ki $g_n \in D(\bar T)$ ve $\bar T g_n = (2n + 1) g_n$'dir.

Şimdi $v \in D(T^*)$, $T^* v = \pm i v$ olan bir vektör olsun. $\bar T \subset T^*$ ve $T^* = (\bar T)^*$ olduğundan $\pm i \langle g_n, v \rangle = \langle g_n, T^* v \rangle = \langle \bar T g_n, v \rangle = (2n + 1) \langle g_n, v \rangle$ olur, dolayısıyla her $n$ için $\langle g_n, v \rangle = 0$'dır ve tamlık gereğince $v = 0$'dır. @cor:sadj-essential-criterion gereğince $T$ esasen öz-eşleniktir. $U v = (\langle g_n, v \rangle)_{n \ge 0}$ olsun ve $M$, $\ell^2$ üzerinde $2n + 1$ ile çarpma olsun. Aynı hesap $U \bar T u = M U u$ verir, dolayısıyla $\bar T \subset U^{-1} M U$'dur ve iki öz-eşlenik operatör @prop:sadj-maximal gereğince eşittir.
:::

Bu ispat $(0, 1)$ üzerindeki $A_c$ için geçerli değildir: $A_\theta$'nın özfonksiyonları uçlarda sıfır değildir, dolayısıyla $D(\bar A_c)$'de değildirler.

::: check chk:sadj-examples
1. $g(x) = \lfloor 1/x \rfloor$ için $L^2(0, 1)$ üzerindeki $M_g$'nin özdeğerleri ve spektrumu nedir?
2. $H^1(\mathbb{R})$ üzerindeki $P = -i \frac{d}{dx}$'in öz-eşlenik olduğunu, spektrumunun $\mathbb{R}$ olduğunu ve özdeğeri olmadığını göstermek için @eq:sadj-unitary-adjoint eşitliğini kullanın.
:::
