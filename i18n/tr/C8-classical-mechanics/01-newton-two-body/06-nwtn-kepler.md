---
title: "Kepler problemi"
source: content/C8-classical-mechanics/01-newton-two-body/06-nwtn-kepler.md
source_hash: "2f38f1d5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kütlesi $m$ olan bir noktanın, potansiyel enerjisi $k > 0$ ile $U(r) = -k/r$ olan merkezî alandaki hareketine **Kepler problemi** (Kepler problem) denir. Kütlesi $m_0$ olan sabit bir güneşin etrafındaki bir gezegen için $k = G m_0 m$'dir. @eq:nwtn-relative-gravity gereğince kütle çekiminin iki cisim problemi, $m = \mu$, $k = G m_1 m_2$ durumudur. Bu kısım **Kepler yasaları**nı (Kepler's laws) ispatlar [@arnold1989, §8], [@landau1976, §15]. Gezegenler, bir odağında Güneş'in bulunduğu elipsler üzerinde hareket eder ve eşit zamanlarda eşit alanlar tarar. Periyodun karesi, yarı asal eksenin küpüyle orantılıdır.

## Binet denklemi

Hüner, yörüngeyi açının bir fonksiyonu olarak $u = 1/r$ ile betimlemektir. $M > 0$ olsun. O zaman $\theta$, @eq:nwtn-m-polar gereğince $t$'ye göre kesin artandır, dolayısıyla $r$ ve $u$, $\theta$'nın $C^2$ fonksiyonlarıdır. $\dot u = du/d\theta$ yazın.

::: proposition prop:nwtn-binet (Binet denklemi)
Potansiyel enerjisi $U(r)$ olan merkezî bir alanda, $M > 0$ iken, $u(\theta) = 1/r$ fonksiyonu şu denklemi sağlar:
$$ \ddot u + u = -\frac{m}{M^2} \frac{d}{du} U(1/u) . $$ {#eq:nwtn-binet-general}
Kepler problemi için bu, $\ddot u + u = mk/M^2$'dir.
:::

::: proof
@eq:nwtn-m-polar gereğince $\theta' = Mu^2/m$'dir. Demek ki $r' = -\dot u \, \theta'/u^2 = -(M/m)\dot u$ ve $r'' = -(M/m)\ddot u \, \theta' = -(M^2/m^2) u^2 \ddot u$'dur. @prop:nwtn-effective-potential önermesinin $m r'' = -U'(r) + M^2/(mr^3)$ radyal denklemi şu hâle gelir:
$$ -\frac{M^2}{m} u^2 \ddot u = -U'(1/u) + \frac{M^2}{m} u^3 . $$
$-M^2u^2/m$'ye bölün ve $\frac{d}{du} U(1/u) = -U'(1/u)/u^2$ eşitliğini kullanın. $U = -k/r$ için $U(1/u) = -ku$'dur.
:::

::: lean prop:nwtn-binet
:::

## Yörüngeler koniktir

::: theorem thm:nwtn-kepler-orbit (Kepler probleminin yörüngeleri)
Kepler probleminin bir hareketinin enerjisi $E$ olsun, $M > 0$ olsun ve
$$ p = \frac{M^2}{mk} , \qquad e = \sqrt{1 + \frac{2EM^2}{mk^2}} . $$ {#eq:nwtn-p-e}
O zaman bir $\theta_0$ açısı için yörünge şu eğridir:
$$ r = \frac{p}{1 + e\cos(\theta - \theta_0)} , $$ {#eq:nwtn-conic}
burada $1 + e\cos(\theta - \theta_0) > 0$'dır. Bu, bir odağı merkezde olan ve dış merkezliği $e$ olan bir koniktir: $e = 0$ ise bir çember, $E < 0$ ise bir elips, $E = 0$ ise bir parabol ve $E > 0$ ise bir hiperbolün bir koludur. $E < 0$ için yarı asal eksen $a = -k/(2E)$'dir ve $p = a(1 - e^2)$'dir.
:::

::: proof
$\ddot u + u = 1/p$'nin çözümleri, $\varepsilon \ge 0$ ve $\theta_0$ sabitleri için, $\varphi = \theta - \theta_0$ ile $u = (1 + \varepsilon\cos\varphi)/p$'dir. @prop:nwtn-effective-potential önermesinin enerjisi ve $r' = -(M/m)\dot u$ gereğince
$$ E = \frac{M^2}{2m}(\dot u^2 + u^2) - ku = \frac{k}{2p}(1 + \varepsilon^2 + 2\varepsilon\cos\varphi) - \frac{k}{p}(1 + \varepsilon\cos\varphi) = \frac{k}{2p}(\varepsilon^2 - 1) , $$
çünkü $M^2/(mp) = k$'dir. Demek ki $\varepsilon^2 = 1 + 2pE/k$'dir ve $\varepsilon = e$'dir.

$e = 0$ ise yörünge $r = p$ çemberidir. $e > 0$ ve $\theta_0 = 0$ olsun. $\psi = \theta + \pi$ ile @eq:nwtn-conic, $r = e(p/e)/(1 - e\cos\psi)$ olur. @thm:plr-conic gereğince bu, odağı kutupta, dış merkezliği $e$ ve doğrultmanı $p/e$ uzaklığında olan koniğin $\pi$ kadar döndürülmüşüdür. @thm:fdx-eccentricity gereğince bu; $e < 1$, $e = 1$ ya da $e > 1$ olmasına, yani $E < 0$, $E = 0$ ya da $E > 0$ olmasına göre bir elips, bir parabol ya da bir hiperboldür. $e > 1$ için harekette $r > 0$'dır; bu, @thm:plr-conic gereğince odağın etrafındaki koldur.

Hareket eğrinin tamamını kaplar. $r \ge p/(1 + e)$ olduğundan enerji hızı sınırlar, dolayısıyla her sınırlı zaman aralığında durum kompakt bir kümede kalır. Demek ki çözüm bütün zamanlar için vardır (N4, @thm:exu-blowup). Ayrıca $\theta' = M/(mr^2) > 0$'dır. $\theta$'nın, $1 + e\cos(\theta - \theta_0) > 0$ olan bir yerde bir limiti olsaydı $r$ sınırlı, $\theta'$ de pozitif bir sabitin üstünde kalırdı; bu bir çelişkidir. $t \to -\infty$ iken de aynısı geçerlidir.

$e < 1$ için en yakın ve en uzak noktalarda $r = p/(1 + e)$ ve $r = p/(1 - e)$'dir. Bunların toplamı $2a = 2p/(1 - e^2)$'dir ve $1 - e^2 = -2pE/k$, $a = -k/(2E)$ verir.
:::

::: lean thm:nwtn-kepler-orbit
:::

Bir elips üzerinde $\theta' = M/(mr^2) \ge M/(m r_{\max}^2) > 0$'dır, dolayısıyla nokta elipsi durmadan yeniden dolanır. Yarı yedek ekseni $b = a\sqrt{1 - e^2} = \sqrt{ap}$'dir. Enerji $a$'yı, sonra açısal momentum $e$'yi belirler. @fig:nwtn-conics, bir başlangıç noktasından çıkan dört tür yörüngeyi gösteriyor.

::: figure fig:nwtn-conics {fig=c8-nwtn-conics width=0.75}
$-\mathbf{x}/\lvert\mathbf{x}\rvert^3$ alanında bir birim kütlenin, $(1, 0)$'dan $(0, v)$ hız vektörüyle başlayan yörüngeleri. Burada $M = v$, $p = v^2$ ve $E = v^2/2 - 1$'dir, dolayısıyla $e = \lvert v^2 - 1 \rvert$'dir. $1$, $1.2$, $\sqrt2$ ve $1.6$ hızları, $e = 0$, $0.44$, $1$ ve $1.56$ ile bir çember, örnek elips, bir parabol ve bir hiperbol verir.
:::

## Kepler'in üçüncü yasası

::: proposition prop:nwtn-third-law (Kepler'in üçüncü yasası)
Yarı asal ekseni $a$ olan eliptik bir yörüngenin periyodu $T = 2\pi \sqrt{m a^3/k}$'dir. Demek ki kütlesi $m_0$ olan sabit bir güneşin etrafında $T^2 = 4\pi^2 a^3/(G m_0)$, iki cisim için de, $a$ bağıl yörüngeden alınmak üzere, $T^2 = 4\pi^2 a^3/(G(m_1 + m_2))$'dir.
:::

::: proof
İlk formül @exr:nwtn-third-law alıştırmasıdır: $\pi ab$ alanı, @cor:nwtn-areal sonucundaki $M/(2m)$ hızıyla taranır. Sonra $k = G m_0 m$ ya da $m = \mu$ ve $k = G m_1 m_2$ koyun. @sec:nwtn-kepler-equation ikinci bir ispat verir.
:::

::: lean prop:nwtn-third-law
:::

::: example ex:nwtn-running-elements (Örnek yörüngenin elemanları)
Örnek yörüngede $m = k = 1$, $\mathbf{x}_0 = (1, 0, 0)$ ve $\mathbf{v}_0 = (0, 1.2, 0)$'dır. O zaman $E = 0.72 - 1 = -0.28$ ve $\mathbf{M} = (0, 0, 1.2)$'dir. Demek ki $p = 1.44$, $e^2 = 1 - 2 \cdot 0.28 \cdot 1.44 = 0.1936$ ve $e = 0.44$'tür. Sonra $a = 1/0.56 = 25/14 = 1.785714$, $b = \sqrt{ap} = 1.603567$, $r_{\min} = p/(1 + e) = 1$ ve $r_{\max} = p/(1 - e) = 2.571429$'dur. Periyot $T = 2\pi (25/14)^{3/2} = 14.993321$'dir. Başlangıçta $r = r_{\min}$'dir, dolayısıyla $\theta_0 = 0$'dır ve yörünge, @fig:nwtn-opening içindeki gibi, $r = 1.44/(1 + 0.44\cos\theta)$'dır.
:::

::: example ex:nwtn-escape (Kurtulma hızı)
$M > 0$ olan bir nokta ancak ve ancak yörüngesi bir parabol ya da bir hiperbolse, yani $E \ge 0$, başka bir deyişle $\frac12 m v^2 \ge k/r$ ise sonsuza kaçar:
$$ v \ge v_{\mathrm{esc}} = \sqrt{\frac{2k}{mr}} = \sqrt{\frac{2Gm_0}{r}} . $$
Bu, @ex:nwtn-circular örneğindeki çembersel hızın $\sqrt2$ katıdır. Örnek yörüngenin birimlerinde $r = 1$'de $\sqrt2 = 1.414214$'tür; bu, @fig:nwtn-conics içindeki parabolün hızıdır.
:::

::: pitfall pit:nwtn-binet-zero (Binet denklemi M > 0 gerektirir)
$M = 0$ için açı değişmez ve $u$, $\theta$'nın bir fonksiyonu değildir. @eq:nwtn-p-e, $p = 0$ ve $e = 1$ verse de yörünge bir konik üzerinde değil, merkezden çıkan bir yarı doğru üzerindedir.
:::

::: check chk:nwtn-kepler
1. $m = k = 1$ için bir harekette $E = -0.5$ ve $M = 1$'dir. $p$, $e$, $a$ ve $T$'yi bulun.
2. $m = k = 1$ iken bir kuyruklu yıldızda $e = 0.9$ ve $r_{\min} = 0.5$'tir. $a$, $r_{\max}$ ve $T$'yi bulun.
3. $-\mathbf{x}/\lvert\mathbf{x}\rvert^3$ alanında hangisinin periyodu daha uzundur: yarıçapı 2 olan çemberin mi, yoksa $(1, 0)$'dan $(0, 1.3)$ hız vektörüyle başlayan yörüngenin mi?
:::
