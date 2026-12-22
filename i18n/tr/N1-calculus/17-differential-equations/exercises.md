---
title: Alıştırmalar
source: content/N1-calculus/17-differential-equations/exercises.md
source_hash: "e43f8738"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ode-verify {level=1}
Her fonksiyonun, verilen aralıkta denklemi sağladığını kontrol edin.

1. $y = x e^x$, $\mathbb{R}$ üzerinde $y' = y + e^x$ denklemini sağlar.
2. $y = 1/(1 + x^2)$, $\mathbb{R}$ üzerinde $y' = -2x y^2$ denklemini sağlar.
3. $y = \sqrt{x}$, $(0, \infty)$ üzerinde $2 x y' = y$ denklemini sağlar.
4. $y = 3 \cos x - \sin x$, $y(0) = 3$, $y'(0) = -1$ koşullarıyla $y'' + y = 0$ denklemini sağlar.
:::

::: exercise exr:ode-separable-practice {level=1}
Çözün ve çözümün var olduğu, 0'ı içeren en büyük aralığı verin.

1. $y' = x^2/y$, $y(0) = 1$.
2. $y' = 1 + y^2$, $y(0) = 1$.
3. $y' = y \cos x$, $y(0) = 2$.
:::

::: exercise exr:ode-linear-practice {level=1}
İntegrasyon çarpanıyla çözün.

1. $y' + 3y = 6$, $y(0) = 0$.
2. $y' - 2xy = x$, $y(0) = 0$.
3. $(0, \infty)$ üzerinde $x y' + y = x^2$, $y(1) = 1$.
:::

::: exercise exr:ode-euler-hand {level=1}
$y' = -2xy$, $y(0) = 1$ için $h = 0.25$ ile Euler yönteminin dört adımını atın. $y_4$ değerini, $x = 1$ noktasında $e^{-x^2}$ çözümüyle karşılaştırın.
:::

::: exercise exr:ode-cooling {level=2}
Newton'un soğuma yasasına göre, sıcaklığı sabit $A$ olan bir odadaki bir cismin $T$ sıcaklığı, $k > 0$ sabitiyle $T' = -k(T - A)$ denklemini sağlar.

1. $T(0) = T_0$ ile denklemi çözün.
2. Bir fincan çay, $20\,^\circ\mathrm{C}$ olan bir odada $90\,^\circ\mathrm{C}$'dir ve beş dakika sonra $80\,^\circ\mathrm{C}$ olur. $k$ değerini bulun.
3. Çay ne zaman $50\,^\circ\mathrm{C}$'ye ulaşır?
:::

::: exercise exr:ode-logistic-solve {level=2}
1. @eq:ode-logistic-solution ile verilen çözümün her $y_0 > 0$ için lojistik denklemi sağladığını türev alarak kontrol edin.
2. $0 < y_0 < K/2$ için çözümün $K/2$ değerini $t^* = \ln(K/y_0 - 1)/r$ anında kestiğini ve grafiğinin $(t^*, K/2)$ noktasına göre simetrik olduğunu ispatlayın: $y(t^* + s) + y(t^* - s) = K$.
3. $y_0 < 0$ için ne olur? Bu, bir nüfus için ilgi çekici midir?
:::

::: exercise exr:ode-oscillator {level=2}
$\omega > 0$ olsun.

1. $\mathbb{R}$ üzerinde $y'' + \omega^2 y = 0$ olsun ve $z(x) = y(x/\omega)$ alın. $z'' + z = 0$ olduğunu gösterin ve @thm:sin-cos-ode ile $y = a \cos \omega x + b \sin \omega x$ sonucuna varın.
2. 0.5 kg'lık bir kütle, $\kappa = 50$ newton/metre olan bir yaydan asılıdır. Periyodunu bulun.
:::

::: exercise exr:ode-blow-up {level=2}
1. $y' = y^3$, $y(0) = 1$ problemini çözün. Çözüm nerede sonsuza ıraksar?
2. $c > 0$ için $y' = y^3$, $y(0) = c$ problemini çözün ve çözümün $(-\infty, 1/(2c^2))$ üzerinde var olduğunu gösterin.
3. @thm:linear-first-order ile, $\mathbb{R}$ üzerinde sürekli $p$ ve $q$ olan hiçbir doğrusal denklemin neden bu türden bir çözümü olmadığını açıklayın.
:::

::: exercise exr:ode-picard-practice {level=2}
1. $y' = x + y$, $y(0) = 0$ için Picard yinelemelerini, yani $\varphi_1, \varphi_2, \varphi_3$ fonksiyonlarını hesaplayın.
2. $\varphi_n$ ifadesini tahmin edin ve limiti bulun.
3. Denklemi bir doğrusal denklem olarak çözün ve sonucu karşılaştırın.
:::

::: exercise exr:ode-bernoulli {level=2}
$m \ne 0, 1$ gerçek sayısıyla $y' + p(x) y = q(x) y^m$ biçimindeki bir denkleme Bernoulli denklemi denir.

1. Pozitif bir $y$ çözümü için $v = y^{1 - m}$ fonksiyonunun $v' + (1 - m) p\, v = (1 - m) q$ doğrusal denklemini sağladığını gösterin.
2. Lojistik denklemi bu biçimde yazın, $v = 1/y$ için çözün ve @eq:ode-logistic-solution ifadesini yeniden elde edin.
:::

::: exercise exr:ode-continuous-dependence {level=3}
$f$, @thm:picard-lindelof koşullarını sağlasın ve $y$ ile $z$, $[x_0, x_0 + h]$ üzerinde $y(x_0) = y_0$ ve $z(x_0) = z_0$ olan çözümler olsun.

1. $|y(x) - z(x)| \le |y_0 - z_0|\, e^{L(x - x_0)}$ olduğunu ispatlayın.
2. $y' = y$ için bu sınırın iyileştirilemeyeceğini gösterin.
3. $y' = y - x$ için $(0, 1)$ ve $(0, 1.001)$ noktalarından geçen çözümler @ex:ode-linear-direction örneğinden bilinmektedir. $x = 10$ noktasında birbirlerinden ne kadar uzaktırlar?
:::

::: exercise exr:ode-lipschitz {level=3}
$R = [-1, 1] \times [-1, 1]$ olsun.

1. $\sin(xy)$, $xy^2$, $\sqrt{|y|}$ ve $x|y|$ fonksiyonlarından hangileri $R$ üzerinde $y$'ye göre bir Lipschitz koşulunu sağlar? Bir sabit verin ya da böyle bir sabit olmadığını ispatlayın.
2. $y' = \sqrt{|y|}$, $y(0) = 0$ için iki çözüm bulun.
:::

::: exercise exr:ode-euler-stability {level=3}
$\lambda > 0$ olsun ve $y' = -\lambda y$, $y(0) = 1$ problemini ele alın.

1. Euler yönteminin $y_k = (1 - \lambda h)^k$ verdiğini ve ancak ve ancak $h < 2/\lambda$ ise $k \to \infty$ iken $y_k \to 0$ olduğunu gösterin.
2. Heun yönteminin $y_k = (1 - \lambda h + \tfrac12 \lambda^2 h^2)^k$ verdiğini gösterin. Hangi $h$ değerleri için 0'a yakınsar?
3. Geri Euler yöntemi $y_{k+1} = y_k + h f(x_{k+1}, y_{k+1})$ ifadesini kullanır. Bu denklem için $y_k = (1 + \lambda h)^{-k}$ verdiğini ve bunun her $h > 0$ için 0'a yakınsadığını gösterin.
:::

::: exercise exr:ode-heun-order {level=3 compute=true}
1. `examples/N1/euler` içindeki Go kodunu ya da kendi programınızı kullanarak, $y' = -2xy$, $y(0) = 1$ için $j = 0, \dots, 6$ olmak üzere $h = 0.1 \cdot 2^{-j}$ adımlarıyla Euler ve Heun yöntemlerinin $x = 2$ noktasındaki hatalarını hesaplayın. Oranların 2 ve 4'e yakınsadığını kontrol edin.
2. $y' = y$ için Heun yönteminin bir adımının yerel hatasının $e^h - (1 + h + h^2/2)$ olduğunu ve bunun $h^3/6$ ile $h^3 e^h/6$ arasında kaldığını gösterin.
3. $s_1 = f(x_k, y_k)$, $s_2 = f(x_k + h/2, y_k + h s_1/2)$, $s_3 = f(x_k + h/2, y_k + h s_2/2)$, $s_4 = f(x_k + h, y_k + h s_3)$ dört eğimi ve $y_{k+1} = y_k + h(s_1 + 2s_2 + 2s_3 + s_4)/6$ ile klasik Runge-Kutta yöntemi için bir program yazın. Hangi oranı buluyorsunuz?
:::

::: exercise exr:ode-peano {level=4 source=peano1890}
Peano teoremini ispatlayın: $f$, @thm:picard-lindelof içindeki $R$ dikdörtgeni üzerinde sürekliyse ve $|f| \le M$ ise, başlangıç değer probleminin $J = [x_0, x_0 + h]$ üzerinde en az bir çözümü vardır. $h/n$ adımıyla Euler çokgenlerini, yani $\psi_n$ fonksiyonlarını kullanın.

1. Her $\psi_n$ fonksiyonunun $R$ içinde kaldığını ve $|\psi_n(s) - \psi_n(t)| \le M|s - t|$ olduğunu gösterin.
2. @thm:bolzano-weierstrass ve bir köşegen yöntemiyle, $J$ içindeki her rasyonel noktada yakınsayan ve sonra $J$ üzerinde düzgün yakınsayan bir alt dizi bulun.
3. $f$ fonksiyonunun $R$ üzerindeki düzgün sürekliliğini kullanarak limitin @eq:ode-integral-equation denklemini sağladığını gösterin.
:::

## Konuşalım

- $y' = 3y^{2/3}$ denkleminin $y(0) = 0$ koşuluyla birçok çözümü vardır. Bunun modelin bir kusuru mu yoksa doğa hakkında bir gerçek mi olduğunu bir arkadaşınızla tartışın. $y = x^3$ eğrisi üzerindeki bir top ne yapardı?
- $y' = y - x$ denkleminin başlangıç değerindeki küçük bir hatanın $x = 10$ noktasında neden büyük bir hataya dönüştüğünü ve hiçbir sayısal yöntemin bundan neden kaçınamayacağını, @fig:ode-direction-field ile bir arkadaşınıza açıklayın.
- Küçük bir proje: $y' = x^2 + y^2$, $y(0) = 0$ problemini Euler ve Heun yöntemleriyle giderek küçülen adımlarla çözün. Çözüm $x = 2.0$ yakınında sonsuza ıraksar. Bu noktayı üç basamağa kadar bulun ve basamaklarınızın doğru olduğunu nasıl bildiğinizi tartışın.
