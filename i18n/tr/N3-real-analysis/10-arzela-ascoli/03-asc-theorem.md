---
title: Arzelà-Ascoli teoremi
source: content/N3-real-analysis/10-arzela-ascoli/03-asc-theorem.md
source_hash: "ec6035a9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım $C(K)$ uzayının kompakt kümelerini bulur. Kompakt bir küme kapalıdır, bu yüzden doğal fonksiyon kümelerinin çoğu yalnızca kapalı olmadıkları için kompakt değildir. Aşağıdaki terim bu kümeleri kapsar.

::: definition def:asc-relatively-compact (Göreli kompakt küme)
Bir $X$ metrik uzayının $A$ alt kümesinin kapanışı $\overline{A}$ kompaktsa, $A$ kümesine $X$ içinde **göreli kompakt** (relatively compact) denir.
:::

::: lean def:asc-relatively-compact
:::

::: proposition prop:asc-relatively-compact (Göreli kompaktlık için testler)
$A$, bir $X$ metrik uzayının alt kümesi olsun.

1. $A$ kümesi, ancak ve ancak $A$ içindeki her dizinin $X$ içinde yakınsayan bir alt dizisi varsa göreli kompakttır.
2. $X$ tam ise $A$ kümesi, ancak ve ancak tümüyle sınırlı ise göreli kompakttır.
:::

::: proof
1. $\overline{A}$ kompaktsa dizisel kompakttır (@thm:cpt-sequential-equivalence) ve $A$ içindeki bir dizi $\overline{A}$ içindeki bir dizidir. Tersine, $(y_n)$ dizisi $\overline{A}$ içinde bir dizi olsun. $d(a_n, y_n) < \tfrac1n$ olacak şekilde $a_n \in A$ seçin. Bir $a_{n_k}$ alt dizisi bir $x \in X$ noktasına yakınsar ve o zaman $y_{n_k} \to x$ de olur. $\overline{A}$ kapalı olduğundan $x \in \overline{A}$ olur. Yani $\overline{A}$ dizisel kompakttır ve kompakttır.
2. Tümüyle sınırlı bir kümenin her alt kümesi tümüyle sınırlıdır, bu yüzden göreli kompakt bir küme tümüyle sınırlıdır. Tersine, $A$ tümüyle sınırlı olsun. $A$ için sonlu bir $\varepsilon$-ağı, $\overline{A}$ için sonlu bir $2\varepsilon$-ağıdır, bu yüzden $\overline{A}$ tümüyle sınırlıdır. $\overline{A}$, tam $X$ uzayında kapalıdır, bu yüzden tamdır (@thm:cmpl-closed-subspace) ve @cor:cpt-closed-totally-bounded gereğince kompakttır.
:::

::: lean prop:asc-relatively-compact
:::

## Köşegen yöntemi

Ana teoremin ispatı önce bir alt diziyi sayılabilir çoklukta noktada yakınsatır. Araç, @thm:cpt-countable-product içinde sayılabilir çarpımlar için kullanılan köşegen yöntemidir.

::: proposition prop:asc-diagonal (Köşegen yöntemi)
$D = \{ d_1, d_2, d_3, \dots \}$ sayılabilir bir küme olsun ve $(f_n)$, her $d \in D$ için $\sup_n |f_n(d)| < \infty$ olan, $D$ üzerinde tanımlı gerçek fonksiyonların bir dizisi olsun. O zaman bir $(f_{n_k})$ alt dizisi $D$ kümesinin her noktasında yakınsar.
:::

::: proof
$S_1 \supseteq S_2 \supseteq S_3 \supseteq \cdots$ olacak şekilde sonsuz indis kümeleri seçeriz. $(f_n(d_1))$ dizisi sınırlıdır, bu yüzden @thm:bolzano-weierstrass gereğince bir $S_1$ sonsuz indis kümesi boyunca yakınsar. $j \ge 2$ olsun ve $S_{j-1}$ seçilmiş olsun. Sınırlı $(f_n(d_j))_{n \in S_{j-1}}$ dizisi, $S_j \subseteq S_{j-1}$ olan bir $S_j$ sonsuz indis kümesi boyunca yakınsar. O zaman $S_j \subseteq S_i$ olduğundan, her $i \le j$ için $(f_n(d_i))_{n \in S_j}$ yakınsar.

$n_k$, $S_k$ kümesinin $k$. elemanı olsun. $S_{k+1} \subseteq S_k$ olduğundan, $S_k$ kümesinin $k$. elemanı $S_{k+1}$ kümesinin $k$. elemanından büyük değildir ve bu eleman onun $(k+1)$. elemanından küçüktür. Yani $n_k < n_{k+1}$. $j$ sabit olsun. $k \ge j$ için $n_k \in S_k \subseteq S_j$ olur. Yani $(n_k)_{k \ge j}$, $S_j$ içinde artan bir dizidir ve $(f_{n_k}(d_j))_{k \ge j}$ yakınsak bir dizinin alt dizisidir. Yakınsar.
:::

@fig:asc-diagonal seçimi gösteriyor. $k$. satır $S_k$ kümesini sıralar, her satır üstündeki satırın bir parçasıdır ve alt dizi köşegen boyunca iner.

::: figure fig:asc-diagonal {fig=n3-asc-diagonal width=0.75}
$S_k = \{ 2^k j - 1 : j \ge 1 \}$ kümeleriyle köşegen yöntemi. $k$. satır boyunca değerler $d_1, \dots, d_k$ noktalarında yakınsar. $k$. satırın daire içine alınmış $k$. elemanı, köşegen alt dizisinin $1, 7, 23, 63, 159, \dots$ indislerini verir. $k$. yerden itibaren bu indisler $k$. satırda yer alır, bu yüzden değerler her $d_k$ noktasında yakınsar.
:::

## Yoğun bir kümeden bütün K'ya

Yoğun bir kümenin noktalarında yakınsaklık, genel bir dizi hakkında az şey söyler. Eş sürekli bir dizi için ise düzgün yakınsaklık verir.

::: lemma lem:asc-dense-convergence (Yoğun bir küme üzerinde yakınsaklık)
$(f_n)$, $C(K)$ içinde eş sürekli bir dizi olsun ve yoğun bir $D \subseteq K$ kümesinin her noktasında yakınsasın. O zaman $(f_n)$, $K$ üzerinde $C(K)$ içindeki bir fonksiyona düzgün yakınsar.
:::

::: proof
$\varepsilon > 0$ olsun. @thm:asc-uniform-equicontinuity gereğince dizi düzgün eş süreklidir, bu yüzden $d(x, x') < \delta$ olduğunda her $n$ için $|f_n(x) - f_n(x')| < \varepsilon/3$ olacak şekilde bir $\delta > 0$ vardır. $D$ yoğun olduğundan, $d \in D$ için $B(d, \delta)$ açık yuvarları $K$ kümesini örter ve kompaktlık gereğince bunların sonlu tanesi de örter; bunların merkezleri $d_1, \dots, d_m$ olsun. Tüm $n, k \ge N$ ve tüm $i \le m$ için $|f_n(d_i) - f_k(d_i)| < \varepsilon/3$ olacak şekilde $N$ seçin. $x \in K$ olsun ve $d(x, d_i) < \delta$ olan bir $i$ alın. $n, k \ge N$ için
$$ |f_n(x) - f_k(x)| \le |f_n(x) - f_n(d_i)| + |f_n(d_i) - f_k(d_i)| + |f_k(d_i) - f_k(x)| < \varepsilon . $$ {#eq:asc-three-steps}
Yani $(f_n)$, $C(K)$ içinde bir Cauchy dizisidir. Bu uzay tamdır (@thm:nsp-ck-banach), bu yüzden dizi bu uzayda yakınsar.
:::

@fig:asc-grid-proof, @eq:asc-three-steps ile verilen üç adımı gösteriyor. İlk ve son adım eş süreklilik sayesinde küçüktür, ortadaki adım ise sonlu çoklukta $d_i$ noktasında küçüktür.

::: figure fig:asc-grid-proof {fig=n3-asc-grid-proof width=0.65}
@lem:asc-dense-convergence ispatı. $d_1, \dots, d_5$ noktaları çevresindeki $\delta$ yarıçaplı aralıklar, eksenin altındaki çubukların gösterdiği gibi $[0, 1]$ aralığını örter. $f_n$ ve $f_m$ fonksiyonları her $d_i$ noktasında birbirine yakındır. $d_5$ yakınındaki bir $x$ noktasında kesikli çizgiler $f_n(x)$ değerini $f_n(d_5)$ değerine, sonra $f_m(d_5)$ değerine, sonra $f_m(x)$ değerine bağlar. Her adım $\varepsilon/3$'ten kısadır.
:::

## Teorem

::: theorem thm:asc-arzela-ascoli (Arzelà-Ascoli teoremi)
$K$ kompakt bir metrik uzay ve $\mathcal{F} \subseteq C(K)$ olsun. Aşağıdakiler denktir.

1. $\mathcal{F}$, $C(K)$ içinde göreli kompakttır.
2. $\mathcal{F}$ sınırlı ve eş süreklidir.
3. $\mathcal{F}$ noktasal sınırlı ve eş süreklidir.

Özel olarak, $C(K)$ içindeki bir küme ancak ve ancak kapalı, sınırlı ve eş sürekli ise kompakttır.
:::

::: proof
Önce 1. madde doğru olsun. Kompakt $\overline{\mathcal{F}}$ kümesi sınırlıdır (@prop:cpt-closed-bounded), bu yüzden $\mathcal{F}$ sınırlıdır. $\varepsilon > 0$ olsun. $\mathcal{F}$ tümüyle sınırlıdır, bu yüzden $C(K)$ içinde sonlu bir $\varepsilon/3$-ağı $g_1, \dots, g_m$ vardır. @thm:mcont-heine-cantor gereğince her $g_i$ düzgün süreklidir, bu yüzden $d(x, x') < \delta$ olduğunda tüm $i$ için $|g_i(x) - g_i(x')| < \varepsilon/3$ olacak şekilde bir $\delta > 0$ vardır. $f \in \mathcal{F}$ için $\lVert f - g_i \rVert_\infty < \varepsilon/3$ olacak şekilde $i$ seçin. $d(x, x') < \delta$ ise
$$ |f(x) - f(x')| \le |f(x) - g_i(x)| + |g_i(x) - g_i(x')| + |g_i(x') - f(x')| < \varepsilon . $$
Yani $\mathcal{F}$ düzgün eş süreklidir ve bu da 2. maddeyi verir.

$C(K)$ içindeki sınırlı bir küme noktasal sınırlıdır, bu yüzden 2. madde 3. maddeyi gerektirir.

Şimdi 3. madde doğru olsun ve $(f_n)$, $\mathcal{F}$ içinde bir dizi olsun. Kompakt $K$ uzayının sayılabilir yoğun bir $D$ kümesi vardır (@prop:cpt-separable). @prop:asc-diagonal önermesi $D$ üzerine kısıtlamalara uygulanırsa, bir alt dizinin $D$ kümesinin her noktasında yakınsadığını verir. Bu alt dizi eş süreklidir, bu yüzden @lem:asc-dense-convergence gereğince $C(K)$ içinde yakınsar. @prop:asc-relatively-compact önermesinin 1. maddesi gereğince $\mathcal{F}$ göreli kompakttır.

Son iddia için, kompakt bir küme kapalı ve göreli kompakttır. 2. maddeyi sağlayan kapalı bir küme göreli kompakttır ve kapanışına eşittir, bu yüzden kompakttır.
:::

::: lean thm:asc-arzela-ascoli
:::

İspatın 1. maddeden 2. maddeye geçen kısmı, $C(K)$ içindeki göreli kompakt bir kümenin düzgün eş sürekli bile olduğunu gösterir. @prop:asc-uniform-bound sayesinde 2. ve 3. maddeler doğrudan da denktir. Teorem ve ispatı, $\mathbb{R}^m$ üzerindeki bir $|\cdot|$ normu için $\lVert f \rVert_\infty = \max_{x \in K} |f(x)|$ normuyla $K \to \mathbb{R}^m$ dönüşümleri için de geçerlidir. Tek değişiklik, @prop:asc-diagonal ispatında @thm:bolzano-weierstrass yerine @prop:cpt-rm-sequential kullanılmasıdır.

::: example ex:asc-compact-sets (Fonksiyonların kompakt kümeleri)
1. $L, R \ge 0$ olsun. $|f(a)| \le R$ olan ve bütün $x, x'$ için $|f(x) - f(x')| \le L|x - x'|$ koşulunu sağlayan $f \in C[a, b]$ fonksiyonlarının kümesi kompakttır. @prop:asc-lipschitz-family gereğince eş süreklidir ve $|f(x)| \le R + L(b - a)$ olduğundan sınırlıdır. Kapalıdır, çünkü düzgün limitler iki eşitsizliği de korur.
2. $|f| \le 1$ ve $|f'| \le 1$ olan $f \in C^1[0, 1]$ fonksiyonlarının kümesi, 1. madde gereğince ($L = R = 1$ ile) göreli kompakttır. Kapalı değildir. $f_n(x) = \sqrt{(x - \frac12)^2 + n^{-2}}$ fonksiyonları $n \ge 2$ için bu kümededir ve $\tfrac12$ noktasında türevi olmayan $|x - \tfrac12|$ fonksiyonuna düzgün yakınsar.
3. $C[0, 1]$ uzayının kapalı birim yuvarı kapalı ve sınırlıdır ama eş sürekli değildir, çünkü $x^n$ fonksiyonlarını içerir (@ex:asc-equicontinuous). Yani @cor:nsp-compact-ball sonucunun söylediği gibi kompakt değildir.
:::

Bölüm girişindeki @fig:asc-opening iki durumu da gösteriyor. $\sin(nx)$ fonksiyonlarının ortak bir $\delta$ değeri yoktur ve hiçbir alt dizi düzgün yakınsamaz. $\sin(x + n)$ fonksiyonlarının eğimleri en çok $1$'dir, bu yüzden teoremin söylediği gibi bir alt dizi yakınsar.

::: pitfall
Teorem kompakt bir $K$ uzayı ister. $\mathbb{R}$ üzerinde $f$, $[0, 1]$ dışında sıfır olan, $f(\tfrac12) = 1$ olan ve eğimleri en çok $2$ olan sürekli bir fonksiyon olsun. Ötelemeleri $f_n(x) = f(x - 2n)$, @thm:nsp-ck-banach içindeki $C_b(\mathbb{R})$ uzayında sınırlı ve düzgün eş sürekli bir aile oluşturur. Ama $n \ne m$ için $\lVert f_n - f_m \rVert_\infty = 1$ olur, bu yüzden hiçbir alt dizi düzgün yakınsamaz. Tümsekler sonsuza kaçar ve onları hiçbir sonlu nokta kümesi kontrol edemez.
:::

::: check chk:asc-theorem
1. $\{ \sin(x + c) : c \in \mathbb{R} \}$ kümesi $C[0, 2\pi]$ içinde kompakt mıdır?
2. $\{ \sin(cx) : c \in \mathbb{R} \}$ kümesi $C[0, 1]$ içinde göreli kompakt mıdır?
3. @lem:asc-dense-convergence ispatında, $\{ d_1, \dots, d_m \}$ kümesinin sonlu olması nerede önem taşır?
:::
