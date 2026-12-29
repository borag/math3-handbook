---
title: Özet
source: content/F8-model-theory/04-quantifier-elimination/summary.md
source_hash: "1c6a54b6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\exists x$ niceleyicisi bir izdüşümdür. Onu elemek, bir kümenin gölgesini $x$'ten söz etmeden betimlemek demektir. Sonuç yapıya ve dile bağlıdır (@ex:qelm-three-fields, @prop:qelm-rational-squares).
- $T$'de niceleyici eleme varsa modeller arasındaki her gömme elemanterdir (@prop:qelm-elementary). Bir yapı bütün modellere gömülüyorsa $T$ tamdır (@prop:qelm-complete).
- Test: iki model bir $\mathfrak{A}$ alt yapısını paylaşsın. $T$'de, ancak ve ancak $\mathfrak{A}$ üzerindeki literallerin bir tümel evetlemesinin bir modeldeki çözümü öbürünün bir elemanter genişlemesinde bir çözüm veriyorsa niceleyici eleme vardır (@thm:qelm-test).
- $T$, ancak ve ancak her model daha büyük her model içinde varlıksal kapalıysa ve ancak ve ancak her formül bir varlıksal formüle denkse model tamdır (@thm:qelm-robinson-test).
- Sonsuz kümelerde, sonsuz vektör uzaylarında ve sıralı bölünebilir değişmeli gruplarda niceleyici eleme vardır (@thm:qelm-examples, @thm:qelm-doag). Son durumda doğrunun tanımlanabilir alt kümeleri noktaların ve aralıkların sonlu birleşimleridir (@cor:qelm-doag-line).
- $+$, $<$, $0$, $1$ ve her $n$ ile bölünebilme bulunan tam sayılarda niceleyici eleme vardır (@thm:qelm-presburger). Dolayısıyla bu teori ve Presburger aritmetiği tamdır ve karar verilebilirdir (@cor:qelm-presburger-complete, @cor:qelm-pr-complete).
- Tümevarımsal bir teorinin her modeli varlıksal kapalı bir modelin içindedir (@thm:qelm-existentially-closed). Teorinin, ancak ve ancak varlıksal kapalı modellerin aksiyomları varsa bir model eşlikçisi vardır (@thm:qelm-companion). Grupların model eşlikçisi yoktur (@thm:qelm-groups).
- Cooper algoritması $\exists x$'in yerine sonlu sayıda test noktası koyar (@alg:qelm-cooper). Doğal sayıların toplaması hakkındaki cümlelere karar veren her algoritma bunların bazılarında yavaştır (@thm:qelm-fischer-rabin).

## Semboller

| Sembol | Anlam | Kısım |
|---|---|---|
| $T^+$ | her formül için bir ad eklenmiş $T$ teorisi | 4.2 |
| $\operatorname{DOAG}$ | sıralı bölünebilir değişmeli grupların teorisi | 4.5 |
| $D_n$ | $n$'nin katları için yüklem | 4.6 |
| $\mathcal{L}_{\mathbb{Z}}$ | $+$, $<$, $0$, $1$ ve $n \geq 2$ için $D_n$ bulunan dil | 4.6 |
| $T_{\mathbb{Z}}$ | toplama, sıralama ve her $n$ ile bölünebilme bulunan tam sayıların teorisi | 4.6 |
| $\varphi_{-\infty}$ | $x$'in bütün sınırların altındaki değerleri için $\varphi$'nin biçimi | 4.6 |
| $T^{*}$ | $T$'nin bir model eşlikçisi | 4.8 |
