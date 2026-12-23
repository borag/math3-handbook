---
title: Sol eşlenik ne zaman vardır?
source: content/F6-category-theory/07-adjoint-functor-theorems/01-aft-question.md
source_hash: "606042d2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sağ eşlenik limitleri korur (@thm:adj-preserves-limits). Bu kısım bütün limitleri koruyan ve sol eşleniği olmayan iki funktör gösterir. İkisinde de engel büyüklüktür. Kısım sonra soruyu başlangıç nesneleri hakkında bir soruya çevirir.

## Ordinaller

Ordinaller, $\alpha \le \beta$ olduğunda bir tane $\alpha \to \beta$ morfizması bulunan bir ön sıralama olan $\mathsf{Ord}$ kategorisini oluşturur. Bu, bir küme yerine bir sınıf üzerinde @def:cat-preorder tanımıdır. Nesneleri bir öz sınıf oluşturur, ama her hom-kümesinin en çok bir elemanı vardır, bu yüzden $\mathsf{Ord}$ yerel olarak küçüktür. Karşıt kategori $\mathsf{Ord}^{\mathrm{op}}$ içinde, $\beta \le \alpha$ olduğunda bir tane $\alpha \to \beta$ morfizması vardır.

Bir ön sıralamada bir diyagram üzerindeki koni, diyagramın bütün nesnelerinin altında olan bir nesnedir, çünkü bütün üçgenleri değişmelidir. Dolayısıyla bir ön sıralamada limit, diyagramın nesnelerinin en büyük alt sınırıdır. $\mathsf{Ord}^{\mathrm{op}}$ içinde en büyük alt sınır, $\mathsf{Ord}$ içinde en küçük üst sınırdır. Her $S$ ordinal kümesinin en küçük üst sınırı, bir ordinal olan $\bigcup S$'dir. Yani $\mathsf{Ord}^{\mathrm{op}}$ tamdır. Boş diyagramın limiti $0$'dır, bu da $\mathsf{Ord}^{\mathrm{op}}$ kategorisinin son nesnesidir.

$\mathbf{1}$, tek nesnesi $\ast$ ve tek morfizması olan kategori olsun. $G \colon \mathsf{Ord}^{\mathrm{op}} \to \mathbf{1}$ de bu yöndeki tek funktör olsun. Herhangi iki nesne arasında tek bir morfizma bulunduğundan, $\mathbf{1}$ içindeki her koni bir limit konisidir. Yani $G$ bütün limitleri korur.

$G$'nin bir sol eşleniği $F$ olsaydı, her $\alpha$ ordinali için bir $\mathsf{Ord}^{\mathrm{op}}(F(\ast), \alpha) \cong \mathbf{1}(\ast, \ast)$ birebir örten fonksiyonu verirdi. Böylece $F(\ast)$ nesnesinden her nesneye tek bir morfizma olurdu ve $F(\ast)$, $\mathsf{Ord}^{\mathrm{op}}$ kategorisinin bir başlangıç nesnesi olurdu. Bu, bütün $\alpha$ ordinalleri için $\alpha \le \gamma$ olan bir $\gamma$ ordinalidir. Böyle bir $\gamma$ yoktur, çünkü $\gamma < \gamma + 1$. Bu, Burali-Forti'nin argümanıdır (@thm:wo-burali-forti). Yani $G$'nin sol eşleniği yoktur. @fig:aft-question içindeki resim, her birinin bir başlangıç nesnesi olduğu sonlu kesmeleri gösterir.

Sorun şudur: $\mathsf{Ord}^{\mathrm{op}}$ kategorisinde kümelerle indislenmiş bütün diyagramların limitleri vardır, ama başlangıç nesnesi, bütün nesnelerin oluşturduğu diyagramın, yani bir öz sınıfın limiti olurdu. Eşlenik funktör teoremleri, böyle bir limiti bir küme üzerindeki limite indirgeyen bir koşul ekler.

## Tam Boole cebirleri

Bir tam Boole cebiri, her alt kümesinin bir en küçük üst sınırı ve bir en büyük alt sınırı olan bir Boole cebiridir. Tam homomorfizma, bütün en küçük üst sınırları ve bütün en büyük alt sınırları koruyan bir Boole cebirleri homomorfizmasıdır. Bunlar, bir unutkan funktör $U \colon \mathsf{CBA} \to \mathsf{Set}$ ile birlikte $\mathsf{CBA}$ kategorisini oluşturur.

$\mathsf{CBA}$ kategorisi tamdır ve $U$ limitleri korur. Bir tam Boole cebirleri ailesinin çarpımı, işlemlerin her koordinatta alındığı çarpım kümesidir. $f, g \colon A \to B$ tam homomorfizmalarının eşitleyicisi, $\{ a \in A : f(a) = g(a) \}$ kümesidir. $f$ ve $g$ tümleyenleri, bütün en küçük üst sınırları ve bütün en büyük alt sınırları koruduğundan, bu küme bunların hepsi altında kapalıdır. Yani bu küme bir tam Boole cebiridir ve içerme homomorfizması $\mathsf{CBA}$ içindeki eşitleyicidir. @thm:lim-products-equalizers gereğince bütün limitler vardır ve $U$ çarpımları ve eşitleyicileri koruduğundan limitleri korur.

$A$'nın bir tam alt cebiri, $A$ içinde tümleyenler, bütün en küçük üst sınırlar ve bütün en büyük alt sınırlar altında kapalı olan bir alt kümedir. Tam alt cebirlerin kesişimi bir tam alt cebirdir. Bu yüzden $A$'nın her $T$ alt kümesini içeren en küçük bir tam alt cebir vardır: $T$ ile üretilen tam alt cebir. Aşağıdaki teoremi 1964'te Gaifman ve Hales ispatladı [@gaifman1964; @hales1964]. İspatı uzundur ve burada vermiyoruz.

::: theorem thm:aft-gaifman-hales (Gaifman ve Hales) {lean="none: Mathlib has no free complete Boolean algebras and no theorem of Gaifman and Hales"}
Her $\kappa$ kardinali için, $\kappa$'dan fazla elemanı olan ve bir tam Boole cebiri olarak sayılabilir bir küme tarafından üretilen bir $B$ tam Boole cebiri vardır.
:::

Dolayısıyla $U$'nun sol eşleniği yoktur. $F \dashv U$ olduğunu varsayın ve $\eta \colon \mathbb{N} \to U(F(\mathbb{N}))$, $\mathbb{N}$ üzerindeki birim olsun. $\kappa = |F(\mathbb{N})|$ olsun ve $B$, @thm:aft-gaifman-hales içindeki gibi $b_0, b_1, \dots$ ile üretilen cebir olsun. $n \mapsto b_n$ fonksiyonu, bir $h \colon F(\mathbb{N}) \to B$ tam homomorfizması için $U(h) \circ \eta$ biçimindedir. $h$ tümleyenleri ve bütün en küçük üst sınırları ve en büyük alt sınırları koruduğundan, $h$'nin görüntüsü $B$'nin bir tam alt cebiridir. Bu görüntü her $b_n$'yi içerir, dolayısıyla $B$'nin tamamıdır. O zaman $|B| \le \kappa$ olur, bu bir çelişkidir.

Ordinallerde eksik olan nesne, en büyük bir ordinaldir. Burada sorun farklıdır: sayılabilir bir küme tarafından üretilen cebirlerin büyüklüğü için bir sınır yoktur. $\mathbb{N}$ üzerindeki bir serbest nesneden hepsine örten birer homomorfizma olması gerekirdi.

## Başlangıç nesneleri olarak sol eşlenikler

Örnekler nereye bakılacağını gösterir. @thm:adj-universal-arrows gereğince, bir $G \colon \mathcal{D} \to \mathcal{C}$ funktörünün sol eşleniği ancak ve ancak $\mathcal{C}$'nin her $X$ nesnesinin $G$'ye bir evrensel oku $(A, \eta)$ varsa vardır. @def:adj-universal-arrow gereğince bu, her $f \colon X \to G(Y)$ morfizmasının tek bir biçimde üzerinden çarpanlara ayrıldığı bir $\eta \colon X \to G(A)$ morfizmasıdır. Yani evrensel ok, nesneleri $X \to G(Y)$ morfizmaları olan bir kategorinin başlangıç nesnesidir. @sec:aft-general kısmı bu kategoriye $X$'in $G$ üzerindeki virgül kategorisi der.

Böylece soru şuna dönüşür: bir kategorinin başlangıç nesnesi ne zaman vardır? Başlangıç nesnesi, kategorinin birim funktörünün limitidir (@exr:aft-initial-limit). Kategori tam ve küçük olduğunda bu limit vardır. Ama @sec:aft-initial küçük ve tam bir kategorinin bir ön sıralama olduğunu gösterir, bu yüzden bu durum nadirdir. Yararlı koşul, bütün nesnelerin işini gören bir nesne kümesidir. $\mathsf{Ord}^{\mathrm{op}}$ ve $\mathsf{CBA}$ içinde böyle bir küme yoktur.

::: check chk:aft-question
1. $S = \{2, 5, \omega\}$, $\mathsf{Ord}^{\mathrm{op}}$ içinde birim morfizmalar dışında morfizması olmayan bir diyagram olsun. $S$'nin limiti nedir ve bacakları nelerdir?
2. $\mathsf{Ord}^{\mathrm{op}}$ kategorisinin $\{0, 1, \dots, n\}$ kesmesinde hangi nesne başlangıç nesnesidir, hangisi son nesnedir?
3. $f \colon A \to B$, tam Boole cebirleri arasında bir tam homomorfizma olsun. $f$'nin görüntüsü neden $B$ içindeki bütün en küçük üst sınırlar altında kapalıdır?
:::
