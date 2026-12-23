---
title: Karar verilebilir kümeler
source: content/F5-computability/01-register-machines/06-rgm-decidable.md
source_hash: "4b1994c8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hilbert'in karar problemi, evet ya da hayır cevabı veren bir algoritma ister. Bu türden bir cevap, $1$ ve $0$ olmak üzere iki değeri olan bir fonksiyondur. Bu yüzden algoritması olan sorular, gösterge fonksiyonu hesaplanabilir olan kümelerdir. Bu kısım, bu kümeleri tanımlar ve Boole işlemleri altında kapalı olduklarını gösterir.

## Karar verilebilir kümeler

F1'den hatırlayın: $\mathbb{N}^k$ kümesinin bir $A$ alt kümesinin $\chi_A$ gösterge fonksiyonu, $A$ üzerinde $1$, $A$ dışında $0$ değerini alır. Bu, tam bir fonksiyondur.

::: definition def:rgm-decidable (Karar verilebilir küme)
$\chi_A \colon \mathbb{N}^k \to \mathbb{N}$ gösterge fonksiyonu hesaplanabilir olan bir $A \subseteq \mathbb{N}^k$ alt kümesine **karar verilebilir küme** (decidable set) denir. $k$ sayının bir özelliğine, bu özelliği taşıyan demetlerin kümesi karar verilebilir olduğunda karar verilebilir yüklem denir.
:::

::: lean def:rgm-decidable
:::

Yani her $x$ girdisinde duran ve $x \in A$ ise $R_0$ içinde $1$, $x \notin A$ ise $0$ bırakan bir program varsa $A$ karar verilebilirdir. Böyle bir program $A$'ya karar verir. Karar verilebilir kümelere hesaplanabilir küme ya da özyinelemeli küme de denir.

Her sonlu küme karar verilebilirdir: bir program, $\mathrm{dec}$'i $0$ için bir test olarak kullanarak girdiyi sırayla her elemanla karşılaştırabilir. Çift sayılar kümesi karar verilebilirdir: paketteki IsEven programı, $x$'in her birimi için $R_0$'ı bir kez $1$ ile $0$ arasında çevirir. Asal sayılar kümesi karar verilebilirdir: IsPrime makro programı $d = 2, \dots, x - 1$ bölenlerini dener, her biri için Rem'i çağırır ve biri $x$'i böler bölmez $0$ döndürür. Açılımı $73$ komuttan oluşur. $x < y$ olan $(x, y)$ ikililerinin kümesi de karar verilebilirdir, çünkü ancak ve ancak $(x + 1) \mathbin{\dot -} y = 0$ ise $x < y$ olur.

## Boole işlemleri altında kapalılık

::: theorem thm:rgm-decidable-closure (Karar verilebilir kümelerin kapalılığı) {lean="none: the proof needs the macros, which this library has not stated yet"}
$A$ ve $B$, $\mathbb{N}^k$ kümesinin karar verilebilir alt kümeleri olsun. O zaman $\mathbb{N}^k \setminus A$ tümleyeni, $A \cup B$ birleşimi ve $A \cap B$ kesişimi karar verilebilirdir.
:::

::: proof
$P_A$ ve $P_B$, $\chi_A$ ve $\chi_B$'yi hesaplayan programlar olsun. Üç kümenin gösterge fonksiyonları şunlardır:
$$ \chi_{\mathbb{N}^k \setminus A} = 1 \mathbin{\dot -} \chi_A, \qquad \chi_{A \cap B} = \chi_A \cdot \chi_B, \qquad \chi_{A \cup B} = 1 \mathbin{\dot -} \big( (1 \mathbin{\dot -} \chi_A)(1 \mathbin{\dot -} \chi_B) \big). $$
Her biri $\chi_A$, $\chi_B$, $1$ sabiti, kesik çıkarma ve çarpmanın bir bileşkesidir. Bunlar hipotez gereğince ve @sec:rgm-computable kısmındaki programlar sayesinde hesaplanabilirdir. Bu yüzden bileşkeler @prop:rgm-macro gereğince hesaplanabilirdir. $\chi_A$ ve $\chi_B$ tam olduğu için bileşkeler de tamdır.
:::

Örneğin tek sayı olan asalların kümesi karar verilebilirdir, çünkü asallar kümesinin çift sayıların tümleyeniyle kesişimidir. Tümevarımla, karar verilebilir kümelerin sonlu birleşimleri ve kesişimleri de karar verilebilirdir. Sonsuz bir birleşim karar verilebilir olmak zorunda değildir: $\mathbb{N}$'nin her alt kümesi, karar verilebilir olan tek elemanlı kümelerin birleşimidir ve @sec:rgm-counting kısmı, $\mathbb{N}$'nin alt kümelerinin çoğunun karar verilebilir olmadığını gösterir.

## Dizgi kümeleri ve formül kümeleri

$\{ 1, \dots, b \}$ üzerindeki bir dizgi kümesi, @prop:rgm-strings önermesindeki $\operatorname{str}_b(w)$ kodlarının kümesi karar verilebilir olduğunda karar verilebilirdir. O önermenin 3. maddesine göre, @sec:rgm-coding kısmındaki kodlar arasındaki seçim, hangi kümelerin karar verilebilir olduğunu değiştirmez.

F2'deki önerme mantığının formülleri, $p_1, p_2, \dots$ değişkenleri bir $p$ harfi ve ardından indisin rakamlarıyla yazıldığında, sonlu bir alfabe üzerindeki dizgilerdir. Doğruluk tablosu algoritması (@alg:plf-truth-table), bir formülü $2^n$ doğruluk atamasının her birinde (@def:plf-truth-assignment) değerlendirerek (@alg:plf-eval) onun bir totoloji olup olmadığını sonlu sayıda adımda kontrol eder. Adımları sonlu dizgiler ve tablolar üzerinde işler, bunların kodları vardır. Bu yüzden algoritma kodlar üzerinde bir program olarak yazılabilir ve totolojiler kümesi karar verilebilirdir. Bu programı ayrıntılı yazmak uzundur ve Bölüm 4'ün Church-Turing tezi bunu atlamamıza izin verir. Aynısı, formül olan dizgiler kümesi ve F2'nin türetimleri (@prop:inc-derivation-check) için de geçerlidir.

## Cevap olarak durmak

Bir program, $1$ ya da $0$ yerine durarak ya da sonsuza dek çalışarak cevap verebilir. Paketteki HaltsIfEven programı, $x$ üzerinde ancak ve ancak $x$ çiftse durur:
$$ 1\ \mathrm{dec}(1, 4), \quad 2\ \mathrm{dec}(1, 5), \quad 3\ \mathrm{dec}(2, 1), \quad 4\ \mathrm{halt}, \quad 5\ \mathrm{dec}(2, 5). $$
Karar verilebilir bir küme için bu cevap daha zayıf değildir: $A$'ya karar veren bir $P_A$ programından yola çıkarak
$$ 1\ R_0 \leftarrow P_A(R_1, \dots, R_k), \quad 2\ \mathrm{dec}(0, 4), \quad 3\ \mathrm{halt}, \quad 4\ \mathrm{goto}\ 4 $$
makro programı bir $x$ girdisinde ancak ve ancak $x \in A$ ise durur. Karşıtı geçerli değildir ve bu, cildin Kesim II'nin konusudur. Ancak ve ancak girdi $A$'nın elemanıysa duran bir program, sonlu sayıda adımda evet cevabını verir ama hayır cevabı hiç gelmez. @sec:rgm-algorithms kısmındaki türetimler üzerinden arama bu türdendir. Bir programın tam olarak elemanlarında durduğu kümeler, Bölüm 8'in hesaplanabilir sayılabilir kümeleridir ve Bölüm 6'nın durma problemi, karar verilebilir olmayan böyle bir kümedir.

::: check chk:rgm-decidable
1. $\mathbb{N}$'nin boş alt kümesi karar verilebilir mi? $\mathbb{N}$ karar verilebilir mi?
2. Tümleyeni sonlu olan sonsuz bir karar verilebilir küme ve tümleyeni sonsuz olan sonsuz bir karar verilebilir küme verin.
3. Bir program, $x$ asal olduğunda $R_0$ içinde $5$, aksi hâlde $0$ bırakarak $x$ üzerinde duruyor. Bu program, @def:rgm-decidable anlamında asallara karar verir mi? Asallar kümesi karar verilebilir mi?
:::
