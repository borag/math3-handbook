---
title: "Özet"
source: content/A15-finite-group-theory/07-fitting-subgroups/summary.md
source_hash: "06e9f4ce"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Nilpotent iki normal alt grubun çarpımı nilpotenttir (@thm:gfit-fitting). Demek ki her sonlu grubun bir en büyük nilpotent normal alt grubu $F(G)$ vardır ve bu, $O_p(G)$ $p$-özlerinin çarpımıdır.
- $F(G)$, bütün baş çarpanları merkezleyen elemanların kümesidir (@thm:gfit-chief). Çözülebilir bir grupta kendi merkezleyenini içerir (@thm:gfit-solvable). Ayrıca $F(G/\Phi(G)) = F(G)/\Phi(G)$'dir (@prop:gfit-frattini).
- İki altnormal alt grup, altnormal bir alt grup üretir (@thm:gfit-join). Baer teoremi: ancak ve ancak $x$ ile $x$'in her eşleniği nilpotent bir grup üretiyorsa $x \in F(G)$'dir (@thm:gfit-baer).
- Farklı bileşenler birbiriyle değişmelidir ve $E(G)$ onların çarpımıdır (@thm:gfit-layer).
- $F^*(G) = E(G)F(G)$, her sonlu grupta kendi merkezleyenini içerir (@thm:gfit-bender). Her baş çarpan üzerinde bir iç otomorfizma olarak etki eden elemanların kümesidir (@thm:gfit-inner).
- $G$, $p$-çözülebilir ve $O_{p'}(G) = 1$ ise $C_G(O_p(G)) \le O_p(G)$'dir (@thm:gfit-hall-higman). $p$-çözülebilir bir $G$ grubunun bir $R$ $p$-alt grubu için $O_{p'}(N_G(R)) \le O_{p'}(G)$'dir (@thm:gfit-local-core).
- $G$, ancak ve ancak $F^*(G)$ değişmeli olmayan basit bir grup ise hemen hemen basittir (@prop:gfit-almost-simple). Değişmeli olmayan sonlu bir basit $T$ grubu için $\operatorname{Aut}(T^k) \cong \operatorname{Aut}(T) \wr S_k$'dir (@thm:gfit-power).
- $n \ne 2, 6$ için $S_n$'nin her otomorfizması içtir ve $\operatorname{Aut}(S_n) \cong S_n$'dir (@thm:gfit-aut-symmetric). $n = 6$ için altı total bir dış otomorfizma verir ve $|\operatorname{Aut}(S_6)| = 1440$'tır (@thm:gfit-s6).
- Çözülebilir radikalin üzerinde değişmeli olmayan basit grupların bir çarpımı, bunların dış otomorfizmalarının bir kısmı ve bir permütasyon grubu yer alır (@thm:gfit-radical-series).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $O_p(G)$ | sonlu bir $G$ grubunun $p$-özü, yani en büyük normal $p$-alt grubu | @def:gfit-core |
| $F(G)$ | Fitting alt grubu, yani en büyük nilpotent normal alt grup | @def:gfit-fitting |
| $E(G)$ | katman, yani bileşenlerin çarpımı | 7.4 |
| $F^*(G)$ | $E(G)F(G)$ genelleştirilmiş Fitting alt grubu | @def:gfit-generalized |
| $O_{p'}(G)$ | mertebesi $p$ ile aralarında asal olan en büyük normal alt grup | 7.6 |
| $O_{p',p}(G)$ | $O_p(G/O_{p'}(G))$'nin $G$'deki ters görüntüsü | 7.6 |
| $\operatorname{Inn}(T)$, $\operatorname{Out}(T)$ | iç otomorfizmalar ve $\operatorname{Aut}(T)/\operatorname{Inn}(T)$ bölüm grubu | 7.7 |
| $R(G)$ | çözülebilir radikal, yani en büyük çözülebilir normal alt grup | @def:gfit-radical |
