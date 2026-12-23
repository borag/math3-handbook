---
title: "Alıştırmalar"
source: content/N11-elliptic-equations/06-schauder-estimates/exercises.md
source_hash: "d51bf010"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Başka bir şey söylenmedikçe $0 < \gamma < 1$'dir ve $J$, @eq:esc-oscillation salınım integralidir.

::: exercise exr:esc-root {level=1}
$\mathbb{R}^n$ üzerinde $[\, |x|^\gamma \,]_\gamma = 1$ olduğunu gösterin. Yarı normdaki oran hangi $x$, $y$ çiftleri için $1$'e eşittir?
:::

::: exercise exr:esc-log {level=1}
$[-1, 1]$ üzerinde $u(0) = 0$ ile $u(x) = x \log |x|$ olsun. $u$'nun her $\gamma < 1$ için $C^{0,\gamma}$'da olduğunu ve $C^{0,1}$'de olmadığını gösterin. $u'$'nün her $p < \infty$ için $L^p$'de olduğunu kullanın.
:::

::: exercise exr:esc-composition {level=1}
$u \in C^{0,\gamma}(\bar U)$ ve $0 < \beta \le 1$ ile $f \in C^{0,\beta}(\mathbb{R})$ olsun. $f(u)$'nun $\beta\gamma$ üssüyle Hölder sürekli olduğunu gösterin ve yarı normunu sınırlayın. Daha büyük hiçbir üssün olanaklı olmadığı bir örnek verin.
:::

::: exercise exr:esc-not-dense {level=1}
$[-1, 1]$ üzerinde $u = |x|^\gamma$ olsun ve $v \in C^1[-1, 1]$ olsun. $[u - v]_\gamma \ge 1$ olduğunu gösterin. Bu, $C^{0,\gamma}$'daki pürüzsüz fonksiyonlar hakkında ne söyler?
:::

::: exercise exr:esc-product-laplacian {level=2}
$H$, $\mathbb{R}^n$ üzerinde $m$ dereceden homojen bir harmonik polinom olsun ve $g$, $(0, \infty)$ üzerinde $C^2$ sınıfından olsun. Şunu gösterin:
$$ \Delta \big( H(x) \, g(r) \big) = H(x) \Big( g''(r) + \frac{n - 1 + 2m}{r} \, g'(r) \Big) , \qquad r = |x| . $$
@eq:esc-product-laplacian eşitliğini elde edin. Sonra her $n \ge 2$ için, $n$ değişkenin hepsine bağlı olan, Laplasyeni sürekli ve bir ikinci türevi sınırsız olan bir fonksiyon bulun.
:::

::: exercise exr:esc-no-solution {level=2}
$f$, @prop:esc-counterexample önermesindeki sürekli fonksiyon olsun. Hiçbir $\rho > 0$ için, $B_\rho$ üzerinde $C^2$ sınıfından ve $-\Delta v = f$ olan bir $v$ fonksiyonu bulunmadığını gösterin.
:::

::: exercise exr:esc-interpolation-line {level=2}
$I$, uzunluğu en az $\delta > 0$ olan bir aralık ve $u \in C^{2,\gamma}(\bar I)$ olsun. $M_k = \sup_I |u^{(k)}|$ yazın.

1. $M_1 \le \frac2\delta M_0 + \delta M_2$ ve $M_2 \le \frac2\delta M_1 + \delta^\gamma [u'']_\gamma$ olduğunu gösterin.
2. $M_2 \le \frac{32}{\delta^2} M_0 + 2 \delta^\gamma [u'']_\gamma$ olduğu sonucunu çıkarın.
:::

::: exercise exr:esc-liouville {level=2}
$A$ sabit, simetrik ve pozitif tanımlı bir matris olsun ve $u \in C^2(\mathbb{R}^n)$, $\sum_{i,j} a_{ij} \, \partial_{ij} u = 0$'ı ve $0 < \beta < 1$ ile $|u(x)| \le K (1 + |x|)^{2 + \beta}$'yı sağlasın. $u$'nun, derecesi en çok $2$ olan bir polinom olduğunu gösterin. Önce @eq:esc-interior-scaled eşitsizliğinin burada neden bütün $R > 0$ için geçerli olduğunu açıklayın.
:::

::: exercise exr:esc-harmonic-decay {level=2}
$n \ge 2$ olsun ve $v$, $B_R$'de harmonik ve $L^2(B_R)$'de olsun. @eq:esc-decay eşitsizliklerini, ikisinde de $C = 1$ ile ispatlayın.

1. $v^2$'nin alt harmonik olduğunu gösterin ve $r^{-n} \int_{B_r} v^2 \, dx$'in $r$'ye göre arttığını elde edin.
2. $w = v - v(0)$ olsun ve $s(r)$, $w(r\theta)^2$'nin birim küre üzerindeki integrali olsun. $s'(r) = 2 r^{1-n} \int_{B_r} |\nabla v|^2 \, dx$ olduğunu ve $\frac{s(r)}{r^2}$'nin arttığını gösterin.
3. $r^{-n-2} J(v, B_r)$'nin arttığını gösterin. Hangi $v$ için sabittir?
:::

::: exercise exr:esc-uniqueness-needed {level=2}
$U$ ve $L$, $c$'nin işareti üzerinde bir koşul olmadan, @thm:esc-global teoremindeki gibi olsun.

1. $u_1 \in C^{2,\gamma}(\bar U)$, $u_1 \ne 0$ olsun; $U$'da $L u_1 = 0$ ve $\partial U$ üzerinde $u_1 = 0$ olsun. $\sup_U |u|$ terimi olmadan @eq:esc-global eşitsizliğinin her $C$ için yanlış olduğunu gösterin.
2. $C^{2,\gamma}(\bar U)$'da $Lu = 0$ olan ve sınır değeri $0$ olan biricik fonksiyonun $u = 0$ olduğunu varsayın. $L$'ye bağlı bir sabitle, terimin atılabileceğini gösterin.
:::

::: exercise exr:esc-dini {level=3}
$f$, $B_1$ üzerinde $|f(x) - f(y)| \le \omega(|x - y|)$ ile sürekli olsun; burada $\omega$, $(0, 2)$ üzerinde artandır ve $\int_0^1 \frac{\omega(r)}{r} \, dr < \infty$'dur. $u \in H^1(B_1)$, $-\Delta u = f$'nin bir zayıf çözümü olsun. $u$'nun $B_1$ üzerinde $C^2$ sınıfından olduğunu gösterin.

1. $B_1$'de merkezi aynı $x_0$ olan yuvarlar için $J(D^2 u, B_r) \le C \big( \frac rR \big)^{n+2} J(D^2 u, B_R) + C R^n \omega(R)^2$ olduğunu gösterin.
2. $h_k$, $J(D^2 u, B_{\theta^k R}) / |B_{\theta^k R}|$'nin kökü olsun. $h_{k+1} \le \frac12 h_k + C \omega(\theta^k R)$ olan bir $\theta$ seçin ve $\sum_k h_k$'nin yakınsadığını gösterin.
3. $D^2 u$'nun $B_{\theta^k R}(x_0)$ yuvarları üzerindeki ortalamalarının, kompakt bir kümedeki $x_0$'lar için düzgün yakınsadığını gösterin.
:::

::: exercise exr:esc-fredholm {level=3}
@cor:esc-fredholm sonucunu ispatlayın. $\sigma \ge 0$, $c + \sigma \ge 0$ olan bir sabit olsun ve $S$, $L + \sigma$'nın, sınır değerleri sıfır olan çözüm operatörü olsun. $S$'nin $Y = C^{0,\gamma}(\bar U)$ üzerinde kompakt bir operatör olduğunu gösterin, problemi $u - \sigma S u = S f$ olarak yazın ve @thm:fred-alternative teoremini kullanın.
:::

::: exercise exr:esc-strong {level=3}
$a_{ij} = a_{ji}$ ve $f$, $C^{0,\gamma}(\bar B_1)$'de olsun ve $A \xi \cdot \xi \ge a_0 |\xi|^2$ olsun. $u \in H^2(B_1)$, hemen her yerde $-\sum_{i,j} a_{ij} \, \partial_{ij} u = f$'yi sağlasın. Sıfır ölçülü bir küme üzerindeki bir değişiklikten sonra $u \in C^{2,\gamma}(\bar B_{1/2})$ olduğunu gösterin. @thm:esc-divergence teoreminin ispatındaki üç adımı, $\nabla u$'nun yerine $D^2 u$ koyarak izleyin.
:::

::: exercise exr:esc-neumann {level=3}
$v \in H^1(B_R^+)$, sınırın yuvarlak parçasının yakınında sıfır olan bütün $\varphi \in H^1(B_R^+)$ için $\int_{B_R^+} \nabla v \cdot \nabla \varphi \, dx = 0$'ı sağlasın. Bu, düz yüz üzerinde $\partial_n v = 0$ ile $\Delta v = 0$'ın zayıf biçimidir.

1. $v$'nin, $v(x', -x_n) = v(x', x_n)$ ile çift fonksiyon olarak genişletilmişinin $B_R$'de harmonik olduğunu gösterin.
2. $J'(\nabla v, E) = \sum_{i<n} J(\partial_i v, E) + \int_E |\partial_n v|^2 \, dx$ olsun. $J'(\nabla v, B_r^+) \le C \big( \frac rR \big)^{n+2} J'(\nabla v, B_R^+)$ olduğunu ispatlayın.
3. $f \in C^{0,\gamma}(\bar B_1^+)$ olsun ve $u \in C^2(\bar B_1^+)$, $-\Delta u = f$'yi ve düz yüz üzerinde $\partial_n u = 0$'ı sağlasın. Aynı kestirimi elde etmek için @lem:esc-half-ball lemmasının ispatında ne değiştirilmelidir?
:::

::: exercise exr:esc-potential {level=4 source=schauder1934}
Schauder yuvarlar üzerindeki integrallerle değil potansiyellerle çalıştı. Merkezdeki kestirim budur. $n \ge 2$, $f \in C_c^\infty(\mathbb{R}^n)$ ve $-\Delta$'nın $\Phi$ temel çözümüyle $u = \Phi * f$ olsun. $0$'ın dışında $K = \partial_{ij} \Phi$ olsun.

1. $K$'nin $-n$ dereceden homojen olduğunu ve $0$ çevresindeki her küre üzerindeki integralinin $0$ olduğunu gösterin.
2. $\displaystyle \partial_{ij} u(x) = \lim_{R \to \infty} \int_{B_R(x)} K(x - y) \big( f(y) - f(x) \big) \, dy - \frac{\delta_{ij}}{n} f(x)$ olduğunu gösterin.
3. $C$ yalnızca $n$ ve $\gamma$'ya bağlı olmak üzere $[D^2 u]_\gamma \le C [f]_\gamma$ olduğunu ispatlayın. Aralarındaki uzaklık $\rho$ olan iki nokta için integrali $2\rho$ yarıçapında ayırın. $\gamma > 0$ ve $\gamma < 1$ nerede işe karışır?
:::

::: exercise exr:esc-kellogg {level=4 source=kellogg1931}
Kellogg harmonik fonksiyonların sınırdaki türevlerini inceledi. İşte onun sorusu, birim disk için. $g$, birim çember üzerinde, açıya göre $[g]_\gamma < \infty$ olan bir fonksiyon olsun ve $u$, diskte, sınır değerleri $g$ olan harmonik fonksiyon olsun. $F$, diskte holomorf ve gerçek kısmı $u$ olan bir fonksiyon olsun ve $d = 1 - |z|$ olsun.

1. Poisson formülüyle $|F'(z)| = |\nabla u(z)| \le C [g]_\gamma \, d^{\gamma - 1}$ olduğunu gösterin.
2. Diskte $|F(z) - F(z')| \le C [g]_\gamma |z - z'|^\gamma$ olduğunu elde edin.
3. $g$, $[g'']_\gamma < \infty$ ile $C^2$ sınıfından olsun. $D^2 u$'nun çembere kadar $\gamma$ üssüyle Hölder sürekli olduğunu gösterin.
:::

::: exercise exr:esc-gradient-exponent {level=2 compute=true}
Birim diskte $A = (1 + r^{1/2}) I$ olsun. $\operatorname{div}(A \nabla u) = 0$ denkleminin, $g(r) = r \sum_{j \ge 0} \alpha_j r^{j/2}$ ve $\alpha_0 = 1$ ile bir $u = g(r) \cos \theta$ çözümü vardır.

1. $\alpha_j$ için bir indirgeme bağıntısı bulun. $\alpha_1$, $\nabla u$'nun $0$'daki üssü hakkında ne söyler?
2. $\partial_1 u$'nun üssünü $k = 2, 4, \dots, 12$ için `Exponent` ile hesaplayın. $k = 4$ için olan değere ne ölçüde güvenebilirsiniz?
:::

::: exercise exr:esc-lean-scales {level=2 lean=true}
@lem:esc-iteration içindeki indirgeme bağıntısını Lean'de ispatlayın. $0 \le \theta < \sigma$ ve $B \ge 0$ olsun ve $y_0 \ge 0$ ile bütün $k$'ler için $y_{k+1} \le \theta y_k + B \sigma^k$ olsun. O zaman bütün $k$'ler için $y_k \le \big( y_0 + \frac{B}{\sigma - \theta} \big) \sigma^k$'dir.
:::

## Konuşalım

- Süreklilik doğal bir koşuldur, Hölder sürekliliği ise yapay görünür. Denklem neden ikincisini yeğler?
- A priori kestirim, belki de var olmayan fonksiyonlar için ispatlanır. Matematikte başka nerede bir nesnenin önce özellikleri sıralanır, sonra kendisi bulunur?
- Bir katsayıyı dondurmak, küçük bir ölçekte bir modeldir. Fizikteki ya da ekonomideki hangi modeller bu anlamda dondurulmuştur ve ne zaman başarısız olurlar?
- Proje: bir sesi ya da bir sıcaklık eğrisini kaydedin ve birkaç zaman ölçeğinde, ortalamaya olan uzaklığın karesinin ortalamasıyla, Hölder üssünü ölçün. Tek bir üs var mıdır?
