---
title: "Sınırlı fonksiyonların tekil integralleri"
source: content/N13-harmonic-analysis/07-bmo/04-hbm-singular.md
source_hash: "dbe1d94d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$T$, çekirdeği $K$ ve sabitleri $A$ ve $\delta$ olan bir Calderón-Zygmund operatörü olsun (@def:hcz-operator). $f \in L^\infty(\mathbb{R}^n)$ için $\int K(x, y) f(y) \, dy$ integrali, @eq:hbm-sgn içinde $\operatorname{sgn}$ için gördüğümüz gibi, sonsuzda ıraksayabilir. Ama bir $K(x, y) - K(z, y)$ farkı, sonsuzda integrallenebilir olan $|y|^{-n-\delta}$ gibi azalır. Demek ki $Tf$'yi bir sabit farkıyla tanımlayabiliriz.

Merkezi $z$ olan bir $Q$ küpü için $Q^* = 2 \sqrt n \, Q$, merkezi $z$ ve kenarı $2 \sqrt n \, \ell(Q)$ olan kapalı küp olsun. $f \in L^\infty(\mathbb{R}^n)$ ve $x \in Q$ için şöyle olsun:
$$ F_Q(x) = T(f 1_{Q^*})(x) + \int_{\mathbb{R}^n \setminus Q^*} \big( K(x, y) - K(z, y) \big) f(y) \, dy . $$ {#eq:hbm-local}
Birinci terim hemen her yerde tanımlıdır, çünkü $f 1_{Q^*} \in L^2$'dir. $x \in Q$ ve $y \notin Q^*$ ise $|x - z| \le \frac12 \sqrt n \, \ell(Q) = \rho$ ve $|y - z| > 2 \rho$'dur. Demek ki @def:hcz-kernel tanımının 3. koşulu uygulanır ve @eq:hcz-kernel-hormander içindeki gibi
$$ \int_{\mathbb{R}^n \setminus Q^*} |K(x, y) - K(z, y)| \, dy \le A \rho^\delta \int_{|y - z| > 2 \rho} \frac{dy}{|y - z|^{n + \delta}} = \frac{n \omega_n}{2^\delta \delta} \, A . $$ {#eq:hbm-far-part}
Buradan @eq:hbm-local içindeki integral mutlak yakınsar.

::: theorem thm:hbm-singular (Sınırlı fonksiyonlar BMO'ya gider) {lean="none: new; Mathlib has no singular integrals and no BMO"}
$T$, sabitleri $A$ ve $\delta$ olan bir Calderón-Zygmund operatörü ve $f \in L^\infty(\mathbb{R}^n)$ olsun.

1. Öyle bir $Tf \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ fonksiyonu vardır ki her $Q$ küpü için $Tf - F_Q$ farkı $Q$ üzerinde hemen her yerde sabittir. Böyle iki fonksiyonun farkı bir sabittir.
2. $f$ bir $p < \infty$ için $L^p(\mathbb{R}^n)$'de de ise Bölüm 4'ün $Tf$ fonksiyonu 1. maddedeki özelliği taşır.
3. Yalnızca $n$ ve $\delta$'ya bağlı, şunu sağlayan bir $C$ vardır:
$$ \lVert Tf \rVert_{\mathrm{BMO}} \le C A \, \lVert f \rVert_\infty . $$ {#eq:hbm-singular}
:::

::: proof
*Madde 1.* $Q \subseteq R$, merkezleri $z$ ve $w$ olan küpler olsun. $F_R - F_Q$'nun $Q$ üzerinde hemen her yerde sabit olduğunu gösteririz. Her koordinatta $z$ ile $w$'nin farkı en çok $\frac12 (\ell(R) - \ell(Q))$'dur, dolayısıyla $Q^* \subseteq R^*$'dır. @prop:hcz-kernel-formula gereğince $T(f 1_{R^*}) - T(f 1_{Q^*})$, hemen her $x \in Q$'da, $K(x, y) f(y)$'nin $R^* \setminus Q^*$ üzerindeki integralidir. @eq:hbm-local içindeki integralleri çıkarırız ve $K(x, y)$ içeren bütün terimler birbirini götürür. Demek ki hemen her $x \in Q$ için
$$ F_R(x) - F_Q(x) = \int_{R^* \setminus Q^*} K(z, y) f(y) \, dy + \int_{\mathbb{R}^n \setminus R^*} \big( K(z, y) - K(w, y) \big) f(y) \, dy . $$ {#eq:hbm-constant}
Birinci integral @def:hcz-kernel tanımının 1. koşulu gereğince, ikincisi $R$ ve $z \in R$ için @eq:hbm-far-part gereğince sonludur. Sağ taraf $x$'e bağlı değildir.

Şimdi $Q_N = [-N, N]^n$ olsun ve $c_N$, $F_{Q_N} - F_{Q_1}$'in $Q_1$ üzerindeki sabit değeri olsun. $N < N'$ için $F_{Q_N} - c_N$ ve $F_{Q_{N'}} - c_{N'}$ fonksiyonlarının $Q_N$ üzerindeki farkı bir sabittir. $Q_1$ üzerinde ikisi de $F_{Q_1}$'dir, dolayısıyla $Q_N$ üzerinde hemen her yerde çakışırlar. Demek ki hep birlikte $\mathbb{R}^n$ üzerinde $Tf$'yi tanımlarlar. Her $Q$ küpü bir $Q_N$'nin içindedir. Orada $Tf - F_{Q_N}$ sabittir ve $F_{Q_N} - F_Q$, $Q$ üzerinde sabittir. $g$ bu özelliği taşıyan başka bir fonksiyonsa $Tf - g$ her $Q_N$ üzerinde sabittir, dolayısıyla sabittir. @eq:hbm-far-part gereğince $F_Q$, $Q$ üzerinde integrallenebilirdir, dolayısıyla $Tf \in L^1_{\mathrm{loc}}$'dur.

*Madde 2.* $f$'nin $f 1_{Q^*}$ ve $f - f 1_{Q^*}$ parçalarının ikisi de $L^p$'dedir. @prop:hcz-kernel-formula gereğince hemen her $x \in Q$ şunu sağlar:
$$ Tf(x) = T(f 1_{Q^*})(x) + \int_{\mathbb{R}^n \setminus Q^*} K(x, y) f(y) \, dy = F_Q(x) + \int_{\mathbb{R}^n \setminus Q^*} K(z, y) f(y) \, dy . $$
Hölder eşitsizliği gereğince son integral yakınsar, çünkü $|K(z, y)| \le A |y - z|^{-n}$, $Q^*$'ın tümleyeninin $L^{p'}$ uzayındadır. Bu integral $x$'e bağlı değildir.

*Madde 3.* Cauchy-Schwarz eşitsizliği ve $T$'nin $L^2$ üzerindeki sınırı gereğince $|T(f 1_{Q^*})|$'ın $Q$ üzerindeki ortalaması en çok $|Q|^{-1/2} A \, \lVert f \rVert_\infty |Q^*|^{1/2} = (2 \sqrt n)^{n/2} A \, \lVert f \rVert_\infty$'dur. @eq:hbm-far-part gereğince $F_Q$'nun ikinci parçası en çok $\frac{n \omega_n}{2^\delta \delta} A \lVert f \rVert_\infty$'dur. Demek ki $|F_Q|$'nun $Q$ üzerindeki ortalaması en çok $C A \lVert f \rVert_\infty$'dur. $Tf$ ile $F_Q$'nun $Q$ üzerindeki farkı bir sabit olduğundan @eq:hbm-any-constant, @eq:hbm-singular eşitsizliğini verir.
:::

BMO üzerine birçok ispatta bu iki parça vardır. Küpün yakınında $L^2$ üzerindeki sınırı kullanırız. Ondan uzakta çekirdek pürüzsüzdür ve bir sabit çıkarırız.

Kuruluş $f$'ye göre doğrusaldır, dolayısıyla $T$, $L^\infty$'dan BMO'nun sınıflarına doğrusal bir dönüşümdür. $T = H$, $f = \operatorname{sgn}$ ve $Q = [-r, r]$ için integraller hesaplanabilir ve $F_Q(x) = \frac2\pi \log |x| - \frac2\pi \log 2r$ bulunur. Demek ki $H \operatorname{sgn}$, @eq:hbm-sgn ile uyumlu olarak, $\frac2\pi \log |x|$'in sınıfıdır.

$|f| \le 1$ için @thm:hbm-john-nirenberg, bir $Q$ küpünün $|Tf - (Tf)_Q| > \alpha$ olan payını $C e^{-c \alpha / A}$ ile sınırlar; burada $c$, $C > 0$ yalnızca $n$ ve $\delta$'ya bağlıdır. $T = H$ için bu, ispatı başka olan @cor:hht-exponential sonucuna yakındır. Her $f \in \mathrm{BMO}$, sınırlı bir fonksiyon ile sınırlı fonksiyonların Riesz dönüşümlerinin toplamıdır [@feffermanstein1972].

::: check chk:hbm-singular
1. $Tf$ bir integralle verilmediği hâlde $T(f 1_{Q^*})$ neden tanımlıdır?
2. İspat @def:hcz-kernel tanımının 3. koşulunu nerede, 1. koşulunu nerede kullanır?
3. $1$ sabitinin Hilbert dönüşümünün sınıfı olan $H1$'i bulun.
:::
