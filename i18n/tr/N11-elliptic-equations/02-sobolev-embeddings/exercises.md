---
title: "Alıştırmalar"
source: content/N11-elliptic-equations/02-sobolev-embeddings/exercises.md
source_hash: "fecfdaf2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:esm-pairs {level=1}
$(n, p) = (2, 1)$, $(3, 1)$, $(3, 2)$, $(4, 2)$ ve $(5, 3)$ için $p^*$'ı hesaplayın. $n$ boyutunda hangi $p$ için $p^* = 2$'dir?
:::

::: exercise exr:esm-holder-plane {level=1}
Morrey eşitsizliği $W^{1,4}(\mathbb{R}^2)$ için hangi Hölder üssünü verir? Bir $U \subset \mathbb{R}^2$ Lipschitz bölgesi için $W^{2,4}(U)$ hangi $C^{m,\gamma}(\bar U)$ uzayının içindedir?
:::

::: exercise exr:esm-h1-space {level=1}
$H^1(\mathbb{R}^3) \subset L^q(\mathbb{R}^3)$ olan bütün $q \ge 1$'leri bulun. Öteki her $q$ için, $H^1(\mathbb{R}^3)$'te olup $L^q(\mathbb{R}^3)$'te olmayan bir fonksiyon verin.
:::

::: exercise exr:esm-interval {level=1}
$U = (0, L)$ için $\lVert u - u_U \rVert_{L^2(U)} \le C \lVert u' \rVert_{L^2(U)}$ eşitsizliğindeki en iyi $C$ sabitini ve sabit olmayan, eşitliği veren bir fonksiyon bulun.
:::

::: exercise exr:esm-box {level=2}
1. @eq:esm-shadows eşitsizliğinin, kenarları $a_1, \dots, a_n$ olan bir kutu için eşitlik olduğunu gösterin.
2. $\mathbb{R}^3$'ün birim yuvarı için iki tarafı hesaplayın.
:::

::: exercise exr:esm-plane {level=2}
$u \in C_c^1(\mathbb{R}^2)$ olsun. $\int u^2 \, dx \le \frac14 \int |\partial_1 u| \, dx \int |\partial_2 u| \, dx$ olduğunu Loomis ve Whitney lemması olmadan ispatlayın. $\lVert u \rVert_{L^2} \le \frac{1}{2\sqrt2} \lVert \nabla u \rVert_{L^1}$ olduğu sonucunu çıkarın.
:::

::: exercise exr:esm-strip {level=2}
$S = \mathbb{R} \times (0, 1)$ olsun. $u \in H_0^1(S)$ için $\lVert u \rVert_{L^2(S)} \le \frac1\pi \lVert \nabla u \rVert_{L^2(S)}$ olduğunu ve $2 \le q < \infty$ için $H_0^1(S)$'nin $L^q(S)$'nin içinde olduğunu gösterin. Sonra bu gömmelerin hiçbirinin kompakt olmadığını gösterin.
:::

::: exercise exr:esm-nash {level=2}
$n \ge 3$ olsun. $\mathbb{R}^n$ üzerindeki test fonksiyonları için Nash eşitsizliğini ispatlayın:
$$ \lVert u \rVert_{L^2}^{1 + 2/n} \le K_{n,2} \, \lVert \nabla u \rVert_{L^2} \, \lVert u \rVert_{L^1}^{2/n} . $$
İki tarafın aynı biçimde ölçeklendiğini kontrol edin.
:::

::: exercise exr:esm-zero-set {level=2}
@prop:esm-zero-set önermesini ispatlayın.
:::

::: exercise exr:esm-differentiable {level=3}
$p > n$ olsun ve $u \in W^{1,p}(\mathbb{R}^n)$ sürekli olsun.

1. Hemen her $x$ için $r \to 0$ iken $r^{-n} \int_{B_r(x)} |\nabla u(z) - \nabla u(x)|^p \, dz \to 0$ olduğunu gösterin.
2. Böyle bir $x$ için, $x$'in yakınında, Morrey eşitsizliğini $w(y) = u(y) - u(x) - \nabla u(x) \cdot (y - x)$'e uygulayın. $u$'nun $x$'te klasik anlamda, $\nabla u(x)$ gradyanıyla, türevlenebilir olduğu sonucunu çıkarın.
:::

::: exercise exr:esm-radial {level=3}
$n \ge 2$ olsun ve $H$, radyal test fonksiyonlarının $H^1(\mathbb{R}^n)$'deki kapanışı olsun.

1. $u \in H$ için, hemen her $x$ için $|x|^{n-1} u(x)^2 \le \frac{2}{n \omega_n} \lVert u \rVert_{L^2} \lVert \nabla u \rVert_{L^2}$ olduğunu gösterin.
2. $2 < q < 2^*$ için $H \to L^q(\mathbb{R}^n)$ gömmesinin kompakt olduğunu gösterin; burada $n = 2$ için $2^* = \infty$'dur.
3. Simetri, kompaktlığı yitirmenin hangi yolunu kapatır? Gömme $q = 2$ için kompakt mıdır?
:::

::: exercise exr:esm-convex {level=3}
$K \subset \mathbb{R}^n$ açık, sınırlı ve dışbükey, çapı $d$ olsun ve $1 \le p < \infty$ olsun. $u \in W^{1,p}(K)$ için $\lVert u - u_K \rVert_{L^p(K)} \le 2^{n/p} d \, \lVert \nabla u \rVert_{L^p(K)}$ olduğunu ispatlayın. Pürüzsüz $u$ için $|u(x) - u(y)|^p \le d^p \int_0^1 |\nabla u(x + t(y - x))|^p \, dt$'den başlayın. $t \ge \frac12$ almanın yettiğini gösterin ve sonra $y$ yerine $z = x + t(y - x)$ değişkenine geçin.
:::

::: exercise exr:esm-iso-constant {level=3}
1. @eq:esm-isoperimetric içindeki sabiti @eq:esm-ball-quotient en iyi sabitine bölün. Bu oranı $n = 2$ ve $n = 3$ için hesaplayın ve $n \to \infty$ için limitini bulun.
2. İspatların üzerinden yeniden geçin ve $|E|^{(n-1)/n} \le \frac12 \prod_{i=1}^n \big( \int_{\partial E} |\nu_i| \, dS \big)^{1/n}$ olduğunu gösterin. Bu, hangi basit cisim için bir eşitliktir?
:::

::: exercise exr:esm-trudinger-sharp {level=3}
$k \ge 2$ için, $n \ge 2$ olan $\mathbb{R}^n$'nin birim yuvarı üzerinde $w_k(x) = (n \omega_n \log k)^{-1/n} \min \big( \log \frac{1}{|x|}, \log k \big)$ olsun.

1. $w_k \in W_0^{1,n}(B_1)$ ve $\lVert \nabla w_k \rVert_{L^n} = 1$ olduğunu gösterin.
2. $\beta > \frac{n}{n-1}$ ve $c > 0$ olsun. $\int_{B_1} \exp(c \, w_k^\beta) \, dx$'in $k$'ye göre sınırlı olmadığını gösterin.
3. $\beta = \frac{n}{n-1}$ olsun. Aynı akıl yürütme hangi $c$ için integrallerin sınırlı olmadığını gösterir?
:::

::: exercise exr:esm-talenti {level=4 source=talenti1976}
Talenti, izoperimetrik eşitsizlikle, $u$, $|x|$'in azalan bir fonksiyonuysa @eq:esm-best-constant içindeki supremumun değişmediğini gösterir. Bunu doğru kabul edin ve $n = 3$ olsun. $u \ge 0$ böyle bir fonksiyon olsun; Lipschitz, kompakt destekli olsun ve $0$ olmasın.

1. $r = e^s$ ile $u(r) = e^{-s/2} v(s)$ koyun. $A = \int_{\mathbb{R}} (v'^2 + \frac14 v^2) \, ds$ ve $B = \int_{\mathbb{R}} v^6 \, ds$ ile $\int |\nabla u|^2 \, dx = 4\pi A$ ve $\int u^6 \, dx = 4\pi B$ olduğunu gösterin.
2. $m = \max v$ olsun. $A \ge \frac{B}{4m^4} + \frac{\pi m^2}{4}$ olduğunu ispatlamak için, $g(t) = \frac t2 \sqrt{1 - t^4/m^4}$ ile $v'^2 + g(v)^2 \ge 2 |v'| \, g(v)$'yi kullanın.
3. $A^3 \ge \frac{27 \pi^2}{256} B$ olduğu sonucunu çıkarın ve $S_3$ ile karşılaştırın. 2\. maddede hangi $v$ için eşitlik vardır?
:::

::: exercise exr:esm-rellich {level=4 source=rellich1930}
Rellich teoremini 1930'da, Kolmogorov ve Riesz teoreminden önce ispatladı. Onu küçük küpler üzerindeki ortalamalarla ispatlayın. $U$ sınırlı olsun ve $(u_j)$, $0$ ile genişletilmiş olarak, $H_0^1(U)$'da sınırlı olsun.

1. $Q$, kenarı $h$ olan bir küp olsun. $u \in H^1(Q)$ için $\int_Q u^2 \, dx \le h^{-n} \big( \int_Q u \, dx \big)^2 + 2^n n h^2 \int_Q |\nabla u|^2 \, dx$ olduğunu gösterin. @exr:esm-convex alıştırmasını kullanın.
2. Kenarları $h = 1, \frac12, \frac14, \dots$ olan ızgaraların bütün $Q$ küpleri için $\int_Q u_j \, dx$'in yakınsadığı bir alt dizi bulun.
3. Bu alt dizinin $L^2(U)$'da yakınsadığını gösterin.
:::

::: exercise exr:esm-compute-dumbbell {level=2 compute=true}
İki birim kare, uzunluğu $1$ ve genişliği $w$ olan bir koridorla birleştirilmiştir. Kenarı $\frac{1}{64}$ olan hücrelerle, $w = \frac14, \frac18, \frac1{16}$ için ilk $\lambda > 0$ Neumann özdeğerini ve Poincaré-Wirtinger eşitsizliğinin $\lambda^{-1/2}$ sabitini hesaplayın. @eq:esm-dumbbell ile karşılaştırın. $\frac{\lambda}{2w}$ bir limite yakınsar mı?
:::

::: exercise exr:esm-lean-exponent {level=2 lean=true}
@eq:esm-scaling gereğince $u(rx)$'in iki normunun oranı, gradyanın tarafında $r^{1 - n/p + n/q}$ kuvvetini içerir. Lean'de Mathlib ile, `0 < p`, `p < n` ve `0 < q` olan `n p q : ℝ` verilsin. `1 - n / p + n / q = 0 ↔ q = n * p / (n - p)`'yi ispatlayın. `field_simp`'i kullanın.
:::

## Konuşalım

- Bir arkadaşınıza, ince bir sivri ucun uzayda neden ucuz, bir doğru üzerinde neden pahalı olduğunu açıklayın.
- @thm:esm-sobolev teoreminin ispatının hangi adımını, iki dakikası olan birine gösterirdiniz?
- Kompaktlıkla yapılan bir ispat, değeri olmayan bir sabit verir. Bu size ne zaman yeter, ne zaman yetmez?
- Proje: iki odayı ve koridoru kartondan yapın, bir odayı bir lambayla ısıtın ve ikisindeki sıcaklıkları ölçün. Dengeye kadar geçen zaman koridorun genişliğiyle nasıl değişir?
