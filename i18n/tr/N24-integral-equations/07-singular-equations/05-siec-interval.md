---
title: Aralık
source: content/N24-integral-equations/07-singular-equations/05-siec-interval.md
source_hash: "ff9a364b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kanada geri dönüyoruz. Bir aralığın uçları vardır ve orada $S^2 = I$ formülü geçerli değildir. Yoğunluk uçlarda büyüyebilir ve Kısım 7.1'de buna izin verilmesi gerektiğini gördük. Chebyshev polinomları denklemi tam olarak çözer.

## Sonlu Hilbert dönüşümü

$(-1, 1)$ üzerindeki bir $\varphi$ fonksiyonu, $r < 1$ olan her $[-r, r]$ aralığı üzerinde, $r$'ye bağlı olabilen bir üs ve bir sabitle bir Hölder koşulunu sağlıyorsa *yerel Hölder sürekli*dir. Böyle bir fonksiyon ayrıca integrallenebilirse, $\varphi$ için **sonlu Hilbert dönüşümü** (finite Hilbert transform) şudur:
$$ (T\varphi)(x) = \frac1\pi \operatorname{PV} \int_{-1}^1 \frac{\varphi(t)}{t - x} \, dt \qquad (-1 < x < 1) . $$ {#eq:siec-finite-hilbert}
Esas değer vardır. $x$'in yakınında $|\varphi(t) - \varphi(x)| \le M|t - x|^\alpha$'dır, dolayısıyla farkın integrali alınabilir ve $\frac{1}{t - x}$'in $\varepsilon < |t - x| < \delta$ üzerindeki integrali 0'dır. Bölüm 6'nın gösterimiyle, $[-1, 1]$ yayı için $T = iS$'dir. Gerçek doğru üzerinde aynı çekirdek, Hilbert dönüşümünü zıt işaretle verir: $T = -H$.

$t = \cos\theta$ değişken değiştirmesi doğaldır, çünkü $\frac{dt}{\sqrt{1 - t^2}}$, $-d\theta$ olur. $\varphi$'ye şu çift fonksiyonu eşleriz:
$$ h(\theta) = \varphi(\cos\theta) \, |\sin\theta| , \qquad -\pi < \theta < \pi . $$ {#eq:siec-even}

::: lemma lem:siec-circle (Aralıktan çembere) {lean="none: rests on principal value integrals, which are not in Mathlib"}
$\varphi$, $(-1, 1)$ üzerinde integrallenebilir ve yerel Hölder sürekli olsun. O zaman $0 < \theta_0 < \pi$ için
$$ \sin\theta_0 \, (T\varphi)(\cos\theta_0) = -\frac{1}{2\pi} \operatorname{PV} \int_{-\pi}^\pi h(\theta) \cot \frac{\theta - \theta_0}{2} \, d\theta . $$ {#eq:siec-to-circle}
$h$, $2\pi$ periyoduyla $C^\alpha$'daysa sağ taraf, @eq:siec-hilbert-kernel içindeki $\mathcal{H}$ operatörüyle $-(\mathcal{H}h)(\theta_0)$'dır.
:::

::: proof
$\cos\theta_0 - \cos\theta = 2 \sin\frac{\theta + \theta_0}{2} \sin\frac{\theta - \theta_0}{2}$ eşitliğinden ve bir farkın sinüsü formülünden
$$ \cot \frac{\theta - \theta_0}{2} - \cot \frac{\theta + \theta_0}{2} = \frac{\sin\theta_0}{\sin\frac{\theta - \theta_0}{2} \sin\frac{\theta + \theta_0}{2}} = \frac{2\sin\theta_0}{\cos\theta_0 - \cos\theta} . $$ {#eq:siec-cot-difference}
@eq:siec-finite-hilbert içinde $t = \cos\theta$ ve $x = \cos\theta_0$ koyun. O zaman $\varphi(t) \, dt$, $(0, \pi)$ üzerinde $h(\theta) \, d\theta$ olur. $x$ çevresindeki simetrik boşluk, $\theta_0 - \varepsilon_1$'den $\theta_0 + \varepsilon_2$'ye giden ve $\frac{\varepsilon_1}{\varepsilon_2} \to 1$ olan bir boşluğa dönüşür, çünkü kosinüsün $\theta_0$'daki türevi 0 değildir. @prop:plem-principal-value içindeki madde 3'teki gibi, limit simetrik bir boşluktakiyle aynıdır. Demek ki
$$ \begin{aligned} \sin\theta_0 \, (T\varphi)(\cos\theta_0) &= \frac1\pi \operatorname{PV} \int_0^\pi h(\theta) \, \frac{\sin\theta_0}{\cos\theta - \cos\theta_0} \, d\theta \\ & = -\frac{1}{2\pi} \operatorname{PV} \int_0^\pi h(\theta) \Big( \cot \frac{\theta - \theta_0}{2} - \cot \frac{\theta + \theta_0}{2} \Big) d\theta . \end{aligned} $$
İkinci terimde $\theta$ yerine $-\theta$ koyun. $h$ çift, kotanjant tek fonksiyon olduğundan bu terim, $h(\theta) \cot\frac{\theta - \theta_0}{2}$'nin $(-\pi, 0)$ üzerindeki integrali olur.
:::

Birinci tür Chebyshev polinomları $T_n(\cos\theta) = \cos n\theta$'yı sağlar (@def:sw-chebyshev-polynomial). *İkinci tür polinomlar* şöyle verilir:
$$ U_n(\cos\theta) = \frac{\sin (n + 1)\theta}{\sin\theta} \quad (n \ge 0) , \qquad U_{-1} = 0 . $$ {#eq:siec-second-kind-polynomial}
Demek ki $U_0 = 1$, $U_1(x) = 2x$'tir ve $\sin(n + 2)\theta + \sin n\theta = 2 \cos\theta \sin(n + 1)\theta$ eşitliği $U_{n+1} = 2xU_n - U_{n-1}$ verir. Buradan $U_n$, derecesi $n$ olan bir polinomdur; örneğin $U_2(x) = 4x^2 - 1$'dir.

::: proposition prop:siec-chebyshev (Chebyshev polinomlarının sonlu Hilbert dönüşümü) {lean="none: Mathlib has the polynomials T and U, but no principal value integrals"}
$-1 < x < 1$ için
$$ \begin{aligned} \frac1\pi \operatorname{PV} \int_{-1}^1 \frac{T_n(t)}{\sqrt{1 - t^2}} \, \frac{dt}{t - x} &= U_{n-1}(x) \quad (n \ge 0) , \\ \frac1\pi \operatorname{PV} \int_{-1}^1 \sqrt{1 - t^2} \, U_{n-1}(t) \, \frac{dt}{t - x} &= -T_n(x) \quad (n \ge 1) . \end{aligned} $$ {#eq:siec-chebyshev}
:::

::: proof
$\varphi = \frac{T_n}{\sqrt{1 - t^2}}$ için $h(\theta) = \cos n\theta$'dır. @lem:siec-circle ve @eq:siec-hilbert-fourier gereğince $\sin\theta_0 \, (T\varphi)(\cos\theta_0) = \sin n\theta_0$'dır ve bu, birinci formüldür. $\varphi = \sqrt{1 - t^2} \, U_{n-1}$ için $h(\theta) = \sin n\theta \, \sin\theta = \frac12 \big( \cos (n-1)\theta - \cos (n+1)\theta \big)$'dır. Demek ki $\sin\theta_0 \, (T\varphi)(\cos\theta_0) = \frac12 \big( \sin (n - 1)\theta_0 - \sin (n + 1)\theta_0 \big) = -\cos n\theta_0 \, \sin\theta_0$'dır.
:::

$n = 0$ ve $n = 1$ için birinci formül @eq:siec-two-integrals eşitlikleridir. @fig:siec-chebyshev $n = 3$'ü gösteriyor.

::: figure fig:siec-chebyshev {fig=n24-siec-chebyshev width=0.95}
Solda: $\frac{T_3(t)}{\sqrt{1 - t^2}}$ yoğunluğu. Sağda: onun sonlu Hilbert dönüşümü $U_2(x) = 4x^2 - 1$. Yoğunluk uçlarda sınırlı değildir, dönüşüm ise bir polinomdur.
:::

## Bütün çözümler

Yoğunluklar için hangi uzay doğru uzaydır? $\frac{T_n}{\sqrt{1 - t^2}}$ fonksiyonlarının ona ait olması gerekir ve bunlar $L^2(-1, 1)$'de değildir. $\mathcal{L}$, $(-1, 1)$ üzerinde şunu sağlayan ölçülebilir fonksiyonların uzayı olsun:
$$ \lVert \varphi \rVert_{\mathcal{L}}^2 = \int_{-1}^1 |\varphi(t)|^2 \sqrt{1 - t^2} \, dt = \int_0^\pi |h(\theta)|^2 \, d\theta < \infty . $$ {#eq:siec-weighted}
İkinci formül $t = \cos\theta$ değişken değiştirmesidir. Demek ki $\varphi \mapsto h$, $\mathcal{L}$'den $L^2(0, \pi)$ üzerine bir izometridir. $\frac{T_n}{\sqrt{1 - t^2}}$'yi $\cos n\theta$'ya, $U_{n-1}$'i $\sin n\theta$'ya gönderir. $n \ge 0$ olan kosinüsler de $n \ge 1$ olan sinüsler de $L^2(0, \pi)$'de birer tam ortogonal sistemdir, çünkü $(-\pi, \pi)$ üzerindeki her çift fonksiyonun ve her tek fonksiyonun böyle bir Fourier serisi vardır. Buradan her $\varphi \in \mathcal{L}$'nin iki açılımı vardır:
$$ \varphi(t) = \frac{1}{\sqrt{1 - t^2}} \sum_{n=0}^\infty a_n T_n(t) = \sum_{n=1}^\infty b_n U_{n-1}(t) , \qquad \lVert \varphi \rVert_{\mathcal{L}}^2 = \pi |a_0|^2 + \frac\pi2 \sum_{n=1}^\infty |a_n|^2 = \frac\pi2 \sum_{n=1}^\infty |b_n|^2 . $$ {#eq:siec-expansions}
Toplamlar $\mathcal{L}$'de yakınsar ve
$$ a_0 = \frac1\pi \int_{-1}^1 \varphi(t) \, dt . $$ {#eq:siec-mean}
Uzay, $L^2(-1, 1)$'i içerir, çünkü ağırlık en çok 1'dir. $h$ için Cauchy-Schwarz eşitsizliği gereğince $\int_{-1}^1 |\varphi| \, dt \le \sqrt\pi \, \lVert \varphi \rVert_{\mathcal{L}}$'dir. Demek ki $\mathcal{L}$'deki bütün fonksiyonlar integrallenebilirdir.

@prop:siec-chebyshev gereğince, $\mathcal{L}$ üzerinde, sonlu toplamlarda @eq:siec-finite-hilbert ile uyuşan tek sınırlı $T$ operatörü şudur:
$$ T \Big( \frac{1}{\sqrt{1 - t^2}} \sum_{n=0}^\infty a_n T_n \Big) = \sum_{n=1}^\infty a_n U_{n-1} . $$ {#eq:siec-extended}
Genel bir $\varphi \in \mathcal{L}$ için $T\varphi$'yi bu formülle *tanımlarız*. Sonraki lemma, $\varphi$ içeride Hölder sürekli olduğunda bunun esas değer olduğunu gösterir.

::: lemma lem:siec-principal-value (Tanım, esas değerdir) {lean="none: rests on principal value integrals, which are not in Mathlib"}
$\varphi \in \mathcal{L}$, $(-1, 1)$ üzerinde yerel Hölder sürekli olsun. O zaman @eq:siec-finite-hilbert, $x$'in yerel Hölder sürekli bir fonksiyonudur ve hemen hemen her $x$ için @eq:siec-extended ifadesine eşittir.
:::

::: proof
$\varphi \in \mathcal{L}$ için $h$'yi bir çift fonksiyona genişletin. Şu formül
$$ \sin\theta_0 \, (T\varphi)(\cos\theta_0) = -(\mathcal{H}h)(\theta_0) \quad \text{şu uzayda: } L^2(0, \pi) $$ {#eq:siec-extended-circle}
@eq:siec-extended operatörü için geçerlidir: iki taraf da $\varphi$'ye sürekli olarak bağlıdır ve her $\frac{T_n}{\sqrt{1 - t^2}}$ için uyuşurlar. Şimdi $0 < r < r_1 < 1$ olsun ve $\eta$, $[-r_1, r_1]$ üzerinde 1, $\pm 1$'in yakınında 0 olan bir Lipschitz fonksiyonu olsun. İddiayı $(-r, r)$ üzerinde, $\varphi = \eta\varphi + (1 - \eta)\varphi$'nin iki terimi için gösterelim.

*$\eta\varphi$ terimi.* Bunun $h$ fonksiyonu 0'ın yakınında ve $\pm\pi$'nin yakınında 0'dır ve bir $\alpha < 1$ için, $2\pi$ periyoduyla $C^\alpha$'dadır. Demek ki @lem:siec-circle ve @eq:siec-extended-circle eşitliklerinin sağ tarafı aynıdır ve @thm:plem-privalov gereğince $C^\alpha$'dadır.

*$(1 - \eta)\varphi$ terimi.* $\mathcal{L}_1$, $(-r_1, r_1)$ üzerinde 0 olan bütün $\chi \in \mathcal{L}$'lerin uzayı olsun. $\chi \in \mathcal{L}_1$ ve $|x| < r$ için $\frac1\pi \int_{-1}^1 \frac{\chi(t)}{t - x} \, dt$ integralinin tekilliği yoktur. $x$'e göre sınırlı bir türevi vardır ve en çok $\frac{1}{\pi(r_1 - r)} \int |\chi| \, dt \le M \lVert \chi \rVert_{\mathcal{L}}$'dir. Demek ki integral de @eq:siec-extended operatörü de $\mathcal{L}_1$'den $L^2(-r, r)$'ye sürekli birer dönüşümdür. Birinci parça gereğince, $\mathcal{L}_1$'deki, $\pm 1$'in yakınında 0 olan $\chi$ Lipschitz fonksiyonları için uyuşurlar. Bu fonksiyonlar $\mathcal{L}_1$'de yoğundur. Demek ki dönüşümler eşittir.
:::

::: theorem thm:siec-finite-hilbert (Kanat profili denklemi) {lean="none: rests on principal value integrals, which are not in Mathlib"}
1. $T$ operatörü $\mathcal{L}$'yi $\mathcal{L}$ üzerine gönderir. Sıfır uzayını $\frac{1}{\sqrt{1 - t^2}}$ gerer. $\varphi \in \mathcal{L}$ için
$$ \lVert T\varphi \rVert_{\mathcal{L}}^2 = \lVert \varphi \rVert_{\mathcal{L}}^2 - \frac1\pi \Big| \int_{-1}^1 \varphi(t) \, dt \Big|^2 . $$ {#eq:siec-hilbert-norm}
2. $f \in \mathcal{L}$ için $T\varphi = f$'nin $\mathcal{L}$'deki çözümleri şunlardır:
$$ \varphi(x) = \frac{1}{\sqrt{1 - x^2}} \Big( C - T \big( \sqrt{1 - t^2} \, f \big)(x) \Big) , \qquad C = \frac1\pi \int_{-1}^1 \varphi(t) \, dt , $$ {#eq:siec-hilbert-general}
burada $C \in \mathbb{C}$ keyfîdir.
3. $f$, $[-1, 1]$ üzerinde bir Hölder koşulunu sağlasın. O zaman çözümler yerel Hölder süreklidir ve $T\varphi = f$, her $x \in (-1, 1)$'de esas değerle geçerlidir. Çözümlerden tam olarak biri $x = 1$'in yakınında sınırlıdır ve orada 0'a yakınsar. Bu çözüm şudur:
$$ \varphi_1(x) = -\sqrt{\frac{1 - x}{1 + x}} \; T \Big( \sqrt{\frac{1 + t}{1 - t}} \, f \Big)(x) , \qquad \int_{-1}^1 \varphi_1 \, dt = -\int_{-1}^1 \sqrt{\frac{1 + t}{1 - t}} \, f(t) \, dt . $$ {#eq:siec-bounded-right}
Çözümlerden tam olarak biri $x = -1$'in yakınında sınırlıdır ve orada 0'a yakınsar. Bu çözüm şudur:
$$ \varphi_2(x) = -\sqrt{\frac{1 + x}{1 - x}} \; T \Big( \sqrt{\frac{1 - t}{1 + t}} \, f \Big)(x) , \qquad \int_{-1}^1 \varphi_2 \, dt = \int_{-1}^1 \sqrt{\frac{1 - t}{1 + t}} \, f(t) \, dt . $$ {#eq:siec-bounded-left}
4. $f$, 3. maddedeki gibi olsun. İki ucun da yakınında sınırlı olan bir çözüm ancak ve ancak aşağıdaki koşul sağlanıyorsa vardır:
$$ \int_{-1}^1 \frac{f(t)}{\sqrt{1 - t^2}} \, dt = 0 . $$ {#eq:siec-both-ends}
O zaman bu çözüm $\varphi(x) = -\sqrt{1 - x^2} \; T \Big( \dfrac{f}{\sqrt{1 - t^2}} \Big)(x)$'tir.
:::

::: proof
Madde 1 ve 2, iki açılımla yapılan bir hesaptır. Madde 3 için bir $1 - t$ çarpanını $T$ operatörünün öte yanına geçiririz.

*Madde 1.* $f = \sum_{n \ge 1} b_n U_{n-1} \in \mathcal{L}$ ise $n \ge 1$ için $a_n = b_n$ ve herhangi bir $a_0$ olan $\varphi$, $\mathcal{L}$'dedir ve $T\varphi = f$'dir. Katsayıların tekliği gereğince başka çözüm yoktur. Normlar @eq:siec-expansions içindedir ve @eq:siec-mean gereğince $\pi |a_0|^2 = \frac1\pi |\int\varphi|^2$'dir.

*Madde 2.* $Rf = \frac{1}{\sqrt{1 - t^2}} \sum_{n \ge 1} b_n T_n$, $a_0 = 0$ olan çözüm olsun. @eq:siec-chebyshev içindeki ikinci formül, sonlu $f$ toplamları için şunu söyler:
$$ \sqrt{1 - x^2} \, (Rf)(x) = -T \big( \sqrt{1 - t^2} \, f \big)(x) . $$
$\sqrt{1 - t^2}$ ile çarpma $\mathcal{L}$ üzerinde sınırlıdır; $R$ ve $T$ de öyledir. Demek ki formül bütün $f \in \mathcal{L}$ için geçerlidir. Genel çözüm, $Rf$ artı $\frac{C}{\sqrt{1 - x^2}}$'dir ve $a_0 = C$'dir.

*Madde 3, iç noktalar.* $f$'nin Hölder üssü $\alpha < 1$ olsun. $\sqrt{1 - t^2} \, f$ yoğunluğunun $h$ fonksiyonu $f(\cos\theta) \sin^2\theta$'dır. Bu, $2\pi$ periyoduyla $C^\alpha$'dadır. Demek ki @lem:siec-principal-value gereğince $T(\sqrt{1 - t^2} f)$ yerel Hölder süreklidir; @eq:siec-hilbert-general içindeki $\varphi$ de öyledir. Aynı lemma gereğince $T\varphi$ esas değer olarak alınınca $T\varphi = f$'nin iki tarafı da sürekli fonksiyondur. Hemen hemen her yerde eşittirler, dolayısıyla her yerde eşittirler.

*Madde 3, 1 ucu.* $u(t) = \sqrt{\frac{1 + t}{1 - t}} \, f(t)$ olsun. O zaman $u \in \mathcal{L}$ ve $\sqrt{1 - t^2} \, f(t) = (1 - t) \, u(t)$'dir. $\frac{1 - t}{t - x} = \frac{1 - x}{t - x} - 1$ olduğundan
$$ T \big( \sqrt{1 - t^2} \, f \big)(x) = (1 - x) \, (Tu)(x) - \frac1\pi \int_{-1}^1 u(t) \, dt . $$
Bunu @eq:siec-hilbert-general içine koyarız:
$$ \varphi(x) = -\sqrt{\frac{1 - x}{1 + x}} \, (Tu)(x) + \frac{1}{\sqrt{1 - x^2}} \Big( C + \frac1\pi \int_{-1}^1 u(t) \, dt \Big) . $$ {#eq:siec-split-end}
$x \to 1$ iken birinci terimin 0'a yakınsadığını gösterelim. $u$ yoğunluğu için $h(\theta) = (1 + \cos\theta) f(\cos\theta)$'dır, çünkü $(0, \pi)$ üzerinde $\sqrt{\frac{1 + \cos\theta}{1 - \cos\theta}} = \frac{1 + \cos\theta}{\sin\theta}$'dır. Demek ki $h$, $2\pi$ periyoduyla $C^\alpha$'dadır ve @thm:plem-privalov gereğince $\mathcal{H}h$, $C^\alpha$'dadır. $h$ çift fonksiyon olduğundan $\mathcal{H}h$ tek fonksiyondur, dolayısıyla $|(\mathcal{H}h)(\theta_0)| \le M|\theta_0|^\alpha$'dır. @lem:siec-circle gereğince $x = \cos\theta_0$ için
$$ -\sqrt{\frac{1 - x}{1 + x}} \, (Tu)(x) = \frac{1 - \cos\theta_0}{\sin\theta_0} \cdot \frac{(\mathcal{H}h)(\theta_0)}{\sin\theta_0} = \frac{(\mathcal{H}h)(\theta_0)}{1 + \cos\theta_0} \to 0 \quad (\theta_0 \to 0) . $$ {#eq:siec-end-value}
Demek ki $\varphi$, 1'in yakınında ancak ve ancak @eq:siec-split-end içindeki parantez 0 ise sınırlıdır. Bu, @eq:siec-bounded-right eşitliğini verir.

*Madde 3, $-1$ ucu.* $\varphi$, $T\varphi = f$'yi çözüyorsa $\varphi(-x)$, sağ tarafı $-f(-x)$ olan denklemi çözer. Bu, uçların yerlerini değiştirir ve @eq:siec-bounded-left eşitliğini verir.

*Madde 4.* İki ucun da yakınında sınırlı olan bir çözüm hem $\varphi_1$ hem $\varphi_2$'dir. $\varphi_1$ ve $\varphi_2$ çözümleri ancak ve ancak integralleri eşitse eşittir. İntegrallerin farkı şudur:
$$ \int_{-1}^1 \bigg( \sqrt{\frac{1 - t}{1 + t}} + \sqrt{\frac{1 + t}{1 - t}} \bigg) f(t) \, dt = 2 \int_{-1}^1 \frac{f(t)}{\sqrt{1 - t^2}} \, dt . $$
Bu 0 ise $v = \frac{f}{\sqrt{1 - t^2}} \in \mathcal{L}$ koyun. $\frac{1 + t}{t - x} = \frac{1 + x}{t - x} + 1$ ve $\int v = 0$'dan $Tu = T((1 + t)v) = (1 + x) \, Tv$ elde ederiz ve @eq:siec-bounded-right, 4. maddedeki formüle dönüşür.
:::

Bazı sağ tarafların, flaplı bir kanatta olduğu gibi, bir sıçraması vardır (@exr:siec-flap). 1 ucu için ispat, Hölder koşuluna yalnızca bu ucun yakınında gereksinim duyar. $f \in \mathcal{L}$, $[1 - \varepsilon, 1]$ üzerinde bir Hölder koşulunu sağlasın. $f_1$, $[-1, 1]$ üzerinde bir Hölder fonksiyonu ve 1'in yakınında $f_2 = 0$ olmak üzere $f = f_1 + f_2$ yazın. $f_2$ için $u$ fonksiyonu 1'in yakınında 0'dır. Demek ki $Tu$, 1'in yakınında sınırlıdır ve @eq:siec-split-end içindeki birinci terim 0'a yakınsar. Buradan çözümlerden tam olarak biri 1'in yakınında sınırlıdır ve integrali yine $-\int_{-1}^1 \sqrt{\frac{1 + t}{1 - t}} \, f(t) \, dt$'dir.

Uçlardaki dört tür davranış @fig:siec-ends içinde görülebilir.

::: figure fig:siec-ends {fig=n24-siec-ends width=0.95}
Solda: $T\varphi = 1$'in üç çözümü. Biri sağ uçta, biri sol uçta sınırlıdır, biri ise hiçbir uçta sınırlı değildir. $\int \frac{dt}{\sqrt{1 - t^2}} \ne 0$ olduğundan hiçbir çözüm iki uçta birden sınırlı değildir. Sağda: $T\varphi = x$ için bir çözüm, $-\sqrt{1 - x^2}$, iki uçta da sınırlıdır; bütün ötekiler hiçbir uçta sınırlı değildir.
:::

Demek ki $\mathcal{L}$ üzerindeki $T$, operatör indeksi 1 olan bir Fredholm operatörüdür. Yalnızca verilen bir uçta sınırlı olan çözümlere izin verirsek her $f$ Hölder fonksiyonu için tam olarak bir çözüm vardır ve bu, operatör indeksinin 0 olmasına karşılık gelir. İki uçta da sınırlı bir çözüm istersek, operatör indeksi $-1$'miş gibi, $f$ üzerinde bir koşul vardır. Uçlardaki davranış, problemin bir parçasıdır, bir ayrıntı değildir.

::: pitfall pit:siec-same-equation (Yalnızca bir uç için olan çözümler)
Teoremdeki üç formül, bir fonksiyonu yazmanın üç yolu değildir. Kanat için @eq:siec-bounded-left eşitliğini kullanan bir program, integral denkleminin doğru bir çözümünü, ama yanlış bir kaldırma kuvvetini verir: düz levha için $2\pi\alpha$ yerine $-2\pi\alpha$. Sonucu integral denkleminde yerine koyan bir test hatayı gösteremez.
:::

## Eğri bir kanat

Kanat, eğimi küçük olan ince $y = w(x)$, $-1 \le x \le 1$, eğrisi olsun. Hava onu izler, dolayısıyla kanattaki düşey hız $U w'(x)$'tir. Akım $\alpha U$'yu, girdaplar $-\frac{1}{2\pi} \operatorname{PV} \int \frac{\gamma(t)}{x - t} \, dt$'yi verir. $T$ cinsinden @eq:siec-airfoil şu hâle gelir:
$$ T\gamma = -2U \big( \alpha - w'(x) \big) . $$ {#eq:siec-wing}
Arka kenardaki koşulla çözüm $\varphi_1$'dir ve @eq:siec-bounded-right, kaldırma kuvvetini çözüm olmadan verir:
$$ C_L = \frac1U \int_{-1}^1 \gamma(t) \, dt = 2 \int_{-1}^1 \sqrt{\frac{1 + t}{1 - t}} \, \big( \alpha - w'(t) \big) \, dt . $$ {#eq:siec-wing-lift}
Ağırlık $t = 1$'in yakınında büyüktür. Demek ki en büyük etki, arka kenarın yakınındaki biçimindir. Pilotlar bu yüzden kaldırma kuvvetini arka kenardaki flaplarla değiştirir. @exr:siec-flap bunlardan birini hesaplar.

::: example ex:siec-camber (Kambur bir kanat)
Küçük bir $\beta > 0$ ile $w(x) = \frac\beta2 (1 - x^2)$ olsun. Kanat, ortada en yüksek olan, eğimi $w'(x) = -\beta x$ olan bir yaydır. Demek ki $T\gamma = -2U(\alpha + \beta x)$'tir. @prop:siec-chebyshev gereğince $T \big( \frac{1 - x}{\sqrt{1 - x^2}} \big) = -1$ ve $T(\sqrt{1 - x^2}) = -x$'tir. İki fonksiyon da 1'de 0'a yakınsar. Demek ki çözüm şudur:
$$ \gamma(x) = 2U \Big( \alpha \sqrt{\frac{1 - x}{1 + x}} + \beta \sqrt{1 - x^2} \Big) , \qquad C_L = 2\pi \Big( \alpha + \frac\beta2 \Big) . $$ {#eq:siec-camber}
Kamburluk, $\alpha = 0$ için de kaldırma kuvveti verir. O zaman çözüm iki kenarda da sınırlıdır ve akış ön kenarda da düzgündür. $\alpha = -\frac\beta2$ için kaldırma kuvveti 0'dır.
:::

## Bir program

@prop:siec-chebyshev aynı zamanda bir algoritmadır. $f = \sum_{k \ge 0} b_k U_k$ ise $\varphi = \frac{1}{\sqrt{1 - x^2}} \sum_k b_k T_{k+1}$ bir çözümdür. Her $T_{k+1}$, 1 ucunda 1'dir. Demek ki $\sum_k b_k$'yi çıkarırız ve pay bu uçta 0 olur.

::: algorithm alg:siec-airfoil (Chebyshev polinomlarıyla kanat profili denklemi)
Girdi: `f` fonksiyonu ve katsayıların `n` sayısı. `Sines` fonksiyonu $b_0, \ldots, b_{n-1}$'i, $\theta_j = \frac{\pi j}{n + 1}$ ile, $b_{k} = \frac{2}{n+1} \sum_{j=1}^n f(\cos\theta_j) \sin\theta_j \sin (k + 1)\theta_j$ olarak hesaplar. Çıktı: $T\varphi = f$'nin, $x = 1$'de sınırlı olan $\varphi = \frac{1}{\sqrt{1 - x^2}} \sum_k d_k T_k$ çözümünün $d_0, \ldots, d_n$ katsayıları. Çözümün integrali $\pi d_0$'dır. Bu, `examples/N24/singular` paketinin `Airfoil` fonksiyonudur.

```go file=examples/N24/singular/singular.go region=airfoil
d := make(Density, n+1)
for k, b := range Sines(f, n) {
    d[k+1] = b
    d[0] -= b
}
return d
```
:::

Çözülecek bir doğrusal sistem yoktur. Derecesi $n$'den küçük olan bir $f$ polinomu için sonuç, yuvarlama hataları farkıyla kesindir. $f(x) = e^x$ için @eq:siec-bounded-right, $-\int \sqrt{\frac{1 + t}{1 - t}} \, e^t \, dt = -5.7529629497$ integralini verir. @eq:siec-bounded-right içindeki esas değer için bir kuadratür kuralı $\varphi_1(0.5) = -1.9397615415$ verir. Programın hataları şunlardır:

| $n$ | integralin hatası | $\varphi_1(0.5)$'in hatası |
|---|---|---|
| 2 | $5.7 \cdot 10^{-1}$ | $3.9 \cdot 10^{-1}$ |
| 4 | $1.0 \cdot 10^{-2}$ | $2.1 \cdot 10^{-3}$ |
| 6 | $8.1 \cdot 10^{-5}$ | $1.6 \cdot 10^{-5}$ |
| 8 | $3.5 \cdot 10^{-7}$ | $2.5 \cdot 10^{-7}$ |
| 10 | $9.4 \cdot 10^{-10}$ | $1.8 \cdot 10^{-10}$ |

Fazladan iki katsayı yaklaşık iki basamak daha verir. Tekil $\frac{1}{\sqrt{1 - x^2}}$ çarpanı formülün bir parçasıdır ve polinomlar yalnızca pürüzsüz olan paya yaklaşır.

::: check chk:siec-interval
1. $\mathcal{L}$'de $T\varphi = U_3$'ün bütün çözümlerini bulun.
2. Hangi $c$ sayıları için $T\varphi = x + c$'nin iki uçta da sınırlı olan bir çözümü vardır?
3. $T(\sqrt{1 - t^2}) = -x$ ile $\frac{1}{\sqrt{1 - t^2}}$'nin gerdiği sıfır uzayı arasında neden bir çelişki yoktur?
:::
