---
title: "Özet"
source: content/D5-coding-theory/13-list-decoding/summary.md
source_hash: "42dd3bee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Listeyle çözme, alınan kelimenin etrafındaki bir yuvarın bütün kod kelimelerini döndürür (@def:ldec-list-decodable).
- Johnson sınırı: göreli uzaklığı $\delta$ olan bir kodda, göreli yarıçapı $J_q(\delta) = \theta(1 - \sqrt{1 - \delta/\theta})$'dan küçük olan bir yuvar en çok $qdn$ kod kelimesi içerir (@thm:ldec-johnson). Bu, Elias-Bassalygo sınırını ispatlar (@prop:ldec-elias-bassalygo).
- $\operatorname{RS}_q[n, k]$ için listeler $n - \sqrt{n(k - 1)}$ yarıçapına kadar kısadır (@prop:ldec-rs-johnson).
- Listeyle çözme kapasitesi $1 - h_q(\rho)$'dur. Oranı daha küçük olan rastgele kodların listelerinin uzunluğu sabittir (@thm:ldec-capacity, @prop:ldec-capacity-converse).
- Sudan algoritması, alınan noktalarda sıfır olan bir $Q(x, y) \ne 0$ ve sonra onun $y - f(x)$ çarpanlarını bulur. Uzun kodlar için, $R < 1/3$ ise uzaklığın yarısından çok hatayı düzeltir (@thm:ldec-sudan).
- Bir noktada $r$ katlılığı $r(r + 1)/2$ doğrusal koşuldur. $rt > D$ ise $t$ uyuşması olan bir polinom bir çarpan verir (@prop:ldec-hasse-conditions, @thm:ldec-multiplicity).
- Guruswami-Sudan algoritması, $e < n - \sqrt{n(k - 1)}$ olan her $e$ sayıda hatayı, bir $r \le n(k - 1)$ katlılığıyla, polinom zamanda düzeltir (@thm:ldec-guruswami-sudan).
- Roth ve Ruckenstein'ın algoritması, $y - f(x)$ çarpanlarını katsayı katsayı bulur (@thm:ldec-roth-ruckenstein).
- Katlanmış Reed-Solomon kodları, büyük alfabelerle, $1 - R$ kapasitesine istenildiği kadar yaklaşır (@prop:ldec-folded).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $J_q(\delta)$ | Johnson sınırının göreli yarıçapı | @sec:ldec-johnson |
| $N_k(D)$ | ağırlıklı derecesi en çok $D$ olan tek terimlilerin sayısı | @sec:ldec-sudan |
| $Q$ | listeyle bir çözücünün $Q(x, y)$ interpolasyon polinomu | @sec:ldec-sudan |
| $Q^{[u,v]}$ | Hasse türevi | @sec:ldec-multiplicity |
| $r$ | interpolasyon polinomunun alınan noktalardaki katlılığı | @sec:ldec-gs |
| $D$ | interpolasyon polinomunun ağırlıklı derecesi için sınır | @sec:ldec-gs |
| $t$ | listeyle bir çözücünün gerektirdiği uyuşmaların sayısı | @sec:ldec-gs |
