---
title: "Sabit noktaları saymak"
source: content/G5-algebraic-topology/12-lefschetz/01-lef-examples.md
source_hash: "0f0ba898"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f(x) = x$ ise $x$ noktası, bir $f \colon X \to X$ dönüşümünün bir sabit noktasıdır. Brouwer teoremi (@cor:exc-brouwer), $D^n$ diskinin her dönüşümünün bir sabit noktası olduğunu söyler. Bu kısım çemberlerin, kürelerin ve simitlerin bazı dönüşümlerinin sabit noktalarını sayar ve bu sayıları homoloji üzerindeki izlerle karşılaştırır.

## Çemberin kuvvet dönüşümleri

Bir $d$ tam sayısı için $f_d \colon S^1 \to S^1$, $f_d(z) = z^d$ olsun. Bir sabit nokta $z^d = z$'nin bir köküdür, yani $z = 0$'dır ya da $z \neq 0$ için $z^{d-1} = 1$'dir. Çember üzerinde yalnızca ikinci durum ortaya çıkar. $d \neq 1$ için $z^{d-1} = 1$ denkleminin kökleri, mertebesi $|d - 1|$'i bölen $|d - 1|$ tane birim köktür. Demek ki
$$ \# \{ z \in S^1 : z^d = z \} = |d - 1| \qquad (d \neq 1) . $$
$d = 1$ için her nokta sabittir.

@fig:lef-opening $d = 3$ durumunu açılar üzerinde gösterir. $1$ modülünde $t \mapsto 3 t$'nin grafiğinin, eğimi $3$ olan üç dalı vardır ve köşegen birinciyi ve ikinciyi keser. Her kesişmede grafik köşegenin altından üstüne geçer. Şimdi homolojiye bakın. $f_d$ dönüşümü $H_0(S^1) \cong \mathbb{Z}$ üzerinde $1$ ile, $H_1(S^1) \cong \mathbb{Z}$ üzerinde $d$ ile etki eder (@def:cell-degree). Bu iki sayının alterne toplamı $1 - d$'dir ve mutlak değeri sabit noktaların sayısıdır. $d = 0$ için dönüşüm sabittir, tek sabit noktası $1$'dir ve $1 - 0 = 1$'dir. $d = -1$ için dönüşüm $z \mapsto \bar{z}$'dir, sabit noktaları $\pm 1$'dir ve $1 - (-1) = 2$'dir.

## Kürenin dönmeleri ve yansımaları

$\rho \colon S^2 \to S^2$, $0 < \theta < 2 \pi$ olmak üzere, üçüncü eksen etrafındaki $\theta$ açılı dönme olsun. Bir $x$ noktası eksenin üzerinde olduğunda sabittir, dolayısıyla $\rho$'nun iki sabit noktası, yani $(0, 0, \pm 1)$ kutupları vardır (@fig:lef-rotation). Dönme, $0 \le s \le 1$ için $s \theta$ açılı dönmelerle birim dönüşüme homotoptur. Demek ki $H_0$ ve $H_2$ üzerinde $1$ ile etki eder ve alterne toplam $1 + 1 = 2$'dir.

::: figure fig:lef-rotation {fig=g5-lef-rotation width=0.8}
(a) Kürenin düşey eksen etrafındaki bir $\rho$ dönmesi. Enlem çemberleri kendi üzerlerinde döner ve yalnızca $N$ ve $S$ kutupları sabit kalır. (b) $a$ antipodal dönüşümü her noktayı karşısındaki noktaya gönderir ve sabit noktası yoktur.
:::

$a(x) = -x$ antipodal dönüşümünün hiç sabit noktası yoktur. $H_2(S^2)$ üzerinde $\deg a = -1$ ile etki eder (@prop:cell-antipodal), dolayısıyla alterne toplam $1 - 1 = 0$'dır. $r(x_1, x_2, x_3) = (x_1, x_2, -x_3)$ yansıması ekvatoru, yani bütün bir çemberi sabit bırakır ve onun da derecesi $-1$'dir. Demek ki toplamın $0$ olması, sabit nokta olmadığı anlamına gelmez. $0$ olmayan bir toplam ise bir sabit noktayı zorunlu kılacaktır.

## Simidin ötelemeleri

$T^2 = \mathbb{R}^2 / \mathbb{Z}^2$ ve bir $c \notin \mathbb{Z}^2$ vektörü için $\tau(x) = x + c$ olsun. O zaman $\tau(x) = x$, $c \in \mathbb{Z}^2$ anlamına gelirdi, dolayısıyla $\tau$'nun sabit noktası yoktur. $s c$ ötelemeleriyle birim dönüşüme homotoptur, dolayısıyla $H_0 \cong \mathbb{Z}$, $H_1 \cong \mathbb{Z}^2$ ve $H_2 \cong \mathbb{Z}$ üzerinde birim dönüşüm olarak etki eder. İzlerin alterne toplamı $1 - 2 + 1 = 0$, yani simidin Euler karakteristiğidir.

## İzler

Örnekler, bir kare matrisin $\operatorname{tr} A$ izini, yani köşegen elemanlarının toplamını kullanır (@def:trace). Benzer matrislerin izleri aynıdır (@prop:similar-trace), dolayısıyla sonlu boyutlu bir vektör uzayının bir $\varphi \colon V \to V$ doğrusal dönüşümünün izi iyi tanımlıdır. Üç kural daha kullanıyoruz.

1. $m \times n$ boyutunda bir $A$ matrisi ve $n \times m$ boyutunda bir $B$ matrisi için $\operatorname{tr}(A B) = \operatorname{tr}(B A)$'dır (@exr:trace-ab).
2. $W \subseteq V$, $\varphi(W) \subseteq W$ olan bir alt uzay ve $\bar{\varphi}$, $V / W$ üzerinde indüklenen dönüşüm ise $\operatorname{tr} \varphi = \operatorname{tr} \varphi|_W + \operatorname{tr} \bar{\varphi}$'dir.
3. Bir tam sayı matrisinin izi bir tam sayıdır.

Kural 2, $W$'nin, $V$'nin bir tabanına genişletilmiş bir tabanından çıkar. Bu tabanda $\varphi$'nin matrisi blok üst üçgendir ve köşegeninde $\varphi|_W$ ve $\bar{\varphi}$'nin blokları vardır.

::: check chk:lef-examples
1. $S^1$ üzerinde $z \mapsto z^{-2}$'nin sabit noktalarını bulun ve sayılarını $1 - d$ ile karşılaştırın.
2. Birim dönüşüme homotop olan ve tek bir sabit noktası bulunan bir $S^2 \to S^2$ dönüşümü bulun.
3. $\varphi$, $\mathbb{Q}^3$'ün $e_1 \mapsto e_1 + e_2$, $e_2 \mapsto 2 e_2$, $e_3 \mapsto e_1 + e_3$ olan doğrusal dönüşümü olsun. $W$, $e_1$ ve $e_2$'nin gerdiği alt uzay olmak üzere, $\operatorname{tr} \varphi$'yi kural 2 ile hesaplayın.
:::
