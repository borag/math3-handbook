---
title: "Kaynaklar"
source: content/N9-partial-differential-equations/06-wave-equation/08-pwv-sources.md
source_hash: "fb9fcd36"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Gecikmeli potansiyel

Bir hoparlör havaya bir süre etki eder. Bu, denklemin sağ tarafında bir $f(x, t)$ kaynağıdır. Duhamel ilkesi (@def:pht-duhamel) gereğince çözüm, her $s$ anı için bir tane olmak üzere, kaynaksız dalgaların bir toplamıdır. $u_{tt}$'li bir denklem için, kısa bir $ds$ süresi boyunca $f(\cdot, s)$ gücündeki bir itme hızı $f(\cdot, s) \, ds$ kadar değiştirir. Demek ki $s$ anında başlayan dalganın başlangıç değeri $0$, başlangıç hızı $f(\cdot, s)$'dir. $\mathbb{R}^3$'te bu dalga, Kirchhoff formülü gereğince, $(t - s) M_{f(\cdot, s)}(x, t - s)$'dir.

::: theorem thm:pwv-retarded (Kaynaklı dalgalar) {lean="none: Mathlib has no Duhamel principle for the wave equation and no retarded potentials"}
$f$, $\mathbb{R}^3 \times [0, \infty)$ üzerinde $C^2$ sınıfından olsun. $x \in \mathbb{R}^3$ ve $t \ge 0$ için şunu alın:
$$ u(x, t) = \int_0^t (t - s) \, M_{f(\cdot, s)}(x, t - s) \, ds . $$ {#eq:pwv-duhamel}

1. $u$ fonksiyonu $\mathbb{R}^3 \times [0, \infty)$ üzerinde $C^2$ sınıfındandır. $u_{tt} - \Delta u = f$'yi $u(x, 0) = 0$ ve $u_t(x, 0) = 0$ ile çözer.
2. $T > 0$ için $\mathbb{R}^3 \times [0, T]$ üzerinde $C^2$ sınıfından başka çözüm yoktur.
3. Şu geçerlidir:
$$ u(x, t) = \frac{1}{4\pi} \int_{B(x, t)} \frac{f\big( y, \, t - |y - x| \big)}{|y - x|} \, dy . $$ {#eq:pwv-retarded}
:::

@eq:pwv-retarded integrali, $f$'ye ait **gecikmeli potansiyel** (retarded potential) olarak adlandırılır. Yoğunluğu $f$ olan bir yükün potansiyelinin biçimindedir. Ama bir $y$ noktası $x$'e, $f$'nin daha önceki $t - |y - x|$ anındaki, sinyalin $y$'den ayrıldığı andaki değeriyle etki eder.

::: proof
*Adım 1: integrant.* Şu olsun:
$$ N(x, t, s) = t \, M_{f(\cdot, s)}(x, t) = \frac{t}{4\pi} \int_{S^2} f(x + tz, s) \, d\sigma(z) \qquad (x \in \mathbb{R}^3, \ t \in \mathbb{R}, \ s \ge 0) . $$
$f(x + tz, s)$'nin $2$. mertebeye kadar türevleri $(x, t, s, z)$'ye göre süreklidir ve $z$ kompakt bir kümeyi dolaşır. @prop:pwv-epd önermesinin ispatındaki gibi, $N$, $C^2$ sınıfındandır. Sabit tutulan her $s$ için @thm:pwv-kirchhoff teoreminin ispatının 1. adımı şunu verir:
$$ N_{tt} = \Delta N , \qquad N(x, 0, s) = 0 , \qquad N_t(x, 0, s) = f(x, s) . $$ {#eq:pwv-duhamel-start}

*Adım 2: $u$'nun türevleri.* $u(x, t) = \int_0^t N(x, t - s, s) \, ds$'dir. $C^1$ sınıfından bir $P(x, t, s)$ fonksiyonu için şu geçerlidir:
$$ \frac{\partial}{\partial t} \int_0^t P(x, t - s, s) \, ds = P(x, 0, t) + \int_0^t P_t(x, t - s, s) \, ds , $$
bu, temel teoremden ve integral altında türevden çıkar. $P = N$ ve sonra $P = N_t$ ile @eq:pwv-duhamel-start şunu verir:
$$ u_t = \int_0^t N_t(x, t - s, s) \, ds , \qquad u_{tt} = f(x, t) + \int_0^t N_{tt}(x, t - s, s) \, ds . $$
$x$'e göre türevler integralin altına girer ve $\Delta u = \int_0^t \Delta N(x, t - s, s) \, ds$'dir. Demek ki $u_{tt} - \Delta u = f$'dir.

*Adım 3: $t = 0$'a kadar $C^2$ sınıfı.* $s = t\varsigma$ ile bu integrallerin her biri, sürekli bir $Q$ fonksiyonuyla $t \int_0^1 Q(x, t - t\varsigma, t\varsigma) \, d\varsigma$'dır. Demek ki $t \ge 0$ için $(x, t)$'ye göre süreklidir. Aynısı $u_{x_i x_j}$ ve $u_{t x_i}$ için de geçerlidir. $t = 0$'da $u$ ve $u_t$ için integraller $0$'dır.

*Adım 4: teklik.* İki çözümün farkı kaynaksız denklemi çözer ve verileri $0$'dır. @thm:pwv-kirchhoff gereğince $0$'dır.

*Adım 5: öteki biçim.* $\rho = t - s$ alın ve $x$ etrafında kutupsal koordinatları kullanın (@thm:cvar-polar):
$$ u(x, t) = \int_0^t \frac{\rho}{4\pi\rho^2} \int_{\partial B(x, \rho)} f(y, t - \rho) \, dS(y) \, d\rho = \frac{1}{4\pi} \int_{B(x, t)} \frac{f(y, t - |y - x|)}{|y - x|} \, dy . $$
İntegrant integrallenebilirdir, çünkü $\mathbb{R}^3$'te $\frac{1}{|y - x|}$, $x$'in yakınında integrallenebilirdir.
:::

@thm:pwv-kirchhoff içindeki gibi $g$ ve $h$ başlangıç verileri varsa o teoremin çözümünü ekleyin. $c$ hızı için @eq:pwv-scale içindeki aynı ölçekleme $f$'yi $\frac{1}{c^2} f$'ye dönüştürür ve şu elde edilir:
$$ u(x, t) = \frac{1}{4\pi c^2} \int_{B(x, ct)} \frac{f\big( y, \, t - |y - x|/c \big)}{|y - x|} \, dy . $$ {#eq:pwv-retarded-speed}

::: example ex:pwv-switch (Açılan bir kaynak)
$\varphi \in C^2(\mathbb{R}^3)$ ve $B(0, a)$'nın dışında $\varphi = 0$ olmak üzere $f(y, t) = \varphi(y)$ olsun. Kaynak $t = 0$'da başlar ve sonra sabit kalır. $t \ge |x| + a$ için $B(x, t)$ yuvarı $B(0, a)$'yı içerir ve şu geçerlidir:
$$ u(x, t) = \int_{\mathbb{R}^3} \frac{\varphi(y)}{4\pi |y - x|} \, dy . $$
Bu andan itibaren $u(x, t)$ tam olarak $-\Delta u = \varphi$'nin durağan çözümü, Bölüm 4'ün Newton potansiyelidir. $t \le |x| - a$ için değer $0$'dır. Demek ki durağan alan, $1$ hızıyla ilerleyen bir cephenin arkasında kurulur. $\mathbb{R}^2$'de durağan bir alan yoktur: $\varphi \ge 0$ ise ve özdeş olarak $0$ değilse @eq:pwv-tail kuyruğu $u(x, t)$'yi en az $\ln t$'nin bir katı gibi büyütür.
:::

::: example ex:pwv-source-line (Bir doğru üzerinde bir kaynak)
Bir boyutta $s$ anında başlayan dalga $\frac{1}{2c} \int_{x - c(t - s)}^{x + c(t - s)} f(y, s) \, dy$'dir. Demek ki $\mathbb{R} \times [0, \infty)$ üzerinde $C^1$ sınıfından $f$ için, sıfır verilerle çözüm şudur:
$$ u(x, t) = \frac{1}{2c} \int_0^t \int_{x - c(t - s)}^{x + c(t - s)} f(y, s) \, dy \, ds . $$ {#eq:pwv-source-line}
Bu, $f$'nin, köşesi $(x, t)$ ve tabanı bağımlılık bölgesi olan üçgen üzerindeki integralinin $\frac{1}{2c}$ katıdır. Ağırlığı altındaki bir tel için, $b$ yer çekimi ivmesi olmak üzere $f = -b$'dir. Üçgenin alanı $ct^2$'dir ve $u = -\frac12 bt^2$'dir. Bırakılan sonsuz bir tel serbestçe düşer.
:::

::: check chk:pwv-sources
1. $f = 1$ ve sıfır veriler için $\mathbb{R}^3$'teki çözümü @eq:pwv-duhamel formülünden ve @eq:pwv-retarded formülünden bulun.
2. Güneş'in ışığı Dünya'ya varmak için yaklaşık $500$ saniyeye ihtiyaç duyar. @eq:pwv-retarded-speed, $t$ anında Dünya'daki $u$ için, Güneş'in bir noktasında $f$'nin hangi değerini kullanır?
3. Adım 2'de $u_{tt}$ içindeki $f(x, t)$ terimi nereden gelir? $u_t$ içinde neden böyle bir terim yoktur?
:::
