---
title: Jordan biçiminin varlığı
source: content/A2-advanced-linear-algebra/06-jordan-form/04-jor-existence.md
source_hash: "3ee81021"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$N = T - \lambda$ operatörünün bir zinciri, $N v_1 = 0$ ve $j \geq 2$ için $N v_j = v_{j-1}$ olan bir $v_1, \dots, v_k$ listesidir. $T$ cinsinden bu şöyle okunur:
$$ T v_1 = \lambda v_1, \qquad T v_j = \lambda v_j + v_{j-1} \quad (2 \leq j \leq k). $$
Yani zincirin gerdiği uzayda $T$'nin matrisinin köşegeninde $\lambda$, hemen üstünde de birler vardır. Bu matrisler Jordan biçiminin parçalarıdır.

::: definition def:jor-block (Jordan bloğu)
$\lambda$, $F$ içinde olsun ve $k \geq 1$ olsun. Her köşegen elemanı $\lambda$, her $(i, i+1)$ elemanı $1$ ve diğer elemanları $0$ olan $k \times k$ $J_k(\lambda)$ matrisine **Jordan bloğu** (Jordan block) denir:
$$ J_k(\lambda) = \begin{bmatrix} \lambda & 1 & & \\ & \lambda & \ddots & \\ & & \ddots & 1 \\ & & & \lambda \end{bmatrix} = \lambda I_k + N_k. $$
Burada $N_k = J_k(0)$, $N_k e_1 = 0$ ve $N_k e_j = e_{j-1}$ olan nilpotent kaydırmadır.
:::

::: lean def:jor-block
:::

$k = 1$ için blok, $1 \times 1$ $[\lambda]$ matrisidir. $J_k(\lambda)$ bloğunun tek özdeğeri $\lambda$'dır, karakteristik polinomu da minimal polinomu da $(x - \lambda)^k$'dir ve özuzayı $e_1$'in doğrusudur. Bu yüzden $k \geq 2$ olan bir blok köşegenleştirilebilir değildir.

::: definition def:jor-form (Jordan matrisi, Jordan biçimi)
Şu biçimdeki blok köşegen matrise **Jordan matrisi** (Jordan matrix) denir:
$$ J = \begin{bmatrix} J_{k_1}(\lambda_1) & & \\ & \ddots & \\ & & J_{k_s}(\lambda_s) \end{bmatrix} = J_{k_1}(\lambda_1) \oplus \cdots \oplus J_{k_s}(\lambda_s), $$
burada $\lambda_i$'lerin farklı olması gerekmez. Bir $T$ operatörünün **Jordan biçimi** (Jordan form), $V$'nin bir tabanında $T$'nin matrisi olan bir Jordan matrisidir. Böyle bir taban, $T$ için bir Jordan tabanıdır. Bir $A$ kare matrisinin Jordan biçimi, $A$'ya benzer bir Jordan matrisidir.
:::

::: lean def:jor-form
:::

@fig:jor-block-shape içindeki resim örüntüyü gösterir. Köşegen dışındaki elemanlar yalnızca köşegenin hemen üstündeki birlerdir ve bunlar iki blok arasındaki her sınırda kesilir.

::: figure fig:jor-block-shape {fig=a2-jor-block-shape width=0.65}
$J_3(2) \oplus J_1(2) \oplus J_2(-1) \oplus J_1(-1)$ Jordan matrisi. Köşegende özdeğerler durur. Her gölgeli kare bir bloktur ve bir blokta köşegenin hemen üstündeki elemanlar $1$'dir. Diğer bütün elemanlar $0$'dır.
:::

::: theorem thm:jor-existence (Jordan biçiminin varlığı)
$T$, $F$ üzerinde sonlu boyutlu $V \neq \{0\}$ uzayında bir operatör olsun ve $\chi_T$, $F$ üzerinde parçalansın. O zaman $T$'nin bir Jordan biçimi vardır. $T$'nin her Jordan biçiminde:

1. köşegen elemanları $T$'nin özdeğerleridir ve her $\lambda$, cebirsel katlılığı kadar kez görünür;
2. $\lambda$ özdeğerli blokların sayısı, $\lambda$'nın geometrik katlılığıdır;
3. $\lambda$ özdeğerli en büyük bloğun boyutu, $m_T$ içinde $x - \lambda$'nın üssüdür.
:::

::: proof
@thm:jor-decomposition gereğince $V = G_{\lambda_1} \oplus \dots \oplus G_{\lambda_k}$ ve her $G_{\lambda_i}$ değişmezdir. $G_{\lambda_i}$ üzerinde $N_i = T - \lambda_i$ operatörü nilpotenttir (@prop:jor-generalized-invariant), bu yüzden $G_{\lambda_i}$'nin $N_i$ için bir zincir tabanı vardır (@thm:jor-nilpotent-structure). Bu tabanda $N_i$'nin matrisi $N_{k}$ kaydırmalarının direkt toplamıdır, dolayısıyla $T|_{G_{\lambda_i}} = \lambda_i + N_i$ operatörünün matrisi $J_k(\lambda_i)$ bloklarının direkt toplamıdır. Bu tabanların birleşimi $V$'nin bir tabanıdır ve bu tabanda $T$'nin matrisi bir Jordan matrisidir.

Şimdi $J = J_{k_1}(\mu_1) \oplus \dots \oplus J_{k_s}(\mu_s)$, $T$'nin herhangi bir Jordan biçimi olsun. Bu matris üst üçgendir, bu yüzden $\chi_T = \chi_J = \prod_j (x - \mu_j)^{k_j}$ olur ve madde 1 çıkar. Madde 2 için $J - \lambda I$ blok köşegendir ve blokları $J_{k_j}(\mu_j - \lambda)$'dır. $\mu_j \neq \lambda$ olan blok tersinirdir, $\mu_j = \lambda$ olan blok ise çekirdeği $1$ boyutlu olan $N_{k_j}$ kaydırmasıdır. Yani $\dim \ker (J - \lambda I)$, $\lambda$ özdeğerli blokların sayısıdır. Madde 3 için: bir $p$ polinomu $J$'yi ancak ve ancak her bloğu sıfırlarsa sıfırlar. $J_k(\mu)$ bloğunun minimal polinomu $(x - \mu)^k$'dir, bu yüzden $p$ ancak ve ancak her $(x - \mu_j)^{k_j}$ onu bölerse $J$'yi sıfırlar. Bu özelliği taşıyan en küçük dereceli monik $p$ polinomunda her $\lambda$ için üs, $\lambda$ özdeğerli en büyük bloğun boyutudur.
:::

::: lean thm:jor-existence
:::

::: example ex:jor-existence (İki Jordan biçimi)
@ex:jor-four örneğindeki $A$ için @ex:jor-chains örneğindeki zincir tabanı bir Jordan tabanıdır. $S = [\, s_1 \mid s_2 \mid s_3 \mid s_4 \,]$ ve $s_1 = (1, 0, 1, 2)$, $s_2 = (0, -1, 0, -1)$, $s_3 = e_1$, $s_4 = e_4$ olmak üzere şu eşitlik vardır:
$$ S^{-1} A S = J_3(2) \oplus J_1(2) = \begin{bmatrix} 2 & 1 & 0 & 0 \\ 0 & 2 & 1 & 0 \\ 0 & 0 & 2 & 0 \\ 0 & 0 & 0 & 2 \end{bmatrix}. $$
$2$ özdeğerinin cebirsel katlılığı $4$, geometrik katlılığı $2$ (iki blok) ve $m_A$ içindeki üssü $3$'tür (en büyük blok). @ex:jor-three örneğindeki $B$ için $B - 3I$'nın $(1, 0, 1), e_2$ zinciri ve $e_3$ özvektörü $J_2(3) \oplus J_1(2)$ biçimini verir.
:::

Teorem, $\chi_T$ ve $m_T$ polinomlarını bir Jordan biçiminden okumamızı sağlar. Ayrıca Bölüm 5'teki köşegenleştirilebilirlik testini yeniden verir: $T$ ancak ve ancak her blok $1$ boyutluysa, yani $m_T$'nin katlı kökü yoksa köşegenleştirilebilirdir (@thm:minp-diagonalizable). $\mathbb{C}$ üzerinde her karakteristik polinom parçalanır, böylece çoğu kitabın ifade ettiği biçimi elde ederiz.

::: corollary cor:jor-complex (Her karmaşık matrisin bir Jordan biçimi vardır)
Her $A$ karmaşık kare matrisi bir Jordan matrisine benzerdir: tersinir bir karmaşık $S$ ve bir Jordan matrisi $J$ için $A = S J S^{-1}$.
:::

::: lean cor:jor-complex
:::

Bir Jordan tabanı tek olmaktan çok uzaktır. @ex:jor-chains örneğinde $e_1$ yerine $e_1 + e_4$ ya da $2 e_1$ alabiliriz ve $3$ uzunluğunda başka bir zincir elde ederiz. Blokların sırası da serbesttir. Kısım 6.5, blokların kendilerinin değişmediğini ispatlar: sıraları farkıyla yalnızca $T$'ye bağlıdırlar.

::: pitfall pit:jor-ones-position (Birler üstte ya da altta)
Bu kitap $J_k(\lambda)$ bloğunun birlerini köşegenin üstüne koyar. Bazı kitaplar onları altına koyar. İki gösterim, tabanın ters çevrilmesiyle birbirinden ayrılır: $P$, $e_1, \dots, e_k$ sırasını ters çevirirse $P^{-1} J_k(\lambda) P$ matrisinin birleri köşegenin altındadır. Bir gösterimdeki teorem, bu taban değişiminden sonra öbüründe de geçerlidir.
:::

::: check chk:jor-existence
$\chi = (x - 1)^3 (x + 2)^2$ ve $m = (x - 1)^2 (x + 2)$ olan bir Jordan matrisi yazın. Blokların sırası farkıyla tek midir?
:::
