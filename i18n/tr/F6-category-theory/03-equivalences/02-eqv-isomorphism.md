---
title: Kategorilerin izomorfizmaları
source: content/F6-category-theory/03-equivalences/02-eqv-isomorphism.md
source_hash: "c239db2b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önce katı aynılık kavramı gelir. Bu, Bölüm 1'deki izomorfizma kavramının $\mathsf{Cat}$ içinde uygulanmasıdır.

## Tanım

::: definition def:eqv-isomorphism (Kategorilerin izomorfizması)
Bir $F \colon \mathcal{C} \to \mathcal{D}$ funktörü için $G \circ F = 1_{\mathcal{C}}$ ve $F \circ G = 1_{\mathcal{D}}$ olacak şekilde bir $G \colon \mathcal{D} \to \mathcal{C}$ funktörü varsa, $F$ funktörüne **kategorilerin izomorfizması** (isomorphism of categories) denir. O zaman $\mathcal{C}$ ve $\mathcal{D}$ izomorftur ve $\mathcal{C} \cong \mathcal{D}$ yazarız.
:::

::: lean def:eqv-isomorphism
:::

Tanım, $\mathsf{Cat}$ yalnızca küçük kategorileri içerse de, $\mathsf{Ab}$ gibi büyük kategoriler için de anlamlıdır. Eşitlikler funktörlerin eşitlikleridir: her nesne için $G(F(X)) = X$ ve her morfizma için $G(F(f)) = f$.

::: proposition prop:eqv-iso-bijective (İzomorfizmalar birebir örtendir)
Bir $F \colon \mathcal{C} \to \mathcal{D}$ funktörü ancak ve ancak nesneler üzerinde birebir örten ve tam sadık ise kategorilerin izomorfizmasıdır.
:::

::: proof
$G$ bir ters ise $G$, $F$'nin nesneler üzerindeki ters dönüşümüdür ve $f \mapsto F(f)$ dönüşümünün her hom-kümesi üzerinde tersi $g \mapsto G(g)$'dir. Tersine, $F$ nesneler üzerinde birebir örten ve tam sadık olsun. $G$, nesneler üzerindeki ters dönüşüm olsun. $\mathcal{D}$ içindeki $g \colon Y \to Y'$ için $G(g)$, $F(f) = g$ olan tek $f \colon G(Y) \to G(Y')$ morfizması olsun. O zaman $F(G(g' \circ g)) = g' \circ g = F(G(g') \circ G(g))$ olur ve $F$ sadık olduğundan $G(g' \circ g) = G(g') \circ G(g)$ bulunur. Aynı biçimde $G(1_Y) = 1_{G(Y)}$ olur. Böylece $G$ bir funktördür ve her iki bileşke de yapı gereğince birim funktördür.
:::

::: lean prop:eqv-iso-bijective
:::

## Örnekler

::: proposition prop:eqv-ab-zmod (Değişmeli gruplar Z-modüllerdir)
$\mathsf{Ab}$ ve $\mathsf{Mod}_{\mathbb{Z}}$ kategorileri izomorftur.
:::

::: proof
Bir $A$ değişmeli grubu, tek bir skaler çarpma ile bir $\mathbb{Z}$-modüldür: $n > 0$ için $n a = a + \dots + a$ ($n$ terim), $0 a = 0$ ve $(-n) a = -(n a)$. Gerçekten, modül aksiyomları $1 a = a$ ve $(m + n) a = m a + n a$ eşitliklerini zorunlu kılar ve bunlar tümevarımla her $n$ için $n a$'yı belirler. Tersine, bu çarpma aksiyomları sağlar; örneğin $n(a + b) = n a + n b$ eşitliği $A$ değişmeli olduğu için geçerlidir. Demek ki $A$'yı bu modüle gönderen kural, değişmeli gruplardan $\mathbb{Z}$-modüllere birebir örten bir fonksiyondur ve tersi unutkan dönüşümdür. Bir grup homomorfizması $f$, $n$ üzerinden tümevarımla $f(n a) = n f(a)$ eşitliğini sağlar, dolayısıyla $\mathbb{Z}$-doğrusaldır. Bir $\mathbb{Z}$-doğrusal dönüşüm de bir homomorfizmadır. Böylece hom-kümeleri eşittir ve @prop:eqv-iso-bijective uygulanır.
:::

::: lean prop:eqv-ab-zmod
:::

::: example ex:eqv-isomorphisms (Kategorilerin başka izomorfizmaları)
1. *Etkiler.* Bir $G$ grubu için $[\mathsf{B}G, \mathsf{Set}]$ funktör kategorisi, $G$-kümeleri ve eşdeğişken dönüşümlerin kategorisine izomorftur. Bir funktör bir etkidir (@prop:fnt-actions) ve bir doğal dönüşüm bir eşdeğişken dönüşümdür (@ex:fnt-functor-categories). Her iki geçiş de birebir örtendir ve bileşkeleri korur.
2. *Sıralamalar.* $P$ ve $Q$ kısmi sıralı kümeler olsun. Kategorileri arasındaki bir funktör, monoton bir dönüşümdür. Bu funktör, ancak ve ancak bir sıra izomorfizması, yani $x \le y \iff f(x) \le f(y)$ olan birebir örten bir $f$ ise kategorilerin izomorfizmasıdır. $\iff$ koşulu tam sadıklıktır: bir $f(x) \to f(y)$ morfizması yalnızca bir $x \to y$ morfizması varsa vardır.
3. *Karşıtlar.* Her kategori için $(\mathcal{C}^{\mathrm{op}})^{\mathrm{op}} = \mathcal{C}$ olur: okları iki kez çevirmek aynı nesneleri, morfizmaları, kaynakları, hedefleri ve bileşkeleri verir. Burada izomorfizma birim funktördür.
4. *Ayrık uzaylar.* $\mathsf{Top}$ içinde ayrık uzayların tam alt kategorisi $\mathsf{Set}$ ile izomorftur. Bir kümenin tek bir ayrık topolojisi vardır ve ayrık uzaylar arasındaki her dönüşüm süreklidir.
:::

## Bir izomorfizmanın yapamadığı şey

Kategorilerin izomorfizması, nesneler üzerinde birebir örtendir. Yani nesneleri sayar ve izomorf nesnelerin her sınıfındaki nesneleri de sayar. $X \ne X'$ olan iki izomorf nesne, $F(X) \ne F(X')$ olan iki izomorf nesneye gider.

::: proposition prop:eqv-mat-not-iso (Matrisler ve uzaylar izomorf değildir) {lean="none: this library has only the first two steps of the proof, not the claim that the two categories are not isomorphic"}
$\mathrm{Mat}_K$ ve $\mathsf{FinVect}_K$ kategorileri izomorf değildir.
:::

::: proof
$\mathrm{Mat}_K$ içinde iki izomorf nesne eşittir, çünkü tersinir bir matris karedir. $\mathsf{FinVect}_K$ içinde $K$ ve $K^2$'nin alt kümesi $\{(x, x) : x \in K\}$ uzayları farklı ve izomorftur. Bir $F \colon \mathsf{FinVect}_K \to \mathrm{Mat}_K$ kategorilerin izomorfizması olsaydı, bunları $\mathrm{Mat}_K$'nin @prop:fnt-preserves-iso gereğince izomorf olan iki farklı nesnesine gönderirdi. Bu imkânsızdır.
:::

Aynı sav, $\mathsf{FinSet}$'in $\{0, \dots, n - 1\}$ kümelerinin oluşturduğu tam alt kategorisine izomorf olmadığını da gösterir. Her iki durumda da fark, kopya sayısından kaynaklanır: bir kategori bir nesnenin birçok izomorf kopyasını tutar, öbürü tek bir kopyasını tutar. Sonraki kısım, bu farkı yok sayan bir aynılık kavramı verir.

::: check chk:eqv-isomorphism
1. Bir kategorinin birim funktörü kategorilerin izomorfizması mıdır? Kategorilerin iki izomorfizmasının bileşkesi de bir izomorfizma mıdır?
2. $P$, $0 < 1$ olan $\{0, 1\}$ kısmi sıralı kümesi, $Q$ ise $1 < 0$ olan $\{0, 1\}$ kısmi sıralı kümesi olsun. Kategorileri izomorf mudur?
3. $\mathsf{Ab}$'nin $\mathsf{Grp}$ içine içerme funktörü tam sadık olduğu hâlde neden kategorilerin izomorfizması değildir?
:::
