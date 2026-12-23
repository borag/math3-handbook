---
title: Eskilerden yeni kategoriler
source: content/F6-category-theory/01-categories/06-cat-constructions.md
source_hash: "57e9064f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Grupların alt grupları, çarpımları ve bölüm grupları vardır ve her yapı eski gruplardan yeni gruplar üretir. Kategorilerin de yapıları vardır. Bu kısım dört tanesini verir: karşıt kategori, iki kategorinin çarpımı, bir nesne üzerindeki dilim kategorisi ve alt kategoriler. İlki ayrıca, kitabın geri kalanındaki işi yarıya indiren bir kural verir.

## Karşıt kategori

::: definition def:cat-opposite (Karşıt kategori)
$\mathcal{C}$ bir kategori olsun. $\mathcal{C}$'nin **karşıt kategori**si (opposite category) $\mathcal{C}^{\mathrm{op}}$, $\mathcal{C}$ ile aynı nesnelere ve $\mathcal{C}^{\mathrm{op}}(X, Y) = \mathcal{C}(Y, X)$ hom-kümelerine sahiptir. $f \colon X \to Y$ ile verilen $\mathcal{C}^{\mathrm{op}}$ morfizmasını $f^{\mathrm{op}} \colon Y \to X$ diye yazın. Bileşke $f^{\mathrm{op}} \circ g^{\mathrm{op}} = (g \circ f)^{\mathrm{op}}$ olur ve $X$'in birimi $1_X^{\mathrm{op}}$ olur.
:::

::: lean def:cat-opposite
:::

$\mathcal{C}^{\mathrm{op}}$'nin aksiyomları, $\mathcal{C}$'nin aksiyomlarının geriye doğru okunmuş hâlidir. Örneğin $\mathcal{C}^{\mathrm{op}}$ içinde birleşme özelliği şudur:
$$ f^{\mathrm{op}} \circ (g^{\mathrm{op}} \circ h^{\mathrm{op}}) = (h \circ g \circ f)^{\mathrm{op}} = (f^{\mathrm{op}} \circ g^{\mathrm{op}}) \circ h^{\mathrm{op}} . $$
Karşıtı iki kez almak $\mathcal{C}$'yi geri verir: $(\mathcal{C}^{\mathrm{op}})^{\mathrm{op}} = \mathcal{C}$.

::: example ex:cat-opposite (Karşıt kategoriler)
1. Bir $\le$ ön sıralamasının kategorisinin karşıtı, ters sıralama $\ge$ kategorisidir. @fig:cat-opposite, $\mathsf{3}$ ve $\mathsf{3}^{\mathrm{op}}$ kategorilerini çiziyor.
2. $\mathsf{B}M$'nin karşıtı, çarpımı $a * b = ba$ olan karşıt monoid $M^{\mathrm{op}}$ için $\mathsf{B}M^{\mathrm{op}}$'tur. Bir $G$ grubu için $g \mapsto g^{-1}$ dönüşümü $G^{\mathrm{op}}$ ile $G$'yi eşleştirir, çünkü $(gh)^{-1} = h^{-1} g^{-1}$.
3. $\mathrm{Mat}_K$'nin karşıtı, bir $A \colon m \to n$ matrisini $A^{\mathrm{op}} \colon n \to m$'ye gönderir. Devrik $A \mapsto A^{T}$ de $n$'den $m$'ye gider ve $(BA)^T = A^T B^T$ olur. Yani $\mathrm{Mat}_K^{\mathrm{op}}$, $\mathrm{Mat}_K$ ile aynı biçime sahiptir.
4. $\mathsf{Set}^{\mathrm{op}}$'un bir $X \to Y$ morfizması, bir $Y \to X$ fonksiyonudur. Bu kategori $\mathsf{Set}$ ile aynı biçimde değildir. Bölüm 3, $X$'i kuvvet kümesine göndererek $\mathsf{FinSet}^{\mathrm{op}}$'un sonlu Boole cebirleri kategorisiyle aynı biçime sahip olduğunu gösterir.
:::

::: figure fig:cat-opposite {fig=f6-cat-opposite width=0.85}
$\mathsf{3}$ kategorisi ve karşıtı. Solda: $a \colon 0 \to 1$, $b \colon 1 \to 2$ ve $b \circ a$. Sağda: her oku tersine çevrilmiş aynı nesneler; önce $b^{\mathrm{op}}$, sonra $a^{\mathrm{op}}$ bileşkesi $a^{\mathrm{op}} \circ b^{\mathrm{op}} = (b \circ a)^{\mathrm{op}}$'tir. Program, $\mathsf{3}$'ün her okunu tersine çevirmenin $2 < 1 < 0$ sıralamasının kategorisini verdiğini kontrol eder.
:::

## Dualite

Kategoriler hakkında bir önerme, nesnelerden, morfizmalardan, kaynaklardan, hedeflerden, bileşkelerden ve birimlerden kurulmuş bir önermedir. Onun *dual önermesi*, her oku tersine çevirince elde ettiğimiz önermedir: kaynaklarla hedeflerin yerlerini değiştiririz ve her $g \circ f$ bileşkesini $f \circ g$ ile değiştiririz. Örneğin:

| Önerme | Dual önerme |
| --- | --- |
| $f$ bir monomorfizmadır | $f$ bir epimorfizmadır |
| $f$ parçalanan bir monomorfizmadır | $f$ parçalanan bir epimorfizmadır |
| $f$ bir izomorfizmadır | $f$ bir izomorfizmadır |
| $r$, $m$'nin bir retraksiyonudur | $s$, $e$'nin bir kesitidir |
| $h = g \circ f$ üçgeni değişmelidir | $h = f \circ g$ üçgeni değişmelidir |

Bir $S$ önermesi, ancak ve ancak duali $\mathcal{C}$ içindeki $f$ için doğru ise $\mathcal{C}^{\mathrm{op}}$ içindeki bir $f^{\mathrm{op}}$ morfizması için doğrudur. Örneğin $f^{\mathrm{op}}$, ancak ve ancak $f$, $\mathcal{C}$'nin bir epimorfizması ise $\mathcal{C}^{\mathrm{op}}$'un bir monomorfizmasıdır, çünkü $f^{\mathrm{op}} \circ g^{\mathrm{op}} = f^{\mathrm{op}} \circ h^{\mathrm{op}}$ eşitliği $g \circ f = h \circ f$ demektir.

::: theorem thm:cat-duality (Dualite ilkesi) {lean="none: the principle speaks about all statements in the language of categories, and Lean has no object for such statements, only the opposite category itself"}
Kategoriler hakkında bir önerme her kategoride geçerliyse, onun dual önermesi de her kategoride geçerlidir.
:::

::: proof
$S$ her kategoride geçerli olsun ve $\mathcal{C}$ bir kategori olsun. O zaman $S$, $\mathcal{C}^{\mathrm{op}}$ içinde geçerlidir. $\mathcal{C}^{\mathrm{op}}$ içindeki bir önerme, $\mathcal{C}$ içindeki dual önermedir. Yani $S$'nin duali $\mathcal{C}$ içinde geçerlidir.
:::

Bu kural **dualite ilkesi**dir (duality principle). Bu yüzden yalnızca bir kategorinin aksiyomlarını kullanan her ispat iki teorem ispatlar. @thm:cat-split-iso bunu son satırında kullandı. @sec:cat-mono-epi içindeki, parçalanan bir monomorfizmanın monomorfizma olduğu ve $m' \circ m$ monomorfizma olduğunda $m$'nin de monomorfizma olduğu bilgilerinin epimorfizmalar hakkındaki dualleri, yeni bir ispat gerekmeden elde edilir. Bölüm 5'te bir limitin duali bir kolimittir, Bölüm 6'da bir sol eşleniğin duali bir sağ eşleniktir.

İlke yalnızca bütün kategorilerde doğru olan önermelere uygulanır. “$\mathsf{Set}$'in her epimorfizması parçalanır” önermesi tek bir kategori hakkındadır ve duali olan “$\mathsf{Set}$'in her monomorfizması parçalanır” önermesi, $\varnothing \to \{0\}$ dönüşümüyle yanlıştır.

## İki kategorinin çarpımı

::: definition def:cat-product-category (Çarpım kategorisi)
$\mathcal{C}$ ve $\mathcal{D}$ birer kategori olsun. $\mathcal{C} \times \mathcal{D}$ **çarpım kategorisi** (product category), nesne olarak $\mathcal{C}$ içinde $X$ ve $\mathcal{D}$ içinde $Y$ olan $(X, Y)$ ikililerine, $(X, Y) \to (X', Y')$ morfizmaları olarak da $\mathcal{C}$ içinde $f \colon X \to X'$ ve $\mathcal{D}$ içinde $g \colon Y \to Y'$ olan $(f, g)$ ikililerine sahiptir. Bileşke ve birimler her koordinatta alınır: $(f', g') \circ (f, g) = (f' \circ f, g' \circ g)$ ve $1_{(X, Y)} = (1_X, 1_Y)$.
:::

::: lean def:cat-product-category
:::

::: example ex:cat-product-category (Çarpım kategorileri)
1. $P$ ve $Q$ ön sıralamaları için $P \times Q$ çarpımı, $p \le p'$ ve $q \le q'$ olduğunda $(p, q) \le (p', q')$ olan ön sıralamanın kategorisidir.
2. $\mathsf{2} \times \mathsf{2}$ kategorisinin dört nesnesi vardır: $(0, 0)$, $(0, 1)$, $(1, 0)$ ve $(1, 1)$. Ayrıca $9$ morfizması vardır. Bu, değişmeli bir karedir: $(0, 0)$'dan $(1, 1)$'e giden iki yol tek bir morfizma verir. Yani bir $\mathcal{C}$ kategorisindeki değişmeli bir kare, $\mathsf{2} \times \mathsf{2}$'nin $\mathcal{C}$ içindeki bir resmidir.
3. $G$ ve $H$ grupları için $\mathsf{B}G \times \mathsf{B}H$, $\mathsf{B}(G \times H)$'dir.
4. $\mathsf{Grp} \times \mathsf{Set}$'in bir morfizması, bir homomorfizma ile bir fonksiyondan oluşan ikilidir. Bölüm 2, iki değişkenli dönüşümler için bu tür çarpımları kullanır; örneğin $(G, S) \mapsto$ $S \to G$ dönüşümlerinin kümesi.
:::

## Dilim kategorileri

$X$ ile indekslenmiş bir küme ailesi, bir $p \colon A \to X$ fonksiyonuyla birlikte bir $A$ kümesidir: $x$ indeksli üye, $p^{-1}(x)$ lifidir. Aileler arasındaki bir fonksiyon indeksleri korumalıdır. Dilim kategorisi bunu oklara döker.

::: definition def:cat-slice (Dilim kategorisi)
$X$, bir $\mathcal{C}$ kategorisinin bir nesnesi olsun. $\mathcal{C}/X$ **dilim kategorisi** (slice category), nesne olarak $\mathcal{C}$'nin $p \colon A \to X$ morfizmalarına sahiptir. $p \colon A \to X$'ten $q \colon B \to X$'e bir morfizma, $q \circ f = p$ koşulunu sağlayan, $\mathcal{C}$'nin bir $f \colon A \to B$ morfizmasıdır. Bileşke ve birimler $\mathcal{C}$'ninkilerdir.
:::

::: lean def:cat-slice
:::

$q \circ f = p$ koşulu bir üçgenin değişmeli olduğunu söyler (@fig:cat-slice, (a) paneli). $f$ ve $f'$, $\mathcal{C}/X$ içinde sırasıyla $p$'den $q$'ya ve $q$'dan $r$'ye giden morfizmalarsa $r \circ (f' \circ f) = (r \circ f') \circ f = q \circ f = p$ olur, yani bileşke yine $\mathcal{C}/X$'in bir morfizmasıdır.

::: example ex:cat-slice (Dilim kategorileri)
1. $\mathsf{Set}/X$, $X$ ile indekslenmiş küme aileleri kategorisidir. $p$'den $q$'ya bir $f$ morfizması, her $x$ için $p^{-1}(x)$ lifini $q^{-1}(x)$ lifine gönderir.
2. $\mathsf{Top}/X$, $X$ üzerindeki uzaylar kategorisidir. @fig:cat-slice, $t \mapsto e^{2\pi i t}$ ile $S^1$ çemberi üzerindeki $\mathbb{R}$'yi ve $z \mapsto z^2$ ile kendi üzerindeki $S^1$'i gösterir. $t \mapsto e^{\pi i t}$ dönüşümü ikisi arasında bir morfizmadır, çünkü $(e^{\pi i t})^2 = e^{2 \pi i t}$. Örtü uzayları bu kategoride yaşar.
3. Bir $P$ kısmi sıralı kümesi ve bir $x$ elemanı için $P/x$ dilimi, $P$'nin sıralamasıyla $y \le x$ elemanlarının kategorisidir. $y \to x$ yönünde en çok bir ok vardır, yani $P/x$'in bir nesnesi $x$'in altındaki bir elemandır.
4. Bir $K$ cismi için $\mathsf{CRing}/K$ dilimi, nesne olarak $K$'ye bir homomorfizması olan halkalara sahiptir. Bir $\mathbb{Z}[t] \to K$ homomorfizması, A4, @prop:pring-universal gereğince $K$'den bir eleman seçmektir.
:::

::: figure fig:cat-slice {fig=f6-cat-slice width=1}
Dilim kategorisi. (a) $p \colon A \to X$'ten $q \colon B \to X$'e bir $f$ morfizması, $q \circ f = p$ olan bir oktur. (b) $t \mapsto e^{2 \pi i t}$ ile çember üzerindeki uzay olarak doğru, çemberin üzerinde bir helis olarak çizilmiştir. (c) $z \mapsto z^2$ ile kendi üzerindeki çember. $f(t) = e^{\pi i t}$ dönüşümü (b)'den (c)'ye bir morfizmadır. Program $(e^{\pi i t})^2 = e^{2 \pi i t}$ eşitliğini birçok noktada kontrol eder.
:::

Dilim kategorisinde $1_X \colon X \to X$ nesnesi vardır ve her $p \colon A \to X$ nesnesinden ona giden tek bir morfizma vardır, yani $p$'nin kendisi. Bölüm 5 böyle bir nesneye son nesne der.

## Alt kategoriler

::: definition def:cat-subcategory (Alt kategori ve tam alt kategori)
Bir $\mathcal{C}$ kategorisinin **alt kategori**si (subcategory) $\mathcal{D}$, $\mathcal{C}$'nin nesnelerinden oluşan bir sınıf ve bunların her $X$, $Y$ çifti için bir $\mathcal{D}(X, Y) \subseteq \mathcal{C}(X, Y)$ alt kümesidir. Bunlar tek bir koşulu sağlamalıdır: $\mathcal{D}$, nesnelerinin birimlerini ve bileşkesi alınabilen morfizmalarının bileşkelerini içerir. $\mathcal{D}$'nin bütün $X$ ve $Y$ nesneleri için $\mathcal{D}(X, Y) = \mathcal{C}(X, Y)$ olduğunda **tam alt kategori**dir (full subcategory).
:::

::: lean def:cat-subcategory
:::

Alt kategori, $\mathcal{C}$'nin bileşkesine sahip bir kategoridir. Tam alt kategori yalnızca nesneleriyle belirlenir.

::: example ex:cat-subcategories (Alt kategoriler)
1. $\mathsf{Ab}$, $\mathsf{Grp}$'nin tam alt kategorisidir, çünkü değişmeli grupların homomorfizması grupların homomorfizmasıdır. $\mathsf{CRing}$, $\mathsf{Ring}$'in tam alt kategorisidir ve $\mathsf{Grp}$, $\mathsf{Mon}$'un tam alt kategorisidir.
2. $\mathsf{Haus}$, $\mathsf{Top}$'un tam alt kategorisidir ve sonlu kümeler ile aralarındaki bütün fonksiyonlardan oluşan $\mathsf{FinSet}$, $\mathsf{Set}$'in tam alt kategorisidir.
3. Kümeler ve birebir fonksiyonlar, $\mathsf{Set}$'in tam olmayan bir alt kategorisini oluşturur.
4. Bir kategorinin çekirdeği, yani nesneleri ve izomorfizmaları, kategori bir grupoit olmadıkça tam olmayan bir alt kategoridir.
5. $\mathsf{Grp}$, $\mathsf{Set}$'in bir alt kategorisi değildir. Bir grup, çarpımı olan bir kümedir, bir küme değildir. Bölüm 2 bunları çarpımı unutan bir funktörle ilişkilendirir.
:::

::: pitfall pit:cat-mono-in-subcategory (Cevap kategoriye bağlıdır)
Bir $\mathcal{D}$ alt kategorisinin bir morfizması, $\mathcal{D}$'nin epimorfizması olup $\mathcal{C}$'nin epimorfizması olmayabilir, çünkü $\mathcal{D}$'de test edilecek daha az $g$, $h$ ikilisi vardır. $\mathbb{Q} \to \mathbb{R}$ içerme dönüşümü $\mathsf{Haus}$'un bir epimorfizmasıdır, $\mathsf{Top}$'un değildir. Aynı biçimde, $\mathcal{D}$'nin nesneleri arasındaki bir $\mathcal{C}$ izomorfizması, $\mathcal{D}$ tam olmadıkça $\mathcal{D}$ içinde olmak zorunda değildir. Bir morfizmaya mono, epi ya da izo derken her zaman kategorinin adını söyleyin.
:::

::: check chk:cat-constructions
1. “$g \circ f$ bir monomorfizma ise $f$ bir monomorfizmadır” önermesinin duali nedir?
2. $\mathsf{2} \times \mathsf{3}$'ün kaç morfizması vardır?
3. $12$'nin bölenlerinin kategorisinde, $6$ üzerindeki dilimin nesnelerini listeleyin.
:::
