---
title: Hilbert'in yedinci problemi
source: content/T8-diophantine-approximation/05-gelfond-schneider/01-dgsc-opening.md
source_hash: "a1e49b11"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$2^{\sqrt2} = 2.66514\ldots$ sayısı cebirsel midir? $2^x$ fonksiyonu bütün kesirlerde cebirsel değerler alır. $x = p/q$ noktasında değer, $y^q - 2^p$ polinomunun bir köküdür. $\sqrt2$ noktası da cebirseldir ama $2^{\sqrt2}$ için akla hiçbir polinom gelmez. @fig:dgsc-power grafiği gösteriyor.

Hilbert 1900'de bu soruyu problemler listesine koydu. $\alpha$ cebirsel, $\beta$ da cebirsel ve irrasyonel ise $\alpha^\beta$ sayısının aşkın, ya da en azından irrasyonel olduğunun bir ispatını isteyen probleme **Hilbert'in yedinci problemi** (Hilbert's seventh problem) denir. Örnek olarak $2^{\sqrt2}$ ve $e^\pi$ sayılarını verdi [@hilbert1902b]. Anlatıldığına göre, 1920 dolaylarındaki bir dersinde bu problemi hâlâ Riemann hipotezinden daha zor sayıyordu [@reid1970]. Sıra farklı oldu: $2^{\sqrt2}$ 1930'da, genel durum 1934'te çözüldü.

## Teorem

Karmaşık üslü bir kuvvetin birçok değeri vardır. $\alpha \neq 0$ olsun. $\alpha^\beta$'nın bir değeri, $\lambda$ sayısı $e^\lambda = \alpha$ koşulunu sağlayan bir karmaşık sayı olmak üzere, bir $e^{\beta\lambda}$ sayısıdır. Böyle her $\lambda$, $\log\alpha$'nın bir değeridir ve bunların herhangi ikisi arasındaki fark $2\pi i$'nin bir katıdır. $\alpha > 0$ için, başka bir şey söylemedikçe, gerçek değeri $\log\alpha$ ile gösteririz.

::: theorem thm:dgsc-main (Gelfond-Schneider teoremi) {lean="none: not in Mathlib; the integral formulas and Siegel's lemma are there"}
$\alpha$ ve $\beta$, $\alpha \neq 0, 1$ ve $\beta \notin \mathbb{Q}$ olan cebirsel sayılar olsun. O zaman $\alpha^\beta$'nın her değeri aşkındır.
:::

Bu teoreme **Gelfond-Schneider teoremi** (Gelfond-Schneider theorem) denir. Bu durumların dışlanması gereklidir. $\alpha = 0$ için logaritma yoktur. $1^\beta = e^{\beta \cdot 0} = 1$ değeri cebirseldir ve rasyonel $\beta = p/q$ için $\alpha^\beta$'nın her $w$ değeri $w^q = \alpha^p$ eşitliğini sağlar. İspat, bölümün @sec:dgsc-proof kısmına kadar olan geri kalanını kaplar. İspat $\alpha$ ile değil, $\lambda$ logaritmasıyla çalışır ve yalnızca $\lambda \neq 0$ koşuluna ihtiyaç duyar.

::: proposition prop:dgsc-logarithms (Logaritmalı biçim) {lean="none: a restatement of a theorem that is not in Mathlib"}
@thm:dgsc-main aşağıdaki önermeye denktir. $\lambda \neq 0$, $e^\lambda$ sayısını cebirsel yapan bir karmaşık sayı, $\beta$ da rasyonel olmayan bir cebirsel sayı olsun. O zaman $e^{\beta\lambda}$ aşkındır.
:::

::: proof
Önermenin doğru olduğunu varsayalım ve $\alpha \neq 0, 1$ olsun. $\log\alpha$'nın her $\lambda$ değeri sıfırdan farklıdır, çünkü $e^0 = 1 \neq \alpha$. Bu yüzden $\alpha^\beta$'nın her $e^{\beta\lambda}$ değeri aşkındır.

Şimdi @thm:dgsc-main ifadesinin doğru olduğunu varsayalım ve $\lambda$ ile $\beta$ önermedeki gibi olsun. $e^\lambda \neq 1$ ise $e^{\beta\lambda}$, $\alpha = e^\lambda$ için $\alpha^\beta$'nın bir değeridir ve teorem uygulanır. $e^\lambda = 1$ ise bir $k \neq 0$ tam sayısı için $\lambda = 2\pi ik$ olur. $e^{\beta\pi i}$ sayısı $(-1)^\beta$'nın bir değeridir, dolayısıyla aşkındır. Şu eşitlik vardır:
$$ e^{\beta\lambda} = \bigl(e^{\beta\pi i}\bigr)^{2k} . $$
Bu sayı cebirsel olsaydı tersi de cebirsel olurdu ve $e^{\beta\pi i}$, cebirsel bir $c$ ile $x^{2\lvert k\rvert} - c$ polinomunun bir kökü olurdu. O hâlde cebirsel olurdu (@prop:aclo-qbar-closed), bu bir çelişkidir.
:::

Logaritmalı biçim bir durum fazla içerir. $0$ olmayan bir logaritma, örneğin $\lambda = 2\pi i$ alırsak taban $\alpha = 1$ olabilir. Demek ki $e^{2\pi i\sqrt2}$ aşkındır. Bu sayı $1^{\sqrt2}$'nin bir değeridir.

::: example ex:dgsc-first-values (Üç sayı)
$2^{\sqrt2}$ sayısı aşkındır; burada $\alpha = 2$ ve $\beta = \sqrt2$'dir. $\sqrt2^{\sqrt2} = 1.63252\ldots$ sayısı onun kareköküdür ve aynı nedenle aşkındır. $e^\pi$ için $\lambda = i\pi$ ve $\beta = -i$ alın. O zaman $e^\lambda = -1$ ve $\beta\lambda = \pi$ olur, dolayısıyla $e^\pi = 23.14069\ldots$ sayısı $(-1)^{-i}$'nin bir değeridir. $-i$ üssü cebirseldir ve rasyonel değildir, bu yüzden $e^\pi$ aşkındır.
:::

## Bölüm 4'teki integraller neden işe yaramaz

$2^{\sqrt2} = e^{\sqrt2\log2}$ yazın. Lindemann ve Weierstrass'ın teoremi cebirsel bir üs ister. Ama $\log2$ aşkındır, $\sqrt2\log2$ de öyledir (@cor:dlwt-functions). @pit:dlwt-exponent içinde söylendiği gibi, o teorem burada bir şey söylemez.

İspatı onarabilir miyiz? Hermite'in @eq:dliu-hermite-identity ile verilen integrali, bir polinomun üslerdeki $F(\alpha_k)$ değerlerini üretir. Bu değerler ancak üsler cebirsel ise cebirseldir. $\sqrt2\log2$ üssü için, bilinmeyen $\log2$ sayısına bağlı polinomlar elde ederdik ve cebirsel sayılar için olan hiçbir eşitsizlik onlara uygulanmaz.

Yeni fikir, bir sayıya değil iki fonksiyona bakmaktır. $\gamma = 2^{\sqrt2}$ sayısının cebirsel olduğunu varsayalım. O zaman $x$ ve $2^x$ fonksiyonları, $s$ ve $t$ tam sayı olmak üzere *bütün* $s + t\sqrt2$ noktalarında cebirsel değerler alır, çünkü $2^{s + t\sqrt2} = 2^s\gamma^t$. Bu yüzden $x$ ve $2^x$'in bir polinomu birçok noktada cebirsel değerler alır. Bunun fazla olduğunu gösteririz. Böyle bir fonksiyon, çok sayıda sıfırı varsa küçüktür ve sıfır olmayan bir cebirsel sayı fazla küçük olamaz. Bu fikrin iki biçimi vardır. Schneider, $s + t\beta$ noktalarında $x$ ve $\alpha^x$ fonksiyonlarını kullanır. Bunu gerçek sayılar için @sec:dgsc-real kısmında yaparız. Gelfond, tam sayılarda $\alpha^x$ ve $\alpha^{\beta x}$ fonksiyonlarını türevleriyle birlikte kullanır. @sec:dgsc-gelfond ve @sec:dgsc-proof kısımlarındaki bu ispat, teoremin tamamını verir.

Her iki ispat da cebirsel sayılar için bir alt sınıra ihtiyaç duyar. Gelfond'un ispatı ayrıca doğrusal denklemlerin küçük tam sayı çözümlerine ihtiyaç duyar.

::: check chk:dgsc-opening
1. Hangi sayılar $1^{\sqrt2}$'nin değerleridir ve bunların hangileri cebirseldir?
2. $(\sqrt3)^{1/\sqrt3}$ aşkın mıdır? Peki ya $8^{\log_23}$?
3. $i^{\sqrt[3]{2}}$, kuvvetin her değeri için aşkın mıdır?
:::
