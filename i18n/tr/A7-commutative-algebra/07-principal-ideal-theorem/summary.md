---
title: "Özet"
source: content/A7-commutative-algebra/07-principal-ideal-theorem/summary.md
source_hash: "d63ca620"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Asalların sonlu bir birleşiminin içindeki bir ideal, bunlardan birinin içindedir (@prop:kpit-avoidance). Asalların yerine keyfî idealler konamaz (@exr:kpit-avoidance-fails).
- Bir idealin yüksekliği, onu içeren asalların yüksekliklerinin en küçüğüdür ve onun üzerindeki minimal asalların yüksekliklerinin en küçüğüdür (@def:kpit-ideal-height). Her has ideal için $\operatorname{ht}(I) + \dim A/I \le \dim A$ olur (@prop:kpit-height-dim); afin bölgelerde eşitlik geçerlidir.
- Bir Noether halkasında, bir esas ideal üzerinde minimal olan bir asalın yüksekliği en çok $1$'dir (@thm:kpit-principal). İspat yerel bir halkaya geçer, $A/(x)$'in uzunluğunun sonlu olmasını kullanır ve daha küçük bir asalın sembolik kuvvetlerinin durduğunu gösterir. Bir Noether bölgesinde, sıfırdan farklı ve tersinir olmayan bir eleman üzerinde minimal olan her asalın yüksekliği $1$'dir (@prop:kpit-principal-prime).
- Bir Noether halkasında, $n$ üreteci olan bir ideal üzerinde minimal olan bir asalın yüksekliği en çok $n$'dir (@thm:kpit-height). Demek ki bir yerel Noether halkası için $\dim A \le \dim_k \mathfrak{m}/\mathfrak{m}^2$ olur ve bir Noether halkasının her asalının yüksekliği sonludur (@cor:kpit-local-finite).
- Tersine, bir Noether halkasında yüksekliği $n$ olan bir asal, asaldan kaçınmayla birer birer seçilen $n$ eleman üzerinde minimaldir (@thm:kpit-converse). Boyutu $d$ olan bir yerel Noether halkasının, ürettikleri idealin radikali maksimal ideal olan $d$ elemanı vardır.
- Bir Noether bölgesi, ancak ve ancak yüksekliği $1$ olan her asal esas ideal ise bir tek türlü çarpanlama bölgesidir (@prop:kpit-ufd). Bir Noether halkası için $\dim A[x] = \dim A + 1$ olur (@thm:kpit-polynomial).
- Burulmuş kübiğin ideali, yüksekliği $2$ olan bir asaldır ve üç üretece ihtiyaç duyar (@prop:kpit-twisted-cubic). Cebirsel kapalı bir cisim üzerinde iki denklem onu radikal farkıyla belirler (@sec:kpit-examples). Nagata'nın halkası, boyutu sonsuz olan bir Noether halkasıdır (@exr:kpit-nagata).
- Yerel Noether halkalarının bir yerel homomorfizması için $\dim B \le \dim A + \dim B/\mathfrak{m}B$ olur (@prop:kpit-fibre-dimension). Eşitsizlik kesin olabilir (@ex:kpit-blow-up).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{ht}(I)$ | bir $I$ idealinin yüksekliği, onu içeren asalların yüksekliklerinin en küçüğü | @sec:kpit-avoidance |
