---
title: "Çözümler"
source: content/G6-riemann-surfaces/09-uniformization/solutions.md
source_hash: "a9843098"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:unfm-models
1. $z \mapsto e^z$ şeridi $H$ üzerine gönderir. Demek ki $z \mapsto \frac{e^z - i}{e^z + i}$ böyle bir dönüşümdür.
2. Holomorf bir $\mathbb{C} \setminus \{ 0 \} \to \mathbb{D}$ dönüşümü sınırlıdır, dolayısıyla $0$'da kaldırılabilir bir tekil noktası vardır ve sınırlı bir tam fonksiyona genişler. Demek ki sabittir.
3. $z + 1$'in sabit noktası yoktur. $- 1/z$ dönüşümü tam olarak $z^2 = -1$ olan noktaları sabit bırakır ve bunlardan yalnızca $i$, $H$'dedir.
:::

::: answer chk:unfm-subharmonic
1. $|z|^2$'nin merkezi $a$ ve yarıçapı $s$ olan çember üzerindeki ortalaması $|a|^2 + s^2 \geq |a|^2$'dir. $|z| = \rho$ üzerinde $u = \rho^2$'dir, dolayısıyla $u_B = \rho^2$'dir.
2. Ortalama değer özelliği gereğince $|f(p)|$, $f$'nin küçük bir çember üzerindeki ortalamasının modülüdür; bu da en çok $|f|$'nin ortalaması kadardır. Bu, yerel testtir.
3. $W'$'nin bir sınır noktasını verir. $W = X$, $u = 1$ ve $h = 0$ ile kompakt bir $X$ üzerinde $\partial W = \varnothing$ üzerindeki koşul sağlanır, ama $u \leq h$ yanlıştır.
:::

::: answer chk:unfm-perron
1. $5$ sabiti, çünkü $\mathcal{F}$'dedir.
2. Evet, @prop:unfm-max-subharmonic ve @prop:unfm-poisson-modification gereğince. Bütün sabitleri içerir, dolayısıyla zarf $\infty$'dur.
3. $\omega_\Omega = \frac{\log(\rho/|z|)}{\log(\rho/r)}$'dir. $\rho \to \infty$ iken $1$'e yakınsar.
:::

::: answer chk:unfm-green
1. $\log \left| \frac{z + i}{z - i} \right|$; $z \mapsto \frac{z - i}{z + i}$'den ve $\mathbb{D}$ üzerindeki $- \log |w|$'den.
2. $|b - a| = |a - b|$ ve, iki sayı birbirinin eşleniği olduğundan, $|1 - \bar{a} b| = |1 - \bar{b} a|$'dır.
3. $z$ fonksiyonu $X$ üzerinde sınırlı ve holomorftur ve sabit değildir. @lem:unfm-liouville gereğince $X$'in küçük kesme fonksiyonları yoktur. Demek ki @thm:unfm-green, Green fonksiyonunu verir.
:::

::: answer chk:unfm-theorem
1. $f_p$'nin $q$ yakınında birebir olduğu, iddianın bir parçasıdır. Kestirim, herhangi bir $m \geq 1$ mertebeli bir sıfır için işler, çünkü $q$ yakınında $- m \log |z| \geq - \log |z|$'dir.
2. @prop:unfm-green-disc ve $f$ biholomorf dönüşümü gereğince $G_p = - \log |f|$'dir.
3. @prop:unfm-dipole önermesinin 1. maddesi. Kapalı $\sigma - d(\frac{\chi}{z})$ formu $dS$ değildir. Öyle olsaydı tek bir basit kutbu olan bir fonksiyon bulunurdu. Bu, simitten $\mathbb{P}^1$'e giden, derecesi $1$ olan bir dönüşüm, yani biholomorf bir dönüşüm olurdu.
:::

::: answer chk:unfm-quotients
1. Her iki durumda $\mathbb{D}$. İki grup da birden çok üreteç üzerinde serbesttir, dolayısıyla değişmeli değildir. Hiperbolik olmayan yüzeylerin grupları değişmelidir.
2. Grup değişmelidir. @prop:unfm-list gereğince ortaya çıkan değişmeli gruplar $1$, $\mathbb{Z}$ ve $\mathbb{Z}^2$'dir.
3. $\log \lambda = \frac{2 \pi^2}{\log 2} \approx 28.48$'dir, dolayısıyla $\lambda = e^{2 \pi^2/\log 2}$'dir.
:::

::: answer chk:unfm-metrics
1. Metrik $2 m_{\mathbb{D}}$'dir. Sabit bir $c$ çarpanı $\Delta \log \lambda$'yı değiştirmez ve $K$'yi $c^2$'ye böler. Demek ki $K = - \frac{1}{4}$'tür.
2. $\cosh d = 1 + \frac{2}{2 \cdot 1 \cdot 2} = \frac{3}{2}$'dir, dolayısıyla $d \approx 0.9624$'tür.
3. $e^f$ fonksiyonu $0$ değerini almaz; $e^g \neq 0$ olduğundan $1$ değerini de almaz. @thm:unfm-picard gereğince sabittir. Demek ki sürekli $f$ fonksiyonunun değerleri ayrık bir $c + 2 \pi i \mathbb{Z}$ kümesindedir ve $f$ sabittir. Aynısı $g$ için de geçerlidir.
:::

## Alıştırmalar

::: solution exr:unfm-automorphisms
1. $g(z) = az + b$ olsun. O zaman $g(T(z)) = az + a + b$ ve $T(g(z)) = az + b + 1$'dir. Demek ki $a = 1$'dir ve $g$ bir ötelemedir.
2. Burada $\Gamma$, $z \mapsto z + n$ dönüşümlerinden oluşur. Her otomorfizmanın $g \Gamma g^{-1} = \Gamma$ olan bir $g(z) = az + b$ yükseltmesi vardır. $g T g^{-1}$ dönüşümü $z \mapsto z + a$'dır, dolayısıyla $a \mathbb{Z} = \mathbb{Z}$ ve $a = \pm 1$'dir. $w = e^{2 \pi i z}$ ve $c = e^{2 \pi i b}$ ile otomorfizmalar, $c \neq 0$ olmak üzere $w \mapsto cw$ ve $w \mapsto c/w$'dir. Bunların hepsi otomorfizmadır.
:::

::: solution exr:unfm-green-examples
1. $G_a(0) = - \log |a|$'dır. $G_a = t$ eğrisi, $|w| = e^{-t}$ çemberinin $\varphi(z) = \frac{z - a}{1 - \bar{a} z}$ Möbius dönüşümü altındaki ters görüntüsüdür. Ters görüntü bir çember ya da bir doğrudur ve $\mathbb{D}$'dedir, dolayısıyla bir çemberdir.
2. $\sqrt{z}$, gerçek kısmı pozitif olan kök olsun. Bölgeyi sağ yarı düzlem üzerine ve $1$'i $1$'e gönderir. Sonra $s \mapsto \frac{s - 1}{s + 1}$, yarı düzlemi $\mathbb{D}$ üzerine ve $1$'i $0$'a gönderir. Demek ki $G_1(z) = \log \left| \frac{\sqrt{z} + 1}{\sqrt{z} - 1} \right|$'dir.
:::

::: solution exr:unfm-curvature-examples
1. $\log \lambda = a \log |z|$ harmoniktir, dolayısıyla $K = 0$'dır.
2. $\Delta |z|^2 = 4$ ve $\lambda^2 = e^{2 |z|^2}$'dir, dolayısıyla $K = - 4 e^{- 2 |z|^2}$'dir.
3. $\log \lambda = - \log \cos x$'in ikinci türevi $\frac{1}{\cos^2 x} = \lambda^2$'dir, dolayısıyla $K = -1$'dir. Metrik, $m_H$'nin $z \mapsto i e^{iz}$ ile geri çekilmesidir.
:::

::: solution exr:unfm-classify
1. $\mathbb{D}$. $\mathbb{C}$ ya da $\mathbb{P}^1$ yüzeyi örtseydi $\pi$ sınırlı, dolayısıyla sabit olurdu.
2. $\mathbb{D}$. Yüzey kompakt değildir, dolayısıyla $\mathbb{P}^1$ ile örtme olanaksızdır. Bir $\pi \colon \mathbb{C} \to \mathbb{C} \setminus \mathbb{Z}$ örtü dönüşümü, $0$'ı ve $1$'i almayan, sabit olmayan bir tam fonksiyon olurdu; bu, @thm:unfm-picard ile çelişir.
3. $\mathbb{D}$. @prop:brc-plane-curve-genus gereğince cins $3$'tür.
4. $\mathbb{C}$. Eğri, $x$ koordinatıyla $\mathbb{C} \setminus \{ 0 \}$'a biholomorftur.
:::

::: solution exr:unfm-plane-not-disc
1. Biholomorf bir dönüşüm Green fonksiyonlarını Green fonksiyonlarına taşır. @prop:unfm-green-disc gereğince diskin Green fonksiyonları vardır, @prop:unfm-compact-no-green ve @thm:unfm-green gereğince $\mathbb{C}$'nin yoktur.
2. @prop:unfm-models gereğince $\mathbb{C}$'nin sabit noktası olmayan otomorfizmaları ötelemelerdir ve bunlar değişmelidir. $H \cong \mathbb{D}$ üzerinde $z + 1$ ve $2z$ dönüşümlerinin sabit noktası yoktur, ama $2(z + 1) \neq 2z + 1$'dir.
3. $\lambda \, |dz|$ böyle bir metrik olsun. Ötelemeler izometridir, dolayısıyla $\lambda$ sabittir. $z \mapsto 2z$ dönüşümü $\lambda$'yı $2 \lambda$'ya çevirir. Demek ki $\lambda = 0$'dır, buna ise izin verilmez. Diskin bu özelliği olan $m_{\mathbb{D}}$ metriği vardır.
:::

::: solution exr:unfm-smooth-subharmonic
1. $B = \{ |z| \leq \rho \}$ ve $B$ üzerinde $v = u - u_B + \varepsilon |z|^2$ olsun. $\operatorname{int} B$'de $\Delta v \geq 4 \varepsilon > 0$'dır. $\operatorname{int} B$'deki bir maksimumda iki ikinci türev de en çok $0$ olurdu. Demek ki maksimum, $v = \varepsilon \rho^2$ olan $\partial B$ üzerindedir. Demek ki $B$ üzerinde $u - u_B \leq \varepsilon \rho^2$'dir. $\varepsilon \to 0$ olsun.
2. Gerçek bir fonksiyon için $\Delta = 4 \, \partial_z \partial_{\bar{z}}$'dir. Önce $\partial_{\bar{z}} \log(1 + f \bar{f}) = \frac{f \overline{f'}}{1 + f \bar{f}}$'dir. Sonra
$$ \Delta \log(1 + |f|^2) = 4 \, \frac{f' \overline{f'} (1 + f \bar{f}) - f \overline{f'} f' \bar{f}}{(1 + f \bar{f})^2} = \frac{4 |f'|^2}{(1 + |f|^2)^2} . $$
3. Madde 1 ve 2 gereğince $\log(1 + |f|^2)$ alt harmoniktir. Kompakt bir yüzey üzerinde sabittir. Demek ki Laplasyeni $0$'dır ve her haritada $f' = 0$'dır.
:::

::: solution exr:unfm-no-green
1. $h$, $X \setminus \{ p \}$ üzerinde $p$'de logaritmik kutbu olan pozitif bir harmonik fonksiyon olsun. O zaman $p$'de $h \to \infty$ olur. $p$'nin çevresindeki küçük bir açık diskin dışında küme kompakttır, dolayısıyla $h$'nin $X \setminus \{ p \}$ üzerinde bir minimumu vardır. @prop:unfm-maximum gereğince $h$ sabittir; bu bir çelişkidir.
2. $h$, $\mathbb{C} \setminus \{ 0 \}$ üzerinde $0$'da logaritmik kutbu olan pozitif bir harmonik fonksiyon olsun. $h$'nin $|z| < R$'ye kısıtlaması pozitiftir. $z/R$ için @prop:unfm-green-disc gereğince $|z| < R$ diskinin Green fonksiyonu $\log(R/|z|)$'dir. Bu, böyle fonksiyonların en küçüğüdür, dolayısıyla her $R > |z|$ için $h(z) \geq \log(R/|z|)$'dir. O zaman $h(z) = \infty$'dur; bu bir çelişkidir. Aynı akıl yürütme öteki her kutup için de işler.
:::

::: solution exr:unfm-flat-cylinder
1. $w = e^z$ ile $|dw| = |w| \, |dz|$'dir. Demek ki $m = \frac{|dw|}{|w|}$'dir.
2. Uzunluk her $r$ için $\frac{2 \pi r}{r} = 2 \pi$'dir. Alan $\int_1^R \frac{2 \pi t \, dt}{t^2} = 2 \pi \log R$'dir. Bu metrikle $X$, çevresi $2 \pi$ olan sonsuz bir silindirdir.
3. Şimdi $|dw| = 2 \pi |w| \, |dz|$ ve $m = \frac{|dw|}{2 \pi |w|}$'dir. Demek ki metrik, örtü dönüşümünün seçimine bağlıdır ve yalnızca hiperbolik bir yüzeyin bu yolla belirlenen bir metriği vardır.
:::

::: solution exr:unfm-constant-maps
1. $\pi \colon M \to X$ bir modelle örtme olsun. Holomorf bir $f \colon \mathbb{P}^1 \to X$ dönüşümünün, @lem:unfm-cover gereğince holomorf olan bir $\tilde{f} \colon \mathbb{P}^1 \to M$ yükseltmesi vardır. $f$ sabit değilse $\tilde{f}$ de sabit değildir, dolayısıyla @prop:rsurf-onto gereğince $M$ kompakttır. O zaman $M = \mathbb{P}^1$'dir ve @prop:unfm-list gereğince $X \cong \mathbb{P}^1$'dir.
2. Dönüşümü $\mathbb{C} \to \mathbb{C}/\Lambda$ ile bileştirin. Yüzey $\mathbb{D}$ tarafından örtülür, dolayısıyla bileşkenin holomorf bir $\mathbb{C} \to \mathbb{D}$ yükseltmesi vardır ve bu sabittir.
:::

::: solution exr:unfm-hyperbolic-maps
1. $\pi_X$ ve $\pi_Y$, $\mathbb{D}$ ile örtmeler olsun. $f \circ \pi_X$ dönüşümünün, $\pi_Y \circ F = f \circ \pi_X$ olan holomorf bir $F \colon \mathbb{D} \to \mathbb{D}$ yükseltmesi vardır. $\tilde{\gamma}$, $\gamma$'nın $\mathbb{D}$'ye bir yükseltmesi olsun. Örtü dönüşümleri uzunlukları korur. Demek ki $\gamma$'nın uzunluğu $\tilde{\gamma}$'nınkidir, $f \circ \gamma = \pi_Y \circ F \circ \tilde{\gamma}$'nın uzunluğu ise $F \circ \tilde{\gamma}$'nınkidir. Bu, @prop:unfm-hyperbolic-metric gereğince en çok $\tilde{\gamma}$'nın uzunluğu kadardır.
2. @ex:unfm-rings gereğince örtü dönüşümü $H$ üzerinde $w = e^{2 \pi i z}$'dir. $y = \operatorname{Im} z$ ile $|w| = e^{-2 \pi y}$'dir, dolayısıyla $\log(1/|w|) = 2 \pi y$ ve $|dw| = 2 \pi |w| \, |dz|$'dir. Demek ki verilen metrik $\frac{|dz|}{y} = m_H$'ye geri çekilir.
3. Uzunluk $\frac{2 \pi r}{r \log(1/r)} = \frac{2 \pi}{\log(1/r)}$'dir ve $0$'a yakınsar.
:::

::: solution exr:unfm-prove-perron
1. $v_n(x_0) \to s(x_0)$ olan $v_n \in \mathcal{F}$'yi ve $w_n = (\max(v_1, \dots, v_n))_B$'yi alın. Bir Perron ailesinin iki özelliği gereğince $w_n \in \mathcal{F}$'dir, dolayısıyla $w_n \leq s$'dir. Maksimumlar $n$ ile artar; @prop:unfm-poisson-modification gereğince $w_n$ fonksiyonları da artar. $v_n(x_0) \leq w_n(x_0) \leq s(x_0)$ olduğundan $x_0$'daki limit $s(x_0)$'dır.
2. $w(x_0) < \infty$ olduğundan Harnack ilkesi gereğince $w$ harmoniktir. $x_1 \in \operatorname{int} B$ ve $v_n'(x_1) \to s(x_1)$ olan $v_n' \in \mathcal{F}$ olsun. $w_n' = (\max(v_1, \dots, v_n, v_1', \dots, v_n'))_B$ koyun. Bu, $w \leq w' \leq s$ ve $w'(x_1) = s(x_1)$ olan bir $w'$ fonksiyonuna artarak yakınsar. $w'(x_0) \leq s(x_0) < \infty$ olduğundan $w'$ harmoniktir. $w' - w \geq 0$ harmonik fonksiyonu $x_0$'da $0$'dır, dolayısıyla @prop:unfm-maximum gereğince $0$'dır. Demek ki $w(x_1) = s(x_1)$'dir.
3. $\operatorname{int} B$'nin bir noktası için $s(x_0) < \infty$ ise madde 2 gereğince $s$, $\operatorname{int} B$ üzerinde harmoniktir. Aksi hâlde $\operatorname{int} B$ üzerinde $s = \infty$'dur. Demek ki $\{ s < \infty \}$ ve $\{ s = \infty \}$'un ikisi de açıktır. $W$ bağlantılı olduğundan bunlardan biri $W$'dir.
:::

::: solution exr:unfm-prove-uniformization
1. Her noktanın yakınında $|F| = e^{-G_p}$ olan bir $F$ holomorf fonksiyonu vardır: $p$'nin dışında, bir disk üzerindeki bir eşlenik fonksiyonla $e^{- (G_p + i G_p^*)}$'ı, $p$ yakınında ise $k = G_p + \log |z|$ ile $z e^{- (k + i k^*)}$'ı alın. Bağlantılı bir küme üzerinde böyle iki fonksiyon, birbirinden yalnızca modülü $1$ olan sabit bir çarpanla ayrılır. Demek ki bu fonksiyonların filizleri $X$'in bir örtü uzayını oluşturur. $X$ basit bağlantılı olduğundan bu uzayın bir kesiti vardır. Kesit $f_p$'yi verir. $G_p > 0$ olduğundan $|f_p| < 1$'dir.
2. $a = f_p(q)$, $F = \frac{f_p - a}{1 - \bar{a} f_p}$, $h = - \log |F|$ ve $Z$, $F$'nin sıfır kümesi olsun. $v \in \mathcal{F}_q$ ve $\varepsilon > 0$ olsun. O zaman $v - (1 + \varepsilon) h$, sıfırın mertebesi $m \geq 1$ ne olursa olsun $q$'da ve $Z$'nin öteki noktalarında $- \infty$'a ıraksar. Bir kompakt kümenin dışında negatiftir. Karşılaştırma ilkesi gereğince en çok $0$'dır. Demek ki $G_q \leq h$'dir. $p$'de bu, $G_q(p) \leq - \log |a| = G_p(q)$ der. Eşitliği elde etmek için $p$ ile $q$'nun yerini değiştirin.
3. $X \setminus Z$ üzerindeki $h - G_q \geq 0$ harmonik fonksiyonu $p$'de $0$'dır, dolayısıyla $0$'dır. Demek ki $h$, $q$'nun dışında sonludur ve $Z = \{ q \}$'dur. Yani $f_p$, $a$ değerini yalnızca $q$'da alır. Bu, her $q \neq p$ için geçerlidir ve $0$ değeri yalnızca $p$'de alınır. Demek ki $f_p$ birebirdir ve $X$, $f_p(X) \subseteq \mathbb{D}$'ye biholomorftur. Bu, $\mathbb{C}$'den farklı, basit bağlantılı bir bölgedir. @thm:rmt-riemann-mapping gereğince $\mathbb{D}$'ye biholomorftur.
:::

::: solution exr:unfm-prove-picard
1. $f$, $a \neq b$ değerlerini almasın. O zaman $\frac{f - a}{b - a}$, bir $\mathbb{C} \to \mathbb{C} \setminus \{ 0, 1 \}$ dönüşümüdür. Bu yüzeyin grubu değişmeli değildir, dolayısıyla yüzey $\mathbb{D}$ tarafından örtülür. Örtü dönüşümü yerel olarak biholomorf olduğundan $\mathbb{C} \to \mathbb{D}$ yükseltmesi holomorftur ve Liouville teoremi gereğince sabittir. Demek ki $f$ sabittir.
2. $f$'nin bir sabit noktası $f \circ f$'nin de sabit noktasıdır, dolayısıyla $f$'nin sabit noktası yoktur ve $h$ tam fonksiyondur. $0$'ı almaz; $1$'i de almaz, çünkü $f(f(z)) = f(z)$, $f(z)$'yi $f$'nin bir sabit noktası yapardı. Demek ki $h$ bir $c \neq 0, 1$ sabitidir ve
$$ f(f(z)) - z = c \, (f(z) - z) . $$
Türev $f'(z) \, (f'(f(z)) - c) = 1 - c \neq 0$ verir. Demek ki $f'$'nün sıfırı yoktur ve $f'(f(z))$ hiçbir zaman $c$ olmaz. $f' \circ f$ tam fonksiyonu $0$'ı ve $c$'yi almaz, dolayısıyla sabittir. $f$ fonksiyonu sabit değildir, çünkü bir sabitin bir sabit noktası vardır. Demek ki $f(\mathbb{C})$ açıktır ve $f'$ onun üzerinde, dolayısıyla her yerde sabittir. Demek ki $f(z) = a z + b$'dir. Sabit nokta olmadığından $a = 1$ ve $b \neq 0$'dır.
:::

::: solution exr:unfm-curvature-comparison
1. $|z| < r$ üzerindeki $\lambda_r \, |dz|$ metriği, $m_{\mathbb{D}}$'nin $z \mapsto z/r$ ile geri çekilmesidir, dolayısıyla eğriliği $-1$'dir. $|z| \leq r$ üzerinde $\lambda$ fonksiyonu sınırlıdır ve $|z| \to r$ iken $\lambda_r \to \infty$ olur. Demek ki $\lambda/\lambda_r$'nin bir $z_0$ noktasında bir maksimumu vardır. Orada
$$ 0 \geq \Delta \log \lambda - \Delta \log \lambda_r = - K \lambda^2 - \lambda_r^2 \geq \lambda^2 - \lambda_r^2 . $$
Demek ki $z_0$'da, dolayısıyla $|z| < r$ üzerinde $\lambda \leq \lambda_r$'dir. $r \to 1$ olsun.
2. $m_1 = \lambda_1 \, |dz|$ ve $m_2 = \lambda_2 \, |dz|$ böyle iki metrik olsun. @eq:unfm-metric-change gereğince $\lambda_1/\lambda_2$ oranı $X$ üzerinde bir fonksiyondur. Maksimumunda $0 \geq \Delta \log \lambda_1 - \Delta \log \lambda_2 = \lambda_1^2 - \lambda_2^2$'dir. Demek ki orada, dolayısıyla $X$ üzerinde $\lambda_1 \leq \lambda_2$'dir. $\lambda_1 = \lambda_2$ elde etmek için metriklerin yerini değiştirin.
:::

::: solution exr:unfm-exhaustion
1. Green fonksiyonu olan bir yüzey olarak $\Omega_n$ için @thm:unfm-uniformization gereğince biholomorf bir $g_n \colon \Omega_n \to \mathbb{D}$ vardır. $\mathbb{D}$'nin bir otomorfizmasından sonra $g_n(p) = 0$'dır. $c$, onun $p$'de $z$ haritasındaki türevi olsun. $g_n$ birebir olduğundan $c \neq 0$'dır. $f_n = g_n/c$ ve $R_n = 1/|c|$ koyun. $|w| < R_n$'den $|w| < R_{n + 1}$'e giden $F = f_{n + 1} \circ f_n^{-1}$ dönüşümü için $F(0) = 0$ ve $F'(0) = 1$'dir. $F(R_n \zeta)/R_{n + 1}$ için Schwarz lemması gereğince $R_n/R_{n + 1} \leq 1$ elde ederiz.
2. $m$'yi sabit tutalım. $n \geq m$ için $|\zeta| < R_m$ üzerindeki $F_n = f_n \circ f_m^{-1}$ dönüşümü, $R = R_m$ ile koşulları sağlar. Demek ki bu dönüşümler, her $|\zeta| \leq \rho < R_m$ diski üzerinde ortak bir sayıyla sınırlıdır. @thm:rmt-montel gereğince bir alt dizi kompakt kümeler üzerinde düzgün yakınsar; $\Omega_m$ üzerindeki $f_n$'lerin dizisi de öyle. Bunu $m = 1, 2, \dots$ için, her seferinde bir öncekinin bir alt dizisiyle yapın ve köşegen dizisini alın. Bu dizi her $\Omega_m$'nin kompakt alt kümeleri üzerinde düzgün yakınsar ve $X$'in her kompakt alt kümesi bir $\Omega_m$'nin içindedir. $f$ limitinin $p$'deki türevi $1$'dir, dolayısıyla $f$ hiçbir $\Omega_m$ üzerinde sabit değildir. @cor:argp-univalent-limits gereğince her $\Omega_m$ üzerinde birebirdir, dolayısıyla $X$ üzerinde birebirdir.
3. $X$'teki kapalı bir yol kompakt bir kümedir, dolayısıyla bir $\Omega_m$'nin içindedir ve orada büzülebilir. Demek ki $X$ basit bağlantılıdır ve basit bağlantılı $f(X) \subseteq \mathbb{C}$ bölgesine biholomorftur. Bu, $\mathbb{C}$'dir ya da @thm:rmt-riemann-mapping gereğince $\mathbb{D}$'ye biholomorftur.
:::

::: solution exr:unfm-algebraic-functions
1. $\pi \colon M \to X$ ve $\Gamma$, @thm:unfm-quotients teoremindeki gibi olsun. $x(t)$ ve $y(t)$, $X$ üzerindeki $x$ ve $y$ meromorf fonksiyonlarının $\pi$ ile bileşkeleri olsun. $F = 0$'ı sağlarlar ve $g \in \Gamma$ için $\pi \circ g = \pi$ olduğundan değişmezdirler.
2. Cins $0$ ise $M = X = \mathbb{P}^1$'dir, dolayısıyla $x(t)$ ve $y(t)$ rasyonel fonksiyonlardır (@prop:rsurf-sphere-functions). Cins $1$ ise $M = \mathbb{C}$ ve $\Gamma$ bir kafestir, dolayısıyla bunlar eliptik fonksiyonlardır.
3. $x(t)$'nin sabit olmadığını varsayalım. $\mathbb{C}$'de yığılma noktası olmayan bir $E$ kümesinin dışındaki $t$'ler için $(x(t), y(t))$, @thm:brc-algebraic-function teoreminin, $x$'in yerel koordinat olduğu $X_0 \subset X$ açık kümesinin bir noktasıdır. Bu, bir $\varphi \colon \mathbb{C} \setminus E \to X$ dönüşümü verir. Orada $x \circ \varphi = x(t)$ holomorf olduğundan $\varphi$ holomorftur. $t_0 \in E$ olsun. $t \to t_0$ iken $x(t)$ bir $x_0 \in \mathbb{P}^1$ noktasına yakınsar. $x_0$'ın çevresindeki küçük bir diskin $X$'teki ters görüntüsü, ayrık koordinat disklerinin sonlu bir birleşimidir. Demek ki $\varphi$, $t_0$'ın çevresindeki delinmiş bir diski bunlardan birinin içine gönderir. Bu diskin koordinatında $\varphi$ sınırlıdır, dolayısıyla $t_0$'daki tekillik kaldırılabilirdir. Demek ki $\varphi$ holomorf bir $\mathbb{C} \to X$ dönüşümüne genişler. $X$ hiperbolik olduğundan $\varphi$'nin bir $\mathbb{C} \to \mathbb{D}$ yükseltmesi vardır ve $\varphi$ sabittir. O zaman $x(t)$ sabittir; bu bir çelişkidir. Demek ki $x(t)$ bir $c$ sabitidir. $F$ indirgenemez ve $y$'ye göre derecesi pozitif olduğundan ve $x - c$ onu bölmediğinden $F(c, y)$ polinomu $0$ değildir. Demek ki $y(t)$'nin yalnızca sonlu sayıda değeri vardır ve $y(t)$ sabittir.
:::

::: solution exr:unfm-compute
1. Değerler disk için $0.7012$, kare için $0.7644$'tür. Karenin $0$ kutuplu Green fonksiyonu $\mathbb{D}$ üzerinde pozitiftir ve $0$'da logaritmik bir kutbu vardır. $\mathbb{D}$'nin Green fonksiyonu böyle fonksiyonların en küçüğüdür, dolayısıyla daha büyük değildir.
2. Değerler $0.9446$, $1.6296$ ve $2.3168$'dir. Yarıçap her iki katına çıktığında değer yaklaşık $\log 2$ artar. Bu, $R = n/2$ ve $|z| = 4$ için $\log(R/|z|)$ ile uyuşur. $\mathbb{C}$'nin Green fonksiyonu olmadığından değerler sınırlı kalmaz.
:::

::: solution exr:unfm-lean
Her iki ifade de Mathlib'dedir.

```lean
import Mathlib.Analysis.Complex.CoveringMap

example : IsCoveringMap
    (fun z : ℂ ↦ (⟨Complex.exp z, z.exp_ne_zero⟩ : {z : ℂ // z ≠ 0})) := by
  exact Complex.isCoveringMap_exp

example (z w : ℂ) : Complex.exp z = Complex.exp w ↔
    ∃ n : ℤ, z = w + n * (2 * Real.pi * Complex.I) := by
  exact Complex.exp_eq_exp_iff_exists_int
```
:::
