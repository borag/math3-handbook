---
title: "Kap çarpımı"
source: content/G5-algebraic-topology/11-poincare-duality/04-pdual-cap.md
source_hash: "cf648ff2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kup çarpımı iki kozinciri çarpar. Kap çarpımı ise bir kozincirin bir zincir üzerinde etki etmesini sağlar ve zincirin boyutunu düşürür. Temel sınıfla kap çarpımını almak, dualite teoreminin dönüşümüdür.

## Tanım

Kısım 10.2'deki gibi, bir $\sigma \colon \Delta^n \to X$ tekil simpleksinin ön $p$-yüzü için $\sigma | [v_0, \ldots, v_p]$, arka $(n - p)$-yüzü için $\sigma | [v_p, \ldots, v_n]$ yazıyoruz.

::: definition def:pdual-cap (Kap çarpımı) {lean="none: the definition uses singular cochains, which Mathlib does not have"}
$\varphi \in C^p(X; R)$ olsun ve $\sigma$, $n \ge p$ olmak üzere bir tekil $n$-simpleks olsun. $\varphi$ ile $\sigma$'nın **kap çarpımı** (cap product) şu zincirdir:
$$ \varphi \frown \sigma = \varphi(\sigma | [v_0, \ldots, v_p]) \, \sigma | [v_p, \ldots, v_n] \in C_{n-p}(X; R) . $$ {#eq:pdual-cap}
Doğrusal olarak bir $C^p(X; R) \times C_n(X; R) \to C_{n-p}(X; R)$ dönüşümüne genişler.
:::

Kozincir ön yüzü okur ve geriye arka yüz kalır (@fig:pdual-cap). $p = 0$ için kozincir noktalar üzerinde bir fonksiyondur ve $\varphi \frown \sigma = \varphi(\sigma(v_0)) \, \sigma$'dır. $p = n$ için sonuç son köşenin bir katıdır ve katsayıların toplamı olan $\varepsilon \colon C_0(X; R) \to R$ genişletme dönüşümü şunu verir:
$$ \varepsilon(\varphi \frown \sigma) = \varphi(\sigma) . $$ {#eq:pdual-cap-top}

::: figure fig:pdual-cap {fig=g5-pdual-cap width=0.8}
Bir $\varphi$ $1$-kozinciri ile bir $\sigma$ $2$-simpleksinin kap çarpımı. Kozincir $[v_0, v_1]$ ön ayrıtını okur. Sonuç, $\varphi(\sigma | [v_0, v_1])$ katsayısıyla $[v_1, v_2]$ arka ayrıtıdır.
:::

## Sınır formülü

::: proposition prop:pdual-cap-boundary (Bir kap çarpımının sınırı) {lean="none: the statement uses the cap product, which this library has not defined yet"}
$\varphi \in C^p(X; R)$ ve $\sigma \in C_n(X; R)$ için
$$ \partial (\varphi \frown \sigma) = (-1)^p \left( \varphi \frown \partial \sigma - \delta \varphi \frown \sigma \right) . $$ {#eq:pdual-cap-boundary}
:::

::: proof
Bir $\sigma$ simpleksi almak yeter. $\sigma | [v_i, \ldots, v_j]$ için $[i, \ldots, j]$ yazın ve atlanan bir köşeyi şapkayla gösterin. $\sigma$'nın $v_i$'siz yüzünün ön $p$-yüzü, $i \le p$ ise $[0, \ldots, \hat{i}, \ldots, p+1]$, $i > p$ ise $[0, \ldots, p]$'dir. Demek ki
$$ \varphi \frown \partial \sigma = \sum_{i=0}^{p} (-1)^i \varphi([0, \ldots, \hat{i}, \ldots, p+1]) \, [p+1, \ldots, n] + \sum_{i=p+1}^{n} (-1)^i \varphi([0, \ldots, p]) \, [p, \ldots, \hat{i}, \ldots, n] . $$
Ayrıca $\delta \varphi \frown \sigma = \sum_{i=0}^{p+1} (-1)^i \varphi([0, \ldots, \hat{i}, \ldots, p+1]) \, [p+1, \ldots, n]$'dir. Farkta $i \le p$ terimleri birbirini götürür. $- \delta \varphi \frown \sigma$'nın $i = p + 1$ terimi $(-1)^p \varphi([0, \ldots, p]) \, [p+1, \ldots, n]$, yani ikinci toplamın eksik olan $i = p$ terimidir. Demek ki
$$ \varphi \frown \partial \sigma - \delta \varphi \frown \sigma = \sum_{i=p}^{n} (-1)^i \varphi([0, \ldots, p]) \, [p, \ldots, \hat{i}, \ldots, n] = (-1)^p \, \partial(\varphi \frown \sigma) . $$
:::

$\varphi$ bir koçevrim olsun. $\sigma$ bir çevrim ise @eq:pdual-cap-boundary, $\varphi \frown \sigma$'nın bir çevrim olduğunu gösterir. $\sigma = \partial \tau$ ise $\varphi \frown \sigma = (-1)^p \partial(\varphi \frown \tau)$ bir sınırdır. $\sigma$ bir çevrim ve $\psi$ bir $(p-1)$-kozincir ise $\delta \psi \frown \sigma = (-1)^p \partial(\psi \frown \sigma)$ bir sınırdır. Demek ki sınıfların kap çarpımı iyi tanımlıdır:
$$ H^p(X; R) \times H_n(X; R) \to H_{n-p}(X; R) , \qquad [\varphi] \frown [\sigma] = [\varphi \frown \sigma] . $$
Bu çarpım $R$ üzerinde çift doğrusaldır.

İki bağıl biçim vardır. $\sigma$, $A \subseteq X$'te ise $\varphi \frown \sigma$ da öyledir. Demek ki kap çarpımı $C_\bullet(X, A)$'ya geçer ve $H^p(X; R) \times H_n(X, A; R) \to H_{n-p}(X, A; R)$ çarpımını verir. $\varphi$, $A$'nın zincirleri üzerinde $0$ ise, $A$'daki $\sigma$ için $\varphi \frown \sigma = 0$'dır, çünkü $\sigma$'nın ön yüzü $A$'dadır. Bu, şunu verir:
$$ H^p(X, A; R) \times H_n(X, A; R) \to H_{n-p}(X; R) . $$ {#eq:pdual-cap-relative}
Dualitenin kullandığı biçim, kompakt bir $K$ kümesi için $A = M \setminus K$ ile, ikincisidir.

## Doğallık ve kup çarpımı

::: proposition prop:pdual-cap-cup (Doğallık ve kup çarpımı) {lean="none: the statement uses the cap product, which this library has not defined yet"}
$f \colon X \to Y$ bir dönüşüm, $\varphi \in C^p(Y; R)$, $\psi \in C^q(X; R)$ ve $\sigma \in C_n(X; R)$ olsun.

1. *Doğallık.* $f_\sharp(f^\sharp \varphi \frown \sigma) = \varphi \frown f_\sharp \sigma$'dır. Demek ki sınıflar için $f_*(f^* a \frown x) = a \frown f_* x$'tir ve aynısı iki bağıl biçimde de çiftlerin dönüşümleri için geçerlidir.
2. *Değerlendirme.* $\varphi \in C^p(X; R)$ ve $\psi \in C^{n-p}(X; R)$ için $\psi(\varphi \frown \sigma) = (\varphi \smile \psi)(\sigma)$'dır. Sınıflar için, $\langle b, y \rangle$ $b$'nin $y$ üzerindeki değeri olmak üzere, $\langle b, a \frown x \rangle = \langle a \smile b, x \rangle$'tir.
3. *Çarpımlar.* $\varphi \in C^p(X; R)$ ve $\psi \in C^q(X; R)$ için $(\varphi \smile \psi) \frown \sigma = \psi \frown (\varphi \frown \sigma)$ ve $1 \frown \sigma = \sigma$'dır.
:::

::: proof
1. Bir $\sigma$ simpleksi için $(f \circ \sigma) | [v_0, \ldots, v_p] = f \circ (\sigma | [v_0, \ldots, v_p])$'dir ve arka yüz için de aynısı geçerlidir. Demek ki iki taraf da $\varphi(f \circ \sigma | [v_0, \ldots, v_p]) \, f \circ \sigma | [v_p, \ldots, v_n]$'dir.
2. @eq:pdual-cap ve @eq:cup-cup gereğince iki taraf da $\varphi(\sigma | [v_0, \ldots, v_p]) \, \psi(\sigma | [v_p, \ldots, v_n])$'dir.
3. İki taraf da $\varphi(\sigma | [v_0, \ldots, v_p]) \, \psi(\sigma | [v_p, \ldots, v_{p+q}]) \, \sigma | [v_{p+q}, \ldots, v_n]$'dir. Birim eleman için, $1$ kozincirinin $v_0$ köşesi üzerindeki değeri $1$'dir.
:::

Madde 3, $x \cdot a = a \frown x$ ile, $H_\bullet(X; R)$'yi $H^\bullet(X; R)$ halkası üzerinde bir sağ modül yapar, çünkü o zaman $(x \cdot a) \cdot b = x \cdot (a \smile b)$'dir. Madde 2, Kısım 11.6'da dualiteyi kup çarpımı hakkında bir ifadeye dönüştürecektir.

Bu kitap, [@hatcher2002, Kısım 3.3] içindeki gibi, kozinciri sola koyar ve ona ön yüzü okutur. Bazı kitaplar kozincire onun yerine arka yüzü okutur. O zaman madde 2, içeriği aynı kalarak, $\langle \alpha \smile \beta, \mu \rangle = \langle \alpha, \beta \frown \mu \rangle$ biçimini alır.

## Simit

$T$ simidinin, $[T] = [\sigma - \tau]$ olan, @prop:cup-torus önermesindeki Delta kompleksini alın. Ön ve arka ayrıtlar $\sigma$ için $a$ ve $b$, $\tau$ için $b$ ve $a$'dır. $\alpha$'nın $a^* + c^*$ koçevrimi için
$$ (a^* + c^*) \frown \sigma = 1 \cdot b , \qquad (a^* + c^*) \frown \tau = 0 \cdot a , $$
dolayısıyla $\alpha \frown [T] = [b]$'dir. Aynı biçimde $\beta = [b^* + c^*]$ için $\beta \frown [T] = - [a]$'dır. $a^* + c^*$ koçevrimi, @fig:cup-torus-delta içindeki düşey $A'$ eğrisiyle kesişmeleri sayar ve $A'$, $b$'ye paralel olduğundan, onun $[T]$ ile kap çarpımını almak o eğrinin sınıfını verir. $H^2(T)$'nin $\gamma = [\sigma^*]$ üreteci için $\sigma^* \frown (\sigma - \tau)$, $v$ köşesidir, dolayısıyla $\gamma \frown [T]$ bir noktanın sınıfıdır. Bütün derecelerde $a \mapsto a \frown [T]$ bir $H^k(T) \to H_{2-k}(T)$ izomorfizmasıdır.

::: check chk:pdual-cap
1. Bir $\varphi$ $2$-kozinciri ve $\sigma = [v_0, v_1, v_2, v_3]$ $3$-simpleksi için $\varphi \frown \sigma$'yı hesaplayın.
2. $\varphi$ bir $0$-kozincir ve $\sigma = [v_0, v_1]$ bir $1$-simpleks olsun. @eq:pdual-cap-boundary formülünün iki tarafını hesaplayın ve aynı olduklarını kontrol edin.
3. Simit üzerinde $(\alpha \smile \beta) \frown [T]$'yi iki yoldan bulun: @prop:pdual-cap-cup önermesinin 3. maddesiyle ve @eq:cup-torus ile.
:::
