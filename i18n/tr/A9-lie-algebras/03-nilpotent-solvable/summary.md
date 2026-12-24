---
title: "Özet"
source: content/A9-lie-algebras/03-nilpotent-solvable/summary.md
source_hash: "43e7032c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $L^{(i)}$ türetilmiş serisi her terimin kendisiyle parantezini alır (@def:nsol-derived-series) ve seri $0$'a ulaştığında $L$ çözülebilirdir (@def:nsol-solvable). Çözülebilir cebirlerin alt cebirleri, bölüm cebirleri ve genişlemeleri çözülebilirdir, çözülebilir ideallerin toplamı da öyledir (@prop:nsol-solvable-closed). Demek ki $L$'nin bir en büyük çözülebilir ideali vardır: $\operatorname{Rad} L$ (@prop:nsol-radical).
- $L^i$ alt merkezî serisi her adımda $L$ ile parantez alır (@def:nsol-lower-central) ve seri $0$'a ulaştığında $L$ nilpotenttir (@def:nsol-nilpotent). Nilpotent cebirler çözülebilirdir (@prop:nsol-nilpotent-solvable), ama $\mathfrak{b}_2$ nilpotent değildir. Nilpotent bir $L \ne 0$ için $Z(L) \ne 0$'dır (@prop:nsol-center).
- $x$ nilpotent bir matris ise $\operatorname{ad} x$ nilpotenttir (@lem:nsol-ad-of-nilpotent). Nilpotent dönüşümlerden oluşan bir Lie cebiri, uygun bir tabanda $\mathfrak{n}_n$'nin içindedir (@thm:nsol-engel-common, @cor:nsol-strict-triangular). Engel teoremi: her cisim üzerinde, $L$ ancak ve ancak her elemanı ad-nilpotent ise nilpotenttir (@thm:nsol-engel).
- $\mathbb{C}$ üzerinde, dönüşümlerden oluşan çözülebilir bir cebirin bir ortak özvektörü vardır (@lem:nsol-invariance, @thm:nsol-lie). Demek ki cebir uygun bir tabanda $\mathfrak{b}_n$'nin içindedir (@cor:nsol-triangular) ve $[L, L]$ nilpotenttir (@cor:nsol-derived-nilpotent). Sonlu boyutlu indirgenemez modüllerinin boyutu $1$'dir (@cor:nsol-irreducible-one).
- Lie teoremi karakteristik $p$'de (@prop:nsol-char-p) ve $\mathbb{R}$ üzerinde geçerli değildir. $\mathfrak{sl}_2$ cebirinin nilpotent matrislerden oluşan bir tabanı vardır ve cebir nilpotent değildir.
- $\mathbb{C}$ üzerinde $[L, L]$'nin boyutu, $3$ boyutlu Lie cebirlerini sıralar (@prop:nsol-dim-three).
- $L \ne 0$ ve $\operatorname{Rad} L = 0$ olduğunda $L$ yarı basittir (@def:nsol-semisimple). $L$ çözülebilir değilse $L/\operatorname{Rad} L$ yarı basittir (@prop:nsol-quotient-semisimple). Ayrıca $L$, ancak ve ancak sıfırdan farklı hiçbir değişmeli ideali yoksa yarı basittir (@prop:nsol-no-abelian). Levi teoremi $\operatorname{Rad} L$'yi yarı basit bir alt cebirle ayırır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $L^{(i)}$ | bir $L$ Lie cebirinin türetilmiş serisinin $i$. terimi; $L^{(0)} = L$ ve $L^{(i + 1)} = [L^{(i)}, L^{(i)}]$ | @sec:nsol-solvable |
| $L^{i}$ | bir $L$ Lie cebirinin alt merkezî serisinin $i$. terimi; $L^0 = L$ ve $L^{i+1} = [L, L^i]$ | @sec:nsol-nilpotent |
| $\operatorname{Rad} L$ | sonlu boyutlu bir $L$ Lie cebirinin radikali, yani en büyük çözülebilir ideali | @sec:nsol-solvable |
