---
title: Bir kategori ne kadar büyüktür?
source: content/F6-category-theory/01-categories/07-cat-size.md
source_hash: "942f65fe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@def:cat-category, nesnelerden oluşan bir sınıf ve herhangi iki nesne arasında bir morfizma kümesi istemişti. Bu kısım sınıf ile küme arasındaki farkı açıklar ve kitabın geri kalanında kullanılacak kuralı belirler. Dikkatli olmamızın nedeni, F3'ün ilk bölümünde karşılaşılan Russell paradoksudur.

## Set kategorisinin nesneleri bir küme oluşturmaz

::: proposition prop:cat-no-set-of-sets (Kümeler bir küme oluşturmaz)
$\mathsf{Set}$ kategorisinin nesneleri bir küme oluşturmaz. Aynısı $\mathsf{Grp}$, $\mathsf{Ring}$, $\mathsf{Vect}_K$ ve $\mathsf{Top}$ için de geçerlidir.
:::

::: proof
$\mathsf{Set}$ kategorisinin nesneleri bütün kümelerdir ve hiçbir küme her kümeyi içermez (F3, @thm:zfc-no-universal-set). $\mathsf{Grp}$ için, her $S$ kümesi tek elemanlı $\{S\}$ kümesi üzerinde aşikâr bir grup verir. Bu gruplar bir küme oluştursaydı, onların altında yatan kümelerin birleşimi de bir küme olurdu. Bu birleşim, $S \in \{S\}$ olduğundan her $S$ kümesini içerirdi ve bu yine imkânsızdır. Öbür kategorilerde ispat aynıdır; yalnızca $\{S\}$ üzerindeki aşikâr halka, sıfır uzayı ve tek noktalı uzay kullanılır.
:::

::: lean prop:cat-no-set-of-sets
:::

Demek ki $\operatorname{ob} \mathsf{Set}$ bir öz sınıftır (F3, @def:zfc-class). Bir sınıf bir formülle verilir ve üyelerinden söz edebiliriz, ama onu bir kümede toplayamayız ya da kuvvet kümesini alamayız. Bu yüzden $\mathsf{Set}$ gibi bir kategori, bir grup gibi yapılı bir küme değildir. Bir hom-kümeleri ailesi olan bir nesneler sınıfıdır.

## Küçük ve yerel olarak küçük

::: definition def:cat-small (Küçük ve yerel olarak küçük kategoriler)
Nesneleri bir küme oluşturan $\mathcal{C}$ kategorisine **küçük kategori** (small category) denir. Her $\mathcal{C}(X, Y)$ hom-kümesi bir küme ise $\mathcal{C}$ kategorisine **yerel olarak küçük kategori** (locally small category) denir. Küçük olmayan kategoriye *büyük* denir.
:::

::: lean def:cat-small
:::

@def:cat-category zaten her $\mathcal{C}(X, Y)$'nin bir küme olmasını ister, bu yüzden bu kitaptaki her kategori yerel olarak küçüktür. Hom-kümeleri olarak sınıflara izin veren kitaplar bizim kategorilerimize yerel olarak küçük der ve bunun önemli olduğu yerlerde bu sözcüğü ekler.

::: example ex:cat-size (Büyüklükler)
1. @sec:cat-small içindeki kategoriler küçüktür: $\mathsf{B}M$'nin tek bir nesnesi vardır, bir ön sıralamanın kategorisinin nesneleri onun elemanlarıdır ve $\mathrm{Mat}_K$'nin nesneleri $0, 1, 2, \dots$ sayılarıdır.
2. $\mathsf{Set}$, $\mathsf{Grp}$, $\mathsf{Ring}$, $\mathsf{Vect}_K$, $\mathsf{Mod}_R$ ve $\mathsf{Top}$ büyük ve yerel olarak küçüktür. $X$ ve $Y$ kümeleri için $X \to Y$ fonksiyonları, $X \times Y$ kümesinin kuvvet kümesinin bir alt kümesini, yani bir küme oluşturur. Homomorfizmalar ve sürekli dönüşümler de onun alt kümeleridir.
3. $\mathsf{FinSet}$ büyüktür, çünkü tek elemanlı her $\{S\}$ kümesi sonlu bir kümedir. $\{0, 1, \dots, n - 1\}$ sonlu kümeleri ve aralarındaki bütün dönüşümler, $\mathsf{FinSet}$'in küçük bir tam alt kategorisini oluşturur. Bölüm 3, bu alt kategorinin $\mathsf{FinSet}$ ile aynı biçime sahip olduğunu gösterir.
4. $\mathcal{C}$ küçükse $\mathcal{C}^{\mathrm{op}}$, küçük bir $\mathcal{D}$ için $\mathcal{C} \times \mathcal{D}$, $\mathcal{C}/X$ dilimleri ve $\mathcal{C}$'nin her alt kategorisi küçüktür.
:::

Küçük kategoriler, Bölüm 2'deki funktörler morfizma olmak üzere kendi başlarına bir kategori oluşturur. Bu kategori büyüktür. Bütün kategorilerin kategorisi kendisini bir nesne olarak içerirdi ve bütün kümelerin kümesiyle aynı paradoksa çarpardı. Bu yüzden kitap şu kuralı kullanır.

1. Her kategori yerel olarak küçüktür.
2. Her diyagram küçüktür: Bölüm 5 bir diyagramın limitini aldığında, diyagramın nesneleri bir küme, morfizmaları da bir kümedir.
3. Nesneleri kategori olan bir kategorinin nesneleri küçük kategorilerdir.

## Evrenler

Bu kural işe yarar ama bir yerde elverişsizdir. Bölüm 4, $\mathcal{C}^{\mathrm{op}}$'tan $\mathsf{Set}$'e funktörlerin kategorisini inceler ve Bölüm 2 genel olarak funktör kategorileri kurar. $\mathcal{C}$ büyükse böyle bir kategorinin hom-kümeleri öz sınıf olabilir. Çıkış yollarından biri, bütün kümelerin evreni gibi davranan büyük bir küme içinde çalışmaktır.

*Grothendieck evreni* (Grothendieck universe), $\mathbb{N}$'yi içeren ve küme teorisinin işlemleri altında kapalı olan bir $U$ kümesidir. Yani $U$'nun üyelerinin elemanları, ikilileri, kuvvet kümeleri ve $U$'nun bir üyesiyle indekslenmiş ailelerin birleşimleri yine $U$'dadır. F3 bu tür kümelerin kaynağını verdi. $\kappa$ erişilemez bir kardinalse (F3, @def:cum-inaccessible) $V_\kappa$, ZFC'nin bir modelidir (F3, @thm:cum-inaccessible-model) ve bir evrendir. Bir $U$ evreni seçin ve $U$'nun üyesi olan kümeye *küçük* deyin. O zaman $\mathsf{Set}$, nesneleri $U$ kümesini oluşturan küçük kümelerin kategorisi anlamına gelebilir. Kitaptaki her yapı kümelerin içinde kalır ve bütün küçük şeylerin kategorileri bir düzey yukarıda birer küme olur.

Bunun bedeli ZFC'nin ötesinde bir aksiyomdur: ZFC erişilemez bir kardinalin var olduğunu ispatlamaz. Grothendieck her kümenin bir evrenin üyesi olduğu aksiyomunu kabul etti. Bu kitaptaki teoremlerin çoğu onu gerektirmez ve yukarıdaki kural yeter. Evrenleri yalnızca, bir yapının aksi hâlde sınıfların dışına çıkacağı yerlerde adlandırırız.

## Lean'de evrenler

Lean'de de aynı sorun vardır ve evren düzeyleriyle çözülür (F3, @def:stl-universe-level). Her tip bir `Type u` evreninde yaşar ve `Type u : Type (u + 1)` olur. Mathlib'in kategori tanımında iki evren düzeyi vardır:

1. `C` nesneleri bir `C : Type u` tipi oluşturur;
2. her `X ⟶ Y` hom-kümesi `Type v` içinde bir tiptir.

`Category.{v} C`, hom-kümeleri `Type v` içinde olan `C` üzerindeki kategori yapılarının sınıfıdır. `SmallCategory C`, `C : Type u` için $v = u$ durumudur: hom-kümeleri, küçük bir kategoride olduğu gibi nesnelerle aynı evrende yaşar. `LargeCategory C`, `C : Type (u + 1)` ve hom-kümeleri `Type u` içinde olan durumdur; `Type u` içindeki bütün tiplerin kategorisi, yani $\mathsf{Set}$'in Lean biçimi böyledir. Böylece Lean'in evren düzeyleri, her boyut için bir düzeyle, $U$ evreninin rolünü oynar. Bölüm 13, Mathlib'in kategori teorisindeki evren düzeylerine geri döner.

::: pitfall pit:cat-size-paradox (Her topluluk kitabın bir kategorisi değildir)
“Bütün kategorilerin kategorisi” ve “$\mathsf{Set}$'in nesnelerinin kümesi” diye bir şey yoktur. Bir yapı bir kategorinin nesnelerine bir küme olarak ihtiyaç duyarsa kategorinin küçük olduğunu kontrol edin ya da bir evren seçin. Bir Lean ispatı evren düzeyleriyle ilgili bir hatayla başarısız olursa aynı sorun Lean biçiminde ortaya çıkmıştır.
:::

::: check chk:cat-size
1. $\mathbb{R}$'nin açık kümelerinin kategorisi küçük müdür?
2. $M$, bütün $\mathbb{R} \to \mathbb{R}$ dönüşümlerinin monoidi olsun. $\mathsf{B}M$ küçük müdür?
3. $\mathsf{Vect}_{\mathbb{R}}$ neden yerel olarak küçüktür?
:::
