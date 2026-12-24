---
title: Özet
source: content/D1-discrete-mathematics/14-ramsey/summary.md
source_hash: "6208151d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $K_n$ çizgesinin ayrıtlarının $r$ renkle boyanması, ayrıtlardan $\{1, \dots, r\}$ kümesine giden herhangi bir fonksiyondur ve köşelerde hiçbir koşul yoktur. Bir köşe kümesinin içindeki bütün ayrıtlar tek renkliyse bu küme tek renklidir (@def:monochromatic).
- $K_6$ çizgesinin ayrıtlarının iki renkle her boyanmasında tek renkli bir üçgen vardır. Beşgen ile beş köşeli yıldız ise $K_5$'in yetmediğini gösterir (@thm:r33, @ex:ram-k5).
- Ramsey sayısı $R(s, t)$, $K_n$ çizgesinin kırmızı ve mavi her boyanmasında kırmızı bir $K_s$ ya da mavi bir $K_t$ bulunmasını sağlayan en küçük $n$ sayısıdır (@def:ramsey-number). Çizgelerde bu, büyüklüğü $s$ olan bir klik ya da büyüklüğü $t$ olan bir bağımsız küme demektir.
- Bir köşede yapılan ayırma (@lem:ram-split), sayıların var olduğunu ispatlar (@thm:ramsey-finite) ve $R(s, t) \le R(s - 1, t) + R(s, t - 1)$ ile $R(s, t) \le \binom{s + t - 2}{s - 1}$ eşitsizliklerini verir. Böylece $R(k, k) < 4^{k-1}$ olur (@thm:ramsey-upper-bound).
- Kesin değerler nadirdir: $R(3, 3) = 6$, $R(3, 4) = 9$, $R(4, 4) = 18$, $R(4, 5) = 25$ ve $43 \le R(5, 5) \le 46$ (@fig:ramsey-table).
- İki rengi tek renkte birleştirmek, Ramsey teoremini $r$ renk için ispatlar (@thm:ram-multicolor). Üçgenler için $R(3, 3, 3) = 17$ olur (@prop:ram-r333).
- Boyamaları saymak, bir inşa vermeden $R(k, k) > 2^{k/2}$ eşitsizliğini ispatlar: $n \le 2^{k/2}$ olduğunda $K_n$ çizgesinin boyamalarının çoğu iyidir (@thm:erdos-lower-bound).
- Schur teoremi: $\{1, \dots, R_r(3) - 1\}$ kümesinin $r$ renkle her boyanmasında aynı renkte olan $x$, $y$ ve $x + y$ vardır. İspat, $\{i, j\}$ ayrıtını $|i - j|$ sayısının rengiyle boyar (@thm:schur).
- $\mathbb{N}$ kümesinin ikililerinin iki renkle her boyanmasında sonsuz bir tek renkli küme vardır (@prop:ramsey-infinite-pairs). İspat, sonsuz güvercin yuvası ilkesini iki kez kullanır.
- Van der Waerden teoremi, yeterince uzun bir aralığın her boyanmasında tek renkli aritmetik dizilerin bulunduğunu söyler (@thm:van-der-waerden).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $R(s, t)$ | Ramsey sayısı $R(s, t)$; $K_n$ çizgesinin ayrıtlarının kırmızı ve mavi her boyanmasında kırmızı bir $K_s$ ya da mavi bir $K_t$ bulunmasını sağlayan en küçük $n$ | @sec:ramsey-numbers |
