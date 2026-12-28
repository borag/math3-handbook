---
title: Genişletilmiş Lagrange fonksiyonu
source: content/C4-optimization/09-interior-point/02-ipm-augmented.md
source_hash: "43d18135"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ceza yöntemi, $\rho$ büyük alınarak $h(x_\rho) \approx \nu^* / \rho$ olan kısıt hatasını sıfıra götürür. $\nu^*$ değerini bilseydik, cezayı kaydırabilirdik ve sabit bir $\rho$ yeterli olurdu.

::: definition def:ipm-augmented-lagrangian (Genişletilmiş Lagrange fonksiyonu)
$h(x) = 0$ kısıtı altında $f(x)$ fonksiyonunu minimize etme problemi için $\rho > 0$ cezasıyla **genişletilmiş Lagrange fonksiyonu** (augmented Lagrangian) şudur:
$$ L_\rho(x, \nu) = f(x) + \langle \nu, h(x) \rangle + \frac{\rho}{2} \lVert h(x) \rVert^2 . $$ {#eq:ipm-augmented}
:::

::: lean def:ipm-augmented-lagrangian
:::

Bu, @eq:kkt-lagrange-function ile verilen Lagrange fonksiyonuna karesel ceza eklenmiş hâlidir. $x$'e göre gradyanı $\nabla f(x) + J(x)^{\mathsf T} (\nu + \rho h(x))$ ifadesidir. Dolayısıyla $x_+$, $L_\rho(\cdot, \nu)$ fonksiyonunu minimize ediyorsa, $x_+$ Lagrange koşulunu $\nu + \rho h(x_+)$ çarpanıyla sağlar ve yalnızca $h(x_+) = 0$ kısıtı sağlanmayabilir. Bu, çarpanların güncellenmesini akla getirir.

::: algorithm alg:ipm-multipliers (Çarpanlar yöntemi) {lean="none: the routine works with floating point numbers, and Mathlib has no specification for its output"}
Girdi: türevleriyle birlikte $f$ ve $h$, bir başlangıç noktası $x_0$, bir ilk çarpan $\nu_0$, bir ceza $\rho > 0$ ve tur sayısı $N$.
1. $x = x_0$ ve $\nu = \nu_0$ olsun
2. $k = 0, 1, \dots, N - 1$ için:
3. | $L_\rho(\cdot, \nu)$ fonksiyonunu $x$ noktasından başlayan sönümlü Newton yöntemiyle minimize edin ve $x$, bulunan minimum noktası olsun
4. | $\nu = \nu + \rho \, h(x)$ olsun
5. $x$ ve $\nu$ değerlerini döndürün
:::

`examples/C4/interior/` içindeki `Multipliers` fonksiyonunun döngü gövdesi şudur:

```go file=examples/C4/interior/penalty.go region=multipliers
tr := minimize(Augmented(f, h, nu, rho), x) // minimize L_ρ(·, ν)
x = tr.X
next := make([]float64, len(h))
for i := range h {
    next[i] = nu[i] + rho*h[i].F(x) // the multiplier update
}
nu = next
```

@sec:ipm-penalty içindeki örnekte $L_\rho(\cdot, \nu)$ fonksiyonunun minimum noktası $x = y = (\rho - \nu)/(2 + 2\rho)$ olur. Buradan $h = -(\nu + 1)/(1 + \rho)$ bulunur ve güncelleme şunu verir:
$$ \nu_{k+1} + 1 = \frac{\nu_k + 1}{1 + \rho} . $$
Çarpanın hatası her turda sabit $1 + \rho$ sayısına bölünür. $\rho = 1$ ve $\nu_0 = 0$ için $\nu_k = -1 + 2^{-k}$ olur. $\rho = 10$ için hata $11^{-k}$ olur (`TestMultipliers`). @fig:ipm-multipliers ikisini de gösterir. $\rho = 10$ ile ceza yöntemi $h = -1/11$ kısıt hatasında durur. Aynı $\rho$ ile çarpanlar yöntemi ise sekiz turda $10^{-8}$ hatasına ulaşır.

::: figure fig:ipm-multipliers {fig=c4-ipm-multipliers width=0.8}
$x + y = 1$ kısıtı altında $x^2 + y^2$ için, $\nu_0 = 0$ noktasından başlayan çarpanlar yönteminin $\nu_k + 1$ hatası, logaritmik ölçekte. $\rho = 1$ için hata her turda yarıya iner, $\rho = 10$ için on birde birine iner.
:::

## Dual yükseliş

Güncellemenin Bölüm 4'teki kavramlarla bir anlamı vardır. Şu fonksiyonu ele alalım:
$$ d_\rho(\nu) = \inf_x L_\rho(x, \nu) $$
Bu, “$h(x) = 0$ kısıtı altında $f(x) + \frac\rho2 \lVert h(x) \rVert^2$ fonksiyonunu minimize edin” probleminin dual fonksiyonudur; bu problemin çözümleri asıl problemin çözümleriyle aynıdır. Zayıf dualite (@thm:ldual-weak) gereğince her $\nu$ için $d_\rho(\nu) \le p^*$ olur.

::: proposition prop:ipm-multipliers-dual-ascent (Güncelleme bir dual yükseliş adımıdır)
$x_\nu$, $L_\rho(\cdot, \nu)$ fonksiyonunu minimize ediyorsa, her $\nu'$ için şu olur:
$$ d_\rho(\nu') \le d_\rho(\nu) + \langle h(x_\nu), \nu' - \nu \rangle . $$
Dolayısıyla $h(x_\nu)$, içbükey $d_\rho$ fonksiyonunun $\nu$ noktasındaki bir üst gradyanıdır ve $\nu_+ = \nu + \rho \, h(x_\nu)$ güncellemesi onun boyunca atılan $\rho$ uzunluğunda bir adımdır.
:::

::: proof
$L_\rho$, $\nu$'ye göre afin olduğundan $d_\rho(\nu') \le L_\rho(x_\nu, \nu') = L_\rho(x_\nu, \nu) + \langle h(x_\nu), \nu' - \nu \rangle = d_\rho(\nu) + \langle h(x_\nu), \nu' - \nu \rangle$ elde ederiz.
:::

::: lean prop:ipm-multipliers-dual-ascent
:::

Örnekte $d_\rho$, türevi $h(x_\nu) = -(\nu + 1)/(1 + \rho)$ olan içbükey kuadratik bir fonksiyondur, dolayısıyla ikinci türevi $-1/(1 + \rho)$ olur. Gradyan boyunca atılan $\rho$ adımı, hatanın $1 - \rho/(1 + \rho) = 1/(1 + \rho)$ katını bırakır. Daha büyük bir $\rho$, $d_\rho$ fonksiyonunu daha düz yapar ve yükselişi hızlandırır. Ancak @prop:ipm-penalty-conditioning gereğince alt problemlerin koşullanması kötüleşir. Orta büyüklükte bir $\rho$, iyi koşullanmış alt problemlerle hızlı yakınsama sağlar. Yöntemin uygulamada başarılı olmasının nedeni budur.

$g_i(x) \le 0$ eşitsizlikleri için $\lambda_i$ çarpanları negatif olmamalıdır ve güncelleme $\lambda_i \leftarrow \max(0, \lambda_i + \rho \, g_i(x))$ olur [@nocedal2006, Kısım 17.4]. Çarpanlar yöntemi, $L_\rho$ fonksiyonunu değişken bloklarında minimize eden ve @sec:prox-admm kısmında anlatılan çarpanların alternatif yön yöntemine (ADMM) de götürür.

::: check chk:ipm-augmented
“$x = 1$ kısıtı altında $x^2$ fonksiyonunu minimize edin” problemi için $L_\rho(\cdot, \nu)$ fonksiyonunun minimum noktasını bulun ve çarpanlar yönteminin $\nu_{k+1} + 2 = (\nu_k + 2)/(1 + \rho/2)$ ilişkisini verdiğini gösterin. $\nu_0 = 0$ değerinden başlayınca $\rho = 2$ için hatayı $10^{-6}$'nın altına indirmek kaç tur gerektirir?
:::
