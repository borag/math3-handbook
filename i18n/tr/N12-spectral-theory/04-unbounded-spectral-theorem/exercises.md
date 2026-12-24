---
title: "Alıştırmalar"
source: content/N12-spectral-theory/04-unbounded-spectral-theorem/exercises.md
source_hash: "aeca7217"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:spub-abs-momentum-domain {level=1}
$P = \mathcal{F}^{-1} M_{2\pi\xi} \mathcal{F}$, @ex:spub-momentum örneğindeki gibi, $H^1(\mathbb{R})$ üzerinde momentum olsun. $D(|P|) = H^1(\mathbb{R})$ olduğunu, $u \in H^1(\mathbb{R})$ için $\lVert |P| u \rVert = \lVert P u \rVert$ olduğunu, $H^2(\mathbb{R})$ üzerinde $|P|^2 = P^2 = -\frac{d^2}{dx^2}$ olduğunu ve $|P| \ne P$ olduğunu gösterin. $|P|$, $u = 0$ olan her açık aralıkta $|P| u = 0$ olması anlamında, yerel midir? Kompakt desteği $(0, 1)$ içinde olan pürüzsüz bir $u \ne 0$ ile test edin ve $L^2$ içinde kompakt destekli bir fonksiyonun dönüşümünün bir tam fonksiyona genişlediğini kullanın.
:::

::: exercise exr:spub-zero-projection {level=1}
$f = \chi_{\{0\}}$ olsun. $\mathbb{R}^n$ üzerindeki $-\Delta$ için $f(-\Delta) = 0$ olduğunu gösterin. @ex:spub-periodic örneğindeki periyodik $-\Delta_{\mathrm{per}}$ operatörü için $f(-\Delta_{\mathrm{per}})$'in sabitler üzerine izdüşüm, yani $u \mapsto \int_0^1 u$ olduğunu gösterin. Farkı @prop:spub-spectrum-support ile açıklayın.
:::

::: exercise exr:spub-hermite-measure {level=1}
$\bar H$, @prop:spub-oscillator önermesindeki salınıcı, $e_n$'ler normalleştirilmiş Hermite fonksiyonları olsun. $e_n$'nin ve $u = e_0 + 2 e_1$'in $\bar H$ için spektral ölçülerini bulun. $\lVert e^{-t\bar H} u \rVert$ ve $\langle u, \bar H u \rangle$'yu hesaplayın ve $e_n$'nin $\bar H^2 - 1$ için spektral ölçüsünü bulun.
:::

::: exercise exr:spub-resolvent {level=1}
$A$, izdüşüm değerli ölçüsü $E$ olan öz-eşlenik bir operatör ve $z \notin \sigma(A)$ olsun. $(A - z)^{-1} = \int (\lambda - z)^{-1} \, dE(\lambda)$ ve $\lVert (A - z)^{-1} \rVert = 1/\operatorname{dist}(z, \sigma(A))$ olduğunu gösterin. Buradan, gerçek olmayan $z$ için $\lVert (A - z)^{-1} \rVert \le 1/|\operatorname{Im} z|$ olduğunu çıkarın.
:::

::: exercise exr:spub-integral-rules {level=2}
@prop:spub-integral önermesinin 4. maddesini ispatlayın. Önce $x \in D_g$ için, @eq:spub-measure-change içindeki gibi, $\mu_{I(g) x}$'in $\mu_x$'e göre yoğunluğunun $|g|^2$ olduğunu gösterin ve buradan, ancak ve ancak $x \in D_g \cap D_{fg}$ ise $x \in D(I(f) I(g))$ olduğunu çıkarın. $x \in D_f$ ve her $y$ için $\langle y, I(f) x \rangle = \int f \, d\mu_{y, x}$ olduğunu gösterin. $L^2(\mathbb{R})$ üzerinde $f g = 1$ olup $I(f) I(g) \ne I(f g)$ olan bir örnek ve $f + g = 0$ olup $I(f) + I(g) \ne I(f + g)$ olan bir örnek verin.
:::

::: exercise exr:spub-spectrum-support {level=2}
@prop:spub-spectrum-support önermesinin 1. maddesini çarpma biçimi olmadan ispatlayın. $\lambda$, $E$'nin desteğinin dışındaysa $\int (\lambda - t)^{-1} \, dE(t)$'nin sınırlı olduğunu ve $\lambda - A$'nın tersi olduğunu gösterin. $\lambda$ destekteyse $E((\lambda - \frac1n, \lambda + \frac1n))$'lerin görüntülerinden $x_n$ birim vektörleri alın ve $\lVert (A - \lambda) x_n \rVert \le \frac1n$ olduğunu gösterin.
:::

::: exercise exr:spub-bounded-support {level=2}
Öz-eşlenik bir $A$ operatörünün, ancak ve ancak $E$ izdüşüm değerli ölçüsünün desteği sınırlıysa sınırlı olduğunu ve o zaman $\lVert A \rVert = \sup \{ |\lambda| : \lambda \in \operatorname{supp} E \}$ olduğunu gösterin. Buradan, sınırsız öz-eşlenik bir $A$'nın $V$ Cayley dönüşümü için, $1$ hiçbir zaman $V$'nin özdeğeri olmadığı hâlde, $1 \in \sigma(V)$ olduğunu çıkarın.
:::

::: exercise exr:spub-eigenvalue-sequence {level=2}
$(\lambda_n)$, $|\lambda_n| \to \infty$ olan gerçek sayılar olsun. $\ell^2$ üzerinde, kompakt rezolventi olan ve katlılıklarıyla sayılan özdeğerleri $\lambda_n$'ler olan öz-eşlenik bir $A$ operatörü kurun. $D(A)$'yı betimleyin ve $A$'nın sınırsız, $D(A) \ne \ell^2$ olduğunu gösterin. $\lambda_n = n$ için, $A \ge 0$ için fonksiyonel hesapla tanımlanan $D(A^{1/2})$ içinde olup $D(A)$ içinde olmayan bir vektör bulun.
:::

::: exercise exr:spub-gaussian-rn {level=2}
$\mathbb{R}^n$ üzerindeki $-\Delta$ için $u(x) = e^{-\pi |x|^2}$'nin spektral ölçüsünü bulun. $|S^{n-1}|$ birim kürenin alanı olmak üzere, $(0, \infty)$ üzerindeki yoğunluğunun $\frac{|S^{n-1}|}{4\pi} (\frac{\sqrt\lambda}{2\pi})^{n-1} \lambda^{-1/2} e^{-\lambda/2\pi}$ olduğunu ve kütlesinin $2^{-n/2}$ olduğunu gösterin. $n = 1$'in @eq:spub-gaussian-density eşitliğini verdiğini kontrol edin ve $\int \lambda \, d\mu_u = \lVert \nabla u \rVert^2$'yi bulun.
:::

::: exercise exr:spub-positive {level=3}
Öz-eşlenik bir $A$'ya, bütün $x \in D(A)$ için $\langle x, A x \rangle \ge 0$ ise pozitif deyin ve $A \ge 0$ yazın. Ancak ve ancak $\sigma(A) \subset [0, \infty)$ ise $A \ge 0$ olduğunu gösterin. Pozitif bir $A$ için $B^2 = A$ olan tek bir pozitif öz-eşlenik $B$ olduğunu, bunun da $B = \int \sqrt\lambda \, dE(\lambda)$ olduğunu gösterin. $H^2(\mathbb{R})$ üzerindeki $A = -\frac{d^2}{dx^2}$ için $B$'yi bulun. $T$ kapalı ve yoğun tanımlı olmak üzere $A = T^* T$ için, $A$'nın öz-eşlenik ve $D(A)$'nın $T$ için bir öz tanım kümesi olduğunu kabul ederek, $D(B) = D(T)$ ve $\lVert B x \rVert = \lVert T x \rVert$ olduğunu gösterin.
:::

::: exercise exr:spub-joint-two {level=3}
@thm:spub-joint teoremini iki operatör için farklı bir yoldan ispatlayın. Güçlü değişmeli $A_1$ ve $A_2$ için, $h(t) = t/\sqrt{1 + t^2}$ ile $B_k = h(A_k)$ olsun ve $N = B_1 + i B_2$'nin sınırlı normal bir operatör olduğunu gösterin. @thm:spbd-normal teoremini $N$'ye uygulayın, onun izdüşüm değerli ölçüsünü $(h, h)$'nin tersiyle $(-1, 1)^2$ açık karesinden $\mathbb{R}^2$'ye taşıyın ve marjinallerin $E_{A_1}$ ve $E_{A_2}$ olduğunu gösterin.
:::

::: exercise exr:spub-heat-limit {level=3}
$A \ge 0$ öz-eşlenik olsun. $E(\{0\})$, $\ker A$ üzerine izdüşüm olmak üzere, $t \to \infty$ iken her $x$ için $e^{-tA} x \to E(\{0\}) x$ olduğunu gösterin. Yakınsamanın, ancak ve ancak $0$, $\sigma(A)$'nın bir limit noktası değilse normda olduğunu gösterin. $\mathbb{R}^n$ üzerindeki $-\Delta$ için, bütün $t$'ler için $\lVert e^{t\Delta} \rVert = 1$ iken her $u$ için $e^{t\Delta} u \to 0$ olduğunu gösterin ve $u = e^{-\pi |x|^2}$ için hızı bulun.
:::

::: exercise exr:spub-neumann {level=3}
$(J_+ u)(x) = 2^{-1/2} u(|x|)$ olsun; bu, $L^2(0, \infty)$'dan $L^2(\mathbb{R})$ içindeki çift fonksiyonlar üzerine üniter bir dönüşümdür. $J_+^{-1}(H^2(\mathbb{R}) \cap \{ \text{çift} \})$ üzerinde $A_N = J_+^{-1} (-\frac{d^2}{dx^2}) J_+$ olsun. $A_N$'nin $u'(0) = 0$ ile $-u''$ olduğunu, $(C u)(k) = \sqrt{2/\pi} \int_0^\infty u(x) \cos(kx) \, dx$ kosinüs dönüşümünün $L^2(0, \infty)$ üzerinde üniter olduğunu ve $A_N = C^{-1} M_{k^2} C$ olduğunu gösterin. $A_N$'nin ısı çekirdeğini bulun ve @chk:spub-examples içindeki Dirichlet çekirdeğiyle karşılaştırın.
:::

::: exercise exr:spub-compact-resolvent-proof {level=3}
@thm:spub-compact-resolvent teoreminin ikinci bir ispatını verin. Öz-eşlenik bir $A$'nın, ancak ve ancak her $r > 0$ için $E((-r, r))$'nin rankı sonluysa kompakt rezolventinin olduğunu gösterin. Bir yön için, sınırlı $g(\lambda) = (i - \lambda) \chi_{(-r, r)}(\lambda)$ fonksiyonuyla $E((-r, r)) = R(i) \, g(A)$'yı kullanın. Öteki yön için $R(i)$'ye normda $R(i) E((-r, r))$ ile yaklaşın. Teoremin iki yönünü de bundan çıkarın.
:::

::: exercise exr:spub-nelson {level=4 source=nelson1959}
$X$, $\sqrt z$'nin dallanma noktası çıkarılmış Riemann yüzeyi olsun: $(-\infty, 0]$ boyunca kesilmiş ve çapraz yapıştırılmış iki düzlem kopyası, alan ölçüsüyle. Düzlemin $0$'dan geçmeyen her yatay ve her düşey doğrusu, $X$ içinde, her biri $\mathbb{R}$'nin bir kopyası olan iki doğruya kaldırılır. $A$ ve $B$, bu yatay ve düşey doğrular boyunca, @ex:spub-momentum örneğindeki gibi her doğru üzerindeki dönüşümle tanımlanan $-i \frac{d}{ds}$ olsun. O zaman $A$ ve $B$ öz-eşleniktir ve $e^{isA}$ ile $e^{itB}$ bir fonksiyonu yatay doğrular boyunca $s$ kadar, düşey doğrular boyunca $t$ kadar kaydırır. $D$, $X$ içinde kompakt destekli pürüzsüz fonksiyonlar olsun. $D$ üzerinde $A = -i \partial_x$ ve $B = -i \partial_y$ olduğunu, ikisinin de $D$'yi kendi içine götürdüğünü ve $u \in D$ için $A B u = B A u$ olduğunu gösterin. $u \in D$'nin desteği, yapraklardan birinin $(1, \frac12)$ noktasının yakınında olsun. $e^{2iA} e^{iB} u$ ile $e^{iB} e^{2iA} u$'nun, aynı yaprağın $(-1, -\frac12)$ noktasının yakınında farklı olduğunu gösterin; çünkü oradan çıkan iki yol dallanma noktasının farklı yanlarından geçer. $A$ ve $B$'nin güçlü değişmeli olmadığı sonucuna varın.
:::

::: exercise exr:spub-stieltjes {level=4 source=stone1932}
Bu alıştırma @thm:spub-spectral teoreminin ikinci bir ispatını verir. $A$ öz-eşlenik ve $\operatorname{Im} z > 0$ için $F_x(z) = \langle x, (A - z)^{-1} x \rangle$ olsun.

1. $F_x$'in holomorf olduğunu, $\operatorname{Im} F_x(z) = \operatorname{Im} z \, \lVert (A - z)^{-1} x \rVert^2 > 0$, $|F_x(z)| \le \lVert x \rVert^2 / \operatorname{Im} z$ ve $y \to \infty$ iken $-i y F_x(i y) \to \lVert x \rVert^2$ olduğunu gösterin.
2. Böyle fonksiyonların, kabul edebileceğiniz Herglotz temsilini kullanarak, $F_x(z) = \int (t - z)^{-1} \, d\mu_x(t)$ olan, kütlesi $\lVert x \rVert^2$ olan pozitif bir $\mu_x$ ölçüsü elde edin ve Stieltjes ters çevirmesini ispatlayın: $\frac12 \mu_x([a, b]) + \frac12 \mu_x((a, b)) = \lim_{\varepsilon \to 0} \frac1\pi \int_a^b \operatorname{Im} F_x(\lambda + i \varepsilon) \, d\lambda$.
3. Kutuplamayla, $\langle y, E(\Omega) x \rangle = \mu_{y, x}(\Omega)$ olan $E(\Omega)$'yı tanımlayın ve rezolvent özdeşliğini kullanarak $E$'nin izdüşüm değerli bir ölçü olduğunu ve $A = \int \lambda \, dE(\lambda)$ olduğunu gösterin.

Son olarak, herhangi bir öz-eşlenik $A$'nın izdüşüm değerli ölçüsü için $\frac12 (E([a, b]) + E((a, b))) x = \lim_{\varepsilon \to 0} \frac{1}{2\pi i} \int_a^b (R(\lambda - i\varepsilon) - R(\lambda + i\varepsilon)) x \, d\lambda$ olduğunu gösterin; bu, Stone formülüdür.
:::

::: exercise exr:spub-compute-density {level=2 compute=true}
`examples/N12/functionalcalculus` içindeki `SpectralMeasure` fonksiyonuyla, $N = 512$ ile $L = 40$ uzunluklu kutu için $u = e^{-\pi x^2}$'nin atomlarını ve ağırlıklarını hesaplayın. Atomlar $\lambda_k = 4\pi^2 k^2 / L^2$'dir ve $\pm k$ aynı atomu verir. $\lambda_{k \pm 1/2} = 4\pi^2 (k \pm \frac12)^2 / L^2$ ile, $\lambda_k$'deki yoğunluğu $2 w_k / (\lambda_{k + 1/2} - \lambda_{k - 1/2})$ ile kestirin ve $k = 1, \dots, 100$ için @eq:spub-gaussian-density ile karşılaştırın. Sonra $K = 1, \dots, 100$ için ağırlıklardan bulunan $\mu_u([0, \lambda_{K + 1/2}])$'yi kesin $\frac{1}{\sqrt 2} \operatorname{erf} \sqrt{\lambda_{K + 1/2} / 2\pi}$ değeriyle karşılaştırın. Sınıfları $[\frac{j}{10}, \frac{j+1}{10})$ olan bir histogramın neden işe yaramayacağını açıklayın.
:::

::: exercise exr:spub-lean-cayley {level=2 lean=true}
Gerçek $t$ için $(t - i)/(t + i)$ Cayley dönüşümünün normunun $1$ olduğunu Lean'de Mathlib ile ispatlayın: `t : ℝ` için `‖((t : ℂ) - Complex.I) / ((t : ℂ) + Complex.I)‖ = 1` ifadesini yazın. Bunu, ikisi de $t^2 + 1$'e eşit olan, payın ve paydanın `Complex.normSq` değerlerine indirgeyin ve `field_simp` ile bitirin.
:::

## Konuşalım

- Bir sınıf arkadaşınıza $f(\lambda) = \lambda$'nın neden $A$'nın tamamını verdiğini ve $f$ sınırsız olur olmaz tanım kümelerine neden gerek duyulduğunu açıklayın.
- @thm:spub-spectral ölçüyü çemberden doğruya taşır. Çemberin $1$ noktasının $A$ için ne anlama geldiğini ve neden kütle taşımadığını tartışın.
- @sec:spub-computing kısmındaki kutu operatörünün, doğru üzerindeki $-\frac{d^2}{dx^2}$'nin iyi bir modeli olup olmadığını tartışın: spektrumu ayrıktır, ama Gauss fonksiyonu için $f(A_L) u$, $f(A) u$'ya yakındır.
- Proje: $(0, \pi)$ üzerindeki $1$ sabitinin ısı akışını $m = 64, 128, 256$ için @alg:spub-sine-calculus ile hesaplayın ve küçük $t$ için @ex:spub-heat-interval örneğindeki seriyle karşılaştırın.
