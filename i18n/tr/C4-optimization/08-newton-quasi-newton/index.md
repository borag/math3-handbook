---
title: Newton ve yarı Newton yöntemleri
source: content/C4-optimization/08-newton-quasi-newton/index.md
source_hash: "c4c3d4d4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Rosenbrock fonksiyonunun @eq:kkt-rosenbrock [@rosenbrock1960] minimumu, uzun ve eğri bir vadinin dibindedir. Geri izlemeli gradyan inişi $(-1.2, 1)$ noktasından başlar ve gradyanın normunu $10^{-8}$'in altına indirmek için $19435$ adım atar. Aynı doğru aramasıyla Newton yöntemi $21$ adım, bu bölümün BFGS yöntemi ise $33$ adım atar (`TestRosenbrock`).

Bunun nedeni, her adımın kullandığı bilgidir. Gradyan inişi yalnızca eğimi görür, bu yüzden dik bir duvarı vadinin tabanından ayıramaz. Newton yöntemi ikinci türevleri de kullanır: $f$'ye geçerli noktada kuadratik bir fonksiyon uydurur ve bu fonksiyonun minimum noktasına sıçrar. Bir minimum noktasının yakınında bu, her adımda doğru basamak sayısını ikiye katlar. Yarı Newton yöntemleri bu kazancın büyük bölümünü ikinci türevler olmadan elde eder: eğriliği, iki adım arasında gradyanın değişiminden öğrenirler. @fig:qnwt-opening içindeki resim iki yolu karşılaştırır.

::: figure fig:qnwt-opening {fig=c4-qnwt-opening width=1}
$x_0 = (-1.2, 1)$ noktasından Rosenbrock fonksiyonu üzerinde sönümlü Newton yöntemi ve gradyan inişi. (a) $f = 0.5, 2, 8, 32, 128$ düzey eğrileri ve iki yol. Newton yöntemi vadiyi kıvrımı boyunca izler ve $x^* = (1, 1)$ noktasına $21$ adımda ulaşır. Gradyan inişi $(-1, 1)$ yakınında $30$ adım boyunca zikzak çizer, $31$. adımda vadinin karşısına sıçrar, sonra tabanda $(1, 1)$ noktasına doğru sürünür. (b) $\lVert \nabla f(x_k) \rVert$ normunun $k$'ya göre grafiği, iki eksen de logaritmik ölçekte. Newton yöntemi $k = 21$'de $10^{-8}$'in altına iner. Gradyan inişi $k = 2435$'te $10^{-2}$'nin, $k = 19435$'te $10^{-8}$'in altına iner.
:::

Bedel, bir adımın maliyetidir. Bir Newton adımı Hesse matrisini ve bir doğrusal sistemin çözümünü gerektirir; $n$ değişken için bu yaklaşık $n^3/3$ işlemdir. Minimum noktasından uzakta adım yanlış yöne de gidebilir. Bu bölüm önce yöntemi güvenli, sonra ucuz hâle getirir.

@sec:qnwt-newton kısmı Newton adımını kuadratik modelden türetir ve yöntemin bir minimum noktasının yakınında karesel yakınsadığını ispatlar. @sec:qnwt-damped kısmı bir doğru araması ekler, Newton azalmasını tanımlar ve sönümlü yöntemin iki aşamasını ispatlar. @sec:qnwt-modified kısmı pozitif tanımlı olmayan bir Hesse matrisini onarır ve doğru aramasının yerine bir güven bölgesi koyar. @sec:qnwt-bfgs kısmı BFGS yöntemini kiriş denkleminden ve Wolfe koşullarından kurar. @sec:qnwt-lbfgs kısmı yalnızca birkaç vektör çiftini tutar, böylece yöntem milyonlarca değişkenle çalışır. @sec:qnwt-gauss-newton kısmı en küçük kareler problemlerini Gauss-Newton ve Levenberg-Marquardt yöntemleriyle ele alır. @sec:qnwt-link-c1 kısmı bu yöntemleri C1'deki denklem sistemleri için Newton yöntemiyle ilişkilendirir.

Programlar `examples/C4/newton/` içindedir ve Bölüm 6'daki `examples/C4/gradient/` programlarını yeniden kullanır. Her resim, sayılarını kontrol eden ve `figs/C4/` içinde bulunan bir programla çizilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Newton adımını kuadratik modelden türetmek, bir Cholesky ayrışımıyla hesaplamak ve maliyetini söylemek;
- Newton yönteminin yerel karesel yakınsamasını ispatlamak ve minimum noktasından uzakta neden başarısız olabileceğini örneklerle göstermek;
- Newton azalmasını bir durdurma testi olarak kullanmak ve geri izlemeli Newton yönteminin sönümlü ve saf aşamasını açıklamak;
- belirsiz bir Hesse matrisini değiştirmek ve dogleg adımıyla bir güven bölgesi yöntemi çalıştırmak;
- BFGS güncellemesini kiriş denkleminden türetmek, Wolfe koşullarıyla pozitif tanımlı tutmak ve L-BFGS adımını iki döngülü özyinelemeyle hesaplamak;
- doğrusal olmayan en küçük kareler problemlerini Gauss-Newton ve Levenberg-Marquardt yöntemleriyle çözmek;
- verilen bir problem için gradyan inişi, Newton yöntemi ve bir yarı Newton yöntemi arasında seçim yapmak.

## Ön koşullar

Bölüm 2'yi bilmeniz gerekir: kuvvetli dışbükey fonksiyonlar (@def:cvxf-strongly-convex), L-pürüzsüz fonksiyonlar (@def:cvxf-l-smooth) ve bunların Hesse matrisiyle testleri (@prop:cvxf-hessian-bounds). Bölüm 3'ü bilmeniz gerekir: ikinci mertebeden koşullar (@prop:kkt-second-order-unconstrained) ve Rosenbrock fonksiyonu @eq:kkt-rosenbrock. Bölüm 6'yı bilmeniz gerekir: iniş yönleri (@def:gdes-descent-direction) ve geri izlemeli doğru araması (@alg:gdes-backtracking). N1'den bir denklem için [[newton-method|Newton yöntemini]] (@alg:newton), N2'den de sistemler için biçimini (@alg:newton-rn) bilmeniz gerekir. A1'den [[positive-definite|pozitif tanımlı]] matrisleri, [[cholesky-factorization|Cholesky ayrışımını]] (@def:cholesky-factorization) ve en küçük karelerin normal denklemlerini (@thm:normal-equations) bilmeniz gerekir.
