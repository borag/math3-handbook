---
title: "Özet"
source: content/G13-schemes/07-proj/summary.md
source_hash: "5e35fb14"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\operatorname{Proj} S_\bullet$'nin noktaları, $S_+$'yı içermeyen homojen asallardır. Pozitif dereceli homojen $f$ için $D_+(f)$, halkası derecesi $0$ olan kesirlerin $S_{(f)}$ halkası olmak üzere afindir (@thm:prj-proj).
- Proj, $S_0$ üzerinde her zaman ayrılmıştır, ama her zaman kuazi kompakt değildir (@prop:prj-separated). $1$ derecesindeki bir polinom halkası için $\mathbb{P}^n_A$'dır (@prop:prj-projective-space).
- Bir $d$ derecesinin katları aynı Proj'u verir (@prop:prj-veronese). $\mathbb{P}(1, 1, 2)$, $\mathbb{P}^3$'te bir konidir (@prop:prj-weighted).
- $S_\bullet$, derecesi $1$ olan sonlu sayıda elemanla üretiliyorsa kapalı alt şemalar doygun homojen ideallere karşılık gelir (@thm:prj-saturation).
- Dereceli halkaların homomorfizmaları açık kümeler üzerinde morfizmalar verir (@prop:prj-maps) ve Proj taban değişimiyle değişmelidir (@prop:prj-base-change).
- $\mathbb{P}^n_S \to S$ hastır (@thm:prj-space-proper). $V_+(I)$'nın görüntüsü $I^{\mathrm{sat}} \cap A$'nın ve belirli minörlerin sıfır kümesidir (@thm:prj-elimination).
- Bir projektif morfizma, $\mathbb{P}^n_S$'ye bir kapalı daldırma ve ardından izdüşümdür (@def:prj-projective). Projektif morfizmalar hastır (@thm:prj-projective-proper). Bunların taban değişimleri ve, Segre gömmesiyle, bileşkeleri projektiftir (@prop:prj-segre).
- $I$ boyunca patlatma, parçaları $\operatorname{Spec} A[I/f]$ olan $\operatorname{Proj} A[It]$'dir ve bu parçalar üzerinde $I$, $f$ ile üretilir (@prop:prj-blow-up-pieces). Bir varyetenin bir noktasında bu, G7'nin patlatmasıdır (@prop:prj-blow-up-g7).
- Kuazi projektif ve has birlikte projektif demektir (@prop:prj-quasi-proper). Noether bir taban üzerinde sonlu tipli, ayrılmış her şemanın üzerinde, yoğun bir açık küme üzerinde ona izomorf olan kuazi projektif bir şema vardır (@thm:prj-chow). Has şemalar projektif olmak zorunda değildir (@ex:prj-hironaka).
- Yok etme doygunlaştırmaları hesaplar ve bunlar iki idealin aynı alt şemayı tanımlayıp tanımlamadığını belirler (@alg:prj-saturate).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $S_\bullet$ | parçaları $S_n$, $n \ge 0$ olan bir dereceli halka | @sec:prj-proj |
| $S_+$ | ilgisiz ideal, $n \ge 1$ olan $S_n$'lerin toplamı | @sec:prj-proj |
| $\operatorname{Proj} S_\bullet$ | $S_+$'yı içermeyen homojen asalların şeması | @sec:prj-proj |
| $D_+(f)$, $V_+(I)$ | $f \notin \mathfrak{p}$ olan, $I \subseteq \mathfrak{p}$ olan $\mathfrak{p}$ noktaları | @sec:prj-proj |
| $S_{(f)}$ | $S_f$'nin derecesi $0$ olan parçası | @sec:prj-proj |
| $\mathbb{P}_A(a_0, \dots, a_n)$ | ağırlıklı projektif uzay | @sec:prj-examples |
| $S_\bullet^{(d)}$ | $n$ derecesinde $S_{nd}$ olan dereceli halka | @sec:prj-examples |
| $I^{\mathrm{sat}}$ | $I$'nın doygunlaştırması | @sec:prj-examples |
| $\operatorname{Bl}_Z X$ | $X$'in $Z$ boyunca patlatması | @sec:prj-blow-up |
| $A[I/f]$ | $A_f$'nin, $A$ ve $a \in I$ olan $a/f$'ler ile üretilen alt halkası | @sec:prj-blow-up |
| $(I : x_i^\infty)$ | bir $N$ için $x_i^NF \in I$ olan $F$'ler | @sec:prj-computing |
