---
title: Büzülme dönüşümleri ve sabit nokta teoremi
source: content/N3-real-analysis/08-contractions/01-cmap-banach.md
source_hash: "9d51e966"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f \colon X \to X$ dönüşümünün [sabit nokta]{.idx}sı, $f(p) = p$ olan bir $p$ noktasıdır. N1'deki büzülme dönüşümü, bir aralığın bütün uzaklıklarını $L < 1$ çarpanıyla küçülten bir dönüşümdür (@def:contraction). Tanım yalnızca uzaklığı kullanır, bu yüzden her metrik uzayda anlamlıdır.

::: definition def:cmap-contraction (Büzülme dönüşümü)
$(X, d)$ bir metrik uzay olsun. $0 \le L < 1$ olan ve şu koşulu sağlayan bir $L$ sayısı varsa $f \colon X \to X$ dönüşümüne **büzülme dönüşümü** (contraction mapping) ya da kısaca büzülme denir:
$$ d(f(x), f(y)) \le L \, d(x, y) \qquad \text{şu değerlerin her biri için: } x, y \in X . $$ {#eq:cmap-contraction}
Böyle bir $L$ sayısına $f$'nin bir büzülme sabiti denir.
:::

::: lean def:cmap-contraction
:::

Büzülme dönüşümü, sabiti $1$'den küçük olan bir Lipschitz dönüşümüdür (@def:mcont-lipschitz), bu yüzden süreklidir. @fig:cmap-shrinking-images içinde düzlemin bir büzülme dönüşümü bir daireyi daha küçük bir daireye, sonra yine daha küçüğüne götürür ve görüntüler tek bir noktada toplanır.

::: figure fig:cmap-shrinking-images {fig=n3-cmap-shrinking-images width=0.55}
Bir $D$ dairesi ve $f$ dönüşümü altındaki $f(D), \dots, f^5(D)$ görüntüleri. $f$, düzlemi orijin etrafında $40^\circ$ döndürür, $0.6$ çarpanıyla küçültür ve sonra $(1, 0.4)$ vektörüyle öteler. Yarıçaplar her adımda $0.6$ çarpanıyla küçülür ve daireler $f$'nin $p$ sabit noktasında toplanır.
:::

$f$'nin $n$ kopyasının bileşkesine $f^n$ yazarız; $f^0$ özdeşlik dönüşümüdür. Bir $x_0$ noktası için $x_n = f^n(x_0)$ dizisi, $x_0$'ın yinelemeler dizisidir ve $x_{n+1} = f(x_n)$ olur.

::: theorem thm:cmap-banach (Banach sabit nokta teoremi)
$(X, d)$ boş olmayan tam bir metrik uzay olsun ve $f \colon X \to X$, $L$ sabitli bir büzülme dönüşümü olsun. O zaman:

1. $f$'nin tek bir $p$ sabit noktası vardır;
2. her $x_0 \in X$ için $x_n = f^n(x_0)$ yinelemeleri $p$'ye yakınsar;
3. her $n$ için şu önsel sınır geçerlidir:
$$ d(x_n, p) \le \frac{L^n}{1 - L} \, d(x_0, x_1) . $$ {#eq:cmap-apriori}
:::

::: proof
$n \ge 1$ için @eq:cmap-contraction bize $d(x_n, x_{n+1}) = d(f(x_{n-1}), f(x_n)) \le L \, d(x_{n-1}, x_n)$ verir. Tümevarımla $d(x_n, x_{n+1}) \le L^n d(x_0, x_1)$ olur. $C = d(x_0, x_1)$ ve $r = L$ ile @prop:cmpl-geometric-steps gereğince $(x_n)$ bir Cauchy dizisidir ve $m > n$ için $d(x_n, x_m) \le L^n d(x_0, x_1)/(1 - L)$ olur. $X$ tam olduğundan $x_n$'nin bir $p$ limiti vardır.

$f$ sürekli olduğundan $f(x_n) \to f(p)$ olur. Ama $f(x_n) = x_{n+1} \to p$ ve bir dizinin en çok bir limiti vardır (@prop:mtop-limit-unique). Demek ki $f(p) = p$. $q$ ikinci bir sabit nokta ise $d(p, q) = d(f(p), f(q)) \le L \, d(p, q)$ olur. $L < 1$ olduğundan bu, $d(p, q) = 0$ yani $q = p$ demektir. Bu, madde 1 ve 2'yi ispatlar. Madde 3 için $d(x_n, x_m)$ sınırında, uzaklığın sürekliliğini kullanarak $m \to \infty$ alın.
:::

::: lean thm:cmap-banach
:::

Önsel sınır, istenen doğruluk için kaç adım gerektiğini önceden söyler. İkinci bir sınır yinelemenin son adımını kullanır ve çoğu zaman çok daha keskindir.

::: proposition prop:cmap-a-posteriori (Sonsal sınır)
$f$, $L$ ve $p$, @thm:cmap-banach içindeki gibi olsun. O zaman her $x \in X$ için
$$ d(x, p) \le \frac{d(x, f(x))}{1 - L} , $$ {#eq:cmap-distance-bound}
olur ve yinelemeler $n \ge 1$ için $d(x_n, p) \le \dfrac{L}{1 - L} \, d(x_{n-1}, x_n)$ eşitsizliğini sağlar.
:::

::: proof
Üçgen eşitsizliğiyle $d(x, p) \le d(x, f(x)) + d(f(x), f(p)) \le d(x, f(x)) + L \, d(x, p)$ olur. Son terimi sol tarafa alın ve $1 - L$'ye bölün. İkinci sınır için $d(x_n, p) = d(f(x_{n-1}), f(p)) \le L \, d(x_{n-1}, p)$ olur ve @eq:cmap-distance-bound, $x = x_{n-1}$ için $d(x_{n-1}, p) \le d(x_{n-1}, x_n)/(1 - L)$ verir.
:::

::: lean prop:cmap-a-posteriori
:::

@eq:cmap-distance-bound sınırı, yinelemeler üzerindeki sınırdan daha fazlasını söyler. $f$'nin yalnızca az hareket ettirdiği bir nokta sabit noktaya yakındır. Bu yüzden $d(x, f(x))$ değerinin büyüklüğü, kaynağı ne olursa olsun her yaklaşık çözümü test eder.

## Aralık durumu

$\mathbb{R}$'nin kapalı bir $I$ aralığı, tam olan $\mathbb{R}$ uzayının kapalı bir kümesidir, bu yüzden @thm:cmpl-closed-subspace gereğince tamdır. $X = I$ alınırsa @thm:cmap-banach ve @prop:cmap-a-posteriori, N1'deki @thm:contraction-fixed-point teoremini geri verir. N1, büzülme sabitlerini türevlerden buldu: $g$, $I$'yı kendi içine götürüyorsa ve $I$ üzerinde $|g'| \le L < 1$ ise $g$, $L$ sabitli bir büzülme dönüşümüdür (@prop:num-derivative-contraction).

$[0, 1]$ üzerinde $g = \cos$ için değerler $[\cos 1, 1] \subseteq [0, 1]$ içinde kalır ve $|g'| = |\sin| \le \sin 1 \approx 0.8415$ olur. @fig:cmap-opening, $x_0 = 0$ noktasından başlayan yinelemeleri gösterir ve @exr:cmap-cosine bunlar için iki sınırı karşılaştırır.

Aynı yöntem düzlemde de işler; maksimum normu $|(x, y)|_\infty = \max(|x|, |y|)$ ve onun verdiği uzaklık kullanılır.

::: example ex:cmap-plane-system (İki denklemli bir sistem)
Şu sistemi düşünün:
$$ x = \tfrac13 \sin(x + y) , \qquad y = \tfrac13 \cos(x - y) . $$
$\mathbb{R}^2$ üzerinde $f(x, y) = \big( \tfrac13 \sin(x + y), \tfrac13 \cos(x - y) \big)$ olsun. Sinüs ve kosinüs, $1$ sabitli Lipschitz fonksiyonlarıdır, bu yüzden
$$ \tfrac13 |\sin(x + y) - \sin(x' + y')| \le \tfrac13 \big( |x - x'| + |y - y'| \big) \le \tfrac23 \, |(x, y) - (x', y')|_\infty , $$
olur ve aynı sınır ikinci koordinat için de geçerlidir. Demek ki $f$, $(\mathbb{R}^2, d_\infty)$ tam uzayının $L = \tfrac23$ sabitli bir büzülme dönüşümüdür ve sistemin tek bir çözümü vardır. $(0, 0)$ noktasından birinci yineleme $(0, \tfrac13)$ olur, bu yüzden $10^{-6}$'dan küçük bir hata için önsel sınır $(\tfrac23)^n \le 10^{-6}$ ister, yani $n \ge 35$ gerekir. $2 \, d_\infty(x_{n-1}, x_n)$ sonsal sınırı $n = 14$'te $10^{-6}$'nın altına düşer. Çözüm, altı basamağa kadar $(0.154873, 0.328331)$'dir.
:::

## İki koşul

@thm:cmap-banach içindeki iki koşulun ikisi de önemlidir. $(0, 1]$ uzayında $f(x) = x/2$ dönüşümü $L = \tfrac12$ sabitli bir büzülme dönüşümüdür ve sabit noktası yoktur, çünkü yinelemeleri uzayın dışındaki $0$'a yakınsar. Uzay tam değildir.

$L < 1$ çarpanı bütün nokta çiftleri için aynı olmalıdır. $f$'nin her uzaklığı küçültmesi yetmez.

::: example ex:cmap-no-fixed-point (Uzaklıkları küçülten ama sabit noktası olmayan bir dönüşüm)
$\mathbb{R}$ üzerinde $f(x) = \sqrt{x^2 + 1}$ olsun. Türevi $x/\sqrt{x^2 + 1}$'in büyüklüğü $1$'den küçüktür, bu yüzden ortalama değer teoremi $x \ne y$ için $|f(x) - f(y)| < |x - y|$ verir. Ama her $x$ için $f(x) > |x| \ge x$ olduğundan $f$'nin sabit noktası yoktur. $x$ ve $y$ sonsuza ıraksarken $|f(x) - f(y)|/|x - y|$ oranı $1$'e yakınsar, bu yüzden $L < 1$ olan hiçbir sabit işe yaramaz.
:::

@sec:cmap-beyond, kompakt bir uzayda $d(f(x), f(y)) < d(x, y)$ gibi daha zayıf bir koşulun yeterli olduğunu gösterir. Bölüm 6, $[0, 1]$'in kendi içine giden her sürekli dönüşümü için uzaklıklarla ilgili hiçbir koşul olmadan bir sabit nokta buldu (@ex:mcon-fixed-point). O ispat ne tekliği ne de noktayı bulma yöntemini verir. Büzülme ilkesi ikisini de verir, bir hata sınırını da.

::: check chk:cmap-banach
1. $f(x) = x/2 + 1$, $\mathbb{R}$'nin bir büzülme dönüşümü müdür? Sabit noktasını ve $f^n(0)$ değerini bulun.
2. $f(x) = x^2$, $[0, \tfrac13]$'ün bir büzülme dönüşümü müdür? $[0, 1]$'in?
3. $L = \tfrac12$ sabitli bir büzülme dönüşümü $x$ noktasını $d(x, f(x)) = 10^{-3}$ kadar hareket ettiriyor. $x$'ten sabit noktaya olan uzaklığı sınırlayın.
:::
