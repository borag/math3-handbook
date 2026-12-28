---
title: Örgüler
source: content/F14-monoidal-categories/05-braided-categories/02-brcr-braidings.md
source_hash: "84393be5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Örgü, @def:mcc-braided içindeki iki altıgeni sağlayan bir $\sigma_{A, B} \colon A \otimes B \to B \otimes A$ doğal izomorfizmasıdır. Altıgenler ne kadar serbestlik bırakır?

## Resim olarak altıgenler

@sec:mlch-coherence kısmındaki uzlaşım gereğince $\alpha$, $\lambda$ ve $\rho$'yu yazmayız. O zaman altıgenler şunlardır:
$$ \sigma_{A, B \otimes C} = (1_B \otimes \sigma_{A, C}) \circ (\sigma_{A, B} \otimes 1_C) , \qquad \sigma_{A \otimes B, C} = (\sigma_{A, C} \otimes 1_B) \circ (1_A \otimes \sigma_{B, C}) . $$ {#eq:brcr-hexagons}
Birincisi, $B \otimes C$'nin üzerinden geçmenin, önce $B$'nin sonra $C$'nin üzerinden geçmekle aynı olduğunu söyler. Bir resimde $B \otimes C$'yi yan yana iki ip olarak çizeriz; @fig:brcr-hexagon bu eşitliği gösterir. Doğallık, bir ip üzerindeki bir kutunun, hem öndeki ip hem arkadaki ip için, bir çaprazlamanın içinden kaydığını söyler:
$$ \sigma_{A', B'} \circ (f \otimes g) = (g \otimes f) \circ \sigma_{A, B} \qquad (f \colon A \to A', \ g \colon B \to B') . $$ {#eq:brcr-natural}

::: figure fig:brcr-hexagon {fig=f14-brcr-hexagon width=0.9}
İki resim arasındaki bir eşitlik olarak birinci altıgen. Solda: $A$ ipi $B \otimes C$ nesnesinin üzerinden tek adımda geçer. Sağda: önce $B$'nin, sonra $C$'nin üzerinden geçer.
:::

Örneğin $u$, $v$, $w$ vektörlerinin derecesi 1 olsun ve işaret kuralını alın. $v \otimes w$ vektörünün derecesi $1 + 1 = 0$'dır, dolayısıyla $u$ onun ötesine işaretsiz geçer. İki adımda $(-1)(-1) = 1$ elde ederiz. Her iki taraf aynıdır.

## Üç kural

Bir örgü birim nesneyle ne yapar?

::: proposition prop:brcr-unit (Birim nesnenin üzerinden geçmek)
Bir örgülü monoidal kategoride her $A$ nesnesi için $\lambda_A \circ \sigma_{A, I} = \rho_A$ ve $\rho_A \circ \sigma_{I, A} = \lambda_A$ olur.
:::

::: proof
$s = \lambda_A \circ \sigma_{A, I} \circ \rho_A^{-1} \colon A \to A$ olsun. Birimleri yazmama uzlaşımıyla $s$, $\sigma_{A, I}$'dır. Birinci altıgeni $A$, $I$, $I$ için alın. $\lambda_I \colon I \otimes I \to I$ için doğallık gereğince $\sigma_{A, I \otimes I}$ dönüşümü de $s$'dir. Sağ tarafta $\sigma_{A, I} \otimes 1_I$, $\rho$'nun doğallığı gereğince $s$'dir; $1_I \otimes \sigma_{A, I}$ da $\lambda$'nın doğallığı gereğince $s$'dir. Demek ki $s = s \circ s$. $s$ bir izomorfizma olduğundan $s = 1_A$ olur. $I$, $I$, $A$ için ikinci altıgen öbür eşitliği verir.
:::

Sonraki kural, üç kişinin sorusuna her örgülü kategoride cevap verir.

::: theorem thm:brcr-yang-baxter (Yang-Baxter denklemi)
Bir örgülü monoidal kategorinin bütün $A$, $B$, $C$ nesneleri için, $A \otimes B \otimes C \to C \otimes B \otimes A$ morfizmaları olarak,
$$ (\sigma_{B, C} \otimes 1_A) \circ (1_B \otimes \sigma_{A, C}) \circ (\sigma_{A, B} \otimes 1_C) = (1_C \otimes \sigma_{A, B}) \circ (\sigma_{A, C} \otimes 1_B) \circ (1_A \otimes \sigma_{B, C}) $$ {#eq:brcr-yang-baxter}
eşitliği geçerlidir.
:::

::: proof
$A$, $B$, $C$ için birinci altıgen gereğince soldaki ilk iki adım $\sigma_{A, B \otimes C}$'dir. Demek ki sol taraf şudur:
$$ (\sigma_{B, C} \otimes 1_A) \circ \sigma_{A, B \otimes C} = \sigma_{A, C \otimes B} \circ (1_A \otimes \sigma_{B, C}) , $$
Burada $f = 1_A$ ve $g = \sigma_{B, C}$ için @eq:brcr-natural doğallığını kullandık. $A$, $C$, $B$ için birinci altıgen, $\sigma_{A, C \otimes B}$'yi $(1_C \otimes \sigma_{A, B}) \circ (\sigma_{A, C} \otimes 1_B)$'ye dönüştürür. Bu, sağ taraftır.
:::

::: figure fig:brcr-yang-baxter {fig=f14-brcr-yang-baxter width=0.8}
Yang-Baxter denklemi. Solda: $A$ önce $B$'nin, sonra $C$'nin üzerinden geçer; en sonda $B$, $C$'nin üzerinden geçer. Sağda: önce $B$, $C$'nin üzerinden geçer. Her iki resimde de $A$ önde, $B$ ortada, $C$ arkadadır. İspat, $B$ ile $C$'nin çaprazlamasını $A$'nın ipinin arkası boyunca kaydırır.
:::

@eq:brcr-yang-baxter eşitliğine **Yang-Baxter denklemi** (Yang-Baxter equation) deriz. Bir tek $V$ nesnesi ve $c = \sigma_{V, V}$ için $c_1 c_2 c_1 = c_2 c_1 c_2$ biçimini alır; burada $c_1 = c \otimes 1$ ve $c_2 = 1 \otimes c$'dir. Bu, bir matris için bir denklemdir ve çözümleri bir kategori olmadan da aranabilir (@exr:brcr-weighted-flip).

Üçüncü kural skalerler hakkındadır. @prop:mnct-two-actions gereğince, $A$'nın solundaki bir skaler ile sağındaki aynı skaler farklı biçimde etki edebilir.

::: proposition prop:brcr-scalars (Skalerler ipin öbür yanına geçer)
$\mathcal{C}$ bir örgülü monoidal kategori, $s \in \operatorname{End}(I)$ ve $f \colon A \to B$ olsun. O zaman $s \cdot f = f \cdot s$ olur.
:::

::: proof
@eq:mnct-actions gereğince $s \cdot f = f \circ (s \cdot 1_A)$ ve $f \cdot s = f \circ (1_A \cdot s)$ olur. Bu yüzden $f = 1_A$ alırız. Birimler yazılmadığında bunlar $s \otimes 1_A$ ve $1_A \otimes s$'dir. Doğallık $\sigma_{A, I} \circ (1_A \otimes s) = (s \otimes 1_A) \circ \sigma_{A, I}$ verir ve $\sigma_{A, I}$, @prop:brcr-unit gereğince bir birim morfizmadır.
:::

Demek ki $(\mathbb{C}, \mathbb{C})$-çift modüller kategorisinin örgüsü yoktur. @prop:mnct-two-actions içindeki $\overline{\mathbb{C}}$ çift modülü buna engeldir.

## Örgüyü koruyan funktörler

::: definition def:brcr-braided-functor (Örgülü monoidal funktör)
$\mathcal{C}$ ve $\mathcal{D}$ örgülü monoidal kategoriler olsun. Bir **örgülü monoidal funktör** (braided monoidal functor), bütün $A$ ve $B$ nesneleri için aşağıdaki eşitliği sağlayan bir $(F, \varphi, \varphi_0) \colon \mathcal{C} \to \mathcal{D}$ güçlü monoidal funktörüdür:
$$ F(\sigma_{A, B}) \circ \varphi_{A, B} = \varphi_{B, A} \circ \sigma_{F(A), F(B)} . $$ {#eq:brcr-braided-functor}
$F$ bir denklik ise buna *örgülü denklik* denir.
:::

Bu, bir eşitlik daha demektir, yeni bir veri değildir. Sağlanmayabilir: $\mathsf{Vect}_K(\mathbb{Z}/2)$ üzerinde $\varphi = 1$ ile birim funktör monoidaldir, ama $K$'nin karakteristiği 2 değilse takastan işaret kuralına giden örgülü bir funktör değildir.

## Dereceli uzaylar üzerindeki bütün örgüler

$G$, çarpım olarak yazılan bir grup olsun. Alışılmış birleştiriciyle $\mathsf{Vect}_K(G)$ üzerinde takas, ancak $V_a \otimes W_b$ ile $W_b \otimes V_a$'nın derecesi aynıysa, yani ancak $ab = ba$ ise bir morfizmadır. Takasın önüne hangi çarpanları koyabiliriz?

Değişmeli bir $G$ grubunun, değerleri $K^\times$ içinde olan bir **bikarakter**i (bicharacter), şu eşitlikleri sağlayan bir $\chi \colon G \times G \to K^\times$ dönüşümüdür:
$$ \chi(ab, c) = \chi(a, c) \, \chi(b, c) , \qquad \chi(a, bc) = \chi(a, b) \, \chi(a, c) . $$ {#eq:brcr-bicharacter}

::: proposition prop:brcr-bicharacters (Örgüler bikarakterlerdir)
$G$ bir grup, $K$ bir cisim olsun ve $\mathsf{Vect}_K(G)$ alışılmış birleştiriciyle alınsın.

1. $\mathsf{Vect}_K(G)$'nin bir örgüsü varsa $G$ değişmelidir.
2. $G$ değişmeli ise her $\chi$ bikarakteri şu eşitlikle bir örgü verir:
$$ \sigma(v \otimes w) = \chi(a, b) \, w \otimes v \qquad (v \in V_a, \ w \in W_b) , $$ {#eq:brcr-chi}
ve her örgü tam olarak bir bikarakterden gelir.
3. $\chi$'nin örgüsü ancak ve ancak bütün $a, b \in G$ için $\chi(a, b) \, \chi(b, a) = 1$ ise bir simetridir.
:::

::: proof
1. Bir örgü, $K_a \otimes K_b \cong K_{ab}$'den $K_b \otimes K_a \cong K_{ba}$'ya bir izomorfizma verir. Sıfırdan farklı bir morfizma dereceyi korur, dolayısıyla $ab = ba$ olur.

2. $\sigma$ bir örgü olsun. $K_a \otimes K_b$ ve $K_b \otimes K_a$ uzaylarının boyutu 1'dir. Demek ki bunlar üzerinde, bir $\chi(a, b) \neq 0$ sayısıyla, $\sigma(1 \otimes 1) = \chi(a, b) \, 1 \otimes 1$ olur. $v \in V_a$ ve $w \in W_b$ için $1 \mapsto v$ ile verilen $K_a \to V$ ve $1 \mapsto w$ ile verilen $K_b \to W$ dönüşümleri morfizmadır. Bu iki dönüşüm için doğallık gereğince @eq:brcr-chi eşitliğini elde ederiz. Böyle $v \otimes w$ vektörleri $V \otimes W$'yi gerer. Demek ki $\chi(a, b)$ sayıları $\sigma$'yı belirler.

Tersine, $G$ değişmeli olsun ve herhangi bir $\chi \colon G \times G \to K^\times$ dönüşümü alın. O zaman @eq:brcr-chi, dereceyi koruyan bir izomorfizma tanımlar. Morfizmalar dereceleri koruduğundan bu izomorfizma doğaldır. @eq:brcr-hexagons altıgenlerini, dereceleri $a$, $b$, $c$ olan $u \otimes v \otimes w$ üzerinde karşılaştırırız. Birincisinde $\sigma_{A, B \otimes C}$, $\chi(a, bc)$ çarpanını verir, çünkü $v \otimes w$'nin derecesi $bc$'dir. İki adım $\chi(a, b) \, \chi(a, c)$ verir. İkinci altıgende çarpanlar $\chi(ab, c)$ ve $\chi(b, c) \, \chi(a, c)$'dir. Demek ki iki altıgen ancak ve ancak $\chi$ bir bikarakter ise geçerlidir.

3. $\sigma \circ \sigma$ bileşkesi $v \otimes w$'yi $\chi(a, b) \, \chi(b, a)$ ile çarpar.
:::

::: example ex:brcr-z3 (Üç elemanlı grup için üç örgü)
$G = \mathbb{Z}/3$, toplamayla yazılmış olarak, ve $K = \mathbb{C}$ olsun. @eq:brcr-bicharacter gereğince bir bikarakter $\chi(a, b) = \chi(1, 1)^{ab}$ ve $\chi(1, 1)^3 = \chi(1, 3) = \chi(1, 0) = 1$ eşitliklerini sağlar. Demek ki $\zeta = e^{2 \pi i / 3}$ ve $k \in \{0, 1, 2\}$ olmak üzere $\chi(a, b) = \zeta^{k a b}$ olur. $k = 0$ için takası elde ederiz. $k = 1$ ve $k = 2$ için $\chi(1, 1)^2 = \zeta^{2k} \neq 1$ olur. Bu iki örgü simetri değildir. $\mathbb{R}$ üzerinde yalnızca takas vardır, çünkü birim küpköklerden yalnızca 1 gerçektir.
:::

Birleştiricide bir koçevrim varsa ne olur? $\mathbb{Z}/2$ üzerinde $\omega(1, 1, 1) = -1$ alın.

::: proposition prop:brcr-semion (Bir köke ihtiyaç duyan bir örgü)
$\omega$, $\mathbb{Z}/2$'nin, @prop:mnct-z2 içindeki, $\omega(1, 1, 1) = -1$ olan normalleştirilmiş 3-koçevrimi olsun. $\mathsf{Vect}_K(\mathbb{Z}/2, \omega)$ kategorisinin ancak ve ancak $i^2 = -1$ olan bir $i \in K$ varsa bir örgüsü vardır. Böyle her $i$ için tam olarak bir örgü vardır: derecesi 1 olan $v$ ve $w$ için $\sigma(v \otimes w) = i \, w \otimes v$, ikisinden birinin derecesi 0 ise $\sigma(v \otimes w) = w \otimes v$.
:::

::: proof
Önceki ispattaki gibi, bir $\sigma$ doğal izomorfizması dört $\theta(a, b) \in K^\times$ sayısıyla $\sigma(v \otimes w) = \theta(a, b) \, w \otimes v$ biçimindedir. Şimdi birleştiriciler altıgenlerin parçasıdır, bu yüzden @def:mcc-braided içindeki tam biçimi kullanırız. $a$, $b$, $c$ dereceleri için birinci altıgen şudur:
$$ \omega(b, c, a) \; \theta(a, b + c) \; \omega(a, b, c) = \theta(a, c) \; \omega(b, a, c) \; \theta(a, b) . $$
$\omega$'nın üç değerinin üçü de $(-1)^{abc}$'dir, dolayısıyla bu şunu söyler:
$$ (-1)^{abc} \, \theta(a, b + c) = \theta(a, b) \, \theta(a, c) . $$ {#eq:brcr-semion}
Aynı şekilde ikinci altıgen $(-1)^{abc} \, \theta(a + b, c) = \theta(a, c) \, \theta(b, c)$ olduğunu söyler.

$\sigma$ bir örgü olsun. Birim dönüşümleri alışılmış olanlardır, dolayısıyla @prop:brcr-unit, $\theta(a, 0) = \theta(0, a) = 1$ verir. $a = b = c = 1$ için @eq:brcr-semion eşitliği $-\theta(1, 0) = \theta(1, 1)^2$ biçimini alır. Demek ki $\theta(1, 1)^2 = -1$ olur.

Tersine, $i^2 = -1$ olmak üzere $\theta(1, 1) = i$ ve öbür üç değer 1 olsun. $a = b = c = 1$ için her iki eşitlik de $-1 = i^2$ der. Derecelerden biri 0 ise işaret 1'dir. $a = 0$ ise @eq:brcr-semion içindeki bütün değerler 1'dir. $b = 0$ ya da $c = 0$ ise sağdaki çarpanlardan biri 1'dir, öbürü ise sol taraftır. İkinci eşitlik benzerdir.
:::

Demek ki $\mathbb{Q}$ ya da $\mathbb{R}$ üzerinde örgü yoktur. $\mathbb{C}$ üzerinde iki örgü vardır ve hiçbiri simetri değildir, çünkü $\sigma \circ \sigma$, derecesi $(1, 1)$ olan vektörleri $-1$ ile çarpar. Demek ki bir örgü bir seçimdir ve hiç örgü olmayabilir.

::: check chk:brcr-braidings
1. $\sigma_{I, I}$ nedir?
2. Alışılmış birleştiriciyle $\mathsf{Vect}_{\mathbb{C}}(\mathbb{Z}/2)$'nin kaç örgüsü vardır? Hangileri simetridir?
3. $\mathsf{Vect}_K(S_3)$'ün örgüsü olmadığını gösterin.
:::
