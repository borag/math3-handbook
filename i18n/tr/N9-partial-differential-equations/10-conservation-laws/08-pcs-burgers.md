---
title: "Viskozite"
source: content/N9-partial-differential-equations/10-conservation-laws/08-pcs-burgers.md
source_hash: "3bfbfbbc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:pcs-entropy kısmında, küçük bir viskoziteyle çözümlerin yakınsadığını varsaydık. Burgers denklemi için bunu ispatlayabiliriz, çünkü
$$ u_t + uu_x = \varepsilon u_{xx} \quad (t > 0) , \qquad u(x, 0) = g(x) $$ {#eq:pcs-viscous-burgers}
probleminin her $\varepsilon > 0$ için açık bir çözümü vardır.

## Genişliği olan bir şok

Önce, biçimi değişmeyen, hızı $s$ olan ve solda $1$'den sağda $0$'a giden bir dalga ararız: $u(x, t) = w(x - st)$. Denklem $-sw' + ww' = \varepsilon w''$'dür. Bir kez integralini alırız: $\varepsilon w' = \frac12 w^2 - sw$; burada sabit $0$'dır, çünkü $w$ ve $w'$ sağda $0$'a yakınsar. Solda $w \to 1$ ve $w' \to 0$'dır, dolayısıyla $s = \frac12$'dir, yani şokun hızıdır. $w' = -\frac{1}{2\varepsilon} w(1 - w)$ denkleminin çözümü, $\xi$'nin bir ötelemesi farkıyla, $w(\xi) = \frac{1}{1 + e^{\xi/(2\varepsilon)}}$'dir. Demek ki şu elde edilir:
$$ u(x, t) = \tfrac12 \Big( 1 - \tanh \frac{x - t/2}{4\varepsilon} \Big) . $$ {#eq:pcs-traveling}
Geçişin genişliği $\varepsilon$ ile orantılıdır (@fig:pcs-viscous). $\varepsilon \to 0$ iken dalga her $x \ne \frac t2$ noktasında şoka yakınsar. $0$'dan $1$'e yükselen bir dalga yoktur: $w(-\infty) = 0$ ve $w(\infty) = 1$ ile aynı hesap $\varepsilon w' = -\frac12 w(1 - w) < 0$ verir, bu bir çelişkidir. Viskozite entropi koşulunu bilir.

::: figure fig:pcs-viscous {fig=n9-pcs-viscous width=0.8}
@eq:pcs-traveling ilerleyen dalgası, $t = 0$ anında, $\varepsilon = 0.2$, $0.1$ ve $0.03$ için, ve şok (ince). Dalganın $0.9$ değerinden $0.1$ değerine inmesi için $4\varepsilon \log 9 = 8.8\varepsilon$ uzunluğu gerekir.
:::

## Cole-Hopf dönüşümü

Denklemin, son kısımlardaki gibi, integralini alırız. $U_x = u$ ve $U_t + \frac12 (U_x)^2 = \varepsilon U_{xx}$ ise $u$, @eq:pcs-viscous-burgers denklemini çözer. Şimdi $\phi = e^{-U/(2\varepsilon)}$ olsun. O zaman $\phi_t = -\frac{\phi}{2\varepsilon} U_t$ ve $\varepsilon\phi_{xx} = -\frac{\phi}{2\varepsilon} (\varepsilon U_{xx} - \frac12 (U_x)^2)$'dir, dolayısıyla $U$'nun denklemi $\phi_t = \varepsilon\phi_{xx}$, yani bir ısı denklemi olur. $u$ cinsinden yerine koyma şudur:
$$ u = -2\varepsilon \frac{\phi_x}{\phi} . $$ {#eq:pcs-cole-hopf}
Bu, Hopf [@hopf1950] ve Cole'un [@cole1951] bulduğu **Cole-Hopf dönüşümü**dür (Cole-Hopf transformation).

::: proposition prop:pcs-cole-hopf (Viskoziteli Burgers denklemi) {lean="none: Mathlib has no Cole-Hopf transform and no differentiation under the integral for this heat convolution"}
$\varepsilon > 0$ olsun, $g$, $|g| \le B$ ile ölçülebilir olsun ve $G(x) = \int_0^x g(y) \, dy$ olsun. $A(y; x, t) = \frac{(x - y)^2}{2t} + G(y)$ ve şu olsun:
$$ u^\varepsilon(x, t) = \frac{\int_{-\infty}^\infty \frac{x - y}{t} \, e^{-A(y; x, t)/(2\varepsilon)} \, dy}{\int_{-\infty}^\infty e^{-A(y; x, t)/(2\varepsilon)} \, dy} \qquad (t > 0) . $$ {#eq:pcs-cole-hopf-solution}
O zaman $u^\varepsilon$'un $t > 0$ için her mertebeden sürekli türevleri vardır, orada @eq:pcs-viscous-burgers denklemini çözer ve $|u^\varepsilon| \le B$'yi sağlar. $g$, $x_0$'da sürekliyse $(x, t) \to (x_0, 0)$ iken $u^\varepsilon(x, t) \to g(x_0)$ olur.
:::

İspat için, ısı denkleminin $e^{-G/(2\varepsilon)}$ verileriyle $\phi$ çözümü alınır. Bu veriler en çok $e^{B|x|/(2\varepsilon)}$'dur, dolayısıyla zaman biriminde bir değişiklikten sonra @thm:pht-cauchy bütün zamanlar için uygulanır. @exr:pcs-cole-hopf-proof adımları içerir.

## Limit

Üsteki $A$ fonksiyonu, $L(q) = \frac12 q^2$ olduğundan, Lax-Oleinik formülünün @eq:pcs-action fonksiyonudur. Sonraki teoremin nedeni budur. $u^\varepsilon(x, t)$ sayısı, $A$'nın en küçük olduğu yerde en büyük olan bir ağırlıkla $\frac{x - y}{t}$'nin ortalamasıdır. Küçük $\varepsilon$ için bütün ağırlık minimum noktasının yakınındadır.

::: theorem thm:pcs-vanishing (Küçük viskozite) {lean="none: needs the Laplace method for the integrals of the Cole-Hopf formula and the Lax-Oleinik formula, which Mathlib does not have"}
$g$ sınırlı ve ölçülebilir olsun, $u^\varepsilon$, @eq:pcs-cole-hopf-solution fonksiyonu olsun ve $u$, @eq:pcs-burgers Burgers denkleminin $g$ verileriyle, @eq:pcs-lax-oleinik ile verilen entropi çözümü olsun. O zaman
$$ u^\varepsilon(x, t) \to u(x, t) \qquad \text{şu durumda: } \varepsilon \to 0 $$ {#eq:pcs-vanishing}
yakınsaması, $t > 0$ ve $x \notin N_t$ olan her $(x, t)$ noktasında, yani $A(\cdot; x, t)$'nin tek bir minimum noktasının olduğu yerde geçerlidir. Her $t$ için bunlar, sayılabilir sayıda nokta dışında bütün $x$'lerdir, dolayısıyla hemen hemen bütün noktalardır. Ayrıca bütün $t > 0$ ve $R > 0$ için $\int_{-R}^R |u^\varepsilon(x, t) - u(x, t)| \, dx \to 0$ olur.
:::

::: proof
$t > 0$ ve $x \notin N_t$'yi sabit tutun. $y_0 = y(x, t)$ minimum noktası ve $A_0 = A(y_0; x, t)$ olsun. $r > 0$ olsun. $|y - y_0| \ge r$ olan ağırlığın ihmal edilebilir hâle geldiğini gösteririz.

$\frac{A(y; x, t) - A_0}{(y - y_0)^2}$ oranı $|y - y_0| \ge r$ için sürekli ve pozitiftir. $|G(y)| \le B|y|$ olduğundan $|y| \to \infty$ iken $\frac{1}{2t}$'ye yakınsar. Demek ki bir $\kappa > 0$ alt sınırı vardır ve şu geçerlidir:
$$ A(y; x, t) - A_0 \ge \kappa(y - y_0)^2 \qquad \text{şunun için: } |y - y_0| \ge r . $$ {#eq:pcs-laplace-lower}
$A$ sürekli olduğundan, $|y - y_0| \le r'$ için $A(y; x, t) - A_0 \le \frac12 \kappa r^2$ olan bir $r' > 0$ vardır.

@eq:pcs-cole-hopf-solution içindeki payı ve paydayı $e^{-A_0/(2\varepsilon)}$'a böleriz. O zaman ağırlık $\rho(y) = e^{-(A(y; x, t) - A_0)/(2\varepsilon)}$'dur ve @eq:pcs-lax-oleinik gereğince $u(x, t) = \frac{x - y_0}{t}$'dir. Demek ki şu elde edilir:
$$ |u^\varepsilon(x, t) - u(x, t)| \le \frac1t \cdot \frac{\int |y - y_0| \, \rho(y) \, dy}{\int \rho(y) \, dy} \le \frac1t \Big( r + \frac{\int_{|y - y_0| \ge r} |y - y_0| \, \rho(y) \, dy}{\int \rho(y) \, dy} \Big) . $$
@eq:pcs-laplace-lower gereğince son pay en çok $2\int_r^\infty ze^{-\kappa z^2/(2\varepsilon)} \, dz = \frac{2\varepsilon}{\kappa} e^{-\kappa r^2/(2\varepsilon)}$'dur. Payda, $r'$'nün seçimi gereğince, en az $2r'e^{-\kappa r^2/(4\varepsilon)}$'dur. Demek ki oran en çok $\frac{\varepsilon}{\kappa r'} e^{-\kappa r^2/(4\varepsilon)}$'dur ve bu, $\varepsilon \to 0$ iken $0$'a yakınsar. Buradan $|u^\varepsilon - u|$'nun üst limiti en çok $\frac rt$'dir. Bu, her $r > 0$ için geçerlidir, dolayısıyla üst limit $0$'dır.

$N_t$ kümesi @thm:pcs-lax-oleinik gereğince sayılabilirdir. $|u^\varepsilon - u| \le 2B$ olduğundan son iddia baskın yakınsaklıktan çıkar.
:::

Demek ki Kruzkov'un eşitsizlikleri, Lax ve Oleinik'in minimumu ve küçük viskozitenin limiti aynı fonksiyonu verir. Bir şokun bir noktasında en az iki minimum noktası vardır ve teorem hiçbir şey söylemez. @ex:pcs-speeds içindeki $1$ ve $0$ verileri için, simetri gereğince, şok üzerinde her $\varepsilon$ için $u^\varepsilon = \frac12$'dir.

::: check chk:pcs-burgers
1. $u_- = 2$'den $u_+ = -2$'ye giden ilerleyen dalgayı bulun. Hızı nedir?
2. $\phi_t = \varepsilon\phi_{xx}$'in $\phi = 1 + e^{(t/4 - x/2)/\varepsilon}$ çözümü için $u^\varepsilon$'u @eq:pcs-cole-hopf ile hesaplayın.
3. $x_0$, $A(\cdot; x_0, t)$'nin iki minimum noktasının olduğu bir nokta olsun. İspat orada neden işlemez?
:::
