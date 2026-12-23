---
title: Birim yuvarın biçimi
source: content/N7-functional-analysis/01-banach-spaces/05-bsp-convexity.md
source_hash: "c189bdd3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemde $x = (1, 0)$ ve $y = (0, 1)$ alın. $\lVert \cdot \rVert_1$ normuyla ikisi de birim vektördür, orta noktaları $m = (\frac12, \frac12)$ da öyledir. $\lVert \cdot \rVert_2$ normuyla orta noktanın normu $\frac12 \sqrt2 \approx 0.707$ olur, yani yuvarın epeyce içindedir. @fig:bsp-convexity içindeki resim iki durumu gösteriyor. Birim küredeki düz bir parça, orta noktanın küre üzerinde kalmasına izin verir. Bu kısım, aynı düzlüğün en yakın noktaları da bozduğunu gösterir.

::: figure fig:bsp-convexity {fig=n7-bsp-convexity width=0.7}
Düzlemde $\lVert \cdot \rVert_1$ ve $\lVert \cdot \rVert_2$ normlarının birim küreleri; $x = (1, 0)$, $y = (0, 1)$ ve orta noktaları $m = \frac12 (x + y)$. $\ell^1$ içinde $x$'ten $y$'ye giden doğru parçası küre üzerindedir. $\ell^2$ içinde orta nokta yuvarın içindedir.
:::

::: definition def:bsp-uniformly-convex (Kesin ve düzgün dışbükey uzaylar)
$X$ bir normlu uzay olsun.

1. $\lVert x \rVert = \lVert y \rVert = 1$ ve $x \ne y$ iken $\lVert \frac12 (x + y) \rVert < 1$ oluyorsa $X$'e **kesin dışbükey uzay** (strictly convex space) denir.
2. Her $\varepsilon \in (0, 2]$ için, $\lVert x \rVert \le 1$, $\lVert y \rVert \le 1$ ve $\lVert x - y \rVert \ge \varepsilon$ olduğunda $\lVert \frac12 (x + y) \rVert \le 1 - \delta$ olmasını sağlayan bir $\delta > 0$ varsa $X$'e **düzgün dışbükey** (uniformly convex) denir.
:::

::: lean def:bsp-uniformly-convex
:::

Düzgün dışbükey bir uzay kesin dışbükeydir: $x \ne y$ birim vektörleri için $\varepsilon = \lVert x - y \rVert$ alın.

::: proposition prop:bsp-not-strictly-convex (Düz birim küreler)
$\ell^1$, $\ell^\infty$, $c_0$, $C[0, 1]$ ve $L^1[0, 1]$ uzayları kesin dışbükey değildir.
:::

::: proof
Her uzayda, $\lVert \frac12 (x + y) \rVert = 1$ olan $x \ne y$ birim vektörleri veririz. $\ell^1$ içinde $e_1$ ve $e_2$ alın. $\ell^\infty$ ve $c_0$ içinde $e_1 + e_2$ ve $e_1 - e_2$ alın; orta noktaları $e_1$'dir. $C[0, 1]$ içinde sabit $1$ fonksiyonunu ve $t \mapsto t$ fonksiyonunu alın; orta noktaları $t \mapsto \frac12 (1 + t)$ fonksiyonudur ve en büyük değeri $t = 1$ noktasında $1$'dir. $L^1[0, 1]$ içinde $2 \cdot \mathbf{1}_{[0, 1/2]}$ ve $2 \cdot \mathbf{1}_{[1/2, 1]}$ alın; orta noktaları $1$'dir.
:::

::: lean prop:bsp-not-strictly-convex
:::

::: example ex:bsp-l2-uniformly-convex (Hilbert uzayları)
$L^2(\mu)$ normu, $\lVert x + y \rVert^2 + \lVert x - y \rVert^2 = 2 \lVert x \rVert^2 + 2 \lVert y \rVert^2$ paralelkenar yasasını sağlar. $\lVert x \rVert, \lVert y \rVert \le 1$ ve $\lVert x - y \rVert \ge \varepsilon$ için bu yasa şunu verir:
$$ \Big\lVert \frac{x + y}{2} \Big\rVert^2 \le 1 - \frac{\varepsilon^2}{4} , \qquad \delta = 1 - \sqrt{1 - \varepsilon^2/4} . $$
Demek ki $L^2(\mu)$ ve onunla birlikte $\ell^2$ düzgün dışbükeydir. Aynısı iç çarpımlı her uzayda geçerlidir (Bölüm 2).
:::

## Clarkson eşitsizlikleri

$p \ne 2$ için paralelkenar yasası bozulur ama Clarkson onun yerini tutan eşitsizlikler bulmuştur.

::: proposition prop:bsp-clarkson (Clarkson)
$1 < p < \infty$ ve her $\mu$ ölçüsü için $L^p(\mu)$ uzayı düzgün dışbükeydir. Özel olarak $\ell^p$ düzgün dışbükeydir.
:::

::: proof
$\lVert f \rVert_p, \lVert g \rVert_p \le 1$ ve $\lVert f - g \rVert_p \ge \varepsilon$ olsun. $p \ge 2$ için @exr:lsp-clarkson alıştırmasının 2. maddesi şunu verir:
$$ \Big\lVert \frac{f + g}{2} \Big\rVert_p^p + \Big\lVert \frac{f - g}{2} \Big\rVert_p^p \le \frac12 \big( \lVert f \rVert_p^p + \lVert g \rVert_p^p \big) \le 1 . $$
Böylece $\lVert \frac12 (f + g) \rVert_p^p \le 1 - (\varepsilon/2)^p$ olur ve $\delta = 1 - (1 - (\varepsilon/2)^p)^{1/p}$ işe yarar. $1 < p < 2$ için Clarkson'ın ikinci eşitsizliğini ispatsız veriyoruz [@clarkson1936]. $q = p/(p - 1)$ ile eşitsizlik şöyledir:
$$ \Big\lVert \frac{f + g}{2} \Big\rVert_p^q + \Big\lVert \frac{f - g}{2} \Big\rVert_p^q \le \Big( \frac12 \lVert f \rVert_p^p + \frac12 \lVert g \rVert_p^p \Big)^{q - 1} , $$
ve aynı adımlar $\delta = 1 - (1 - (\varepsilon/2)^q)^{1/q}$ değerini verir.
:::

::: lean prop:bsp-clarkson
:::

::: example ex:bsp-delta-numbers ($\varepsilon = 1$ için $\delta$ sayısı)
$\varepsilon = 1$ alın. $L^2(\mu)$ içinde @ex:bsp-l2-uniformly-convex örneği $\delta = 1 - \sqrt3/2 \approx 0.134$ verir. $L^4(\mu)$ içinde yukarıdaki ispat $\delta = 1 - (15/16)^{1/4} \approx 0.0160$ verir; bu daha küçüktür ama yine pozitiftir. $\ell^4$ uzayının $e_1$ ve $e_2$ birim vektörleri için $\lVert e_1 - e_2 \rVert_4 = 2^{1/4} \ge 1$ ve $\lVert \frac12 (e_1 + e_2) \rVert_4 = 2^{-3/4} \approx 0.595$ olur; bu değer $1 - \delta$'nın çok altındadır. $\ell^1$ içinde hiçbir $\delta > 0$ işe yaramaz. $x = e_1$ ve $y = \frac12 (e_1 + e_2)$ birim vektörleri için $\lVert x - y \rVert_1 = 1$ olur ve orta noktaları $(\frac34, \frac14, 0, \ldots)$'ın normu $1$'dir.
:::

## En yakın noktalar

::: theorem thm:bsp-nearest-point (En yakın noktalar)
$X$ düzgün dışbükey bir Banach uzayı, $C$ boş olmayan kapalı dışbükey bir alt küme ve $x \in X$ olsun. $\lVert x - c \rVert = \inf_{z \in C} \lVert x - z \rVert$ eşitliğini sağlayan tek bir $c \in C$ vardır.
:::

::: proof
$C$ yerine $C - x$ alın; o zaman $x = 0$ olur. $d = \inf_{z \in C} \lVert z \rVert$ olsun. $d = 0$ ise $0$, $C$'nin noktalarının limitidir, dolayısıyla $0 \in C$ olur ve normu $0$ olan tek nokta $0$'dır. $d > 0$ olsun ve $\lVert c_n \rVert \to d$ olacak şekilde $c_n \in C$ alın.

1. $(c_n)$ bir Cauchy dizisidir. $0 < \varepsilon \le 2$ olsun ve $\delta$, @def:bsp-uniformly-convex içinde $\varepsilon/(d + 1)$ değerine karşılık gelen sayı olsun. $n \ge N$ için $\lVert c_n \rVert < \min(d + 1, d/(1 - \delta))$ olacak şekilde $N$ alın. $m, n \ge N$ ve $r = \max(\lVert c_m \rVert, \lVert c_n \rVert)$ olsun. $\lVert c_m - c_n \rVert \ge \varepsilon$ olduğunu varsayın. O zaman $c_m/r$ ve $c_n/r$ birim yuvarın içindedir ve aralarındaki uzaklık en az $\varepsilon/r \ge \varepsilon/(d + 1)$'dir. Böylece $\lVert \frac12 (c_m + c_n) \rVert \le r (1 - \delta) < d$ olur. Ama $C$ dışbükey olduğundan $\frac12 (c_m + c_n) \in C$ ve normu en az $d$'dir. Demek ki $\lVert c_m - c_n \rVert < \varepsilon$ olur.
2. $X$ tam ve $C$ kapalı olduğundan $c_n \to c \in C$ ve $\lVert c \rVert = d$ olur.
3. $c' \in C$ de $\lVert c' \rVert = d$ koşulunu sağlıyor ve $c' \ne c$ ise, $c/d$ ve $c'/d$ vektörlerine uygulanan kesin dışbükeylik $\lVert \frac12 (c + c') \rVert < d$ verir, üstelik $\frac12 (c + c') \in C$ olur. Bu imkânsızdır, dolayısıyla $c$ tektir.
:::

::: lean thm:bsp-nearest-point
:::

$X$ bir Hilbert uzayı ise bu, @thm:lsp-projection teoreminin 1. maddesidir. Düzgün dışbükeylik olmadan teorem bozulur. Düzlemde $\lVert \cdot \rVert_1$ normuyla, $0 \le t \le 1$ için her $(t, t)$ noktası $(1, 0)$ noktasına $1$ uzaklıktadır ve bu yüzden bu noktaların her biri, $(1, 1)$ noktasından geçen doğru üzerinde $(1, 0)$ noktasına en yakın noktadır (@exr:bsp-l1-nearest). $c_0$ içinde varlık bile bozulur.

::: example ex:bsp-no-nearest ($c_0$ içinde en yakın nokta yok)
$c_0$ içinde $\varphi(x) = \sum_{k \ge 1} 2^{-k} x_k$ ve $C = \{ x \in c_0 : \varphi(x) = 1 \}$ olsun. $|\varphi(x)| \le \lVert x \rVert_\infty$ olduğundan $\varphi$ sınırlıdır, $C$ de kapalı ve dışbükeydir. Her $x \in C$ için $\lVert x \rVert_\infty > 1$ olur. Gerçekten, $1 = \varphi(x) \le \sum_k 2^{-k} |x_k| \le \lVert x \rVert_\infty$ olur ve ikinci adımdaki eşitlik her $k$ için $|x_k| = \lVert x \rVert_\infty$ gerektirir. $x \ne 0$ ve $x_k \to 0$ olduğundan bu sağlanmaz. Ama ilk $n$ terimi $t_n = 1/(1 - 2^{-n})$, geri kalanı $0$ olan $x^{(n)}$ noktası $C$ içindedir ve $\lVert x^{(n)} \rVert_\infty = t_n \to 1$ olur. Demek ki $0$'ın $C$'ye uzaklığı $1$'dir ve $C$'nin hiçbir noktasında bu uzaklığa ulaşılmaz.
:::

::: check chk:bsp-convexity
1. Düzlemde $x = (1, 0)$ ve $y = (0, 1)$ için $\lVert \frac34 x + \frac14 y \rVert_4$ değerini bulun ve onu $\lVert \frac34 x + \frac14 y \rVert_1$ ile karşılaştırın.
2. $\varepsilon = \frac12$ için $\ell^2$ ve $\ell^4$ içinde $\delta$ değerini bulun.
3. @thm:bsp-nearest-point teoreminin ispatında hangi adım $C$'nin dışbükey olduğunu kullanır?
:::
