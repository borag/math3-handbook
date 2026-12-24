---
title: Metrik uzayda Cauchy dizileri
source: content/N3-real-analysis/03-complete-spaces/01-cmpl-cauchy.md
source_hash: "654e3dd9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dizi, terimleri bir noktaya yaklaştığında yakınsar. Cauchy dizisinin tanımı daha azını ister: terimler birbirine yaklaşmalıdır. Tanım bir limitten söz etmez, bu yüzden aday bir nokta bilmeden, uzayın içinde kontrol edebiliriz. Bu bölümde $(X, d)$ bir metrik uzaydır.

::: definition def:cmpl-cauchy (Cauchy dizisi)
Her $\varepsilon > 0$ için, şu koşulu sağlayan bir $N$ varsa, $X$ içindeki bir $(x_n)$ dizisine **Cauchy dizisi** (Cauchy sequence) denir:
$$ d(x_m, x_n) < \varepsilon \quad \text{şu değerlerin her biri için: } m, n \ge N . $$
:::

::: lean def:cmpl-cauchy
:::

$\mathbb{R}$ üzerindeki olağan uzaklık için bu, N1'in tanımıdır (@def:cauchy-sequence). Sözle söylersek, dizinin $N$'den itibaren kuyruğunun çapı en çok $\varepsilon$'dur. Özellikle $n \ge N$ olan bütün $x_n$ terimleri, @fig:cmpl-cauchy-tail içindeki gibi, $x_N$ merkezli $\varepsilon$ yarıçaplı yuvarın içinde yer alır.

::: figure fig:cmpl-cauchy-tail {fig=n3-cmpl-cauchy-tail width=0.6}
Düzlemde bir Cauchy dizisi. Terimler bir noktanın çevresinde döner ve ona yaklaşır. $N$ indisinden itibaren bütün terimler, $x_N$ merkezli $\varepsilon$ yarıçaplı gölgeli yuvarın içinde yer alır. Daha küçük bir $\varepsilon$ için daha sonraki bir $N$ işe yarar.
:::

Gerçek sayıların Cauchy dizileri hakkındaki ilk olgular, aynı ispatlarla her metrik uzayda geçerlidir.

::: proposition prop:cmpl-cauchy-bounded (Cauchy dizileri ve limitler)
$(x_n)$, $X$ içinde bir dizi olsun.

1. $(x_n)$ yakınsaksa Cauchy dizisidir.
2. $(x_n)$ bir Cauchy dizisiyse terimlerinin kümesi sınırlıdır.
3. $(x_n)$ bir Cauchy dizisiyse ve bir alt dizisi $x$'e yakınsıyorsa $x_n \to x$ olur.
:::

::: proof
Madde 1 için $x_n \to x$ ve $\varepsilon > 0$ olsun. $n \ge N$ için $d(x_n, x) < \varepsilon/2$ olacak şekilde bir $N$ vardır. $m, n \ge N$ için üçgen eşitsizliği $d(x_m, x_n) \le d(x_m, x) + d(x, x_n) < \varepsilon$ verir.

Madde 2 için $\varepsilon = 1$ alın ve bunun için işe yarayan bir $N$ seçin. O zaman $n \ge N$ için $d(x_n, x_N) < 1$ olur. $r$, $1$'den büyük olsun ve $n < N$ olan sonlu sayıdaki $d(x_n, x_N)$ sayılarının her birinden de büyük olsun. Bütün terimler $B(x_N, r)$ içinde yer alır.

Madde 3 için $x_{n_k} \to x$ ve $\varepsilon > 0$ olsun. $m, n \ge N$ için $d(x_m, x_n) < \varepsilon/2$ olacak şekilde $N$'yi, sonra $n_k \ge N$ ve $d(x_{n_k}, x) < \varepsilon/2$ olacak şekilde $k$'yi seçin. $n \ge N$ için $d(x_n, x) \le d(x_n, x_{n_k}) + d(x_{n_k}, x) < \varepsilon$ buluruz.
:::

::: lean prop:cmpl-cauchy-bounded
:::

Madde 1'in karşıtı birçok uzayda bozulur ve bu bozulma bölümün konusudur.

::: example ex:cmpl-cauchy-examples (Limiti olan ve olmayan Cauchy dizileri)
1. Olağan uzaklıkla $\mathbb{Q}$ içinde, $a_n$ sayısı, @fig:cmpl-opening içindeki gibi, $\sqrt 2$'nin noktadan sonra $n - 1$ basamaklı, aşağıdan ondalık yaklaşımı olsun. $m \ge n$ için $a_n \le a_m < a_n + 10^{1 - n}$ olur, dolayısıyla $|a_m - a_n| < 10^{1-n}$ ve $(a_n)$, $\mathbb{Q}$'nun bir Cauchy dizisidir. $\mathbb{R}$ içinde $\sqrt 2$'ye yakınsar. $\mathbb{Q}$ içinde bir $q$ limiti olsaydı, $q$ aynı zamanda $\mathbb{R}$ içindeki limiti de olurdu ve limitin tekliğinden $q = \sqrt 2$ çıkardı. Bu, @thm:no-rational-square-two ile çelişir. Demek ki $(a_n)$'nin $\mathbb{Q}$ içinde limiti yoktur.
2. Ayrık bir uzayda $\varepsilon = 1$ alın. O zaman bir Cauchy dizisinde $m, n \ge N$ için $d(x_m, x_n) < 1$, yani $x_m = x_n$ olur. Demek ki Cauchy dizileri, bir yerden itibaren sabit olan dizilerdir ve her biri yakınsar.
3. 2-adik uzaklıkla $\mathbb{Q}$ içinde, @ex:ms-2-adic-series içindeki $s_n = 2^n - 1$ kısmi toplamları için $m > n$ olduğunda $|s_m - s_n|_2 = |2^n (2^{m - n} - 1)|_2 = 2^{-n}$ olur. Demek ki $(s_n)$ bir Cauchy dizisidir ve $-1$'e yakınsar.
4. $\mathbb{R}$ üzerinde $d(x, y) = |\arctan x - \arctan y|$ metriğini alın. $x_n = n$ dizisi için $m, n \ge N$ iken $d(x_m, x_n) \le \tfrac{\pi}{2} - \arctan N$ olur, dolayısıyla dizi $d$ için bir Cauchy dizisidir. Limiti yoktur: bir $x$ limiti için $\arctan n \to \arctan x$ gerekirdi, oysa $\arctan n \to \tfrac{\pi}{2}$ ve $\arctan x < \tfrac{\pi}{2}$'dir.
:::

Madde 4, Cauchy dizilerinin yalnızca metriğin açık kümelerine değil, metriğin kendisine de bağlı olduğunu gösterir. Oradaki $d$ metriği olağan metriğe denktir (@exr:mtop-arctan-metric), dolayısıyla iki metriğin yakınsak dizileri aynıdır, ama $x_n = n$ yalnızca $d$ için bir Cauchy dizisidir. Karşılaştırılabilir metrikler daha iyi davranır. @eq:ms-comparable içindeki gibi $c\, d \le d' \le C\, d$ ise $d'(x_m, x_n) < \varepsilon$ sonucu $d(x_m, x_n) < \varepsilon / C$ koşulundan çıkar. Demek ki $d$ için her Cauchy dizisi $d'$ için de bir Cauchy dizisidir ve karşıtı da aynı biçimde geçerlidir. Özellikle $\mathbb{R}^m$ üzerindeki $d_1$, $d_2$ ve $d_\infty$ metriklerinin Cauchy dizileri aynıdır.

Adımları geometrik bir dizi gibi küçülen bir dizi, bir Cauchy dizisidir. Bu test çoğu zaman özelliği ispatlamanın en hızlı yoludur ve @sec:cmpl-reals-padics kısmındaki 5-adik sayılarda ve Bölüm 8'deki büzülme dönüşümlerinde yeniden karşımıza çıkar.

::: proposition prop:cmpl-geometric-steps (Geometrik adımlar)
$C \ge 0$ ve $0 \le r < 1$ olsun ve her $n$ için $d(x_n, x_{n+1}) \le C r^n$ olsun. O zaman $(x_n)$ bir Cauchy dizisidir ve $m > n$ için $d(x_n, x_m) \le C r^n / (1 - r)$ olur.
:::

::: proof
$m > n$ için $m - n - 1$ kez uygulanan üçgen eşitsizliği ve geometrik serinin toplamı şunu verir:
$$ d(x_n, x_m) \le \sum_{k=n}^{m-1} d(x_k, x_{k+1}) \le C \sum_{k=n}^{m-1} r^k \le \frac{C r^n}{1 - r} . $$
Sağ taraf $n \to \infty$ iken $0$'a yakınsar. Bu yüzden her $\varepsilon > 0$ için bir $N$, $C r^N / (1 - r) < \varepsilon$ koşulunu sağlar ve o zaman $m > n \ge N$ için $d(x_n, x_m) < \varepsilon$ olur.
:::

::: lean prop:cmpl-geometric-steps
:::

Test, adımlar için toplamı sonlu olan bir sınır ister. Küçük adımlar yetmez: harmonik serinin $1 + \tfrac12 + \dots + \tfrac1n$ kısmi toplamlarının adımları $\tfrac{1}{n+1} \to 0$ olur, ama bu toplamlar $\mathbb{R}$'nin bir Cauchy dizisi değildir.

::: check chk:cmpl-cauchy
1. $x_n = \sqrt n$ dizisi $\mathbb{R}$'nin bir Cauchy dizisi midir? Adımları olan $\sqrt{n+1} - \sqrt n$ sayıları $0$'a yakınsar.
2. 3-adik uzaklıkla $\mathbb{Q}$ içinde $x_n = 3^n$ bir Cauchy dizisi midir? $y_n = 3^{-n}$ dizisi bir Cauchy dizisi midir?
3. Düzgün uzaklıkla $C[0, 1]$ içinde, @prop:cmpl-geometric-steps ya da doğrudan bir sınır kullanarak $f_n(x) = \sum_{k=1}^n x^k / k!$ dizisinin bir Cauchy dizisi olduğunu gösterin.
:::
