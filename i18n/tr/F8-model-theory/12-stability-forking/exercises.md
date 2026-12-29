---
title: "Alıştırmalar"
source: content/F8-model-theory/12-stability-forking/exercises.md
source_hash: "8a7cbdea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:stbl-four-integers {level=1}
$(\mathbb{Z}, <)$ içinde $x < y$ için, sekiz farklı tam sayı kullanan, uzunluğu $4$ olan bir merdiven bulun. Sonra uzunluğu $4$ olan her merdiven için şunu gösterin:
$$ b_1 \leq a_1 < b_2 \leq a_2 < b_3 \leq a_3 < b_4 \leq a_4 . $$
:::

::: exercise exr:stbl-divides {level=1}
Pozitif tam sayılarda “$x$, $y$'yi böler” formülünün sıralama özelliği taşıdığını gösterin. *İpucu.* $2$'nin kuvvetlerini kullanın.
:::

::: exercise exr:stbl-class-types {level=1}
$E$, $M$ üzerinde, hepsi sonsuz olan sonsuz sayıda sınıflı bir denklik bağıntısı ve $\varphi(x, y)$, $x \mathrel{E} y$ olsun. $A \subseteq M$ için $S_\varphi(A)$'yı betimleyin. Hangi sonsuz $A$ kümeleri için sonludur?
:::

::: exercise exr:stbl-half-graph {level=1}
Satırları $a_1, a_2, a_3$ ve sütunları $b_1, b_2, b_3$ olan yarı çizgenin tablosunu yazın. Sonra $\mathbb{Q}^2$ içinde bu tabloyu veren üç nokta ve üç $x_2 = y_1 x_1 + y_2$ doğrusu bulun.
:::

::: exercise exr:stbl-two-equations {level=2}
Sonsuz bir kümede $x = y$'nin en uzun merdiveninin uzunluğu $2$'dir. $x_1 = y_1 \vee x_2 = y_2$ formülünün en uzun merdivenlerini bulun. *İpucu.* Bir merdiven sonlu sayıda eleman kullanır. Bunları rasyonel sayılar olarak alın ve formülü tek bir denklem olarak yazın.
:::

::: exercise exr:stbl-parameters {level=2}
1. $(\mathbb{Q}, <)$ içinde $\varphi(x, y, z)$, $x = y \wedge y < z$ olsun. $\varphi$'nin $x$ nesnesi ve $(y, z)$ parametresiyle kararlı olduğunu, $(x, y)$ nesnesi ve $z$ parametresiyle ise sıralama özelliği taşıdığını gösterin.
2. $(\mathbb{Q}, <)$ içinde, sıralama özelliği taşıyan ve her sabit $c \in \mathbb{Q}$ için $\psi(x, y, c)$'nin kararlı olduğu bir $\psi(x, (y, z))$ formülü bulun.
:::

::: exercise exr:stbl-omega-stable {level=2}
@thm:stbl-stable-theories teoremini kullanmadan, ω-kararlı bir teoride her formülün kararlı olduğunu gösterin. *İpucu.* @lem:stbl-staircases lemmasını $(\mathbb{R}, <)$ sıralamasıyla kullanın.
:::

::: exercise exr:stbl-dense-types {level=2}
$S_1(\mathbb{Q})$ içindeki hangi tipler $(\mathbb{Q}, <)$ içinde tanımlanabilirdir? Bunların her biri için $d_p(x < y)$'yi verin.
:::

::: exercise exr:stbl-each-order {level=2}
$T$ kararlı olsun ve $(c_i)_{i \in I}$, bir modelde $A$ üzerinde ayırt edilemez olan sonsuz bir dizi olsun. Bu dizinin $A$ üzerinde her sırada ayırt edilemez olduğunu gösterin. *İpucu.* Bir formüldeki iki komşunun yerleri değiştirilemiyorsa, çift sıra numaralı $c_i$'leri nesne, tek sıra numaralıları parametre olarak kullanın.
:::

::: exercise exr:stbl-interval {level=2}
$T$, uç noktasız yoğun doğrusal sıralamaların teorisi, $A$ küçük bir küme ve $\mathbb{U}$ içinde $c < b$ olsun.

1. $x < b$'nin hiçbir küme üzerinde bölünmediğini gösterin.
2. $c < x < b$'nin, ancak ve ancak $A$'nın hiçbir $e$ elemanı $c \leq e \leq b$'yi sağlamıyorsa $A$ üzerinde bölündüğünü gösterin.
:::

::: exercise exr:stbl-vectors {level=2}
$T$, bir $K$ cismi üzerindeki sonsuz vektör uzaylarının teorisi, $M$ bir model ve $a$ ve $b$ sıralılar olsun. Bir $W$ alt uzayı için $\dim(a / W)$, $\langle a \rangle$, $a$'nın bileşenlerinin gerdiği uzay olmak üzere, $(W + \langle a \rangle) / W$'nin boyutu olsun. $a \mathrel{\perp\!\!\!\perp}_M b$'nin ancak ve ancak $\dim(a / M + \langle b \rangle) = \dim(a / M)$ ise geçerli olduğunu gösterin.
:::

::: exercise exr:stbl-integers {level=3}
$\mathcal{L}'$ dilinin $+$, $-$, $0$, $1$ sembolleri ve her $m \geq 1$ için tekli bir $D_m$ bağıntısı olsun; burada $D_m(x)$, $m$'nin $x$'i böldüğünü söyler. $T'$, $\mathbb{Z}$'nin $\mathcal{L}'$ içindeki teorisi olsun.

1. $T'$'nün niceleyicileri elediğini gösterin. *İpucu.* @thm:qelm-test teoremini kullanın. Formül, $k \neq 0$ olmak üzere $k x = a$ içeriyorsa öbür literalleri $k$ ile çarpın. Aksi hâlde kalanları kullanın.
2. $(\mathbb{Z}, +)$ teorisinin kararlı olduğunu gösterin.
3. $(\mathbb{Z}, +)$ teorisi için $S_1(\emptyset)$'nin $2^{\aleph_0}$ elemanı olduğunu gösterin. Sayılabilir bir $A$ kümesi için $S_1(A)$'nın kaç elemanı vardır?
:::

::: exercise exr:stbl-half-lines {level=2}
$(\mathbb{Q}, <)$ içinde $\{x : x < b\}$ yarı doğrularının ailesinin ve $\{x : c < x < b\}$ aralıklarının ailesinin VC boyutunu bulun. Sonlu bir VC boyutu merdivenler üzerinde bir sınır verir mi?
:::

::: exercise exr:stbl-saturated {level=3}
$T$ sayılabilir bir dilde kararlı ve $\kappa = (2^{\aleph_0})^+$ olsun.

1. $\kappa^{\aleph_0} = \kappa$ olduğunu gösterin. *İpucu.* $\mathbb{N}$'den $\kappa$'ya bir fonksiyon sınırlıdır.
2. $T$'nin büyüklüğü $\kappa$ olan doygun bir modeli olduğunu gösterin. *İpucu.* Uzunluğu $\kappa$ olan bir zincir kullanın.
:::

::: exercise exr:stbl-tree-height {level=3}
$\varphi(x, y)$ iki küme arasında bir bağıntı olsun.

1. $p, q \geq 1$ olsun. Yüksekliği $p + q - 1$ olan dolu bir ikili ağacın düğümleri kırmızı ya da mavidir. Yüksekliği $p$ olan kırmızı bir alt ağaç ya da yüksekliği $q$ olan mavi bir alt ağaç olduğunu gösterin. Alt ağacın bir $s$ düğümünün altındaki iki parçası, büyük ağaçta $s0$ ve $s1$'in altında olmak zorundadır.
2. $n \geq 1$ üzerinde tümevarımla, yüksekliği $2^n - 1$ olan bir φ-ağacının, uzunluğu $n$ olan bir merdiven verdiğini gösterin. *İpucu.* “Hayır” ile başlayan bir yol için bir $a$ çözümü alın ve bu yarıdaki $b_s$ düğümlerini $\varphi(a, b_s)$'nin doğruluğuna göre boyayın.
:::

::: exercise exr:stbl-ordered-tuples {level=2}
$\mathfrak{M} \models T$ olsun. $e$ bir parametre sıralısı olmak üzere bir $\rho(x, x', e)$ formülünün, $M$ içindeki sıralıların sonsuz bir $X$ kümesi üzerinde kesin bir doğrusal sıralama tanımladığını varsayalım. $X$ kümesi tanımlanabilir olmayabilir. $T$'nin kararlı olmadığını gösterin. Tersine, $T$ kararlı olmasın. $T$'nin bir modelinde böyle, parametresiz bir formül bulun.
:::

::: exercise exr:stbl-dividing-line {level=4}
$\varphi(x, y)$ sıralama özelliği taşısın ve bağımsızlık özelliği taşımasın. Dört adım, $T$'nin kesin sıralama özelliği taşıdığını gösterir.

1. $i \in \mathbb{Q}$ için, $\varphi(a_i, b_j)$ ancak ve ancak $i < j$ ise doğru olacak biçimde, $a_i b_i$ sıralılarından oluşan ayırt edilemez bir dizi alın. $S \subseteq \{1, \dots, n\}$ için $\Psi_S(y)$, $\varphi(a_i, y)$'nin $i \in S$ için doğru, öbür $i \leq n$ için yanlış olduğunu söylesin. $\Psi_S$ formülünün çözümü olmayacak biçimde bir $n$ ve bir $S$ bulunduğunu, $0 \leq m \leq n$ ile $S = \{1, \dots, m\}$ ise $\Psi_S$'nin bir çözümü olduğunu gösterin.
2. $r \notin S$ ve $r + 1 \in S$ olan öyle $S$ ve $r$ bulun ki $\Psi_S$'nin çözümü olmasın, ama $S'$, $r + 1$'in yerine $r$'yi içeren küme olmak üzere $\Psi_{S'}$'nün bir çözümü olsun.
3. $\theta(y)$, $\Psi_S$'nin $a_r$ ve $a_{r+1}$'siz parçası olsun. $r \leq s \leq r + 1$ olan bir $s$ rasyonel sayısı için $D_s$, $\theta(y) \wedge \varphi(a_s, y)$'nin tanımladığı küme olsun. $s < t$ için $D_t \subsetneq D_s$ olduğunu gösterin.
4. Kesin sıralama özelliği taşıyan bir formül yazın.
:::

::: exercise exr:stbl-lean {level=2 lean=true}
Bir `r : α → β → Prop` bağıntısının uzunluğu `n` olan bir merdiveni olmasının ne demek olduğunu, indisler için `Fin n` ile, Lean'de tanımlayın. @prop:stbl-boolean önermesinin 1. ve 2. maddelerini onun için ispatlayın. *İpucu.* `Fin.rev` sırayı tersine çevirir.
:::

## Konuşalım

- Arkadaşınız şöyle diyor: “Hiçbir formül model üzerinde bir doğrusal sıralama tanımlamıyorsa bir teori kararlıdır.” Bu bölümün hangi örneği buna cevap verir?
- *Öğretin.* Bir noktalar ve doğrular tablosunda neden dört basamaklı bir merdiven olmadığını, noktalar ve doğrularla açıklayın.
- $\mathbb{Q}$'nun üstündeki tipin mirasçısı ile komirasçısını karşılaştırın. İkisinden hangisine $b$'den bağımsız derdiniz ve kararlı bir teoride neden böyle bir seçim ortaya çıkmaz?
