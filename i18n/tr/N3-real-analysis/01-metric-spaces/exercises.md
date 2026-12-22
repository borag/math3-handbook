---
title: Alıştırmalar
source: content/N3-real-analysis/01-metric-spaces/exercises.md
source_hash: "a3253f67"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ms-axioms-practice {level=1}
Bu fonksiyonlardan hangilerinin metrik olduğuna karar verin. Metrik olmayan her biri için sağlanmayan bir kuralı belirtin ve kuralın sağlanmadığı noktaları verin.

1. $\mathbb{R}$ üzerinde $d(x, y) = |x^3 - y^3|$.
2. $\mathbb{R}$ üzerinde $d(x, y) = |x - 2y|$.
3. $\mathbb{R}$ üzerinde $d(x, y) = \sqrt{|x - y|}$.
4. $\mathbb{R}^2$ üzerinde $d(x, y) = |x_1 - y_1|$.
5. Pozitif gerçek sayılar üzerinde $d(x, y) = |\log(x / y)|$.
:::

::: exercise exr:ms-sequence-distances {level=1}
$k \ge 1$ için $x_k = 2^{1-k}$ ve $z_k = (-1)^{k+1} 2^{1-k}$ olsun. Böylece $x = (1, \tfrac12, \tfrac14, \dots)$ ve $z = (1, -\tfrac12, \tfrac14, \dots)$ olur.

1. $d_1(x, 0)$, $d_2(x, 0)$ ve $d_\infty(x, 0)$ değerlerini hesaplayın. Burada $0$, sıfırlardan oluşan dizidir.
2. $d_1(x, z)$, $d_2(x, z)$ ve $d_\infty(x, z)$ değerlerini hesaplayın.
3. $1/k$, $(-1)^k$ ve $1/k^2$ dizilerinin $\ell^1$, $\ell^2$ ve $\ell^\infty$ uzaylarından hangilerinde olduğuna karar verin.
:::

::: exercise exr:ms-hamming-practice {level=1}
1. $d_H(\mathtt{1100110}, \mathtt{1010101})$ ve $d_H(\mathtt{GATTACA}, \mathtt{GACTATA})$ değerlerini hesaplayın.
2. $\{0, 1\}^3$ içinde $\mathtt{101}$'e uzaklığı tam olarak 2 olan kelimeleri listeleyin.
3. $\{0, 1\}^4$ içindeki kaç kelime, $\mathtt{0000}$ merkezli 2 yarıçaplı kapalı yuvarın içindedir?
4. $\{0, 1\}^n$ içindeki $u$ ve $v$ kelimeleri için $u \oplus v$, $u$ ile $v$'nin farklı olduğu yerlerde 1, diğer yerlerde 0 olan kelime olsun. $d_H(u, v)$ değerinin $u \oplus v$ içindeki birlerin sayısı olduğunu gösterin.
:::

::: exercise exr:ms-p-adic-practice {level=1}
1. $p = 2$, $3$, $5$ ve $7$ için $|\tfrac{3}{40}|_p$ değerlerini hesaplayın ve bu dört sayının ve $|\tfrac{3}{40}|$ değerinin çarpımının 1 olduğunu kontrol edin.
2. $|2^{10} - 1|_2$, $|2^{10} - 1|_3$ ve $|2^{10} - 1|_{11}$ değerlerini hesaplayın.
3. $0 \le x \le 100$ ve $|x - 1|_5 \le \tfrac{1}{25}$ koşullarını sağlayan $x$ tam sayılarını listeleyin.
4. Her $n$ tam sayısı ve her $p$ asalı için $|n|_p \le 1$ olduğunu gösterin.
:::

::: exercise exr:ms-truncated-metric {level=2}
$(X, d)$ bir metrik uzay olsun.

1. $d'(x, y) = \min(d(x, y), 1)$ ifadesinin $X$ üzerinde bir metrik olduğunu gösterin.
2. $d''(x, y) = d(x, y) / (1 + d(x, y))$ ifadesinin $X$ üzerinde bir metrik olduğunu gösterin. $t \mapsto t/(1 + t)$ fonksiyonunun $[0, \infty)$ üzerinde arttığını kullanın ve $a, b \ge 0$ için $\frac{a + b}{1 + a + b} \le \frac{a}{1 + a} + \frac{b}{1 + b}$ olduğunu gösterin.
3. $X$'in $d'$ için ve $d''$ için sınırlı olduğunu gösterin. $r \le 1$ olan her yarıçap için $d'$'nün $d$ ile aynı açık yuvarlara sahip olduğunu gösterin ve $r < 1$ yarıçaplı her $d''$ yuvarını bir $d$ yuvarı olarak ifade edin.
4. $X = \mathbb{R}$ için $d$ ile $d'$'nün @eq:ms-comparable içindeki gibi çarpanlarla karşılaştırılamaz olduğunu gösterin.
:::

::: exercise exr:ms-quadrilateral {level=2}
$(X, d)$ bir metrik uzay olsun.

1. $X$ içindeki bütün $x$, $x'$, $y$ ve $y'$ için $|d(x, y) - d(x', y')| \le d(x, x') + d(y, y')$ olduğunu ispatlayın.
2. $n$ üzerinden tümevarımla $d(x_0, x_n) \le d(x_0, x_1) + d(x_1, x_2) + \dots + d(x_{n-1}, x_n)$ çokgen eşitsizliğini ispatlayın.
3. Madde 1'den @prop:ms-reverse-triangle önermesini çıkarın.
:::

::: exercise exr:ms-ball-diameters {level=2}
1. Düzlemde, orijin merkezli $d_1$, $d_2$ ve $d_\infty$ kapalı birim yuvarlarının her birinin çapını üç metrikte de ölçerek hesaplayın. Dokuz sayıyı bir tabloda düzenleyin.
2. Her metrik uzayda $\operatorname{diam} \overline{B}(x, r) \le 2r$ olduğunu gösterin.
3. $\ell^\infty$ uzayındaki $\overline{B}(0, r)$ kapalı yuvarının çapının tam olarak $2r$ olduğunu gösterin ve çapı 0 olan, 1 yarıçaplı bir kapalı yuvar içeren bir metrik uzay verin.
:::

::: exercise exr:ms-railway {level=2}
$P$ düzlemin orijini, $\lVert x \rVert$ da Öklid uzunluğu olsun. $P$, $x$ ve $y$ bir doğru üzerindeyse $d(x, y) = \lVert x - y \rVert$, değilse $d(x, y) = \lVert x \rVert + \lVert y \rVert$ alın.

1. Her $x$ ve $y$ için $\lVert x - y \rVert \le d(x, y) \le \lVert x \rVert + \lVert y \rVert$ olduğunu gösterin.
2. $d$'nin bir metrik olduğunu ispatlayın. $d(x, z) \le d(x, y) + d(y, z)$ üçgen eşitsizliğinde önce $P$, $x$ ve $z$'nin bir doğru üzerinde olduğu durumu, sonra olmadığı durumu inceleyin.
3. $x \ne P$ olsun. $r \le \lVert x \rVert$ için ve $r > \lVert x \rVert$ için $B(x, r)$ yuvarını betimleyin, ayrıca $B(P, r)$ yuvarını betimleyin.
:::

::: exercise exr:ms-chord-arc {level=2}
$u$ ve $w$, $S^2$ birim küresinin noktaları olsun ve $\theta = d(u, w)$ bunların büyük çember uzaklığı olsun.

1. $\lVert u - w \rVert = 2 \sin(\theta / 2)$ olduğunu gösterin. Burada $\lVert u - w \rVert$ kirişin uzunluğudur.
2. $\tfrac{2}{\pi}\, \theta \le \lVert u - w \rVert \le \theta$ olduğunu çıkarın. Böylece $S^2$ üzerindeki iki metrik, @eq:ms-comparable içindeki gibi çarpanlarla karşılaştırılabilir olur.
3. $S^2$'nin çapını iki metriğin her birinde hesaplayın.
:::

::: exercise exr:ms-isometry-practice {level=2}
1. Bir kümenin kendi üzerine her birebir örten fonksiyonunun ayrık metrik için bir izometri olduğunu gösterin.
2. Sonlu bir metrik uzayın kendi içine her izometrik gömmesinin örten olduğunu gösterin.
3. $\{0, 1\}^n$ üzerinde yerlerin sırasını değiştiren (permütasyon uygulayan) dönüşümlerin ve sabit bir yer kümesindeki bitleri ters çeviren dönüşümlerin Hamming uzaklığı için izometri olduğunu gösterin. Bu dönüşümlerden ve bileşkelerinden doğan, $\{0, 1\}^2$ üzerindeki 8 izometriyi bulun.
:::

::: exercise exr:ms-edit-compute {level=2 compute=true}
Bu görevler için `examples/N3/editdist` Go paketini kullanın ya da kendi programınızı yazın.

1. $d_E(\mathtt{intention}, \mathtt{execution})$ ve $d_E(\mathtt{sunday}, \mathtt{saturday})$ değerlerini hesaplayın.
2. Programı, bir en kısa düzenleme listesini de döndürecek biçimde genişletin. $D(m, n)$ elemanından başlayın, her seferinde @eq:ms-edit-recursion özyinelemesinin minimumu aldığı bir elemana geri adım atın ve her adımın düzenlemesini kaydedin. Madde 1'deki iki çift için bir liste yazdırın.
3. Programı, tablonun herhangi bir anda yalnızca iki satırını tutacak ve böylece $n$ ile orantılı bellek kullanacak şekilde değiştirin. Bu sürüm madde 2'deki listeyi neden doğrudan vermez?
:::

::: exercise exr:ms-hamming-lean {level=2 lean=true}
Mathlib'de `hammingDist x y`, sonlu bir `ι` tipi üzerindeki `x y : ι → β` iki fonksiyonunun Hamming uzaklığıdır. $\{0, 1\}$ alfabesi üzerinde $n$ uzunluğunda bir kelime, bir `Fin n → Bool` fonksiyonudur. Bu kelimeler için Hamming uzaklığının üçgen eşitsizliğini ve simetrisini, ayrıca $d_H(u, u) = 0$ olduğunu Lean'de ispatlayın.
:::

::: lean exr:ms-hamming-lean
:::

::: exercise exr:ms-lp-spaces {level=3}
$1 < p < \infty$ olsun ve $q$, $\tfrac1p + \tfrac1q = 1$ ile verilsin. Bir gerçek $x$ dizisi için $\lVert x \rVert_p = (\sum_k |x_k|^p)^{1/p}$ alın ve $\ell^p$, $\lVert x \rVert_p$ değeri sonlu olan dizilerin kümesi olsun.

1. $a, b \ge 0$ için $ab \le \frac{a^p}{p} + \frac{b^q}{q}$ Young eşitsizliğini ispatlayın. Bir yol: $b > 0$ sabitleyin ve sağ taraf eksi sol tarafın $a$'ya göre fonksiyon olarak minimumunu bulun.
2. $x \in \ell^p$ ve $y \in \ell^q$ için $\sum_k |x_k y_k| \le \lVert x \rVert_p \lVert y \rVert_q$ Hölder eşitsizliğini ispatlayın. $\lVert x \rVert_p = \lVert y \rVert_q = 1$ durumuna indirgeyin ve madde 1'i her terime uygulayın.
3. $x, y \in \ell^p$ için $\lVert x + y \rVert_p \le \lVert x \rVert_p + \lVert y \rVert_p$ Minkowski eşitsizliğini ispatlayın. $|x_k + y_k|^p \le |x_k|\, |x_k + y_k|^{p-1} + |y_k|\, |x_k + y_k|^{p-1}$ yazın, $k \le N$ üzerinden toplayın ve madde 2'yi sonlu toplamlara uygulayın.
4. $d_p(x, y) = \lVert x - y \rVert_p$ ifadesinin $\ell^p$ üzerinde bir metrik olduğu sonucuna varın. $\ell^1$ ve $\ell^\infty$ ile birlikte bu, her $1 \le p \le \infty$ için bir $\ell^p$ metrik uzayı verir.
5. $1 \le p \le r \le \infty$ için $\ell^p \subseteq \ell^r$ ve $\lVert x \rVert_r \le \lVert x \rVert_p$ olduğunu gösterin. $\lVert x \rVert_p = 1$ durumuyla başlayın; bu durumda her $k$ için $|x_k| \le 1$ olur.
:::

::: exercise exr:ms-sequence-ultrametric {level=3}
$\Omega$, her $x_k$ değeri 0 ya da 1 olan $x = (x_1, x_2, \dots)$ dizilerinin kümesi olsun. $x \ne y$ için $d(x, y) = 2^{-m}$ alın. Burada $m$, $x_k \ne y_k$ olan en küçük $k$'dir. Ayrıca $d(x, x) = 0$ alın.

1. $d$'nin $\Omega$ üzerinde bir ultrametrik olduğunu ve $d(x, y) \le \tfrac12$ olduğunu ispatlayın.
2. $m \ge 1$ olsun. $\overline{B}(x, 2^{-m})$ kapalı yuvarının, ilk $m - 1$ terimde $x$ ile aynı olan dizilerin kümesi olduğunu gösterin. Bunun $2^{-m-1}$ yarıçaplı iki ayrık kapalı yuvarın birleşimi olduğunu gösterin ve yuvarları @fig:ms-p-adic-tree içindeki gibi bir ikili ağaç olarak çizin.
3. $f(x) = \sum_k 2x_k / 3^k$ olsun. $d(x, y) = 2^{-m}$ olduğunda $3^{-m} \le |f(x) - f(y)| \le 3^{1-m}$ olduğunu gösterin. $f$'nin birebir olduğunu çıkarın.
4. $\ell^\infty$'un $\Omega$ üzerindeki alt uzay metriğinin ayrık metrik olduğunu gösterin.
:::

::: exercise exr:ms-indel-distance {level=3}
$s$ ve $t$ dizgileri için $L(s, t)$, bir en uzun ortak alt dizinin uzunluğu olsun. Bu, harfleri $s$ içinde sırayla, yan yana olmaları gerekmeden, ve $t$ içinde de sırayla geçen bir dizgidir. $d_{ID}(s, t)$, hiç değiştirme kullanmadan $s$'yi $t$'ye çeviren en az ekleme ve silme sayısı olsun.

1. $m$ ve $n$, $s$ ile $t$'nin uzunlukları olmak üzere $d_{ID}(s, t) = m + n - 2 L(s, t)$ olduğunu gösterin.
2. $d_{ID}$'nin $\Sigma^*$ üzerinde bir metrik olduğunu ispatlayın.
3. $d_E \le d_{ID} \le 2\, d_E$ olduğunu ispatlayın ve $d_{ID} = 2\, d_E \ne 0$ olan dizgiler bulun.
4. @eq:ms-edit-recursion özyinelemesine karşılık gelen $d_{ID}$ özyinelemesini yazın ve $d_{ID}(\mathtt{flaw}, \mathtt{lawn})$ değerini hesaplayın.
:::

::: exercise exr:ms-hamming-perfect {level=3}
$\{0, 1\}^7$ içindeki $x = x_1 x_2 \dots x_7$ kelimesi için şu üç biti hesaplayın:
$$ s_1 = x_1 + x_3 + x_5 + x_7 , \quad s_2 = x_2 + x_3 + x_6 + x_7 , \quad s_3 = x_4 + x_5 + x_6 + x_7 , $$
her biri 2 modülünde alınır. $i$ yeri $s_j$ içinde ancak ve ancak $i$'nin ikili gösteriminde $2^{j-1}$ değerli basamak 1 ise yer alır. $C$, $s_1 = s_2 = s_3 = 0$ olan kelimelerin kümesi olsun.

1. $C$'nin 16 kelimesi olduğunu gösterin: $x_3$, $x_5$, $x_6$ ve $x_7$ bitleri serbestçe seçilebilir ve diğerlerini belirler.
2. $\oplus$ @exr:ms-hamming-practice alıştırmasındaki gibi olmak üzere, $c, c' \in C$ için $c \oplus c'$ kelimesinin $C$ içinde olduğunu gösterin. $C$'nin en küçük uzaklığının, sıfırdan farklı bir kod kelimesindeki 1'lerin en küçük sayısı olduğunu çıkarın.
3. Bir ya da iki tane 1 içeren hiçbir kelimenin $C$ içinde olmadığını gösterin ve üç tane 1 içeren bir kod kelimesi bulun. Böylece en küçük uzaklık 3'tür.
4. $C$'nin, $e = 1$ ile @thm:ms-packing-bound içindeki paketleme sınırına ulaştığını gösterin. Böylece $\{0, 1\}^7$ içindeki her kelime, tek bir kod kelimesine en çok 1 uzaklıktadır.
5. Bir kod kelimesinin $i$ yerindeki biti ters çevrilirse, alınan kelime için $s_1 + 2s_2 + 4s_3 = i$ olduğunu gösterin. Alınan $\mathtt{1111010}$ kelimesini düzeltin.
:::

::: exercise exr:ms-kuratowski {level=4 source=kuratowski1935}
$(X, d)$ bir metrik uzay olsun ve bir $a \in X$ noktası sabitleyin. Her $x \in X$ için $f_x \colon X \to \mathbb{R}$ fonksiyonunu $f_x(z) = d(z, x) - d(z, a)$ ile tanımlayın.

1. Her $z$ için $|f_x(z)| \le d(x, a)$ olduğunu gösterin. Böylece $f_x \in B(X)$ olur.
2. Her $x, y \in X$ için $d_\infty(f_x, f_y) = d(x, y)$ olduğunu gösterin. Alt sınır için $z = y$ alın.
3. $x \mapsto f_x$ dönüşümünün, $X$'in düzgün uzaklıklı $B(X)$ içine bir izometrik gömmesi olduğu sonucuna varın.
4. $X$ sınırlı olduğunda daha basit olan $x \mapsto d(\cdot, x)$ dönüşümünün de $X$'in düzgün uzaklıklı $B(X)$ içine bir izometrik gömmesi olduğunu gösterin.
5. $n$ noktalı her metrik uzayın, $d_\infty$ metriğiyle donatılmış $\mathbb{R}^n$ uzayının bir alt uzayına izometrik olduğunu çıkarın.
:::

::: exercise exr:ms-ostrowski {level=4 source=ostrowski1916}
$\mathbb{Q}$ üzerinde bir mutlak değer, $\mathbb{Q}$'dan $[0, \infty)$'a giden, yalnızca $x = 0$ için $\lVert x \rVert = 0$ olan, $\lVert xy \rVert = \lVert x \rVert \lVert y \rVert$ ve $\lVert x + y \rVert \le \lVert x \rVert + \lVert y \rVert$ koşullarını sağlayan bir $x \mapsto \lVert x \rVert$ fonksiyonudur. Aşikâr mutlak değer, her $x \ne 0$ için 1'dir. Diğer her mutlak değerin, $0 < \alpha \le 1$ ile $|x|^\alpha$ ya da bir $p$ asalı ve bir $\alpha > 0$ için $|x|_p^\alpha$ olduğunu ispatlayın.

1. $\lVert 1 \rVert = \lVert -1 \rVert = 1$ olduğunu ve her $n \ge 1$ tam sayısı için $\lVert n \rVert \le n$ olduğunu gösterin. Mutlak değerin, $n \ge 2$ tam sayılarındaki değerleriyle belirlendiğini çıkarın.
2. $m, n \ge 2$ tam sayılar olsun. $m^k$ sayısını $n$ tabanında yazın ve $\lVert m \rVert^k \le (1 + k \log m / \log n)\, n \max(1, \lVert n \rVert)^{k \log m / \log n}$ olduğunu gösterin. $k$'inci dereceden kök alın ve $k \to \infty$ iken $\lVert m \rVert \le \max(1, \lVert n \rVert)^{\log m / \log n}$ sonucunu elde edin.
3. Bir $n_0$ tam sayısı için $\lVert n_0 \rVert > 1$ olsun. Her $n \ge 2$ için $\lVert n \rVert > 1$ olduğunu, sonra $\lVert n \rVert^{1/\log n}$ değerinin $n$'ye bağlı olmadığını gösterin. $\lVert x \rVert = |x|^\alpha$ sonucuna varın ve $\lVert 2 \rVert \le 2$ koşulundan $\alpha \le 1$ olduğunu gösterin.
4. Her $n$ tam sayısı için $\lVert n \rVert \le 1$ olsun. $(x + y)^k$ ifadesini binom teoremiyle açarak $\lVert x + y \rVert \le \max(\lVert x \rVert, \lVert y \rVert)$ olduğunu ispatlayın. $\lVert n \rVert < 1$ olan $n$ tam sayılarının tek bir $p$ asalının katları olduğunu gösterin ve $\lVert p \rVert = p^{-\alpha}$ ile $\lVert x \rVert = |x|_p^\alpha$ sonucuna varın.
:::
