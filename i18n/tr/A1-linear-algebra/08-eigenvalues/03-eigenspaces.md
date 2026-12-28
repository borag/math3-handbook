---
title: Özuzaylar
source: content/A1-linear-algebra/08-eigenvalues/03-eigenspaces.md
source_hash: "11e5d8da"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şu matrisi alın:
$$ B = \begin{bmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{bmatrix} . $$
Her satırın toplamı 4 olduğu için $B(1, 1, 1) = (4, 4, 4)$ olur ve $(1, 1, 1)$, 4 özdeğerine ait bir özvektördür. Şimdi $x + y + z = 0$ koşulunu sağlayan herhangi bir $\mathbf{x} = (x, y, z)$ alın. $B\mathbf{x}$ vektörünün 1. satırı $2x + y + z = x + (x + y + z) = x$ olur ve 2. ile 3. satırlar da aynı biçimde $y$ ve $z$ verir. Böylece $x + y + z = 0$ düzlemindeki her vektör için $B\mathbf{x} = \mathbf{x}$ olur. 1 özdeğerinin bir düzlem dolusu özvektörü vardır, 4 özdeğerinin ise bir doğrusu vardır. Bu kısım bu kümelere ad verir ve birbirleriyle nasıl uyum içinde olduklarını gösterir.

## Tanım

Sabit bir $\lambda$ özdeğeri için özvektörler, $(A - \lambda I)\mathbf{v} = \mathbf{0}$ denkleminin sıfırdan farklı çözümleridir. Bir homojen denklem sisteminin çözümleri [[null-space|sıfır uzayı]] oluşturur ve bu bir [[subspace|alt uzay]]dır. Sıfır vektörü bu uzaydadır, ama bir özvektör değildir.

::: definition def:eigenspace (Özuzay)
$\lambda$, $n \times n$ boyutlu $A$ matrisinin bir özdeğeri olsun. $A$'nın $\lambda$ için **özuzay**ı (eigenspace) şudur:
$$ E_\lambda(A) = N(A - \lambda I) = \{ \mathbf{v} \in \mathbb{R}^n : A\mathbf{v} = \lambda\mathbf{v} \} . $$ {#eq:eig-eigenspace}
Bu, $\lambda$ için özvektörlerin ve $\mathbf{0}$'ın kümesidir. Matris belli olduğunda $E_\lambda$ yazarız.
:::

::: lean def:eigenspace
:::

$E_\lambda$ bir sıfır uzayı olduğu için $\mathbb{R}^n$'nin bir alt uzayıdır ve Bölüm 5'in yöntemleri bir taban bulur. $A - \lambda I$ matrisini indirgenmiş basamak biçimine getirin ve her serbest değişken için bir temel çözüm okuyun. Boyutu serbest değişkenlerin sayısıdır ve @thm:rank-nullity gereğince bu sayı $n - \operatorname{rank}(A - \lambda I)$ olur. $\lambda$ bir özdeğer olduğu için boyut en az 1'dir.

::: example ex:eig-eigenspaces-b ($B$ matrisinin özuzayları)
Yukarıdaki $B$ matrisi için @prop:eig-charpoly-coefficients şunu verir: $\operatorname{tr} B = 6$, 2 boyutlu esas minörler $3, 3, 3$ olup toplamları 9'dur ve $\det B = 4$'tür. Böylece $p_B(\lambda) = \lambda^3 - 6\lambda^2 + 9\lambda - 4 = (\lambda - 1)^2(\lambda - 4)$ olur ve özdeğerler 1 ile 4'tür.

$\lambda = 1$ için $B - I$ matrisinin üç satırı da $(1, 1, 1)$'dir. İndirgenmiş basamak biçiminde tek bir pivot ve $(1, 1, 1)$ satırı vardır, bu yüzden $y$ ve $z$ serbesttir. Temel çözümler $(-1, 1, 0)$ ve $(-1, 0, 1)$'dir ve
$$ E_1 = \operatorname{span}\{(-1, 1, 0), (-1, 0, 1)\} , $$
yani $x + y + z = 0$ düzlemi; boyutu 2'dir.

$\lambda = 4$ için
$$ B - 4I = \begin{bmatrix} -2 & 1 & 1 \\ 1 & -2 & 1 \\ 1 & 1 & -2 \end{bmatrix} \longrightarrow \begin{bmatrix} 1 & 0 & -1 \\ 0 & 1 & -1 \\ 0 & 0 & 0 \end{bmatrix} . $$
Burada $z$ serbesttir, temel çözüm $(1, 1, 1)$'dir ve $E_4$, $(1, 1, 1)$ noktasından geçen doğrudur. @fig:eigenspace-plane ile gösterildiği gibi bu doğru düzleme diktir. Düzlemdeki her vektör olduğu yerde kalır, doğrudaki her vektör ise 4 katına uzar.
:::

::: figure fig:eigenspace-plane {fig=a1-eigenspace-plane width=0.65}
$B$'nin iki özuzayı. Taralı $x + y + z = 0$ düzlemi $E_1$'dir ve $B$ burada her vektörü sabit tutar. $(1, 1, 1)$ noktasından geçen doğru $E_4$'tür ve $B$ burada vektörleri 4 katına uzatır. Oklar, düzlemdeki ve yerinde kalan bir $\mathbf{u}$ vektörünü, bir de $\mathbf{w} = (1, 1, 1)/2$ vektörünü ve görüntüsü $B\mathbf{w} = 4\mathbf{w}$'yi gösterir.
:::

::: example ex:eig-eigenspaces-shear (Küçük bir özuzay)
$S = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ kayması için tek özdeğer 1'dir ve bu, $p_S(\lambda) = (\lambda - 1)^2$ polinomunun çift katlı köküdür. Ama $S - I = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ matrisinin rankı 1'dir, bu yüzden $E_1$'in boyutu $2 - 1 = 1$ olur. Bu, $x$ eksenidir. Çift katlı bir kök, bir düzlem dolusu özvektör vaat etmez. @sec:multiplicities bu açığı inceler.
:::

::: example ex:eig-not-eigenspace (Bir karşı örnek)
$B$'nin bütün özvektörlerinin $\mathbf{0}$ ile birlikte oluşturduğu küme bir alt uzay değildir. Bu küme, $E_1$ düzleminin ve $E_4$ doğrusunun birleşimidir. $(-1, 1, 0)$ ve $(1, 1, 1)$ vektörleri bu kümededir ama toplamları $(0, 2, 1)$ kümede değildir, çünkü $B(0, 2, 1) = (3, 5, 4)$ vektörü $(0, 2, 1)$'in bir katı değildir. Her özuzay bir alt uzaydır. Birleşimleri değildir.
:::

## Farklı özdeğerlere ait özvektörler

$B$'nin $E_1$ düzlemi ile $E_4$ doğrusu yalnızca $\mathbf{0}$'da kesişir. Bu genel olarak doğrudur: sıfırdan farklı bir $\mathbf{v}$ vektörü, $\lambda \neq \mu$ için hem $E_\lambda$ hem $E_\mu$ içinde olamaz, çünkü o zaman $\lambda\mathbf{v} = A\mathbf{v} = \mu\mathbf{v}$ ve $(\lambda - \mu)\mathbf{v} = \mathbf{0}$ olurdu. Sonraki teorem çok daha fazlasını söyler. Farklı özdeğerlere ait özvektörler bağımsız yönleri gösterir.

::: theorem thm:eigenvectors-independent (Farklı özdeğerler bağımsız özvektörler verir)
$\mathbf{v}_1, \dots, \mathbf{v}_k$, $A$'nın $\lambda_1, \dots, \lambda_k$ özdeğerlerine ait özvektörleri olsun ve bu özdeğerler birbirinden farklı olsun. O zaman $\mathbf{v}_1, \dots, \mathbf{v}_k$ doğrusal bağımsızdır.
:::

::: proof
$k$ üzerinden tümevarım kullanırız. $k = 1$ için $\mathbf{v}_1$ listesi bağımsızdır, çünkü $\mathbf{v}_1 \neq \mathbf{0}$'dır.

$k \ge 2$ olsun ve önerme $k - 1$ özvektör için geçerli olsun. Şunu varsayın:
$$ c_1\mathbf{v}_1 + c_2\mathbf{v}_2 + \dots + c_k\mathbf{v}_k = \mathbf{0} . $$ {#eq:eig-indep-1}
$A$ ile çarpın. $A\mathbf{v}_i = \lambda_i\mathbf{v}_i$ olduğu için
$$ c_1\lambda_1\mathbf{v}_1 + c_2\lambda_2\mathbf{v}_2 + \dots + c_k\lambda_k\mathbf{v}_k = \mathbf{0} . $$
Bundan, @eq:eig-indep-1 denkleminin $\lambda_k$ katını çıkarın. Son terim yok olur:
$$ c_1(\lambda_1 - \lambda_k)\mathbf{v}_1 + \dots + c_{k-1}(\lambda_{k-1} - \lambda_k)\mathbf{v}_{k-1} = \mathbf{0} . $$
Tümevarım hipotezine göre $\mathbf{v}_1, \dots, \mathbf{v}_{k-1}$ bağımsızdır, bu yüzden her $c_i(\lambda_i - \lambda_k)$ katsayısı 0'dır. Özdeğerler farklı olduğu için $\lambda_i - \lambda_k \neq 0$ ve $i < k$ için $c_i = 0$ olur. O zaman @eq:eig-indep-1 denklemi $c_k\mathbf{v}_k = \mathbf{0}$ olur ve $\mathbf{v}_k \neq \mathbf{0}$ olduğu için $c_k = 0$ çıkar. Bütün katsayılar 0'dır.
:::

::: lean thm:eigenvectors-independent
:::

Teorem, her özdeğer için bir özvektörden söz eder. Bir özuzayın boyutu 2 ya da daha fazla olduğunda onun bütün tabanını kullanmak isteriz. Sonraki önerme buna izin verir.

::: proposition prop:eig-union-independent (Özuzayların tabanları birleşir)
$\lambda_1, \dots, \lambda_k$, $A$'nın farklı özdeğerleri olsun ve her $i$ için $\mathcal{B}_i$, $E_{\lambda_i}$'nin bir tabanı olsun. O zaman $\mathcal{B}_1, \dots, \mathcal{B}_k$ içindeki bütün vektörlerin listesi doğrusal bağımsızdır. Dolayısıyla $\dim E_{\lambda_1} + \dots + \dim E_{\lambda_k} \le n$ olur.
:::

::: proof
Bütün vektörlerin $\mathbf{0}$'a eşit olan bir doğrusal bileşimini alın. Terimleri özuzaya göre gruplayın: $\mathbf{w}_i$, bileşimin $\mathcal{B}_i$ vektörlerini kullanan kısmı olsun. O zaman $\mathbf{w}_i$, $E_{\lambda_i}$ içindedir ve
$$ \mathbf{w}_1 + \mathbf{w}_2 + \dots + \mathbf{w}_k = \mathbf{0} . $$
Bazı $\mathbf{w}_i$ vektörlerinin sıfır olmadığını varsayın. Bunların her biri $\lambda_i$ için bir özvektördür ve toplamları $\mathbf{0}$'dır. Bu, farklı özdeğerlere ait özvektörler arasında, bütün katsayıları 1 olan bir bağımlılıktır ve @thm:eigenvectors-independent buna izin vermez. Demek ki her $\mathbf{w}_i = \mathbf{0}$'dır. Şimdi $\mathbf{w}_i$, $\mathcal{B}_i$ tabanının $\mathbf{0}$'a eşit olan bir bileşimidir, bu yüzden katsayıları 0'dır. Bütün katsayılar 0'dır.

$\mathbb{R}^n$ içindeki bağımsız bir listenin en fazla $n$ vektörü vardır. Bu da eşitsizliği verir.
:::

::: lean prop:eig-union-independent
:::

$B$ matrisi için $\{(-1, 1, 0), (-1, 0, 1)\}$ ve $\{(1, 1, 1)\}$ tabanları birleşerek üç bağımsız vektör, yani $\mathbb{R}^3$'ün bir tabanı olur. Bölüm 5'in diliyle, $E_{\lambda_1} + \dots + E_{\lambda_k}$ toplamı bir [[direct-sum|direkt toplam]]dır. Boyutların toplamı $B$'de olduğu gibi $n$ ettiğinde matrisin özvektörlerden oluşan bir tabanı vardır ve bu tabanın ne işe yaradığını @sec:diagonalization gösterir.

## Yöntem

Küçük bir $A$ matrisinin bütün özdeğerlerini ve özuzaylarını bulmak için:

1. $p_A(\lambda)$ polinomunu hesaplayın, örneğin @eq:eig-charpoly-small ile, ve köklerini bulun. Bunlar özdeğerlerdir.
2. Her $\lambda$ özdeğeri için $A - \lambda I$ matrisini indirgenmiş basamak biçimine getirin. En az bir serbest değişken olmalıdır. Hiç yoksa kök yanlıştır.
3. Her serbest değişken için bir temel çözüm okuyun. Bunlar $E_\lambda$'nın bir tabanını oluşturur.
4. Her tabandan bir vektörü kontrol edin: $A\mathbf{v}$, $\lambda\mathbf{v}$'ye eşit olmalıdır.

::: example ex:eig-method (Yöntem, $3 \times 3$ bir matriste)
$C = \begin{bmatrix} 3 & 0 & 0 \\ 1 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix}$ olsun. Matris alt üçgendir, bu yüzden @prop:eig-triangular gereğince özdeğerler 3, 2 ve 2'dir ve $p_C(\lambda) = (\lambda - 3)(\lambda - 2)^2$ olur.

$\lambda = 3$ için: $C - 3I = \begin{bmatrix} 0 & 0 & 0 \\ 1 & -1 & 0 \\ 0 & 0 & -1 \end{bmatrix}$. Satırlar $x = y$ ve $z = 0$ verir, bu yüzden $E_3$, $(1, 1, 0)$ noktasından geçen doğrudur. Kontrol: $C(1, 1, 0) = (3, 3, 0)$.

$\lambda = 2$ için: $C - 2I = \begin{bmatrix} 1 & 0 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix}$ matrisinin rankı 1'dir. Bu matris $x = 0$ verir ve $y$ ile $z$ serbesttir, bu yüzden $E_2$, $(0, 1, 0)$ ve $(0, 0, 1)$ vektörlerinin gerdiği düzlemdir. Kontrol: $C(0, 1, 0) = (0, 2, 0)$.

$(1, 1, 0)$, $(0, 1, 0)$ ve $(0, 0, 1)$ vektörleri $\mathbb{R}^3$'ün bir tabanını oluşturur.
:::

::: pitfall pit:eig-eigenspace-basis
$E_\lambda$'nın tabanı tek değildir. $B$'nin $E_1$ özuzayı için $(1, -1, 0)$ ve $(0, 1, -1)$ vektörleri aynı düzlemin başka bir tabanını oluşturur. Farklı özvektörler bulan iki kişi de haklı olabilir. Listeleri değil, gerilen uzayları karşılaştırın.
:::

::: pitfall pit:eig-wrong-root
$A - \lambda I$ matrisi $I$'ya indirgeniyorsa $\lambda$ bir özdeğer değildir ve $E_\lambda$ “yalnızca $\mathbf{0}$'dan oluşan uzay” da değildir. $p_A$ polinomunda ya da köklerinde bir hesap hatası vardır. 1. adıma dönün.
:::

::: check chk:eig-eigenspaces
1. $\begin{bmatrix} 5 & 0 \\ 0 & 5 \end{bmatrix}$ ve $\begin{bmatrix} 5 & 1 \\ 0 & 5 \end{bmatrix}$ matrislerinin özuzaylarını bulun.
2. $3 \times 3$ bir matrisin boyutu 2 olan üç özuzayı olabilir mi? Bir gerekçe verin.
3. $\mathbf{u}$ ve $\mathbf{v}$ vektörleri, $A$'nın 2 ve 7 özdeğerlerine ait özvektörleridir. $\mathbf{u} + \mathbf{v}$ bir özvektör müdür?
:::
