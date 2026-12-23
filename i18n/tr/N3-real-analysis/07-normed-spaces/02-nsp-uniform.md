---
title: Dönüşümlerin düzgün yakınsaklığı
source: content/N3-real-analysis/07-normed-spaces/02-nsp-uniform.md
source_hash: "f5204e53"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1, $D \subseteq \mathbb{R}$ kümesi üzerindeki gerçek fonksiyonlar için düzgün yakınsaklığı tanımladı. Tanım yalnızca iki değer arasındaki $|f_n(x) - f(x)|$ uzaklığını kullanır. Bu yüzden herhangi bir kümeden herhangi bir metrik uzaya giden dönüşümler için de çalışır. $\mathbb{R}^m$ içindeki eğriler ya da değerlerini bir fonksiyon uzayında alan dönüşümler buna örnektir.

::: definition def:nsp-uniform-convergence (Düzgün yakınsaklık)
$X$ bir küme, $(Y, d)$ bir metrik uzay ve $f_n, f \colon X \to Y$ olsun. Her $\varepsilon > 0$ için şu koşulu sağlayan bir $N$ varsa $(f_n)$ dizisi $X$ üzerinde $f$'ye **düzgün yakınsar** (converges uniformly):
$$ d\big( f_n(x), f(x) \big) < \varepsilon \quad \text{şu değerlerin her biri için: } n \ge N \text{ ve } x \in X . $$
Her $x \in X$ için $Y$ içinde $f_n(x) \to f(x)$ oluyorsa dizi $f$'ye [noktasal]{.idx} yakınsar.
:::

::: lean def:nsp-uniform-convergence
:::

N1'de olduğu gibi $N$, $\varepsilon$'a bağlıdır, $x$'e bağlı değildir. Düzgün yakınsaklık, aynı limite noktasal yakınsaklığı verir. Değerlerini bir normlu $Y$ uzayında alan dönüşümler için koşul $\sup_{x \in X} \lVert f_n(x) - f(x) \rVert \to 0$ biçiminde yazılır. Sınırlı gerçek fonksiyonlar için bu koşul, Bölüm 1'deki $B(X)$ uzayında, dolayısıyla @ex:nsp-normed-spaces içindeki normlu $B(X)$ uzayında $f_n \to f$ olduğunu söyler.

Sup normlu sınırlı fonksiyonlar uzayında düzgün yakınsaklık, noktaların yakınsamasıdır ve $B(f, \varepsilon)$ yuvarının bir resmi vardır. Yuvar, grafikleri $f$'nin grafiği çevresinde yarı genişliği $\varepsilon$ olan bir bantta kalan fonksiyonların kümesidir. Burada “kalmak”, $\sup |g - f| < \varepsilon$ anlamındadır. @fig:nsp-function-ball, $C[0, 1]$ içindeki yuvarı gösteriyor.

::: figure fig:nsp-function-ball {fig=n3-nsp-function-ball width=0.6}
$C[0, 1]$ içinde $f$ çevresindeki $\varepsilon = 0.15$ yarıçaplı yuvar, $f$'nin grafiği çevresinde bir tüptür. $g$ fonksiyonu yuvarın içindedir. Kesikli çizilen $h$ fonksiyonu $x = 0.7$ yakınında tüpten çıkar. Bu yüzden $h$ çoğu noktada $f$'ye yakın olsa da $\lVert h - f \rVert_\infty > \varepsilon$ olur.
:::

Aşağıdaki iki örnekte düzgün yakınsaklık iki farklı biçimde bozulur. Birincide limit sıçrar. İkincide limit süreklidir ama fonksiyonlar ondan uzaklaşır.

::: example ex:nsp-two-failures (Noktasal ama düzgün değil)
1. $[0, 1]$ üzerinde $f_n(x) = x^n$ olsun. @fig:nsp-power-functions içinde görüldüğü gibi limit, $x < 1$ için $0$, $x = 1$ için $1$'dir. Her $n$ için $1$'e yakın $x$ noktalarında $x^n > \tfrac12$ olur, bu yüzden $\sup_{x < 1} |f_n(x) - 0| = 1$. Yakınsama ne $[0, 1]$ üzerinde ne de $[0, 1)$ üzerinde düzgündür. $a < 1$ olmak üzere $[0, a]$ üzerinde sup değeri $a^n \to 0$ olur ve orada yakınsama düzgündür.
2. $b$, $[0, 1]$ üzerinde yüksekliği $1$ olan çadır olsun: orada $b(x) = 1 - |2x - 1|$, başka yerde $b = 0$. $\mathbb{R}$ üzerinde $f_n(x) = b(x - n)$ olsun. Sabit bir $x$ alındığında her $n > x$ için $f_n(x) = 0$ olur, dolayısıyla $f_n$ noktasal olarak $0$'a yakınsar. Ama $f_n(n + \tfrac12) = 1$ olduğundan her $n$ için $\lVert f_n - 0 \rVert_\infty = 1$ olur. @fig:nsp-moving-bump içinde görüldüğü gibi tümsek sağa kayar ve hiç düzleşmez.
:::

::: figure fig:nsp-power-functions {fig=n3-nsp-power-functions width=0.55}
$[0, 1]$ üzerinde $x$, $x^2$, $x^4$, $x^8$ ve $x^{32}$ kuvvetleri. Noktasal limitleri $[0, 1)$ üzerinde $0$, $1$ noktasında $1$'dir. Bu limit kalın doğru parçası ve içi dolu noktayla çizilmiştir. Her kuvvet, $x$ değeri $1$'e varmadan $\tfrac12$'nin üstüne çıkar.
:::

::: figure fig:nsp-moving-bump {fig=n3-nsp-moving-bump width=0.8}
$n = 0, 1, 2, 3$ için $f_n(x) = b(x - n)$ kayan tümseği. Noktalı $x = 2.3$ noktasında $n \ge 3$ için değerler $0$'dır. Her $f_n$ fonksiyonunun yüksekliği $1$'dir, bu yüzden $f_n$ ile $0$ arasındaki düzgün uzaklık $1$'dir.
:::

Birinci örnek düzgün yakınsayamaz, çünkü sürekli dönüşümlerin düzgün limiti süreklidir. N1'deki ispat kelimesi kelimesine buraya taşınır.

::: theorem thm:nsp-uniform-limit (Sürekli dönüşümlerin düzgün limitleri)
$X$ ve $Y$ metrik uzaylar olsun ve $f_n \colon X \to Y$ dizisi $f$'ye düzgün yakınsasın. Her $f_n$, $a \in X$ noktasında sürekliyse $f$ de $a$ noktasında süreklidir. Özel olarak, sürekli dönüşümlerin düzgün limiti sürekli bir dönüşümdür.
:::

::: proof
$\varepsilon > 0$ olsun. $d(f_n(x), f(x)) < \varepsilon/3$ eşitsizliğini her $x \in X$ için sağlayan bir $n$ seçin. $f_n$, $a$ noktasında sürekli olduğundan $d(x, a) < \delta$ iken $d(f_n(x), f_n(a)) < \varepsilon/3$ olacak şekilde bir $\delta > 0$ vardır. Böyle $x$ için üçgen eşitsizliği şunu verir:
$$ d\big( f(x), f(a) \big) \le d\big( f(x), f_n(x) \big) + d\big( f_n(x), f_n(a) \big) + d\big( f_n(a), f(a) \big) < \varepsilon . $$
:::

::: lean thm:nsp-uniform-limit
:::

$a$ noktasındaki süreklilik yalnızca $a$ yakınındaki değerleri gerektirir. Bu yüzden teorem, $X$'in her noktasının, üzerinde $f_n \to f$ düzgün olan bir yuvarı varsa da geçerlidir. $\sum x^k$ geometrik serisi her $r < 1$ için $[-r, r]$ üzerinde düzgün yakınsar, çünkü orada $x^n$ teriminden sonraki kuyruk en çok $r^{n+1}/(1 - r)$ olur. Seri $(-1, 1)$ üzerinde düzgün yakınsamaz, çünkü toplamı $1/(1 - x)$ orada sınırlı değildir. $(-1, 1)$ aralığının her noktası bir $[-r, r]$ aralığının içindedir, dolayısıyla toplam $(-1, 1)$ üzerinde süreklidir.

Limitini bilmeden bir dizinin düzgün yakınsadığını göstermek için bir Cauchy koşuluna ihtiyacımız vardır.

::: definition def:nsp-uniformly-cauchy (Düzgün Cauchy dizisi)
$X$ bir küme ve $(Y, d)$ bir metrik uzay olsun. Her $\varepsilon > 0$ için şu koşulu sağlayan bir $N$ varsa $f_n \colon X \to Y$ dönüşümlerinin dizisine **düzgün Cauchy dizisi** (uniformly Cauchy sequence) denir:
$$ d\big( f_n(x), f_m(x) \big) < \varepsilon \quad \text{şu değerlerin her biri için: } m, n \ge N \text{ ve } x \in X . $$
:::

::: lean def:nsp-uniformly-cauchy
:::

::: proposition prop:nsp-uniformly-cauchy (Düzgün Cauchy dizileri yakınsar)
$X$ bir küme ve $Y$ tam bir metrik uzay olsun. $f_n \colon X \to Y$ dönüşümlerinin bir dizisi ancak ve ancak düzgün Cauchy ise bir dönüşüme düzgün yakınsar.
:::

::: proof
$f_n \to f$ düzgünse $n \ge N$ için $d(f_n(x), f(x)) < \varepsilon/2$ olacak şekilde $N$ alın ve üçgen eşitsizliğini kullanın. Tersine, $(f_n)$ düzgün Cauchy olsun. Her $x$ için $(f_n(x))$ dizisi $Y$ içinde bir Cauchy dizisidir. $Y$ tam olduğundan bu dizinin bir $f(x)$ limiti vardır. $\varepsilon > 0$ olsun ve $N$'yi tanımdaki gibi alın. $n \ge N$ ve $x \in X$ sabit olsun. Her $m \ge N$ için
$$ d\big( f_n(x), f(x) \big) \le d\big( f_n(x), f_m(x) \big) + d\big( f_m(x), f(x) \big) < \varepsilon + d\big( f_m(x), f(x) \big) . $$
Son terim $m \to \infty$ iken $0$'a yakınsar, dolayısıyla $d(f_n(x), f(x)) \le \varepsilon$ olur. Bu, her $n \ge N$ ve her $x$ için geçerlidir. Demek ki $f_n \to f$ düzgündür.
:::

::: lean prop:nsp-uniformly-cauchy
:::

İspat, @thm:cmpl-bounded-functions ispatında $\mathbb{R}$ yerine $Y$ konularak elde edilir. Dönüşümlerin sınırlı olması gerekmez ve $\mathbb{R}$'nin tamlığının yerini $Y$'nin tamlığı alır. @exr:mcont-hilbert-curve içindeki Hilbert eğrisi, $[0, 1]$ aralığından tam $\mathbb{R}^2$ uzayına giden dönüşümlerin bu türden bir düzgün limitidir.

::: check chk:nsp-uniform
1. $\mathbb{R}$ üzerinde $f_n(x) = x/(1 + n x^2)$ olsun. $\lVert f_n \rVert_\infty$ değerini bulun ve $f_n \to 0$ yakınsamasının düzgün olup olmadığına karar verin.
2. $t \in [0, 1]$ için $\gamma_n(t) = \big( t, \tfrac1n \sin(n t) \big)$ olsun. Bu, $d_2$ ile $\mathbb{R}^2$ içine giden bir dönüşümdür. $\gamma_n$ düzgün yakınsar mı? Yakınsarsa neye?
3. @ex:nsp-two-failures içindeki kayan tümsek düzgün Cauchy midir?
:::
