---
title: "Euler denklemleri"
source: content/C8-classical-mechanics/06-rigid-bodies/04-rigb-euler.md
source_hash: "18b43415"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Serbest bir katı cismin $R$'ye bağlı bir potansiyel enerjisi yoktur. Lagranjiyeni kinetik enerjidir. Bu kısım onun hareketlerini iki adımda bulur: önce uzayda sabit bir vektör, sonra bu vektörün cisimdeki görüntüsü.

## Lagranjiyen ve simetrisi

$Q = SO(3)$ üzerinde şunu koyun:
$$ L(R, R') = T = \tfrac12\,\mathbb{I}\boldsymbol{\Omega} \cdot \boldsymbol{\Omega} , \qquad \hat{\boldsymbol{\Omega}} = R^{\mathsf T}R' . $$ {#eq:rigb-lagrangian}
$\mathbb{I}$ pozitif tanımlı olduğundan $2T$, $SO(3)$ üzerinde bir Riemann metriğidir ve $(SO(3), L)$ bir doğal sistemdir. @prop:lagm-second-order-field gereğince her $R(0)$ ve $R'(0)$, tam olarak bir maksimal harekete aittir.

$B$ sabit bir dönme olsun. O zaman $(BR)^{\mathsf T}(BR)' = R^{\mathsf T}B^{\mathsf T}BR' = R^{\mathsf T}R'$'dür. Demek ki $\boldsymbol{\Omega}$ ve $L$, $R \mapsto BR$ soldan ötelemeleri altında değişmez. Önce cismi döndürmek, yani $R \mapsto RB$, $\boldsymbol{\Omega}$'yı $B^{\mathsf T}\boldsymbol{\Omega}$'ya dönüştürür ve bu, genel olarak $L$'yi değiştirir.

::: theorem thm:rigb-euler-equations (Euler denklemleri)
$\mathbb{I}$ pozitif tanımlı olsun. @eq:rigb-lagrangian serbest cisminin her hareketi boyunca uzaydaki $\mathbf{M}_s = R\,\mathbb{I}\boldsymbol{\Omega}$ açısal momentumu sabittir ve cisimde $\mathbf{M} = \mathbb{I}\boldsymbol{\Omega}$ şunu sağlar:
$$ \mathbf{M}' = \mathbf{M} \times \boldsymbol{\Omega} . $$ {#eq:rigb-euler}
Asal eksenlerde
$$ \begin{aligned} I_1\Omega_1' &= (I_2 - I_3)\,\Omega_2\Omega_3 , \\ I_2\Omega_2' &= (I_3 - I_1)\,\Omega_3\Omega_1 , \\ I_3\Omega_3' &= (I_1 - I_2)\,\Omega_1\Omega_2 . \end{aligned} $$ {#eq:rigb-euler-components}
Tersine, $\boldsymbol{\Omega}$, @eq:rigb-euler denklemini çözüyorsa ve $R(0) \in SO(3)$ ile $R' = R\hat{\boldsymbol{\Omega}}$ ise $R$, serbest cismin bir hareketidir.
:::

::: proof
$\mathbf{w} \in \mathbb{R}^3$'ü sabit tutalım. $h_s(R) = e^{s\hat{\mathbf{w}}}R$ dönmeleri, simetrilerden oluşan tek parametreli bir gruptur (@def:symn-symmetry). Noether teoremi (@thm:symn-noether) gereğince, $L$'nin, hıza göre, $\frac{d}{ds}\big|_{s=0}h_s(R) = \hat{\mathbf{w}}R$ yönündeki türevi bir hareket boyunca sabittir. Bu türevi hesaplayalım. @eq:rigb-cross-rotation gereğince $\mathbf{u} = R^{\mathsf T}\mathbf{w}$ ile $\hat{\mathbf{w}}R = R\hat{\mathbf{u}}$'dur. Demek ki $R' + s\hat{\mathbf{w}}R$ hızının açısal hızı $\boldsymbol{\Omega} + s\mathbf{u}$'dur ve
$$ \frac{d}{ds}\Big|_{s=0}\tfrac12\,\mathbb{I}(\boldsymbol{\Omega} + s\mathbf{u}) \cdot (\boldsymbol{\Omega} + s\mathbf{u}) = \mathbb{I}\boldsymbol{\Omega} \cdot R^{\mathsf T}\mathbf{w} = \mathbf{M}_s \cdot \mathbf{w} . $$
Bu, her $\mathbf{w}$ için sabittir, dolayısıyla $\mathbf{M}_s$ sabittir. Şimdi $\mathbf{M}_s = R\mathbf{M}$'nin türevini alın:
$$ \mathbf{0} = R'\mathbf{M} + R\mathbf{M}' = R\bigl(\boldsymbol{\Omega} \times \mathbf{M} + \mathbf{M}'\bigr) . $$
Buradan $\mathbf{M}' = -\boldsymbol{\Omega} \times \mathbf{M} = \mathbf{M} \times \boldsymbol{\Omega}$ çıkar. $\mathbf{M} \times \boldsymbol{\Omega}$'nın birinci bileşeni $M_2\Omega_3 - M_3\Omega_2 = (I_2 - I_3)\Omega_2\Omega_3$'tür; öbürleri indislerin döngüsel değişimiyle çıkar.

Karşıtı için: aynı $R(0)$ ve $R'(0)$ ile başlayan hareket, @eq:rigb-euler denklemini aynı başlangıçla çözen bir $\boldsymbol{\Omega}$ verir. Çözümlerin biricikliği (@thm:exu-picard-lindelof) gereğince bu, verilen $\boldsymbol{\Omega}$'dır. O zaman iki dönme de $R' = R\hat{\boldsymbol{\Omega}}$ doğrusal denklemini aynı başlangıçla çözer, dolayısıyla eşittir.
:::

::: lean thm:rigb-euler-equations
:::

Bunlara **katı cismin Euler denklemleri** (Euler's equations of a rigid body) denir [@euler1765; @arnold1989, §29]. Bu denklemler $R$'yi içermez. Demek ki önce $\boldsymbol{\Omega}$'yı, sonra $R$'yi bulabilirsiniz. @exr:rigb-lagrange-so3 alıştırmasında onları Lagrange denklemlerinden, Noether teoremi olmadan türetirsiniz.

::: pitfall pit:rigb-sign (İşaret çatıya bağlıdır)
Uzayda $\mathbf{M}_s' = \mathbf{0}$'dır. Cisimde aynı ok için $\mathbf{M}' = \mathbf{M} \times \boldsymbol{\Omega}$'dır, çünkü cisim dönerek ondan uzaklaşır. $\mathbf{M} \times \boldsymbol{\Omega}$ yerine $\boldsymbol{\Omega} \times \mathbf{M}$ koyarsanız, zamanı ters çevrilmiş hareketi elde edersiniz.
:::

## Bir torkla

$\mathbf{x}_i$ noktasına, uzay bileşenleriyle, $\mathbf{F}_i$ kuvveti etki etsin ve cismin kısıtları ideal olsun. O zaman
$$ \mathbf{M}_s' = \sum_i\mathbf{x}_i \times \mathbf{F}_i , \qquad \mathbf{M}' = \mathbf{M} \times \boldsymbol{\Omega} + \mathbf{N} , \qquad \mathbf{N} = R^{\mathsf T}\sum_i\mathbf{x}_i \times \mathbf{F}_i . $$ {#eq:rigb-torque}
Bunu @exr:rigb-torque alıştırmasında d'Alembert ilkesinden ispatlarsınız. $\mathbf{F}_i = \mathbf{0}$ ile bu, $\mathbf{M}_s$'nin sabit olduğunun ikinci bir ispatını verir. @sec:rigb-top kısmının topaçları için buna gerek vardır.

## İki integral

::: proposition prop:rigb-integrals (Enerji ve momentumun uzunluğu)
$I_1, I_2, I_3 > 0$ olsun. Şu fonksiyonlar Euler denklemlerinin ilk integralleridir:
$$ 2E = I_1\Omega_1^2 + I_2\Omega_2^2 + I_3\Omega_3^2 , \qquad \lvert\mathbf{M}\rvert^2 = I_1^2\Omega_1^2 + I_2^2\Omega_2^2 + I_3^2\Omega_3^2 $$ {#eq:rigb-integrals}
Bütün çözümler her $t \in \mathbb{R}$ için vardır.
:::

::: lean prop:rigb-integrals
:::

İspat @exr:rigb-integrals alıştırmasıdır. $E$'nin değeri $T$ enerjisidir. $\lvert\mathbf{M}\rvert = \lvert\mathbf{M}_s\rvert$ uzunluğu, cismin sabit $\mathbf{M}_s$ vektöründen görebildiği her şeydir, çünkü cisim kendi konumunu bilmez.

::: example ex:rigb-symmetric (Simetrik serbest cisim)
$I_1 = I_2$ olsun. O zaman $\Omega_3' = 0$'dır. $\kappa = \frac{I_3 - I_1}{I_1}\Omega_3$ sabitiyle öbür denklemler $\Omega_1' = -\kappa\Omega_2$ ve $\Omega_2' = \kappa\Omega_1$'dir. Demek ki $\boldsymbol{\Omega}$, cisimde üçüncü eksen etrafında $\kappa$ hızıyla döner.

Uzayda, $\mathbf{M} = I_1\boldsymbol{\Omega} + (I_3 - I_1)\Omega_3\mathbf{e}_3$, $\boldsymbol{\Omega}_s = \mathbf{M}_s/I_1 - \kappa\,\mathbf{d}$ verir; burada $\mathbf{d} = R\mathbf{e}_3$, cismin ekseninin yönüdür. Demek ki $\mathbf{d}' = \boldsymbol{\Omega}_s \times \mathbf{d} = (\mathbf{M}_s/I_1) \times \mathbf{d}$'dir. Eksen, $\mathbf{M}_s$ etrafındaki dairesel bir koni üzerinde $\lvert\mathbf{M}\rvert/I_1$ sabit hızıyla hareket eder. Bu hareket düzgün presesyondur. @exr:rigb-precession, $R(t)$'yi iki dönmenin çarpımı olarak yazar.
:::

::: check chk:rigb-euler
1. $I_1 = I_2 = I_3$ olan bir cismin Euler denklemlerinin hangi çözümleri vardır? Cisim uzayda nasıl hareket eder?
2. $I = (1, 2, 3)$ olsun ve bir anda $\Omega_1\Omega_2\Omega_3 > 0$ olsun. Üç $\lvert\Omega_i\rvert$ sayısından hangileri bu anda büyür?
3. Açılış sorusundaki kitap, $(0, 1, 0)$ yakınındaki bir $\boldsymbol{\Omega}$ ile başlar ve daha sonra $\boldsymbol{\Omega}$'sı $(0, -1, 0)$ yakınındadır. Uzayda dönmenin yönü pek değişmez. Ters dönen nedir?
:::
