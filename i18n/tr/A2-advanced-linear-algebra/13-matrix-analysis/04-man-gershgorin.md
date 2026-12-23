---
title: Özdeğerlerin bulunduğu yer
source: content/A2-advanced-linear-algebra/13-matrix-analysis/04-man-gershgorin.md
source_hash: "7b243e14"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Büyük bir matrisin özdeğerlerini bulmak pahalıdır, ama onları içeren bir bölge, elemanların üzerinden yalnızca tek bir geçişle bulunur. A1, bu bölgeyle @exr:eig-gershgorin alıştırmasında karşılaşmıştı. Burada bölgeyi, her parçadaki özdeğerleri sayan ikinci yarısıyla birlikte ispatlıyoruz. Sonra matris değiştiğinde özdeğerlerin ne kadar kaydığını soruyoruz.

::: definition def:man-gershgorin-disc (Gershgorin diski)
$A$, $n \times n$ karmaşık bir matris olsun ve $R_i = \sum_{j \ne i} |a_{ij}|$ olsun. $A$ matrisinin $i$ numaralı **Gershgorin diski** (Gershgorin disc), $D_i = \{ z \in \mathbb{C} : |z - a_{ii}| \le R_i \}$ kapalı diskidir.
:::

::: lean def:man-gershgorin-disc
:::

::: theorem thm:man-gershgorin (Gershgorin)
$A$, $n \times n$ karmaşık bir matris olsun.

1. $A$ matrisinin her özdeğeri $D_1 \cup \dots \cup D_n$ birleşimindedir.
2. $k$ diskin birleşimi diğer $n - k$ diskin hiçbiriyle kesişmiyorsa, bu birleşim cebirsel katlılık hesaba katılarak $A$ matrisinin tam olarak $k$ özdeğerini içerir.
:::

::: proof
1. $x \ne 0$ için $Ax = \lambda x$ olsun ve $|x_i|$, $|x_j|$ değerlerinin en büyüğü olsun. $i$ numaralı satır $(\lambda - a_{ii}) x_i = \sum_{j \ne i} a_{ij} x_j$ verir. Buradan $|\lambda - a_{ii}| \, |x_i| \le R_i |x_i|$ ve $\lambda \in D_i$ olur.
2. $D$, $A$ matrisinin köşegeni olsun ve $0 \le t \le 1$ için $A(t) = D + t(A - D)$ olsun. $A(t)$ matrisinin disklerinin merkezleri $a_{ii}$, yarıçapları $t R_i$ olduğundan bu diskler $A$ matrisinin disklerinin içinde kalır. $G$, $k$ diskin birleşimi, $H$ da diğerlerinin birleşimi olsun. Madde 1 gereğince her $A(t)$ matrisinin özdeğerleri $G \cup H$ içindedir ve $G$ ile $H$ kapalı ve ayrıktır. Bir polinomun kökleri katsayılarına sürekli bağlıdır [@hornjohnson2013, Ek D]. Bu yüzden $A(t)$ matrisinin özdeğerleri sürekli yollar boyunca hareket eder ve hiçbir yol $G$'den $H$'ye sıçrayamaz. $t = 0$ için özdeğerler merkezlerdir ve bunların $k$ tanesi $G$ içindedir. Yani $G$, her $t$ için, $t = 1$ için de, $k$ özdeğer içerir.
:::

::: lean thm:man-gershgorin
:::

@fig:man-eigenvalue-paths, ispattaki yolları 4. mertebeden bir matris için çiziyor. Bölümün başındaki @fig:man-opening ise sayımı 6. mertebeden bir matris için gösteriyor. Birbiriyle kesişen bir disk grubu özdeğerlerini birleşiminin herhangi bir yerinde, hatta hepsini tek bir diskte tutabilir, ama birini dışarı veremez.

::: figure fig:man-eigenvalue-paths {fig=a2-man-eigenvalue-paths width=0.95}
$D = \operatorname{diag}(0, 1.8, 4.5 + 1.2i, 1.5 - 2.5i)$ için, $0 \le t \le 1$ aralığında $A(t) = D + t(A - D)$ matrisinin özdeğerleri. Yollar merkezlerde (içi boş noktalar) başlar ve $A$ matrisinin özdeğerlerinde (dolu noktalar) biter. 1 ve 2 numaralı diskler kesişir ve bu iki yol $t = 0.95$ yakınında birbirine yaklaşır, ama ikisi de iki diskin birleşiminde kalır. Tek başına duran disklerin her biri bir özdeğer tutar.
:::

$A^{\mathsf T}$ matrisi $A$ ile aynı özdeğerlere sahip olduğundan teorem sütun diskleri için de geçerlidir, yarıçaplar $\sum_{i \ne j} |a_{ij}|$ olur. $S = \operatorname{diag}(s_1, \dots, s_n)$ ve tüm $s_i > 0$ olmak üzere $S^{-1} A S$ benzerliği özdeğerleri ve merkezleri korur, yarıçapları $\sum_{j \ne i} |a_{ij}| s_j / s_i$ değerlerine çevirir. $S$ iyi seçilirse bir disk küçülür ve böylece bir özdeğer ayrılır. @exr:man-gershgorin-compute bunu gösterir.

::: corollary cor:man-diagonally-dominant (Köşegen baskın matrisler)
Her $i$ için $|a_{ii}| > R_i$ ise $A$ tersinirdir.
:::

::: proof
Hiçbir disk $0$ değerini içermez, bu yüzden $0$ bir özdeğer değildir.
:::

::: lean cor:man-diagonally-dominant
:::

Her $i$ için $|a_{ii}| > R_i$ olan bir matrise kesin olarak köşegen baskın denir. Bu tür matrisler birçok ayrık modelden gelir ve @exr:man-iteration içindeki Jacobi yinelemesi bunlar için yakınsar. `examples/A2/gershgorin` içindeki diskler, satırlar üzerinden tek bir geçişle bulunur:

```go file=examples/A2/gershgorin/gershgorin.go region=discs
discs := make([]Disc, n)
for i := 0; i < n; i++ {
    r := 0.0
    for j := 0; j < n; j++ {
        if j != i {
            r += cmplx.Abs(a[i][j])
        }
    }
    discs[i] = Disc{Center: a[i][i], Radius: r}
}
```

`Groups` fonksiyonu daha sonra doğrudan ya da başka disklerin aracılığıyla kesişen diskleri birleştirir ve her grubun sayısını verir.

## Bauer ve Fike teoremi

Diskler, $A$ matrisinin özdeğerlerinin nerede olduğunu söyler. İkinci soru, $A$ matrisi $A + E$ olduğunda özdeğerlerin ne kadar kaydığıdır. $A$ köşegen ise $A + E$ matrisinin diskleri hemen bir cevap verir. Köşegenleştirilebilir bir $A$ için önce tabanı değiştiririz.

::: proposition prop:man-bauer-fike (Bauer ve Fike) {lean="none: the statement uses the condition number in the p-norms for p equal to 1, 2 and infinity, which this library does not have"}
$A = V \Lambda V^{-1}$ ve $\Lambda = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$ olsun, $p$ de $1$, $2$ ya da $\infty$ olsun. $A + E$ matrisinin her $\mu$ özdeğeri için şu eşitsizlik geçerlidir:
$$ \min_i |\mu - \lambda_i| \le \kappa_p(V) \, \lVert E \rVert_p . $$
:::

::: proof
$\mu$, $A$ matrisinin bir özdeğeriyse ispatlanacak bir şey yoktur. Değilse $\Lambda - \mu I$ tersinirdir ve
$$ A + E - \mu I = V (\Lambda - \mu I) \left( I + K \right) V^{-1}, \qquad K = (\Lambda - \mu I)^{-1} V^{-1} E V . $$
Bu matris tekildir, bu yüzden $I + K$ tekildir ve $-1$, $K$ matrisinin bir özdeğeridir. @prop:man-rho-norm gereğince $1 \le \rho(K) \le \lVert K \rVert_p$ olur. @eq:man-norm-formulas gereğince köşegen bir matrisin $p$-normu $\max_i |d_i|$ olduğundan $\lVert (\Lambda - \mu I)^{-1} \rVert_p = 1 / \min_i |\mu - \lambda_i|$ bulunur. Böylece $1 \le \kappa_p(V) \, \lVert E \rVert_p / \min_i |\mu - \lambda_i|$ olur.
:::

Normal bir matris için $V$ üniter olabilir, yani $\kappa_2(V) = 1$ olur: her özdeğer en çok $\lVert E \rVert_2$ kadar kayar. Normallikten uzak bir matris için $\kappa(V)$ büyüktür ve köşegenleştirilemeyen bir matrisin hiç $V$ matrisi yoktur. @prop:jor-perturbation içindeki Jordan bloğu, $|\varepsilon|$ büyüklüğündeki bir değişiklik için $0$ özdeğerini $|\varepsilon|^{1/n}$ kadar kaydırır. @fig:man-bauer-fike iki durumu karşılaştırıyor.

::: figure fig:man-bauer-fike {fig=a2-man-bauer-fike width=0.95}
$\lVert E \rVert_2 = 10^{-4}$ olan 60 rastgele karmaşık $E$ için, 8. mertebeden iki $A$ matrisi için $A + E$'nin özdeğerleri. (a) $C$ devirli kaydırma olmak üzere $A = 0.3 C$ normaldir ve $A + E$ matrisinin özdeğerleri $A$ matrisinin sekiz özdeğerinin üzerinde durur. (b) $A = J_8(0)$: $0$ özdeğeri, yarıçapı $(10^{-4})^{1/8} \approx 0.32$ olan çemberin (kesikli) yakınında sekiz değere ayrılır.
:::

::: check chk:man-gershgorin
1. $\begin{bmatrix} 4 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & -4 \end{bmatrix}$ matrisinin Gershgorin disklerini çizin. Her disk kaç özdeğer içerir?
2. $\begin{bmatrix} 3 & 1 & 1 \\ 1 & -4 & 2 \\ 0 & 1 & 2 \end{bmatrix}$ matrisi tersinir mi?
3. Normal bir matrisin özdeğerleri 1, 2 ve 3'tür ve $\lVert E \rVert_2 = 0.1$. $A + E$ matrisinin özdeğerleri nerededir?
:::
