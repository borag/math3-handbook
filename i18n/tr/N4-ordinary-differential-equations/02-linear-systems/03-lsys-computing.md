---
title: Üstelin hesaplanması
source: content/N4-ordinary-differential-equations/02-linear-systems/03-lsys-computing.md
source_hash: "d60f21ba"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Seri $e^{tA}$'yı tanımlar, ama onun için bir formül bulmanın kötü bir yoludur. Bu kısım, sonlu sayıda adımda biten üç yol verir: özvektörlerle, Jordan biçimiyle ve Cayley-Hamilton teoremiyle. Üçüncüsü yalnızca özdeğerlere ihtiyaç duyar.

## Özvektörler ve karmaşık özdeğerler

$A$'nın $\lambda_1, \dots, \lambda_n$ özdeğerlerine karşılık gelen $\mathbf{v}_1, \dots, \mathbf{v}_n$ özvektörlerinden oluşan bir tabanı varsa, @thm:exp-diagonal teoremi $e^{tA} = Pe^{tD}P^{-1}$ verir. Burada $P$'nin sütunları $\mathbf{v}_j$'dir ve $D = \operatorname{diag}(\lambda_1, \dots, \lambda_n)$'dir. Çözümler açısından, $\mathbf{x}(0) = c_1 \mathbf{v}_1 + \dots + c_n \mathbf{v}_n$ olan çözüm şudur:
$$ \mathbf{x}(t) = c_1 e^{\lambda_1 t} \mathbf{v}_1 + \dots + c_n e^{\lambda_n t} \mathbf{v}_n . $$ {#eq:lsys-eigen-solution}
Her özvektör, çözümlerin dışına çıkmadığı bir doğruyu gerer ve bu doğru üzerinde çözüm $e^{\lambda_j t}$ gibi büyür ya da azalır.

Gerçek bir matrisin karmaşık özdeğerleri olabilir. Bunlar $a \pm ib$ çiftleri hâlinde gelir ve yukarıdaki formül o zaman karmaşık vektörlerle geçerlidir. Gerçek çözümleri bulmak için gerçek ve sanal kısımları alırız.

::: proposition prop:lsys-real-pair (Bir karmaşık özdeğer çifti)
$A$ gerçek olsun ve $A\mathbf{v} = \lambda\mathbf{v}$ olsun. Burada $\lambda = a + ib$, $b \ne 0$ ve $\mathbf{v} = \mathbf{u} + i\mathbf{w}$ olup $\mathbf{u}$ ile $\mathbf{w}$ gerçek vektörlerdir. O zaman $\mathbf{u}$ ve $\mathbf{w}$ bağımsızdır, gerdikleri düzlem $A$ altında değişmezdir ve bu düzlemin $(\mathbf{u}, \mathbf{w})$ tabanında
$$ A \text{ şu matris gibi etki eder: } M = \begin{bmatrix} a & b \\ -b & a \end{bmatrix}, \qquad e^{tM} = e^{at} \begin{bmatrix} \cos bt & \sin bt \\ -\sin bt & \cos bt \end{bmatrix} . $$ {#eq:lsys-real-pair}
Bu düzlemdeki gerçek çözümler $e^{at}(\cos(bt)\mathbf{u} - \sin(bt)\mathbf{w})$ ve $e^{at}(\sin(bt)\mathbf{u} + \cos(bt)\mathbf{w})$ ile bunların bileşimleridir.
:::

::: proof
$A(\mathbf{u} + i\mathbf{w}) = (a + ib)(\mathbf{u} + i\mathbf{w})$ eşitliğinin gerçek ve sanal kısımları $A\mathbf{u} = a\mathbf{u} - b\mathbf{w}$ ve $A\mathbf{w} = b\mathbf{u} + a\mathbf{w}$ verir. Bu yüzden düzlem değişmezdir ve $A[\mathbf{u} \ \mathbf{w}] = [\mathbf{u} \ \mathbf{w}]M$ olur. Gerçek bir $c$ için $\mathbf{w} = c\mathbf{u}$ olsaydı, $\mathbf{v} = (1 + ic)\mathbf{u}$ olurdu ve $\mathbf{u}$, gerçek olmayan $\lambda$ özdeğerine sahip gerçek bir özvektör olurdu. $\mathbf{u} = \mathbf{0}$ durumu da aynı biçimde dışlanır. Demek ki $\mathbf{u}$ ve $\mathbf{w}$ bağımsızdır. $M = aI - bK$ yazın, burada $K = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$. $aI$ ve $K$ matrisleri değişmelidir ve @ex:dyn-exp-examples örneğine göre $e^{-btK}$, $-bt$ açılı dönmedir. Böylece @lem:lsys-exp-commute, @eq:lsys-real-pair eşitliğini verir. Çözümler $[\mathbf{u} \ \mathbf{w}]e^{tM}$ matrisinin sütunlarıdır.
:::

Bu, basit özdeğerlerden oluşan bir çift için A2'nin gerçek Jordan biçimidir (@thm:jor-real). $(\mathbf{u}, \mathbf{w})$ koordinatlarında her çözüm $b$ açısal hızıyla döner ve uzunluğu $e^{at}$ çarpanıyla değişir.

::: example ex:lsys-spiral-exp (Bir spiral)
$A = \begin{bmatrix} -1 & -4 \\ 1 & -1 \end{bmatrix}$ olsun; özdeğerleri $-1 \pm 2i$'dir. $\lambda = -1 + 2i$ için $A - \lambda I = \begin{bmatrix} -2i & -4 \\ 1 & -2i \end{bmatrix}$ matrisinin çekirdeği $\mathbf{v} = (2i, 1)$ ile gerilir. Dolayısıyla $\mathbf{u} = (0, 1)$ ve $\mathbf{w} = (2, 0)$ olur. $P = [\mathbf{u} \ \mathbf{w}]$, $c = \cos 2t$ ve $s = \sin 2t$ ile şunu buluruz:
$$ e^{tA} = P e^{tM} P^{-1} = e^{-t} \begin{bmatrix} 0 & 2 \\ 1 & 0 \end{bmatrix} \begin{bmatrix} c & s \\ -s & c \end{bmatrix} \begin{bmatrix} 0 & 1 \\ 1/2 & 0 \end{bmatrix} = e^{-t} \begin{bmatrix} c & -2s \\ s/2 & c \end{bmatrix} . $$
$t = 0$ için bu $I$'dır ve $t = 0$'daki türevi $-I + \begin{bmatrix} 0 & -4 \\ 1 & 0 \end{bmatrix} = A$'dır; olması gerektiği gibi.
:::

## Jordan biçimi

$A$'nın yeterli sayıda özvektörü yoksa, A2 Jordan biçimini verir: $A = PJP^{-1}$. Burada $J$, $N$'nin köşegenin üstünde birlere sahip olduğu $\lambda I + N$ bloklarından oluşur. O zaman $e^{tA} = Pe^{tJ}P^{-1}$ olur ve $e^{tJ}$ blokların üstellerinden oluşur. $m$ boyutlu bir blok için @thm:jor-exp-block şunu verir:
$$ e^{t(\lambda I + N)} = e^{\lambda t} \Big( I + tN + \frac{t^2}{2!} N^2 + \dots + \frac{t^{m - 1}}{(m - 1)!} N^{m - 1} \Big) , $$ {#eq:lsys-jordan-exp}
çünkü $\lambda I$, $N$ ile değişmelidir ve $N^m = 0$'dır. Yani $e^{tA}$'nın elemanları, $\lambda$ için en büyük bloğun boyutundan küçük $k$ ile $t^k e^{\lambda t}$ fonksiyonlarının bileşimleridir.

$A$'nın tek bir $\lambda$ özdeğeri varsa $P$'ye hiç ihtiyacımız olmaz. Karakteristik polinom $(\lambda - x)^n$ olduğundan $N = A - \lambda I$ matrisi Cayley-Hamilton teoremi gereğince nilpotenttir ve $\lambda I$ ile değişmelidir. Böylece @eq:lsys-jordan-exp, $N = A - \lambda I$ ve $m = n$ ile geçerlidir.

::: example ex:lsys-double (Çift katlı bir özdeğer)
$A = \begin{bmatrix} 3 & 1 \\ -1 & 1 \end{bmatrix}$ olsun. İz $4$, determinant $4$'tür; bu yüzden karakteristik polinom $(x - 2)^2$'dir. Burada $N = A - 2I = \begin{bmatrix} 1 & 1 \\ -1 & -1 \end{bmatrix}$ için $N^2 = 0$'dır. Böylece
$$ e^{tA} = e^{2t}(I + tN) = e^{2t} \begin{bmatrix} 1 + t & t \\ -t & 1 - t \end{bmatrix} . $$
Özvektörler yalnızca $(1, -1)$'in katlarıdır. Bu doğrunun dışındaki çözümler $te^{2t}$ terimini içerir.
:::

En basit durum $\lambda = 0$ ve $N = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ durumudur; $e^{tN} = \begin{bmatrix} 1 & t \\ 0 & 1 \end{bmatrix}$'dir. Çözümler $x_1 = x_1(0) + t x_2(0)$, $x_2 = x_2(0)$'dır: her nokta, yatay bir doğru boyunca $x_2(0)$ hızıyla hareket eder. Bu, düzlemin bir kaymasıdır. @fig:lsys-jordan-shear içindeki resim onu $\lambda < 0$ olan bir bloğun akışıyla birlikte gösterir.

::: figure fig:lsys-jordan-shear {fig=n4-lsys-jordan-shear width=0.9}
(a) $N = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ matrisinin akışı: $[0, 1]^2$ karesi ve $t = 1$ ile $t = 2$ için $e^{tN}$ altındaki görüntüleri. Yörüngeler yatay doğrulardır ve $x_2 = 0$ ekseni üzerindeki noktalar denge noktalarıdır. (b) $\mathbf{x}' = (-I + N)\mathbf{x}$ çözümleri. Hepsi $\mathbf{0}$'a yakınsar ve özdoğru (vurgulu) üzerindekiler dışında hepsi, $\mathbf{0}$'a bu doğru boyunca yaklaşacak biçimde döner.
:::

## Putzer yöntemi

Jordan biçimi genelleştirilmiş özvektörlere ihtiyaç duyar. Sonraki yöntem onlardan kaçınır ve yalnızca özdeğerleri ile Cayley-Hamilton teoremini kullanır.

::: proposition prop:lsys-putzer (Putzer yöntemi)
$\lambda_1, \dots, \lambda_n$, $n \times n$ boyutlu $A$ matrisinin özdeğerleri olsun; her biri katlılığı kadar, herhangi bir sırayla yazılmış olsun. Şunu alın:
$$ P_0 = I, \qquad P_k = (A - \lambda_k I) P_{k - 1} \quad (k = 1, \dots, n) , $$
ve $r_1, \dots, r_n$, şu üçgensel sistemin çözümleri olsun:
$$ r_1' = \lambda_1 r_1, \quad r_1(0) = 1; \qquad r_k' = \lambda_k r_k + r_{k - 1}, \quad r_k(0) = 0 \quad (k = 2, \dots, n) . $$ {#eq:lsys-putzer-system}
O zaman şu eşitlik geçerlidir:
$$ e^{tA} = \sum_{k = 0}^{n - 1} r_{k + 1}(t) P_k . $$ {#eq:lsys-putzer}
:::

::: proof
@eq:lsys-putzer-system denklemleri birinci mertebeden doğrusaldır ve Bölüm 1'deki formülle birbiri ardına çözülebilir. $\Phi(t)$, @eq:lsys-putzer eşitliğinin sağ tarafı olsun. O zaman $\Phi(0) = r_1(0)P_0 = I$ olur. $P_{k + 1}$'in tanımından $AP_k = P_{k + 1} + \lambda_{k + 1}P_k$ çıkar. $r_0 = 0$ alın. O zaman şunu buluruz:
$$ \Phi' - A\Phi = \sum_{k = 0}^{n - 1} (\lambda_{k + 1} r_{k + 1} + r_k) P_k - \sum_{k = 0}^{n - 1} r_{k + 1} (P_{k + 1} + \lambda_{k + 1} P_k) = \sum_{k = 0}^{n - 1} r_k P_k - \sum_{k = 1}^{n} r_k P_k = -r_n P_n . $$
Şimdi $P_n = (A - \lambda_n I) \cdots (A - \lambda_1 I)$, işaret farkıyla, $A$'nın karakteristik polinomunun $A$'daki değeridir; bu yüzden Cayley-Hamilton teoremiyle (@thm:minp-cayley-hamilton) $P_n = 0$ olur. Demek ki $\Phi' = A\Phi$ ve $\Phi(0) = I$'dır. $\Phi$'nin her sütunu $\mathbf{x}' = A\mathbf{x}$ denklemini, $e^{tA}$'nın sütunuyla aynı başlangıç değeriyle çözer ve @thm:lsys-exp-solution gereğince $\Phi = e^{tA}$ olur.
:::

Özdeğerler karmaşık olabilir; o zaman $r_k$ ve $P_k$ karmaşıktır ama toplamları gerçektir. $n = 2$ için yöntem kapalı bir formül verir. Burada $r_1 = e^{\lambda_1 t}$'dir ve $r_2$, $r_2(0) = 0$ ile $r_2' = \lambda_2 r_2 + e^{\lambda_1 t}$ denklemini çözer:
$$ r_2(t) = \frac{e^{\lambda_1 t} - e^{\lambda_2 t}}{\lambda_1 - \lambda_2} \ (\lambda_1 \ne \lambda_2), \qquad r_2(t) = t e^{\lambda_1 t} \ (\lambda_1 = \lambda_2) , $$
ve $e^{tA} = e^{\lambda_1 t} I + r_2(t)(A - \lambda_1 I)$ olur. $n = 3$ için, $-\frac12$, $-1$ ve $-2$ özdeğerlerine ait üç $r_k$ fonksiyonu @fig:lsys-putzer içinde çizilmiştir.

::: figure fig:lsys-putzer {fig=n4-lsys-putzer width=0.75}
$\lambda_1 = -\frac12$, $\lambda_2 = -1$ ve $\lambda_3 = -2$ özdeğerleri için Putzer yönteminin $r_1$, $r_2$ ve $r_3$ fonksiyonları. $k \ge 2$ için her $r_k$, $r_k(0) = 0$ ile başlar, $r_{k - 1}$ onu beslerken büyür, sonra azalır. Program @eq:lsys-putzer-system sistemini Runge-Kutta yöntemiyle çözer ve kapalı formüllerle karşılaştırır.
:::

## $2 \times 2$ matrisler için kapalı biçim

Gerçek bir $2 \times 2$ matris için Putzer formülünün simetrik bir biçimi karmaşık sayılardan kaçınır. $\tau = \frac12 \operatorname{tr} A$ ve $q = \tau^2 - \det A$ olsun ve $B = A - \tau I$ alın. $A$'nın özdeğerleri $\tau \pm \sqrt{q}$'dur ve $B$'nin izi $0$, determinantı $-q$ olduğundan Cayley-Hamilton teoremiyle $B^2 = qI$ olur. O zaman $e^{tB}$ serisi çift ve tek terimlerine ayrılır ve $e^{tA} = e^{\tau t} e^{tB}$ ile:

::: algorithm alg:lsys-expm2 ($2 \times 2$ bir matrisin üsteli)
1. $\tau \gets \frac12 \operatorname{tr} A$, $q \gets \tau^2 - \det A$, $w \gets \sqrt{|q|}$
2. $q > 0$ ise: $c \gets \cosh wt$, $s \gets (\sinh wt)/w$
3. $q < 0$ ise: $c \gets \cos wt$, $s \gets (\sin wt)/w$
4. $q = 0$ ise: $c \gets 1$, $s \gets t$
5. $e^{\tau t}(cI + s(A - \tau I))$ değerini döndürün
:::

```go file=examples/N4/linear/linear.go region=expm2
tau := (a[0][0] + a[1][1]) / 2
q := tau*tau - (a[0][0]*a[1][1] - a[0][1]*a[1][0])
var c, s float64
switch w := math.Sqrt(math.Abs(q)); {
case w*math.Abs(t) < 1e-8:
    c, s = 1+q*t*t/2, t*(1+q*t*t/6) // the series, for small |q t^2|
case q > 0:
    c, s = math.Cosh(w*t), math.Sinh(w*t)/w
default:
    c, s = math.Cos(w*t), math.Sin(w*t)/w
}
e := math.Exp(tau * t)
return M2{
    {e * (c + s*(a[0][0]-tau)), e * s * a[0][1]},
    {e * s * a[1][0], e * (c + s*(a[1][1]-tau))},
}
```

Program, $w|t|$ çok küçük olduğunda $q = 0$ durumunu serinin ilk terimleriyle değiştirir; orada $\sinh(wt)/w$ basamak kaybederdi. Testleri, programı seriyle ve A1'in ölçekleme ve kare alma yöntemiyle (@alg:expm) eyerler, düğümler, spiraller ve Jordan blokları üzerinde karşılaştırır. Formül kesindir ama hesaplamanın her zaman en iyi yolu değildir: $q > 0$ büyükken $c$ ve $s\,w$ ikisi de $\frac12 e^{wt}$'ye yakındır ve bir elemanın iki terimi birbirini götürebilir. Moler ve Van Loan'ın derlemesi [@molervanloan2003], $e^{tA}$ için birçok yöntemi ve bunların başarısızlıklarını karşılaştırır.

::: check chk:lsys-computing
1. $A = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$ için $e^{tA}$'yı bulmak üzere $2 \times 2$ formülünü kullanın.
2. Putzer yönteminde $P_1 = 0$ olması hangi $A$ matrisleri için geçerlidir ve formül o zaman ne verir?
3. $A$, tek bir $-1$ özdeğeri ve yalnızca bir bağımsız özvektörü olan $3 \times 3$ bir matris ise, $e^{tA}$ içinde $t$'nin hangi fonksiyonları görünür?
:::
