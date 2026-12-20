---
title: Özet
source: content/F2-logic/11-incompleteness/summary.md
source_hash: "92e6cf36"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Gödel numaralaması, $\mathcal{L}_A$ dilinin her sembolüne, formülüne ve türetimine asal sayıların kuvvetleriyle bir sayı verir (@def:inc-godel-number). Kodlama bire birdir (@prop:inc-coding-injective), programlar kodlar ve kodları çözer (@alg:inc-encode, @alg:inc-decode) ve bir program türetimleri kodları üzerinden denetler (@prop:inc-derivation-check).
- Gödel'in $\beta$ fonksiyonu, yalnızca $+$ ve $\cdot$ kullanarak sonlu bir diziyi iki sayıyla kodlar (@def:inc-beta, @thm:inc-beta, @alg:inc-beta). Bununla formüller, özyineleme ile verilen fonksiyonları tanımlar.
- Bir formül, $\mathsf{Q}$ her değerini ispatlıyorsa bir fonksiyonu $\mathsf{Q}$ içinde temsil eder (@def:inc-representable). Her hesaplanabilir fonksiyon ve her karar verilebilir küme temsil edilebilirdir (@prop:inc-representability, ispatsız, F5 içinde ispatlanır).
- Köşegen lemması, her $\psi(y)$ için $\mathsf{Q} \vdash \sigma \leftrightarrow \psi(\overline{\ulcorner \sigma \urcorner})$ koşulunu sağlayan bir $\sigma$ cümlesi verir (@thm:inc-diagonal).
- $\mathfrak{N}$ içindeki doğruluk, $\mathfrak{N}$ içinde tanımlanamaz (@thm:inc-tarski).
- Birinci eksiklik teoremi: $\mathsf{Q}$ içeren ve aksiyomları karar verilebilir bir küme olan tutarlı bir teori, doğru olan $G_T$ cümlesini ispatlamaz. $\omega$-tutarlı bir teori ise onu çürütmez (@thm:inc-first). Rosser'in cümlesiyle tutarlılık yeter (@cor:inc-rosser).
- İkinci eksiklik teoremi: türetilebilirlik koşullarıyla (@prop:inc-derivability-conditions), $\mathsf{PA}$ içeren ve aksiyomları karar verilebilir bir küme olan tutarlı bir teori, $\mathrm{Con}_T$ cümlesini ispatlamaz (@thm:inc-second).
- $\mathsf{Q}$ içeren tutarlı bir teoride ispatlanabilirlik karar verilebilir değildir, $\mathcal{L}_A$ içinde geçerlilik de karar verilebilir değildir (@cor:inc-church).
