---
title: "Lean'in gücü"
source: content/F7-type-theory/13-strength/04-tstr-strength.md
source_hash: "7ff05eff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lean'in küme modeli, her evren için bir küme ister. Bu kısım, bu kümelerin neden erişilemez kardinallere ihtiyaç duyduğunu gösterir ve Lean'i küme teorisiyle karşılaştırır.

## Evrenler erişilemezleri gerektirir

Küme modelinin bir evreni, Lean'in kurallarına göre kapalı bir $U$ kümesi olmalıdır. $A \in U$ ise ve her $a \in A$ için $B(a) \in U$ ise $\prod_{a \in A} B(a) \in U$ olur. Ayrıca $U$ kümesi $\mathbb{N}$'yi ve elemanları üzerindeki W-tiplerini içerir. Carneiro, böyle bir kümenin bir Grothendieck evreni olduğunu ve $\lambda$ bir erişilemez kardinal olduğunda kümülatif hiyerarşinin $V_\lambda$ aşamasının bu özelliklere sahip olduğunu belirtir [@carneiro2019]. @fig:tstr-universes içindeki resim aşamaları gösterir.

::: figure fig:tstr-universes {fig=f7-tstr-universes width=1.0}
Lean'in evrenleri, kümülatif hiyerarşinin aşamaları olarak. `Prop`, iki doğruluk değerinin kümesidir. `Type 0` kümesi $V_{\kappa_0}$, `Type 1` kümesi $V_{\kappa_1}$'dir; $\kappa_0 < \kappa_1$ erişilemez kardinallerdir. $V_{\kappa_0}$ kümesinin $\kappa_0$'dan az sayıda elemanının çarpımı $V_{\kappa_0}$ içinde kalır, bu yüzden `Type 0` Π altında kapalıdır. Sonlu kümelerin $V_\omega$ aşaması yetmez, çünkü $\mathbb{N}$'yi içermez.
:::

Erişilemezlerden kaçınılamaz. Aşağıda @prop:tstr-lean-zfc ile belirtildiği gibi, Lean $\mathrm{Con}_{\mathsf{ZFC}}$'yi ispatlar. ZFC, Lean'in sağlam bir küme modeline sahip olduğunu ispatlasaydı, Lean'in ispatladığı her aritmetik cümlenin doğru olduğunu da ispatlardı. O zaman $\mathrm{Con}_{\mathsf{ZFC}}$'yi ispatlardı. ZFC tutarlıysa bu, @thm:inc-second ile çelişir. Demek ki Lean'in bir küme modeli, ZFC'nin ötesinde bir aksiyom ister.

## Werner'in teoremi

$n$ erişilemez kardinal bulunduğunu söyleyen aksiyomla birlikte ZFC'ye $\mathsf{ZFC}_n$ diyelim. Werner evrenleri $\mathrm{Type}_1$'den başlayarak numaralandırır ve $\mathrm{Prop} : \mathrm{Type}_1$ alır, yani onun $\mathrm{Type}_1$ evreni Lean'in `Type 0` evrenidir. $\mathrm{Type}_1, \ldots, \mathrm{Type}_n$ olmak üzere $n$ evrenli tümevarımsal yapılar hesabına $\mathrm{CIC}_n$ diyelim. Werner iki hiyerarşiyi her iki yönde karşılaştırdı; bunu üçüncü hâlin olmazlığı ve tip teorisine özgü iki aksiyomla, yani betimleme (TTDA) ve seçim (TTCA) aksiyomlarıyla yaptı [@werner1997].

::: theorem thm:tstr-werner (Tiplerde kümeler, kümelerde tipler, Werner'e göre) {lean="none: the statement needs models of CIC in ZFC with inaccessible cardinals, which are not defined in Lean"}
1. $\mathsf{ZFC}_{n-1}$ tutarlıysa, $n \ge 1$ için üçüncü hâlin olmazlığı, TTDA ve TTCA ile birlikte $\mathrm{CIC}_n$ de tutarlıdır.
2. Üçüncü hâlin olmazlığı, TTDA ve TTCA eklenmiş $\mathrm{CIC}_3$ içinde ZFC kodlanabilir.
:::

Teorem ispatsız verilmiştir. Madde 1, @sec:tstr-set-model kısmındaki gibi bir küme modelidir; evrenler, erişilemez kardinallerdeki $V_{\kappa}$ aşamaları olarak okunur (Werner'in Teorem 16'sı). Madde 2, bir kümeyi Aczel'in yöntemiyle iyi temelli bir ağaç olarak kodlar (@sec:tstr-weak kısmına bakın) ve Werner bunu Coq'ta denetledi (Teorem 19). Werner, kodlamanın yalnızca iki evren kullandığını, dolayısıyla bu aksiyomlarla $\mathrm{CIC}_2$'nin ZFC için yeterli olduğunu belirtir. $n$ erişilemez kardinal için Werner kodlamayı daha alt bir evrene kopyalar ve $\mathsf{ZFC}_n$'nin, üçüncü hâlin olmazlığı ve TTDA eklenmiş $\mathrm{CIC}_{n+2}$ içinde kodlanabileceğini söyler (Teorem 20). Bu sonuç bir öngörüdür: kopyanın bir erişilemez verdiğinin ispatı Coq'ta bitirilmedi. @fig:tstr-werner iki yönü gösterir.

::: figure fig:tstr-werner {fig=f7-tstr-werner width=1.0}
@thm:tstr-werner teoreminin iki yönü. Solda $\mathsf{ZFC}_0, \mathsf{ZFC}_1, \mathsf{ZFC}_2$ küme teorileri, sağda $\mathrm{CIC}_1$'den $\mathrm{CIC}_4$'e tip teorileri. $\mathsf{ZFC}_n$'den $\mathrm{CIC}_{n+1}$'e giden ok bir küme modelidir. $\mathrm{CIC}_{n+2}$'den $\mathsf{ZFC}_n$'e giden ok bir kodlamadır; Werner bunu $n \ge 1$ için öngörür. Öngörülen bu oklar geçerliyse iki merdiven iç içe geçer, dolayısıyla birleşimleri eş tutarlıdır.
:::

## Carneiro'nun Lean modeli

Carneiro, Lean 3'ün tip teorisini ayrıntılı yazdı ve küme modelini kurdu [@carneiro2019].

::: theorem thm:tstr-carneiro (Lean'in küme modeli, Carneiro'ya göre) {lean="none: the set model of Lean with strong limit cardinals is not defined in Lean"}
$\kappa_0 < \kappa_1 < \cdots$ güçlü limit kardinaller olsun ve bunların yeterince çoğu erişilemez olsun. `Prop` kümesini $\{\emptyset, \{\emptyset\}\}$, `Type u` kümesini $V_{\kappa_u}$ olarak okumak, Lean 3'ün üç aksiyomlu tip teorisindeki her türetim için sağlam bir model verir. Dolayısıyla her $n$ için $n$ erişilemez kardinal bulunduğunu söyleyen aksiyomlarla ZFC tutarlıysa Lean de tutarlıdır (Sonuç 6.8).
:::

Teorem ispatsız verilmiştir ve @thm:lkern-carneiro teoreminin 1. maddesidir. $\bot$'nin bir ispatı sonlu sayıda evren kullanır, dolayısıyla onun için sonlu sayıda erişilemez yeter. Carneiro erişilemezlerin kesin sayısını belirlemez.

::: proposition prop:tstr-lean-zfc (Lean, ZFC'den güçlüdür) {lean="none: this library has only the facts on an inaccessible cardinal, not the statement that ZFC is consistent"}
Lean, ZFC'nin tutarlılığını ispatlar. Daha kesin söylersek, $n + 2$ evrenli Lean, $\mathrm{Con}_{\mathsf{ZFC}_n}$'yi ispatlar.
:::

Önerme ispatsız verilmiştir. Carneiro bunu ileri sürer, çünkü Werner'in küme teorisi kodlaması küçük değişikliklerle Lean'de yinelenmiştir [@carneiro2019]. @thm:tstr-carneiro ile birlikte bu önerme, Lean'i @fig:tstr-opening içindeki merdivenin üzerine yerleştirir.

## Mathlib

Mathlib, kümelerin modelini Lean'in içinde kurar. `PSet.{u}` tipi, `PSet.mk` kurucusuna sahip bir yapıdır. Bu kurucu bir `α : Type u` tipini ve bir `α → PSet.{u}` fonksiyonunu alır. `PSet.{u}` ağaçlardan oluşan bir W-tipidir ve `ZFSet.{u}` onun genişleme eşitliğine göre bölümüdür. `Cardinal.IsInaccessible.univ` teoremi, `Cardinal.univ.{u, v}` kardinalinin erişilemez olduğunu söyler. Bu kardinal, daha yüksek bir evrenden bakıldığında `Type u` tipinin kardinallerinin sayısıdır. Küme modelinde bu, erişilemez $\kappa_u$'dur. @exr:tstr-lean-zfset alıştırması bu iki adı evren düzeyleriyle birlikte okur.

::: check chk:tstr-strength
1. `ZFSet.{0}` neden `Type 0` içinde değil de `Type 1` içinde bulunur?
2. @thm:tstr-werner gereğince, $\mathrm{CIC}_3$'ün bir küme modeli hangi erişilemezleri kullanır?
:::
