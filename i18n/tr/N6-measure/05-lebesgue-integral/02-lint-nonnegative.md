---
title: Negatif olmayan fonksiyonlar
source: content/N6-measure/05-lebesgue-integral/02-lint-nonnegative.md
source_hash: "e344eaa4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$[0, 1]$ üzerinde $f(x) = x$ gibi bir fonksiyon sonsuz sayıda değer alır, bu yüzden basit değildir. Ama onun altında kalan birçok basit fonksiyon vardır ve bunların integralleri, $f$ grafiğinin altındaki alanın alt tahminleridir. @fig:lint-sup içinde bunlardan üçü alanı doldurmak için yükselir. $f$'nin integrali, bu alt tahminlerin en iyisidir.

::: figure fig:lint-sup {fig=n6-lint-sup width=0.8}
$[0, 3]$ üzerinde $f(x) = 1 + \sin(3x)/2 + x/4$ fonksiyonu ve onun altında kalan, @thm:mfn-simple-approx içindeki $\varphi_1 \le \varphi_2 \le \varphi_3$ merdivenleri; $n$ büyüdükçe daha koyu çizilmiştir. Her merdiven $f$'nin altındaki alanın daha çoğunu doldurur. İntegralleri yaklaşık $2.77$, $4.07$ ve $4.27$'dir, $f$'nin altındaki alan ise yaklaşık $4.44$'tür.
:::

## Tanım

::: definition def:lint-nonnegative (Negatif olmayan bir fonksiyonun integrali)
$(X, \mathcal{A}, \mu)$ bir ölçü uzayı ve $f : X \to [0, \infty]$ ölçülebilir olsun. $f$'nin **μ'ye göre integral**i (integral with respect to μ) şudur:
$$ \int f \, d\mu = \sup \Big\{ \int \varphi \, d\mu : \varphi \text{ basit}, \ 0 \le \varphi \le f \Big\} \in [0, \infty] . $$
:::

Ayrıca $\int_X f \, d\mu$ ya da $\int f(x) \, d\mu(x)$ yazarız. Lebesgue ölçüsü için $\int f \, dm$ ya da $\int f(x) \, dx$ yazarız. $f$ basitse supremuma, @prop:lint-well-defined önermesinin 3. maddesi gereğince $\varphi = f$ için ulaşılır, bu yüzden iki tanım uyuşur. İki kural hemen çıkar. $0 \le f \le g$ ise $f$'nin altındaki her basit $\varphi$ aynı zamanda $g$'nin de altındadır, dolayısıyla $\int f \, d\mu \le \int g \, d\mu$ olur. $c > 0$ sabiti için $cf$'nin altındaki basit fonksiyonlar, $\varphi \le f$ olan $c\varphi$ fonksiyonlarıdır, dolayısıyla $\int cf \, d\mu = c \int f \, d\mu$ olur.

Tanım bu hâliyle kullanması kolay değildir: supremum büyük bir aile üzerinden alınır. Sıradaki teorem, tek bir dizinin yeterli olduğunu söyler.

## Ana lemma

::: theorem thm:lint-simple-increasing (Artan basit fonksiyonlar integrale ulaşır)
$\varphi_n \ge 0$ olan $\varphi_1 \le \varphi_2 \le \dots$ basit fonksiyonlar olsun ve her $x \in X$ için $\varphi_n(x) \to f(x)$ olsun. O zaman
$$ \int \varphi_n \, d\mu \uparrow \int f \, d\mu . $$
:::

::: proof
$f$ fonksiyonu @thm:mfn-limits gereğince ölçülebilirdir. $\int \varphi_n$ integralleri artar ve en çok $\int f$ kadardır, bu yüzden $L \le \int f$ olan bir limitleri vardır.

Diğer yön için $0 \le \psi \le f$ olan basit bir $\psi$ ve bir $t \in (0, 1)$ sayısı seçin. $E_n = \{x : \varphi_n(x) \ge t \psi(x)\}$ olsun. Bu kümeler ölçülebilirdir ve $\varphi_n$ artan olduğu için $n$ ile birlikte büyürler. Birleşimleri $X$'tir. Gerçekten, $\psi(x) = 0$ ise $x \in E_1$ olur. $\psi(x) > 0$ ise $t \psi(x) < \psi(x) \le f(x)$ olur ve $\varphi_n(x) \to f(x)$ olduğundan yeterince büyük $n$ için $\varphi_n(x) \ge t \psi(x)$ olur.

$\varphi_n \ge t \psi \mathbf{1}_{E_n}$ olduğundan @prop:lint-well-defined önermesinin 2. ve 3. maddeleri şunu verir:
$$ \int \varphi_n \, d\mu \ge t \int \psi \mathbf{1}_{E_n} \, d\mu = t \, \nu(E_n) , $$
burada $\nu(E) = \int \psi \mathbf{1}_E \, d\mu$, @sec:lint-simple içindeki ölçüdür. $\nu$'nun sürekliliği (@thm:salg-continuity) gereğince $\nu(E_n) \to \nu(X) = \int \psi \, d\mu$ olur. Böylece $L \ge t \int \psi \, d\mu$ bulunur. $t \to 1$ için limit alın, sonra $\psi$ üzerinden supremum alın: $L \ge \int f \, d\mu$.
:::

$t < 1$ sayısı önemlidir. O olmadan $\{\varphi_n \ge \psi\}$ kümeleri $X$'e doğru büyümeyebilir: $\varphi_n = (1 - \frac1n) \mathbf{1}_{[0, 1]}$ ve $\psi = \mathbf{1}_{[0, 1]}$ için bu kümelerin her biri $[0, 1]$'i tamamen dışarıda bırakır.

@thm:mfn-simple-approx içindeki merdivenlerle teorem bir yöntem verir. $[0, 1]$ üzerinde $f(x) = x$ için $\varphi_n$ merdiveni, $0 \le k < 2^n$ olmak üzere $[k 2^{-n}, (k + 1) 2^{-n})$ üzerinde $k 2^{-n}$ değerini alır, dolayısıyla
$$ \int \varphi_n \, dm = \sum_{k=0}^{2^n - 1} \frac{k}{2^n} \cdot \frac{1}{2^n} = \frac{(2^n - 1) 2^n}{2 \cdot 4^n} = \frac{1 - 2^{-n}}{2} \to \frac12 . $$
Böylece N1'de olduğu gibi $\int_{[0, 1]} x \, dx = \frac12$ bulunur ve teoremin söylediği gibi toplamlar ona aşağıdan yaklaşır.

## Toplamsallık

@def:lint-nonnegative içindeki supremum, bir toplamın integralinin integrallerin toplamı olduğunu hemen göstermez. Ana lemma bunu gösterir.

::: theorem thm:lint-additive (Toplamsallık)
$f, g : X \to [0, \infty]$ ölçülebilir olsun. O zaman $\int (f + g) \, d\mu = \int f \, d\mu + \int g \, d\mu$ olur.
:::

::: proof
$\varphi_n$ ve $\psi_n$, $f$ ile $g$'nin @thm:mfn-simple-approx içindeki merdivenleri olsun. $\varphi_n + \psi_n$ basit fonksiyonları artar ve her noktada $f + g$'ye yakınsar. @thm:lint-simple-increasing teoremini üç kez ve @prop:lint-well-defined önermesinin 2. maddesini kullanarak şunu buluruz:
$$ \int (f + g) \, d\mu = \lim_n \int (\varphi_n + \psi_n) \, d\mu = \lim_n \int \varphi_n \, d\mu + \lim_n \int \psi_n \, d\mu = \int f \, d\mu + \int g \, d\mu . $$
:::

Tümevarımla, negatif olmayan sonlu sayıda ölçülebilir fonksiyonun toplamının integrali, integrallerinin toplamıdır. Bölüm 6, sonlu toplamlardan serilere ve merdivenlerden herhangi bir artan diziye geçer. Bu, monoton yakınsaklık teoremidir ve ispatı @thm:lint-simple-increasing ile başlar.

::: check chk:lint-nonnegative
1. $[0, 1]$ üzerinde $f(x) = 2x$ fonksiyonunun merdivenleri için $\int \varphi_n \, dm$ integralini ve limitini hesaplayın.
2. $f \ge 0$ ölçülebilir ve $\int f \, d\mu = 0$ olsun. $g$ de $0 \le g \le f$ olan ölçülebilir bir fonksiyon olsun. $\int g \, d\mu$ değerini bulun.
3. $\mathbb{R}$ üzerinde $\varphi_n = \mathbf{1}_{[0, n]}$ olsun. @thm:lint-simple-increasing teoremi $\int \mathbf{1}_{[0, \infty)} \, dm$ hakkında ne söyler?
:::
