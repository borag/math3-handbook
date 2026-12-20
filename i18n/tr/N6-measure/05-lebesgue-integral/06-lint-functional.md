---
title: Kümeler üzerinde integraller ve değişken değiştirme
source: content/N6-measure/05-lebesgue-integral/06-lint-functional.md
source_hash: "c52f1124"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda uzayın bir parçası üzerinde integral alırız ve bir integrali bir dönüşüm boyunca taşırız. Son sonuç, integrallenebilir bir fonksiyonun, ölçüsü küçük olan her küme üzerindeki integralinin küçük olduğunu gösterir.

## Bir küme üzerinde integral

::: definition def:lint-set-integral (Küme üzerinde integral)
$A$ ölçülebilir bir küme olsun. Ölçülebilir bir $f \ge 0$ için ve integrallenebilir bir $f$ için,
$$ \int_A f \, d\mu = \int_X f \mathbf{1}_A \, d\mu . $$
:::

$f \ge 0$ için $A \mapsto \int_A f \, d\mu$ dönüşümü, @thm:lint-additive gereğince ayrık kümeler üzerinde toplamsaldır, çünkü $f \mathbf{1}_{A \cup B} = f \mathbf{1}_A + f \mathbf{1}_B$. Bölüm 6, bunun bir ölçü olduğunu gösterir. Basit bir $f$ için bu, @sec:lint-simple içindeki $\nu$ ölçüsüdür. $[a, b]$ üzerindeki $f$ için, @thm:lint-riemann içindeki gibi $\int_a^b f(x) \, dx$ yazarız.

## Görüntü ölçüleri

@def:mfn-image içindeki $T_*\mu$ görüntü ölçüsü, $\mu$'nün kütlesini $T$ boyunca taşır. $g$'nin $T_*\mu$'ye göre integralini almak için $g \circ T$'nin $\mu$'ye göre integralini alabiliriz.

::: proposition prop:lint-translation (Değişken değiştirme)
1. $T : X \to Y$ ölçülebilir ve $g : Y \to [0, \infty]$ ölçülebilir olsun. O zaman $\int_Y g \, d(T_*\mu) = \int_X g \circ T \, d\mu$ olur. Aynısı, $T_*\mu$'ye göre integrallenebilir her $g$ için de geçerlidir ve bu durumda $g \circ T$, $\mu$'ye göre integrallenebilirdir.
2. $\mathbb{R}^n$ üzerinde integrallenebilir bir $f$ ve $y \in \mathbb{R}^n$ için $\int f(x + y) \, dx = \int f(x) \, dx$.
3. $\mathbb{R}^n$ üzerinde integrallenebilir bir $f$ ve $r \ne 0$ için $\int f(rx) \, dx = |r|^{-n} \int f(x) \, dx$.
:::

::: proof
1. $g = \mathbf{1}_B$ için iki taraf da $\mu(T^{-1}(B)) = T_*\mu(B)$ değerindedir, çünkü $\mathbf{1}_B \circ T = \mathbf{1}_{T^{-1}(B)}$. Basit $g \ge 0$ için iki taraf da $g$'ye göre doğrusaldır (@prop:lint-well-defined), bu yüzden basit $g$ için eşittirler. Ölçülebilir $g \ge 0$ için $\varphi_n \uparrow g$ merdivenlerini alın (@thm:mfn-simple-approx). O zaman $\varphi_n \circ T$ basittir ve $g \circ T$'ye artarak yakınsar. @thm:lint-simple-increasing iki tarafta da aynı limiti verir. İntegrallenebilir bir $g$ için bunu $|g|$, $g^+$ ve $g^-$ üzerine uygulayın ve $(g \circ T)^+ = g^+ \circ T$ olduğuna dikkat edin.
2. $T(x) = x + y$ olsun. O zaman @prop:omeas-dilation gereğince $T_*m(E) = m(E - y) = m(E)$, yani $T_*m = m$. Madde 1, $\int f \circ T \, dm = \int f \, d(T_*m) = \int f \, dm$ eşitliğini verir.
3. $T(x) = rx$ olsun. O zaman $T_*m(E) = m(r^{-1}E) = |r|^{-n} m(E)$, yani $T_*m = |r|^{-n} m$. Sabit bir $c > 0$ için $\int f \, d(cm) = c \int f \, dm$ eşitliği önce gösterge fonksiyonları için, sonra basit fonksiyonlar için, sonra merdivenlerle gösterilir. Madde 1 ispatı tamamlar.
:::

Örneğin $\int_0^1 \sqrt{2x} \, dx = \frac12 \int_0^2 \sqrt{u} \, du$ eşitliği, madde 3'te $r = 2$ ve $f = \sqrt{u} \, \mathbf{1}_{[0, 2]}(u)$ alınarak bulunur. İki taraf da $\frac{\sqrt{2}\cdot 2}{3}$ değerindedir. Olasılık teorisinde madde 1, dağılımı $\mu_X$ olan bir $X$ rastgele değişkeni için $\mathbb{E}[g(X)] = \int g \, d\mu_X$ kuralıdır.

## Mutlak süreklilik

İntegrallenebilir bir fonksiyon büyük olabilir, ama yalnızca ölçüsü küçük bir küme üzerinde. @fig:lint-absolute-continuity bunu, $(0, 1]$ üzerinde sınırlı olmayan $f(x) = x^{-1/2}$ için gösterir. Bu fonksiyonun $(0, \delta)$ üzerindeki integrali şudur:
$$ \int_0^\delta x^{-1/2} \, dx = 2 \sqrt{\delta} , $$
ve bu değer $\delta$ ile birlikte $0$'a yakınsar. Aynısı her integrallenebilir fonksiyon için geçerlidir.

::: figure fig:lint-absolute-continuity {fig=n6-lint-absolute-continuity width=0.8}
$(0, 0.2]$ üzerinde çizilmiş ve $8$ yüksekliğinde kesilmiş $x^{-1/2}$ fonksiyonu. $(0, \delta)$ üzerindeki alan, $\delta = 0.04$ ve $\delta = 0.01$ için taranmıştır. Fonksiyon $0$ yakınında sınırlı değildir, ama alanlar $0.4$ ve $0.2$'dir ve $\delta$ ile birlikte $0$'a yakınsar.
:::

::: theorem thm:lint-absolute-continuity (İntegralin mutlak sürekliliği)
$f$ integrallenebilir olsun. Her $\varepsilon > 0$ için, $\mu(A) < \delta$ olan her ölçülebilir $A$ kümesinde $\int_A |f| \, d\mu < \varepsilon$ olacak biçimde bir $\delta > 0$ vardır.
:::

::: proof
@def:lint-nonnegative gereğince $0 \le \varphi \le |f|$ ve $\int \varphi \, d\mu > \int |f| \, d\mu - \varepsilon/2$ olan basit bir $\varphi$ vardır. O zaman $\int (|f| - \varphi) \, d\mu < \varepsilon/2$ olur, çünkü @thm:lint-additive gereğince $\int |f| = \int (|f| - \varphi) + \int \varphi$. Basit bir fonksiyon sonlu sayıda değer alır, bu yüzden bir $M > 0$ için $\varphi \le M$ olur. $\delta = \varepsilon / (2M)$ olsun. $\mu(A) < \delta$ ise
$$ \int_A |f| \, d\mu = \int_A (|f| - \varphi) \, d\mu + \int_A \varphi \, d\mu < \frac{\varepsilon}{2} + M \mu(A) < \varepsilon . $$
:::

Bu özelliğe **integralin mutlak sürekliliği** (absolute continuity of the integral) denir. İspat, $|f|$'yi sınırlı bir parçaya ve integrali küçük olan bir parçaya ayırır. Bu özellik, integrallenebilir $f$ için $F(x) = \int_a^x f(t) \, dt$ fonksiyonunun sürekli olduğunun hızlı bir ispatını verir, çünkü $|F(y) - F(x)| \le \int_x^y |f| \, dt$ ve $m([x, y]) = y - x$.

::: check chk:lint-functional
1. $\int_{\mathbb{R}} e^{-|x|} \, dx = 2$ eşitliğinden $\int_{\mathbb{R}} e^{-|x - 5|} \, dx$ değerini hesaplayın.
2. Lebesgue ölçüsüyle $[0, 1]$ üzerinde $T(x) = x^2$ olsun. $\int_{[0, 1]} y \, d(T_*m)(y)$ kaçtır?
3. $(0, 1]$ üzerinde $f = x^{-1/2}$ ve $\varepsilon = 0.1$ için @thm:lint-absolute-continuity içindeki $\delta$'yı verin.
:::
