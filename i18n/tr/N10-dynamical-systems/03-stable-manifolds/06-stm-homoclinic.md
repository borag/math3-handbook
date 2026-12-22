---
title: Homoklinik noktalar
source: content/N10-dynamical-systems/03-stable-manifolds/06-stm-homoclinic.md
source_hash: "7e55c229"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir eyerin kararlı ve kararsız manifoldları değişmezdir ve birbirleriyle kesişebilir. Düzlemdeki bir akış için bu manifoldlar yalnızca bütün yörüngeler boyunca kesişebilir. Bu yüzden ya bir döngü boyunca çakışırlar ya da hiç kesişmezler. Bir dönüşüm için ise tek bir noktada kesişebilirler ve o zaman sonsuz sayıda noktada kesişmek zorundadırlar. Poincaré bunu 1889'da, üç cisim problemi üzerine yazdığı makaleyi düzeltirken buldu [@poincare1890]; bunun zorunlu kıldığı şekil homoklinik yumaktır.

## Homoklinik ve heteroklinik noktalar

::: definition def:stm-homoclinic-point (Homoklinik ve heteroklinik noktalar)
$p$ ve $q$, bir $f$ difeomorfizmasının hiperbolik sabit noktaları olsun. $W^u(p) \cap W^s(p)$ kümesinin $x \ne p$ olan bir noktasına $p$'nin **homoklinik nokta**sı (homoclinic point) denir. $p \ne q$ olmak üzere $W^u(p) \cap W^s(q)$ kümesinin bir noktasına $p$'den $q$'ya bir **heteroklinik nokta** (heteroclinic point) denir. Aynı adlar periyodik noktalar için $f$ yerine $f^k$ alınarak, akışların denge noktaları ve periyodik yörüngeleri için de kullanılır.
:::

Bir homoklinik noktanın yörüngesi zamanın her iki yönünde de $p$'ye yakınsar. Bir heteroklinik noktanın yörüngesi ise $p$'den ayrılır ve $q$'ya varır. Her iki türdeki yörünge de değişmezdir. Bu yüzden $x$ bir homoklinik nokta ise her $f^k(x)$ de homoklinik noktadır.

::: definition def:stm-transverse (Transversal kesişim)
$\mathbb{R}^n$'nin iki $C^1$ altmanifoldu $M$ ve $N$, teğet uzayları $\mathbb{R}^n$'yi geriyorsa, yani $T_x M + T_x N = \mathbb{R}^n$ ise, $x \in M \cap N$ noktasında transversal olarak kesişir. $W^u(p)$ ve $W^s(p)$, $x$ noktasında transversal olarak kesişiyorsa $x$ homoklinik noktası *transversaldir*. Böyle bir noktaya iki manifoldun **transversal kesişim**i (transverse intersection) denir.
:::

Düzlemde, iki eğri söz konusu olduğunda, transversallik $x$ noktasındaki teğet doğruların farklı olması, yani eğrilerin bir açıyla kesişmesi demektir. Transversal bir kesişim küçük pertürbasyonlar altında varlığını korur: kapalı fonksiyon teoremine göre, $M$ ve $N$'ye $C^1$ anlamında yakın eğriler $x$ yakınında yine kesişir. Bir teğetlik ise yok olabilir.

$\theta'' + \sin\theta = 0$ sarkacında, silindirin aynı noktası olan $(-\pi, 0)$ eyerinden $(\pi, 0)$ eyerine giden ayırıcı eğri, akışın bir homoklinik yörüngesidir. Bu yörünge boyunca $W^u$ ve $W^s$ çakışır. Bu yüzden ayırıcı eğrinin noktaları zaman-$2\pi$ dönüşümünün homoklinik noktalarıdır ama transversal değildir. Küçük bir periyodik kuvvet ayırıcı eğriyi ikiye ayırabilir ve o zaman Poincaré dönüşümünün iki manifoldu kesişir.

::: proposition prop:stm-homoclinic-accumulates (Homoklinik noktalar yığılır)
$x$, düzlemin bir $C^1$ difeomorfizması $f$'nin bir $p$ eyerinin transversal bir homoklinik noktası olsun. O zaman her $k \in \mathbb{Z}$ için $f^k(x)$ transversal bir homoklinik noktadır, bu noktalar ikişer ikişer farklıdır ve $k \to \infty$ ile $k \to -\infty$ iken $f^k(x) \to p$ olur. Özel olarak, $p$'nin her komşuluğu sonsuz çoklukta transversal homoklinik nokta içerir.
:::

::: proof
$W^s(p)$ ve $W^u(p)$ kümeleri değişmezdir, dolayısıyla $f^k(x)$ ikisinde de bulunur. $f^k(x)$ yakınında $f^k$ dönüşümü, $x$'ten geçen iki eğriyi $f^k(x)$'ten geçen iki eğriye taşır. Teğet doğrularını da iki farklı doğruyu iki farklı doğruya götüren tersinir $Df^k(x)$ matrisiyle taşır. Böylece $f^k(x)$ transversaldir. $j < k$ için $f^j(x) = f^k(x)$ olsaydı $x$ periyodik olurdu. Yörüngesi, noktaları $p$'ye yakınsayan sonlu bir küme olurdu ve $x = p$ çıkardı, oysa bir homoklinik nokta $p$ değildir. İki limit, $x \in W^s(p)$ ve $x \in W^u(p)$ olduğu için geçerlidir.
:::

Önermenin manifoldların biçimi için bir sonucu vardır. $J$, $W^u(p)$ üzerinde $x$'ten geçen kısa bir yay olsun. $f^k(J)$ görüntüleri, $W^u(p)$'nin $f^k(x)$ noktalarından geçen yaylarıdır ve bu noktalar $W^s_{\mathrm{loc}}(p)$ boyunca $p$'ye yaklaşır. Her $f^k(J)$, $W^s_{\mathrm{loc}}(p)$'yi bir açıyla keser ve kararsız yön boyunca gerilir. *Lambda lemması* bunu kesinleştirir: $f^k(J)$ yayları, yerel kararsız manifolda $C^1$ anlamında yakınsayan yaylar içerir [@palis1982]. Böylece $W^u(p)$ geri gelir ve kendi üzerinde yığılır. Ardışık iki kesişim arasında, $W^s(p)$'nin bir yanından öbür yanına ileri geri katlanarak gitgide uzayan gezintiler yapar; $W^s(p)$ de $W^u(p)$'ye göre aynısını yapar. İki eğrinin birlikte oluşturduğu şekle **homoklinik yumak** (homoclinic tangle) denir (@fig:stm-homoclinic, @fig:stm-tangle). Bölüm 9, transversal bir homoklinik nokta yakınında $f$'nin bir kuvvetinin bir at nalına, dolayısıyla yazı tura atışları kadar rastgele davranan yörüngelere sahip olduğunu gösterir.

::: figure fig:stm-homoclinic {fig=n10-stm-homoclinic width=1.0}
Zorlanmış $\theta'' + \sin\theta = 0.2 \cos t$ sarkacının, üstteki ayırıcı eğri yakınında, $t = 0$'dan $t = 2\pi$'ye Poincaré dönüşümü. Eyer, ters konum $\theta = \pi$'ye yakın olan $\theta_s \approx 3.04$ noktasındadır ve silindirin aynı noktası olarak $\theta_s - 2\pi$ noktasında yeniden görünür. Kararsız manifoldunun bir dalı (vurgulu) eyerden solda ayrılır, kararlı manifoldunun bir dalı (gri) sağdan ona varır. İkisi, $x$ (boş daire) ve ikinci bir nokta (küçük nokta) olmak üzere iki homoklinik noktada transversal olarak kesişir. Eyerin çarpanları yaklaşık $531$ ve $1/531$'dir. Bu yüzden $f(x)$ ve $f^{-1}(x)$ eyere şimdiden $0.06$'dan daha yakındır. Sonraki $f^k(x)$ noktaları ona kararlı manifold boyunca, önceki noktalar ise kararsız manifold boyunca yaklaşır.
:::

## Melnikov yöntemi

Manifoldların kesişip kesişmediği, pertürbasyonun büyüklüğüne göre birinci mertebeden karara bağlanabilir.
$$ x' = f(x) + \varepsilon \, g(x, t) $$ {#eq:stm-forced}
düzlemde bir sistem olsun. Burada $f$, $f = (\partial_y H, -\partial_x H)$ biçiminde bir Hamilton alanıdır ve $g$ fonksiyonu $t$ değişkeninde $T$ periyotludur. $\varepsilon = 0$ için sistemin hiperbolik bir $p_0$ eyerine ve $t \to \pm\infty$ iken $p_0$'a yakınsayan bir $q_0(t)$ homoklinik yörüngesine sahip olduğunu varsayalım. Küçük $\varepsilon$ için, $t = 0$'dan $t = T$'ye zaman-$T$ dönüşümü $P_\varepsilon$, kapalı fonksiyon teoremine göre $p_0$ yakınında bir $p_\varepsilon$ eyerine sahiptir. $a \wedge b = a_1 b_2 - a_2 b_1$ yazalım.

::: theorem thm:stm-melnikov (Melnikov teoremi)
**Melnikov fonksiyonu** (Melnikov function)
$$ M(t_0) = \int_{-\infty}^{\infty} f\big( q_0(t) \big) \wedge g\big( q_0(t), t + t_0 \big) \, dt $$ {#eq:stm-melnikov}
$T$ periyotludur. $M$ basit bir sıfıra sahipse, yani $M(t_0) = 0 \ne M'(t_0)$ ise, her küçük $\varepsilon \ne 0$ için $p_\varepsilon$'un $P_\varepsilon$ altındaki kararlı ve kararsız manifoldları $q_0$ döngüsü yakınında transversal olarak kesişir. $M$'nin sıfırı yoksa manifoldlar döngü yakınında kesişmez.
:::

Teoremi ispatlamıyoruz. [@guckenheimer1983, Kısım 4.5] ve Melnikov'un makalesine [@melnikov1963] bakın. Fikir şudur: iki manifold arasındaki uzaklık, $q_0(-t_0)$ yakınında $f^\perp$ normali boyunca ölçülürse $\varepsilon M(t_0) / \lVert f(q_0(0)) \rVert + O(\varepsilon^2)$ olur. $f \wedge g = \nabla H \cdot g$ olduğundan integrand, kuvvetin $H$ enerjisini değiştirme hızıdır ve integral, pertürbe edilmemiş döngü boyunca enerjinin toplam değişimidir. $M$'nin basit bir sıfırı, uzaklığın işaret değiştirdiği bir noktadır ve bu yüzden eğriler kesişir.

::: example ex:stm-duffing (Zorlanmış Duffing denklemi)
$x'' = x - x^3 + \varepsilon(\gamma \cos\omega t - \delta x')$ denklemi, $f(x, y) = (y, \, x - x^3)$, $H = \frac12 y^2 - \frac12 x^2 + \frac14 x^4$ ve $g = (0, \gamma\cos\omega t - \delta y)$ ile @eq:stm-forced biçimindedir. Eyer $0$ noktasıdır ve $q_0(t) = (\sqrt2 \operatorname{sech} t, \, -\sqrt2 \operatorname{sech} t \tanh t)$ bir homoklinik yörüngedir. Burada $f \wedge g = y(\gamma\cos\omega t - \delta y)$ olduğundan, $y_0(t) = -\sqrt2 \operatorname{sech} t \tanh t$ için
$$ M(t_0) = \gamma \int y_0(t) \cos\omega(t + t_0) \, dt - \delta \int y_0(t)^2 \, dt . $$
İkinci integral $2 \int \operatorname{sech}^2 t \tanh^2 t \, dt = \frac43$ eder. Birincide $y_0$ tek fonksiyon olduğundan kosinüsün yalnızca $-\sin\omega t \sin\omega t_0$ terimi kalır ve rezidülerle $\int \operatorname{sech} t \tanh t \sin\omega t \, dt = \pi\omega \operatorname{sech}(\pi\omega/2)$ bulunur. Böylece
$$ M(t_0) = -\frac43 \delta + \sqrt2 \, \pi \gamma \omega \operatorname{sech}\frac{\pi\omega}{2} \, \sin\omega t_0 . $$ {#eq:stm-duffing-melnikov}
Bu fonksiyonun basit sıfırları ancak ve ancak şu koşul sağlanırsa vardır:
$$ \frac{\gamma}{\delta} > \frac{4 \cosh(\pi\omega/2)}{3\sqrt2 \, \pi\omega} , $$ {#eq:stm-duffing-threshold}
bu da $\omega = 1$ için $\gamma/\delta > 0.7530$ demektir. Bu eşiğin üstünde, sönümlü ve zorlanmış Duffing osilatörü bir homoklinik yumağa sahiptir (@fig:stm-melnikov).
:::

::: figure fig:stm-melnikov {fig=n10-stm-melnikov width=0.75}
$\omega = 1$ ve $\delta = 0.25$ için zorlanmış Duffing denkleminin @eq:stm-duffing-melnikov Melnikov fonksiyonu, bir periyot boyunca. $\gamma = 0.3$ için (vurgulu), yani $\gamma = 0.188$ eşiğinin üstünde, iki basit sıfırı vardır (noktalar). $\gamma = 0.15$ için (siyah), yani eşiğin altında, hiç sıfırı yoktur. Boş daireler @alg:stm-melnikov ile hesaplanan değerlerdir.
:::

İntegral, homoklinik yörünge boyunca sayısal olarak da hesaplanabilir. $q_0$ için bir formül yoksa tek yol budur.

::: algorithm alg:stm-melnikov (Melnikov integrali)
1. girdi: $f$ alanı, $g$ kuvveti, $q_0$ homoklinik yörüngesi, bir $t_0$ fazı, bir $T_c$ kesme zamanı ve her iki yanda Simpson parçalarının sayısı $n$
2. $w(t) = f(q_0(t)) \wedge g(q_0(t), t + t_0)$ ve $h = T_c / n$ olsun
3. Simpson toplamını döndürün: $\frac h3 \big( w(-T_c) + 4 w(-T_c + h) + 2 w(-T_c + 2h) + \cdots + w(T_c) \big)$. $M$'nin sıfırları, faz ızgarasında işaret değişimleri arasında ikiye bölme yöntemiyle bulunur
:::

```go file=examples/N10/manifold/manifold.go region=melnikov
wedge := func(t float64) float64 {
    z := q(t)
    a, b := f(z), g(z, t+t0)
    return a[0]*b[1] - a[1]*b[0]
}
h := T / float64(n)
s := wedge(-T) + wedge(T)
for i := 1; i < 2*n; i++ {
    w := 2.0
    if i%2 == 1 {
        w = 4
    }
    s += w * wedge(-T+float64(i)*h)
}
return s * h / 3
```

İntegrand döngü boyunca $e^{-|t|}$ gibi azalır, çünkü $q_0(t)$ eyere, eyerin özdeğerlerinin hızıyla yakınsar. Bu yüzden $T_c = 40$ kesme hatasını ihmal edilebilir yapar. $n = 4000$ ile paket @eq:stm-duffing-melnikov ile $10^{-10}$ duyarlıkla örtüşür ve $\gamma = 0.3$ için $s = 0.6275$ olmak üzere $t_0 = \arcsin s$ ve $\pi - \arcsin s$ sıfırlarını bulur. @fig:stm-homoclinic içindeki zorlanmış sarkaç için @exr:stm-pendulum-melnikov, sıfırdan farklı her kuvvet için $M$'nin basit sıfırlarının olduğunu gösterir. Bu yüzden ayırıcı eğrisi her zaman bir yumağa ayrılır (@fig:stm-tangle).

::: figure fig:stm-tangle {fig=n10-stm-tangle width=1.0}
@fig:stm-homoclinic içindeki zorlanmış sarkacın homoklinik yumağı, silindirin bir turunda, $\theta_s - 2\pi \le \theta \le \theta_s$. Eyerin (noktalar) kararsız manifoldunun (vurgulu) ve kararlı manifoldunun (gri) daha uzun parçaları, her iki ayırıcı eğri için. Her ayırıcı eğri $40$'tan fazla kesişim gösterir. Her kesişim bir homoklinik noktadır ve ardışık kesişimler arasındaki loblar eyere yaklaştıkça gerilir ve katlanır.
:::

::: check chk:stm-homoclinic
1. Düzlemsel bir akışın bir eyerinin kararlı ve kararsız manifoldları neden transversal olarak kesişemez?
2. $u = \tanh t$ yerine koymasıyla, $\mathbb{R}$ üzerinde $\int \operatorname{sech}^2 t \tanh^2 t \, dt = \frac23$ olduğunu gösterin.
3. $\omega = 2$ için @eq:stm-duffing-threshold hangi $\gamma/\delta$ oranını gerektirir?
:::
