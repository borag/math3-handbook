---
title: Evrensel özellikler
source: content/F6-category-theory/04-yoneda/05-yon-universal.md
source_hash: "4f0ee796"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki ciltler birçok nesneyi, kendilerinden çıkan ya da kendilerine giren dönüşümlerin ne yaptığıyla tanımladı. Serbest grup, polinom halkası ve tensör çarpımı bunun örnekleridir. Her tanımın ardından nesnenin izomorfizma farkıyla tek olduğunu gösteren bir ispat geldi ve her ispat aynı argümandı. Bu kısım bu tanımları temsiller olarak yazar ve tekliği bir kez ispatlar.

## Evrensel elemanlar

Yoneda lemmasına göre, bir $\operatorname{Hom}(-, A) \Rightarrow F$ doğal dönüşümü, tek bir $a \in F(A)$ elemanıdır. $\alpha^a$ dönüşümü $f \colon Y \to A$ morfizmasını $F(f)(a)$ elemanına gönderir. Bu dönüşüm, ancak ve ancak bütün bileşenleri birebir örten ise bir izomorfizmadır ve bu, $(A, a)$ ikilisinin bir özelliğidir.

::: definition def:yon-universal-element (Evrensel eleman)
$\mathcal{C}$ yerel olarak küçük bir kategori ve $F$, $\mathcal{C}$ üzerinde bir ön demet olsun. Bir $A$ nesnesi ile bir $a \in F(A)$ elemanından oluşan bir $(A, a)$ ikilisi şu özelliği taşıyorsa, bu ikiliye $F$'nin bir **evrensel eleman**ı (universal element) denir: her $Y$ nesnesi ve her $y \in F(Y)$ için $F(f)(a) = y$ olan tek bir $f \colon Y \to A$ morfizması vardır. Bir $G \colon \mathcal{C} \to \mathsf{Set}$ funktörünün evrensel elemanı, $a \in G(A)$ olan ve her $Y$ ile her $y \in G(Y)$ için $G(f)(a) = y$ olan tek bir $f \colon A \to Y$ bulunan bir $(A, a)$ ikilisidir.
:::

::: lean def:yon-universal-element
:::

::: proposition prop:yon-universal (Evrensel elemanlar temsillerdir)
$F$, yerel olarak küçük bir kategori üzerinde bir ön demet olsun. Bir $(A, a)$ ikilisi, ancak ve ancak $\alpha^a \colon \operatorname{Hom}(-, A) \Rightarrow F$ bir doğal izomorfizma ise $F$'nin evrensel elemanıdır. Yani $F$'nin $(A, \alpha)$ temsilleri, $\alpha \mapsto (A, \alpha_A(1_A))$ ile evrensel elemanlarla eşleşir. Aynısı, $\operatorname{Hom}(A, -)$ ile, bir $\mathcal{C} \to \mathsf{Set}$ funktörü için de geçerlidir.
:::

::: proof
$\alpha^a_Y$ fonksiyonu $f$'yi $F(f)(a)$'ya gönderir. Dolayısıyla $(A, a)$, ancak ve ancak her $\alpha^a_Y$ birebir örten ise evrenseldir. @thm:fnt-componentwise-iso gereğince bu, $\alpha^a$ doğal dönüşümünün izomorfizma olması demektir. @thm:yon-lemma gereğince her $\alpha \colon \operatorname{Hom}(-, A) \Rightarrow F$ dönüşümü tek bir $a$ için $\alpha^a$'dır; bu $a$ elemanı $a = \alpha_A(1_A)$'dır. Kovaryant durum, @cor:yon-covariant ile aynı biçimde çıkar.
:::

::: lean prop:yon-universal
:::

Bir teorem $(A, a)$'nın bir funktörün evrensel elemanı olduğunu söylediğinde, $A$ nesnesinin $a$ ile birlikte bir **evrensel özellik** (universal property) taşıdığını söyleriz. @sec:yon-representable kısmındaki örnekler evrensel özelliklerdir. Kuvvet kümesi için $(\{0, 1\}, \{1\})$, $\mathcal{P}$'nin evrensel elemanıdır: her $T \subseteq Y$ alt kümesi, tek bir $f \colon Y \to \{0, 1\}$ fonksiyonu için $f^{-1}(\{1\})$'dir. Gruplar için $(\mathbb{Z}, 1)$, unutkan funktörün evrensel elemanıdır.

## Önceki ciltlerdeki evrensel özellikler

Aşağıdaki her teorem kendi cildinde ispatlandı. Burada bir evrensel eleman olarak okunuyor.

::: example ex:yon-universal (Temsil olarak evrensel özellikler)
1. *Serbest gruplar.* $S$ bir küme olsun. $G$'yi $S \to G$ fonksiyonlarının kümesine, $\psi$'yi de $f \mapsto \psi \circ f$ fonksiyonuna gönderen $\mathsf{Grp} \to \mathsf{Set}$ funktörünün evrensel elemanı $(F(S), \iota)$'dir. Burada $\iota \colon S \to F(S)$, üreteçlerin içerme fonksiyonudur. Bu, A3, @thm:pres-universal teoremidir: her $f \colon S \to G$ fonksiyonu için $\varphi \circ \iota = f$ olan tek bir $\varphi$ homomorfizması vardır.
2. *Polinom halkaları.* $R$ değişmeli bir halka olsun. $S \mapsto \operatorname{Hom}(R, S) \times S$ ile verilen $\mathsf{CRing} \to \mathsf{Set}$ funktörünün evrensel elemanı $(R[x], (\iota, x))$'dir. Burada $\iota \colon R \to R[x]$, sabitlerin içerme homomorfizmasıdır. Bu, A4, @prop:pring-universal önermesidir.
3. *Kesirler cisimleri.* $R$ bir tamlık bölgesi, $\mathcal{F}$ da cisimlerin ve halka homomorfizmalarının kategorisi olsun. $K$'yı, $R \to K$ birebir homomorfizmalarının kümesine gönderen $\mathcal{F} \to \mathsf{Set}$ funktörünün evrensel elemanı $(\operatorname{Frac} R, a \mapsto a/1)$'dir. Bu, A4, @thm:idom-universal teoremidir. Cisimlerin bir homomorfizması birebirdir, dolayısıyla funktör bir morfizmayı doğru kümeler arasında bir fonksiyona gönderir.
4. *Bölüm halkaları.* $I$, bir $R$ halkasının bir ideali olsun. $S$'yi, $I \subseteq \ker \varphi$ olan $\varphi \colon R \to S$ homomorfizmalarının kümesine gönderen $\mathsf{Ring} \to \mathsf{Set}$ funktörünün evrensel elemanı $(R/I, \pi)$'dir. Burada $\pi(a) = a + I$ olur. Bu, A4, @prop:rquo-universal önermesidir.
5. *Tensör çarpımları.* $V$ ve $W$, $K$ üzerinde vektör uzayları olsun. $U$'yu, $V \times W \to U$ çift doğrusal dönüşümlerinin kümesine gönderen $\mathsf{Vect}_K \to \mathsf{Set}$ funktörünün evrensel elemanı $(V \otimes W, \otimes)$'dir. Bu, tensör çarpımının tanımıdır (A2, @def:tp-tensor-product).
6. *Uzayların çarpımları.* $X$ ve $Y$ uzaylar olsun. $\mathsf{Top}$ üzerindeki $Z \mapsto \operatorname{Hom}(Z, X) \times \operatorname{Hom}(Z, Y)$ ön demetinin evrensel elemanı $(X \times Y, (p_1, p_2))$'dir. Bir $Z \to X \times Y$ küme fonksiyonu iki koordinatıyla belirlenir ve G1, @thm:spq-product-universal gereğince, ancak ve ancak iki koordinatı sürekli ise süreklidir.
7. *Bölüm uzayları.* $q \colon X \to Y$ bir bölüm dönüşümü olsun. $Z$'yi, her $q^{-1}(y)$ kümesi üzerinde sabit olan $g \colon X \to Z$ sürekli dönüşümlerinin kümesine gönderen $\mathsf{Top} \to \mathsf{Set}$ funktörünün evrensel elemanı $(Y, q)$'dur. Bu, G1, @thm:spq-quotient-universal teoremidir.
:::

Madde 1, 2, 3, 4, 5 ve 7'de funktör kovaryanttır ve $f$ morfizmaları $A$'dan çıkar. Madde 6'da funktör bir ön demettir ve $f$ morfizmaları $A$'ya girer. @fig:yon-universal içindeki resim bu özelliklerden dördünü tek bir üçgen olarak çizer: verilen bir $a$ dönüşümü, bir deneme dönüşümü $y$ ve $F(f)(a) = y$ olan tek $f$ morfizması (kesikli çizgiyle).

::: figure fig:yon-universal {fig=f6-yon-universal width=1.0}
Tek bir biçimde dört evrensel özellik. Her üçgende üstteki ok evrensel eleman $a$, eğik ok bir deneme elemanı $y$, kesikli ok da $a$'yı $y$'ye taşıyan tek morfizmadır. Her panel kendi cildinin harflerini kullanır. Soldan sağa: $S$ üzerindeki serbest grup (A3), $R/I$ bölüm halkası (A4), $V \otimes W$ tensör çarpımı (A2) ve $X$'in bir $Y$ bölüm uzayı (G1). Program her özelliği küçük verilerle kontrol eder. $s$ ve $t$ üzerindeki serbest grupta, $S_3$ içinde $s \mapsto (1\,2)$ ve $t \mapsto (1\,2\,3)$ için, uzunluğu en çok $3$ olan indirgenmiş kelimeler üzerindeki dönüşüm çarpımlara uyar. Her $n \le 6$ için $1$'e, toplamlara ve çarpımlara uyan bir $\mathbb{Z}/6 \to \mathbb{Z}/n$ fonksiyonu, ancak ve ancak $n$, $6$'yı bölüyorsa vardır. $\mathbb{F}_2^2 \times \mathbb{F}_2^2 \to \mathbb{F}_2$ biçimindeki $2^{16}$ fonksiyondan tam olarak $16$'sı çift doğrusaldır, $\mathbb{F}_2^4$ üzerindeki her doğrusal form için bir tane. Dört noktalı bir $X$ kümesi üzerindeki $355$ topolojinin her biri için, $q \colon X \to Y$ iki noktayı yapıştıran bölüm dönüşümü olsun. O zaman $g \mapsto g \circ q$, $Y$'den Sierpiński uzayına giden sürekli dönüşümleri, $X$'ten yapıştırılan çift üzerinde sabit olan sürekli dönüşümlerle eşleştirir.
:::

## Teklik, bir kez

Önceki ciltlerin her biri, nesnesinin izomorfizma farkıyla tek olduğunu ispatladı. Yoneda lemması bu ispatların hepsini birden verir.

::: theorem thm:yon-unique (Evrensel elemanlar tektir)
$F$, yerel olarak küçük bir kategori üzerinde bir ön demet olsun ve $(A, a)$ ile $(B, b)$, $F$'nin evrensel elemanları olsun. $F(h)(b) = a$ olan tek bir $h \colon A \to B$ morfizması vardır ve $h$ bir izomorfizmadır. Bir $G \colon \mathcal{C} \to \mathsf{Set}$ funktörü için, $G(h)(a) = b$ olan tek bir $h \colon A \to B$ vardır ve o da bir izomorfizmadır.
:::

::: proof
@prop:yon-universal gereğince $\alpha^a \colon \operatorname{Hom}(-, A) \Rightarrow F$ ve $\alpha^b \colon \operatorname{Hom}(-, B) \Rightarrow F$ doğal izomorfizmalardır. Dolayısıyla $\gamma = (\alpha^b)^{-1} \circ \alpha^a$, $\operatorname{Hom}(-, A)$'dan $\operatorname{Hom}(-, B)$'ye bir doğal izomorfizmadır. @cor:yon-iso gereğince $\gamma = \operatorname{Hom}(-, h)$ olacak biçimde bir $h \colon A \to B$ izomorfizması vardır ve $h = \gamma_A(1_A)$'dır. O zaman $\alpha^b_A(h) = \alpha^a_A(1_A)$ olur, bu da $F(h)(b) = a$ demektir. $h' \colon A \to B$ için de $F(h')(b) = a$ ise $\alpha^b_A(h') = \alpha^b_A(h)$ olur ve $\alpha^b_A$ birebir olduğundan $h' = h$ çıkar. Kovaryant durum @cor:yon-covariant ile aynıdır ya da birinci durumu $\mathcal{C}^{\mathrm{op}}$ kategorisine uygulayarak çıkar.
:::

::: lean thm:yon-unique
:::

Teorem @ex:yon-universal örneklerine uygulandığında şunu söyler. $S$ üzerindeki iki serbest grup, $S$'yi sabit bırakan tek bir izomorfizma ile izomorftur. $V$ ve $W$'nin iki tensör çarpımı, $v \otimes w$'yi $v \otimes' w$'ye gönderen tek bir doğrusal dönüşümle izomorftur; bu, A2, @thm:tp-universal teoreminin madde 2'sidir. $X$ ve $Y$'nin iki çarpımı, izdüşümlere uyan tek bir dönüşümle homeomorftur. Bunların her biri önceden ayrı bir ispattı, şimdi her biri tek bir satırdır.

Teorem ayrıca “bir serbest grup” yerine “serbest grup”, “bir tensör çarpımı” yerine “tensör çarpımı” demenin neden yerinde olduğunu da açıklar. Nesne tek değildir, ama herhangi iki seçim tercih edilen tek bir izomorfizma ile bağlanır ve bir seçimden yapılan her yapı bu izomorfizma boyunca öbürüne taşınır.

::: check chk:yon-universal
1. İki değişkenli $R[x, y]$ polinom halkasını, bir $\mathsf{CRing} \to \mathsf{Set}$ funktörünün evrensel elemanı olarak yazın.
2. $(\{0, 1\}, \{0\})$ da $\mathcal{P}$'nin bir evrensel elemanı mıdır? Öyleyse, onunla $(\{0, 1\}, \{1\})$ arasındaki @thm:yon-unique teoreminin $h$ izomorfizması nedir?
3. $X$ ve $Y$ kümeler olsun. $X \times Y$ çarpımı ve iki izdüşümü, $\mathsf{Set}$ üzerindeki hangi ön demetin hangi evrensel elemanıdır?
:::
