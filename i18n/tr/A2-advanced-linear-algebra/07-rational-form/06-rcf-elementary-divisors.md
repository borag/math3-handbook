---
title: Elemanter bölenler ve Jordan biçimi bir kez daha
source: content/A2-advanced-linear-algebra/07-rational-form/06-rcf-elementary-divisors.md
source_hash: "6cdcc347"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$d$ aralarında asal çarpanlara sahipse, bir eşlik bloğu $C(d)$ daha da parçalanabilir. Bu parçalanma, $d$'nin indirgenemez polinomların çarpımı olarak yazılışını kullanır (@prop:minp-unique-factorization). Bu, ikinci bir kanonik biçim verir ve $\chi_A$ parçalanıyorsa Jordan biçimini verir.

::: proposition prop:rcf-companion-split (Bir eşlik matrisi aralarında asal çarpanlara göre parçalanır) {lean="none: Mathlib has no companion matrix of a polynomial"}
$p = q_1^{e_1} \cdots q_r^{e_r}$ olsun; burada $q_1, \dots, q_r$ farklı monik indirgenemez polinomlardır. O zaman şu benzerlik vardır:
$$ C(p) \sim C(q_1^{e_1}) \oplus \dots \oplus C(q_r^{e_r}). $$
:::

::: proof
$R$ sağ taraf olsun. @lem:rcf-companion-smith gereğince $xI - R$, köşegen elemanları $q_1^{e_1}, \dots, q_r^{e_r}$ ve birler olan bir köşegen matrise denktir. Bir köşegen matrisin sıfırdan farklı $n - 1$ boyutlu bir minörü, köşegen elemanların biri dışındaki hepsinin çarpımıdır. $q_j^{e_j}$'yi dışarıda bırakmak, $q_j$'nin bölmediği bir çarpım verir. Bu yüzden hiçbir indirgenemez polinom bu minörlerin hepsini bölmez ve $D_{n-1} = 1$ olur. O zaman $j < n$ için $D_j = 1$ ve $D_n = p$ olur. Yani $R$'nin, tıpkı $C(p)$'nin olduğu gibi, tek bir değişmez çarpanı vardır: $p$. Böylece @thm:rcf-similarity, $C(p) \sim R$ sonucunu verir.
:::

Bunu rasyonel kanonik biçimin her bloğuna uygulayın.

::: definition def:rcf-elementary-divisors (Elemanter bölenler)
$A$'nın değişmez çarpanları $d_1, \dots, d_s$ olsun. Her $d_i$'yi, farklı monik indirgenemez $q$ polinomlarının $e \geq 1$ olmak üzere $q^e$ kuvvetlerinin çarpımı olarak yazın. Her $(i, q)$ çifti için bir öğe olacak biçimde bu kuvvetlerin hepsinin listesine $A$'nın **elemanter bölenler** (elementary divisors) listesi denir.
:::

::: lean def:rcf-elementary-divisors
:::

::: theorem thm:rcf-elementary-form (Elemanter bölen biçimi) {lean="none: Mathlib has no companion matrix of a polynomial and no elementary divisors of a matrix"}
Her $A$, elemanter bölenlerinin $C(q^e)$ eşlik matrislerinin direkt toplamına benzerdir. İki matris, ancak ve ancak elemanter bölenlerinin listesi aynıysa benzerdir.
:::

::: proof
İlk iddia, @thm:rcf-rational-form ile her bloğa uygulanan @prop:rcf-companion-split önermesinden çıkar. İkinci iddia için: değişmez çarpanlar, tanım gereğince elemanter bölenleri verir. Tersine, elemanter bölenlerin listesi değişmez çarpanları verir. Her $q$ için kuvvetlerini $e_1 \geq e_2 \geq \dots$ biçiminde sıraya koyun. O zaman $d_s$, $q^{e_1}$'lerin çarpımıdır, $d_{s-1}$, $q^{e_2}$'lerin çarpımıdır ve böyle devam eder; $q$'nun listesi bittiği yerde $q^0 = 1$ alınır. Bu doğrudur, çünkü $d_{s-1} \mid d_s$ olması, $d_{s-1}$ içindeki her üssün $d_s$ içindeki üsten büyük olmamasını gerektirir. Dolayısıyla elemanter bölenleri aynı olan iki matrisin değişmez çarpanları da aynıdır ve @thm:rcf-similarity uygulanır.
:::

@fig:rcf-elementary-grid içindeki resim, @fig:rcf-divisibility-ladder içindeki merdiven için iki yönlü geçişi gösterir. Satırlar değişmez çarpanlardır, sütunlar indirgenemez polinomlardır ve her hücre bir üs taşır.

::: figure fig:rcf-elementary-grid {fig=a2-rcf-elementary-grid width=0.8}
@fig:rcf-divisibility-ladder içindeki $d_1, d_2, d_3$ değişmez çarpanlarında $x - 1$ ve $x^2 + 1$'in üsleri. Sıfırdan farklı her hücre bir elemanter bölendir: $x - 1$, $x - 1$, $(x - 1)^2$, $x^2 + 1$ ve $x^2 + 1$. Her sütunda üsler yukarıdan aşağıya artar. Satırları geri okumak $d_i$'leri verir.
:::

## Jordan biçimi bir kez daha

$q = x - \lambda$ olduğunda $C((x - \lambda)^k)$ bloğu, Bölüm 6'daki Jordan bloğuna benzerdir.

::: lemma lem:rcf-jordan-block (Bir Jordan bloğu bir eşlik matrisidir) {lean="none: Mathlib has no companion matrix of a polynomial"}
$J_k(\lambda) \sim C\big((x - \lambda)^k\big)$.
:::

::: proof
$xI - J_k(\lambda)$ içinde ilk sütunu ve son satırı silin. Geriye kalanın köşegeninde $-1$ vardır ve üstünde sıfırlar vardır, yani bu minör $(-1)^{k-1}$'dir ve $D_{k-1} = 1$ olur. Determinant $(x - \lambda)^k$'dir. Yani $J_k(\lambda)$'nın, eşlik matrisi gibi (@lem:rcf-companion-smith), tek bir değişmez çarpanı vardır: $(x - \lambda)^k$. Böylece @thm:rcf-similarity uygulanır.
:::

::: corollary cor:rcf-jordan-again (Elemanter bölenlerden Jordan biçimi) {lean="none: the proof needs the elementary divisor form, which Mathlib does not have"}
$\chi_A$, $F$ üzerinde parçalanıyorsa, $A$'nın her elemanter böleni bir $\lambda$ özdeğeri için $(x - \lambda)^k$ biçimindedir ve şu benzerlik vardır:
$$ A \sim \bigoplus J_k(\lambda), $$
burada her $(x - \lambda)^k$ elemanter böleni için bir blok vardır. Jordan biçimi, blokların sırası farkıyla tektir.
:::

::: proof
$\chi_A$ parçalanıyorsa, $\chi_A = d_1 \cdots d_s$'nin monik indirgenemez çarpanları yalnızca $x - \lambda$ biçimindeki polinomlardır. @thm:rcf-elementary-form içindeki her $C((x - \lambda)^k)$ bloğunu @lem:rcf-jordan-block gereğince $J_k(\lambda)$ ile değiştirin. Bloklar elemanter bölenleri geri verir ve bunlar benzerlik değişmezleridir, bu yüzden biçim tektir.
:::

Bu, Bölüm 6'nın teoremidir, şimdi yeni bir ispatla. Bölüm 6, her genelleştirilmiş özuzayın içinde vektör zincirleri kurmuştu. Bu bölüm ise $F[x]$ üzerinde Smith biçimini hesapladı ve sonra çarpanlara ayırdı. @fig:rcf-two-paths içindeki resim iki yolu çizer. İkinci yol, iki değişmez kümesi arasındaki sözlüğü de verir. $J_\cdot(\lambda)$ bloklarının sayısı, $x - \lambda$'nın böldüğü değişmez çarpanların sayısıdır. $\lambda$ için en büyük blok, $d_s = m_A$ içindeki $x - \lambda$ üssü kadar büyüklüktedir.

::: figure fig:rcf-two-paths {fig=a2-rcf-two-paths width=0.9}
$\chi_A$ parçalanan bir $A$ matrisinden onun Jordan biçimine giden iki yol. Bölüm 6'nın yolu (solda) genelleştirilmiş özuzaylardan ve $(A - \lambda I)^k$ ranklarından geçer. Bu bölümün yolu (sağda) $xI - A$'nın Smith biçiminden, değişmez çarpanlardan ve elemanter bölenlerden geçer.
:::

::: example ex:rcf-elementary-jordan (Değişmez çarpanlardan Jordan biçimine)
$A$'nın değişmez çarpanları $x - 1$, $(x - 1)(x + 2)$ ve $(x - 1)^2 (x + 2)^2$ olsun. Elemanter bölenleri $x - 1$, $x - 1$, $(x - 1)^2$, $x + 2$ ve $(x + 2)^2$'dir. Dolayısıyla şu benzerlik vardır:
$$ A \sim J_1(1) \oplus J_1(1) \oplus J_2(1) \oplus J_1(-2) \oplus J_2(-2). $$
$\mathbb{Q}$ üzerinde rasyonel kanonik biçim, boyutları $1$, $2$ ve $4$ olan $C(x - 1)$, $C(x^2 + x - 2)$ ve $C\big((x - 1)^2 (x + 2)^2\big)$ olmak üzere üç bloğa sahiptir.
:::

::: pitfall pit:rcf-elementary-field (Elemanter bölenler cisme bağlıdır)
Değişmez çarpanlar cisme bağlı değildir (Kısım 7.7), ama elemanter bölenler bağlıdır. $C(x^2 + 1)$ dönmesinin $\mathbb{R}$ üzerinde tek elemanter böleni $x^2 + 1$'dir, $\mathbb{C}$ üzerinde ise iki elemanter böleni vardır: $x - i$ ve $x + i$.
:::

::: check chk:rcf-elementary-divisors
$\mathbb{Q}$ üzerinde bir matrisin elemanter bölenleri $x$, $x^2$, $x^2$, $x - 1$ ve $x^2 - 2$'dir. Değişmez çarpanlarını ve boyutunu bulun. $\mathbb{R}$ üzerinde Jordan biçimi nedir?
:::
