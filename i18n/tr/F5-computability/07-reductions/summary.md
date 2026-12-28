---
title: Özet
source: content/F5-computability/07-reductions/summary.md
source_hash: "33925789"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $A$ kümesinden $B$ kümesine bir çok-bir indirgeme $f$, tam ve hesaplanabilir bir fonksiyondur ve $x \in A \iff f(x) \in B$ sağlanır. Bir-bir indirgeme ise birebir olan bir çok-bir indirgemedir (@def:rice-many-one, @fig:rice-reduction). İndirgemeler bileşke altında kapalıdır ve karar verilebilirlik indirgeme boyunca aşağı iner, bu yüzden karar verilemezlik yukarı çıkar (@prop:rice-transitive, @prop:rice-down). $K$ ile $K_0$ birbirine indirgenir (@prop:rice-k-k0).
- Tamlık, denklik, $0$ üzerinde durma, boşluk ve sabit $0$ fonksiyonu olma, karar verilemez; bu, s-m-n teoremiyle kurulan tek bir programla ispatlanır (@prop:rice-totality, @prop:rice-equivalence).
- Rice teoremi: $\emptyset$ ve $\mathbb{N}$ dışındaki her indis kümesi karar verilemez. Bir programın metnine ya da çalışma süresine ilişkin özellikler bu teoremin kapsamında değildir (@def:rice-index-set, @thm:rice-rice, @fig:rice-rice).
- Post eşleme problemi karar verilemez: bir makinenin örneğinde ancak ve ancak çalışma durursa bir eşleşme vardır. Tek harfli alfabede problem karar verilebilir (@def:rice-pcp, @lem:rice-pcp-run, @thm:rice-pcp, @prop:rice-pcp-unary, @fig:rice-pcp, @fig:rice-pcp-from-tm).
- Yarı gruplar için kelime problemi karar verilemez; bu, bir makinenin deterministik Thue sistemiyle ispatlanır. Sonlu sunulmuş bazı grupların kelime problemi ile döşeme problemi de karar verilemez, ama bu iki olgu ispatsız ifade edilir (@def:rice-thue-system, @thm:rice-word-semigroups, @thm:rice-word-groups, @thm:rice-tiling, @fig:rice-thue, @fig:rice-wang).
- Church teoremi: bir makinenin çalışması, ancak ve ancak makine durursa geçerli olan birinci mertebeden bir cümledir. Bu yüzden geçerlilik karar verilemez (@prop:rice-tableau-sentence, @thm:rice-church, @fig:rice-tableau).
- $3 \times 3$ tam sayı matrislerinin ölümlülüğü ve Hilbert'in onuncu problemi karar verilemez. Birincisi ispatsız ifade edilir, ikincisini Bölüm 13 ispatlar. Her tek sorunun bir cevabı vardır; eksik olan, bütün sorulara birden uyan bir yöntemdir (@thm:rice-mortality, @fig:rice-mortality).

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $A \le_m B$ | $A$, $B$'ye çok-bir indirgenebilir | @sec:rice-reductions |
| $A \le_1 B$ | $A$, $B$'ye bir-bir indirgenebilir | @sec:rice-reductions |
| $\mathrm{Tot}$ | tam fonksiyonların indisleri | @sec:rice-programs |
| $\mathrm{Eq}$ | aynı fonksiyonun indis ikilileri | @sec:rice-programs |
| $E$ | boş fonksiyonun indisleri | @sec:rice-programs |
| $\mathrm{PCP}$ | eşleşmesi olan eşleme problemi örnekleri | @sec:rice-pcp |
| $D_{M, w}$ | bir $M$ makinesinin $w$ girdisi üzerindeki örneği | @sec:rice-pcp |
| $T_M$ | bir $M$ makinesinin yarı Thue sistemi | @sec:rice-word |
| $x \sim y$ | $x$ ile $y$ bir Thue sisteminde denktir | @sec:rice-word |
| $\sigma_w$ | $w$ üzerindeki çalışmayı anlatan cümle | @sec:rice-church |
