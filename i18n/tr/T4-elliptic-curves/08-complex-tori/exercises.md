---
title: Alıştırmalar
source: content/T4-elliptic-curves/08-complex-tori/exercises.md
source_hash: "80ffb9e4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ctor-square-two-torsion {level=1}
$\mathbb{C}/(\mathbb{Z} + \mathbb{Z}i)$ simidi üzerinde mertebesi 2'yi bölen dört noktayı sıralayın. Bunlardan hangileri $z \mapsto iz$ dönüşümü altında sabittir?
:::

::: exercise exr:ctor-j-1728 {level=1}
$y^2 = x^3 - x$ eğrisinin $j$ değerini $c_4$ ve $c_6$ üzerinden bulun. Sonra $i\Lambda = \Lambda$ eşitliğinden ve @eq:ell-scaling ile $g_3(\mathbb{Z} + \mathbb{Z}i) = 0$ olduğunu gösterin ve kare kafesin $j$ değerini bulun.
:::

::: exercise exr:ctor-order-four {level=1}
$\mathbb{C}$ üzerinde bir eliptik eğrinin mertebesi tam olarak 4 olan kaç noktası vardır? $y^2 = x^3 - x$ için bunlardan kaçı $E(\mathbb{R})$ içinde yer alır?
:::

::: exercise exr:ctor-rhombic-example {level=1}
$\Lambda = \mathbb{Z} + \mathbb{Z}(\tfrac12 + i)$ olsun. $\Lambda \cap \mathbb{R}$ ve $\Lambda \cap i\mathbb{R}$ kümelerini bulun. $\Lambda$ dikdörtgensel midir, eşkenar dörtgensel midir? Bu kafesin eğrisi için $\Delta$'nın işareti nedir?
:::

::: exercise exr:ctor-lean-1728 {level=1 lean=true}
Lean'de, $g_2 \neq 0$ ve $g_3 = 0$ olan bir kafes için $j = 1728g_2^3/(g_2^3 - 27g_3^2) = 1728$ olduğunu gösterin. Bunu $g_2 \neq 0$ olan bir karmaşık sayı için ifade edin ve `norm_num` ile ispatlayın.
:::

::: exercise exr:ctor-square-lattice {level=2}
$Y^2 = 4X^3 - 4X$ eğrisinin kafesinin, $\varpi^4 = g_2(\mathbb{Z} + \mathbb{Z}i)/4$ olmak üzere $\varpi(\mathbb{Z} + \mathbb{Z}i)$ olduğunu gösterin. $g_2(\mathbb{Z} + \mathbb{Z}i) \approx 189.0727$ değerini kullanarak $\varpi$'yi dört ondalık basamağa kadar bulun.
:::

::: exercise exr:ctor-agm-x3-x {level=2}
$y^2 = x^3 - x$ eğrisinin gerçek periyodunu @alg:ctor-periods ile, aritmetik-geometrik ortalamanın üç adımını elle yaparak hesaplayın. Her adımdan sonra kaç basamak doğrudur?
:::

::: exercise exr:ctor-three-torsion-grid {level=2}
$\Lambda = \mathbb{Z} + \mathbb{Z}i$ için $\tfrac13\Lambda/\Lambda$ kümesini 3'e 3'lük bir ızgara olarak çizin. Mertebesi 3 olan 8 noktasını mertebesi 3 olan alt gruplara ayırın. Bunlardan kaç tane vardır? Dikdörtgensel kafesli gerçek bir eğri için bu noktalardan kaçı gerçektir?
:::

::: exercise exr:ctor-x3-minus-2 {level=2}
$y^2 = x^3 - 2$ için $\Delta$'nın işaretini, $E(\mathbb{R})$'nin parça sayısını ve kafesin türünü bulun. Hangi $z$ mertebesi 2 olan gerçek noktayı verir ve bu nokta nedir?
:::

::: exercise exr:ctor-r2 {level=2}
$y^2 = x^3 - x$ için @prop:ctor-multiplication-n içindeki $R_2$'yi bulun ve derecesinin 4 olduğunu kontrol edin. Hangi $P$ noktaları için $2P = (0, 0)$ olur?
:::

::: exercise exr:ctor-37a-compute {level=2 compute=true}
`examples/T4/torus` paketini kullanarak $y^2 + y = x^3 - x$ eğrisinin $\omega_1$, $\omega_2$ ve $\Omega_E$ değerlerini 20 basamağa kadar hesaplayın. $e_1 = \wp(\omega_1/2)$ değerinin $4x^3 - 4x + 1$ polinomunun bir kökü olduğunu kontrol edin ve bu kübik polinomun neden ortaya çıktığını söyleyin.
:::

::: exercise exr:ctor-torsion-galois {level=3}
@thm:ctor-torsion içindeki grup yapısını ayrıntılı yazın. $(a, b) \mapsto aP_1 + bP_2$ dönüşümünün bir izomorfizma olduğunu ve bir $\psi(z)$ noktasının mertebesinin ancak ve ancak $\gcd(a, b, n) = 1$ olmak üzere $z = (a\omega_1 + b\omega_2)/n$ ise tam olarak $n$ olduğunu gösterin. Bu noktaları $n = p$ asal ve $n = p^2$ için sayın.
:::

::: exercise exr:ctor-automorphisms {level=3}
@thm:ctor-maps kullanarak, $\mathbb{C}/\Lambda$ üzerinde 0'ı sabit bırakan holomorf birebir örten dönüşümlerin $|\alpha| = 1$ ve $\alpha\Lambda = \Lambda$ olmak üzere $z \mapsto \alpha z$ dönüşümleri olduğunu gösterin. Bunların mertebesi 2, 4 ya da 6 olan bir devirli grup oluşturduğunu gösterin ve hangi kafeslerin 4 ve 6 verdiğini söyleyin.
:::

::: exercise exr:ctor-j-short-form {level=3}
@thm:ctor-j-agree içindeki $j(\Lambda) = j(E)$ eşitliğinin ikinci bir ispatını verin. $E$ eğrisini izin verilebilir bir değişken dönüşümüyle kısa bir Weierstrass denklemine taşıyın, $j$'nin değişmediğini kullanın ve $y^2 = x^3 + ax + b$ denklemini kafes biçimiyle karşılaştırın.
:::

::: exercise exr:ctor-real-count {level=3}
@thm:ctor-real-components içinde, gerçek bir kafesin dikdörtgensel olmasının ancak ve ancak $\Delta > 0$ ise gerçekleştiğini gösteren ikinci bir ispat verin. Her kafes türü için simit üzerindeki mertebesi 2 olan gerçek noktaları sayın ve kübik polinomun gerçek kökleriyle karşılaştırın.
:::

::: exercise exr:ctor-halving {level=3}
$E$, $\mathbb{R}$ üzerinde bir eğri olsun. $E(\mathbb{R})$ içindeki bir noktanın ancak ve ancak $E^0(\mathbb{R})$ üzerinde ise $E(\mathbb{R})$ içindeki bir noktanın iki katı olduğunu gösterin. Buradan, $(0, 0)$ noktasının $y^2 + y = x^3 - x$ eğrisinin bir rasyonel noktasının iki katı olmadığını sonuçlandırın.
:::

::: exercise exr:ctor-abel1827b {level=4 source=abel1827b}
Abel eliptik integrali tersine çevirdi ve çift periyotlu fonksiyonları buldu [@abel1827b]. $0 \leq s \leq 1$ için $u(s) = \int_0^s dt/\sqrt{1 - t^4}$ olsun ve $s(u)$, $[0, u(1)]$ üzerindeki ters fonksiyon olsun. (a) $s'^2 = 1 - s^4$ olduğunu gösterin. (b) $X = 1/t^2$ alarak $u(s) = \int_{1/s^2}^\infty dX/\sqrt{4X^3 - 4X}$ olduğunu gösterin. (c) $Y^2 = 4X^3 - 4X$ eğrisinin kafesi için $\wp(u) = 1/s(u)^2$ ve $u(1) = \varpi/2$ olduğunu sonuçlandırın. (d) $s^2$ fonksiyonunun $\varpi(\mathbb{Z} + \mathbb{Z}i)$ için bir eliptik fonksiyona genişletilebildiği sonucuna varın.
:::

::: exercise exr:ctor-eisenstein1847 {level=4 source=eisenstein1847}
Eisenstein eliptik fonksiyonları $E_k(z) = \sum_{\omega \in \Lambda}(z - \omega)^{-k}$ toplamlarından kurdu [@eisenstein1847]. (a) $E_k$'nin $k \geq 3$ için yakınsadığını ve eliptik olduğunu, ayrıca $\wp' = -2E_3$ olduğunu gösterin. (b) Tek sayı olan $k$ için $G_k(\Lambda) = 0$ olduğunu gösterin. (c) $\operatorname{Im}\tau > 0$ için Lipschitz formülünü alın: $\sum_{n \in \mathbb{Z}}(\tau + n)^{-4} = \tfrac{(2\pi i)^4}{6}\sum_{r \geq 1} r^3q^r$. Buradan $G_4(\Lambda_\tau) = \tfrac{\pi^4}{45}\big(1 + 240\sum\sigma_3(n)q^n\big)$ eşitliğini ve @eq:ctor-q-series içindeki $g_2$ formülünü çıkarın.
:::

## Konuşalım

1. Simit grup işlemini açık hâle getirir, buna rağmen kitap onu kirişlerle ispatlar. Her ispat, öbürünün vermediği neyi verir?
2. $\mathbb{R}$ üzerinde $E(\mathbb{R})[n]$ grubunun en çok $2n$ noktası vardır. Bu, $E(\mathbb{Q})$ hakkında ne söyler ve neyi açık bırakır?
3. Öğretin: @fig:ctor-real yardımıyla bir sınıf arkadaşınıza, $\Delta < 0$ olan bir kübiğin neden tek bir gerçek parçası olduğunu açıklayın. Kafesin ötesinde hiçbir formül kullanmayın.
4. Proje: `Log` kullanarak $y^2 = x^3 - 2$ üzerinde $P = (3, 5)$ için $z(P)$ değerini hesaplayın ve $n \leq 50$ için $nz(P)$ değerlerini $\omega_1$ modülünde bir çember üzerinde çizin. Noktaların çemberi nasıl doldurduğunu anlatın.
