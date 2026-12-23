---
title: "Alıştırmalar"
source: content/N11-elliptic-equations/12-elliptic-systems/exercises.md
source_hash: "27c181df"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Başka bir şey söylenmezse $U \subset \mathbb{R}^n$ açıktır, $n \ge 2$'dir ve katsayılar gerçek, sınırlı ve ölçülebilirdir. $\omega = \frac{x}{|x|}$ ve $r = |x|$ harfleri @sec:esy-counterexample kısmındaki gibidir.

::: exercise exr:esy-count {level=1}
$n = N = 3$ olsun ve $A$, $3 \times 3$ matrislerinin doğrusal bir dönüşümü olsun.

1. Kaç tane $A_{ij}^{\alpha\beta}$ katsayısı vardır?
2. Bütün $\xi$ ve $\eta$ için $A \xi : \eta = \xi : A \eta$ ise bunların kaçını serbestçe seçebiliriz?
3. Elastik bir cisimde $A \xi$, yalnızca $\operatorname{sym} \xi$'ye bağlı olan simetrik bir matristir ve form simetriktir. Malzemenin kaç serbest sayısı vardır? @eq:esy-lame-coefficients içinde kaçı kalır?
:::

::: exercise exr:esy-rotation-part {level=1}
1. $w \in \mathbb{R}^3$ ve $u(x) = w \times x$ olsun. $\nabla u$, $e(u)$ ve $\sigma(u)$'yu bulun.
2. Düzlemde, $R$, $\theta$ açısıyla dönme olmak üzere, $u(x) = R x - x$ olsun. $e(u)$'yu bulun. $\theta = \frac\pi2$ için bulunan değer @eq:esy-strain hakkında ne söyler?
:::

::: exercise exr:esy-rank-one {level=1}
1. $p, q \in \mathbb{R}^2$ için $\det(p \otimes q) = 0$ olduğunu gösterin.
2. Determinantı $0$ olan her $2 \times 2$ matrisinin $p \otimes q$ biçiminde olduğunu gösterin.
3. Bu iki olgu @prop:esy-separate önermesindeki $|\xi|^2 + t \det \xi$ formu hakkında ne söyler? Form hangi matrisler için $t$'ye bağlı değildir?
:::

::: exercise exr:esy-hedgehog-power {level=1}
$\mathbb{R}^n$'de, $n \ge 3$ ile, $u = \frac{x}{|x|}$ olsun. $\int_{B_r} |\nabla u|^2 \, dx$'i ve @eq:esy-scaled-energy içindeki $E(0, r)$'yi hesaplayın. Sonucu @eq:esy-hedgehog-energy ile kontrol edin ve onu, $\omega_4 = \frac{\pi^2}{2}$ olan $n = 4$ için hesaplayın.
:::

::: exercise exr:esy-separate-proof {level=2}
@prop:esy-separate önermesini ispatlayın.

1. $|\det \xi| \le \frac12 |\xi|^2$ olduğunu gösterin ve eşitliğin geçerli olduğu matrisleri bulun.
2. Üç maddeyi ispatlayın. Madde 3 için $u \in C_c^\infty(U; \mathbb{R}^2)$ ile başlayın.
:::

::: exercise exr:esy-rigid {level=2}
$b \in \mathbb{R}^n$ ve antisimetrik bir $W$ matrisiyle $u(x) = b + Wx$ alanına *katı hareket* denir.

1. Her katı hareket için $e(u) = 0$ olduğunu gösterin.
2. Pürüzsüz $u$ ve bütün $i, j, k$ için, $e = e(u)$ olmak üzere, $\partial_i \partial_j u^k = \partial_i e_{jk} + \partial_j e_{ik} - \partial_k e_{ij}$ olduğunu gösterin.
3. $U$ bağlantılı olsun ve $u \in H^1(U; \mathbb{R}^n)$, $e(u) = 0$'ı sağlasın. $u$'nun bir katı hareket olduğunu gösterin.
4. Bütün katı hareketlerin uzayının boyutu nedir?
:::

::: exercise exr:esy-korn-sharp {level=2}
$U \ne \emptyset$ olsun.

1. @eq:esy-korn eşitsizliğinde eşitliği sağlayan bir $u \in C_c^\infty(U; \mathbb{R}^n)$, $u \ne 0$, bulun.
2. $\int |\nabla u|^2 \, dx \, / \int |e(u)|^2 \, dx$'in, $u \in C_c^\infty(U; \mathbb{R}^n)$'ler için $[1, 2]$'deki her değeri aldığını, başka hiçbir değeri almadığını gösterin.
:::

::: exercise exr:esy-triangular {level=2}
$U$ sınırlı olsun, $a$ ve $b$, @eq:ewk-elliptic koşulunu sağlayan matrisler olsun ve $c$ herhangi bir sınırlı $n \times n$ matrisi olsun. $u = (u^1, u^2)$ için şu sistemi ele alın:
$$ -\operatorname{div}(a \nabla u^1) = f^1 , \qquad -\operatorname{div}(c \nabla u^1 + b \nabla u^2) = f^2 . $$

1. $c$ ne kadar büyük olursa olsun, her $f \in L^2(U; \mathbb{R}^2)$ için yalnız bir $u \in H_0^1(U; \mathbb{R}^2)$ zayıf çözümünün bulunduğunu gösterin.
2. Büyük $c$ için Legendre koşulu sağlanmayabilir. $(u^1, \frac1K u^2)$ için olan sistemin onu sağladığı bir $K > 0$ sayısı bulun.
3. $f = 0$ olsun. $u^1$'in $U$'nun kompakt alt kümeleri üzerinde Hölder sürekli olduğunu gösterin. $a$'nın elemanları Hölder sürekliyse aynısını $u^2$ için gösterin.
:::

::: exercise exr:esy-density-curve {level=2}
$S$, @lem:esy-density-set lemmasındaki küme olsun.

1. $0 < a < n$ ile $B_1 \subset \mathbb{R}^n$ üzerinde $g(x) = |x|^{-a}$ olsun. Hangi $s$'ler için $S = \{0\}$'dır?
2. $0 < a < 1$ ile $B_1 \subset \mathbb{R}^2$ üzerinde $g(x) = |x_2|^{-a}$ olsun. Hangi $s \in [0, 2)$'ler için $S$, $\{ x_2 = 0 \}$ doğru parçasıdır? Lemmayla karşılaştırın.
3. $\Gamma \subset U$ uzunluğu pozitif olan bir eğri olsun. $g \ge 0$ olan hiçbir $g \in L^1(U)$ için $\limsup_{r \to 0} \frac1r \int_{B_r(x)} g \, dy > 0$'ın $\Gamma$'nın bütün $x$ noktalarında birden geçerli olmadığını gösterin.
:::

::: exercise exr:esy-giusti-miranda-proof {level=3}
$n = N \ge 3$, $u(x) = \omega$ ve $p$ ile $q$ gerçek sayılar olmak üzere $B = p I + q \, \omega \otimes \omega$ olsun.

1. $x \ne 0$ için $\nabla u + (B : \nabla u) B$ akısını ve diverjansını hesaplayın. @eq:esy-gm-condition koşulunu türetin.
2. @prop:esy-giusti-miranda önermesini ispatlayın.
:::

::: exercise exr:esy-plancherel {level=3}
$A$ sabit olsun.

1. $U$ boş olmasın ve @eq:esy-garding-constant bütün $u \in C_c^\infty(U; \mathbb{R}^N)$'ler için geçerli olsun. $A$'nın $a_0$ ile Legendre-Hadamard koşulunu sağladığını gösterin. $u(x) = \zeta(x) \, p \cos(k q \cdot x)$ ve $k \to \infty$ ile test edin.
2. $A$, elastisitenin @eq:esy-lame-coefficients dönüşümü olsun. $u \in C_c^\infty(\mathbb{R}^n; \mathbb{R}^n)$ için $\int A \nabla u : \nabla u \, dx$'i Plancherel teoremiyle hesaplayın. Bunun en az $\min(\mu, \lambda + 2\mu) \int |\nabla u|^2 \, dx$ olduğunu @thm:esy-garding olmadan gösterin.
:::

::: exercise exr:esy-no-maximum {level=3}
$\mu > 0$, $\lambda + 2\mu > 0$ ve $\lambda + \mu \ne 0$ olsun. Bir $k$ sayısı için şöyle tanımlayın:
$$ u(x) = (1 - |x|^2) \, e_1 + k \, x_1 \, (0, x_2, \dots, x_n) . $$

1. $u$ hangi $k$ için $f = 0$ ile @eq:esy-elasticity denklemini sağlar?
2. $u^1$ için $B_1$'de bir maksimum ilkesi olmadığını gösterin.
3. $n \ge 3$ ve $(n - 2) \lambda > 2\mu$ olsun. $|u(0)|$'ın $|u|$'nun $\partial B_1$ üzerindeki maksimumundan büyük olduğunu gösterin.
4. $\lambda + \mu = 0$ için ne olur?
:::

::: exercise exr:esy-diagonal {level=3}
$a$, $U$'da @eq:ewk-elliptic koşulunu sağlayan bir matris olsun ve $u \in H^1(U; \mathbb{R}^N)$, $\alpha = 1, \dots, N$ için $U$'da $\operatorname{div}(a \nabla u^\alpha) = 0$'ı sağlasın.

1. $\varepsilon > 0$ için $v = \sqrt{\varepsilon^2 + |u|^2}$ olsun. $U$ sınırlıysa $v \in H^1(U)$ olduğunu ve zayıf anlamda $-\operatorname{div}(a \nabla v) \le 0$ olduğunu gösterin. $\alpha$ denklemini $\varphi \, \frac{u^\alpha}{v}$ ile test edin.
2. $|u|$'nun da bir alt çözüm olduğunu gösterin ve $N$'ye bağlı olmayan bir sabitle $\sup_{B_{R/2}} |u| \le C \, m_2(|u|, B_R)$ sonucunu çıkarın.
3. $U$ sınırlı olsun ve $\partial U$ üzerinde $|u| \le K$ olsun. $U$'da $|u| \le K$ olduğunu gösterin.
4. Bu ispat bütün denklemlerin aynı $a$ matrisini taşıdığını nerede kullanır?
:::

::: exercise exr:esy-harmonic-map {level=3}
1. $|u| = 1$ olan $u \in H^1(U; \mathbb{R}^N)$ ve $\varphi \in C_c^\infty(U; \mathbb{R}^N)$ olsun. $u_t = \frac{u + t\varphi}{|u + t\varphi|}$ için $t = 0$'da, $\psi = \varphi - (u \cdot \varphi) u$ ile, $\frac{d}{dt} \int |\nabla u_t|^2 \, dx = 2 \int \nabla u : \nabla \psi \, dx$ olduğunu gösterin; burada integraller $\varphi$'nin desteği üzerindedir. @eq:esy-harmonic-map denklemini türetin.
2. $u = \frac{x}{|x|}$'in $x \ne 0$ için $-\Delta u = |\nabla u|^2 \, u$'yu sağladığını gösterin.
3. $n = 3$ olsun. $\frac{x}{|x|}$'in $B_1$'de bir zayıf harmonik dönüşüm olduğunu gösterin.
:::

::: exercise exr:esy-degiorgi {level=4 source=degiorgi1968}
$n = N \ge 3$ ve $p$ ile $q$ gerçek sayılar olmak üzere $B = pI + q \, \omega \otimes \omega$ olsun.

1. Hangi $p$, $q$ ve $\gamma < \frac n2$ için $x \, |x|^{-\gamma}$, $B_1$'de $\operatorname{div} \big( \nabla u + (B : \nabla u) B \big) = 0$'ın bir zayıf çözümüdür?
2. $K > 0$ ile $p = K (n - 2)$ ve $q = Kn$ olsun. Her $\gamma \in (0, \frac n2)$ üssünün yalnız bir $K$'ye ait olduğunu gösterin. Hangi $K$'ler için çözüm sınırsızdır?
3. Bu ailenin sınırsız bir çözümü için $\frac{a_1}{a_0}$ ne kadar küçük olabilir? @rem:esy-close ile karşılaştırın.
4. De Giorgi'nin makalesini okuyun. Hangi varyasyon integralini yazar ve onu hangi düzenlilik teoremiyle karşılaştırır?
:::

::: exercise exr:esy-giusti-miranda-paper {level=4 source=giustimiranda1968b}
$A(x, z)$, @thm:esy-partial teoremindeki gibi olsun. Bu alıştırma @lem:esy-small-energy lemmasının bir adımını @lem:esy-meyers olmadan ispatlar. $0 < \tau < \frac14$ olsun ve $R_k \to 0$, $\varepsilon_k^2 = E(x_k, R_k) \to 0$, $\varepsilon_k > 0$, ama $E(x_k, \tau R_k) > K \tau^2 \varepsilon_k^2$ olan $B_{R_k}(x_k) \subset U$ yuvarları ve $u_k$ çözümleri bulunduğunu varsayın; burada $E$, $u_k$'ya aittir.

1. $m_k$, $u_k$'nın $B_{R_k}(x_k)$ üzerindeki ortalaması ve $v_k(y) = \frac{1}{\varepsilon_k} \big( u_k(x_k + R_k y) - m_k \big)$ olsun. $v_k$, $B_1$'de hangi sistemi çözer? $\int_{B_1} |\nabla v_k|^2 \, dy$'yi hesaplayın.
2. $v_k$'nın bir alt dizisinin $L^2(B_1)$'de bir $v$ fonksiyonuna yakınsadığını ve $v$'nin sabit katsayılı bir sistemi çözdüğünü gösterin.
3. $K$, yalnızca $n$, $N$, $a_0$ ve $a_1$'e bağlı olarak, büyükse bir çelişki türetin.
4. Giusti ve Miranda'nın makalesini okuyun. Hangi büyüklüğün küçük olduğunu varsayarlar ve tekil kümenin hangi ölçüsünü elde ederler?
:::

::: exercise exr:esy-residual-compute {level=2 compute=true}
1. $x \, |x|^{-p}$'nin De Giorgi'nin sistemindeki artığını @alg:esy-residual ile, $n = 3$, $4$, $5$ için ve $1$ ile $\frac n2$ arasındaki birkaç $p$ için hesaplayın. Onu $|x|^{1+p}$ ile çarpın. $\gamma$'nın hangi yanında $0$'dan uzağa yönelir?
2. $\gamma$'yı @eq:esy-dg-exponent formülü olmadan, ikiye bölme yöntemiyle bulun.
3. $B$ yerine $\frac12 B$ ve $2B$ koyun ve üsleri yeniden bulun. Çözümlerin hangileri sınırsızdır?
:::

::: exercise exr:esy-lean-exponent {level=2 lean=true}
$s > 0$ ve $s^2 = (2n - 2)^2 + 1$ olan $\gamma = \frac n2 \big( 1 - \frac1s \big)$ sayısının $\gamma (n - \gamma) \big( (2n-2)^2 + 1 \big) = n^2 (n-1)^2$'yi sağladığını Lean'de ispatlayın. Burada $n$ herhangi bir gerçek sayı olabilir.
:::

## Konuşalım

1. Elastisite denklemleri Legendre koşulunu sağlamaz, ama gerçek cisimleri betimler. Size göre “eliptik” sözcüğünün doğru tanımı hangi koşuldur ve hangi amaç için?
2. Bir teorem, bir çözümün ölçüsü sıfır olan bir kümenin dışında pürüzsüz olduğunu söylüyor. Bir makine parçasındaki gerilmeyi hesaplayan bir mühendis için bu yeterli midir? Küme hakkında başka ne bilmek isterdiniz?
3. De Giorgi önce bir teorem ispatladı, sonra onun sınırını gösteren örneği buldu. Bundan sonra hangi teoremi bu yolla test ederdiniz?

Proje: programı, bir yanı serbest olan elastik levha için kullanın. Sağ yandaki köşeleri serbest bırakın, onları sabit bir kuvvetle sağa çekin ve biçimi değişen levhayı @fig:esy-opening içindeki gibi çizin. Ortadaki kalınlığı, düzlem probleminin Poisson oranıyla karşılaştırın.
