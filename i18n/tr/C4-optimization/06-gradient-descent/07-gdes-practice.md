---
title: Düşük mertebeli etkiler ve durdurma
source: content/C4-optimization/06-gradient-descent/07-gdes-practice.md
source_hash: "73e64f3a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:gdes-convex ile @sec:gdes-strong kısımlarındaki hızlar, adımları kesin aritmetikte sayar. Bir program ayrıca ne zaman duracağına karar vermelidir; $\kappa$'yı küçültmek için değişkenleri değiştirebilir ve kayan noktalı aritmetikle hesap yapar. Bu kısım bu konuları, ardından her adımda tek bir koordinatı değiştiren bir türevi ele alır.

## Durdurma kuralları

$f(x_k) - f^*$ hatası bir çalıştırma sırasında bilinmez, ama gradyan bilinir ve dışbükey bir $f$ için gradyan, ancak ve ancak nokta bir minimum noktasıysa sıfırdır. Bu yüzden olağan test, şu koşulu sağlayan ilk $k$'de durur:
$$ \lVert \nabla f(x_k) \rVert \le \varepsilon . $$ {#eq:gdes-stop}
$\mu$-kuvvetli dışbükey bir $f$ için gradyan her iki hatayı da sınırlar:
$$ f(x) - f^* \le \frac{1}{2\mu} \lVert \nabla f(x) \rVert^2 , \qquad \lVert x - x^* \rVert \le \frac{1}{\mu} \lVert \nabla f(x) \rVert . $$ {#eq:gdes-stop-bounds}
Birincisi @eq:cvxf-pl eşitsizliğidir. İkincisi için, $\nabla f(x^*) = 0$ olmak üzere @eq:cvxf-strong-lower eşitsizliğini iki kez yazın: bir kez $x$'ten $x^*$'a, bir kez de $x^*$'dan $x$'e:
$$ f^* \ge f(x) + \langle \nabla f(x), x^* - x \rangle + \frac{\mu}{2} \lVert x - x^* \rVert^2 , \qquad f(x) \ge f^* + \frac{\mu}{2} \lVert x - x^* \rVert^2 . $$
İki eşitsizliği toplayın. Cauchy-Schwarz eşitsizliğiyle $\mu \lVert x - x^* \rVert^2 \le \langle \nabla f(x), x - x^* \rangle \le \lVert \nabla f(x) \rVert \, \lVert x - x^* \rVert$ elde edilir. $\lVert x - x^* \rVert$'a bölün.

Demek ki @eq:gdes-stop testi, değeri $f^*$'ın en çok $\varepsilon^2 / (2\mu)$ uzağına, noktayı da $x^*$'ın en çok $\varepsilon / \mu$ uzağına getirir. İki sınır da keskin olabilir. @eq:gdes-valley üzerinde, $(10, 1)$ noktasından $1/L$ adımıyla başlarsak ilk adımdan sonraki yinelemeler $(10 \cdot 0.9^k, 0)$ olur ve $\mu = 1$ için iki sınır da eşitlikle sağlanır.

Kuvvetli dışbükeylik yoksa küçük bir gradyan daha az şey söyler. @prop:gdes-monotone-distance gereğince yinelemeler, $x^*$ merkezli ve $R = \lVert x_0 - x^* \rVert$ yarıçaplı yuvarın içinde kalır ve dışbükeylik $f(x) - f^* \le \langle \nabla f(x), x - x^* \rangle \le R \, \lVert \nabla f(x) \rVert$ verir. Bu sınır bilinmeyen $R$'yi içerir.

- $\lVert \nabla f(x_k) \rVert \le \varepsilon \lVert \nabla f(x_0) \rVert$ göreli testi, $f$ bir sabitle çarpıldığında değişmez. Programlar çoğu zaman iki testi ve adım sayısına bir sınırı birlikte kullanır.
- İzdüşümlü gradyan yönteminde test, @def:gdes-gradient-mapping içindeki $G_t(x_k)$ gradyan dönüşümüyle yapılır. @eq:gdes-fw-gap Frank-Wolfe boşluğu, $f(x_k) - f^*$ için bedava bir üst sınırdır.

## Ölçekleme

$\kappa$ sabiti değişkenlere bağlıdır. Tersinir bir $D$ matrisiyle $x = Dz$ ve $h(z) = f(Dz)$ alın. O zaman $\nabla h(z) = D^{\mathsf T} \nabla f(Dz)$ ve $\nabla^2 h(z) = D^{\mathsf T} \nabla^2 f(Dz) D$ olur. $h$ üzerinde bir gradyan inişi adımı, $x = Dz$ değişkeniyle yazılırsa şudur:
$$ x_{k+1} = x_k - t \, D D^{\mathsf T} \nabla f(x_k) . $$ {#eq:gdes-scaled}
$\nabla f(x_k) \ne 0$ olduğunda bu, @def:gdes-descent-direction anlamında bir iniş yönüdür ve $t$ adımı $h$'nin sabitlerini kullanmalıdır. @eq:gdes-valley üzerinde $D = \mathrm{diag}(1, \kappa^{-1/2})$ seçimi $h(z) = \frac12 (z_1^2 + z_2^2)$ verir ve $t = 1$ ile tek bir adım minimuma ulaşır. Bir kuadratik için $DD^{\mathsf T} = A^{-1}$ alınırsa @eq:gdes-scaled, Bölüm 8'deki Newton yöntemidir ve $A$ ile bir çözüm gerektirir.

Köşegen bir $D$'yi uygulamak hiçbir maliyet getirmez. Olağan seçim olan $D = \mathrm{diag}(A)^{-1/2}$, $DAD$'nin köşegen elemanlarını $1$ yapar; buna [Jacobi ölçeklemesi]{.idx} diyoruz. Bu ölçekleme kötü seçilmiş birimleri düzeltir ama değişkenler arasındaki bağlaşımı ortadan kaldırmaz. $A = \mathrm{diag}(1, \kappa)$ için [[condition-number|koşul sayısı]]nı $1$ yapar. Aşağıdaki @fig:gdes-coordinate içindeki $A$ matrisi için, yani özdeğerleri $1$ ve $10$ olan ve eksenleri $30$ derece döndürülmüş matris için, $\kappa$'yı yalnızca $10$'dan $7.95$'e indirir. En küçük kareler için $A^{\mathsf T} A$'nın Jacobi ölçeklemesi, $A$'nın her sütununu normuna böler.

## Yuvarlama hataları

Kayan noktalı aritmetikte bir adım, $T(x) = x - t \nabla f(x)$ değerini bir hatayla hesaplar: $\lVert e_k \rVert \le \delta$ olmak üzere $\hat x_{k+1} = T(\hat x_k) + e_k$. @prop:gdes-contraction içindeki gibi $T$, $q < 1$ çarpanlı ve $x^*$ sabit noktalı bir büzülme dönüşümü olsun. O zaman $\lVert \hat x_{k+1} - x^* \rVert \le q \lVert \hat x_k - x^* \rVert + \delta$ olur ve tümevarımla şu elde edilir:
$$ \lVert \hat x_k - x^* \rVert \le q^k \lVert x_0 - x^* \rVert + \delta (1 + q + \dots + q^{k-1}) \le q^k \lVert x_0 - x^* \rVert + \frac{\delta}{1 - q} . $$ {#eq:gdes-rounding}
Hatalar birikmez: her eski hata, sonraki her adımda $q$ ile çarpılır. $T$, $x^*$ etrafında yalnızca genişlemeyen bir dönüşümse (dışbükey bir $f$ için @prop:gdes-monotone-distance gereğince durum budur), aynı akıl yürütme $\lVert x_0 - x^* \rVert + k\delta$ sınırını verir; bu sınır $k$ ile büyür.

$\delta$ ne kadar büyüktür? $u = \varepsilon_{\mathrm{mach}} / 2$ birim yuvarlama olsun; bu, [[machine-epsilon|makine epsilonu]]nun yarısıdır. $t = 1 / \lVert A \rVert_2$ adımıyla kuadratik bir fonksiyon için $x^*$ yakınında hesaplanan gradyanın hatası $u \lVert A \rVert_2 \lVert x^* \rVert$ mertebesindedir, yani $\delta$ de $u \lVert x^* \rVert$ mertebesindedir. $q = 1 - 1/\kappa$ ile @eq:gdes-rounding şunu verir:
$$ \frac{\lVert \hat x_k - x^* \rVert}{\lVert x^* \rVert} \lesssim q^k \frac{\lVert x_0 - x^* \rVert}{\lVert x^* \rVert} + c \, \kappa u , $$
burada $c$ makul büyüklükte bir sabittir. $Ax = b$ için geriye doğru kararlı bir çözücü de aynı $\kappa u$ göreli hatasını verir, yani yineleme problemin kendisinin kaybettiğinin ötesinde bir şey kaybetmez.

## Koordinat inişi

Her adımda tek bir koordinatı değiştiren yönteme **koordinat inişi** (coordinate descent) denir: bu yöntem bir $i$ indisi seçer ve $x$'i $e_i$ boyunca hareket ettirir [@wright2015]. $A$ simetrik pozitif tanımlı olmak üzere $f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$ kuadratik fonksiyonu için $e_i$ boyunca minimum açıkça bulunur. $g_i = \partial f / \partial x_i = (Ax - b)_i$ alın. O zaman $f(x - s e_i) = f(x) - s g_i + \frac12 s^2 A_{ii}$ olur; bu ifade en küçük değerini $s = g_i / A_{ii}$ için alır ve şu eşitlik geçerlidir:
$$ f\Bigl( x - \frac{g_i}{A_{ii}} e_i \Bigr) = f(x) - \frac{g_i^2}{2 A_{ii}} . $$ {#eq:gdes-coordinate-decrease}
Adım için $A$'nın tek bir satırı yeter, bu yüzden $n$ koordinat adımı, yani bir tarama, yaklaşık bir gradyan adımı kadar maliyetlidir.

::: algorithm alg:gdes-coordinate (Kuadratik bir fonksiyon üzerinde koordinat inişi) {lean="none: the routine may draw random coordinates and works with floating point numbers, so its output has no exact value to prove"}
Girdi: simetrik pozitif tanımlı bir $n \times n$ boyutlu $A$ matrisi, bir $b$ vektörü, bir $x_0$ başlangıç noktası, $N$ adım sayısı ve bir sıra (devirli ya da rastgele).
1. $x \leftarrow x_0$ ve $k \leftarrow 0$ olsun
2. $k = N$ ise: durun
3. devirli sıra: $i \leftarrow (k \bmod n) + 1$; rastgele sıra: $i$'yi $\{1, \dots, n\}$ kümesinden düzgün ve bağımsız olarak çekin
4. $g_i \leftarrow (Ax)_i - b_i$
5. $x_i \leftarrow x_i - g_i / A_{ii}$, $k \leftarrow k + 1$ olsun ve 2. adıma gidin
:::

`Coordinate` fonksiyonunda 4. ve 5. adımlar şunlardır:

```go file=examples/C4/gradient/gradient.go region=coordinate
gi := convex.Dot(q.A[i], x) - q.B[i] // the partial derivative of f in x_i
x[i] -= gi / q.A[i][i]               // the minimum of f along the coordinate i
```

Nesterov bu türden hızları rastgele sıra için ispatladı [@nesterov2012].

::: proposition prop:gdes-coordinate (Rastgele koordinat inişinin hızı) {lean="none: the claim is about expected values for random coordinates, which needs probability that Mathlib does not link to this method"}
$A$ simetrik pozitif tanımlı olmak üzere $f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$, $\mu = \lambda_{\min}(A)$ ve $L_{\max} = \max_i A_{ii}$ olsun. Rastgele sırayla koordinat inişi şunu sağlar:
$$ \mathbb{E} \bigl[ f(x_{k+1}) - f^* \bigm| x_k \bigr] \le \Bigl( 1 - \frac{\mu}{n L_{\max}} \Bigr) \bigl( f(x_k) - f^* \bigr) , $$ {#eq:gdes-coordinate-rate}
dolayısıyla $\mathbb{E} \bigl[ f(x_k) - f^* \bigr] \le \bigl( 1 - \mu / (n L_{\max}) \bigr)^k \bigl( f(x_0) - f^* \bigr)$ olur.
:::

::: proof
$x_k = x$ ve $g = \nabla f(x)$ alın. Her indisin olasılığı $1/n$'dir, bu yüzden @eq:gdes-coordinate-decrease gereğince
$$ \mathbb{E} \bigl[ f(x_{k+1}) \bigm| x_k = x \bigr] = f(x) - \frac1n \sum_{i=1}^n \frac{g_i^2}{2 A_{ii}} \le f(x) - \frac{1}{2 n L_{\max}} \lVert g \rVert^2 . $$
$f$'nin Hesse matrisi $A \succeq \mu I$'dir, dolayısıyla @prop:cvxf-hessian-bounds gereğince $f$, $\mu$-kuvvetli dışbükeydir ve @eq:cvxf-pl, $\lVert g \rVert^2 \ge 2\mu \bigl( f(x) - f^* \bigr)$ verir. Bunu yerine koyun ve $f^*$'ı çıkarın; bu, @eq:gdes-coordinate-rate eşitsizliğidir. İki tarafın beklenen değerini alın (bu, koşulu ortadan kaldırır) ve $k$ üzerinde tümevarım kullanın.
:::

$A_{ii} \le \lambda_{\max} = L \le \operatorname{tr} A \le n L_{\max}$ olduğundan $L_{\max} \le L \le n L_{\max}$ olur. $n$ rastgele adımlık bir tarama, beklenen farkı en çok $e^{-\mu / L_{\max}} \le e^{-\mu / L}$ çarpanıyla çarpar; yaklaşık aynı maliyetli bir gradyan adımı ise $1 - \mu / L$ çarpanıyla (@thm:gdes-strong-rate). Büyük $\kappa$ için, $L_{\max} = L$ olduğunda iki sınır birbirine yakındır. $L$, $n L_{\max}$'e yakın olduğunda, örneğin $A = I + \mathbf{1} \mathbf{1}^{\mathsf T}$ için, tarama $n$ mertebesinde bir kazanç sağlar.

Devirli sırada bir tarama, @sec:gdes-link-c1 kısmının açıkladığı gibi Gauss-Seidel yinelemesinin bir adımıdır; bu yineleme her simetrik pozitif tanımlı $A$ için yakınsar (@prop:itm-gauss-seidel-spd). Devirli sıra için bilinen sınırlar daha zayıftır, ama uygulamada çoğu zaman daha hızlıdır [@wright2015].

@eq:gdes-valley üzerinde koordinat inişi her $\kappa$ için bir taramadan sonra biter, çünkü $x$'teki minimum $y$'ye bağlı değildir. Koordinat inişi koşul sayısını yalnızca değişkenlerin bağlaşımı yoluyla görür. Bu yüzden @fig:gdes-coordinate içindeki resim, $\kappa = 10$ olan vadiyi $30$ derece döndürür ve $b = 0$ alır. Devirli sıra $x^* = 0$'a doğru bir merdiven çizer ve ilk adımdan sonraki her adım $f$'yi $A_{12}^2 / (A_{11} A_{22}) \approx 0.603$ ile çarpar. Rastgele sıranın ortalaması her adımda $0.801$ çarpanıyla küçülür. $1/L$ adımlı gradyan inişi her adımda $0.81$ çarpanıyla küçülür ve onun bir adımı iki koordinat adımı kadar maliyetlidir.

::: figure fig:gdes-coordinate {fig=c4-gdes-coordinate width=0.95}
$f(x) = \frac12 x^{\mathsf T} A x$ üzerinde koordinat inişi; burada $A$'nın özdeğerleri $1$ ve $10$'dur ve eksenleri $30$ derece döndürülmüştür. (a) $x_0 = (-2.5, -1)$ noktasından başlayan ilk $10$ devirli adım ve $x_0$ ile $x_2$ noktalarından geçen düzey kümeleri. (b) Devirli sıra için $f(x_k)$, rastgele sıranın ortalaması ve @prop:gdes-coordinate sınırı.
:::

::: check chk:gdes-practice
$f(x, y) = \frac12 (x^2 + 100 y^2)$ üzerinde bir gradyan inişi çalıştırması, $\lVert \nabla f(x_k) \rVert \le 10^{-3}$ olduğunda duruyor. @eq:gdes-stop-bounds, $f(x_k) - f^*$ ve $\lVert x_k - x^* \rVert$ için neyi garanti eder? Hesse matrisinin Jacobi ölçeklemesini bulun ve $t = 1$ ile gradyan inişinin ölçeklenmiş fonksiyon üzerinde ne yaptığını söyleyin.
:::
