---
title: Özet
source: content/F9-forcing/02-constructible-universe/summary.md
source_hash: "218ec5c8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\operatorname{Def}(A)$, $A$'nın, bir formülün $(A, \in)$ üzerinde parametrelerle tanımladığı alt kümelerinin kümesidir (@def:cstr-def). Sonlu $A$ için bunlar bütün alt kümelerdir. $A$ aynı zamanda geçişken ise hiçbir parametre gerekmez (@prop:cstr-def-finite).
- Tanımlanabilir kuvvet kümesi, ZF'nin kuvvet kümesi aksiyomu çıkarılmış hâlinin geçişken modelleri için mutlaktır (@prop:cstr-def-absolute).
- $L_\alpha$ aşamaları $\emptyset$ ile başlar, ardıllarda $\operatorname{Def}$, limitlerde birleşim alır (@def:cstr-l). Bu aşamalar geçişkendir, $L_\alpha \cap \mathbf{Ord} = \alpha$ eşitliğini sağlar ve sonsuz $\alpha$ için, seçim aksiyomu olmadan, $|L_\alpha| = |\alpha|$ olur (@prop:cstr-levels).
- $\omega$'nın $L_{\omega + 1}$ içindeki alt kümeleri aritmetik olanlardır. Aritmetiğin doğru cümlelerinin kümesi $L_{\omega + 2}$ içinde ortaya çıkar (@prop:cstr-arithmetical).
- ZF'nin her aksiyomu $\mathbf{L}$ içinde doğrudur (@thm:cstr-zf). Ayırma, bir formülü yansıtan bir aşama kullanır (@lem:cstr-reflection).
- $\mathbf{L}$, $\mathbf{V} = \mathbf{L}$ aksiyomunu sağlar ve her iç modelin içindedir (@thm:cstr-minimal). Dolayısıyla $\mathbf{V} = \mathbf{L}$ ve seçim aksiyomu ZF'ye göre tutarlıdır (@cor:cstr-v-equals-l).
- $\sigma$ cümlesinin içinde doğru olduğu geçişken bir küme, $\delta > \omega$ bir limit ordinal olmak üzere bir $L_\delta$ aşamasıdır (@thm:cstr-recognition). Bu cümle, her düzenli sayılamaz $\kappa$ için $L_\kappa$ içinde doğrudur (@prop:cstr-l-kappa).
- $\mathbf{L}[A]$, $A$'yı bir soru olarak kullanır ve ZFC'yi sağlar. $\mathbf{L}(A)$, $A$'yı eleman olarak içerir ve ZF'yi sağlar (@thm:cstr-l-of-a).
- $\mathbf{HOD}$, ordinallerle adlandırılabilen ve altlarındaki bütün kümeler de böyle olan kümelerden oluşur (@def:cstr-od). ZF, bunun seçim aksiyomunu sağlayan bir iç model olduğunu ispatlar (@thm:cstr-hod).
- Sonlu bir kümenin tanımlanabilir alt kümeleri, sıralı çoklulardan oluşan ve tekrar tekrar kesilen hücrelerden elde edilir (@alg:cstr-def). Geçişken bir küme için ikililer yeterlidir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{Def}(A)$ | $A$'nın tanımlanabilir alt kümeleri | @sec:cstr-definable |
| $L_\alpha$ | inşa edilebilir hiyerarşinin $\alpha$ aşaması | @sec:cstr-levels |
| $\mathbf{L}$ | inşa edilebilir kümelerin sınıfı | @sec:cstr-levels |
| $\mathrm{Tr}$ | aritmetiğin doğru cümlelerinin Gödel numaraları | @sec:cstr-levels |
| $\mathbf{V} = \mathbf{L}$ | inşa edilebilirlik aksiyomu | @sec:cstr-minimal |
| $\sigma$ | aşamaları tanıyan cümle | @sec:cstr-recognition |
| $\mathbf{L}[A]$ | $A \cap N \in N$ olan en küçük iç model $N$; $A$ bir yüklemdir | @sec:cstr-relative |
| $\mathbf{L}(A)$ | $A \in N$ olan en küçük iç model $N$ | @sec:cstr-relative |
| $\mathrm{OD}$ | ordinal tanımlanabilir kümelerin sınıfı | @sec:cstr-hod |
| $\mathbf{HOD}$ | kalıtsal ordinal tanımlanabilir kümelerin sınıfı | @sec:cstr-hod |
