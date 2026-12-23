---
title: Boyut
source: content/A2-advanced-linear-algebra/01-vector-spaces/05-fld-dimension.md
source_hash: "755fafa9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1, sonlu boyutlu bir uzayın iki tabanının aynı sayıda vektör içerdiğini ispatladı (@thm:dimension-well-defined). İspat, toplayan, çıkaran ve sıfırdan farklı skalerlere bölen, bu yüzden her cisim üzerinde çalışan değişim lemmasını (@thm:exchange) kullandı. Bu kısım sonucu sonsuz tabanlara genişletir; vektör sayısının yerine kardinalite gelir. Sonra sonlu bir cisim üzerindeki uzayların alt uzaylarını sayar.

## İki taban aynı büyüklüktedir

::: theorem thm:fld-dimension-invariant (Boyutun değişmezliği)
Bir vektör uzayının herhangi iki tabanının kardinalitesi aynıdır.
:::

::: proof
$(b_i)_{i \in I}$ ve $(c_j)_{j \in J}$, $V$'nin iki tabanı olsun. Bunlardan biri sonluysa $V$ sonlu boyutludur, değişim lemması gereğince öbüründe en çok o kadar vektör vardır ve A1 sonucu verir. O hâlde $I$ ve $J$ ikisi de sonsuz olsun.

Her $c_j$, sonlu sayıda $b_i$'nin bir bileşimidir. $I_j$, bu bileşimde görünen $i$'lerin sonlu kümesi olsun. $I_j$ kümelerinin birleşiminin $I$'nın tamamı olduğunu iddia ediyoruz. $i_0$, birleşimin dışında kalan bir indis olsun. Her $c_j$, $i \neq i_0$ olan $b_i$'lerin germesindedir. Bütün $c_j$'lerin germesi, yani $V$ de öyledir ve $b_{i_0}$ de öyledir. O zaman $b_{i_0}$, tabanın diğer vektörlerinin bir bileşimi olur. Bu da bağımsızlıkla çelişir.

Demek ki $I$, $j \in J$ için sonlu $I_j$ kümelerinin birleşimidir. Her $I_j$'nin elemanlarını $1, 2, \dots$ diye numaralandırın. Her $i \in I$ için $i \in I_j$ olan bir $j$ seçin ve $m$, $i$'nin $I_j$ içindeki numarası olsun. $I$'dan $J \times \mathbb{N}$'ye giden $i \mapsto (j, m)$ dönüşümü birebirdir, bu yüzden $I$'nın kardinalitesi $J \times \mathbb{N}$'nin kardinalitesinden büyük değildir. Sonsuz bir $J$ kümesi için $J \times \mathbb{N}$ ile $J$'nin kardinalitesi aynıdır. Sayılabilir bir $J$ için bu, F1'deki @prop:card-product-countable ile gösterilir. Daha büyük kümeler için bu, yine seçim aksiyomunu kullanan bir küme teorisi teoremidir ve onu oradan alırız. Böylece $|I| \le |J|$. Simetriyle $|J| \le |I|$ olur ve Schröder-Bernstein teoremi (@thm:schroeder-bernstein) $|I| = |J|$ sonucunu verir.
:::

::: lean thm:fld-dimension-invariant
:::

Ortak kardinalite, @def:dimension içindeki gibi $V$'nin $\dim V$ ile gösterilen boyutudur. Bir uzayın tabanları sonsuzsa bu uzaya **sonsuz boyutlu** (infinite-dimensional) denir. O zaman $\dim V$ sonsuz bir kardinaldir: $F[x]$ sayılabilir boyutludur, yani boyutu $\mathbb{N}$'nin kardinalitesidir, @prop:fld-sequences-no-countable-basis gereğince ise $\mathbb{Q}^{\mathbb{N}}$ uzayı sayılabilir boyutlu değildir. Bu cildin çoğu sonlu boyutta çalışır; orada boyut bir $n$ sayısıdır ve $V$, $F^n$'nin bir kopyasıdır.

Boyut cisme bağlıdır. $\mathbb{C}$ üzerinde bir uzay olarak $\mathbb{C}$'nin tabanı $1$'dir, bu yüzden boyutu 1'dir. $\mathbb{R}$ üzerinde bir uzay olarak tabanı $1$, $i$'dir ve boyutu 2'dir. Cisim önemli olduğunda onu alt indis olarak yazarız:
$$ \dim_{\mathbb{C}} \mathbb{C} = 1 , \qquad \dim_{\mathbb{R}} \mathbb{C} = 2 , \qquad \dim_{\mathbb{Q}} \mathbb{Q}(\sqrt{2}) = 2 . $$

## Rasyoneller üzerinde gerçek sayılar

$\mathbb{Q}$ üzerinde $\mathbb{R}$ uzayı sonsuz boyutludur ve daha fazlası doğrudur.

::: proposition prop:fld-r-over-q (Gerçek sayıların rasyoneller üzerindeki boyutu sayılamazdır)
$\mathbb{Q}$ üzerinde $\mathbb{R}$'nin her tabanı sayılamazdır.
:::

::: proof
$\mathbb{R}$'nin $\mathbb{Q}$ üzerinde sonlu ya da sayılabilir bir tabanı olduğunu varsayın. O zaman @prop:fld-sequences-no-countable-basis ispatı, $\mathbb{R}$'nin sayılabilir olduğunu gösterirdi. İlk $n$ vektörün bileşimleri her $n$ için sayılabilir bir küme oluşturur ve $\mathbb{R}$ bu kümelerin sayılabilir birleşimi olurdu. Ama Cantor'un köşegen yöntemi (@thm:cantor-diagonal) gereğince $\mathbb{R}$ sayılamazdır.
:::

::: lean prop:fld-r-over-q
:::

Sonlu sayıda gerçek sayı $\mathbb{R}$'nin yalnızca küçük bir kısmını gerer, ama bu kısım yoğun olabilir. @fig:fld-q-span içindeki resim bunu $1$ ve $\sqrt{2}$'nin germesi için gösteriyor.

::: figure fig:fld-q-span {fig=a2-fld-q-span width=0.95}
$[0, 1]$ içindeki, $a$ ve $b$ tam sayı ve $|b| \le 1$, $3$, $8$ ve $20$ olmak üzere $a + b\sqrt{2}$ sayıları; her sınır için bir satır. Birbirlerine gittikçe yaklaşırlar. $\mathbb{Q}$ üzerinde $1$ ve $\sqrt{2}$'nin germesi doğruda yoğundur ama sayılabilirdir, bu yüzden hemen hemen her gerçek sayıyı dışarıda bırakır.
:::

## Sonlu bir cisim üzerinde alt uzayları saymak

$q$ elemanlı bir $\mathbb{F}_q$ cismi üzerinde $\mathbb{F}_q^n$ uzayı sonludur ve $q^n$ vektörü vardır; alt uzaylarını sayabiliriz. $\mathbb{F}_3$ üzerindeki düzlemin doğruları ilk örnekti: $\mathbb{F}_3^2$'nin 1 boyutlu 4 alt uzayı vardır.

::: proposition prop:fld-count-subspaces (Alt uzayların sayısı) {lean="none: Mathlib has no count of the subspaces of a given dimension of a finite vector space, the Gaussian binomial coefficient"}
$q$, sonlu bir $F$ cisminin eleman sayısı olsun. $F^n$ içindeki $k$ boyutlu alt uzayların sayısı şudur:
$$ \binom{n}{k}_{q} = \frac{(q^n - 1)(q^n - q) \cdots (q^n - q^{k - 1})}{(q^k - 1)(q^k - q) \cdots (q^k - q^{k - 1})} . $$ {#eq:fld-gaussian-binomial}
:::

::: proof
$F^n$ içindeki bağımsız $(v_1, \dots, v_k)$ listelerini iki yolla sayın. Önce doğrudan sayın. $v_1$, sıfırdan farklı $q^n - 1$ vektörden herhangi biri olabilir. $v_1, \dots, v_j$ seçilmiş ve bağımsız olduğunda, bunların germesinde $q^j$ vektör vardır ve $v_{j + 1}$ onun dışındaki herhangi bir vektör olabilir, yani $q^n - q^j$ seçenek vardır. Bu, payı verir.

İkinci olarak, $k$ vektörlük her bağımsız liste, germesi olan $k$ boyutlu alt uzayın bir tabanıdır. $k$ boyutlu her alt uzay $F^k$'nin bir kopyasıdır, bu yüzden $n = k$ ile aynı sayım, sıralı tabanlarının sayısının payda olduğunu gösterir. O hâlde listelerin sayısı, alt uzayların sayısı çarpı paydadır.
:::

@eq:fld-gaussian-binomial sayısına [Gauss binom katsayısı]{.idx} denir. Bu sayı $q$'nun bir polinomudur ve $q = 1$ için olağan $\binom{n}{k}$ binom katsayısına dönüşür [@stanley2012, Kısım 1.7]. $n = 4$, $k = 2$ ve $q = 2$ için:
$$ \binom{4}{2}_{2} = \frac{(16 - 1)(16 - 2)}{(4 - 1)(4 - 2)} = \frac{15 \cdot 14}{3 \cdot 2} = 35 . $$
Demek ki $\mathbb{F}_2^4$ içinde orijinden geçen 35 düzlem vardır. Go kodu formülü hesaplar ve kaba kuvvetle kontrol eder: $k$ vektörlük bütün listeleri dolaşır, rankı $k$ olanları tutar ve bunların farklı indirgenmiş basamak biçimlerini sayar. İki liste, ancak ve ancak matrislerinin indirgenmiş biçimleri aynıysa aynı alt uzayı gerer.

```go file=examples/A2/field/count.go region=gaussian
num, den := int64(1), int64(1)
qn, qk, qi := pow(q, n), pow(q, k), int64(1)
for i := 0; i < k; i++ {
    num *= qn - qi // choices for the next vector of a basis of the subspace
    den *= qk - qi // bases of one subspace of dimension k
    qi *= q
}
return num / den
```

```go file=examples/A2/field/count.go region=count
seen := map[string]bool{}
total := pow(p, n*k) // the number of lists of k vectors in F_p^n
for code := int64(0); code < total; code++ {
    a := make([][]int64, k)
    c := code
    for i := range a { // read the list from the digits of code in base p
        a[i] = make([]int64, n)
        for j := range a[i] {
            a[i][j] = c % p
            c /= p
        }
    }
    r, piv := RREF[int64](f, a)
    if len(piv) == k {
        seen[fmt.Sprint(r)] = true
    }
}
return len(seen)
```

Kaba kuvvet $q^{nk}$ listeye bakar; $q = 2$, $n = 6$ ve $k = 3$ için bu $2^{18}$'dir. Formül ise $k$ adım sürer. Testler iki yöntemi on bir $(q, n, k)$ üçlüsü için karşılaştırır.

::: check chk:fld-dimension
1. $\dim_{\mathbb{R}} \mathbb{C}^3$ kaçtır? $\dim_{\mathbb{Q}} \mathbb{Q}(\sqrt{2})^2$ kaçtır?
2. $\mathbb{F}_2^3$ içinde orijinden geçen kaç doğru vardır? Kaç düzlem vardır?
3. $a$ ve $b$ rasyonel olmak üzere $a + b\sqrt{2}$ sayılarının kümesi sayılabilir mi?
:::
