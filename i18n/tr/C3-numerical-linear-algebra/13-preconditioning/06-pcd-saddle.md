---
title: Eyer noktası sistemleri
source: content/C3-numerical-linear-algebra/13-preconditioning/06-pcd-saddle.md
source_hash: "2b1f4393"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısıtlı problemler, tanımlı olmayan simetrik matrislere götürür. Stokes denklemleri, bir kuadratik programın optimallik koşulları ve kısıtlı bir en küçük kareler problemi, hepsi bir **eyer noktası sistemi** (saddle point system) verir:
$$ K \begin{pmatrix} u \\ v \end{pmatrix} = \begin{pmatrix} f \\ g \end{pmatrix} , \qquad K = \begin{pmatrix} A & B^{\mathsf T} \\ B & 0 \end{pmatrix} , $$ {#eq:pcd-saddle}
burada $A$, $n$ mertebeli simetrik pozitif tanımlı bir matristir ve $B$, rankı $m < n$ olan $m \times n$ boyutlu bir matristir. Blok yok etme $K = \begin{pmatrix} I & 0 \\ B A^{-1} & I \end{pmatrix} \begin{pmatrix} A & 0 \\ 0 & -S \end{pmatrix} \begin{pmatrix} I & A^{-1} B^{\mathsf T} \\ 0 & I \end{pmatrix}$ ayrışımında pozitif tanımlı olan $S = B A^{-1} B^{\mathsf T}$ Schur tümleyeni kullanılır. Sylvester'ın eylemsizlik yasasına göre $K$'nin $n$ pozitif ve $m$ negatif özdeğeri vardır. Bu yüzden CG uygulanamaz ve tercih edilen yöntem MINRES'tir (@def:gmr-minres).

Bu kısmın örneğinde $n = 20$, $m = 8$, $A = \operatorname{tridiag}(-1, 4, -1)$ ve $b_{ij} = \sin(i j)$ alınır. $K$'nin 28 özdeğeri $[-2.436, 7.461]$ aralığındadır, bunların 8'i negatiftir ve $\kappa(K) = 6.137$'dir. MINRES, artığı $10^{8}$'de birine indirmek için 26 adım ister. Murphy, Golub ve Wathen, blok köşegen bir ön koşullandırıcının bunu 3 adımda bitirdiğini göstermiştir [@murphy2000].

::: theorem thm:pcd-saddle-three (Üç özdeğer)
$K$, @eq:pcd-saddle ile verilen matris olsun ve $S = B A^{-1} B^{\mathsf T}$ için $P = \operatorname{diag}(A, S)$ olsun. O zaman $P^{-1} K$ köşegenleştirilebilirdir. Özdeğerleri, katlılığı $n - m$ olan 1 ile her birinin katlılığı $m$ olan $(1 + \sqrt{5})/2$ ve $(1 - \sqrt{5})/2$'dir. Dolayısıyla $q(\lambda) = (\lambda - 1)(\lambda^{2} - \lambda - 1)$ için $q(P^{-1} K) = 0$ olur.
:::

::: proof
$x = (u, v) \ne 0$ için $P^{-1} K x = \lambda x$ olsun. O zaman $A u + B^{\mathsf T} v = \lambda A u$ ve $B u = \lambda S v$ olur; yani şu eşitlikler sağlanır:
$$ (\lambda - 1) A u = B^{\mathsf T} v , \qquad B u = \lambda S v . $$ {#eq:pcd-saddle-eig}

Durum $\lambda = 1$. O zaman $B^{\mathsf T} v = 0$ olur. $B^{\mathsf T}$'nin sütunları bağımsız olduğundan $v = 0$ çıkar. Sonra $B u = 0$ olur. Tersine, $B$'nin sıfır uzayındaki her $u \ne 0$, $\lambda = 1$ için bir $(u, 0)$ özvektörü verir. Bu sıfır uzayının boyutu $n - m$'dir.

Durum $\lambda \ne 1$. O zaman $u = A^{-1} B^{\mathsf T} v / (\lambda - 1)$ olur, dolayısıyla $v \ne 0$'dır ve ikinci denklem $S v / (\lambda - 1) = \lambda S v$ olur. $S$ tersinir olduğundan $\lambda (\lambda - 1) = 1$ çıkar, yani $\lambda = (1 \pm \sqrt{5})/2$. Tersine, her $\lambda$ kökü ve her $v \ne 0$ için $(A^{-1} B^{\mathsf T} v / (\lambda - 1), v)$ çifti @eq:pcd-saddle-eig denklemlerini sağlar. $v$ için $\mathbb{R}^{m}$'nin bir tabanı, her kök için $m$ bağımsız özvektör verir.

Farklı özdeğerlere ait özvektörler bağımsızdır. Böylece $(n - m) + 2m = n + m$ bağımsız özvektörümüz olur ve $P^{-1} K$ köşegenleştirilebilirdir. $q$ her özdeğerde sıfır olduğundan $q(P^{-1} K) = 0$ olur.
:::

::: lean thm:pcd-saddle-three
:::

MINRES simetrik bir matris ister. $P = C C^{\mathsf T}$ ayrışımını, $A$ ve $S$'nin Cholesky çarpanlarından $C = \operatorname{diag}(L_A, L_S)$ alarak yazın ve $H = C^{-1} K C^{-\mathsf T}$ koyun. $H$ simetriktir ve $P^{-1} K$'ye benzerdir, dolayısıyla $q(H) = 0$ olur. $q(0) = 1$ olduğundan $q$ polinomu, MINRES'in artık sınırında kabul edilebilir bir polinomdur. Bu yüzden @prop:gmr-finite gereğince artık 3 adımdan sonra sıfırdır. @fig:pcd-saddle üç özdeğeri gösteriyor. @fig:pcd-saddle-minres içinde, $H$ üzerinde MINRES'in artıkları 1, 0.6039, 0.4611 ve sonra $10^{-14}$'ün altındadır.

::: algorithm alg:pcd-saddle (MINRES ile blok köşegen ön koşullandırıcı)
1. $A = L_A L_A^{\mathsf T}$ ayrışımını yapın, $S = B A^{-1} B^{\mathsf T}$ matrisini oluşturun, $S = L_S L_S^{\mathsf T}$ ayrışımını yapın
2. $C \leftarrow \operatorname{diag}(L_A, L_S)$
3. $H = C^{-1} K C^{-\mathsf T}$ için $H y = C^{-1} (f, g)$ sistemine @alg:gmr-minres algoritmasını uygulayın; $C^{-1}$ ve $C^{-\mathsf T}$ işlemlerini üçgen çözümlerle yapın
4. $(u, v) = C^{-\mathsf T} y$ değerini döndürün
:::

::: figure fig:pcd-saddle {fig=c3-pcd-saddle width=0.85}
$K$ eyer noktası matrisinin (üstte, $[-2.436, 7.461]$ aralığında 28 değer, 8'i negatif) ve $P^{-1} K$'nin (altta) özdeğerleri. İkinci küme, $10^{-12}$ duyarlıkla, $(1 - \sqrt{5})/2$'den sekiz, 1'den on iki ve $(1 + \sqrt{5})/2$'den sekiz tanedir.
:::

Teorem ideal bir durumu anlatır. $S$'yi oluşturmak, sistemi çözmek kadar pahalıdır. Uygulamada $A$ ve $S$ yerine, uygulaması ucuz olan, spektral denk $\hat{A}$ ve $\hat{S}$ matrisleri kullanılır. Stokes denklemlerinde $\hat{A}$, Laplace operatörü için tek bir çok ızgaralı döngüdür ve $\hat{S}$, basınç kütle matrisinin köşegenidir. O zaman $\hat{P}^{-1} K$'nin özdeğerleri, $h$'den bağımsız $a, b, c, d > 0$ için $[-a, -b] \cup [c, d]$ içinde yer alır. $\hat{A}$ ve $\hat{S}$, $A$ ve $S$'ye yakınsa özdeğerler üç noktanın yakınındadır. @prop:gmr-minres-intervals önermesinde olduğu gibi MINRES adım sayısı o zaman $h$'den bağımsız olarak sınırlıdır [@benzigolubliesen2005].

::: figure fig:pcd-saddle-minres {fig=c3-pcd-saddle-minres width=0.85}
Eyer noktası sistemi için MINRES artıkları: $K$ üzerinde ($10^{-8}$'e 26 adımda) ve blok köşegen ön koşullandırıcıyla $H = C^{-1} K C^{-\mathsf T}$ üzerinde (1, 0.6039, 0.4611, sonra 3. adımda $10^{-14}$'ün altında).
:::

::: check chk:pcd-saddle
1. $K$'nin kaç negatif özdeğeri vardır ve neden?
2. Üç özdeğerden yola çıkarak $\kappa(H)$ kaçtır?
3. Yöntem uygulamada neden $S = B A^{-1} B^{\mathsf T}$ matrisini oluşturmaz?
:::
