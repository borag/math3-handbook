---
title: "Operatörler"
source: content/N13-harmonic-analysis/10-oscillatory-integrals/08-hos-operators.md
source_hash: "6521ce6b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki değişkende bir faz

$W \subseteq \mathbb{R}^n \times \mathbb{R}^n$ açık, $\varphi \colon W \to \mathbb{R}$ pürüzsüz ve $a \in C_c^\infty(W)$ olsun. $\lambda > 0$ için $T_\lambda f$ şöyle tanımlansın:
$$ T_\lambda f(x) = \int_{\mathbb{R}^n} e^{i\lambda\varphi(x, y)} \, a(x, y) \, f(y) \, dy . $$
Çekirdek sınırlıdır ve kompakt desteklidir, dolayısıyla $T_\lambda$, $L^2(\mathbb{R}^n)$ üzerinde sınırlıdır. Faz, farklı $y$'ler için $x$ ile farklı biçimde değişiyorsa normu küçültür. Bunu $M(x, y)$ *karışık Hesse matrisi* ölçer. Bu, elemanları $\frac{\partial^2 \varphi}{\partial x_j \, \partial y_k}(x, y)$ olan $n \times n$ matristir.

Model, $M = -1$ olan $\varphi(x, y) = -x \cdot y$'dir. Genlik olmadan $T_\lambda f(x) = \hat f(\frac{\lambda x}{2\pi})$'dir ve Plancherel teoremi $\lVert T_\lambda f \rVert_2 = (\frac{2\pi}{\lambda})^{n/2} \lVert f \rVert_2$ verir. $\varphi(x, y) = g(x) + h(y)$ ise $M = 0$'dır. O zaman $e^{i\lambda g}$ ve $e^{i\lambda h}$, $L^2$ normlarını değiştirmez ve azalma yoktur.

::: theorem thm:hos-hormander (Karışık Hesse matrisli operatörler) {lean="none: new; Mathlib has no oscillatory integral operators"}
$M(x, y)$ bütün $(x, y) \in \operatorname{supp} a$ için tersinir olsun. O zaman öyle bir $C$ sabiti vardır ki
$$ \lVert T_\lambda f \rVert_2 \le C \lambda^{-n/2} \, \lVert f \rVert_2 \qquad (f \in L^2(\mathbb{R}^n), \ \lambda > 0) . $$ {#eq:hos-hormander}
:::

Çekirdeğin modülü hiçbir azalma vermez, dolayısıyla $T_\lambda$ için Schur testi yardımcı olmaz. Testi $T_\lambda^* T_\lambda$'ya uygularız. Bu operatörün çekirdeği $x$ üzerinden, fazı $\varphi(x, y) - \varphi(x, y')$ olan bir integraldir ve $y \ne y'$ ise bu fazın kritik noktası yoktur. Bu, $TT^*$ yönteminin bir biçimidir.

::: proof
*Küçük bir destek.* $(x_0, y_0) \in \operatorname{supp} a$, $M_0 = M(x_0, y_0)$ ve $c = \frac{1}{2 \lVert M_0^{-1} \rVert}$ olsun. $X \times Y \subseteq W$ olan ve $X \times Y$ üzerinde $\lVert M(x, y) - M_0 \rVert \le c$ olan açık $X \ni x_0$ ve $Y \ni y_0$ yuvarları vardır. $x \in X$ ve $y, y' \in Y$ için $y'$'den $y$'ye giden doğru parçası boyunca integral alırız:
$$ \nabla_x \varphi(x, y) - \nabla_x \varphi(x, y') = \int_0^1 M(x, y' + t(y - y')) \, (y - y') \, dt . $$
Bütün $w$'ler için $|M_0 w| \ge 2c |w|$ olduğundan bu şunu verir:
$$ |\nabla_x \varphi(x, y) - \nabla_x \varphi(x, y')| \ge 2c |y - y'| - c |y - y'| = c \, |y - y'| . $$ {#eq:hos-gradient-gap}
Şimdi $\operatorname{supp} a \subset X \times Y$ olduğunu varsayalım. Fubini teoremi gereğince
$$ \lVert T_\lambda f \rVert_2^2 = \iint k(y, y') \, f(y) \, \overline{f(y')} \, dy \, dy' , \qquad k(y, y') = \int e^{i\lambda(\varphi(x, y) - \varphi(x, y'))} \, a(x, y) \, \overline{a(x, y')} \, dx . $$

*$k$ çekirdeği.* $y$ ve $y'$, $\operatorname{supp} a$'nın $Y$'ye izdüşümünde olmak üzere $r = |y - y'| > 0$ olsun. $k(y, y')$ integralinin fazı $\frac1r (\varphi(x, y) - \varphi(x, y'))$, parametresi $\lambda r$'dir. @eq:hos-gradient-gap gereğince bu fazın $x$'e göre gradyanı en az $c$'dir. $y$ değişkeninde ortalama değer teoremi gereğince, $x$'e göre her türevi $y$ ve $y'$'ye bağlı olmayan bir sayı sınırlar. Demek ki $0$ ve $n + 1$ mertebeleriyle ve düzgün sabitlerle @thm:hos-nonstationary, $|k(y, y')| \le C \, (1 + \lambda |y - y'|)^{-n-1}$ verir. Öteki bütün $y \ne y'$ için $k(y, y') = 0$'dır. Sağ tarafın $y$ üzerinden ya da $y'$ üzerinden integrali $C\lambda^{-n} \int (1 + |z|)^{-n-1} \, dz$'dir. Schur testi ($p = q = 1$ ile @prop:bop-schur) gereğince çekirdeği $|k|$ olan operatörün $L^2$ üzerindeki normu en çok $C\lambda^{-n}$'dir. Demek ki $\lVert T_\lambda f \rVert_2^2 \le C\lambda^{-n} \lVert f \rVert_2^2$'dir.

*Genel durum.* $X \times Y$ kümelerinden sonlu sayıda küme, kompakt $\operatorname{supp} a$ kümesini örter. @eq:hos-partition ile $a$'yı, destekleri bu kümelerin içinde olan genliklerin bir toplamı olarak yazarız. $T_\lambda$'nın normu en çok parçaların normlarının toplamıdır.
:::

::: corollary cor:hos-hormander-lp ($L^p$'den $L^{p'}$'ye) {lean="none: new; Mathlib has no oscillatory integral operators"}
@thm:hos-hormander içinde $1 \le p \le 2$ ve $\frac1p + \frac{1}{p'} = 1$ olsun. O zaman bütün $f \in L^p(\mathbb{R}^n)$ için $\lVert T_\lambda f \rVert_{p'} \le C \lambda^{-n/p'} \, \lVert f \rVert_p$'dir.
:::

::: proof
$p = 2$ için bu, teoremdir. $p = 1$ için $|T_\lambda f(x)| \le \lVert a \rVert_\infty \lVert f \rVert_1$'dir. $1 < p < 2$ için $\frac{1}{p'} = \frac\theta2$ ile @thm:hip-riesz-thorin teoremini kullanırız. Sabit en çok $C\lambda^{-n\theta/2} = C\lambda^{-n/p'}$'dür.
:::

::: check chk:hos-operators
1. $n = 1$ için $\varphi(x, y) = (x - y)^2$'nin ve $\varphi(x, y) = (x + y)^3$'ün karışık Hesse matrislerini bulun. @thm:hos-hormander nerede uygulanabilir?
2. İspat fazı neden $|y - y'|$ ile böler?
3. $a(x_0, y_0) \ne 0$ olsun; $|y - y_0| \le \frac\varepsilon\lambda$ için $f(y) = e^{-i\lambda\varphi(x_0, y)}$ ve öteki $y$'ler için $f(y) = 0$ olsun. $\lambda^{-n/2}$ mertebesinin en iyisi olduğunu göstermek için $f$'yi kullanın.
:::
