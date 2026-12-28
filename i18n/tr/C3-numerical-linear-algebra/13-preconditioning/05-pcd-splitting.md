---
title: Parçalanışlar, polinomlar ve yaklaşık tersler
source: content/C3-numerical-linear-algebra/13-preconditioning/05-pcd-splitting.md
source_hash: "cfe86819"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eksik bir ayrışım ardışıktır: $i$ numaralı satır, kendinden önceki satırları bekler. Bu kısımda, Bölüm 9'daki bir parçalanıştan, $A$'nın bir polinomundan ya da her sütun için kurulan bir en küçük kareler probleminden elde edilen ön koşullandırıcılar toplanır ve her birinin maliyetinin ne olduğu sorulur.

## Jacobi ve SSOR

Bölüm 9'daki her yakınsak $A = M - N$ parçalanışı, kendi $M$ matrisini bir ön koşullandırıcı olarak sunar. Parçalanışın $x = 0$ noktasından atılan bir adımı $x_1 = M^{-1} b$ verir ve bir Krylov yöntemi, aynı $M$ ile yapılan sabit yinelemeden daha iyi sonuç verir. Jacobi $M = D$ verir ve bu @sec:pcd-equivalence kısmında ele alındı. Gauss-Seidel simetrik olmayan $M = D - L$ verir. SSOR (@def:cit-ssor, hatırlatma) simetrik bir $M$ verir.

::: proposition prop:pcd-ssor-symmetric (SSOR ön koşullandırıcısı)
$A = D - L - L^{\mathsf T}$ simetrik pozitif tanımlı olsun. Burada $D$ köşegen, $L$ kesin alt üçgen olsun ve $0 < \omega < 2$ olsun. Şunu tanımlayalım:
$$ \check{L} = \frac{1}{\sqrt{\omega (2 - \omega)}} (D - \omega L) D^{-1/2} . $$ {#eq:pcd-ssor-factor}
O zaman @prop:cit-ssor-split içindeki SSOR matrisi $M$, $\check{L} \check{L}^{\mathsf T}$ matrisine eşittir. $\check{L}$ alt üçgendir, köşegeni pozitiftir ve deseni $A$'nın alt üçgeninin desenidir. $M$ ile bir çözüm, ayrışım gerektirmeyen iki üçgen çözümden oluşur.
:::

::: proof
Çarpalım: $\check{L} \check{L}^{\mathsf T} = (\omega (2 - \omega))^{-1} (D - \omega L) D^{-1/2} D^{-1/2} (D - \omega L^{\mathsf T})$. Bu, @prop:cit-ssor-split içindeki $M$'dir. $\check{L}$'nin köşegeni $D^{1/2} / \sqrt{\omega(2 - \omega)} > 0$'dır. Kesin alt kısmı $L D^{-1/2}$'nin bir katıdır ve bu matris $L$'nin desenine sahiptir.
:::

::: lean prop:pcd-ssor-symmetric
:::

Demek ki **SSOR ön koşullandırıcısı** (SSOR preconditioner), hesaplanması gerekmeyen bir çarpanı olan IC(0)'a benzer. @prop:cit-ssor-split gereğince (hatırlatma), $M$ pozitif tanımlıdır ve $M^{-1} A$'nın özdeğerleri $(0, 1]$ aralığındadır. $\omega$, SOR'un en iyi değerine yakın olduğunda model problemde $\kappa(M^{-1} A)$ mertebesi $h^{-1}$ olur. $\omega = 1$ için bu mertebe $h^{-2}$'dir [@axelsson1994]. Bunu ispatsız veriyoruz. @fig:pcd-kappa-h içinde $\omega_{\mathrm{opt}}$ ile SSOR, $m = 63$ için $\kappa = 16.20$ değerine sahiptir ve oranları 2'ye yakındır. @fig:pcd-opening içinde 34 adım gerektirir ve bu, beş yöntem arasında en azıdır.

## Polinom ön koşullandırıcılar

Düşük dereceli bir $p$ polinomu için $M^{-1} = p(A)$ biçimindeki ön koşullandırıcıya **polinom ön koşullandırıcı** (polynomial preconditioner) denir. Yalnızca $A$ ile çarpımlara ihtiyaç duyar ve bu çarpımlar paralel çalışmaya uygundur. $M^{-1}$ içinde iç çarpım gerektirmez.

::: proposition prop:pcd-neumann (Neumann serisi ön koşullandırıcısı)
$A = I - B$ ve $\rho(B) < 1$ olsun, ayrıca $p_k(A) = I + B + \dots + B^{k - 1}$ olsun. Bu, $A$'nın $k - 1$ dereceli bir polinomudur. O zaman $p_k(A) A = I - B^{k}$ olur. Özdeğerleri, $B$'nin $\mu$ özdeğerleri için $1 - \mu^{k}$'dir ve 1 merkezli, yarıçapı $\rho(B)^{k}$ olan diskte yer alır.
:::

::: proof
Toplam sadeleşir: $(I + B + \dots + B^{k - 1})(I - B) = I - B^{k}$. $B = I - A$ olduğundan $p_k(A)$, $A$'nın bir polinomudur. $I - B^{k}$'nin özdeğerleri $1 - \mu^{k}$'dir ve $\lvert \mu^{k} \rvert \le \rho(B)^{k}$ sağlanır.
:::

::: lean prop:pcd-neumann
:::

Jacobi ölçeklemesinden sonra $D^{-1/2} A D^{-1/2} = I - B$ olur. Köşegeni pozitif ve kesin olarak köşegen baskın bir $A$ için $\rho(B) < 1$ geçerlidir (@exr:pcd-neumann). Neumann polinomu yalnızca $\lambda = 1$ civarında iyidir. $A$'nın spektrumu bilinen bir $[\lambda_{\mathrm{lo}}, \lambda_{\mathrm{hi}}]$ aralığındaysa en iyi seçim, $1 - \lambda p(\lambda)$'yı @eq:cit-chebyshev-p içindeki ölçeklenmiş Chebyshev polinomu yapan seçimdir (hatırlatma). O zaman $\lambda p(\lambda)$, bu aralıkta 1'e en çok $1 / T_k(\sigma)$ kadar uzaktadır.

Bir sınır vardır. CG, gerçek spektrum için en iyi polinomu zaten uygular. $k - 1$ dereceli bir polinom ön koşullandırıcı, her dış adımın maliyetini $k$ çarpıma çıkarır ve çarpımların toplam sayısı CG'ninkinin altına düşmez. Kazandırdığı şey iç çarpımlardır. Paralel bir makinede her iç çarpım bir global toplam gerektirir.

## Seyrek yaklaşık tersler

$A$'yı yaklaşıklayıp ters almak yerine neden doğrudan $A^{-1}$ yaklaşıklanmasın? O zaman ön koşullandırıcı seyrek bir matris olur ve onu uygulamak tek bir çarpımdır.

::: definition def:pcd-spai (Seyrek yaklaşık ters)
$J$ bir konum kümesi olsun. $(i, j) \notin J$ için $m_{ij} = 0$ olan bütün $M$ matrisleri arasında $\lVert A M - I \rVert_F$ değerini en küçük yapan $M$ matrisine, $A$'nın $J$ üzerindeki **seyrek yaklaşık ters** (sparse approximate inverse) denir; kısaca SPAI yazılır.
:::

::: lean def:pcd-spai
:::

Frobenius normu problemi sütunlara ayırır ve SPAI'yi paralel yapan şey budur [@grote1997].

::: proposition prop:pcd-spai-columns (Her sütun için bir en küçük kareler problemi) {lean="none: the reduction to n small least squares problems needs the restriction of A to the rows I_j and the columns J_j, a long bookkeeping of index sets that is not done here"}
$J_j = \{ i : (i, j) \in J \}$, $M$'nin $j$ numaralı sütununun izin verilen satırları olsun. $I_j$ ise, $A$'nın $t \in J_j$ olan $a_t$ sütunlarından en az birinin sıfırdan farklı olduğu satırlar olsun. O zaman bu değeri en küçük yapan matrisin $m_j$ sütunu için $m_j(J_j) = \hat{m}_j$ olur. Burada $\hat{m}_j$, $\lVert A(I_j, J_j) \hat{m} - e_j(I_j) \rVert_2$ değerini en küçük yapar. $n$ problem birbirinden bağımsızdır ve her birinin boyutu $\lvert I_j \rvert \times \lvert J_j \rvert$'dir.
:::

::: proof
$\lVert A M - I \rVert_F^{2} = \sum_j \lVert A m_j - e_j \rVert_2^{2}$ olur ve $j$'inci terim yalnızca $m_j$'ye bağlıdır. Bu yüzden her terimi kendi başına en küçük yaparız. $m_j$, $J_j$ dışında sıfır olduğundan $A m_j = \sum_{t \in J_j} m_{tj} a_t$ olur ve bu vektör $I_j$ satırları dışında sıfırdır. $I_j$ dışındaki satırlar, $\lVert e_j \rVert^{2}$'nin o satırlara kısıtlanmış sabit değerini ekler ve bu değer 0 ya da 1'dir. $I_j$ içindeki satırlar $\lVert A(I_j, J_j) m_j(J_j) - e_j(I_j) \rVert_2^{2}$ terimini ekler.
:::

::: algorithm alg:pcd-spai (Sabit bir desen üzerinde seyrek yaklaşık ters)
1. $j = 1, \dots, n$ için, birbirinden bağımsız olarak:
2. | $J_j \leftarrow$ $j$ numaralı sütunun izin verilen satırları, $\ I_j \leftarrow$ $A(:, J_j)$'nin sıfırdan farklı olduğu satırlar olsun
3. | $\min \lVert A(I_j, J_j) \hat{m} - e_j(I_j) \rVert_2$ problemini QR ile çözün
4. | $m_j(J_j) \leftarrow \hat{m}$ olsun, başka yerlerde sıfır olsun
:::

Grote ve Huckle $J_j$ kümesini adım adım büyütür ve $j$ numaralı sütunun artığını en çok azaltan satırları ekler. Biz $J$'yi, @fig:pcd-spai içindeki sol yarıdaki gibi, $A$'nın deseni olarak sabit tutuyoruz. $8 \times 8$ ızgarada bir iç $j$ sütunu için $\lvert J_j \rvert = 5$ ve $\lvert I_j \rvert = 13$ olur. $M$'nin 27. sütununda köşegende $17/61$, dört komşusunda $3/61$ vardır. O zaman $\lVert A M - I \rVert_F = 2.013$ olur. Jacobi matrisi $M = I/4$ için bu değer 3.742'dir. Sütun artıkları 0.155 ile 0.286 arasındadır. Jacobi için bu değerler 0.354 ile 0.5 arasındadır.

::: figure fig:pcd-spai {fig=c3-pcd-spai width=0.9}
$8 \times 8$ ızgara için, $A$'nın deseni üzerindeki seyrek yaklaşık ters $M$'nin deseni (solda, 288 sıfırdan farklı eleman) ve $A^{-1}$'in deseni (sağda). $A^{-1}$'in 4096 elemanının hepsi sıfırdan farklıdır ve 3756'sı en büyük elemanının %1'ini aşar. %1'in altındaki elemanlar gridir.
:::

@fig:pcd-spai zayıflığı gösterir. Eliptik bir operatörün tersi, yoğun ve yavaş sönen bir ayrık Green fonksiyonudur. Bu yüzden seyrek bir $M$ onun yalnızca büyük kısmını yakalar. SPAI, $A^{-1}$ hızla sönüyorsa en iyi çalışır. Güçlü köşegen baskınlığa sahip matrisler bunun örneğidir.

::: check chk:pcd-splitting
1. @prop:pcd-ssor-symmetric içindeki hangi matris, IC(0) çarpanının yerini tutar?
2. $\rho(B) = 0.5$ ve $k = 3$ için $p_k(A) A$'nın özdeğerleri hangi diskte yer alır?
3. Seyrek bir yaklaşık tersin sütunları neden paralel hesaplanabilir?
:::
