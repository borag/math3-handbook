---
title: Alıştırmalar
source: content/N10-dynamical-systems/02-hartman-grobman/exercises.md
source_hash: "3ff5002e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:hgr-which-hyperbolic {level=1}
Bu matrislerden hangileri hiperboliktir? Hiperbolik olan her biri için $E^s$ ve $E^u$ uzaylarını verin.
$$ \begin{pmatrix} 2 & 0 \\ 0 & \frac13 \end{pmatrix}, \quad \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}, \quad \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}, \quad \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}, \quad \begin{pmatrix} 0.6 & -0.8 \\ 0.8 & 0.6 \end{pmatrix} . $$
:::

::: exercise exr:hgr-three-by-three {level=1}
Şu matrisin kararlı ve kararsız alt uzaylarını bulun:
$$ A = \begin{pmatrix} 3 & 1 & 0 \\ 0 & 3 & 0 \\ 0 & 0 & \frac12 \end{pmatrix} , $$
ve $x = (1, 1, 1)$ noktasının $A^k x$ yörüngesini $k \to \infty$ ve $k \to -\infty$ için betimleyin.
:::

::: exercise exr:hgr-time-one-eigenvalues {level=1}
$B$ gerçek bir $2 \times 2$ matris olsun. $e^B$ matrisinin özdeğerlerini $B$'nin özdeğerleri cinsinden yazın. Ancak ve ancak $B$'nin sanal eksen üzerinde özdeğeri yoksa $e^B$'nin hiperbolik olduğunu gösterin. Özdeğerleri sanal eksenin dışında olan ama $e^B$'nin bir çift karmaşık özdeğere sahip olduğu bir $B$ matrisi bulun.
:::

::: exercise exr:hgr-henon-fixed {level=1}
$a = 0.3$ için $H(x, y) = (1 - a x^2 + y, \, 0.3 x)$ olsun. $H$'nin iki sabit noktasını kesin olarak bulun, her birinde $DH$'nin özdeğerlerini hesaplayın ve her birinin bir çukur mu, bir kaynak mı, yoksa bir eyer mi olduğuna karar verin. $a$'nın hangi değerleri için $H$'nin bir sabit noktası vardır?
:::

::: exercise exr:hgr-classify {level=2}
$|\lambda|, |\mu| \notin \{ 0, 1 \}$ olacak biçimde $\lambda, \mu$ gerçek sayılar olsun. $\mathbb{R}$ üzerindeki $x \mapsto \lambda x$ ve $x \mapsto \mu x$ dönüşümlerinin, ancak ve ancak $\lambda$ ile $\mu$ aynı işaretliyse ve ya ikisi için de $|\lambda|, |\mu| < 1$ ya da ikisi için de $|\lambda|, |\mu| > 1$ ise topolojik eşlenik olduğunu gösterin. (İpucu: $h(x) = \operatorname{sign}(x) |x|^\alpha$ fonksiyonunu deneyin ve $\mathbb{R}$'nin bir homeomorfizmasının monoton olduğuna dikkat edin.)
:::

::: exercise exr:hgr-adapted-two {level=2}
$A$, satırları $(0, 1)$ ve $(-\frac12, 1)$ olan matris olsun.

1. $A$'nın büzen bir matris olduğunu ve Öklid operatör normunun $1$'den büyük olduğunu gösterin.
2. $\lVert (x, y) \rVert = \sqrt{x^2 + (2y - x)^2}$ normunun her $z$ için $\lVert A z \rVert = \lVert z \rVert / \sqrt 2$ eşitliğini sağladığını gösterin.
3. Bir özvektörün gerçek ve sanal kısımlarını kullanarak bu normun nereden geldiğini açıklayın.
:::

::: exercise exr:hgr-planar-conjugacy {level=2}
Düzlemin $\operatorname{diag}(\frac12, 2)$ ve $\operatorname{diag}(\frac13, 5)$ doğrusal dönüşümlerinin, $h(x, y) = (h_1(x), h_2(y))$ biçiminde bir eşleniklikle topolojik eşlenik olduğunu gösterin. $h$ ya da $h^{-1}$, $0$ noktasında türevlenebilir midir?
:::

::: exercise exr:hgr-power-conjugacy {level=2}
$h(x/2) = h(x)/3$ koşulunu sağlayan, $\mathbb{R}$'nin bir $h$ homeomorfizmasını bulun. $h$'nin $0$ noktasında türevlenebilir olduğunu, $h^{-1}$'in ise orada türevlenebilir olmadığını gösterin. $k(x/2) = k(x)/3$ koşulunu sağlayan bir $k$ homeomorfizması, $k'(0) \ne 0$ olacak biçimde $0$ noktasında türevlenebilir olabilir mi?
:::

::: exercise exr:hgr-koenigs-second {level=2}
$0 < |\lambda| < 1$ için $f(x) = \lambda x + x^2$ olsun. Koenigs fonksiyonunun, yani $\varphi(x) = x + a x^2 + b x^3 + O(x^4)$ fonksiyonunun $a$ ve $b$ katsayılarını bulun. $\lambda = \frac12$ için @sec:hgr-koenigs kısmındaki $4$ ve $\frac{32}{3}$ değerlerinin elde edildiğini kontrol edin.
:::

::: exercise exr:hgr-cycle-multipliers {level=2}
Kutupsal koordinatlarda $r' = r(1 - r^2)$, $\theta' = 1$ olsun.

1. Birim çemberin bir periyodik yörünge olduğunu gösterin ve $\theta = 0$ kesitindeki Poincaré dönüşümünden onun Floquet çarpanlarını bulun.
2. Vektör alanının çember üzerindeki diverjansını hesaplayarak cevabınızı @eq:pbt-multiplier ile karşılaştırıp kontrol edin.
3. Silindirik koordinatlarda $z' = c z$ denklemini ekleyin. $c$'nin hangi değerleri için $\mathbb{R}^3$ içindeki çevrim hiperboliktir ve ne zaman bir eyerdir?
:::

::: exercise exr:hgr-saddle-unstable {level=2}
$p$, $\mathbb{R}^n$ üzerindeki bir $C^1$ dönüşümün $E^u \ne \{ 0 \}$ koşulunu sağlayan hiperbolik bir sabit noktası olsun. @thm:hgr-hartman-grobman teoremini kullanarak $p$'nin kararlı olmadığını gösterin: $p$'nin öyle bir $N$ komşuluğu vardır ki $p$'nin her komşuluğu, ileri yörüngesi $N$'yi terk eden bir nokta içerir.
:::

::: exercise exr:hgr-adapted-necessary {level=3}
1. Bir norm her $x$ için $\lVert A x \rVert \le \lambda \lVert x \rVert$ koşulunu sağlıyorsa $A$'nın her özdeğerinin modülünün en çok $\lambda$ olduğunu gösterin.
2. Bir Jordan bloğu içeren bir örnekle, @thm:hgr-adapted-norm içindeki $\max(\rho_s, \rho_u) < \lambda$ koşulunun genel olarak $\max(\rho_s, \rho_u) \le \lambda$ biçimine zayıflatılamayacağını çıkarın.
3. $A$, $\mathbb{C}$ üzerinde köşegenleştirilebilir olduğunda koşulun zayıflatılabileceğini gösterin.
:::

::: exercise exr:hgr-continuous-dependence {level=3}
@lem:hgr-unique lemmasının $F = 0$ durumunda, $G$ pertürbasyonu için çözüm $u_G$ olsun; yani $k = I + u_G$, $k \circ A = (A + G) \circ k$ koşulunu sağlasın. Lipschitz sabiti $\delta$ olan iki pertürbasyon $G$ ve $G'$ için $C = 1/(1 - \lambda - \delta)$ olmak üzere $\lVert u_G - u_{G'} \rVert_\infty \le C \lVert G - G' \rVert_\infty$ eşitsizliğini gösterin. (İpucu: $u_G$, $G$'ye bağlı bir büzülme dönüşümünün sabit noktasıdır.)
:::

::: exercise exr:hgr-resonant-family {level=3}
$\lambda > 1$ ve $f(x, y) = (\lambda x, \, \lambda^2 y + x^2)$ olsun.

1. $0$ yakınındaki hiçbir $C^2$ difeomorfizmanın $f$'yi $\operatorname{diag}(\lambda, \lambda^2)$ dönüşümüne eşlenik yapmadığını gösterin.
2. $h(x, y) = (x, y + c x^2 \log|x|)$ biçiminde bir $C^1$ eşleniklik bulun.
3. $\mu \ne \lambda^2$ olmak üzere $f(x, y) = (\lambda x, \, \mu y + x^2)$ dönüşümünün, doğrusal kısmına bir polinom dönüşümle eşlenik olduğunu gösterin.
:::

::: exercise exr:hgr-koenigs-repelling {level=3}
$f$, $\mathbb{R}$ içinde $0$ yakınında tanımlı bir $C^2$ dönüşüm olsun ve $f(0) = 0$, $f'(0) = \lambda$, $|\lambda| > 1$ olsun. $f$'nin $0$ yakınında $C^2$ bir $g$ tersine sahip olduğunu ve $\varphi(x) = \lim_{n \to \infty} \lambda^n g^n(x)$ fonksiyonunun, $\varphi \circ f = \lambda \varphi$ koşulunu sağlayan, $0$ yakınında bir $C^1$ difeomorfizma olduğunu gösterin. $f(x) = 2x + x^2$ için $\varphi$'yi ikinci mertebeye kadar hesaplayın.
:::

::: exercise exr:hgr-compute-grid {level=2 compute=true}
@fig:hgr-conjugacy-grid içindeki eyeri alın: $f(x, y) = (x/2, 3y) + 0.2 \, \chi(\lVert z \rVert_2) (y^2, x^2)$. Burada $\chi$, @prop:hgr-cutoff içindeki kesme fonksiyonudur.

1. $-10 \le i, j \le 10$ için $(0.15 i, 0.15 j)$ noktalarından oluşan ızgarada, `linearize` paketiyle ya da kendi programınızla $h(z)$ değerini @alg:hgr-conjugacy ile hesaplayın ve $n = 5$, $10$ ve $15$ terim için $h(f(z)) = A h(z)$ eşitliğindeki en büyük hatayı yazdırın.
2. $|\lambda_u|^{-n} = 3^{-n}$ ve $|\lambda_s|^n = 2^{-n}$ hızları iki serinin kuyruklarını sınırlar. Bu ızgaradaki hata neden daha hızlı düşer ve sonlu bir $n$ değerinde yuvarlama düzeyine ulaşır?
3. $0.2$ yerine $2$ koyun. Yöntem hâlâ işe yarar mı? İki durumda da $F$'nin Lipschitz sabitini tahmin edin ve onu @lem:hgr-unique ispatının gerektirdiği $1 - \lambda = \frac12$ sınırıyla karşılaştırın.
:::

::: exercise exr:hgr-lean {level=2 lean=true}
$A$, köşegen elemanları $2$ ve $\frac12$ olan köşegen matris olsun ve bir `Matrix (Fin 2) (Fin 2) ℝ` olarak yazılsın. Lean'de `Matrix.det_fin_two_of` ve `norm_num` kullanarak $\det A = 1$ ve $\operatorname{tr} A = \frac52$ olduğunu ispatlayın. $A$'nın özdeğerlerinin, $\mu^2 - \frac52 \mu + 1$ polinomunun kökleri olan $2$ ve $\frac12$ olduğunu elle çıkarın.
:::

::: exercise exr:hgr-hartman {level=4 source=hartman1960}
Hartman'ın makalesi [@hartman1960] teoremi önce dönüşümler için ispatlar ve akışlar için olan sürümü ondan çıkarır.

1. Onun lemmasının ifadesini okuyun. Doğrusal dönüşümün pertürbasyonu hakkında ne varsayar ve bu, @lem:hgr-unique ile karşılaştırıldığında nasıldır?
2. Eşleniklik için kurduğu yapıyı @eq:hgr-operator içindeki büzülme dönüşümüyle karşılaştırın. Her iki akıl yürütme, pertürbasyonun küçük bir Lipschitz sabitine sahip olduğunu nerede kullanır?
3. Dönüşümlerden akışlara nasıl geçtiğini açıklayın ve @thm:hgr-flows ispatıyla karşılaştırın.
:::

::: exercise exr:hgr-grobman {level=4 source=grobman1959}
Grobman'ın notu [@grobman1959], akışlar için teoremi Hartman'dan bağımsız olarak duyurdu.

1. Notu ya da zbMATH içindeki değerlendirmesini kullanarak Grobman'ın teoremini ifade edin: sistem sınıfını, özdeğerler üzerindeki koşulu ve sonucu yazın.
2. Onun varsayımlarının @thm:hgr-flows teoreminin varsayımlarını gerektirdiğini gösterin ve onun sonucunu bu teoremden çıkarın.
3. Bu bölümdeki akışlar için teorem yereldir. Hiperbolik bir denge noktasına sahip olup tüm uzayda doğrusal kısmıyla eşlenik olmayan bir sistem örneği bulun.
:::
