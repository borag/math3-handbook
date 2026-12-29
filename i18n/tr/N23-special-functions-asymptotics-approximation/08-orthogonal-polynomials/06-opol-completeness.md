---
title: Tamlık
source: content/N23-special-functions-asymptotics-approximation/08-orthogonal-polynomials/06-opol-completeness.md
source_hash: "e2936887"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$p_0, p_1, p_2, \dots$ polinomları $L^2(\mu)$ içinde bir ortonormal ailedir. Bu aile ne zaman tamdır, yani her $f \in L^2(\mu)$ ne zaman $\sum \langle p_n, f \rangle \, p_n$ serisinin toplamıdır? @thm:hilb-parseval gereğince polinomların yoğun olduğunu, @prop:hilb-perp-perp gereğince de bütün polinomlara yalnızca $g = 0$'ın ortogonal olduğunu göstermemiz gerekir.

## Sınırlı aralıklar

::: proposition prop:opol-complete-compact (Kompakt destek) {lean="none: Mathlib has no orthogonal polynomials of a measure"}
$\mu$'nün desteği kompaktsa polinomlar $L^2(\mu)$ içinde yoğundur.
:::

::: proof
Destek $[a, b]$'nin içinde olsun ve $g \in L^2(\mu)$, bütün $p$ polinomları için $\int p \, g \, d\mu = 0$'ı sağlasın. $\mu$ sonlu olduğundan $g$ integrallenebilirdir. $f$, $[a, b]$ üzerinde sürekli olsun. @thm:weierstrass-approximation gereğince $[a, b]$ üzerinde $f$'ye düzgün yakınsayan polinomlar vardır. Demek ki $\int f \, g \, d\mu = 0$'dır. $c \in \mathbb{R}$ olsun ve $f_\delta$, $(-\infty, c]$ üzerinde 1, $[c + \delta, \infty)$ üzerinde 0 ve arada doğrusal olsun. $\delta \to 0$ iken baskın yakınsaklık (@thm:mct-dominated) şunu verir:
$$ \int_{(-\infty, c]} g \, d\mu = 0 . $$
$\int_S g \, d\mu = 0$ olan $S$ Borel kümeleri bir Dynkin sistemi oluşturur (@def:salg-dynkin); $c = b$ durumu nedeniyle $\mathbb{R}$ bunlardan biridir. $(-\infty, c]$ yarı doğruları, Borel kümelerini üreten bir π-sistemi oluşturur. @thm:salg-pi-lambda gereğince bütün $S$ Borel kümeleri için $\int_S g \, d\mu = 0$'dır. $S$ olarak, $g$'nin gerçek ya da sanal kısmının pozitif ya da negatif olduğu kümeleri alırız. Demek ki @prop:lint-zero-ae gereğince hemen her yerde $g = 0$'dır.
:::

::: example ex:opol-step (Legendre polinomlarıyla bir basamak)
$L^2(-1, 1)$ içinde $x < 0$ için $f(x) = -1$ ve $x > 0$ için $f(x) = 1$ olsun. Serisi, $c_n = \frac{2n+1}{2} \int_{-1}^1 f \, P_n \, dx$ ile $\sum c_n P_n$'dir. Çift $n$ için bu 0'dır. $n$ tek sayı ise @eq:frob-legendre-selfadjoint içindeki $((1 - x^2) P_n')' = -n(n+1) P_n$ denklemini kullanır ve $[0, 1]$ üzerinde integral alırız:
$$ c_n = (2n + 1) \int_0^1 P_n \, dx = \frac{(2n+1) \, P_n'(0)}{n(n+1)} . $$ {#eq:opol-step}
Demek ki $L^2(-1, 1)$ içinde $f = \frac32 P_1 - \frac78 P_3 + \frac{11}{16} P_5 - \frac{75}{128} P_7 + \cdots$'dir. $1$, $2$, $3$ ve $4$ terimden sonraki hatanın normu $0.707$, $0.530$, $0.442$ ve $0.387$'dir. 11 terimden sonra, yani 21. dereceye kadar, $0.238$'dir. @prop:opol-complete-compact önermesinin söylediği gibi seri yakınsar, ama basamak onu yavaşlatır. Katsayılar yalnızca $n^{-1/2}$ gibi azalır.
:::

## Doğrunun tamamındaki ağırlıklar

Destek sınırlı değilse Weierstrass teoremi işe yaramaz. Stieltjes örneği bir uyarı verir: $g(x) = \sin(2\pi \ln x)$ fonksiyonu $L^2(w_0 \, dx)$ içinde 0 değildir. $\varepsilon = 0$ ve $\varepsilon = 1$ durumlarıyla @eq:opol-stieltjes-moments gereğince bütün polinomlara ortogonaldir. Demek ki polinomlar bu uzayda yoğun değildir. $x^{-\ln x}$ ağırlığı 0'a $x$'in her kuvvetinden hızlı yakınsar, ama bu yetmez. Üstel bir hız ise yeter.

::: theorem thm:opol-complete (Üstel azalan ağırlıklar için tamlık) {lean="none: Mathlib has no completeness theorem for polynomials on the line"}
$w \ge 0$, $\mathbb{R}$ üzerinde ölçülebilir bir fonksiyon olsun ve bir $c > 0$ için $\int e^{c|x|} \, w(x) \, dx < \infty$ olsun. O zaman polinomlar $L^2(\mathbb{R}, w \, dx)$ içinde yoğundur.
:::

::: proof
$|x|^n \le C_n e^{c|x|}$ olduğundan polinomlar $L^2(\mathbb{R}, w \, dx)$ içindedir. $g \in L^2(\mathbb{R}, w \, dx)$, bütün $p$ polinomları için $\int p \, g \, w \, dx = 0$'ı sağlasın. Hemen her yerde $g w = 0$ olduğunu gösteriyoruz.

*Holomorf bir fonksiyon.* $S = \{ z : |\operatorname{Im} z| < \frac c2 \}$ olsun. $z \in S$ için şöyle olsun:
$$ \Phi(z) = \int_{-\infty}^\infty e^{-ixz} \, g(x) \, w(x) \, dx . $$
$|e^{-ixz}| = e^{x \operatorname{Im} z} \le e^{c|x|/2}$'dir. Cauchy-Schwarz eşitsizliği (@thm:lsp-holder) gereğince
$$ \int e^{c|x|/2} \, |g| \, w \, dx \le \Big( \int |g|^2 \, w \, dx \Big)^{1/2} \Big( \int e^{c|x|} \, w \, dx \Big)^{1/2} < \infty . $$
Demek ki integrallenebilir tek bir fonksiyon, integrandı bütün $z \in S$ için sınırlar. @lem:gmfn-parameter lemmasını her yarı doğruya uygularız. $\Phi$ fonksiyonu $S$ içinde holomorftur ve
$$ \Phi^{(n)}(0) = \int_{-\infty}^\infty (-ix)^n \, g(x) \, w(x) \, dx = 0 \qquad (n \ge 0) . $$

*Son.* $\Phi$'nin 0'daki kuvvet serisi 0'dır. Demek ki 0 yakınında $\Phi = 0$'dır ve [[identity-theorem|özdeşlik teoremi]] (@thm:cif-identity) gereğince $S$ içinde $\Phi = 0$'dır. Gerçek $\xi$ için $\Phi(2\pi\xi)$ sayısı, $g w$'nin $\xi$'deki Fourier dönüşümüdür ve $g w \in L^1(\mathbb{R})$'dir. @cor:ftr-injective gereğince hemen her yerde $g w = 0$'dır. Demek ki $g$, $L^2(\mathbb{R}, w \, dx)$ içinde 0'dır ve @prop:hilb-perp-perp iddiayı verir.
:::

Teorem $e^{-x^2}$ ağırlığını kapsar, dolayısıyla Hermite fonksiyonlarının tam olduğuna ilişkin ikinci bir ispat verir (@thm:plch-hermite-basis). $\alpha > -1$ ile $(0, \infty)$ üzerindeki $x^\alpha e^{-x}$'i ve bütün $s \ge 1$'ler için $e^{-|x|^s}$'yi kapsar. Daha yavaş bir azalma için teoremin sonucu geçerli olmayabilir: @exr:opol-quarter bunu $(0, \infty)$ üzerindeki $e^{-x^{1/4}}$ için gösterir.

::: check chk:opol-completeness
1. $\mu$, $\sum m_k < \infty$ olmak üzere, $k = 1, 2, \dots$ için $\frac1k$'deki $m_k > 0$ nokta kütlelerinin bir toplamı olsun. Polinomlar $L^2(\mu)$ içinde yoğun mudur?
2. @thm:opol-complete ispatı, $(0, \infty)$ üzerindeki $w_0(x) = x^{-\ln x}$ için nerede geçerliliğini yitirir?
3. @eq:opol-step, $\sum \frac{2 c_n^2}{2n+1}$ toplamı için ne verir?
:::
