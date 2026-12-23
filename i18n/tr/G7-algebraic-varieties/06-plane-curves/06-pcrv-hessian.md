---
title: "Büküm noktaları ve Hesse eğrisi"
source: content/G7-algebraic-varieties/06-plane-curves/06-pcrv-hessian.md
source_hash: "55533963"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Fazla iyi oturan teğetler

Pürüzsüz bir noktada teğet doğru eğriyle en az $2$ mertebesiyle kesişir (@prop:pcrv-lines). $y = x^3 - 3x$ kübiğinin $(a, b)$'deki teğetinin eğimi $3a^2 - 3$'tür ve bu teğet boyunca şunu elde ederiz:
$$ (a + t)^3 - 3(a + t) - b - (3a^2 - 3)t = 3at^2 + t^3 . $$
$a \ne 0$ için, $\operatorname{char} k \ne 3$ ise, mertebe $2$'dir. $a = 0$ için $3$'tür.

Bir $F$ eğrisinin *büküm noktası*, $F$'nin öyle bir $p$ pürüzsüz noktasıdır ki $L$ teğet doğrusu $F$ ile $p$'de en az $3$ mertebesiyle kesişir ya da $F$'nin bir bileşenidir. $F$'nin katlı çarpanı yoksa bu, $\operatorname{ord}_p(L) \ge 3$ demektir.

$F$'nin ikinci türevleri simetrik bir matris oluşturur. $x, y, z$ için $x_1, x_2, x_3$ ile şunu yazarız:
$$ H(F) = \left( \frac{\partial^2 F}{\partial x_i\,\partial x_j} \right)_{1 \le i, j \le 3} , \qquad h_F = \det H(F) . $$

::: definition def:pcrv-hessian (Hesse eğrisi)
$F$, derecesi $d \ge 2$ olan bir eğri olsun. $h_F$ polinomu $0$ ya da derecesi $3(d - 2)$ olan bir formdur. Sabit değilse $F$'nin **Hesse eğrisi**ni (Hessian curve) tanımlar.
:::

::: lean def:pcrv-hessian
:::

Bir $A$ koordinat değişikliğinde zincir kuralı $H(F \circ A) = A^{\mathsf{T}}\,(H(F) \circ A)\,A$ verir. Demek ki
$$ h_{F \circ A} = (\det A)^2 \; h_F \circ A , $$ {#eq:pcrv-hessian-change}
ve Hesse eğrisi $F$ ile birlikte taşınır.

::: theorem thm:pcrv-hessian (Büküm noktaları ve Hesse determinantı) {lean="none: Mathlib has the Euler identity, but not the flexes of a plane curve as points where the tangent meets with order at least 3, so their relation to the Hessian has no statement there"}
$F$, derecesi $d \ge 2$ olan bir eğri olsun ve $k$'de $2(d - 1) \ne 0$ olsun. Bu, $\operatorname{char} k = 0$ ya da $\operatorname{char} k > d$ ise geçerlidir.

1. $F$'nin pürüzsüz bir $p$ noktası ancak ve ancak $h_F(p) = 0$ ise bir büküm noktasıdır.
2. $F$'nin her tekil noktasında $h_F$ Hesse determinantı $0$'dır.
:::

::: proof
$p = [a]$ olsun. $H$, $H(F)$ matrisinin $a$'daki değeri ve $\nabla F$, birinci türevlerin $a$'daki satırı olsun. Bu türevler derecesi $d - 1$ olan formlardır, dolayısıyla onlar için Euler özdeşliği şunu söyler:
$$ a^{\mathsf{T}} H = (d - 1)\,\nabla F . $$ {#eq:pcrv-euler-second}
$p$ tekilse $\nabla F = 0$'dır. Demek ki $a \ne 0$ ile $a^{\mathsf{T}}H = 0$ ve $\det H = 0$ olur. Bu, 2. maddedir.

$p$ pürüzsüz olsun. Teğet doğru $\nabla F \cdot v = 0$ olan $[v]$ noktalarından oluşur. $\nabla F \cdot a = dF(a) = 0$ olduğundan $a$'yı içerir. $a, v_0$, $k^3$'teki bu düzlemin bir tabanı olacak biçimde bir $v_0$ ve bu düzlemin dışında bir $w$ vektörü seçin. O zaman $\beta = (d - 1)\,\nabla F \cdot w \ne 0$'dır. @eq:pcrv-euler-second gereğince $a^{\mathsf{T}}Ha = 0$, $a^{\mathsf{T}}Hv_0 = 0$ ve $a^{\mathsf{T}}Hw = \beta$'dır. $B$, sütunları $a, v_0, w$ olan matris olsun. $\gamma = v_0^{\mathsf{T}}Hv_0$ ile şunu elde ederiz:
$$ B^{\mathsf{T}}HB = \begin{pmatrix} 0 & 0 & \beta \\ 0 & \gamma & * \\ \beta & * & * \end{pmatrix} , \qquad (\det B)^2 \det H = -\beta^2\gamma . $$
Demek ki ancak ve ancak $\gamma = 0$ ise $h_F(p) = 0$ olur.

Teğet doğru üzerinde $2$. dereceye kadar Taylor formülü şudur:
$$ F(a + tv_0) = F(a) + t\,\nabla F \cdot v_0 + \tfrac{1}{2}t^2\,v_0^{\mathsf{T}}Hv_0 + \cdots = \tfrac{1}{2}\gamma t^2 + (\text{derecesi en az şu olan terimler: } 3) . $$
Bu nedenle $\gamma = 0$, $F$'nin teğet doğru üzerinde $p$'de en az $3$ mertebesiyle ya da özdeş olarak sıfır olması demektir.
:::

::: corollary cor:pcrv-flex (Büküm noktalarının varlığı) {lean="none: Mathlib has no flexes of plane curves and no Bezout's theorem, which the existence of a flex needs"}
$F$, derecesi $d \ge 3$ olan pürüzsüz bir eğri olsun ve $k$'de $2(d - 1) \ne 0$ olsun. O zaman $F$'nin bir büküm noktası vardır.
:::

::: proof
$h_F = 0$ ise her nokta bir büküm noktasıdır. Değilse $h_F$, derecesi $3(d - 2) \ge 3$ olan bir formdur. Üç değişkenli, derecesi pozitif olan iki formun $\mathbb{P}^2$'de ortak bir sıfırı vardır (@cor:vdim-many-equations). $F$ ve $h_F$'nin ortak bir sıfırı $F$'nin pürüzsüz bir noktasıdır, dolayısıyla bir büküm noktasıdır.
:::

::: example ex:pcrv-fermat (Dokuz büküm noktası)
$\operatorname{char} k \ne 2, 3$ ve $F = x^3 + y^3 + z^3$ olsun. $3x^2, 3y^2, 3z^2$ türevlerinin ortak sıfırı yoktur, dolayısıyla $F$ pürüzsüzdür. $H(F)$ matrisi köşegendir ve $h_F = 216\,xyz$'dir. Demek ki büküm noktaları, eğrinin $xyz = 0$ olan noktalarıdır. $x = 0$ için bunlar $\varepsilon^3 = 1$ olan $[0 : 1 : -\varepsilon]$ noktalarıdır. Aynısı $y = 0$ ve $z = 0$ için de geçerlidir ve hiçbir noktanın iki koordinatı birden sıfır olmaz. Bu, dokuz büküm noktası verir. Hesse eğrisi bir üçgendir ve her kenarı bunlardan üçünü içerir.

Büküm noktalarından üçü gerçektir: $[0 : 1 : -1]$, $[1 : 0 : -1]$ ve $[1 : -1 : 0]$. Bunlar $x + y + z = 0$ doğrusu üzerindedir.
:::

@fig:pcrv-hessian içinde Hesse eğrisi bir üçgen değildir.

::: figure fig:pcrv-hessian {fig=g7-pcrv-hessian width=0.68}
$x^3 + y^3 + z^3 + 3\lambda xyz$ ailesinden pürüzsüz bir kübik ve onun, kesikli çizilen Hesse eğrisi, gerçek bir afin parçada. Gerçek olan üç büküm noktasında kesişirler ve bunlar bir doğru üzerindedir. Öteki altı büküm noktası gerçek değildir.
:::

$\operatorname{char} k \ne 2, 3$ olsun ve $F = x^3 + y^3 + z^3 + 3\lambda xyz$, @fig:pcrv-hessian içindeki kübik olsun. Hesse determinantı aynı aileye aittir:
$$ h_F = -54\lambda^2(x^3 + y^3 + z^3) + 54(4 + \lambda^3)\,xyz . $$ {#eq:pcrv-hesse-family}
$F$ üzerinde $x^3 + y^3 + z^3 = -3\lambda xyz$'dir, dolayısıyla orada $h_F = 216(1 + \lambda^3)\,xyz$'dir. $\lambda^3 \ne -1$ için ortak noktalar yine @ex:pcrv-fermat örneğindeki dokuz noktadır.

::: pitfall pit:pcrv-small-characteristic (Küçük karakteristikte Hesse determinantı)
$\operatorname{char} k = 3$ ve $F = yz^3 - x^2z^2 - x^4$, yani $y = x^2 + x^4$'ün eğrisi olsun. Burada $d = 4$'tür, dolayısıyla $k$'de $d - 1 = 0$'dır. $\partial F/\partial y = z^3$ türevinin türevleri $0$, $0$ ve $3z^2 = 0$'dır. Demek ki $H(F)$'nin sıfırlardan oluşan bir satırı vardır ve $h_F = 0$'dır. Ama hiçbir $(a, b)$ noktası bir büküm noktası değildir: teğet boyunca derecesi $2$ olan terimler $(1 + 6a^2)t^2 = t^2$'dir. Karakteristik $2$'de simetrik $H(F)$ matrisinin köşegeni her $F$ için $0$'dır, dolayısıyla her eğri için $h_F = 0$'dır.
:::

::: check chk:pcrv-hessian
1. $\operatorname{char} k \ne 2$ ise pürüzsüz bir koniğin büküm noktası olmadığını Hesse determinantıyla gösterin.
2. $\operatorname{char} k \ne 2, 3$ için $yz^2 = x^3$'ün büküm noktalarını bulun. Eğri pürüzsüz müdür?
3. Bir $F$ eğrisi $L$ doğrusunu bir bileşen olarak içerir. $k$'de $2(d - 1) \ne 0$ ise $L$ neden $h_F$'yi böler?
:::
