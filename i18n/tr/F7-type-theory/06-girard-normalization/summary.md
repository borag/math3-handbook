---
title: Özet
source: content/F7-type-theory/06-girard-normalization/summary.md
source_hash: "5f76c388"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Tait'in $\forall X.A$ için maddesi, bir tipin kümesini, aralarında o tipin kendisi de bulunan örneklerinin kümelerinden tanımlardı (@eq:girsn-tait-forall, @fig:girsn-circle). Saf terimleri Curry biçiminde ele almak yeterlidir (@lem:girsn-erasure).
- İndirgenebilirlik adayı, CR1, CR2 ve CR3 özelliklerini sağlayan bir terim kümesidir (@def:girsn-neutral, @def:girsn-candidate). SN en büyük adaydır, $\mathrm{N}_0$ ise en küçük adaydır. Adaylar ok altında ve boş olmayan kesişimler altında kapalıdır (@prop:girsn-sn-candidate, @prop:girsn-arrow, @prop:girsn-forall, @fig:girsn-lattice). `Least`, sonlu bir terim kümesi içinde $\mathrm{N}_0$'ı bulur.
- Bir tip bir aday olarak okunur ve $\forall X$ bütün adaylar üzerindeki kesişim olarak alınır (@def:girsn-interpretation, @thm:girsn-candidates). Tiplerde yerine koyma bu okumayla uyumludur (@prop:girsn-substitution).
- Her tipli terim, tipinin yorumunun içinde yer alır (@thm:girsn-adequacy). Bu yüzden F sisteminin her terimi güçlü normalleşendir (@thm:girsn-girard, @fig:girsn-opening). `Longest`, en uzun indirgemenin uzunluğu olan $\nu$'yü hesaplar.
- $\forall X.X$ tipine sahip kapalı bir terim yoktur. Bu nedenle ikinci mertebeden önerme mantığı tutarlıdır (@thm:girsn-consistency). İspat, bütün terim kümeleri üzerinde niceleme yapar ve ikinci mertebeden aritmetik bu teoremi ispatlayamaz (@thm:girsn-unprovable, @fig:girsn-strength).
- F sistemi, ikinci mertebeden aritmetiğin tam olduğunu ispatladığı fonksiyonları tanımlar (@thm:girsn-representable). Bunlar arasında Ackermann-Péter fonksiyonu da vardır. Bu fonksiyonun normalleşmesi, ilkel özyinelemeli bir fonksiyonla sınırlanabilecek olandan daha fazla adım gerektirir (@prop:girsn-ackermann).
- Lean'de adaylar `T → Prop` biçimindeki yüklemlerdir ve `Prop` impredikatif olduğu için hepsi üzerindeki kesişim yine böyle bir yüklemdir (@sec:girsn-lean).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Lambda(M)$ | bir terimdeki $\Lambda$ sembollerinin sayısı | @sec:girsn-failure |
| $\mathcal{C}$ | bütün indirgenebilirlik adaylarının kümesi | @sec:girsn-candidates |
| $R \to S$ | iki terim kümesinin oku | @sec:girsn-candidates |
| $\mathrm{N}_0$ | en küçük aday | @sec:girsn-candidates |
| $\rho[X \mapsto R]$ | $X$'te değiştirilmiş bir değerleme | @sec:girsn-interpretation |
| $[\![A]\!]\rho$ | bir tipin adaylarla yorumu | @sec:girsn-interpretation |
| $\mathsf{PA}_2$ | ikinci mertebeden aritmetik | @sec:girsn-consistency |
