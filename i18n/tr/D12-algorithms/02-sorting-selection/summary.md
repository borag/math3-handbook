---
title: Özet
source: content/D12-algorithms/02-sorting-selection/summary.md
source_hash: "7d895dc2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Eşit anahtarlar sıralarını koruyorsa bir sıralama kararlıdır, yalnızca $O(1)$ ek kelime gerektiriyorsa (yığıt için $O(\log n)$) yerindedir (@def:srt-stable). Eklemeli sıralama $\operatorname{inv}(a)$ kaydırma yapar ve rastgele bir permütasyonun ortalama $n(n-1)/4$ inversiyonu vardır (@prop:srt-insertion-inversions).
- İkili yığın, her anahtarın çocuklarından en az onlar kadar büyük olduğu bir dizidir (@def:srt-heap). Aşağıdan yukarıya kurma en çok $2(n - 1)$ karşılaştırma yapar (@prop:srt-build-heap) ve yığın sıralaması yerinde $O(n \log n)$ adımda çalışır (@thm:srt-heapsort).
- Bölüntüleme, bir diziyi bir pivot çevresinde ayırır (@lem:srt-partition). Rastgele hızlı sıralama her girdi için ortalama $2(n+1)H_n - 4n \le 2n \ln n$ karşılaştırma yapar (@thm:srt-quicksort-expected), en kötü durumda ise $n(n-1)/2$ karşılaştırma yapar.
- Her karşılaştırmalı sıralama ortalama en az $\log_2 n!$ karşılaştırma yapar (@thm:srt-average-lower-bound) ve uzunluğu $n$ olan iki listeyi birleştirmek için $2n - 1$ karşılaştırma gerekir (@prop:srt-merge-lower-bound).
- Sayarak sıralama ve taban sıralaması anahtarları indeks olarak kullanır ve tam sayıları doğrusal sürede sıralar (@prop:srt-radix-correct). Kova sıralaması düzgün dağılmış anahtarlarda doğrusal beklenen sürede çalışır (@prop:srt-bucket-expected).
- Minimum ile maksimumu birlikte bulmak için tam $\lceil 3n/2 \rceil - 2$ karşılaştırma gerekir (@prop:srt-min-max). Seçme, rastgele bir pivotla doğrusal beklenen sürede (@thm:srt-randomized-select), ortancaların ortancasıyla ise doğrusal en kötü durum süresinde çalışır (@thm:srt-linear-select).
