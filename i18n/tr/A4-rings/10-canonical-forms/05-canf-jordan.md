---
title: Jordan biçimi
source: content/A4-rings/10-canonical-forms/05-canf-jordan.md
source_hash: "00af12c8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Karakteristik polinom doğrusal çarpanlara ayrıldığında her elemanter bölen bir $(x - \lambda)^e$ kuvvetidir ve her $F[x]/((x - \lambda)^e)$ toplam teriminin, $x$'in bir Jordan bloğu olarak etki ettiği bir tabanı vardır. Bu, A2, Bölüm 6'daki Jordan biçimini yapı teoreminden verir.

::: theorem thm:canf-jordan (Elemanter bölenlerden Jordan biçimi)
$A$, bir $F$ cismi üzerinde $n \times n$ bir matris olsun ve $\chi_A$, $F$ üzerinde doğrusal çarpanlara ayrılsın. O zaman $A$'nın her elemanter böleni, bir özdeğer $\lambda$ ve bir $e \geq 1$ için $(x - \lambda)^e$ biçimindedir. $A$, her $(x - \lambda)^e$ elemanter böleni için bir tane olmak üzere $J_e(\lambda)$ [[jordan-block|Jordan bloklarının]] direkt toplamına benzerdir. Bu tür iki direkt toplam, ancak ve ancak blokları sıra farkı dışında aynıysa benzerdir.
:::

::: proof
Değişmez çarpanların çarpımı, bir tersinir eleman farkıyla $\chi_A$'ya eşittir (@sec:canf-presentation). Bu yüzden onların indirgenemez çarpanları $\chi_A$'nın çarpanlarıdır. $\chi_A$ doğrusal çarpanlara ayrıldığı için bunlar, $\chi_A(\lambda) = 0$ olan $x - \lambda$ çarpanlarıdır. Dolayısıyla elemanter bölenler $(x - \lambda)^e$ kuvvetleridir.

@thm:snf-elementary gereğince $V_A$, elemanter bölenlerine karşılık gelen $F[x]/((x - \lambda)^e)$ modüllerinin direkt toplamıdır. Bir toplam teriminde $j = 1, \dots, e$ için $b_j = (x - \lambda)^{e - j}$ alın. Bu sınıflar $F$ üzerinde bir taban oluşturur, çünkü $(x - \lambda)^{e-j}$ polinomlarının dereceleri @lem:canf-companion-basis içindeki gibi $0, \dots, e - 1$'dir. Şimdi
$$ x b_j = \lambda b_j + (x - \lambda)^{e - j + 1} = \lambda b_j + b_{j-1}, $$
burada bölüm modülünde $b_0 = (x - \lambda)^e = 0$ olur. Böylece $x$'in matrisinin $j$. sütununda köşegende $\lambda$, hemen üstünde $1$ vardır. Bu, $J_e(\lambda)$'dır. Bütün toplam terimlerinin tabanları birlikte $V_A$ için bir taban verir. Bu tabanda $x$'in, yani $A$'nın matrisi teoremdeki blok köşegen matristir.

Son iddia için: yukarıdaki taban tersten okunursa, tek bir $J_e(\lambda)$ bloğunun elemanter böleni yalnızca $(x - \lambda)^e$'dir. Yani bir direkt toplamın blokları onun elemanter bölenlerini verir ve @thm:snf-uniqueness ile @thm:canf-similarity ispatı tamamlar.
:::

$\mathbb{C}$ gibi cebirsel kapalı bir cisim üzerinde her $\chi_A$ doğrusal çarpanlara ayrılır, dolayısıyla her matrisin bir Jordan biçimi vardır. Teorem, Jordan biçiminin varlığını (@thm:jor-existence) ve tekliğini (@thm:jor-uniqueness) sonuç olarak verir. A2, her genelleştirilmiş özuzayın içinde vektör zincirleri kurmuştu. Burada zincirler $b_1, \dots, b_e$ tabanlarıdır ve yapı teoremi onları bulur.

Bölüm 9'daki teklik ispatı blokları da sayar. $p = x - \lambda$ için o ispattaki $c_k(p) = \dim p^{k-1}T / p^k T$ sayısı, rankların bir farkıdır.

::: proposition prop:canf-block-count (Ranklardan bloklar)
$A$, bir $F$ cismi üzerinde $n \times n$ bir matris olsun, $\lambda \in F$ olsun ve $r_k = \operatorname{rank}\, (A - \lambda I)^k$ olsun, burada $r_0 = n$. O zaman $A$'nın $e \geq k$ olan $(x - \lambda)^e$ elemanter bölenlerinin sayısı $r_{k-1} - r_k$'dir. $e = k$ olanların sayısı $r_{k-1} - 2r_k + r_{k+1}$'dir. $\chi_A$ doğrusal çarpanlara ayrılıyorsa bunlar, Jordan biçiminin $e \geq k$ olan ve $e = k$ olan $J_e(\lambda)$ bloklarının sayılarıdır.
:::

::: proof
$p = x - \lambda$ olsun. $V_A$ içinde $p^k V_A$ alt modülü, $(A - \lambda I)^k$ matrisinin görüntüsüdür ve $F$ üzerinde boyutu $r_k$'dir. Bu yüzden
$$ \dim_F\, p^{k-1}V_A / p^k V_A = r_{k-1} - r_k . $$
Burada $f \mapsto f(\lambda)$ ile $F[x]/(p) \cong F$ olduğundan bu sayı, @thm:snf-uniqueness ispatındaki $c_k(p)$ sayısıdır. O ispat, $c_k(p)$'nin $e \geq k$ olan $p^e$ elemanter bölenlerinin sayısı olduğunu gösterdi. $e = k$ olanların sayısı $c_k(p) - c_{k+1}(p)$'dir. Son iddia @thm:canf-jordan teoremidir.
:::

Önerme her cisim üzerinde geçerlidir ve Jordan biçimine ihtiyaç duymaz. A2 aynı sayımı (@thm:jor-uniqueness), $A - \lambda I$ matrisini genelleştirilmiş özuzaya kısıtlayarak ispatladı. $k$ büyüdükçe ranklar düşer ve $k$, $m_A$ içindeki $x - \lambda$ çarpanının üssüne ulaşınca düşmeyi bırakır.

::: example ex:canf-ranks (Blokları ranklardan okumak)
$A$ şu matris olsun:
$$ A = \begin{pmatrix} 0 & 1 & -1 & 0 \\ -2 & 3 & -1 & 0 \\ 2 & -1 & 3 & 0 \\ 1 & 1 & -1 & -1 \end{pmatrix} . $$
Değişmez çarpanları $x - 2$ ve $(x - 2)^2(x + 1)$'dir, dolayısıyla $\chi_A = (x - 2)^3(x + 1)$. $\lambda = 2$ için
$$ A - 2I = \begin{pmatrix} -2 & 1 & -1 & 0 \\ -2 & 1 & -1 & 0 \\ 2 & -1 & 1 & 0 \\ 1 & 1 & -1 & -3 \end{pmatrix}, \qquad (A - 2I)^2 = \begin{pmatrix} 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ -9 & 0 & 0 & 9 \end{pmatrix} , $$
ve kısa bir hesap $(A - 2I)^3 = -3(A - 2I)^2$ verir. Böylece ranklar $r_0, r_1, r_2, r_3 = 4, 2, 1, 1$'dir. $2, 1, 0$ düşüşleri şunu söyler: boyutu en az $1$ olan iki blok, en az $2$ olan bir blok ve en az $3$ olan hiç blok yoktur. Yani $2$ için bloklar $J_2(2)$ ve $J_1(2)$'dir. $\lambda = -1$ için ranklar $4, 3, 3$'tür, dolayısıyla tek bir $J_1(-1)$ bloğu vardır. Jordan biçimi $J_2(2) \oplus J_1(2) \oplus J_1(-1)$'dir ve elemanter bölenleri $(x - 2)^2$, $x - 2$ ve $x + 1$'dir. @fig:canf-ranks içindeki resim, $\lambda = 2$ için rankları gösteriyor.
:::

::: figure fig:canf-ranks {fig=a4-canf-ranks width=0.8}
@ex:canf-ranks içindeki matris için $k = 0, 1, 2, 3$ değerlerinde $(A - 2I)^k$ matrislerinin $r_k$ rankları. Komşu değerler arasındaki $2$, $1$ ve $0$ düşüşleri, $2$ özdeğeri için boyutu en az $1$, $2$ ve $3$ olan Jordan bloklarının sayılarıdır.
:::

Nilpotent bir matriste bütün elemanter bölenler $x$'in kuvvetleridir. Toplamı $n$ olan $e_1 \geq e_2 \geq \dots$ blok boyutları listesi $n$'nin bir bölüntüsüdür ve onu, her blok için $e_i$ kutudan oluşan bir satırı olan bir diyagram olarak çizeriz. Diyagramın $k$. sütununda $r_{k-1} - r_k$ kutu vardır. Yani satırlar bloklardır, sütunlar ise @fig:canf-jordan-blocks içindeki gibi rank düşüşleridir. Nilpotent $n \times n$ matrislerin benzerlik sınıfları, $n$'nin bölüntülerine karşılık gelir (@cor:jor-nilpotent-classes). Bu diyagram, A2'deki [[dot-diagram|nokta diyagramının]] yan yatırılmış hâlidir.

::: figure fig:canf-jordan-blocks {fig=a4-canf-jordan-blocks width=0.9}
Solda: blokları boyalı olarak nilpotent $6 \times 6$ matris $N = J_3(0) \oplus J_1(0) \oplus J_1(0) \oplus J_1(0)$. Sağda: her blok için bir satır olmak üzere $3, 1, 1, 1$ blok boyutlarının diyagramı. $N^0, N^1, N^2, N^3$ matrislerinin rankları $6, 2, 1, 0$'dır ve $4, 1, 1$ düşüşleri sütunların uzunluklarıdır.
:::

Rank yöntemi, özdeğerlerin $F$ içinde olmasını ister. $\mathbb{Q}$ üzerinde, $m_A = d_s$ polinomunun rasyonel köklerini rasyonel kök testiyle buluruz. Her $\lambda$ kökü için, $(A - \lambda I)^k$ matrislerinin rankları düşmeyi bırakana kadar hesaplar ve blokları okuruz.

::: algorithm alg:canf-jordan (Rasyonel sayılar üzerinde Jordan biçimi)
Girdi: $\mathbb{Q}$ üzerinde $n \times n$ bir $A$ matrisi. Çıktı: $A$'nın rasyonel özdeğerlerindeki Jordan blokları ve bunların $\mathbb{Q}^n$'yi doldurup doldurmadığı.

1. @alg:canf-rational ile $A$'nın değişmez çarpanlarını ve sonuncusunun, $d_s = m_A$'nın, rasyonel köklerini bulun
2. her $\lambda$ kökü için
3. | $r_0 \gets n$, $k \gets 1$
4. | $r_k \gets \operatorname{rank}\, (A - \lambda I)^k$; $r_k < r_{k-1}$ ise $k$'yi artırın ve 4. adımı yineleyin
5. | her $k$ için $(r_{k-1} - r_k) - (r_k - r_{k+1})$ tane $J_k(\lambda)$ bloğu ekleyin
6. blokları ve boyutlarının toplamının $n$ olup olmadığını döndürün
:::

Boyutların toplamı, ancak ve ancak $\chi_A$, $\mathbb{Q}$ üzerinde doğrusal çarpanlara ayrılıyorsa $n$ olur. Paketin testleri, küçük özdeğerli Jordan bloklarının rastgele direkt toplamlarını kurar, onları rastgele bir benzerlikle gizler ve algoritmanın blokları yeniden bulduğunu kontrol eder. Ayrıca sonucunu, değişmez çarpanlardan okunan elemanter bölenlerle karşılaştırırlar.

```go file=examples/A4/canonical/jordan.go region=jordan
// Jordan returns the Jordan blocks of a, for each rational root lambda of
// the minimal polynomial in increasing order and with the larger blocks
// first. The number of blocks of size at least k is r_{k-1} - r_k, where r_k
// is the rank of (a - lambda I)^k. The second result is false when the
// sizes add up to less than n, that is when the characteristic polynomial
// of a does not split over Q; then the blocks cover only the part of Q^n
// that belongs to the rational eigenvalues.
func Jordan(a Matrix) ([]Block, bool) {
    n := len(a)
    ds := InvariantFactors(a)
    var blocks []Block
    total := 0
    for _, lam := range RationalRoots(ds[len(ds)-1]) {
        b := Zero(n) // b = a - lambda I
        for i := range n {
            for j := range n {
                b[i][j].Set(a[i][j])
            }
            b[i][i].Sub(b[i][i], lam)
        }
        ranks := []int{n}
        power := b
        for {
            r := Rank(power)
            if r == ranks[len(ranks)-1] {
                break
            }
            ranks = append(ranks, r)
            power = Mul(power, b)
        }
        // atLeast[k] = r_{k-1} - r_k blocks have size at least k.
        atLeast := make([]int, len(ranks)+1)
        for k := 1; k < len(ranks); k++ {
            atLeast[k] = ranks[k-1] - ranks[k]
        }
        for k := len(ranks) - 1; k >= 1; k-- {
            for range atLeast[k] - atLeast[k+1] {
                blocks = append(blocks, Block{Lambda: lam, Size: k})
                total += k
            }
        }
    }
    return blocks, total == n
}
```

$\chi_A$ doğrusal çarpanlara ayrılmıyorsa $A$'nın $F$ üzerinde Jordan biçimi yoktur ama $\chi_A$'nın doğrusal çarpanlara ayrıldığı daha büyük bir cisim üzerinde vardır. Daha büyük cisim üzerindeki bloklar, $A$'nın o cisim üzerindeki Jordan biçimidir ve @prop:canf-field-extension gereğince rasyonel biçim aynı kalır.

::: example ex:canf-field-change (Karmaşık Jordan biçimi olan bir gerçek matris)
@ex:canf-field-extension içindeki $A = \begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix}$ matrisinin karakteristik polinomu $\chi_A = x^2 - 2x + 2$'dir ve bu polinomun gerçek kökü yoktur. Gerçek özvektörü yoktur: $\mathbb{R}^2$'nin her vektörünü $45$ derece döndürür ve $\sqrt{2}$ kat uzatır. $\mathbb{C}$ üzerinde elemanter bölenler $x - (1 + i)$ ve $x - (1 - i)$'dir, dolayısıyla Jordan biçimi $\operatorname{diag}(1 + i, 1 - i)$'dir ve özvektörleri $(1, -i)$ ve $(1, i)$'dir. @fig:canf-field-change içindeki resim iki görünümü de gösteriyor. A2'deki [[real-jordan-form|gerçek Jordan biçimi]] (@thm:jor-real), iki karmaşık bloğun yerine $C(x^2 - 2x + 2)$ ya da bir dönme bloğu kullanarak matrisi gerçek tutar.
:::

::: figure fig:canf-field-change {fig=a4-canf-field-change width=0.9}
@ex:canf-field-change içindeki gerçek $A$ matrisi. Solda: $\mathbb{R}^2$ üzerinde etki eden $A$; her vektörü $45$ derece döndürür ve $\sqrt{2}$ kat uzatır, bu yüzden $0$'dan geçen hiçbir doğru kendi üzerine gönderilmez. Sağda: karmaşık düzlemde $1 + i$ ve $1 - i$ özdeğerleri; bunlar $\mathbb{C}$ üzerinde $\operatorname{diag}(1 + i, 1 - i)$ Jordan biçimini verir.
:::

::: check chk:canf-jordan
1. $\mathbb{C}$ üzerinde bir matrisin elemanter bölenleri $(x - 3)^2$, $x - 3$ ve $(x + 1)^3$'tür. Jordan biçimini ve değişmez çarpanlarını yazın.
2. Nilpotent bir $5 \times 5$ matris için $N^k$ matrislerinin rankları $5, 2, 0$'dır. Blok boyutlarını bulun.
3. $k$ büyüdükçe $r_{k-1} - r_k$ değerinin neden hiç artmadığını açıklayın.
:::
