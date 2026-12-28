---
title: Türevlenebilir dışbükey fonksiyonlar
source: content/C4-optimization/02-convex-functions/03-cvxf-first-order.md
source_hash: "71ccbdc9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonraki bölümlerdeki fonksiyonların çoğu türevlenebilirdir ve bunlar için dışbükeyliğin gradyanla ve Hesse matrisiyle yapılan testleri vardır. N2 bunların başlıcalarını ispatladı. Bu kısım onları bir araya getirir, monoton gradyanı ekler ve optimizasyon için en önemli sonucu çıkarır: dışbükey bir fonksiyon için yerel bir koşul, global bir minimum verir.

## Teğet düzlem grafiğin altında kalır

Bu kısımda $C \subseteq \mathbb{R}^n$ açık ve dışbükeydir, $f \colon C \to \mathbb{R}$ de türevlenebilirdir.

::: theorem thm:cvxf-first-order (Birinci mertebeden koşul)
1. $f$ fonksiyonu ancak ve ancak şu koşul sağlanıyorsa dışbükeydir:
$$ f(y) \ge f(x) + \langle \nabla f(x), y - x \rangle \qquad \text{şu noktaların her biri için: } x, y \in C . $$ {#eq:cvxf-first-order}
2. $f$ fonksiyonu ancak ve ancak @eq:cvxf-first-order eşitsizliği her $x \ne y$ için kesinse kesin dışbükeydir.
:::

::: proof
Madde 1, N2'deki @prop:ext-convex-tangent önermesidir. Madde 2, @exr:cvxf-first-order-proof alıştırmasıdır.
:::

::: lean thm:cvxf-first-order
:::

@eq:cvxf-first-order eşitsizliğinin sağ tarafı, grafiği $x$ noktasındaki teğet düzlem olan afin fonksiyondur. Yani türevlenebilir dışbükey bir fonksiyon, teğet düzlemlerinin her birinin üstünde kalır. $x = y$ için eşitlik sağlandığından da fonksiyon bunların supremumudur:
$$ f(y) = \sup_{x \in C} \big( f(x) + \langle \nabla f(x), y - x \rangle \big) . $$
@eq:cvxf-first-order eşitsizliği, $x$ noktasındaki yerel bilgiyi, yani değeri ve gradyanı, $f$ için $C$ üzerinde her yerde geçerli bir alt sınıra çevirir. Dışbükey problemlerin kesin bir güvenceyle çözülebilmesinin nedeni budur; Bölüm 6-8'deki yöntemler her adımda bu sınırı kullanır.

## Monoton gradyanlar

@eq:cvxf-first-order eşitsizliğini, $x$ ile $y$ yer değiştirmiş hâliyle toplayın. $f$ değerleri sadeleşir ve geriye yalnızca $\nabla f$ dönüşümünün bir özelliği kalır.

::: proposition prop:cvxf-monotone-gradient (Dışbükeylik ve monoton gradyanlar)
$f$ fonksiyonu ancak ve ancak şu koşul sağlanıyorsa dışbükeydir:
$$ \langle \nabla f(x) - \nabla f(y), x - y \rangle \ge 0 \qquad \text{şu noktaların her biri için: } x, y \in C . $$ {#eq:cvxf-monotone}
:::

::: proof
$f$ dışbükeyse $f(y) \ge f(x) + \langle \nabla f(x), y - x \rangle$ ile $f(x) \ge f(y) + \langle \nabla f(y), x - y \rangle$ eşitsizliklerini toplayarak @eq:cvxf-monotone elde edilir. Karşıt yön @exr:cvxf-monotone-convex alıştırmasıdır: $f$'yi $x$'ten $y$'ye giden doğru parçasına kısıtlayın ve $\varphi(t) = f(x + t(y - x))$ fonksiyonunun türevinin azalmayan olduğunu gösterin.
:::

::: lean prop:cvxf-monotone-gradient
:::

$\langle F(x) - F(y), x - y \rangle \ge 0$ koşulunu sağlayan bir $F \colon C \to \mathbb{R}^n$ dönüşümüne monoton denir. $n = 1$ için koşul $(f'(x) - f'(y))(x - y) \ge 0$ olduğunu söyler, yani $f'$ azalmayandır. Bu, N1'deki testtir. $\mathbb{R}^n$ içinde koşul, gradyanın hiç geri dönmediğini söyler: iki nokta arasında gradyanın değişimi, bu noktalar arasındaki adımla en çok $90°$'lik bir açı yapar. Simetrik bir $A$ ile $f(x) = \frac12 x^{\mathsf T} A x$ için $\nabla f(x) = Ax$ olur ve @eq:cvxf-monotone koşulu $(x - y)^{\mathsf T} A (x - y) \ge 0$ haline gelir. Demek ki bu kuadratik fonksiyon ancak ve ancak $A$ pozitif yarı tanımlıysa dışbükeydir.

## İkinci mertebeden test

::: proposition prop:cvxf-hessian-test (Hesse matrisi testi) {lean="none: Mathlib has the second derivative test for convexity only for functions of one real variable"}
$f$, $C$ üzerinde $C^2$ sınıfından olsun.

1. $f$ fonksiyonu ancak ve ancak her $x \in C$ için $\nabla^2 f(x)$ pozitif yarı tanımlıysa dışbükeydir.
2. Her $x \in C$ için $\nabla^2 f(x)$ pozitif tanımlı ise $f$ kesin dışbükeydir.
:::

::: proof
Bu, N2'deki @prop:ext-convex-hessian önermesidir. Orada $\nabla^2 f(x)$ yerine $H_f(x)$ yazılır.
:::

Madde 2'nin karşıtı doğru değildir: $f(x) = x^4$, $\mathbb{R}$ üzerinde kesin dışbükeydir ama $f''(0) = 0$ olur. Negatif entropi için Hesse matrisi $\operatorname{diag}(1/x_1, \dots, 1/x_n)$ matrisidir; log-sum-exp için @prop:cvxf-log-sum-exp önermesindeki matristir. $b = \pm 1$ olan tek bir $(a, b)$ örneğinin lojistik kaybı $\ell(w) = \log(1 + e^{-b \langle a, w \rangle})$ için $\sigma(u) = 1 / (1 + e^{-u})$ ve $u = b \langle a, w \rangle$ yazın. Zincir kuralı şunu verir:
$$ \nabla \ell(w) = -\sigma(-u) \, b a , \qquad \nabla^2 \ell(w) = \sigma(u) \sigma(-u) \, a a^{\mathsf T} , $$
ve $a a^{\mathsf T}$ pozitif yarı tanımlı olduğundan $\ell$ dışbükeydir. $\sigma(u) \sigma(-u) \le \frac14$ olduğundan Hesse matrisi her yönde en çok $\frac14 \lVert a \rVert^2$ kadardır. @exr:cvxf-logistic bu sınırı kullanır.

## Dışbükey fonksiyonların minimumları

::: proposition prop:cvxf-minimizers (Dışbükey fonksiyonların yerel minimumları globaldir)
$f \colon \mathbb{R}^n \to \mathbb{R} \cup \{ +\infty \}$ dışbükey olsun.

1. $f(x^\star) < \infty$ olan her yerel minimum $x^\star$, global bir minimumdur.
2. Global minimum noktalarının kümesi dışbükeydir.
3. $f$, $\operatorname{dom} f$ üzerinde kesin dışbükeyse en çok bir minimum noktası vardır.
4. $f$ açık dışbükey bir $C$ kümesi üzerinde türevlenebilirse, bir $x^\star \in C$ noktası ancak ve ancak $\nabla f(x^\star) = 0$ ise $f$'yi $C$ üzerinde minimize eder.
:::

::: proof
1. $x^\star$ yerel bir minimum olsun ve $\lVert z - x^\star \rVert < r$ için $f(x^\star) \le f(z)$ olsun. $y$ herhangi bir nokta olsun. Küçük $t > 0$ için $z = (1 - t) x^\star + t y$ noktası $x^\star$'a $r$'den yakındır, dolayısıyla $f(x^\star) \le f(z) \le (1 - t) f(x^\star) + t f(y)$ olur. Her iki taraftan $(1 - t) f(x^\star)$ çıkarın ve $t$'ye bölün: $f(x^\star) \le f(y)$.
2. Minimum noktaları, $\min f$ düzeyindeki alt düzey kümesini oluşturur ve bu küme, @sec:cvxf-definition kısmında gösterildiği gibi dışbükeydir.
3. $x \ne y$ noktalarının ikisi de $f$'yi $m$ değeriyle minimize ediyorsa $f(\frac12 (x + y)) < \frac12 m + \frac12 m = m$ olur. Bu mümkün değildir.
4. $\nabla f(x^\star) = 0$ ise @eq:cvxf-first-order eşitsizliği her $y \in C$ için $f(y) \ge f(x^\star)$ verir. Bu, N2'deki @thm:convex-critical-global teoremidir. Tersine, bir iç noktadaki minimumun gradyanı @thm:fermat-rn gereğince sıfırdır.
:::

::: lean prop:cvxf-minimizers
:::

Dışbükey bir fonksiyon için $\nabla f(x) = 0$, tek bir noktada kontrol edilebilen bir global optimallik sertifikasıdır. Dışbükey olmayan $(x^2 - 1)^2$ çift kuyusunda $x = 0$ noktasındaki sıfır gradyan yerel bir maksimum verir. Bölüm 3, madde 4'ü kısıtlara, @sec:cvxf-subgradients ise gradyanı olmayan fonksiyonlara genişletir.

`examples/C4/convfn/` içindeki `CheckConvex` programı, dışbükeylik eşitsizliğini ve gradyan verildiğinde @eq:cvxf-monotone eşitsizliğini rastgele noktalarda test eder. Çift kuyu için yaklaşık $0.93$'lük bir ihlal bulur. Mümkün olan en büyük değer $1$'dir.

::: check chk:cvxf-first-order
$f(x, y) = x^2 + xy + y^2 - 3x$ olsun. Hesse matrisini bulun ve $f$'nin kesin dışbükey olduğunu gösterin. Sonra minimum noktasını ve minimum değeri bulun.
:::
