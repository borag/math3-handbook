---
title: Bir fonksiyonun büyüklüğü
source: content/N6-measure/08-lp-spaces/01-lsp-norms.md
source_hash: "231b3ead"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde $(X, \mathcal{A}, \mu)$ bir ölçü uzayıdır ve fonksiyon, $X$ üzerinde, değerleri $[-\infty, \infty]$ içinde olan ölçülebilir bir fonksiyondur. @fig:lsp-opening içindeki $f$ fonksiyonunun büyüklükleri $\int |f|$ ve $(\int f^2)^{1/2}$'dir. Aynı tarif her $p \ge 1$ kuvveti için işe yarar.

## $\lVert f \rVert_p$ normları

::: definition def:lsp-norm ($L^p$ normu)
$1 \le p < \infty$ olsun. Bir $f$ fonksiyonunun **$L^p$ normu** ($L^p$ norm) şu sayıdır:
$$ \lVert f \rVert_p = \Big( \int |f|^p \, d\mu \Big)^{1/p} , $$
bu sayı $[0, \infty]$ aralığındadır ve $\infty^{1/p} = \infty$ alınır.
:::

@fig:lsp-opening içindeki $f$ için $\int |f|^p = \frac14 2^p + \frac34$ olur. Buradan $\lVert f \rVert_1 = 1.25$, $\lVert f \rVert_2 \approx 1.323$, $\lVert f \rVert_4 \approx 1.476$ ve $\lVert f \rVert_{10} \approx 1.742$ bulunur. $p$ büyüdükçe $|f|$ fonksiyonunun büyük değerleri giderek daha çok ağırlık taşır ve normlar $2$ yüksekliğine doğru yükselir (@exr:lsp-limit-infinity).

Yükseklik, sıfır ölçülü bir kümeyi görmemelidir, çünkü sıfır ölçülü bir küme bir integrali değiştirmez. Bu yüzden yüksekliği sıfır ölçülü kümeleri hesaba katmadan ölçeriz.

::: definition def:lsp-ess-sup (Esas supremum)
Bir $f$ fonksiyonunun **esas supremum**u (essential supremum) şudur:
$$ \lVert f \rVert_\infty = \operatorname*{ess\,sup} |f| = \inf \{ M \ge 0 : |f| \le M \text{ hemen her yerde} \} , $$
burada $\inf \varnothing = \infty$ alınır.
:::

İnfimuma ulaşılır: hemen her yerde $|f| \le \lVert f \rVert_\infty$ olur. Gerçekten de $M = \lVert f \rVert_\infty < \infty$ ise $\{|f| > M\}$ kümesi, $k \ge 1$ için sıfır ölçülü $\{|f| > M + \frac1k\}$ kümelerinin birleşimidir. Örneğin $\mathbb{R}$ üzerinde $\mathbf{1}_{\mathbb{Q}}$ gösterge fonksiyonunun supremumu $1$'dir, ama $\mathbb{Q}$ sıfır ölçülü bir küme olduğu için $\lVert \mathbf{1}_{\mathbb{Q}} \rVert_\infty = 0$ olur.

## Sayma ölçüsü ve birim yuvarlar

$\mu$, $\{1, 2\}$ üzerinde sayma ölçüsü olsun. Bir fonksiyon bir $(x, y)$ ikilisidir ve şu eşitlikler geçerlidir:
$$ \lVert (x, y) \rVert_p = \big( |x|^p + |y|^p \big)^{1/p}, \qquad \lVert (x, y) \rVert_\infty = \max(|x|, |y|) , $$
çünkü tek sıfır ölçülü küme $\varnothing$'dir. $p = 2$ durumu, düzlemdeki bir vektörün uzunluğudur. @fig:lsp-unit-balls içindeki resim $\{\lVert (x, y) \rVert_p \le 1\}$ birim yuvarlarını gösterir.

::: figure fig:lsp-unit-balls {fig=n6-lsp-unit-balls width=0.7}
Düzlemin $\lVert (x, y) \rVert_p \le 1$ birim yuvarları; $p = 1, 1.5, 2, 4$ ve $\infty$ için, içten dışa doğru. $p = 1$ için yuvar köşesi üzerinde duran bir kare, $p = 2$ için disk, $p = \infty$ için $[-1, 1]^2$ karesidir. Yuvarlar $p$ ile birlikte büyür.
:::

$\{1, \dots, n\}$ üzerindeki sayma ölçüsü, N2'nin $p = 1$ ve $p = \infty$ için kullandığı $\mathbb{R}^n$ normlarını verir. $\mathbb{N}$ üzerindeki sayma ölçüsü dizileri verir: N3'teki $\ell^p$ uzayında olduğu gibi $\lVert x \rVert_p = (\sum_k |x_k|^p)^{1/p}$ ve $\lVert x \rVert_\infty = \sup_k |x_k|$.

## $L^p$ uzayları

::: definition def:lsp-space ($L^p$ uzayı)
$1 \le p \le \infty$ olsun. Hemen her yerde eşit olan iki fonksiyona denk deyin. $\lVert f \rVert_p < \infty$ koşulunu sağlayan $f$ fonksiyonlarının sınıflarından oluşan $L^p(\mu)$ kümesine **$L^p$ uzayı** ($L^p$ space) denir.
:::

Denk fonksiyonların normu aynıdır: $p < \infty$ için @prop:lint-zero-ae önermesinin $|f|^p$ fonksiyonuna uygulanmasıyla, $p = \infty$ için de $\{|f| > M\}$ kümeleri yalnızca sıfır ölçülü bir küme kadar değiştiği için. N3'ün $L^1[a, b]$ için yaptığı gibi bir sınıfı fonksiyon sayarız ve $f \in L^p$ yazarız. $\mathbb{R}^n$ üzerindeki Lebesgue ölçüsü $m$ için $L^p(\mathbb{R}^n)$, ölçülebilir bir $E$ kümesi üzerindeki $m$ için $L^p(E)$ yazarız. O zaman $L^1(\mu)$ integrallenebilir fonksiyonların uzayıdır (@def:lint-integrable) ve $\lVert f \rVert_1 = \int |f| \, d\mu$ olur.

$f \in L^p$ olan bir fonksiyon hemen her yerde sonludur: $p < \infty$ için @prop:lint-finite-ae önermesinin $|f|^p$ fonksiyonuna uygulanmasıyla, $p = \infty$ için de hemen her yerde $|f| \le \lVert f \rVert_\infty$ olduğu için. Bu yüzden $L^p$ içindeki iki fonksiyonun $f + g$ toplamı hemen her yerde tanımlıdır. Toplam $L^p$ içindedir: $p < \infty$ için
$$ |f + g|^p \le \big( 2 \max(|f|, |g|) \big)^p \le 2^p \big( |f|^p + |g|^p \big) , $$ {#eq:lsp-sum-bound}
$p = \infty$ için hemen her yerde $|f + g| \le \lVert f \rVert_\infty + \lVert g \rVert_\infty$ olur. Ayrıca $\lVert c f \rVert_p = |c| \, \lVert f \rVert_p$ olur. Demek ki $L^p(\mu)$ bir vektör uzayıdır. Son olarak, ancak ve ancak hemen her yerde $f = 0$ ise, yani $f$ fonksiyonu $L^p$ uzayının sıfırı ise $\lVert f \rVert_p = 0$ olur (@prop:lint-zero-ae). Bir normun özelliklerinden henüz eksik olan tek özellik üçgen eşitsizliğidir. @sec:lsp-holder bunu ispatlar, sonra $L^p(\mu)$ bir normlu uzay olur (@def:nsp-normed-space).

::: check chk:lsp-norms
1. $[0, 1]$ üzerinde $f(x) = x$ için $\lVert f \rVert_1$, $\lVert f \rVert_2$ ve $\lVert f \rVert_\infty$ değerlerini bulun.
2. $\{1, 2\}$ üzerindeki sayma ölçüsü için şu üç normu bulun: $\lVert (3, 4) \rVert_1$, $\lVert (3, 4) \rVert_2$ ve $\lVert (3, 4) \rVert_\infty$.
3. $[0, 1]$ üzerinde $f(x) = x$ fonksiyonunun $x = \frac12$ noktasındaki değerini $5$ yapın. $\lVert f \rVert_\infty$ neden hâlâ $1$'dir?
:::
