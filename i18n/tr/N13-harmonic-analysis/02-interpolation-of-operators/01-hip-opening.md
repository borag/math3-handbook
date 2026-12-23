---
title: "İki sınır aradakilerin hepsini verir"
source: content/N13-harmonic-analysis/02-interpolation-of-operators/01-hip-opening.md
source_hash: "0a154e74"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$(X, \mu)$ ve $(Y, \nu)$ ölçü uzayları olsun. Bir $T$ operatörü, $X$ üzerindeki ölçülebilir fonksiyonları $Y$ üzerindeki ölçülebilir fonksiyonlara götürür.

::: definition def:hip-type (Bir operatörün tipi) {lean="none: Mathlib has no name for operators of type p, q on a class of functions"}
$D$, $X$ üzerindeki ölçülebilir fonksiyonların bir doğrusal uzayı olsun, $T$, $D$'yi $Y$ üzerindeki ölçülebilir fonksiyonlara götürsün ve $1 \le p, q \le \infty$ olsun.

1. Bütün $f \in D \cap L^p(\mu)$'ler için $\lVert Tf \rVert_q \le M \lVert f \rVert_p$ olan bir $M$ sabiti varsa $T$, $(p, q)$ tiplidir. Böyle en küçük $M$, $T$'nin $L^p$'den $L^q$'ya normudur.
2. Bütün $f \in D \cap L^p(\mu)$'ler için $\lVert Tf \rVert_{q,\infty} \le M \lVert f \rVert_p$ ise $T$, $M$ sabitiyle zayıf $(p, q)$ tiplidir. $q = \infty$ için bu, $(p, \infty)$ tipi demektir, dolayısıyla $\lVert \cdot \rVert_{\infty,\infty} = \lVert \cdot \rVert_\infty$ koyarız.
3. $T$'nin tip diyagramı, $[0, 1]^2$ karesinde, $T$'nin $(p, q)$ tipli olduğu $(\frac1p, \frac1q)$ noktalarının kümesidir.
:::

Markov eşitsizliği $\alpha \, \nu\{ |g| > \alpha \}^{1/q} \le \lVert g \rVert_q$ verir, dolayısıyla $(p, q)$ tipli bir operatör aynı sabitle zayıf $(p, q)$ tiplidir. Zayıf tipten bir sınır bir [[weak-type-inequality|zayıf tip eşitsizliğidir]]. $0 < \theta < 1$ için, $(\frac{1}{p_0}, \frac{1}{q_0})$'dan $(\frac{1}{p_1}, \frac{1}{q_1})$'e giden doğru parçası, şunları sağlayan $(\frac{1}{p}, \frac{1}{q})$ noktasını içerir:
$$ \frac1p = \frac{1 - \theta}{p_0} + \frac{\theta}{p_1} , \qquad \frac1q = \frac{1 - \theta}{q_0} + \frac{\theta}{q_1} . $$ {#eq:hip-theta}

$f$ hem $L^{p_0}(\mu)$'de hem de $L^{p_1}(\mu)$'de ise, $p$ @eq:hip-theta içindeki gibi olmak üzere,
$$ \lVert f \rVert_p \le \lVert f \rVert_{p_0}^{1 - \theta} \lVert f \rVert_{p_1}^{\theta} , $$ {#eq:hip-log-convex}
dolayısıyla $\log \lVert f \rVert_p$, $\frac1p$'nin dışbükey bir fonksiyonudur. @exr:hip-log-convex iki ispat ister.

## İki örnek

::: example ex:hip-convolution-diagram (Evrişim)
$g \in L^1(\mathbb{R}^n)$ ve $Tf = f * g$ olsun. @prop:lsp-young-convolution gereğince $1 \le p \le \infty$ için $T$, normu en çok $\lVert g \rVert_1$ olmak üzere $(p, p)$ tiplidir. Demek ki tip diyagramı $(0, 0)$'dan $(1, 1)$'e giden köşegeni içerir. $g$ ayrıca sınırlıysa $\lVert f * g \rVert_\infty \le \lVert g \rVert_\infty \lVert f \rVert_1$, $(1, 0)$ köşesini ekler ve @cor:hip-young üç nokta arasındaki üçgeni ekler.
:::

$L^{p_0}(\mu) + L^{p_1}(\mu)$, $g \in L^{p_0}(\mu)$ ve $h \in L^{p_1}(\mu)$ ile $g + h$ toplamlarının uzayı olsun. İkinci örnek, $L^1(\mathbb{R}^n) + L^2(\mathbb{R}^n)$ üzerinde tanımlı Fourier dönüşümüdür (N8, Kısım 6.7). Onun tip diyagramı $1$ sabitiyle $(1, 0)$ ve $(\frac12, \frac12)$'yi içerir. N8 gereğince $\frac1p + \frac1q = 1$ doğrusunun dışındaki hiçbir nokta diyagrama ait değildir ve @eq:plch-chirp içindeki cıvıltı fonksiyonlarının, öteki değişkenlerdeki Gauss fonksiyonlarıyla çarpımları gereğince, $p > 2$ olan hiçbir nokta da ait değildir.

$f \in L^{4/3}(\mathbb{R}^n)$'yi bir $A > 0$ yüksekliğinde $g = f 1_{\{|f| > A\}}$ ve $h = f - g$ olarak kesebiliriz. $\{ |f| > A \}$ üzerinde $|f| \le A^{-1/3} |f|^{4/3}$, geri kalanında $|f|^2 \le A^{2/3} |f|^{4/3}$'tür. Demek ki
$$ \lVert \hat g \rVert_\infty \le \lVert g \rVert_1 \le A^{-1/3} \lVert f \rVert_{4/3}^{4/3} , \qquad \lVert \hat h \rVert_2^2 = \lVert h \rVert_2^2 \le A^{2/3} \lVert f \rVert_{4/3}^{4/3} . $$
Hiçbir $A$ tek başına $\hat f$'nin $L^4$'te olduğunu göstermez. Devam etmenin iki yolu vardır.

- $A$'yı, $\hat f$'ye baktığımız yüksekliğe bağlı yapın. Bu, Marcinkiewicz yöntemidir (@sec:hip-marcinkiewicz). Ne doğrusallık ne de güçlü sınırlar gerektirir, ama sabiti gerekenden büyüktür.
- $f$'yi $L^1$'deki ve $L^2$'deki fonksiyonlara, $z$'ye göre analitik olan bir $f_z$ yoluyla bağlayın ve maksimum ilkesini kullanın. Bu, Thorin yöntemidir (@sec:hip-riesz-thorin). Doğrusal bir operatör ve karmaşık skalerler gerektirir ve burada $1$ sabitini verir.

::: check chk:hip-opening
1. Bir operatör $(2, 6)$ tipli ve $(4, 4)$ tiplidir. Doğru parçasının orta noktasına hangi $p$ ve $q$ karşılık gelir?
2. $f$ fonksiyonu için $\lVert f \rVert_1 = 4$ ve $\lVert f \rVert_2 = 1$'dir. @eq:hip-log-convex, $\lVert f \rVert_{4/3}$ hakkında ne söyler?
:::
