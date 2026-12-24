---
title: "Özet"
source: content/A8-representations-of-finite-groups/11-modular-representations/summary.md
source_hash: "566977a4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $|G|$'yi bölen $p$ karakteristiğinde $k[C_p] \cong k[x]/((x - 1)^p)$'nin $J_1, \dots, J_p$ olmak üzere $p$ ayrışmaz modülü vardır ve bunlardan yalnızca $J_1$ basittir (@prop:modr-cyclic-p).
- $k[G]$'nin radikali $0$ değildir. Bir $p$-grubu için aşikâr modül tek basit modüldür ve normal bir $p$-alt grubu her basit modül üzerinde birim dönüşüm olarak etki eder (@prop:modr-p-group).
- Cebirsel kapalı bir $k$ üzerinde basit $k[G]$-modüllerinin sayısı, $p$-düzenli sınıfların sayısıdır (@def:modr-p-regular, @thm:modr-number-simples).
- Bir modülün Brauer karakteri, modülün $p$-düzenli elemanlardaki özdeğerlerini $\mathbb{C}$'ye yükseltir. Bir mod $p$ indirgemenin Brauer karakteri, olağan karakterdir (@def:modr-brauer-character, @def:modr-reduction, @prop:modr-reduction-character).
- İndirgenemez Brauer karakterleri, $p$-düzenli sınıflar üzerindeki sınıf fonksiyonlarının bir tabanıdır. $D$ ayrışım matrisi her $\chi$'yi bu tabanda yazar ve $p \nmid |G|$ iken birim matristir (@thm:modr-brauer-nesbitt, @thm:modr-brauer-basis, @def:modr-decomposition, @prop:modr-small, @cor:modr-coprime).
- Cartan matrisi, esas ayrışmaz modüllerin basit çarpanlarını sayar ve $C = D^{\mathsf T}D$'dir (@def:modr-cartan, @thm:modr-cdc).
- Bloklar basit modülleri ve $\operatorname{Irr}(G)$'yi ayırır. Derecesi $p$'nin tam kuvvetini içeren bir karakter, bloğundaki tek karakterdir ve indirgemesi basit ve projektiftir (@def:modr-block, @thm:modr-defect-zero).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $J_j$ | $C_p$'nin $k[x]/((x - 1)^j)$ modülü, büyüklüğü $j$ olan bir Jordan bloğu | @sec:modr-opening |
| $[A, A]$ | bir $A$ cebirindeki $ab - ba$ komütatörlerinin gerdiği uzay | @sec:modr-count |
| $\varphi_V$ | bir $V$ $k[G]$-modülünün Brauer karakteri | @sec:modr-brauer |
| $D$ | $G$'nin $p$'deki ayrışım matrisi | @sec:modr-decomposition |
| $C$ | $k[G]$'nin Cartan matrisi | @sec:modr-cartan |
