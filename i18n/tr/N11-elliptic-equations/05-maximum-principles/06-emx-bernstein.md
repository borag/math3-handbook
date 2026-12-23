---
title: "Bernstein yöntemi"
source: content/N11-elliptic-equations/05-maximum-principles/06-emx-bernstein.md
source_hash: "8ba283b1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Gradyanın karesi için bir denklem

Bir maksimum ilkesi $u$'yu sınırlar. $\nabla u$'yu da sınırlayabilir mi? Bernstein, $|\nabla u|^2$'nin kendisi için bir eşitsizlik buldu. $C^3$ sınıfından $u$ için
$$ \Delta |\nabla u|^2 = 2 |D^2 u|^2 + 2 \nabla u \cdot \nabla (\Delta u) , \qquad |D^2 u|^2 = \sum_{i,j} (\partial_{ij} u)^2 . $$ {#eq:emx-bochner}
Bu, çarpım kuralıdır: $\partial_{ii} (\partial_j u)^2 = 2 (\partial_{ij} u)^2 + 2 \, \partial_j u \, \partial_{iij} u$. $u$ harmonikse $P = |\nabla u|^2$ ile $\Delta P \ge 0$'dır. Demek ki $|\nabla u|$ maksimumunu sınırda alır. İyi terim $2 |D^2 u|^2$ henüz kullanılmadı. Bir kesme fonksiyonunun bedelini o öder ve o zaman sınırda hiçbir bilgiye gerek kalmaz.

::: proposition prop:emx-bernstein (İç gradyan sınırı)
$f$, $\mathbb{R}$ üzerinde $C^1$ sınıfından olsun ve $u$, $B = B_R(y)$ yuvarında $C^3$ sınıfından olsun, orada $-\Delta u = f(u)$ ve $|u| \le M$ olsun. $F$, $|f|$'nin, $G$ de $f'_+$'nın $[-M, M]$ üzerindeki maksimumu olsun. O zaman
$$ |\nabla u(y)|^2 \le \Big( G + \frac{2n + 16}{R^2} \Big) \Big( M^2 + \frac{R^2}{n} \, M F \Big) . $$ {#eq:emx-bernstein}
:::

::: proof
$y = 0$ alırız. Sınırı her daha küçük yarıçap için ispatlayıp yarıçapı $R$'ye götürmek yeterlidir. Demek ki $u$, $\bar B$ üzerinde $C^3$ sınıfından olsun. $\zeta = 1 - |x|^2 / R^2$, $P = |\nabla u|^2$ ve $\lambda = G + \frac{2n + 16}{R^2}$ ile $z = \zeta^2 P + \lambda u^2$ olsun.

*Birinci kısım.* @eq:emx-bochner eşitliğinden ve $\nabla (\Delta u) = -f'(u) \nabla u$'dan $\Delta P \ge 2 |D^2 u|^2 - 2 G P$ elde ederiz. Ayrıca $\nabla P = 2 D^2 u \, \nabla u$'dur, dolayısıyla
$$ 2 \nabla (\zeta^2) \cdot \nabla P \ge -8 \zeta \, |\nabla \zeta| \, |D^2 u| \, |\nabla u| \ge -2 \zeta^2 |D^2 u|^2 - 8 |\nabla \zeta|^2 P . $$
$|\nabla \zeta|^2 = 4 |x|^2 / R^4 \le 4 / R^2$ ve $\Delta (\zeta^2) = 2 \zeta \Delta \zeta + 2 |\nabla \zeta|^2 \ge -4n / R^2$'dir. Birlikte
$$ \Delta (\zeta^2 P) = \zeta^2 \Delta P + 2 \nabla (\zeta^2) \cdot \nabla P + P \, \Delta (\zeta^2) \ge -\Big( 2G + \frac{4n + 32}{R^2} \Big) P = -2 \lambda P . $$

*İkinci kısım.* $\Delta (u^2) = 2 |\nabla u|^2 + 2 u \Delta u = 2P - 2 u f(u) \ge 2P - 2MF$'dir. Demek ki $\Delta z \ge -2 \lambda M F$'dir ve bilinmeyen $P$ sadeleşip gitmiştir.

*Karşılaştırma.* $z + \frac{\lambda M F}{n} |x|^2$ fonksiyonunun Laplasyeni negatif değildir. @thm:emx-weak gereğince $0$'daki değeri en çok, $\zeta = 0$ olan $\partial B$ üzerindeki maksimumudur. Demek ki $|\nabla u(0)|^2 \le z(0) \le \lambda M^2 + \frac{\lambda M F}{n} R^2$'dir.
:::

$f = 0$ için sınır $|\nabla u(y)| \le \sqrt{2n + 16} \, \frac MR$'dir. @prop:plp-gradient önermesindeki sabit daha küçüktür, ama onun ispatı ortalama değer özelliğini gerektirir. Yeni ispat gerektirmez ve $f \ne 0$'a izin verir.

Bu, **Bernstein gradyan yöntemi**dir (Bernstein's gradient method). İspat $u$'nun üç türevini gerektirir, ama bunlar gradyan sınırının ifadesinde görünmez.

::: example ex:emx-front (Bütün uzay üzerinde bir sınır)
$u$, $\mathbb{R}^2$ üzerinde $-\Delta u = u - u^3$'ün, $|u| \le 1$ olan, $C^3$ sınıfından bir çözümü olsun. Önermeyi $M = 1$ ile kullanırız. $|s - s^3|$'ün $[-1, 1]$ üzerindeki maksimumu $F = \frac{2}{3 \sqrt 3} = 0.3849$'dur ve $G = 1$'dir. Her yuvarda
$$ |\nabla u(y)|^2 \le \Big( 1 + \frac{20}{R^2} \Big) \Big( 1 + \frac{F}{2} R^2 \Big) . $$
Sağ taraf $R^2 = \sqrt{40 / F} = 10.19$ için en küçüktür ve orada $8.77$'dir. Demek ki her çözüm için bütün düzlemde $|\nabla u| \le 2.97$'dir. $u = \tanh (x_1 / \sqrt 2)$ çözümünün en büyük gradyanı $\frac{1}{\sqrt 2} = 0.707$'dir.
:::

::: check chk:emx-bernstein
1. $u$, $\mathbb{R}^n$ üzerinde harmonik ve sınırlı olsun. $R \to \infty$ için @eq:emx-bernstein ne verir?
2. $f' \le 0$ olsun ve $u$, $\bar U$ üzerinde $C^3$ sınıfından ve sınırlı bir $U$'da $-\Delta u = f(u)$ olsun. $|\nabla u|$'nun $\bar U$ üzerindeki maksimumunu $\partial U$ üzerinde aldığını gösterin.
3. $A$ yalnızca sınırlıysa ispat $-\operatorname{div}(A \nabla u) = 0$ için nerede bozulur?
:::
