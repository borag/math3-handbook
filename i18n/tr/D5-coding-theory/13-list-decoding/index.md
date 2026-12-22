---
title: "Listeyle çözme: Sudan ve Guruswami-Sudan algoritmaları"
source: content/D5-coding-theory/13-list-decoding/index.md
source_hash: "3ed2db79"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\operatorname{RS}_{32}[32, 4]$'ün bir kelimesi ulaşıyor ve 32 harfinin 20'si yanlış. Bölüm 8'in çözücüleri 14 hatada durur. Alıcı ileti hakkında yine de ne öğrenebilir?

::: figure fig:ldec-opening {fig=d5-ldec-opening width=0.85}
Her $r$ katlılığı için, Guruswami-Sudan algoritmasının $\operatorname{RS}_{32}[32, 4]$ için düzelttiği hataların sayısı. Kesikli doğru 14 tek türlü çözme yarıçapı, kesintisiz doğru $32 - \sqrt{96} \approx 22.2$'dir.
:::

Alıcı, alınan kelimeye belirli bir uzaklık içindeki bütün kod kelimelerinin bir listesini isteyebilir. Listenin en küçük uzaklığın yarısının çok ötesinde bile kısa olduğunu ve iki değişkenli bir polinomun onu bulduğunu gösteriyoruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Hamming yuvarındaki kod kelimelerinin sayısını sınırlamak ve bundan Elias-Bassalygo sınırını ispatlamak;
- listeyle bir çözücünün verilen bir oranda kaç hatayı düzeltebileceğini ve neden hiçbir kodun daha iyisini yapmadığını söylemek;
- bir Reed-Solomon kodunun, alınan bir kelimenin yakınındaki bütün kod kelimelerini iki değişkenli interpolasyonla bulmak;
- $n - \sqrt{n(k - 1)}$ yarıçapına ulaşmak için katlılığı yüksek sıfırlar kullanmak ve parametreleri seçmek;
- iki değişkenli bir polinomun $y - f(x)$ çarpanlarını bulmak.

## Ön koşullar

Bu ciltten Hamming yuvarları (@def:chan-ball), entropi fonksiyonu (@def:chan-entropy), asimptotik sınırlar (@thm:cbd-asymptotic), Reed-Solomon kodları (@def:rsb-rs) ve Berlekamp-Welch algoritması (@alg:bwd-welch) gerekir. A1'den Cauchy-Schwarz eşitsizliği (@thm:cauchy-schwarz) ve rank-sıfırlık teoremi (@thm:rank-nullity-maps) gerekir. A5'ten monik bir polinoma bölme (@thm:pring-division) gerekir. Bir kökün katlılığı S17'dedir (@def:pgr-multiplicity).

Bölüm 8'deki gibi, 0 polinomunun derecesi $-\infty$'dur. $\operatorname{RS}_q[n, k]$ kodunun noktaları $\alpha_1, \dots, \alpha_n$'dir ve harfleri 1'den $n$'ye kadar numaralanır.
