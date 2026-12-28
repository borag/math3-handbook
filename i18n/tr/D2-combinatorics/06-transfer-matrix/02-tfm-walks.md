---
title: Yürüyüşler ve $I - xA$ matrisinin determinantı
source: content/D2-combinatorics/06-transfer-matrix/02-tfm-walks.md
source_hash: "387e4169"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:walks gereğince, komşuluk matrisi $A$ olan bir çizgede $A^n$ matrisinin $(i, j)$ elemanı, $i$ köşesinden $j$ köşesine uzunluğu $n$ olan yürüyüşlerin sayısını verir. Bu kısım bütün kuvvetleri tek bir üreteç fonksiyonda toplar. Bu fonksiyon, elemanları rasyonel olan ve ortak paydası $\det(I - xA)$ olan bir matristir. Kapalı yürüyüşlerin de kendine ait bir üreteç fonksiyonu vardır.

## Kuvvetlerin serisi

$A$, $m \times m$ bir matris olsun. Elemanlarının 0 ya da 1 olmasını istemiyoruz, çünkü bir sonraki kısım onlara ağırlık olarak bir anlam verir. Elemanları formal kuvvet serisi olan bir matris, katsayıları matris olan bir kuvvet serisiyle aynı şeydir ve
$$ \sum_{n \ge 0} A^n x^n $$
ifadesini, $(i, j)$ elemanı $\sum_n (A^n)_{ij} x^n$ serisi olan matris için yazarız. Bu tür matrislerin toplamları ve çarpımları, elemanların çarpımları D1'deki gibi alınarak matrislerin olağan kurallarına uyar.

::: theorem thm:tfm-walk-gf (Bir matrisin kuvvetlerinin serisi)
$A$, $m \times m$ bir matris olsun. O zaman $I - xA$ matrisinin, kuvvet serisi matrisleri arasında bir tersi vardır ve
$$ \sum_{n \ge 0} A^n x^n = (I - xA)^{-1} . $$ {#eq:tfm-walk-gf}
:::

::: proof
$S = \sum_n A^n x^n$ olsun. $(I - xA) S$ çarpımında $x^n$ katsayısı, $n \ge 1$ için $A^n - A \cdot A^{n-1} = 0$, $n = 0$ için $I$'dır. Demek ki $(I - xA) S = I$ ve aynı şekilde $S (I - xA) = I$.
:::

::: lean thm:tfm-walk-gf
:::

İspat, D1'deki geometrik serinin toplamıdır (@thm:geometric-series-formal); yalnız sayının yerinde bir matris vardır. Tersin elemanlarını bulmak için ek matrisi kullanırız. Ek matrisin A1'deki ispatı yalnızca elemanların toplamlarını ve çarpımlarını kullanır; bu yüzden determinantın tersi olduğu sürece @prop:adjugate kuvvet serisi matrisleri için de geçerlidir. $M_{(j,i)}$, $M$ matrisinden $j$. satır ve $i$. sütun silinerek elde edilen matris olsun.

::: proposition prop:tfm-cramer-entries (Elemanlar, determinantların oranı olarak) {lean="none: this library has only the adjugate identity, not the formula for the series of the entries"}
$A$, $m \times m$ bir matris ve $Q(x) = \det(I - xA)$ olsun. O zaman
$$ \sum_{n \ge 0} (A^n)_{ij} x^n = \frac{(-1)^{i+j} \det (I - xA)_{(j,i)}}{Q(x)} . $$ {#eq:tfm-cramer-entries}
Paydanın sabit terimi 1'dir ve derecesi en çok $m$'dir. Payın derecesi en çok $m - 1$'dir. $Q$ polinomu $x^m p_A(1/x)$'tir; burada $p_A$, $A$ matrisinin karakteristik polinomudur. Ayrıca şu eşitlik geçerlidir:
$$ Q(x) = 1 - (\operatorname{tr} A) x + \dots + (-1)^m (\det A) x^m . $$
:::

::: proof
$I - xA$ matrisinin her elemanı $x$ cinsinden bir polinomdur, bu yüzden $Q$ bir polinomdur ve $x = 0$ için değeri $\det I = 1$'dir. Demek ki $Q$'nun kuvvet serileri arasında bir tersi vardır. $I - xA$ matrisinin ek matrisinin $(i, j)$ elemanı, $(j, i)$ elemanının kofaktörüdür. Bu da @eq:tfm-cramer-entries ifadesinin payıdır ve @prop:adjugate formülü verir. $I - xA$ matrisinin her elemanının derecesi en çok 1'dir, bu yüzden $m$ ya da $m - 1$ boyutlu bir determinantın derecesi en çok $m$ ya da $m - 1$'dir. Son olarak $x \ne 0$ için $I - xA = x (x^{-1} I - A)$ olduğundan $Q(x) = x^m \det(x^{-1} I - A) = x^m p_A(1/x)$'tir. $Q$'nun katsayıları, $p_A$'nın katsayılarının ters sırayla yazılmış hâlidir ve @prop:eig-charpoly-coefficients bunları verir.
:::

Böylece her $(A^n)_{ij}$ dizisinin paydası $Q$ olan rasyonel bir üreteç fonksiyonu vardır ve @thm:gf-rational gereğince, $Q(x) = 1 - c_1 x - \dots - c_m x^m$ olmak üzere $n \ge m$ için $a_n = c_1 a_{n-1} + \dots + c_m a_{n-m}$ indirgeme bağıntısını sağlar. İki determinantın oranında pay ile paydanın ortak bir çarpanı olabilir; o zaman elemanın indirgeme bağıntısı daha kısadır.

$A = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}$ matrisi için $Q(x) = (1 - x) \cdot 1 - x^2 = 1 - x - x^2$ ve şu eşitliği buluruz:
$$ (I - xA)^{-1} = \frac{1}{1 - x - x^2} \begin{bmatrix} 1 & x \\ x & 1 - x \end{bmatrix} . $$
@eq:gf-fibonacci eşitliğinden $(1, 2)$ elemanı $\sum F_n x^n$'dir. Yani $A^n$ matrisinin $(1, 2)$ elemanı $F_n$, $(1, 1)$ elemanı $F_{n+1}$'dir.

## Kapalı yürüyüşler ve iz

Uzunluğu $n$ olan bir kapalı yürüyüş, aynı köşede başlar ve biter. $i$ köşesinde başlayan kapalı yürüyüşlerin sayısı $(A^n)_{ii}$'dir. Başlangıcı işaretlenmiş bütün kapalı yürüyüşlerin sayısı ise $\operatorname{tr}(A^n)$ izidir. Bu sayının üreteç fonksiyonu yalnızca $Q$'ya bağlıdır.

::: theorem thm:tfm-cycle-trace (Kapalı yürüyüşler ve logaritmik türev) {lean="none: needs the log derivative of `det(I - xA)` over power series, long"}
$A$, $m \times m$ bir matris ve $Q(x) = \det(I - xA)$ olsun. O zaman
$$ \sum_{n \ge 1} \operatorname{tr}(A^n) \, x^n = \frac{-x Q'(x)}{Q(x)} . $$ {#eq:tfm-cycle-trace}
:::

::: proof
$I - xA$ matrisinin $k$. satırı $\mathbf{e}_k - x \mathbf{a}_k$'dir. Burada $\mathbf{a}_k$, $A$ matrisinin $k$. satırıdır. @thm:det-formula ile $\det(I - xA)$ determinantını, her satırdan birer eleman alınarak oluşturulan $m$ elemanın çarpımlarının toplamı olarak yazın ve her çarpımın türevini çarpım kuralıyla alın (@prop:gf-derivative). $k$. satırın türevi $-\mathbf{a}_k$'dir, bu yüzden şu eşitlik geçerlidir:
$$ Q'(x) = \sum_{k=1}^{m} \det B_k , $$
Burada $B_k$, $I - xA$ matrisinin $k$. satırı $-\mathbf{a}_k$ ile değiştirilmiş hâlidir. $\det B_k$ determinantını $k$. satır boyunca açın (@prop:cofactor-expansion): $\det B_k = -\sum_j a_{kj} C_{kj}$. Burada $C_{kj}$, $I - xA$ matrisinde $(k, j)$ elemanının kofaktörüdür. $C_{kj}$ kofaktörü ek matrisin $(j, k)$ elemanıdır ve bu da $Q(x)$ ile $(I - xA)^{-1}$ matrisinin $(j, k)$ elemanının çarpımıdır. Böylece şunu elde ederiz:
$$ Q'(x) = -Q(x) \sum_{k, j} a_{kj} \bigl( (I - xA)^{-1} \bigr)_{jk} = -Q(x) \operatorname{tr} \Bigl( A \sum_{n \ge 0} A^n x^n \Bigr) = -Q(x) \sum_{n \ge 0} \operatorname{tr}(A^{n+1}) x^n . $$
Her iki yanı $-x/Q(x)$ ile çarpın.
:::

$A$ matrisinin katlılıklarıyla birlikte özdeğerleri $\lambda_1, \dots, \lambda_m$ ise $Q(x) = (1 - \lambda_1 x) \cdots (1 - \lambda_m x)$ olur ve @eq:tfm-cycle-trace ifadesi $\sum_i \lambda_i x/(1 - \lambda_i x)$ hâlini alır. Dolayısıyla $\operatorname{tr}(A^n) = \lambda_1^n + \dots + \lambda_m^n$'dir. Fibonacci sayılarının matrisi için $-xQ'/Q = (x + 2x^2)/(1 - x - x^2)$ olur ve $1, 3, 4, 7, 11, \dots$ izleri, $\phi^n + \psi^n$ biçimindeki Lucas sayılarıdır.

## $\det(I - xA)$ hesaplamak

$-x Q'(x) = Q(x) \sum_{n \ge 1} \operatorname{tr}(A^n) x^n$ eşitliğinde $x^k$ katsayılarını karşılaştırın. $Q(x) = \sum_k q_k x^k$ ile bu karşılaştırma şunu verir:
$$ q_0 = 1 , \qquad q_k = -\frac{1}{k} \sum_{j=0}^{k-1} q_j \operatorname{tr}(A^{k-j}) \quad (1 \le k \le m) , $$ {#eq:tfm-newton}
Bunlar, katsayılarla kuvvetlerin izleri arasındaki Newton özdeşlikleridir. $M_k = \sum_{j < k} q_j A^{k-1-j}$ alın. Böylece $M_1 = I$ ve $M_{k+1} = A M_k + q_k I$ olur. O zaman @eq:tfm-newton içindeki toplam $\operatorname{tr}(A M_k)$'dir. Bu, Faddeev ve Le Verrier'nin indirgeme bağıntısıdır ve yaklaşık $m$ matris çarpımı gerektirir.

::: algorithm alg:tfm-faddeev ($\det(I - xA)$ polinomu)
1. girdi: $m \times m$ bir matris $A$
2. $q_0 \leftarrow 1$, $M \leftarrow I$
3. $k = 1, 2, \dots, m$ için:
4. | $M \leftarrow A M$
5. | $q_k \leftarrow -\operatorname{tr}(M)/k$
6. | $M \leftarrow M + q_k I$
7. şunu döndürün: $q_0 + q_1 x + \dots + q_m x^m$
:::

$k$'ye bölme tam bölmedir ama aradaki adımlar genel olarak kesir gerektirir. Bu yüzden `examples/D2/transfer` içindeki `DetIMinusXA` fonksiyonu `big.Rat` tipiyle çalışır:

```go file=examples/D2/transfer/transfer.go region=faddeev
for k := 1; k <= m; k++ {
    AM := make([][]*big.Rat, m)
    tr := new(big.Rat)
    for i := range m {
        AM[i] = make([]*big.Rat, m)
        for j := range m {
            s := new(big.Rat)
            for l := range m {
                a := new(big.Rat).SetInt64(A[i][l])
                s.Add(s, a.Mul(a, M[l][j]))
            }
            AM[i][j] = s
        }
        tr.Add(tr, AM[i][i])
    }
    c[k] = tr.Neg(tr.Quo(tr, big.NewRat(int64(k), 1)))
    for i := range m {
        AM[i][i].Add(AM[i][i], c[k])
    }
    M = AM
}
```

Fonksiyon, `examples/D2/poly` içindeki polinom tipinde bir değer döndürür. `WalkGF` fonksiyonu bu polinomu $\sum_n (A^n)_{ij} x^n$ serisinin ilk $m$ terimiyle çarpar ve çarpımı $m - 1$ derecesinde keser. Bu, ikinci bir determinant hesaplamadan @eq:tfm-cramer-entries ifadesinin payını verir. Testler, boyutu en çok 5 olan rastgele matrisler için $P/Q$ serisini $A$'nın kuvvetleriyle karşılaştırır.

::: check chk:tfm-walks
1. $A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ için $\det(I - xA)$ polinomunu ve $A^n$ elemanlarının indirgeme bağıntısını bulun.
2. Aynı matris için $\sum_n (A^n)_{11} x^n$ serisini ve ilk dört katsayısını bulun.
3. $2 \times 2$ bir matris için $q_1$ ve $q_2$'yi, $\operatorname{tr} A$ ve $\operatorname{tr}(A^2)$ değerlerinden @eq:tfm-newton ile bulun.
:::
