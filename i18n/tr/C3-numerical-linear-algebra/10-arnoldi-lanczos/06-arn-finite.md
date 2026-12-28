---
title: Kayan noktalı sayılarla Lanczos
source: content/C3-numerical-linear-algebra/10-arnoldi-lanczos/06-arn-finite.md
source_hash: "ff40c09b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üç terimli indirgeme bağıntısı, her yeni vektörü yalnızca iki vektöre karşı ortogonalleştirir. Diğer vektörler kesin aritmetikte ona ortogonaldir. Kayan noktalı aritmetikte bu bozulur. Paige'in tezi [@paige1971], ortogonallik kaybının kesin bir yasayı izlediğini ve yöntemin yine de yararlı olduğunu gösterdi. Bu kısım boyunca $\varepsilon_{\mathrm{mach}} = 2^{-52}$ makine epsilonudur.

## Ortogonallik kaybı

@fig:arn-orthogonality, tamamı birlerden oluşan vektörden başlayarak $A = \operatorname{diag}(1, \dots, 100)$ için düz Lanczos'u çalıştırıyor. $\max_{i \le k} \lvert v_i^{\mathsf T} v_{k + 1} \rvert$ ile ölçülen ortogonallik kaybı $10^{-14}$'ün altında başlar, $k = 62$ civarında $10^{-8}$'i, $k = 78$ civarında $10^{-2}$'yi aşar. Tam yeniden ortogonalleştirmeyle $10^{-15}$'in altında kalır. Bu kayıp, yuvarlama hatalarının yavaş bir sürüklenmesi değildir. En büyük Ritz değeri yakınsadığında başlar ve onun Ritz vektörü doğrultusunda ilerler.

::: figure fig:arn-orthogonality {fig=c3-arn-orthogonality width=0.85}
$A = \operatorname{diag}(1, \dots, 100)$ için, tamamı birlerden oluşan vektörden başlayan ve $k = 10, \dots, 80$ aralığında log ölçeğinde gösterilen kayan noktalı düz Lanczos. En büyük Ritz çifti $(\theta_1, y_1)$'in $\beta_k \lvert s_{k1} \rvert$ artığı düşer, $\lvert y_1^{\mathsf T} v_{k + 1} \rvert$ bileşeni ise onun aynadaki görüntüsü gibi yükselir. Ortogonallik kaybı (kesikli çizgi) hemen arkasından gelir. Düz kesikli çizgi, tam yeniden ortogonalleştirmedeki kayıptır.
:::

## Paige teoremi

Paige hesaplanan nicelikleri çözümledi. Aşağıdaki $c$ sabiti $n$ ve $k$ ile yavaş büyür ve $\varepsilon_{\mathrm{mach}}^{2}$ mertebesindeki terimleri yok sayarız.

::: theorem thm:arn-paige (Paige) {lean="none: a statement about rounding errors in floating point with an unspecified constant c, and the book has no model of floating point in Lean"}
@def:arn-lanczos içindeki Lanczos süreci kayan noktalı aritmetikte $k$ adım çalışsın ve $\alpha_j$, $\beta_j$, $v_j$ ile $T_k$ hesaplanan sayılar, vektörler ve matris olsun. O zaman

1. $A V_k = V_k T_k + \beta_k v_{k + 1} e_k^{\mathsf T} + F_k$ ve $\lVert F_k \rVert \le c \, \varepsilon_{\mathrm{mach}} \lVert A \rVert$;
2. her $j \le k$ için $\bigl\lvert \lVert v_j \rVert - 1 \bigr\rvert \le c \, \varepsilon_{\mathrm{mach}}$ ve $\beta_j \lvert v_j^{\mathsf T} v_{j + 1} \rvert \le c \, \varepsilon_{\mathrm{mach}} \lVert A \rVert$;
3. $T_k s_i = \theta_i s_i$, $\lVert s_i \rVert = 1$, $s_{ki} = e_k^{\mathsf T} s_i$ ve $y_i = V_k s_i$ ise
$$ \beta_k \, s_{ki} \; y_i^{\mathsf T} v_{k + 1} = -\gamma_{ii} , \qquad \lvert \gamma_{ii} \rvert \le c \, \varepsilon_{\mathrm{mach}} \lVert A \rVert . $$ {#eq:arn-paige}
:::

Teoremin 1. ve 2. maddeleri, Bölüm 2'deki tarzda, her adımın yuvarlama hatası çözümlemesinden gelir. Yerel ortogonallik 2. maddedir: her vektör, yuvarlama payı dışında, kendinden önceki vektöre ortogonaldir. 3. maddenin arkasındaki özdeşliği 1. ve 2. maddelerden ispatlarız.

::: proof
$T = T_k$, $V = V_k$ yazalım ve $V^{\mathsf T} V = I + E + R + R^{\mathsf T}$ olsun. Burada $E$ köşegen, $R$ kesin üst üçgendir. 1. maddeyi soldan $V^{\mathsf T}$ ile çarpın. $V^{\mathsf T} A V$ matrisi simetriktir, yani devriğine eşittir ve
$$ T V^{\mathsf T} V - V^{\mathsf T} V T = \beta_k \bigl( V^{\mathsf T} v_{k + 1} e_k^{\mathsf T} - e_k v_{k + 1}^{\mathsf T} V \bigr) + V^{\mathsf T} F_k - F_k^{\mathsf T} V . $$
$X = T R - R T$ olsun. @exr:arn-paige-identity ile $X$ üst üçgendir ve $T R^{\mathsf T} - R^{\mathsf T} T = -X^{\mathsf T}$ olur. Sağdaki ilk terim üst üçgen, ikinci terim alt üçgendir. Bu yüzden iki tarafın kesin üst üçgen kısımlarından şu elde edilir:
$$ X = \beta_k V^{\mathsf T} v_{k + 1} e_k^{\mathsf T} + G , $$
Burada $G$ üst üçgendir. $G$'nin elemanları $F_k$'dan, $E$'den ve $\beta_j v_j^{\mathsf T} v_{j + 1}$ sayılarından gelir. Paige ayrıca $T$'nin elemanlarının en çok $\lVert A \rVert$'in mütevazı bir katı olduğunu gösterdi. Bu yüzden 1. ve 2. maddeler gereğince $G$'nin her elemanı en çok $\varepsilon_{\mathrm{mach}} \lVert A \rVert$'in bir katıdır.

@exr:arn-paige-identity ile $s_i^{\mathsf T} X s_i = 0$ olur. $X$ için yazılan denklemi soldan $s_i^{\mathsf T}$ ile, sağdan $s_i$ ile çarpın. Bu, $0 = \beta_k (y_i^{\mathsf T} v_{k + 1}) s_{ki} + s_i^{\mathsf T} G s_i$ verir. Bu da $\gamma_{ii} = s_i^{\mathsf T} G s_i$ olmak üzere @eq:arn-paige eşitliğidir.
:::

@prop:arn-residual gereğince $\beta_k \lvert s_{ki} \rvert$, yuvarlama payı farkıyla, $(\theta_i, y_i)$ Ritz çiftinin artığıdır. Demek ki @eq:arn-paige, artık ile $v_{k + 1}$'in $y_i$ boyunca bileşeninin çarpımının $\varepsilon_{\mathrm{mach}} \lVert A \rVert$ mertebesinde olduğunu söyler. Dolayısıyla artık küçüldüğü anda yeni vektör bir Ritz vektörü boyunca bileşen kazanır. @fig:arn-orthogonality içinde bu çarpım her $k$ için $5 \cdot 10^{-15}$'in altında kalır; bu, $\varepsilon_{\mathrm{mach}} \lVert A \rVert = 2.2 \cdot 10^{-14}$'ten küçüktür. Ortogonallik kaybı yakınsamayla el ele gider.

## Hayalet özdeğerler

$v_{k + 1}$'in yakınsamış bir Ritz vektörü $y_1 \approx u_1$ boyunca büyük bir bileşeni olduğunda süreç, $u_1$ boyunca bileşeni olan yeni bir başlangıç vektörü almış gibi çalışır ve $\lambda_1$'i yeniden bulur. Daha önceki bir Ritz değerinin zaten yakınsadığı bir özdeğere yakınsayan Ritz değerine **hayalet özdeğer** (ghost eigenvalue) denir. Kesin aritmetikte bu olamaz. $\mathcal{K}_k$ uzayı her özuzayın yalnızca bir doğrultusunu içerir ve iç içe geçme nedeniyle $i$-inci Ritz değeri, $v_1$'in gördüğü $i$-inci farklı özdeğerden büyük olamaz; bu yüzden $\theta_2$, $\lambda_2$'nin altında kalır.

@fig:arn-ghosts, 30 mertebesindeki Strakoš köşegen matrisi için hayaletleri gösteriyor. Matrisin elemanları şunlardır:
$$ \lambda_i = 0.1 + \frac{i - 1}{29} (100 - 0.1) \, 0.9^{30 - i} , \qquad i = 1, \dots, 30 . $$
Özdeğerleri 0.1 yakınında sık, 100 yakınında seyrektir. Kesin aritmetikte süreç $k = 30$ iken $\beta_{30} = 0$ ile durur. Kayan noktalı aritmetikte $\beta_{30}$ sıfır değildir ve süreç sürer. $k = 30$ iken iki Ritz değeri 100'e en çok $10^{-8}$ uzaklıktadır; bu sayı $k = 50$ iken üç, $k = 60$ iken dört, $k = 80$ iken beştir.

::: figure fig:arn-ghosts {fig=c3-arn-ghosts width=0.85}
$n = 30$ olan Strakoš köşegen matrisi için, tamamı birlerden oluşan vektörden başlayan kayan noktalı düz Lanczos'un 60'ın üzerindeki Ritz değerleri, $k = 1, \dots, 80$ için. Çizgiler 65.39, 75.44, 86.91 ve 100 özdeğerleridir. Yakınsamış her özdeğerin kopyaları birbiri ardından belirir. $k = 80$ iken en büyük dört özdeğerin $10^{-8}$ içinde 4, 4, 5 ve 5 kopyası vardır ve bunlar sağda yazılıdır.
:::

Hayaletler özdeğerleri yanlış yapmaz. Paige [@paige1980], küçük bir $\beta_k \lvert s_{ki} \rvert$ değerine sahip Ritz değerinin, ortogonallik kaybından sonra bile $A$'nın bir özdeğerine yakın olduğunu ispatladı. Greenbaum, hesaplanan $T_k$ matrislerinin, özdeğerleri $A$'nın özdeğerleri çevresindeki küçük aralıklarda yer alan daha büyük bir matris için kesin Lanczos'un matrisleri olduğunu gösterdi [@greenbaum1997]. Ama hayaletler adımları boşa harcar ve katlılığı gizler: ek iş yapmadan, Ritz değerlerinden bir hayaleti gerçek bir çift katlı özdeğerden ayıramayız.

## Yeniden ortogonalleştirme

Üç çare vardır. Neyi ortogonal tuttukları ve maliyetleri bakımından birbirinden ayrılırlar.

- Tam yeniden ortogonalleştirme, Arnoldi sürecinin yaptığı gibi $w$'yu önceki bütün vektörlere karşı ortogonalleştirir. İki geçişli Gram-Schmidt ile $\lVert V_k^{\mathsf T} V_k - I \rVert$ değerini $\varepsilon_{\mathrm{mach}}$ civarında tutar. Maliyeti yaklaşık $4 n k^{2}$ flop (iki geçiş, her biri $2 n k^{2}$) ve @sec:arn-arnoldi kısmındaki gibi $V_k$'nın saklanmasıdır.
- Parlett ve Scott'a [@parlettscott1979] ait **seçici yeniden ortogonalleştirme** (selective reorthogonalization), $w$'yu yalnızca yakınsamış Ritz vektörlerine, yani $\beta_k \lvert s_{ki} \rvert \le \sqrt{\varepsilon_{\mathrm{mach}}} \lVert T_k \rVert$ olanlara karşı ortogonalleştirir. @eq:arn-paige gereğince, yeni vektörün ortogonalliği kaybedebileceği tek doğrultular bunlardır. Ritz vektörleri yalnızca yakınsadıklarında oluşturulur.
- Simon'a [@simon1984] ait kısmi yeniden ortogonalleştirme, $v_i^{\mathsf T} v_{k + 1}$ iç çarpımlarını @thm:arn-paige teoreminin 1. maddesinden türetilen bir indirgeme bağıntısıyla kestirir. Bir kestirim $\sqrt{\varepsilon_{\mathrm{mach}}}$'i aşınca, önceki Lanczos vektörlerine karşı ortogonalleştirir. Simon bu yarı ortogonalliğin yeterli olduğunu ispatladı: o zaman Ritz değerleri, tam yeniden ortogonalleştirmedeki kadar doğrudur.

Go dilindeki `Lanczos` fonksiyonunun `None`, `Full` ve `Selective` kipleri vardır. `TestDiagHundred` testi, tamamı birlerden oluşan vektörden başlayarak $\operatorname{diag}(1, \dots, 100)$ üzerinde 99 adım çalıştırır. `None` ile $V^{\mathsf T} V - I$ matrisinin en büyük elemanı 0.1'i aşar, `Full` ile $10^{-13}$'ün altındadır, `Selective` ile $10^{-6}$'nın altındadır ve her yeni vektör yakınsamış Ritz vektörlerine karşı ortogonalleştirilir. @exr:arn-compute-laplacian kipleri 5 noktalı matris üzerinde karşılaştırır.

::: check chk:arn-finite
1. $k$ adımdan sonra bir Ritz çiftinin artığı $10^{-10}$ ve $\lVert A \rVert = 8$ olsun. @eq:arn-paige ve $c = 1$ ile $v_{k + 1}$'in bu çiftin Ritz vektörü boyunca bileşeni yaklaşık en çok ne kadar büyük olabilir?
2. Hayalet özdeğer neden kesin aritmetikte olamaz?
3. Seçici yeniden ortogonalleştirme neden tam yeniden ortogonalleştirmeden daha az vektöre ihtiyaç duyar?
:::
