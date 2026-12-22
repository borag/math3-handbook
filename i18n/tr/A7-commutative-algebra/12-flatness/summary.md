---
title: "Özet"
source: content/A7-commutative-algebra/12-flatness/summary.md
source_hash: "b64e409f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir $M$ modülü ancak ve ancak her sonlu üreteçli $I$ ideali için $I \otimes_A M \to M$ birebir ise düzdür (@thm:flt-ideal-criterion); ayrıca ancak ve ancak $M$ içindeki her $\sum_i a_i x_i = 0$ bağıntısı aşikâr ise düzdür (@thm:flt-equational).
- Bir esas ideal bölgesi ya da bir Dedekind bölgesi üzerinde düz, burulmasız demektir (@prop:flt-pid, @prop:flt-dedekind). $k[x, y]$ üzerinde $(x, y)$ ideali burulmasızdır ve düz değildir.
- Düzlük yereldir (@prop:flt-local). Düz modüllerin direkt limitleri ve yerelleştirmeleri düzdür (@prop:flt-limits).
- Bir yerel halka üzerinde sonlu üreteçli düz bir modül serbesttir (@thm:flt-local-free). Sonlu sunumlu modüller için düz, projektif ve yerel serbest olmak aynıdır ve Fitting idealleri rankı okur (@prop:flt-projective).
- Düzlük baz değişimi ve bileşke altında korunur (@prop:flt-base-change). Düz bir homomorfizma ancak ve ancak spektrumlar üzerinde örten ise sadık düzdür (@thm:flt-faithful). Düz yerel homomorfizmalar sadık düzdür (@cor:flt-local-faithful).
- Düz homomorfizmaların aşağı inme özelliği vardır (@thm:flt-going-down). Yerel Noether halkaları için bu, $\dim B = \dim A + \dim B/\mathfrak{m}B$ verir (@prop:flt-dimension-formula).
- Bir Noether halkasının $I$-adik tamlaması düzdür ve ancak ve ancak $I$ Jacobson radikalinin içinde ise sadık düzdür (@prop:flt-completion).
- $xy = t$ ailesi $t$-doğrusu üzerinde her karakteristikte düzdür. Patlatmanın $y \mapsto xu$ haritası, burulmasız olduğu hâlde, düz değildir (@ex:flt-dimension, @ex:flt-families).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mu_I$ | bir $I$ ideali için $I \otimes_A M \to M$, $a \otimes m \mapsto am$ dönüşümü | @sec:flt-ideal-criterion |
| $M^+$ | $M$'nin karakter modülü | @sec:flt-ideal-criterion |
| $M_{\mathfrak{p}}$ | $M$'nin bir $\mathfrak{p}$ asalındaki yerelleştirmesi | @sec:flt-local |
| $\operatorname{Fitt}_j(M)$ | $M$'nin $j$'inci Fitting ideali; $\operatorname{Fitt}_{-1}(M) = 0$ | @sec:flt-local |
| $k(\mathfrak{p})$ | $\mathfrak{p}$'deki kalan sınıfı cismi | @sec:flt-local |
| $\hat{A}$ | bir $A$ halkasının $I$-adik tamlaması | @sec:flt-completion |
| $P_{\mathfrak{p}}$ | bir $\mathfrak{p}$ asalı üzerindeki lifin Hilbert polinomu | @sec:flt-families |
