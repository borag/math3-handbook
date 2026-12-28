---
title: Karakteristik polinom
source: content/A1-linear-algebra/08-eigenvalues/02-characteristic-polynomial.md
source_hash: "1126b074"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@ex:eig-test içinde bir $\lambda$ sayısını, $(A - \lambda I)\mathbf{v} = \mathbf{0}$ denkleminin sıfırdan farklı bir çözümü olup olmadığını sorarak test ettik. Bölüm 7 bu testi tek bir denkleme dönüştürür. Bir kare matrisin sıfır uzayı, ancak ve ancak matris tersinir değilse sıfırdan farklıdır ve @thm:det-invertible gereğince bu, ancak ve ancak determinantı 0 ise olur. Bu yüzden determinantı sıfır yapan $\lambda$ sayılarını ararız. $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ için,
$$ \det(\lambda I - A) = \begin{vmatrix} \lambda - 4 & -1 \\ -2 & \lambda - 3 \end{vmatrix} = (\lambda - 4)(\lambda - 3) - 2 = \lambda^2 - 7\lambda + 10 . $$
Bu, $\lambda$ cinsinden bir polinomdur ve $(\lambda - 5)(\lambda - 2)$ olarak çarpanlarına ayrılır. Kökleri 5 ve 2, denemeyle bulduğumuz iki özdeğerdir ve artık başka özdeğer olmadığını biliyoruz.

## Polinom

::: definition def:characteristic-polynomial (Karakteristik polinom)
$A$, $n \times n$ bir matris olsun. $A$ matrisinin **karakteristik polinom**u (characteristic polynomial) şudur:
$$ p_A(\lambda) = \det(\lambda I - A) . $$ {#eq:eig-charpoly}
$p_A(\lambda) = 0$ denklemine $A$ matrisinin [karakteristik denklem]{.idx}i denir.
:::

::: lean def:characteristic-polynomial
:::

Birçok kitap bunun yerine $\det(A - \lambda I)$ kullanır. İkisi arasındaki tek fark $(-1)^n$ çarpanıdır, çünkü $A - \lambda I = -(\lambda I - A)$ ve $n \times n$ bir $M$ matrisi için $\det(-M) = (-1)^n \det M$ olur. Dolayısıyla kökleri aynıdır. Biz $\det(\lambda I - A)$ ifadesini kullanırız, çünkü bir sonraki önermenin gösterdiği gibi ilk katsayısı 1'dir ve Lean ile Mathlib de bunu kullanır.

::: theorem thm:eigenvalue-root (Özdeğerler köklerdir)
$A$, $n \times n$ bir matris ve $\lambda$ bir sayı olsun. O zaman $\lambda$, ancak ve ancak $p_A(\lambda) = 0$ ise $A$ matrisinin bir özdeğeridir.
:::

::: proof
@def:eigenvalue gereğince $\lambda$, ancak ve ancak $A\mathbf{v} = \lambda\mathbf{v}$ olan, yani $(\lambda I - A)\mathbf{v} = \mathbf{0}$ koşulunu sağlayan bir $\mathbf{v} \neq \mathbf{0}$ varsa bir özdeğerdir. @thm:invertible-elementary gereğince böyle bir $\mathbf{v}$, ancak ve ancak $\lambda I - A$ tersinir değilse vardır. @thm:det-invertible gereğince bu, ancak ve ancak $\det(\lambda I - A) = 0$ ise olur.
:::

::: lean thm:eigenvalue-root
:::

Demek ki özdeğer aramak, tek bir polinomun köklerini aramaktır. Bu polinomun en basit katsayısı, @exr:trace-ab ile ve Bölüm 6'da karşılaştığınız bir sayıdır.

::: definition def:trace (İz)
$n \times n$ bir $A$ matrisinin **iz**i (trace), köşegen elemanlarının toplamıdır:
$$ \operatorname{tr} A = a_{11} + a_{22} + \dots + a_{nn} . $$
:::

::: lean def:trace
:::

$\begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ matrisinin izi 7, determinantı 10'dur. Bunlar $\lambda^2 - 7\lambda + 10$ polinomundaki sayılardır. Sonraki önerme bunun bir rastlantı olmadığını ve her $n$ için diğer katsayıların ne olduğunu söyler. $A$ matrisinin $k$ boyutlu bir [esas minör]{.idx}ü (principal minor), $k$ indisli bir $T$ kümesindeki numaralara sahip satırları ve sütunları tutan $k \times k$ boyutlu $A_T$ matrisinin determinantıdır. $3 \times 3$ bir matris için 2 boyutlu esas minörler, Bölüm 7'deki $M_{11}$, $M_{22}$ ve $M_{33}$ minörleridir. 1 boyutlu esas minörler ise köşegen elemanlarıdır.

::: proposition prop:eig-charpoly-coefficients (Katsayılar)
$A$, $n \times n$ bir matris olsun. O zaman
$$ p_A(\lambda) = \lambda^n - s_1 \lambda^{n-1} + s_2 \lambda^{n-2} - \dots + (-1)^n s_n , $$
burada $s_k$, $A$ matrisinin $k$ boyutlu bütün esas minörlerinin toplamıdır. Özellikle $p_A$ polinomunun derecesi $n$, baş katsayısı 1'dir, $\lambda^{n-1}$ katsayısı $-\operatorname{tr} A$'dır ve sabit terim $p_A(0) = (-1)^n \det A$ olur.
:::

::: proof
Bu ispat biraz emek ister. İlk okumada $n = 2$ ve $n = 3$ durumlarını elle kontrol edip ispata sonra dönebilirsiniz.

$\lambda I - A$ matrisinin $j$. sütunu $\lambda\mathbf{e}_j - \mathbf{a}_j$ olur. Burada $\mathbf{a}_j$, $A$ matrisinin $j$. sütunudur. Determinant, Bölüm 7'nin kurallarına ve @prop:det-transpose önermesine göre her sütunda doğrusaldır. $n$ sütunun her birini iki parçaya ayırın. Bu, $\det(\lambda I - A)$ ifadesini $2^n$ determinantın toplamı olarak yazar. Her toplam terimi, $\lambda\mathbf{e}_j$ parçasını aldığımız sütunların bir $S$ kümesine karşılık gelir:
$$ \det(\lambda I - A) = \sum_{S} \lambda^{|S|} \det M_S , $$
burada $M_S$ matrisinin $j$. sütunu, $j$ indisi $S$ içindeyse $\mathbf{e}_j$, $S$ içinde değilse $-\mathbf{a}_j$ olur. $\det M_S$ değerini, $j$ elemanı $S$ içinde olan bir $\mathbf{e}_j$ sütunu boyunca kofaktörlerle açın (@prop:cofactor-expansion). Bu sütunun sıfırdan farklı tek elemanı vardır: $j$. satırdaki 1, işareti de $(-1)^{j+j} = 1$. Yani $\det M_S$, $M_S$ matrisinden $j$. satır ve $j$. sütun atılarak elde edilen matrisin determinantıdır. Daha küçük matriste, $S$ içindeki $i$ ile numaralanan diğer $\mathbf{e}_i$ sütunlarının 1'i hâlâ köşegendedir. $S$ kümesinin her elemanı için bunu yineleyin. Geriye kalan, yalnızca $S$ içinde olmayan indislerin $T$ kümesindeki satırları ve sütunları olan $-A$ matrisidir. Dolayısıyla $\det M_S = \det(-A_T) = (-1)^{|T|} \det A_T$ olur. $T$ boş olduğunda $S$ bütün $n$ sütunu içerir, $M_S = I$ ve $\det M_S = 1$ olur. Terimleri $k = |T|$ değerine göre gruplayın; böylece $|S| = n - k$ olur:
$$ \det(\lambda I - A) = \sum_{k=0}^{n} (-1)^k \Big( \sum_{|T| = k} \det A_T \Big) \lambda^{n-k} , $$
elde edilir. Bu, istenen formüldür. $k = 1$ için 1 boyutlu esas minörler köşegen elemanlarıdır ve toplamları $\operatorname{tr} A$ olur. $k = n$ için tek küme $T = \{1, \dots, n\}$ kümesidir ve $\det A_T = \det A$ olur.
:::

::: lean prop:eig-charpoly-coefficients
:::

$n$. dereceden bir polinomun en çok $n$ kökü vardır. @thm:eigenvalue-root ile bu, ilk sayımı verir.

::: corollary cor:eig-at-most-n (En çok $n$ özdeğer)
$n \times n$ bir matrisin en çok $n$ farklı özdeğeri vardır.
:::

::: lean cor:eig-at-most-n
:::

Küçük matrisler için önerme, $\det(\lambda I - A)$ ifadesini açmadan, birkaç minörle polinomu verir:
$$ \begin{aligned} n = 2: &\quad p_A(\lambda) = \lambda^2 - (\operatorname{tr} A)\lambda + \det A , \\ n = 3: &\quad p_A(\lambda) = \lambda^3 - (\operatorname{tr} A)\lambda^2 + (M_{11} + M_{22} + M_{33})\lambda - \det A . \end{aligned} $$ {#eq:eig-charpoly-small}

::: algorithm alg:charpoly-small (Küçük bir matrisin karakteristik polinomu)
1. $t = \operatorname{tr} A$ ve $d = \det A$ değerlerini hesaplayın
2. $n = 2$ ise $1, -t, d$ katsayılarını döndürün
3. $n = 3$ ise $m = M_{11} + M_{22} + M_{33}$ değerini hesaplayın ve $1, -t, m, -d$ katsayılarını döndürün
:::

Go ile, $3 \times 3$ bir matris için:

```go file=examples/A1/eigen/charpoly.go region=three
t := a[0][0] + a[1][1] + a[2][2]         // the trace
m := a[1][1]*a[2][2] - a[1][2]*a[2][1] + // M11
    a[0][0]*a[2][2] - a[0][2]*a[2][0] + // M22
    a[0][0]*a[1][1] - a[0][1]*a[1][0] // M33
d := a[0][0]*(a[1][1]*a[2][2]-a[1][2]*a[2][1]) -
    a[0][1]*(a[1][0]*a[2][2]-a[1][2]*a[2][0]) +
    a[0][2]*(a[1][0]*a[2][1]-a[1][1]*a[2][0]) // det A along row 1
return [4]float64{1, -t, m, -d}
```

::: example ex:eig-three-by-three ($3 \times 3$ bir matris)
$B = \begin{bmatrix} 2 & 1 & 0 \\ 1 & 3 & 1 \\ 0 & 1 & 2 \end{bmatrix}$ olsun. İzi 7'dir. Minörler $M_{11} = 3 \cdot 2 - 1 \cdot 1 = 5$, $M_{22} = 2 \cdot 2 - 0 \cdot 0 = 4$ ve $M_{33} = 2 \cdot 3 - 1 \cdot 1 = 5$ olur ve toplamları 14'tür. İlk satır boyunca $\det B = 2 \cdot 5 - 1 \cdot 2 + 0 = 8$ bulunur. Böylece
$$ p_B(\lambda) = \lambda^3 - 7\lambda^2 + 14\lambda - 8 . $$
Tam sayı olan bir kök, 8 sabit terimini böler. $\lambda = 1$ deneyin: $1 - 7 + 14 - 8 = 0$. $\lambda - 1$ ile bölünce $\lambda^2 - 6\lambda + 8 = (\lambda - 2)(\lambda - 4)$ elde edilir. Özdeğerler 1, 2 ve 4'tür. @fig:charpoly-graph, $p_B$ grafiğini ve eksenle üç kesişimini gösteriyor. Kontrol olarak, $1 + 2 + 4 = 7 = \operatorname{tr} B$ ve $1 \cdot 2 \cdot 4 = 8 = \det B$.
:::

::: figure fig:charpoly-graph {fig=a1-charpoly-graph width=0.7}
@ex:eig-three-by-three içindeki $B$ matrisi için $p_B(\lambda) = \lambda^3 - 7\lambda^2 + 14\lambda - 8$ grafiği. Eksenle 1, 2 ve 4 özdeğerlerinde kesişir ve düşey ekseni $p_B(0) = -\det B = -8$ noktasında keser.
:::

Örneğin sonundaki kontroller genel bir olgudur ve @thm:trace-det-eigenvalues bunu her $n$ için ispatlar: özdeğerlerin toplamı izdir, çarpımı determinanttır. $n = 2$ için bunu şimdiden görebilirsiniz. $p_A(\lambda) = (\lambda - \lambda_1)(\lambda - \lambda_2) = \lambda^2 - (\lambda_1 + \lambda_2)\lambda + \lambda_1\lambda_2$ ise, @eq:eig-charpoly-small ile karşılaştırmak $\lambda_1 + \lambda_2 = \operatorname{tr} A$ ve $\lambda_1\lambda_2 = \det A$ sonucunu verir.

## Üçgen matrisler

::: proposition prop:eig-triangular (Üçgen bir matrisin özdeğerleri)
Üst ya da alt üçgen bir matrisin özdeğerleri, köşegen elemanlarıdır.
:::

::: proof
$A$ üçgen ise $\lambda I - A$ da üçgendir ve köşegen elemanları $\lambda - a_{ii}$ olur. @prop:triangular-det gereğince $p_A(\lambda) = (\lambda - a_{11})(\lambda - a_{22}) \cdots (\lambda - a_{nn})$ olur ve kökleri $a_{11}, \dots, a_{nn}$ sayılarıdır. @thm:eigenvalue-root teoremini uygulayın.
:::

::: lean prop:eig-triangular
:::

@pit:eig-row-operations bu yüzden önemlidir. Yok etme $A$ matrisini üçgen yapar ve sonucun köşegenini okumak kolaydır, ama bu, başka özdeğerleri olan başka bir matrisin köşegenidir.

## $2 \times 2$ bir matrisin izi ve determinantı

$n = 2$ için kök formülü, özdeğerleri başka hiçbir eleman olmadan $t = \operatorname{tr} A$ ve $d = \det A$ değerlerinden bulur:
$$ \lambda = \frac{t \pm \sqrt{t^2 - 4d}}{2} . $$ {#eq:eig-quadratic}
$t^2 - 4d$ ifadesinin işareti $2 \times 2$ matrisleri üç türe ayırır. $t^2 > 4d$ ise iki farklı gerçek özdeğer vardır. $t^2 = 4d$ ise çift katlı kök olan tek bir gerçek özdeğer $t/2$ vardır. $t^2 < 4d$ ise gerçek özdeğer yoktur ve @sec:complex-eigenvalues iki karmaşık özdeğer bulur. @fig:trace-det-plane her matrisi bir düzlemin $(t, d)$ noktası olarak çizer. Burada $d = t^2/4$ parabolü türleri birbirinden ayırır.

::: figure fig:trace-det-plane {fig=a1-trace-det-plane width=0.75}
İz-determinant düzlemi. $2 \times 2$ bir matris, $(\operatorname{tr} A, \det A)$ noktasıdır. $d = t^2/4$ parabolünün altında özdeğerler gerçek ve farklıdır, parabolün üzerinde eşittir, parabolün üstünde karmaşıktır. Noktalar şunlardır: bu bölümdeki $A$ matrisi $(7, 10)$ noktasında, $P$ izdüşümü $(1, 0)$ noktasında, $R$ yansıması $(0, -1)$ noktasında, $S$ kayması parabol üzerinde $(2, 1)$ noktasında ve $Q$ dönmesi $(0, 1)$ noktasında.
:::

## Aynı polinoma sahip matrisler

Bölüm 6, tersinir bir $P$ için $A$ ve $P^{-1}AP$ matrislerine [[similar-matrices|benzer]] (@def:similar) der ve bunların, aynı doğrusal dönüşümün iki tabandaki matrisleri olduğunu gösterir. O hâlde aynı özdeğerlere sahip olmaları gerekir, çünkü özvektör, tabanın değil dönüşümün bir özelliğidir. Karakteristik polinom bunu doğrular ve @prop:similar-trace önermesini genişletir.

::: proposition prop:similar-charpoly ($A$ ve $P^{-1}AP$ için tek polinom)
$A$, $n \times n$ bir matris ve $P$, $n \times n$ tersinir bir matris olsun. O zaman $P^{-1}AP$ ve $A$ aynı karakteristik polinoma sahiptir. Dolayısıyla aynı özdeğerlere, aynı ize ve aynı determinanta sahiptirler.
:::

::: proof
$P^{-1}(\lambda I)P = \lambda I$ olduğundan $\lambda I - P^{-1}AP = P^{-1}(\lambda I - A)P$ olur. @thm:det-product çarpım kuralına göre şunu buluruz:
$$ \det(\lambda I - P^{-1}AP) = \det P^{-1} \det(\lambda I - A) \det P = \det(\lambda I - A) , $$
çünkü $\det P^{-1} \det P = \det I = 1$. Özdeğerler köklerdir (@thm:eigenvalue-root), iz ve determinant ise katsayılardır (@prop:eig-charpoly-coefficients).
:::

::: lean prop:similar-charpoly
:::

Karşıtı doğru değildir; @pit:similar-invariants içinde olduğu gibi. $I$ birim matrisinin ve $S$ kaymasının ikisi de $(\lambda - 1)^2$ polinomuna sahiptir, ama her $P$ için $P^{-1}IP = I$ olduğundan hiçbir taban değişimi $I$ matrisini $S$ matrisine dönüştürmez.

::: remark rem:eig-no-formula (Programlar özdeğerleri nasıl bulur)
$n \le 4$ için bir polinomun köklerine ilişkin formüller vardır, $n \ge 5$ için genel olarak yoktur. Asıl sorun daha önce başlar. Bir polinomun bir katsayısındaki küçük bir değişiklik köklerini çok uzağa kaydırabilir, bu yüzden önce $p_A$ polinomunu sonra köklerini hesaplayan bir program doğruluk kaybeder. Programlar özdeğerleri, matrisin kendisi üzerinde çalışan yinelemelerle bulur. @sec:power-method kısmındaki kuvvet yöntemi ve Bölüm 10'un hazırladığı QR algoritması bunlara örnektir [@trefethenbau1997, Ders 25]. Karakteristik polinom, ispatlar için ve elle yapılan küçük matrisler için bir araçtır.
:::

::: pitfall pit:eig-lambda-diagonal
$\lambda I - A$ matrisinde $\lambda$ sayısı yalnızca köşegene gider. $\det A - \lambda$ yazmak ya da $\lambda$ sayısını her elemandan çıkarmak yanlış bir polinom verir. $\begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ için doğru matris $\begin{bmatrix} \lambda - 4 & -1 \\ -2 & \lambda - 3 \end{bmatrix}$ matrisidir.
:::

::: pitfall pit:eig-sum-product
$A + B$ matrisinin özdeğerleri, $A$ ve $B$ matrislerinin özdeğerlerinin toplamı değildir ve $AB$ matrisinin özdeğerleri de çarpımları değildir. $\begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ ve $\begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$ matrislerinin ikisinin de tek özdeğeri 0'dır. Ama toplamlarının özdeğerleri 1 ve $-1$'dir. Çarpımları olan $\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$ matrisinin özdeğerleri 1 ve 0'dır. Oysa birincinin bir özdeğeri ile ikincinin bir özdeğerinin her çarpımı 0'dır.
:::

::: check chk:eig-charpoly
1. $\begin{bmatrix} 1 & 2 \\ 3 & 2 \end{bmatrix}$ matrisinin karakteristik polinomunu ve özdeğerlerini bulun.
2. $3 \times 3$ bir matrisin özdeğerleri 1, 1 ve 3'tür. İzini ve determinantını bulun.
3. Hesap yapmadan $\begin{bmatrix} 2 & 7 & 1 \\ 0 & -1 & 4 \\ 0 & 0 & 5 \end{bmatrix}$ matrisinin özdeğerlerini bulun.
:::
