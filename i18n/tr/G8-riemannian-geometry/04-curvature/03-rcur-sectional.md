---
title: "Kesit eğriliği"
source: content/G8-riemannian-geometry/04-curvature/03-rcur-sectional.md
source_hash: "932129b0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:rcur-sectional (Kesit eğriliği)
$\sigma \subseteq T_pM$, tabanı $u, v$ olan bir düzlem, yani $2$ boyutlu bir alt uzay olsun. Bu durumda $\sigma$'nın **kesit eğriliği** (sectional curvature) şudur:
$$ K(\sigma) = K(u, v) = \frac{\langle R(u, v) v, u \rangle}{|u|^2 |v|^2 - \langle u, v \rangle^2} . $$ {#eq:rcur-sectional}
:::

Payda, $u$ ile $v$'nin paralelkenarının alanının karesidir. $R(u, v, z, w)$, $u, v$'ye göre ve $z, w$'ye göre çarpık simetrik olduğundan, tabanın determinantı $d$ olan bir matrisle değiştirilmesi payı da paydayı da $d^2$ ile çarpar. Demek ki $K(\sigma)$ yalnızca düzleme bağlıdır.

$n = 2$ için her noktada tek bir düzlem vardır ve $K$, $M$ üzerinde bir fonksiyondur. $M$, $\mathbb{R}^3$'te olmadığında da ona Gauss eğriliği deriz. $\mathbb{R}^3$'teki bir yüzey için bu, @eq:rcur-chart formülünden sonra gördüğümüz gibi, G3'ün [[gauss-curvature|Gauss eğriliği]]dir. Ortonormal bir çatıda @ex:lcc-warped-frame, $dr^2 + f(r)^2 d\theta^2$ metriği için $K = -f''/f$ verir.

::: example ex:rcur-spheroid (Bir sferoit)
Yarı eksenleri $1$ ve $c$ olan elipsi, yarı uzunluğu $c$ olan eksen etrafında döndürün. $(\sin\varphi \cos\theta, \sin\varphi \sin\theta, c \cos\varphi)$ noktası, $w^2 = \cos^2\varphi + c^2 \sin^2\varphi$ ile $w^2 d\varphi^2 + \sin^2\varphi \, d\theta^2$ metriğini verir. Profilin $r$ yay uzunluğu için $dr = w \, d\varphi$'dir. $f = \sin\varphi$ ile $\frac{df}{dr} = \frac{\cos\varphi}{w}$ elde ederiz. $w^2 + (c^2 - 1) \cos^2\varphi = c^2$ olduğundan ikinci türev $-\frac{c^2 \sin\varphi}{w^4}$ ve $K = \frac{c^2}{w^4}$'tür. Kutuplarda $K = c^2$, ekvator üzerinde $K = 1/c^2$'dir.
:::

## Düzlemler tensörü belirler

::: proposition prop:rcur-sectional-determines (Kesit eğriliği tensörü belirler)
$R$ ve $R'$, $\mathcal{R}(V)$'de olsun. Her $u, v \in V$ için $R(u, v, v, u) = R'(u, v, v, u)$ ise $R = R'$'dür.
:::

::: proof
$D = R - R'$ farkı $\mathcal{R}(V)$'dedir ve her $u, v$ için $D(u, v, v, u) = 0$'dır. $u$ yerine $u + w$ koyun. Karışık terimler $D(u, v, v, w) + D(w, v, v, u) = 0$ verir. Simetriler gereğince iki terim eşittir: $D(w, v, v, u) = D(v, u, w, v) = D(u, v, v, w)$. Dolayısıyla $D(u, v, v, w) = 0$'dır. Şimdi $v$ yerine $v + z$ koyun. $D(u, v, z, w) = -D(u, z, v, w)$ elde ederiz, dolayısıyla $D$ ikinci ve üçüncü argümana göre çarpık simetriktir. Birinci ve ikinci argümana göre de çarpık simetriktir. Demek ki ilk üç argümanın devirli bir değişimi altında değişmez ve birinci Bianchi özdeşliği $3D = 0$ olduğunu söyler.
:::

::: corollary cor:rcur-constant (Sabit eğrilik)
Bir $p$ noktasında bütün düzlemlerin kesit eğriliği ancak ve ancak şu eşitlik sağlanıyorsa $k$'dir:
$$ R(X, Y) Z = k \big( \langle Y, Z \rangle X - \langle X, Z \rangle Y \big) \qquad \text{şu vektörlerin her biri için: } X, Y, Z \in T_pM . $$ {#eq:rcur-constant}
:::

::: proof
@eq:rcur-constant eşitliğinin sağ tarafı, $W$ ile eşlendiğinde, $\mathcal{R}(T_pM)$'de bir formdur ve onun için $K(\sigma) = k$'dir. @prop:rcur-sectional-determines gereğince bu özelliği taşıyan başka form yoktur.
:::

Bir haritada $R_{ijkl} = k \, (g_{il} g_{jk} - g_{ik} g_{jl})$'dir. Bütün noktalardaki bütün düzlemler için $K(\sigma) = k$ ise $M$'nin eğriliği sabittir ve $k$'dir deriz.

::: example ex:rcur-models (Üç model uzay)
$\kappa$, $1$, $0$ ya da $-1$ olsun ve $g = \big( 1 + \frac{\kappa}{4} |x|^2 \big)^{-2} \sum_i (dx^i)^2$ metriğini alın. $\kappa = 1$ için bu, stereografik izdüşümün haritasında $S^n$ birim küresidir, $\kappa = -1$ için ise @prop:rmet-hyperbolic-models içindeki yuvar modelinde $\mathbb{H}^n$'dir. İki durumda da alışılmış koordinatların yerine $\frac{x}{2}$ koyduk. $g_{ij} = \big( 1 - \frac{\kappa}{2} |x|^2 + \dots \big) \delta_{ij}$ olduğundan $x = 0$'da birinci türevler sıfırdır ve $\partial_k \partial_l g_{ij} = -\kappa \, \delta_{kl} \delta_{ij}$'dir. @eq:rcur-chart gereğince
$$ R_{ijkl} = \tfrac{\kappa}{2} \big( {-\delta_{ik} \delta_{jl}} - \delta_{jl} \delta_{ik} + \delta_{il} \delta_{jk} + \delta_{jk} \delta_{il} \big) = \kappa \, ( \delta_{il} \delta_{jk} - \delta_{ik} \delta_{jl} ) . $$
Demek ki bu noktadaki bütün düzlemlerin eğriliği $\kappa$'dır. @prop:rmet-models-symmetric gereğince bir izometri bu noktayı başka herhangi bir noktaya götürür. Dolayısıyla $S^n$'nin, $\mathbb{R}^n$'nin ve $\mathbb{H}^n$'nin eğrilikleri sabittir ve sırasıyla $1$, $0$ ve $-1$'dir.
:::

$g$'yi bir $c^2$ sabitiyle çarparsanız $\nabla$ ve $R(X, Y)Z$ değişmez, $K$ ise $c^2$'ye bölünür. Demek ki $S^n(r)$'nin eğriliği $1/r^2$'dir.

## Bir çarpım

::: example ex:rcur-two-spheres (İki kürenin çarpımındaki düzlemler)
$M = S^2 \times S^2$, çarpım metriğiyle verilsin ve bir vektörün iki çarpandaki kısımları için $u = u_1 + u_2$ yazın. @exr:lcc-product gereğince eğrilik tensörü iki tensörün toplamıdır, dolayısıyla
$$ \langle R(u, v)v, u \rangle = |u_1 \wedge v_1|^2 + |u_2 \wedge v_2|^2 , \qquad |a \wedge b|^2 = |a|^2 |b|^2 - \langle a, b \rangle^2 . $$ {#eq:rcur-product}
Ortonormal $u, v$ için bu $K(u, v)$'dir. $|u_1|^2 = a$ ve $|v_1|^2 = b$ ile $0 \le K(u, v) \le ab + (1 - a)(1 - b) \le 1$ elde ederiz. $1$ değeri çarpanların iki teğet düzlemine aittir. $0$ değeri, her çarpandan birer yön içeren bir düzleme aittir. Bu düzlem, iki büyük çemberin çarpımı olan düz bir simide teğettir.

Aradaki değerleri görmek için $(e_1, e_2)$ ve $(f_1, f_2)$ iki çarpandaki ortonormal tabanlar olsun ve $u = \cos\alpha \, e_1 + \sin\alpha \, f_1$ ile $v = \cos\beta \, e_2 + \sin\beta \, f_2$'nin düzlemini alın. O zaman $K = \cos^2\alpha \cos^2\beta + \sin^2\alpha \sin^2\beta$'dır (@fig:rcur-planes).
:::

::: figure fig:rcur-planes {fig=g8-rcur-planes width=1.0}
$S^2 \times S^2$'nin @ex:rcur-two-spheres içindeki düzlemlerinin kesit eğriliği. (a) $\alpha$ ve $\beta$ açıları üzerinde $K$'nin seviye çizgileri. $1$ değeri karşılıklı iki köşede, $0$ değeri öbür iki köşededir. (b) $\alpha = \beta$ köşegeni boyunca ve $\alpha + \beta = 90^\circ$ boyunca $K$. $\alpha = 45^\circ$ olan bütün düzlemler için $K = \frac{1}{2}$'dir.
:::

::: check chk:rcur-sectional
1. $dr^2 + e^{2r} d\theta^2$ metriği için $K$'yi hesaplayın.
2. $S^2(r) \times \mathbb{R}$'nin kesit eğrilikleri nelerdir?
3. $S^2 \times S^2$'de $K(u, v) = \frac{1}{4}$ olan ortonormal bir çift bulun.
:::
