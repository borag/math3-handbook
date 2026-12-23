---
title: "Alıştırmalar"
source: content/N11-elliptic-equations/01-sobolev-spaces/exercises.md
source_hash: "085b22b9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Başka bir şey söylenmedikçe $U$, $\mathbb{R}^n$'nin boş olmayan açık bir alt kümesidir ve $1 \le p < \infty$'dur.

::: exercise exr:esb-positive-part {level=1}
$\mathbb{R}$ üzerinde $\max(x, 0)$'ın zayıf türevini tanımdan bulun. $\mathbf{1}_{(0, \infty)}$ basamak fonksiyonunun zayıf türevi olmadığını gösterin.
:::

::: exercise exr:esb-power-line {level=1}
$|x|^a$ hangi $a$ gerçek sayıları için $H^1(-1, 1)$'dedir?
:::

::: exercise exr:esb-hat {level=1}
$h > 0$ ile $\mathbb{R}$ üzerinde $u(x) = \max(1 - \frac{|x|}{h}, 0)$ olsun. $\int u^2 \, dx$ ve $\int u'^2 \, dx$'i hesaplayın. $h \to 0$ iken $H^1$ normunun iki parçasına ne olur?
:::

::: exercise exr:esb-direction {level=1}
$n \ge 2$ ve $B_1$ üzerinde $v(x) = \frac{x}{|x|}$ olsun. $|\nabla v|^2$ bütün $(\partial_i v_j)^2$'lerin toplamı olmak üzere, $x \ne 0$ için $|\nabla v|^2 = \frac{n - 1}{|x|^2}$ olduğunu gösterin. $v$'nin bileşenlerinin ancak ve ancak $p < n$ ise $W^{1,p}(B_1)$'de olduğunu gösterin.
:::

::: exercise exr:esb-constant {level=2}
@prop:esb-constant önermesinin ispatını tamamlayın. $U$ bağlantılıysa, her $B \Subset U$ yuvarı üzerinde hemen her yerde sabit olan bir fonksiyonun $U$ üzerinde hemen her yerde sabit olduğunu gösterin.
:::

::: exercise exr:esb-product {level=2}
1. $u \in H^1(\mathbb{R})$ için $\lVert u \rVert_{L^\infty(\mathbb{R})} \le \lVert u \rVert_{H^1(\mathbb{R})}$ olduğunu ispatlayın. $H^1(\mathbb{R})$'nin iki fonksiyonunun çarpımının $H^1(\mathbb{R})$'de olduğu sonucunu çıkarın.
2. Düzlem için, $\eta$, $\bar B_{1/2}$ için desteği $B_1$'de olan bir kesme fonksiyonu olmak üzere $u = \eta \, \big( \log \frac{e}{|x|} \big)^{1/3}$ olsun. $u \in H^1(\mathbb{R}^2)$ ve $u^2 \notin H^1(\mathbb{R}^2)$ olduğunu gösterin.
:::

::: exercise exr:esb-interval {level=2}
Sınırlı bir aralık üzerinde $u \in W^{1,p}(a, b)$ olsun. $u$'nun $[a, b]$ üzerinde sürekli bir $\tilde u$ fonksiyonuyla hemen her yerde aynı olduğunu, $\tilde u$'nun mutlak sürekli olduğunu ve $|\tilde u(x) - \tilde u(y)| \le |x - y|^{1 - 1/p} \, \lVert u' \rVert_{L^p(a, b)}$ olduğunu gösterin. Tersine, $w$, $w' \in L^p(a, b)$ ile $[a, b]$ üzerinde mutlak sürekli olsun. $w \in W^{1,p}(a, b)$ olduğunu gösterin.
:::

::: exercise exr:esb-indicator {level=2}
$\mathbf{1}_{B_1}$'in $W^{1,1}(B_2)$'de olmadığını gösterin. $U = B_2 \setminus \partial B_1$ için $W^{1,p}(U)$'da mıdır?
:::

::: exercise exr:esb-one {level=2}
$U$ sınırlı olsun. $1$ sabit fonksiyonunun $W_0^{1,p}(U)$'da olmadığını gösterin. Onu $0$ ile genişletin.
:::

::: exercise exr:esb-lines {level=3}
$u \in L^p(U)$ olsun. $u \in W^{1,p}(U)$ olmasının, ancak ve ancak $u$, iki özelliği olan bir $\tilde u$ fonksiyonuyla hemen her yerde aynıysa geçerli olduğunu gösterin. $\tilde u$, her bir eksene paralel hemen her doğru üzerinde, $U$'daki her kompakt aralıkta mutlak süreklidir ve klasik kısmi türevleri $L^p(U)$'dadır. $\lVert u_{j+1} - u_j \rVert_{W^{1,p}(U)} \le 2^{-j}$ olan pürüzsüz $u_j$'ler kullanın.
:::

::: exercise exr:esb-max {level=3}
1. $u, v \in W^{1,p}(U)$ olsun. $\max(u, v)$ ve $\min(u, v)$'nin $W^{1,p}(U)$'da olduğunu gösterin ve gradyanlarını bulun.
2. $U$ bir Lipschitz bölgesi olsun. $T(u_+) = (Tu)_+$ olduğunu gösterin. $(u - v)_+ \in W_0^{1,p}(U)$ olmasının, ancak ve ancak $\partial U$ üzerinde hemen her yerde $Tu \le Tv$ ise geçerli olduğu sonucunu çıkarın.
:::

::: exercise exr:esb-second-reflection {level=3}
$\mathbb{R}^n_+ = \{ x_n > 0 \}$ olsun. $\mathbb{R}^n_+$ üzerindeki bir $u$ fonksiyonu için $\mathbb{R}^n_+$ üzerinde $Eu = u$ olsun ve şöyle tanımlayalım:
$$ Eu(x', x_n) = 3 \, u(x', -x_n) - 2 \, u(x', -2x_n) \qquad \text{şunlar için: } x_n < 0 . $$
$E$'nin $W^{2,p}(\mathbb{R}^n_+)$'dan $W^{2,p}(\mathbb{R}^n)$'ye giden sınırlı bir dönüşüm olduğunu gösterin. $Eu(x', x_n) = u(x', -x_n)$ neden işe yaramaz?
:::

::: exercise exr:esb-point-capacity {level=3}
$n \ge 2$ ve $0 \in U$ olsun. $U$ üzerindeki, $0$ noktasının yakınında $0$ olan test fonksiyonlarının $H_0^1(U)$'da yoğun olduğunu, dolayısıyla $H_0^1(U \setminus \{0\}) = H_0^1(U)$ olduğunu gösterin. $f(x) = \log \log \frac{e}{|x|}$ ile $\min \big( (f - k)_+, 1 \big)$ fonksiyonlarını kullanın. $n = 1$ için ne olur?
:::

::: exercise exr:esb-half-cutoff {level=3}
$\chi$, $[0, \infty)$ üzerinde $C^1$ sınıfından gerçek değerli bir fonksiyon olsun; $\chi(0) = 1$ olsun ve $A = \int_0^\infty \chi^2 \, ds$ ile $B = \int_0^\infty \chi'^2 \, ds$ sonlu olsun. @prop:esb-half-trace önermesinin 2. maddesinde $\hat u(\xi, t) = \hat g(\xi) \, \chi(t \, m(\xi))$ alın.

1. $\lVert u \rVert_{H^1(\mathbb{R}^n_+)}^2 \le (4\pi^2 A + B) \, \lVert g \rVert_{H^{1/2}(\mathbb{R}^{n-1})}^2$ olduğunu gösterin. $\hat g$'nin sınırlı ve kompakt destekli olduğunu varsayın.
2. Her $\chi$ için $4\pi^2 A + B \ge 2\pi$ olduğunu gösterin ve eşitliği sağlayan bir $\chi$ bulun.
:::

::: exercise exr:esb-gagliardo {level=4 source=gagliardo1957}
Burada $\mathbb{R}^2_+$, $\{ (x, t) : t > 0 \}$ yarı düzlemidir.

1. $1 < p < \infty$, $u \in C_c^\infty(\mathbb{R}^2)$ ve $g(x) = u(x, 0)$ olsun. Yalnızca $p$'ye bağlı bir $C$ sabitiyle şunu ispatlayın:
$$ \int_{\mathbb{R}} \int_{\mathbb{R}} \frac{|g(x) - g(y)|^p}{|x - y|^p} \, dx \, dy \le C \int_{\mathbb{R}^2_+} |\nabla u|^p \, dx \, dt . $$
$(x, 0)$'dan yukarı $(x, h)$'ye, sonra $(x + h, h)$'ye ve aşağı $(x + h, 0)$'a gidin.
2. Her $g \in L^1(\mathbb{R})$'nin $W^{1,1}(\mathbb{R}^2_+)$'daki bir fonksiyonun izi olduğunu gösterin. $g_j \in C_c^\infty(\mathbb{R})$ ile $g = \sum_j g_j$ yazın ve küçük $h_j$'lerle $g_j(x) \, (1 - t/h_j)_+$ fonksiyonlarını kullanın.

Gagliardo iki olguyu da bütün boyutlarda ispatlar. 1\. maddenin karşıtını da ispatlar: $L^p$'de olan ve çift katlı integrali sonlu olan bir fonksiyon bir izdir.
:::

::: exercise exr:esb-h-equals-w {level=4 source=meyersserrin1964}
$u \in W^{k,p}(U)$ olsun ve $v$, @thm:esb-meyers-serrin teoreminin ispatındaki pürüzsüz fonksiyon olsun.

1. $v - u \in W_0^{k,p}(U)$ olduğunu gösterin.
2. $u$ ayrıca $U$'da sürekli olsun. $v$'nin, $x \to \partial U$ iken ve $U$ sınırsızsa $|x| \to \infty$ iken $|v(x) - u(x)| \to 0$ olacak biçimde seçilebileceğini gösterin.
3. Sınırlı $U$ için şu sonucu çıkarın: $u \in W^{1,p}(U)$, $\bar U$ üzerinde sürekliyse, $U$'da pürüzsüz, $\bar U$ üzerinde sürekli ve $\partial U$ üzerinde $u$'ya eşit olan bir $v \in W^{1,p}(U)$ vardır.
:::

::: exercise exr:esb-compute-powers {level=2 compute=true}
$a = 0.4$, $0.5$, $0.6$ ve $\varepsilon = 10^{-2}$, $10^{-4}$, $10^{-6}$ için $|x|^{-a}$'nın $\mathbb{R}^3$'ün birim yuvarında $B_\varepsilon$'un dışındaki enerjisini hesaplayın. Her durumda nasıl büyür? $a = 0.4$ için, enerjinin $\%1$'i eksik olabilirse $\varepsilon$ ne kadar küçük olmalıdır?
:::

::: exercise exr:esb-lean-abs {level=2 lean=true}
Lean'de Mathlib ile, `φ : ℝ → ℝ`'nin sürekli bir türevi olsun; `φ (-1) = 0` ve `φ 1 = 0` olsun. `|x| * deriv φ x`'in `(-1, 1)` üzerindeki integralinin, `SignType.sign x * φ x`'in integralinin eksi işaretlisi olduğunu ispatlayın. Aralığı `0`'da bölün ve `intervalIntegral.integral_mul_deriv_eq_deriv_mul`'u kullanın.
:::

## Konuşalım

- Bir arkadaşınıza, hemen her yerde türevlenebilir bir fonksiyonun neden yine de bir sıçramayı gizleyebileceğini açıklayın.
- Bir iz, $L^p$'de bir gradyan gerektirir. $L^2$'deki her fonksiyon için sınır değerleri isteyen birine ne derdiniz?
- Bu bölümün her teoremi için sınırın hangi özelliğine ihtiyacınız vardır? Hangi teoremler hiçbirini gerektirmez?
- Proje: bir lastik tabakadan bir disk kesin ve kenarını bir köşe biçimine ve dik bir basamak biçimine çekin. Tabaka nerede yırtılır ve enerji ne söyler?
