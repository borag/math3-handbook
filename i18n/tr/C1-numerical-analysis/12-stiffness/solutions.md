---
title: Çözümler
source: content/C1-numerical-analysis/12-stiffness/solutions.md
source_hash: "b7465d73"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:stf-stiffness
1. Açık Euler hatayı $1 - 1000 h$ ile çarpar, bu yüzden $h \le 2 \cdot 10^{-3}$ için kararlıdır. Kapalı Euler hatayı $1/(1 + 1000 h)$ ile çarpar ve her $h > 0$ için kararlıdır.
2. $(-0.04 y_1 + 10^{4} y_2 y_3) + (0.04 y_1 - 10^{4} y_2 y_3 - 3 \cdot 10^{7} y_2^{2}) + 3 \cdot 10^{7} y_2^{2} = 0$. Demek ki $y_1 + y_2 + y_3$ sabittir.
3. $h \le 2.8 \cdot 10^{-6}$, yani yaklaşık $100/(2.8 \cdot 10^{-6}) \approx 3.6 \cdot 10^{7}$ adım gerekir. Oysa yavaş bileşen çok az adım ister.
:::

::: answer chk:stf-regions
1. $A = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$ ve $b = (\frac{1}{2}, \frac{1}{2})$, bu yüzden $(I - z A)^{-1} \mathbb{1} = (1, 1 + z)$ ve $R(z) = 1 + z (1 + \frac{1}{2} z) = 1 + z + \frac{1}{2} z^{2}$.
2. $\lvert 1 + (-1 + i) \rvert = \lvert i \rvert = 1$, bu yüzden $z = -1 + i$ bölgenin sınırında yer alır ve bölgeye aittir. RK4 için $R(-2.5) = 0.648$, bu yüzden $-2.5$ bölgenin içindedir.
3. $\Delta x = 1/41$ ile büyüklük bakımından en büyük özdeğer $-4 \cdot 41^{2} \sin^{2} (40 \pi/82) \approx -6714$ olur, bu yüzden $h \le 2.79/6714 \approx 4.15 \cdot 10^{-4}$. $\Delta x$'i yarıya indirmek adım uzunluğunu yaklaşık 4'e böler.
:::

::: answer chk:stf-multistep-regions
1. $\rho(\zeta) = \zeta - 1$ ve $\sigma(\zeta) = \frac{1}{2} (\zeta + 1)$, bu yüzden $\rho - z \sigma = (1 - \frac{1}{2} z) \zeta - (1 + \frac{1}{2} z)$. Kökü $\zeta = (1 + \frac{1}{2} z)/(1 - \frac{1}{2} z)$ olur, bu da yöntemin $R(z)$'sidir.
2. $\zeta = i$ ile: $\rho(i) = -1 - i$ ve $\sigma(i) = \frac{1}{2} (3 i - 1)$, bu yüzden $z = 2 (-1 - i)/(-1 + 3 i) = -0.4 + 0.8 i$.
3. $z = 3$ için $\rho - z \sigma$ polinomunun kökleri $\zeta^{2} + \frac{4}{3} \zeta - \frac{1}{3} = 0$ denklemini sağlar ve $0.215$ ile $-1.549$'dur. $z = 5$ için kökler $7 \zeta^{2} + 4 \zeta - 1 = 0$ denklemini sağlar ve $0.188$ ile $-0.760$'tır. BDF2'nin kararsız kümesi gerçek eksende 4'e kadar uzanır, bu yüzden 3 bu kümededir, 5 değildir.
:::

::: answer chk:stf-a-stability
1. $\lvert R(i y) \rvert = 1/\sqrt{1 + y^{2}} \le 1$. $\operatorname{Re} z \le 0$ için $\lvert 1 - z \rvert \ge 1$ olduğundan yöntem A-kararlıdır. Ayrıca $z \to \infty$ iken $R(z) \to 0$ olduğundan L-kararlıdır.
2. $y' = \lambda y$ üzerinde yöntem $y_1 = y_0 + (1 - \theta) z y_0 + \theta z y_1$ biçimini alır, bu yüzden $y_1 = R(z) y_0$ olur ve $R$ verilen fonksiyondur. Buradan $R(\infty) = -(1 - \theta)/\theta$ bulunur. Bu değer $\theta = 1$ için 0, $\theta = \frac{1}{2}$ için $-1$'dir.
3. Hayır. BDF5'in açısı $51.84°$'dir ve $\lvert \arg (1 - 100 i) \rvert = 89.4°$'dir, bu yüzden $h \lambda$ sektörün dışına çıkar. Köklerin hesabı, BDF5'in bu çift üzerinde $h$ için yaklaşık $[0.0078, 0.093]$ aralığında kararsız olduğunu gösterir. $-10^{4}$ özdeğeri hiçbir $h$ için sorun çıkarmaz.
:::

::: answer chk:stf-second-barrier
1. $\alpha = (\frac{1}{3}, -\frac{4}{3}, 1)$ ve $\beta = (0, 0, \frac{2}{3})$ ile @eq:lmm-constants gereğince: $C_3 = \frac{1}{6} (-\frac{4}{3} + 8) - \frac{1}{2} \cdot \frac{8}{3} = \frac{10}{9} - \frac{4}{3} = -\frac{2}{9}$. $\sigma(1) = \frac{2}{3}$ ile hata sabiti $C = -\frac{1}{3} \le -\frac{1}{12}$ olur, yani yamuk yönteminin dört katıdır.
2. $\zeta = 3$, $w = 4/2 = 2$ değerine gider. $\zeta = e^{i \phi}$ için $w = -i \cot (\phi/2)$, bu yüzden $\zeta = e^{i \pi/3}$, sanal eksen üzerindeki $w = -i \sqrt{3}$ değerine gider.
3. Kapalı Euler yönteminin mertebesi 1'dir, bu yüzden 0'da $2 (p + 1) = 4$ kol buluşur. $R(z) = 1/(1 - z)$ fonksiyonunun kutbu $z = 1$'dedir ve bu nokta $A_{+}$'nın sınırlı kısmındadır.
:::

::: answer chk:stf-implicit-rk
1. $\ell_1 = 1$, bu yüzden $a_{11} = \theta$, $b_1 = 1$ ve $c_1 = \theta$: $k = f(t_0 + \theta h, y_0 + \theta h k)$ ve $y_1 = y_0 + h k$.
2. $M(\tau) = \tau^{2} - \frac{4}{3} \tau + \frac{1}{3}$, $M' = 2 \tau - \frac{4}{3}$ ve $M'' = 2$. Böylece $D(z) = \frac{1}{3} z^{2} - \frac{4}{3} z + 2$ ve $N(z) = 0 \cdot z^{2} + \frac{2}{3} z + 2$ olur ve $N/D = (1 + \frac{1}{3} z)/(1 - \frac{2}{3} z + \frac{1}{6} z^{2})$.
3. Her biri üç bileşenli üç aşama: 9 bilinmeyen. $I - h A \otimes J$ matrisinin boyutu $9 \times 9$'dur.
:::

::: answer chk:stf-milestone
1. A-kararlı, mertebesi 3 olan 3 adımlı yöntem elenmiştir. A($80°$)-kararlı olan elenmemiştir, çünkü BDF3 A($86.03°$)-kararlıdır. Runge-Kutta yöntemi elenmemiştir: engel çok adımlı yöntemlerle ilgilidir ve üç aşamalı Gauss yönteminin mertebesi 6'dır ve A-kararlıdır.
2. BDF2 her adımda $n$ boyutlu bir sistem çözer ve aşamalar yerine geçmiş değerleri kullanır, bu yüzden adım başına yaklaşık 2.5 değerlendirme gerekir. Mertebesi 2'dir, bu yüzden $10^{-6}$ toleransı için adımları, mertebesi 5 olan Radau IIA'nın adımlarından çok daha kısa olmalıdır.
3. Kontrolcü, kestirim küçük olduğunda $h$'yi, $h \lambda$ en hızlı özdeğer için bölgenin dışına çıkana kadar büyütür. O zaman hızlı bileşen büyür ve kestirim adımı reddettirir. Ayrıca en hızlı özdeğer çözüm boyunca değişir, bu yüzden en büyük kararlı adım da değişir ve kontrolcü onu deneme yoluyla yeniden bulur.
:::

## Alıştırmalar

::: solution exr:stf-three-r
Açık Euler: $y_1 = (1 + z) y_0$ ve $A = 0$, $b = 1$ ile @eq:stf-stability-function $1 + z$ verir. Kapalı Euler: $y_1 = y_0 + z y_1$, bu yüzden $R = 1/(1 - z)$; $A = 1$, $b = 1$ ile $1 + z/(1 - z) = 1/(1 - z)$. Yamuk yöntemi: $y_1 = y_0 + \frac{1}{2} z (y_0 + y_1)$, bu yüzden $R = (1 + \frac{1}{2} z)/(1 - \frac{1}{2} z)$. Tablosunda $c = (0, 1)$ vardır, $A$'nın satırları $(0, 0)$ ve $(\frac{1}{2}, \frac{1}{2})$'dir ve $b = (\frac{1}{2}, \frac{1}{2})$'dir. Bu durumda $\det (I - z A) = 1 - \frac{1}{2} z$ ve $\det (I - z A + z \mathbb{1} b^{T}) = 1 + \frac{1}{2} z$.
:::

::: solution exr:stf-euler-step
Çarpan $R = 1 - 100 h$'dir. $0 < h \le 0.02$ için $\lvert R \rvert \le 1$ sağlanır ve $h \le 0.01$ için $R \ge 0$'dır. $0.01 < h \le 0.02$ için hesaplanan çözüm sönümlenir ama her adımda işaret değiştirir; kesin çözüm ise hiçbir zaman işaret değiştirmez.
:::

::: solution exr:stf-ab2-poly
AB2'de $\rho(\zeta) = \zeta^{2} - \zeta$ ve $\sigma(\zeta) = \frac{1}{2} (3 \zeta - 1)$ vardır, bu yüzden kararlılık polinomu $\zeta^{2} - (1 + \frac{3}{2} z) \zeta + \frac{1}{2} z$ olur. $z = -1$ için $\zeta^{2} + \frac{1}{2} \zeta - \frac{1}{2} = (\zeta + 1)(\zeta - \frac{1}{2})$ olur ve kökleri $-1$ ile $\frac{1}{2}$'dir. $-1$ kökü basittir ve çember üzerindedir, bu yüzden çözümler sınırlı kalır ve $z = -1$ bölgeye aittir. Bu nokta, AB2'nin $[-1, 0]$ kararlılık aralığının sol ucudur.
:::

::: solution exr:stf-midpoint
Açık orta nokta yönteminin $R(z) = 1 + z + \frac{1}{2} z^{2}$ fonksiyonu bir polinomdur. @thm:stf-explicit-not-a-stable gereğince A-kararlı değildir; örneğin $R(-3) = 2.5$. Kapalı orta nokta kuralı test denklemi üzerinde $y_1 = y_0 + \frac{1}{2} z (y_0 + y_1)$ verir, yani yamuk yöntemiyle aynı $R$'yi. Bu yüzden @prop:stf-trapezoid-a-stable gereğince A-kararlıdır.
:::

::: solution exr:stf-rk4-r
RK4'ün aşamalarıyla $(I - z A)^{-1} \mathbb{1} = (1, \; 1 + \frac{1}{2} z, \; 1 + \frac{1}{2} z + \frac{1}{4} z^{2}, \; 1 + z + \frac{1}{2} z^{2} + \frac{1}{4} z^{3})$. $b = \frac{1}{6} (1, 2, 2, 1)$ ile $b^{T} (I - z A)^{-1} \mathbb{1} = 1 + \frac{1}{2} z + \frac{1}{6} z^{2} + \frac{1}{24} z^{3}$ olur, bu yüzden
$$ R(z) = 1 + z + \frac{z^{2}}{2} + \frac{z^{3}}{6} + \frac{z^{4}}{24} . $$
$R(x) + 1$ fonksiyonunun gerçek kökü yoktur, bu yüzden gerçek eksende koşul $R(x) \le 1$ olur. $R(x) = 1$ denklemi $x (1 + \frac{1}{2} x + \frac{1}{6} x^{2} + \frac{1}{24} x^{3}) = 0$ biçimindedir ve üçüncü dereceden çarpanının gerçek kökü $x = -2.785$'tir. Demek ki aralık $[-2.785, 0]$'dır.
:::

::: solution exr:stf-trapezoid-l
A-kararlılık @prop:stf-trapezoid-a-stable ile gösterilmiştir. $z \to -\infty$ iken $R(z) = (1 + \frac{1}{2} z)/(1 - \frac{1}{2} z) \to -1 \ne 0$, bu yüzden yöntem L-kararlı değildir. $h \lambda = -1000$ ile $R = -499/501 = -0.996$. İlk beş adımdaki $y_n - \cos t_n$ hataları $-0.996$, $0.992$, $-0.988$, $0.984$ ve $-0.980$'dir. Kesin hata adım başına $e^{-1000}$ çarpanıyla sönümlenir, ama hesaplanan hata her adımda işaret değiştirir ve yalnızca $\%0.4$ küçülür.
:::

::: solution exr:stf-am1-locus
$\rho(\zeta) = \zeta - 1$ ve $\sigma(\zeta) = \zeta$, bu yüzden $z(\theta) = (e^{i \theta} - 1)/e^{i \theta} = 1 - e^{-i \theta}$. Bu, $\lvert z - 1 \rvert = 1$ çemberidir. $\rho - z \sigma$ polinomunun kökü $\zeta = 1/(1 - z)$'dir ve ancak ve ancak $\lvert 1 - z \rvert \ge 1$ ise $\lvert \zeta \rvert \le 1$ olur. Bu yüzden bölge, çemberin dışı ile çemberin kendisidir.
:::

::: solution exr:stf-bdf2-a-stable
$\rho(\zeta)/\sigma(\zeta) = \frac{3}{2} (1 - \frac{4}{3} \zeta^{-1} + \frac{1}{3} \zeta^{-2})$. $\zeta = e^{i \theta}$ ile,
$$ \operatorname{Re} z(\theta) = \tfrac{3}{2} \big( 1 - \tfrac{4}{3} \cos \theta + \tfrac{1}{3} \cos 2 \theta \big) = \tfrac{3}{2} \cdot \tfrac{2}{3} \big( 1 - 2 \cos \theta + \cos^{2} \theta \big) = (1 - \cos \theta)^{2} . $$
Demek ki sınır eğrisi $\operatorname{Re} z \ge 0$ içinde kalır ve sanal ekseni yalnızca $z = 0$'da keser. $\{ \operatorname{Re} z \le 0 \} \setminus \{ 0 \}$ kümesi bağlantılıdır ve eğriyi kesmez, bu yüzden aynı $G$ bileşeninin içinde kalır ve $z_\infty = \frac{3}{2}$ bu bileşende değildir. $z = -1$ için $5 \zeta^{2} - 4 \zeta + 1$ polinomunun kökleri $0.4 \pm 0.2 i$'dir ve diskin içindedir. @prop:stf-boundary-locus gereğince $G$'nin tamamı bölgenin içindedir. $z = 0$ da sıfır kararlılık nedeniyle bölgededir, bu yüzden BDF2 A-kararlıdır.
:::

::: solution exr:stf-gauss-one
$s = 1$ ile $M(\tau) = \tau - c_1$ için $\int_0^{1} M \, d\tau = \frac{1}{2} - c_1 = 0$ sağlanmalıdır, bu yüzden $c_1 = \frac{1}{2}$. Bu durumda $a_{11} = \int_0^{1/2} 1 \, d\tau = \frac{1}{2}$ ve $b_1 = 1$. Adım $k = f(t_0 + \frac{1}{2} h, y_0 + \frac{1}{2} h k)$, $y_1 = y_0 + h k$ olur. $y_0 + \frac{1}{2} h k = \frac{1}{2} (y_0 + y_1)$ olduğundan bu, kapalı orta nokta kuralıdır. Mertebesi $2 s = 2$'dir.
:::

::: solution exr:stf-rk4-robertson
$f_1 = -0.04 y_1 + 10^{4} y_2 y_3$, $f_2 = 0.04 y_1 - 10^{4} y_2 y_3 - 3 \cdot 10^{7} y_2^{2}$ ve $f_3 = 3 \cdot 10^{7} y_2^{2}$ ile,
$$ J = \begin{bmatrix} -0.04 & 10^{4} y_3 & 10^{4} y_2 \\ 0.04 & -10^{4} y_3 - 6 \cdot 10^{7} y_2 & -10^{4} y_2 \\ 0 & 6 \cdot 10^{7} y_2 & 0 \end{bmatrix} \approx \begin{bmatrix} -0.04 & 2842 & 0.092 \\ 0.04 & -3393 & -0.092 \\ 0 & 551 & 0 \end{bmatrix} . $$
Sütunların toplamı 0'dır, bu yüzden 0 bir özdeğerdir. Diğer ikisi $-0.0214$ ve $-3393$'tür. RK4 için $3393 h \le 2.785$ gerekir, yani $h \le 8.2 \cdot 10^{-4}$ ve $[0, 40]$ üzerinde yaklaşık $4.9 \cdot 10^{4}$ adım. Bu, aralığı $-3.31$'e ulaşan Dormand-Prince yönteminin 36140 adımıyla büyüklük bakımından uyuşur.
:::

::: solution exr:stf-robertson-compute
Mutlak tolerans, bağıl toleransın $10^{-4}$ katı olacak şekilde server3 üzerinde:

| Çözücü | rtol | Adım | Değerlendirme | Reddedilen |
| --- | --- | --- | --- | --- |
| Radau IIA | $10^{-6}$ | 23 | 1026 | 0 |
| Radau IIA | $10^{-8}$ | 35 | 1407 | 0 |
| BDF2 | $10^{-6}$ | 393 | 987 | 3 |
| BDF2 | $10^{-8}$ | 1747 | 3498 | 3 |
| Dormand-Prince | $10^{-6}$ | 36140 | 296305 | 13244 |

Mertebesi $p$ olan bir yöntem $h^{p + 1}$ büyüklüğünde bir yerel hatayı kontrol eder, bu yüzden $h$, $\mathrm{tol}^{1/(p + 1)}$ gibi ölçeklenir. BDF2 için toleranstaki 100 çarpanı, adım sayısının $100^{1/3} = 4.6$ katına çıkacağını öngörür; sayı gerçekte $4.4$ katına çıkar. Radau IIA için öngörü $100^{1/6} = 2.2$ katıdır; sayı gerçekte $1.5$ katına çıkar. Adım sayısı bu kadar azken, başlangıç ve kontrolcünün $h$ büyümesi üzerindeki sınırları adımların büyük bir bölümünü belirler.
:::

::: hint exr:stf-explicit-bound
$R$, derecesi en çok $s$ olan bir polinomdur ve $R(0) = 1$, $R'(0) = 1$ sağlar. $P(t) = R(\frac{1}{2} \beta (t - 1))$ alın; böylece $[-1, 1]$ üzerinde $\lvert P \rvert \le 1$ ve $P'(1) = \frac{1}{2} \beta$ olur. A. A. Markov eşitsizliği, $[-1, 1]$ üzerinde $\lvert P'(t) \rvert \le s^{2} \max_{[-1, 1]} \lvert P \rvert$ olduğunu söyler. $T_s(1 + z/s^{2})$ polinomu için $T_s(1) = 1$ ve $T_s'(1) = s^{2}$ olduğunu kullanın.
:::

::: hint exr:stf-pade
@eq:stf-mnd içindeki $N$ ve $D$ polinomlarının derecesi en çok $s$'dir ve @thm:stf-collocation-order, $R(z) - e^{z} = O(z^{s + r + 1})$ verir. Dereceleri $k$ ve $j$ olan bir Padé yaklaşımı, $z^{k + j}$ terimine kadar $e^{z}$ ile uyuşan, bu derecelere sahip tek rasyonel fonksiyondur. Gauss için $r = s$'dir. Radau IIA için $M(1) = 0$ olduğundan $N$'nin derecesi en çok $s - 1$'dir ve $r = s - 1$'dir.
:::

::: hint exr:stf-barrier-two
Aile, $\alpha_2 = 1$ ile $C_0 = \dots = C_3 = 0$ koşullarından çıkar. $-1 \le a < 1$ için sıfır kararlıdır. 3. Adımdaki gibi $\zeta = (w + 1)/(w - 1)$ ve $b = (1 + a)/(1 - a) \ge 0$ alın. Kısa bir hesap şunu verir:
$$ Q(w) = \frac{\sigma}{\rho} = \frac{w}{2} - \frac{1}{6 (w + b)} . $$
Küçük gerçek $w > 0$ için $Q(w) < 0$ olur. Bu, 1. Adımla çelişir.
:::

::: hint exr:stf-bdf3-angle
BDF$k$ için $\rho(\zeta)/\sigma(\zeta) = \sum_{j = 1}^{k} \frac{1}{j} (1 - \zeta^{-1})^{j}$. $z(\theta)$'yı $\theta \in (0, \pi]$ üzerinde ince bir ızgarada hesaplayın, $\operatorname{Re} z < 0$ olan noktaları tutun (bunlar $\theta < 1.318$ için ortaya çıkar) ve en küçük $\lvert \arg(-z) \rvert$ değerini alın. $\theta \approx 53.8°$ noktasında, yani $z \approx -0.076 + 1.097 i$ olduğunda $\alpha = 86.03°$ bulmalısınız.
:::

::: hint exr:stf-dahlquist
İki ispat da birim çemberin dışında $\operatorname{Re} (\sigma/\rho)$ işaretinden başlar. 5. Adımda maksimum ilkesinin rolünü oynayan adımı ve çember üzerindeki kutupların nasıl ele alındığını arayın.
:::

::: hint exr:stf-order-stars
$R(z) = 1/(1 - z + \frac{1}{2} z^{2} - \frac{1}{6} z^{3})$ için mertebe 3'tür, bu yüzden 0'da 8 kol buluşur. Sanal eksende $\lvert 1/R(i y) \rvert^{2} = 1 - \frac{1}{12} y^{4} + \frac{1}{36} y^{6}$ olur ve bu değer $y^{2} = 2$ civarında 1'den küçüktür. Demek ki $A_{+}$ sanal ekseni orada keser. Bunu, kolların sayısı ile üç kutbun karşılaştırmasıyla birlikte düşünün.
:::
