---
title: "Skaler olarak çarpanın fonksiyonları"
source: content/N16-ergodic-theory/10-ergodic-decomposition/08-edc-module.md
source_hash: "b6b1d36c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 11, çarpanın fonksiyonlarının sayıların rolünü oynadığı bir doğrusal cebir kullanır. Uzaylar standarttır, $\pi$ bir çarpan dönüşümüdür, $\mathcal{Y} = \pi^{-1}\mathcal{C}$ ve $\lambda = \mu \times_{\mathcal{Y}} \mu$'dür. Fonksiyonlar karmaşıktır.

$f, g \in L^2(\mu)$ için $f \overline{g}$ çarpımı integrallenebilirdir. $\mathbb{E}[f \overline{g} \mid \mathcal{Y}]$ fonksiyonuna $f$ ve $g$'nin **koşullu iç çarpım**ı (conditional scalar product) denir. $x$'teki değeri $L^2(\mu_x)$ içindeki iç çarpım, integrali ise $\langle f, g \rangle$'dir. Sınırlı $\mathcal{Y}$-ölçülebilir bir $h$ için $\mathbb{E}[h f \overline{g} \mid \mathcal{Y}] = h \, \mathbb{E}[f \overline{g} \mid \mathcal{Y}]$'dir, dolayısıyla $h$ bir skalerdir.

::: proposition prop:edc-conditional-cs (Koşullu Cauchy-Schwarz eşitsizliği)
$\mathcal{Y}$, herhangi bir olasılık uzayının bir alt σ-cebiri ve $f, g \in L^2(\mu)$ olsun. O zaman hemen her yerde
$$ \big\lvert \mathbb{E}[f \overline{g} \mid \mathcal{Y}] \big\rvert^2 \le \mathbb{E}[\lvert f \rvert^2 \mid \mathcal{Y}] \; \mathbb{E}[\lvert g \rvert^2 \mid \mathcal{Y}] . $$ {#eq:edc-cs}
:::

::: proof
$a = \mathbb{E}[\lvert f \rvert^2 \mid \mathcal{Y}]$, $b = \mathbb{E}[\lvert g \rvert^2 \mid \mathcal{Y}]$ ve $c = \mathbb{E}[f \overline{g} \mid \mathcal{Y}]$ yazın. Her $s$ karmaşık sayısı için hemen her yerde
$$ 0 \le \mathbb{E}[\lvert f - s g \rvert^2 \mid \mathcal{Y}] = a - 2 \operatorname{Re}(\overline{s} c) + \lvert s \rvert^2 b . $$
Gerçek ve sanal kısımları rasyonel olan bütün $s$'ler için sıfır ölçülü bir tek küme yeter. Sağ taraf $s$'ye göre süreklidir, dolayısıyla sıfır ölçülü bu kümenin dışında bütün $s \in \mathbb{C}$ için en az $0$'dır. Böyle bir nokta alın. $b > 0$ ise $s = \frac cb$ koyun. Bu, $a - \frac{\lvert c \rvert^2}{b} \ge 0$ verir. $b = 0$ ise bütün $s$'ler için $2 \operatorname{Re}(\overline{s} c) \le a$'dır, dolayısıyla $c = 0$'dır.
:::

Sayılarda olduğu gibi, buradan $f \mapsto \mathbb{E}[\lvert f \rvert^2 \mid \mathcal{Y}]^{1/2}$ için üçgen eşitsizliği çıkar.

Aynı lifin iki noktasının bir fonksiyonu, her lif üzerinde bir matris gibi etki eder.

::: definition def:edc-convolution (Bir çarpan üzerinde evrişim)
$H$, $X \times X$ üzerinde sınırlı ölçülebilir bir fonksiyon ve $f \in L^2(\mu)$ olsun. O zaman
$$ (H * f)(x) = \int H(x, x') \, f(x') \, d\mu_x(x') . $$ {#eq:edc-convolution}
:::

$H$'nin yalnızca $X \times_Y X$ üzerindeki değerleri önemlidir. $H = 1$ için $\mathbb{E}[f \mid \mathcal{Y}]$ elde ederiz. @ex:edc-skew örneğindeki dönüşümün birinci koordinatı üzerinde ve $H = e^{2\pi i(y - y')}$ için $H * f$ fonksiyonu $e^{2\pi i y} \int_0^1 f(x, t) \, e^{-2\pi i t} \, dt$'dir; bu, her çember üzerinde bir Fourier serisinin bir terimidir.

::: proposition prop:edc-convolution (Evrişim için kurallar)
$\lVert H \rVert_\infty$, $H$'nin $L^\infty(\lambda)$ içindeki normu olsun.

1. $H * f$ hemen her yerde tanımlı ve ölçülebilirdir ve $\lvert H * f \rvert^2 \le \lVert H \rVert_\infty^2 \, \mathbb{E}[\lvert f \rvert^2 \mid \mathcal{Y}]$'dir. $H$'nin $\lambda$ için sıfır ölçülü bir küme üzerinde ve $f$'nin $\mu$ için sıfır ölçülü bir küme üzerinde değiştirilmesi, $H * f$'yi yalnızca sıfır ölçülü bir küme üzerinde değiştirir.
2. Her sınırlı $\mathcal{Y}$-ölçülebilir $h$ için hemen her yerde $H * (hf) = h \, (H * f)$'dir.
3. $T$ ve $S$ tersinir ise hemen her yerde $U(H * f) = \big( H \circ (T \times T) \big) * (Uf)$'dir.
:::

::: proof
*1. madde.* Hemen hemen her $x$ için $f \in L^2(\mu_x)$'tir. $\lambda$ için hemen her yerde $H = 0$ ise @prop:edc-relative gereğince $\int \int \lvert H(x, x') \rvert \, d\mu_x(x') \, d\mu(x) = 0$'dır. Demek ki hemen hemen her $x$ için, $\mu_x$'e göre hemen hemen her $x'$ için $H(x, x') = 0$'dır ve $H * f = 0$'dır. $f$ için @lem:edc-constant lemmasının 1. maddesini kullanın. Demek ki her yerde $\lvert H \rvert \le \lVert H \rVert_\infty$ olduğunu varsayabiliriz. Sınırı, $L^2(\mu_x)$ içindeki Cauchy-Schwarz eşitsizliği verir. $H = 1_{A \times B}$ ve sınırlı $f$ için fonksiyon $1_A(x) \int_B f \, d\mu_x$'tir ve bu ölçülebilirdir. π-λ teoremi ve düzgün limitler bütün sınırlı $H$'leri verir. Genel bir $f$, $L^1(\mu_x)$ içinde baskın yakınsaklıkla, sınırlı $f 1_{\{\lvert f \rvert \le n\}}$ fonksiyonlarının bir limitidir.

*2. madde.* @lem:edc-constant gereğince hemen hemen her $x$ için, $\mu_x$'e göre hemen hemen her $x'$ için $h(x') = h(x)$'tir.

*3. madde.* @thm:edc-disintegration gereğince hemen hemen her $x$ için $\mu_{Tx} = T_*\mu_x$'tir. Demek ki $(H * f)(Tx) = \int H(Tx, Tx') \, f(Tx') \, d\mu_x(x')$'dür.
:::

Son iki sonuç, $T \times T$ altında değişmez olan bir $H$ çekirdeği hakkındadır.

::: lemma lem:edc-kernel-detects (Bir çekirdek bir fonksiyon bulur)
$T$ ve $S$ tersinir, $T$ ergodik olsun. $H$ sınırlı olsun, $\lambda$ için hemen her yerde $H \circ (T \times T) = H$ olsun ve $H$'nin, hemen her yerde bir sabite eşit olan bir fonksiyon olmadığını varsayın. O zaman bir sınırlı $g$ için $F = H * g - \mathbb{E}[H * g \mid \mathcal{Y}] \ne 0$'dır. Üstelik, hemen her yerde $H' \circ (T \times T) = H'$ olan bir sınırlı $H'$ için $F = H' * g$'dir.
:::

::: proof
$k(x') = \int H(z, x') \, d\mu_{x'}(z)$ olsun. Hemen hemen her $x$ için, $\mu_x$'e göre hemen hemen her $z$ için $\mu_z = \mu_x$'tir (@lem:edc-constant). Demek ki Fubini teoremi gereğince
$$ \mathbb{E}[H * g \mid \mathcal{Y}](x) = \int \int H(z, x') \, g(x') \, d\mu_x(x') \, d\mu_x(z) = \int k(x') \, g(x') \, d\mu_x(x') . $$
Demek ki $H'(x, x') = H(x, x') - k(x')$ ile $F = H' * g$'dir ve hemen her yerde $\lvert H' \rvert \le 2 \lVert H \rVert_\infty$'dur. Hemen hemen her $x'$ için @thm:edc-disintegration teoreminin 4. maddesi ve $H$'nin değişmezliği şunu verir:
$$ k(Tx') = \int H(Tz, Tx') \, d\mu_{x'}(z) = \int H(z, x') \, d\mu_{x'}(z) = k(x') . $$
Demek ki $H'$ de değişmezdir. $T$ ergodik olduğundan $k$ hemen her yerde sabittir.

Bütün sınırlı $g$'ler için $H' * g = 0$ olduğunu varsayın. $g$ olarak, $X$'i içeren bir $K$ kompakt metrik uzayı için $C(K)$ içinde yoğun olan sayılabilir bir sürekli fonksiyonlar kümesinin elemanlarını alın. O zaman hemen hemen her $x$ için, bütün bu $g$'ler için $\int H'(x, x') g(x') \, d\mu_x(x') = 0$'dır, dolayısıyla $\mu_x$'e göre hemen hemen her $x'$ için $H'(x, x') = 0$'dır. @prop:edc-relative gereğince $\lambda$ için hemen her yerde $H = k(x')$'dür. Bu bir sabittir; varsayımla çelişir.
:::

Değişmezlik olmadan lemma yanlıştır. $H(x, x') = k(x')$ için $H * g = \mathbb{E}[k g \mid \mathcal{Y}]$ fonksiyonu her $g$ için çarpana aittir.

::: lemma lem:edc-kernel-compact (Yörünge her lif üzerinde hemen hemen sonludur)
$T$ ve $S$ tersinir olsun, $H$ sınırlı olsun ve $\lambda$ için hemen her yerde $H \circ (T \times T) = H$ olsun, $g$ sınırlı, $F = H * g$ ve $0 < \varepsilon < 1$ olsun.

1. $\mu(B) > 1 - \varepsilon$ olan öyle bir $B \in \mathcal{Y}$ kümesi ve öyle sınırlı $g_1, \dots, g_r$ fonksiyonları vardır ki hemen hemen her $x \in B$ için
$$ \min_{j \le r} \lVert U^n F - g_j \rVert_{L^2(\mu_x)} < \varepsilon \qquad \text{her tam sayı için: } n \in \mathbb{Z} . $$ {#eq:edc-net}
2. $T$ ergodik ise @eq:edc-net eşitsizliğinin hemen hemen her $x \in X$ için geçerli olduğu böyle fonksiyonlar vardır.
:::

::: proof
*1. madde.* $c > 0$ ile $\lvert g \rvert \le c$ olsun. Sınırlı $a_i, b_i$ ile $K(x, x') = \sum_{i \le s} a_i(x) \, b_i(x')$ sonlu toplamları $L^2(\lambda)$ içinde yoğundur. $\int \lvert H - K \rvert^2 \, d\lambda < \frac{\varepsilon^3}{4c^2}$ olan birini seçin. $q(x) = \int \int \lvert H - K \rvert^2 \, d\mu_x \, d\mu_x$ ve $B = \{ q \le \frac{\varepsilon^2}{4c^2} \}$ olsun. $q$ fonksiyonu $\mathcal{Y}$-ölçülebilirdir ve $\int q \, d\mu = \int \lvert H - K \rvert^2 \, d\lambda$'dır. Demek ki Markov eşitsizliği gereğince $\mu(B) > 1 - \varepsilon$'dur.

@prop:edc-convolution önermesinin 3. maddesi gereğince $U^n F = H * (U^n g)$'dir. $x \in B$ ve $\lvert f \rvert \le c$ için Cauchy-Schwarz eşitsizliği $\lVert (H - K) * f \rVert_{L^2(\mu_x)}^2 \le c^2 q(x) \le \frac{\varepsilon^2}4$ verir. Demek ki hemen hemen her $x \in B$ ve bütün $n$'ler için $U^n F$ fonksiyonunun $K * (U^n g) = \sum_i a_i \, \mathbb{E}[b_i \, U^n g \mid \mathcal{Y}]$'ye uzaklığı en çok $\frac\varepsilon2$'dir. Katsayılar $\mu_x$ için sabittir ve yalnızca $c$'ye ve $b_i$'lere bağlı bir sınırları vardır. Demek ki katsayıların vektörü $\mathbb{C}^s$'nin sınırlı bir kümesindedir. Bu kümenin sonlu bir $v^{(1)}, \dots, v^{(r)}$ ağı vardır ve bu ağ o kadar ince alınabilir ki $g_j = \sum_i v^{(j)}_i a_i$ iddia edilen özelliği taşır.

*2. madde.* Hemen hemen her $x$ için, ergodiklik gereğince, $T^{m(x)} x \in B$ olan en küçük bir $m(x) \ge 0$ vardır. Sıfır ölçülü kümeler farkıyla $m$, $\mathcal{Y}$-ölçülebilirdir, dolayısıyla hemen hemen her $\mu_x$ için sabittir. $g_j$'nin yerine $g'_j(x) = g_j(T^{m(x)} x)$ koyun. $m = m(x)$ ile @eq:edc-fiber-norm, $\lVert U^n F - g'_j \rVert_{L^2(\mu_x)} = \lVert U^{n - m} F - g_j \rVert_{L^2(\mu_{T^m x})}$ verir ve bir $j$ için bu $\varepsilon$'dan küçüktür.
:::

::: check chk:edc-module
1. $\mathcal{Y} = \{\emptyset, X\}$ olsun. @eq:edc-cs ve @eq:edc-convolution ne söyler?
2. $\mathcal{Y} = \mathcal{B}$ olsun. $H * f$ nedir?
3. $H = e^{2\pi i (y - y')}$ olsun ve @ex:edc-skew örneğindeki $(x, y) \mapsto (x + \alpha, y + x)$ dönüşümünü alın. $H$'nin değişmez olduğunu gösterin ve $H * g = e^{2\pi i y}$ olan bir $g$ bulun.
:::
