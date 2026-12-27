---
title: Özet
source: content/D14-computational-complexity/01-time-hierarchy/summary.md
source_hash: "849589c8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathrm{DTIME}(T)$, salt okunur bir girdi şeridi ve herhangi sayıda çalışma şeridi olan bir makinenin $O(T(n))$ zamanda karar verdiği kümeleri içerir. $T(n) \geq n + 1$ için $\mathrm{TIME}(T) \subseteq \mathrm{DTIME}(T) \subseteq \mathrm{TIME}(T^2)$ olur (@prop:tihi-one-tape).
- $T(n) \geq n + 1$ ve $\varepsilon > 0$ olsun. $T$ zamanda çalışan bir makinenin yerine, en çok $(1 + \varepsilon) n + \varepsilon \, T(n) + c$ adım atan bir makine konabilir (@thm:tihi-speedup).
- Zaman kurulabilir bir sınır, saat olarak kullanılabilir (@lem:tihi-clock). $\mathrm{P}$'nin saatli makinelerden oluşan bir listesi vardır (@prop:tihi-clocked-list).
- $T$ zaman kurulabilir ise iki çalışma şeridi olan habersiz bir makine, $\mathrm{DTIME}(T)$'deki her kümeye $O(T \log T)$ zamanda karar verir (@thm:tihi-hennie-stearns). Evrensel bir makine, $M_\alpha$ makinesinin $t$ adımı için $c \, |\alpha| + c_u (1 + t \log t)$ adıma gerek duyar (@cor:tihi-universal).
- $f(n) \geq n + 1$ ise, $g$ zaman kurulabilir ise ve $f(n) \log f(n) = o(g(n))$ ise $\mathrm{DTIME}(f) \subsetneq \mathrm{DTIME}(g)$ olur (@thm:tihi-time-hierarchy). Dolayısıyla $\mathrm{P} \subsetneq \mathrm{EXP}$ olur (@cor:tihi-p-exp).
- $K_{\mathrm{EXP}}$ kümesi EXP-tamdır ve $\mathrm{P}$'de değildir (@prop:tihi-exp-complete).
- $f$ ve $g$ zaman kurulabilir ise, $f$ azalmayan ise ve $f(n + 1) = o(g(n))$ ise $\mathrm{NTIME}(f) \subsetneq \mathrm{NTIME}(g)$ olur (@thm:tihi-ntime-hierarchy). Dolayısıyla $\mathrm{NP} \subsetneq \mathrm{NEXP}$ olur (@cor:tihi-np-nexp).
- $r(m) \geq m$ koşulunu sağlayan her hesaplanabilir $r$ için, $t(n) \geq n + 1$ koşulunu sağlayan ve ardından bir aralık gelen hesaplanabilir bir $t$ vardır (@thm:tihi-gap). Her makine ve sonlu sayıda $x$ dışında bütün $x$'ler için, $x$ üzerinde $r(t(|x|))$ adım içinde duran bir çalışma $t(|x|)$ adım içinde durur. Dolayısıyla zaman hiyerarşisi teoremi, $g$'nin zaman kurulabilir olması koşulu olmadan yanlıştır.
- $\mathrm{P} = \mathrm{NP}$ ise $\mathrm{EXP} = \mathrm{NEXP}$ olur. $\mathrm{DTIME}(n^2) = \mathrm{NTIME}(n^2)$ ise $\mathrm{DTIME}(T) = \mathrm{NTIME}(T)$ eşitliği, $T(n) \geq n^2$ koşulunu sağlayan her zaman kurulabilir $T$ için geçerlidir (@prop:tihi-padding).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathrm{DTIME}(T)$ | birden çok şeridi olan bir makinenin $O(T(n))$ zamanda karar verdiği kümeler | @sec:tihi-machines |
| $M_\alpha$, $M_i$ | kodu $\alpha$ olan makine ve kodu $i$ numaralı kelime olan makine | @sec:tihi-machines |
| $\langle x, y \rangle$ | iki kelimenin tek bir kelime olarak yazılmış ikilisi | @sec:tihi-machines |
| $\operatorname{bin}(m)$, $\ell(m)$ | $m$'nin ikili yazılışı ve bu yazılışın basamak sayısı | @sec:tihi-clocks |
| $P_j$, $p_j$ | $\mathrm{P}$ için olan listedeki $j$ numaralı saatli makine ve onun zaman sınırı | @sec:tihi-clocks |
| $\nu(t)$ | $2^\nu$'nün $t$'yi böldüğü en büyük $\nu$ | @sec:tihi-universal |
| $e_i$ | $i$ bölgesinin fazlalığı | @sec:tihi-universal |
| $\mathrm{E}$, $\mathrm{EXP}$ | $2^{O(n)}$ zamanda karar verilen kümeler ve bir $p$ polinomu için $2^{p(n)}$ zamanda karar verilen kümeler | @sec:tihi-hierarchy |
| $K_{\mathrm{EXP}}$ | zamanın ikili yazıldığı sınırlı durma problemi | @sec:tihi-hierarchy |
| $\mathrm{NTIME}(T)$ | nondeterministik bir makinenin $O(T(n))$ zamanda karar verdiği kümeler | @sec:tihi-ntime |
| $\mathrm{NE}$, $\mathrm{NEXP}$ | nondeterministik bir makinenin $2^{O(n)}$ zamanda karar verdiği kümeler ve bir $p$ polinomu için $2^{p(n)}$ zamanda karar verdiği kümeler | @sec:tihi-ntime |
