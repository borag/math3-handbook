---
title: Wronskiyen ve Abel formülü
source: content/N4-ordinary-differential-equations/05-variable-coefficients/03-lvar-wronskian.md
source_hash: "00ad61be"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:lvar-dimension gereğince, $n$ çözüm ancak ve ancak bir noktadaki değerleri bağımsızsa bir temel sistem oluşturur ve bu, bir determinantla yapılan bir testtir. Abel formülü bu determinantın zamanla nasıl değiştiğini söyler. Çözümlerin bilinmesine gerek yoktur, yalnızca $A$'nın izi yeterlidir.

## Wronskiyen

::: definition def:lvar-wronskian (Wronskiyen)
$\mathbf{x}_1, \dots, \mathbf{x}_n \colon J \to \mathbb{R}^n$ olan $n$ fonksiyonun **Wronskiyen**i (Wronskian) şu fonksiyondur:
$$ W(t) = \det \big[ \mathbf{x}_1(t) \; \cdots \; \mathbf{x}_n(t) \big] . $$
$C^{n-1}$ sınıfından $y_1, \dots, y_n \colon J \to \mathbb{R}$ olan $n$ fonksiyonun Wronskiyeni şudur:
$$ W(y_1, \dots, y_n)(t) = \det \begin{bmatrix} y_1(t) & \cdots & y_n(t) \\ y_1'(t) & \cdots & y_n'(t) \\ \vdots & & \vdots \\ y_1^{(n-1)}(t) & \cdots & y_n^{(n-1)}(t) \end{bmatrix} . $$ {#eq:lvar-wronskian-scalar}
:::

::: lean def:lvar-wronskian
:::

İkinci biçim, eşlik sisteminin durumları olan $(y_k, y_k', \dots, y_k^{(n-1)})$ vektörleri için birinci biçimdir. İki fonksiyon için $W(y_1, y_2) = y_1 y_2' - y_1' y_2$ olur. $\mathbb{R}^n$ içindeki $n$ vektör için determinant, bu vektörlerin gerdiği kutunun işaretli hacmidir. Yani $W(t)$, $t$ anında çözüm vektörlerinin gerdiği kutunun işaretli hacmidir.

## Abel formülü

::: theorem thm:lvar-abel (Abel formülü) {lean="none: this library has only the formula for two solutions of an equation of second order, not for a linear system"}
$X$, $J$ üzerinde $X' = A(t) X$ denkleminin bir çözümü olsun ve $W = \det X$ olsun. $s, t \in J$ için
$$ W(t) = W(s) \exp \int_s^t \operatorname{tr} A(r) \, dr . $$ {#eq:lvar-abel}
$g = 0$ olan @eq:lvar-order-n denkleminin $n$ çözümü $y_1, \dots, y_n$ için
$$ W(y_1, \dots, y_n)(t) = W(y_1, \dots, y_n)(s) \exp \Big( -\int_s^t p_{n-1}(r) \, dr \Big) . $$ {#eq:lvar-abel-order-n}
:::

::: proof
İlk ifade, determinantın satır satır türevini alan, Bölüm 4'teki @lem:dep-det lemmasıdır. İkinci ifade için $(y_k, \dots, y_k^{(n-1)})$ vektörleri eşlik sistemini çözer. Eşlik matrisinde köşegenin üstündeki elemanlar $1$'dir ve son satır $(-p_0, \dots, -p_{n-1})$'dir. Bu yüzden sıfırdan farklı tek köşegen elemanı $-p_{n-1}$'dir ve izi $-p_{n-1}$'e eşittir.
:::

İkinci mertebeden $y'' + p(t) y' + q(t) y = 0$ denklemi için formül şöyle yazılır:
$$ y_1 y_2' - y_1' y_2 = C \exp\Big( -\int p \Big) , $$ {#eq:lvar-abel-two}
ve Abel formülü bu biçimde bulmuştur (@exr:lvar-abel-direct). $q$ katsayısı formülde görünmez. Özellikle $p = 0$ ise, örneğin $y'' + q(t) y = 0$ için, iki çözümün Wronskiyeni sabittir.

::: proposition prop:lvar-wronskian-zero (Çözümlerin Wronskiyeni ya hiç sıfır olmaz ya da hep sıfırdır) {lean="none: this library has only the case of two solutions of an equation of order two, not the general case"}
$\mathbf{x}_1, \dots, \mathbf{x}_n$, $J$ üzerinde @eq:lvar-homogeneous denkleminin Wronskiyeni $W$ olan çözümleri olsun. Ya her $t \in J$ için $W(t) = 0$ olur ya da her $t \in J$ için $W(t) \ne 0$ olur. İkinci durum ancak ve ancak $\mathbf{x}_1, \dots, \mathbf{x}_n$ bir temel sistemse geçerlidir. Aynısı, $n$. mertebeden bir homojen denklemin $n$ çözümü için de geçerlidir.
:::

::: proof
@eq:lvar-abel içindeki üstel ifadenin sıfırı yoktur, bu yüzden bir $t$ için $W(t) = 0$ olması her yerde $W = 0$ olmasını gerektirir. @thm:lvar-dimension gereğince çözümler ancak ve ancak bir noktadaki değerleri $\mathbb{R}^n$ için bir taban ise, yani $W$ orada sıfır olmuyorsa bir tabandır. $n$. mertebeden bir denklem için bunu eşlik sistemine uygulayın.
:::

::: example ex:lvar-airy-wronskian (Airy fonksiyonlarının Wronskiyeni)
Airy denklemi $y'' - ty = 0$ için $p_1 = 0$ olduğundan $W(\mathrm{Ai}, \mathrm{Bi})$ sabittir. $t = 0$ noktasında değeri
$$ \mathrm{Ai}(0) \, \mathrm{Bi}'(0) - \mathrm{Ai}'(0) \, \mathrm{Bi}(0) = 0.35503 \cdot 0.44829 + 0.25882 \cdot 0.61493 = 0.31831 , $$
olur ve bu, beş basamağa kadar $1/\pi$'dir. Bölüm 6, kesin değerlerden $W(\mathrm{Ai}, \mathrm{Bi}) = 1/\pi$ olduğunu ispatlar. Bu, @sec:lvar-solution-space kısmındaki $c_1, c_2$ sisteminin determinantıdır. Büyük $t > 0$ için bu özdeşlik, $\mathrm{Ai}\,\mathrm{Bi}' - \mathrm{Ai}'\,\mathrm{Bi}$ ifadesi $1/\pi$'ye eşit kaldığından, $\mathrm{Bi}$'nin $\mathrm{Ai}$'nin azaldığı hızla büyümesi gerektiğini söyler.
:::

@fig:lvar-wronskian, $y'' + \frac{t}{4} y' + y = 0$ denklemi için formülün anlamını gösteriyor. Burada $p = t/4$ olduğundan $W(t) = W(0) e^{-t^2/8}$ olur. İki çözüm vektörünün gerdiği paralelkenar döner ve biçim değiştirir, alanı da tam olarak bu çarpanla küçülür.

::: figure fig:lvar-wronskian {fig=n4-lvar-wronskian width=0.95}
$y'' + \frac{t}{4} y' + y = 0$ denkleminin, $(y_1, y_1')(0) = (1, 0)$ ve $(y_2, y_2')(0) = (0, 1)$ koşullarını sağlayan $y_1$, $y_2$ çözümleri. Her panel, $t = 0$, $1.5$ ve $3$ anlarında $(y, y')$ düzleminde $(y_1, y_1')$ ve $(y_2, y_2')$ vektörlerini ve bunların gerdiği paralelkenarı gösterir. Alanlar $1$, $0.755$ ve $0.325$'tir; bunlar Abel formülünün öngördüğü gibi $e^{-t^2/8}$ değerleridir.
:::

## Çözüm olmayan fonksiyonlar

Keyfî fonksiyonlar için yalnızca bir yön kalır. Bir noktada $W(y_1, \dots, y_n)(t_0) \ne 0$ ise fonksiyonlar bağımsızdır. $J$ üzerindeki bir $\sum c_k y_k = 0$ bağıntısının $n - 1$ kez türevi alınabilir. Bu, $c_k$ için $t_0$ noktasında @eq:lvar-wronskian-scalar matrisini taşıyan bir doğrusal sistem verir, dolayısıyla bütün $c_k = 0$ olur. Karşıtı geçersizdir.

::: example ex:lvar-wronskian-counter (Wronskiyeni sıfır olan bağımsız fonksiyonlar)
$\mathbb{R}$ üzerinde $y_1(t) = t^3$ ve $y_2(t) = t^2 |t|$ olsun. İkisi de $C^2$ sınıfındandır ve $y_2' = 3t|t|$, $y_2'' = 6|t|$ olur. Wronskiyenleri şudur:
$$ t^3 \cdot 3t|t| - 3t^2 \cdot t^2 |t| = 0 \qquad \text{şu değerlerin her biri için: } t . $$
Ama bunlar $\mathbb{R}$ üzerinde bağımsızdır: $t > 0$ için $y_2 = y_1$, $t < 0$ için $y_2 = -y_1$ olduğundan $y_2 = c y_1$ eşitliğini sağlayan bir $c$ sabiti yoktur. @prop:lvar-wronskian-zero gereğince bunlar, $\mathbb{R}$ üzerinde sürekli $p$ ve $q$ ile yazılan aynı $y'' + p y' + q y = 0$ denkleminin iki çözümü olamaz.
:::

::: check chk:lvar-wronskian
1. $W(1, t, t^2)$ değerini hesaplayın.
2. $(0, \infty)$ üzerinde $y'' + \frac{1}{t} y' + q(t) y = 0$ denkleminin iki çözümü için $W(1) = 2$. $W(t)$ değerini bulun.
3. $\sin t$ ve $t \sin t$, $\mathbb{R}$ üzerinde sürekli $p$ ve $q$ ile yazılan aynı $y'' + p(t) y' + q(t) y = 0$ denkleminin çözümleri olabilir mi?
:::
