---
title: Özet
source: content/C7-combinatorial-optimization/01-graph-problems/summary.md
source_hash: "51f915d1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir kombinatoryal optimizasyon probleminin bir örneğinde sonlu bir temel küme, bir kuralın verdiği bir olurlu kümeler ailesi ve maliyetler vardır (@def:gopt-problem). Aile boş, maliyetler negatif olabilir.
- Güçlü polinom zamanlı bir algoritmada adım sayısı maliyetlerin büyüklüğüne bağlı değildir ve bütün sayılar kısa kalır (@def:gopt-strongly-polynomial). Yok etme böyle bir algoritmadır, çünkü her eleman iki alt determinantın oranıdır (@thm:gopt-gauss).
- “Evet”in de “hayır”ın da kısa sertifikaları varsa bir sorunun iyi bir karakterizasyonu vardır (@def:gopt-good-characterization). Rasyonel bir $Ax \le b$ sisteminin ya kısa bir çözümü ya da kısa bir Farkas vektörü vardır (@prop:gopt-lp-certificate).
- Optimal değer için bir yordam, $\lvert E \rvert + 1$ çağrıyla bir optimal çözüm verir: maliyetleri birbiri ardına 1 artırın ve değer aynı kalıyorsa artırmayı koruyun (@thm:gopt-self-reduction).
- Bir oran, cevabı her örnekte optimal değerle karşılaştırır (@def:gopt-ratio). Maksimal bir eşlemenin uçları, oranı 2 olan bir köşe örtüsüdür (@thm:gopt-vertex-cover-two).
- Bir gevşetme daha çoğuna izin verir ve maliyeti daha fazla değildir, dolayısıyla değeri optimal değeri sınırlar (@def:gopt-relaxation).
- En büyük ağırlıklı eşlemeler ile en küçük maliyetli mükemmel eşlemeler birbirine çevrilir (@prop:gopt-matching-transform). En kısa kapalı yürüyüşler, metrik kapanışın en kısa turlarıdır (@prop:gopt-metric-closure).
- Sırt çantası probleminin, yuvarlanmış değerler ve değerler üzerinde bir tablo yoluyla, $O(n^3/\varepsilon)$ aritmetik adımlı tam polinom zamanlı bir yaklaşım şeması vardır (@def:gopt-fptas, @thm:gopt-knapsack-fptas).
- Eksiksiz arama (@alg:gopt-brute-force), küçük örneklerde hızlı algoritmalar için bir hakemdir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{opt}$ | bir örneğin optimal değeri | @sec:gopt-instance |
| $c(F)$ | $F$'nin $e$ elemanlarının $c(e)$ maliyetlerinin toplamı | @sec:gopt-instance |
| $\delta(U)$ | tam olarak bir ucu $U$'da olan ayrıtların kümesi | @sec:gopt-instance |
| $\nu(G)$ | $G$'nin bir eşlemesinin en büyük büyüklüğü | @sec:gopt-characterization |
| $\beta(G)$ | $G$'nin bir köşe örtüsünün en küçük büyüklüğü | @sec:gopt-characterization |
| $d(u, v)$ | $u$'dan $v$'ye bir yolun en küçük maliyeti | @sec:gopt-transform |
| $L(i, p)$ | ilk $i$ öğeden oluşan, değeri $p$ olan bir kümenin en küçük ağırlığı | @sec:gopt-knapsack |
