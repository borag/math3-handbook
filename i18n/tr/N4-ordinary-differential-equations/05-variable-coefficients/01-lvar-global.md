---
title: Doğrusal sistemler bütün zamanlar için vardır
source: content/N4-ordinary-differential-equations/05-variable-coefficients/01-lvar-global.md
source_hash: "16059ab0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2, sabit bir $A$ matrisiyle verilen $\mathbf{x}' = A\mathbf{x}$ denklemini matris üsteliyle çözdü. Bundan sonra matris zamana bağlı olabilir. Genel durumda çözümler için bir formül yoktur ama çözüm kümesinin yapısı aynı kalır ve bu bölümün konusu bu yapıdır. İlk olgu şudur: doğrusal bir sistemde patlama olmaz, çözümleri katsayıları var olduğu sürece yaşar.

## Teorem

$J$ açık bir aralık olsun ve $A \colon J \to \mathbb{R}^{n \times n}$ ile $\mathbf{b} \colon J \to \mathbb{R}^n$ sürekli olsun. Şu sistemi inceliyoruz:
$$ \mathbf{x}' = A(t) \mathbf{x} + \mathbf{b}(t) , \qquad t \in J , $$ {#eq:lvar-system}
ve şu homojen sistemi:
$$ \mathbf{x}' = A(t) \mathbf{x} . $$ {#eq:lvar-homogeneous}
Çözüm, $J$ içindeki bir alt aralıkta türevlenebilen ve denklemi orada sağlayan bir fonksiyondur. $\mathbb{R}^n$ üzerindeki bir normdan gelen operatör normunu, yani $\lVert A(t) \rVert$ değerini kullanıyoruz.

::: theorem thm:lvar-global (Doğrusal sistemler bütün aralıkta vardır)
Her $t_0 \in J$ ve her $\boldsymbol{\xi} \in \mathbb{R}^n$ için @eq:lvar-system sisteminin, $J$ üzerinde tanımlı ve $\mathbf{x}(t_0) = \boldsymbol{\xi}$ koşulunu sağlayan tek bir çözümü vardır. $t \in J$ için bu çözüm şunu sağlar:
$$ \lVert \mathbf{x}(t) \rVert \le \Big( \lVert \boldsymbol{\xi} \rVert + \Big| \int_{t_0}^t \lVert \mathbf{b}(s) \rVert \, ds \Big| \Big) \exp \Big| \int_{t_0}^t \lVert A(s) \rVert \, ds \Big| . $$ {#eq:lvar-bound}
:::

::: proof
$\mathbf{f}(t, \mathbf{x}) = A(t)\mathbf{x} + \mathbf{b}(t)$ alanı $U = J \times \mathbb{R}^n$ üzerinde süreklidir. $J$ içindeki kompakt bir $K$ aralığında $L = \max_K \lVert A \rVert$ sayısı sonludur ve
$$ \lVert \mathbf{f}(t, \mathbf{x}) - \mathbf{f}(t, \mathbf{y}) \rVert = \lVert A(t)(\mathbf{x} - \mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert \qquad (t \in K) . $$
Demek ki $\mathbf{f}$, $\mathbf{x}$ bakımından yerel Lipschitz'tir ve @thm:exu-maximal gereğince $\mathbf{x}(t_0) = \boldsymbol{\xi}$ koşulunu sağlayan tek bir maksimal çözüm vardır. Her çözüm onun bir kısıtlamasıdır. $\lVert \mathbf{f}(t, \mathbf{x}) \rVert \le \lVert \mathbf{b}(t) \rVert + \lVert A(t) \rVert \, \lVert \mathbf{x} \rVert$ olduğundan alanın büyümesi doğrusaldır ve @prop:exu-linear-growth maksimal çözümün bütün $J$ üzerinde var olduğunu söyler.

Sınır için $t \ge t_0$ alalım. Denklemin integral biçimi şunu verir:
$$ \lVert \mathbf{x}(t) \rVert \le \lVert \boldsymbol{\xi} \rVert + \int_{t_0}^t \lVert \mathbf{b}(s) \rVert \, ds + \int_{t_0}^t \lVert A(s) \rVert \, \lVert \mathbf{x}(s) \rVert \, ds . $$
İlk iki terim $t$'nin artan bir fonksiyonunu oluşturur, bu yüzden @thm:dep-gronwall teoreminin son cümlesi @eq:lvar-bound eşitsizliğini verir. $t < t_0$ için aynı akıl yürütmeyi $\mathbf{y}(s) = \mathbf{x}(t_0 - s)$ fonksiyonuna uygulayın. Bu fonksiyon, $-A(t_0 - s)$ ve $-\mathbf{b}(t_0 - s)$ ile kurulan sistemi çözer.
:::

Teorem, katsayıları pürüzsüz olan doğrusal olmayan denklemler için bozulur. $x(0) = 1$ koşuluyla $x' = x^2$ denkleminin çözümü $1/(1 - t)$'dir. Alan bir polinom olduğu hâlde bu çözüm $t = 1$'e varmadan önce her sınırlı kümeyi terk eder. Doğrusal bir sistem bunu yapamaz. Çözümleri ancak $J$'nin bir ucunda, yani $A$ ya da $\mathbf{b}$'nin büyüyebildiği yerde büyük olabilir.

İkinci bir sonuç şudur: $J$ üzerindeki bütün çözümlerin kümesinin tanımı her başlangıç zamanı için aynıdır. $J$ üzerindeki her çözüm, $J$'nin herhangi bir noktasındaki değeriyle belirlenir ve herhangi bir noktadaki her değeri $J$ üzerinde bir çözüm alır. Bir sonraki kısımda bu, bir vektör uzayı hakkında bir ifade olur.

## n. mertebeden denklemler

$J$ üzerinde sürekli $p_0, \dots, p_{n-1}$ ve $g$ katsayılarıyla verilen $n$. mertebeden doğrusal denklem şudur:
$$ y^{(n)} + p_{n-1}(t) y^{(n-1)} + \dots + p_1(t) y' + p_0(t) y = g(t) . $$ {#eq:lvar-order-n}
$\mathbf{x} = (y, y', \dots, y^{(n-1)})$ alınırsa bu denklem @eq:lvar-system biçiminde bir sisteme dönüşür. $A(t)$ matrisi, $a_k$ yerine $p_k(t)$ yazılmış @eq:lsys-companion eşlik matrisidir ve $\mathbf{b}(t) = (0, \dots, 0, g(t))$'dir. Bir $y$ fonksiyonu ancak ve ancak $\mathbf{x}$ sistemi çözüyorsa @eq:lvar-order-n denklemini çözer. Bu yüzden @thm:lvar-global, verilen $y(t_0), y'(t_0), \dots, y^{(n-1)}(t_0)$ değerleri için $J$ üzerinde tek bir çözüm verir.

@eq:lvar-order-n denkleminin baş katsayısı $1$'dir. $a(t) y'' + b(t) y' + c(t) y = 0$ denklemi yalnızca $a(t)$'ye bölündükten sonra bu biçime gelir, yani yalnızca $a$'nın sıfırı olmayan bir aralıkta. $a$'nın sıfırları doğruyu aralıklara böler ve teorem bu aralıkların her birinde geçerlidir. $a$'nın bir sıfırında çözümler sonsuza ıraksayabilir. Bölüm 6 bu tekil noktaları inceler.

::: example ex:lvar-legendre (Birinci dereceden Legendre denklemi)
$(1 - t^2) y'' - 2t y' + 2y = 0$ denkleminin baş katsayısı $1 - t^2$'dir ve sıfırları $\pm 1$'dedir. $J = (-1, 1)$ üzerinde denklem şudur:
$$ y'' - \frac{2t}{1 - t^2} y' + \frac{2}{1 - t^2} y = 0 , $$
katsayılar süreklidir ve bütün çözümler $(-1, 1)$ aralığının tamamında vardır. Bir çözüm $y = t$'dir ve bu çözüm $\mathbb{R}$'ye uzanır. Bir diğeri şudur:
$$ Q_1(t) = \frac{t}{2} \ln \frac{1 + t}{1 - t} - 1 , $$
bunu @sec:lvar-second-order kısmında türeteceğiz. $L(t) = \frac12 \ln \frac{1 + t}{1 - t}$ ile $L' = 1/(1 - t^2)$ olur ve doğrudan hesap şunu verir:
$$ (1 - t^2) Q_1'' - 2t Q_1' + 2 Q_1 = 1 + \frac{1 + t^2}{1 - t^2} - \frac{2t^2}{1 - t^2} - 2 = 0 . $$
$t \to 1$ iken $Q_1(t) \to \infty$ olur. Yani çözüm, teoremin söylediği gibi $(-1, 1)$ aralığının tamamında vardır ve ucunun ötesine uzanmaz.
:::

::: example ex:lvar-airy (Airy denklemi)
@ex:foe-airy örneğindeki $y'' = t y$ denkleminin katsayıları $p_1 = 0$ ve $p_0 = -t$'dir ve $\mathbb{R}$ üzerinde süreklidir. Bu yüzden her çözüm bütün $t \in \mathbb{R}$ için vardır. $\lVert (y, y') \rVert = \max(|y|, |y'|)$ normu ve $\lVert A(t) \rVert = \max(1, |t|)$ ile @eq:lvar-bound sınırı, $|t| \ge 1$ için $|y(t)| \le C e^{t^2/2}$ verir. Airy fonksiyonlarının gerçek büyümesi $e^{\frac23 t^{3/2}}$ gibidir ve çok daha küçüktür. Grönwall eşitsizliğinin sınırı çoğu zaman gerçek değerden çok uzaktır ama patlamayı dışlamaya yeter.
:::

::: check chk:lvar-global
1. @thm:lvar-global, $t y'' + y' + t y = 0$ denklemine hangi aralıklarda uygulanır?
2. @thm:lvar-global teoreminin ispatı $x' = x^2$ için neden işe yaramaz?
3. $x(0) = 1$ koşuluyla $x' = (\sin t) x$ denkleminin çözümünü @eq:lvar-bound ile sınırlayın ve kesin çözümle karşılaştırın.
:::
