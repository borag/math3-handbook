---
title: Özet
source: content/C3-numerical-linear-algebra/07-qr-algorithm/summary.md
source_hash: "35345ef8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $A_{k - 1} - s_k I = Q_k R_k$, $A_k = R_k Q_k + s_k I$ ile verilen QR algoritması, $I$ üzerinde eş zamanlı yinelemedir. Son satırı, $s_k$ kaydırmasıyla ters yineleme yapar (@sec:qra-subspace).
- Yansımalar, $A$ matrisini $10 n^{3} / 3$ flop ile Hessenberg biçimine, simetrik bir matrisi ise $4 n^{3} / 3$ flop ile üç köşegenli biçime indirger ve geri hata küçük kalır (@thm:qra-hessenberg-reduction).
- Bir Hessenberg matrisi üzerinde bir QR adımı $6 n^{2}$ flop tutar (@prop:qra-step-cost). Kapalı Q teoremi gereğince, indirgenmemiş bir matris için adımı $Q$'nun ilk sütunu belirler (@thm:qra-implicit-q).
- Rayleigh kaydırması yerel olarak karesel, simetrik matrislerde ise kübik yakınsar (@thm:qra-rayleigh-quadratic). Ama takılıp kalabilir (@prop:qra-rayleigh-fails). Wilkinson kaydırması her simetrik üç köşegenli matris için yakınsar (@thm:qra-wilkinson-global).
- Francis adımı, bir tümseği kovalayarak iki eşlenik kaydırmayı gerçek aritmetikle uygular (@def:qra-francis-step, @prop:qra-double-shift-real). Deflasyon bir yuvarlama hatası maliyetindedir (@prop:qra-deflation) ve istisnai kaydırmalar döngüleri kırar.
- Her gerçek matrisin bir gerçek Schur biçimi vardır (@thm:qra-real-schur). Özvektörler geriye doğru yerine koymayla (@alg:qra-schur-vectors), polinom kökleri ise eşlik matrisinin özdeğerleri olarak bulunur.
- Böl ve fethet yöntemi, üç köşegenli bir matrisi iki yarıya ve rankı bir olan bir değişime ayırır. Böyle değiştirilmiş matrisin özdeğerleri seküler denklemin kökleridir (@thm:qra-secular). Yaklaşık $4 n^{3} / 3$ flop tutar (@prop:qra-cuppen-cost).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\bar Q_k$ | $k$ QR adımının ortogonal çarpanlarının $Q_1 \cdots Q_k$ çarpımı | @sec:qra-subspace |
