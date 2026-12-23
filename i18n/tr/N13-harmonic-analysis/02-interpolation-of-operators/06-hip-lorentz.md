---
title: "Lorentz uzayları"
source: content/N13-harmonic-analysis/02-interpolation-of-operators/06-hip-lorentz.md
source_hash: "9c64d1ef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f$'nin güçlü ve zayıf $L^p$ normları yalnızca $d_f$'ye bağlıdır. Bu yüzden $f$'nin yerine, yarı doğru üzerinde, düzey kümeleri aynı büyüklükte olan azalan bir fonksiyon koyabiliriz.

::: definition def:hip-rearrangement (Azalan yeniden düzenleme) {lean="none: Mathlib has no rearrangement of functions"}
$\mu$ $\sigma$-sonlu ve $f$, $X$ üzerinde ölçülebilir olsun. $f$'nin **azalan yeniden düzenleme**si (decreasing rearrangement),
$$ f^*(t) = \inf \{ \alpha \ge 0 : d_f(\alpha) \le t \} \qquad (t > 0) , $$
fonksiyonudur; burada $\inf \emptyset = \infty$'dur.
:::

@fig:hip-rearrangement içinde $f$ fonksiyonunun $[0, 2]$ üzerinde yüksekliği $2$ olan bir tepesi ve $[\frac52, \frac92]$ üzerinde yüksekliği $1$ olan bir tepesi vardır. Demek ki $\alpha \le 1$ için $d_f(\alpha) = (2 - \alpha) + (2 - 2\alpha)$ ve $1 \le \alpha \le 2$ için $d_f(\alpha) = 2 - \alpha$'dır. Ters fonksiyon $t \le 1$ için $f^*(t) = 2 - t$ ve $1 \le t \le 4$ için $f^*(t) = \frac{4 - t}{3}$'tür.

::: figure fig:hip-rearrangement {fig=n13-hip-rearrangement width=0.95}
İki tepeli bir $f$ fonksiyonu ve $f^*$ yeniden düzenlemesi. Her yükseklikte iki düzey kümesinin uzunluğu aynıdır. $\frac12$ yüksekliğinde bu, $\frac32 + 1 = \frac52$'dir.
:::

::: proposition prop:hip-rearrangement (Yeniden düzenleme için kurallar) {lean="none: Mathlib has no rearrangement of functions"}
$f, g$ ölçülebilir, $\alpha \ge 0$ ve $s, t > 0$ olsun.

1. $f^*(t) > \alpha$ olması, ancak ve ancak $d_f(\alpha) > t$ ise geçerlidir. Demek ki $f$ ile $f^*$'ın dağılım fonksiyonu aynıdır ve $1 \le p \le \infty$ için $\lVert f \rVert_p = \lVert f^* \rVert_{L^p(0, \infty)}$'dur.
2. $1 \le p < \infty$ için $\sup_{t > 0} t^{1/p} f^*(t) = \lVert f \rVert_{p,\infty}$'dur.
3. $(f + g)^*(s + t) \le f^*(s) + g^*(t)$'dir.
4. $\int_X |f g| \, d\mu \le \int_0^\infty f^*(t) \, g^*(t) \, dt$'dir.
:::

::: proof
1. $\alpha_k$ azalarak $\alpha$'ya giderse $\{ |f| > \alpha_k \}$ kümeleri $\{ |f| > \alpha \}$'ya büyür. Demek ki $d_f$ sağdan süreklidir ve azalandır. Buna göre $\{ \alpha \ge 0 : d_f(\alpha) \le t \}$ boştur ya da $[f^*(t), \infty)$ kapalı yarı doğrusudur. Bu, birinci iddiadır. Demek ki $\{ t : f^*(t) > \alpha \}$, $(0, d_f(\alpha))$ aralığıdır ve normlar, katmanlı pasta formülü gereğince uyuşur.

2. $t < d_f(\alpha)$ ise $t^{1/p} f^*(t) \ge \alpha t^{1/p}$'dir ve $t \to d_f(\alpha)$, “$\ge$” verir. $\alpha < f^*(t)$ ise $d_f(\alpha) > t$ ve $\alpha \, d_f(\alpha)^{1/p} \ge \alpha t^{1/p}$'dir ve $\alpha \to f^*(t)$, “$\le$” verir.

3. $a = f^*(s)$ ve $b = g^*(t)$ sonlu olsun. $\{ |f + g| > a + b \}$ kümesi $\{ |f| > a \} \cup \{ |g| > b \}$'nin içindedir, dolayısıyla ölçüsü en çok $s + t$'dir.

4. Tonelli teoremi gereğince $\int |fg| \, d\mu = \int_0^\infty \! \int_0^\infty \mu\big( \{ |f| > \alpha \} \cap \{ |g| > \beta \} \big) \, d\alpha \, d\beta$'dır. İntegrali alınan fonksiyon en çok $\min(d_f(\alpha), d_g(\beta))$'dır. Bu, $\{ f^* > \alpha \} \cap \{ g^* > \beta \}$'nın uzunluğudur, çünkü iki aralık da $0$'da başlar. $f^*$ ve $g^*$ için aynı formül ispatı tamamlar.
:::

1 ve 2. maddeler gereğince güçlü ve zayıf norm, $t^{1/p} f^*(t)$'nin $\frac{dt}{t}$ ölçüsü için iki normudur. Aralarında bir skala vardır.

::: definition def:hip-lorentz (Lorentz uzayı) {lean="none: Mathlib has no Lorentz spaces"}
$1 \le p < \infty$ ve $1 \le q \le \infty$ olsun. $L^{p,q}(\mu)$ **Lorentz uzayı** (Lorentz space),
$$ \lVert f \rVert_{p,q} = \Big( \int_0^\infty \big( t^{1/p} f^*(t) \big)^q \, \frac{dt}{t} \Big)^{1/q} \quad (q < \infty) , \qquad \lVert f \rVert_{p,\infty} = \sup_{t > 0} t^{1/p} f^*(t) $$
sayısının sonlu olduğu ölçülebilir $f$ fonksiyonlarının kümesidir.
:::

Demek ki aynı normla $L^{p,p} = L^p$'dir ve $L^{p,\infty}$ zayıf $L^p$'dir.

::: proposition prop:hip-lorentz (İkinci üs) {lean="none: Mathlib has no Lorentz spaces"}
$1 \le p < \infty$ olsun.

1. $q < \infty$ için $\lVert 1_E \rVert_{p,q} = (\frac pq)^{1/q} \mu(E)^{1/p}$ ve $\lVert 1_E \rVert_{p,\infty} = \mu(E)^{1/p}$'dir.
2. $1 \le q_1 < q_2 \le \infty$ ise $\lVert f \rVert_{p,q_2} \le (\frac{q_1}{p})^{\frac{1}{q_1} - \frac{1}{q_2}} \lVert f \rVert_{p,q_1}$'dir. Demek ki $L^{p,q_1} \subseteq L^{p,q_2}$'dir.
3. $\lVert f + g \rVert_{p,q} \le 2^{1/p} \big( \lVert f \rVert_{p,q} + \lVert g \rVert_{p,q} \big)$'dur.
:::

::: proof
1. Burada $f^* = 1_{(0, \mu(E))}$ ve $\int_0^{\mu(E)} t^{q/p - 1} \, dt = \frac pq \mu(E)^{q/p}$'dir.

2. $f^*$ azalan olduğundan her $t > 0$ için
$$ \big( t^{1/p} f^*(t) \big)^{q_1} = \frac{q_1}{p} \int_0^t \big( s^{1/p} f^*(t) \big)^{q_1} \frac{ds}{s} \le \frac{q_1}{p} \lVert f \rVert_{p,q_1}^{q_1} . $$
Bu, $q_2 = \infty$ durumudur. $q_2 < \infty$ için $(t^{1/p} f^*)^{q_2} = (t^{1/p} f^*)^{q_2 - q_1} (t^{1/p} f^*)^{q_1}$ yazarız ve birinci çarpanı $\lVert f \rVert_{p,\infty}^{q_2 - q_1}$ ile sınırlarız.

3. @prop:hip-rearrangement önermesinin 3. maddesi gereğince $(f + g)^*(t) \le f^*(\frac t2) + g^*(\frac t2)$'dir. $L^q(\frac{dt}{t})$'de Minkowski eşitsizliğini kullanır ve $t = 2s$ koyarız; bu, $2^{1/p}$ çarpanını verir.
:::

3\. maddede fazladan bir çarpan vardır. $1 \le q \le p$ için üçgen eşitsizliği o olmadan da geçerlidir, ama $q > p$ için bozulabilir. Demek ki genelde $\lVert \cdot \rVert_{p,q}$ yalnızca bir kuazi normdur. Sıradaki ispat $L^{p,q}$'da sonsuz toplamlardan kaçınır.

::: example ex:hip-lorentz (Yalnızca zayıf $L^p$'de olan bir kuvvet)
$\mathbb{R}^n$ üzerinde $f(x) = |x|^{-n/p}$ olsun. O zaman $\{ |f| > \alpha \}$, yarıçapı $\alpha^{-p/n}$ olan yuvardır, dolayısıyla $d_f(\alpha) = \omega_n \alpha^{-p}$ ve $f^*(t) = (\omega_n / t)^{1/p}$'dir. Demek ki $t^{1/p} f^*(t) = \omega_n^{1/p}$'dir ve $f$ zayıf $L^p$'dedir. Ama $q < \infty$ olan hiçbir $L^{p,q}$'da değildir, çünkü $\int_0^\infty \frac{dt}{t} = \infty$'dur.
:::

## Gösterge fonksiyonları üzerinde bilinen operatörler

Bazı operatörler için yalnızca $T 1_E$'yi sınırlayabiliriz. Bu yeter mi?

::: definition def:hip-restricted (Kısıtlı zayıf tip) {lean="none: Mathlib has no notion of weak type on indicator functions"}
$T$, $S(\mu)$'yü $Y$ üzerindeki ölçülebilir fonksiyonlara doğrusal olarak götürsün. $1 \le p, q \le \infty$ için, ölçüsü sonlu olan her $E$ kümesi için $\lVert T 1_E \rVert_{q,\infty} \le M \mu(E)^{1/p}$ ise $T$, $M$ sabitiyle $(p, q)$ üsleri için **kısıtlı zayıf tip**lidir (restricted weak type).
:::

Zayıf $(p, q)$ tipi, aynı sabitle kısıtlı zayıf $(p, q)$ tipini gerektirir.

::: theorem thm:hip-restricted (Kısıtlı zayıf tiplerin interpolasyonu) {lean="none: new; Mathlib has no interpolation theorem for operators"}
$\mu$ ve $\nu$ $\sigma$-sonlu olsun. $T$, $S(\mu)$ üzerinde doğrusal ve $M_0$ sabitiyle kısıtlı zayıf $(p_0, q_0)$ tipli, $M_1$ sabitiyle kısıtlı zayıf $(p_1, q_1)$ tipli olsun; burada $1 \le p_0, p_1 \le \infty$, $1 < q_0, q_1 \le \infty$, $p_0 \ne p_1$ ve $q_0 \ne q_1$'dir. $0 < \theta < 1$ için $p$ ve $q$, @eq:hip-theta içindeki gibi olsun ve $p \le q$ olduğunu varsayın. O zaman yalnızca $p_0, q_0, p_1, q_1$ ve $\theta$'ya bağlı olan bir $C$ sabiti vardır; öyle ki
$$ \lVert Tf \rVert_q \le C M_0^{1-\theta} M_1^{\theta} \lVert f \rVert_p \qquad (f \in S(\mu)) . $$
Demek ki $T$'nin $L^p(\mu)$'den $L^q(\nu)$'ye sınırlı bir operatöre yalnız bir genişlemesi vardır.
:::

İspat, $f$'yi ve bir deneme fonksiyonunu, gösterge fonksiyonlarının katlarına yakın olan parçalara keser. Her parça çiftinin iki sınırı vardır. Schur testi bunların daha iyi olanlarını toplar.

::: proof
$p_0 \ne p_1$ ve $q_0 \ne q_1$ olduğundan $1 < p < \infty$ ve $1 < q < \infty$'dur. Bir $M_j$ $0$ ise varsayım, onun yerine konan her $\varepsilon > 0$ sabitiyle geçerlidir ve sınırda $\varepsilon \to 0$, $Tf = 0$ verir. Demek ki $M_0, M_1 > 0$ olduğunu varsayabiliriz.

*Adım 1: iki gösterge fonksiyonu.* $E$ ve $F$'nin ölçüsü sonlu olsun. @prop:hip-rearrangement önermesinin 4 ve 2. maddeleri gereğince, $1_F^* = 1_{(0, \nu(F))}$ ile,
$$ \int_F |T 1_E| \, d\nu \le \int_0^{\nu(F)} (T 1_E)^*(t) \, dt \le M_j \mu(E)^{1/p_j} \int_0^{\nu(F)} t^{-1/q_j} \, dt = K_j \, \mu(E)^{1/p_j} \nu(F)^{1/q_j'} , $$
burada $K_j = q_j' M_j$'dir. Son integral $q_j > 1$ olduğundan sonludur. Demek ki $Tf$, her $f \in S(\mu)$ için, ölçüsü sonlu olan her küme üzerinde integrallenebilirdir.

*Adım 2: $0$ ile $1$ arasındaki fonksiyonlar.* $\varphi$, $0 \le \varphi \le 1$ olan ve $E$'nin dışında $\varphi = 0$ olan bir basit fonksiyon olsun ve $\psi$, $F$ için aynısı olsun. $0 = c_0 < c_1 < \dots < c_m \le 1$, $0$ ve $\varphi$'nin değerleri ise $\varphi = \sum_i (c_i - c_{i-1}) 1_{\{\varphi \ge c_i\}}$'dir. Katsayıların toplamı en çok $1$'dir. Aynısı $\psi$ için de geçerlidir. Doğrusallık ve Adım 1 gereğince $j = 0, 1$ için $\big| \int_Y (T\varphi) \psi \, d\nu \big| \le K_j \, \mu(E)^{1/p_j} \nu(F)^{1/q_j'}$'dür.

*Adım 3: parçalar.* $f \ge 0$ olan $f \in S(\mu)$ olsun. $k \in \mathbb{Z}$ için $E_k = \{ f^*(2^{k+1}) < f \le f^*(2^k) \}$ olsun. $f^*$'ın tanımı gereğince $\mu(E_k) \le d_f(f^*(2^{k+1})) \le 2^{k+1}$'dir. $f^*$ fonksiyonu $t = 0$'ın yakınında $\lVert f \rVert_\infty$'dur ve $t \ge \mu\{ f \ne 0 \}$ için $0$'dır. Demek ki yalnızca sonlu sayıda $E_k$ boş değildir ve hemen her yerde, $0 \le \varphi_k \le 1_{E_k}$ olan basit fonksiyonlarla, $f = \sum_k f^*(2^k) \, \varphi_k$'dır. $a_k = 2^{k/p} f^*(2^k)$ olsun. $f^*$ azalan olduğundan $2^{k-1} f^*(2^k)^p \le \int_{2^{k-1}}^{2^k} (f^*)^p \, dt$'dir ve $k$ üzerinden toplam $\lVert a \rVert_{\ell^p} \le 2^{1/p} \lVert f \rVert_p$ verir. Aynı biçimde $h \ge 0$ olan $h \in S(\nu)$'yü $h = \sum_l h^*(2^l) \psi_l$ olarak yazarız ve $b_l = 2^{l/q'} h^*(2^l)$ için $\lVert b \rVert_{\ell^{q'}} \le 2^{1/q'} \lVert h \rVert_{q'}$'dür.

*Adım 4: çekirdek.* Adım 2 gereğince, $L_j = 2^{1/p_j + 1/q_j'} K_j$ ile,
$$ \Big| \int_Y (Tf) \, h \, d\nu \Big| \le \sum_{k, l} a_k b_l N(k, l) , \qquad N(k, l) = \min_{j = 0, 1} L_j \, 2^{k (\frac{1}{p_j} - \frac1p) + l (\frac{1}{q_j'} - \frac{1}{q'})} . $$
$a = \frac{1}{p_0} - \frac{1}{p_1}$, $b = \frac{1}{q_1} - \frac{1}{q_0}$ ve $w = ak + bl$ olsun. @eq:hip-theta gereğince üs, $j = 0$ için $\theta w$ ve $j = 1$ için $-(1 - \theta) w$'dir. $2^{w_0} = L_1 / L_0$ olan $w_0$ gerçek sayısını seçin. $w = w_0$'da minimumdaki iki sayı da $L = L_0^{1-\theta} L_1^\theta$'dır. Demek ki $\eta = \min(\theta, 1 - \theta)$ ile $N(k, l) \le L \, 2^{-\eta |ak + bl - w_0|}$'dır. Burada $a$ ve $b$ $0$ değildir. Sabit tutulan $l$ için, $k \in \mathbb{Z}$ olan $ak + bl - w_0$ sayılarının birbirine uzaklığı $|a|$'dır, dolayısıyla $D_a = 2 / (1 - 2^{-\eta |a|})$ ile $\sum_k N(k, l) \le L D_a$'dır. Sabit tutulan $k$ için $l$ üzerinden toplam en çok $L D_b$'dir.

*Adım 5: toplam.* @prop:hip-schur gereğince, sayma ölçüleri ve $u = v = 1$ ile, $N$ matrisinin $\ell^p$ üzerindeki normu, $D = \max(D_a, D_b)$ olmak üzere, en çok $LD$'dir. Demek ki çift toplam en çok $L D \lVert a \rVert_{\ell^p} \lVert b \rVert_{\ell^{p'}}$'dür. $p \le q$ olduğundan $q' \le p'$ ve $\lVert b \rVert_{\ell^{p'}} \le \lVert b \rVert_{\ell^{q'}}$'dür. Birlikte,
$$ \Big| \int_Y (Tf) \, h \, d\nu \Big| \le 2^{1/p + 1/q'} L D \, \lVert f \rVert_p \lVert h \rVert_{q'} \qquad (f, h \ge 0) . $$
Karmaşık bir $f \in S(\mu)$, bu türden dört fonksiyonun $1, -1, i, -i$ katsayılarıyla bir bileşimidir ve hiçbirinin normu daha büyük değildir. Aynısı $h$ için de geçerlidir. Bu, en çok $16$ olan bir çarpana mal olur. Şimdi @lem:hip-converse, $C = 16 \cdot 4^{1/p + 1/q'} D \, (q_0')^{1-\theta} (q_1')^{\theta}$ ile sınırı verir. $S(\mu)$, $L^p(\mu)$'de yoğun olduğundan genişleme çıkar.
:::

$T$ aynı zamanda, $r < \infty$ olan bir $L^r(\mu)$ üzerinde sınırlı bir operatörse genişleme, $L^p \cap L^r$ üzerinde onunla uyuşur (@rem:hip-extension). $q_j = 1$ için $T 1_E$ fonksiyonu integrallenebilir olmayabilir ve Adım 1 bozulur. @ex:hip-limits gereğince $q_0 \ne q_1$ ve $p \le q$ koşulları gereklidir.

::: check chk:hip-lorentz
1. Doğru üzerinde $f = 3 \cdot 1_{[0, 1]} + 1_{[5, 7]}$ olsun. $f^*$, $\lVert f \rVert_{1,\infty}$ ve $\lVert f \rVert_1$'i bulun.
2. $x^{-1/2} 1_{(0,1)}(x)$ fonksiyonu hangi $q$'lar için $L^{2,q}(0, \infty)$'dadır?
3. Doğrusal bir operatör kısıtlı zayıf $(2, 2)$ ve $(4, 4)$ tiplidir. Hangi $p$'ler için $L^p$ üzerinde sınırlıdır?
:::
