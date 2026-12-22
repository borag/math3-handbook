---
title: "Özet"
source: content/A7-commutative-algebra/08-completion-artin-rees/summary.md
source_hash: "ffbab6c8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $I^nM$ alt modülleri, $M$'nin $I$-adik topolojisinde $0$'ın komşuluklarıdır. Bu topoloji, ancak ve ancak $\bigcap I^nM = 0$ ise Hausdorff'tur. Bütün kararlı $I$-filtrasyonları bu topolojiyi verir ve birbirlerinden sınırlı bir kaymayla farklıdır (@prop:acmp-same-topology).
- $\hat{M} = \varprojlim M/I^nM$ tamlaması uyumlu dizilerden oluşur. $k[x]$'in $(x)$'teki tamlaması $k[[x]]$ (@prop:acmp-power-series), $\mathbb{Z}$'nin $(p)$'deki tamlaması ise $\mathbb{Z}_p$'dir.
- $I$ sonlu üreteçli ise $\hat{M}$ tamdır ve $\hat{M}/I^n\hat{M} \cong M/I^nM$ olur (@prop:acmp-complete). Bir maksimal idealdeki tamlama, kalan sınıfı cismi aynı olan bir yerel halkadır (@prop:acmp-local).
- Bir Noether halkası üzerinde Rees cebiri Noether halkasıdır (@prop:acmp-rees-noetherian). Demek ki $M$ sonlu üreteçli olmak üzere $N \subseteq M$ için, her $n \ge c$ için $N \cap I^nM = I^{n-c}(N \cap I^cM)$ olur (@thm:acmp-artin-rees).
- Tamlama, bir Noether halkası üzerindeki sonlu üreteçli modüllerde tam dizileri korur (@thm:acmp-exact) ve orada $\hat{A} \otimes_A M \cong \hat{M}$ olur (@prop:acmp-tensor).
- Bir Noether halkasının tamlaması Noether halkasıdır (@thm:acmp-noetherian), onun üzerindeki kuvvet serisi halkaları da öyledir (@cor:acmp-power-series).
- Bir Noether halkası üzerinde sonlu üreteçli $M$ için $\bigcap I^nM$, $r \in I$ olan bir $1 - r$ tarafından sıfırlanır. $I$, Jacobson radikalinin içindeyse bu kesişim $0$'dır; $I \neq A$ olan bir tamlık bölgesinde ise $\bigcap I^n = 0$ olur (@thm:acmp-krull-intersection). Demek ki bir yerel Noether halkası tamlamasının içine gömülür (@cor:acmp-embeds). Noether varsayımı olmadan bu geçerli olmayabilir (@ex:acmp-roots-of-x).
- Bir tam yerel halkada $\mathfrak{m}$ modülündeki basit bir kök, tek bir köke kaldırılır (@prop:acmp-hensel). Newton yöntemi her adımda doğru basamakların sayısını ikiye katlar (@alg:acmp-newton).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\hat{A}$, $\hat{M}$ | bir halkanın ve bir modülün $I$-adik tamlamaları | @sec:acmp-completion |
| $\mathbb{Z}_p$ | $p$-adik tam sayıların halkası | @sec:acmp-completion |
| $k[[x]]$ | $k$ üzerindeki kuvvet serilerinin halkası | @sec:acmp-opening |
| $A[[x_1, \dots, x_n]]$ | bir $A$ halkası üzerindeki kuvvet serilerinin halkası | @sec:acmp-completion |
| $A[It]$ | bir $I$ idealinin Rees cebiri | @sec:acmp-artin-rees |
| $\operatorname{gr}_I(A)$ | $\bigoplus I^n/I^{n+1}$ ilişkili dereceli halkası | @sec:acmp-noetherian |
| $\operatorname{in}(f)$ | bir $f$ elemanının başlangıç formu | @sec:acmp-noetherian |
