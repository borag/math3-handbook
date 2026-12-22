---
title: Yapı teoremi, elemanter bölenler biçimi
source: content/A4-rings/09-pid-modules/06-snf-elementary.md
source_hash: "8c27e46a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Değişmez çarpanlar daha da ayrılabilir. Bölüm 7'deki Çin kalan teoremi, bir $R/(d)$ devirli modülünü, $d$'nin her indirgenemez çarpanı için bir tane olmak üzere parçalara ayırır.

::: proposition prop:snf-crt-split (Bir devirli modülü ayırmak)
$R$ bir esas ideal bölgesi olsun ve $d = u p_1^{e_1} \cdots p_k^{e_k}$ olsun. Burada $u$ bir tersinir eleman, $p_1, \dots, p_k$ indirgenemez, hiçbir ikisi ilişkili değil ve $e_i \geq 1$ olsun. O zaman
$$ R/(d) \cong R/(p_1^{e_1}) \oplus \dots \oplus R/(p_k^{e_k}) $$
olur. Bu, $a + (d) \mapsto (a + (p_1^{e_1}), \dots, a + (p_k^{e_k}))$ ile verilen bir $R$-modül izomorfizmasıdır.
:::

::: proof
$i \neq j$ için $p_i^{e_i}$ ve $p_j^{e_j}$ elemanlarının ortak bir indirgenemez çarpanı yoktur. Bu yüzden tek türlü çarpanlama gereğince en büyük ortak bölenleri $1$'dir. @prop:ufd-pid-bezout gereğince $(p_i^{e_i}) + (p_j^{e_j}) = R$ olur, yani idealler ikişer ikişer aralarında asaldır. Çarpımları $(p_1^{e_1} \cdots p_k^{e_k}) = (d)$'dir. @thm:rcrt-crt gereğince önermedeki dönüşüm, $R/(d) \to R/(p_1^{e_1}) \times \dots \times R/(p_k^{e_k})$ halka izomorfizmasıdır. Dönüşüm toplamları ve $R$'nin elemanlarıyla çarpmayı korur, bu yüzden bir $R$-modül izomorfizmasıdır. Sonlu sayıda modülün çarpımı da onların direkt toplamıdır.
:::

::: lean prop:snf-crt-split
:::

::: definition def:snf-elementary-divisors (Bir modülün elemanter bölenleri)
$M$, değişmez çarpanları $d_1, \dots, d_t$ olan sonlu üreteçli bir $R$-modülü olsun. Her $d_i$'yi, bir tersinir eleman ile, hiçbir ikisi ilişkili olmayan indirgenemez elemanların $p^e$, $e \geq 1$, kuvvetlerinin çarpımı olarak yazın. Bütün $i$'ler birlikte ve tekrarlarıyla sayıldığında ortaya çıkan $p^e$ kuvvetlerine $M$ için **modülün elemanter bölenleri** (elementary divisors of a module) denir. Her biri bir tersinir eleman farkıyla tanımlıdır.
:::

::: theorem thm:snf-elementary (Elemanter bölenler biçimi)
$M$, bir $R$ esas ideal bölgesi üzerinde rankı $s$ olan sonlu üreteçli bir modül olsun.

1. $M \cong R^s \oplus R/(q_1) \oplus \dots \oplus R/(q_l)$ olur. Burada $q_1, \dots, q_l$, $M$ modülünün elemanter bölenleridir.
2. $q_1, \dots, q_l$, indirgenemez elemanların herhangi $p^e$, $e \geq 1$, kuvvetleri olsun. İlişkili elemanlar farkıyla her indirgenemez $p$ için, $q_j$'ler arasındaki $p$ kuvvetlerinin üslerini $a_1(p) \geq a_2(p) \geq \dots$ diye sıralayın. Listenin sonundan sonra $a_i(p) = 0$ olsun. $t$, bu listelerin en büyük uzunluğu olsun ve şunları tanımlayın:
$$ d_{t + 1 - i} = \prod_p p^{a_i(p)} \qquad (1 \leq i \leq t) . $$
O zaman $d_1 \mid d_2 \mid \dots \mid d_t$ olur, hiçbir $d_i$ tersinir değildir ve $R/(q_1) \oplus \dots \oplus R/(q_l) \cong R/(d_1) \oplus \dots \oplus R/(d_t)$ olur.
:::

::: proof
1\. madde. @thm:snf-structure gereğince $M \cong R^s \oplus R/(d_1) \oplus \dots \oplus R/(d_t)$ olur. Her $R/(d_i)$'yi @prop:snf-crt-split ile ayırın.

2\. madde. Her $p$ için üsler azalır, yani $a_{i+1}(p) \leq a_i(p)$ olur ve $d_{t - i}$, $d_{t + 1 - i}$'yi böler. Listesinin uzunluğu $t$ olan bir $p$ vardır. Bu $p$ için her $i \leq t$ için $a_i(p) \geq 1$ olur ve $p$ her $d_i$'yi böler. Demek ki hiçbir $d_i$ tersinir değildir. @prop:snf-crt-split gereğince $R/(d_{t + 1 - i})$, $a_i(p) \geq 1$ olan $R/(p^{a_i(p)})$ modüllerinin direkt toplamıdır. Bütün $i$'ler birlikte alındığında her $q_j$ tam olarak bir kez ortaya çıkar.
:::

Demek ki iki biçim aynı bilgiyi taşır. Değişmez çarpanlardan elemanter bölenlere geçmek için her $d_i$'yi çarpanlarına ayırın. Geri dönmek için her asalın kuvvetlerini bir satıra yazın, en büyük kuvvetler sağda olsun ve sütunları çarpın. @fig:snf-two-forms-table bunu mertebesi $720$ olan bir grup için gösteriyor.

::: figure fig:snf-two-forms-table {fig=a4-snf-two-forms-table width=0.75}
Elemanter bölenleri $2, 2, 4, 3, 3, 5$ olan değişmeli grup için elemanter bölenlerden değişmez çarpanlara geçiş. Her satır bir asalın kuvvetlerini içerir, en büyüğü sağdadır ve boş yer $1$ sayılır. Üç sütunun çarpımları $2$, $6$ ve $60$ değişmez çarpanlarıdır ve $2 \cdot 6 \cdot 60 = 720$ olur.
:::

::: example ex:snf-order-720 (Mertebesi 720 olan değişmeli gruplar)
$720 = 2^4 \cdot 3^2 \cdot 5$ olduğundan, mertebesi $720$ olan bir değişmeli grubun elemanter bölenlerinde $2$'nin kuvvetlerinin üsleri toplamı $4$, $3$'ün kuvvetlerinin üsleri toplamı $2$ eder ve bir tane de $5$ kuvveti vardır. $4$'ün $5$, $2$'nin $2$ bölüntüsü olduğundan bu tür $10$ grup vardır. A3'teki @prop:fab-count-p-power de bu sayıyı verir. Tablo, her birinin iki biçimini veriyor.

| elemanter bölenler | değişmez çarpanlar |
| --- | --- |
| $16, 9, 5$ | $720$ |
| $16, 3, 3, 5$ | $3, 240$ |
| $2, 8, 9, 5$ | $2, 360$ |
| $2, 8, 3, 3, 5$ | $6, 120$ |
| $4, 4, 9, 5$ | $4, 180$ |
| $4, 4, 3, 3, 5$ | $12, 60$ |
| $2, 2, 4, 9, 5$ | $2, 2, 180$ |
| $2, 2, 4, 3, 3, 5$ | $2, 6, 60$ |
| $2, 2, 2, 2, 9, 5$ | $2, 2, 2, 90$ |
| $2, 2, 2, 2, 3, 3, 5$ | $2, 2, 6, 30$ |

Grup yalnızca ilk satırda devirlidir. @sec:snf-uniqueness bu on grubun hiçbir ikisinin izomorf olmadığını gösterir.
:::

$F[x]$ üzerinde elemanter bölenler indirgenemez polinomların kuvvetleridir. $\mathbb{C}$ üzerinde her indirgenemez polinom, bir tersinir eleman farkıyla $x - \lambda$ biçimindedir. Bu yüzden $V_A$'nın elemanter bölenleri $(x - \lambda)^e$ kuvvetleridir. Her biri $\lambda$ özdeğeri için $e$ boyutunda bir Jordan bloğu verir. Bölüm 10 Jordan biçimini bu yolla geri kazanır.

## Yapıyı hesaplamak

$\mathbb{Z}$ üzerinde bütün hesap mekaniktir.

::: algorithm alg:snf-structure (Tam sayılar üzerinde bir modülün yapısı)
Girdi: tam sayılardan oluşan $n \times k$ boyutlu bir $A$ matrisi. Çıktı: $\mathbb{Z}^n / A\mathbb{Z}^k$ modülünün rankı, değişmez çarpanları ve elemanter bölenleri.

1. $A$'nın Smith normal biçimini $\operatorname{diag}(d_1, \dots, d_r, 0, \dots)$ @alg:snf-smith ile bulun
2. rank $s = n - r$ olur
3. değişmez çarpanlar, $d_i > 1$ olan $d_i$'lerdir
4. her değişmez çarpanı asal kuvvetlere ayırın; bunlar elemanter bölenlerdir
:::

Paketin `StructureOf` fonksiyonu bunu yapar. Deneme bölmesiyle çarpanlara ayırır, bu da değişmez çarpanları küçük olan örneklere uygundur.

```go file=examples/A4/smith/structure.go region=structure
// StructureOf reads the structure of Z^n / A Z^k from the Smith form of A.
func StructureOf(a [][]int64) Structure {
    n := len(a)
    s := Smith[*big.Int](Int{}, Ints(a))
    st := Structure{Free: n - s.Rank}
    for _, d := range s.Diagonal() {
        if d.Cmp(big.NewInt(1)) == 0 {
            continue // Z/(1) = 0 adds nothing
        }
        st.Invariant = append(st.Invariant, d)
        for _, pe := range primePowers(d) {
            st.Elementary = append(st.Elementary, pe)
        }
    }
    sort.Slice(st.Elementary, func(i, j int) bool {
        x, y := st.Elementary[i], st.Elementary[j]
        if c := x[0].Cmp(y[0]); c != 0 {
            return c < 0
        }
        return x[1].Cmp(y[1]) < 0
    })
    return st
}

// primePowers splits d > 1 into the prime powers p^e of the Chinese
// remainder theorem, by trial division.
func primePowers(d *big.Int) [][2]*big.Int {
    var out [][2]*big.Int
    m := new(big.Int).Set(d)
    for p := big.NewInt(2); new(big.Int).Mul(p, p).Cmp(m) <= 0; p = new(big.Int).Add(p, big.NewInt(1)) {
        e := 0
        for new(big.Int).Mod(m, p).Sign() == 0 {
            m.Quo(m, p)
            e++
        }
        if e > 0 {
            out = append(out, [2]*big.Int{new(big.Int).Set(p), big.NewInt(int64(e))})
        }
    }
    if m.Cmp(big.NewInt(1)) > 0 {
        out = append(out, [2]*big.Int{m, big.NewInt(1)})
    }
    return out
}
```

$A = \operatorname{diag}(4, 6)$ için fonksiyon $0$ rankını, $2, 12$ değişmez çarpanlarını ve $2, 4, 3$ elemanter bölenlerini verir. Bölenler $(2, 1)$, $(2, 2)$ ve $(3, 1)$ ikilileri olarak listelenir.

::: check chk:snf-elementary
1. $\mathbb{Z}/12 \oplus \mathbb{Z}/18$ modülünün değişmez çarpanlarını ve elemanter bölenlerini bulun.
2. Elemanter bölenleri $2, 4, 8, 3, 9$ olan değişmeli grubun değişmez çarpanlarını bulun ve mertebesini kontrol edin.
3. $\mathbb{Q}[x]$-modülü $\mathbb{Q}[x]/(x^3 - x)$'in elemanter bölenlerini bulun.
:::
