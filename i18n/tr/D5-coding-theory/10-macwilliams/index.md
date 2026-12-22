---
title: "Ağırlık sayaçları ve MacWilliams özdeşliği"
source: content/D5-coding-theory/10-macwilliams/index.md
source_hash: "fddf0da5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir alıcı 7 bitlik her bloğu Hamming kodunun üç denetimiyle test eder. Bir denetim başarısız olursa bloğu yeniden ister. Yanlış bir blok ne sıklıkla üç denetimin hepsinden geçer?

::: figure fig:macw-opening {fig=d5-macw-opening width=0.8}
Yanlış bir bloğun bütün denetimlerden geçmesi olasılığı, kanalın $p$ çapraz geçiş olasılığına karşı. $[7, 4]$ Hamming kodu için bu olasılık $p = 1/2$'de $15/128$'e kadar büyür. $\{0000000, 1000000\}$ kodu için maksimum $p = 1/7$'dedir.
:::

@fig:macw-opening içindeki cevap, her ağırlıktan kaç kod kelimesi olduğuna bağlıdır. Denetimi az olan uzun bir kodun, listelenemeyecek kadar çok kelimesi vardır. Bu bölümün ana teoremi bu sayıları, küçük olan dual koddan hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- saptanmayan bir hatanın olasılığını bir kodun ağırlıklarından hesaplamak;
- MacWilliams özdeşliğini karakterlerle ispatlamak ve bir dual kodun ağırlıklarını bulmak;
- Krawtchouk polinomlarını kullanmak ve MDS kodlarının ağırlıklarını bulmak;
- öz-dual bir kodun en küçük uzaklığını Gleason teoremiyle sınırlamak;
- $A_q(n, d)$ için bir doğrusal programla bir üst sınır ispatlamak ve onun sertifikasını kontrol etmek.

## Ön koşullar

Dual kod (@def:lcod-dual, @thm:lcod-dual-dimension), Bölüm 3'ün Hamming, simpleks ve Golay kodları, MDS kodları (@def:cbd-mds) ve iz (@thm:ffc-trace-functionals) gerekir. A1'den alt uzaylar ve doğrusal dönüşümler, A2'den ayrık Fourier dönüşümü (@def:cip-dft) ve D2'den Lagrange tersinmesi (@thm:lgi-lagrange-powers) gerekir.

$z$'nin bir $F$ polinomu ya da kuvvet serisi için $[z^k] F$, $z^k$'nin katsayısıdır.
