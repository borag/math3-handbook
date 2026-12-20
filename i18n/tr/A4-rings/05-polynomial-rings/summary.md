---
title: Özet
source: content/A4-rings/05-polynomial-rings/summary.md
source_hash: "fb145ee3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir $R$ değişmeli halkası üzerindeki $R[x]$ polinom halkası, katsayıların sonlu dizilerinden oluşan halkadır ve çarpımı evrişimle verilir (@def:pring-polynomial-ring). Bir tamlık bölgesi üzerinde $\deg fg = \deg f + \deg g$ olur, $R[x]$ bir tamlık bölgesidir ve tersinir elemanları $R$'nin tersinir elemanlarıdır (@prop:pring-degree, @prop:pring-units). $R[x]$'ten çıkan bir homomorfizma, $R$ üzerindeki ve $x$ üzerindeki değerleriyle belirlenir (@prop:pring-universal).
- Bölen monik olduğunda, kalanlı bölme her değişmeli halka üzerinde işler (@thm:pring-division). $f$'nin $x - a$'ya bölümünden kalan $f(a)$'dır. Bir tamlık bölgesi üzerinde, derecesi $n$ olan sıfırdan farklı bir polinomun en çok $n$ kökü vardır (@thm:pring-roots), ama $x^2 - 1$ polinomunun $\mathbb{Z}/8$ içinde dört kökü vardır. $\mathbb{F}_p$ üzerinde $x^p - x$, bütün $x - a$ çarpanlarının çarpımıdır.
- $R[x, y] = R[x][y]$ olur ve $R[x_1, \dots, x_n]$ aynı biçimde kurulur. $F[x, y]$ içinde $(x, y)$ ideali esas değildir ve $\mathbb{Z}[x]$ içinde $(2, x)$ ideali esas değildir.
- Kesirler cismi $K$ olan bir $R$ UFD'si üzerinde, $f$'nin içeriği katsayılarının bir en büyük ortak bölenidir ve içeriği tersinir eleman olduğunda $f$ ilkel polinomdur (@def:pring-content, @def:pring-primitive). $R[x]$ içindeki sıfırdan farklı her $f$, içeriği ile bir ilkel polinomun çarpımıdır. $K[x]$ içindeki sıfırdan farklı her $h$ ise $K$'nın bir elemanı ile bir ilkel polinomun çarpımıdır ve bu yazılış $R$'nin tersinir elemanları farkıyla tektir.
- Gauss lemması: ilkel polinomların çarpımı ilkeldir (@thm:pring-gauss-lemma). İspat bir $p$ asalı modülünde indirger ve $(R/(p))[x]$ bir tamlık bölgesidir. Böylece $\operatorname{cont}(fg) \sim \operatorname{cont}(f) \operatorname{cont}(g)$ olur ve bir ilkel polinom ancak ve ancak $K$ üzerinde indirgenemez ise $R$ üzerinde indirgenemezdir (@prop:pring-irreducible-over-fraction-field).
- $R$ bir UFD ise $R[x]$ de öyledir (@thm:pring-ufd). İndirgenemez elemanları, $R$'nin indirgenemez sabitleri ile $K$ üzerinde indirgenemez ilkel polinomlardır. Böylece $\mathbb{Z}[x]$, $\mathbb{Z}[x_1, \dots, x_n]$ ve $F[x_1, \dots, x_n]$ birer UFD'dir. $\mathbb{Z}[x]$ ve $F[x, y]$ ise PID olmayan UFD'lerdir (@cor:pring-z-ufd).
- $f \in R[x]$ polinomunun en sade biçimde yazılmış bir $a/b$ kökü için $a \mid a_0$ ve $b \mid a_n$ olur. Monik bir $f$ polinomunun $K$ içindeki kökleri $R$ içindedir (@cor:pring-rational-roots). $\mathbb{Z}$ üzerinde bu, bütün rasyonel kökler için sonlu bir arama verir (@alg:pring-rational-roots).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $R[x]$ | katsayıları $R$ değişmeli halkasında olan $x$ cinsinden polinomlar | @sec:pring-polynomials |
| $\deg(f)$ | sıfırdan farklı bir $f$ polinomunun derecesi | @sec:pring-polynomials |
| $\overline{f}$ | $f$'nin bir asal modülünde, katsayı katsayı indirgenmişi | @sec:pring-polynomials |
| $R[x, y]$, $R[x_1, \dots, x_n]$ | katsayıları $R$'de olan çok değişkenli polinomlar | @sec:pring-several |
| $\operatorname{cont}(f)$ | $f$'nin içeriği, katsayılarının bir en büyük ortak böleni | @sec:pring-content |
