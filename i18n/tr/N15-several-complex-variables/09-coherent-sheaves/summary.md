---
title: "Özet"
source: content/N15-several-complex-variables/09-coherent-sheaves/summary.md
source_hash: "f10cabb8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir modül demeti, her noktanın yakınında sonlu sayıda üreteci varsa ve sonlu sayıda kesit arasındaki bağıntılar da aynı özelliği taşıyorsa koherenttir (@def:ochr-coherent). Bir noktadaki üreteçler onun yakınında da üretir (@lem:ochr-near).
- $\mathcal{O}$ demeti ve onun $\mathcal{O}^p$ kuvvetleri koherenttir (@thm:ochr-oka). İspat, Weierstrass polinomlarına böler ve bir değişkeni eksik olan bir doğrusal sistemi çözer.
- Bir kısa tam dizideki üç demetten ikisi koherentse üçüncüsü de koherenttir (@thm:ochr-serre). Çekirdekler, görüntüler, koçekirdekler, toplamlar, kesişimler, tensör çarpımları, $\mathcal{H}om$, sıfırlayanlar ve $(\mathcal{F} : g)$ koherenttir (@cor:ochr-calculus).
- Koherent bir demetin desteği analitiktir (@prop:ochr-support). Demet, iç noktası olmayan analitik bir kümenin dışında, yerel serbesttir (@prop:ochr-free).
- Analitik bir kümenin ideal demeti koherenttir (@thm:ochr-cartan). Demek ki tekil noktalar, boyutu daha küçük olan analitik bir küme oluşturur (@thm:ochr-singular).
- Bir karmaşık analitik uzayın, halkaları $\mathcal{O}/\mathcal{I}$ olan yerel modelleri vardır ve nilpotent elemanlara izin verilir (@def:ochr-space).
- Koherent demetlerin sonlu dönüşümler altındaki direkt görüntüleri koherenttir ve sapları lif üzerinden çarpımlardır (@thm:ochr-finite). Bir lifin sayısı ancak ve ancak $\mathcal{O}_X$'in direkt görüntüsü yerel serbestse sabittir (@prop:ochr-count).
- Koherent bir demetin, her noktanın yakınında, uzunluğu en çok $n$ olan bir serbest çözülümü vardır (@thm:ochr-syzygies, @cor:ochr-resolution).
- İspatsız ifade edilenler: @thm:ochr-grauert ve @thm:ochr-cartan-serre.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{R}(s_1, \dots, s_p)$ | $s_1, \dots, s_p$ kesitleri arasındaki bağıntılar demeti | @sec:ochr-coherent |
| $(\mathcal{F} : g)$ | $gs \in \mathcal{F}$ olan $s$ kesitlerinin demeti | @sec:ochr-calculus |
| $\mathcal{H}om(\mathcal{F}, \mathcal{G})$ | $\mathcal{F}$'den $\mathcal{G}$'ye homomorfizmaların demeti | @sec:ochr-calculus |
| $\operatorname{Ann}(\mathcal{F})$ | $\mathcal{F}$'yi sıfırlayan fonksiyonların demeti | @sec:ochr-calculus |
| $\mathcal{F}(x)$ | $\mathcal{F}$ demetinin $x$'teki $\mathcal{F}_x/\mathfrak{m}_x\mathcal{F}_x$ lifi | @sec:ochr-calculus |
| $\mathcal{I}_A$ | analitik $A$ kümesinin ideal demeti | @sec:ochr-cartan |
| $V(\mathcal{I})$ | $\mathcal{I}$ idealler demetinin sıfır kümesi | @sec:ochr-cartan |
| $F^{\#}$ | holomorf bir $F$ dönüşümünün $\mathcal{O}_Y \to F_\ast\mathcal{O}_X$ homomorfizması | @sec:ochr-spaces |
| $F_\ast\mathcal{F}$ | $\mathcal{F}$'nin $F$ altındaki direkt görüntüsü | @sec:ochr-finite |
| $\nu(y)$ | $y$ üzerindeki lifin, katlılıklarla sayılan sayısı | @sec:ochr-finite |
| $R^qF_\ast\mathcal{F}$ | $F^{-1}(V)$ kümeleri üzerindeki kohomolojinin demeti | @sec:ochr-grauert |
