---
title: Koni programları
source: content/C4-optimization/09-interior-point/07-ipm-conic.md
source_hash: "5edff930"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir doğrusal program $x \ge 0$ ister, yani $x \in \mathbb{R}^n_+$. Ortantı kapalı bir dışbükey $K$ konisiyle değiştirin. “$Ax = b$ ve $x \in K$ koşulları altında $\langle c, x \rangle$ değerini minimize edin” problemi, @def:cvxs-dual-cone içindeki dual koni ile, “$c - A^{\mathsf T} y \in K^*$ koşulu altında $\langle b, y \rangle$ değerini maksimize edin” dual problemine sahiptir. Zayıf dualite, doğrusal programlardakiyle aynı akıl yürütmeyle geçerlidir: $\langle c, x \rangle - \langle b, y \rangle = \langle x, c - A^{\mathsf T} y \rangle \ge 0$. @eq:cvxs-soc içindeki ikinci mertebeden $\mathcal{Q}_n$ konisi ve $\mathbb{S}^n_+$ konisi öz-dualdir (@prop:cvxs-self-dual) ve @fig:ipm-cones ikisini de gösterir.

::: figure fig:ipm-cones {fig=c4-ipm-cones width=1}
(a) $t = 1$ düzleminde kesilmiş ikinci mertebeden $\mathcal{Q}_2$ konisi. (b) $\left[\begin{smallmatrix} x & y \\ y & z \end{smallmatrix}\right]$ pozitif yarı tanımlı matrislerinin konisi; $(x, y, z)$ koordinatlarında çizilmiş ve $x + z = 2$ düzleminde kesilmiştir. $u = \frac12 (x + z)$ ve $v = \frac12 (x - z)$ ile, $x, z \ge 0$ ve $xz \ge y^2$ koşulları $u \ge 0$ olmak üzere $v^2 + y^2 \le u^2$ biçimini alır. Yani (b) konisi, (a) konisinin $45$ derece döndürülmüş hâlidir.
:::

## Yarı tanımlı programlar

::: definition def:ipm-sdp (Yarı tanımlı program)
$C, A_1, \dots, A_m \in \mathbb{S}^n$ ve $b \in \mathbb{R}^m$ olsun; $\langle X, Y \rangle = \operatorname{tr}(XY)$ alınır. Şu probleme **yarı tanımlı program** (semidefinite program) denir:
$$ \text{minimize edin: } \langle C, X \rangle \quad \text{kısıtlar:} \quad \langle A_i, X \rangle = b_i \ (i = 1, \dots, m) , \quad X \succeq 0 , $$ {#eq:ipm-sdp}
ve duali şudur:
$$ \text{maksimize edin: } \langle b, y \rangle \quad \text{kısıtlar:} \quad S = C - \sum_{i=1}^m y_i A_i \succeq 0 . $$ {#eq:ipm-sdp-dual}
:::

::: lean def:ipm-sdp
:::

Doğrusal program, köşegen matrisler durumudur. Dual biçim, $y$'nin afin bir fonksiyonunun $\mathbb{S}^n_+$ içinde değer aldığını söyler. Bu, bir doğrusal matris eşitsizliğidir.

::: theorem thm:ipm-sdp-duality (Yarı tanımlı programlar için dualite) {lean="none: the second part needs strong duality for semidefinite programs, which Mathlib does not have"}
1. $X$, @eq:ipm-sdp için ve $y$, @eq:ipm-sdp-dual için olurlu ise $\langle C, X \rangle - \langle b, y \rangle = \langle X, S \rangle \ge 0$ olur.
2. İki problemin de $X \succ 0$ ve $S \succ 0$ olan kesin olurlu noktaları varsa, ikisinin de çözümü vardır ve değerleri eşittir.
:::

::: proof
1. $\langle b, y \rangle = \sum_i y_i \langle A_i, X \rangle$ olduğundan fark $\langle C - \sum_i y_i A_i, X \rangle = \operatorname{tr}(SX)$ olur. @thm:spec-square-root içindeki karekök ile $\operatorname{tr}(SX) = \operatorname{tr}(S^{1/2} X S^{1/2}) \ge 0$ bulunur, çünkü $S^{1/2} X S^{1/2}$ pozitif yarı tanımlıdır. 2. Bu, Slater türünden bir koşul altında koni programlarının güçlü dualitesinin bir durumudur [@boyd2004, Kısım 5.9]; ayrıca bkz. [@vandenberghe1996].
:::

Kesin olurluluk yoksa değerler farklı olabilir ya da bir değere ulaşılmayabilir. Bu, doğrusal programlarda hiç olmaz. İki örnek, sınıfın kapsamını gösterir. $A \in \mathbb{S}^n$ matrisinin en büyük özdeğeri, “$tI - A \succeq 0$ koşulu altında $t$ değerini minimize edin” probleminin değeridir. Bu problemin duali “$\operatorname{tr} X = 1$, $X \succeq 0$ koşulları altında $\operatorname{tr}(AX)$ değerini maksimize edin” problemidir (@exr:ipm-lambda-max-dual). Bölüm 4'teki bölüntüleme probleminin @eq:ldual-partition-dual duali, “$W + \operatorname{diag} \nu \succeq 0$ koşulu altında $-\sum_i \nu_i$ değerini maksimize edin” problemidir. Bu, $y = \nu$, $b = -e$, $C = W$ ve $A_i = -e_i e_i^{\mathsf T}$ ile @eq:ipm-sdp-dual problemidir. Dolayısıyla duali şudur:
$$ \text{minimize edin: } \langle W, X \rangle \quad \text{kısıtlar:} \quad X_{ii} = 1 \ (i = 1, \dots, n) , \quad X \succeq 0 . $$
Her $x \in \{ -1, 1 \}^n$ için $X = x x^{\mathsf T}$ matrisi olurludur ve $\langle W, X \rangle = \langle x, Wx \rangle$ olur. Yani bu program, $X$'in rankının $1$ olması koşulu kaldırılmış bölüntüleme problemidir. İki program da $X = I$ ve büyük bir $\nu$ ile kesin olurludur. Bu yüzden her birinin değeri, Bölüm 4'teki $d^* \approx -95.45$ değeridir. Bir çizgenin Shannon kapasitesini sınırlayan L. Lovász'ın teta sayısı da bir yarı tanımlı programın değeridir [@lovasz1979a].

## İkinci mertebeden koni programları

Doğrusal denklemler ve $\lVert A_i x + b_i \rVert \le \langle c_i, x \rangle + d_i$ kısıtları altında doğrusal bir fonksiyonu minimize eden probleme **ikinci mertebeden koni programı** (second-order cone program) denir. Böyle her kısıt, $x$'in afin bir görüntüsünü bir $\mathcal{Q}_{k}$ konisine yerleştirir. Doğrusal program, $A_i = 0$ durumudur ve dışbükey kuadratik bir kısıt bu biçimde yazılabilir. Belirsiz matrisli en küçük kareler bir örnektir. $A$ matrisi, spektral normda $\lVert \Delta \rVert \le \rho$ olan bir $\Delta$ hatası farkıyla bilinsin ve en kötü artık minimize edilsin. $Ax \ne b$ ve $x \ne 0$ için şu olur:
$$ \max_{\lVert \Delta \rVert \le \rho} \lVert (A + \Delta) x - b \rVert = \lVert Ax - b \rVert + \rho \lVert x \rVert . $$
Üçgen eşitsizliği “$\le$” yönünü verir. $u = (Ax - b)/\lVert Ax - b \rVert$ olmak üzere $\Delta = \rho \, u x^{\mathsf T} / \lVert x \rVert$ eşitliği verir. Problem o zaman “$\lVert Ax - b \rVert \le t_1$ ve $\lVert x \rVert \le t_2$ koşulları altında $t_1 + \rho t_2$ değerini minimize edin” olur ve bu bir ikinci mertebeden koni programıdır.

## Koniler için engeller

$\mathbb{R}^n_+$ konisinin engeli $-\sum_j \log x_j$ fonksiyonudur. Öbür iki koninin engelleri de aynı türdendir.

::: proposition prop:ipm-socp-barrier (İki koninin engelleri) {lean="none: Mathlib has no convexity result for the logarithm of the determinant"}
1. $\varphi(x, t) = -\log (t^2 - \lVert x \rVert^2)$ fonksiyonu $\mathcal{Q}_n$ konisinin iç kısmında dışbükeydir ve $s > 0$ için $\varphi(sx, st) = \varphi(x, t) - 2 \log s$ olur.
2. $\varphi(X) = -\log \det X$ fonksiyonu pozitif tanımlı matrisler üzerinde dışbükeydir ve $\varphi(sX) = \varphi(X) - n \log s$ olur.
:::

::: proof
1. $t^2 - \lVert x \rVert^2 = t \, (t - \lVert x \rVert^2/t)$ yazın. $\lVert x \rVert^2/t$ fonksiyonu, $\lVert x \rVert^2$ fonksiyonunun perspektifidir ve @prop:cvxf-perspective gereğince dışbükeydir. Böylece $t - \lVert x \rVert^2/t$ içbükey ve pozitiftir. $-\log$ dışbükey ve azalan olduğundan, bunun $-\log$'u @prop:cvxf-composition gereğince dışbükeydir. Dışbükey $-\log t$ terimini ekleyin. 2. Dışbükeylik @exr:ipm-logdet-self-concordant alıştırmasıdır. İki maddede de ölçekleme kuralı, $\det(sX) = s^n \det X$ ve $(st)^2 - \lVert sx \rVert^2 = s^2 (t^2 - \lVert x \rVert^2)$ eşitliklerinden çıkar.
:::

$\varphi(s x) = \varphi(x) - \vartheta \log s$ özelliğine sahip bir engelin parametresi $\vartheta$'dır: $\mathbb{R}^n_+$ için $n$, $\mathcal{Q}_n$ için $2$ ve $\mathbb{S}^n_+$ için $n$ olur. $s = 1$ noktasında türev almak $\langle \nabla \varphi(x), x \rangle = -\vartheta$ verir. Bir koni programının merkezî yolunun bir $x^*(t)$ noktasında, optimallik koşulu bir $y$ için $t(c - A^{\mathsf T} y) = -\nabla \varphi(x)$ biçimindedir. Üç koni için $-\nabla \varphi(x)$, $K^*$ içindedir: bu vektör $X^{-1} e$, $X^{-1}$ ya da $2(-x, t)/(t^2 - \lVert x \rVert^2)$ olur. Böylece $y$ dual olurludur ve boşluk şudur:
$$ \langle x, c - A^{\mathsf T} y \rangle = -\frac{\langle x, \nabla \varphi(x) \rangle}{t} = \frac{\vartheta}{t} . $$
Koni çarpımlarında parametreler toplanır ve $\vartheta$, @thm:ipm-central-path-gap içindeki $m$'nin yerini alır. Üç engel de öz-uyumludur ve yol izleme yöntemleri, Newton adımlarının sayısı için $O(\sqrt \vartheta \log(1/\varepsilon))$ sınırıyla aynen aktarılır [@nesterov1994].

::: check chk:ipm-conic
$\left[\begin{smallmatrix} t & -1 \\ -1 & t \end{smallmatrix}\right] \succeq 0$ koşulunun ancak ve ancak $t \ge 1$ ise sağlandığını ve dolayısıyla $A = \left[\begin{smallmatrix} 0 & 1 \\ 1 & 0 \end{smallmatrix}\right]$ matrisinin en büyük özdeğerinin $1$ olduğunu gösterin. $\operatorname{tr} X = 1$ ve $\operatorname{tr}(AX) = 1$ olan bir $X \succeq 0$ matrisi bulun ve böylece bu değer için bir sertifika elde edin.
:::
