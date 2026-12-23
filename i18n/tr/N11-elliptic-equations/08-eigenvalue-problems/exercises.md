---
title: "Alıştırmalar"
source: content/N11-elliptic-equations/08-eigenvalue-problems/exercises.md
source_hash: "5a4bdec7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Başka bir şey söylenmedikçe $U$ sınırlı ve açıktır. $\varphi_1$, birinci özfonksiyon ya da esas özfonksiyondur.

::: exercise exr:eei-neumann-rectangle {level=1}
@eq:eei-rectangle formülünü ispatlayın: kosinüs çarpımlarının $(0, l) \times (0, h)$'de @eq:eei-neumann-weak eşitliğini sağladığını ve başka Neumann özdeğeri olmadığını gösterin. Ne zaman $\mu_2 = \mu_3$'tür?
:::

::: exercise exr:eei-drift-length {level=1}
Sabit bir $b$ ile $(0, l)$ üzerinde $-u'' + bu'$'nün esas özdeğerini ve esas özfonksiyonunu bulun. Hangi $\mu$ için maksimum ilkesi $(0, l)$ üzerinde $-u'' + bu' - \mu u$ için her $l$ ile geçerlidir?
:::

::: exercise exr:eei-product {level=1}
$(0, \pi)^2$'de $\sin 2x \sin 3y$'nin düğüm kümesini çizin ve düğüm bölgelerini sayın. Özdeğerinin listedeki yeri nedir? @thm:eei-courant ile karşılaştırın.
:::

::: exercise exr:eei-tanh {level=1}
$u = \tanh(x / \sqrt2)$'nin $-u'' = u - u^3$'ü sağladığını türev alarak gösterin. Sonra $\kappa > 0$ için $-u'' = \kappa \, (u - u^3)$'ün $-1$'den $1$'e giden bir çözümünü bulun. $\kappa \to \infty$ için tabakaya ne olur?
:::

::: exercise exr:eei-constants {level=2}
$\lambda_k$'ler $A$ ve $\rho$ ile @eq:eei-drum probleminin özdeğerleri olsun ve $\alpha, \beta > 0$ olsun.

1. $\alpha A$ ve $\beta \rho$ için özdeğerleri bulun.
2. $R > 0$ olsun. $A(x/R)$ ve $\rho(x/R)$ katsayıları için $RU$'daki özdeğerleri bulun.
3. Çelik bir telin yerine aynı uzunlukta, çapı yarısı olan bir tel, aynı germe kuvvetiyle konuyor. Her $\omega_k$ frekansı hangi çarpanla değişir?
:::

::: exercise exr:eei-second {level=2}
$U$ bağlantılı olsun ve $u$, $-\Delta$'nın sıfır sınır değerleriyle $\lambda_2$ için bir özfonksiyonu olsun. $u$'nun tam olarak $2$ düğüm bölgesi olduğunu gösterin.
:::

::: exercise exr:eei-gradient-drift {level=2}
$h \in C^\infty(\bar U)$ olsun ve $Lu = -\Delta u - 2 \nabla h \cdot \nabla u$ olsun. Sınır $C^\infty$ sınıfındandır ve $U$ bağlantılıdır.

1. $u = e^{-h} v$ koyun ve $Lu = e^{-h} \big( -\Delta v + (|\nabla h|^2 + \Delta h) \, v \big)$ olduğunu gösterin.
2. $L$'nin bütün özdeğerlerinin gerçek olduğu sonucuna varın ve $\lambda_1(L)$'yi bir minimum olarak yazın.
3. $L$'nin, $A = \rho \, I$ ve $\rho = e^{2h}$ ile @eq:eei-weak biçiminde olduğunu gösterin.
4. 1\. maddeyi @ex:eei-drift ile test edin.
:::

::: exercise exr:eei-neumann-proof {level=2}
@prop:eei-neumann önermesini ispatlayın. $H^1(U)$ üzerinde $\int_U (\nabla u \cdot \nabla v + uv) \, dx$ iç çarpımını ve @thm:eei-spectrum teoreminin ispatını kullanın.
:::

::: exercise exr:eei-simple {level=3}
$U$ bağlantılı olsun ve $A$, $c$ ve $\rho$, @thm:eei-spectrum teoremindeki gibi olsun. $\lambda_1$'in basit olduğunu ve $\varphi_1$'in tek işaretli olduğunu gösteriyoruz.

1. $u$, $\lambda_1$ için bir özfonksiyon olsun. $|u|$'nun da öyle olduğunu ve $u_+$'nın bir özfonksiyon ya da $0$ olduğunu gösterin.
2. $w \ge 0$, $\lambda_1$ için bir özfonksiyon olsun ve $B$, kapanışı $U$'da olan bir yuvar olsun. $\int_B |\nabla \log(w + \varepsilon)|^2 \, dx$'i $\varepsilon > 0$'a bağlı olmayan bir sayıyla sınırlamak için $\frac{\eta^2}{w + \varepsilon}$ test fonksiyonunu kullanın.
3. $B$'nin pozitif ölçülü bir alt kümesi üzerinde $w = 0$ olduğunu varsayın. @prop:esm-zero-set önermesini $\log(1 + \frac w\varepsilon)$'a uygulayın ve $B$'de hemen her yerde $w = 0$ olduğunu gösterin.
4. Sonuca varın.
:::

::: exercise exr:eei-triangle {level=3}
$U$ sınırlı ve açık olsun, sınır üzerinde hiçbir koşul olmasın.

1. $w > 0$, $U$ üzerinde $C^2$ sınıfından ve $-\Delta w \ge \kappa w$ olsun. $-\Delta$'nın birinci özdeğeri için $\lambda_1(U) \ge \kappa$ olduğunu gösterin. @prop:eei-positive-stable önermesinin ispatı yardımcı olur.
2. $U$, üç kenarının uzunluğu $1$ olan üçgen olsun. $l_1, l_2, l_3$, $x$'in kenarlardan geçen üç doğruya uzaklıkları olsun. $w = l_1 l_2 l_3$'ün $36$ alt sınırını verdiğini gösterin.
3. Deneme fonksiyonu olarak $w$'nin $56$ üst sınırını verdiğini gösterin. ($a, b, c \ge 0$ tam sayıları için $l_1^a l_2^b l_3^c$'nin $U$ üzerindeki ortalaması $\frac{2 \, a! \, b! \, c!}{(a + b + c + 2)!} \, h^{a+b+c}$'dir; burada $h$ üçgenin yüksekliğidir.)
4. $v = \sum_i \sin \frac{2 \pi l_i}{h}$ ile $\lambda_1(U) = \frac{16 \pi^2}{3} = 52.64$ olduğunu gösterin.
:::

::: exercise exr:eei-translation {level=3}
$\partial U$, $C^\infty$ sınıfından olsun.

1. @eq:eei-hadamard, sabit bir $e$ vektörüyle $V(x) = e$ için ve düzlemde $V(x, y) = (-y, x)$ için hangi özdeşlikleri verir?
2. $F$, $\mathbb{R}$ üzerinde $f = F'$ ve $F(0) = 0$ ile $C^1$ sınıfından olsun. $u$, $-\Delta u = f(u)$'nun $\bar U$ üzerinde $C^2$ sınıfından ve $\partial U$ üzerinde $u = 0$ olan bir çözümü olsun. $u$ bir özdeğerden gelmese de $\int_{\partial U} (\partial_\nu u)^2 \, \nu \, dS = 0$ olduğunu gösterin.
3. $u$, 2. maddedeki gibi olsun. $\partial_\nu u$, $\nu_1 > 0$ olan parça dışında $\partial U$'nun tümünde sıfır olabilir mi?
:::

::: exercise exr:eei-pohozaev-ball {level=3}
$B$, $\mathbb{R}^3$'teki birim yuvar olsun.

1. $u > 0$, $\bar B$ üzerinde $C^2$ sınıfından, $B$'de $-\Delta u = \mu u + u^5$ ve $\partial B$ üzerinde $u = 0$ olsun. Şunu gösterin
$$ \mu \int_B u^2 \, dx = \frac12 \int_{\partial B} (\partial_\nu u)^2 \, dS , $$
ve $0 < \mu < \pi^2$ sonucuna varın.
2. $w(x) = \big( 1 + \frac{|x|^2}{3} \big)^{-1/2}$'nin $\mathbb{R}^3$'te $-\Delta w = w^5$'i sağladığını gösterin. Demek ki $w(0) = 1$ olan radyal çözümün sıfırı yoktur.
3. $\varepsilon > 0$ için $w_\varepsilon(x) = \varepsilon^{-1/2} \, w(x / \varepsilon)$ olsun. Aynı denklemi çözdüğünü ve $\varepsilon \to 0$ için $\partial B$ üzerinde $w_\varepsilon \to 0$ olduğunu gösterin. @fig:eei-pohozaev ile karşılaştırın.
:::

::: exercise exr:eei-minimizer {level=3}
$u$, $\mathbb{R}^n$'de $-\Delta u = u - u^3$'ün bir çözümü olsun. Her $B$ yuvarı ve her $\xi \in C_c^\infty(B)$ için $E_B(u) \le E_B(u + \xi)$ ise $u$'ya bir *en küçük yapan fonksiyon* deriz; burada $E_B$, @eq:eei-allen-cahn-energy integralinin $B$ üzerinde alınmış hâlidir.

1. En küçük yapan bir fonksiyonun kararlı olduğunu gösterin.
2. $n = 1$ olsun. $C^1$ sınıfından her $w$ fonksiyonu için şunu gösterin:
$$ \tfrac12 w'^2 + \tfrac14 (1 - w^2)^2 \ge \frac{d}{dx} \, \frac{1}{\sqrt2} \Big( w - \frac{w^3}{3} \Big) , $$
burada $w = \tanh(x / \sqrt2)$ için her yerde eşitlik vardır. Bu profilin en küçük yapan bir fonksiyon olduğu sonucuna varın.
3. $u = 0$'ın en küçük yapan bir fonksiyon olmadığını, büyük bir yuvarda $1$ olan bir fonksiyonla karşılaştırarak gösterin. $\pm 1$ sabitleri en küçük yapan fonksiyonlar mıdır?
:::

::: exercise exr:eei-perron {level=3}
$M$, pozitif elemanlı bir $n \times n$ matris olsun.

1. $\Sigma$, elemanları $\ge 0$ ve toplamı $1$ olan vektörlerin kümesi olsun. $\mathbb{R}^n$ için Brouwer teoremi olan @thm:fred-schauder-fixed-point ile $M$'nin $\Sigma$'da bir özvektörü olduğunu gösterin. Elemanlarının ve $\mu$ özdeğerinin pozitif olduğunu gösterin.
2. 1\. maddeyi devrik matrise uygulayın ve $M$'nin her $\lambda$ karmaşık özdeğerinin $|\lambda| \le \mu$'yü sağladığını gösterin.
3. $M$'nin elemanları $\ge 0$ olan her özvektörünün, 1. maddedekinin bir katı olduğunu gösterin.
4. @thm:eei-principal teoreminin ispatındaki hangi adımlar 1. ve 3. maddeye karşılık gelir?
:::

::: exercise exr:eei-general-domains {level=4 source=berestycki1994}
$U$ sınırlı ve bağlantılı olsun, sınır üzerinde hiçbir koşul olmasın. $L$, katsayıları $C^{0,\gamma}(\bar U)$'da olmak üzere @eq:eei-operator içindeki gibi olsun. $\lambda_1(L, U)$'yu, $U$ üzerinde $C^2$ sınıfından ve $Lw \ge \lambda w$ olan bir $w > 0$ fonksiyonunun var olduğu bütün $\lambda$'ların supremumu olarak tanımlayın.

1. $\partial U$, $C^\infty$ sınıfındansa bunun @thm:eei-principal ile uyuştuğunu gösterin.
2. $U_1, U_2, \dots$, sınırları pürüzsüz, $\bar U_j \subset U_{j+1}$ olan ve birleşimi $U$ olan bağlantılı bölgeler olsun. $\lambda_1(L, U_j)$'nin azaldığını ve limitinin $\lambda_1(L, U)$ olduğunu gösterin.
3. $U$'da $L \varphi = \lambda_1(L, U) \, \varphi$ olan bir $\varphi > 0$ fonksiyonu olduğunu gösterin.
:::

::: exercise exr:eei-three-dimensions {level=4 source=ambrosiocabre2000}
$u$, $\mathbb{R}^3$'te $-\Delta u = u - u^3$'ün $\partial_3 u > 0$ olan sınırlı bir çözümü olsun. Ayrıca her $x' \in \mathbb{R}^2$ için, $x_3 \to \infty$ iken $u(x', x_3) \to 1$ olduğunu varsayın. $E_R(u)$, $B_R$ yuvarındaki @eq:eei-allen-cahn-energy enerjisi olsun.

1. $u^t(x) = u(x', x_3 + t)$ olsun. $\frac{d}{dt} E_R(u^t) = \int_{\partial B_R} \partial_\nu u^t \, \partial_t u^t \, dS$ olduğunu gösterin.
2. $t = 0$'dan $\infty$'a integral alın ve $R \ge 1$ için $E_R(u) \le C R^2$ olduğunu gösterin.
3. @lem:eei-liouville ile, $u$'nun düzey kümelerinin düzlem olduğu sonucuna varın.
4. Ambrosio ve Cabré ek koşulu nasıl kaldırır?
:::

::: exercise exr:eei-compute-nodal {level=2 compute=true}
$(0, 1) \times (0, \sqrt2)$ dikdörtgeni üzerinde $-\Delta$'nın ilk elli $\sin j \pi x \, \sin \frac{k \pi y}{\sqrt2}$ özfonksiyonunu listeleyin. Her biri için, eşit özdeğerler ilk yeri paylaşmak üzere, listedeki yerini bulun ve düğüm bölgelerini @alg:eei-nodal ile sayın. Hangi yerler için sayı yere eşittir? Son on tanesi için sayının yere oranı ne büyüklüktedir? @eq:eei-pleijel ile karşılaştırın.
:::

::: exercise exr:eei-lean-perron {level=1 lean=true}
Lean'de ifade edin ve ispatlayın: pozitif elemanlı gerçek bir $2 \times 2$ matrisin, iki elemanı da pozitif olan bir özvektöre sahip pozitif bir özdeğeri vardır.
:::
