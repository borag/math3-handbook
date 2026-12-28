---
title: Kaydırmalar
source: content/C3-numerical-linear-algebra/07-qr-algorithm/04-qra-shifts.md
source_hash: "4360cc55"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kaydırmalı @eq:qra-step adımı, son satırın $s$ kaydırmasıyla ters yineleme yapmasını sağlar (@sec:qra-subspace). Bu kısım $s$'yi seçer. Hedef, C1'deki Rayleigh bölümü yinelemesinde olduğu gibi sıfıra giden bir hızdır.

## Rayleigh kaydırması

Rayleigh kaydırması $s = h_{nn} = e_n^{\mathsf T} H e_n$ değeridir, yani $e_n$'nin Rayleigh bölümüdür. $h_{n, n - 1}$ küçük olduğunda $e_n^{\mathsf T}$ yaklaşık olarak bir sol özvektördür ve $h_{nn}$ yaklaşık olarak onun özdeğeridir.

::: theorem thm:qra-rayleigh-quadratic (Rayleigh kaydırması karesel yakınsar) {lean="none: the bound needs the smallest singular value of a leading block and the exact form of one QR step by Givens rotations, and Mathlib has neither"}
$H$, mertebesi $n$ olan bir üst Hessenberg matrisi olsun. $s = h_{nn}$ ve $\varepsilon = \lvert h_{n, n - 1} \rvert$ olsun. $H_{11}$, mertebesi $n - 1$ olan baştaki esas alt matris olsun ve $H_{11} - s I$ matrisinin en küçük tekil değeri $\delta > 0$ olsun. O zaman @eq:qra-step adımı şunu verir:
$$ \lvert h'_{n, n - 1} \rvert \le \frac{\varepsilon^{2} \lVert H(1{:}n{-}1, n) \rVert_2}{\delta^{2}} . $$ {#eq:qra-rayleigh-bound}
$H$ simetrik üç köşegenli ise $\lvert h'_{n, n - 1} \rvert \le \varepsilon^{3} / \delta^{2}$ olur.
:::

::: proof
$G_1^{\mathsf T}, \dots, G_{n - 2}^{\mathsf T}$ dönmelerini $H - s I$ matrisine uygulayın. Bunlar $1, \dots, n - 1$ satırlarına etki eder. Bu yüzden son satır hâlâ $(0, \dots, 0, h_{n, n - 1}, 0)$ olur, çünkü $h_{nn} - s = 0$. $x$ ve $y$, yeni $(n - 1, n - 1)$ ve $(n - 1, n)$ elemanları olsun.

Son dönmede $c = x / r$ ve $\sigma = h_{n, n - 1} / r$ vardır; burada $r = \sqrt{x^{2} + \varepsilon^{2}}$. Bu dönme, işaret farkıyla $r_{nn} = -\sigma y$ yapar. $R Q$ çarpımında, son $G_{n - 1}$ dönmesi $n - 1$ ve $n$ sütunlarına etki edene kadar son satır $r_{nn} e_n^{\mathsf T}$ olur. Bu dönme $(n, n - 1)$ elemanını $\pm \sigma r_{nn}$ yapar. $s I$ eklemek bunu değiştirmez, bu yüzden
$$ \lvert h'_{n, n - 1} \rvert = \frac{\varepsilon^{2} \lvert y \rvert}{x^{2} + \varepsilon^{2}} \le \frac{\varepsilon^{2} \lvert y \rvert}{x^{2}} . $$
Dönmüş matrisin ilk $n - 1$ sütununun $1, \dots, n - 1$ satırlarıyla sınırlanmış hâli $\tilde G^{\mathsf T} (H_{11} - s I)$ matrisini oluşturur; burada $\tilde G$ ortogonaldir. Bu matris üst üçgendir ve son köşegen yerinde $x$ vardır. Üst üçgen bir $T$ için $\lVert T^{-1} \rVert \ge \lvert (T^{-1})_{n - 1, n - 1} \rvert = 1 / \lvert x \rvert$ olur. Dolayısıyla $\lvert x \rvert \ge \delta$.

$y$, $\tilde G^{\mathsf T} H(1{:}n{-}1, n)$ vektörünün bir bileşenidir. Dönmeler ortogonal olduğundan $\lvert y \rvert \le \lVert H(1{:}n{-}1, n) \rVert_2$ olur ve bu, @eq:qra-rayleigh-bound eşitsizliğini verir. $H$ üç köşegenli olduğunda $n$. sütun, $n - 1$. satırın üstünde sıfırdır ve $G_{n - 2}^{\mathsf T}$ dönmesi onun $n - 2$ ve $n - 1$ elemanlarını karıştırır. Böylece $y = c_{n - 2} h_{n - 1, n}$ olur ve simetrik durumda $\lvert y \rvert \le \lvert h_{n - 1, n} \rvert = \varepsilon$ elde edilir.
:::

$h_{nn}$ değerinin basit bir $\lambda$ özdeğerine yakınsadığını varsayın. O zaman $H$ bir blok üçgen matrise yaklaşır ve $H_{11}$ matrisinin özdeğerleri diğer özdeğerlere yaklaşır. @eq:qra-rayleigh-bound içindeki sütun normu en çok $\lVert H \rVert_F$ kadardır ve adımlar bu değeri korur. Simetrik durumda $\delta$, $\lambda$'dan diğer özdeğerlere olan uzaklığa yaklaşır, bu yüzden yakınsama yerel olarak kübiktir. Simetrik olmayan bir matriste $\delta$ bir tekil değerdir, bu uzaklık değildir ve $H_{11}$ normalden uzaksa küçük olabilir. $\delta$ pozitif bir sınırın üstünde kalırsa yakınsama yerel olarak karesel olur.

@fig:qra-convergence-rate içindeki resim iki hızı da gösterir. Simetrik olmayan matris $7.1 \cdot 10^{-3}$, $8.9 \cdot 10^{-6}$, $1.6 \cdot 10^{-11}$ ve $4.3 \cdot 10^{-23}$ değerlerini verir. Simetrik olan ise $9.7 \cdot 10^{-2}$, $8.7 \cdot 10^{-4}$, $2.2 \cdot 10^{-9}$ ve $6.3 \cdot 10^{-26}$ değerlerini verir. Çift duyarlıkta eleman, üç ya da dört adımdan sonra deflasyon düzeyinin altına iner.

::: figure fig:qra-convergence-rate {fig=c3-qra-convergence-rate width=0.9}
Rayleigh kaydırmasıyla her adımdan sonra $h_{65}$'in büyüklüğü. Siyah: $V \operatorname{diag}(1, \dots, 6) V^{-1}$ matrisinin Hessenberg biçimi, simetrik değil; üs her adımda yaklaşık iki katına çıkar. Renkli: simetrik üç köşegenli bir matris; üs yaklaşık üç katına çıkar.
:::

## Rayleigh kaydırması başarısız olduğunda

Teorem yereldir. $\varepsilon$'un küçük, $\delta$'nın küçük olmaması gerekir ve yakınsamadan uzakta kaydırma hiçbir işe yaramayabilir.

::: proposition prop:qra-rayleigh-fails (Rayleigh kaydırması takılabilir)
$H$ matrisinin satırları $(0, 1)$ ve $(1, 0)$ olsun. $s = h_{22} = 0$ Rayleigh kaydırmasıyla QR adımı, işaretler farkıyla $H' = H$ verir ($H' = D H D$, $D = \operatorname{diag}(\pm 1)$).
:::

::: proof
$H - s I = H$ matrisi ortogonaldir, bu yüzden köşegeni pozitif olan QR ayrışımı $H = H \cdot I$ olur. O zaman $H' = R Q + 0 \cdot I = I H = H$. Başka bir işaret seçimi $Q$'yu $Q D$'ye, $R$'yi $D R$'ye çevirir ve $D H D$ verir. Bir dönmenin determinantı 1'dir ve $\det H = -1$'dir. Bu yüzden @eq:qra-step içindeki $r_{11} = 1$ yapan $G_1$ dönmesi $r_{22} = -1$ yapar. Bu, $D = \operatorname{diag}(1, -1)$ için $-H = D H D$ verir.
:::

::: lean prop:qra-rayleigh-fails
:::

C1 aynı matrisle @ex:evc-qr-stall örneğinde karşılaşmıştı. Özdeğerler $1$ ve $-1$'dir ve 0 kaydırması bunların tam ortasındadır. Bu kaydırmayla ters yinelemenin hızı 1'dir. @fig:qra-opening içindeki Laplace matrisi de aynı nedenle takılır: spektrumu 2 kaydırmasına göre simetriktir.

## Wilkinson kaydırması

[[wilkinson-shift|Wilkinson kaydırması]], $H$'nin sondaki $2 \times 2$ bloğunun $h_{nn}$'ye daha yakın olan özdeğeridir (@def:evc-wilkinson-shift). @prop:qra-rayleigh-fails önermesindeki matris için blok, matrisin tamamıdır. Özdeğerleri $\pm 1$, 0'a eşit uzaklıktadır ve her iki seçim de $H - s I$ matrisini tekil yapar. O zaman tek bir adım matrisi böler; kesin bir kaydırma için bunu @sec:qra-step göstermişti.

$h_{n, n - 1}$ küçük olduğunda Wilkinson kaydırması $h_{nn}$'den $O(\varepsilon)$ kadar, simetrik durumda $O(\varepsilon^{2})$ kadar farklıdır. O zaman @thm:qra-rayleigh-quadratic teoremindeki yerel hızlar bu kaydırma için de geçerli olur (@exr:qra-rayleigh-quadratic-proof). Asıl gücü globaldir.

::: theorem thm:qra-wilkinson-global (Wilkinson kaydırmasının global yakınsaması) {lean="none: the convergence is about the whole run of the shifted QR algorithm on every unreduced tridiagonal matrix, and Mathlib has no QR algorithm"}
$T$, gerçek simetrik, indirgenmemiş bir üç köşegenli matris olsun. Wilkinson kaydırmalı QR algoritması, böyle her $T$ için $t_{n, n - 1}$ değerini sıfıra götürür. Yakınsama en az karesel, genel durumda ise kübiktir.
:::

Wilkinson bunu 1968'de ispatladı [@wilkinson1968]. Parlett ispatı verir; ispat, son iki köşegen dışı elemandan kurulan ve her adımda azalan bir niceliği izler [@parlett1998, Bölüm 8]. Simetrik olmayan matrisler için böyle bir teorem bilinmiyor. Orada pratik algoritma, @sec:qra-francis kısmındaki istisnai kaydırmaları ekler.

::: check chk:qra-shifts
1. $\varepsilon = 10^{-3}$, $\delta = 1$ ve $\lVert H(1{:}n{-}1, n) \rVert_2 = 1$ olsun. @eq:qra-rayleigh-bound bir adımdan sonra ne verir? $\delta$ ve sütun normu 1 kalırsa iki adımdan sonra ne verir?
2. Satırları $(2, 1)$ ve $(1, 0)$ olan matris için Wilkinson kaydırmasını bulun.
3. @fig:qra-convergence-rate içindeki simetrik çizginin üsleri yaklaşık $-1, -3, -9, -25$'tir. Kesin kübik yakınsama hangi oranı verirdi?
:::
