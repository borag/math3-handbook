---
title: Bir teorinin teoremleri
source: content/F5-computability/08-computably-enumerable/03-cenum-theories.md
source_hash: "6504b1a0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F2'de bir programın birinci mertebeden geçerli cümleleri listelediğini ispatlamıştık (@prop:henk-listable). Bu kısımda bu sonucu ve ondan çıkan iki sonucu hesaplanabilir sayılabilir kümeler diliyle yeniden ifade ediyoruz. Cümleler, @sec:inc-numbering kısmındaki gibi sayılarla kodlanır. Cümle kodlarının kümesi karar verilebilirdir. “$d$, $\sigma$ cümlesinin $\alpha_1, \dots, \alpha_n$ varsayımlarından bir türetimini kodlar” bağıntısı da karar verilebilirdir (@prop:inc-derivation-check).

::: theorem thm:cenum-theories (Teoremler hesaplanabilir sayılabilir bir küme oluşturur) {lean="none: Mathlib has no numbering of formulas and no proof system for first order logic"}
$T$, aksiyom kümesi hesaplanabilir sayılabilir olan, sonlu bir dilde bir teori olsun. O zaman sonuçlarının kümesi $\{ \sigma : T \models \sigma \}$ hesaplanabilir sayılabilirdir.
:::

::: proof
$T$'nin aksiyomu yoksa sonuçları geçerli cümlelerdir ve @prop:henk-listable bunları listeler. Aksi hâlde, @thm:cenum-equivalent-forms gereğince aksiyomlar, tam hesaplanabilir bir $g$ fonksiyonunun $g(0), g(1), \dots$ değerleridir. $R(\sigma, z)$ şunu söylesin: $z = \pi(d, n)$ ve $d$, açık varsayımları $g(0), \dots, g(n)$ arasında olan bir $\sigma$ türetimini kodlar. O zaman $R$ karar verilebilirdir. Tamlık teoremi gereğince ancak ve ancak $\exists z \, R(\sigma, z)$ ise $T \models \sigma$ olur ve bu, biçim 4'tür.
:::

Liste, $z$ tanığının büyüklüğüne, yaklaşık olarak türetimin uzunluğuna göre sıralanır. @fig:cenum-theory, Hofstadter'in MIU sisteminin teoremlerini bu biçimde listeler [@hofstadter1979]. Sistemin tek aksiyomu $\mathrm{MI}$'dır ve dört yeniden yazma kuralı vardır. Liste her teoreme sonlu zamanda ulaşır. $\mathrm{MU}$'nun eksik olduğunu hiçbir zaman söylemez. Bu soru bir değişmez gerektirir: $\mathrm{I}$ harflerinin sayısı hiçbir zaman $3$'ün katı değildir.

::: figure fig:cenum-theory {fig=f5-cenum-theory width=1.0}
MIU sisteminin teoremleri, en kısa türetimlerinin uzunluğuna göre, $0$ adımdan $3$ adıma kadar. Kurallar $x\mathrm{I} \to x\mathrm{IU}$ (1), $\mathrm{M}x \to \mathrm{M}xx$ (2), $\mathrm{III} \to \mathrm{U}$ (3) ve $\mathrm{UU} \to$ hiçbir şey (4) kurallarıdır. Bir ok, uyguladığı kuralın numarasını taşır. Sonraki düzey $14$ teorem ekler. $\mathrm{MU}$ kelimesi hiç görünmez.
:::

Church teoreminin sonlu dili için (@thm:rice-church) geçerli cümleler hesaplanabilir sayılabilirdir ve karar verilebilir değildir. Yani bunlar, hesaplanabilir sayılabilir olup kohesaplanabilir sayılabilir olmayan bir kümenin ikinci örneğidir. Geçerli olmayan cümleler, bir karşı modeli olan cümlelerdir ve onları hiçbir program listelemez.

Tam bir teori daha iyi durumdadır. Her cümle için ya cümleyi ya da değillemesini ispatlar ve bir program hangisi önce gelirse onu bekleyebilir.

::: proposition prop:cenum-complete-decidable (Tam teoriler karar verilebilirdir) {lean="none: Mathlib has no numbering of formulas and no proof system for first order logic"}
Aksiyom kümesi hesaplanabilir sayılabilir olan, sonlu bir dilde tam bir teori karar verilebilirdir: sonuçlarının kümesi karar verilebilirdir.
:::

::: proof
$C$, sonuçların kümesi olsun. @thm:cenum-theories gereğince $C$ hesaplanabilir sayılabilirdir. Tam bir teorinin bir modeli vardır (@def:dfn-complete-theory), bu yüzden hem $\sigma$'yı hem $\neg \sigma$'yı ispatlamaz. Dolayısıyla bir sayı, ancak ve ancak bir cümlenin kodu değilse ya da kodladığı $\sigma$ için $\neg \sigma$'nın kodu $C$ içindeyse $C$'nin dışındadır. Bu iki koşul hesaplanabilir sayılabilir kümeleri tanımlar, bu yüzden @prop:cenum-union gereğince $\overline{C}$ hesaplanabilir sayılabilirdir ve @thm:cenum-complement uygulanır.
:::

Bu, F2'nin @rem:dfn-complete-decidable açıklamasını sonlu bir dil için ispatlar. Tersinden okunursa, karar verilemeyen tam bir teorinin hesaplanabilir sayılabilir bir aksiyom kümesi olmadığını söyler. Doğal sayıların teorisi tamdır. Dolayısıyla hiçbir programın onu listelememesi (@exr:inc-th-not-listable), onun karar verilebilir olmadığını söyleyen önermedir. Bölüm 9 bunu durma probleminden ispatlar.

::: check chk:cenum-theories
1. Geçerli olmayan cümlelerin kümesi hesaplanabilir sayılabilir midir?
2. @fig:cenum-theory içindeki liste neden $\mathrm{MU}$'nun bir teorem olmadığını hiçbir zaman göstermez?
3. Tam bir $T$ teorisinin aksiyom kümesi hesaplanabilir sayılabilirdir. $\sigma$ girdisinde karar verici hangi iki cümleyi bekler?
:::
