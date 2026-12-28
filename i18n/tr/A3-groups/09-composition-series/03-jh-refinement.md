---
title: İnceltmeler
source: content/A3-groups/09-composition-series/03-jh-refinement.md
source_hash: "616a86ea"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:jh-jordan-holder teoreminin ispatı $|G|$ üzerinde tümevarım kullanır, bu yüzden sonlu bir grup ister. Otto Schreier, yalnızca bileşim serilerini değil, herhangi iki alt normal seriyi karşılaştıran ve her grupta çalışan bir ispat buldu. Bu ispat, iki seriye de, çarpanları aynı olana kadar daha fazla terim koyar.

::: definition def:jh-refinement (İnceltme)
Bir alt normal serinin bir **inceltme**si (refinement), ilk serinin bütün terimlerini aynı sırayla içeren ve bu terimlerin arasında belki başka terimler de bulunan bir alt normal seridir.
:::

::: lean def:jh-refinement
:::

$\mathbb{Z}/12 \supseteq \langle 2 \rangle \supseteq \langle 4 \rangle \supseteq \{0\}$ serisi, $\mathbb{Z}/12 \supseteq \langle 4 \rangle \supseteq \{0\}$ serisinin bir inceltmesidir. Bir inceltme bir terimi yineleyebilir ve o zaman aşikâr bir çarpanı olur. Her seri kendisinin bir inceltmesidir.

## Zassenhaus lemması

İki seriyi karşılaştırmanın aracı, dört alt grupla ilgili bir lemmadır. $N$ normal olmak üzere bir grubun $H$ ve $N$ alt grupları için $HN = \{hn : h \in H, n \in N\}$ bir alt gruptur (@thm:hom-second-isomorphism). Lemmada $A^*$, $A$ içinde normaldir ve $A \cap B$ ile $A \cap B^*$, $A$'nın alt gruplarıdır. Böylece $A^*(A \cap B)$ ve $A^*(A \cap B^*)$, $A$'nın alt gruplarıdır. Aynı şekilde $B^*(A \cap B)$ ve $B^*(A^* \cap B)$, $B$'nin alt gruplarıdır.

::: lemma lem:jh-zassenhaus (Zassenhaus lemması)
$A$ ve $B$, bir $G$ grubunun alt grupları olsun. $A^*$, $A$'nın bir normal alt grubu, $B^*$ da $B$'nin bir normal alt grubu olsun. O zaman $A^*(A \cap B^*)$, $A^*(A \cap B)$ içinde normaldir, $B^*(A^* \cap B)$, $B^*(A \cap B)$ içinde normaldir ve
$$ \frac{A^*(A \cap B)}{A^*(A \cap B^*)} \cong \frac{B^*(A \cap B)}{B^*(A^* \cap B)} . $$
:::

::: proof
$C = A \cap B$ ve $D = (A^* \cap B)(A \cap B^*)$ alalım. $c \in C$ ve $x \in A \cap B^*$ için $c x c^{-1} \in A$ olur. $B^*$, $B$ içinde normal olduğundan $c x c^{-1} \in B^*$ olur. Yani $A \cap B^*$, $C$ içinde normaldir. Aynı şekilde $A^* \cap B$ da $C$ içinde normaldir. Bu yüzden $D$, $C$'nin bir alt grubudur ve iki normal alt grubun çarpımı olarak $C$ içinde normaldir.

$f : A^* C \to C/D$ fonksiyonunu, $a \in A^*$ ve $c \in C$ için $f(ac) = cD$ ile tanımlayın. $ac = a'c'$ ise $a'^{-1} a = c' c^{-1}$ elemanı $A^* \cap C = A^* \cap B$ içindedir ve bu küme $D$'nin bir parçasıdır. Böylece $c'D = cD$ olur ve $f$ iyi tanımlıdır. İki $ac$ ve $a'c'$ elemanı için şu eşitlik vardır:
$$ (ac)(a'c') = \bigl(a \cdot c a' c^{-1}\bigr) \cdot c c' , $$
Burada $c \in A$ ve $A^*$, $A$ içinde normal olduğundan $c a' c^{-1} \in A^*$ olur. Bu yüzden $f((ac)(a'c')) = cc'D = f(ac) f(a'c')$ olur ve $f$, $C/D$ üzerine örten bir homomorfizmadır.

$f$'nin çekirdeği, $c \in D$ olan $ac$ elemanlarının kümesidir. Böyle bir $c$'yi $u \in A^* \cap B$ ve $v \in A \cap B^*$ ile $c = uv$ diye yazın. O zaman $ac = (au)v$ elemanı $A^*(A \cap B^*)$ içindedir. Tersine, $a \in A^*$ ve $v \in A \cap B^*$ olan bir $av$ elemanı için, $v \in D$ olduğundan $f(av) = vD = D$ olur. Yani çekirdek $A^*(A \cap B^*)$'dır, dolayısıyla bu küme $A^*C$ içinde normaldir ve birinci izomorfizma teoremi (@thm:hom-first-isomorphism) şunu verir:
$$ A^*(A \cap B) / A^*(A \cap B^*) \cong (A \cap B)/D . $$
$A$ ile $B$'nin, $A^*$ ile $B^*$'nin yerlerini değiştirdiğimizde $D$ değişmez. Bu yüzden aynı akıl yürütme $B^*(A \cap B)/B^*(A^* \cap B) \cong (A \cap B)/D$ sonucunu verir ve iki bölüm grubu izomorftur.
:::

@fig:jh-butterfly içindeki resim lemmaya öbür adını, yani kelebek lemması adını verir. İspat, iki kanadın $(A \cap B)/D$ gövdesine izomorf olduğunu gösterir.

::: figure fig:jh-butterfly {fig=a3-jh-butterfly width=0.75}
Zassenhaus lemmasındaki alt gruplar. Her biri yanındaki daha büyük alt gruplara bir çizgiyle bağlanmıştır ve $D = (A^* \cap B)(A \cap B^*)$'dır. Üç kalın çizgi kelebeğin sol kanadı, gövdesi ve sağ kanadıdır. Bunlara karşılık gelen üç bölüm grubu birbirine izomorftur.
:::

## Schreier teoremi

::: theorem thm:jh-schreier (Schreier inceltme teoremi)
Bir grubun herhangi iki alt normal serisinin denk inceltmeleri vardır.
:::

::: proof
$G = H_0 \supseteq \dots \supseteq H_m = \{e\}$ ve $G = K_0 \supseteq \dots \supseteq K_n = \{e\}$ alt normal seriler olsun. $0 \leq i < m$ ve $0 \leq j \leq n$ için ve $0 \leq j < n$ ve $0 \leq i \leq m$ için şunları alalım:
$$ H_{i,j} = H_{i+1} (H_i \cap K_j), \qquad K_{j,i} = K_{j+1} (K_j \cap H_i) . $$
O zaman $H_{i,0} = H_{i+1} H_i = H_i$ ve $H_{i,n} = H_{i+1}$ olur ve $H_{i,j}$ terimleri $j$ büyüdükçe küçülür. @lem:jh-zassenhaus lemmasını $A = H_i$, $A^* = H_{i+1}$, $B = K_j$ ve $B^* = K_{j+1}$ ile uygulayın. Bu lemma şunları söyler: $H_{i,j+1}$, $H_{i,j}$ içinde normaldir, $K_{j,i+1}$, $K_{j,i}$ içinde normaldir ve
$$ H_{i,j} / H_{i,j+1} \cong K_{j,i} / K_{j,i+1} . $$ {#eq:jh-schreier-match}
Böylece
$$ G = H_{0,0} \supseteq H_{0,1} \supseteq \dots \supseteq H_{0,n} = H_{1,0} \supseteq H_{1,1} \supseteq \dots \supseteq H_{m-1,n} = \{e\} $$
zinciri, ilk serinin $mn$ uzunluğunda bir inceltmesidir. Aynı şekilde $K_{j,i}$ terimleri, ikinci serinin $nm$ uzunluğunda bir inceltmesini verir. @eq:jh-schreier-match gereğince, ilk inceltmenin $(i, j)$ yerindeki çarpanı, ikincinin $(j, i)$ yerindeki çarpanına izomorftur. Yani iki inceltme denktir.
:::

::: example ex:jh-schreier-z60 ($\mathbb{Z}/60$'ın iki serisi)
@fig:jh-refinement-grid içindeki, mertebeleri $60, 10, 1$ ve $60, 15, 3, 1$ olan serileri alın. $\mathbb{Z}/60$ içinde mertebeleri $a$ ve $b$ olan alt grupların toplamının mertebesi $\operatorname{lcm}(a, b)$, kesişiminin mertebesi $\gcd(a, b)$'dir. $H_{i,j}$ terimlerinin mertebelerini satır satır okuyunca ilk serinin şu inceltmesi elde edilir:
$$ 60, \ 30, \ 30, \ 10, \ 5, \ 1, \ 1 $$
Bu inceltmenin çarpanları $\mathbb{Z}/2, \{0\}, \mathbb{Z}/3, \mathbb{Z}/2, \mathbb{Z}/5, \{0\}$'dir. $K_{j,i}$ terimlerinin mertebeleri $60, 30, 15, 15, 3, 1, 1$'dir ve çarpanları $\mathbb{Z}/2, \mathbb{Z}/2, \{0\}, \mathbb{Z}/5, \mathbb{Z}/3, \{0\}$'dir. Bunlar aynı altı çarpandır ve ızgarada hücre hücre eşleşir.
:::

::: figure fig:jh-refinement-grid {fig=a3-jh-refinement-grid width=0.9}
$\mathbb{Z}/60 \supseteq \langle 6 \rangle \supseteq \{0\}$ ve $\mathbb{Z}/60 \supseteq \langle 4 \rangle \supseteq \langle 20 \rangle \supseteq \{0\}$ serileri için Schreier yapısı. Satırlar ilk serinin adımları, sütunlar ikinci serinin adımlarıdır. $i$ satırı ile $j$ sütunundaki hücre, $K_{j,i}/K_{j,i+1}$'e izomorf olan $H_{i,j}/H_{i,j+1}$ çarpanını gösterir. Soluk hücreler aşikâr çarpanlardır.
:::

## Her grup için Jordan-Hölder

::: corollary cor:jh-any-group (Herhangi bir grup için Jordan-Hölder)
Bir $G$ grubunun bir bileşim serisi varsa, $G$'nin herhangi iki bileşim serisi denktir.
:::

::: proof
$G_i$, bir bileşim serisinin terimleri olsun ve onun bir inceltmesini alın. İnceltmede $G_i$'den hemen sonra gelen $M$ terimi, $G_i$ içinde normaldir ve $G_{i+1}$'i içerir. @lem:jh-maximal-simple gereğince bu terim $G_i$ ya da $G_{i+1}$'dir. İnceltme boyunca ilerlediğimizde her yeni terimin bir $G_i$'ye eşit olduğunu görürüz. Yani inceltmenin aşikâr olmayan çarpanları bileşim serisinin çarpanlarıdır, diğerleri aşikârdır. @thm:jh-schreier gereğince $G$'nin iki bileşim serisinin denk inceltmeleri vardır. Bu eşleşmede aşikâr bir çarpan aşikâr bir çarpana gider. Her iki yandaki aşikâr çarpanları atın. Kalanlar, iki bileşim serisinin çarpanlarıyla eşleşir.
:::

Bazı grupların hiç bileşim serisi yoktur.

::: proposition prop:jh-z-no-series (Tam sayılar)
$\mathbb{Z}$ grubunun bileşim serisi yoktur.
:::

::: proof
$\mathbb{Z} = G_0 \supseteq \dots \supseteq G_n = \{0\}$ bir bileşim serisi olsun. $\mathbb{Z} \neq \{0\}$ olduğundan $n \geq 1$ olur ve son çarpan $G_{n-1}/\{0\} \cong G_{n-1}$ basittir. @thm:cos-subgroups-of-z gereğince bir $m \geq 1$ için $G_{n-1} = m\mathbb{Z}$ olur ve $2m\mathbb{Z}$, $m\mathbb{Z}$'nin $\{0\}$ ve $m\mathbb{Z}$'den farklı bir normal alt grubudur. Yani $G_{n-1}$ basit değildir, bu bir çelişkidir.
:::

$\mathbb{Z}$ grubunun, çarpanları $\mathbb{Z}/4$ ve $4\mathbb{Z} \cong \mathbb{Z}$ olan $\mathbb{Z} \supseteq 4\mathbb{Z} \supseteq \{0\}$ gibi birçok alt normal serisi vardır. Bunun herhangi bir inceltmesi yine sonsuz bir çarpanı olan bir $m\mathbb{Z} \supseteq \{0\}$ adımıyla biter.

::: check chk:jh-refinement
1. $\mathbb{Z}/12 \supseteq \langle 4 \rangle \supseteq \{0\}$ ve $\mathbb{Z}/12 \supseteq \langle 6 \rangle \supseteq \{0\}$ için Schreier yapısını uygulayın ve çarpanları eşleştirin.
2. Toplama altında $\mathbb{Q}$ grubunun bileşim serisi olmadığını gösterin.
3. @lem:jh-zassenhaus içinde $A^* = \{e\}$, $B = G$ ve $B^* = N$ alın; burada $N$, $G$'nin bir normal alt grubudur. Lemmanın ikinci izomorfizma teoremini verdiğini gösterin.
:::
