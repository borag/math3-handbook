---
title: Alıştırmalar
source: content/C3-numerical-linear-algebra/10-arnoldi-lanczos/exercises.md
source_hash: "909bb3ce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:arn-ritz-2x2 {level=1}
$A = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ ve $v = e_1$ olsun.

1. @alg:arn-lanczos algoritmasının iki adımını elle uygulayın ve $\alpha_1$, $\beta_1$, $v_2$, $\alpha_2$ ve $\beta_2$ değerlerini bulun.
2. Bir adımın Ritz değerini ve artığını @eq:arn-residual ile bulun. @prop:arn-residual, hangi özdeğerleri bu uzaklığın içine yerleştirir?
3. $T_2$ matrisinin Ritz değerlerini bulun.
:::

::: exercise exr:arn-arnoldi-cost {level=1}
$1000 \times 1000$ ızgaranın 5 noktalı matrisinde $n = 10^{6}$ vardır ve yaklaşık $5 n$ sıfırdan farklı eleman bulunur, bu yüzden bir çarpım yaklaşık $10 n$ flop tutar.

1. 300 Arnoldi adımının çarpımları için flop sayısını, Gram-Schmidt için flop sayısını ve megabayt cinsinden bellek gereksinimini bulun.
2. Yalnızca özdeğerler isteniyorsa, yeniden ortogonalleştirme yapmayan 300 Lanczos adımının flop sayısını ve bellek gereksinimini bulun.
3. $m = 30$ olan yeniden başlatılan bir yöntem ne kadar bellek ister?
:::

::: exercise exr:arn-breakdown {level=2}
@prop:arn-breakdown önermesini ispatlayın. Önce $h_{j + 1, j} = 0$ eşitliğinin ancak ve ancak $A v_j \in \mathcal{K}_j(A, v)$ olduğunda sağlandığını, sonra bunun ancak ve ancak $A^{j} v$ vektörü $v, A v, \dots, A^{j - 1} v$ vektörlerinin bir doğrusal bileşimi olduğunda sağlandığını gösterin.
:::

::: exercise exr:arn-field-of-values {level=2}
Karmaşık bir $n \times n$ matrisi $A$ için değerler alanı $W(A) = \{ x^{*} A x : x \in \mathbb{C}^{n}, \lVert x \rVert = 1 \}$ kümesidir.

1. Arnoldi sürecinin her Ritz değerinin $W(A)$ içinde olduğunu gösterin.
2. $A = \begin{pmatrix} 1 & 4 \\ 0 & 1 \end{pmatrix}$ ve $v = (1, 1)^{\mathsf T}$ olsun. Bir Arnoldi adımının Ritz değerini ve $h_{21}$ artığını bulun.
3. $W(A)$ kümesinin merkezi 1 ve yarıçapı 2 olan kapalı disk olduğunu gösterin ve onu Ritz değeri ve özdeğerle karşılaştırın.
:::

::: exercise exr:arn-ritz-interlace {level=2}
@prop:arn-ritz-interlace önermesini @cor:man-interlacing ile ispatlayın. $\beta_k > 0$ olduğunda eşitsizlikler neden kesindir?
:::

::: exercise exr:arn-gauss-degree {level=2}
1. $\pi_k$, $T_k$ matrisinin karakteristik polinomu olsun. $p = \pi_k^{2}$ için @eq:arn-gauss eşitliğinin sol tarafının $(\beta_1 \cdots \beta_k)^{2}$, sağ tarafının ise 0 olduğunu gösterin. Demek ki $k$ Lanczos adımının Gauss kuralı, $\beta_k = 0$ olmadıkça $2 k$ dereceli polinomlar için kesin değildir.
2. Bunu $A = \operatorname{diag}(1, 2, 3)$, $v_1 = (1, 1, 1)^{\mathsf T} / \sqrt{3}$ ve $k = 1$ için kontrol edin.
:::

::: exercise exr:arn-kaniel-paige-vector {level=3}
@thm:arn-kaniel-paige teoreminin koşullarında, ispattaki $p$ polinomuyla $y = p(A) v_1$ olsun.

1. $\tan \angle(y, u_1) \le \tan \phi_1 / C_{k - 1}(1 + 2 \gamma)$ olduğunu gösterin. Demek ki $\mathcal{K}_k(A, v_1)$ alt uzayı, $u_1$'e bu kadar yakın bir vektör içerir.
2. Sınırı $A = \operatorname{diag}(1, \dots, 100)$, bütün elemanları eşit olan $v_1$ ve $k = 30$ için hesaplayın.
3. $\lambda_1 - y^{\mathsf T} A y / y^{\mathsf T} y \le (\lambda_1 - \lambda_n) \tan^{2} \angle(y, u_1)$ olduğunu gösterin ve @eq:arn-kaniel-paige ifadesini yeniden elde edin.
:::

::: exercise exr:arn-restart-exact-shift {level=3}
@def:arn-implicit-restart tanımının koşullarında $H_m$ matrisinin özdeğerleri birbirinden farklı olsun ve $\mu_1, \dots, \mu_p$ kaydırmaları bunların $p$ tanesi olsun. Kesin aritmetikte, @thm:nla-qr-step içindeki QR adımlarıyla çalışın.

1. Kesin bir $\mu$ kaydırmasıyla yapılan bir QR adımının, son satırı $\mu e_m^{\mathsf T}$ olan bir matris verdiğini gösterin.
2. $p$ adımdan sonra $h^{+}_{k + 1, k} = 0$ olduğunu, dolayısıyla $f_k^{+} = q_{mk} f_m$ olduğunu çıkarın.
3. $H_k^{+}$ matrisinin özdeğerlerinin, $H_m$ matrisinin kaydırma olmayan $k$ özdeğeri olduğunu çıkarın.
:::

::: exercise exr:arn-paige-identity {level=3}
$T$, köşegeni $\alpha_j$ olan ve yanındaki elemanları $\beta_j$ olan simetrik üç köşegenli bir $k \times k$ matris olsun. $R$ de kesin üst üçgen bir matris olsun.

1. $X = T R - R T$ matrisinin üst üçgen olduğunu ve $x_{jj} = \beta_{j - 1} r_{j - 1, j} - \beta_j r_{j, j + 1}$ olduğunu gösterin. Burada indisi $1, \dots, k$ dışında kalan terimler 0'dır.
2. $T R^{\mathsf T} - R^{\mathsf T} T = -X^{\mathsf T}$ olduğunu gösterin.
3. $T$ matrisinin her özvektörü $s$ için $s^{\mathsf T} X s = 0$ olduğunu gösterin.
:::

::: exercise exr:arn-lanczos-paper {level=4 source=lanczos1950}
Lanczos yöntemine en küçük yinelemeler yöntemi adını verdi ve onu simetrik olmayan matrisler için, $A$ ve $A^{\mathsf T}$ ile elde edilen iki vektör dizisiyle yazdı. Makalesini okuyun. İki taraflı indirgeme bağıntısını bu bölümün gösteriminde yazın. Bunun genel olarak simetrik olmayan bir üç köşegenli matris verdiğini gösterin ve bir değişmez alt uzay bulunmadan önce neden $w_j^{\mathsf T} \tilde{w}_j = 0$ ile durabileceğini açıklayın. Programınızı bunun olduğu bir $2 \times 2$ örnekte çalıştırın.
:::

::: exercise exr:arn-compute-laplacian {level=2 compute=true}
`examples/C3/krylov` paketini ya da kendi programınızı kullanın. $A$, köşegeni 4 olan $30 \times 30$ ızgaranın 5 noktalı matrisi olsun ve başlangıç vektörü rastgele olsun.

1. @prop:itm-laplacian-eigen önermesini kullanarak $A$ matrisinin birbirinden farklı en büyük on özdeğerini listeleyin.
2. $k = 80, 100, 120, 150$ Lanczos adımını yeniden ortogonalleştirmesiz ve tam yeniden ortogonalleştirmeyle çalıştırın. Her $k$ için, bu on özdeğerden kaçının $10^{-8}$ yakınında bir Ritz değeri olduğunu sayın.
3. $k = 200$ için, iki kipte de en büyük iki özdeğerin her birinin $10^{-8}$ içindeki Ritz değerlerini sayın. Hangi kopyalar hayalettir?
:::

::: exercise exr:arn-lean-det {level=2 lean=true}
Lean'de Mathlib ile, $T = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}$ ve $\theta \in \{1, 3\}$ için $\det(T - \theta I) = 0$ olduğunu ispatlayın. Bunlar, @exr:arn-ritz-2x2 içindeki iki Lanczos adımının Ritz değerleridir.
:::

::: lean exr:arn-lean-det
:::

## Konuşalım

- Yirmi yıl boyunca Lanczos süreci, vektörleri ortogonalliğini kaybettiği için güvenilmez sayıldı. Paige, bu kaybın yakınsamanın işareti olduğunu gösterdi. Bir yöntemin kusuru ne zaman aynı zamanda bir bilgi kaynağıdır?
- Hayalet bir özdeğer ile gerçek bir çift katlı özdeğer Ritz değerlerinde aynı görünür. Hangisini gördüğünüze, Lanczos vektörleri varken ve yokken nasıl karar verirsiniz?
