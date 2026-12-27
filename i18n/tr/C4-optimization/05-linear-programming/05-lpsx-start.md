---
title: Yönteme başlamak
source: content/C4-optimization/05-linear-programming/05-lpsx-start.md
source_hash: "214ea000"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Simpleks yöntemi başlamak için olurlu bir tabana ihtiyaç duyar. Diyet problemi için olurlu bir tabanı resme bakarak bulmuştuk. $b \ge 0$ olan ve $Ax \le b$ biçimindeki bir problemde aylak değişkenler bir taban verir, çünkü $x = 0$ olurludur. Genel durumda olurlu hiçbir nokta bilinmez ve problemin hiç olurlu noktası olmayabilir. Bu kısımda, başlangıcı açık olan ikinci bir doğrusal program çözülerek ilk taban bulunur.

## Birinci aşama

$Ax = b$ sisteminin $b_i < 0$ olan her satırını $-1$ ile çarpın. Bu, ne problemi ne de olurlu kümeyi değiştirir ve artık $b \ge 0$ olur. Her satıra bir $a_i \ge 0$ yapay değişkeni ekleyin ve bunların toplamını minimize edin:
$$ \text{minimize edin: } \ \sum_{i=1}^m a_i \quad \text{kısıtlar:} \quad Ax + a = b , \quad x \ge 0 , \quad a \ge 0 . $$ {#eq:lpsx-phase-one}
$a$'nın sütunları birim matrisi oluşturur, bu yüzden yapay değişkenler bir tabandır ve temel olurlu çözüm $x = 0$, $a = b$ olur. @eq:lpsx-phase-one problemine birinci aşama problemi denir.

::: proposition prop:lpsx-phase-one (Birinci aşama) {lean="none: the claim is about runs of the simplex method, which has no Lean version in Mathlib"}
$b \ge 0$ olsun ve @eq:lpsx-phase-one problemini, yapay değişkenlerin tabanından başlayarak Bland kuralıyla @alg:lpsx-tableau ile çözün. Yöntem, değeri $w^* \ge 0$ olan optimal bir tabanla ve $y$ çarpanlarıyla durur.

1. $w^* = 0$ ise son noktanın $x$ kısmı $P = \{ x : Ax = b , \ x \ge 0 \}$ kümesindedir.
2. $w^* > 0$ ise $P$ boştur ve $u = -y$ için $A^{\mathsf T} u \ge 0$ ve $\langle b, u \rangle = -w^* < 0$ olur.
:::

::: proof
@eq:lpsx-phase-one probleminin maliyeti en az $0$'dır, bu yüzden @alg:lpsx-tableau içindeki 3. adım yöntemi hiçbir zaman durdurmaz ve @thm:lpsx-bland gereğince yöntem 1. adımda optimal bir tabanla durur. $x \in P$ ise $(x, 0)$, $0$ maliyetiyle @eq:lpsx-phase-one için olurludur, yani $w^* = 0$ olur. Tersine, $w^* = 0$ ise son $a$ sıfırdır ve $Ax = b$, $x \ge 0$ olur. Bu, madde 1'i ispatlar ve $w^* > 0$ iken $P$'nin boş olduğunu gösterir.

Madde 2 için, @eq:lpsx-phase-one probleminin maliyet vektörü $x$ sütunlarında $0$, $a$ sütunlarında $1$'dir ve matris $[A \mid I]$'dır. Son indirgenmiş maliyetler $\ge 0$'dır. $x_j$ sütununda bu, $0 - (A^{\mathsf T} y)_j \ge 0$ demektir, yani $A^{\mathsf T} u \ge 0$. Son maliyet, @prop:lpsx-cost-identity ispatındaki gibi $w^* = \langle y, b \rangle$'dir, dolayısıyla $\langle b, u \rangle = -w^* < 0$ olur.
:::

Madde 2, Farkas lemmasının (@thm:cvxs-farkas) ikinci sistemidir. Yani birinci aşama, lemmanın bir yarısının hesaplamalı bir ispatını verir ve veriler rasyonel olduğunda rasyonel bir sertifika verir. Başlangıçta bazı satırlar $-1$ ile çarpıldıysa, $u$'nun o satırlardaki elemanlarının işareti de değişir.

Madde 1'deki durumda, birinci aşamanın sonunda bazı yapay değişkenler $0$ değeriyle hâlâ tabanda olabilir. Tablonun $r$. satırındaki böyle bir $a_i$ değişkenini alın. Satırın $A$'nın bir $j$ sütununda sıfırdan farklı bir elemanı varsa, bu eleman üzerinde pivot yapın. Oran testine gerek yoktur, çünkü $a_i = 0$'dır ve pivot hiçbir şeyi oynatmaz; eleman negatif olabilir. Satır, $A$'nın bütün sütunlarında $0$ ise, sıfırdan farklı $w = A_B^{-\mathsf T} e_r$ vektörü için $w^{\mathsf T} A = 0$ olur, yani $A$'nın satırları bağımlıdır. Bu durumda tablonun $r$. satırı yalnızca $a_i = 0$ der, başka bir şey söylemez ve onu sileriz. Birinci aşama, ulaştırma probleminin gereksiz satırını bu yolla bulur.

## İki aşamalı yöntem

::: algorithm alg:lpsx-two-phase (İki aşamalı yöntem) {lean="none: Mathlib has no simplex method, and a Lean version with a proof of correctness would be long"}
Girdi: @eq:lpsx-standard problemindeki $A$, $b$ ve $c$ ile bir pivot kuralı.
1. $b_i < 0$ olan her satırı $-1$ ile çarpın
2. birinci aşama: @eq:lpsx-phase-one problemini, yapay değişkenlerin tabanından başlayarak @alg:lpsx-tableau ile çözün
3. $w^* > 0$ ise: durun, problemin olurlu noktası yoktur ve sertifika @prop:lpsx-phase-one içindeki $u$'dur
4. hâlâ tabanda olan her yapay değişken için:
    1. satırında $A$'nın bir sütununda sıfırdan farklı bir eleman varsa: o eleman üzerinde pivot yapın
    2. aksi hâlde: satırı silin
5. yapay değişkenlerin sütunlarını silin ve alt satırı $c$'den, geçerli taban için hesaplayın
6. ikinci aşama: problemi bu tabandan başlayarak @alg:lpsx-tableau ile çözün
:::

Bu algoritmaya **iki aşamalı yöntem** (two-phase method) denir. Aşağıdaki kod birinci aşama problemini kurar ve birinci aşama pozitif bir değerle bittiğinde sertifikayı okur:

```go file=examples/C4/simplex/simplex.go region=phase-one
aux := make([][]*big.Rat, m) // [A | I] with every b_i ≥ 0
rhs := make([]*big.Rat, m)
sign := make([]int, m)
for i := range A {
    sign[i] = 1
    if b[i].Sign() < 0 {
        sign[i] = -1
    }
    aux[i] = make([]*big.Rat, n+m)
    for j := 0; j < n; j++ {
        aux[i][j] = new(big.Rat).Mul(A[i][j], big.NewRat(int64(sign[i]), 1))
    }
    for k := 0; k < m; k++ {
        aux[i][n+k] = new(big.Rat)
    }
    aux[i][n+i].SetInt64(1)
    rhs[i] = new(big.Rat).Abs(b[i])
}
cost := make([]*big.Rat, n+m) // the sum of the artificial variables
basis := make([]int, m)
for j := range cost {
    cost[j] = new(big.Rat)
    if j >= n {
        cost[j].SetInt64(1)
        basis[j-n] = j
    }
}
t, _ := NewTableau(aux, rhs, cost, basis) // the artificial basis is feasible
t.Solve(rule, limit)
if t.Value().Sign() > 0 { // no x ≥ 0 has Ax = b
    y, _ := Prices(aux, cost, t.Basis)
    for i := range y {
        y[i].Mul(y[i], big.NewRat(int64(-sign[i]), 1))
    }
    return Infeasible, t, t.Pivots, y
}
```

@eq:lpsx-diet-standard diyet probleminde birinci aşama, yapay değişkenlerin $4$, $3$ ve $6$ olduğu ve toplamın $13$ olduğu $x = 0$ noktasında başlar. Dantzig kuralı $x_2$'yi tabana alır ve oran testi onu üçüncü satırın karşılandığı $x_2 = 2$ değerinde durdurur. İki pivot daha toplamı önce $\frac15$'e, sonra $0$'a indirir ve $(\frac32, \frac32)$ köşesine gelinir. İkinci aşama burada, @fig:lpsx-tableau içindeki ikinci tabloyla başlar ve bir pivot $(1, 2)$ noktasını verir. @fig:lpsx-phase-one yolu gösterir. `TestDietTwoPhase` testi pivot sayılarını, $3$ ve $1$'i kontrol eder.

::: figure fig:lpsx-phase-one {fig=c4-lpsx-phase-one width=0.75}
Diyet probleminde iki aşamalı yöntem. Birinci aşama orijinden $(0, 2)$'ye, $(\frac65, \frac85)$'e ve $(\frac32, \frac32)$'e gider ve yapay değişkenlerin toplamı $13$'ten $3$'e, $\frac15$'e ve $0$'a düşer. İlk üç nokta bölgenin dışındadır. İkinci aşama sonra tek bir pivotla optimal köşe $(1, 2)$'ye ulaşır.
:::

Şimdi Bölüm 1'deki bütçeyi diyet problemine dördüncü satır olarak ekleyin: $3x_1 + 2x_2 + s_4 = 6$. Birinci aşama üç pivottan sonra $w^* = 1$ ile biter ve çarpanları şunu verir:
$$ u = (-1, -1, 0, 1) , \qquad A^{\mathsf T} u = (0, 0, 1, 1, 0, 1) \ge 0 , \qquad \langle b, u \rangle = -4 - 3 + 6 = -1 . $$
Bunlar, satır işaretleri farkıyla, @sec:cvxs-farkas kısmındaki sertifikanın çarpanlarıdır. Bir kez daha şunu söylerler: ilk iki gereksinim $3x_1 + 2x_2 \ge 7$ olmasını zorlar, oysa bütçe en çok $6$'ya izin verir. `TestBudgetInfeasible` testi sertifikayı kontrol eder.

::: corollary cor:lpsx-three-outcomes (Her doğrusal program karara bağlanır) {lean="none: the claim is about runs of the simplex method, which has no Lean version in Mathlib"}
Bland kuralıyla iki aşamalı yöntem, @eq:lpsx-standard biçimindeki her problemde sonlu sayıda pivottan sonra durur. Üç yoldan tek biriyle biter: $P$'nin boş olduğunu gösteren bir sertifikayla, $P$ içinde maliyetin $-\infty$'a ıraksadığı bir ışınla ya da optimal bir temel olurlu çözümle.
:::

::: proof
Birinci aşama @prop:lpsx-phase-one gereğince durur. $w^* > 0$ ise problemin olurlu noktası yoktur. Aksi hâlde adım 4, gereksiz satırları silinmiş problemin olurlu bir tabanını verir ve bu problemin olurlu kümesi aynıdır. İkinci aşama sonra @thm:lpsx-bland gereğince durur: adım 3'te @prop:lpsx-unbounded içindeki ışınla ya da adım 1'de optimal bir tabanla.
:::

Sonuç, @thm:lpsx-fundamental teoreminin iki maddesini de bir algoritmayla yeniden ispatlar: $P$ boş değilse birinci aşama bir temel olurlu çözüm bulur ve $p^*$ sonluysa minimuma bunlardan birinde ulaşılır.

Başlamanın daha eski bir yolu büyük-M yöntemidir. Büyük bir $M$ sayısı için maliyeti $\langle c, x \rangle + M \sum_i a_i$ olan tek bir problemi çözer. $M$ yeterince büyükse, $P$ boş değil ve $p^*$ sonlu olduğunda yapay değişkenler optimumda $0$ olur. Ama $M$'nin ne kadar büyük olması gerektiğini önceden kimse bilmez ve kayan noktalı aritmetikte büyük bir $M$ gerçek maliyetleri bastırır ve indirgenmiş maliyetleri bozar. İki aşamalı yöntem böyle bir sayıya ihtiyaç duymaz, bu yüzden kodlar onu ya da bir türevini kullanır.

::: check chk:lpsx-start
Bir problemin birinci aşaması $w^* = 0$ ile biter, ama $a_2$ yapay değişkeni hâlâ tabandadır ve satırının $A$'nın her sütunundaki elemanı $0$'dır. Bu, $A$'nın satırları hakkında ne söyler? Yöntem bu satırı ne yapmalıdır?
:::
