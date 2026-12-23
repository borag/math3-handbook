---
title: Bölüm uzayı
source: content/A2-advanced-linear-algebra/02-quotients/02-quo-quotient-space.md
source_hash: "8c65133b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$W$'nin yan kümeleri toplanabilir ve skalerlerle çarpılabilir. Bu kısım, işlemlerin temsilcilere bağlı olmadığını, böylece yan kümelerin bir vektör uzayı oluşturduğunu gösterir ve bu uzayda hesap yapmanın bir yolunu verir.

## Yan kümeler üzerindeki işlemler

Şunları tanımlayın:
$$ (u + W) + (v + W) = (u + v) + W , \qquad c(v + W) = cv + W . $$ {#eq:quo-operations}
Sağ taraflar $u$ ve $v$ temsilcilerini kullanır. Bir yan kümenin birçok temsilcisi vardır, bu yüzden başka bir seçimin aynı sonucu verdiğini kontrol etmeliyiz.

::: proposition prop:quo-well-defined (İşlemler iyi tanımlıdır)
$u + W = u' + W$ ve $v + W = v' + W$ ise, $(u + v) + W = (u' + v') + W$ olur ve her $c$ skaleri için $cu + W = cu' + W$ olur.
:::

::: proof
@prop:quo-coset-equal gereğince $u - u'$ ve $v - v'$, $W$ içindedir. O zaman $(u + v) - (u' + v') = (u - u') + (v - v')$ vektörü $W$ içindedir, çünkü $W$ toplamlar altında kapalıdır. Ayrıca $cu - cu' = c(u - u')$ vektörü de $W$ içindedir, çünkü $W$ katlar altında kapalıdır. @prop:quo-coset-equal bir kez daha uygulanırsa yan kümelerin eşit olduğu görülür.
:::

::: lean prop:quo-well-defined
:::

@fig:quo-coset-sum içindeki resim ispatı düzlemdeki bir $W$ doğrusu için gösteriyor. İki farklı temsilci seçimi $u + v$ ve $u' + v'$ gibi iki farklı vektör verir, ama ikisi de aynı paralel doğru üzerindedir.

::: figure fig:quo-coset-sum {fig=a2-quo-coset-sum width=0.8}
$(1, 1)$ ile gerilen $W$ doğrusunun $u + W$ ve $v + W$ yan kümelerinin toplanması. $u$, $v$ ve $u'$, $v'$ temsilcileri farklı toplamlar verir, ama $u + v$ ve $u' + v'$ aynı $(u + v) + W$ yan kümesi üzerinde durur.
:::

::: definition def:quo-quotient-space (Bölüm uzayı)
$W$'nin $V$ içindeki yan kümelerinin @eq:quo-operations işlemleriyle oluşturduğu kümeye **bölüm uzayı** (quotient space) denir ve $V/W$ ile gösterilir, “$V$ modulo $W$” diye okunur.
:::

::: lean def:quo-quotient-space
:::

Bir vektör uzayının sekiz kuralı (@def:vector-space) $V/W$ içinde de geçerlidir, çünkü $V$ içinde geçerlidir: yan kümeler için her kural, temsilciler için aynı kuraldır. $V/W$'nin sıfırı $0 + W = W$ yan kümesidir ve $v + W$'nin negatifi $-v + W$'dir. Şuna dikkat edin: ancak ve ancak $v$, $W$ içindeyse $v + W$ yan kümesi $V/W$'nin sıfırıdır.

::: definition def:quo-quotient-map (Bölüm dönüşümü)
$v$'yi $v + W$'ye götüren $q \colon V \to V/W$ dönüşümüne **bölüm dönüşümü** (quotient map) denir.
:::

::: lean def:quo-quotient-map
:::

@eq:quo-operations gereğince $q(u + v) = q(u) + q(v)$ ve $q(cv) = c\,q(v)$ olur, yani $q$ doğrusaldır. $q$ örtendir, çünkü her $v + W$ yan kümesi $q(v)$'dir, ve çekirdeği $W$'dir. Bu, F1'deki (@def:quotient-set) $u - v \in W$ bağıntısı için bölüm dönüşümüdür, ama bu kez doğrusal bir dönüşümdür.

## Bölüm uzayının bir tabanı

::: theorem thm:quo-dimension (Bir bölüm uzayının boyutu)
$(w_j)_{j \in J}$, $W$'nin bir tabanı olsun ve onu $V$'nin bir $(w_j)_{j \in J} \cup (v_k)_{k \in K}$ tabanına genişletin. O zaman $(v_k + W)_{k \in K}$ yan kümeleri $V/W$'nin bir tabanını oluşturur. Özel olarak, $V$ sonlu boyutluysa,
$$ \dim V/W = \dim V - \dim W . $$ {#eq:quo-dimension}
:::

::: proof
Böyle bir genişletme @thm:fld-basis-exists gereğince vardır. Yan kümeler $V/W$'yi gerer: her $v$ için $v = \sum a_j w_j + \sum b_k v_k$ yazılır; $q$ doğrusaldır ve her $w_j$ üzerinde sıfırdır, dolayısıyla $v + W = \sum b_k (v_k + W)$ olur. Yan kümeler bağımsızdır: $\sum b_k (v_k + W) = 0$ ise $\sum b_k v_k$, $W$ içindedir, yani bir $\sum a_j w_j$'ye eşittir. O zaman $\sum b_k v_k - \sum a_j w_j = 0$ ifadesi $V$'nin tabanının bir bileşimidir ve bütün $b_k$ sıfırdır. Farklı $k$ değerleri farklı yan kümeler verir, çünkü $k \neq l$ için $v_k - v_l$, $W$ içinde değildir.
:::

::: lean thm:quo-dimension
:::

$\mathbb{R}^3$ içindeki bir $W$ düzlemi için, $W$'nin $w_1$, $w_2$ tabanını düzlemin dışındaki bir $v_1$ vektörüyle genişletin. O zaman $\mathbb{R}^3/W$, tabanı $v_1 + W$ olan bir doğrudur ve her paralel düzlem tek bir $t$ için $t v_1 + W$ biçimindedir.

## F^n / W içinde hesap yapmak

$F^n/W$ içinde hesap yapmak için her yan kümeye bir ad gerekir. $W$, bir matrisin satır uzayı olsun ve matrisi indirgenmiş basamak biçimine getirin (@alg:fld-rref). Sıfırdan farklı $r_1, \dots, r_k$ satırları $W$'nin bir tabanını oluşturur, $r_i$ satırının $p_i$ pivot sütununda 1 vardır ve diğer satırlarda bu sütunda 0 vardır. $v$'den $v_{p_i} r_i$ çıkarmak $p_i$ elemanını sıfır yapar ve diğer pivot elemanlarını olduğu gibi bırakır.

::: algorithm alg:quo-normal-form (Bir alt uzaya göre normal biçim)
1. $W$'yi geren bir listeyi, sıfırdan farklı $r_1, \dots, r_k$ satırları ve $p_1, \dots, p_k$ pivot sütunlarıyla, indirgenmiş basamak biçimine getirin
2. $u = v$ olsun
3. $i = 1, \dots, k$ için
4. | $u$ yerine $u - u_{p_i} r_i$ koyun
5. $v$'nin normal biçimi olan $u$'yu döndürün
:::

```go file=examples/A2/quotient/quotient.go region=normal
for i, col := range w.Pivots {
    if f.IsZero(u[col]) {
        continue
    }
    c := f.Neg(u[col]) // subtract u[col] times basis row i
    for j := range u {
        u[j] = f.Add(u[j], f.Mul(c, w.Basis[i][j]))
    }
}
```

::: proposition prop:quo-normal-form (Normal biçim) {lean="none: the normal form uses the pivot columns of a basis of W in reduced row echelon form, which Mathlib does not have"}
$v$'nin normal biçimi $v + W$ içindedir ve her pivot sütununda sıfırdır. $u$ ve $v$ vektörleri ancak ve ancak normal biçimleri eşitse aynı yan kümededir.
:::

::: proof
Algoritma $W$'nin vektörlerini çıkarır, bu yüzden sonuç $v + W$ içindedir. $u$ ve $v$ aynı yan kümedeyse normal biçimleri $n_u$ ve $n_v$ de aynı yan kümededir ve $n_u - n_v$, $W$'nin, her pivot sütununda sıfır olan bir $\sum c_i r_i$ vektörüdür. Bu vektörün $p_i$ sütunundaki elemanı $c_i$'dir, dolayısıyla bütün $c_i$ sıfırdır ve $n_u = n_v$ olur. Tersine, eşit normal biçimler $u + W = n_u + W = n_v + W = v + W$ verir.
:::

Normal biçimin pivot olmayan elemanları, $v + W$'nin, $j$ bir pivot sütunu olmamak üzere $e_j + W$ yan kümelerinin oluşturduğu tabandaki koordinatlarıdır. Bu, $r_1, \dots, r_k$ vektörlerinin bu $e_j$ vektörleriyle genişletilmesi için @thm:quo-dimension içindeki tabandır. Basamak biçimi bilindikten sonra her vektör için maliyet $O(nk)$ işlemdir.

::: example ex:quo-normal-form-f5 (Beş elemanlı cisim üzerinde bir doğrunun yan kümeleri)
$\mathbb{F}_5^2$ içinde $W$, pivotu 1. sütunda olan $(1, 2)$ ile gerilen alt uzay olsun. $(x, y)$'nin normal biçimi $(x, y) - x(1, 2) = (0, y - 2x)$'tir. $(1, 4)$ ve $(3, 3)$ vektörlerinin normal biçimleri $(0, 4 - 2) = (0, 2)$ ve $(0, 3 - 6) = (0, 2)$'dir, yani aynı yan kümededirler. Gerçekten de farkları $(-2, 1) = (3, 1)$, $\mathbb{F}_5$ içinde $3 \cdot (1, 2)$'dir. Düzlemin 25 vektörü, her biri 5 vektörlü 5 yan kümeye ayrılır; her $y - 2x$ değeri için bir yan küme vardır, @fig:quo-normal-form içindeki resim bunu gösterir. $\mathbb{F}_5^2 / W$ bölüm uzayının $5 = 5^{2 - 1}$ elemanı vardır, @thm:quo-dimension tam bunu öngörür.
:::

::: figure fig:quo-normal-form {fig=a2-quo-normal-form width=0.7}
$\mathbb{F}_5^2$ içindeki 25 vektör, $(1, 2)$ ile gerilen $W$ doğrusuna göre ait oldukları yan kümeye göre renklendirilmiş. Siyah noktalar $W$'yi oluşturur. Her yan küme $x = 0$ sütununu tek bir vektörde keser; bu vektör onun normal biçimidir (daire içinde).
:::

::: check chk:quo-quotient-space
1. $\mathbb{R}^3$ içinde $W$, $(1, 1, 1)$ ile gerilen alt uzay olsun. $(2, 3, 5)$'in normal biçimini ve $\mathbb{R}^3/W$'nin boyutunu bulun.
2. $v$, $W$ içindeyken $v + W$ yan kümesi neden $V/W$'nin sıfırıdır?
:::
