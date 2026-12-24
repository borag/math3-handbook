---
title: Özet
source: content/A4-rings/03-domains-fractions/summary.md
source_hash: "05f0dfe7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Tamlık bölgesi, $1 \neq 0$ olan ve sıfır böleni bulunmayan değişmeli bir halkadır (@def:idom-domain). Bir tamlık bölgesinde sıfırdan farklı bir çarpanı sadeleştirebiliriz (@prop:idom-cancellation) ve $n$ dereceli bir polinomun en çok $n$ kökü vardır (@prop:idom-roots). $\mathbb{Z}/n$, ancak ve ancak $n$ asal ise bir tamlık bölgesidir ve sonlu bir tamlık bölgesi bir cisimdir (@thm:idom-finite-domain-field).
- Kuadratik tam sayılar halkası $\mathbb{Z}[\sqrt d]$ için norm $N(a + b\sqrt d) = a^2 - db^2$ ile tanımlanır ve $N(xy) = N(x)N(y)$ olur (@prop:idom-norm-multiplicative). Bir eleman ancak ve ancak normu $\pm 1$ ise tersinirdir. $d < 0$ için en çok dört tersinir eleman vardır. $\mathbb{Z}[\sqrt 2]$ halkasının tersinir elemanları $\pm(1 + \sqrt 2)^n$ sayılarıdır (@prop:idom-sqrt2-units).
- $d < 0$ için norm, bir elemanın çarpanlarını sonlu sayıda adaya indirger (@alg:idom-factor-norm). $\mathbb{Z}[\sqrt{-5}]$ içinde $6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5})$ eşitliği iki farklı çarpanlara ayırma verir.
- Bir tamlık bölgesinin karakteristiği $0$ ya da bir $p$ asalıdır (@thm:idom-characteristic). Sonlu bir tamlık bölgesinin $p^k$ elemanı vardır (@cor:idom-finite-domain-size).
- $p$ asal karakteristikli değişmeli bir halkada $(a + b)^p = a^p + b^p$ olur. Bu yüzden $\operatorname{Fr}(a) = a^p$ ile verilen Frobenius dönüşümü bir halka homomorfizmasıdır. Tamlık bölgesinde birebir, sonlu cisimde örtendir (@prop:idom-frobenius-hom). $\mathbb{F}_p$ üzerinde birim dönüşümdür ve bu, Fermat'nın küçük teoremidir (@cor:idom-fermat).
- Bir $R$ tamlık bölgesi için $b \neq 0$ olan $(a, b)$ ikilileri ve $ad = bc$ bağıntısı, $\operatorname{Frac} R$ kesirler cismini verir (@thm:idom-fraction-field). Bu yapı $\mathbb{Z}$'den $\mathbb{Q}$'yu, $F[x]$'ten $F(x)$'i ve $\mathbb{Z}[i]$'den $\mathbb{Q}(i)$'yi verir. Yapı, sıfır bölenleri olan halkalarda bozulur.
- Bir $R$ tamlık bölgesinden bir $K$ cismine giden her birebir homomorfizma, $\operatorname{Frac} R$'ye tek bir biçimde genişler (@thm:idom-universal). Böylece $\operatorname{Frac} R$, $R$'yi içeren en küçük cisimdir (@cor:idom-smallest-field).
- $0 \notin S$ olan bir $S$ çarpımsal kümesi için $S^{-1}R$ kesirler halkası yalnızca $S$'nin elemanlarını tersinir yapar (@def:idom-ring-of-fractions). Örnekler $\mathbb{Z}[\tfrac12]$ ve $\mathbb{Z}_{(p)}$'dir. $\mathbb{Z}_{(p)}$ halkasının tek bir maksimal ideali vardır: $p\mathbb{Z}_{(p)}$ (@prop:idom-local).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{Z}[\sqrt d]$ | $a$ ve $b$ tam sayı olmak üzere $a + b \sqrt{d}$ sayılarının halkası | @sec:idom-quadratic |
| $N(x)$ | $a + b\sqrt{d}$ sayısının $a^2 - d b^2$ normu | @sec:idom-quadratic |
| $\operatorname{char} R$ | bir $R$ halkasının karakteristiği | @sec:idom-characteristic |
| $\operatorname{Fr}$ | karakteristiği $p$ olan bir halkanın $a \mapsto a^p$ Frobenius dönüşümü | @sec:idom-frobenius |
| $\operatorname{Frac} R$ | bir $R$ tamlık bölgesinin kesirler cismi | @sec:idom-fractions |
| $S^{-1}R$ | $R$'nin, paydaları $S$ içinde olan kesirler halkası | @sec:idom-localization |
| $\mathbb{Z}_{(p)}$ | $b$ sayısı $p$ ile aralarında asal olan $a/b$ kesirlerinin halkası | @sec:idom-localization |
