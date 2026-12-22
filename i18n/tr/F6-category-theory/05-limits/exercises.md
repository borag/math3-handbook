---
title: Alıştırmalar
source: content/F6-category-theory/05-limits/exercises.md
source_hash: "c0526e68"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lim-grp-terminal {level=1}
Aşikâr grubun $\mathsf{Grp}$ kategorisinde hem başlangıç nesnesi hem de son nesne olduğunu gösterin. $\mathsf{Ring}$ kategorisinin başlangıç ve son nesnelerini bulun ve bunların izomorf olmadığını gösterin.
:::

::: exercise exr:lim-poset-product {level=1}
$P$ ve $Q$ kısmi sıralı kümeler olsun. $P \times Q$ kümesini, $p \le p'$ ve $q \le q'$ olduğunda $(p, q) \le (p', q')$ olacak şekilde sıralayın. $P \times Q$ kümesinin iki izdüşümle birlikte $\mathsf{Pos}$ kategorisinde $P$ ile $Q$'nun çarpımı olduğunu gösterin. $P$ ve $Q$ tam sıralama ise $P \times Q$ da tam sıralama mıdır?
:::

::: exercise exr:lim-z-equalizer {level=1}
$f, g \colon \mathbb{Z} \to \mathbb{Z}$, $f(n) = 4n$ ve $g(n) = 10n$ ile verilen homomorfizmalar olsun. Bunların $\mathsf{Ab}$ kategorisindeki eşitleyicisini ve koeşitleyicisini bulun. İki $\mathbb{Z} \to \mathbb{Z}$ homomorfizmasının eşitleyicisinin her zaman $\{0\}$ ya da $\mathbb{Z}$ olduğunu gösterin.
:::

::: exercise exr:lim-sets-two-three {level=1}
$X$ kümesinin $2$, $Y$ kümesinin $3$ elemanı olsun. $\mathsf{Set}$ kategorisinde $X$ ile $Y$'nin bir koçarpımını ve bir çarpımını yazın. $4$ elemanlı bir $Z$ kümesi için $X \sqcup Y \to Z$ fonksiyonlarının sayısını ve $X \to Z$, $Y \to Z$ fonksiyon ikililerinin sayısını bulun ve iki sayının neden aynı olduğunu açıklayın.
:::

::: exercise exr:lim-mono-kernel-pair {level=2}
$f \colon X \to Y$ bir morfizma olsun. $f$'nin ancak ve ancak iki kenarı $1_X$, $1_X$ ve diğer iki kenarı $f$, $f$ olan kare bir geri çekme karesi ise bir monomorfizma olduğunu gösterin. $f$ birebir değilken, $\mathsf{Set}$ kategorisinde $f$'nin kendisi boyunca geri çekmesini betimleyin.
:::

::: exercise exr:lim-cring-coproduct {level=2}
$A$ ve $B$ değişmeli halkalar olsun. $A \otimes_{\mathbb{Z}} B$ halkasının, $(a \otimes b)(a' \otimes b') = a a' \otimes b b'$ çarpımı ve $a \mapsto a \otimes 1$, $b \mapsto 1 \otimes b$ homomorfizmalarıyla birlikte $\mathsf{CRing}$ kategorisinde $A$ ile $B$'nin bir koçarpımı olduğunu özetle gösterin. $\mathbb{Z}[x]$ ile $\mathbb{Z}[y]$'nin koçarpımını ve $\mathbb{Z}/2$ ile $\mathbb{Z}/3$'ün koçarpımını bulun.
:::

::: exercise exr:lim-divisibility-lattice {level=2}
$\mathbb{N} = \{0, 1, 2, \dots\}$ kümesini bölünebilirlikle sıralayın. Bu kısmi sıralı kümenin tam bir kafes olduğunu gösterin. Bütün asalların oluşturduğu ailenin çarpımını ve koçarpımını, ayrıca boş ailenin çarpımını ve koçarpımını bulun.
:::

::: exercise exr:lim-grp-coproduct {level=2}
$U \colon \mathsf{Grp} \to \mathsf{Set}$ unutkan funktör olsun ve $\iota_1, \iota_2 \colon \mathbb{Z} \to \mathbb{Z} \ast \mathbb{Z}$ bir koçarpımın içermeleri olsun. $U(\iota_1)$ ve $U(\iota_2)$ ile verilen $U(\mathbb{Z}) \sqcup U(\mathbb{Z}) \to U(\mathbb{Z} \ast \mathbb{Z})$ fonksiyonunun ne birebir ne de örten olduğunu gösterin. Demek ki $U$ ikili koçarpımları korumaz.
:::

::: exercise exr:lim-wedge-pushout {level=2}
$X$ ve $Y$, sırasıyla $x_0$ ve $y_0$ noktalı uzaylar olsun. $X \sqcup Y$ üzerindeki bölüm topolojisiyle $X \vee Y$ kama toplamının, $\mathsf{Top}$ kategorisinde, görüntüleri $x_0$ ve $y_0$ olan $\{\ast\} \to X$ ve $\{\ast\} \to Y$ sürekli dönüşümlerinin bir ileri itmesi olduğunu ispatlayın. Ayrık birleşimin ve bölüm uzayının evrensel özelliklerini kullanın.
:::

::: exercise exr:lim-colimits-construction {level=3}
@thm:lim-products-equalizers teoreminin dualini ispatlayın: kümelerle indekslenen bütün ailelerin koçarpımlarına ve bütün koeşitleyicilere sahip bir kategori kotamdır. $\coprod_{u \colon i \to j} D(i) \to \coprod_i D(i)$ biçimindeki iki morfizmayı yazın ve bunların koeşitleyicisinin evrensel özelliğini kontrol edin. $\mathsf{Set}$ için sonucu @prop:lim-set ile karşılaştırın.
:::

::: exercise exr:lim-hom-colimits {level=3}
$\mathcal{C}$ yerel olarak küçük bir kategori, $X$ bir nesne ve $(S, s)$, $D \colon J \to \mathcal{C}$ diyagramının bir kolimiti olsun. $h \mapsto (h \circ s_i)_i$ fonksiyonunun $\operatorname{Hom}(S, X)$ kümesinden $\lim_i \operatorname{Hom}(D(i), X)$ kümesine birebir örten bir fonksiyon olduğunu ispatlayın. Buradan $\operatorname{Hom}(-, X) \colon \mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$ funktörünün $\mathcal{C}$ içindeki kolimitleri $\mathsf{Set}$ içindeki limitlere gönderdiğini çıkarın. Bu, grupların bir koeşitleyicisi için ne söylüyor?
:::

::: exercise exr:lim-pushout-pasting {level=3}
İleri itmeler için yapıştırma lemmasını, yani @prop:lim-pasting önermesinin dualini, ifade edin ve ispatlayın. $A \to B$, $A \to C$ ve $C \to E$ uzaylar arasında sürekli dönüşümler olsun. Lemmayı kullanarak, $B$'yi $C$'ye $A$ boyunca yapıştırıp sonucu $E$'ye $C$ boyunca yapıştırmanın, $B$'yi $E$'ye $A$ boyunca yapıştırmakla aynı uzayı verdiğini gösterin.
:::

::: exercise exr:lim-filtered-groups {level=3}
$J$ küçük ve filtreli bir kategori, $D \colon J \to \mathsf{Grp}$ bir diyagram olsun. $S$, @prop:lim-filtered-set içindeki gibi, altta yatan kümelerin kolimiti olsun.

1. Herhangi $u \colon i \to k$ ve $v \colon j \to k$ için $[i, x] \cdot [j, y] = [k, D(u)(x) \, D(v)(y)]$ kuralının $S$ üzerinde iyi tanımlı bir grup işlemi olduğunu gösterin.
2. Bu işlemle $S$'nin $\mathsf{Grp}$ içinde $D$'nin bir kolimiti olduğunu ve unutkan funktörün filtreli kolimitleri yarattığını gösterin.
3. Madde 2'yi kullanarak değişmeli grupların bir zincirinin birleşiminin değişmeli olduğunu gösterin. Sonlu grupların bir zincirinin birleşiminin sonlu olması gerekmediğini gösteren bir örnek verin.
:::

::: exercise exr:lim-fields-square {level=3}
$\mathbb{F}_4$, $4$ elemanlı cisim olsun. Cisimler kategorisinde $\mathbb{F}_4$'ün kendisiyle bir çarpımı olmadığını gösterin. $\mathbb{F}_4 \to \mathbb{F}_4$ homomorfizmalarını sayın ve $\mathbb{F}_4$'ten bir çarpıma giden homomorfizmaları, iki çarpana giden homomorfizma ikilileriyle karşılaştırın. @prop:lim-fields önermesindeki argüman burada neden işlemiyor?
:::

::: exercise exr:lim-kan {level=4 source=kan1958}
Kan limitleri, $T$ nesnesini sabit $\Delta T$ funktörüne gönderen $\Delta \colon \mathcal{C} \to [J, \mathcal{C}]$ köşegen funktörü aracılığıyla betimledi.

1. $\Delta$'nın bir funktör olduğunu ve $D$ üzerinde tepe nesnesi $T$ olan konilerin $\Delta T \Rightarrow D$ doğal dönüşümleri olduğunu gösterin.
2. $J$ biçimindeki her $D$ diyagramının bir limiti olduğunu varsayın. $D \mapsto \lim D$ atamasının bir $[J, \mathcal{C}] \to \mathcal{C}$ funktörüne genişlediğini ve $\operatorname{Hom}(T, \lim D) \cong \operatorname{Hom}(\Delta T, D)$ birebir örten fonksiyonunun hem $T$'de hem $D$'de doğal olduğunu gösterin.
3. Madde 2'deki funktörü, $\mathcal{C} = \mathsf{Set}$ için, $J$ iki nesneli ayrık kategori olduğunda ve $J$ paralel çift olduğunda betimleyin.

Bölüm 6 bu birebir örten fonksiyona bir eşleniklik der: limit funktörü $\Delta$'nın sağ eşleniğidir.
:::

::: exercise exr:lim-compactly-generated {level=4 source=riehl2016}
Bir $X$ uzayının her $A \subseteq X$ alt kümesi, ancak ve ancak kompakt Hausdorff bir $K$ uzayından giden her sürekli $u \colon K \to X$ dönüşümü için $u^{-1}(A)$ kapalı ise kapalıysa, $X$'e kompakt üretilmiş uzay diyelim. $\mathsf{CG}$, bu uzayların $\mathsf{Top}$ içindeki tam alt kategorisi olsun. Özet olarak:

1. Kompakt üretilmiş uzayların bir diyagramının $\mathsf{Top}$ içindeki kolimitinin kompakt üretilmiş olduğunu, dolayısıyla $\mathsf{CG}$'nin $\mathsf{Top}$'un kolimitleriyle kotam olduğunu gösterin.
2. Bir $X$ uzayı için $kX$, kapalı kümeleri her $u^{-1}(A)$ kapalı olacak biçimdeki $A$ kümeleri olan $X$ kümesi olsun. $kX$'in kompakt üretilmiş olduğunu, $kX \to X$ birim dönüşümünün sürekli olduğunu ve kompakt üretilmiş bir uzaydan $X$'e giden her sürekli dönüşümün $kX$'e sürekli olduğunu gösterin.
3. Buradan $\mathsf{CG}$'nin tam olduğunu, $D$'nin limitinin $D$'nin $\mathsf{Top}$ içindeki limitine $k$ uygulanarak elde edildiğini çıkarın.
:::

::: exercise exr:lim-coeq-compute {level=2 compute=true}
$f, g \colon \{0, \dots, 4\} \to \{0, \dots, 7\}$ fonksiyonları $f = (0, 1, 2, 3, 4)$ ve $g = (1, 2, 0, 5, 6)$ tablolarıyla verilsin.

1. $f$ ile $g$'nin koeşitleyicisini elle bulun: sınıfları listeleyin. `Coequalizer(8, f, g)` komutunu çalıştırın ve `TestCoequalizerFiveToEight` testinin yaptığı gibi karşılaştırın.
2. $A = \{0, 1\}$, $B = \{0\}$ ve $C = \{0, 1, 2\}$, $f = (0, 0)$ ve $g = (0, 2)$ olsun. $f$ ile $g$'nin ileri itmesini elle bulun ve `Pushout(1, 3, f, g)` ile karşılaştırın.
3. Madde 1'deki $g$'yi, koeşitleyicinin tam olarak $3$ sınıfı olacak biçimde değiştirin ve programla kontrol edin.
:::

::: exercise exr:lim-lean-terminal {level=2 lean=true}
Mathlib'de `IsTerminal T`, `T`'nin bir son nesne olduğunu söyler. `hT : IsTerminal T` için `hT.from X : X ⟶ T` morfizması `T`'ye giden morfizmadır ve `hT.hom_ext f g`, `f g : X ⟶ T` biçimindeki iki morfizmanın eşit olduğunu ispatlar. Bu iki adı kullanarak son nesneler için @prop:lim-terminal-unique önermesini ispatlayın:

```lean
import Mathlib.CategoryTheory.Limits.Shapes.IsTerminal
open CategoryTheory Limits

example {C : Type*} [Category C] {T T' : C} (hT : IsTerminal T) (hT' : IsTerminal T') : T ≅ T' where
  hom := sorry
  inv := sorry
  hom_inv_id := sorry
  inv_hom_id := sorry
```

Sonra `IsTerminal.uniqueUpToIso` ile tek satırlık ispatı bulun.
:::

::: lean exr:lim-lean-terminal
:::

## Konuşalım

- Grupların, halkaların ve uzayların çarpımı önceki ciltlerde üç kez tanımlandı. @def:lim-product tanımının ne eklediğini ve neyi söylemediğini bir arkadaşınıza açıklayın: bir çarpımın var olduğunu ya da elemanlarının ne olduğunu söylemez.
- Bir homomorfizmanın çekirdeği bir eşitleyicidir ve bir bölüm grubu bir koeşitleyicidir. A3 ve G1 ciltlerindeki başka hangi yapılar limit ya da kolimittir ve hangi biçimdedirler?
- Değişmeli halkalar kategorisinin bütün limitleri varken cisimler kategorisinin neden bu kadar az limiti var? Bir cismin yapamadığı ama bir halkanın yapabildiği şeyi tartışın.
- $\mathsf{Top} \to \mathsf{Set}$ unutkan funktörü bütün limitleri ve kolimitleri korur ama hiçbirini yaratmaz. Bunun, bir uzayın nokta kümesi tarafından ne kadar belirlendiği hakkında ne söylediğini tartışın.
- Küçük bir proje: `finlim` paketiyle, limiti ve kolimiti tek elemanlı olan, paralel çift üzerinde sonlu kümelerden oluşan bir diyagram bulun. Sonra limiti boş ve kolimiti tek elemanlı olan bir diyagram bulun.
