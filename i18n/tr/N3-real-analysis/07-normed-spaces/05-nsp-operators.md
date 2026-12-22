---
title: Sınırlı doğrusal dönüşümler
source: content/N3-real-analysis/07-normed-spaces/05-nsp-operators.md
source_hash: "948b32d2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir vektör uzayının yapısına uyan dönüşümler doğrusal dönüşümlerdir. $V$ ve $W$ vektör uzayları arasındaki bir $T \colon V \to W$ dönüşümü, her $x, y \in V$ ve $c \in \mathbb{R}$ için $T(x + y) = Tx + Ty$ ve $T(cx) = c \, Tx$ olduğunda bir [doğrusal dönüşüm]{.idx} olur. O zaman $T0 = 0$ olur. $\mathbb{R}^n$ üzerinde doğrusal dönüşümler matrislerdir. Fonksiyon uzaylarında integralleri, türevleri ve bir noktadaki değerlendirmeyi içerirler. Normlu uzaylar arasındaki bir doğrusal dönüşüm için süreklilik basit bir biçim alır.

::: definition def:nsp-bounded-operator (Sınırlı doğrusal dönüşüm)
$V$ ve $W$ normlu uzaylar olsun. Şu koşulu sağlayan bir $M$ sabiti varsa bir $T \colon V \to W$ doğrusal dönüşümüne **sınırlı doğrusal dönüşüm** (bounded linear map) denir:
$$ \lVert Tx \rVert \le M \lVert x \rVert \quad \text{şu değerlerin her biri için: } x \in V . $$
:::

::: lean def:nsp-bounded-operator
:::

Bu ad birim yuvara gönderme yapar. Sınırlı bir doğrusal dönüşüm birim yuvarı yarıçapı $M$ olan yuvarın içine gönderir. Ama $\lVert T(cx) \rVert = |c| \, \lVert Tx \rVert$ olduğu için, $T = 0$ değilse $V$ üzerinde sınırlı bir fonksiyon değildir.

::: definition def:nsp-operator-norm (Operatör normu)
$V$ ve $W$ normlu uzaylar olsun. $V \to W$ sınırlı doğrusal dönüşümleri, **sınırlı doğrusal dönüşümler uzayı** (space of bounded linear maps) olan $L(V, W)$ uzayını oluşturur ve $L(V) = L(V, V)$ yazılır. $T \in L(V, W)$ dönüşümünün **operatör normu** (operator norm) şudur:
$$ \lVert T \rVert = \sup \{ \lVert Tx \rVert : x \in V, \ \lVert x \rVert \le 1 \} . $$
:::

::: lean def:nsp-operator-norm
:::

$x \ne 0$ için $x/\lVert x \rVert$ vektörünün normu $1$'dir, bu yüzden $\lVert Tx \rVert \le \lVert T \rVert \, \lVert x \rVert$ olur. @def:nsp-bounded-operator içindeki her $M$ sabiti en az $\lVert T \rVert$ kadardır. Yani $\lVert T \rVert$, böyle sabitlerin en küçüğüdür.

::: theorem thm:nsp-bounded-continuous (Sınırlı olmak sürekli olmaktır)
$V$ ve $W$ normlu uzaylar olsun.

1. Bir $T \colon V \to W$ doğrusal dönüşümü için şunlar denktir: $T$, $0$'da süreklidir; $T$ süreklidir; $T$ bir Lipschitz dönüşümüdür; $T$ sınırlıdır.
2. $L(V, W)$ bir vektör uzayıdır, operatör normu onun üzerinde bir normdur ve $T \in L(U, V)$ ile $S \in L(V, W)$ için $\lVert ST \rVert \le \lVert S \rVert \, \lVert T \rVert$ olur.
3. $W$ bir Banach uzayı ise $L(V, W)$ de bir Banach uzayıdır.
:::

::: proof
Madde 1 için: sınırlı bir $T$, $\lVert Tx - Ty \rVert = \lVert T(x - y) \rVert \le M \lVert x - y \rVert$ eşitsizliğini sağlar, yani bir Lipschitz dönüşümüdür. Bir Lipschitz dönüşümü süreklidir ve sürekli bir dönüşüm $0$'da süreklidir. $T$, $0$'da sürekli olsun. $\lVert z \rVert < \delta$ için $\lVert Tz \rVert < 1$ olacak şekilde bir $\delta > 0$ vardır. $x \ne 0$ için $z = \delta x/(2 \lVert x \rVert)$ vektörünün normu $\delta/2$'dir, bu yüzden şunu buluruz:
$$ \lVert Tx \rVert = \frac{2 \lVert x \rVert}{\delta} \lVert Tz \rVert \le \frac{2}{\delta} \lVert x \rVert , $$
ve $T$, $M = 2/\delta$ ile sınırlıdır.

Madde 2 için: doğrusal dönüşümlerin toplamları ve katları doğrusaldır; ayrıca $\lVert (S + T)x \rVert \le \lVert Sx \rVert + \lVert Tx \rVert$ ve $\lVert (cT)x \rVert = |c| \, \lVert Tx \rVert$ olur. $\lVert x \rVert \le 1$ üzerinden sup alın. Bu, $\lVert S + T \rVert \le \lVert S \rVert + \lVert T \rVert$ ve $\lVert cT \rVert = |c| \, \lVert T \rVert$ verir. $\lVert T \rVert = 0$ ise her $x$ için $Tx = 0$ olur. Son olarak $\lVert STx \rVert \le \lVert S \rVert \, \lVert Tx \rVert \le \lVert S \rVert \, \lVert T \rVert \, \lVert x \rVert$ olur.

Madde 3 için: $(T_n)$, $L(V, W)$ içinde bir Cauchy dizisi olsun. Her $x$ için $\lVert T_n x - T_m x \rVert \le \lVert T_n - T_m \rVert \, \lVert x \rVert$ olur, bu yüzden $(T_n x)$, $W$ içinde bir Cauchy dizisidir ve bir $Tx$ limiti vardır. $T_n(x + y) = T_n x + T_n y$ ve $T_n(cx) = c T_n x$ olduğundan ve işlemler @prop:nsp-operations gereğince sürekli olduğundan $T$ doğrusaldır. $\varepsilon > 0$ olsun ve $m, n \ge N$ için $\lVert T_n - T_m \rVert < \varepsilon$ olacak şekilde $N$ alın. $\lVert x \rVert \le 1$ ve $m, n \ge N$ için bu, $\lVert T_n x - T_m x \rVert < \varepsilon$ verir. $m \to \infty$ için limit alın: o zaman $\lVert T_n x - Tx \rVert \le \varepsilon$ olur. Yani $T_n - T$ sınırlıdır, $T = T_n - (T_n - T)$ sınırlıdır ve $n \ge N$ için $\lVert T_n - T \rVert \le \varepsilon$ olur.
:::

::: lean thm:nsp-bounded-continuous
:::

Madde 3'ün ispatı, @prop:nsp-uniformly-cauchy ispatının aynısıdır: $L(V, W)$ içindeki yakınsama, $V$'nin birim yuvarı üzerindeki düzgün yakınsamadır.

::: example ex:nsp-operators (Sınırlı doğrusal dönüşümler)
1. $m$ satırlı ve $n$ sütunlu bir $A = (a_{ij})$ matrisi, bir $\mathbb{R}^n \to \mathbb{R}^m$ doğrusal dönüşümü verir. İki tarafta da $\lVert \cdot \rVert_\infty$ normuyla $|(Ax)_i| \le \sum_j |a_{ij}| \, \lVert x \rVert_\infty$ olur. Yani $\lVert A \rVert$, en çok en büyük satır toplamı $\max_i \sum_j |a_{ij}|$ kadardır. Toplamı en büyük olan bir $i$ satırı için, bileşenleri $x_j = \pm 1$ olan ve $x_j$'nin işareti $a_{ij}$'nin işaretiyle aynı olan vektör eşitliği verir, bu yüzden $\lVert A \rVert$ en büyük satır toplamıdır.
2. $K$ kompakt bir metrik uzay ve $a \in K$ olsun. $f \mapsto f(a)$ değerlendirmesi, $|f(a)| \le \lVert f \rVert_\infty$ olan bir $C(K) \to \mathbb{R}$ doğrusal dönüşümüdür ve $1$ sabiti eşitliği verir. Yani normu $1$'dir.
3. @prop:nsp-integral-limit ve $1$ sabit fonksiyonu gösterir ki $f \mapsto \int_a^b f$ integrali, normu $b - a$ olan bir $C[a, b] \to \mathbb{R}$ doğrusal dönüşümüdür.
4. Sol kaydırma $(x_1, x_2, x_3, \dots) \mapsto (x_2, x_3, \dots)$, $\ell^1$, $\ell^2$ ve $\ell^\infty$ üzerinde normu $1$ olan bir doğrusal dönüşümdür. Sağ kaydırma $(x_1, x_2, \dots) \mapsto (0, x_1, x_2, \dots)$ her dizinin normunu korur.
:::

## İntegral operatörleri

$k$, $[a, b]^2$ karesi üzerinde sürekli bir fonksiyon olsun. $f \in C[a, b]$ için şunu tanımlayın:
$$ (Tf)(x) = \int_a^b k(x, y) f(y) \, dy . $$
Kare @thm:cpt-heine-borel gereğince kompakttır, bu yüzden $k$, @thm:mcont-heine-cantor gereğince düzgün süreklidir. $\varepsilon > 0$ olsun ve $|x - x'| < \delta$ için $|k(x, y) - k(x', y)| < \varepsilon$ olacak şekilde $\delta$ alın. O zaman $|Tf(x) - Tf(x')| \le (b - a) \varepsilon \lVert f \rVert_\infty$ olur, bu yüzden $Tf$ süreklidir. $T \colon C[a, b] \to C[a, b]$ dönüşümü doğrusaldır ve şu eşitsizlik geçerlidir:
$$ |Tf(x)| \le \int_a^b |k(x, y)| \, |f(y)| \, dy \le \Big( \int_a^b |k(x, y)| \, dy \Big) \lVert f \rVert_\infty . $$
Yani $T$, $\lVert T \rVert \le \max_x \int_a^b |k(x, y)| \, dy$ olan sınırlı bir doğrusal dönüşümdür. @exr:nsp-integral-operator-norm bu sınırın normun kendisi olduğunu gösterir. $[0, 1]^2$ üzerinde $k(x, y) = xy$ için sınır $\max_x x/2 = \tfrac12$'dir ve $f = 1$, normu $\tfrac12$ olan $Tf(x) = x/2$ verir.

## Türev sınırlı değildir

$D f = f'$ türevi, $C^1[0, \pi]$ uzayından $C[0, \pi]$ uzayına bir doğrusal dönüşümdür. Sınırlı olup olmaması $C^1[0, \pi]$ uzayının normuna bağlıdır. Sup normuyla, $f_n(x) = \sin(nx)$ fonksiyonları için $\lVert f_n \rVert_\infty = 1$ ve $\lVert D f_n \rVert_\infty = n$ olur; bunu @fig:nsp-unbounded-derivative gösterir. $\lVert f' \rVert_\infty \le M \lVert f \rVert_\infty$ eşitsizliğini bütün $f$ fonksiyonları için birden sağlayan bir $M$ sabiti yoktur, bu yüzden $D$ sınırlı değildir ve @thm:nsp-bounded-continuous gereğince sürekli değildir. Gerçekten de $\sin(nx)/n \to 0$ iken, $\cos(nx)$ türevleri $0$'a yakınsamaz.

::: figure fig:nsp-unbounded-derivative {fig=n3-nsp-unbounded-derivative width=0.75}
$[0, \pi]$ üzerinde $\sin 2x$ ve $\sin 6x$ fonksiyonlarının sup normu $1$'dir. Türevlerinin sup normu $2$ ve $6$'dır; bunlar $0$'daki kısa teğetlerin eğimleridir. Yüksekliği küçük olan hızlı bir dalga sup normunda $0$'a yakındır, türevi ise yakın değildir.
:::

$\lVert f \rVert_{C^1} = \lVert f \rVert_\infty + \lVert f' \rVert_\infty$ normuyla aynı dönüşüm $\lVert Df \rVert_\infty \le \lVert f \rVert_{C^1}$ sağlar, bu yüzden sınırlıdır ve normu $1$'dir. Sorunun yanıtını tanım kümesindeki norm seçimi belirler. @sec:nsp-finite-dim bu sorunun sonlu boyutta ortaya çıkmadığını gösterir: orada her doğrusal dönüşüm sınırlıdır.

## Operatör serileri

$V$ bir Banach uzayı olsun. $L(V) = L(V, V)$ uzayı, @thm:nsp-bounded-continuous gereğince bir Banach uzayıdır ve bir çarpımı, yani $ST$ bileşkesi vardır. Teoremin 2. maddesine göre $\lVert T^k \rVert \le \lVert T \rVert^k$ olur. Bu yüzden @thm:nsp-absolute-series operatör serilerinin toplamlarını verir. Her $T \in L(V)$ için şu geçerlidir:
$$ \sum_{k = 0}^\infty \Big\lVert \frac{T^k}{k!} \Big\rVert \le \sum_{k = 0}^\infty \frac{\lVert T \rVert^k}{k!} = e^{\lVert T \rVert} , $$
bu yüzden $\sum_k T^k/k!$ serisi $L(V)$ içinde yakınsar. Toplamı, $T$'nin $e^T$ üstelidir. Bir kare matris $A$ için $t \mapsto e^{tA} x_0$ dönüşümü, $x(0) = x_0$ ile $x' = Ax$ doğrusal diferansiyel denklemini çözer ve N4 bunu geliştirir.

Aynı biçimde, $\lVert T \rVert < 1$ olduğunda $\sum_k T^k$ geometrik serisi $L(V)$ içinde yakınsar. Bölüm 8, toplamının $I - T$'nin tersi olduğunu gösterir; burada $I$ birim dönüşümdür. Bölüm 8 bu seriyi şu biçimdeki integral denklemlerini çözmek için kullanır:
$$ f(x) - \lambda \int_a^b k(x, y) f(y) \, dy = g(x) . $$

::: check chk:nsp-operators
1. Satırları $(1, -2)$ ve $(3, 1)$ olan matrisin normunu, $\lVert \cdot \rVert_\infty$ ile $\mathbb{R}^2$ üzerinde bir dönüşüm olarak bulun.
2. $f \mapsto f'(0)$ dönüşümü, sup normlu $C^1[0, 1]$ üzerinde sınırlı mıdır? $\lVert \cdot \rVert_{C^1}$ ile sınırlı mıdır?
3. $T$, $[0, 1]^2$ üzerinde $k(x, y) = xy$ olan integral operatörü olsun. $k \ge 1$ için $T^k 1$ fonksiyonunu bulun. $\sum_k T^k$ serisinin $L(C[0, 1])$ içinde yakınsadığını gösterin.
:::
