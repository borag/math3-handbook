---
title: Hesaplama
source: content/G9-differential-topology/08-cobordism/07-cobd-computing.md
source_hash: "e4a9927d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir formun imzası, bir kobordizm grubunun büyüklüğü ve projektif uzayların bir çarpımının sınıfı, kesin sayılarla hesap yaparsak kolayca hesaplanır. Bir özdeğer $0$'a yakın olduğunda, kayan noktalı özdeğerlerden bulunan bir imza bir tahmindir.

## Tam sayı katsayılı bir formun imzası

Bir form, tam sayılardan oluşan simetrik bir $A$ matrisiyle verilir. Taban değişikliği $A$'nın yerine $C^\top A C$'yi koyar ve eylemsizlik yasası (@thm:form-sylvester) gereğince köşegendeki işaretler, $A$'yı köşegen yapma yolumuza bağlı değildir.

::: algorithm alg:cobd-signature (Kesin indirgemeyle imza)
*Girdi.* Tam sayılardan oluşan simetrik bir $A$ matrisi.

*Adımlar.* Rasyonel sayılarla çalışın. Matris boş ya da $0$ olana kadar tekrarlayın:

1. Bir $a_{rr}$ köşegen elemanı $0$ değilse onu pivot olarak alın. Köşegen $0$ ise ve $a_{rc} \neq 0$ ise, $c$ taban vektörünü $r$ taban vektörüne ekleyin. O zaman $a_{rr} = 2a_{rc} \neq 0$ pivottur.
2. Pivotun işaretini sayın.
3. Her $i \neq r$ için $r$ taban vektörünün $-a_{ir}/a_{rr}$ katını $i$ taban vektörüne ekleyin. Şimdi $r$ satırı ve $r$ sütunu köşegenin dışında $0$'dır. Onları silin.

*Çıktı.* Pozitif pivotların ve negatif pivotların sayıları.
:::

*Neden doğrudur.* Her adım, $\mathbb{Q}$ üzerinde, hem satırlarda hem sütunlarda yapılan bir taban değişikliğidir. Sonunda matris köşegendir ve köşegeninde pivotlar ile sıfırlar bulunur. $n$ satırlı bir matris için satır adımları yaklaşık $n^3/3$ çarpma gerektirir. Program sütun adımlarını da yapar, bu yüzden yaklaşık $2n^3/3$ çarpma gerektirir. Paylar ve paydalar $A$'nın minörleriyle sınırlıdır, bu yüzden orta büyüklükte kalırlar.

```go file=examples/G9/cobordism/signature.go region=signature
// Signature returns the numbers of positive and of negative squares of the
// quadratic form with the symmetric matrix a. Their sum is the rank.
func Signature(a [][]int64) (pos, neg int, err error) {
    q, err := rational(a)
    if err != nil {
        return 0, 0, err
    }
    for len(q) > 0 {
        r, c := pivot(q)
        if r < 0 {
            return pos, neg, nil
        }
        if r != c {
            add(q, r, c, big.NewRat(1, 1))
        }
        p := q[r][r]
        if p.Sign() > 0 {
            pos++
        } else {
            neg++
        }
        for i := range q {
            if i != r {
                m := new(big.Rat).Quo(q[i][r], p)
                add(q, i, r, m.Neg(m))
            }
        }
        q = remove(q, r)
    }
    return pos, neg, nil
}

// pivot returns the place of a diagonal entry that is not 0. If there is
// none, it returns the place of another entry that is not 0, or -1, -1.
func pivot(q [][]*big.Rat) (r, c int) {
    r, c = -1, -1
    for i := range q {
        if q[i][i].Sign() != 0 {
            return i, i
        }
        for j := range i {
            if q[i][j].Sign() != 0 {
                r, c = i, j
            }
        }
    }
    return r, c
}

// add replaces the basis vector i by itself plus m times the basis vector j:
// first in the rows, then in the columns.
func add(q [][]*big.Rat, i, j int, m *big.Rat) {
    for k := range q {
        q[i][k] = new(big.Rat).Add(q[i][k], new(big.Rat).Mul(m, q[j][k]))
    }
    for k := range q {
        q[k][i] = new(big.Rat).Add(q[k][i], new(big.Rat).Mul(m, q[k][j]))
    }
}
```

::: example ex:cobd-signature (Üç küçük form)
$\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ için köşegen $0$'dır. Adım 1, ikinci vektörü birinciye ekler ve $\begin{pmatrix} 2 & 1 \\ 1 & 0 \end{pmatrix}$ matrisini verir. Pivotlar $2$ ve $-\tfrac12$'dir, bu yüzden imza $0$'dır. Şimdi şu matrisi alalım:
$$ A = \begin{pmatrix} 0 & 1 & 2 \\ 1 & 0 & 3 \\ 2 & 3 & 1 \end{pmatrix} $$
Burada ilk pivot, alttaki köşede bulunan $1$'dir. Geriye, pivotları $-4$ ve $-\tfrac{11}{4}$ olan $\begin{pmatrix} -4 & -5 \\ -5 & -9 \end{pmatrix}$ kalır. İmza $-1$'dir. Determinant $1 \cdot (-4) \cdot (-\tfrac{11}{4}) = 11$ çarpımıdır ve bu bir kontroldür. @ex:hndl-e8 içindeki $E_8$ matrisi için sekiz pivotun hepsi pozitiftir ve imza $8$'dir.
:::

Programın testleri 300 rastgele formun tabanını tam sayı katsayılı kaydırmalarla değiştirir ve imza aynı kalır. Testler ayrıca @thm:cobd-signature içindeki çarpımları ve toplamları 100 form çifti için kontrol eder.

## Gruplar ne kadar büyük?

@thm:cobd-ring gereğince $\mathfrak{N}_n$'nin bir tabanı, $x_i$'lerin $n$ dereceli tek terimlilerinin kümesidir. Böyle bir tek terimli, $n$'nin $2^j - 1$ biçiminde olmayan parçalara bir parçalanışıdır. $\Omega_{4k}$'nin rankı, $k$'nin bütün parçalanışlarının sayısı olan $p(k)$'dir. Üreteç fonksiyonlar şunlardır:
$$ \sum_n \dim \mathfrak{N}_n \, t^n = \prod_{i \neq 2^j - 1} \frac{1}{1 - t^i} , \qquad \sum_k \operatorname{rank} \Omega_{4k} \, t^k = \prod_{i \geq 1} \frac{1}{1 - t^i} . $$ {#eq:cobd-ranks}

::: algorithm alg:cobd-ranks (Tek terimlileri sayma)
*Girdi.* Bir $n$ sayısı ve üreteçlerin derecelerinin listesi.

*Adımlar.* Uzunluğu $n + 1$ olan $c = (1, 0, 0, \dots, 0)$ listesiyle başlayın. Her $d$ derecesi için ve $m = d, d + 1, \dots, n$ için, bu sırayla, $c_m$'nin yerine $c_m + c_{m-d}$ koyun.

*Çıktı.* $c_m$, $m \leq n$ için, $m$ dereceli tek terimlilerin sayısıdır.
:::

*Neden doğrudur.* İçteki döngü $\sum c_m t^m$ kuvvet serisini $1/(1 - t^d)$ ile çarpar: yeni $c'$ listesi $c'_m - c'_{m-d} = c_m$ eşitliğini sağlar.

```go file=examples/G9/cobordism/rings.go region=ranks
// Monomials returns, for n = 0, ..., top, the number of monomials of degree n
// in generators that have the degrees in the list, one for each degree.
func Monomials(top int, degrees []int) []*big.Int {
    count := make([]*big.Int, top+1)
    for n := range count {
        count[n] = new(big.Int)
    }
    count[0].SetInt64(1)
    for _, d := range degrees {
        for n := d; n <= top; n++ {
            count[n].Add(count[n], count[n-d])
        }
    }
    return count
}
```

Aşağıdaki tablo sonucu gösterir ve @fig:cobd-ranks onu çizer. Tek dereceli gruplar küçüktür, çünkü tek dereceli ilk üreteç $x_5$'tir.

| $n$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| $\dim \mathfrak{N}_n$ | 1 | 0 | 1 | 0 | 2 | 1 | 3 | 1 | 5 | 3 | 8 | 5 | 12 |
| $\operatorname{rank} \Omega_n$ | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 2 | 0 | 0 | 0 | 3 |

::: figure fig:cobd-ranks {fig=g9-cobd-ranks width=0.9}
$\mathfrak{N}_n$'nin $\mathbb{F}_2$ üzerindeki boyutu, $n \leq 12$ için. Tek $n$ değerlerinin sütunları ikinci renkle çizilmiştir.
:::

$n = 6$ için üç tek terimli $x_6$, $x_4x_2$ ve $x_2^3$'tür. $100$ boyutunda bunlardan şimdiden 2 665 125 tane vardır ve $\Omega_{100}$'ün rankı $p(25) = 1958$'dir.

## Projektif uzayların bileşimleri

Karmaşık projektif uzayların bir çarpımı $\Omega_*$'ın bir elemanıdır. Çarpanlardan biri, $m$ tek olmak üzere $\mathbb{C}P^m$ ise, bu çarpanın boyutu $4j + 2$'dir. Bu yüzden mertebesi sonludur ve çarpım burulma modülo $0$'dır. Diğer çarpımlar, $\Omega_* \otimes \mathbb{Q}$'nun $[\mathbb{C}P^{2k}]$ üreteçlerinin tek terimlileridir. Demek ki iki toplamı karşılaştırmak için çarpanları sıralar ve katsayıları toplarız.

```go file=examples/G9/cobordism/rings.go region=combination
// Term is an integer times a product of complex projective spaces. The list
// Factors has the complex dimensions of the factors.
type Term struct {
    Coeff   int64
    Factors []int
}

// Class returns the class of a sum of terms in the ring of Omega modulo
// torsion, as the coefficients of the monomials in the classes of CP^2, CP^4,
// and so on. The key of a monomial has one byte for each factor, in order.
func Class(sum []Term) map[string]int64 {
    class := map[string]int64{}
    for _, t := range sum {
        var key []byte
        torsion := false
        for _, m := range t.Factors {
            torsion = torsion || m%2 != 0
            if m > 0 {
                key = append(key, byte(m))
            }
        }
        if torsion {
            continue
        }
        sort.Slice(key, func(i, j int) bool { return key[i] < key[j] })
        class[string(key)] += t.Coeff
        if class[string(key)] == 0 {
            delete(class, string(key))
        }
    }
    return class
}
```

$\mathbb{C}P^2 \times \mathbb{C}P^2 - \mathbb{C}P^4$ için cevabın iki katsayısı vardır: $1$ ve $-1$. İmza $0$'dır ama sınıf $0$ değildir. Bu, ispatlamadığımız @thm:cobd-ring sonucuna dayanır ve Pontryagin sayıları bunu doğrudan gösterir.

::: example ex:cobd-hp2 (Kuaterniyonik düzlemin sınıfı)
$\mathbb{C}P^m$'nin Pontryagin sınıfları $(1 + a^2)^{m+1}$ ifadesinin katsayılarıdır; burada $a$, $H^2$'yi üretir [@milnorstasheff1974, Kısım 15]. Bir çarpım için çarparız. Bu, tablonun ilk iki satırını verir. Üçüncü satır $\mathbb{H}P^2$ kuaterniyonik düzlemidir; bir $u \in H^4$ üreteci için $p_1 = 2u$ ve $p_2 = 7u^2$'dir [@milnorstasheff1974, Kısım 20].

| $M$ | $p_1^2$ | $p_2$ | $\frac{1}{45}(7p_2 - p_1^2)$ | $\sigma$ | $\chi$ |
|---|---|---|---|---|---|
| $\mathbb{C}P^2 \times \mathbb{C}P^2$ | 18 | 9 | 1 | 1 | 9 |
| $\mathbb{C}P^4$ | 25 | 10 | 1 | 1 | 5 |
| $\mathbb{H}P^2$ | 4 | 7 | 1 | 1 | 3 |

$18 \cdot 10 - 9 \cdot 25 = -45$ determinantı $0$ değildir, bu yüzden ilk iki sınıf bağımsızdır. Bunlar, boyutu $2$ olan $\Omega_8 \otimes \mathbb{Q}$'nun bir tabanıdır. Şimdi $18x + 25y = 4$ ve $9x + 10y = 7$ denklemlerini çözün. Çözüm $x = 3$, $y = -2$'dir, dolayısıyla şu eşitlik geçerlidir:
$$ [\mathbb{H}P^2] = 3 [\mathbb{C}P^2 \times \mathbb{C}P^2] - 2 [\mathbb{C}P^4] \quad \text{şu uzayda: } \Omega_8 \otimes \mathbb{Q} . $$ {#eq:cobd-hp2}
İmzalar uyuşur: $1 = 3 - 2$. Demek ki $\mathbb{H}P^2 \sqcup 2\,\mathbb{C}P^4 \sqcup 3\,(-\mathbb{C}P^2 \times \mathbb{C}P^2)$ 8-manifoldunun bir katı, kompakt ve yönlendirilmiş bir 9-manifoldun sınırıdır. Kimsenin onu çizmesi gerekmez.
:::

::: check chk:cobd-computing
1. $\begin{pmatrix} 0 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 0 \end{pmatrix}$ matrisinin imzasını @alg:cobd-signature ile bulun. Form dejenere olmayan bir form mudur?
2. $\mathfrak{N}_8$'in bir tabanını oluşturan tek terimlileri listeleyin.
3. $\mathbb{C}P^1 \times \mathbb{C}P^3$, $\Omega_8 \otimes \mathbb{Q}$ içinde sıfır mıdır? $\Omega_8$ içinde bile sıfır olduğuna doğrudan bir gerekçe verin.
:::
