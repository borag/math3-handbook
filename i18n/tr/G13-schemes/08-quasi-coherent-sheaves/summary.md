---
title: "Özet"
source: content/G13-schemes/08-quasi-coherent-sheaves/summary.md
source_hash: "4c02e33d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $X$ üzerindeki bir modül demetinin, her açık $U$ için bir $\mathcal{O}_X(U)$-modülü olan kesitleri vardır. Çekirdekler, koçekirdekler, tensör çarpımları ve geri çekmeler saplar üzerinde hesaplanabilir (@prop:qcoh-abelian, @eq:qcoh-pullback-stalk).
- Bir $M$ $A$-modülü, $\operatorname{Spec} A$ üzerinde, $D(f)$ üzerindeki kesitleri $M_f$ olan $\widetilde{M}$ demetini verir (@thm:qcoh-tilde).
- Bir demet, yerel olarak serbest demetlerin bir dönüşümünün koçekirdeği ise kuazi koherenttir. $\operatorname{Spec} A$ üzerinde kuazi koherent demetler $\widetilde{M}$ demetleridir (@thm:qcoh-affine).
- Kuazi kompakt ve kuazi ayrılmış bir morfizma altındaki direkt görüntü kuazi koherenttir (@thm:qcoh-direct-image). Bir Noether şeması üzerinde bir koherent demet bir açık kümeden genişler (@prop:qcoh-extend-coherent).
- Kapalı alt şemalar kuazi koherent ideal demetleriyle, afin morfizmalar ise kuazi koherent cebir demetleriyle aynı şeydir (@thm:qcoh-closed, @thm:qcoh-relative-spec).
- Sonlu tip için bir lifin üreteçleri demeti noktanın yakınında üretir (@prop:qcoh-nakayama) ve rank kapalı kümelerde yukarı sıçrar (@thm:qcoh-semicontinuous). İndirgenmiş bir şema üzerinde sabit bir rank bir yerel serbest demet verir (@thm:qcoh-constant-rank).
- $n \ge 1$ için $\mathbb{P}^n_A$ üzerinde $\mathcal{O}(d)$'nin kesitleri $d$ dereceli formlardır (@thm:qcoh-sections). $\mathbb{P}^n_A$ üzerindeki her kuazi koherent demet bir dereceli modülden gelir (@thm:qcoh-gamma-star).
- Bir Noether halkası üzerinde, $\mathbb{P}^n_A$'nın bir kapalı alt şeması üzerindeki bir koherent demet, büyük her burgudan sonra global üreteçlidir (@thm:qcoh-serre).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{H}om(\mathcal{F}, \mathcal{G})$ | homomorfizma demeti | @sec:qcoh-modules |
| $f^\ast\mathcal{G}$, $f_\ast\mathcal{F}$ | bir modül demetinin geri çekmesi ve direkt görüntüsü | @sec:qcoh-modules |
| $\widetilde{M}$ | bir modüle ya da bir dereceli modüle eşlik eden demet | @sec:qcoh-tilde, @sec:qcoh-proj |
| $\mathcal{I}_Z$ | bir $Z$ kapalı alt şemasının ideal demeti | @sec:qcoh-ideals |
| $\operatorname{Spec}_X \mathcal{A}$ | bir cebir demetinin bağıl spektrumu | @sec:qcoh-ideals |
| $\operatorname{rk}_x \mathcal{F}$ | $\mathcal{F}$'nin $x$'teki lifinin boyutu | @sec:qcoh-fibres |
| $\operatorname{Supp} \mathcal{F}$ | sapın $0$ olmadığı noktalar | @sec:qcoh-fibres |
| $M(e)$ | dereceleri $e$ ile kaydırılmış $M$ dereceli modülü | @sec:qcoh-proj |
| $M_{(x_i)}$ | $M_{x_i}$'nin derecesi $0$ olan parçası | @sec:qcoh-proj |
| $\mathcal{O}(d)$, $\mathcal{F}(m)$ | burgu demeti ve bir demetin burgusu | @sec:qcoh-proj |
| $\Gamma_\ast(\mathcal{F})$ | bütün $\mathcal{F}(d)$'lerin kesitlerinin direkt toplamı | @sec:qcoh-proj |
