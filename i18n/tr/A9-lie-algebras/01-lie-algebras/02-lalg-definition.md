---
title: "Tanım"
source: content/A9-lie-algebras/01-lie-algebras/02-lalg-definition.md
source_hash: "5f0f39d0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Lie cebirleri

Bu ciltte $k$ bir cisimdir. Bölüm 4'ten itibaren, bir kısım aksini söylemedikçe, $\mathbb{C}$'dir.

::: definition def:lalg-lie-algebra (Lie cebiri)
Bir $k$ cismi üzerinde bir $L$ vektör uzayına, parantez denen, $L \times L \to L$, $(x, y) \mapsto [x, y]$ çift doğrusal dönüşümüyle birlikte, bütün $x, y, z \in L$ için aşağıdakiler sağlanıyorsa bir **cisim üzerinde Lie cebiri** (Lie algebra over a field) denir:

1. $[x, x] = 0$;
2. $[x, [y, z]] + [y, [z, x]] + [z, [x, y]] = 0$.
:::

::: lean def:lalg-lie-algebra
:::

İkinci kural Jacobi özdeşliğidir. Kısaca Lie cebiri deriz ve aksini söylemedikçe boyutu sonludur. Birinci kural ters değişmeliliği verir: $[y, x] = -[x, y]$ elde etmek için $[x + y, x + y] = 0$ eşitliğini açın. $k$'nin karakteristiği $2$ değilse karşıtı da doğrudur, çünkü $[x, x] = -[x, x]$, $[x, x] = 0$ verir. Ters değişmelilikle birlikte Jacobi özdeşliği şu biçimi alır:
$$ [x, [y, z]] = [[x, y], z] + [y, [x, z]] . $$ {#eq:lalg-jacobi-leibniz}
Demek ki $z \mapsto [x, z]$ dönüşümü bir çarpım kuralına uyar. Kısım 1.6 böyle dönüşümlere [[lie-derivation>|türetme]] der.

::: pitfall
Karakteristik $2$'de ters değişmelilik birinci kuraldan daha zayıftır. $\mathbb{F}_2$ cismi üzerindeki $[x, y] = xy$ çarpımı $[y, x] = -[x, y]$ eşitliğini sağlar, çünkü $-1 = 1$'dir. Ama $[1, 1] = 1 \ne 0$'dır, dolayısıyla bu bir Lie cebiri değildir. Her karakteristikte aksiyom birinci kuraldır.
:::

Vektörel çarpımla birlikte $\mathbb{R}^3$, @prop:cross-rules ve @eq:lalg-cross-jacobi gereğince bir gerçek Lie cebiridir. $n \times n$ matrisler, $[X, Y] = XY - YX$ ile, her cisim üzerinde bir Lie cebiri oluşturur.

::: definition def:lalg-abelian (Değişmeli Lie cebiri)
Bütün $x, y \in L$ için $[x, y] = 0$ ise $L$ Lie cebirine **değişmeli Lie cebiri** (abelian Lie algebra) denir.
:::

::: lean def:lalg-abelian
:::

Boyutu $1$ olan her Lie cebiri değişmelidir, çünkü $[ax, bx] = ab[x, x] = 0$'dır.

## Yapı sabitleri

::: definition def:lalg-structure-constants (Yapı sabitleri)
$x_1, \dots, x_n$ bir $L$ Lie cebirinin bir tabanı olsun. $1 \le i, j \le n$ için $[x_i, x_j] = \sum_{k=1}^{n} c_{ij}^{k} x_k$ olan $c_{ij}^{k}$ skalerlerine $L$'nin bu tabandaki **yapı sabitleri** (structure constants) denir.
:::

::: lean def:lalg-structure-constants
:::

Çift doğrusallık gereğince sabitler parantezi belirler. Birinci kural $c_{ii}^{k} = 0$ ve $c_{ji}^{k} = -c_{ij}^{k}$ verir, ikinci kural ise bunlar üzerinde derecesi $2$ olan bir denklem sistemidir. Vektörel çarpım için $c_{12}^{3} = c_{23}^{1} = c_{31}^{2} = 1$'dir; yeri değiştirilmiş ikililer için bunların negatifleri, geri kalanlar için $0$ gelir.

::: proposition prop:lalg-jacobi-basis (Bir taban üzerinde Jacobi özdeşliği) {lean="none: a check on structure constants in a chosen basis; Mathlib has no structure constants for Lie algebras"}
$L$, tabanı $x_1, \dots, x_n$ olan ve üzerinde bütün $x \in L$ için $[x, x] = 0$ olan çift doğrusal bir $[\,\cdot\,, \cdot\,]$ dönüşümü bulunan bir vektör uzayı olsun. Jacobi özdeşliği $i < j < k$ olan her durumda $x_i$, $x_j$, $x_k$ için geçerliyse, bütün $x, y, z \in L$ için geçerlidir ve $L$ bir Lie cebiridir. Özellikle $n \le 2$ ise $L$ bir Lie cebiridir.
:::

::: proof
$J(x, y, z) = [x, [y, z]] + [y, [z, x]] + [z, [x, y]]$ koyun. Bu üç doğrusaldır ve $J(x, y, z) = J(y, z, x)$'tir. $J(x, x, z) = [x, [x, z]] + [x, [z, x]] + [z, [x, x]]$ içinde ilk iki terim birbirini götürür ve üçüncüsü $0$'dır. Devirli kaydırma gereğince, iki harf eşit olduğunda $J$ sıfırdır; dolayısıyla iki harfin yerleri değiştirildiğinde $J$ işaret değiştirir. $x = \sum a_i x_i$, $y = \sum b_j x_j$ ve $z = \sum c_k x_k$ yazın. O zaman $J(x, y, z) = \sum_{i, j, k} a_i b_j c_k J(x_i, x_j, x_k)$ olur. Her terim $0$'dır ya da $p < q < r$ olmak üzere $\pm J(x_p, x_q, x_r)$'dir ve bu, varsayım gereğince $0$'dır. $n \le 2$ ise böyle üçlü yoktur.
:::

Demek ki boyut $3$ için tek bir test gerekir; izi $0$ olan, $8$ boyutlu $3 \times 3$ matrisler için ise $\binom{8}{3} = 56$ test gerekir. Kısım 1.3 bu cebire $\mathfrak{sl}_3$ adını verir.

::: algorithm alg:lalg-structure-constants (Matrislerden oluşan bir Lie cebirinin yapı sabitleri)
Girdi: elemanları rasyonel olan, doğrusal bağımsız $n \times n$ matrisler $B_1, \dots, B_m$. Çıktı: bunların $L$ germesinin $c_{ij}^{k}$ yapı sabitleri ya da $L$'nin parantez altında kapalı olmadığı cevabı.

1. Her $B_k$'yi $n^2$ elemanlı bir sütun olarak yazın ve $M$, bu sütunların $n^2 \times m$ matrisi olsun.
2. Her $i, j$ ikilisi için $[B_i, B_j] = B_i B_j - B_j B_i$'yi hesaplayın ve $n^2$ elemanlı bir $b$ sütunu olarak yazın.
3. $M c = b$'yi $\mathbb{Q}$ üzerinde satır indirgemeyle çözün. Çözüm yoksa $L$'nin kapalı olmadığını bildirin ve durun.
4. Çözümü $c_{ij}^{1}, \dots, c_{ij}^{m}$ olarak kaydedin.
:::

$E_{12}$ ve $E_{21}$'in germesi için algoritma 3. adımda durur, çünkü $E_{11} - E_{22}$ bu germede değildir.

::: algorithm alg:lalg-jacobi (Bütün taban vektörü üçlülerinde Jacobi özdeşliği)
Girdi: $1 \le i, j, k \le n$ için $c_{ij}^{k}$ yapı sabitleri. Çıktı: test edilen sıralı taban vektörü üçlülerinin sayısı ve Jacobi özdeşliğinin sağlanmadığı üçlülerin sayısı.

1. Her $(i, j, k)$ üçlüsü için $[x_i, [x_j, x_k]]$, $[x_j, [x_k, x_i]]$ ve $[x_k, [x_i, x_j]]$'yi $[u, v] = \sum_{a, b, l} u_a v_b c_{ab}^{l} x_l$ kuralıyla hesaplayın.
2. Üç vektörü toplayın ve toplamın bir koordinatı $0$ değilse üçlüyü başarısız sayın.
:::

$\mathfrak{sl}_3$'ün, $i \ne j$ olan altı $E_{ij}$ biriminden ve $E_{11} - E_{22}$ ile $E_{22} - E_{33}$ farklarından oluşan tabanını alın. Tablosu $512$ üçlünün hepsinde testi geçer. Şimdi bir sabiti değiştirin: $E_{11} - E_{22}$ yerine $[E_{12}, E_{21}] = 2(E_{11} - E_{22})$ koyun ve $[E_{21}, E_{12}]$'yi buna uyacak biçimde değiştirin. Yeni tablo hâlâ ters değişmelidir, ama Jacobi özdeşliği $512$ üçlünün $36$'sında bozulur.

```go file=examples/A9/brackets/brackets.go region=jacobi
n := len(t)
for i := range n {
    for j := range n {
        for k := range n {
            x, y, z := unitVec(n, i), unitVec(n, j), unitVec(n, k)
            a := bracketVec(t, x, bracketVec(t, y, z)) // [x, [y, z]]
            b := bracketVec(t, y, bracketVec(t, z, x)) // [y, [z, x]]
            c := bracketVec(t, z, bracketVec(t, x, y)) // [z, [x, y]]
            checked++
            for l := range n {
                s := new(big.Rat).Add(a[l], b[l])
                if s.Add(s, c[l]).Sign() != 0 {
                    failed++
                    break
                }
            }
        }
    }
}
return checked, failed
```

## Lie cebirlerinin iki kaynağı

A6'dan, $k$ üzerinde bir $A$ cebirinin, uyumlu bir vektör uzayı yapısı olan bir halka olduğunu anımsayın (@def:tnsm-algebra).

::: proposition prop:lalg-associative (Birleşmeli cebirler Lie cebirleridir)
$A$, $k$ üzerinde birleşmeli bir cebir olsun. O zaman $A$, $[a, b] = ab - ba$ paranteziyle $k$ üzerinde bir Lie cebiridir. Bu Lie cebiri ancak ve ancak $A$ değişmeli ise değişmelidir.
:::

::: proof
Parantez çift doğrusaldır ve $[a, a] = 0$'dır. Jacobi özdeşliği, yalnızca çift doğrusallığı ve birleşme özelliğini kullanan Kısım 1.1'deki açılımdır. Son olarak $[a, b] = 0$, $ab = ba$ demektir.
:::

::: lean prop:lalg-associative
:::

@def:lmod-weyl-algebra tanımındaki $A_1(k)$ Weyl cebiri, @eq:lmod-weyl gereğince $[\partial, X] = 1$ olan sonsuz boyutlu bir Lie cebiri verir. $ab - ba$ altında kapalı olan bir alt uzay, $ab$ altında kapalı olmadığında bile bir Lie cebiridir; izi $0$ olan matrisler bunu gösterir.

## Boyut iki

::: proposition prop:lalg-dim-two (Boyutu 2 olan Lie cebirleri) {lean="none: a classification up to isomorphism; Mathlib has no classification of Lie algebras of small dimension"}
$L$, $k$ üzerinde boyutu $2$ olan bir Lie cebiri olsun. Ya $L$ değişmelidir ya da $L$'nin $[x, y] = y$ olan bir $x, y$ tabanı vardır. İkinci türden herhangi iki Lie cebiri [[lie-algebra-homomorphism>|izomorftur]] ve hiçbiri değişmeli olana izomorf değildir.
:::

::: proof
$u, v$, $L$'nin bir tabanı olsun ve $[u, v] = \alpha u + \beta v$ yazın. $L$'deki her parantez $[u, v]$'nin bir katıdır, dolayısıyla $\alpha = \beta = 0$ ise $L$ değişmelidir.

$\beta \ne 0$ olduğunu varsayalım. $x = \beta^{-1} u$ ve $y = \alpha u + \beta v = [u, v]$ koyun. $x$, $y$'nin koordinat matrisinin determinantı $1$'dir, dolayısıyla $x, y$ bir tabandır ve $[x, y] = \beta^{-1}[u, \alpha u + \beta v] = \beta^{-1} \beta [u, v] = y$ olur.

$\beta = 0$ ve $\alpha \ne 0$ olduğunu varsayalım. $x = -\alpha^{-1} v$ ve $y = u$ koyun. Bunlar bir taban oluşturur ve $[x, y] = -\alpha^{-1}[v, u] = \alpha^{-1}[u, v] = \alpha^{-1} \alpha u = y$ olur.

$[x, y] = y$ ve $[x', y'] = y'$ ise, $x \mapsto x'$ ve $y \mapsto y'$ olan doğrusal dönüşüm parantezleri korur. Parantezleri koruyan birebir örten bir doğrusal dönüşüm sıfır olan parantezleri de korur, dolayısıyla değişmeli cebir ötekine izomorf değildir.
:::

$[x, y] = y$ olan cebir @prop:lalg-jacobi-basis gereğince her cisim üzerinde vardır ve $x = E_{11}$, $y = E_{12}$ olarak matrislerin içinde bulunur. $z \mapsto [x, z]$ dönüşümü, $kx$ doğrusu boyunca $ky$ doğrusu üzerine izdüşümdür (@fig:lalg-dim-two).

::: figure fig:lalg-dim-two {fig=a9-lalg-dim-two width=0.85}
Tabanı $x$, $y$ olan düzlem üzerinde $z \mapsto [x, z]$ dönüşümü. Değişmeli cebirde (solda) her vektörü $0$'a gönderir. $[x, y] = y$ olan cebirde (sağda) $ax + by$'yi $by$'ye gönderir.
:::

::: check chk:lalg-definition
1. Karakteristiği $2$ olmayan bir cisim üzerinde, ters değişmeli bir parantez için $[x, x] = 0$ olduğunu gösterin.
2. Boyutu $4$ olan bir Lie cebirinde Jacobi özdeşliğini kontrol etmek için kaç üçlüyü test etmelisiniz?
3. $[x, y] = y$ olan cebirde $[2x + y, x - y]$'yi hesaplayın.
:::
