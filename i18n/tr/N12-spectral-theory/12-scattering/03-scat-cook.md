---
title: "Cook yöntemi"
source: content/N12-spectral-theory/12-scattering/03-scat-cook.md
source_hash: "9b955cc7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Omega(t) \varphi$'nin yakınsadığını göstermek için türevini alın. $\varphi \in D(H_0)$ ve $D(H_0) \subset D(H)$ ise türev $i e^{itH} (H - H_0) e^{-itH_0} \varphi$'dir ve $V e^{-itH_0} \varphi$ yeterince hızlı azaldığında integrallenebilirdir. Buna **Cook yöntemi** (Cook's method) denir.

::: theorem thm:scat-cook (Cook yöntemi)
$H_0$ öz-eşlenik, $V$, $D(H_0) \subset D(V)$ olan simetrik bir operatör ve $H = H_0 + V$, $D(H_0)$ üzerinde öz-eşlenik olsun. Yoğun bir $\mathcal{D} \subset D(H_0)$ kümesinin şunu sağladığını varsayalım:
$$ \int_1^\infty \lVert V e^{-itH_0} \varphi \rVert \, dt < \infty \qquad (\varphi \in \mathcal{D}) . $$ {#eq:scat-cook}
O zaman $\Omega_+$ vardır. Aynısı $\int_{-\infty}^{-1}$ ile $\Omega_-$ için de geçerlidir.
:::

::: proof
$\varphi \in D(H_0)$ ve $u(t) = e^{-itH_0} \varphi$ olsun; bu, $H_0 u(t) = e^{-itH_0} H_0 \varphi$ ile $D(H_0) = D(H)$'dedir. $h \ne 0$ için şu geçerlidir:
$$ \frac{\Omega(t + h) \varphi - \Omega(t) \varphi}{h} = e^{i(t + h)H} \, \frac{u(t + h) - u(t)}{h} + \frac{e^{i(t + h)H} - e^{itH}}{h} \, u(t) . $$
$h \to 0$ iken birinci kesir $-i H_0 u(t)$'ye yakınsar; $e^{i(t + h)H}$, $1$ ile sınırlı ve güçlü sürekli olduğundan birinci terim $-i e^{itH} H_0 u(t)$'ye, ikincisi ise @thm:ston-stone gereğince $i e^{itH} H u(t)$'ye yakınsar. Demek ki şu geçerlidir:
$$ \frac{d}{dt} \Omega(t) \varphi = i e^{itH} V e^{-itH_0} \varphi . $$
Bu, $t$'ye göre süreklidir. $V$, simetrik olduğundan kapatılabilirdir, dolayısıyla kapalı grafik teoremi (@thm:omap-closed-graph) gereğince grafik normuyla $D(H_0)$'dan $\mathcal{H}$'ye sınırlıdır ve $t \mapsto u(t)$ grafik normunda süreklidir. Demek ki $\varphi \in \mathcal{D}$ ve $1 \le s < t$ için
$$ \lVert \Omega(t) \varphi - \Omega(s) \varphi \rVert = \Big\lVert \int_s^t e^{iuH} V e^{-iuH_0} \varphi \, du \Big\rVert \le \int_s^t \lVert V e^{-iuH_0} \varphi \rVert \, du , $$
olur ve bu, @eq:scat-cook gereğince $s \to \infty$ iken $0$'a yakınsar. Demek ki $\Omega(t) \varphi$ bir Cauchy ailesidir ve yakınsar. Genel $\varphi$ ve $\varepsilon > 0$ için $\lVert \varphi - \varphi' \rVert < \varepsilon$ olan bir $\varphi' \in \mathcal{D}$ alın. $\lVert \Omega(t) \rVert = 1$ olduğundan $\lVert \Omega(t) \varphi - \Omega(s) \varphi \rVert < 2\varepsilon + \lVert \Omega(t) \varphi' - \Omega(s) \varphi' \rVert$'dür; bu, büyük $s$ ve $t$ için $3\varepsilon$'un altındadır.
:::

$\mathbb{R}^3$'te serbest hareket dağılır: @prop:fpde-dispersion gereğince şu geçerlidir:
$$ \lVert e^{-itH_0} \varphi \rVert_\infty \le (4\pi |t|)^{-3/2} \lVert \varphi \rVert_1 \qquad (\varphi \in L^1 \cap L^2) . $$ {#eq:scat-dispersive}
$L^2$'deki bir potansiyel paketin sup normunu görür ve $|t|^{-3/2}$ sonsuzda integrallenebilirdir.

::: theorem thm:scat-short-range (Kısa menzilli potansiyeller)
$V \in L^2(\mathbb{R}^3)$ gerçek ve $H^2(\mathbb{R}^3)$ üzerinde $H = -\Delta + V$ olsun. O zaman $\Omega_\pm(H, -\Delta)$ vardır.
:::

::: proof
@thm:krel-kato gereğince $V$, $0$ sınırıyla $H_0$-sınırlıdır, dolayısıyla $H$, $D(H_0)$ üzerinde öz-eşleniktir ve $D(H_0) \subset D(V)$'dir. $\mathcal{D}$, $L^2$'de yoğun olan ve $L^1 \cap H^2$'nin içinde bulunan Schwartz uzayı olsun. $\varphi \in \mathcal{D}$ ve $|t| \ge 1$ için @eq:scat-dispersive gereğince
$$ \lVert V e^{-itH_0} \varphi \rVert_2 \le \lVert V \rVert_2 \, \lVert e^{-itH_0} \varphi \rVert_\infty \le \lVert V \rVert_2 \, (4\pi |t|)^{-3/2} \lVert \varphi \rVert_1 , $$
olur ve $\int_1^\infty t^{-3/2} \, dt = 2$'dir. @thm:scat-cook iki limiti de verir.
:::

@fig:scat-cook, bir Gauss paketi için @eq:scat-cook içindeki integrali alınan fonksiyonu gösterir. Gauss paketleri için bu hesaplanabilir ve $\beta > 1$ ile $|V(x)| \le C (1 + |x|)^{-\beta}$ olduğunda Cook yöntemi her zaman işler (@exr:scat-cook-power).

::: figure fig:scat-cook {fig=n12-scat-cook width=0.95}
$\mathbb{R}^3$'te $\varphi(x) = e^{-|x|^2/2}$ için, logaritmik ölçeklerde $t$'ye karşı, $t = 0$'daki değerine bölünmüş $\lVert V e^{-itH_0} \varphi \rVert$. Düz çizgi: $V = e^{-|x|^2}$, büyük $t$ için eğim $-\frac32$'dir. Kesikli: $V = (1 + |x|)^{-1}$, eğim $-1$'dir ve bu integrallenebilir değildir.
:::

$V = \gamma / |x|$ Coulomb potansiyeli için Cook yöntemi başarısız olur, dalga operatörleri de öyle. Hızı $v$ olan bir paket $t$ anında $vt$'nin yakınındadır, dolayısıyla yolu boyunca potansiyel yaklaşık $\gamma / (|v| t)$'dir ve biriktirdiği $\int V \, dt$ fazı $\log t$ gibi büyür (@fig:scat-coulomb). Dollard, $\Omega_\pm$'nin var olmadığını ve değiştirilmiş
$$ \Omega^D_\pm = \operatorname*{s-lim}_{t \to \pm \infty} e^{itH} \exp\Big( -itH_0 - i \operatorname{sgn}(t) \frac{\gamma}{2 \sqrt{H_0}} \log |t| \Big) $$
operatörlerinin @thm:scat-intertwining teoremindeki özelliklerle var olduğunu gösterdi [@reedsimon1979]. Burada $2\sqrt{H_0}$, enerjisi $H_0$ olan serbest bir paketin $|v|$ hızıdır.

::: figure fig:scat-coulomb {fig=n12-scat-coulomb width=0.95}
Bir doğru üzerinde $x = 1$, $p = 1$'den başlayan $\dot x = 2p$, $\dot p = -V'(x)$ klasik hareketi boyunca $\Phi(t) = \int_0^t V(x(s)) \, ds$ fazı, $\log_{10} t$'ye karşı. Düz çizgi: $V = 1/x$ Coulomb potansiyeli; $\log_{10} t$'ye karşı eğimi $\frac{\ln 10}{2 p_\infty} \approx 0.81$, yani $\ln t$'ye karşı eğimi $\frac{1}{2 p_\infty}$'dur; burada $p_\infty = \sqrt 2$ son momentumdur. Kesikli: fazı yakınsayan $V = e^{-x}/x$ Yukawa potansiyeli.
:::

::: check chk:scat-cook
1. Bir boyutta $\lVert e^{-itH_0} \varphi \rVert_\infty$, $|t|^{-1/2}$ gibi azalır. @thm:scat-short-range teoreminin ispatı orada işler mi?
2. $1/|x|$, $L^2(\mathbb{R}^3)$'te midir?
:::
