---
title: Normlu uzaylar
source: content/N3-real-analysis/07-normed-spaces/01-nsp-normed.md
source_hash: "1b19a6db"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'deki metriklerin çoğu tek bir biçimdedir. $\mathbb{R}^n$ üzerinde, $\ell^1$, $\ell^2$ ve $\ell^\infty$ üzerinde ve $B(X)$ üzerinde, $x$ noktasından $y$ noktasına uzaklık $x - y$ farkının uzunluğudur. Bir farktan söz etmek için noktaların toplanmasına ve çıkarılmasına, bir uzunluktan söz etmek için de ona ilişkin bir kurala ihtiyacımız var.

Gerçek bir [vektör uzayı]{.idx}, bir $x + y$ toplamı ve $c$ gerçek sayıları için bir $cx$ çarpımı olan, $\mathbb{R}^n$ vektörlerinin kurallarına uyan bir $V$ kümesidir. Toplama birleşmeli ve değişmelidir, $x + 0 = x$ olan bir sıfır vektörü $0$ vardır ve her $x$'in $x + (-x) = 0$ eşitliğini sağlayan bir $-x$ negatifi vardır. Çarpma $c(x + y) = cx + cy$, $(c + c')x = cx + c'x$, $c(c'x) = (cc')x$ ve $1x = x$ eşitliklerini sağlar. Bir $X$ kümesi üzerindeki gerçek fonksiyonlar, $(f + g)(x) = f(x) + g(x)$ toplamı ve $(cf)(x) = c f(x)$ katı ile bir vektör uzayı oluşturur. Gerçek diziler de öyledir, çünkü bunlar $\{ 1, 2, 3, \dots \}$ üzerindeki fonksiyonlardır. Bir vektör uzayının, $0$'ı içeren ve toplam ile katlar altında kapalı olan bir alt kümesi, aynı işlemlerle bir vektör uzayıdır, yani bir [alt uzay]{.idx}dır.

::: definition def:nsp-normed-space (Normlu uzay)
Gerçek bir $V$ vektör uzayı üzerinde bir [norm]{.idx}, her $x, y \in V$ ve $c \in \mathbb{R}$ için şu üç özelliğe sahip, $V$'den $\mathbb{R}$'ye giden bir $x \mapsto \lVert x \rVert$ fonksiyonudur:

1. $\lVert x \rVert \ge 0$ olur ve $\lVert x \rVert = 0$ eşitliği yalnızca $x = 0$ için geçerlidir;
2. $\lVert c x \rVert = |c| \, \lVert x \rVert$;
3. $\lVert x + y \rVert \le \lVert x \rVert + \lVert y \rVert$.

Normu olan bir vektör uzayına **normlu uzay** (normed space) denir.
:::

::: lean def:nsp-normed-space
:::

Üçüncü özellik üçgen eşitsizliğidir. İkinci özellik $\lVert 0 \rVert = 0$ ve $\lVert -x \rVert = \lVert x \rVert$ sonuçlarını verir.

::: proposition prop:nsp-norm-metric (Bir normun metriği)
$V$ bir normlu uzay olsun. O zaman $d(x, y) = \lVert x - y \rVert$, $V$ üzerinde bir metriktir. Her $x, y, z \in V$ ve $c \in \mathbb{R}$ için
$$ d(x + z, y + z) = d(x, y) , \qquad d(cx, cy) = |c| \, d(x, y) , \qquad \big| \lVert x \rVert - \lVert y \rVert \big| \le \lVert x - y \rVert . $$
:::

::: proof
Normun birinci özelliği $d(x, y) \ge 0$ verir ve eşitlik yalnızca $x = y$ için geçerlidir. $y - x = (-1)(x - y)$ olduğundan ikinci özellik simetriyi verir. $x - z = (x - y) + (y - z)$ olduğundan üçüncü özellik üçgen eşitsizliğini verir. $d$ için olan iki kural $(x + z) - (y + z) = x - y$ ve $cx - cy = c(x - y)$ eşitliklerinden çıkar. Son olarak $\lVert x \rVert \le \lVert x - y \rVert + \lVert y \rVert$ olur ve aynısı $x$ ile $y$ yer değiştirince de geçerlidir.
:::

::: lean prop:nsp-norm-metric
:::

Demek ki her normlu uzay bir metrik uzaydır ve Bölüm 2 ile 6 arasındaki bütün kavramlar ona uygulanır: açık kümeler, limitler, Cauchy dizileri, kompakt kümeler. Bir $x_n$ dizisi ancak ve ancak $\lVert x_n - x \rVert \to 0$ ise $x$'e yakınsar. Önermenin son eşitsizliği, normun $1$ sabitli bir Lipschitz fonksiyonu olduğunu söyler.

::: example ex:nsp-normed-spaces (Dizilerin ve fonksiyonların normlu uzayları)
1. $\lVert x \rVert_1 = \sum |x_k|$, $\lVert x \rVert_2 = (\sum x_k^2)^{1/2}$ ya da $\lVert x \rVert_\infty = \max |x_k|$ ile $\mathbb{R}^n$ uzayı.
2. @def:ms-sequence-spaces içindeki normlarla $\ell^1$, $\ell^2$ ve $\ell^\infty$ uzayları ve @exr:ms-lp-spaces içindeki normla $1 \le p \le \infty$ için $\ell^p$. Norm için üçgen eşitsizliği, $\ell^p$'nin iki dizisinin toplamının $\ell^p$ içinde kaldığını gösterir, dolayısıyla $\ell^p$, bütün dizilerin uzayının bir alt uzayıdır.
3. Bir $X$ kümesi üzerindeki sınırlı fonksiyonların $B(X)$ uzayı, $\lVert f \rVert_\infty = \sup_X |f|$ normuyla (@thm:ms-uniform-distance).
4. $K$ kompakt bir metrik uzay olsun. @thm:mcont-extreme-value gereğince her sürekli $f \colon K \to \mathbb{R}$ sınırlıdır ve sürekli fonksiyonların toplamları ile katları süreklidir. Böylece sürekli fonksiyonlar, $\lVert f \rVert_\infty = \max_K |f|$ normuyla $B(K)$'nin bir $C(K)$ alt uzayını oluşturur. $K = [a, b]$ için bu, $C[a, b]$ uzayıdır.
5. $\lVert f \rVert_1 = \int_a^b |f|$ normuyla $C[a, b]$ uzayı. Metriği, @prop:ms-l1-distance içindeki $L^1$ uzaklığıdır.
6. $0$'a yakınsayan diziler $\ell^\infty$'un bir $c_0$ alt uzayını oluşturur. Yalnızca sonlu sayıda terimi $0$'dan farklı olan diziler daha küçük bir $c_{00}$ alt uzayını oluşturur. İkisi de $\lVert \cdot \rVert_\infty$ normunu taşır.
7. $[a, b]$ üzerinde sürekli türevi olan fonksiyonlar bir $C^1[a, b]$ vektör uzayı oluşturur. Bu uzay sup normunu, ayrıca $\lVert f \rVert_{C^1} = \lVert f \rVert_\infty + \lVert f' \rVert_\infty$ normunu taşır.
:::

Bir vektör uzayı üzerindeki her metriğin bir normdan geldiği doğru değildir. @prop:nsp-norm-metric gereğince, bir normun metriği $x \mapsto cx$ altında $|c|$ çarpanıyla büyür. $\mathbb{R}$ üzerindeki ayrık metrik için $d(2, 0) = 1 = d(1, 0)$ olduğundan hiçbir normdan gelmez. @exr:ms-truncated-metric içindeki, değerleri $1$'in altında kalan $|x - y|/(1 + |x - y|)$ sınırlı metriği de gelmez.

Normlu bir uzayın işlemleri sürekli dönüşümlerdir. Bu, toplamlarda ve katlarda limite geçmemize izin verir.

::: proposition prop:nsp-operations (İşlemler süreklidir)
$V$ bir normlu uzay olsun. $V$ içinde $x_n \to x$ ve $y_n \to y$ ise ve $\mathbb{R}$ içinde $c_n \to c$ ise, $x_n + y_n \to x + y$ ve $c_n x_n \to c x$ olur. $V$'nin bir alt uzayının kapanışı bir alt uzaydır.
:::

::: proof
Üçgen eşitsizliği $\lVert (x_n + y_n) - (x + y) \rVert \le \lVert x_n - x \rVert + \lVert y_n - y \rVert \to 0$ verir. Katlar için
$$ \lVert c_n x_n - c x \rVert \le |c_n| \, \lVert x_n - x \rVert + |c_n - c| \, \lVert x \rVert . $$
$|c_n|$ sayıları sınırlıdır, bu yüzden sağ taraf $0$'a yakınsar. $W$ bir alt uzay olsun ve $x, y$ onun kapanışında yer alsın. @thm:mtop-closure-limits gereğince, $x_n, y_n \in W$ olacak biçimde $x_n \to x$ ve $y_n \to y$ vardır. O zaman $W$ içindeki $x_n + y_n$ ve $c x_n$, $x + y$ ve $c x$'e yakınsar, dolayısıyla bunlar kapanışta yer alır.
:::

::: lean prop:nsp-operations
:::

## Yuvarlar ve denk normlar

Normlu bir uzayda her yuvar, birim yuvarın bir kopyasıdır. @prop:nsp-norm-metric içindeki iki kural gereğince $y \mapsto x + r y$ dönüşümü $B(0, 1)$'i $B(x, r)$ üzerine gönderir. Birim yuvar, herhangi iki noktası arasındaki doğru parçasını da içerir: $\lVert x \rVert, \lVert y \rVert < 1$ ve $0 \le t \le 1$ ise
$$ \lVert t x + (1 - t) y \rVert \le t \lVert x \rVert + (1 - t) \lVert y \rVert < 1 . $$
Yani birim yuvarın biçimi, normun bütün bilgisini taşır. @fig:nsp-unit-balls-sequences, $\ell^1$, $\ell^2$ ve $\ell^\infty$ uzaylarının kapalı birim yuvarlarının, yalnızca iki terimi $0$'dan farklı olan noktalarını gösterir.

::: figure fig:nsp-unit-balls-sequences {fig=n3-nsp-unit-balls-sequences width=0.45}
$\ell^1$ (eşkenar dörtgen), $\ell^2$ (disk) ve $\ell^\infty$ (kare) kapalı birim yuvarlarındaki $(x_1, x_2, 0, 0, \dots)$ dizileri. $\lVert x \rVert_\infty \le \lVert x \rVert_2 \le \lVert x \rVert_1$ olduğundan yuvarlar iç içedir.
:::

Bir uzay üzerindeki iki norm, yuvarları farklı olsa bile aynı yakınsak dizileri verebilir. $\mathbb{R}^n$ üzerindeki üç norm böyledir.

::: definition def:nsp-equivalent-norms (Denk normlar)
Bir $V$ vektör uzayı üzerindeki $\lVert \cdot \rVert$ ve $\lVert \cdot \rVert'$ normları, şu koşulu sağlayan $a, b > 0$ sabitleri varsa [denk normlar]{.idx}dır:
$$ a \lVert x \rVert \le \lVert x \rVert' \le b \lVert x \rVert \quad \text{şu değerlerin her biri için: } x \in V . $$
:::

::: lean def:nsp-equivalent-norms
:::

Denk normlarda, $V$'nin birim dönüşümü iki yönde de bir Lipschitz dönüşümüdür. Bu yüzden iki norm, @prop:mtop-equivalent-same-open gereğince aynı açık kümeleri, aynı yakınsak dizileri ve aynı Cauchy dizilerini verir. Özellikle $V$ bir norm için ancak ve ancak öbür norm için tam ise tamdır. $\mathbb{R}^n$ üzerinde $\lVert x \rVert_\infty \le \lVert x \rVert_2 \le \lVert x \rVert_1 \le n \lVert x \rVert_\infty$ eşitsizlikleri üç normun denk olduğunu gösterir ve @sec:nsp-finite-dim, $\mathbb{R}^n$ üzerindeki bütün normların denk olduğunu ispatlar.

Fonksiyon uzaylarında bu geçerli değildir. $C[0, 1]$ üzerinde $\lVert f \rVert_1 \le \lVert f \rVert_\infty$ olur, ama $f_n(x) = x^n$ için
$$ \lVert f_n \rVert_1 = \frac{1}{n + 1} \to 0 , \qquad \lVert f_n \rVert_\infty = 1 . $$
Yani hiçbir $b$ sabiti $\lVert f \rVert_\infty \le b \lVert f \rVert_1$ eşitsizliğini vermez ve iki norm denk değildir. $f_n$ dizisi bir norm için $0$'a yakınsar, öbür norm için yakınsamaz. Bölüm 3 aynı farkı tamlıkta buldu: $C[0, 1]$, $\lVert \cdot \rVert_\infty$ ile tamdır (@cor:cmpl-continuous-functions), $\lVert \cdot \rVert_1$ ile tam değildir (@prop:cmpl-l1-incomplete).

::: check chk:nsp-normed
1. $[0, 1]$ üzerinde $f(x) = x - x^2$ için $\lVert f \rVert_\infty$ ve $\lVert f \rVert_1$ değerlerini hesaplayın.
2. $\lVert x \rVert = |x_1|$, $\mathbb{R}^2$ üzerinde bir norm mudur? $\lVert x \rVert = |x_1| + 2|x_2|$ bir norm mudur?
3. $c_{00}$'ın $\ell^\infty$ içinde kapalı bir küme olmadığını gösterin. $(1, \tfrac12, \dots, \tfrac1n, 0, 0, \dots)$ dizilerini kullanın.
:::
