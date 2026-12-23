---
title: Genelleştirilmiş özuzay ayrışımı
source: content/A2-advanced-linear-algebra/06-jordan-form/02-jor-decomposition.md
source_hash: "e11bb758"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir operatör, özuzayları uzayı doldurduğunda köşegenleştirilebilirdir. Genel olarak özuzaylar uzayı doldurmaz, ama karakteristik polinom $1$. dereceden çarpanlara parçalandığı anda genelleştirilmiş özuzaylar doldurur. $\mathbb{C}$ üzerinde cebirin temel teoremi gereğince polinom her zaman parçalanır.

::: theorem thm:jor-decomposition (Genelleştirilmiş özuzay ayrışımı) {lean="none: Mathlib has the direct sum of the generalized eigenspaces, but not their dimensions a_i or the characteristic polynomials of the restrictions"}
$T$'nin karakteristik polinomu $F$ üzerinde parçalansın:
$$ \chi_T = (x - \lambda_1)^{a_1} \cdots (x - \lambda_k)^{a_k}, $$
burada $\lambda_1, \dots, \lambda_k$ birbirinden farklıdır. O zaman şu ayrışım vardır:
$$ V = G_{\lambda_1}(T) \oplus \cdots \oplus G_{\lambda_k}(T). $$
Her $G_{\lambda_i}$, $T$ altında değişmezdir ve boyutu $a_i$'dir. $T$'nin bu uzaya kısıtlamasının karakteristik polinomu $(x - \lambda_i)^{a_i}$'dir.
:::

::: proof
Cayley-Hamilton teoremine (@thm:minp-cayley-hamilton) göre $m_T$, $\chi_T$'yi böler ve ikisinin de kökleri $T$'nin özdeğerleridir (@thm:minp-minimal-polynomial). Bu yüzden $m_T = (x - \lambda_1)^{e_1} \cdots (x - \lambda_k)^{e_k}$ ve $1 \leq e_i \leq a_i$ olur. Birincil ayrışım (@thm:minp-primary-decomposition) şunu verir:
$$ V = K_1 \oplus \cdots \oplus K_k, \qquad K_i = \ker (T - \lambda_i)^{e_i}, $$
ve her $K_i$, $T$ altında değişmezdir.

$K_i = G_{\lambda_i}$ olduğunu gösterelim. $(T - \lambda_i)^{e_i}$ tarafından sıfırlanan her vektör $G_{\lambda_i}$ içindedir, yani $K_i \subseteq G_{\lambda_i}$. $v$, $G_{\lambda_i}$ içinde olsun ve $v = v_1 + \dots + v_k$ yazalım; burada $v_j$, $K_j$ içindedir. O zaman $0 = (T - \lambda_i)^n v = \sum_j (T - \lambda_i)^n v_j$ olur ve $j$'inci terim değişmez $K_j$ alt uzayı içindedir. Toplam direkt olduğundan her $j$ için $(T - \lambda_i)^n v_j = 0$ olur. $j \neq i$ için $v_j$, $K_j \subseteq G_{\lambda_j}$ içindedir ve orada $T - \lambda_i$ tersinirdir (@prop:jor-generalized-invariant). Bu yüzden $j \neq i$ için $v_j = 0$ olur ve $v = v_i$, $K_i$ içindedir.

Boyutlar için $d_i = \dim G_{\lambda_i}$ alalım ve $V$'nin, $G_{\lambda_i}$ uzaylarının tabanlarından oluşan bir tabanını seçelim. $T$'nin matrisi blok köşegendir ve $i$'inci blokta $T|_{G_{\lambda_i}}$'nin $A_i$ matrisi bulunur. Böylece $\chi_T = \chi_{A_1} \cdots \chi_{A_k}$ olur. Her $\chi_{A_i}$, $\chi_T$'yi böler, bu yüzden parçalanır ve kökleri $T|_{G_{\lambda_i}}$'nin özdeğerleridir. @prop:jor-generalized-invariant gereğince (madde 3) oradaki tek özdeğer $\lambda_i$'dir. Böylece $\chi_{A_i} = (x - \lambda_i)^{d_i}$ olur ve tek türlü çarpanlara ayırma (@prop:minp-unique-factorization) $d_i = a_i$ sonucunu verir.
:::

Demek ki $G_\lambda$'nın boyutu $\lambda$'nın cebirsel katlılığıdır, $E_\lambda \subseteq G_\lambda$'nın boyutu da geometrik katlılığıdır. Bu ikisi her $\lambda$ için ancak ve ancak her $\lambda$ için $G_\lambda = E_\lambda$ ise, yani $T$ köşegenleştirilebilir ise eşittir. İspat ayrıca şunu gösterir: $m_T$ içindeki $x - \lambda_i$'nin $e_i$ üssü, $\ker (T - \lambda_i)^k = G_{\lambda_i}$ olan en küçük $k$'dir. Bu, @lem:jor-kernel-chain lemmasındaki çekirdekler zincirinin durduğu noktadır.

::: example ex:jor-decomposition (3'e 3 bir matris için ayrışım)
@ex:jor-three örneğindeki $B$ için $\chi_B = (x - 3)^2 (x - 2)$ olur. $z = x$ düzlemi olan $G_3$'ün boyutu $2$'dir. $e_3$ doğrusu olan $G_2$'nin boyutu $1$'dir. Teorem de bunu söyler. İkisi birlikte $\mathbb{R}^3$'ü verir: örneğin $(1, 0, 0) = (1, 0, 1) + (0, 0, -1)$, burada birinci vektör $G_3$ içinde, ikincisi $G_2$ içindedir. $m_B = (x - 3)^2 (x - 2)$ polinomunun üsleri, çekirdeklerin durduğu adımlardır: $\ker (B - 3I)^2 = G_3$ ve $\ker (B - 2I) = G_2$. @fig:jor-generalized-spaces içindeki resim düzlemi ve doğruyu gösterir.
:::

::: figure fig:jor-generalized-spaces {fig=a2-jor-generalized-spaces width=0.7}
@ex:jor-three örneğindeki $B$'nin genelleştirilmiş özuzayları. $G_3$ düzlemi ($z = x$), $(1, 0, 1)$ özdoğrusunu ve $B - 3I$'nin $(1, 0, 1)$'e gönderdiği $e_2$ vektörünü içerir. $G_2$ doğrusu $e_3$ eksenidir. $(1, 0, 0)$ vektörü, düzlemdeki $(1, 0, 1)$ ile doğru üzerindeki $(0, 0, -1)$ olarak ayrışır.
:::

$G_{\lambda_i}$ uzaylarına, diğerleri boyunca yapılan izdüşümler, Bölüm 5'teki gibi $T$'nin polinomlarıdır. Bunlar Jordan-Chevalley ayrışımını yeniden verir: $S = \sum_i \lambda_i E_i$ köşegenleştirilebilirdir, $N = T - S$ nilpotenttir ve $S N = N S$ olur (@thm:minp-jordan-chevalley). Sonraki iki kısımdaki Jordan biçimi, $N$'nin basit bir şekil aldığı bir taban bulur.

::: pitfall pit:jor-split (Karakteristik polinom parçalanmalıdır)
$\mathbb{R}$ üzerinde $R = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ dönmesi için $\chi_R = x^2 + 1$ olur ve dönmenin gerçek özdeğeri yoktur. $\lambda$ gerçek olmak üzere her $G_\lambda(R)$, $\{0\}$'dır ve bunlar $\mathbb{R}^2$'yi doldurmaz. $\mathbb{C}$ üzerinde teorem, $G_i$ ve $G_{-i}$ ile uygulanır. Kısım 6.7, gerçek sayıları koruyan gerçek bir biçim verir.
:::

::: check chk:jor-decomposition
$A = \begin{bmatrix} 1 & 1 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 4 \end{bmatrix}$ olsun. $G_1$ ve $G_4$'ü bulun ve $(1, 1, 1)$ vektörünü $G_1$ ve $G_4$ içindeki parçalarına ayırın.
:::
