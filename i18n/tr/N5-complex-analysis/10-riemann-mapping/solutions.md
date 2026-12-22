---
title: Çözümler
source: content/N5-complex-analysis/10-riemann-mapping/solutions.md
source_hash: "9467406e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rmt-space
Burada $\lVert z \rVert_{K_n} = \frac{n}{n + 1} < 1$ olur, yani $\rho(z, 0) = \sum_{n \ge 1} 2^{-n} \frac{n}{n + 1} = 1 - \sum_{n \ge 1} \frac{2^{-n}}{n + 1}$. $x = \frac12$ için $\sum_{n \ge 1} \frac{x^{n}}{n + 1} = \frac{-\log(1 - x) - x}{x}$ eşitliğiyle bu değer $1 - (2 \log 2 - 1) = 2 - 2 \log 2 \approx 0.6137$ olur. Genel $m$ için terimler $2^{-n} (\frac{n}{n + 1})^m$ olur ve bunlar her $n$ için $m \to \infty$ iken $0$'a yakınsar. $N$ terimden sonraki kuyruk $2^{-N}$'den küçüktür, bu yüzden $\rho(z^m, 0) \to 0$ olur. $z^m$, $\mathbb{D}$ üzerinde yerel düzgün biçimde $0$'a yakınsadığı için böyle olması gerekir.
:::

::: answer chk:rmt-montel
(a) Normal: $\mathbb{D}$ üzerinde $|z^n + 1/n| \le 2$. (b) Normal değil: $z = 1/2$ noktasında $e^{n/2}$ değerlerinin yakınsak bir alt dizisi yoktur. (c) Normal: $\bar D(0, r)$ üzerinde sınır $\frac{1}{1 - r}$'dir, bu yüzden aile yerel sınırlıdır ve Montel teoremi uygulanır.
:::

::: answer chk:rmt-roots
Esas kök $h(z) = \sqrt z$ alın. O zaman $h(U)$ sağ yarı düzlem $\{ \operatorname{Re} w > 0 \}$ ve $-h(U)$ sol yarı düzlemdir. $-1$ merkezli ve $h(U)$ ile kesişmeyen en büyük disk $D(-1, 1)$'dir, çünkü $-1$'in sanal eksene uzaklığı $1$'dir.
:::

::: answer chk:rmt-theorem
$f(z) = \frac{z - i}{z + i}$ dönüşümü $\mathbb{H}$'yi $\mathbb{D}$ üzerine gönderir, $f(i) = 0$ ve $f'(z) = \frac{2i}{(z + i)^2}$ olur. Buradan $f'(i) = \frac{2i}{(2i)^2} = -\frac{i}{2}$ bulunur. $i$ ile çarpın: Riemann dönüşümü $i \frac{z - i}{z + i}$'dir ve $i$ noktasındaki türevi $\frac12$'dir. Konform yarıçap $2$'dir.
:::

::: answer chk:rmt-proof
Çarpan $\frac{1}{|Q'(0)|} = \frac{1 + |c|}{2 \sqrt{|c|}} = \frac{1.36}{1.2} \approx 1.133$ olur.
:::

::: answer chk:rmt-simply-connected
(a) Hayır: $|z| = 2$ çemberi, $U$ içinde olmayan $0$ noktasının çevresinde bir kez dolanır. (b) Evet, $E = [0, \infty)$ ışını ile @ex:rmt-complement gereğince. (c) Evet: tümleyen $[0, 1)$ ile $\{ |z| \ge 1 \}$ kümelerinin birleşimidir, yani kapalı, bağlantılı ve sınırsız bir kümedir. (d) Hayır: $|z| = \frac12$ çemberi $0$'ın çevresinde bir kez dolanır.
:::

::: answer chk:rmt-boundary
$f/2$ dönüşümü normalleştirilmiştir, bu yüzden görüntüsü $D(0, \frac14)$'ü içerir. Dolayısıyla $f(\mathbb{D})$, $D(0, \frac12)$'yi içerir.
:::

::: answer chk:rmt-computing
@eq:rmt-koebe-step gereğince çarpan $\frac{1 + 0.64}{2 \cdot 0.8} = \frac{1.64}{1.6} = 1.025$ olur.
:::

## Alıştırmalar

::: solution exr:rmt-locally-bounded
(a) Evet: $\mathbb{D}$ üzerinde $|z^n| \le 1$. (b) Evet. $K \subseteq \mathbb{D}$ kompakt kümesi, $r < 1$ olmak üzere $|z| \le r$ diskinin içindedir ve $n r^n \to 0$ olduğundan $\sup_n n r^n$ sonludur. (c) Hayır: $\{ \frac12 \}$ kompakt kümesi için $\sup_n \frac{n}{2} = \infty$. (d) Evet: $|z| \le r$ üzerinde her dönüşüm $\frac{1}{1 - r}$ ile sınırlıdır.
:::

::: solution exr:rmt-normal-which
$\mathbb{D}$ üzerinde aile $1$ ile sınırlıdır, bu yüzden Montel teoremiyle normaldir. Hatta $z^n \to 0$ yerel düzgün yakınsar. $\{ |z| > 1 \}$ üzerinde $|2^n| \to \infty$ olur, bu yüzden $2$ noktasında bile hiçbir alt dizi yakınsamaz. $D(1, \frac12)$ üzerinde aile normal değildir. Orada bir alt dizinin yerel düzgün biçimde bir $g$ fonksiyonuna yakınsadığını varsayın. $D(1, \frac12) \cap \mathbb{D}$ üzerinde limit $0$'dır, bu yüzden özdeşlik teoremiyle (@thm:cif-identity) $g = 0$ olur. Ama $z = 1.2$ noktasında alt dizi sonsuza ıraksar.
:::

::: solution exr:rmt-half-planes
$f(z) = \frac{z - 1}{z + 1}$ dönüşümü sağ yarı düzlemi $\mathbb{D}$ üzerine gönderir, çünkü ancak ve ancak $\operatorname{Re} z > 0$ ise $|z - 1| < |z + 1|$ olur. Bu bir Möbius dönüşümüdür, bu yüzden birebirdir ve $f(1) = 0$ olur. Türevi $\frac{2}{(z + 1)^2}$, $1$ noktasında $\frac12$'dir. Demek ki $f$ Riemann dönüşümüdür ve konform yarıçap $2$'dir. $1$'in sınıra uzaklığı $d = 1$'dir ve gerçekten $1 \le 2 \le 4$ olur.
:::

::: solution exr:rmt-bounded-compact
Kümeye $B$ deyin. Küme yerel sınırlıdır, bu yüzden Montel teoremiyle normaldir ve $H(U)$ içindeki kapanışı kompakttır. $B$ kümesi kapalıdır: $f_k \in B$ için $\rho(f_k, f) \to 0$ ise her $z$ için $f_k(z) \to f(z)$ olur, dolayısıyla $|f(z)| \le 1$ olur. Böylece $B$ kendi kapanışına eşittir ve kompakttır.
:::

::: solution exr:rmt-slit-plane
Esas karekök $\mathbb{C} \setminus (-\infty, 0]$ kümesini sağ yarı düzlem üzerine birebir örten biçimde gönderir ve $1$'i $1$'e götürür, orada türevi $\frac12$'dir. @exr:rmt-half-planes ile verilen $\frac{w - 1}{w + 1}$ dönüşümü sağ yarı düzlemi $\mathbb{D}$ üzerine gönderir ve $1$ noktasında türevi $\frac12$'dir. Böylece $f$, $\mathbb{D}$ üzerine konformdur, $f(1) = 0$ ve $f'(1) = \frac12 \cdot \frac12 = \frac14$ olur. Konform yarıçap $4$'tür ve sınıra uzaklık $1$'dir, bu yüzden @eq:rmt-conformal-radius ile verilen üst sınıra ulaşılır.
:::

::: solution exr:rmt-plane-not-disc
1. $f \colon \mathbb{C} \to \mathbb{D}$ konform dönüşümü sınırlı bir tam fonksiyondur, bu yüzden @thm:cif-liouville gereğince sabittir. Sabit bir dönüşüm birebir değildir.
2. $g \colon \mathbb{D} \setminus \{ 0 \} \to \mathbb{D}$ konform olsun. $0$ yakınında sınırlıdır, bu yüzden @thm:laur-riemann-removable gereğince $|g| \le 1$ olacak biçimde $\mathbb{D}$ üzerine holomorf olarak genişler. Genişleme sabit değildir, bu yüzden $g(\mathbb{D})$ açıktır (@thm:argp-open-mapping) ve $w = g(0)$ noktası $\mathbb{D}$ içindedir. $g$, $\mathbb{D} \setminus \{ 0 \}$ kümesini $\mathbb{D}$ üzerine gönderdiği için $g(z_1) = w$ olan bir $z_1 \ne 0$ vardır. $\mathbb{D}$ içinde $0$ merkezli $D_0$ ve $z_1$ merkezli $D_1$ ayrık disklerini alın. $g(D_0) \cap g(D_1)$ kümesi $w$'nin açık bir komşuluğudur, bu yüzden $w' \ne w$ olan bir nokta içerir. O zaman $p \in D_0$ ve $q \in D_1$ için $w' = g(p) = g(q)$ olur ve $g(0) = w$ olduğundan $p \ne 0$ olur. Böylece $g$, $w'$ değerini $\mathbb{D} \setminus \{ 0 \}$ içindeki iki noktada alır. Bu bir çelişkidir.
:::

::: solution exr:rmt-positive-real
$f \in \mathcal{P}$ ve $g = \frac{f - 1}{f + 1}$ olsun. $\operatorname{Re} f > 0$ iken $|f - 1| < |f + 1|$ olduğundan $g$, $\mathbb{D}$'yi $\mathbb{D}$ içine gönderir ve $g(0) = 0$ olur. Schwarz lemmasıyla $|g(z)| \le |z|$ bulunur. Şimdi $f = \frac{1 + g}{1 - g}$ olduğundan şu eşitsizlik geçerlidir:
$$ |f(z)| \le \frac{1 + |g(z)|}{1 - |g(z)|} \le \frac{1 + |z|}{1 - |z|}, $$
çünkü $t \mapsto \frac{1 + t}{1 - t}$ fonksiyonu $[0, 1)$ üzerinde artandır. $|z| \le r$ üzerinde $\mathcal{P}$'nin her üyesi $\frac{1 + r}{1 - r}$ ile sınırlıdır. Böylece $\mathcal{P}$ yerel sınırlıdır ve Montel teoremiyle normaldir.
:::

::: solution exr:rmt-annulus
$A$ üzerinde $g^2 = z$ olduğunu varsayın. O zaman $g$'nin sıfırı yoktur ve $2 g g' = 1$ olur, yani $\frac{g'}{g} = \frac{1}{2z}$. $\gamma$, $|z| = \frac32$ çemberi olsun. O zaman $\oint_\gamma \frac{g'}{g} \, dz = \oint_{g \circ \gamma} \frac{dw}{w} = 2\pi i \, n(g \circ \gamma, 0)$ olur ve bu, @thm:cint-index-integer gereğince $2\pi i$'nin bir tam sayı katıdır. Oysa $\oint_\gamma \frac{dz}{2z} = \pi i$. Bu bir çelişkidir.
:::

::: solution exr:rmt-conformal-radius
(a) $e^z$ dönüşümü şeridi $\mathbb{H}$ üzerine birebir örten biçimde ve $\frac{i\pi}{2}$ noktasını $i$ noktasına gönderir. $h(w) = i \frac{w - i}{w + i}$ dönüşümü, $\mathbb{H}$'nin taban noktası $i$ olan Riemann dönüşümüdür ve $h'(i) = \frac12$ olur. $h(e^z)$'nin $\frac{i\pi}{2}$ noktasındaki türevi $\frac12 \cdot i$'dir. Böylece Riemann dönüşümü $f(z) = -i \, h(e^z)$ olur, $f'(\frac{i\pi}{2}) = \frac12$ ve konform yarıçap $2$'dir. Sınıra uzaklık $d = \frac{\pi}{2}$'dir ve $\frac{\pi}{2} \le 2 \le 2\pi$ olur.

(b) $z^2$ dönüşümü çeyrek düzlemi $\mathbb{H}$ üzerine birebir örten biçimde ve $1 + i$ noktasını $2i$ noktasına gönderir. $\frac{w - 2i}{w + 2i}$ dönüşümü $\mathbb{H}$'yi $\mathbb{D}$ üzerine gönderir ve $2i$ noktasında türevi $\frac{4i}{(4i)^2} = -\frac{i}{4}$'tür. Bileşkenin $1 + i$ noktasındaki türevi $-\frac{i}{4} \cdot 2(1 + i) = \frac{1 - i}{2} = \frac{\sqrt{2}}{2} e^{-i\pi/4}$ olur. Böylece Riemann dönüşümü $f(z) = e^{i\pi/4} \frac{z^2 - 2i}{z^2 + 2i}$ olur ve $f'(1 + i) = \frac{\sqrt{2}}{2}$ bulunur. Konform yarıçap $\sqrt{2}$'dir. Burada $d = 1$ ve $1 \le \sqrt{2} \le 4$ olur.
:::

::: solution exr:rmt-real-symmetric
$g(z) = \overline{f(\bar z)}$ olsun. $g$, $U$ üzerinde holomorftur, çünkü her noktadaki kuvvet serileri $f$'nin eşlenik serileridir. $g$, $U$'yu $\mathbb{D}$ üzerine birebir örten biçimde gönderir ve $g(a) = \overline{f(a)} = 0$, $g'(a) = \overline{f'(a)} = f'(a) > 0$ olur. @thm:rmt-uniqueness gereğince $g = f$ olur. $U$ içindeki gerçek $x$ için bu $f(x) = \overline{f(x)}$ verir, yani $f(x)$ gerçektir.
:::

::: solution exr:rmt-montel-converse
Normal bir $\mathcal{F}$ ailesinin yerel sınırlı olmadığını varsayın. O zaman $U$ içinde bir $K$ kompakt kümesi ve $\sup_K |f_n| \ge n$ olan $f_n \in \mathcal{F}$ vardır. Bir alt dizi $K$ üzerinde düzgün biçimde sürekli bir $f$ fonksiyonuna yakınsar. $f$, $K$ üzerinde sınırlıdır, örneğin $C$ ile. O zaman alt dizideki büyük $n$ için $\sup_K |f_n| \le C + 1$ olur. Bu bir çelişkidir.
:::

::: solution exr:rmt-vitali
Montel teoremiyle $(f_n)$'nin her alt dizisinin yerel düzgün yakınsayan bir alt dizisi vardır. $g$ ve $h$ böyle iki limit olsun. İkisi de $z \in E$ için $\lim f_n(z)$'ye eşittir, bu yüzden $E$ üzerinde $g = h$ olur ve özdeşlik teoremiyle (@thm:cif-identity) $U$ üzerinde $g = h$ olur. Bu ortak limite $f$ deyin. $(f_n)$ dizisinin $f$'ye yerel düzgün yakınsamadığını varsayın. O zaman bir $K$ kompakt kümesi, bir $\varepsilon > 0$ ve $\sup_K |f_n - f| \ge \varepsilon$ olan bir alt dizi vardır. Bunun yerel düzgün yakınsayan bir alt dizisi vardır ve limiti $f$'dir. Bu bir çelişkidir.
:::

::: solution exr:rmt-automorphisms
1. $T$, $\mathbb{D}$'nin bir otomorfizması ise $f^{-1} \circ T \circ f$, $U$'nun kendi üzerine holomorf birebir örten bir dönüşümüdür. Tersine, $U$'nun bir $S$ otomorfizması için $T = f \circ S \circ f^{-1}$, $\mathbb{D}$'nin bir otomorfizmasıdır ve $S = f^{-1} \circ T \circ f$ olur.
2. $S(a) = a$ ise $T(0) = 0$ olur, bu yüzden @thm:conf-disc-automorphisms gereğince $T(w) = e^{i\theta} w$ olur. Zincir kuralıyla $S'(a) = (f^{-1})'(0) \, e^{i\theta} f'(a) = e^{i\theta}$ bulunur. $S'(a) > 0$ ise $e^{i\theta} = 1$ olur ve $S$ birim dönüşümdür.
3. $b \in U$ için $S = f^{-1} \circ \varphi_{-f(b)} \circ f$ dönüşümü $U$'nun bir otomorfizmasıdır ve $\varphi_{-f(b)}(0) = f(b)$ olduğundan $S(a) = b$ olur. Bu dönüşüme $S_b$ deyin. O zaman $S_c \circ S_b^{-1}$, $U$'nun $b$'yi $c$'ye götüren bir otomorfizmasıdır.
:::

::: solution exr:rmt-quarter
1. $g(z) = \sum_{k \le 1} c_k z^k$ yazın, burada $c_1 = 1$, $c_0 = b_0$ ve $c_{-n} = b_n$ olsun. $z = r e^{i\theta}$ üzerinde $\bar g = \sum_k \bar c_k r^k e^{-ik\theta}$ ve $dg = \sum_k k c_k r^k e^{ik\theta} \, i \, d\theta$ olur. Farklı $k$ değerli terimlerin çarpımlarının $[0, 2\pi]$ üzerindeki integralleri $0$'dır, bu yüzden şu eşitlik geçerlidir:
$$ \frac{1}{2i} \oint \bar g \, dg = \pi \sum_k k |c_k|^2 r^{2k} = \pi \Big( r^2 - \sum_{n \ge 1} n |b_n|^2 r^{-2n} \Big). $$
$g$ birebir olduğundan çemberin görüntüsü bir Jordan eğrisidir ve integral, onun içindeki sınırlı bölgenin alanıdır, yani negatif değildir. Dolayısıyla her $N$ için $\sum_{n \le N} n |b_n|^2 r^{-2n} \le r^2$ olur. Önce $r \to 1$, sonra $N \to \infty$ alın.
2. $f(z)/z$ fonksiyonunun $\mathbb{D}$ üzerinde sıfırı yoktur, çünkü $f$'nin $0$'dan başka sıfırı yoktur ve bu sıfır basittir. Bu yüzden $f(z^2)/z^2$ fonksiyonunun $0$'da değeri $1$ olan holomorf bir karekökü vardır (@cor:cint-log-simply-connected) ve $h$ holomorftur. $h$ bir tek fonksiyondur, çünkü $h(-z) = -z \sqrt{f(z^2)/z^2} = -h(z)$. $h(z_1) = h(z_2)$ ise $f(z_1^2) = f(z_2^2)$ olur, yani $z_1^2 = z_2^2$ ve $z_1 = \pm z_2$ bulunur. $z_1 = -z_2$ ise $h(z_1) = -h(z_2) = -h(z_1)$ olur, yani $h(z_1) = 0$ ve $z_1 = z_2 = 0$ olur. Demek ki $h$ birebirdir. Serisi $h(z) = z + \frac{a_2}{2} z^3 + \dots$ olduğundan $|z| > 1$ üzerinde $g(z) = 1/h(1/z) = z - \frac{a_2}{2} z^{-1} + \dots$ olur. $g$ birebir olduğundan madde 1, $|b_1| = \frac{|a_2|}{2} \le 1$ verir.
3. $F = \frac{w f}{w - f}$ dönüşümü, $f$'yi bir Möbius dönüşümü izlediği için yalınkattır ve $F(0) = 0$ olur. Serisi $F(z) = f(z) \big( 1 + \frac{f(z)}{w} + \dots \big) = z + \big( a_2 + \frac1w \big) z^2 + \dots$ biçimindedir. Madde 2'den $|a_2 + \frac1w| \le 2$ olur, bu yüzden $\frac{1}{|w|} \le 2 + |a_2| \le 4$ bulunur.
:::

::: solution exr:rmt-caratheodory
1. $z = z_0 + \rho e^{i\theta}$ yazın. $C_\rho$ yayı, uzunluğu $\pi$'den küçük bir $\theta$ aralığına karşılık gelir. Cauchy-Schwarz eşitsizliğinden şu çıkar:
$$ L(\rho)^2 = \Big( \int |g'(z)| \, \rho \, d\theta \Big)^2 \le \pi \rho^2 \int |g'(z)|^2 \, d\theta. $$
$\rho$'ya bölün ve $\rho \in (\delta, \sqrt\delta)$ üzerinden integralini alın. Sağ taraf, $|g'|^2$'nin $\mathbb{D}$'nin bir parçası üzerindeki integralinin $\pi$ katı olur. Bu integral, o parçanın görüntüsünün alanıdır ve en çok $\operatorname{area}(U)$ kadardır. $\int_\delta^{\sqrt\delta} \frac{d\rho}{\rho} = \frac12 \log \frac1\delta$ olduğundan, aralıkta $L(\rho)^2$'nin en küçük değeri en çok $\frac{2\pi \operatorname{area}(U)}{\log(1/\delta)}$ kadardır.
2. $g$'nin düzgün sürekli olmadığını varsayın. O zaman $\varepsilon > 0$ ve $|z_n - z_n'| \to 0$, $|g(z_n) - g(z_n')| \ge \varepsilon$ olan $z_n, z_n'$ vardır. Bir alt diziye geçince ikisi de bir $z_0$ noktasına yakınsar ve $g$, $\mathbb{D}$'nin kompakt alt kümelerinde düzgün sürekli olduğundan $|z_0| = 1$ olur. $\varepsilon < \operatorname{dist}(g(0), J)$ alabiliriz. $\frac{\varepsilon}{3}$ için ipucundaki gibi $\eta < \frac{\varepsilon}{3}$ seçin, sonra $\delta$'yı madde 1'deki sınır $\eta^2$'den küçük olacak ve $0 \notin D(z_0, \sqrt\delta)$ olacak kadar küçük alın. $\rho$'yu madde 1'deki gibi seçin. $g(C_\rho)$ eğrisinin uzunluğu $\eta$'dan küçüktür, bu yüzden uç noktaları $p, q$ vardır. Bunlar $J$ üzerindedir, çünkü $|z| \to 1$ iken $g(z)$, $U$'nun her kompakt alt kümesinden çıkar. Böylece $|p - q| < \eta$ olur ve $J$'nin $p$'den $q$'ya giden bir $\beta$ yayının çapı $\frac{\varepsilon}{3}$'ten küçüktür. $g(C_\rho)$ eğrisi $U$'yu iki parçaya ayırır: biri $g(C_\rho) \cup \beta$ ile, öbürü $g(C_\rho)$ ve diğer yay ile sınırlanır. Parçalardan biri $g(D(z_0, \rho) \cap \mathbb{D})$'dir, diğeri $g(0)$'ı içerir. $g(C_\rho) \cup \beta$ içindeki parçanın çapı $\frac{2\varepsilon}{3}$'ten küçüktür ve sınırı $J$ ile kesişir, bu yüzden $\varepsilon < \operatorname{dist}(g(0), J)$ olduğundan $g(0)$'ı içermez. Dolayısıyla $g(D(z_0, \rho) \cap \mathbb{D})$ bu parçadır. Büyük $n$ için hem $z_n$ hem $z_n'$, $D(z_0, \rho)$ içindedir, bu yüzden $|g(z_n) - g(z_n')| < \varepsilon$ olur ve bu bir çelişkidir. $\mathbb{D}$ üzerinde düzgün sürekli bir fonksiyon $\bar{\mathbb{D}}$ üzerine sürekli olarak genişletilebilir, çünkü Cauchy dizilerini Cauchy dizilerine götürür ve $\mathbb{C}$ tamdır (@def:cmpl-complete).
:::

::: solution exr:rmt-square-compute
1. Simpson kuralı, ilk integralde $1$ noktasındaki tekilliği gidermek için $t = 1 - s^2$ yer değiştirmesiyle, $K = 1.311029$ ve $\int_0^1 (1 + t^4)^{-1/2} \, dt = 0.927037 = K/\sqrt{2}$ verir. @eq:rmt-square ile verilen $G$ dönüşümü $(-1, 1)$ üzerinde gerçektir ve $1$'i $Q$'nun sağ kenarının orta noktası $\frac12$'ye gönderir. Dolayısıyla $A \int_0^1 (1 + t^4)^{-1/2} \, dt = \frac12$ olur ve integral $\frac{1}{2A} = \frac{K}{\sqrt{2}}$'dir.
2. `riemannmap_test.go` içindeki `TestSquare` testi bunu yapar: $Q$'nun sınırında bir kez dolanan bir eğri ve $400$ örnek ile `New` çağırır, sonra `Step` fonksiyonunu tekrar tekrar çağırır, sonra `Bounds` çağırır. $200$ adımdan sonra aralık $[1.8094, 1.8666]$, $400$ adımdan sonra $[1.8312, 1.8602]$ olur. İkisi de $\sqrt{2} K = 1.854075$ değerini içerir.
3. Tablodan $n (1 - r_n)$ değeri $n = 50, 100, 200, 400$ için $5.4$, $5.8$, $6.1$ ve $6.2$ olur, yani $C \approx 6.2$. Aralığın genişliği $|F_n'(a)| (\frac{1}{r_n} - 1) \approx 1.85 \cdot \frac{6.2}{n}$ kadardır. Bu, $n \approx 11\,500$ adım için $10^{-3}$'ten küçüktür. O zaman örnekler de daha sık olmalıdır, çünkü örnekleme hatası $10^{-3}$'ün altında kalmalıdır.
:::

::: solution exr:rmt-lean
İlk önerme, değer kümesi olarak $\bar D(0, R)$ kompakt kümesiyle `BoundedContinuousFunction.arzela_ascoli` teoremidir. İkincisi, Mathlib'deki Weierstrass teoremi olan `TendstoLocallyUniformlyOn.differentiableOn` teoremidir.

```lean
example {α : Type*} [TopologicalSpace α] [CompactSpace α]
    (A : Set (BoundedContinuousFunction α ℂ)) (R : ℝ)
    (hA : ∀ f ∈ A, ∀ x, ‖f x‖ ≤ R)
    (hE : Equicontinuous fun f : A => (f : α → ℂ)) :
    IsCompact (closure A) :=
  BoundedContinuousFunction.arzela_ascoli (Metric.closedBall 0 R)
    (isCompact_closedBall 0 R) A (fun f x hf => by simpa using hA f hf x) hE

example {U : Set ℂ} (hU : IsOpen U) {F : ℕ → ℂ → ℂ} {f : ℂ → ℂ}
    (hF : ∀ n, DifferentiableOn ℂ (F n) U)
    (hlim : TendstoLocallyUniformlyOn F f Filter.atTop U) :
    DifferentiableOn ℂ f U :=
  hlim.differentiableOn (Filter.Eventually.of_forall hF) hU
```
:::
