---
title: Sabitlerin değişimi
source: content/N4-ordinary-differential-equations/05-variable-coefficients/04-lvar-variation.md
source_hash: "7bdf8284"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2, sabit matrisli $\mathbf{x}' = A\mathbf{x} + \mathbf{b}(t)$ denklemini sabitlerin değişimi formülüyle çözdü (@thm:lsys-variation-constants). Oradaki ispat $e^{tA}$'yı yalnızca bir temel matris olması bakımından kullandı. Üstel matrisin yerine esas matris çözüm konursa aynı fikir değişken bir matris için de işler.

## Genel formül

::: theorem thm:lvar-variation (Sabitlerin değişimi)
$\Phi$, @eq:lvar-homogeneous denkleminin esas matris çözümü olsun. @eq:lvar-system denkleminin $\mathbf{x}(t_0) = \boldsymbol{\xi}$ koşulunu sağlayan çözümü şudur:
$$ \mathbf{x}(t) = \Phi(t, t_0) \boldsymbol{\xi} + \int_{t_0}^t \Phi(t, s) \mathbf{b}(s) \, ds , \qquad t \in J . $$ {#eq:lvar-variation}
:::

::: proof
$X$ bir temel matris olsun ve $\mathbf{x}(t) = X(t) \mathbf{c}(t)$ biçiminde, türevlenebilir bir $\mathbf{c}$ ile bir çözüm arayalım. Çarpım kuralı şunu verir:
$$ \mathbf{x}' = X' \mathbf{c} + X \mathbf{c}' = A(t) \mathbf{x} + X(t) \mathbf{c}'(t) , $$
yani $\mathbf{x}$, ancak ve ancak $X(t) \mathbf{c}'(t) = \mathbf{b}(t)$, yani $\mathbf{c}' = X^{-1} \mathbf{b}$ ise @eq:lvar-system denklemini çözer. $\mathbf{x}(t_0) = \boldsymbol{\xi}$ değeri $\mathbf{c}(t_0) = X(t_0)^{-1} \boldsymbol{\xi}$ demektir. $X^{-1}\mathbf{b}$ fonksiyonu süreklidir, çünkü $X^{-1}$'in elemanları, $X$'in elemanlarının polinomlarının $\det X \ne 0$ sayısına bölünmesiyle elde edilir. Böylece
$$ \mathbf{c}(t) = X(t_0)^{-1} \boldsymbol{\xi} + \int_{t_0}^t X(s)^{-1} \mathbf{b}(s) \, ds , $$
ve $\mathbf{x}(t) = X(t) X(t_0)^{-1} \boldsymbol{\xi} + \int_{t_0}^t X(t) X(s)^{-1} \mathbf{b}(s) \, ds$, $\mathbf{x}(t_0) = \boldsymbol{\xi}$ olan bir çözümdür. @prop:lvar-principal gereğince $X(t) X(s)^{-1} = \Phi(t, s)$ olur ve bu @eq:lvar-variation formülünü verir. @thm:lvar-global gereğince bu tek çözümdür.
:::

Formülün iki parçası vardır. Birincisi olan $\Phi(t, t_0) \boldsymbol{\xi}$, aynı başlangıç değerine sahip homojen sistemin çözümüdür. İkincisi başlangıç değeri $\mathbf{0}$ olan çözümdür ve $\mathbf{b}$'ye göre doğrusaldır. Demek ki @eq:lvar-system denkleminin çözümleri, her türlü doğrusal denklemde olduğu gibi, homojen sistemin çözümleriyle bir özel çözümün toplamlarıdır.

İntegralin fiziksel bir yorumu vardır. Kısa bir $[s, s + \Delta s]$ zaman aralığında $\mathbf{b}$ zorlaması, bir itki gibi, duruma yaklaşık $\mathbf{b}(s) \Delta s$ ekler. Bundan sonra homojen sistem bu eklemeyi $t$ anında $\Phi(t, s) \mathbf{b}(s) \Delta s$ değerine taşır. Çözüm, bütün bu itkilere verilen tepkilerin toplamıdır. @fig:lvar-variation bu toplamı $y'' + y = 1$ için gösteriyor.

::: figure fig:lvar-variation {fig=n4-lvar-variation width=0.75}
$y'' + y = g$ denkleminin $[0, 3]$ üzerindeki $g = 1$ zorlaması, $s = 0.25, 0.75, \dots, 2.75$ anlarındaki $0.5$ büyüklüğünde altı itkiye bölünmüştür. Her ince eğri, $t \ge s$ için $0.5 \sin(t - s)$ tepkisidir ve bu, itki ile $G(t, s)$'nin çarpımıdır. Toplamları (kesikli çizgi), $y(0) = y'(0) = 0$ olan $1 - \cos t$ çözümüne (sürekli çizgi) yakındır. $t = 3$ için toplam $2.011$, çözüm $1.990$'dır.
:::

## İkinci mertebeden denklemler

$J$ üzerinde sürekli $p$, $q$, $g$ ile
$$ y'' + p(t) y' + q(t) y = g(t) $$ {#eq:lvar-second-forced}
denklemi için $y_1$, $y_2$ homojen denklemin bir temel sistemi ve $W = y_1 y_2' - y_1' y_2$ Wronskiyen olsun. Eşlik sisteminin temel matrisi ve tersi şöyledir:
$$ X = \begin{bmatrix} y_1 & y_2 \\ y_1' & y_2' \end{bmatrix} , \qquad X^{-1} = \frac{1}{W} \begin{bmatrix} y_2' & -y_2 \\ -y_1' & y_1 \end{bmatrix} , $$
ve $\mathbf{b} = (0, g)$ ile $\mathbf{c}' = X^{-1}\mathbf{b}$ denklemi şu hâli alır:
$$ c_1' = -\frac{y_2 \, g}{W} , \qquad c_2' = \frac{y_1 \, g}{W} . $$ {#eq:lvar-c-prime}
$\mathbf{x} = X\mathbf{c}$ vektörünün ilk koordinatı $y = c_1 y_1 + c_2 y_2$'dir: $c_1 y_1 + c_2 y_2$ genel çözümündeki sabitleri fonksiyonlarla değiştiririz, adın nedeni budur. $\mathbf{c}(t_0) = \mathbf{0}$ ile $y(t_0) = y'(t_0) = 0$ olan çözümü buluruz:
$$ y_p(t) = \int_{t_0}^t G(t, s) \, g(s) \, ds , \qquad G(t, s) = \frac{y_1(s) y_2(t) - y_1(t) y_2(s)}{W(s)} . $$ {#eq:lvar-green}
Sabit bir $s$ için $t \mapsto G(t, s)$ fonksiyonu homojen denklemi çözer ve $G(s, s) = 0$, $\partial_t G(s, s) = 1$ olur. Bu, $s$ anındaki birim itkiye verilen tepkidir. $y_1$, $y_2$ seçimine bağlı değildir, çünkü $\Phi(t, s)\mathbf{e}_2$ vektörünün ilk elemanıdır. $y_1 = \cos$, $y_2 = \sin$ ve $W = 1$ ile $y'' + y = g$ için $G(t, s) = \sin(t - s)$ olur. Bu, @fig:lvar-variation içindeki çekirdektir.

::: example ex:lvar-variation-euler (Değişken katsayılı zorlanmış bir denklem)
$J = (0, \infty)$ üzerinde şu denklemi ele alalım:
$$ y'' - \frac{2}{t} y' + \frac{2}{t^2} y = t . $$
$y_1 = t$ ve $y_2 = t^2$ fonksiyonları homojen denklemi çözer: $t^2$ için $2 - 4 + 2 = 0$ buluruz. Wronskiyenleri $t \cdot 2t - 1 \cdot t^2 = t^2$'dir ve bu, Abel formülüyle uyumludur, çünkü $\exp(-\int -2/t) = t^2$ olur. Böylece
$$ G(t, s) = \frac{s t^2 - t s^2}{s^2} = \frac{t^2}{s} - t , $$
ve $y(1) = y'(1) = 0$ olan çözüm şudur:
$$ y(t) = \int_1^t \Big( \frac{t^2}{s} - t \Big) s \, ds = t^2 (t - 1) - \frac{t (t^2 - 1)}{2} = \frac{t^3}{2} - t^2 + \frac{t}{2} . $$
Kontrol: $y'' - \frac2t y' + \frac{2}{t^2} y = (3t - 2) - (3t - 4 + \frac1t) + (t - 2 + \frac1t) = t$.
:::

$n$. mertebeden bir denklem için aynı hesap, @eq:lvar-wronskian-scalar içindeki matrisin tersinin son sütunuyla işler. Cramer kuralı gereğince bu sütunun elemanları, fonksiyonlardan $n - 1$ tanesinin Wronskiyenlerinin $W$'ye bölünmesiyle elde edilir.

::: check chk:lvar-variation
1. $y(0) = y'(0) = 0$ ile $y'' = g(t)$ denklemini çözmek için @eq:lvar-green formülünü kullanın ve iki kez integral almayla karşılaştırın.
2. $y_1$, $y_2$ yerine $y_1 + y_2$, $y_2$ alınırsa @eq:lvar-green içindeki $G(t, s)$'nin değişmediğini gösterin.
3. $y(0) = y'(0) = 0$ olan $y'' - y = g$ denkleminin çözümünü bir integral olarak bulun.
:::
