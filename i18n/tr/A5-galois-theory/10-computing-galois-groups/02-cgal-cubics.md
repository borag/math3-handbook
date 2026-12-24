---
title: Kübik polinomlar
source: content/A5-galois-theory/10-computing-galois-groups/02-cgal-cubics.md
source_hash: "cad3c84c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İndirgenemez bir kübik polinomun grubu, üç kökü üzerinde geçişli etki eder (@prop:ftgt-transitive). 3. dereceden geçişli bir grubun mertebesi 3'e bölünür, çünkü bir kökün yörüngesinde 3 eleman vardır. $S_3$ içinde mertebesi 3'e bölünen alt gruplar $A_3$ ve $S_3$'tür. Bu ikisi arasındaki seçimi @thm:cgal-discriminant-square yapar.

::: theorem thm:cgal-cubic (Bir kübik polinomun grubu) {lean="none: the proof is long and is left to a later pass"}
$K$ cisminin karakteristiği 0 olsun ve $f \in K[x]$, kökleri $\alpha_1, \alpha_2, \alpha_3$ ve diskriminantı $\Delta$ olan indirgenemez bir kübik polinom olsun. O zaman $L = K(\alpha_1, \sqrt\Delta)$, $f$'nin parçalanma cismidir ve şu eşitlik geçerlidir:
$$ \operatorname{Gal}(f) = \begin{cases} A_3, & \text{eğer } \Delta \text{ şu cisimde bir kare ise: } K, \text{ bu durumda } [L : K] = 3, \\ S_3, & \text{aksi hâlde; bu durumda } [L : K] = 6 . \end{cases} $$
:::

::: proof
Yukarıdaki açıklamalara göre $G$ grubu $A_3$ ya da $S_3$'tür ve hangisi olduğunu @thm:cgal-discriminant-square, 2. madde, söyler. @thm:ftgt-fundamental gereğince $[L : K] = \lvert G\rvert$ olur.

Üreteçler için $f = a(x - \alpha_1)(x - \alpha_2)(x - \alpha_3)$ ve $\delta = (\alpha_1 - \alpha_2)(\alpha_1 - \alpha_3)(\alpha_2 - \alpha_3)$ yazalım. O zaman $f'(\alpha_1) = a(\alpha_1 - \alpha_2)(\alpha_1 - \alpha_3)$ olur, dolayısıyla şunu buluruz:
$$ \alpha_2 - \alpha_3 = \frac{a\delta}{f'(\alpha_1)}, \qquad \alpha_2 + \alpha_3 = -\frac{b}{a} - \alpha_1 , $$
burada $b$, $x^2$'nin katsayısıdır. İkisi de $K(\alpha_1, \delta)$ içindedir, bu yüzden $\alpha_2$ ve $\alpha_3$ de bu cismin içindedir ve $L = K(\alpha_1, \delta)$ olur. Son olarak $\sqrt\Delta = \pm a^2\delta$ olduğundan $K(\alpha_1, \delta) = K(\alpha_1, \sqrt\Delta)$ olur.
:::

Demek ki bir kübik polinom için test kısadır: $f$'nin $K$ içinde kökü olmadığını kontrol edin, $\Delta$'yı hesaplayın ve bir kare olup olmadığına bakın.

::: example ex:cgal-cubic-groups (Bölüm 2'den iki kübik polinom)
Bölüm 2'de @sec:splf-splitting, $x^3 - 2$ ile $x^3 - 3x + 1$ polinomlarını karşılaştırdı ve diskriminantın bunları birbirinden ayıracağına söz verdi. İkisi de $\mathbb{Q}$ üzerinde indirgenemezdir: $\pm 1, \pm 2$ arasında kökleri yoktur.

1. $x^3 - 3x + 1$ için $\Delta = 81 = 9^2$ olur, bu yüzden grubu $A_3$'tür ve $L = \mathbb{Q}(\alpha_1)$ cisminin derecesi 3'tür. Kökler $k = 1, 2, 4$ için $2\cos(2\pi k/9)$ sayılarıdır, çünkü $(2\cos t)^3 - 3(2\cos t) = 2\cos 3t$ ve $2\cos(2\pi k/3) = -1$. $\alpha \mapsto \alpha^2 - 2$ dönüşümü $2\cos t$'yi $2\cos 2t$'ye gönderir; dolayısıyla her kökü başka bir köke gönderir ve grubu üretir. $L$ cismi, dokuzuncu siklotomik cismin gerçek alt cismi olan $\mathbb{Q}(\zeta_9 + \zeta_9^{-1})$ cismidir (@thm:cycl-galois-group).
2. $x^3 - 2$ için $\Delta = -108 = (6\sqrt{-3})^2$ olur. Bu, $\mathbb{Q}$ içinde bir kare değildir, bu yüzden grubu $S_3$'tür; @prop:splf-cbrt2-s3 bunu elle bulmuştu. $A_3$'ün sabit cismi, $\omega = e^{2\pi i/3}$ olmak üzere $\mathbb{Q}(\sqrt{-3}) = \mathbb{Q}(\omega)$ cismidir; @prop:ftgt-s3 bu cismi $\langle\rho\rangle$ alt grubuna karşılık getirmişti.
:::

Gerçek köklerin sayısı grubu belirlemez: $x^3 - 3x + 1$ polinomunun üç gerçek kökü, $x^3 - 2$ polinomunun bir gerçek kökü vardır. İki grup, alt cisim kafesleriyle birlikte @fig:cgal-cubic-lattices içinde görülür. Her durumda $\sqrt\Delta$, $G \cap A_3$ grubunun sabit cismini işaretler.

::: figure fig:cgal-cubic-lattices {fig=a5-cgal-cubic-lattices width=0.95}
İki kübik polinom için $G$'nin alt grupları ve $L$'nin cisimleri. Solda: $\sqrt\Delta = 9 \in \mathbb{Q}$ olan $x^3 - 3x + 1$; bu yüzden $G = A_3$ olur ve $\mathbb{Q}$ ile $L$ arasında, ikisinden de farklı bir cisim yoktur. Sağda: $\sqrt\Delta = 6\sqrt{-3}$ olan $x^3 - 2$; bu yüzden $G = S_3$ olur ve $A_3$, vurgulu renkle gösterilen $\mathbb{Q}(\sqrt{-3})$ cismine karşılık gelir. Sağdaki kafesin üç kübik cismi çizilmemiştir.
:::

Pozitif bir diskriminant üç gerçek kök verir ama kare olmak zorunda değildir. $x^3 - 4x + 2$ kübik polinomu 2 için Eisenstein ölçütüyle indirgenemezdir ve $\Delta = 256 - 108 = 148 = 2^2 \cdot 37$ olur. Yani üç gerçek kökü vardır ve grubu $S_3$'tür.

::: pitfall pit:cgal-cubic-reducible (Kübik polinom indirgenemez olmalıdır)
Bu test $f$'nin indirgenemez olmasını ister. $x^3 - x = x(x - 1)(x + 1)$ kübik polinomunda $\Delta = -4(-1)^3 = 4 = 2^2$ olur, yani bir karedir, ama grubu $A_3$ değil, aşikâr gruptur. $x(x^2 - 2)$ kübik polinomunda $\Delta = 32$ olur, bir kare değildir ve grubunun mertebesi 6 değil, 2'dir. İndirgenebilir bir kübik polinomun grubu, ikinci dereceden çarpanının grubudur.
:::

Örnek sayısı arttıkça devirli kübik polinomlar daha çok göze çarpar. @ex:cgal-cubic-discriminants örneğindeki altı kübik polinomdan üçünün diskriminantı bir karedir: $x^3 - 3x + 1$, $x^3 - 7x + 7$ ve $x^3 + x^2 - 2x - 1$. Her birinin üç gerçek kökü vardır ve böyle olmak zorundadır: devirli bir kübik cisim bir kök içerir, dolayısıyla üç kökü de içerir ve bir gerçek kök onu gerçek bir cisim yapar.

::: check chk:cgal-cubics
1. $x^3 - 3x - 1$ polinomunun $\mathbb{Q}$ üzerindeki grubunu bulun.
2. $x^3 - 2$ polinomunun $\mathbb{Q}(\sqrt{-3})$ üzerindeki grubunu bulun.
3. $\mathbb{Q}$ üzerinde $\Delta < 0$ olan ve grubu $A_3$ olan indirgenemez bir kübik polinom var mıdır?
:::
