---
title: Dejenere çekirdekler
source: content/N24-integral-equations/02-fredholm-determinant/02-fdet-degenerate.md
source_hash: "71d55bc7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bazı integral denklemleri baştan beri sonlu sistemlerdir. Şu denklemde
$$ u(x) - \lambda \int_0^1 (xy + x^2 y^2) \, u(y) \, dy = 1 $$ {#eq:fdet-degenerate-example}
integral, $c_1 = \int_0^1 y\,u(y)\,dy$ ve $c_2 = \int_0^1 y^2 u(y)\,dy$ sayılarıyla $c_1 x + c_2 x^2$'dir. Demek ki yalnızca iki bilinmeyenimiz vardır.

::: definition def:fdet-degenerate (Dejenere çekirdekler ve karakteristik değerler)
$[a, b]$ bir aralık olsun ve $k$, $[a, b]^2$ üzerinde sürekli bir fonksiyon, operatörü de $(Ku)(x) = \int_a^b k(x, y) \, u(y) \, dy$ olsun.

1. $[a, b]$ üzerinde $k(x, y) = \sum_{i=1}^N a_i(x) \, b_i(y)$ olan sürekli $a_1, \dots, a_N$ ve $b_1, \dots, b_N$ fonksiyonları varsa $k$'ye **dejenere çekirdek** (degenerate kernel) denir.
2. $u = \lambda K u$ olan sürekli bir $u \ne 0$ varsa $\lambda \in \mathbb{C}$ sayısına, $k$ için, **çekirdeğin karakteristik değeri** (characteristic value) denir.
:::

Bir karakteristik değer hiçbir zaman 0 değildir ve $\lambda$, ancak ve ancak $\mu = \frac1\lambda$, $K$'nin bir özdeğeriyse bir karakteristik değerdir. Fredholm denkleminde parametre integralin önündedir, dolayısıyla onun determinantı $\mu$'yü değil, $\lambda$'yı görür.

::: proposition prop:fdet-degenerate (Dejenere bir çekirdek bir matristir) {lean="none: the library has the determinant identity for matrices but not integral operators with such kernels"}
$[a, b]$ üzerinde sürekli $a_i, b_i$ ile $k(x, y) = \sum_{i=1}^N a_i(x) \, b_i(y)$ olsun, $g$ sürekli ve $\lambda \in \mathbb{C}$ olsun. Şöyle koyun:
$$ A = (A_{ij}) , \quad A_{ij} = \int_a^b b_i(y) \, a_j(y) \, dy , \qquad \beta_i = \int_a^b b_i(y) \, g(y) \, dy . $$

1. $u$, $u - \lambda K u = g$'nin sürekli bir çözümüyse, $c_i = \int_a^b b_i u$ olan $c$ vektörü $(I - \lambda A) c = \beta$'yı çözer. $c$ bu sistemi çözüyorsa $u = g + \lambda \sum_j c_j a_j$ integral denklemini çözer. $u$ çözümleri ile $c$ çözümleri arasındaki bu iki dönüşüm birbirinin tersidir.
2. $\det(I - \lambda A) \ne 0$ ise integral denkleminin her $g$ için tam olarak bir sürekli çözümü vardır.
3. $\det(I - \lambda A) = 0$ ise $\lambda$ bir karakteristik değerdir ve $u = \lambda K u$'nun çözümleri, boyutu $\dim \ker (I - \lambda A)$ olan bir uzay oluşturur.
:::

::: proof
Her sürekli $u$ için, $c_j = \int b_j u$ ile $Ku = \sum_j c_j a_j$'dir. Bu $c_j$'lerle $u = g + \lambda \sum_j c_j a_j$ ise $b_i$ ile çarpın ve integral alın. Bu, $c_i = \beta_i + \lambda \sum_j A_{ij} c_j$ verir ve bu, sistemdir.

Tersine, $c$ sistemi çözsün ve $u = g + \lambda \sum_j c_j a_j$ tanımlayın. O zaman $\int b_i u = \beta_i + \lambda \sum_j A_{ij} c_j = c_i$'dir. Demek ki $Ku = \sum_j c_j a_j$ ve $u = g + \lambda K u$'dur.

Son hesap, $c \mapsto u \mapsto \big(\int b_i u\big)$'nun özdeşlik dönüşümü olduğunu da gösterir. İlki, $u \mapsto c \mapsto g + \lambda \sum_j c_j a_j = u$'nun özdeşlik dönüşümü olduğunu gösterir. Bu, 1. maddeyi ispatlar. $\lambda = 0$ için iki tarafın da tam olarak bir çözümü vardır. 2. ve 3. maddeler doğrusal cebirden çıkar; 3. madde $g = 0$ ve $\beta = 0$ iledir. Burada iki dönüşüm doğrusaldır, dolayısıyla boyutu korurlar ve $\det I = 1$ olduğundan $\lambda \ne 0$'dır.
:::

$\det(I - \lambda A)$ sayısı bu bölümün ilk Fredholm determinantıdır. $\lambda$'nın, derecesi en çok $N$ olan ve $\lambda = 0$'da değeri 1 olan bir polinomudur. $a_i, b_i$ fonksiyonları tek türlü belirli değildir, ama @sec:fdet-series kısmı polinomun yalnızca $k$'ye bağlı olduğunu gösterir.

::: example ex:fdet-two-unknowns (İki bilinmeyen)
@eq:fdet-degenerate-example için $a_1 = x$, $a_2 = x^2$ ve $b_1 = y$, $b_2 = y^2$ alın. O zaman
$$ A = \begin{bmatrix} \frac13 & \frac14 \\ \frac14 & \frac15 \end{bmatrix} , \qquad \det(I - \lambda A) = 1 - \frac{8}{15} \lambda + \frac{1}{240} \lambda^2 . $$
Sıfırlar $\lambda = 64 \pm 4\sqrt{241}$'dir, yaklaşık $1.9033$ ve $126.0967$. $\lambda = 1$ için determinant $\frac{113}{240}$'tır. $g = 1$ ile $\beta = (\frac12, \frac13)$'tür ve sistemin çözümü $c = \big(\frac{116}{113}, \frac{250}{339}\big)$'dur. Demek ki
$$ u(x) = 1 + \frac{116}{113}\,x + \frac{250}{339}\,x^2 . $$
:::

::: example ex:fdet-no-characteristic (Hiç karakteristik değer yok)
$[0, 2\pi]$ üzerinde $k(x, y) = \sin x \cos y$ alın. Burada $N = 1$ ve $A_{11} = \int_0^{2\pi} \cos y \sin y \, dy = 0$'dır. Demek ki her $\lambda$ için $\det(I - \lambda A) = 1$'dir ve $k$'nin hiç karakteristik değeri yoktur. $u - \lambda K u = g$ denkleminin her $\lambda$ için yalnız bir çözümü vardır: $u(x) = g(x) + \lambda \sin x \int_0^{2\pi} g(y) \cos y \, dy$.
:::

@fig:fdet-degenerate küçük sistemin nedenini gösterir. Bu, matrisler için bir özdeşliktir ve onu sık sık kullanırız.

::: figure fig:fdet-degenerate {fig=n24-fdet-degenerate width=0.82}
İntegralin yerine $n$ düğümlü bir toplam konduktan sonra dejenere bir çekirdek, sütunları $a_j(x_i)$ olan uzun bir matris ile satırları $b_i(x_j)$ olan geniş bir matrisin çarpımıdır. Öteki sıradaki çarpım, $n$'ye bölününce, $N$ boyutlu küçük bir matristir ve $A$'ya yakındır.
:::

::: lemma lem:fdet-sylvester (Bir çarpımın iki sırası)
$P$ bir $n \times N$ matris ve $Q$ bir $N \times n$ matris, elemanları karmaşık olsun. O zaman $\det(I_n - PQ) = \det(I_N - QP)$'dir.
:::

::: proof
$M = \begin{bmatrix} I_n & P \\ Q & I_N \end{bmatrix}$ blok matrisini iki yolla çarpın:
$$ M \begin{bmatrix} I_n & 0 \\ -Q & I_N \end{bmatrix} = \begin{bmatrix} I_n - PQ & P \\ 0 & I_N \end{bmatrix} , \qquad \begin{bmatrix} I_n & 0 \\ -Q & I_N \end{bmatrix} M = \begin{bmatrix} I_n & P \\ 0 & I_N - QP \end{bmatrix} . $$
Çarpanın determinantı 1'dir. Demek ki $\det M$, hem $\det(I_n - PQ)$'ya hem $\det(I_N - QP)$'ye eşittir.
:::

::: pitfall pit:fdet-lambda-side (Parametrenin yeri)
Operatörler üzerine kitaplar $(\mu I - K) u = g$ yazar, Fredholm denklemi ise $(I - \lambda K) u = g$'dir. $\mu = \frac1\lambda$ için ikisi, sağ taraftaki bir çarpan farkıyla, aynıdır. Sonsuz çoklukta $\mu_j$ özdeğeri varsa bunlar 0'a yaklaşır. O zaman $\lambda_j$ karakteristik değerleri, bir tam fonksiyonun sıfırlarının yaptığı gibi, sonsuza gider.
:::

::: check chk:fdet-degenerate
1. $[-1, 1]$ üzerinde $k(x, y) = 1 + xy$ için $A$ matrisini ve $\det(I - \lambda A)$'yı bulun.
2. $[0, 2\pi]$ üzerinde $k(x, y) = \cos(x - y)$'yi dejenere bir çekirdek olarak yazın ve karakteristik değerlerini, çözüm uzaylarının boyutuyla birlikte bulun.
3. $[0, 1]$ üzerindeki $xy$ çekirdeği ve $\lambda = 3$ için, $u - \lambda K u = g$'nin çözümü olmadığı sürekli bir $g$ bulun.
:::
