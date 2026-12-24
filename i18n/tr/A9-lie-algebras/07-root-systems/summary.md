---
title: "Özet"
source: content/A9-lie-algebras/07-root-systems/summary.md
source_hash: "d3cce3e3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir kök sistemi, $E$'yi geren, $0$'ı ve $\pm\alpha$ dışında hiçbir katı içermeyen sonlu bir $\Phi$ kümesidir. $s_\alpha$ yansımaları onu korur ve $\langle\beta, \alpha\rangle$ sayıları tam sayıdır (@def:rsys-root-system). Yarı basit bir Lie cebirinin kökleri bir kök sistemi oluşturur (@thm:rsys-from-lie), eş kökler de öyle (@prop:rsys-dual).
- $\beta \neq \pm\alpha$ için $\langle\alpha, \beta\rangle\langle\beta, \alpha\rangle = 4\cos^2\theta$ çarpımı $0$, $1$, $2$ ya da $3$'tür. Bu, yedi açıyı ve $90^\circ$ dışında hepsi için uzunlukların oranını verir (@prop:rsys-pairs).
- $\beta \neq \pm\alpha$ ve $(\alpha, \beta) > 0$ ise $\alpha - \beta$ bir köktür (@cor:rsys-difference). Kök dizilerinde boşluk yoktur ve en çok dört kök vardır (@prop:rsys-strings).
- Rank $2$ için $A_1 \times A_1$, $A_2$, $B_2$ ve $G_2$ vardır (@thm:rsys-rank-two).
- Düzenli bir vektör bir taban verir ve her taban bu yolla elde edilir (@thm:rsys-base-exists). Basit kökler geniş ya da dik açılar oluşturur (@lem:rsys-obtuse).
- Weyl odaları ile tabanlar birebir eşlenir (@prop:rsys-chambers-bases).
- Her pozitif köke bir basit kökten, her adımda bir kök elde edilerek, basit kökler eklenerek ulaşılır (@prop:rsys-add-simple).
- Her kök sistemi, tek bir biçimde, indirgenemez kök sistemlerinin ortogonal birleşimidir (@prop:rsys-decomposition) ve bir taban $\Phi$'nin indirgenemez olup olmadığını gösterir (@prop:rsys-irreducible-base).
- Yarı basit bir Lie cebiri ancak ve ancak kök sistemi indirgenemez ise basittir (@thm:rsys-simple-irreducible).
- $A_n$, $B_n$, $C_n$ ve $D_n$'nin $n(n + 1)$, $2n^2$, $2n^2$ ve $2n(n - 1)$ kökü vardır (@prop:rsys-classical).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\langle v, \alpha \rangle$ | $v$'ye göre doğrusal olan $2(v, \alpha)/(\alpha, \alpha)$ sayısı | @sec:rsys-axioms |
| $s_\alpha$ | $\alpha$'ya ortogonal hiperdüzleme göre yansıma | @sec:rsys-axioms |
| $\Phi$ | $E$ Öklid uzayında bir kök sistemi | @sec:rsys-axioms |
| $\alpha^\vee$ | bir $\alpha$ kökünün $2 \alpha/(\alpha, \alpha)$ eş kökü | @sec:rsys-axioms |
| $\Phi^\vee$ | dual kök sistemi, eş köklerin kümesi | @sec:rsys-axioms |
| $\Delta$ | bir kök sisteminin bir tabanı | @sec:rsys-bases |
| $\Phi^+$ | bir taban için pozitif köklerin kümesi | @sec:rsys-bases |
| $\Phi^-$ | bir taban için negatif köklerin kümesi | @sec:rsys-bases |
| $P_\alpha$ | bir $\alpha$ köküne ortogonal hiperdüzlem | @sec:rsys-chambers |
| $C(\Delta)$ | bir tabanın temel odası | @sec:rsys-chambers |
| $\operatorname{ht}(\beta)$ | bir $\beta$ kökünün yüksekliği, katsayılarının toplamı | @sec:rsys-heights |
| $Q$ | kök kafesi | @sec:rsys-heights |
| $G_2$ | rankı 2 olan, 12 köklü kök sistemi | @sec:rsys-rank-two |
| $A_n$, $B_n$, $C_n$, $D_n$ | rankı $n$ olan klasik kök sistemleri | @sec:rsys-classical |
