---
title: "Alıştırmalar"
source: content/N11-elliptic-equations/07-lp-estimates/exercises.md
source_hash: "427d6527"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Başka bir şey söylenmedikçe $1 < p < \infty$ ve $n \ge 2$'dir. $T_{ij}$, çarpanı $-\frac{\xi_i \xi_j}{|\xi|^2}$ olan operatördür.

::: exercise exr:ecz-symbol {level=1}
$f \in L^2(\mathbb{R}^2)$ olsun.

1. $T_{12}$'nin çarpanının en büyük değeri nedir? Buradan, düzlem için $\lVert T_{12} f \rVert_2 \le C \lVert f \rVert_2$ içindeki en iyi sabiti çıkarın.
2. $-\Delta u + u = f$ olsun. $f \mapsto \partial_{12} u$ dönüşümünün çarpanını bulun. Normu daha küçük müdür?
:::

::: exercise exr:ecz-circle-mean {level=1}
@eq:ecz-kernel ile verilenlerden, $\partial_{ij} \Phi$'nin $0$ çevresindeki her küre üzerindeki integralinin, bütün $i$, $j$ ve bütün $n \ge 2$ için, $0$ olduğunu gösterin.
:::

::: exercise exr:ecz-scaling {level=1}
Bir $u \in C_c^\infty(\mathbb{R}^n)$ fonksiyonu ve $\lambda > 0$ için $v(x) = u(\lambda x)$ olsun.

1. $\lVert D^2 v \rVert_p$ ve $\lVert \Delta v \rVert_p$'nin, $u$ için olan normların $\lambda^{2 - n/p}$ ile çarpılmışı olduğunu gösterin.
2. $1 \le p, q \le \infty$ olsun. Bütün $u \in C_c^\infty(\mathbb{R}^n)$ için $\lVert D^2 u \rVert_p \le C \lVert \Delta u \rVert_q$ olduğunu varsayın. $p = q$ olduğunu gösterin.
:::

::: exercise exr:ecz-indicator {level=1}
$f$, $Q_0 = (0, 1)$ üzerinde $(0, \frac18)$'in gösterge fonksiyonu olsun. Durma aralıklarını, $g$'yi ve $b$'yi önce $t = \frac12$, sonra $t = \frac25$ yüksekliğinde bulun.
:::

::: exercise exr:ecz-weak-not-strong {level=2}
$n = 2$ ve $T = T_{12}$ olsun ve $f$, $(0, 1)^2$ birim karesinin gösterge fonksiyonu olsun.

1. $|x| \ge 4$ için $|Tf(x) - K(x)| \le C |x|^{-3}$ olduğunu gösterin ve $Tf$'nin $L^1(\mathbb{R}^2)$'de olmadığı sonucuna varın.
2. @chk:ecz-weak-bound gereğince her $t > 0$ için $t \, |\{ |K| > t \}| = \frac1\pi$'dir. Buradan $t \to 0$ iken $t \, |\{ |Tf| > t \}| \to \frac1\pi$ olduğunu çıkarın.
:::

::: exercise exr:ecz-cubes-maximal {level=2}
$f \in L^1(\mathbb{R}^n)$ ve $t > 0$ olsun, $Q_k$'ler $f$'nin $t$ yüksekliğindeki durma küpleri olsun ve $Mf$ maksimal fonksiyon (@def:ldiff-maximal) olsun. $3Q_k$, merkezi aynı ve kenarı üç katı olan küp olsun.

1. $c = \frac{1}{\omega_n n^{n/2}}$ ile her $Q_k$ üzerinde $Mf > ct$ olduğunu gösterin.
2. Yalnızca $n$'ye bağlı bir $C$ sabitiyle, $\bigcup_k 3 Q_k$'nin dışında $Mf \le Ct$ olduğunu gösterin.
3. Buradan, bir örtü lemması olmadan, $M$ için bir zayıf sınır çıkarın.
:::

::: exercise exr:ecz-best-l2 {level=2}
$u \in H^2(\mathbb{R}^n)$ olsun.

1. $u$ için @eq:ecz-l2 eşitliğini Plancherel teoremiyle gösterin.
2. $\lVert \partial_{11} u \rVert_2 \le \lVert \Delta u \rVert_2$ olduğunu gösterin. En iyi sabitin $1$ olduğunu ve eşitliğin yalnızca $u = 0$ için sağlandığını gösterin.
:::

::: exercise exr:ecz-gradient-product {level=2}
Yalnızca $n$ ve $p$'ye bağlı, şunu sağlayan bir $C$ sabiti olduğunu gösterin:
$$ \lVert \nabla u \rVert_p^2 \le C \, \lVert u \rVert_p \, \lVert \Delta u \rVert_p \qquad \text{şunların hepsi için: } u \in W^{2,p}(\mathbb{R}^n) . $$
$p = 2$ için tek satırda, $C = 1$ ile bir ispat bulun.
:::

::: exercise exr:ecz-reverse-power {level=2}
$a > 0$ ile $g(x) = |x|^{-a}$ olsun ve $q > 1$ ve $aq < n$ olsun. Şunu sağlayan bir $M$ sabiti olduğunu gösterin:
$$ \frac{1}{|B|} \int_B g^q \, dx \le M \Big( \frac{1}{|B|} \int_B g \, dx \Big)^q \qquad \text{şu yuvarların hepsi için: } B = B_r(y) . $$
$|y| \ge 2r$ ve $|y| < 2r$ durumlarını ayrı ayrı ele alın. $aq \ge n$ için ne olur?
:::

::: exercise exr:ecz-helmholtz {level=3}
$F \colon \mathbb{R}^n \to \mathbb{R}^n$'nin bileşenleri $C_c^\infty(\mathbb{R}^n)$'de olsun. $G$, bileşenleri $G_i = -\sum_j T_{ij} F_j$ olan alan olsun.

1. Pürüzsüz bir $w$ fonksiyonu için $G = \nabla w$ olduğunu, $H = F - G$'nin $\operatorname{div} H = 0$'ı sağladığını ve $\lVert G \rVert_p + \lVert H \rVert_p \le C \lVert F \rVert_p$ olduğunu gösterin.
2. Ayrışımın biricik olduğunu gösterin: $\nabla w_1, H_1 \in L^p$ ve $\operatorname{div} H_1 = 0$ ile $F = \nabla w_1 + H_1$ ise $\nabla w_1 = G$'dir.
3. Ayrışımı bütün $F \in L^p(\mathbb{R}^n; \mathbb{R}^n)$'lere genişletin. $p = 2$ için özel olan nedir?
:::

::: exercise exr:ecz-neumann {level=3}
$u \in W^{2,p}(\mathbb{R}^n_+)$ sınırlı bir kümenin dışında $0$ olsun.

1. $\partial_n u$'nun $\{ x_n = 0 \}$ üzerindeki izi $0$ olsun. $\lVert D^2 u \rVert_{L^p(\mathbb{R}^n_+)} \le C \lVert \Delta u \rVert_{L^p(\mathbb{R}^n_+)}$ olduğunu gösterin.
2. $A_0$, @lem:ecz-half-space lemmasındaki gibi sabit bir matris olsun. $\{ x_n = 0 \}$ üzerindeki hangi koşul, $A_0 : D^2 u$ için kestirimi aynı yolla verir?
:::

::: exercise exr:ecz-gradient-continuous {level=3}
$U$ sınırlı ve sınırı $C^\infty$ sınıfından olsun ve $u$, $f \in L^p(U)$ için @thm:ecz-solvability teoreminin çözümü olsun.

1. $p > n$ için $\sup_U |\nabla u| \le C \lVert f \rVert_{L^p(U)}$ olduğunu ve $u$'nun $\bar U$ üzerinde $C^1$ sınıfından olduğunu gösterin.
2. $p = n$ için bu yanlıştır. $0 < \beta < 1 - \frac1n$ ile $0$'ın yakınında $u = x_1 (-\log r)^\beta$ olsun. $\Delta u$'nun $0$'ın yakınında $L^n$'de olduğunu ve $\nabla u$'nun sınırlı olmadığını gösterin.
:::

::: exercise exr:ecz-corner-coefficients {level=3}
$a > b > 0$ olsun. Düzlemde birinci ve üçüncü çeyrek düzlemde $A = aI$, ikinci ve dördüncüde $A = bI$ olsun. $u = r^\alpha \varphi(\theta)$ olsun; burada $0 \le \theta \le \frac\pi2$ için $\varphi = \cos\big( \alpha (\theta - \frac\pi4) \big)$, $\frac\pi2 \le \theta \le \pi$ için $\varphi = -c \sin\big( \alpha (\theta - \frac{3\pi}{4}) \big)$ ve $\varphi(\theta + \pi) = -\varphi(\theta)$'dır.

1. $\varphi$ ile, $A$ ve $\varphi'$'nin çarpımı sürekli olacak biçimde $c$ ve $\alpha$'yı bulun.
2. $u$'nun $B_1$'de $\operatorname{div}(A \nabla u) = 0$'ın bir zayıf çözümü olduğunu gösterin. $0$ noktasını unutmayın.
3. Hangi $p$ için $\nabla u \in L^p(B_1)$'dir? Sınırı $a = 4$, $b = 1$ için hesaplayın ve @eq:ecz-meyers-limit ile karşılaştırın.
4. Her $p > 1$ için $u \notin W^{2,p}(B_1)$ olduğunu gösterin.
:::

::: exercise exr:ecz-meyers-limit {level=3}
1. Her $n \ge 2$ boyutunda, $\frac{a_1}{a_0} \to \infty$ iken @thm:ecz-meyers teoreminin $p_0$ üssünün $2$'ye gittiğini gösterin.
2. Meyers'in kendi ispatı şöyledir. $P$, @exr:ecz-helmholtz alıştırmasının $F \mapsto G$ dönüşümü ve $C_p$, onun $L^p(\mathbb{R}^n; \mathbb{R}^n)$ üzerindeki normu olsun. $p \to 2$ iken $C_p \to 1$ olduğunu ispatsız kullanıyoruz. $A$ simetrik ve özdeğerleri $a_0$ ile $a_1$ arasında olsun ve $F \in L^2 \cap L^p$ olsun. $A = a_1 (I - E)$ yazın ve $C_p \big( 1 - \frac{a_0}{a_1} \big) < 1$ ise $G = P(EG) + \frac{1}{a_1} P F$'nin $L^2 \cap L^p$'de bir çözümü olduğunu gösterin. $G$ hangi denklemi çözer?
:::

::: exercise exr:ecz-principal-value {level=4 source=calderonzygmund1952}
Calderón ve Zygmund bir denklemden değil bir çekirdekten yola çıktılar. $K$, $\mathbb{R}^n \setminus \{0\}$ üzerinde $C^1$ sınıfından, $-n$ dereceden homojen ve birim küre üzerindeki integrali $0$ olsun. $0 < \varepsilon < R$ için $\varepsilon < |x| < R$ iken $K_{\varepsilon,R} = K$, başka yerlerde $0$ olsun.

1. $K_{\varepsilon,R}$ fonksiyonlarının Fourier dönüşümlerinin ortak bir sabitle sınırlı olduğunu gösterin. $|x| = \frac{1}{|\xi|}$'de ayırın. İçeride ortalamanın $0$ olduğunu kullanın. Dışarıda, $z = \frac{\xi}{2|\xi|^2}$ için, $x$'i $x - z$ ile karşılaştırın.
2. $f \in C_c^\infty(\mathbb{R}^n)$ için $\varepsilon \to 0$ ve $R \to \infty$ iken $K_{\varepsilon,R} * f$'nin düzgün yakınsadığını gösterin ve buradan her $f \in L^2(\mathbb{R}^n)$ için $L^2$'de yakınsadığını çıkarın.
3. Limit operatörünün $1 < p < \infty$ için $L^p(\mathbb{R}^n)$ üzerinde sınırlı olduğu sonucuna varın.
:::

::: exercise exr:ecz-quasiconformal {level=4 source=gehring1973}
Gehring'in lemmasına, açıları yalnızca sınırlı bir ölçüde bozan dönüşümler için ihtiyacı vardı. $f = (u, v) \colon B_1 \to \mathbb{R}^2$'nin bileşenleri $H^1(B_1)$'de olsun, $J = \det Df$ olsun ve hemen her yerde $|Df|^2 \le \kappa J$ olsun; burada $|Df|$ en büyük tekil değerdir ve $\kappa \ge 1$'dir.

1. $J > 0$ olan yerde $A = J \, (Df^T Df)^{-1}$ ve başka yerlerde $A = I$ olsun. $A$'nın simetrik ve özdeğerlerinin $\frac1\kappa$ ile $\kappa$ arasında olduğunu gösterin.
2. $A \nabla u = (\partial_2 v, -\partial_1 v)$ olduğunu ve $u$ ile $v$'nin $\operatorname{div}(A \nabla w) = 0$'ın zayıf çözümleri olduğunu gösterin.
3. Yalnızca $\kappa$'ya bağlı bir $p > 2$ için $|Df| \in L^p(B_{1/2})$ olduğu ve ölçülebilir $E \subseteq B_{1/2}$ için, $C$ $E$'ye bağlı olmamak üzere, $\int_E J \, dx \le C |E|^{1 - 2/p}$ olduğu sonucuna varın.
4. $0 < \alpha < 1$ ile $f(x) = |x|^{\alpha - 1} x$ olsun. En küçük $\kappa$'yı ve $|Df| \in L^p(B_1)$ olan bütün $p$'leri $\kappa$ cinsinden bulun.
:::

::: exercise exr:ecz-power-bound {level=3 compute=true}
$T_{12}$'nin $L^p(\mathbb{R}^2)$ üzerindeki normu için alt sınırlar.

1. @eq:ecz-power-bound eşitsizliğini ispatlayın.
2. $u = r^{2 - \beta}$'yı aynı biçimde kullanın ve $\lVert T_{12} \rVert_p \ge \frac{1}{2(p-1)} \, \mu_p$ olduğunu gösterin; burada $\mu_p$, $|\sin 2\theta|^p$'nin çember üzerindeki ortalamasının $p$'inci köküdür.
3. İki sınırı da $p = 1.1$, $2$, $4$, $16$ için hesaplayın (`PowerRatio` birincisini verir) ve kesin normla karşılaştırın. Küçük $p$ için hangi aile daha iyidir ve neden?
:::

::: exercise exr:ecz-lean-cubes {level=2 lean=true}
Dyadik bir parçalanış üzerinde bir basamak fonksiyonu, her yaprağında bir rasyonel sayı olan bir ikili ağaçtır. Lean'de bir ağacın ortalamasını ve $t$ yüksekliğindeki durma aralıkları üzerindeki ortalamaların listesini tanımlayın. Bütün değerler negatif değilse ve ağacın ortalaması en çok $t$ ise listedeki her $m$ ortalamasının $t < m \le 2t$'yi sağladığını ispatlayın.
:::

## Konuşalım

- Durma kuralı önce daha büyük ölçeklere bakar ve büyük bir şey görünür görünmez durur. İnsanlar nerede böyle arar ve neyi kaçırır?
- İspat bir fonksiyonu iyi ve kötü bir parçaya keser ve her parça farklı bir yöntemle ele alınır. Bu kitaptaki başka hangi ispatlar böyle işler?
- Meyers teoremi, ne denli küçük olduğunu söylemeden küçük bir kazanç verir. Yalnızca bir kazancın var olduğunu bilmek ne zaman yararlıdır?
- Proje: bir fotoğrafı bir ızgara üzerinde bir fonksiyon olarak alın ve üç yükseklikte durma karelerini çizin. Ne buluyorlar? Resmi saklamak için onları nasıl kullanırdınız?
