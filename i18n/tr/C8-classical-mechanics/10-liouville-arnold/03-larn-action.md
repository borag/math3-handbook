---
title: '$\mathbb{R}^n$''nin bir grup etkisi'
source: content/C8-classical-mechanics/10-liouville-arnold/03-larn-action.md
source_hash: "a0442b58"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kompakt bir $\mathcal{T}$ regüler bileşeni üzerinde $n$ değişmeli akış vardır. Bunlar birlikte bir nesnedir: $\mathbb{R}^n$ grubu $\mathcal{T}$'nin noktalarını hareket ettirir. Bu adım bir simplektik form gerektirmez, bu yüzden onu herhangi bir manifold için ifade ederiz.

Bu kısımda ve sonrakinde $Y$, $n$ boyutlu bağlantılı bir manifolddur. Üzerinde, bütün $i, j$'ler için $[X_i, X_j] = 0$ olan $X_1, \dots, X_n$ tam pürüzsüz alanları vardır ve bunlar her noktada doğrusal bağımsızdır. $g_i^s$, $X_i$'nin akışı olsun. $\tau = (\tau_1, \dots, \tau_n) \in \mathbb{R}^n$ için
$$ g^\tau = g_1^{\tau_1} \circ g_2^{\tau_2} \circ \dots \circ g_n^{\tau_n} . $$ {#eq:larn-action}

::: proposition prop:larn-action ($\mathbb{R}^n$'nin etkisi)
$(\tau, x) \mapsto g^\tau(x)$ dönüşümü, $\mathbb{R}^n$ grubunun $Y$ üzerinde pürüzsüz bir etkisidir: $g^0 = \mathrm{id}$ ve $g^{\tau + \sigma} = g^\tau \circ g^\sigma$. $a \in \mathbb{R}^n$ için $s \mapsto g^{sa}(x)$ eğrisi, $\sum_ia_iX_i$'nin $x$'ten geçen integral eğrisidir.
:::

::: proof
Dönüşüm, pürüzsüz akışların bir bileşkesi olarak pürüzsüzdür. @thm:vff-commuting-flows gereğince $g_i^s$ ve $g_j^r$ dönüşümleri değişmelidir. Demek ki çarpanları toplayabiliriz:
$$ g^\tau \circ g^\sigma = (g_1^{\tau_1} \circ g_1^{\sigma_1}) \circ \dots \circ (g_n^{\tau_n} \circ g_n^{\sigma_n}) = g^{\tau + \sigma} . $$
Her çarpan başa alınabilir. Demek ki $\tau \mapsto g^\tau(x)$'in $e_i$ yönündeki türevi $X_i(g^\tau(x))$'tir ve zincir kuralı gereğince $\frac{d}{ds}g^{sa}(x) = \sum_ia_iX_i(g^{sa}(x))$'tir.
:::

::: lean prop:larn-action
:::

Bir $x_0 \in Y$ noktasını sabit tutun. Yörünge dönüşümü şudur:
$$ \Theta \colon \mathbb{R}^n \to Y , \qquad \Theta(\tau) = g^\tau(x_0) , \qquad d\Theta_\tau(e_i) = X_i(\Theta(\tau)) . $$ {#eq:larn-orbit-map}
Diferansiyeli bir tabanı bir tabana götürür. Haritalarda @thm:inverse-function gereğince $\Theta$ bir [[local-diffeomorphism|yerel difeomorfizmadır]].

::: lemma lem:larn-open-orbit (Bir tek yörünge)
Etki geçişlidir: $\Theta$ örtendir.
:::

::: lean lem:larn-open-orbit
:::

Bunu @exr:larn-open-orbit alıştırmasında ispatlarsınız. Düşünce kısadır. Yörünge dönüşümü bir yerel difeomorfizma olduğundan her yörünge açıktır. Bir yörüngenin tümleyeni öteki yörüngelerin bir birleşimidir, dolayısıyla o da açıktır. Bağlantılı bir manifold, boş olmayan ayrık iki açık kümenin birleşimi değildir.

Demek ki $\Theta$, $\mathbb{R}^n$ uzayını $Y$'nin etrafına sarar. $Y$ kompaktsa birebir olamaz, çünkü o zaman $\mathbb{R}^n$, $Y$'ye [[homeomorphism|homeomorf]] olurdu. Sonraki kısım $\Theta$'nın her değeri kaç kez aldığını bulur.

::: example ex:larn-action-oscillators (İki osilatör)
$\mathcal{T}$, $n = 2$ ile @ex:larn-oscillators örneğinde, $F_i = f_i > 0$ çemberlerinin çarpımı olsun. Her $g_i^s$, $(q^i, p_i)$ çiftini döndürür ve öteki çifti olduğu gibi bırakır. $F_i$'nin akışı $(q^i)' = p_i$, $p_i' = -\nu_i^2q^i$'yi çözer, dolayısıyla periyodu $2\pi/\nu_i$'dir. Dolayısıyla $g^\tau(x) = x$ ancak ve ancak $\tau_1 \in \frac{2\pi}{\nu_1}\mathbb{Z}$ ve $\tau_2 \in \frac{2\pi}{\nu_2}\mathbb{Z}$ ise geçerlidir.
:::

::: check chk:larn-action
1. $\mathbb{R}^2$ üzerindeki $\partial_x$ ve $x\,\partial_y$ alanları değişmeli değildir. Akışlarının iki bileşkesini de hesaplayın.
2. $\partial_x + \partial_\theta$ ve $\partial_\theta$ alanlarıyla $Y = \mathbb{R} \times S^1$ olsun. $g^\tau$'yu ve $g^\tau(x_0) = x_0$ olan bütün $\tau$'ları hesaplayın.
3. @lem:larn-open-orbit lemmasının ispatının hangi parçası, birinci eksen boyunca ötelemelerle $\mathbb{R}^2$ üzerinde etki eden $\mathbb{R}$ için bozulur?
:::
