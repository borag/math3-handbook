---
title: Alıştırmalar
source: content/N4-ordinary-differential-equations/01-first-order/exercises.md
source_hash: "f5b20c22"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:foe-classify {level=1}
Her denklemin değişkenlerine ayrılabilir, doğrusal, tam, homojen, Bernoulli ve Riccati sınıflarından hangilerine ait olduğunu söyleyin. Bazıları birden fazla sınıfa aittir.

1. $y' = t^2 + y^2$.
2. $x' = 1 - \dfrac{4x}{100 + t}$, @sec:foe-models kısmındaki tank, çıkış dakikada $4$ litre.
3. $y' = t y + t y^3$.
4. $(y + 2t) + (t + 1) y' = 0$.
5. $y' = \dfrac{t + y}{t - y}$.

Sonra 2. denklemi $x(0) = 0$ ile çözün ve $x/(100 + t)$ derişiminin limitini bulun.
:::

::: exercise exr:foe-isoclines-linear {level=1}
$y' = t - y$ denkleminin $-1$, $0$, $1$ ve $2$ eğimli izoklinlerini, üzerlerine kısa doğru parçaları koyarak çizin. Bir izoklin bir çözümdür. Hangisi ve diğer bütün çözümler neden ona yaklaşır? Cevabı @eq:foe-linear-solution formülüyle kontrol edin.
:::

::: exercise exr:foe-sine {level=1}
$y' = \sin y$ denkleminin faz doğrusunu $[-2\pi, 2\pi]$ üzerinde çizin. Her denge noktasını @prop:foe-sign-test ile sınıflandırın ve $y(0) = 1$, $3$ ve $-4$ olan çözümlerin eskizini çizin. Bunların her birinin $t \to \infty$ iken limiti nedir?
:::

::: exercise exr:foe-cooling {level=1}
Gece yarısı $20^\circ$ sıcaklıktaki bir odada $30^\circ$ sıcaklığında bir ceset bulunuyor. Bir saat sonra sıcaklığı $28^\circ$ oluyor. Ölüm anındaki sıcaklığı $37^\circ$ alarak ve Newton'un soğuma yasasını @eq:foe-cooling kullanarak ölüm zamanını tahmin edin.
:::

::: exercise exr:foe-solve-exact {level=2}
Şu denklemi ele alın:
$$ \big( y e^{ty} + 2t \big) + \big( t e^{ty} + 2y \big) y' = 0 $$
Bu denklemin düzlemde tam olduğunu gösterin, @eq:foe-rectangle-potential ile bir potansiyel bulun ve $y(0) = 1$ olan çözümü kapalı bir denklemle, yani $F(t, y) = c$ biçiminde verin. Bu çözüm $t$'nin hangi aralığında bir fonksiyondur?
:::

::: exercise exr:foe-mu-t {level=2}
$(t^2 + y^2 + t) + t y \, y' = 0$ denklemi için @prop:foe-integrating-factor ile bir $\mu(t)$ integrasyon çarpanı bulun, bir potansiyel bulun ve denklemi $y(1) = 1$ ile çözün.
:::

::: exercise exr:foe-bernoulli-solve {level=2}
$t > 0$ için $y' + y/t = t y^2$ Bernoulli denklemini çözün. Hangi $y(1) = y_0 > 0$ başlangıç değerleri için çözüm $[1, \infty)$ aralığının tamamında vardır?
:::

::: exercise exr:foe-homogeneous {level=2}
$t > 0$ için $y' = (y^2 + 2ty)/t^2$ homojen denklemini @prop:foe-homogeneous ile çözün. Hangi çözümler $y = ct$ biçiminde ışınlardır? $y(1) = 1$ olan çözümün sonlu bir $t$ değerinde sonsuza ıraksadığını gösterin ve bu çözümü bulun.
:::

::: exercise exr:foe-riccati-t {level=2}
$y = t$ fonksiyonunun $y' = y^2 - t^2 + 1$ Riccati denkleminin bir çözümü olduğunu gösterin. $v$ için doğrusal denklemi bulmak üzere @thm:foe-riccati-linear teoremini kullanın ve çözümlerini bir integralle yazın. Hangi çözüm $y(0) = 0$, hangisi $y(0) = 1$ değerini alır? İkincisi için $y$'nin $t^* \in (0, \infty)$ noktasında sonsuza ıraksadığını gösterin ve $t^*$ için bir alt ve bir üst sınır bulun.
:::

::: exercise exr:foe-transcritical {level=2}
$y' = ry - y^2$ denkleminin denge noktalarını ve türlerini her $r$ için bulun ve çatallanma diyagramını çizin. $r = 0$ değerinin bir çatallanma değeri olduğunu gösterin ve @prop:foe-saddle-node önermesinin neden uygulanmadığını açıklayın. Sonra bir sabit ekleyin: $\varepsilon > 0$ için $y' = ry - y^2 + \varepsilon$ denkleminin çatallanması olmadığını, $\varepsilon < 0$ için ise iki eyer-düğüm çatallanması olduğunu gösterin.
:::

::: exercise exr:foe-exact-test-proof {level=3}
$M$ ve $N$, $(t_0, y_0)$ noktasını içeren açık bir $R$ dikdörtgeninde $C^1$ sınıfından olsun ve $R$ üzerinde $M_y = N_t$ olsun. @eq:foe-rectangle-potential ile verilen $F$ fonksiyonunun $R$ üzerinde $F_t = M$ ve $F_y = N$ koşullarını sağladığını gösterin. İntegral işareti altında türev alabilirsiniz. Bu, @thm:foe-exact-test teoremini Poincaré lemması olmadan bir dikdörtgen üzerinde ispatlar.
:::

::: exercise exr:foe-continuous-f {level=3}
$y(0) = 1$ ile $y' = -2\sqrt{|y|}$ denklemini ele alın.

1. $0 \le t \le 1$ için $y(t) = (1 - t)^2$ ve $t \ge 1$ için $y(t) = 0$ fonksiyonunun $[0, \infty)$ üzerinde bir çözüm olduğunu gösterin.
2. Çözüm $0$ denge noktasına $t = 1$ anında ulaşır. @thm:foe-phase-line teoreminin hangi varsayımı bozulur ve bu varsayım teoremin ispatının neresinde kullanılır?
3. $y' = -2\sqrt{|y|}$, $y(1) = 0$ probleminin $[0, 2]$ üzerinde birden fazla çözümü olduğunu gösterin.
:::

::: exercise exr:foe-monotone {level=3}
$f$ açık bir aralıkta sürekli olsun ve $y$, bir $J$ aralığında $y' = f(y)$ denkleminin bir çözümü olsun. Lipschitz koşulu varsayılmıyor, bu yüzden çözümlerin tek olması gerekmez. $y$'nin $J$ üzerinde monoton olduğunu gösterin. İpucu: $t_1 < t_2$ için $y(t_1) = y(t_2)$ ise ve $y$, $[t_1, t_2]$ üzerinde sabit değilse, $y$'nin orada aldığı en büyük ve en küçük değere ve bunların arasındaki bir değerde $f$'nin işaretine bakın.
:::

::: exercise exr:foe-normal-form {level=3}
$y' = r - y - e^{-y}$ denklemini ele alın.

1. @prop:foe-saddle-node ile bu denklemin $(r, y) = (1, 0)$ noktasında bir eyer-düğüm çatallanması olduğunu gösterin ve $r = 1$'in hangi yanında iki denge noktası bulunduğunu söyleyin.
2. $f$'yi $(1, 0)$ noktasında ikinci mertebeye kadar açın ve $r$, $1$'in biraz üstündeyken denge noktalarının $y \approx \pm\sqrt{2(r - 1)}$ olduğunu gösterin.
3. $r = 1.02$ için denge noktalarını Newton yönteminin birkaç adımıyla bulun ve 2. maddeyle karşılaştırın.
:::

::: exercise exr:foe-bernoulli-history {level=4 source=bernoulli1695}
Jacob Bernoulli, Aralık 1695'te Acta Eruditorum'da $p$ ve $q$, $x$'in fonksiyonları olmak üzere $a \, dy = y p \, dx + b y^n q \, dx$ denkleminin çözümünü sordu. Leibniz, denklemi doğrusal bir denkleme indirgeyebileceğini yanıtladı. Nasıl olduğunu gösterin: doğrusal bir denklemi sağlayan $y$ kuvvetini bulun, bu denklemi yazın ve bir integrasyon çarpanıyla çözün. Sonra Johann Bernoulli'nin $y = uv$ yerine koymasıyla karşılaştırın; burada $v$, $y^n$ terimi olmayan denklemi çözer. $u$'nun değişkenlerine ayrılabilir bir denklemden bulunduğunu gösterin.
:::

::: exercise exr:foe-riccati-history {level=4 source=riccati1724}
Riccati, $a$, $b$ ve $m$ sabit olmak üzere $y' = a y^2 + b t^m$ biçimindeki denklemleri inceledi.

1. $m = -2$ için $y = v/t$ yerine koymasının $v$ için $\ln t$ değişkeninde değişkenlerine ayrılabilir bir denklem verdiğini gösterin ve $y' = y^2 - 2/t^2$ denklemini çözün.
2. $m = 0$ için denklemi çözün.
3. @thm:foe-riccati-linear ile $y' = y^2 + t^m$ için ikinci mertebeden doğrusal denklemi yazın. $m = 1$ ve $a = 1$, $b = -1$ için bu, bu bölümdeki hangi denklemdir?
:::

::: exercise exr:foe-pitchfork-compute {level=2 compute=true}
$-1 \le r \le 1$ için $y' = ry - y^3$ denkleminin çatallanma diyagramını iki yolla çizen bir program yazın.

1. Bir ızgaradaki her $r$ için $f(r, \cdot)$ fonksiyonunun $[-2, 2]$ üzerindeki sıfırlarını, bir $y$ ızgarasında ikiye bölme yöntemiyle bulun, her sıfırı işaretleyin ve $f_y$'nin işaretine göre düz ya da kesikli çizgiyle çizin.
2. Her $r$ için denklemi $[-2, 2]$ içindeki $40$ başlangıç değerinden $t = 50$'ye kadar Runge-Kutta yöntemiyle çözün ve bitiş değerlerini $r$'ye karşı çizin.

İkinci yöntemin neden yalnızca çukurları bulduğunu ve $r = 0$ yakınında neden yavaş olduğunu açıklayın. Sonra ikisini de $y' = ry + y^3 - y^5$ subkritik biçimi için tekrarlayın ve iki çukurun ve $0$ çukurunun birlikte bulunduğu $r$ aralığını bulun.
:::

::: exercise exr:foe-lean {level=2 lean=true}
Şu olguları Mathlib ile Lean 4'te ifade edin ve ispatlayın. Burada `HasDerivAt g a t`, $g$'nin $t$ noktasında $a$ türevine sahip olduğunu söyler.

1. $t \mapsto e^{2t}$ fonksiyonu $y' = 2y$ denklemini çözer: her $t$ için türevi $2 e^{2t}$'dir.
2. $t = 0$ noktasındaki değeri $1$'dir.
3. Her $c$ sabiti için $t \mapsto c \, e^{2t}$ fonksiyonu $y' = 2y$ denklemini çözer.
4. $e^{-t} \cdot e^{t}$ çarpımının her $t$ için türevi $0$'dır. Bu, @prop:foe-integrating-factor içindeki $e^{-t}$ integrasyon çarpanının arkasındaki hesaptır.
:::

::: lean exr:foe-lean
:::
