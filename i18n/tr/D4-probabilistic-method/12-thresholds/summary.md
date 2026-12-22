---
title: "Özet"
source: content/D4-probabilistic-method/12-thresholds/summary.md
source_hash: "f1a45a31"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Aşikâr olmayan bir $\mathcal{F}$ yukarı kümesi için $\mu_p(\mathcal{F})$, $0$'dan $1$'e artar ve $p_c(\mathcal{F})$ kritik olasılığı, $\mu_p(\mathcal{F}) = 1/2$ olan $p$'dir.
- Bir örtünün her minimal elemanın içinde bir üyesi vardır ve $p$'deki bedeli $\sum_T p^{|T|}$'dir. $q(\mathcal{F})$ beklenen değer eşiği, bedeli en çok $1/2$ olan bir örtünün bulunduğu en büyük $p$'dir ve $q(\mathcal{F}) \le p_c(\mathcal{F})$ olur.
- $n \times n$ bir ızgaranın satırları için $q < 1/n$'dir ve $p_c$, $(\ln n)/n$ mertebesindedir; dolayısıyla bir $\ln \ell$ çarpanı gerekebilir.
- Zayıf örtüler $q(\mathcal{F}) \le q_f(\mathcal{F}) \le p_c(\mathcal{F})$ verir ve minimal elemanlar üzerindeki $\tau$-yayılmış bir ölçü $q_f(\mathcal{F}) \le \tau$ verir.
- Park-Pham teoremi: $p_c(\mathcal{F}) \le 16 \, q(\mathcal{F}) \big( \lfloor \log_2 \ell(\mathcal{F}) \rfloor + 1 \big)$. Turlarla kurulan rastgele bir küme $\mathcal{F}$ içinde değilse büyük parçaları bir örtü oluşturur ve bu örtü ortalamada ucuzdur.
- Yayılmış ölçüler, Hamilton döngüleri ve derecesi sınırlı kapsayan ağaçlar için $O(\log n / n)$, $k$-düzgün hiperçizgelerin mükemmel eşlemeleri için $O(\log n / n^{k-1})$ eşiklerini verir.
- Büyüklüğü $w$ olan $w! \, (r - 1)^w$'den çok küme, $r$ taç yapraklı bir ayçiçeği içerir. Yayılmış aileler Alweiss, Lovett, Wu ve Zhang'ın $(C r^3 \ln w \ln \ln w)^w$ sınırını verir.
- Teoremdeki en iyi sabit bilinmemektedir. 2026 tarihli, hakem değerlendirmesinden geçmemiş iki ön baskı, Talagrand'ın $q_f \le K' q$ sanısının ve ayçiçeği sanısının ispatlarını verdiğini öne sürüyor.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $p_c(\mathcal{F})$ | bir $\mathcal{F}$ yukarı kümesinin kritik olasılığı; $\mu_p(\mathcal{F}) = 1/2$ olan $p$ | @sec:kkc-opening |
| $\ell(\mathcal{F})$ | bir $\mathcal{F}$ yukarı kümesinin bir minimal elemanının en büyük büyüklüğü | @sec:kkc-opening |
| $q(\mathcal{F})$ | bir $\mathcal{F}$ yukarı kümesinin beklenen değer eşiği; $\mathcal{F}$'nin $p$-küçük olduğu en büyük $p$ | @sec:kkc-expectation |
| $q_f(\mathcal{F})$ | bir $\mathcal{F}$ yukarı kümesinin kesirli beklenen değer eşiği | @sec:kkc-conjecture |
