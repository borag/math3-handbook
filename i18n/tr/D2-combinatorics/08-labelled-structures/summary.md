---
title: Özet
source: content/D2-combinatorics/08-labelled-structures/summary.md
source_hash: "beab3b36"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir etiketli sınıfın nesneleri $[n]$ etiket kümeleri üzerinde kurulur ve her büyüklükte sonlu sayıda nesne vardır. Sınıfın üstel üreteç fonksiyonu $a_n x^n/n!$ terimlerinin toplamıdır ve $a_n/n!$, $n$ büyüklüğündeki biçimler üzerinden $1/s$ değerlerinin toplamıdır; burada $s$, bir biçimin simetrilerini sayar.
- $\mathcal{A} \star \mathcal{B}$ etiketli çarpımı, etiketleri iki nesne arasında $\binom{n}{k}$ yolun hepsiyle paylaştırır ve serisi $A(x) B(x)$'tir. $\mathcal{A}$ nesnelerinin dizilerinin, kümelerinin ve devirlerinin serileri $1/(1 - A)$, $\exp A$ ve $\log \frac{1}{1 - A}$'dır.
- Kavanozların, permütasyonların, devirli permütasyonların ve küme bölüntülerinin serileri $\exp x$, $1/(1 - x)$, $\log \frac{1}{1 - x}$ ve $\exp(\exp x - 1)$'dir. Sıralı küme bölüntülerinin serisi $1/(2 - \exp x)$'tir.
- Üstel formül: her nesne bağlantılı parçalarının kümesiyse $G = \exp C$ ve $g_n = \sum_k \binom{n-1}{k-1} c_k \, g_{n-k}$. Parçalar için ikinci bir $u$ değişkeni $\exp(u C)$ verir.
- Bağlantılı etiketli çizgelerin serisi $\log \sum_n 2^{\binom{n}{2}} x^n/n!$'dir ve etiketli çizgelerin hemen hepsi bağlantılıdır.
- Parçaların büyüklüklerine konan kısıtlamalar involüsyonları $\exp(x + x^2/2)$, düzensiz sıralamaları $e^{-x}/(1 - x)$ ve blok büyüklükleri verilmiş küme bölüntülerini verir. İki türden Stirling sayılarının serileri $\exp(u (\exp x - 1))$ ve $(1 - x)^{-u}$'dur ve Dobiński formülü $B_n = \frac{1}{e} \sum_m m^n/m!$ eşitliğidir.
- Köklü etiketli ağaçlar $T = x \exp T$ denklemini sağlar ve $[n]$ kümesinin dönüşümleri, köklü ağaçlardan oluşan devirlerin kümeleridir; serileri $1/(1 - T)$'dir.
- Alterne permütasyonların serisi $\sec x + \tan x$'tir. Euler zikzak sayıları $2 E_{n+1} = \sum_k \binom{n}{k} E_k E_{n-k}$ bağıntısını sağlar ve boustrophedon onları yalnızca toplama yaparak hesaplar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{A} \star \mathcal{B}$ | iki etiketli sınıfın etiketli çarpımı; etiketler her biçimde paylaştırılır | @sec:lbl-constructions |
| $\operatorname{SET}(\mathcal{A})$ | bir etiketli sınıfın nesnelerinden oluşan sonlu kümelerin sınıfı; etiketler paylaştırılır | @sec:lbl-constructions |
