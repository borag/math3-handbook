---
title: Algoritma
source: content/C3-numerical-linear-algebra/11-gmres/02-gmr-algorithm.md
source_hash: "dfb0951c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

C1, GMRES'i $x_0 = 0$ başlangıcıyla tanımladı (@def:itm-gmres). Artığı $r_0 = b - A x_0$ olan genel bir $x_0$ başlangıcından, GMRES'in $k$. adımı, $\lVert r_k \rVert = \lVert b - A x_k \rVert$ artığı en küçük olan $x_k \in x_0 + \mathcal{K}_k(A, r_0)$ vektörünü alır. Bu bölümde $A$ gerçek ve tekil olmayan bir $n \times n$ matristir ve norm 2-normudur.

## Küçük en küçük kareler problemi

Arnoldi sürecini (@alg:arn-arnoldi) $v_1 = r_0 / \beta$, $\beta = \lVert r_0 \rVert$ ile başlatın. $x_0 + \mathcal{K}_k$ içindeki bir vektör, $y \in \mathbb{R}^k$ için $x = x_0 + V_k y$ biçimindedir. $A V_k = V_{k + 1} \tilde{H}_k$ Arnoldi bağıntısı (@thm:arn-arnoldi-relation) ve $r_0 = \beta V_{k + 1} e_1$ eşitliği şunu verir:
$$ b - A x = r_0 - A V_k y = V_{k + 1} \bigl( \beta e_1 - \tilde{H}_k y \bigr) . $$ {#eq:gmr-residual}
$V_{k + 1}$'in sütunları ortonormaldir, bu yüzden $\lVert b - A x \rVert = \lVert \beta e_1 - \tilde{H}_k y \rVert$ olur. Boyutu $n$ olan problem, boyutu $(k + 1) \times k$ olan bir en küçük kareler problemine dönüşür.

GMRES bu problemi Givens dönmeleriyle çözer. $G_j$, $j$ ve $j + 1$ koordinatlarındaki, kosinüsü $c_j$ ve sinüsü $s_j$ olan dönme olsun:
$$ \begin{pmatrix} c_j & s_j \\ -s_j & c_j \end{pmatrix} , \qquad c_j^2 + s_j^2 = 1 . $$
$k$. adımda, önceki adımların $G_1, \dots, G_{k - 1}$ dönmeleri $\tilde{H}_k$'nin yeni sütununa uygulanır. Sonra $G_k$, bu sütunun $h_{k + 1, k}$ elemanını sıfırlayacak biçimde seçilir. Aynı dönmeler $\beta e_1$'e de uygulanır. $\gamma_1 = \beta$ olsun. @fig:gmr-givens, $k = 4$ için desenleri gösteriyor.

::: figure fig:gmr-givens {fig=c3-gmr-givens width=0.85}
Dördüncü adımdaki dönmeler. Gölgeli elemanlar sıfırdan farklıdır. $G_1, G_2, G_3$ önceki adımlarda seçildi ve yeni son sütuna uygulanır. $G_4$, 4. ve 5. satırlara (kesikli) uygulanır ve $h_{5, 4}$'ü sıfırlar. Sağ tarafın son elemanı $\gamma_5$'tir ve $\lvert \gamma_5 \rvert$ artık normudur.
:::

::: proposition prop:gmr-givens-residual (Dönmelerden artık) {lean="none: the statement is about the Givens rotations of the GMRES algorithm step by step, and Mathlib has no Givens rotations and no Arnoldi process"}
$Q_k = G_k \cdots G_1$ olsun. O zaman $Q_k \tilde{H}_k = \begin{pmatrix} R_k \\ 0 \end{pmatrix}$ olur ve $R_k$ üst üçgendir. Ayrıca $Q_k \beta e_1 = (g_1, \dots, g_k, \gamma_{k + 1})^{\mathsf T}$ olur ve burada
$$ g_k = c_k \gamma_k , \qquad \gamma_{k + 1} = -s_k \gamma_k . $$
$R_k$ tekil değilse GMRES vektörü $x_k = x_0 + V_k R_k^{-1} (g_1, \dots, g_k)^{\mathsf T}$ olur ve
$$ \lVert r_k \rVert = \lvert \gamma_{k + 1} \rvert = \beta \, \lvert s_1 s_2 \cdots s_k \rvert . $$ {#eq:gmr-sines}
:::

::: proof
$k$ üzerinden tümevarımla, $G_1, \dots, G_{k - 1}$ dönmeleri ilk $k - 1$ sütunu üst üçgen yapar. Bu dönmeler $k + 1$. satıra dokunmaz. Bu yüzden yeni sütunun o satırda $h_{k + 1, k}$ elemanı, $k$. satırda ise bir $\rho$ elemanı vardır. $c_k = \rho / \sqrt{\rho^2 + h_{k + 1, k}^2}$ ve $s_k = h_{k + 1, k} / \sqrt{\rho^2 + h_{k + 1, k}^2}$ ile $G_k$ dönmesi $k + 1$. satırdaki elemanı sıfır yapar. $Q_{k - 1} \beta e_1$ vektörünün $k$. satırında $\gamma_k$, $k + 1$. satırında sıfır vardır. Bu yüzden $G_k$ onları $c_k \gamma_k$ ve $-s_k \gamma_k$ değerlerine değiştirir.

$Q_k$ ortogonaldir, bu yüzden $g = (g_1, \dots, g_k)^{\mathsf T}$ ile $\lVert \beta e_1 - \tilde{H}_k y \rVert^2 = \lVert g - R_k y \rVert^2 + \gamma_{k + 1}^2$ olur. İlk terim $y = R_k^{-1} g$ noktasında sıfırdır ve $\gamma_{k + 1}$, $y$'ye bağlı değildir. Çarpım formülü, tümevarımla $\gamma_{k + 1} = -s_k \gamma_k$ eşitliğinden çıkar.
:::

Böylece GMRES, $x_k$'yi oluşturmadan her adımdan sonra $\lVert r_k \rVert$ değerini bilir ve $x_k$'yi yalnızca bir kez, sonunda oluşturur. Her adım $A$ ile bir çarpıma mal olur. Değiştirilmiş Gram-Schmidt için yaklaşık $4 n k$ işlem, dönmeler için $O(k)$ işlem gerekir. $k$ adımdan sonra çarpımlar dışında iş yaklaşık $2 n k^2$ işlemdir ve bellek, uzunluğu $n$ olan $k + 1$ vektördür.

::: algorithm alg:gmr-gmres (Dönmelerle GMRES)
1. $r_0 \leftarrow b - A x_0$, $\gamma_1 \leftarrow \lVert r_0 \rVert$, $v_1 \leftarrow r_0 / \gamma_1$
2. $k = 1, 2, \dots$ için:
3. | @alg:arn-arnoldi algoritmasının bir adımını uygulayın: $\tilde{H}_k$'nin $k$. sütunu ve $v_{k + 1}$
4. | $G_1, \dots, G_{k - 1}$ dönmelerini $k$. sütuna uygulayın, sonra $h_{k + 1, k}$'yu sıfırlayan $G_k$'yi seçin
5. | $g_k \leftarrow c_k \gamma_k$, $\ \gamma_{k + 1} \leftarrow -s_k \gamma_k$
6. | $\lvert \gamma_{k + 1} \rvert \le \mathrm{tol} \cdot \lVert b \rVert$ ya da $h_{k + 1, k} = 0$ ise döngüden çıkın
7. $R_k y = (g_1, \dots, g_k)^{\mathsf T}$ sistemini geriye doğru yerine koymayla çözün, $x_k \leftarrow x_0 + V_k y$
:::

`examples/C3/gmres` içindeki `GMRES` Go fonksiyonu bu satırları izler. Arnoldi süreci $h_{k + 1, k} = 0$ olduğunda durur. GMRES için bu iyi bir olaydır.

::: proposition prop:gmr-breakdown (Bir çöküş çözümü verir) {lean="none: the proof uses the Arnoldi relation in the case h_(k+1,k) = 0, thm:arn-arnoldi-relation, which is also not stated"}
$h_{k + 1, k} = 0$ ise $x_k$, $A x = b$ sistemini çözer.
:::

::: proof
O zaman $A V_k = V_k H_k$ olur. $H_k y = 0$ ise $A V_k y = 0$ olur. $A$ tekil olmadığı ve $V_k$'nin sütunları ortonormal olduğu için $y = 0$ çıkar. Demek ki $H_k$ tekil değildir. $G_1, \dots, G_{k - 1}$ dönmeleri 1'den $k$'ye kadar olan satırlara uygulanır ve $H_k$'yi son köşegen elemanı $\rho$ olan üçgen bir matris yapar. Bu yüzden $\rho \ne 0$, $s_k = 0$ olur ve @eq:gmr-sines eşitliğinden $\lVert r_k \rVert = 0$ çıkar.
:::

Kayan noktalı hesapta gerçek artık $b - A x_k$, $\lvert \gamma_{k + 1} \rvert$ değerinden farklı olabilir. Bu yüzden bir program onu sonunda, bir çarpım daha yaparak bir kez kontrol eder. İkisinin birbirine ne kadar yakın kaldığını @sec:gmr-bicg kısmı belirtir.

::: check chk:gmr-algorithm
1. $x = x_0 + V_k y$ için neden $\lVert b - A x \rVert = \lVert \beta e_1 - \tilde{H}_k y \rVert$ olur?
2. $\lvert s_k \rvert = 1$ olması, $k$. adımdaki artık için ne anlama gelir?
3. $h_{k + 1, k} = 0$ neden kesin çözümü verir?
:::
