---
title: "F sisteminin güçlü normalleşmesi"
source: content/F7-type-theory/06-girard-normalization/index.md
source_hash: "29a56d6c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2, Tait yöntemiyle basit tipli bir terimin her indirgemesinin durduğunu ispatladı. Bölüm 5 aynı soruyu F sistemi için açık bıraktı ve oradaki üç sonuç cevabı bekliyor. Bunlar şunlardır: $\mathrm{Bool}$ tipindeki kapalı terimler $\mathrm{true}$ ve $\mathrm{false}$ terimleridir, $\forall X.X$ tipinin kapalı bir terimi yoktur ve bu yüzden ikinci mertebeden önerme mantığı tutarlıdır. Bu bölüm Girard'ın teoremini ispatlar: F sisteminin her terimi güçlü normalleşendir. İspat Tait'in planını izler, yalnızca bir değişiklik yapar. Bir tip, üç kapanış özelliğine sahip bir terim kümesi olarak, yani bir indirgenebilirlik adayı olarak okunur ve $\forall X.A$ tipi bütün adaylar üzerindeki kesişim olarak okunur (@fig:girsn-opening).

::: figure fig:girsn-opening {fig=f7-girsn-opening width=1.0}
Bölümün planı beş kutuda. İndirgenebilirlik adayları (@sec:girsn-candidates) tiplerin yorumunu verir (@sec:girsn-interpretation). Yeterlilik, her tipli terimi tipinin yorumuna koyar ve böylece terim güçlü normalleşendir (@sec:girsn-girard). Tutarlılık bundan çıkar (@sec:girsn-consistency). Son kutu bedeldir: ispat bütün terim kümeleri üzerinden niceleme yapar, bu yüzden ikinci mertebeden aritmetik onu yürütemez.
:::

Bu değişikliğin bir bedeli vardır. Tanım bütün terim kümeleri üzerinden niceleme yapar, bu yüzden ispat ikinci mertebeden aritmetiğin verdiğinden daha fazla matematik kullanır ve Gödel'in ikinci eksiklik teoremi gereğince daha azını kullanamaz. Aynı güç, F sisteminin neyi hesapladığında da görünür: ikinci mertebeden aritmetiğin tam olduğunu ispatladığı her fonksiyon, bunların arasında Ackermann-Péter fonksiyonu da, F sisteminde hesaplanır. `examples/F7/girsn` Go paketi, bir terimin en uzun indirgemesinin uzunluğunu bir önbellek tablosuyla hesaplar ve bir adayın koşullarını sonlu terim kümeleri üzerinde test eder. Lean bu koşulları `Prop` evreninden yüklemler olarak yazar ve `Prop`'un impredikatifliği ispatın yürümesini sağlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Tait'in indirgenebilirlik tanımında neden $\forall X.A$ için bir durum olmadığını söylemek;
- CR1, CR2 ve CR3 koşullarını ifade etmek, bir terim kümesi üzerinde test etmek ve en küçük adayı bulmak;
- bir tipin adaylarla yorumunu tanımlamak ve yerine koyma özelliğini ispatlamak;
- F sisteminin her teriminin güçlü normalleşen olduğunu ispatlamak ve ikinci mertebeden önerme mantığının tutarlılığını çıkarmak;
- ispatın neden ikinci mertebeden aritmetikte yapılamayacağını açıklamak ve Ackermann-Péter fonksiyonunu F sisteminde tanımlamak;
- bir adayın koşullarını Lean'de yazmak ve bunlarda `Prop`'un nerede impredikatif olduğunu söylemek.

## Ön koşullar

Bölüm 2'den Tait yöntemine (@sec:stlc-tait), yani $\mathrm{Red}_A$ kümelerine, CR1, CR2 ve CR3 koşullarına (@prop:stlc-reducible-sn) ve soyutlamalar üzerindeki lemmaya (@lem:stlc-abstraction) ihtiyacınız var. Bölüm 5'ten F sisteminin Church ve Curry biçimindeki kurallarına (@def:sysf-typing), silmeye ve kodlamaların kapalı normal terimlerine (@prop:sysf-booleans) ihtiyacınız var. Bölüm 1'den güçlü normalleşen terimlere ve $\nu(M)$ değerine (@def:ulc-normalizing) ihtiyacınız var. F2'den ikinci eksiklik teoremine (@thm:inc-second), F5'ten Ackermann-Péter fonksiyonuna (@def:prec-ackermann) ihtiyacınız var.
