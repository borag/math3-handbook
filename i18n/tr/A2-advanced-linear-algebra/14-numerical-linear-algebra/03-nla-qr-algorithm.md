---
title: QR algoritması
source: content/A2-advanced-linear-algebra/14-numerical-linear-algebra/03-nla-qr-algorithm.md
source_hash: "1ebccca7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1'deki kuvvet yöntemi (@alg:power-method) yalnızca bir özdeğeri, mutlak değerce en büyük olanı bulur. J. Francis [@francis1961] ile V. Kublanovskaya'nın [@kublanovskaya1962] QR algoritması ise hepsini bulur ve her sayısal kütüphanenin özdeğer yordamlarının arkasındaki yöntem budur. İki aşamada çalışır. Sonlu bir aşama matrisi çok sayıda sıfır içeren bir biçime getirir, ardından bir yineleme köşegenin altında kalan elemanları 0'a götürür.

## Hessenberg biçimi

::: definition def:nla-hessenberg (Hessenberg matrisi)
Kare bir $H$ matrisinde $i > j + 1$ olduğunda her zaman $h_{ij} = 0$ ise $H$'ye üst **Hessenberg matrisi** (Hessenberg matrix) denir. Buna ek olarak her $j$ için $h_{j + 1, j} \neq 0$ ise $H$'ye indirgenmemiş denir.
:::

::: lean def:nla-hessenberg
:::

Yani alt köşegenin altındaki bütün elemanlar 0'dır. Üçgen bir matris daha da iyi olurdu, ama rasyonel işlemlerden ve karekök almaktan oluşan sonlu bir süreç genel olarak ona ulaşamaz, çünkü ulaşsaydı eşlik matrisi aracılığıyla her polinomun köklerini verirdi. Hessenberg biçimi, sonlu bir sürecin verebileceği en iyi biçimdir.

::: theorem thm:nla-hessenberg (Hessenberg biçimine indirgeme) {lean="none: the proof is long: an induction on the columns with one Householder reflection for each column"}
Her gerçek $n \times n$ boyutlu $A$ matrisi için, $n - 2$ Householder yansımasının çarpımı olan ve $Q^{\mathsf T} A Q$ matrisini üst Hessenberg yapan ortogonal bir $Q$ vardır.
:::

::: proof
$k = 1, \dots, n - 2$ sütunları üzerinde sırayla çalışırız ve $k$'den önceki sütunların alt köşegenin altında zaten sıfırları olduğunu varsayarız. @prop:orth-householder-target gereğince, yalnızca $k + 1, \dots, n$ koordinatlarına etki eden ve $k$. sütunun $k + 1, \dots, n$ elemanlarını $e_{k + 1}$'in bir katına götüren bir $P_k$ yansıması vardır. Soldan $P_k$ ile çarpmak, $k$. sütunun $k + 2, \dots, n$ elemanlarını sıfır yapar ve $1, \dots, k$ satırlarını değiştirmez. Sağdan $P_k = P_k^{\mathsf T}$ ile çarpmak yalnızca $k + 1, \dots, n$ sütunlarını karıştırır, bu yüzden $1, \dots, k$ sütunlarındaki sıfırlar korunur. $n - 2$ adımdan sonra $Q = P_1 P_2 \cdots P_{n - 2}$ olur.
:::

Birinci sütunu köşegenin altında sıfır yapan bir yansıma bütün satırlara etki ederdi ve sağdan çarpımı birinci sütunu yeniden doldururdu. İndirgemenin bir satır aşağıda durmasının nedeni budur. Maliyeti yaklaşık $\frac{10}{3} n^3$ işlemdir ve `examples/A2/qralg` içindeki `Hessenberg` fonksiyonu onu uygular.

## QR adımı

::: theorem thm:nla-qr-step (Bir QR adımı)
$H$, $n \times n$ boyutlu bir üst Hessenberg matrisi ve $s$ bir gerçek sayı olsun. $G_1, \dots, G_{n - 1}$, $H - sI$ matrisini $R = G_{n - 1}^{\mathsf T} \cdots G_1^{\mathsf T} (H - sI)$ üst üçgen matrisine indirgeyen düzlem dönmeleri olsun; burada $G_k$, $k$ ve $k + 1$ koordinatlarında etki eder. $Q = G_1 \cdots G_{n - 1}$ olsun. O zaman şu geçerlidir:
$$ H' = RQ + sI = Q^{\mathsf T} H Q , $$ {#eq:nla-qr-step}
Bu yüzden $H'$ matrisinin özdeğerleri $H$'nin özdeğerleridir ve $H'$ bir üst Hessenberg matrisidir.
:::

::: proof
$H - sI = QR$ eşitliğinden $R = Q^{\mathsf T}(H - sI)$ bulunur, dolayısıyla $RQ + sI = Q^{\mathsf T}(H - sI) Q + sI = Q^{\mathsf T} H Q$ olur. Benzerlik özdeğerleri korur. Biçime gelince, $RQ = R G_1 \cdots G_{n - 1}$ olur ve sağdan $G_k$ ile çarpmak $k$ ve $k + 1$ sütunlarını birleştirir. Bu çarpma köşegenin altında yalnızca $(k + 1, k)$ konumunu doldurabilir. Üçgen $R$'den başlayan $n - 1$ çarpım en fazla alt köşegeni doldurur.
:::

::: lean thm:nla-qr-step
:::

$s$ bir özdeğer değilse $H - sI$ tersinirdir ve QR ayrışımı, $Q$'nun sütunlarının işaretleri farkıyla tektir. Bu yüzden aynı sonuç her QR ayrışımı için geçerlidir. Bir adım yaklaşık $6n^2$ çarpmaya mal olur, yoğun bir matriste ise $n^3$ çarpma gerekir. Go kodunda adım dönmeleri saklar, onları önce satırlara, sonra $R$'nin sütunlarına uygular:

```go file=examples/A2/qralg/qralg.go region=step
c := make([]float64, n)
sn := make([]float64, n)
for k := 0; k < n-1; k++ { // rotate rows k, k+1 to zero r[k+1][k]
    x, y := r[k][k], r[k+1][k]
    d := math.Hypot(x, y)
    c[k], sn[k] = 1, 0
    if d > 0 {
        c[k], sn[k] = x/d, y/d
    }
    for j := k; j < n; j++ {
        a, b := r[k][j], r[k+1][j]
        r[k][j] = c[k]*a + sn[k]*b
        r[k+1][j] = -sn[k]*a + c[k]*b
    }
}
for k := 0; k < n-1; k++ { // R Q: rotate columns k, k+1 back
    top := k + 2
    if top > n {
        top = n
    }
    for i := 0; i < top; i++ {
        a, b := r[i][k], r[i][k+1]
        r[i][k] = c[k]*a + sn[k]*b
        r[i][k+1] = -sn[k]*a + c[k]*b
    }
}
for i := 0; i < n; i++ {
    r[i][i] += s
}
```

## Adımlar neden yakınsar

$s = 0$ alın ve $H_0 = A$, $H_{k - 1} = Q_k R_k$, $H_k = R_k Q_k$ yazın. Tümevarımla $A^k = (Q_1 \cdots Q_k)(R_k \cdots R_1)$ olur (@exr:nla-qr-power) ve bu, $A^k$ için bir QR ayrışımıdır. Dolayısıyla $Q_1 \cdots Q_k$ matrisinin ilk sütunu, uzunluğu 1'e ölçeklenmiş $A^k e_1$ vektörüdür, yani kuvvet yönteminin vektörüdür. İlk $j$ sütun, $e_1, \dots, e_j$ vektörlerinin gerdiği uzayın $A^k$ altındaki görüntüsünü gerer. Özdeğerlerin mutlak değerleri $\lvert \lambda_1 \rvert > \cdots > \lvert \lambda_n \rvert$ biçiminde birbirinden farklıysa bu gerilen uzaylar değişmez alt uzaylara yakınsar ve $H_k$ matrisinin $(j + 1, j)$ elemanı $\lvert \lambda_{j + 1} / \lambda_j \rvert^k$ gibi 0'a yakınsar. @fig:nla-opening içindeki resim bunu $1/2$ oranıyla gösteriyor.

1'e yakın bir oran yakınsamayı yavaşlatır, bir kaydırma ise bunu düzeltir. $A^{-k} = (R_k \cdots R_1)^{-1} (Q_1 \cdots Q_k)^{\mathsf T}$ eşitliğinden, $Q_1 \cdots Q_k$ matrisinin son sütunu ölçeklenmiş $(A^{\mathsf T})^{-k} e_n$ vektörüdür, yani algoritma ters yineleme yapar. Bir $s$ kaydırmasıyla $(A^{\mathsf T} - sI)^{-1}$ ile ters yineleme yapar ve $(n, n - 1)$ elemanı her adımda $\lvert \lambda_n - s \rvert / \lvert \lambda_{n - 1} - s \rvert$ çarpanıyla küçülür. Burada $\lambda_n$, $s$'ye en yakın özdeğer, $\lambda_{n - 1}$ ise ondan sonraki en yakın özdeğerdir. $\lambda_n$'ye yakın bir kaydırma bu çarpanı çok küçültür. $s = h_{nn}$ Rayleigh kaydırması, $\lambda_n$ için o anki tahmindir ve doğru basamak sayısını her adımda iki katına çıkarır. $H$'nin son $2 \times 2$ bloğunun iki özdeğerinden $h_{nn}$'ye daha yakın olanı olan Wilkinson kaydırması da aynı derecede iyi çalışır ve Rayleigh kaydırmasının takıldığı durumlardan kaçınır (@exr:nla-qr-by-hand). @fig:nla-qr-convergence içindeki resim üç seçimi karşılaştırıyor.

::: figure fig:nla-qr-convergence {fig=a2-nla-qr-convergence width=0.95}
@fig:nla-opening içindeki matris için $H_k$ matrisinin $(6, 5)$ elemanının mutlak değeri. Kaydırma yokken (daireler) her adımda $\lambda_6 / \lambda_5 = 1/2$ çarpanıyla küçülür. $s = h_{nn}$ Rayleigh kaydırmasıyla ve Wilkinson kaydırmasıyla altı adım içinde $10^{-15}$'in altına düşer.
:::

$\lvert h_{n, n - 1} \rvert$ değeri, tolerans çarpı $\lvert h_{n - 1, n - 1} \rvert + \lvert h_{nn} \rvert$ değerinin altına düşünce onu 0 yaparız. O zaman $h_{nn}$, $H$'ye tolerans içinde yakın bir matrisin özdeğeridir ve ilk $n - 1$ satır ve sütunla devam ederiz. Buna deflasyon denir.

::: algorithm alg:nla-qr (Kaydırmalı QR algoritması)
1. $A$ matrisini @thm:nla-hessenberg ile Hessenberg biçimindeki $H$ matrisine indirgeyin
2. $H$ matrisi $1 \times 1$'den büyük olduğu sürece:
3. | $\lvert h_{n, n - 1} \rvert$ toleransın altındaysa $h_{nn}$'yi kaydedin ve son satırı ve son sütunu silin
4. | değilse $s$ Wilkinson kaydırmasını alın ve @thm:nla-qr-step ile $H$'yi $RQ + sI$ ile değiştirin
5. kalan son elemanı kaydedin
:::

Uygulamada her özdeğer için yaklaşık iki adım yeter, bu yüzden bütün algoritma yaklaşık $10 n^3$ işleme mal olur ve bunun çoğu indirgemededir. Her adım ortogonaldir, bu yüzden @prop:nla-householder-stable önermesindeki akıl yürütmeyle, hesaplanan özdeğerler, $\lVert E \rVert_2$ değeri $u \lVert A \rVert_2$'nin ılımlı bir katı olan bir $A + E$ matrisinin kesin özdeğerleridir. Gerçek bir matrisin karmaşık özdeğerleri olabilir ve gerçek kaydırmalarla bunlara yakınsanamaz. Francis'in çift kaydırması bunları gerçek aritmetikte ele alır (@exr:nla-francis). Simetrik bir matriste Hessenberg biçimi üç köşegenlidir ve bir adım yalnızca $O(n)$ işleme mal olur (@exr:nla-tridiagonal).

::: check chk:nla-qr-algorithm
1. $5 \times 5$ boyutlu bir üst Hessenberg matrisinin hangi elemanları 0 olmalıdır?
2. QR adımı özdeğerleri neden korur?
3. Özdeğerler $10$, $9.9$ ve $1$ iken ve kaydırma yokken, hangi alt köşegen elemanı 0'a yavaş yakınsar?
:::
