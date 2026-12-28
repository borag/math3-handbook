---
title: "Dağılma"
source: content/N9-partial-differential-equations/11-fourier-fundamental/07-pfs-dispersion.md
source_hash: "e312118c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Düzlem dalgalar

$k \in \mathbb{R}^n$ ve $\omega \in \mathbb{C}$ ile $u(x, t) = e^{i(k \cdot x - \omega t)}$'yi sabit katsayılı bir denklemde yerine koyun. Her $\partial_{x_l}$, $ik_l$ çarpanını, her $\partial_t$, $-i\omega$ çarpanını verir.

::: definition def:pfs-dispersion (Dağılma bağıntısı)
$P(\partial_x, \partial_t)$, $\mathbb{R}^n \times \mathbb{R}$ üzerinde sabit katsayılı bir operatör olsun. $k \in \mathbb{R}^n$ dalga vektörü ile $\omega$ frekansı arasındaki $P(ik, -i\omega) = 0$ denklemine onun **dağılma bağıntısı** (dispersion relation) denir. $\omega(k)$ bunun gerçek ve türevlenebilir bir çözümü olsun. $k \ne 0$ için *faz hızı* $\frac{\omega(k)}{|k|}$, *grup hızı* ise $\nabla\omega(k)$ gradyanıdır. $n = 1$ için grup hızı $\omega'(k)$'dir.
:::

::: lean def:pfs-dispersion
:::

Dalganın tepeleri $k$ yönünde faz hızıyla hareket eder. Burada, dönüşümün harfleriyle, $k = 2\pi\xi$'dir. @fig:pfs-dispersion içindeki resim doğru üzerinde beş denklemi gösteriyor:

| Denklem | Bağıntı | Faz hızı | Grup hızı |
| --- | --- | --- | --- |
| Taşıma, $u_t + cu_x = 0$ | $\omega = ck$ | $c$ | $c$ |
| Dalgalar, $u_{tt} = u_{xx}$ | $\omega^2 = k^2$ | $\pm 1$ | $\pm 1$ |
| Klein-Gordon, $u_{tt} = u_{xx} - \mu^2 u$ | $\omega^2 = k^2 + \mu^2$ | $\frac{\omega}{k}$ | $\frac{k}{\omega}$ |
| Schrödinger, $iu_t + u_{xx} = 0$ | $\omega = k^2$ | $k$ | $2k$ |
| Doğrusal Korteweg-de Vries, $u_t + u_x + u_{xxx} = 0$ | $\omega = k - k^3$ | $1 - k^2$ | $1 - 3k^2$ |

Tablodaki faz hızları, yönün işaretiyle birlikte $\frac{\omega}{k}$'dir. İlk iki satırda $k$'ye bağlı değildirler. Ötekilerde farklı $k$'lerin dalgaları birbirinden ayrılır; buna *dağılma* denir. Isı denklemi için $\omega = -ik^2$ gerçek değildir. Dalga küçülür ve hiçbir şey ilerlemez.

::: figure fig:pfs-dispersion {fig=n9-pfs-dispersion width=0.75}
Beş bağıntının $\omega \ge 0$ dalı ya da biricik dalı: $c = \frac12$ ile taşıma, dalgalar, $\mu = 1$ ile Klein-Gordon, Schrödinger ve doğrusal Korteweg-de Vries. Bir eğrinin eğimi grup hızıdır, orijinden noktaya giden doğrunun eğimi ise faz hızıdır. Son eğrinin eğimi $k = \frac{1}{\sqrt3} = 0.577$'de $0$'dır.
:::

## Paketler neden türevle hareket eder

Doğru üzerinde, $k$'si sabit tutulan bir $k_0$'a yakın olan dalgaların bir toplamını, $a$ ve $k^2 a$ integrallenebilir olmak üzere, $u(x, t) = \int_{\mathbb{R}} a(k) \, e^{i(kx - \omega(k)t)} \, dk$'yi ele alın. $\omega_0 = \omega(k_0)$, $\omega_0' = \omega'(k_0)$ ve $A(y) = \int a(k_0 + q) e^{iqy} \, dq$ koyun. $\omega(k_0 + q)$'nun yerine $\omega_0 + \omega_0' q$ koyarsak şunu elde ederiz:
$$ u(x, t) \approx e^{i(k_0 x - \omega_0 t)} \, A(x - \omega_0' t) . $$ {#eq:pfs-packet}
Birinci çarpandaki tepeler $\frac{\omega_0}{k_0}$ faz hızıyla hareket eder. $|A|$ zarfı $\omega_0'$ grup hızıyla hareket eder (@fig:pfs-packet). Bu bir yaklaşıklıktır ve hatasını sınırlayabiliriz. $|\omega''| \le M$ ise, Taylor formülü ve $|e^{i\alpha} - 1| \le |\alpha|$, iki tarafın farkının en çok $\frac{M|t|}{2} \int |a(k_0 + q)| \, q^2 \, dq$ olduğunu gösterir. Demek ki $a$, $k_0$ yakınında yoğunlaşmışsa formül uzun bir süre iyidir. Daha sonra zarf yayılır (@ex:fpde-packet).

::: figure fig:pfs-packet {fig=n9-pfs-packet width=0.95}
$\mu = 4$, $k_0 = 3$, $\omega_0 = 5$ ile ve $t = 0$'da $e^{-x^2/8}$ zarfıyla, yani $a(k) = \sqrt{2/\pi} \, e^{-2(k-3)^2}$ ile Klein-Gordon denkleminin bir paketi. Eğriler, $0$, $4$ ve $8$ zamanlarında, integralden hesaplanan $\operatorname{Re} u$'dur. Kesikli zarf, @eq:pfs-packet yaklaşıklığının $|A(x - 0.6t)|$'sidir. Nokta bir tepeyi işaretler; bu tepe yaklaşık $\frac53$ faz hızıyla hareket eder ve paketin içinden geçer. $t = 8$'de kesin $|u|$'nun maksimumu $1$ değil, $0.984$'tür.
:::

## Klein-Gordon denklemi

$\mu > 0$ olsun. **Klein-Gordon denklemi** (Klein-Gordon equation) şudur:
$$ u_{tt} = \Delta u - \mu^2 u . $$ {#eq:pfs-klein-gordon}
Yayların denge konumunda tuttuğu bir teli, kuantum fiziğinde ise, ışık hızı $1$ olmak üzere, kütlesi $\mu$ olan serbest bir parçacığı betimler. $k \in \mathbb{R}^n$ için $\omega(k) = \sqrt{|k|^2 + \mu^2}$ koyarız.

::: proposition prop:pfs-klein-gordon (Klein-Gordon denklemi) {lean="none: this library has only the phase speed and the group velocity, not the solution formula or the energy"}
1. $k \ne 0$ için $\frac{\omega(k)}{|k|}$ faz hızı $1$'den büyüktür. $\nabla\omega(k) = \frac{k}{\omega(k)}$ grup hızının uzunluğu $1$'den küçüktür ve iki hızın çarpımı $1$'dir.
2. $g, h \in \mathcal{S}(\mathbb{R}^n)$ olsun ve $\omega = \omega(2\pi\xi)$ yazın. O zaman
$$ \hat u(\xi, t) = \cos(\omega t) \, \hat g(\xi) + \frac{\sin(\omega t)}{\omega} \, \hat h(\xi) $$ {#eq:pfs-klein-gordon-solution}
@eq:pfs-klein-gordon denkleminin, $t = 0$'da $u = g$ ve $u_t = h$ olan pürüzsüz bir çözümünün $x$'e göre dönüşümüdür. $\mathbb{R}^n \times \mathbb{R}$ üzerinde $C^2$ sınıfından olan, bu verilere ve şu özelliğe sahip başka çözüm yoktur. $u$, $u_t$, $u_{tt}$ fonksiyonları ve $u$'nun $x$'e göre $2$. mertebeye kadar türevleri hızla azalır. Her $T$ için, bir $C_T$ sabitiyle, $|t| \le T$ iken mutlak değerleri en çok $C_T(1 + |x|)^{-n-1}$'dir.
3. Bu çözümün $\frac12 \int_{\mathbb{R}^n} \big( |u_t|^2 + |\nabla u|^2 + \mu^2|u|^2 \big) \, dx$ enerjisi $t$'ye bağlı değildir.
:::

::: proof
*Madde 1.* $\omega > |k|$'dir ve $\sqrt{|k|^2 + \mu^2}$'nin türevi $\frac{k}{\omega}$'dır.

*Madde 2.* $\cos(\omega t)$ ve $\frac{\sin(\omega t)}{\omega}$ fonksiyonları ve bunların $\xi$ ve $t$'ye göre bütün türevleri, $T$'ye ve türeve bağlı $C$ ve $N$ ile, $|t| \le T$ için en çok $C(1 + |\xi|)^N$'dir. Demek ki $\hat u(\cdot, t)$ ve $t$'ye göre türevleri, yarı normları $|t| \le T$ için sınırlı olan Schwartz fonksiyonlarıdır. Ters dönüşüm böyle sınırları korur (@thm:ftr-schwartz-invariant ve @thm:ftr-inversion), dolayısıyla aynısı $u(\cdot, t)$ için de geçerlidir ve $u$ ifadedeki özelliğe sahiptir. $\hat u_{tt} = -\omega^2 \hat u = -(4\pi^2|\xi|^2 + \mu^2)\hat u$ olduğundan denklem sağlanır.

$u$, bu özelliğe sahip herhangi bir çözüm olsun. Sınır $\mathbb{R}^n$ üzerinde integrallenebilirdir. Demek ki denklemin dönüşümünü alabilir ve integralin altında $t$'ye göre iki kez türev alabiliriz. @prop:ftr-derivative gereğince her $\xi$ için, $t = 0$'da $\hat u = \hat g$ ve $\hat u_t = \hat h$ ile, $\hat u_{tt} = -\omega^2\hat u$'dur. Bunun @eq:pfs-klein-gordon-solution dışında çözümü yoktur ve $\hat u$, $u$'yu belirler.

*Madde 3.* Plancherel teoremi (@thm:plch-plancherel) gereğince enerji $\frac12 \int (|\hat u_t|^2 + \omega^2|\hat u|^2) \, d\xi$'dir. Her $\xi$ için integrallenen fonksiyon $t$'ye göre sabittir: formül gereğince her anda $\omega^2|\hat g|^2 + |\hat h|^2$'dir.
:::

Tepeler ışıktan hızlı hareket eder. Hiçbir sinyal bunu yapmaz. $n = 1$ ve $n = 2$ için, bir $y$ değişkeni daha ekleyerek $v(x, y, t) = u(x, t) \cos \mu y$ koyun. O zaman $v_{tt} - v_{yy} - \Delta v = (u_{tt} - \Delta u + \mu^2 u) \cos \mu y = 0$'dır. Demek ki $v$, $n + 1$ boyutta dalga denklemini çözer ve @prop:pwv-huygens gereğince $u(x, t)$ yalnızca $x$'e uzaklığı en çok $|t|$ olan yerlerdeki verilere bağlıdır.

::: example ex:pfs-group-speed (Tepeler, paketler ve enerji)
$n = 1$, $\mu = 4$ ve $k = 3$ olsun. O zaman $\omega = 5$'tir. Faz hızı $\frac53$, grup hızı $\frac35$'tir. Fizikte, bir sabit farkıyla, $\omega$ enerji, $k$ momentumdur ve $\frac k\omega$, kütlesi $\mu$ olan bir parçacığın hızıdır.
:::

::: check chk:pfs-dispersion
1. Kirişin $u_{tt} + u_{xxxx} = 0$ denkleminin dağılma bağıntısını ve iki hızını bulun.
2. Doğrusal Korteweg-de Vries denkleminin bir paketi hangi $k$'ler için sola doğru hareket eder?
3. $k \to 0$ iken ve $|k| \to \infty$ iken Klein-Gordon denkleminin grup hızı nedir?
:::
