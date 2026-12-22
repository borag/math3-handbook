---
title: "Özet"
source: content/D5-coding-theory/09-reed-muller/summary.md
source_hash: "713fdbd5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Her $\mathbb{F}_2^m \to \mathbb{F}_2$ fonksiyonu, her değişkende derecesi en çok 1 olan tek bir polinomdur. $\operatorname{RM}(r, m)$ bunlardan toplam derecesi en çok $r$ olanlardan oluşur.
- Bu bir $[2^m, \sum_{i \le r} \binom{m}{i}, 2^{m-r}]$ kodudur. Duali $\operatorname{RM}(m - r - 1, m)$'dir.
- Bütün $(u, u + v)$ kelimelerinin kodunun uzaklığı $\min(2d_1, d_2)$'dir ve bu kuruluş $\operatorname{RM}(r, m)$'yi, uzunluğu bunun yarısı olan iki koddan kurar.
- $\mathbb{F}_q$ üzerinde toplam derecesi $d$ olan sıfırdan farklı bir polinomun $\mathbb{F}_q^m$'de en çok $d q^{m-1}$ sıfırı vardır.
- $r < m$ için Reed algoritması her katsayıyı bir çoğunluk oyuyla bulur ve $2^{m-r-1} - 1$ hatayı düzeltir.
- Walsh-Hadamard dönüşümü $\operatorname{RM}(1, m)$'nin bütün kelimelerine uzaklıkları verir. Hızlı biçimi $m 2^m$ toplama ve çıkarma gerektirir.
- Hadamard kodunda iki harf, iletinin bir bitini en az $1 - 2\delta$ olasılıkla verir.
- Reed-Muller kodları asimptotik olarak iyi değildir, ama ikili silinti kanalının kapasitesine ulaşır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $x_S$, $a_S$ | $i \in S$ olan $x_i$ değişkenlerinin çarpımı ve katsayısı | @sec:rmc-opening |
| $\operatorname{RM}(r, m)$ | mertebesi $r$ ve uzunluğu $2^m$ olan Reed-Muller kodu | @sec:rmc-definition |
| $(u, u + v)$ | yarıları $u$ ve $u + v$ olan kelime | @sec:rmc-plotkin |
| $e_i$ | $i$ yerinde bir tek 1 bulunan nokta | @sec:rmc-definition |
| $Q_S(b)$ | $b$'den geçen ve $S$'deki koordinatları serbest olan alt küp | @sec:rmc-majority |
| $H_m$ | mertebesi $2^m$ olan Sylvester matrisi | @sec:rmc-hadamard |
| $a \cdot x$ | $\mathbb{F}_2$'deki $a_1 x_1 + \dots + a_m x_m$ iç çarpımı | @sec:rmc-hadamard |
| $\widehat{F}$ | $F$'nin Walsh-Hadamard dönüşümü | @sec:rmc-hadamard |
