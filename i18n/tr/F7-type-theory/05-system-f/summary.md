---
title: Özet
source: content/F7-type-theory/05-system-f/summary.md
source_hash: "fcc98254"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- F sistemi, basit tipli λ-hesabına tip değişkenlerini, $\forall X.A$ tiplerini ve $\Lambda X.M$ ile $M\,[A]$ terimlerini ekler (@def:sysf-types, @def:sysf-typing). Tek bir terim her tip için işe yarar (@fig:sysf-opening) ve bir denetleyici her terim biçimi için tek bir kural izler (@alg:sysf-check).
- Yerine koyma, özne indirgemesi ve Church ile Rosser teoremi Bölüm 2'deki gibi geçerlidir (@prop:sysf-substitution, @thm:sysf-subject-reduction, @thm:sysf-church-rosser). Curry biçiminde, tiplenebilirlik ve tip denetimi karar verilemezdir (@thm:sysf-wells).
- F sistemi; Boolean değerleri, sayıları, çarpımları, toplamları, listeleri ve boş tipi, ne yaptıklarına göre kodlar (@def:sysf-encoding). Kodlamaların kapalı normal terimleri beklenen terimlerdir (@prop:sysf-booleans), aritmetik çalışır (@prop:sysf-numerals) ve öncel tanımlanabilir; hesaplanması $n$ ile doğrusal zaman alır (@prop:sysf-predecessor, @fig:sysf-pred).
- Mantık olarak okunduğunda F sistemi ikinci mertebeden önerme mantığıdır ve $\wedge$, $\vee$, $\bot$ ile $\exists$'i kurallarıyla birlikte tanımlar (@prop:sysf-connectives).
- $\forall X$ niceleyicisi, kendisi de dahil olmak üzere bütün tipler üzerinde değişir. Bu impredikatiflik kümelerde bir modeli olanaksız kılar (@thm:sysf-reynolds). Lean'de buna yalnızca `Prop` için izin verilir.
- Tiplerin bağıntısal yorumu soyutlama teoremini verir: her terim kendisiyle ilişkilidir (@def:sysf-relation, @lem:sysf-relation, @thm:sysf-abstraction, @fig:sysf-relation). Bunun bedava teoremleri, $\forall X.X \to X$ tipindeki bir terimin birim fonksiyon olduğunu ve $\forall X.\mathrm{List}\,X \to \mathrm{List}\,X$ tipindeki bir terimin $\mathrm{map}$ ile değişmeli olduğunu söyler (@thm:sysf-identity, @prop:sysf-map, @fig:sysf-free-theorem). Bu da bir doğal dönüşümün karesidir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\forall X.A$ | her $X$ tipinde çalışan terimlerin tipi | @sec:sysf-rules |
| $\Lambda X.M$ | bir terimin bir tip değişkeni üzerinden soyutlanması | @sec:sysf-rules |
| $M\,[A]$ | bir terimin bir tipe uygulanması | @sec:sysf-rules |
| $\operatorname{FTV}(A)$ | bir tipin ya da bir bağlamın serbest tip değişkenleri | @sec:sysf-rules |
| $\lvert M \rvert$ | bir terimin silinmesi, yani tipleri silinmiş hâli | @sec:sysf-rules |
| $\mathrm{Bool}$, $\mathrm{Nat}$, $\mathrm{List}\,A$ | kodlanmış Boolean değerler, sayılar ve listeler | @sec:sysf-encodings |
| $A \times B$, $A + B$ | kodlanmış çarpım ve toplam | @sec:sysf-encodings |
| $\bot$ | F sisteminin boş tipi, $\forall X.X$ | @sec:sysf-encodings |
| $\exists Y.A$ | kodlanmış varlıksal niceleyici | @sec:sysf-logic |
| $R : B \leftrightarrow C$ | iki tipin kapalı terimleri arasındaki bir bağıntı | @sec:sysf-parametricity |
| $[\![A]\!]\rho$ | bir tipin bir ortamdaki bağıntısal yorumu | @sec:sysf-parametricity |
| $\rho_1 A$, $\rho_2 A$ | bir tipin bir ortam altındaki iki örneği | @sec:sysf-parametricity |
