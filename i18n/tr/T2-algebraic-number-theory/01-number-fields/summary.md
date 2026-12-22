---
title: "Özet"
source: content/T2-algebraic-number-theory/01-number-fields/summary.md
source_hash: "6b7f1458"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $K$ sayı cismi, $\mathbb{Q}$ üzerindeki $n$ derecesi sonlu olan bir cisimdir (@def:nfld-number-field). İndirgenemez bir $f$ için $\mathbb{Q}[x]/(f)$'dir ve bir program onun içinde $f$ modülündeki polinomlarla hesap yapar (@alg:nfld-arithmetic).
- $K$'nin tam sayıları, $\mathbb{Z}[x]$ içindeki monik polinomların $K$'deki kökleridir. Bir $\mathcal{O}_K$ halkası oluştururlar (@def:nfld-ring-of-integers) ve $\alpha$ ancak ve ancak minimal polinomunun katsayıları tam sayı ise bu halkanın içindedir (@prop:nfld-minimal-polynomial).
- $\mathcal{O}_K \cap \mathbb{Q} = \mathbb{Z}$'dir, $K$'nin her elemanı $K$'nin bir tam sayısının pozitif bir tam sayıya bölünmüş hâlidir ve $\mathcal{O}_K$'nin sıfırdan farklı her ideali pozitif bir tam sayı içerir (@prop:nfld-fractions).
- Karesiz $d$ için $\mathbb{Q}(\sqrt d)$'nin tam sayıları $d \equiv 2, 3 \pmod 4$ için $\mathbb{Z}[\sqrt d]$, $d \equiv 1 \pmod 4$ için $\mathbb{Z}[(1 + \sqrt d)/2]$'dir (@ex:nfld-quadratic). $\mathbb{Q}(\sqrt[3]{10})$ cisminin $(1 + \sqrt[3]{10} + \sqrt[3]{100})/3$ tam sayısı vardır (@ex:nfld-cbrt10).
- $K$'nin $\mathbb{C}$'nin içine $n$ gömmesi vardır, $f$'nin her kökü için bir tane (@prop:nfld-embeddings). $r_1$ gerçek gömme ve $r_2$ karmaşık çift ile $r_1 + 2r_2 = n$ olur (@def:nfld-signature).
- $\mathcal{O}_K$, rankı $n$ olan bir serbest Abel grubudur (@thm:nfld-integral-basis) ve sıfırdan farklı her ideal de öyledir; bölüm halkası sonludur (@cor:nfld-ideal-rank). $\mathcal{O}_K$'nin $1, \alpha, \dots, \alpha^{n-1}$ biçiminde bir tabanının olması gerekmez (@def:nfld-power-basis).
- $\alpha$'nın evi, eşleniklerinin mutlak değerlerinin en büyüğüdür (@def:nfld-house). Derecesi en çok $n$ ve evi en çok $B$ olan tam sayıların sayısı sonludur (@thm:nfld-bounded) ve @alg:nfld-bounded bunları yuvarlama yapmadan listeler.
- Bütün eşlenikleri kapalı birim diskin içinde olan, sıfırdan farklı bir tam sayı bir birim köktür (@thm:nfld-kronecker).
- $K$'deki birim kökler, $w_K$ mertebesi çift sayı olan sonlu bir devirli grup oluşturur ve $\varphi(w_K)$, $n$'yi böler (@prop:nfld-roots-of-unity). Kuadratik cisimler arasında $\mathbb{Q}(i)$ için $w_K = 4$, $\mathbb{Q}(\sqrt{-3})$ için $w_K = 6$ ve ötekiler için $w_K = 2$'dir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{O}_K$ | $K$'nin tam sayılar halkası | @sec:nfld-integers |
| $\sigma_i$ | $K$'nin $\mathbb{C}$'nin içine $i$-inci gömmesi | @sec:nfld-embeddings |
| $r_1$ | $K$'nin gerçek gömmelerinin sayısı | @sec:nfld-embeddings |
| $r_2$ | $K$'nin karmaşık gömme çiftlerinin sayısı | @sec:nfld-embeddings |
| $\operatorname{house}(\alpha)$ | $\alpha$'nın eşleniklerinin mutlak değerlerinin en büyüğü | @sec:nfld-house |
| $\mu_K$ | $K$'deki birim köklerin grubu | @sec:nfld-roots-of-unity |
| $w_K$ | $K$'deki birim köklerin sayısı | @sec:nfld-roots-of-unity |
