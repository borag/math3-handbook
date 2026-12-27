---
title: "Açısal hız"
source: content/C8-classical-mechanics/06-rigid-bodies/02-rigb-angular-velocity.md
source_hash: "adf8ec89"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$R(t)$ konumunun hızı, dokuz elemanlı $R'(t)$ matrisidir. $SO(3)$'ün boyutu $3$ olduğundan bunlardan yalnızca üçü serbesttir. Bu kısım o üç sayıyı bulur. G4'ten, $\hat{\mathbf{w}}\mathbf{x} = \mathbf{w} \times \mathbf{x}$ olan $\hat{\mathbf{w}}$ çarpık simetrik matrisini hatırlayın (@prop:lgp-so3-cross).

## Bir hız için iki vektör

::: proposition prop:rigb-angular-velocity (İki açısal hız)
$R(t) \in SO(3)$ pürüzsüz olsun. O zaman $R^{\mathsf T}R'$ ve $R'R^{\mathsf T}$ çarpık simetriktir. Demek ki $\mathbb{R}^3$'te, şunu sağlayan tam olarak bir $\boldsymbol{\Omega}(t)$ ve tam olarak bir $\boldsymbol{\Omega}_s(t)$ vardır:
$$ R' = R\,\hat{\boldsymbol{\Omega}} = \hat{\boldsymbol{\Omega}}_s\,R , \qquad \text{ve} \qquad \boldsymbol{\Omega}_s = R\,\boldsymbol{\Omega} . $$ {#eq:rigb-angular-velocity}
:::

::: lean prop:rigb-angular-velocity
:::

İspat @exr:rigb-angular-velocity alıştırmasıdır. $R^{\mathsf T}R = I$'nın türevini alır ve şu kuralı kullanır:
$$ R(\mathbf{a} \times \mathbf{b}) = R\mathbf{a} \times R\mathbf{b} \qquad \text{şunun için: } R \in SO(3) . $$ {#eq:rigb-cross-rotation}
Bu kural geçerlidir, çünkü iki tarafın her $R\mathbf{c}$ ile iç çarpımı aynıdır: iki çarpım $\det(\mathbf{a}, \mathbf{b}, \mathbf{c})$ ve $\det(R\mathbf{a}, R\mathbf{b}, R\mathbf{c})$'dir ve $\det R = 1$'dir.

::: definition def:rigb-angular-velocity (Açısal hız)
@eq:rigb-angular-velocity içindeki $\boldsymbol{\Omega}$ vektörüne cisimdeki **açısal hız** (angular velocity), $\boldsymbol{\Omega}_s = R\boldsymbol{\Omega}$ vektörüne ise uzaydaki açısal hız denir.
:::

::: lean def:rigb-angular-velocity
:::

Bunlar, aynı okun iki çatıdaki bileşenleridir. $R(t) = R(\mathbf{n}, \nu t)$ sabit bir eksen etrafında dönüyorsa, Rodrigues formülü gereğince $\boldsymbol{\Omega} = \boldsymbol{\Omega}_s = \nu\mathbf{n}$'dir. Bu, Bölüm 2'deki dönen çerçevenin vektörüdür.

::: proposition prop:rigb-velocities (Cisimdeki hızlar)
Cismin $\mathbf{x} = R\mathbf{b}$ noktasının uzay çatısındaki hız vektörü $\mathbf{x}' = \boldsymbol{\Omega}_s \times \mathbf{x}$'tir. Bu vektörün cisim bileşenleri $R^{\mathsf T}\mathbf{x}' = \boldsymbol{\Omega} \times \mathbf{b}$'dir.
:::

::: proof
@eq:rigb-angular-velocity gereğince $\mathbf{x}' = R'\mathbf{b} = \hat{\boldsymbol{\Omega}}_sR\mathbf{b} = \boldsymbol{\Omega}_s \times \mathbf{x}$ ve $\mathbf{x}' = R\hat{\boldsymbol{\Omega}}\mathbf{b} = R(\boldsymbol{\Omega} \times \mathbf{b})$'dir.
:::

::: lean prop:rigb-velocities
:::

Demek ki $\boldsymbol{\Omega}_s \ne \mathbf{0}$ olan her anda durgun olan noktalar, $\boldsymbol{\Omega}_s$'nin doğrusu, yani anlık eksen üzerindeki noktalardır. Öbür noktalar bu eksene dik olarak, eksenden uzaklıkla orantılı büyüyen bir hızla hareket eder.

## Euler açılarıyla açısal hız

$R$, @eq:rigb-euler-angles içindeki gibi olsun. $R^{\mathsf T}R'$ için çarpım kuralının, her açı için bir tane olmak üzere, üç terimi vardır. $R_1 = R(\mathbf{e}_1, \theta)$ ve $R_3 = R(\mathbf{e}_3, \psi)$ ile $\boldsymbol{\Omega} = \varphi' R_3^{\mathsf T}R_1^{\mathsf T}\mathbf{e}_3 + \theta' R_3^{\mathsf T}\mathbf{e}_1 + \psi'\mathbf{e}_3$ verir. Burada $R_1^{\mathsf T}\mathbf{e}_3 = (0, \sin\theta, \cos\theta)$'dır, dolayısıyla
$$ \boldsymbol{\Omega} = \begin{pmatrix} \varphi'\sin\theta\sin\psi + \theta'\cos\psi \\ \varphi'\sin\theta\cos\psi - \theta'\sin\psi \\ \varphi'\cos\theta + \psi' \end{pmatrix} . $$ {#eq:rigb-euler-omega}
Özel olarak $\Omega_1^2 + \Omega_2^2 = \theta'^2 + \varphi'^2\sin^2\theta$'dır ve içinde $\psi$ yoktur. Bunu topaç için kullanacağız.

## Cisim içinde hareket eden bir nokta

Bir karınca dönen cismin üzerinde yürüyor, dolayısıyla cisim çatısındaki $\mathbf{b}(t)$ yeri $t$'ye bağlıdır.

::: proposition prop:rigb-coriolis (Dönen bir çerçevede hız ve ivme)
$R$ ve $\mathbf{b}$ pürüzsüz olmak üzere $\mathbf{x}(t) = R(t)\mathbf{b}(t)$ olsun. O zaman
$$ \begin{aligned} \mathbf{x}' &= R\bigl(\mathbf{b}' + \boldsymbol{\Omega} \times \mathbf{b}\bigr) , \\ \mathbf{x}'' &= R\bigl(\mathbf{b}'' + 2\,\boldsymbol{\Omega} \times \mathbf{b}' + \boldsymbol{\Omega} \times (\boldsymbol{\Omega} \times \mathbf{b}) + \boldsymbol{\Omega}' \times \mathbf{b}\bigr) . \end{aligned} $$ {#eq:rigb-coriolis}
:::

::: proof
Her pürüzsüz $\mathbf{c}(t)$ için çarpım kuralı ve @eq:rigb-angular-velocity, $(R\mathbf{c})' = R(\mathbf{c}' + \boldsymbol{\Omega} \times \mathbf{c})$ verir. $\mathbf{c} = \mathbf{b}$ ile bu, birinci formüldür. Onu bir kez daha, $\mathbf{c} = \mathbf{b}' + \boldsymbol{\Omega} \times \mathbf{b}$ ile alın. O zaman $\mathbf{c}' = \mathbf{b}'' + \boldsymbol{\Omega}' \times \mathbf{b} + \boldsymbol{\Omega} \times \mathbf{b}'$'dür ve $\boldsymbol{\Omega} \times \mathbf{c}$ öbür iki terimi ekler.
:::

::: lean prop:rigb-coriolis
:::

$m\mathbf{x}'' = \mathbf{F}_s$ ve $\mathbf{F} = R^{\mathsf T}\mathbf{F}_s$, kuvvetin cisim çatısındaki hâli olsun. O zaman $m\mathbf{b}''$, $\mathbf{F}$'den son üç terimin $m$ katı çıkarılarak elde edilir. Sabit $\boldsymbol{\Omega}$ için bu, $-2m\,\boldsymbol{\Omega} \times \mathbf{b}'$ Coriolis kuvveti ve merkezkaç kuvveti ile @eq:lagm-frame-equation denklemidir. Yeni $-m\,\boldsymbol{\Omega}' \times \mathbf{b}$ terimi, dönmenin kendisi değiştiğinde ortaya çıkar [@arnold1989, §27].

::: pitfall pit:rigb-derivative (Türevi bir çatıda alın)
Cisim bileşenleri $\mathbf{c}$, uzay bileşenleri $\mathbf{c}_s = R\mathbf{c}$ olan bir vektör için $\mathbf{c}_s'$'nün cisimdeki bileşenleri $\mathbf{c}' + \boldsymbol{\Omega} \times \mathbf{c}$'dir, $\mathbf{c}'$ değildir. Uzayda sabit olan bir vektör için $\mathbf{c}' = \mathbf{c} \times \boldsymbol{\Omega}$'dır. Açısal hız özeldir: $\boldsymbol{\Omega} \times \boldsymbol{\Omega} = \mathbf{0}$ olduğundan $\boldsymbol{\Omega}_s' = R\boldsymbol{\Omega}'$'dür.
:::

::: check chk:rigb-angular-velocity
1. $R(t) = R(\mathbf{e}_3, t)R(\mathbf{e}_1, t)$ olsun. $t = 0$'da ve $t = \pi/2$'de $\boldsymbol{\Omega}_s$ ve $\boldsymbol{\Omega}$'yı bulun.
2. $R(t)$'nin yerine, sabit bir $B$ dönmesiyle $BR(t)$ koyun. $\boldsymbol{\Omega}$ ve $\boldsymbol{\Omega}_s$ nasıl değişir?
3. Bir cisim, $\theta$ sabit ve $\psi' = 0$ olacak biçimde dönüyor. $\boldsymbol{\Omega}$'nın bileşenlerinden hangileri, eğer varsa, her $t$ için sıfırdır?
:::
