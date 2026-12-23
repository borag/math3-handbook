---
title: "Sınırlı ters teoremi"
source: content/N7-functional-analysis/05-baire-at-work/04-omap-bounded-inverse.md
source_hash: "bea4d986"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 3, operatörlerin terslerini elle kurdu ve $V$ gibi, tersleri sınırlı olmayan birebir operatörler buldu. O örneklerde görüntü kümesi kapalı değildi. Açık dönüşüm teoremi, bir Banach uzayının tamamında tanımlı bir tersin her zaman sınırlı olduğunu gösterir.

::: theorem thm:omap-bounded-inverse (Sınırlı ters teoremi)
$X$ ve $Y$ Banach uzayları ve $T \in B(X, Y)$ olsun.

1. $T$ birebir örten ise $T^{-1}$ sınırlıdır.
2. $T$ birebir ve görüntü kümesi kapalı ise $T$ alttan sınırlıdır.
:::

::: proof
1. @thm:omap-open-mapping teoreminin 2. maddesi gereğince $x = T^{-1} y$ için $\lVert x \rVert \le c \lVert y \rVert$ olur.
2. $R$ görüntü kümesi $Y$'nin kapalı bir alt uzayıdır, dolayısıyla bir Banach uzayıdır. 1\. madde $T \colon X \to R$'ye uygulanır ve $\lVert x \rVert \le \lVert T^{-1} \rVert \, \lVert T x \rVert$ olur.
:::

::: lean thm:omap-bounded-inverse
:::

1\. maddeye **sınırlı ters teoremi** (bounded inverse theorem) denir; 2. madde, @thm:bop-closed-range teoreminin Bölüm 3'te söz verilen karşıtıdır. Birlikte, Banach uzayları arasındaki birebir bir operatörün görüntü kümesinin, ancak ve ancak operatör alttan sınırlı ise kapalı olduğunu söylerler. $T$'nin bir çekirdeği varken, @thm:omap-open-mapping teoreminin 2. maddesi her $x + \ker T$ sınıfında iyi bir çözüm seçer. Kısım 5.3'teki örnekte $D$'nin çekirdeği sabitlerdir ve en iyi $\frac32$ sabiti, her $V g + C$ sınıfındaki en iyi seçimden gelir.

Örneğin $\varphi \in C[0, 1]$ ve $L^2[0, 1]$ üzerinde $(M_\varphi f)(x) = \varphi(x) f(x)$ olsun. $\varphi$'nin sıfırları sıfır ölçülü bir küme oluşturuyorsa $M_\varphi$ birebirdir. $[0, 1]$ üzerinde $|\varphi| \ge c > 0$ ise $\lVert M_\varphi f \rVert \ge c \lVert f \rVert$ olur ve görüntü kümesi kapalıdır. Şimdi $\varphi$'nin sıfırları sıfır ölçülü bir küme oluştursun ve $\varphi(x_0) = 0$ olsun. O zaman her $\varepsilon > 0$ için $x_0$ çevresinde, üzerinde $|\varphi| < \varepsilon$ olan bir $I$ aralığı vardır. $f = \mathbb{1}_I / \sqrt{|I|}$ fonksiyonu için $\lVert f \rVert = 1$ ve $\lVert M_\varphi f \rVert \le \varepsilon$ olur. Demek ki $M_\varphi$ alttan sınırlı değildir ve 2. madde gereğince görüntü kümesi kapalı değildir. Bölüm 3'ün $M$ operatörü $\varphi(x) = x$ durumudur.

## Normları karşılaştırmak

Bir vektör uzayı üzerindeki iki norm, her biri ötekinin sabit bir katıyla sınırlı ise denktir.

::: proposition prop:omap-equivalent-norms (İki tam norm)
$\lVert \cdot \rVert_a$ ve $\lVert \cdot \rVert_b$, bir $X$ vektör uzayı üzerinde normlar olsun ve $X$ ikisi için de tam olsun. Her $x$ için $\lVert x \rVert_b \le C \lVert x \rVert_a$ ise iki norm denktir.
:::

::: proof
$(X, \lVert \cdot \rVert_a)$'dan $(X, \lVert \cdot \rVert_b)$'ye birim dönüşüm, Banach uzayları arasında sınırlı ve birebir örten bir dönüşümdür. Tersi @thm:omap-bounded-inverse gereğince sınırlıdır, dolayısıyla $\lVert x \rVert_a \le C' \lVert x \rVert_b$ olur.
:::

::: lean prop:omap-equivalent-norms
:::

$C[0, 1]$ üzerinde $\lVert f \rVert_1 \le \lVert f \rVert_\infty$ olur ve maksimum normu tamdır. Demek ki önerme, @exr:omap-l1-incomplete alıştırmasının kontrol etmenizi istediği gibi, $\lVert \cdot \rVert_1$'in $C[0, 1]$ üzerinde tam olup olmadığına karar verebilir.

## İntegrallenebilir bir fonksiyonun Fourier katsayıları

$f \in L^1[-\pi, \pi]$ için $a_k$ ve $b_k$, N3'teki gibi $\frac{1}{\pi}$ çarpanıyla Fourier katsayıları ve $F f = (a_0, a_1, b_1, a_2, b_2, \ldots)$ olsun. O zaman $|a_k|, |b_k| \le \frac{1}{\pi} \lVert f \rVert_1$, dolayısıyla $F$, $\ell^\infty$ içine, $\lVert F \rVert \le \frac{1}{\pi}$ olan sınırlı bir operatördür.

::: proposition prop:omap-fourier-not-onto (Fourier katsayıları dönüşümü örten değildir)
$F$ dönüşümü, $L^1[-\pi, \pi]$'den $c_0$ içine birebir bir operatördür ve $c_0$ üzerine örten değildir.
:::

::: proof
*$c_0$ içine.* Bir $[c, d]$ aralığının gösterge fonksiyonunda $k \ge 1$ için $a_k = (\sin k d - \sin k c)/(k \pi)$ ve $b_k = (\cos k c - \cos k d)/(k \pi)$ olur ve bunlar $0$'a yakınsar. Demek ki $F$ basamak fonksiyonlarını $c_0$ içine gönderir. Basamak fonksiyonları @thm:lsp-dense gereğince $L^1[-\pi, \pi]$ içinde yoğundur, $F$ sınırlıdır ve $c_0$, $\ell^\infty$ içinde kapalıdır. Demek ki $F$, $L^1[-\pi, \pi]$'yi $c_0$ içine gönderir.

*Birebir.* $F f = 0$ ve $G(x) = \int_{-\pi}^x f$ olsun. O zaman $G$ süreklidir ve $G(-\pi) = 0 = \pi a_0 = G(\pi)$ olur. Bir kısmi integrasyon, $k \ge 1$ için $G$'nin $a_k$ ve $b_k$ katsayılarının $0$ olduğunu gösterir. @thm:hilb-trig-complete gereğince $G$ sabittir, dolayısıyla $G = 0$ ve @thm:ldiff-lebesgue-differentiation gereğince hemen her yerde $f = G' = 0$ olur. Ayrıntıları @exr:omap-fourier-injective verir.

*Örten değil.* $F$, $c_0$ üzerine örten olsaydı @thm:omap-bounded-inverse, $\lVert f \rVert_1 \le C \lVert F f \rVert_\infty$ eşitsizliğini her $f$ için sağlayan bir $C$ sabiti verirdi. @eq:baire-dirichlet-kernel ile verilen $D_n = 1 + 2 \sum_{k=1}^n \cos k t$ Dirichlet çekirdeğinde $0 \le k \le n$ için $a_k = 2$'dir ve öteki bütün katsayılar $0$'dır. Demek ki $\lVert F D_n \rVert_\infty = 2$ olur, oysa @eq:baire-lebesgue-constants gereğince $\lVert D_n \rVert_1 = 2 \pi L_n \to \infty$'dur.
:::

::: lean prop:omap-fourier-not-onto
:::

İlk kısım Riemann-Lebesgue lemmasıdır. $F$'nin örten olmadığının ispatı, $F$'nin görüntü kümesinin dışında belirli bir sıfır limitli dizi bulmaz. @fig:omap-fourier içindeki resmin gösterdiği gibi, $L^1$ fonksiyonlarının katsayıları $0$'a birçok farklı hızda yakınsar.

::: figure fig:omap-fourier {fig=n7-omap-fourier width=0.7}
$L^1[-\pi, \pi]$'nin üç fonksiyonu için, logaritmik ölçekte, $|a_k|$ ve $|b_k|$'nin büyüğü: $|t|$ (yaklaşık $1/k^2$), $[0, \pi]$'nin gösterge fonksiyonu (yaklaşık $1/k$) ve $|t|^{-1/2}$ (yaklaşık $1/\sqrt{k}$). Sıfır limitli $1 / \log(k + 1)$ dizisi $0$'a üçünden de daha yavaş yakınsar. Resim, bu dizinin görüntü kümesinin dışında olduğunu öne sürmez.
:::

## Her ayrılabilir Banach uzayı $\ell^1$'in bir bölüm uzayıdır

::: proposition prop:omap-quotient-ell1 ($\ell^1$ uzayının bölüm uzayları)
$X \ne \{0\}$ ayrılabilir bir Banach uzayı olsun. $\ell^1$'in, $\ell^1 / M$ bölüm uzayı $X$'e izomorf olacak biçimde, kapalı bir $M$ alt uzayı vardır.
:::

::: proof
$X$'in birim küresi, ayrılabilir bir metrik uzayın alt kümesi olarak ayrılabilirdir. $(x_k)$ onun içinde yoğun olsun ve $a \in \ell^1$ için $T a = \sum_k a_k x_k$ olsun. Seri mutlak yakınsaktır ve $\lVert T a \rVert \le \lVert a \rVert_1$ olur. $y \in B_X$, $y \ne 0$ ve $\varepsilon > 0$ olsun. $\lVert x_k - y / \lVert y \rVert \rVert < \varepsilon$ olan bir $k$ seçin. O zaman $a = \lVert y \rVert e_k$, $\ell^1$'in birim yuvarındadır ve $\lVert T a - y \rVert < \varepsilon$ olur. Demek ki $T(B_{\ell^1})$'in kapanışı $B_X$'i içerir ve @thm:omap-open-mapping teoreminin ispatının 2. adımı, $\delta = 1$ ile, $T$'nin örten olduğunu gösterir.

$M$, $T$'nin çekirdeği, yani kapalı bir alt uzay olsun. $\tilde T [a] = T a$ dönüşümü $\ell^1 / M$ üzerinde iyi tanımlı, doğrusal ve birebir örtendir. Her $m \in M$ için $\lVert T a \rVert = \lVert T (a - m) \rVert \le \lVert a - m \rVert_1$ olduğundan sınırlıdır. $\ell^1 / M$ uzayı @thm:bsp-ellp-complete ve @thm:bsp-quotient-banach gereğince bir Banach uzayıdır. @thm:omap-bounded-inverse gereğince $\tilde T$ bir izomorfizmadır (@def:bsp-isomorphism).
:::

::: lean prop:omap-quotient-ell1
:::

Gerçekte $\tilde T$ normu korur (@exr:omap-quotient-isometric).

::: check chk:omap-bounded-inverse
1. $L^2[0, 1]$ üzerindeki $V$ Volterra operatörü sınırlı ve birebirdir ve tersi sınırlı değildir. Bu neden @thm:omap-bounded-inverse teoremiyle çelişmez?
2. $\ell^1$ üzerinde $\lVert x \rVert_\infty \le \lVert x \rVert_1$'dir. İki normun denk olmadığını gösterin. $(\ell^1, \lVert \cdot \rVert_\infty)$ için ne çıkar?
3. $\ell^2$ üzerinde $D x = (x_k / k)$ olsun. $D$'nin birebir ve görüntü kümesinin yoğun olduğunu gösterin. Örten midir?
:::
