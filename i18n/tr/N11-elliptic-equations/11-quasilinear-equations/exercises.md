---
title: "Alıştırmalar"
source: content/N11-elliptic-equations/11-quasilinear-equations/exercises.md
source_hash: "00c9afe7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$U$ sınırlı bir açık kümedir, $Q$, @def:eql-quasilinear tanımındaki gibi bir operatördür ve “zar”, minimal yüzey denkleminin bir çözümü demektir.

::: exercise exr:eql-constants {level=1}
$|\nabla u| \le M$ olsun. Alan yoğunluğunun $D^2 G(\nabla u)$ matrisi için ve @eq:eql-minimal-surface-open içindeki matris için en iyi $a_0$ ve $a_1$ sabitlerini bulun. İkisinin de $\frac{a_1}{a_0}$ oranını $M = 1$ ve $M = 3$ için hesaplayın. Tek bir denklemin iki biçiminin oranları neden farklıdır?
:::

::: exercise exr:eql-linear {level=1}
1. Her afin fonksiyonun her $Q$ için $Qu = 0$'ı çözdüğünü gösterin.
2. $u \in C^2(U)$, sabit katsayılı her $Q$ için $Qu = 0$'ı çözsün. $U$ bağlantılıysa $u$'nun afin olduğunu gösterin.
3. $n = 1$ için $Qu = 0$'ın bütün çözümlerini bulun.
:::

::: exercise exr:eql-height {level=1}
1. İki halkanın yarıçapları $10$ cm ve $15$ cm'dir. Aralarındaki, grafik olan bir zarın en büyük yüksekliği nedir?
2. Küçük halkanın yarıçapı $10$ cm'dir. $20$ cm'lik bir yükseklik için öteki halka ne kadar büyük olmalıdır?
3. Yarıçapları $1$ ve $2$ olan halkalar arasında $c = \frac12$ olan zarın yüksekliğini bulun.
:::

::: exercise exr:eql-shift {level=1}
Şu $T \colon \mathbb{R} \to \mathbb{R}$ dönüşümlerinin hangileri için bir @eq:eql-a-priori sınırı vardır? Hangilerinin bir sabit noktası vardır?

1. $T(x) = x + 1$.
2. $T(x) = 1 - x^3$.
3. $T(x) = x^2 + 1$.
4. $T(x) = 2x$.
:::

::: exercise exr:eql-annulus {level=2}
$U = \{ x \in \mathbb{R}^2 : 1 < |x| < R \}$ ve $h \in \mathbb{R}$ olsun. $|x| = R$ için $u = 0$ ve $|x| = 1$ için $u = h$ olan bir $u \in C^2(U) \cap C(\bar U)$ zarının ancak ve ancak $|h| \le \operatorname{arcosh} R$ ise bulunduğunu gösterin. Radyal midir? İç telin yüksekliği $0$, dış telinki $h$ ise ne değişir?
:::

::: exercise exr:eql-no-comparison {level=2}
$|x| < \sqrt{2n}$ yuvarında, sınırda $u = 0$ ile, $-\Delta u = u + |\nabla u|^2$'yi ele alın.

1. $u = \frac n2 - \frac{|x|^2}{4}$'ün bir çözüm olduğunu gösterin. Başka bir çözüm bulun.
2. @thm:eql-comparison teoreminin ispatı nerede işlemez?
3. $-\Delta u = -u + |\nabla u|^2$ için karşılaştırmanın geçerli olduğunu gösterin.
:::

::: exercise exr:eql-slope-circle {level=2}
$g$, $\partial U$ üzerinde $K$ sabitiyle sınırlı eğim koşulunu sağlasın.

1. $\partial U$ üzerinde $|g(x) - g(y)| \le K |x - y|$ olduğunu gösterin.
2. Birim çember üzerinde $g = |x_1|$'in Lipschitz olduğunu, ama koşulu hiçbir $K$ ile sağlamadığını gösterin.
3. $\partial U$ bir doğru parçası içersin. $g$'nin bu parça üzerinde afin olduğunu gösterin. Bu, bir kare üzerindeki pürüzsüz veriler hakkında ne söyler?
:::

::: exercise exr:eql-scherk {level=2}
@eq:eql-lagrange denkleminin $u(x, y) = f(x) + g(y)$ biçimindeki bütün çözümlerini bulun. Hangi kareler üzerinde vardırlar? Her disk ve her $s > 0$ için disk üzerinde bu biçimde, en büyük eğimi $s$ olan bir çözüm bulun.
:::

::: exercise exr:eql-first-variation {level=2}
$u \in C^1(\bar U)$ ve $\varphi \in C_c^\infty(U)$ olsun ve $a(s) = \mathcal{A}(u + s\varphi)$ olsun.

1. $a'(0)$'ı hesaplayın ve $u \in C^2(U)$ için @eq:eql-minimal-surface denklemini türetin.
2. $a''(s)$'yi hesaplayın ve $W = \sqrt{1 + |\nabla (u + s\varphi)|^2}$ ile $a''(s) \ge \int_U \frac{|\nabla \varphi|^2}{W^3} \, dx$ olduğunu gösterin.
3. $u$, $|\nabla u| \le M$ olan bir zar olsun ve $|\nabla \varphi| \le 1$ olsun. $\mathcal{A}(u + \varphi) - \mathcal{A}(u) \ge \frac12 (1 + (M + 1)^2)^{-3/2} \int_U |\nabla \varphi|^2 \, dx$ olduğunu gösterin.
:::

::: exercise exr:eql-bounded-right {level=3}
$U$ pürüzsüz olsun. Şunu ele alın:
$$ -\Delta u = f(\nabla u) \ \text{ şurada: } U , \qquad u = 0 \ \text{ şurada: } \partial U , $$
burada $f \in C^\infty(\mathbb{R}^n)$'dir.

1. $f(p) = \frac{1}{1 + |p|^2}$ olsun. @thm:eql-leray-schauder ve @thm:ecz-solvability ile bir $u \in C^{2,\gamma}(\bar U)$ çözümü bulunduğunu gösterin.
2. Başka çözüm olmadığını gösterin.
3. $\beta < 1$ ile $|f(p)| \le C_0 (1 + |p|)^\beta$ olsun. Bir çözüm bulunduğunu gösterin.
:::

::: exercise exr:eql-one-plus {level=3}
$U$ pürüzsüz ve bağlantılı olsun ve $\lambda_1$, sınır değeri $0$ ile $-\Delta$'nın $U$'daki esas özdeğeri olsun. $\partial U$ üzerinde $u = 0$ ile $U$'da $-\Delta u = 1 + |\nabla u|^2$'yi ele alın.

1. $w = e^u$ hangi doğrusal problemi çözer?
2. Bir $u \in C^2(\bar U)$ çözümünün ancak ve ancak $\lambda_1 > 1$ ise bulunduğunu gösterin.
3. $U$, $\mathbb{R}^3$'te $R$ yarıçaplı bir yuvar olsun. Hangi $R$'ler için bir çözüm vardır? Onu yazın.
4. Bir disk ve bir aralık için kritik büyüklükler nedir? @ex:eql-one-dimension ile karşılaştırın.
:::

::: exercise exr:eql-curvature {level=3}
$U \subset \mathbb{R}^2$ sınırlı ve sınırı, eğriliği her noktada en az $\frac1R > 0$ olan pürüzsüz bir eğri olsun. O zaman sınırın, dış normal vektörü $e(\theta) = (\cos \theta, \sin \theta)$'nın $\theta$ açısıyla bir $x(\theta)$ parametrelendirmesi vardır ve $x'(\theta) = \varrho(\theta) \, (-\sin \theta, \cos \theta)$'dır; burada $\varrho \le R$ eğrilik yarıçapıdır.

1. $(x(\theta) - x(0)) \cdot e(\theta)$'yı $\varrho$'nun bir integrali olarak hesaplayın.
2. $U$'nun $R$ yarıçapıyla düzgün dışbükey olduğunu gösterin.
3. @eq:eql-slope-constant sabitini $\partial U$'nun en küçük eğriliğiyle yazın.
4. Yarı eksenleri $a > b$ olan elips için en küçük $R$'yi bulun. $a = 2$, $b = 1$ ve $g = x_1^2$ için $K$ sınırını birim disk için olan sınırla karşılaştırın.
:::

::: exercise exr:eql-interior-bound {level=3}
$u > 0$, $B_R \subset \mathbb{R}^n$'de $C^3$ sınıfından bir zar olsun. $a_{ij}$, @eq:eql-minimal-surface-open denkleminin matrisi, $W = \sqrt{1 + |\nabla u|^2}$ ve $u_0 = u(0)$ olsun.

1. Denklemin türevini alın ve $\sum a_{ij} \, \partial_{ij} W \ge \frac2W \sum a_{ij} \, \partial_i W \, \partial_j W$ olduğunu gösterin.
2. $\varphi = \big( 1 - \frac{|x|^2}{R^2} - \frac{u}{2u_0} \big)_+$ ve $\kappa > 0$ ile $\eta = e^{\kappa \varphi} - 1$ olsun. $\eta W$'nin pozitif bir maksimumunun bulunduğu bir noktada $\sum a_{ij} \, \partial_{ij} \eta \le 0$ olduğunu gösterin.
3. $W^* = \max \big( \sqrt2, \frac{32 u_0}{R} \big)$ ve $\kappa = \frac{32 n u_0^2}{R^2} + 1$ olsun. Böyle bir noktada $W \le W^*$ olduğunu gösterin.
4. $W(0) \le (e^{\kappa / 2} + 1) \, W^*$ sonucunu çıkarın ve @eq:eql-interior-bound eşitsizliğini türetin.
:::

::: exercise exr:eql-far-change {level=3}
Bu, sabit noktasız ve pürüzsüz olması gerekmeyen bölgeler için, varlığın ikinci bir ispatıdır. $G$, @eq:eql-divergence içindeki gibi olsun. $g$, $\bar U$ üzerinde Lipschitz olsun ve $\partial U$ üzerinde $K$ sabitiyle sınırlı eğim koşulunu sağlasın.

1. $|p| \le K$ için $\tilde G = G$ olan ve @eq:edg-convex koşulunu sağlayan bir $\tilde G \in C^\infty(\mathbb{R}^n)$ fonksiyonu bulun.
2. $\int_U \tilde G(\nabla v) \, dx$'in, $v - g \in H_0^1(U)$ olan $v \in H^1(U)$'lar arasında bir $u$ minimumunun bulunduğunu gösterin.
3. $x \in U$ ve $x_0 \in \partial U$ için $|u(x) - g(x_0)| \le K |x - x_0|$ olduğunu gösterin.
4. $u$'nun $K$ sabitiyle Lipschitz olduğunu ve $U$'da $\operatorname{div} \nabla G(\nabla u) = 0$'ı çözdüğünü gösterin.
:::

::: exercise exr:eql-leray-schauder {level=4 source=lerayschauder1934}
Leray ve Schauder $t = 1$ için bir sabit noktadan fazlasını ispatladı. $X$ ve $T$, @thm:eql-leray-schauder teoremindeki gibi olsun ve $\Sigma$, $x = tT(x)$ olan bütün $(t, x) \in [0, 1] \times X$'lerin kümesi olsun.

1. $\Sigma$'nın kompakt olduğunu gösterin.
2. $\Sigma$'nın hiçbir bağlantılı bileşeninin hem $t = 0$ hem $t = 1$ ile buluşmadığını varsayın. O zaman, $(0, 0) \in \Sigma_0$ olacak ve $\Sigma$'nın $t = 1$ olan bütün noktaları $\Sigma_1$'de bulunacak biçimde ayrık kompakt kümelerle $\Sigma = \Sigma_0 \cup \Sigma_1$'dir. Neden?
3. $\chi$, $\Sigma_0$ üzerinde $\chi = 1$, $\Sigma_1$ üzerinde $\chi = 0$ ve $0 \le \chi \le 1$ olan sürekli bir fonksiyon olsun. $(t, x) \mapsto \big( \chi(t, x), \, \rho(tT(x)) \big)$'in bir sabit noktasıyla bir çelişki bulun; burada $\rho$, @thm:eql-leray-schauder teoreminin ispatındaki dönüşümdür.
4. Sonucu ifade edin ve onu @fig:eql-homotopy (a) üzerinde kontrol edin.
:::

::: exercise exr:eql-serrin {level=4 source=serrin1969}
$U$ pürüzsüz olsun, $\partial U$'nun ortalama eğriliği hiçbir yerde negatif olmasın ve $g \in C^\infty(\bar U)$ olsun. $d(x)$, $\partial U$'ya uzaklık olsun. Bir $\delta_0 > 0$ için $d$'nin $\{ x \in \bar U : d(x) \le \delta_0 \}$ üzerinde pürüzsüz olduğunu ve orada, $\partial U$'nun en yakın noktadaki $\kappa_i$ asli eğrilikleriyle, $\Delta d = - \sum_i \frac{\kappa_i}{1 - \kappa_i d}$ olduğunu kullanabilirsiniz.

1. $d \le \delta_0$ için $\Delta d \le 0$ olduğunu gösterin.
2. $\psi' \ge 1$ ve $\psi'' \le 0$ ile $v = g + \psi(d)$ için şunu gösterin:
$$ (1 + |\nabla v|^2) \, \Delta v - \sum_{i,j} \partial_i v \, \partial_j v \, \partial_{ij} v \le \psi'' + C_1 \, (\psi')^2 , $$
burada $C_1$ yalnızca $U$'ya ve $\lVert g \rVert_{C^2(\bar U)}$'ya bağlıdır.
3. Bir $\delta \le \delta_0$ için, $\psi(0) = 0$, $[0, \delta]$ üzerinde $\psi' \ge 1$ ve $\psi'' + C_1 (\psi')^2 \le 0$ ve $\psi(\delta) \ge 2 \max |g|$ olan bir $\psi$ bulun.
4. Minimal yüzey denklemi için Dirichlet probleminin pürüzsüz bir çözümü olduğu sonucunu çıkarın.
:::

::: exercise exr:eql-critical {level=2 compute=true}
Dış halkanın yarıçapı $3$, yüksekliği $0$'dır. @alg:eql-newton algoritmasını, yarıçap boyunca $16$, $32$ ve $64$ adımı olan ağlar üzerinde kullanın.

1. Yarıçapı $1$ ve yüksekliği $h$ olan yatay bir iç halka alın. Kritik yüksekliği en içteki üçgenlerdeki eğimlerden bulun ve $\operatorname{arcosh} 3$ ile karşılaştırın.
2. İç halkayı, $\theta$ açısındaki yüksekliği $h \, (1 + \frac12 \cos \theta)$ olacak biçimde eğin. @prop:eql-annulus hangi $h$'ler için bir zarı dışlar? En yüksek noktadaki eğimler ne söyler?
:::

::: exercise exr:eql-lean-catenary {level=2 lean=true}
$c > 0$ olsun. $r(s) = c \cosh \frac sc$ zincir eğrisinin $\frac{r}{\sqrt{1 + (r')^2}} = c$'yi sağladığını Lean'de ispatlayın. Bu, değişkeni $s$ yüksekliği olan @eq:eql-first-integral ilk integralidir.
:::

## Konuşalım

1. Planın 2. adımı düzlemleri kullanır ve düzlemler her $Qu = 0$ denklemini çözer. Bu yöntem neyi bedelsiz verir ve neyi göremez?
2. Bir program bir halka üzerinde bir zar hesaplıyor ve resim iyi görünüyor. Ona inanmadan önce hangi sayıları isterdiniz?
3. Leray ve Schauder teoremi bir çözüm verir ama onu hesaplamanın bir yolunu vermez; dondurulmuş katsayılı yineleme ise bir çözüm hesaplar. Birincisini ne zaman yeğlerdiniz?

Proje: @sec:eql-computing kısmındaki program ağı iç halkanın yakınında inceltsin. Bir elips olan bir iç halka için kritik yüksekliği bulun ve onu yarı eksenlerin oranına karşı çizin.
