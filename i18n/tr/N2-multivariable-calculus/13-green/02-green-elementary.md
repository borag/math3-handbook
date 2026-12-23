---
title: Temel bölgeler
source: content/N2-multivariable-calculus/13-green/02-green-elementary.md
source_hash: "da6070b4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 10'da iki grafik arasında kalan bölgeler üzerinde integral aldık. Bu grafikler ya $x$ ekseni üzerindeki ya da $y$ ekseni üzerindeki grafiklerdi. Önceki kısımdaki ispat, her iki türden olan bir bölge için de işler.

::: definition def:elementary-region (Temel bölge)
Aşağıdaki üç özelliğe sahip bir $D \subseteq \mathbb{R}^2$ kümesine **temel bölge** (elementary region) denir.

1. $[a, b]$ üzerinde sürekli $\varphi_1 \le \varphi_2$ fonksiyonları için $D = \{ (x, y) : a \le x \le b, \ \varphi_1(x) \le y \le \varphi_2(x) \}$.
2. $[c, d]$ üzerinde sürekli $\psi_1 \le \psi_2$ fonksiyonları için $D = \{ (x, y) : c \le y \le d, \ \psi_1(y) \le x \le \psi_2(y) \}$.
3. $D$'nin sınırı, parçalı $C^1$ olan bir kapalı eğridir.
:::

::: lean def:elementary-region
:::

Bir disk, bir üçgen, bir dikdörtgen ve $0 \le x \le 1$ için $y = x^2$ ile $y = x$ grafikleri arasında kalan bölge temel bölgedir. @fig:green-elementary içindeki resim sonuncuyu iki biçimde de tarif ediyor. Dairesel halka temel bölge değildir, çünkü deliğinden geçen bir düşey doğru onunla iki doğru parçasında kesişir.

::: figure fig:green-elementary {fig=n2-green-elementary width=0.95}
$0 \le x \le 1$ için $y = x^2$ ile $y = x$ arasındaki $D$ bölgesi, iki biçimde tarif edilmiş. Solda bölge, $\varphi_1(x) = x^2$ ve $\varphi_2(x) = x$ grafikleri arasındadır ve düşey şeritlerle kesilmiştir. Sağda bölge, $y$ ekseni üzerindeki $\psi_1(y) = y$ ve $\psi_2(y) = \sqrt{y}$ grafikleri arasındadır ve yatay şeritlerle kesilmiştir. İki resimde de sınır saat yönünün tersine gider.
:::

::: theorem thm:green-elementary (Temel bölge için Green teoremi) {lean="none: the proof needs line integrals over the graphs that bound an elementary region, and it is long"}
$D$ bir temel bölge olsun, $U$ da $D$'yi içeren bir açık küme olsun ve $\mathbf{F} = (P, Q)$, $U$ üzerinde $C^1$ sınıfından bir vektör alanı olsun. O zaman şu eşitlik sağlanır:
$$ \int_{\partial D} P \, dx + Q \, dy = \iint_D \Big( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \, dA . $$
:::

::: proof
Dikdörtgende olduğu gibi, @eq:green-two-halves içindeki iki formülü $R$ yerine $D$ ile ispatlarız.

$P \, dx$ integrali için $D$'nin birinci tarifini kullanırız. Pozitif yönlendirilmiş sınır dört parçadan oluşur. Önce $\varphi_1$'in grafiği olan $C_1$ soldan sağa, sonra $x = b$ doğrusu üzerindeki $C_2$ doğru parçası yukarı doğru gelir. Sonra $\varphi_2$'nin grafiği olan $C_3$ sağdan sola, sonra $x = a$ doğrusu üzerindeki $C_4$ doğru parçası aşağı doğru gelir. Bir doğru parçası tek bir nokta olabilir, @fig:green-elementary içindeki resimde iki uçta olduğu gibi, ve o zaman hiçbir şey vermez. $C_2$ ve $C_4$ üzerinde $x$ koordinatı sabittir, bu yüzden ikisi de 0 verir.

$\alpha \le t \le \beta$ için $(x(t), y(t))$, $C_1$'in parçalı $C^1$ bir parametrizasyonu olsun ve $x(\alpha) = a$, $x(\beta) = b$ olsun. Noktalar $\varphi_1$'in grafiği üzerindedir, bu yüzden $y(t) = \varphi_1(x(t))$. $g(u) = P(u, \varphi_1(u))$ fonksiyonu $[a, b]$ üzerinde süreklidir. N1'deki değişken değiştirme kuralı (@thm:substitution), parametrizasyonun $C^1$ olduğu her parçada uygulanınca şunu verir:
$$ \int_{C_1} P \, dx = \int_\alpha^\beta g(x(t)) \, x'(t) \, dt = \int_a^b P(u, \varphi_1(u)) \, du . $$
Aynı şekilde $C_3$, $u = b$'den $u = a$'ya gider ve $-\int_a^b P(u, \varphi_2(u)) \, du$ verir. Her $u$ için $y$'ye göre analizin temel teoremi $P(u, \varphi_2(u)) - P(u, \varphi_1(u)) = \int_{\varphi_1(u)}^{\varphi_2(u)} \partial P / \partial y \, (u, y) \, dy$ verir. O hâlde bir bölge için Fubini teoremi (@thm:fubini-region) şunu verir:
$$ \int_{\partial D} P \, dx = -\int_a^b \int_{\varphi_1(u)}^{\varphi_2(u)} \frac{\partial P}{\partial y}(u, y) \, dy \, du = -\iint_D \frac{\partial P}{\partial y} \, dA . $$

$Q \, dy$ integrali için ikinci tarifi kullanırız. Şimdi sınır, $\psi_2$'nin grafiğini yukarı doğru, $y = d$ üzerindeki yatay bir doğru parçasını, $\psi_1$'in grafiğini aşağı doğru ve $y = c$ üzerindeki yatay bir doğru parçasını içerir. Bu, aynı yöne sahip aynı kapalı eğridir, yalnızca başka parçalara bölünmüştür, bu yüzden eğrisel integral aynıdır. Yatay doğru parçaları $\int Q \, dy$ integraline 0 katar ve yukarıdaki hesabın $x$ ile $y$ yer değiştirmiş hâli şunu verir:
$$ \int_{\partial D} Q \, dy = \int_c^d \big( Q(\psi_2(v), v) - Q(\psi_1(v), v) \big) \, dv = \iint_D \frac{\partial Q}{\partial x} \, dA . $$
İki formülün toplamı teoremdir.
:::

@def:elementary-region içindeki üçüncü koşul, $\partial D$ üzerindeki eğrisel integralin var olmasını sağlar. İspat yalnızca $\varphi_1$ ve $\varphi_2$'nin sürekliliğini kullanır, türevlerini kullanmaz. Bu, disk için önemlidir: alt yarım çember $-\sqrt{r^2 - x^2}$ fonksiyonunun grafiğidir ve bu fonksiyonun $x = \pm r$ noktalarında türevi yoktur, ama çemberin kendisi bir $C^1$ eğrisidir.

::: example ex:green-parabola-region (İki grafik arasında bir bölge)
$D$, @fig:green-elementary içindeki bölge olsun ve $\mathbf{F} = (xy, x^2)$ olsun. O zaman $\operatorname{curl} \mathbf{F} = 2x - x = x$ olur ve şunu buluruz:
$$ \iint_D x \, dA = \int_0^1 \int_{x^2}^{x} x \, dy \, dx = \int_0^1 (x^2 - x^3) \, dx = \frac{1}{3} - \frac{1}{4} = \frac{1}{12} . $$
Bunu kontrol etmek için eğrisel integrali hesaplarız. $0 \le t \le 1$ için alt eğri $(t, t^2)$ üzerinde $dx = dt$ ve $dy = 2t \, dt$ olur, bu yüzden $\int_0^1 (t^3 + 2t^3) \, dt = 3/4$ verir. Üst eğri $(t, t)$'dir ve $t = 1$'den $t = 0$'a gider. $\int_1^0 (t^2 + t^2) \, dt = -2/3$ verir. Toplam $3/4 - 2/3 = 1/12$ olur.
:::

::: example ex:green-triangle (Bir üçgenin çevresinde eğrisel integral)
$T$, köşeleri $(0, 0)$, $(1, 0)$ ve $(0, 1)$ olan üçgen olsun ve sınırı saat yönünün tersine gitsin. $\int_{\partial T} (x + y^2) \, dx + (3x + \sin y) \, dy$ integralini doğrudan hesaplamak için üç integral gerekir. Green teoremiyle bu integral şuna eşittir:
$$ \iint_T (3 - 2y) \, dA = 3 \cdot \frac{1}{2} - 2 \int_0^1 \int_0^{1 - x} y \, dy \, dx = \frac{3}{2} - \int_0^1 (1 - x)^2 \, dx = \frac{3}{2} - \frac{1}{3} = \frac{7}{6} . $$
$\sin y$ terimi sonucu etkilemez, çünkü $x$'e göre kısmi türevi 0'dır.
:::

::: check chk:green-elementary
1. Orijin merkezli, yarıçapı 2 olan kapalı diski @def:elementary-region içindeki iki biçimde tarif edin.
2. Birim disk $D$ için $\int_{\partial D} y^3 \, dx - x^3 \, dy$ integralini hesaplamak üzere Green teoremini kullanın.
:::
