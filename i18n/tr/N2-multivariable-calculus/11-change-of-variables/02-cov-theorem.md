---
title: Değişken değiştirme teoremi
source: content/N2-multivariable-calculus/11-change-of-variables/02-cov-theorem.md
source_hash: "98ebccc2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğrusal olmayan bir dönüşüm, uzayın farklı kısımlarını farklı miktarlarda gerer. Ama bir $\mathbf{c}$ noktasının yakınında $C^1$ sınıfından bir $\boldsymbol{\Phi}$ dönüşümü, afin yaklaşımı olan $\mathbf{u} \mapsto \boldsymbol{\Phi}(\mathbf{c}) + J_{\boldsymbol{\Phi}}(\mathbf{c})(\mathbf{u} - \mathbf{c})$ dönüşümüne yakındır ve @thm:linear-change-volume gereğince bu afin dönüşüm hacimleri $|\det J_{\boldsymbol{\Phi}}(\mathbf{c})|$ ile çarpar. Yani $\mathbf{c}$ yakınındaki küçük bir küp, hacmi küpün hacminin yaklaşık $|\det J_{\boldsymbol{\Phi}}(\mathbf{c})|$ katı olan küçük bir eğri kümeye gider. Bir bölgeyi küçük küplere bölüp toplarsanız $|\det J_{\boldsymbol{\Phi}}|$ çarpanı integrale girer. Bu kısım bu savı kesin hâle getirir.

## Difeomorfizmalar

::: definition def:diffeomorphism (Difeomorfizma)
$U$ ve $V$, $\mathbb{R}^n$ içinde açık kümeler olsun. $U$ üzerinde $C^1$ sınıfından olan ve ters dönüşümü $\boldsymbol{\Phi}^{-1}$ de $V$ üzerinde $C^1$ sınıfından olan bir $\boldsymbol{\Phi} \colon U \to V$ birebir örten dönüşümüne $U$'dan $V$'nin üzerine bir **difeomorfizma** (diffeomorphism) denir.
:::

::: lean def:diffeomorphism
:::

::: definition def:jacobian-determinant (Jacobi determinantı)
$\boldsymbol{\Phi} \colon U \to \mathbb{R}^n$, $\mathbf{u}$ noktasında türevlenebilir olsun. $\boldsymbol{\Phi}$'nin $\mathbf{u}$ noktasındaki **Jacobi determinantı** (Jacobian determinant), Jacobi matrisinin (@def:jacobian-matrix) determinantı olan $\det J_{\boldsymbol{\Phi}}(\mathbf{u})$ değeridir. $\boldsymbol{\Phi}$, $(u, v)$ noktasını $(x, y)$ noktasına götürdüğünde şunu da yazarız:
$$ \frac{\partial(x, y)}{\partial(u, v)} = \det \begin{bmatrix} \partial x / \partial u & \partial x / \partial v \\ \partial y / \partial u & \partial y / \partial v \end{bmatrix} , $$
üç değişkende de aynı biçimde yazılır.
:::

::: lean def:jacobian-determinant
:::

Bir difeomorfizmanın Jacobi determinantı hiçbir zaman 0 değildir. Gerçekten, $\boldsymbol{\Phi}^{-1}(\boldsymbol{\Phi}(\mathbf{u})) = \mathbf{u}$ olduğundan zincir kuralı (@thm:chain-rule-rn) $J_{\boldsymbol{\Phi}^{-1}}(\boldsymbol{\Phi}(\mathbf{u})) \, J_{\boldsymbol{\Phi}}(\mathbf{u}) = I$ verir ve iki çarpanın determinantlarının çarpımı 1'dir. Tersine, Bölüm 8'deki ters fonksiyon teoremi (@thm:inverse-function) difeomorfizmaların nasıl bulunacağını gösterir. $\boldsymbol{\Phi} \colon U \to \mathbb{R}^n$, $C^1$ sınıfından ve birebir olsun, Jacobi determinantı da hiçbir zaman 0 olmasın. O zaman $V = \boldsymbol{\Phi}(U)$ açıktır ve $\boldsymbol{\Phi}$, $U$'dan $V$'ye bir difeomorfizmadır.

::: example ex:cov-polar-diffeomorphism (Kutupsal koordinatlar)
@def:polar-map içindeki $\mathbf{P}(r, \theta) = (r\cos\theta, r\sin\theta)$ kutupsal dönüşümü $C^1$ sınıfındandır ve Jacobi determinantı $r$'dir (@eq:chain-polar-jacobian). $U = (0, \infty) \times (-\pi, \pi)$ açık şeridinde birebirdir ve orada $r > 0$ olur. Yani $\mathbf{P}$, $U$'dan, düzlemden $\{ (x, 0) : x \le 0 \}$ yarı doğrusu çıkarılarak elde edilen kümenin üzerine bir difeomorfizmadır. Daha büyük $[0, \infty) \times [-\pi, \pi]$ kümesinde birebir değildir: $r = 0$ olan bütün noktalar orijine gider ve $\theta = \pm\pi$ aynı noktaları verir.
:::

## Teorem

::: theorem thm:change-of-variables (Değişken değiştirme)
$U$ ve $V$, $\mathbb{R}^n$ içinde açık kümeler, $\boldsymbol{\Phi} \colon U \to V$ bir difeomorfizma ve $D \subseteq U$ kompakt ve Jordan ölçülebilir olsun. O zaman $\boldsymbol{\Phi}(D)$ kompakt ve Jordan ölçülebilirdir ve $\boldsymbol{\Phi}(D)$ üzerinde sürekli her $f$ fonksiyonu için şu eşitlik geçerlidir:
$$ \int_{\boldsymbol{\Phi}(D)} f = \int_D (f \circ \boldsymbol{\Phi}) \, |\det J_{\boldsymbol{\Phi}}| . $$ {#eq:cov-formula}
:::

::: lean thm:change-of-variables
:::

İki değişkende, $\boldsymbol{\Phi}(u, v) = (x, y)$ ile formül şöyle okunur:
$$ \iint_{\boldsymbol{\Phi}(D)} f(x, y) \, dx \, dy = \iint_D f\big( x(u, v), y(u, v) \big) \left| \frac{\partial(x, y)}{\partial(u, v)} \right| du \, dv . $$
Kullanmak için: eski değişkenleri yeni değişkenlerin fonksiyonları olarak yazın, integral bölgesinin üzerine giden, yeni değişkenlerdeki $D$ bölgesini bulun ve $dx \, dy$ yerine $|\partial(x, y)/\partial(u, v)| \, du \, dv$ yazın.

$n = 1$ ve $[a, b]$ üzerinde artan bir $\varphi$ için @eq:cov-formula, N1'deki değişken değiştirme kuralıdır. Azalan bir $\varphi$ için $[a, b]$'nin görüntüsü $[\varphi(b), \varphi(a)]$ olur ve $|\varphi'| = -\varphi'$ mutlak değeri ters çevrilmiş sınırları dengeler. Çok değişkende bir bölgenin ilk ve son noktası yoktur, bu yüzden anlamlı olan tek biçim mutlak değerdir.

İspat tek bir kestirime dayanır: küçük bir küp, türevin paralelkenarının biraz büyütülmüş bir kopyası içinde kalan bir kümeye gider. @fig:cov-small-box-image bir küpü ve görüntüsünü gösteriyor.

::: figure fig:cov-small-box-image {fig=n2-small-box-image width=0.9}
$\boldsymbol{\Phi}(u, v) = (u^2 - v^2, \, 2uv)$ dönüşümü. (a) Merkezi $\mathbf{c} = (1.2, 0.6)$ olan $C = [1, 1.4] \times [0.4, 0.8]$ karesi, 16 küçük kareye bölünmüş. (b) $\boldsymbol{\Phi}(C)$ görüntüsü dört parabol yayıyla sınırlanır ve küçük kareler küçük eğri kümelere gider. Kesikli paralelkenar $\boldsymbol{\Phi}(\mathbf{c}) + J_{\boldsymbol{\Phi}}(\mathbf{c})(C - \mathbf{c})$ kümesidir, yani $\mathbf{c}$ noktasındaki afin yaklaşım altındaki görüntüdür. Alanı $\det J_{\boldsymbol{\Phi}}(\mathbf{c}) \cdot 0.16 = 7.2 \cdot 0.16 = 1.152$'dir ve $\boldsymbol{\Phi}(C)$'nin alanı $1.169$'dur. Daha küçük karelerde iki küme daha iyi örtüşür.
:::

::: lemma lem:cov-near-parallelogram (Küçük küpler paralelkenara yakın kümelere gider) {lean="none: the proof needs uniform bounds on the derivative of a diffeomorphism on a compact set, and it is long"}
$\boldsymbol{\Phi} \colon U \to V$ bir difeomorfizma, $K \subseteq U$ kompakt ve $\varepsilon > 0$ olsun. O zaman şu özelliği olan bir $\delta > 0$ vardır. $C \subseteq K$, merkezi $\mathbf{c}$ ve kenarı $\delta$'dan küçük bir küp ise şunlar geçerlidir:
$$ \boldsymbol{\Phi}(C) \subseteq \boldsymbol{\Phi}(\mathbf{c}) + J_{\boldsymbol{\Phi}}(\mathbf{c}) \big( (1 + \varepsilon)(C - \mathbf{c}) \big) , \qquad v\big( \boldsymbol{\Phi}(C) \big) \le (1 + \varepsilon)^n \, |\det J_{\boldsymbol{\Phi}}(\mathbf{c})| \, v(C) . $$
:::

Burada $C - \mathbf{c}$, merkezi orijine gelecek biçimde kaydırılmış $C$ küpüdür ve $(1 + \varepsilon)(C - \mathbf{c})$, her kenarı $1 + \varepsilon$ ile çarpılmış bu küptür.

::: proof
$J_{\boldsymbol{\Phi}}(\mathbf{u})^{-1}$ matrisinin elemanları, kofaktörlerle verilen ters matris formülü gereğince $\mathbf{u}$'nun sürekli fonksiyonlarıdır. Bu yüzden $J_{\boldsymbol{\Phi}}(\mathbf{u})^{-1}$'in operatör normu kompakt $K$ kümesinde bir $M$ sayısıyla sınırlıdır. $J_{\boldsymbol{\Phi}}$'nin elemanları $K$ üzerinde düzgün süreklidir. Bu nedenle öyle bir $\delta > 0$ vardır ki
$$ \lVert J_{\boldsymbol{\Phi}}(\mathbf{u}) - J_{\boldsymbol{\Phi}}(\mathbf{c}) \rVert \le \frac{\varepsilon}{M \sqrt{n}} \qquad \text{şu } \mathbf{u}, \mathbf{c} \text{ noktaları için: } K \text{ içinde ve } \lVert \mathbf{u} - \mathbf{c} \rVert < \sqrt{n} \, \delta . $$
$C$'nin kenarı $s < \delta$ olsun, $T = J_{\boldsymbol{\Phi}}(\mathbf{c})$ yazalım ve şu dönüşümü tanımlayalım:
$$ \mathbf{g}(\mathbf{u}) = T^{-1} \big( \boldsymbol{\Phi}(\mathbf{u}) - \boldsymbol{\Phi}(\mathbf{c}) \big) - (\mathbf{u} - \mathbf{c}) . $$
O zaman $\mathbf{g}(\mathbf{c}) = \mathbf{0}$ ve $D\mathbf{g}(\mathbf{u}) = T^{-1} \big( J_{\boldsymbol{\Phi}}(\mathbf{u}) - T \big)$ olur. Bunun operatör normu $C$ üzerinde en çok $M \cdot \varepsilon / (M\sqrt{n}) = \varepsilon / \sqrt{n}$'dir. $C$'nin bir $\mathbf{u}$ noktası için $\lVert \mathbf{u} - \mathbf{c} \rVert \le \sqrt{n} \, s/2$ olur ve küp dışbükeydir, bu yüzden ortalama değer eşitsizliği (@thm:mean-value-inequality) $\lVert \mathbf{g}(\mathbf{u}) \rVert \le \varepsilon s / 2$ verir. $\mathbf{u} - \mathbf{c}$'nin her koordinatı $[-s/2, s/2]$ içindedir, bu yüzden
$$ T^{-1} \big( \boldsymbol{\Phi}(\mathbf{u}) - \boldsymbol{\Phi}(\mathbf{c}) \big) = (\mathbf{u} - \mathbf{c}) + \mathbf{g}(\mathbf{u}) $$
vektörünün her koordinatı $[-(1 + \varepsilon)s/2, (1 + \varepsilon)s/2]$ içindedir. Yani $T^{-1}(\boldsymbol{\Phi}(\mathbf{u}) - \boldsymbol{\Phi}(\mathbf{c}))$, $(1 + \varepsilon)(C - \mathbf{c})$ içindedir. $T$'yi uygulayıp $\boldsymbol{\Phi}(\mathbf{c})$'yi ekleyince kapsama elde edilir. $\boldsymbol{\Phi}(C)$ kümesi, aşağıdaki teoremin ispatındaki gibi @lem:cov-lipschitz-content-zero gereğince Jordan ölçülebilirdir. Kaydırma hacmi değiştirmez, bu yüzden @thm:linear-change-volume hacim sınırını verir.
:::

::: proof (@thm:change-of-variables ispatı)
*$\boldsymbol{\Phi}(D)$ Jordan ölçülebilirdir.* Kompakt bir kümenin sürekli bir dönüşüm altındaki görüntüsü kompakttır. $\boldsymbol{\Phi}$ sürekli ve tersi de sürekli olduğundan $D$'nin iç noktalarını $\boldsymbol{\Phi}(D)$'nin iç noktalarına götürür ve $\partial \boldsymbol{\Phi}(D) = \boldsymbol{\Phi}(\partial D)$ olur. $\partial D$ kümesinin içeriği sıfırdır ve kompakt $D$ kümesinde yer alır, bu yüzden görüntüsünün içeriği, @lem:cov-lipschitz-content-zero içindeki madde 2 gereğince sıfırdır.

*$f \ge 0$ için bir eşitsizlik.* $D$ kompakt ve $U$ açık olduğundan, $D$'ye uzaklığı en çok $r$ olan noktalar kümesi $K$'nin $U$ içinde kaldığı bir $r > 0$ vardır. $K$ kompakttır. $D$ üzerinde $h = (f \circ \boldsymbol{\Phi}) |\det J_{\boldsymbol{\Phi}}|$, $D$ dışında $h = 0$ olsun ve $B$, $f$'nin $\boldsymbol{\Phi}(D)$ üzerindeki bir üst sınırı olsun. $\varepsilon > 0$ alalım. $|\det J_{\boldsymbol{\Phi}}|$ fonksiyonu $K$ üzerinde düzgün süreklidir, bu yüzden $K$ içindeki küçük her $C$ küpü üzerinde $\varepsilon$'dan az değişir.

$\mathbb{R}^n$'yi kenarı küçük bir $s$ olan küplerden oluşan bir ızgaraya bölün ve $C_1, \dots, C_m$, $D$ ile kesişen küpler olsun. Küçük $s$ için bu küpler $K$ içinde kalır ve @lem:cov-near-parallelogram koşullarını sağlar. Görüntüleri $\boldsymbol{\Phi}(D)$'yi örter ve iki görüntü içeriği sıfır olan bir kümede kesişir. $f_{\boldsymbol{\Phi}(D)}$, $\boldsymbol{\Phi}(D)$ üzerinde $f$, başka yerde 0 olsun. $\boldsymbol{\Phi}(C_i)$ üzerinde bu fonksiyon en çok $M_i$'dir; $M_i$, $f \circ \boldsymbol{\Phi}$'nin $C_i \cap D$ üzerindeki en büyük değeridir. @prop:volume-additive ve lemma ile şunu buluruz:
$$ \int_{\boldsymbol{\Phi}(D)} f = \sum_{i=1}^m \int_{\boldsymbol{\Phi}(C_i)} f_{\boldsymbol{\Phi}(D)} \le (1 + \varepsilon)^n \sum_{i=1}^m M_i \, |\det J_{\boldsymbol{\Phi}}(\mathbf{c}_i)| \, v(C_i) . $$
$f \circ \boldsymbol{\Phi}$'nin $M_i$ değerini aldığı $C_i \cap D$ içindeki bir $\mathbf{u}$ noktasında $|\det J_{\boldsymbol{\Phi}}(\mathbf{c}_i)| \le |\det J_{\boldsymbol{\Phi}}(\mathbf{u})| + \varepsilon$ olur, dolayısıyla $M_i |\det J_{\boldsymbol{\Phi}}(\mathbf{c}_i)| \le \sup_{C_i} h + \varepsilon B$ elde ederiz. Bu yüzden sağdaki toplam en çok $\sum_i (\sup_{C_i} h) \, v(C_i) + \varepsilon B \, v(Q)$'dur; burada $Q$, $K$'yi içeren bir kutudur. Bu, $h$'nin bir üst toplamı artı küçük bir terimdir. $s \to 0$ iken $\partial D$ ile kesişen küplerin toplam hacmi, @lem:cov-lipschitz-content-zero ispatındaki gibi 0'a yakınsar ve diğer küplerde $h$ düzgün süreklidir. Böylece üst toplamlar, @thm:continuous-integrable-box ispatındaki gibi $\int_D h$'ye yakınsar. Önce $s \to 0$, sonra $\varepsilon \to 0$ alalım:
$$ \int_{\boldsymbol{\Phi}(D)} f \le \int_D (f \circ \boldsymbol{\Phi}) \, |\det J_{\boldsymbol{\Phi}}| . $$ {#eq:cov-half}

*Ters eşitsizlik.* @eq:cov-half eşitsizliğini $\boldsymbol{\Phi}^{-1} \colon V \to U$ difeomorfizmasına, kompakt ve Jordan ölçülebilir $\boldsymbol{\Phi}(D)$ kümesine ve $D$ üzerinde sürekli ve negatif olmayan $F = (f \circ \boldsymbol{\Phi}) |\det J_{\boldsymbol{\Phi}}|$ fonksiyonuna uygulayın:
$$ \int_D F \le \int_{\boldsymbol{\Phi}(D)} (F \circ \boldsymbol{\Phi}^{-1}) \, |\det J_{\boldsymbol{\Phi}^{-1}}| . $$
$\mathbf{x} = \boldsymbol{\Phi}(\mathbf{u})$ noktasında sağdaki integrand $f(\mathbf{x}) \, |\det J_{\boldsymbol{\Phi}}(\mathbf{u})| \, |\det J_{\boldsymbol{\Phi}^{-1}}(\mathbf{x})| = f(\mathbf{x})$ olur, çünkü iki determinantın çarpımı 1'dir. Yani $\int_D F \le \int_{\boldsymbol{\Phi}(D)} f$ olur; bu, @eq:cov-half ile birlikte @eq:cov-formula eşitliğini verir.

*Herhangi bir işaret.* Kompakt $\boldsymbol{\Phi}(D)$ üzerinde sürekli bir $f$, bir $-B$ ile alttan sınırlıdır. Formülü $f + B \ge 0$ fonksiyonuna ve $B$ sabitine uygulayıp çıkarın.
:::

Yukarıdaki ispat, yalnızca taslağını verdiğimiz bir nokta dışında tamdır: $h$'nin küp ızgaraları üzerindeki üst toplamları $\int_D h$'ye yakınsar. @exr:cov-full-proof bu noktayı ve diğer ayrıntıları doldurmanızı ister.

## Önemi olmayan kenarlar

Kutupsal koordinatlar $[0, R] \times [0, 2\pi]$ dikdörtgenini yarıçapı $R$ olan diskin üzerine götürür, ama bu dönüşüm bir difeomorfizma değildir. $r = 0$ kenarının tamamı orijine gider ve $\theta = 0$ ile $\theta = 2\pi$ kenarları aynı doğru parçasına gider. Bu kötü noktalar dikdörtgenin kenarında, içeriği sıfır olan bir kümede yer alır ve zarar vermez.

::: corollary cor:cov-boundary (Kötü kenarlı değişken değiştirme)
$U \subseteq \mathbb{R}^n$ açık, $\boldsymbol{\Phi} \colon U \to \mathbb{R}^n$ $C^1$ sınıfından ve $D \subseteq U$ kompakt ve Jordan ölçülebilir olsun. $\boldsymbol{\Phi}$'nin $D$'nin içi üzerinde birebir olduğunu ve orada $\det J_{\boldsymbol{\Phi}} \ne 0$ olduğunu varsayalım. O zaman $\boldsymbol{\Phi}(D)$ Jordan ölçülebilirdir ve $\boldsymbol{\Phi}(D)$ üzerinde sürekli her $f$ için @eq:cov-formula geçerlidir.
:::

::: proof
$W$, $D$'nin içi olsun. Ters fonksiyon teoremi gereğince $\boldsymbol{\Phi}$, $W$'dan açık $\boldsymbol{\Phi}(W)$ kümesine bir difeomorfizmadır. Yani $\boldsymbol{\Phi}(W)$'nin noktaları $\boldsymbol{\Phi}(D)$'nin iç noktalarıdır ve $\partial \boldsymbol{\Phi}(D) \subseteq \boldsymbol{\Phi}(\partial D)$ olur; bunun içeriği @lem:cov-lipschitz-content-zero gereğince sıfırdır. Dolayısıyla $\boldsymbol{\Phi}(D)$ Jordan ölçülebilirdir.

Her $k$ için $D_k$, kenarı $2^{-k}$ olan ızgaranın $W$ içinde kalan küplerinin birleşimi olsun. Bu küme kompakt ve Jordan ölçülebilirdir ve teorem, $W$ üzerindeki difeomorfizmaya uygulandığında şunu verir:
$$ \int_{\boldsymbol{\Phi}(D_k)} f = \int_{D_k} (f \circ \boldsymbol{\Phi}) \, |\det J_{\boldsymbol{\Phi}}| . $$
$D$ ile kesişen ama $W$ içinde kalmayan bir ızgara küpü $\partial D$ ile kesişir. Yani $D \setminus D_k$, $\partial D$ ile kesişen küplerin içindedir ve bunların toplam hacmi $k \to \infty$ iken 0'a yakınsar. Görüntülerinin toplam hacmi de, @lem:cov-lipschitz-content-zero ispatındaki kestirim gereğince 0'a yakınsar. İki integrand da sınırlıdır, bu yüzden iki taraf da @eq:cov-formula içindeki iki tarafa yakınsar.
:::

::: lean cor:cov-boundary
:::

## Bir örnek

Teorem, integrand daha basit olmasa bile bölgenin yeni değişkenlerle basit bir tanımı olduğunda en yararlıdır.

::: example ex:cov-hyperbolas (Hiperbollerin arasındaki bir bölge)
$E$, birinci bölgede $xy = 1$ ve $xy = 2$ hiperbolleri arasında ve $y = x$ ile $y = 2x$ doğruları arasında kalan bölge olsun. $u = xy$ ve $v = y/x$ yeni değişkenleriyle bu bölge $D = [1, 2]^2$ karesidir. Eski değişkenler için çözelim: $uv = y^2$ ve $u/v = x^2$, dolayısıyla şunu buluruz:
$$ \boldsymbol{\Phi}(u, v) = \big( \sqrt{u/v}, \ \sqrt{uv} \big) , $$
bu dönüşüm, $u, v > 0$ açık bölgesinden $x, y > 0$ açık bölgesinin üzerine giden ve tersi $(x, y) \mapsto (xy, y/x)$ olan bir difeomorfizmadır. Tersin Jacobi determinantını bulmak ve iki determinantın çarpımının 1 olduğunu kullanmak daha kolaydır:
$$ \frac{\partial(u, v)}{\partial(x, y)} = \det \begin{bmatrix} y & x \\ -y/x^2 & 1/x \end{bmatrix} = \frac{y}{x} + \frac{y}{x} = 2v , \qquad \frac{\partial(x, y)}{\partial(u, v)} = \frac{1}{2v} . $$
Yani $E$'nin alanı $\iint_D \frac{1}{2v} \, du \, dv = \frac12 \ln 2$ olur ve şu eşitlik geçerlidir:
$$ \iint_E xy \, dA = \int_1^2 \int_1^2 \frac{u}{2v} \, du \, dv = \frac32 \cdot \frac12 \ln 2 = \frac34 \ln 2 \approx 0.520 . $$
:::

::: pitfall pit:cov-covering-twice
Dönüşüm, en azından $D$'nin içinde birebir olmalıdır. Kutupsal dönüşüm $[0, 1] \times [0, 4\pi]$ kümesini birim diskin üzerine götürür ama diski iki kez örter ve bu dikdörtgen üzerinde $\iint r \, dr \, d\theta = 2\pi$ değeri diskin alanının iki katıdır. Mutlak değer de önemlidir. Mutlak değer olmasa, $(u, v) \mapsto (v, u)$ gibi yönlendirmeyi ters çeviren bir dönüşüm negatif alanlar verirdi.
:::

::: check chk:cov-theorem
1. $x = u^2 - v^2$, $y = 2uv$ için $\partial(x, y)/\partial(u, v)$ değerini bulun.
2. @ex:cov-hyperbolas içindeki $E$ bölgesi için $\iint_E \frac{y}{x} \, dA$ integralini hesaplayın.
3. $[-1, 1]$ üzerinde $\Phi(u) = u^2$ dönüşümü için formül $\int_{[0,1]} f = \int_{-1}^1 f(u^2) \, 2|u| \, du$ olurdu. $f = 1$ için bunun yanlış olduğunu kontrol edin ve hangi varsayımın bozulduğunu söyleyin.
:::
