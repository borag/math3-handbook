---
title: "Özet"
source: content/A10-homological-algebra/04-derived-functors/summary.md
source_hash: "d0eb3172"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Soldan tam bir $F$'nin türetilmiş funktörleri, bir $A \to I$ injektif çözülümü için $R^iF(A) = H^i(F(I))$'dır (@def:drvf-right). $I$'ya bağlı değildirler, $R^0F = F$'dir ve pozitif derecelerde injektif nesneler üzerinde $0$'dırlar (@prop:drvf-independent).
- Bir kısa tam dizi, $\delta\colon R^iF(C) \to R^{i+1}F(A)$ ile doğal bir uzun tam dizi verir (@thm:drvf-long-exact).
- Pozitif derecelerde silinebilir olan bir delta funktörü evrenseldir (@thm:drvf-universal). Demek ki uzun tam dizisi olan, $0$ derecesinde uyuşan ve ikisi de silinebilir olan iki teori aynıdır.
- $F$-asiklik nesnelerle bir çözülüm $R^iF$'yi hesaplar (@thm:drvf-acyclic). Bir tam dizinin ortasındaki asiklik nesneler dereceyi kaydırır (@prop:drvf-shifting).
- Bir modül kulesi için $R^1\lim$, $\Delta$'nın koçekirdeğidir ve $i \geq 2$ için $R^i\lim = 0$'dır (@thm:drvf-lim). Mittag-Leffler koşulu altında $0$'dır (@prop:drvf-mittag-leffler). $\mathbb{Z}$ üzerinde $p$ ile çarpma için $\mathbb{Z}_p/\mathbb{Z}$'dir.
- Dönüşümleri örten olan komplekslerin bir limitinin kohomolojisi $R^1\lim H^{i-1}$ ile $\lim H^i$ arasında durur (@thm:drvf-milnor).
- $H^i(X, \mathcal{F})$, global kesitlerin türetilmiş funktörüdür. Pozitif dereceli bir sınıf her noktanın yakınında $0$'dır (@prop:drvf-locally-zero). Gevşek demetler asikliktir (@thm:drvf-flasque).
- $X$'i örten iki açık küme ya da iki kapalı küme bir Mayer-Vietoris dizisi verir (@thm:drvf-mayer-vietoris, @prop:drvf-mayer-vietoris-closed).
- Bir sabit demet için bir aralığın pozitif derecelerde kohomolojisi yoktur (@thm:drvf-interval) ve çember için $H^1(S^1, A) \cong A$'dır (@prop:drvf-circle).

## Simgeler

| Simge | Anlamı | Kısım |
| --- | --- | --- |
| $R^iF$ | soldan tam bir $F$ funktörünün $i$ dereceli sağ türetilmiş funktörü | @sec:drvf-derived |
| $L_iF$ | sağdan tam bir $F$ funktörünün $i$ dereceli sol türetilmiş funktörü | @sec:drvf-derived |
| $R^1\lim M_n$ | bir modül kulesinin limitinin birinci türetilmiş funktörü | @sec:drvf-lim |
| $\Gamma(X, \mathcal{F})$ | bir $X$ uzayı üzerindeki bir demetin global kesitlerinin grubu | @sec:drvf-sheaf |
| $\mathcal{F}\vert_Y$ | bir $X$ uzayı üzerindeki bir demetin bir $Y$ alt uzayının içermesi boyunca ters görüntüsü | @sec:drvf-sheaf |
| $H^i(X, \mathcal{F})$ | bir uzayın, değerleri bir demette olan kohomolojisi | @sec:drvf-sheaf |
