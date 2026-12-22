---
title: Birinci mertebeden doğrusal denklemler
source: content/N1-calculus/17-differential-equations/04-ode-linear.md
source_hash: "8f4f85b8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$p$ ve $q$, bir $I$ aralığında tanımlı fonksiyonlar olmak üzere
$$ y' + p(x)\, y = q(x) , $$ {#eq:ode-linear}
biçimindeki bir denkleme birinci mertebeden bir **doğrusal diferansiyel denklem** (linear differential equation) denir. Denklem doğrusaldır, çünkü $y$ ve $y'$ yalnızca birinci kuvvetten yer alır ve birbiriyle çarpılmaz. $q = 0$ ise denklem homojendir. $y' = ky$ ve $y' = y - x$ denklemleri doğrusaldır; $y' = y^2$ doğrusal değildir.

@thm:exp-ode-unique teoreminin ispatında $y' - ky$ ifadesi $e^{-kx}$ ile çarpıldı ve bir türev bulundu. Aynı yöntem burada da işe yarar. $P$, $p$'nin bir ters türevi olsun. Çarpım kuralı ve zincir kuralı ile
$$ \big( e^{P(x)} y \big)' = e^{P(x)} \big( y' + p(x) y \big) . $$
Yani @eq:ode-linear denkleminin sol tarafı $e^{P(x)}$ ile çarpıldığında $e^{P} y$ ifadesinin türevi olur. $e^{P(x)}$ çarpanı bir **integrasyon çarpanı**dır (integrating factor).

::: theorem thm:linear-first-order (Birinci mertebeden doğrusal denklemler)
$p$ ve $q$, bir $I$ aralığında sürekli olsun, $x_0 \in I$ ve $y_0 \in \mathbb{R}$ olsun ve $P(x) = \int_{x_0}^x p(t)\,dt$ olsun. $y' + p(x)y = q(x)$, $y(x_0) = y_0$ probleminin $I$ üzerinde tek bir çözümü vardır ve bu çözüm şudur:
$$ y(x) = e^{-P(x)} \left( y_0 + \int_{x_0}^x e^{P(t)} q(t)\,dt \right) . $$ {#eq:ode-linear-solution}
:::

::: proof
@thm:ftc-first gereğince $P$ türevlenebilirdir ve $P' = p$ olur. $e^{P} q$ sürekli olduğundan $Q(x) = \int_{x_0}^x e^{P(t)} q(t)\,dt$ fonksiyonu da türevlenebilirdir ve $Q' = e^{P} q$ olur. Böylece $y = e^{-P}(y_0 + Q)$ türevlenebilirdir ve
$$ y' = -p\, e^{-P} (y_0 + Q) + e^{-P} e^{P} q = -p\,y + q . $$
Ayrıca $y(x_0) = e^0 (y_0 + 0) = y_0$ olur. Şimdi $z$, $I$ üzerinde herhangi bir çözüm olsun. O zaman $(e^{P} z)' = e^{P}(z' + pz) = e^{P} q = Q'$ olur. Bu yüzden @prop:zero-derivative-constant gereğince $e^{P} z - Q$, $I$ üzerinde sabittir. $x_0$ noktasındaki değeri $y_0$'dır. Demek ki $e^{P} z = y_0 + Q$ ve $z = y$ olur.
:::

::: lean thm:linear-first-order
:::

@ex:ode-separable-blowup örneğindeki $y' = y^2$ denkleminin çözümünün aksine, doğrusal bir denklemin çözümü $p$ ve $q$'nun sürekli olduğu aralığın tamamında vardır. @eq:ode-linear-solution formülü, bütün çözümlerin yapısını da gösterir. $y_0$ yerine herhangi bir $C$ sabiti konursa formül bir özel çözüm ile $Ce^{-P}$ toplamını verir ve $Ce^{-P}$ biçimindeki fonksiyonlar homojen denklemin çözümleridir. @eq:ode-linear denkleminin iki çözümünün farkı, cebirdeki doğrusal denklem sistemlerinde olduğu gibi, homojen denklemi sağlar.

::: example ex:ode-linear-direction (Yön alanının denklemi)
@fig:ode-direction-field içindeki $y' = y - x$ denklemi, $p = -1$ ve $q = -x$ olmak üzere $y' - y = -x$ biçimindedir. Bir integrasyon çarpanı $e^{-x}$'tir ve $(e^{-x} y)' = -x e^{-x}$ olur. Kısmi integrasyon $\int -x e^{-x}\,dx = (x + 1) e^{-x} + C$ verir. Böylece $e^{-x} y = (x + 1)e^{-x} + C$ ve
$$ y = x + 1 + Ce^x . $$
Bunlar @fig:ode-direction-field içindeki eğrilerdir ve $C = 0$, $y = x + 1$ doğrusunu verir.
:::

::: example ex:ode-forced (Zorlanmış bir denklem)
$y' + y = \sin x$ denklemini çözün. Burada $P = x$ olur ve önce $a \sin x + b \cos x$ biçiminde bir çözüm ararız. Türevi $a \cos x - b \sin x$ olduğundan $y' + y = (a - b)\sin x + (a + b)\cos x$ bulunur. Bu ifade $a - b = 1$ ve $a + b = 0$ için $\sin x$ olur, yani $a = \tfrac12$ ve $b = -\tfrac12$ olur. Bütün çözümler şunlardır:
$$ y(x) = \tfrac12 (\sin x - \cos x) + Ce^{-x}, \qquad C = y(0) + \tfrac12 . $$
$Ce^{-x}$ terimi başlangıç değerini hatırlar ve sönümlenir. $x$ birkaç birim ilerledikten sonra her çözüm, @fig:ode-integrating-factor ile gösterildiği gibi, $\tfrac12(\sin x - \cos x)$ periyodik çözümünü izler. $x = 5$ noktasında bu hatırlama terimi $e^{-5}|C| = 0.0067\,|C|$ değerinden küçüktür.
:::

::: figure fig:ode-integrating-factor {fig=n1-integrating-factor width=0.8}
$y(0) = -2, -1, 0, 1, 2$ için $[0, 12]$ üzerinde $y' + y = \sin x$ denkleminin çözümleri ve $\tfrac12(\sin x - \cos x)$ periyodik çözümü (renkli). Bir çözüm ile periyodik çözüm arasındaki fark $Ce^{-x}$'tir, bu yüzden bütün eğriler renkli eğriye yaklaşır.
:::

Bu türden bir model, güneşin ısıttığı bir odadır: odanın $y$ sıcaklığı dış sıcaklığı bir gecikmeyle izler. Bir başkası, sıcaklığı $A$ olan bir odadaki cisim için Newton'un soğuma yasası $T' = -k(T - A)$ denklemidir (@exr:ode-cooling).

::: check chk:ode-linear
1. $y' + 2y = 4$, $y(0) = 0$ problemini çözün.
2. $(0, \infty)$ üzerinde $y' - y/x = x$ denklemini çözün. $1/x$ integrasyon çarpanını kullanın.
3. @ex:ode-forced örneğinden yararlanarak, $y' + y = \sin x$ denkleminin her çözümünün neden $\left| y(x) - \tfrac12 (\sin x - \cos x) \right| = \left| y(0) + \tfrac12 \right| e^{-x}$ eşitliğini sağladığını açıklayın.
:::
