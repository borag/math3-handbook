---
title: Çarpımlar ve bir sıfırın mertebesi
source: content/N24-integral-equations/02-fredholm-determinant/06-fdet-products.md
source_hash: "2c58a5b7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Matrisler için $\det((I - A)(I - B)) = \det(I - A) \det(I - B)$'dir. İntegral operatörleri için $(I - A)(I - B)$ çarpımı, $C = A + B - AB$ ile, yine $I - C$ biçimindedir. $A$ ve $B$'nin çekirdekleri sürekli $a$ ve $b$ ise $C$'nin sürekli çekirdeği şudur:
$$ c(x, y) = a(x, y) + b(x, y) - \int_a^b a(x, z) \, b(z, y) \, dz . $$ {#eq:fdet-product-kernel}
Bu formülde integralin $a, b$ sınırları aralığın uçlarıdır. Çarpım kuralının ispatı matrislere geri döner. @thm:fdet-limit teoreminin çekirdeğin değişmesine izin vermesini kullanır.

::: theorem thm:fdet-product (Çarpım kuralı) {lean="none: the library has the product rule for matrices but no Fredholm determinants"}
$A$ ve $B$, bir aralık üzerinde sürekli $a$ ve $b$ çekirdekli operatörler olsun ve $c$, $C = A + B - AB$'nin @eq:fdet-product-kernel çekirdeği olsun. O zaman
$$ D_c(1) = D_a(1) \, D_b(1) . $$
:::

::: proof
$\ell$, aralığın uzunluğu olsun. Adımı $h = \frac \ell n$ olan $n$ tane $x_i$ düğümünü alın ve $A_n = (h \, a(x_i, x_j))$ ve $B_n = (h \, b(x_i, x_j))$ olsun. O zaman $(I - A_n)(I - B_n) = I - (A_n + B_n - A_n B_n)$'dir ve son ayracın $i, j$ elemanı $h \, c_n(x_i, x_j)$'dir; burada
$$ c_n(x, y) = a(x, y) + b(x, y) - h \sum_{l=1}^n a(x, x_l) \, b(x_l, y) . $$
$c_n$ fonksiyonu süreklidir. Üç değişkenli $a(x, z) \, b(z, y)$ fonksiyonu düzgün süreklidir, dolayısıyla toplamlar integrale $x$ ve $y$'ye göre düzgün yakınsar. Buradan düzgün olarak $c_n \to c$'dir. $\det(I - A_n) \det(I - B_n) = \det(I - (h \, c_n(x_i, x_j)))$'de $n \to \infty$ olsun ve $\lambda = 1$ ile @thm:fdet-limit teoreminin 2. maddesini üç kez kullanın. Üçüncü kezde $c_n$ çekirdekleri değişir.
:::

Parametreli determinant bu biçime uyar, çünkü $D_k(\lambda) = D_{\lambda k}(1)$'dir.

## Katlılık

$D$'nin bir sıfırının bir mertebesi vardır ve şimdi onun anlamını buluyoruz. Bu her zaman $u = \lambda_0 K u$'nun çözümlerinin sayısı değildir. Matrisler için, $\det(I - \lambda A)$'nın $\lambda_0$ sıfırının mertebesi, $\frac1{\lambda_0}$ özdeğerinin cebirsel katlılığıdır. Bu, genelleştirilmiş özvektörlerin, yani bir $p$ için $(I - \lambda_0 A)^p u = 0$ olan $u$ vektörlerinin uzayının boyutudur. Aynısı çekirdekler için de doğrudur.

$\lambda_0$ bir karakteristik değer olsun ve $C[a, b]$ üzerindeki kompakt $\lambda_0 K$ operatörünü ele alın. @prop:fred-chains gereğince şu koşulu sağlayan bir $p$ vardır:
$$ N = \ker (I - \lambda_0 K)^p = \ker (I - \lambda_0 K)^{p+1} = \cdots , \qquad R = \operatorname{ran} (I - \lambda_0 K)^p = \operatorname{ran} (I - \lambda_0 K)^{p+1} = \cdots . $$
Demek ki $N$, bir $q$ için $(I - \lambda_0 K)^q u = 0$ olan bütün $u \in C[a, b]$'lerin uzayıdır. @thm:fred-riesz gereğince boyutu sonludur ve $R$ kapalıdır. $\dim N$'ye $\lambda_0$'ın ve aynı zamanda $\mu_0 = \frac{1}{\lambda_0}$ özdeğerinin *katlılığı* deriz.

::: theorem thm:fdet-multiplicity (Bir sıfırın mertebesi) {lean="none: the library has no Fredholm determinants"}
$k$, $[a, b]^2$ üzerinde sürekli olsun ve $\lambda_0$ bir karakteristik değer olsun. $D$'nin $\lambda_0$ sıfırının mertebesi, şu uzayın boyutudur:
$$ N = \{ u \in C[a, b] : (I - \lambda_0 K)^p u = 0 \text{, en az bir üs için: } p \ge 1 \} . $$
:::

İspat planının dört adımı vardır:

1. $C[a, b] = N \oplus R$ diye ayırın; $P$, $R$ boyunca $N$ üzerine izdüşüm olsun.
2. $K = PK + (I - P)K$ diye ayırın. Birinci parçanın çekirdeği dejeneredir ve iki parçanın çarpımı 0'dır.
3. Demek ki çarpım kuralı gereğince $D$ iki determinantın bir çarpımıdır.
4. Birinci çarpan $(1 - \lambda/\lambda_0)^{\dim N}$'dir ve ikincisi $\lambda_0$'da 0 değildir.

::: proof
*Adım 1.* $S = (I - \lambda_0 K)^p$ yazın. $x \in N \cap R$ ise $x = Sy$ ve $S^2 y = 0$'dır. Demek ki $y \in \ker S^2 = \ker S$ ve $x = 0$'dır. Herhangi bir $x$ için $Sx \in R = \operatorname{ran} S^2$'dir, dolayısıyla bir $y$ için $Sx = S^2 y$'dir. O zaman $x - Sy \in \ker S = N$ ve $x = (x - Sy) + Sy$'dir. Demek ki $C[a, b] = N \oplus R$'dir. $P$, $R$ boyunca $N$ üzerine izdüşüm olsun. Bu izdüşüm sınırlıdır: $R$ kapalı olduğundan sınırlı olan $C[a, b] \to C[a, b]/R$ bölüm dönüşümü ile sonlu boyutlu uzayların birebir örten $N \to C[a, b]/R$ dönüşümünün tersinin bileşkesidir. $K$ operatörü $S$ ile değişmelidir, dolayısıyla $N$'yi $N$'nin içine ve $R$'yi $R$'nin içine gönderir. Buradan $PK = KP$'dir.

*Adım 2.* $e_1, \dots, e_m$, $N$'nin bir tabanı olsun, dolayısıyla $m = \dim N$'dir ve $C[a, b]$ üzerinde sınırlı doğrusal $f_i$ fonksiyonelleriyle $Pu = \sum_i f_i(u) \, e_i$ yazın. $y \mapsto k(\cdot, y)$ fonksiyonu, $[a, b]$'den $C[a, b]$ uzayına sürekli bir dönüşümdür. Demek ki $Ku = \int_a^b k(\cdot, y) u(y) \, dy$ integrali, $C[a, b]$'nin normunda sonlu toplamların bir limitidir ve $f_i$ integralin içine alınabilir:
$$ PKu = \sum_{i=1}^m e_i \int_a^b \beta_i(y) \, u(y) \, dy , \qquad \beta_i(y) = f_i \big( k(\cdot, y) \big) . $$
$\beta_i$ fonksiyonları süreklidir. Demek ki $A = PK$'nin, sürekli fonksiyonlarla, dejenere $a(x, y) = \sum_i e_i(x) \, \beta_i(y)$ çekirdeği, $B = K - PK = (I - P)K$'nin ise sürekli $b = k - a$ çekirdeği vardır. $K$ ve $P$ değişmeli olduğundan $AB = PK(I - P)K = P(I - P)K^2 = 0$'dır. $AB$'nin çekirdeği süreklidir ve operatörü 0'dır. Demek ki çekirdek 0'dır.

*Adım 3.* Her $\lambda$ için $(I - \lambda A)(I - \lambda B) = I - \lambda A - \lambda B + \lambda^2 AB = I - \lambda K$'dir. @thm:fdet-product gereğince
$$ D_k(\lambda) = D_a(\lambda) \, D_b(\lambda) . $$

*Adım 4.* @eq:fdet-degenerate-determinant gereğince, $A'_{ij} = \int \beta_i e_j = f_i(Ke_j)$ matrisiyle $D_a(\lambda) = \det(I - \lambda A')$'dür. Bu, $e_1, \dots, e_m$ tabanında, $K$'nin $N$'ye kısıtlanmasının matrisidir. $N$ üzerinde $(I - \lambda_0 K)^p = 0$'dır, dolayısıyla $A'$'nün tek özdeğeri $\frac1{\lambda_0}$'dır ve $D_a(\lambda) = (1 - \lambda/\lambda_0)^m$'dir.

$D_b(\lambda_0) = 0$ olduğunu varsayalım. @thm:fdet-zeros gereğince $u = \lambda_0 B u = \lambda_0 (I - P)Ku$ olan bir $u \ne 0$ vardır. Demek ki $u$, $I - P$'nin görüntü kümesindedir; bu küme $R$'dir ve $Pu = 0$'dır. O zaman $PKu = KPu = 0$ ve $u = \lambda_0 K u$'dur. Demek ki $u \in N \cap R = \{0\}$'dır ve bu bir çelişkidir. Buradan $D_b(\lambda_0) \ne 0$'dır ve $D_k$'nin $\lambda_0$ sıfırının mertebesi $m$'dir.
:::

Demek ki $D$'nin, her biri mertebesi kadar yinelenen sıfırları $\frac{1}{\mu_j}$ sayılarıdır; burada $\mu_j$'ler, $K$'nin, her biri katlılığı kadar yinelenen, 0'dan farklı özdeğerleridir.

$N$ uzayları $L^2[a, b]$'de aynıdır. Binom formülü gereğince $(I - \lambda_0 K)^p = I - \tilde K$'dir; burada $\tilde K$'nin çekirdeği süreklidir. Demek ki $u = \tilde K u$ olan her $u \in L^2[a, b]$ süreklidir. $K$'nin özdeğerlerinden ve onların katlılıklarından, uzayı seçmeden söz edebiliriz.

::: example ex:fdet-double-zero (Bir çözümlü çift katlı sıfır)
$[0, 1]$ üzerinde $\varphi_1(x) = 1$ ve $\varphi_2(x) = \sqrt2 \cos \pi x$ olsun. Bunlar ortonormaldir: $\int \varphi_i \varphi_j = \delta_{ij}$. Gerçek bir $\varepsilon$ sayısı için şöyle olsun:
$$ k_\varepsilon(x, y) = \varphi_1(x) \varphi_1(y) + \varphi_2(x) \varphi_2(y) + \varphi_1(x) \varphi_2(y) + \varepsilon \, \varphi_2(x) \varphi_1(y) . $$
$\varphi_1, \varphi_2$ tabanında operatörün matrisi $\begin{bmatrix} 1 & 1 \\ \varepsilon & 1 \end{bmatrix}$'dir, dolayısıyla $D(\lambda) = (1 - \lambda)^2 - \varepsilon \lambda^2$'dir.

$\varepsilon = 0$ için $\lambda = 1$'de çift katlı bir sıfır vardır. $u = Ku$ denkleminin yalnızca $u = c\varphi_1$ çözümleri vardır. Ama $(I - K)^2 \varphi_2 = 0$'dır, dolayısıyla $N$'yi $\varphi_1$ ve $\varphi_2$ gerer ve boyutu 2'dir. $\varepsilon > 0$ için çift katlı sıfır, $\frac{1}{1 \pm \sqrt\varepsilon}$ sıfırlarına ayrılır. Çekirdekteki $\varepsilon = 0.01$ büyüklüğünde bir değişiklik sıfırları yaklaşık $0.1$ kaydırır. $\varepsilon < 0$ için iki sıfır gerçek değildir (@fig:fdet-multiplicity).
:::

::: figure fig:fdet-multiplicity {fig=n24-fdet-multiplicity width=0.78}
@ex:fdet-double-zero örneğinin $D(\lambda) = (1 - \lambda)^2 - \varepsilon\lambda^2$ determinantı, $\lambda = 1$ yakınında. Düz çizgi: $\varepsilon = 0$, çift katlı bir sıfır. Kesikli: $\varepsilon = 0.01$, $0.909$ ve $1.111$ yakınında iki sıfır. Noktalı: $\varepsilon = -0.01$, gerçek sıfır yok.
:::

::: check chk:fdet-products
1. $a$, $D_a(1) \ne 0$ olan sürekli bir çekirdek olsun. Sürekli bir $b$ çekirdeğiyle $(I - A)^{-1} = I - B$ olduğunu ve $D_b(1) = \frac{1}{D_a(1)}$ olduğunu gösterin.
2. $k$ sürekli, gerçek ve simetrik olsun. $(I - \lambda_0 K)^2 u = 0$'ın $(I - \lambda_0 K)u = 0$ gerektirdiğini gösterin. Bu durumda $D$'nin bir sıfırının mertebesi nedir?
3. $[0, 2\pi]$ üzerinde $k(x, y) = \cos(x - y)$ için $N$'yi ve $D$'nin sıfırının mertebesini bulun.
:::
