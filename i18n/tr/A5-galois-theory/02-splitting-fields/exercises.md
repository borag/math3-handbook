---
title: Alıştırmalar
source: content/A5-galois-theory/02-splitting-fields/exercises.md
source_hash: "bd574225"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:splf-x2-x-1 {level=1}
$x^2 + x + 1$ polinomunun $\mathbb{Q}$ üzerindeki ve $\mathbb{F}_2$ üzerindeki parçalanma cismini ve her durumda derecesini bulun. $\mathbb{F}_3$ üzerinde $x^2 + x + 1 = (x - 1)^2$ olduğunu gösterin. Böylece parçalanma cismi $\mathbb{F}_3$ olur ve iki kök çakışır.
:::

::: exercise exr:splf-two-quadratics {level=1}
$(x^2 - 2)(x^2 - 3)$ polinomunun parçalanma cisminin $\mathbb{Q}$ üzerindeki derecesini ve $(x^2 - 2)(x^2 - 8)$ polinomunun parçalanma cisminin derecesini bulun. Aradaki farkı açıklayın.
:::

::: exercise exr:splf-sum-squares {level=1}
$x^2 + y^2 + z^2$ ve $x^2y^2 + x^2z^2 + y^2z^2$ ifadelerini, @alg:splf-symmetric-reduce algoritmasını kullanarak $e_1$, $e_2$ ve $e_3$ cinsinden polinomlar olarak yazın. Birincisini kullanarak $x^3 - 4x^2 + x + 6$ polinomunun köklerinin karelerinin toplamını hesaplayın ve sonucu $-1, 2, 3$ kökleriyle kontrol edin.
:::

::: exercise exr:splf-aut-quadratic {level=1}
$d \in \mathbb{Q}$ bir kare olmasın. $\operatorname{Aut}(\mathbb{Q}(\sqrt d)/\mathbb{Q})$ grubunun iki elemanı olduğunu gösterin ve bu elemanları yazın. Ayrıca $\operatorname{Aut}(\mathbb{F}_4/\mathbb{F}_2)$ grubunun iki elemanı olduğunu ve birim dönüşüm olmayanın $\beta \mapsto \beta^2$ olduğunu gösterin.
:::

::: exercise exr:splf-x4-minus-2 {level=2}
$\delta = \sqrt[4]{2}$ ve $L = \mathbb{Q}(\delta, i)$ olsun. $L$, $x^4 - 2$ polinomunun parçalanma cismidir (@ex:splf-six).

1. $[L : \mathbb{Q}] = 8$ olduğunu gösterin.
2. $\operatorname{Aut}(L/\mathbb{Q})$ grubunun 8 elemanı olduğunu ve her elemanın $(\sigma(\delta), \sigma(i))$ ikilisiyle belirlendiğini gösterin. Burada $\sigma(\delta) \in \{\pm\delta, \pm i\delta\}$ ve $\sigma(i) = \pm i$ olur.
3. Otomorfizmaların @fig:splf-x4-minus-2-roots içindeki kare üzerinde onun sekiz simetrisi olarak etki ettiğini ve grubun dihedral grup $D_4$ olduğunu gösterin (A3, @def:grp-dihedral).
:::

::: exercise exr:splf-x6-minus-1 {level=2}
$x^6 - 1$ polinomunun $\mathbb{Q}$ üzerindeki parçalanma cisminin, $\omega = e^{2\pi i/3}$ olmak üzere $\mathbb{Q}(\omega)$ olduğunu ve derecesinin 2 olduğunu gösterin. (İpucu: $x^6 - 1$ polinomunu dört indirgenemez çarpana ayırın.) $x^6 + 3$ polinomunun parçalanma cismi nedir?
:::

::: exercise exr:splf-aut-fourth-root {level=2}
Derece 4 olduğu hâlde $\operatorname{Aut}(\mathbb{Q}(\sqrt[4]{2})/\mathbb{Q})$ grubunun mertebesinin 2 olduğunu gösterin. Bu grup hangi ara cismi sabit bırakır?
:::

::: exercise exr:splf-f2-cubic {level=2}
$\beta$, $\mathbb{F}_2$ üzerinde $x^3 + x + 1$ polinomunun bir kökü ve $L = \mathbb{F}_2(\beta)$ olsun.

1. $L$ cisminin 8 elemanı olduğunu ve $L$'nin $x^3 + x + 1$ polinomunun parçalanma cismi olduğunu gösterin.
2. $\phi(\gamma) = \gamma^2$ dönüşümünün $L$'nin bir $\mathbb{F}_2$-otomorfizması olduğunu ve $\operatorname{Aut}(L/\mathbb{F}_2)$ grubunun $\phi$ ile üretilen, mertebesi 3 olan bir devirli grup olduğunu gösterin.
:::

::: exercise exr:splf-newton-cubes {level=2}
$n \geq 4$ değişkenli $p_3 = \sum x_i^3$ ve $p_4 = \sum x_i^4$ ifadelerini, Newton özdeşliklerini kullanarak $e_k$ cinsinden polinomlar olarak yazın. $n = 3$ olduğunda $p_3$ için bulduğunuz cevabın @ex:splf-sum-cubes ile uyuştuğunu kontrol edin. `symmetric` paketindeki `TestNewtonSymbolic` testi $p_4$'ü kontrol eder.
:::

::: exercise exr:splf-resultant-sextic {level=2 compute=true}
$h(y) = \operatorname{Res}_x\bigl(x^2 - 2, (y - x)^3 - 3\bigr)$ ifadesini hesaplamak için `examples/A5/symmetric` paketindeki `ResultantY` fonksiyonunu kullanın. Bir `Bivariate` olarak $(y - x)^3 - 3$ polinomunun $x^0, \dots, x^3$ katsayıları $y^3 - 3$, $-3y^2$, $3y$ ve $-1$'dir. Şunu kontrol edin:
$$ h(y) = y^6 - 6y^4 - 6y^3 + 12y^2 - 36y + 1 , $$
ayrıca $\sqrt 2 + \sqrt[3]{3}$ sayısının $h$'nin bir kökü olduğunu ve $h$'nin @exr:fext-sqrt2-cbrt3-minpoly alıştırmasında bulunan minimal polinom olduğunu da kontrol edin. $h$ neden indirgenemezdir? (İpucu: @ex:fext-sqrt2-cbrt3.)
:::

::: exercise exr:splf-lean-algebraic {level=2 lean=true}
Mathlib'de `Algebra.IsAlgebraic K L`, $L$'nin her elemanının $K$ üzerinde cebirsel olduğunu söyler. `FiniteDimensional K L` ise $L/K$ genişlemesinin sonlu olduğunu söyler. Sonlu bir genişlemenin cebirsel olduğunu söyleyen teorem (@thm:fext-finite-algebraic) `Algebra.IsAlgebraic.of_finite` teoremidir. İspatı tamamlayın.

```lean
example (K L : Type*) [Field K] [Field L] [Algebra K L] [FiniteDimensional K L] :
    Algebra.IsAlgebraic K L := by
  sorry
```

Bu, bir parçalanma cismi için bu bölümün hangi sonucunu verir?
:::

::: lean exr:splf-lean-algebraic
:::

::: exercise exr:splf-extension-count {level=3}
$L/K$ sonlu bir genişleme ve $M/K$ herhangi bir genişleme olsun. $K$'yi sabit bırakan en çok $[L : K]$ tane $L \to M$ homomorfizması olduğunu gösterin. (İpucu: $L = K(\gamma_1, \dots, \gamma_r)$ yazın ve @thm:splf-extension içindeki ikinci iddiayı her seferinde bir üreteç için, kule yasasıyla birlikte kullanın.)
:::

::: exercise exr:splf-uniqueness-tower {level=3}
$L$, $f$ polinomunun $K$ üzerindeki bir parçalanma cismi olsun ve $E$, $K \subseteq E \subseteq L$ olan bir cisim olsun.

1. $L$'nin $f$ polinomunun $E$ üzerindeki bir parçalanma cismi olduğunu gösterin.
2. $\sigma \colon E \to L$, $K$'yi sabit bırakan bir homomorfizma olsun. $\sigma$'nın $L$'nin bir otomorfizmasına genişlediğini gösterin. (İpucu: $L$, $f = f^\sigma$ polinomunun $\sigma(E)$ üzerinde de bir parçalanma cismidir.)
3. $\sqrt[3]{2} \mapsto \omega\sqrt[3]{2}$ ile verilen $\mathbb{Q}(\sqrt[3]{2}) \to \mathbb{Q}(\sqrt[3]{2}, \omega)$ gömmesinin bir otomorfizmaya tam olarak iki yolla genişlediğini sonuç olarak çıkarın.
:::

::: exercise exr:splf-symmetric-induction {level=3}
@thm:splf-symmetric-fundamental içindeki varlık kısmı için, değişken sayısı $n$ üzerinden ve sonra toplam derece üzerinden tümevarımla ikinci bir ispat verin. $p$, $n$ değişkenli simetrik bir polinom olsun ve $\bar p = p(x_1, \dots, x_{n-1}, 0)$ olsun.

1. $\bar p$ polinomunun simetrik olduğunu gösterin ve tümevarımla $\bar p = \bar q(\bar e_1, \dots, \bar e_{n-1})$ yazın. Burada $\bar e_k$, $e_k$ polinomunda $x_n = 0$ alınmış hâlidir.
2. $p - \bar q(e_1, \dots, e_{n-1})$ polinomunun simetrik olduğunu ve $x_n$ ile, dolayısıyla $e_n = x_1 \cdots x_n$ ile bölünebildiğini gösterin.
3. İspatı toplam derece üzerinden tümevarımla bitirin.
:::

::: exercise exr:splf-degree-divides {level=3}
$n$ dereceli bir polinomun parçalanma cisminin derecesinin yalnızca en çok $n!$ olduğunu değil, $n!$'i böldüğünü de gösterin. (İpucu: bütün cisimler için aynı anda $n$ üzerinden tümevarım yapın. $f$ indirgenemezse bir kök ekleyin. $\deg g = k$ olmak üzere $f = gh$ ise $k!\,(n - k)!$ sayısının $n!$'i böldüğünü kullanın.)
:::

::: exercise exr:splf-sylvester {level=3}
$f$ ve $g$, dereceleri $m$ ve $n$ olan monik polinomlar olsun ve kökleri $\alpha_1, \dots, \alpha_m$ ile $\beta_1, \dots, \beta_n$ olsun. $\alpha_i$ ve $\beta_j$ değerlerini değişken olarak ele alın. Böylece $f$ ve $g$ polinomlarının katsayıları, köklerin temel simetrik polinomlarının $\pm$ işaretli hâlleri olur.

1. Bir $i$ ve $j$ için $\alpha_i = \beta_j$ olduğunda $\det S(f, g) = 0$ olduğunu gösterin. (İpucu: $f$ ve $g$ polinomlarının ortak çarpanı $x - \gamma$ ise $(g/(x - \gamma))f - (f/(x - \gamma))g = 0$ eşitliği $S$ matrisinin satırları arasında doğrusal bir bağımlılık verir.)
2. $\det S(f, g)$ ifadesinin $\prod_{i, j}(\alpha_i - \beta_j)$ ile bölünebildiğini sonuç olarak çıkarın.
3. İkisinin de $\alpha_i$ ve $\beta_j$ değişkenlerinde toplam derecesinin $mn$ olduğunu ve her $\alpha_i = 0$ iken ikisinin de $(-1)^{mn}(\beta_1 \cdots \beta_n)^m$ olduğunu gösterin. $\operatorname{Res}(f, g) = \det S(f, g)$ sonucuna varın.
:::

::: exercise exr:splf-lagrange {level=4 source=lagrange1771}
Lagrange, kökler permüte edildiğinde az sayıda değer alan ifadeleri inceledi. $\alpha_1, \alpha_2, \alpha_3$, $x^3 + px + q$ polinomunun kökleri olsun. Böylece $e_1 = 0$, $e_2 = p$ ve $e_3 = -q$ olur. Şunları tanımlayın:
$$ t = \alpha_1 + \omega\alpha_2 + \omega^2\alpha_3, \qquad t' = \alpha_1 + \omega^2\alpha_2 + \omega\alpha_3 . $$

1. Köklerin altı permütasyonunun $t^3$ ifadesini $t^3$'e ya da $t'^3$'e gönderdiğini gösterin.
2. $tt' = e_1^2 - 3e_2 = -3p$ ve $t^3 + t'^3 = 2e_1^3 - 9e_1e_2 + 27e_3 = -27q$ olduğunu gösterin.
3. $t^3$ ve $t'^3$ sayılarının $z^2 + 27qz - 27p^3$ polinomunun kökleri olduğunu ve $\alpha_1 = (t + t')/3$ olduğunu sonuç olarak çıkarın. Bu, simetrik fonksiyonlarla bulunan Cardano formülüdür.
:::

::: exercise exr:splf-newton-arithmetica {level=4 source=newton1707}
Newton, @prop:splf-newton-identities içindeki özdeşlikleri Arithmetica Universalis adlı eserinde, köklerin kuvvet toplamları için bir kural olarak ispatsız yazdı.

1. $m \geq n$ olsun. $x_i^n - e_1x_i^{n-1} + \dots + (-1)^ne_n = 0$ denklemini $x_i^{m-n}$ ile çarpın ve $i$ üzerinden toplayın. Bunun $p_m$ için olan özdeşliği verdiğini gösterin.
2. $m < n$ olsun ve $P$, $p_m$ için olan özdeşliğin sol tarafı olsun. Bu, $n$ değişkenli ve derecesi $m$ olan simetrik bir polinomdur. $x_{m+1} = \dots = x_n = 0$ alındığında $P$ polinomunun $m$ değişkenli özdeşliğin sol tarafına dönüştüğünü ve bu yüzden 1. madde gereğince 0 olduğunu gösterin.
3. $x_{m+1} = \dots = x_n = 0$ alındığında sıfır olan, derecesi $m < n$ olan simetrik bir polinomun sıfır olduğunu gösterin. Bu, özdeşliklerin türev kullanılmadan bir ispatını tamamlar.
4. Kuralı kullanarak $x^3 - 6x^2 + 11x - 6$ polinomunun kökleri için $p_5$ ve $p_6$ değerlerini bulun ve sonucu $1, 2, 3$ kökleriyle kontrol edin.
:::
