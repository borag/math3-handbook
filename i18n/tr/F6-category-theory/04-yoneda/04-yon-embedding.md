---
title: Yoneda gömmesi
source: content/F6-category-theory/04-yoneda/04-yon-embedding.md
source_hash: "8ddf57f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her nesne için bir tane olan $\operatorname{Hom}(-, X)$ hom-funktörleri, tek bir funktörün değerleridir. Bu kısım, bu funktörün hiçbir şey kaybetmediğini gösterir: küçük bir kategori, denklik farkıyla, ön demetler kategorisinin içinde bir tam alt kategori olarak yer alır. Bir grup için bu Cayley teoremidir, bir kısmi sıralı küme için ise aşağı küme gömmesidir.

## Gömme

Bir $h \colon X \to X'$ morfizması, $\operatorname{Hom}(-, h) \colon \operatorname{Hom}(-, X) \Rightarrow \operatorname{Hom}(-, X')$, $g \mapsto h \circ g$ doğal dönüşümünü verir. $\operatorname{Hom}(-, h' \circ h) = \operatorname{Hom}(-, h') \circ \operatorname{Hom}(-, h)$ olduğundan ve $\operatorname{Hom}(-, 1_X)$ birim dönüşüm olduğundan bu bir funktördür.

::: definition def:yon-embedding (Yoneda gömmesi)
$\mathcal{C}$ küçük olsun. $\mathsf{y}(X) = \operatorname{Hom}(-, X)$ ve $\mathsf{y}(h) = \operatorname{Hom}(-, h)$ olan $\mathsf{y} \colon \mathcal{C} \to [\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$ funktörüne **Yoneda gömmesi** (Yoneda embedding) denir.
:::

::: lean def:yon-embedding
:::

::: theorem thm:yon-embedding (Yoneda gömmesi tam sadıktır)
$\mathcal{C}$ küçük olsun. $\mathsf{y}$ funktörü tam sadıktır: her $X$ ve $X'$ nesnesi için $h \mapsto \operatorname{Hom}(-, h)$ fonksiyonu, $\operatorname{Hom}(X, X')$ kümesinden $\operatorname{Nat}(\operatorname{Hom}(-, X), \operatorname{Hom}(-, X'))$ kümesine birebir örten bir fonksiyondur.
:::

::: proof
@cor:yon-hom gereğince, $\operatorname{Hom}(-, X) \Rightarrow \operatorname{Hom}(-, X')$ biçimindeki her doğal dönüşüm, tek bir $h \colon X \to X'$ için $\operatorname{Hom}(-, h)$'dir. Bu, fonksiyonun örten ve birebir olduğunu söyler.
:::

::: lean thm:yon-embedding
:::

Demek ki $\mathcal{C}$, $[\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$ kategorisinin, bir $\operatorname{Hom}(-, X)$ ile izomorf olan ön demetlerden, yani temsil edilebilir ön demetlerden oluşan tam alt kategorisine denktir. Bu, @thm:eqv-criterion gereğince çıkar, çünkü $\mathsf{y}$ tam sadıktır ve böyle her ön demet, görüntüsündeki bir nesneye izomorftur. Bir grubun bir permütasyon grubu olması gibi, küçük bir kategori de denklik farkıyla $\mathsf{Set}$'e giden funktörlerin bir kategorisinin tam alt kategorisidir.

@fig:yon-embedding içindeki resim, tek morfizması $a \colon 0 \to 1$ olan $\mathsf{2}$ kategorisi için $\mathsf{y}$'yi çizer. $\mathsf{2}$ üzerindeki bir ön demet, bir $F(a) \colon F(1) \to F(0)$ fonksiyonudur. $\mathsf{y}(0)$ ön demeti, $\operatorname{Hom}(1, 0) = \varnothing$ kümesinden $\operatorname{Hom}(0, 0) = \{1_0\}$ kümesine giden fonksiyondur, $\mathsf{y}(1)$ ise $\{1_1\}$ kümesinden $\{a\}$ kümesine giden fonksiyondur. $\mathsf{y}(0)$'dan $\mathsf{y}(1)$'e tek bir doğal dönüşüm vardır, geri yönde hiç yoktur, çünkü $\{1_1\}$ kümesinden $\varnothing$ kümesine bir fonksiyon yoktur. @thm:yon-embedding teoreminin söylediği gibi, bu sayılar $\mathsf{2}$'nin hom-kümelerinin büyüklükleridir.

::: figure fig:yon-embedding {fig=f6-yon-embedding width=0.85}
$\mathsf{2}$ kategorisinin Yoneda gömmesi. Solda: $a \colon 0 \to 1$ ile $\mathsf{2}$ kategorisi. Sağda: görüntüsü. Her ön demet iki küme olarak çizilir: üstte $F(1)$, altta $F(0)$, aşağı doğru $F(a)$ fonksiyonu. Vurgu renkli ok $\mathsf{y}(a)$'dır ve $0$ nesnesindeki bileşeni $1_0 \mapsto a$'dır. Program, $\mathsf{y}(0)$ ile $\mathsf{y}(1)$ arasındaki doğal dönüşümleri her iki yönde ve her birinden kendisine listeler ve $\mathsf{2}$'nin hom-kümelerinin büyüklükleri olan $1$, $0$, $1$ ve $1$ sayılarını bulur.
:::

## İzomorf nesneler

Tam sadık bir funktör izomorfizmaları yansıtır (@lem:eqv-reflect). Yoneda gömmesi için ispat, büyüklükle ilgili hiçbir koşul olmadan işler.

::: corollary cor:yon-iso (Hom-funktörleri izomorf olan nesneler)
$\mathcal{C}$ yerel olarak küçük bir kategori, $X$ ve $X'$ de nesneler olsun. O zaman ancak ve ancak $\operatorname{Hom}(-, X) \cong \operatorname{Hom}(-, X')$ ise $X \cong X'$ olur. Daha kesin olarak, $\operatorname{Hom}(-, X) \Rightarrow \operatorname{Hom}(-, X')$ biçimindeki her doğal izomorfizma, tek bir $h \colon X \to X'$ izomorfizması için $\operatorname{Hom}(-, h)$'dir.
:::

::: proof
$h$ bir izomorfizma ise $\operatorname{Hom}(-, h^{-1})$, $\operatorname{Hom}(-, h)$'nin bir tersidir. Tersine, $\alpha$ tersi $\beta$ olan bir doğal izomorfizma olsun. @cor:yon-hom gereğince bir $h \colon X \to X'$ ve bir $k \colon X' \to X$ için $\alpha = \operatorname{Hom}(-, h)$ ve $\beta = \operatorname{Hom}(-, k)$ olur. O zaman $\operatorname{Hom}(-, k \circ h) = \beta \circ \alpha$ birim dönüşümdür, yani $\operatorname{Hom}(-, 1_X)$'tir. @cor:yon-hom içindeki teklik gereğince $k \circ h = 1_X$ olur. Aynı biçimde $h \circ k = 1_{X'}$ olur.
:::

::: lean cor:yon-iso
:::

Yani bir nesne, izomorfizma farkıyla, kendisine giden morfizmalar ve bunların bileşkeleri tarafından belirlenir. Aynı biçimde uygulanan @cor:yon-covariant gereğince, kendisinden çıkan morfizmalar da aynı işi görür. Bölümün başındaki cümlenin kesin biçimi budur.

## Gruplar, kısmi sıralı kümeler ve çizgeler

@sec:yon-cayley kısmındaki iki kategori için teorem, iki gömmeyi geri verir.

::: example ex:yon-embedding (Gruplar, kısmi sıralı kümeler ve çizgeler için gömme)
1. *Gruplar.* $\mathcal{C} = \mathsf{B}G$ olsun. O zaman $\mathsf{y}(\ast)$, kendi üzerinde sağdan çarpmayla etki eden $G$'dir ve $\mathsf{y}(\ast) \Rightarrow \mathsf{y}(\ast)$ doğal dönüşümleri, $\sigma(h g) = \sigma(h) g$ koşulunu sağlayan $\sigma \colon G \to G$ fonksiyonlarıdır. @thm:yon-embedding gereğince bunlar, her $g$ için bir tane olmak üzere $\mathsf{y}(g) = \lambda_g$ fonksiyonlarıdır ve $\mathsf{y}$ bileşkeleri korur, dolayısıyla $g \mapsto \lambda_g$ bunların üzerine bir izomorfizmadır. Bu, @thm:yon-cayley teoremidir. Her $\lambda_g$, $G$'nin birebir örten bir fonksiyonudur, dolayısıyla $G$, $S_G$'nin bir alt grubuna izomorftur. Bu da Cayley teoremidir.
2. *Kısmi sıralı kümeler.* $\mathcal{C}$, bir $P$ kısmi sıralı kümesinin kategorisi olsun. O zaman $\mathsf{y}(x)(y)$, $y \le x$ iken bir elemanlıdır, aksi hâlde elemansızdır. Yani $\mathsf{y}(x)$, @ex:yon-lemma örneğindeki gibi bir ön demet olarak yazılmış $\mathord{\downarrow} x$ aşağı kümesidir. Böyle iki ön demet arasında en çok bir doğal dönüşüm vardır ve ancak ve ancak birinci aşağı küme ikincinin içinde ise bir tane vardır. Böylece @thm:yon-embedding, ancak ve ancak $\mathord{\downarrow} x \subseteq \mathord{\downarrow} x'$ ise $x \le x'$ olduğunu söyler. Bu, @prop:yon-down-sets önermesidir.
3. *Çizgeler.* Paralel çift üzerinde $\mathsf{y}(0)$ tek bir köşedir, $\mathsf{y}(1)$ ise iki farklı ucu olan tek bir ayrıttır. $\mathsf{y}(0)$'dan $\mathsf{y}(1)$'e iki çizge morfizması vardır ve bunlar köşeyi ayrıtın kaynağına ya da hedefine gönderir. Bunlar $\mathsf{y}(u)$ ve $\mathsf{y}(v)$'dir.
:::

`TestEmbeddingIsFullyFaithful` testi, üç sonlu kategorinin bütün nesneleri için $\mathsf{y}(x) \Rightarrow \mathsf{y}(x')$ doğal dönüşümlerini sayar: paralel çift, $12$'nin bölenleri ve $\mathsf{B}S_3$. Her sayı $\operatorname{Hom}(x, x')$ kümesinin büyüklüğüdür. `TestCayley` testi madde 1'i $S_3$ için kontrol eder: altı dönüşüm vardır, $g$'nin dönüşümü $g$ ile soldan çarpmadır ve $g \mapsto \lambda_g$, birebir bir $S_3 \to S_6$ homomorfizmasıdır.

## Büyük kategoriler

$[\mathcal{C}^{\mathrm{op}}, \mathsf{Set}]$ funktör kategorisi için $\mathcal{C}$'nin küçük olması gerekir (@def:fnt-functor-category). $\mathsf{Set}$ ya da $\mathsf{Grp}$ gibi büyük bir kategoride, iki ön demet arasındaki doğal dönüşümler bir öz sınıf oluşturabilir, bu yüzden ön demetler yerel olarak küçük bir kategori oluşturmaz. Yoneda lemmasının buna ihtiyacı yoktur. Lemma, $\operatorname{Nat}(\operatorname{Hom}(-, X), F)$ sınıfını $F(X)$ kümesiyle her seferinde bir çift için karşılaştırır. Bu yüzden @thm:yon-lemma teoreminin madde 1'i, @cor:yon-hom ve @cor:yon-iso, yerel olarak küçük her kategori için geçerlidir ve sonraki kısım bunları böyle kullanır.

::: check chk:yon-embedding
1. $\mathcal{C}$, $0 < 1 < 2$ sıralamasının $\mathsf{3}$ kategorisi olsun. $\mathsf{y}(1)$ ön demetini üç küme ve iki fonksiyon olarak yazın.
2. $G = \mathbb{Z}/3$ olsun. $\mathsf{y}(1)$'i $G$'den kendisine bir fonksiyon olarak yazın ve her sağdan çarpmayla değişmeli olduğunu kontrol edin.
3. $M$ bir monoid olsun. $\mathsf{B}M$ için @thm:yon-embedding teoremini kullanarak $M$'nin, bileşke ile, $M \to M$ fonksiyonlarından oluşan bir monoide izomorf olduğunu gösterin. Bu fonksiyonların birebir örten olması gerekir mi?
:::
