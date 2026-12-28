---
title: Doğrusal dönüşümler
source: content/A1-linear-algebra/06-linear-maps/01-maps-and-examples.md
source_hash: "101955f2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $A$ matrisi her $\mathbf{x}$ vektörünü $A\mathbf{x}$ vektörüne dönüştürür ve @prop:mulvec-linear gereğince toplamları ve katları korur. @rem:every-linear-map içinde bunun karşıtını gördük: toplamları ve katları koruyan, $\mathbb{R}^n$'den $\mathbb{R}^m$'ye giden her dönüşüm bir matristen gelir. Bölüm 4, polinomlar, matrisler ve fonksiyonlar gibi çok daha fazla vektör uzayı getirdi. Bu uzaylar arasında toplamları ve katları koruyan dönüşümler bu bölümün konusudur.

::: definition def:linear-map (Doğrusal dönüşüm)
$V$ ve $W$ vektör uzayları olsun. $V$'den $W$'ye bir $T$ dönüşümü, $V$'nin bütün $\mathbf{u}$, $\mathbf{v}$ vektörleri ve her $c$ sayısı için
$$ T(\mathbf{u} + \mathbf{v}) = T\mathbf{u} + T\mathbf{v} \qquad \text{ve} \qquad T(c\mathbf{v}) = c\,T\mathbf{v} $$
oluyorsa bir **doğrusal dönüşüm** (linear map) olarak adlandırılır.
:::

$T \colon V \to W$ yazarız. $V$ uzayı $T$'nin [tanım kümesi]{.idx}, $W$ ise [değer kümesi]{.idx}dir. $T$'nin $\mathbf{v}$ noktasındaki değerini $T\mathbf{v}$ ya da $T(\mathbf{v})$ ile yazarız ve ona $\mathbf{v}$'nin $T$ altındaki görüntüsü deriz. Bir $V$ uzayından kendisine giden doğrusal dönüşüme $V$ üzerinde bir [doğrusal operatör]{.idx} ya da kısaca operatör denir. Bazı kitaplar doğrusal dönüşüm yerine lineer dönüşüm der. İki ad aynı şeyi anlatır.

İki kural şunu söyler: önce birleştirip sonra $T$'yi uygulamakla, önce $T$'yi uygulayıp sonra birleştirmek arasında fark yoktur. Bunlardan üç kural daha çıkar.

::: proposition prop:linear-map-rules (Doğrusal dönüşümler için kurallar)
$T \colon V \to W$ doğrusal olsun. O zaman $V$'nin her $\mathbf{v}$ vektörü için $T\mathbf{0} = \mathbf{0}$ ve $T(-\mathbf{v}) = -T\mathbf{v}$ olur. $V$'nin $\mathbf{v}_1, \dots, \mathbf{v}_n$ vektörleri ve $c_1, \dots, c_n$ sayıları için
$$ T(c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n) = c_1\,T\mathbf{v}_1 + \dots + c_n\,T\mathbf{v}_n . $$ {#eq:linear-combination-map}
:::

::: proof
@prop:scalar-rules gereğince $V$ içinde $\mathbf{0} = 0\mathbf{0}$ olur, dolayısıyla $T\mathbf{0} = T(0\mathbf{0}) = 0\,T\mathbf{0} = \mathbf{0}$ elde edilir. Burada $W$ içinde yine @prop:scalar-rules kullanılır. Aynı biçimde $-\mathbf{v} = (-1)\mathbf{v}$ olduğundan $T(-\mathbf{v}) = (-1)T\mathbf{v} = -T\mathbf{v}$ olur. @eq:linear-combination-map için $n$ üzerinden tümevarım kullanırız. $n = 1$ için bu, doğrusallığın ikinci kuralıdır. $n > 1$ için birinci kural son terimi ayırır: $T(\sum_{i<n} c_i\mathbf{v}_i + c_n\mathbf{v}_n) = T(\sum_{i<n} c_i\mathbf{v}_i) + T(c_n\mathbf{v}_n)$. Tümevarım birinci parçayı $\sum_{i<n} c_i\,T\mathbf{v}_i$ biçimine, ikinci kural da ikinci parçayı $c_n\,T\mathbf{v}_n$ biçimine getirir.
:::

::: lean prop:linear-map-rules
:::

Demek ki bir doğrusal dönüşüm her doğrusal bileşimi, görüntülerin aynı bileşimine gönderir. Bölümün tamamının kullandığı özellik budur. $T\mathbf{0} = \mathbf{0}$ testi, bir dönüşümün doğrusal olmadığını görmenin de hızlı bir yoludur.

## Örnekler

Doğrusal dönüşümler matematiğin her yerindedir. İşte bu bölümün yeniden kullandıkları.

::: example ex:linear-map-examples (Doğrusal dönüşümler)
1. Her $m \times n$ boyutlu $A$ matrisi, @prop:mulvec-linear gereğince $\mathbb{R}^n$'den $\mathbb{R}^m$'ye giden $\mathbf{x} \mapsto A\mathbf{x}$ doğrusal dönüşümünü verir. Matris için de bu dönüşüm için de aynı $A$ harfini kullanırız.
2. [Sıfır dönüşümü]{.idx} her vektörü $\mathbf{0}$'a gönderir. [Birim dönüşüm]{.idx} $I \colon V \to V$ her vektörü kendisine gönderir. Bir $c$ sayısı için $\mathbf{v} \mapsto c\mathbf{v}$ dönüşümü de doğrusaldır.
3. $D \colon \mathcal{P}_n \to \mathcal{P}_n$, $Dp = p'$ türevi doğrusaldır, çünkü $(p + q)' = p' + q'$ ve $(cp)' = cp'$. Örneğin $D(1 + 4x - x^3) = 4 - 3x^2$.
4. 0'dan başlayan integral, $(Jp)(x) = \int_0^x p(t)\,dt$ ile tanımlı $J \colon \mathcal{P}_n \to \mathcal{P}_{n+1}$ dönüşümüdür. İntegraller toplamları ve katları koruduğu için doğrusaldır. Örneğin $J(1 + 2x) = x + x^2$.
5. Bir $a$ sayısı seçin. $a$ noktasında [değerlendirme]{.idx}, $\mathcal{P}_n \to \mathbb{R}$, $p \mapsto p(a)$ dönüşümüdür. Doğrusaldır, çünkü $(p + q)(a) = p(a) + q(a)$ ve $(cp)(a) = c\,p(a)$.
6. Devrik alma $A \mapsto A^{\mathsf T}$, $\mathbb{R}^{m \times n}$'den $\mathbb{R}^{n \times m}$'ye giden doğrusal bir dönüşümdür. Bir kare matrisin köşegen elemanlarının toplamı olan iz, $A \mapsto \operatorname{tr} A$, $\mathbb{R}^{n \times n}$'den $\mathbb{R}$'ye giden doğrusal bir dönüşümdür.
7. $(a_1, a_2, a_3, \dots)$ sayı dizilerinin uzayında, [sola kaydırma]{.idx} $L(a_1, a_2, a_3, \dots) = (a_2, a_3, a_4, \dots)$ ve [sağa kaydırma]{.idx} $R(a_1, a_2, a_3, \dots) = (0, a_1, a_2, \dots)$ doğrusaldır.
:::

Her durumda kontrol aynıdır: iki kuralın solundaki işlem eleman eleman ya da terim terim yapıldığı için toplamlara ve katlara uyar. Türev ve integral için kurallar, analizdeki toplam kuralı ve sabit çarpan kuralıdır. Doğrusal cebir bu eski kurallara tek bir ad verir.

## Doğrusal olmayan dönüşümler

Çoğu dönüşüm doğrusal değildir. @fig:not-linear, doğrusal olmayan iki düzlem dönüşümünü gösteriyor. $\mathbf{t} \ne \mathbf{0}$ olmak üzere $\mathbf{v} \mapsto \mathbf{v} + \mathbf{t}$ ötelemesi orijini oynatır, bu yüzden $T\mathbf{0} = \mathbf{0}$ koşulunu bozar. $(x, y) \mapsto (x, y + x^2/4)$ dönüşümü orijini korur ama doğruları parabollere eğer. Bir doğrusal dönüşüm, $\mathbf{p} + t\mathbf{d}$ doğrusunu $T\mathbf{p} + t\,T\mathbf{d}$ noktalarının kümesine gönderir. Bu küme bir doğrudur ya da $T\mathbf{d} = \mathbf{0}$ ise tek bir noktadır.

::: figure fig:not-linear {fig=a1-not-linear width=0.95}
Doğrusal olmayan iki düzlem dönüşümü; her biri kare ızgaranın görüntüsüyle çizildi. (a) $(1, 0.5)$ kadar öteleme ızgarayı kare tutar ama noktayla gösterilen orijini oynatır. (b) $(x, y) \mapsto (x, y + x^2/4)$ dönüşümü orijini korur ama yatay ızgara doğrularını parabollere eğer.
:::

::: example ex:not-linear (Doğrusal olmayan üç dönüşüm)
$\mathbb{R}$'den $\mathbb{R}$'ye giden $f(x) = x^2$ dönüşümü doğrusal değildir: $f(1 + 1) = 4$ ama $f(1) + f(1) = 2$. $\mathbb{R}^2$'den kendisine giden $T(x, y) = (xy, x)$ dönüşümü doğrusal değildir: $T(2(1, 1)) = (4, 2)$ ama $2T(1, 1) = (2, 2)$. $\mathcal{P}_2$'den kendisine giden $p \mapsto p + 1$ dönüşümü doğrusal değildir, çünkü sıfır polinomunu $1$'e gönderir.
:::

::: pitfall pit:affine-not-linear
Okulda grafiği bir doğru olduğu için $f(x) = mx + b$ fonksiyonuna doğrusal denir. Doğrusal cebirde bu fonksiyon yalnızca $b = 0$ iken doğrusaldır, çünkü $f(0) = b$. $b \ne 0$ için bu bir [afin dönüşüm]{.idx}dür: doğrusal bir dönüşümün ardından bir öteleme. @sec:graphics, afin dönüşümlerin matrislerle nasıl ele alınacağını gösterir.
:::

::: pitfall pit:one-rule-not-enough
@def:linear-map içindeki iki kuralın ikisi de gereklidir. Gerçek küpkök ile $\mathbb{R}^2$'den $\mathbb{R}$'ye giden $T(x, y) = (x^3 + y^3)^{1/3}$ dönüşümü her $c$ için $T(c\mathbf{v}) = c\,T\mathbf{v}$ koşulunu sağlar. Ama $T(1, 0) + T(0, 1) = 2$ iken $T(1, 1) = 2^{1/3}$ olur. Yani doğrusal değildir.
:::

## Bileşke

$T \colon V \to W$ ve $S \colon W \to U$ ise önce $T$'yi, sonra $S$'yi uygulayabiliriz. Sonuç, $S \circ T \colon V \to U$, $(S \circ T)\mathbf{v} = S(T\mathbf{v})$ olan [bileşke]{.idx}dir. $S \circ T$ yerine çoğu kez $ST$ yazarız. Matrislerde olduğu gibi $ST$ şu demektir: önce $T$, sonra $S$.

::: proposition prop:composition-linear (Bileşke)
$T \colon V \to W$ ve $S \colon W \to U$ doğrusal ise $S \circ T$ doğrusaldır.
:::

::: proof
$V$'nin $\mathbf{u}$, $\mathbf{v}$ vektörleri için, önce $T$'nin sonra $S$'nin doğrusallığı gereğince $S(T(\mathbf{u} + \mathbf{v})) = S(T\mathbf{u} + T\mathbf{v}) = S(T\mathbf{u}) + S(T\mathbf{v})$ olur. Aynı biçimde $S(T(c\mathbf{v})) = S(c\,T\mathbf{v}) = c\,S(T\mathbf{v})$.
:::

::: lean prop:composition-linear
:::

Matris dönüşümleri için @thm:product-composition, $A \circ B$'nin $AB$ dönüşümü olduğunu söyler. Başka uzaylarda bileşke yeni dönüşümler verir. $\mathcal{P}_n$ üzerinde $DJ$ bileşkesi birim dönüşümdür, çünkü $\int_0^x p$ ifadesinin türevi $p$'dir. Öbür sıra öyle değildir: $JD$, $p$'yi $p - p(0)$'a gönderir ve $JD(1 + x) = x$ olur. Doğrusal dönüşümlerin bileşkesi birleşmelidir, çünkü herhangi dönüşümlerin bileşkesi birleşmelidir, ama değişmeli değildir.

Doğrusal dönüşümler toplanabilir ve sayılarla çarpılabilir. $S, T \colon V \to W$ için $S + T$ toplamı $\mathbf{v} \mapsto S\mathbf{v} + T\mathbf{v}$ dönüşümüdür ve $cT$, $\mathbf{v} \mapsto c\,T\mathbf{v}$ dönüşümüdür. İkisi de doğrusaldır ve bu işlemlerle $V$'den $W$'ye giden doğrusal dönüşümler bir vektör uzayı oluşturur. Bu uzayı $\mathcal{L}(V, W)$ ile yazarız. Sıfır vektörü, sıfır dönüşümüdür. @exr:space-of-maps bu uzayın boyutunu bulur.

## Doğrusal dönüşümü bir taban belirler

Bir doğrusal dönüşüm büyük bir nesnedir: $V$'nin sonsuz çoklukta vektörünün her birinde bir değeri vardır. Ama @eq:linear-combination-map, birkaç vektördeki değerlerin diğerlerinin hepsini belirlediğini gösterir. $\mathbf{v}_1, \dots, \mathbf{v}_n$ vektörleri $V$'yi geriyorsa her $\mathbf{v}$ bir $\sum c_i\mathbf{v}_i$ bileşimidir ve $T\mathbf{v} = \sum c_i\,T\mathbf{v}_i$ olur. Bir [[basis|taban]] için değerleri ayrıca serbestçe seçebiliriz.

::: proposition prop:map-from-basis (Doğrusal dönüşümü bir taban belirler)
$\mathbf{v}_1, \dots, \mathbf{v}_n$ vektörleri $V$'nin bir tabanı olsun ve $\mathbf{w}_1, \dots, \mathbf{w}_n$ vektörleri $W$'nin herhangi vektörleri olsun. $i = 1, \dots, n$ için $T\mathbf{v}_i = \mathbf{w}_i$ olan tek bir $T \colon V \to W$ doğrusal dönüşümü vardır.
:::

::: proof
@prop:unique-combination gereğince $V$'nin her $\mathbf{v}$ vektörü, tek bir $c_i$ sayı listesi için $c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n$ olur. $T\mathbf{v} = c_1\mathbf{w}_1 + \dots + c_n\mathbf{w}_n$ olarak tanımlayın. O zaman $T\mathbf{v}_i = \mathbf{w}_i$ olur, çünkü $\mathbf{v}_i$ vektörünün $i$. yerdeki katsayısı 1, diğer yerlerde 0'dır. $\mathbf{u} = \sum a_i\mathbf{v}_i$ ve $\mathbf{v} = \sum c_i\mathbf{v}_i$ ise $\mathbf{u} + \mathbf{v} = \sum (a_i + c_i)\mathbf{v}_i$ olur, dolayısıyla $T(\mathbf{u} + \mathbf{v}) = \sum (a_i + c_i)\mathbf{w}_i = T\mathbf{u} + T\mathbf{v}$. Aynı biçimde $T(c\mathbf{v}) = c\,T\mathbf{v}$, yani $T$ doğrusaldır. $S$, $S\mathbf{v}_i = \mathbf{w}_i$ olan ikinci bir doğrusal dönüşümse @eq:linear-combination-map gereğince her $\mathbf{v}$ için $S\mathbf{v} = \sum c_i\,S\mathbf{v}_i = \sum c_i\mathbf{w}_i = T\mathbf{v}$ olur, yani $S = T$.
:::

::: lean prop:map-from-basis
:::

Taban her iki yarıda da gereklidir. $\mathbf{v}_i$ vektörleri $V$'yi germezse onların üzerindeki değerler $T$'yi belirlemez. Bağımlıysalar değerler serbestçe seçilemez: $\mathbf{v}_2 = 2\mathbf{v}_1$ için bir doğrusal dönüşümde $T\mathbf{v}_2 = 2\,T\mathbf{v}_1$ olmalıdır.

::: example ex:map-from-basis (Bir tabanda tanımlanan dönüşüm)
$\mathcal{P}_2$ üzerinde $1, x, x^2$ tabanıyla, $T1 = (1, 0)$, $Tx = (1, 1)$ ve $Tx^2 = (0, 2)$ olan $T \colon \mathcal{P}_2 \to \mathbb{R}^2$ doğrusal dönüşümünü arayın. @prop:map-from-basis gereğince tek bir tane vardır ve $T(a + bx + cx^2) = a(1, 0) + b(1, 1) + c(0, 2) = (a + b,\ b + 2c)$ olur. Örneğin $T(3 - x + x^2) = (2, 1)$.
:::

Bu kitabın Lean kütüphanesi, doğrusal dönüşümü @def:linear-map içindeki iki özelliğe sahip bir fonksiyon olarak tanımlar ve bunun Mathlib'in `IsLinearMap` kavramı olduğunu ispatlar. Mathlib, herhangi bir `K` cismi üzerinde doğrusallık ispatıyla gelen dönüşümlerin `V →ₗ[K] W` tipiyle çalışır ve kütüphane bu tipi @sec:kernel-and-image kısmından itibaren kullanır.

::: lean def:linear-map
:::

::: check chk:linear-maps
1. $\mathbb{R}^2$'den $\mathbb{R}^2$'ye giden şu dönüşümlerden hangileri doğrusaldır: $(x, y) \mapsto (y, x)$, $(x, y) \mapsto (x + 1, y)$, $(x, y) \mapsto (|x|, y)$, $(x, y) \mapsto (2x - y, 0)$?
2. $\mathbb{R}^2$'den $\mathbb{R}^2$'ye giden doğrusal bir $T$ dönüşümü için $T(1, 1) = (3, 1)$ ve $T(1, -1) = (1, -1)$ olsun. $T(2, 0)$ ve $T(0, 1)$ değerlerini bulun.
3. $p \mapsto xp$ dönüşümünün $\mathcal{P}_2$'den $\mathcal{P}_3$'e giden doğrusal bir dönüşüm olduğunu gösterin.
:::
