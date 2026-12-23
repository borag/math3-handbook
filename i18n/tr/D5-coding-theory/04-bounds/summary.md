---
title: "Özet"
source: content/D5-coding-theory/04-bounds/summary.md
source_hash: "e352659a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $A_q(n, d)$, $q$ harf üzerinde, uzunluğu $n$ olan ve bütün uzaklıkları en az $d$ olan bir kodun en büyük büyüklüğüdür. $d$ tek sayıysa $A_2(n, d) = A_2(n + 1, d + 1)$'dir.
- Singleton: $A_q(n, d) \le q^{n - d + 1}$. Eşitliği sağlayan kodlar MDS kodlarıdır. Doğrusal bir kod, ancak ve ancak bir üreteç matrisinin herhangi $k$ sütunu bağımsızsa bir MDS kodudur ve o zaman $k \le n - 1$ için duali de bir MDS kodudur.
- Hamming: $t = \lfloor (d - 1)/2 \rfloor$ ile $A_q(n, d) \, V_q(n, t) \le q^n$. Eşitliği sağlayan kodlar mükemmel kodlardır.
- Plotkin: $d > \theta n$ için $A_q(n, d) \le d/(d - \theta n)$. Kısaltma yoluyla daha küçük $d$ için de oranı sınırlar.
- Gilbert-Varshamov: açgözlü bir seçimle $A_q(n, d) \ge q^n/V_q(n, d - 1)$. $H$'nin sütunlarının seçimi ve rastgele bir doğrusal kod, neredeyse aynı büyüklükte doğrusal kodlar verir.
- $0 < \delta < \theta$ için uzun kodların en iyi oranı, $1 - h_q(\delta)$ ile $1 - \delta$, $1 - h_q(\delta/2)$ ve $1 - \delta/\theta$ sayılarının en küçüğü arasındadır. Daha iyi üst sınırlar bilinir ve ikili kodlar için gerçek değer hâlâ açık bir sorudur.
- Rastgele doğrusal kodlar asimptotik olarak iyidir. Hamming kodları ve simpleks kodları değildir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $A_q(n, d)$ | uzunluğu $n$ olan ve bütün uzaklıkları en az $d$ olan bir kodun en büyük büyüklüğü | @sec:cbd-opening |
| $\theta$ | $1 - 1/q$ sayısı | @sec:cbd-plotkin |
| $\alpha_q(\delta)$ | göreli uzaklığı en az $\delta$ olan uzun kodların en iyi oranı | @sec:cbd-asymptotic |
| $H_r$ | $\mathbb{F}_q^r$'nin her doğrusundan birer sütunu olan bir matris | @sec:cbd-explicit |
