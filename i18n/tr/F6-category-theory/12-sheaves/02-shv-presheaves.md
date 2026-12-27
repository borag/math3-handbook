---
title: "Bir uzay üzerinde ön demetler"
source: content/F6-category-theory/12-sheaves/02-shv-presheaves.md
source_hash: "0a349f9e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, bir topolojik uzay üzerindeki ön demetleri, uzayın açık kümeler kategorisi üzerindeki ön demetler olarak tanımlar. Fonksiyonların, sabitlerin, kesitlerin ve açık alt kümelerin ön demetlerini verir ve sonlu uzaylar üzerindeki ön demetleri bir programda saklar.

## Açık kümeler kategorisi

Bir uzayın açık kümeleri kapsama ile sıralanır ve bir sıralama bir kategoridir (@ex:cat-preorder-category).

::: definition def:shv-open-sets (Açık kümeler kategorisi)
$X$ bir [[topological-space|topolojik uzay]] olsun. Nesneleri $X$'in açık kümeleri olan, $U \subseteq V$ olduğunda tek bir $U \to V$ morfizması bulunan ve öbür durumlarda hiç morfizması bulunmayan $\mathsf{Open}(X)$ kategorisine **açık kümeler kategorisi** (category of open sets) denir.
:::

::: lean def:shv-open-sets
:::

Bileşke, kapsamanın geçişkenliğidir ve $U$'nun birim morfizması $U \subseteq U$'dur. Boş küme bir başlangıç nesnesi, $X$ ise bir son nesnedir. İki açık küme $U$ ve $V$'nin çarpımı $U \cap V$, koçarpımı $U \cup V$'dir, çünkü bir açık küme ancak ve ancak $U \cap V$'nin içinde ise ikisinin de içindedir ve ancak ve ancak $U \cup V$'yi içeriyorsa ikisini de içerir.

::: example ex:shv-open-sets (Üç açık kümeler kategorisi)
1. *Doğru.* $\mathsf{Open}(\mathbb{R})$ içinde $(0, 1) \to (0, 2) \to \mathbb{R}$ morfizmaları vardır ve $(0, 2)$'den $(0, 1)$'e morfizma yoktur. Her açık küme ailesinin bir koçarpımı, yani birleşimi vardır. $(-1/n, 1/n)$ aralıklarının kesişimi $\{0\}$'dır ve bu küme açık değildir. Bunların $\mathsf{Open}(\mathbb{R})$ içindeki çarpımı, hepsinin içinde bulunan en büyük açık küme olan $\varnothing$'dir.
2. *Ayrık bir uzay.* $\{p, q\}$ ayrık uzayında her alt küme açıktır, bu yüzden $\mathsf{Open}(\{p, q\})$ kuvvet kümesinin kategorisidir. $4$ nesnesi ve her $U \subseteq V$ çifti için bir tane olmak üzere $9$ morfizması vardır.
3. *Sierpiński uzayı.* Açık kümeleri $\varnothing$, $\{1\}$ ve $S$ olan $S = \{0, 1\}$ uzayının (@ex:tmap-sierpinski) kategorisi $\varnothing \to \{1\} \to S$'dir; $3$ nesnesi ve $6$ morfizması vardır.
:::

Sonlu bir uzayda her $x$ noktası en küçük bir $U_x$ açık kümesinin içindedir; bu küme, $x$'i içeren sonlu sayıda açık kümenin kesişimidir. O zaman açık kümeler, $U_x$ kümelerinin birleşimleridir. *Span uzayı*, açık kümeleri $\varnothing$, $\{a\}$, $\{b\}$, $\{a, b\}$ ve $X$ olan $X = \{a, b, c\}$ kümesidir; yani $U_a = \{a\}$, $U_b = \{b\}$ ve $U_c = X$ olur. @fig:shv-open-sets içindeki resim onu açık kümeler kategorisiyle birlikte çizer. Uzay adını, demetlerinin kümelerin spanları olduğunu gösteren @prop:shv-finite önermesinden alır.

::: figure fig:shv-open-sets {fig=f6-shv-open-sets width=0.95}
Span uzayı ve açık kümeler kategorisi. Solda: açık kümeleri $\varnothing$, $\{a\}$, $\{b\}$, $\{a, b\}$ ve $X$ olan $X = \{a, b, c\}$ kümesi. $c$'yi içeren en küçük açık küme $X$'tir. Sağda: her $U \subseteq V$ kapsaması için bir $U \to V$ oku bulunan $\mathsf{Open}(X)$ kategorisi. Resim, bileşke olmayan $5$ oku çizer. $5$ birim morfizma ve $4$ bileşkeyle birlikte $14$ morfizma vardır.
:::

## Ön demetler

::: definition def:shv-presheaf (Bir uzay üzerinde ön demet)
Bir $X$ uzayı üzerindeki bir ön demet, $\mathsf{Open}(X)$ üzerindeki bir [[presheaf|ön demet]]tir (@def:yon-presheaf), yani bir $F \colon \mathsf{Open}(X)^{\mathrm{op}} \to \mathsf{Set}$ funktörüdür. Bir $s \in F(U)$ elemanına, $F$ için $U$ üzerinde bir **ön demetin kesiti** (section of a presheaf), $F(X)$'in bir elemanına ise global kesit denir. $V \subseteq U$ açık kümeleri için $F(U) \to F(V)$ dönüşümüne **kısıtlama dönüşümü** (restriction map) denir ve $s \mapsto s|_V$ diye yazılır. Ön demetlerin bir $\varphi \colon F \to G$ morfizması bir doğal dönüşümdür. $X$ üzerindeki ön demetler $\mathsf{PSh}(X)$ kategorisini oluşturur.
:::

::: lean def:shv-presheaf
:::

$\mathsf{Open}(X)$ içinde iki nesne arasında en çok bir morfizma olduğundan, funktör aksiyomları yalnızca şunu söyler:
$$ s|_U = s , \qquad (s|_V)|_W = s|_W \quad \text{şu kümeler için: } W \subseteq V \subseteq U . $$ {#eq:shv-restriction}
Bir $\varphi$ morfizmasının her $U$ açık kümesi için bir $\varphi_U \colon F(U) \to G(U)$ fonksiyonu vardır ve doğallık $\varphi_U(s)|_V = \varphi_V(s|_V)$ olduğunu söyler. @thm:fnt-componentwise-iso gereğince $\varphi$, ancak ve ancak her $\varphi_U$ birebir örten ise bir izomorfizmadır. Bir değişmeli grup ön demetinde $F(U)$'lar değişmeli gruplar, kısıtlama dönüşümleri ise grup homomorfizmalarıdır. Halkaların ya da vektör uzaylarının ön demetleri de aynı biçimde tanımlanır.

::: example ex:shv-presheaves (Fonksiyonların, sabitlerin ve kesitlerin ön demetleri)
1. *Sürekli dönüşümler.* Bir $Y$ uzayı için $C(U, Y)$, dönüşümlerin kısıtlamasıyla birlikte sürekli $U \to Y$ dönüşümlerinin kümesi olsun (@def:tmap-continuous). İki kez kısıtlamak bir kez kısıtlamak olduğundan funktör aksiyomları sağlanır. $Y = \mathbb{R}$ için bu, @sec:shv-opening kısmındaki $C$ ön demetidir ve bir halka ön demetidir. Türevlenebilir fonksiyonlar da aynı biçimde $\mathbb{R}$ üzerinde bir $D$ ön demeti oluşturur.
2. *Sabitler.* Bir $A$ kümesi için $P_A$ sabit ön demetinde, boş olmayan her $U$ açık kümesi için $P_A(U) = A$'dır ve $P_A(\varnothing)$ tek noktalı bir kümedir. Kısıtlama dönüşümleri, boş olmayan açık kümeler arasında birim fonksiyonlar ve $P_A(\varnothing)$'ye giden tek fonksiyonlardır.
3. *Bir dönüşümün kesitleri.* Sürekli bir $p \colon E \to X$ dönüşümü için $\Gamma(U, p)$, her $x \in U$ için $p(s(x)) = x$ olan sürekli $s \colon U \to E$ dönüşümlerinin kümesi olsun. Bunlar $p$'nin $U$ üzerindeki kesitleridir ve kesit sözcüğüne anlamını verirler. $p \colon X \times Y \to X$ izdüşümü için $U$ üzerindeki bir kesit, tek bir sürekli $g \colon U \to Y$ için $x \mapsto (x, g(x))$ biçimindedir, bu yüzden $\Gamma(-, p) \cong C(-, Y)$ olur.
:::

Sıradaki örnekteki ön demetin sonlu uzaylar üzerindeki kümeleri sonludur, bu yüzden bir program onu saklayabilir. $O(U)$, $W \mapsto W \cap V$ kısıtlamasıyla birlikte $W \subseteq U$ açık kümelerinin kümesi olsun. $W \cap U = W$ ve $W' \subseteq V$ için $(W \cap V) \cap W' = W \cap W'$ olduğundan funktör aksiyomları sağlanır. @prop:yon-sierpinski gereğince Sierpiński uzayına giden sürekli bir $\chi \colon U \to S$ dönüşümü $\chi^{-1}(1)$ açık kümesine karşılık gelir. $\chi|_V$ kısıtlaması $\chi^{-1}(1) \cap V$'ye karşılık gelir, bu yüzden bu birebir örten fonksiyonlar bir $C(-, S) \cong O$ izomorfizması oluşturur. @fig:shv-presheaf içindeki resim, $O$'yu span uzayı üzerinde çizer.

::: figure fig:shv-presheaf {fig=f6-shv-presheaf width=0.95}
Span uzayı üzerinde açık alt kümelerin ön demeti. Solda: $F(U)$'su $W \subseteq U$ açık kümelerinin kümesi, $V \subseteq U$ için kısıtlaması $W \mapsto W \cap V$ olan $F$ ön demeti. Oklar kapsamalara ters yönde, $F(U)$'dan $F(V)$'ye gider ve kümelerin $1$, $2$, $2$, $4$ ve $5$ elemanı vardır. Sağda: $F(X) \to F(\{a, b\})$ kısıtlaması, $\varnothing$, $\{a\}$, $\{b\}$, $\{a, b\}$, $X$ olan $5$ açık kümeyi sırayla $\varnothing$, $\{a\}$, $\{b\}$, $\{a, b\}$, $\{a, b\}$ kümelerine gönderir.
:::

Ön demetlerin morfizmaları, açık küme açık küme işleyen ve kısıtlamayla değişmeli olan fonksiyonlardan gelir.

::: example ex:shv-morphisms (Ön demetlerin morfizmaları)
1. Sürekli bir $g \colon Y \to Y'$ dönüşümü, bileşenleri $h \mapsto g \circ h$ olan $C(-, Y) \to C(-, Y')$ morfizmasını verir. Bu doğaldır, çünkü $(g \circ h)|_V = g \circ (h|_V)$.
2. $\mathbb{R}$ üzerinde her türevlenebilir fonksiyon süreklidir, bu yüzden $D(U) \subseteq C(U)$ içermeleri bir $D \to C$ morfizması oluşturur. Türev bir $D \to C$ morfizması değildir: türevlenebilir bir fonksiyonun türevi sürekli olmak zorunda değildir.
3. Ayrık topolojili bir $A$ kümesi için, $a$'yı değeri $a$ olan sabit dönüşüme gönderen $P_A(U) \to C(U, A)$ fonksiyonları bir $P_A \to C(-, A)$ morfizması oluşturur. Bileşenleri boş olmayan açık kümeler üzerinde birebirdir. $U = (0, 1) \cup (2, 3)$ üzerinde örten değildir, çünkü sürekli bir $U \to A$ dönüşümü her aralıkta ayrı bir değer alabilir.
:::

## Sonlu bir uzay üzerinde ön demetler

`sheaf` paketi, G1'deki `finitetop` paketi gibi (@alg:tsp-count), sonlu bir uzayı $U_x$ kümeleriyle, bit maskeleri olarak saklar. `Opens` fonksiyonu açık kümeleri listeler, `New` fonksiyonu bir ön demet kurar ve `Check` fonksiyonu @eq:shv-restriction koşulunu test eder.

::: algorithm alg:shv-presheaf (Sonlu bir uzay üzerinde bir ön demeti saklama)
1. $X$'in açık kümelerini, yani her $x \in U$ için $U_x \subseteq U$ olan $U$ alt kümelerini listeleyin
2. her $U$ açık kümesi için $F(U)$, $\{0, \dots, n_U - 1\}$ kümesi olsun
3. her $V \subseteq U$ açık küme çifti için
4. | $F(U) \to F(V)$ kısıtlama dönüşümünü $n_U$ değerinin listesi olarak saklayın
5. $U$'dan $U$'ya giden her dönüşümün birim fonksiyon olduğunu ve $U$'dan $V$'ye, sonra $W$'ye kısıtlamanın $U$'dan $W$'ye kısıtlamak olduğunu kontrol edin
:::

::: lean alg:shv-presheaf
:::

```go file=examples/F6/sheaf/sheaf.go region=presheaf
for i, u := range p.Opens {
    p.Res[i] = make([][]int, n)
    for j, v := range p.Opens {
        if v&^u != 0 {
            continue // v is not a subset of u
        }
        p.Res[i][j] = make([]int, p.Size[i])
        for x := range p.Res[i][j] {
            p.Res[i][j][x] = res(u, v, x)
        }
    }
}
```

`v&^u` maskesi, $V$'nin $U$ dışındaki noktalarının kümesidir, bu yüzden ancak ve ancak $V \subseteq U$ ise sıfırdır. Her $F(U)$'da en çok $n$ eleman bulunan $m$ açık küme için 5. satır $O(m^3 n)$ adım sürer. `OpenSubsets` fonksiyonu $O$ ön demetini kurar ve span uzayı üzerinde @fig:shv-presheaf içindeki $1$, $2$, $2$, $4$ ve $5$ elemanlı kümeleri verir. `Constant` fonksiyonu, $A = \{0, \dots, k - 1\}$ ile $P_A$'yı kurar.

::: check chk:shv-presheaves
1. $3$ noktalı ayrık $X$ uzayı için $\mathsf{Open}(X)$'in kaç morfizması vardır?
2. $\varnothing$ de içinde olmak üzere her $U$ açık kümesi için $U \mapsto \{0, 1\}$, birim kısıtlama dönüşümleriyle bir ön demet midir?
3. Span uzayı üzerindeki $O$ ön demeti için, hangi $W \subseteq X$ açık kümelerinin $\{a, b\}$'ye kısıtlaması $\{a\}$'dır?
:::
