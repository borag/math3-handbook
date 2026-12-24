---
title: "Azalan potansiyelli Schrödinger operatörleri"
source: content/N12-spectral-theory/08-essential-spectrum/05-essp-schrodinger.md
source_hash: "adc2188a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her $\varepsilon > 0$ için $V_1 \in L^2(\mathbb{R}^n)$ ve $\lVert V_2 \rVert_\infty \le \varepsilon$ olan bir $V = V_1 + V_2$ ayrılışı varsa $V \in L^2(\mathbb{R}^n) + L^\infty_\varepsilon(\mathbb{R}^n)$ yazarız. $|x| \to \infty$ iken $V(x) \to 0$ olan sınırlı bir $V$ bu türdendir: büyük $R$ için $V_1 = V \chi_{|x| < R}$ alın. $\gamma > 0$ için $\hat g_\gamma(\xi) = (4\pi^2 |\xi|^2 + \gamma^2)^{-1}$ olsun. $n \le 3$ için bu, $L^2(\mathbb{R}^n)$'dedir ve $\xi = \gamma \eta$ değişken değişikliği $\lVert \hat g_\gamma \rVert_2 = \gamma^{n/2 - 2} \lVert \hat g_1 \rVert_2$ verir.

::: lemma lem:essp-local-compact (Azalan potansiyeller göreli kompakttır)
$n \le 3$ ve $V \in L^2(\mathbb{R}^n) + L^\infty_\varepsilon(\mathbb{R}^n)$ olsun. O zaman $D(H_0) \subset D(M_V)$'dir, $M_V$'nin $H_0$'a göre göreli sınırı $0$'dır ve $M_V$, $H_0$'a göre göreli kompakttır.
:::

::: proof
*Adım 1: rezolvent yumuşatır.* $f \in L^2$ ve $u = (H_0 + \gamma^2)^{-1} f$ olsun, dolayısıyla $\hat u = \hat g_\gamma \hat f$'dir. Cauchy-Schwarz eşitsizliği ve Plancherel teoremi gereğince $\lVert \hat u \rVert_1 \le \lVert \hat g_\gamma \rVert_2 \lVert f \rVert$'dir. @thm:plch-plancherel gereğince $u$, $\hat u$'nun ters dönüşümüdür ve $\mathcal{F}^{-1} g(x) = (\mathcal{F} g)(-x)$'tir. $\hat u \in L^1 \cap L^2$ olduğundan @thm:plch-plancherel teoreminin 2. maddesi hemen hemen her $x$ için $u(x) = \int \hat u(\xi) e^{2\pi i x \xi} \, d\xi$ verir. Demek ki $u$'nun, $\lVert u \rVert_\infty \le \lVert \hat g_\gamma \rVert_2 \lVert f \rVert$ olan sürekli bir sürümü vardır ve $h \in \mathbb{R}^n$ için
$$ \sup_x |u(x + h) - u(x)| \le \int |e^{2\pi i h \xi} - 1| \, \hat g_\gamma |\hat f| \, d\xi \le \omega(h) \lVert f \rVert , \qquad \omega(h) = \lVert (e^{2\pi i h \xi} - 1) \hat g_\gamma \rVert_2 . $$ {#eq:essp-smoothing}
Baskın yakınsaklık gereğince $h \to 0$ iken $\omega(h) \to 0$'dır.

*Adım 2: göreli sınır.* Ayrılışta $\varepsilon = 1$ olsun. $u \in D(H_0)$ için Adım 1, $\lVert V u \rVert \le \lVert V_1 \rVert_2 \lVert u \rVert_\infty + \lVert u \rVert \le \lVert V_1 \rVert_2 \gamma^{n/2 - 2} \lVert \hat g_1 \rVert_2 (\lVert H_0 u \rVert + \gamma^2 \lVert u \rVert) + \lVert u \rVert$ verir. Demek ki $D(H_0) \subset D(M_V)$'dir ve $n/2 - 2 < 0$ olduğundan, $\gamma \to \infty$ iken $\lVert H_0 u \rVert$'nun çarpanı $0$'a yakınsar.

*Adım 3: $V \in L^2$.* $\gamma = 1$ ve $\mathcal{F} = \{ V u : u = (H_0 + 1)^{-1} f, \ \lVert f \rVert \le 1 \}$ olsun. $p = 2$ ile @thm:lsp-kolmogorov-riesz teoreminin üç koşulunu kontrol ediyoruz. Adım 1 gereğince $\lVert V u \rVert \le \lVert V \rVert_2 \lVert \hat g_1 \rVert_2$'dir ve $f$'ye göre düzgün olarak $\int_{|x| > R} |V u|^2 \le \lVert \hat g_1 \rVert_2^2 \int_{|x| > R} |V|^2 \to 0$'dır. $\tau_h w(x) = w(x + h)$ ile
$$ \tau_h (V u) - V u = (\tau_h V)(\tau_h u - u) + (\tau_h V - V) u , \qquad \lVert \tau_h (V u) - V u \rVert \le \lVert V \rVert_2 \, \omega(h) + \lVert \tau_h V - V \rVert_2 \lVert \hat g_1 \rVert_2 . $$
Plancherel teoremi gereğince $\lVert \tau_h V - V \rVert_2 = \lVert (e^{2\pi i h \xi} - 1) \hat V \rVert_2$'dir ve bu, baskın yakınsaklık gereğince $0$'a yakınsar. Demek ki $\mathcal{F}$ tümüyle sınırlıdır ve $V (H_0 + 1)^{-1}$ kompakttır.

*Adım 4: genel durum.* $\varepsilon > 0$ ve $V = V_1 + V_2$ yukarıdaki gibi olsun. Adım 3 gereğince birim yuvarın $V_1 (H_0 + 1)^{-1}$ altındaki görüntüsü, $\varepsilon$ yarıçaplı sonlu sayıda yuvarla örtülür. $\lVert V_2 (H_0 + 1)^{-1} \rVert \le \varepsilon$ olduğundan aynı merkezli ve $2\varepsilon$ yarıçaplı yuvarlar, $V (H_0 + 1)^{-1}$ altındaki görüntüyü örter. Demek ki $V (H_0 + 1)^{-1}$ kompakttır; $V (H_0 - i)^{-1} = V (H_0 + 1)^{-1} \cdot (H_0 + 1)(H_0 - i)^{-1}$ de öyledir.
:::

::: theorem thm:essp-schrodinger (Azalan potansiyellerin esas spektrumu)
$n \le 3$ olsun ve $V \in L^2(\mathbb{R}^n) + L^\infty_\varepsilon(\mathbb{R}^n)$ gerçek değerli olsun. O zaman $H = -\Delta + V$, $H^2(\mathbb{R}^n)$ üzerinde öz-eşlenik ve alttan sınırlıdır ve $\sigma_{ess}(H) = [0, \infty)$'dur. $H$'nin $(-\infty, 0)$'daki spektrumu, yalnızca $0$'da yığılabilen sonlu katlı özdeğerlerden oluşur.
:::

::: proof
Lemma gereğince $M_V$ simetriktir ve göreli sınırı $0$'dır, dolayısıyla @thm:krel-kato-rellich gereğince $H$, $D(H_0) = H^2(\mathbb{R}^n)$ üzerinde öz-eşlenik ve alttan sınırlıdır. $n = 3$ için bu, @thm:krel-kato teoremidir. Lemma ve @thm:essp-weyl teoreminin 2. maddesi gereğince $\sigma_{ess}(H) = \sigma_{ess}(H_0) = [0, \infty)$'dur (@ex:essp-parts). Demek ki $\sigma(H) \cap (-\infty, 0)$'ın her noktası $\sigma_d(H)$'dedir. @prop:essp-characterization önermesinin 3. maddesi gereğince bu özdeğerlerin bir yığılma noktası $[0, \infty)$'da yatar; negatif sayıların bir limiti olarak $(-\infty, 0]$'da da yatar. $H$ alttan sınırlı olduğundan, $\delta > 0$ ile her $(-\infty, -\delta]$ aralığında bunlardan yalnızca sonlu sayıda vardır.
:::

@sec:essp-opening kısmındaki sech² kuyuları sınırlıdır ve $L^2(\mathbb{R})$'dedir, dolayısıyla spektrumları $[0, \infty)$ ile, yalnızca $0$'da yığılabilen sonlu katlı negatif özdeğerlerin birleşimidir. $-n(n + 1) \operatorname{sech}^2 x$ için bunlardan tam olarak $n$ tane vardır (@exr:essp-sech-family).

::: example ex:essp-hydrogen (Hidrojen)
$\mathbb{R}^3$'te $V(x) = -1/|x|$ olsun. $R > 0$ için $V_1 = V \chi_{|x| < R}$ ve $V_2 = V \chi_{|x| \ge R}$ olsun. O zaman kutupsal koordinatlarla $\lVert V_1 \rVert_2^2 = 4\pi R$ ve $\lVert V_2 \rVert_\infty = 1/R$'dir. Demek ki $V \in L^2 + L^\infty_\varepsilon$ ve $\sigma_{ess}(-\Delta - 1/|x|) = [0, \infty)$'dur. Bölüm 10, $k \ge 1$ için, katlılıkları $k^2$ olan negatif $-\frac{1}{4k^2}$ özdeğerlerini bulur. Teoremin izin verdiği gibi, $0$'da yığılırlar (@fig:essp-coulomb).
:::

::: figure fig:essp-coulomb {fig=n12-essp-coulomb width=0.95}
(a) $r = |x|$'e göre $-1/r$ potansiyeli ve $k = 1, \ldots, 8$ için, $0$'ın altında sıkışan $-\frac{1}{4k^2}$ düzeyleri. (b) Aynı düzeyler enerji ekseni üzerinde noktalar olarak; karşılarında, kalın çizilen $[0, \infty)$ esas spektrumu. Düzeyler $0$'a yaklaşırken $k^2$ katlılığı büyür.
:::

$N$ elektronlu ve çekirdek yükü $Z$ olan bir atom için operatör, $L^2(\mathbb{R}^{3N})$'de $H = \sum_j (-\Delta_j - Z/|x_j|) + \sum_{i < j} 1/|x_i - x_j|$'dir. Potansiyeller $\mathbb{R}^{3N}$'nin bütün yönlerinde azalmaz: yalnızca öteki elektronlar uzaklaştığında $Z/|x_1|$ terimi büyük kalır. Hunziker, van Winter ve Zhislin'in teoremi $\sigma_{ess}(H) = [\Sigma, \infty)$ olduğunu ifade eder; burada $\Sigma$, $N - 1$ elektronlu iyonun en düşük enerjisidir. C14 cildi bunu ele alır.

::: check chk:essp-schrodinger
1. $V(x) = (1 + |x|)^{-1/4}$, $L^2(\mathbb{R}^3) + L^\infty_\varepsilon(\mathbb{R}^3)$'te midir? $L^2(\mathbb{R}^3)$'te midir?
2. $c > 0$ ile $\mathbb{R}$ üzerinde $V = c \chi_{[-1, 1]}$ olsun. $\sigma(H) = [0, \infty)$ neden doğrudur?
:::
