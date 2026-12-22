---
title: Dönel yüzeylerde jeodezikler
source: content/G3-curves-and-surfaces/08-geodesics/04-geo-clairaut.md
source_hash: "51fe02bf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Jeodezik denklemleri çok nadiren kapalı biçimde çözülebilir. Bir dönel yüzeyde eksen etrafındaki dönmeler izometridir ve bu simetri, her jeodezik boyunca sabit kalan bir nicelik verir. Bu nicelik, ikinci mertebeden sistemi, integralini alabileceğimiz birinci mertebeden bir denkleme indirger.

Bu kısımda $\mathbf{x}(u, v) = (\varphi(v)\cos u, \varphi(v)\sin u, \psi(v))$ bir dönel yüzeydir ve $\varphi > 0$ olduğundan $r = \varphi(v)$ eksene olan uzaklıktır. Profil eğrisinin birim hızlı olduğunu varsaymıyoruz. O zaman $E = \varphi^2$, $F = 0$ ve $G = \varphi'^2 + \psi'^2$ olur; $G$ yalnızca $v$'ye bağlı bir fonksiyondur ve @eq:egr-christoffel-orthogonal şunu verir:
$$ \Gamma^1_{12} = \frac{\varphi'}{\varphi} , \qquad \Gamma^2_{11} = -\frac{\varphi\varphi'}{G} , \qquad \Gamma^2_{22} = \frac{G'}{2G} , $$ {#eq:geo-revolution-symbols}
diğer üç sembol sıfırdır. $G = 1$ için bunlar @ex:egr-revolution içindeki sembollerdir.

## Clairaut bağıntısı

$\boldsymbol{\gamma}(t) = \mathbf{x}(u(t), v(t))$ birim hızlı bir eğri olsun ve $\theta \in [0, \pi]$, $\boldsymbol{\gamma}'$ ile $\boldsymbol{\gamma}(t)$ noktasından geçen paralel arasındaki, yani $\boldsymbol{\gamma}'$ ile $\mathbf{x}_u$ arasındaki açı olsun. $\langle \boldsymbol{\gamma}', \mathbf{x}_u \rangle = Eu' = \varphi^2 u'$ ve $\lVert \mathbf{x}_u \rVert = \varphi$ olduğundan
$$ \cos\theta = \varphi\,u' , \qquad r\cos\theta = \varphi^2 u' . $$ {#eq:geo-clairaut-angle}

::: theorem thm:geo-clairaut (Clairaut bağıntısı)
$\boldsymbol{\gamma}$, dönel yüzey üzerinde birim hızlı bir jeodezik olsun. O zaman
$$ r\cos\theta = \varphi^2 u' = c $$ {#eq:geo-clairaut-integral}
$\boldsymbol{\gamma}$ boyunca sabittir. Bu eşitliğe **Clairaut bağıntısı** (Clairaut's relation) denir. Tersine, $\varphi^2 u'$ değeri sabit olan ve $t$'nin hiçbir aralığında bir paralel üzerinde kalmayan birim hızlı bir eğri jeodeziktir.
:::

::: proof
@eq:geo-revolution-symbols ile @eq:geo-equations içindeki birinci denklem $u'' + 2(\varphi'/\varphi)\,u'v' = 0$ olur. Bunu $\varphi^2$ ile çarpın. $(\varphi^2)' = 2\varphi\varphi' v'$ olduğundan denklem $(\varphi^2 u')' = 0$ biçimine gelir. Demek ki birinci denklem ancak ve ancak $\varphi^2 u'$ sabitse sağlanır ve @eq:geo-clairaut-angle ile bu, $r\cos\theta$'dır.

Karşıt için birinci denklem sağlanıyor, ikincisini ispatlamalıyız. Eğri birim hızlı olduğundan $\varphi^2 u'^2 + G\,v'^2 = 1$ olur. Bu denklemin türevi şudur:
$$ 2\varphi\varphi' v'\,u'^2 + 2\varphi^2 u'u'' + G' v'^3 + 2G\,v'v'' = 0 . $$
Birinci denkleme göre $\varphi^2 u'' = -2\varphi\varphi'\,u'v'$ olduğundan ikinci terim $-4\varphi\varphi'\,u'^2 v'$ olur ve şu elde edilir:
$$ 2G\,v' \Big( v'' - \frac{\varphi\varphi'}{G}\,u'^2 + \frac{G'}{2G}\,v'^2 \Big) = 0 . $$
Parantez, ikinci denklemin sol tarafıdır. Yani ikinci denklem $v' \ne 0$ olan yerlerde sağlanır. Bir aralıkta $v' = 0$ ise eğri orada bir paraleldir. Aksi hâlde $v' \ne 0$ olan noktalar yoğundur ve süreklilikle ikinci denklem her yerde sağlanır.
:::

::: lean thm:geo-clairaut
:::

Bir meridyende $u' = 0$ olduğundan $c = 0$ olur. Birim hızlı bir $v = v_0$ paralelinde $\theta = 0$ ve $c = \varphi(v_0)$ sabittir, ama @eq:geo-kg-lines içinde gösterildiği gibi bu paralel yalnızca $\varphi'(v_0) = 0$ olduğunda jeodeziktir. Karşıtın paralelleri dışlamasının nedeni budur. $r = 1$ olan silindirde Clairaut bağıntısı $\theta$'nın sabit olduğunu söyler: jeodezikler @prop:geo-cylinder içindeki helislerdir.

@fig:geo-clairaut içindeki resim, ortası dar olan bir yüzeyin bir jeodeziğini gösterir. Jeodezik dar kısma tırmanırken $r$ azalır, bu yüzden $\cos\theta$ artar ve jeodezik paralellere doğru döner.

::: figure fig:geo-clairaut {fig=g3-geo-clairaut width=1.0}
Solda: $\varphi(v) = 1 + 0.35\sin(1.5v)$ ve $\psi(v) = v$ ile verilen dönel yüzeyin $v = -2$ ile $v = 2$ arasındaki bir jeodeziği ve bir noktada jeodezikle paralel arasındaki $\theta$ açısı. Sağda: jeodezik boyunca, $s$ yay uzunluğunun fonksiyonları olarak, $r$ yarıçapı, $\theta$'nın kosinüsü ve sabit kalan $r\cos\theta$ çarpımı. Bilgisayar @eq:geo-equations denklemini @alg:geo-integrate içindeki Runge-Kutta yöntemiyle çözdü ve hızın $1$, $r\cos\theta$'nın da $10^{-9}$ doğrulukla sabit kaldığını kontrol etti.
:::

## Sabitten jeodezikler

Clairaut bağıntısı, bir jeodeziğin nereye gidebileceğini söyler. $\lvert \cos\theta \rvert \le 1$ olduğundan, $c$ sabitli bir jeodezik $r \ge \lvert c \rvert$ bölgesinde kalır ve $r = \lvert c \rvert$ olan yerde paralele teğettir. $\varphi^2 u' = c$ ve $\varphi^2 u'^2 + G\,v'^2 = 1$ denklemlerinden şu bulunur:
$$ u' = \frac{c}{\varphi^2} , \qquad v'^2 = \frac{\varphi^2 - c^2}{G\,\varphi^2} . $$ {#eq:geo-clairaut-speeds}
Demek ki $r > \lvert c \rvert$ olan her aralıkta $v$ monotondur ve orada iz, şu koşulu sağlayan bir $u(v)$ fonksiyonunun grafiğidir:
$$ \frac{du}{dv} = \pm \frac{c\,\sqrt{G}}{\varphi\,\sqrt{\varphi^2 - c^2}} . $$ {#eq:geo-clairaut-quadrature}
$\varphi(v_1) = \lvert c \rvert \ne 0$ ve $\varphi'(v_1) \ne 0$ olan bir noktada $v' = 0$ olur ve @eq:geo-equations içindeki ikinci denklem şunu verir:
$$ v'' = \frac{\varphi\varphi'}{G}\,u'^2 = \frac{c^2\,\varphi'}{\varphi^3\,G} \ne 0 . $$ {#eq:geo-turning}
Yani $v$ orada kesin bir minimuma ya da maksimuma sahiptir ve jeodezik $r = \lvert c \rvert$ paraleline değip geri döner. $v''$'nün işareti $\varphi'$'nün işaretidir, bu yüzden jeodezik yüzeyin daha geniş kısmına doğru geri döner.

## Simit

$\varphi(v) = A + R\cos v$ ve $\psi(v) = R\sin v$ ile verilen, $A > R > 0$ olan simitte $r$ yarıçapı iç ekvatorda $A - R$'den dış ekvatorda $A + R$'ye kadar değişir. Clairaut bağıntısı jeodezikleri $c$ sabitlerine göre ayırır. Gerekirse bir yansımayla $c \ge 0$ alalım.

$c = 0$ ise jeodezik bir meridyen çemberidir. $c < A - R$ ise her yerde $r > c$ olur ve @eq:geo-clairaut-speeds ile $v'^2 \ge ((A - R)^2 - c^2)/(R^2(A + R)^2) > 0$ bulunur. Yani $v$ monotondur ve hızı alttan sınırlıdır; jeodezik tüpün çevresine defalarca, delikten geçerek ve dışarıdan dolanır. $A - R < c < A + R$ ise jeodezik, $\varphi(v) = c$ olan iki paralel arasında, $r \ge c$ olan dış kısımda kalır. Bu paralellerde $\varphi' = -R\sin v \ne 0$ olduğundan, @eq:geo-turning ile jeodezik her birinde geri döner. İkisi arasında salınır ve iç ekvatora hiç ulaşmaz. $c = A + R$ ise jeodezik dış ekvatordur. $c = A - R$ ise jeodezik iç ekvatordur ya da ona hiç ulaşmaz: iç ekvatora değen bir jeodezik orada ona teğet olurdu ve teklik gereğince ekvatorun kendisi olurdu.

Bölümün başındaki @fig:geo-opening içindeki resim, $A = 2$ ve $R = 0.8$ olan simitte aynı noktadan on iki yönde çıkan her iki türü de gösterir. Paralelin yönüne yakın başlayanların $c$ değeri $r$'ye yakındır ve dış kısımda salınırlar. Meridyenin yönüne yakın başlayanların $c$ değeri küçüktür ve delikten geçerek dolanırlar.

::: check chk:geo-clairaut
1. Birim kürenin bir jeodeziğinin Clairaut sabiti $c = 1/2$'dir. Ulaştığı en yüksek enlem nedir? Hangi büyük çemberdir?
2. Clairaut bağıntısı silindirin jeodeziklerini neden hemen verir?
3. $A = 2$ ve $R = 0.8$ olan simitte bir jeodezik dış ekvatordan, onunla $\theta$ açısı yaparak başlıyor. Hangi $\theta$ için iç ekvatora ulaşır?
:::
