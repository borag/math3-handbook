---
title: "Durağan durumlar"
source: content/N9-partial-differential-equations/03-laplace-equation/01-plp-opening.md
source_hash: "6dbde0fd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Isıdan Laplace denklemine

Bir cismin $u$ sıcaklığı $u_t = k \Delta u$ ısı denklemini sağlar. Sıcaklık artık zamana bağlı değilse $u_t = 0$'dır ve dolayısıyla şu elde edilir:
$$ \Delta u = \sum_{j=1}^n \frac{\partial^2 u}{\partial x_j^2} = 0 . $$ {#eq:plp-laplace}
$U$ üzerinde $C^2$ sınıfından, $\Delta u = 0$ olan gerçek bir $u$ fonksiyonu $U$ üzerinde bir [[harmonic-function|harmonik fonksiyondur]]. Cismin içinde bir ısı kaynağı varsa durağan denklem $-\Delta u = f$'dir. Aynı denklem yüklerin elektrik potansiyeli için ve eğimi küçük olan bir zarın yüksekliği için de geçerlidir.

Durağan bir sıcaklığın sıcak bir noktası, yani içeride, yakınındaki bütün noktalardan daha sıcak olan bir nokta olabilir mi? Isı bu noktadan dışarı akar ve nokta soğurdu. O zaman durum durağan olmazdı. Bu bölüm bu akıl yürütmeyi ispatlara dönüştürür.

$U$'nun içindeki bir maksimumda her $u_{x_j x_j}$ ikinci türevi en çok $0$'dır. $\Delta u > 0$ ise yerel maksimum yoktur (@prop:hder-no-interior-max). $\Delta u = 0$ için bu akıl yürütme kıl payı yetersiz kalır: noktada bütün ikinci türevler $0$ olabilir. Açığı @sec:plp-mean-values kısmındaki ortalama değer özelliği kapatır.

## Harmonik polinomlar

Her afin fonksiyon harmoniktir. Düzlemde $(x + iy)^k$'nin gerçek ve sanal kısımları harmoniktir. $\mathbb{R}^3$'te daha fazlası vardır.

::: example ex:plp-degree-two (Uzayda derecesi $2$ olan harmonik polinomlar)
$p = a x^2 + b y^2 + c z^2 + d xy + e yz + f zx$ olsun. O zaman $\Delta p = 2(a + b + c)$'dir. Demek ki $p$, ancak ve ancak $a + b + c = 0$ ise harmoniktir. Bu polinomların uzayının boyutu $6 - 1 = 5$'tir ve bir tabanı şudur:
$$ x^2 - y^2 , \quad 2z^2 - x^2 - y^2 , \quad xy , \quad yz , \quad zx . $$
Örneğin $x^2 + y^2 + z^2$ harmonik değildir: Laplasyeni $6$'dır.
:::

$p(tx) = t^k p(x)$ ise $p$ polinomu $k$. dereceden homojendir. Böyle bir polinomu birim küre üzerindeki değerleri belirler. @fig:plp-polynomials, üç harmonik polinomun küre üzerinde nerede sıfır olduğunu gösteriyor. Bu polinomlar her küre üzerinde iki işareti de alır ve küre üzerindeki ortalama $0$'dır. Bu, ortalama değer özelliğinin ilk durumudur.

::: figure fig:plp-polynomials {fig=n9-plp-polynomials width=0.95}
Üç harmonik polinomun birim küre üzerindeki sıfır kümeleri. (a) $x^2 - y^2$: kutuplardan geçen iki büyük çember. (b) $2z^2 - x^2 - y^2$: iki enlem çemberi. (c) $xyz$: üç büyük çember. Kürenin arkasındaki çizgiler kesiklidir.
:::

## Radyal harmonik fonksiyonlar

Hangi harmonik fonksiyonlar yalnızca orijine uzaklığa bağlıdır? $r = |x|$ ve $\varphi$, $C^2$ sınıfından olmak üzere $u(x) = \varphi(r)$ olsun. $r^2 = \sum x_j^2$ eşitliğinden $\partial r/\partial x_j = x_j/r$ elde ederiz ve zincir kuralını iki kez uygulamak şunu verir:
$$ \Delta u = \varphi''(r) + \frac{n - 1}{r} \, \varphi'(r) , \qquad r > 0 . $$ {#eq:plp-radial-laplacian}

::: proposition prop:plp-radial (Radyal harmonik fonksiyonlar) {lean="none: Mathlib has no Laplacian of a radial function in R^n in terms of r"}
$0 \le a < b \le \infty$ olsun ve $\varphi$, $(a, b)$ üzerinde $C^2$ sınıfından olsun. $u(x) = \varphi(|x|)$ fonksiyonu $a < |x| < b$ kabuğu üzerinde ancak ve ancak şu koşulu sağlayan $A$ ve $B$ sabitleri varsa harmoniktir:
$$ \varphi(r) = A \log r + B \ \ (n = 2) , \qquad \varphi(r) = A r^{2 - n} + B \ \ (n \ge 3) . $$ {#eq:plp-radial}
:::

@eq:plp-radial-laplacian gereğince iddia, $\varphi'$ için $1$. mertebeden bir adi denklem hakkındadır. @exr:plp-radial ispatı ister. $\mathbb{R}^3$'te $1/|x|$ fonksiyonu bir nokta yükün potansiyelidir. Orijinin yakınında da harmonik olan bir radyal fonksiyon için $A = 0$'dır, çünkü fonksiyon orada sınırlıdır. Demek ki bu fonksiyon sabittir.

## Hareketler

Laplace operatörü, dik eksenlerin nasıl seçildiğini görmez. Ortalamalar için doğal kümelerin küreler olmasının nedeni budur.

::: proposition prop:plp-rotation (Katı hareketler ve ölçekleme altında değişmezlik) {lean="none: this library has it only for a function on the whole space, not on an open set"}
$R$ ortogonal bir $n \times n$ matris, $b \in \mathbb{R}^n$, $\lambda > 0$ ve $u$, $U$ üzerinde $C^2$ sınıfından olsun. $\lambda R x + b \in U$ olan $x$'lerin açık kümesi üzerinde $v(x) = u(\lambda R x + b)$ alın. O zaman şu geçerlidir:
$$ \Delta v(x) = \lambda^2 (\Delta u)(\lambda R x + b) . $$ {#eq:plp-rotation}
Özel olarak, $u$ harmonikse $v$ de harmoniktir.
:::

::: proof
$H$, $u$'nun $\lambda R x + b$ noktasındaki ikinci türevlerinin matrisi olsun. İki kez kullanılan zincir kuralı (@thm:chain-rule-rn) gereğince $v$'nin $x$'teki ikinci türevlerinin matrisi $\lambda^2 R^{\mathsf T} H R$'dir. Bunun izi $\Delta v(x)$'tir. $R^{\mathsf T} H R$'nin izi, $H R R^{\mathsf T} = H$'nin izidir; bu da $(\Delta u)(\lambda R x + b)$'dir.
:::

Demek ki bir noktayı orijine taşıyabilir ve bir yönü döndürerek birinci eksene getirebiliriz. Bazı doğrusal değişken değiştirmelere izin yoktur. $u = x^2 - y^2$ için $u(2x, y) = 4x^2 - y^2$ fonksiyonunun Laplasyeni $6$'dır.

::: check chk:plp-opening
1. Hangi $c$'ler için $x^2 + cxy - y^2 + z$, $\mathbb{R}^3$'te harmoniktir?
2. $\mathbb{R}^3$'te $1 < |x| < 2$ için harmonik olan, $|x| = 1$ için $1$ ve $|x| = 2$ için $0$ olan, $|x|$'e bağlı fonksiyonu bulun. $|x| = \frac32$ için değeri kaçtır?
3. $u$, $\mathbb{R}^n$ üzerinde harmonik olsun. $x \mapsto u(-x)$ harmonik midir? $x \mapsto u(x)^2$ harmonik midir?
:::
