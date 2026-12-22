---
title: Tamlama
source: content/N3-real-analysis/03-complete-spaces/05-cmpl-completion.md
source_hash: "f5d34159"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{Q}$ uzayı tam değildir, ama tam olan $\mathbb{R}$ uzayının içinde yer alır ve her gerçek sayı rasyonel sayıların bir limitidir. Bu kısım, her metrik uzayın aynı biçimde tam bir uzayın içinde yer aldığını ve daha büyük uzayın bir izometri farkıyla tek olduğunu gösterir.

::: definition def:cmpl-completion (Tamlama)
Tam bir $\widehat{X}$ metrik uzayı ile, görüntüsü $\iota(X)$ $\widehat{X}$ içinde yoğun olan bir $\iota \colon X \to \widehat{X}$ izometrik gömmesinin oluşturduğu çifte bir $X$ metrik uzayının bir **tamlama**sı (completion) denir.
:::

::: lean def:cmpl-completion
:::

Demek ki $\mathbb{Q}$'dan $\mathbb{R}$'ye içerme dönüşümüyle birlikte $\mathbb{R}$ uzayı, $\mathbb{Q}$'nun bir tamlamasıdır. Daha genel olarak, $X$ tam bir $Y$ uzayının alt kümesiyse $\overline{X}$ kapanışı @thm:cmpl-closed-subspace gereğince tamdır ve $X$ onun içinde yoğundur. Yani içerme dönüşümüyle birlikte $\overline{X}$, $X$'in bir tamlamasıdır. Bu, $(0, 1)$ için $[0, 1]$ tamlamasını verir. $\{ 1/n : n \ge 1 \}$ için ise aynı kümeye $0$ noktasının eklenmesiyle elde edilen kümeyi verir. Tam bir uzay kendi tamlamasıdır.

Elimizde daha büyük bir tam uzay yoksa bir tane kurarız. Fikir @fig:cmpl-opening içindeki resimden gelir: $X$'in bir boşluğu, ona yaklaşan Cauchy dizileriyle tanınır. Terimleri arasındaki uzaklık $0$'a yakınsarsa iki Cauchy dizisi aynı boşluğa yaklaşır, @fig:cmpl-completion-classes içindeki iki dizide olduğu gibi. Bu yüzden yeni nokta olarak Cauchy dizilerinin sınıflarını alırız. Aralarındaki uzaklık $0$'a yakınsayan iki dizi aynı sınıftadır.

::: figure fig:cmpl-completion-classes {fig=n3-cmpl-completion-classes width=1}
$n$'ye karşı, rasyonel sayıların iki Cauchy dizisi: $\sqrt 2$'ye aşağıdan yaklaşan $a_n$ terimleri nokta olarak, yukarıdan yaklaşan $b_n = a_n + 10^{1-n}$ terimleri halka olarak çizilmiştir. $b_n - a_n$ farkı $0$'a yakınsar, bu yüzden iki dizi denktir. $n = 3$'ten itibaren nokta ile halka bu ölçekte üst üste biner. $\mathbb{Q}$'nun tamlamasında ikisi de tek bir noktayı, $\sqrt 2$ sayısını temsil eder.
:::

## Kuruluş

$(X, d)$ bir metrik uzay olsun ve $\mathcal{C}$, $X$ içindeki Cauchy dizilerinin kümesi olsun. Bir lemmaya ihtiyacımız var.

::: lemma lem:cmpl-distance-limit (Cauchy dizilerinin uzaklıkları)
$(x_n)$ ve $(y_n)$, $X$ içinde Cauchy dizileriyse $d(x_n, y_n)$ gerçek sayıları bir Cauchy dizisi oluşturur, dolayısıyla bir limitleri vardır.
:::

::: proof
İki kez kullanılan ters üçgen eşitsizliğiyle (@prop:ms-reverse-triangle),
$$ |d(x_m, y_m) - d(x_n, y_n)| \le |d(x_m, y_m) - d(x_n, y_m)| + |d(x_n, y_m) - d(x_n, y_n)| \le d(x_m, x_n) + d(y_m, y_n) . $$
Sağ taraf, $m$ ve $n$ yeterince büyükse $\varepsilon$'dan küçüktür. Demek ki $(d(x_n, y_n))$ gerçek sayıların bir Cauchy dizisidir ve Cauchy ölçütü gereğince yakınsar.
:::

::: lean lem:cmpl-distance-limit
:::

$\mathcal{C}$ üzerinde, $d(x_n, y_n) \to 0$ olduğunda $(x_n) \sim (y_n)$ bağıntısını tanımlayın. Bu bağıntı yansıyan ve simetriktir. Geçişkenliği de $d(x_n, z_n) \le d(x_n, y_n) + d(y_n, z_n)$ üçgen eşitsizliğinden gelir. Yani bir denklik bağıntısıdır (@def:equivalence-relation). $\widehat{X} = \mathcal{C}/{\sim}$ bölüm kümesi olsun (@def:quotient-set) ve $(x_n)$ dizisinin sınıfını $[x_n]$ ile gösterin. İki sınıf için şunu tanımlayın:
$$ \widehat{d}\big([x_n], [y_n]\big) = \lim_{n \to \infty} d(x_n, y_n) . $$ {#eq:cmpl-completion-metric}
Limit @lem:cmpl-distance-limit gereğince vardır. Sınıflardan seçilen dizilere bağlı değildir: $(x'_n) \sim (x_n)$ ise $|d(x'_n, y_n) - d(x_n, y_n)| \le d(x'_n, x_n) \to 0$ olur ve aynısı ikinci yer için de geçerlidir. Yani $\widehat{d}$, @prop:well-defined-quotient-map anlamında, sınıf çiftleri üzerinde iyi tanımlı bir fonksiyondur. Son olarak $\iota(x)$, $x, x, x, \dots$ sabit dizisinin sınıfı olsun.

::: theorem thm:cmpl-completion-exists (Tamlamanın varlığı ve tekliği)
$X$ bir metrik uzay olsun.

1. $\widehat{d}$ fonksiyonu $\widehat{X}$ üzerinde bir metriktir ve $\iota$ dönüşümüyle birlikte $(\widehat{X}, \widehat{d})$, $X$'in bir tamlamasıdır.
2. $(Y, j)$, $X$'in ikinci bir tamlamasıysa $\varphi \circ \iota = j$ olacak biçimde $\widehat{X}$'ten $Y$ üzerine tek bir $\varphi$ izometrisi vardır.
:::

::: proof
Madde 1'i ispatlıyoruz. $\widehat{d}$ için metrik kuralları, $d$ için olanlardan limit alınarak çıkar: $\widehat{d} \ge 0$ olur, simetriktir ve üçgen eşitsizliği terimler için, dolayısıyla limitler için geçerlidir. $\widehat{d}([x_n], [y_n]) = 0$ ise $d(x_n, y_n) \to 0$ olur, yani iki sınıf eşittir. $\iota$ dönüşümü bir izometrik gömmedir, çünkü $\widehat{d}(\iota(x), \iota(y)) = \lim d(x, y) = d(x, y)$.

$\iota$'nın görüntüsü yoğundur. $\xi = [x_n]$ ve $\varepsilon > 0$ olsun ve $m, n \ge N$ için $d(x_m, x_n) < \varepsilon$ olacak biçimde $N$ seçin. $m \ge N$ için
$$ \widehat{d}(\iota(x_m), \xi) = \lim_{n \to \infty} d(x_m, x_n) \le \varepsilon . $$ {#eq:cmpl-iota-limit}
Böylece $\xi$ merkezli $2\varepsilon$ yarıçaplı yuvar $\iota(X)$ ile kesişir. Hatta $\widehat{X}$ içinde $\iota(x_m) \to \xi$ olur.

$\widehat{X}$ uzayı tamdır. $(\xi_k)$, $\widehat{X}$ içinde bir Cauchy dizisi olsun. $\iota(X)$ yoğun olduğundan $\widehat{d}(\iota(x_k), \xi_k) < 1/k$ olacak biçimde $x_k \in X$ seçebiliriz. O zaman
$$ d(x_k, x_l) = \widehat{d}(\iota(x_k), \iota(x_l)) < \tfrac1k + \widehat{d}(\xi_k, \xi_l) + \tfrac1l , $$
yani $(x_k)$, $X$ içinde bir Cauchy dizisidir. $\xi$ onun sınıfı olsun. @eq:cmpl-iota-limit gereğince $\iota(x_k) \to \xi$ olur, dolayısıyla $\widehat{d}(\xi_k, \xi) < 1/k + \widehat{d}(\iota(x_k), \xi) \to 0$. Yani $\xi_k \to \xi$.

Madde 2, sonraki kısmın genişleme teoreminden çıkar ve onu orada ispatlarız.
:::

::: lean thm:cmpl-completion-exists
:::

İspat, yeni noktaların ne olduğunu gösterir. $\xi = [x_n]$ sınıfı, $\iota(x_n)$ noktalarının $\widehat{X}$ içindeki limitidir. Yani $X$'in her Cauchy dizisi $\widehat{X}$ içinde tanımladığı sınıfa yakınsar. $X$ uzayı ancak ve ancak $\iota$ örten olduğunda, yani her sınıf sabit bir dizi içerdiğinde tamdır.

::: example ex:cmpl-completions (Tamlamalar)
1. $(0, 1)$ aralığının olağan metrikle tamlaması $[0, 1]$ aralığıdır. Yeni noktalar, $(1/n)$ dizisinin sınıfı olan $0$ ve $(1 - 1/n)$ dizisinin sınıfı olan $1$'dir.
2. $\mathbb{R}$'nin $|\arctan x - \arctan y|$ metriğiyle tamlaması iki nokta ekler: $(n)$ ve $(-n)$ dizilerinin sınıfları. $x \mapsto \arctan x$ dönüşümü bu uzayı, tam olan $[-\tfrac{\pi}{2}, \tfrac{\pi}{2}]$ uzayının yoğun alt kümesi $(-\tfrac{\pi}{2}, \tfrac{\pi}{2})$ üzerine götüren bir izometrik gömmedir. Dolayısıyla $[-\tfrac{\pi}{2}, \tfrac{\pi}{2}]$ bir tamlamadır.
3. $[a, b]$ üzerindeki polinomlar, düzgün uzaklıkla tam olan $C[a, b]$ uzayında, Weierstrass yaklaşım teoremi (@thm:weierstrass-approximation) gereğince yoğundur. Yani onların tamlaması $C[a, b]$'dir.
4. $C[0, 1]$'in $L^1$ uzaklığıyla tamlaması yeni bir uzaydır. Bölüm 13, bu uzayın noktalarını integrallenebilir fonksiyon sınıflarıyla özdeşleştirir.
:::

Kuruluş, $\widehat{X}$'i dizi sınıflarının bir kümesi olarak verir. Bu, boşlukları doldurulmuş bir uzay resminden çok uzaktır. Teoremin 2. maddesi, önemli olanın yalnızca bu resim olduğunu gösterir: herhangi iki tamlama, $X$'in kopyalarını sabit bırakan bir izometri farkıyla aynıdır. Uygulamada bir tamlama, örneklerdeki gibi, $X$'in yoğun bir alt küme olarak yer aldığı tam bir uzay bularak bulunur. Kuruluş ise yalnızca, bir tamlamanın var olduğunu bilmek için gereklidir.

::: check chk:cmpl-completion
1. $\mathbb{Q} \cap [0, 1]$ kümesinin ve olağan uzaklıkla $\{ 2^{-n} : n \ge 0 \}$ kümesinin bir tamlamasını bulun.
2. Kuruluşta, $\iota(x) = \iota(y)$ olmasının yalnızca $x = y$ için mümkün olduğunu gösterin.
3. $(x_n)$, $X$'in bir Cauchy dizisi ve $(x_{n_k})$ onun bir alt dizisi olsun. $[x_{n_k}] = [x_n]$ olduğunu gösterin.
:::
