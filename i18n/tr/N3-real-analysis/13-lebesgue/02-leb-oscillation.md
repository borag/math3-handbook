---
title: Salınım
source: content/N3-real-analysis/13-lebesgue/02-leb-oscillation.md
source_hash: "36d2d71f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir noktadaki süreklilik, $f$ fonksiyonunun o noktanın yakınındaki değerlerinin birbirine yakın olduğunu söyler. Salınım ise bu değerlerin birbirinden ne kadar uzak kaldığını ölçer. Sürekliliğin evet ya da hayır sorusunu bir sayıya çevirir ve bu sayının büyük olduğu kümeler kapalıdır.

## Bir noktadaki salınım

N1, bir $J$ aralığında sınırlı bir fonksiyonun supremumu ile infimumu arasındaki $M - m = \sup \{ |f(y) - f(z)| : y, z \in J \}$ farkını kullandı (@lem:ri-oscillation). Bu farka $f$ fonksiyonunun $J$ üzerindeki salınımı diyoruz ve $\operatorname{osc}(f, J)$ yazıyoruz. Daha kısa bir aralık daha küçük ya da eşit bir değer verir.

::: definition def:leb-oscillation (Salınım)
$f$, $[a, b]$ üzerinde sınırlı olsun ve $x \in [a, b]$ alalım. $\delta > 0$ için $J_\delta = [a, b] \cap (x - \delta, x + \delta)$ olsun. $f$ fonksiyonunun $x$ noktasındaki **salınım**ı (oscillation) şudur:
$$ \omega_f(x) = \lim_{\delta \to 0^+} \operatorname{osc}(f, J_\delta) = \inf_{\delta > 0} \operatorname{osc}(f, J_\delta) . $$ {#eq:leb-oscillation}
:::

::: lean def:leb-oscillation
:::

Limit vardır, çünkü $\operatorname{osc}(f, J_\delta)$ değeri $\delta$ küçüldükçe azalır ve en az $0$'dır.

::: proposition prop:leb-oscillation-continuity (Salınım ve süreklilik)
$[a, b]$ üzerinde sınırlı bir $f$ fonksiyonu ancak ve ancak $\omega_f(x) = 0$ ise $x$ noktasında süreklidir.
:::

::: proof
$f$, $x$ noktasında sürekli olsun ve $\varepsilon > 0$ alalım. Bir $\delta > 0$ için $y \in J_\delta$ iken $|f(y) - f(x)| < \varepsilon$ olur. O zaman $y, z \in J_\delta$ için $|f(y) - f(z)| < 2 \varepsilon$ olur, dolayısıyla $\omega_f(x) \le 2 \varepsilon$ bulunur. Tersine, $\omega_f(x) = 0$ ve $\varepsilon > 0$ ise bir $\delta$ için $\operatorname{osc}(f, J_\delta) < \varepsilon$ olur. $x \in J_\delta$ olduğundan, bu her $y \in J_\delta$ için $|f(y) - f(x)| < \varepsilon$ verir.
:::

::: lean prop:leb-oscillation-continuity
:::

::: example ex:leb-oscillations (Salınımlar)
1. $f$ fonksiyonunun $x$ noktasında bir sıçraması olsun: $f(x^-)$ ve $f(x^+)$ tek yönlü limitleri vardır ve birbirinden farklıdır, $f(x)$ ise bunların arasındadır. O zaman $\omega_f(x) = |f(x^+) - f(x^-)|$ olur. Bu, sıçramanın büyüklüğüdür.
2. $x \ne 0$ için $f(x) = \sin(1/x)$ ve $f(0) = 0$ olsun. $0$ çevresindeki her aralık, $f = 1$ olan noktalar ve $f = -1$ olan noktalar içerir. Dolayısıyla $\omega_f(0) = 2$ olur.
3. Thomae fonksiyonu $T$ için her noktada $\omega_T(x) = T(x)$ olur: $T$ fonksiyonunun her noktadaki limiti $0$'dır (@prop:cont-thomae), bu yüzden $x$ yakınındaki ve $T(x)$ dışındaki değerler $0$'a yakındır.
4. Dirichlet fonksiyonunun her noktadaki salınımı $1$'dir.
:::

@fig:leb-oscillation ilk iki durumu gösteriyor.

::: figure fig:leb-oscillation {fig=n3-leb-oscillation width=0.9}
(a) $x = 1$ noktasında büyüklüğü $1$ olan bir sıçraması bulunan fonksiyon. $1$ çevresindeki her $J_\delta$ aralığında değerler, yüksekliği $1$'e yakın bir bandı doldurur, bu yüzden $1$ noktasındaki salınım $1$'dir. (b) $0$ noktasında değeri $0$ olan $\sin(1/x)$ fonksiyonu. $0$ çevresindeki her aralık $1$ ve $-1$ değerlerini içerir, bu yüzden $0$ noktasındaki salınım $2$'dir.
:::

## Büyük salınımlı kümeler

::: proposition prop:leb-oscillation-closed (Büyük salınım kapalı bir koşuldur)
$f$, $[a, b]$ üzerinde sınırlı olsun ve $\varepsilon > 0$ alalım. $D_\varepsilon = \{ x \in [a, b] : \omega_f(x) \ge \varepsilon \}$ kümesi kapalıdır. $f$ fonksiyonunun sürekli olmadığı noktaların $D$ kümesi, $n \ge 1$ için $D_{1/n}$ kümelerinin birleşimidir.
:::

::: proof
$D_\varepsilon$ kümesinin $[a, b]$ içindeki tümleyeninin $[a, b]$ içinde açık olduğunu gösteririz. $\omega_f(x) < \varepsilon$ olsun ve $\operatorname{osc}(f, J_\delta) < \varepsilon$ olacak şekilde bir $\delta > 0$ seçelim. $|x' - x| < \delta / 2$ olan bir $x' \in [a, b]$ alalım. $x'$ çevresindeki $\delta/2$ yarıçaplı aralık, $x$ çevresindeki $\delta$ yarıçaplı aralığın içinde kalır. Böylece $\omega_{f}(x') \le \operatorname{osc}(f, J_\delta) < \varepsilon$ olur ve $x' \notin D_\varepsilon$ bulunur. Demek ki $D_\varepsilon$ kümesi $[a, b]$ içinde kapalıdır, dolayısıyla $\mathbb{R}$ içinde de kapalıdır. @prop:leb-oscillation-continuity gereğince ancak ve ancak $\omega_f(x) > 0$ ise, yani bir $n$ için $\omega_f(x) \ge 1/n$ ise $x \in D$ olur.
:::

Demek ki sınırlı bir fonksiyonun süreksizlik noktalarının kümesi bir $F_\sigma$ kümesidir (@def:baire-f-sigma). Bu, süreklilik noktalarının bir $G_\delta$ kümesi oluşturduğunu gösteren @thm:baire-continuity-points ile uyumludur. $D_\varepsilon$ kümeleri kapalı ve sınırlıdır, dolayısıyla kompakttır. Lebesgue ölçütü bu kompaktlığı kullanır.

::: check chk:leb-oscillation
1. $[-1, 1]$ üzerinde $f(x) = \lfloor x \rfloor$ için ve $f(0) = 0$ olmak üzere $f(x) = x \sin(1/x)$ için $\omega_f(0)$ değerini bulun.
2. $f$, $[0, 1]$ üzerinde $[0, \frac12]$ aralığının gösterge fonksiyonu olsun. $0 < \varepsilon \le 1$ için $D_\varepsilon$ kümelerini bulun.
3. $[0, 1]$ üzerindeki Thomae fonksiyonu için $D_{1/3}$ kümesini betimleyin.
:::
