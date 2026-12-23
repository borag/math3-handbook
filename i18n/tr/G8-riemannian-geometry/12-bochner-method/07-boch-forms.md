---
title: "Daha yüksek dereceli formlar"
source: content/G8-riemannian-geometry/12-bochner-method/07-boch-forms.md
source_hash: "50eba1d7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$1$-formlar için eğrilik terimi $\operatorname{Ric}$'tir. $k$-formlar için onun yerini ne alır? Aynı ispat bir cevap verir ve Kısım 4.4'ün eğrilik operatörü bu cevabı okunur kılar.

## Eğrilik terimi

Her $\Xi \in \Lambda^2 T_pM$, $T_pM$ üzerinde çarpık simetrik bir dönüşüm olarak, çarpım kuralı gereğince de formlar üzerinde etki eder:
$$ (x \wedge y) w = \langle y, w \rangle x - \langle x, w \rangle y , \qquad (\Xi\omega)(Y_1, \dots, Y_k) = -\sum_j \omega(Y_1, \dots, \Xi Y_j, \dots, Y_k) . $$ {#eq:boch-action}
O zaman $\langle \Xi w, z \rangle = \langle \Xi, z \wedge w \rangle$'dir. Demek ki @eq:rcur-operator, $T_pM$'nin ve formların dönüşümleri olarak, $R(x, y) = \hat{R}(x \wedge y)$ olduğunu söyler. Formlar üzerinde de $\Xi$ çarpık simetriktir ve
$$ (e_a \wedge e_b) \omega = e^a \wedge i_{e_b}\omega - e^b \wedge i_{e_a}\omega , $$ {#eq:boch-basis-action}
çünkü iki taraf da çarpım kuralını sağlar ve $1$-formlar üzerinde uyuşur.

::: proposition prop:boch-forms ($k$-formlar için Weitzenböck formülü)
Her $\omega$ $k$-formu için
$$ \Delta_H\omega = \nabla^*\nabla\omega + \mathcal{R}(\omega) , \qquad \mathcal{R}(\omega) = \sum_{i,j} e^i \wedge i_{e_j} \big( R(e_j, e_i)\omega \big) . $$ {#eq:boch-forms}
$\Xi_\alpha$, $\Lambda^2 T_pM$'nin $\hat{R} \, \Xi_\alpha = \lambda_\alpha \Xi_\alpha$ olan bir ortonormal tabanı olsun. O zaman $p$'de
$$ \langle \mathcal{R}(\omega), \omega \rangle = \sum_\alpha \lambda_\alpha \, |\Xi_\alpha\omega|^2 . $$ {#eq:boch-operator-term}
:::

::: proof
$p$'de paralel olan bir çatı alın. @lem:boch-d ve @eq:boch-codifferential gereğince
$$ d\delta\omega = -\sum_{i,j} e^i \wedge i_{e_j} \nabla^2_{ij}\omega , \qquad \delta d\omega = -\sum_{i,j} i_{e_j} \big( e^i \wedge \nabla^2_{ji}\omega \big) . $$
$i_{e_j}(e^i \wedge \beta) = \delta_{ij}\beta - e^i \wedge i_{e_j}\beta$ olduğundan ikinci toplam $\nabla^*\nabla\omega + \sum e^i \wedge i_{e_j} \nabla^2_{ji}\omega$'dır. @eq:boch-commute ile ikisinin toplamı @eq:boch-forms eşitliğidir.

$\mathcal{R}(\omega)$'da $i$ ile $j$'nin yerlerini değiştirin ve ortalamayı alın. @eq:boch-basis-action gereğince
$$ \mathcal{R}(\omega) = \tfrac12 \sum_{i,j} (e_i \wedge e_j) \hat{R}(e_j \wedge e_i) \omega = -\sum_{i<j} (e_i \wedge e_j) \hat{R}(e_i \wedge e_j) \omega = -\sum_\alpha \Xi_\alpha \hat{R}(\Xi_\alpha) \omega . $$ {#eq:boch-casimir}
Son adım, $\Lambda^2 T_pM$'nin bir ortonormal tabanı üzerinden toplam tabana bağlı olmadığı için geçerlidir. Demek ki $\langle \mathcal{R}(\omega), \omega \rangle = -\sum \lambda_\alpha \langle \Xi_\alpha\Xi_\alpha\omega, \omega \rangle$'dır ve $\Xi_\alpha$ çarpık simetriktir.
:::

$k = 1$ için @eq:boch-forms, @eq:boch-ricci-term gereğince @eq:boch-weitzenbock formülüdür. Birim küre üzerinde $\hat{R} = 1$'dir. O zaman @eq:boch-casimir ifadesinin basit bir değeri vardır. $e_a \wedge e_b$'yi $e^1 \wedge \dots \wedge e^k$'ye iki kez uygulayın. $a, b$'den tam olarak biri $1, \dots, k$ arasındaysa sonuç $-e^1 \wedge \dots \wedge e^k$'dir. Değilse $0$'dır. Birinci türden $k(n-k)$ çift vardır, dolayısıyla her $k$-form için
$$ -\sum_\alpha \Xi_\alpha\Xi_\alpha\omega = k(n-k) \, \omega , \qquad \sum_\alpha |\Xi_\alpha\omega|^2 = k(n-k) \, |\omega|^2 $$ {#eq:boch-sphere-term}
geçerlidir. Demek ki $S^n$ üzerinde $\mathcal{R}(\omega) = k(n-k)\omega$'dır. $k = 1$ için bu, $\operatorname{Ric} = n - 1$'dir.

## Pozitif eğrilik operatörleri

::: theorem thm:boch-meyer (Meyer; Gallot ve Meyer)
$M$, boyutu $n$ olan, eğrilik operatörünün hiçbir noktada negatif özdeğeri olmayan kompakt ve bağlantılı bir Riemann manifoldu olsun.

1. Her harmonik form paraleldir. Demek ki $\dim \mathcal{H}^k(M) \le \binom{n}{k}$ ve $b_k(M) \le \binom{n}{k}$'dir.
2. Bir noktada bütün özdeğerler pozitifse $0 < k < n$ için $\mathcal{H}^k(M) = 0$ ve $b_k(M) = 0$'dır.
:::

Daha önce olduğu gibi, $b_k$ üzerine ifadeler @thm:boch-hodge teoreminin ispatsız ifade edilen kısmını kullanır.

::: proof
$\Delta_H\omega = 0$ olsun. @eq:boch-forms eşitliğinin $\omega$ ile iç çarpımını ve sonra integralini alın. @prop:boch-rough ve @eq:boch-operator-term gereğince
$$ \int_M |\nabla\omega|^2 \, dV_g + \int_M \sum_\alpha \lambda_\alpha |\Xi_\alpha\omega|^2 \, dV_g = 0 . $$ {#eq:boch-meyer}
İki integrant da $\ge 0$'dır, dolayısıyla $\omega$ paraleldir ve ikinci integrant her yerde $0$'dır. Paralel bir form, tek bir noktadaki değerinden bilinir. Madde 2'deki noktada bütün $\lambda_\alpha > 0$'dır, dolayısıyla bütün $\Xi_\alpha\omega = 0$'dır. @eq:boch-sphere-term gereğince orada $k(n-k)|\omega|^2 = 0$'dır. Demek ki bu noktada, dolayısıyla her yerde $\omega = 0$'dır.
:::

Bu koşul $K$'nin işareti üzerine bir koşuldan daha güçlüdür. Ortonormal $x, y$ için $K(x, y) = \langle \hat{R}(x \wedge y), x \wedge y \rangle$'dir. Demek ki $\hat{R} > 0$, $K > 0$'ı gerektirir. Karşıtı yanlıştır ve karmaşık projektif uzay, $K > 0$'ın madde 2 için yetmediğini gösterir.

::: example ex:boch-cpn (Karmaşık projektif uzay)
$J$, $1 \le K \le 4$ ve $n \ge 2$ olan $\mathbb{C}P^n$'nin teğet uzayları üzerinde $i$ ile çarpma olsun. Bir $e_1, Je_1, \dots, e_n, Je_n$ ortonormal tabanı için $\Omega = \sum e_j \wedge Je_j$ ve $J(x \wedge y) = Jx \wedge Jy$ olsun. Eğrilik operatörü şudur:
$$ \hat{R}(\xi) = \xi + J\xi + 2 \langle \xi, \Omega \rangle \Omega . $$ {#eq:boch-cpn}
Gerçekten $\langle x \wedge y, \Omega \rangle = \langle Jx, y \rangle$'dir, dolayısıyla sağ taraf @cor:rcur-cpn içindeki gibi $K = 1 + \langle Jx, y \rangle^2 + 2\langle Jx, y \rangle^2$ verir. $a_{xy} = \langle Jx, y \rangle$ ile son iki terim $a_{xz}a_{yw} - a_{xw}a_{yz} + 2a_{xy}a_{zw}$ verir ve bunun $x, y, w$ üzerinden devirli toplamı $0$'dır. Demek ki birinci Bianchi özdeşliği geçerlidir ve @prop:rcur-sectional-determines eşitliği verir.

$\Lambda^2$ üzerinde $J^2 = 1$'dir. Demek ki $\hat{R}$, $J\xi = -\xi$ olan yerde, örneğin $\xi = e_1 \wedge e_2 - Je_1 \wedge Je_2$ için $0$'dır. $J\xi = \xi$ ve $\xi \perp \Omega$ olan yerde $2$, $\Omega$ üzerinde $2n + 2$'dir. $\mathbb{C}P^2$ için özdeğerler $0, 0, 2, 2, 2, 6$'dır. Demek ki $K \ge 1$ olduğu hâlde $\hat{R}$ yalnızca negatif olmayandır.

Paralel bir $2$-form vardır: $\omega(X, Y) = \langle JX, Y \rangle$. $[z_0 : z'] \mapsto [z_0 : -z']$ dönüşümü, bir $p$ sabit noktası olan bir izometridir, $\omega$'yı korur ve $T_p$ üzerinde $-1$ olarak etki eder. Demek ki üç vektöre bağlı bir form olan $(\nabla\omega)_p$, $-(\nabla\omega)_p$'ye eşittir ve $0$'dır. İzometri grubu geçişlidir, dolayısıyla $\nabla\omega = 0$'dır. $\omega, \omega \wedge \omega, \dots, \omega^n$ kuvvetleri paraleldir, dolayısıyla harmoniktir ve $\omega^n \ne 0$'dır. Demek ki @prop:boch-shortest gereğince $0 \le j \le n$ için $b_{2j}(\mathbb{C}P^n) \ge 1$'dir. @thm:boch-meyer ile, $n \ge 2$ olan $\mathbb{C}P^n$ üzerindeki hiçbir metriğin, her yerde negatif olmayan ve bir noktada pozitif olan bir eğrilik operatörü yoktur.
:::

Demek ki madde 2'deki varsayımın yerine daha zayıf olan $K > 0$ koşulu konamaz. Ama başka bir yoldan zayıflatılabilir. Petersen ve Wink, en küçük $n - k$ özdeğerin toplamı pozitifse $1 \le k \le \frac{n}{2}$ için $b_k = 0$ olduğunu gösterdi (@exr:boch-lowest).

::: check chk:boch-forms
1. $k = n$ için $\mathcal{R}(\omega)$ nedir? @eq:boch-operator-term eşitliğini kullanın.
2. $S^2 \times S^2$'nin harmonik $2$-formlarını bulun. @thm:boch-meyer teoreminin sınırıyla karşılaştırın.
3. $S^1 \times S^3$'ün, @thm:boch-meyer teoreminin 2\. maddesindeki gibi bir metriği olabilir mi?
:::
