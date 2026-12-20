---
title: Özet
source: content/S13-data-and-chance/10-fair-games/summary.md
source_hash: "0394874b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bölümün başında Mai, çarpımlar çift ya da tek olduğu için çarpım oyununun adil olduğunu düşündü. Ama iki zarın 36 ikilisinden 27'si çift çarpım verir, bu yüzden Mai $\tfrac{3}{4}$ olasılıkla kazanır.
- Adil oyun, her oyuncunun kazanma olasılığının aynı olduğu oyundur. İki oyuncu varsa ve beraberlik yoksa bu, her oyuncunun $\tfrac{1}{2}$ olasılıkla kazanması demektir (@prop:fair-half).
- Bir oyunun adil olup olmadığına karar vermek için eş olasılıklı çıktıları bir tabloda ya da bir ağaçta sıralayın. Sonuç türleri her zaman eş olasılıklı değildir.
- Kazancın beklenen değeri $E = p_1 \times w_1 + \ldots + p_k \times w_k$ toplamıdır: her kazanç kendi olasılığıyla çarpılır ve sonuçlar toplanır.
- $n$ oyunun oyun başına ortalama kazancı, olasılıkların yerine $\tfrac{f_i}{n}$ bağıl sıklıklarının konduğu aynı toplamdır (@prop:fair-mean). Çok sayıda oyunda bu ortalama $E$ değerinin yakınında bir değere oturur.
- Beklenen değer, tek bir oyunun kazancı değildir. Bir zar oyununda $E = 3.5$'tir, ama hiçbir oyun tek başına 3.5 ödemez.
- Bir oyunun adil fiyatı, onun beklenen değeridir. Adil fiyatta oyuncunun beklenen kazancı ile beklenen kaybı dengelenir (@prop:fair-balance).
- İki oyunculu adil olmayan bir oyun, puanlar $q : p$ oranında verilirse adil olur (@prop:fair-points).
- Madenî paranın belleği yoktur: herhangi bir sonuç listesinden sonra bir sonraki atış $\tfrac{1}{2}$ olasılıkla turadır (@prop:fair-memory).
- Seri, aynı sonuçlardan oluşan bir bloktur. Gerçek atışlarda her iki komşu ikili için yaklaşık bir değişim görülür ve uzun seriler sık rastlanan bir durumdur.

## Semboller

- $E$: bir oyunun kazancının beklenen değeri.
- $w_1, \ldots, w_k$ ve $p_1, \ldots, p_k$: bir oyunun olası kazançları ve bunların olasılıkları.
- $f_i$: $n$ oyun içinde $w_i$ kazancının görüldüğü oyunların sayısı.
- $c$: bir oyunun fiyatı.
- $G$ ve $L$: oyuncunun $c$ fiyatındaki beklenen kazancı ve beklenen kaybı.
