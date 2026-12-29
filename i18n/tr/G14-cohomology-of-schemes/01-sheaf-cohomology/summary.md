---
title: "Özet"
source: content/G14-cohomology-of-schemes/01-sheaf-cohomology/summary.md
source_hash: "887136b2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $0 \to \mathcal{F} \to \mathcal{G} \to \mathcal{H} \to 0$ kısa tam dizisi için $H^1(X, \mathcal{F})$ grubu, $\mathcal{H}$'nin kesitlerini $\mathcal{G}$'ye kaldırmanın önündeki engelleri alır (@eq:shfc-two-long).
- Bir halkalı uzay üzerinde yeterince injektif modül vardır ve bunlar gevşektir. Bir $\mathcal{O}_X$-modülünün $H^i(X, \mathcal{F})$ grupları $\Gamma(X, \mathcal{O}_X)$ üzerinde modüllerdir ve gevşek modüllerle her çözülüm onları hesaplar (@thm:shfc-injectives, @thm:shfc-compare).
- Sonlu bir filtrasyonun bütün katmanlarında, sabit bir $i$ için $H^i = 0$ ise demette de öyledir (@lem:shfc-filtration). Demek ki nilpotent bir ideali olan bir şemada, idealin kapalı alt şemasındakiyle aynı sıfırlanma geçerlidir (@prop:shfc-thickening).
- Godement çözülümü, demetin iki yandan tam bir funktörü olan bir gevşek çözülümdür (@prop:shfc-godement). Bir Noether uzayı üzerinde, $H^i$'nin filtreli kolimitlerle değişmeli olduğunu gösterir (@thm:shfc-colimit).
- Boyutu $n$ olan bir Noether uzayı üzerindeki bir değişmeli grup demeti için $i > n$ iken $H^i = 0$'dır (@thm:shfc-vanishing). Sınıra ulaşılır (@ex:shfc-sharp).
- $H^1(X, \mathcal{F})$'nin elemanları $\mathcal{F}$-torsorlarının sınıflarıdır ve $s$'nin kaldırmalarının torsorunun sınıfı $\delta(s)$'dir (@thm:shfc-torsors). Modüller için bunlar aynı zamanda $\mathcal{O}_X$'in $\mathcal{F}$ ile genişlemeleridir (@prop:shfc-ext-one).
- $\operatorname{Pic} X$ grubu $H^1(X, \mathcal{O}_X^\times)$'tir. Karesi sıfır olan bir $\mathcal{I}$ idealiyle bir kalınlaştırma için doğru demetlerini $H^1(X, \mathcal{I})$ ve $H^2(X, \mathcal{I})$ denetler (@cor:shfc-picard, @prop:shfc-thickening-picard).
- $R^if_\ast\mathcal{F}$ demeti $H^i(f^{-1}(V), \mathcal{F})$ gruplarından gelir (@prop:shfc-direct-image). Her $i > 0$ için $0$ ise $\mathcal{F}$ ile $f_\ast\mathcal{F}$'nin kohomolojileri aynıdır (@cor:shfc-leray).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $H^i(X, \mathcal{F})$ | $i$ derecesindeki demet kohomolojisi, modüller için $\Gamma(X, \mathcal{O}_X)$ üzerinde bir modül | @sec:shfc-modules |
| $j_!\mathcal{F}$ | bir açık kümeden sıfırla genişletme | @sec:shfc-modules |
| $x_\ast E$ | $x$ noktasındaki $E$ gökdelen demeti | @sec:shfc-modules |
| $\mathcal{C}^n(\mathcal{F})$ | Godement çözülümünün terimleri; $\mathcal{C}^0(\mathcal{F})$ süreksiz kesitler demetidir | @sec:shfc-noetherian |
| $\mathcal{T}_s$ | bir $s$ kesitinin kaldırmalarının torsoru | @sec:shfc-torsors |
| $c(\mathcal{T})$ | bir torsorun $H^1$'deki sınıfı | @sec:shfc-torsors |
| $\mathcal{O}_X^\times$ | $\mathcal{O}_X$'in tersinir elemanlarının demeti | @sec:shfc-torsors |
| $R^if_\ast\mathcal{F}$ | $i$ derecesindeki yüksek direkt görüntü | @sec:shfc-direct-images |
