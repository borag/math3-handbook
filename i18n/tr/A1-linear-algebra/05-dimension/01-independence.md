---
title: Doğrusal bağımsızlık
source: content/A1-linear-algebra/05-dimension/01-independence.md
source_hash: "edde4418"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'deki @ex:three-vectors içinde $\mathbf{w}_3$ vektörü, $\mathbf{w}_1$ ve $\mathbf{w}_2$ vektörlerinin bir bileşimiydi, bu yüzden onların germesine yeni bir yön eklemiyordu. Bunun olmadığını söylemenin iki yolu vardır. Birincisi: listedeki hiçbir vektör ötekilerin bir bileşimi değildir. İkincisi bütün vektörlere aynı anda bakar: $\mathbf{0}$ veren tek bileşim, bütün ağırlıkların 0 olduğu bileşimdir. Tanım olarak ikinci biçimi alırız, çünkü bu biçim vektörler bakımından simetriktir ve bir doğrusal denklem sistemine götürür.

::: definition def:linearly-independent (Doğrusal bağımsızlık)
$\mathbf{v}_1, \dots, \mathbf{v}_k$, bir $V$ vektör uzayının vektörleri olsun. Şu koşul sağlandığında bu vektörler **doğrusal bağımsız** (linearly independent) olur:
$$ c_1\mathbf{v}_1 + \dots + c_k\mathbf{v}_k = \mathbf{0} \quad\text{yalnızca şu durumda:}\quad c_1 = \dots = c_k = 0 . $$
Aksi hâlde vektörler doğrusal bağımlıdır: en az bir $c_i \neq 0$ ağırlığı olan bir bileşim $\mathbf{0}$ verir.
:::

Bütün ağırlıkları 0 olan bileşim her zaman $\mathbf{0}$ verir ve ona aşikâr bileşim deriz. Yani vektörler, $\mathbf{0}$ veren tek bileşim aşikâr bileşim olduğunda bağımsızdır. En az bir $c_i \neq 0$ olmak üzere $c_1\mathbf{v}_1 + \dots + c_k\mathbf{v}_k = \mathbf{0}$ bağıntısı, vektörler arasında bir bağımlılıktır. $k = 0$ olan boş liste bağımsızdır. Tek bir $\mathbf{v}$ vektörü ancak ve ancak $\mathbf{v} \neq \mathbf{0}$ olduğunda bağımsızdır, çünkü $c \neq 0$ ile $c\mathbf{v} = \mathbf{0}$ eşitliği $\mathbf{v} = \mathbf{0}$ verir (@prop:scalar-rules). İçinde $\mathbf{0}$ bulunan ya da bir vektörü iki kez içeren liste bağımlıdır: $1 \cdot \mathbf{0} = \mathbf{0}$ ve $1\mathbf{v} - 1\mathbf{v} = \mathbf{0}$.

::: proposition prop:independence-criterion (Bağımsızlık ve öteki vektörler)
$\mathbf{v}_1, \dots, \mathbf{v}_k$ vektörleri ancak ve ancak bunlardan biri ötekilerin bir doğrusal bileşimi olduğunda doğrusal bağımlıdır.
:::

::: proof
$c_i \neq 0$ olmak üzere $c_1\mathbf{v}_1 + \dots + c_k\mathbf{v}_k = \mathbf{0}$ olsun. Öteki terimleri sağ tarafa geçirin ve $c_i$'ye bölün:
$$ \mathbf{v}_i = -\frac{c_1}{c_i}\mathbf{v}_1 - \dots - \frac{c_k}{c_i}\mathbf{v}_k , $$
burada toplam, $\mathbf{v}_i$ içeren terimi dışarıda bırakır. Tersine, $\mathbf{v}_i = \sum_{j \neq i} d_j\mathbf{v}_j$ ise $\sum_{j \neq i} d_j\mathbf{v}_j - \mathbf{v}_i = \mathbf{0}$ bir bağımlılıktır ve $\mathbf{v}_i$ üzerindeki ağırlık $-1 \neq 0$'dır.
:::

::: lean prop:independence-criterion
:::

Önerme, bağımlı bir listenin her vektörünün ötekilerin bir bileşimi olduğunu söylemez. $\mathbb{R}^2$ içindeki $(1, 0)$, $(2, 0)$, $(0, 1)$ listesinde ilk iki vektör birbirinin katıdır ama $(0, 1)$, $(1, 0)$ ve $(2, 0)$ vektörlerinin bir bileşimi değildir. @fig:dependent-planar, her birinin öteki ikisinin bir bileşimi olduğu, düzlemin üç bağımlı vektörünü gösteriyor.

::: figure fig:dependent-planar {fig=a1-dependent-planar width=0.6}
$\mathbb{R}^2$ içinde üç bağımlı vektör: $\mathbf{w} = 2\mathbf{u} - \mathbf{v}$, yani $2\mathbf{u} - \mathbf{v} - \mathbf{w} = \mathbf{0}$. Kesikli çizgiler $\mathbf{w}$ vektörünü $2\mathbf{u}$ ve $-\mathbf{v}$ ile kurar.
:::

Sıradaki olgu, bağımsız listeleri birer vektör ekleyerek kurmanın aracıdır.

::: proposition prop:add-vector (Germenin dışından bir vektör eklemek)
$\mathbf{v}_1, \dots, \mathbf{v}_k$ doğrusal bağımsız olsun ve $\mathbf{w}$, $\operatorname{span}(\mathbf{v}_1, \dots, \mathbf{v}_k)$ içinde olmayan bir vektör olsun. O zaman $\mathbf{v}_1, \dots, \mathbf{v}_k, \mathbf{w}$ doğrusal bağımsızdır.
:::

::: proof
$c_1\mathbf{v}_1 + \dots + c_k\mathbf{v}_k + d\mathbf{w} = \mathbf{0}$ olsun. $d \neq 0$ ise $\mathbf{w} = -(c_1/d)\mathbf{v}_1 - \dots - (c_k/d)\mathbf{v}_k$ vektörü germenin içinde olur ve bu yanlıştır. Demek ki $d = 0$. O zaman $c_1\mathbf{v}_1 + \dots + c_k\mathbf{v}_k = \mathbf{0}$ olur ve $\mathbf{v}_i$ vektörlerinin bağımsızlığı $c_1 = \dots = c_k = 0$ verir.
:::

::: lean prop:add-vector
:::

## Yok etme ile test

$\mathbb{R}^m$ vektörleri için tanım, bir homojen sistem hakkında bir sorudur. $\mathbf{v}_1, \dots, \mathbf{v}_k$ vektörlerini $m \times k$ boyutlu bir $A$ matrisinin sütunları olarak yazın. O zaman $c_1\mathbf{v}_1 + \dots + c_k\mathbf{v}_k = A\mathbf{c}$ olur, yani bir bağımlılık, $A\mathbf{c} = \mathbf{0}$ denkleminin sıfırdan farklı bir çözümüdür.

::: proposition prop:independence-test (Yok etme ile test)
$m \times k$ boyutlu bir $A$ matrisinin sütunları ancak ve ancak $N(A) = \{\mathbf{0}\}$ olduğunda, yani $\operatorname{rank} A = k$ olduğunda ve $A$'nın her sütunu bir pivot sütunu olduğunda doğrusal bağımsızdır.
:::

::: proof
İlk iddia, önermeden önceki gözlemdir. @thm:rank-nullity gereğince $A\mathbf{c} = \mathbf{0}$ denkleminin $k - \operatorname{rank} A$ tane temel çözümü vardır ve her çözüm bunların bir bileşimidir. Demek ki $N(A) = \{\mathbf{0}\}$ olması ancak ve ancak hiç temel çözüm olmamasıyla, yani $\operatorname{rank} A = k$ olmasıyla mümkündür.
:::

::: lean prop:independence-test
:::

Hemen iki sonuç çıkar. $\mathbb{R}^m$ içindeki $m$'den fazla vektör her zaman bağımlıdır, çünkü o zaman $A$'nın satırlardan fazla sütunu vardır ve @cor:more-unknowns sıfırdan farklı bir çözüm verir. Ayrıca $\mathbb{R}^n$ içindeki $n$ vektör, @thm:invertible-elementary gereğince, ancak ve ancak kare $A$ matrisi tersinir olduğunda bağımsızdır.

::: example ex:four-columns-independence (Bölüm 2'nin matrisi)
@eq:free-example matrisinin $\mathbf{a}_1 = (1, 2, 1)$, $\mathbf{a}_2 = (3, 6, 3)$, $\mathbf{a}_3 = (0, 1, 2)$, $\mathbf{a}_4 = (2, 7, 8)$ sütunları bağımlıdır: $\mathbb{R}^3$ içinde dört vektör vardır. Temel çözümler iki bağımlılık verir: $-3\mathbf{a}_1 + \mathbf{a}_2 = \mathbf{0}$ ve $-2\mathbf{a}_1 - 3\mathbf{a}_3 + \mathbf{a}_4 = \mathbf{0}$. $\mathbf{a}_1$ ve $\mathbf{a}_3$ pivot sütunları bağımsızdır: bu iki sütunlu matris iki pivota indirgenir, çünkü onun $(1, 0)$ ve $(2, 1)$ satırlarında iki pivot zaten vardır.
:::

Test, @sec:span kısmında germeler için yaptığımız gibi katsayıları karşılaştırarak başka uzaylarda da işler.

::: example ex:independent-polynomials (Polinomlar ve fonksiyonlar)
1. $\mathcal{P}_2$ içindeki $1 + x$, $x + x^2$ ve $1 + x^2$ polinomları bağımsızdır. $a(1 + x) + b(x + x^2) + c(1 + x^2)$ bileşiminin katsayıları $a + c$, $a + b$ ve $b + c$'dir. Üçü de ancak $a = b = c = 0$ için 0 olur: birinci ile üçüncüyü toplayıp ikinciyi çıkarırsanız $2c = 0$ bulursunuz.
2. $1, x, \dots, x^n$ tek terimlileri $\mathcal{P}_n$ içinde bağımsızdır, çünkü bir polinom ancak bütün katsayıları 0 olduğunda sıfır polinomudur.
3. $\sin x$ ve $\cos x$ fonksiyonları $\mathcal{F}(\mathbb{R})$ içinde bağımsızdır. Her $x$ için $a\sin x + b\cos x = 0$ ise $x = 0$ için $b = 0$, $x = \pi/2$ için $a = 0$ bulunur.
4. $1$, $\cos^2 x$ ve $\sin^2 x$ fonksiyonları bağımlıdır, çünkü her $x$ için $\cos^2 x + \sin^2 x - 1 = 0$ olur.
:::

::: pitfall pit:pairwise
Üç vektör, aralarında paralel iki vektör bulunmasa da bağımlı olabilir. $(1, 0)$, $(0, 1)$ ve $(1, 1)$ vektörleri üç farklı yönü gösterir ve $(1, 0) + (0, 1) - (1, 1) = \mathbf{0}$ olur. Bağımsızlık, ikililerin değil, listenin bütününün özelliğidir.
:::

Bu kitabın Lean kütüphanesi, `v 0, ..., v (n-1)` listesi için bağımsızlığı metindeki gibi, `∑ i, c i • v i` bileşimiyle tanımlar ve bunun Mathlib'in `LinearIndependent` tanımı olduğunu ispatlar. @prop:independence-criterion, @prop:add-vector ve @prop:independence-test önermelerini ispatlar; sonuncusunu “$A$'nın sütunları ancak ve ancak $A\mathbf{x} = \mathbf{0}$ eşitliği $\mathbf{x} = \mathbf{0}$ olmasını zorunlu kıldığında bağımsızdır” biçiminde ispatlar.

::: lean def:linearly-independent
:::

::: check chk:independence
1. $(1, 2, 3)$, $(2, 3, 4)$ ve $(3, 4, 5)$ bağımsız mı? Değilse bir bağımlılık bulun.
2. $\mathbb{R}^2$ içinde $(1, t)$ ve $(t, 4)$ vektörleri hangi $t$ sayıları için bağımsızdır?
3. $\mathcal{P}_2$ içinde $x$, $x^2$ ve $x(x - 1)$ bağımsız mı?
:::
