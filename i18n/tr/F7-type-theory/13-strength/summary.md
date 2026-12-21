---
title: Özet
source: content/F7-type-theory/13-strength/summary.md
source_hash: "9cce6631"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Tutarlılığın ispatı daha güçlü bir teori ister (@prop:tstr-second-incompleteness). Göreli tutarlılık ve tutarlılık gücü teorileri sıralar (@fig:tstr-opening).
- Tutarlılık, normalleşmeden ve kapalı normal terimlerin biçiminden (@thm:tstr-normalization-consistency) ya da bir modelden (@fig:tstr-two-ways) çıkar.
- Aksiyomlar olmadığında, `Nat` tipindeki her kapalı terim tek bir sayı terimine eşittir (@def:tstr-canonicity, @thm:tstr-canonicity). Lean'in aksiyomları bunu bozar (@prop:tstr-choice-breaks-canonicity, @fig:tstr-canonicity) ve @alg:tstr-canonical bozulmanın nerede olduğunu bulur.
- Bir küme modeli, Π'yi kümelerin çarpımı olarak okur (@def:tstr-set-model, @fig:tstr-set-model). Bu model sağlamdır (@thm:tstr-set-model) ve Lean'in aksiyomları onda geçerlidir (@prop:tstr-axioms-sound). Sonlu bir küme üzerinde hesaplanabilir (@alg:tstr-finite-model, @fig:tstr-finite, @prop:tstr-finite-model).
- Lean'in küme modelleri erişilemez kardinallere ihtiyaç duyar (@fig:tstr-universes). Lean, ZFC'nin üstünde ve yeterince erişilemez kardinalli ZFC'nin altındadır (@thm:tstr-werner, @fig:tstr-werner, @thm:tstr-carneiro, @prop:tstr-lean-zfc).
- Bir evren ve W-tipleri içeren Martin-Löf tip teorisi CZF'yi yorumlar (@thm:tstr-aczel, @fig:tstr-aczel).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathrm{Con}_T$ | $T$ teorisinin tutarlı olduğunu söyleyen aritmetik cümle | @sec:tstr-ways |
| $\underline{k}$ | tümevarımsal yapılar hesabında $k$'nin sayı terimi; $\mathrm{Nat.zero}$'ya $k$ kez uygulanan $\mathrm{Nat.succ}$ | @sec:tstr-canonicity |
| $[\![A]\!]\gamma$ | küme modelinin $A$ tipine $\gamma$ ortamında verdiği küme | @sec:tstr-set-model |
| $\mathsf{ZFC}_n$ | $n$ tane erişilemez kardinal olduğunu söyleyen aksiyomla ZFC | @sec:tstr-strength |
| $\mathrm{CIC}_n$ | Werner'in numaralandırmasında, $\mathrm{Type}_1$'den $\mathrm{Type}_n$'ye kadar $n$ evreni olan tümevarımsal yapılar hesabı | @sec:tstr-strength |
