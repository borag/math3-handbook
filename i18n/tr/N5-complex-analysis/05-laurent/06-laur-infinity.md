---
title: Sonsuzdaki nokta
source: content/N5-complex-analysis/05-laurent/06-laur-infinity.md
source_hash: "8debc0d6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1, düzleme $\infty$ noktasını ekledi ve [[riemann-sphere|Riemann küresini]] kurdu (@def:hol-riemann-sphere). $\infty$ noktasının bir komşuluğu, büyük bir diskin dışıdır. $w = 1/z$ dönüşümü bu komşuluğu, @fig:laur-infinity içindeki resimde görüldüğü gibi, $0$ noktası çevresinde küçük bir delinmiş diske gönderir. Bu, bir fonksiyonun $\infty$ noktasındaki davranışını sınıflandırmamızı sağlar.

::: figure fig:laur-infinity {fig=n5-laur-infinity width=0.9}
(a) Yarıçapı $2$ olan diskin dışı $|z| > 2$ ve $2.5$, $3i$, $-4 - 2i$ noktaları. (b) Onun $w = 1/z$ altındaki görüntüsü $0 < |w| < 0.5$ ve görüntü noktaları $0.4$, $-i/3$, $-0.2 + 0.1i$. $0$'dan uzak noktalar $0$'a yakın noktalara gider ve $|z| = 2$ çemberi $|w| = 0.5$ çemberine gider.
:::

## Sonsuzdaki tekil noktalar

::: definition def:laur-infinity (Sonsuzdaki tekil nokta)
$f$, bir $R \ge 0$ için $\{ |z| > R \}$ kümesinde holomorf olsun. O zaman $f$'nin $\infty$ noktasında bir yalıtılmış tekil noktası vardır. $0 < |w| < 1/R$ için $g(w) = f(1/w)$ alın. $f$'nin $\infty$ noktasındaki tekil noktası, $g$'nin $0$ noktasındaki tekil noktası kaldırılabilir, mertebesi $m$ olan bir kutup ya da esaslı ise sırasıyla kaldırılabilir, mertebesi $m$ olan bir kutup ya da esaslı tekil noktadır.
:::

::: lean def:laur-infinity
:::

$f(z) = \sum_{n \in \mathbb{Z}} c_n z^n$, $|z| > R$ üzerinde Laurent serisi ise $g(w) = \sum_n c_n w^{-n}$ olur ve $g$'nin $0$ noktasındaki esas kısmı $n \ge 1$ olan terimlerden gelir. Yani iki kısmın rolleri yer değiştirir. $f$'nin $\infty$ noktasındaki esas kısmı $\sum_{n \ge 1} c_n z^n$ olup pozitif kuvvetli kısımdır. Her $n \ge 1$ için $c_n = 0$ ise $\infty$ kaldırılabilirdir. @thm:laur-riemann-removable gereğince bu, ancak ve ancak $f$ büyük $|z|$ için sınırlıysa olur. O zaman $z \to \infty$ iken $f(z) \to c_0$ olur ve $f(\infty) = c_0$ alırız.

::: example ex:laur-at-infinity ($\infty$ noktasında üç fonksiyon)
1. $|z| > 1$ üzerinde $\frac{z}{z - 1} = \frac{1}{1 - 1/z} = 1 + z^{-1} + z^{-2} + \cdots$ fonksiyonunun $\infty$ noktasında kaldırılabilir bir tekil noktası vardır ve değeri $1$'dir.
2. Derecesi $m \ge 1$ olan bir polinomun $\infty$ noktasında mertebesi $m$ olan bir kutbu vardır.
3. $e^z = \sum_n z^n/n!$ fonksiyonunun $\infty$ noktasında esaslı bir tekil noktası vardır, çünkü oradaki esas kısmı sonsuz sayıda terim içerir.
:::

## Tam fonksiyonlar

Bir tam fonksiyonun $f(z) = \sum_{n \ge 0} a_n z^n$ Taylor serisi bütün düzlemde yakınsar (@thm:cif-analytic). Bu seri aynı zamanda $|z| > 0$ üzerinde Laurent serisidir. Yani $f$'nin $\infty$ noktasındaki esas kısmı $\sum_{n \ge 1} a_n z^n$ olur ve üç tür aşağıdaki teoremi hemen verir.

::: theorem thm:laur-entire-polynomial (Tam fonksiyonların sonsuzdaki davranışı) {lean="none: needs the growth of an entire function at infinity from its order at the inverse point; the proof is long"}
$f$ tam fonksiyon olsun.

1. $\infty$ noktası, ancak ve ancak $f$ sabitse $f$'nin kaldırılabilir bir tekil noktasıdır.
2. $\infty$ noktası, ancak ve ancak $f$ derecesi $m$ olan bir polinomsa $f$'nin mertebesi $m$ olan bir kutbudur.
3. Bütün diğer durumlarda $\infty$, $f$'nin esaslı bir tekil noktasıdır.
:::

Madde 1, @thm:laur-riemann-removable ile birlikte yeniden [[liouville-theorem|Liouville teoremidir]]. @thm:laur-casorati-weierstrass gereğince polinom olmayan ve sabit olmayan bir tam fonksiyon, her $\{ |z| > R \}$ kümesinde her karmaşık sayıya istediği kadar yaklaşır. Örneğin $e^z$, $w \neq 0$ değerini bütün $k$ tam sayıları için $\operatorname{Log} w + 2\pi i k$ noktalarında alır ve bu noktalar $\infty$'a ıraksar.

## Küre üzerinde meromorf fonksiyonlar

Bir $f$ fonksiyonu $\mathbb{C}$ üzerinde meromorf, bir $\{ |z| > R \}$ kümesinde holomorf ve $\infty$ noktasında kaldırılabilir bir tekil noktası ya da kutbu varsa $\hat{\mathbb{C}}$ üzerinde meromorftur. $P/Q$ rasyonel fonksiyonu bu türdendir. Onun $\mathbb{C}$ içindeki kutupları $Q$'nun sıfırları arasındadır. $\infty$ noktasında ise $\deg P - \deg Q$ pozitifse bu mertebeden bir kutbu, değilse kaldırılabilir bir tekil noktası vardır. Karşıtı bu kısmın ana sonucudur.

::: theorem thm:laur-rational (Küre üzerinde meromorf fonksiyonlar rasyoneldir) {lean="none: rests on thm:laur-entire-polynomial"}
$f$, $\hat{\mathbb{C}}$ üzerinde meromorf olsun. O zaman $f$ bir rasyonel fonksiyondur. Daha açık söylersek, $a_1, \dots, a_k$, $f$'nin $\mathbb{C}$ içindeki kutupları, $P_j$, $f$'nin $a_j$ noktasındaki esas kısmı ve $P_\infty$, $f$'nin $\infty$ noktasındaki esas kısmı olsun. O zaman öyle bir $c$ sabiti vardır ki
$$ f(z) = c + P_\infty(z) + \sum_{j = 1}^{k} P_j(z) . $$ {#eq:laur-rational}
:::

::: proof
$f$'nin $\{ |z| > R \}$ üzerinde holomorf olduğu bir $R$ seçin. $f$'nin kutupları $\bar D(0, R)$ kompakt diskinde yer alır ve $\mathbb{C}$ içinde yığılma noktaları yoktur. Bu yüzden Bolzano-Weierstrass teoremi gereğince sonlu sayıdadırlar. Tekil noktalar kutup ya da kaldırılabilir olduğundan her $P_j$, $1/(z - a_j)$ cinsinden bir polinom ve $P_\infty$, $z$ cinsinden bir polinomdur.

$h = f - P_\infty - \sum_j P_j$ olsun. $a_j$ yakınında $f - P_j$ fonksiyonunun kaldırılabilir bir tekil noktası vardır ve öbür terimler holomorftur. Yani $h$, bir tam fonksiyona genişler. Büyük $|z|$ için her $P_j(z)$, $0$'a yakınsar ve $f - P_\infty$ fonksiyonunun $\infty$ noktasında kaldırılabilir bir tekil noktası vardır, bu yüzden orada sınırlıdır. Böylece $h$, bir $R'$ için $\{ |z| > R' \}$ üzerinde sınırlıdır ve süreklilikten dolayı $\bar D(0, R')$ kompakt diskinde de sınırlıdır. @thm:cif-liouville gereğince $h$ bir $c$ sabitidir.
:::

Bölüm 1'in diliyle, $\hat{\mathbb{C}}$ üzerinde meromorf bir fonksiyon, Riemann küresinden kendisine giden ve kutuplarında $\infty$ değerini alan sürekli bir dönüşümdür. Teorem, $z$ ve $1/z$ haritaları anlamında her noktanın yakınında holomorf olan böyle dönüşümlerin yalnızca rasyonel fonksiyonlar olduğunu söyler.

::: check chk:laur-infinity
1. $\frac{z^3 + 1}{z - 2}$, $\sin z$ ve $e^{1/z}$ fonksiyonlarının $\infty$ noktasındaki tekil noktasını sınıflandırın.
2. $f$ tam fonksiyon olsun ve $|z| \ge 1$ için $|f(z)| \le 5 |z|^3$ olsun. @thm:laur-entire-polynomial teoremini kullanarak $f$'nin derecesi en çok $3$ olan bir polinom olduğunu gösterin.
3. $\frac{z^3}{z^2 - 1}$ fonksiyonunun $\infty$ noktasındaki esas kısmını bulun.
:::
