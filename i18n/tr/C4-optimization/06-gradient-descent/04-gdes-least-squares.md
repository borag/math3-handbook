---
title: Test problemi olarak en küçük kareler
source: content/C4-optimization/06-gradient-descent/04-gdes-least-squares.md
source_hash: "5f530597"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

En küçük kareler problemi, C4'ün geri kalanında kullanılan test problemidir. $L$ ve $\mu$ sabitleri tekil değerlerin kareleridir, bu yüzden @sec:gdes-convex ve @sec:gdes-strong kısımlarındaki hızlar kesin öngörüler verir. Problem yeni bir etkiyi de gösterir: gürültülü verilerde yinelemeler önce gerçek çözüme yaklaşır, sonra ondan uzaklaşır; bu yüzden erken durdurma, kesin minimum noktasından daha iyi bir cevap verir.

## Sabitler

$A$, $m \times n$ boyutunda bir matris ve $b \in \mathbb{R}^m$ olsun ve şunu alalım:
$$ f(x) = \frac12 \lVert Ax - b \rVert^2 , \qquad \nabla f(x) = A^{\mathsf T} (Ax - b) , \qquad \nabla^2 f(x) = A^{\mathsf T} A . $$ {#eq:gdes-ls}
$f$'nin minimum noktaları, $Ax = b$ sisteminin [[least-squares-solution|en küçük kareler çözümleri]]dir. $\sigma_1 \ge \sigma_2 \ge \dots \ge \sigma_n \ge 0$ sayıları $A$'nın [[singular-value|tekil değerleri]] olsun; $m < n$ ise $i > m$ için $\sigma_i = 0$ alınır.

::: proposition prop:gdes-least-squares-constants (En küçük karelerin sabitleri) {lean="none: the proof needs singular values of matrices, which Mathlib does not link to smoothness constants"}
@eq:gdes-ls ile verilen $f$ fonksiyonu dışbükeydir ve $L = \sigma_1^2$ ile L-pürüzsüzdür. Bu, böyle $L$ değerlerinin en küçüğüdür. $f$, ancak ve ancak $A$'nın rankı $n$ ise kuvvetli dışbükeydir; bu durumda en iyi modül $\mu = \sigma_n^2$ olur, dolayısıyla
$$ \kappa = \frac{L}{\mu} = \Big( \frac{\sigma_1}{\sigma_n} \Big)^2 . $$
:::

::: proof
$A^{\mathsf T} A$ Hesse matrisi $x$'e bağlı değildir. Tekil değer ayrışımı (@thm:svd) gereğince $A = U \Sigma V^{\mathsf T}$ olur; burada $U$ ve $V$ ortogonaldir. Böylece $A^{\mathsf T} A = V (\Sigma^{\mathsf T} \Sigma) V^{\mathsf T}$ ve $A^{\mathsf T} A$'nın özdeğerleri $\sigma_1^2, \dots, \sigma_n^2$ olur. Dolayısıyla $\sigma_n^2 I \preceq A^{\mathsf T} A \preceq \sigma_1^2 I$ ve $v_1$ ile $v_n$ özvektörleri iki sınırın da iyileştirilemeyeceğini gösterir. Demek ki $f$ dışbükeydir ve @prop:cvxf-hessian-bounds önermesi $L = \sigma_1^2$ sonucunu verir. Rank $n$ ise $\sigma_n > 0$ olur ve aynı önerme $\mu = \sigma_n^2$ sonucunu verir. Rank $n$'den küçükse $Av = 0$ olan bir $v \ne 0$ vardır. O zaman her $s$ için $f(x + sv) = f(x)$ olur, yani $f$ bir doğru üzerinde sabittir; kuvvetli dışbükey bir fonksiyon ise hiçbir doğru üzerinde sabit değildir.
:::

Kare ve tersinir bir $A$ için $\sigma_1 / \sigma_n$ oranı $A$'nın [[condition-number|koşul sayısı]] $\kappa(A)$'dır. Bu yüzden $f$'nin koşul sayısı $\kappa(A)^2$ olur. @cor:gdes-iteration-count gereğince $\kappa(A) = 10^3$ ise $1/L$ uzunluğunda adımlarla her ondalık basamak için yaklaşık $2.3 \cdot 10^6$ adım gerekir.

Ridge cezası, $\lambda > 0$ için $\frac{\lambda}{2} \lVert x \rVert^2$ terimini ekler:
$$ f_\lambda(x) = \frac12 \lVert Ax - b \rVert^2 + \frac{\lambda}{2} \lVert x \rVert^2 , \qquad \nabla^2 f_\lambda = A^{\mathsf T} A + \lambda I . $$ {#eq:gdes-ridge}
Hesse matrisinin özdeğerleri $\lambda$ kadar yukarı kayar, bu yüzden $f_\lambda$ her $A$ için kuvvetli dışbükeydir ve
$$ \kappa = \frac{\sigma_1^2 + \lambda}{\sigma_n^2 + \lambda} \le 1 + \frac{\sigma_1^2}{\lambda} . $$
Daha büyük bir $\lambda$ daha iyi bir hız verir, ama minimum noktası en küçük kareler çözümlerinden daha uzak olur.

`gradient` paketindeki `LeastSquares` fonksiyonu, $\nabla f(x)$ değerini $r = Ax - b$ artığıyla $A^{\mathsf T} r$ olarak hesaplar. Her adım $A$ ile bir çarpım ve $A^{\mathsf T}$ ile bir çarpım gerektirir; $A^{\mathsf T} A$ matrisi hiçbir zaman oluşturulmaz.

## Landweber yinelemesi

Sabit bir $t$ adımıyla @eq:gdes-ls üzerindeki gradyan inişi şudur:
$$ x_{k+1} = x_k - t A^{\mathsf T} (A x_k - b) . $$ {#eq:gdes-landweber}
Bu, L. Landweber'in 1951'de birinci tür integral denklemler için incelediği [Landweber yinelemesi]{.idx}dir [@landweber1951].

Tekil değer ayrışımı @eq:gdes-landweber yinelemesini kapalı formda çözer. $r$, $A$'nın rankı olsun ve $A = \sum_{i = 1}^{r} \sigma_i u_i v_i^{\mathsf T}$ yazalım. Burada $u_1, \dots, u_r$ vektörleri $\mathbb{R}^m$'de ortonormaldir ve $v_1, \dots, v_n$ vektörleri $\mathbb{R}^n$'nin bir ortonormal tabanıdır. $z_i = v_i^{\mathsf T} x$ ve $c_i = u_i^{\mathsf T} b$ alalım. $i \le r$ için $v_i^{\mathsf T} A^{\mathsf T} (Ax - b) = \sigma_i (\sigma_i z_i - c_i)$ olur. $i > r$ için $v_i$ vektörü $A$'nın sıfır uzayındadır, dolayısıyla $v_i^{\mathsf T} A^{\mathsf T} = (A v_i)^{\mathsf T} = 0$ olur. Bu koordinatlarda yineleme $n$ tane skaler yinelemeye ayrışır:
$$ z_{k+1, i} - \frac{c_i}{\sigma_i} = (1 - t \sigma_i^2) \Big( z_{k, i} - \frac{c_i}{\sigma_i} \Big) \quad (i \le r) , \qquad z_{k+1, i} = z_{k, i} \quad (i > r) . $$
$x_0 = 0$ noktasından başlayınca şunu elde ederiz:
$$ x_k = \sum_{i = 1}^{r} \varphi_i^{(k)} \, \frac{u_i^{\mathsf T} b}{\sigma_i} \, v_i , \qquad \varphi_i^{(k)} = 1 - (1 - t \sigma_i^2)^k . $$ {#eq:gdes-filter}
$0 < t < 2 / \sigma_1^2 = 2/L$ olsun. O zaman her $i \le r$ için $\lvert 1 - t \sigma_i^2 \rvert < 1$ olur, bu yüzden her $\varphi_i^{(k)}$ değeri $1$'e yakınsar ve $x_k$ dizisi $\sum_{i \le r} (u_i^{\mathsf T} b / \sigma_i) v_i = A^{+} b$ vektörüne yakınsar. @thm:pseudoinverse gereğince bu, normu en küçük olan en küçük kareler çözümüdür, yani [[pseudoinverse|sözde ters]]in verdiği çözümdür. Rank $n$'den küçük olsa da bu geçerlidir, çünkü yinelemeler $v_1, \dots, v_r$ vektörlerinin gerdiği uzayda kalır.

$t \le 1/L$ için bütün çarpanlar $[0, 1]$ aralığındadır; @eq:gdes-filter toplamı C3'teki anlamıyla (@eq:svdc-filtered) filtrelenmiş bir çözümdür ve $\varphi_i^{(k)}$ sayıları onun filtre çarpanlarıdır. $t \sigma_i^2 k$ küçükken $\varphi_i^{(k)} \approx k t \sigma_i^2$, büyükken $\varphi_i^{(k)} \approx 1$ olur. @eq:gdes-ridge ridge cezası $\sigma_i^2 / (\sigma_i^2 + \lambda)$ filtre çarpanlarını verir (@thm:svdc-filter, $\lambda$ yerine $\lambda^2$ alınarak); aynı iki rejim vardır ve geçiş $\sigma_i^2 = \lambda$ noktasındadır. Demek ki $k$ adım, kabaca $\lambda = 1/(tk)$ ile ridge cezası gibi davranır: adım sayısı bir düzenlileştirme parametresidir [@hansen2010].

## Erken durdurma

Verilerin, bir hatayla birlikte gerçek bir $\bar x$ çözümünden geldiğini varsayalım: $b = A \bar x + e$. Kare ve tersinir bir $A$ için
$$ A^{-1} b = \bar x + \sum_{i = 1}^{n} \frac{u_i^{\mathsf T} e}{\sigma_i} \, v_i . $$
Bazı $\sigma_i$ değerleri çok küçükse kesin çözüm işe yaramaz. @eq:gdes-filter filtre çarpanları bu bileşenleri geride tutar: $x_k$ içinde $i$ bileşeninin gürültü terimi $\varphi_i^{(k)} \lvert u_i^{\mathsf T} e \rvert / \sigma_i$ büyüklüğündedir. Bernoulli eşitsizliği gereğince $\varphi_i^{(k)} \le k t \sigma_i^2$ olduğundan bu büyüklük en çok $k t \sigma_i \lvert u_i^{\mathsf T} e \rvert$ olur. İlk yinelemeler $\sigma_i$ değeri büyük olan bileşenlere uyar; $\sigma_i$ değeri küçük olan bileşenleri ise ancak yaklaşık $1/(t \sigma_i^2)$ adımdan sonra içine alır. $\lVert x_k - \bar x \rVert$ hatası önce azalır, sonra artar. Bu davranışa [yarı yakınsama]{.idx} denir.

Bunu, elemanları $h_{ij} = 1/(i + j - 1)$ olan ve mertebesi $10$ olan $H$ Hilbert matrisi üzerinde deneriz. Bu matrisin tekil değerleri özdeğerleridir ve $\sigma_1 = 1.7519$ değerinden $\sigma_{10} = 1.09 \cdot 10^{-13}$ değerine kadar iner. Böylece $\kappa \approx 2.6 \cdot 10^{26}$ olur ve @thm:gdes-strong-rate teoremi yararlı bir şey söylemez. $\bar x = (1, \dots, 1)$ olsun ve $b = H \bar x + e$ alalım; burada $e_i = 0.01 (-1)^{i + 1} \lVert H \bar x \rVert / \sqrt{10}$ olup bu, yüzde birlik bir hatadır. $H^{-1} b$ kesin çözümünün hatası $\lVert H^{-1} b - \bar x \rVert \approx 2.9 \cdot 10^{11}$ olur.

$x_0 = 0$ noktasından $t = 1/L$ ile gradyan inişi çok daha iyi sonuç verir. Hata $k = 0$ için $\sqrt{10}$, $k = 10$ için $1.23$, $k = 1000$ için $0.339$ olur; en küçük değeri olan $0.191$'i $k = 2949$ için alır; sonra büyüyerek $k = 10^5$ için $1.16$ ve $k = 10^6$ için $4.77$ olur (`TestSemiconvergence`). @fig:gdes-least-squares içindeki resmin (a) paneli hatayı çizer, (b) paneli onu açıklar. $k = 2949$ için filtre çarpanı, $\sigma = \sigma_1 \sqrt{(\log 2)/k} \approx 0.027$ yakınında $\frac12$ değerini geçer. Bu yüzden yalnızca en büyük üç tekil değere, $1.75$, $0.343$ ve $0.0357$ değerlerine uyulur. Diğer yedisi çoğunlukla gürültü taşır ve geride tutulur. $10^6$ adımdan sonra kesim $0.0015$ yakınındadır ve gürültülü bir bileşen daha içeri girmiştir.

::: figure fig:gdes-least-squares {fig=c4-gdes-least-squares width=0.95}
$H$ mertebesi $10$ olan Hilbert matrisi ve $b$ yüzde birlik hata taşıyan veri olmak üzere, $\frac12 \lVert Hx - b \rVert^2$ üzerinde $1/L$ adımıyla gradyan inişi. (a) $\lVert x_k - \bar x \rVert$ hatasının $k$'ye karşı logaritmik ölçekte grafiği. (b) $k = 10$, $2949$ ve $10^6$ için $\varphi(\sigma) = 1 - (1 - \sigma^2/L)^k$ filtre çarpanı. $k = 2949$ için $H$'nin on tekil değeri noktalarla işaretlenmiştir.
:::

Uygulamada $\bar x$ bilinmez; durma adımını verilere bakarak bir kural seçmelidir. $e$ hatasının $\delta$ büyüklüğünün bilindiğini varsayalım. [Sapma ilkesi]{.idx}, $1$'in biraz üstünde sabit bir $\tau$ için $\lVert A x_k - b \rVert \le \tau \delta$ olan ilk $k$'de durur. Verilere gürültü düzeyinden daha yakın uymanın bir yararı yoktur. Hansen bu kuralı ve başkalarını anlatır [@hansen2010]. @sec:gdes-link-c1 kısmı Landweber yinelemesini normal denklemler için kullanılan yöntemlerle karşılaştırır.

::: check chk:gdes-least-squares
$A = \operatorname{diag}(2, \frac12)$ ve $b = (2, 1)$ olsun. $f(x) = \frac12 \lVert Ax - b \rVert^2$ için $L$, $\mu$ ve $\kappa$ değerlerini ve minimum noktasını bulun. $x_0 = 0$ noktasından $t = 1/L$ ile Landweber yinelemesini kapalı formda çalıştırın. Kaç adımdan sonra ikinci koordinat limitinin en az yarısı olur?
:::
