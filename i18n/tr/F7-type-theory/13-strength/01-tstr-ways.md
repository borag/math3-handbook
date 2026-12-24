---
title: "Tutarlılığı ispatlamanın iki yolu"
source: content/F7-type-theory/13-strength/01-tstr-ways.md
source_hash: "039b13a3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Boş bir $\bot$ tipine sahip bir tip teorisi, hiçbir kapalı terimin $\bot$ tipine sahip olmaması hâlinde tutarlıdır. Curry-Howard eşlemesi aracılığıyla böyle bir terim, yanlışlığın bir ispatıdır. Bu kısım tutarlılığı ispatlayan iki yöntemi ve her birinin neden daha güçlü bir teori gerektirdiğini anlatır.

## Göreli tutarlılık

Gödel'in ikinci teoremi, tutarlılığın her ispatını sınırlar. Aksiyom kümesi karar verilebilir olan bir $T$ teorisi için F2'de, $T$'nin $0 = 1$ eşitliğini türetmediğini söyleyen aritmetik cümleye $\mathrm{Con}_T$ dedik.

Peano aritmetiği $\mathrm{Con}_S \to \mathrm{Con}_T$ cümlesini ispatlıyorsa, $T$ teorisi $S$ teorisine göre **göreli tutarlı** (relatively consistent) olur ya da $S$'ye göre tutarlıdır denir. O zaman $T$'deki bir çelişki, bir hesaplamayla $S$'de bir çelişki verirdi. Bir teorinin **tutarlılık gücü** (consistency strength), teorileri bu bağıntıya göre sıralar. $T$, $S$'ye göre tutarlı ise $S$ en az $T$ kadar güçlüdür. Her biri ötekine göre tutarlı ise ikisi eş tutarlıdır. $S$, $\mathrm{Con}_T$'yi ispatlıyorsa $S$, $T$'den daha güçlüdür.

::: proposition prop:tstr-second-incompleteness (Tutarlılığın ispatı daha fazlasını gerektirir) {lean="none: Mathlib does not have the second incompleteness theorem"}
$T$, aksiyom kümesi karar verilebilir olan ve Peano aritmetiğini yorumlayan tutarlı bir teori olsun. Bir $S$ teorisi $\mathrm{Con}_T$'yi ispatlıyorsa, $T$ teorisi $S$'nin ispatladığı aritmetik cümlelerden en az birini ispatlamaz. Özellikle $T$, $\mathrm{Con}_T$'yi ispatlamaz.
:::

::: proof
$T$, $S$'nin ispatladığı aritmetik cümlelerin hepsini ispatlasaydı $\mathrm{Con}_T$'yi de ispatlardı. Bu, @thm:inc-second ile çelişir. Bölüm 6'daki $\mathsf{PA}_2$ için olduğu gibi, türetilebilirlik koşulları böyle her $T$ için geçerli olduğundan teorem, aritmetiği yorumlaması aracılığıyla $T$'ye uygulanır.
:::

## Normalleşme ve modeller

@fig:tstr-two-ways iki yöntemi gösteriyor.

::: figure fig:tstr-two-ways {fig=f7-tstr-two-ways width=1.0}
Hiçbir kapalı terimin $\bot$ tipine sahip olmadığını ispatlamanın iki yolu. Solda normalleşmeyle: kapalı bir terim, $\bot$ tipinde kapalı bir normal terime indirgenirdi ve kapalı normal terimlerin biçimi bunu dışlar. Sağda bir modelle: terimin, $\bot$'yi yorumlayan kümede bir değeri olurdu ve bu küme boştur. Her yöntemin altında bir örnek ve ispatının yazıldığı teori vardır.
:::

İlk yöntem normal biçimleri kullanır. Bölüm 3, basit tipli hesabın $\bot$ tipinde kapalı bir terimi olmadığını ispatladı (@prop:cuho-consistency). Bölüm 6 aynısını F sistemi için ispatladı (@thm:girsn-consistency). Sıradaki teorem bu ispatların ortak biçimidir.

::: theorem thm:tstr-normalization-consistency (Normalleşmeden tutarlılık)
$T$, kurucusu olmayan bir $\bot$ tümevarımsal tipine sahip bir tip teorisi olsun. Şunları varsayalım:

1. tipi olan her kapalı terim bir normal biçime indirgenir;
2. indirgeme tipleri korur (özne indirgemesi);
3. tipi bir tümevarımsal tip olan kapalı bir normal terimin başında bir kurucu bulunur.

O zaman hiçbir kapalı terim $\bot$ tipine sahip değildir.
:::

::: proof
$t$, $\bot$ tipinde kapalı bir terim olsun. 1. koşul gereğince $t$ bir $t'$ normal biçimine indirgenir ve indirgeme serbest değişken eklemediği için $t'$ kapalıdır. 2. koşul gereğince $t'$ terimi $\bot$ tipindedir. 3. koşul gereğince $t'$ teriminin başı $\bot$'nin bir kurucusudur. Böyle bir kurucu yoktur, dolayısıyla böyle bir $t$ de yoktur.
:::

::: lean thm:tstr-normalization-consistency
:::

İkinci yöntem bir model kullanır. Her tipi bir küme olarak, her kapalı terimi de tipinin kümesinin bir elemanı olarak yorumlar, öyle ki kurallar geçerli kalır. $\bot$'yi boş küme olarak yorumlar. O zaman $\bot$ tipinde kapalı bir terim, $\emptyset$ kümesinin bir elemanı olurdu. @sec:tstr-set-model böyle modelleri kurar.

## Her yöntemin bedeli

@prop:tstr-second-incompleteness gereğince her yöntem, $T$'den daha fazlasını ispatlayan bir $S$ teorisi gerektirir. Normalleşmede bedel 1. koşuldadır. Peano aritmetiği, T sisteminin bütün terimlerinin normalleştiğini ispatlamaz, çünkü T sistemi, Peano aritmetiğinin tam olduğunu ispatladığı fonksiyonları ve yalnızca onları tanımlar (@thm:indt-system-t-pa). İkinci mertebeden aritmetik, F sisteminin bütün terimlerinin normalleştiğini ispatlamaz (@thm:girsn-unprovable). Bir model için bedel, evrenlerin gerektirdiği kümelerdedir. @sec:tstr-strength, Lean'in küme modelinin, ZFC'nin varlığını ispatlayamadığı erişilemez kardinaller gerektirdiğini gösterir.

::: check chk:tstr-ways
1. @thm:tstr-normalization-consistency ispatının yazıldığı $S$ teorisi neden $T$ tip teorisinin kendisi olamaz?
2. Bir $S$ teorisi $\mathrm{Con}_T$'yi ispatlıyor. $T$ teorisi $S$'ye göre tutarlı olmak zorunda mı?
:::
