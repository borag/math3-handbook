---
title: Gradyan teoremi
source: content/N2-multivariable-calculus/12-line-integrals/04-li-gradient.md
source_hash: "2b19ae4f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Analizin temel teoremi $\int_a^b g'(t) \, dt = g(b) - g(a)$ eşitliğini söyler. Bir türevin integralini almak için yalnızca iki uçtaki değerler yeterlidir. Aynısı eğrisel integraller için de geçerlidir: alan bir gradyansa eğrisel integral yalnızca eğrinin başlangıcına ve sonuna bağlıdır. Bu sonuca **gradyan teoremi** (gradient theorem) denir; eğrisel integraller için temel teorem adı da kullanılır.

::: theorem thm:gradient-theorem (Gradyan teoremi)
$U \subseteq \mathbb{R}^n$ açık olsun, $f \colon U \to \mathbb{R}$ $C^1$ sınıfından olsun ve $\boldsymbol{\gamma} \colon [a, b] \to U$ parçalı pürüzsüz bir eğri olsun. O zaman
$$ \int_{\boldsymbol{\gamma}} \nabla f \cdot d\mathbf{r} = f(\boldsymbol{\gamma}(b)) - f(\boldsymbol{\gamma}(a)) . $$ {#eq:li-gradient-theorem}
Özel olarak, $\nabla f$ alanının $U$ içindeki her kapalı parçalı pürüzsüz eğri boyunca eğrisel integrali 0'dır.
:::

::: proof
Önce $\boldsymbol{\gamma}$, $[a, b]$ üzerinde $C^1$ sınıfından olsun. $g(t) = f(\boldsymbol{\gamma}(t))$ olsun. Zincir kuralına (@thm:chain-rule-rn) göre $g$ türevlenebilirdir ve
$$ g'(t) = \nabla f(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) . $$
$\nabla f$, $\boldsymbol{\gamma}$ ve $\boldsymbol{\gamma}'$ sürekli olduğu için sağ taraf $t$'ye göre süreklidir. Böylece $g$, $C^1$ sınıfındandır ve analizin ikinci temel teoremi (@thm:ftc-second) gereğince
$$ \int_{\boldsymbol{\gamma}} \nabla f \cdot d\mathbf{r} = \int_a^b g'(t) \, dt = g(b) - g(a) = f(\boldsymbol{\gamma}(b)) - f(\boldsymbol{\gamma}(a)) . $$
Aralığın uçlarında $\boldsymbol{\gamma}$'nın türevi tek taraflıdır, $g$'nin türevi de öyledir. Bu, ispatı değiştirmez.

Şimdi $\boldsymbol{\gamma}$ parçalı pürüzsüz olsun ve bölüntüsü $t_0 < t_1 < \dots < t_k$ olsun. İlk durumu her parçaya uygulayın ve toplayın:
$$ \int_{\boldsymbol{\gamma}} \nabla f \cdot d\mathbf{r} = \sum_{i=1}^k \big( f(\boldsymbol{\gamma}(t_i)) - f(\boldsymbol{\gamma}(t_{i-1})) \big) = f(\boldsymbol{\gamma}(t_k)) - f(\boldsymbol{\gamma}(t_0)) . $$
Toplam teleskop gibi sadeleşir: her iç değer bir kez eklenir ve bir kez çıkarılır. $\boldsymbol{\gamma}$ kapalıysa iki uç eşittir ve sonuç 0'dır.
:::

::: lean thm:gradient-theorem
:::

@fig:li-gradient-contours teoremin iş başında olduğunu gösteriyor. Gradyan, $f$'nin düzey eğrilerine diktir ve daha büyük değerlere doğru yönelir. Bir eğri her kısa sürede $\nabla f \cdot \boldsymbol{\gamma}' \, dt$ kazanır. Bu, $f$'nin o kısa parça boyunca değişimidir. Toplam kazanç, $f$'nin başlangıçtan sona değişimidir ve aradaki yola bağlı değildir.

::: figure fig:li-gradient-contours {fig=n2-gradient-field-contours width=0.85}
$f(x, y) = \frac{x^2}{2} + y^2$ fonksiyonunun gradyan alanı ve $f$'nin düzey eğrileri. İki eğri, $f = 0.5$ olan $A = (1, 0)$ noktasından $f = 2$ olan $B = (-1, \sqrt{1.5})$ noktasına gider. $\nabla f$ okları düzey eğrilerini dik açıyla keser. Her eğri boyunca $\nabla f$'nin eğrisel integrali $f(B) - f(A) = 1.5$'tir.
:::

::: example ex:li-gradient-check (Potansiyel kullanmak)
$\mathbf{F}(x, y) = (2xy, \, x^2 + 3y^2)$ olsun ve $0 \le t \le \pi$ için $\boldsymbol{\gamma}(t) = (\cos t, \, t^2)$ olsun. Doğrudan hesap, $-2t^2 \cos t \sin t + 2t(\cos^2 t + 3t^4)$ ifadesinin integralini gerektirir ve bu uzundur. Oysa $f(x, y) = x^2 y + y^3$ için $\mathbf{F} = \nabla f$'dir, çünkü $\partial f / \partial x = 2xy$ ve $\partial f / \partial y = x^2 + 3y^2$. Eğri $(1, 0)$ noktasında başlar ve $(-1, \pi^2)$ noktasında biter, bu yüzden
$$ \int_{\boldsymbol{\gamma}} \mathbf{F} \cdot d\mathbf{r} = f(-1, \pi^2) - f(1, 0) = \pi^2 + \pi^6 \approx 971.2 . $$
:::

Böyle bir örnekte $f$'yi bulmak için birinci bileşenin $x$'e göre integralini alın: $\int 2xy \, dx = x^2 y + h(y)$. Burada $h$ yalnızca $y$'nin fonksiyonudur. Sonra $y$'ye göre türev alın ve ikinci bileşenle karşılaştırın: $x^2 + h'(y) = x^2 + 3y^2$, yani $h(y) = y^3$ artı bir sabittir. Bu yöntemin ne zaman işe yaradığını @sec:li-conservative açıklıyor.

## Merkezî bir kuvvetin işi

$\mathbb{R}^3 \setminus \{\mathbf{0}\}$ üzerinde bir $\mathbf{F}$ kuvvet alanı, $(0, \infty)$ üzerinde sürekli bir $g$ fonksiyonu için $\mathbf{F}(\mathbf{x}) = g(\lVert \mathbf{x} \rVert) \, \mathbf{x} / \lVert \mathbf{x} \rVert$ ise bu alana merkezî alan denir. Orijinden geçen doğru boyunca yönelir ve şiddeti yalnızca $r = \lVert \mathbf{x} \rVert$ uzaklığına bağlıdır. @ex:li-gravity içindeki kütle çekimi alanı, $g(r) = -GMm/r^2$ olan merkezî bir alandır.

::: proposition prop:li-central (Merkezî alanların potansiyeli vardır)
$g$, $(0, \infty)$ üzerinde sürekli olsun, $h$ onun bir ters türevi olsun ve $\mathbb{R}^n \setminus \{\mathbf{0}\}$ üzerinde $\mathbf{F}(\mathbf{x}) = g(\lVert \mathbf{x} \rVert) \, \mathbf{x} / \lVert \mathbf{x} \rVert$ olsun. O zaman $f(\mathbf{x}) = h(\lVert \mathbf{x} \rVert)$ için $\mathbf{F} = \nabla f$'dir. Dolayısıyla $\mathbf{F}$'nin, $\mathbf{0}$'dan geçmeyen ve $\mathbf{p}$'den $\mathbf{q}$'ya giden parçalı pürüzsüz bir eğri boyunca işi $h(\lVert \mathbf{q} \rVert) - h(\lVert \mathbf{p} \rVert)$'dur.
:::

::: proof
$r(\mathbf{x}) = \lVert \mathbf{x} \rVert = \sqrt{x_1^2 + \dots + x_n^2}$ fonksiyonu $\mathbb{R}^n \setminus \{\mathbf{0}\}$ üzerinde $C^1$ sınıfındandır ve $\partial r / \partial x_i = x_i / r$'dir, yani $\nabla r = \mathbf{x} / \lVert \mathbf{x} \rVert$. Zincir kuralına göre $\nabla (h \circ r) = h'(r) \, \nabla r = g(\lVert \mathbf{x} \rVert) \, \mathbf{x} / \lVert \mathbf{x} \rVert = \mathbf{F}$. Bu gradyan süreklidir, bu yüzden $f$, $C^1$ sınıfındandır ve @thm:gradient-theorem işi verir.
:::

Kütle çekimi için $g(r) = -GMm/r^2$ ve $h(r) = GMm/r$'dir. Kütlesi $m$ olan bir cisim, Dünya'nın merkezinden $r_1$ uzaklığından $r_2$ uzaklığına giderse, hangi yoldan giderse gitsin $GMm(1/r_2 - 1/r_1)$ işini alır. $r_2 < r_1$ ise iş pozitiftir: cisim düşer ve hız kazanır. $-h(r) = -GMm/r$ fonksiyonu fiziğin potansiyel enerjisidir. Fizikçiler potansiyelin önüne bir eksi işareti koyar, böylece kuvvet daha düşük potansiyel enerjiye doğru yönelir.

::: remark rem:li-energy (Enerjinin korunumu)
Kütlesi $m$ olan bir parçacık, $\mathbf{F} = \nabla f$ kuvveti altında $C^2$ sınıfından bir $\boldsymbol{\gamma}$ eğrisi boyunca hareket etsin, öyle ki Newton yasası $m \boldsymbol{\gamma}'' = \nabla f(\boldsymbol{\gamma})$ geçerli olsun. $a$ anından $b$ anına kadar yapılan iş şudur:
$$ \int_a^b m \boldsymbol{\gamma}''(t) \cdot \boldsymbol{\gamma}'(t) \, dt = \int_a^b \frac{d}{dt} \Big( \frac{m}{2} \lVert \boldsymbol{\gamma}'(t) \rVert^2 \Big) dt = \frac{m}{2} \lVert \boldsymbol{\gamma}'(b) \rVert^2 - \frac{m}{2} \lVert \boldsymbol{\gamma}'(a) \rVert^2 . $$
@thm:gradient-theorem gereğince bu iş aynı zamanda $f(\boldsymbol{\gamma}(b)) - f(\boldsymbol{\gamma}(a))$'dır. Böylece kinetik enerji ile potansiyel enerjinin toplamı olan $\frac{m}{2} \lVert \boldsymbol{\gamma}' \rVert^2 - f(\boldsymbol{\gamma})$ her anda aynı değere sahiptir. Potansiyeli olan bir alana bu yüzden korunumlu denir.
:::

::: pitfall pit:li-gradient-ends
Gradyan teoremi, bütün eğriyi içeren açık bir küme üzerinde bir potansiyel ister. @sec:li-winding içindeki açı alanı, negatif $x$ ekseni çıkarılmış düzlemde $\theta$ kutupsal açısının gradyanıdır. Bu yarı doğruyu kesen bir eğri, $\theta$'nın potansiyel olduğu kümeden çıkar ve $\theta(\text{son}) - \theta(\text{baş})$ formülü onun için yanlış sonuç verir.
:::

::: check chk:li-gradient
1. $(1, 2)$ noktasından $(3, 4)$ noktasına giden herhangi bir eğri boyunca $\int_{\boldsymbol{\gamma}} y \, dx + x \, dy$ değerini hesaplayın.
2. $f(x, y, z) = xyz$ olsun. $\nabla f$ alanının $(\cos t, \sin t, 1)$, $0 \le t \le 2\pi$ çemberi boyunca işi nedir?
3. $c$ sabitinin hangi değeri için $(x^2 + c y, \, x)$ bir gradyan alanıdır?
:::
