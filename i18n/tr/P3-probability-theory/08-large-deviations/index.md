---
title: Büyük sapmalar ve Cramér teoremi
source: content/P3-probability-theory/08-large-deviations/index.md
source_hash: "827b452b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hilesiz bir madenî parayı $1000$ kez atın. Tura sayısı $500$ civarındadır ve merkezî limit teoremi ne kadar yakın olduğunu söyler: yaklaşık $0.95$ olasılıkla $500$'e en çok $\pm 31$ uzaklıktadır. $800$ ya da daha fazla tura gelme olasılığı nedir? Kesin cevap $8.2 \times 10^{-86}$'dır. Normal yaklaşım $1.4 \times 10^{-80}$ verir; bu, kesin cevabın $170\,000$ katıdır. $600$ ya da daha fazla tura için iki sayı iyi uyuşur, ama $800$ için merkezî limit teoremi beş büyüklük mertebesi kadar yanılır. @fig:ldev-opening, $n = 25, 50, \ldots, 1000$ için iki kuyruğu gösteriyor.

::: figure fig:ldev-opening {fig=p3-ldev-opening width=1.0 panels=2}
Hilesiz bir madenî para için $x = 0.6$ ve $x = 0.8$ değerlerinde $p_n = \mathbb{P}(S_n \ge xn)$ kuyruğu. (a) $\log_{10} p_n$ değerinin $n$'ye göre grafiği: kesin kuyruk (noktalar), normal yaklaşım (kesikli çizgi) ve $e^{-n I(x)}$ Chernoff sınırı (düz çizgi). Burada $I$, @eq:ldev-coin-rate ile verilir. (b) $-\frac1n \log p_n$ üssü (noktalar), $I(x)$ değerine (düz çizgi) yaklaşır. Normal yaklaşımın limitteki üssü $2(x - \frac12)^2$'dir (kesikli çizgi) ve bu değer $x = 0.8$ için fazla küçüktür.
:::

Bu bölüm böyle seyrek olaylar hakkındadır: $n$ bağımsız terimin toplamının $\sqrt{n}$ mertebesinde değil, $n$ mertebesinde sapmaları. Bunların olasılıkları $n$ ile üstel olarak azalır ve üs, moment üreten fonksiyondan bir Legendre dönüşümü ile gelen bir $I$ fonksiyonudur. Cramér teoremi $\mathbb{P}(S_n \ge nx) = e^{-n I(x) + o(n)}$ olduğunu söyler. Üst sınır, P1'deki Chernoff sınırıdır. Alt sınır bir olasılık değişiminden gelir: dağılımı seyrek değer tipik olacak biçimde eğin ve eğmenin bedelini onun yoğunluğuyla ödeyin.

Aynı fikirler bir zarın ampirik sıklıkları için de işler. Orada üs göreli entropidir ve ispat, verilen sıklıklara sahip dizileri sayar. Bölümü üç kullanımla bitiriyoruz: seyrek olayların simülasyonu, bir sigorta şirketinin iflası ve bir istatistiksel testin hatası.

Go örnekleri, binom ve zar toplamlarının kesin kuyruklarını, oran fonksiyonlarını ve seyrek olasılıkların sade ve eğilmiş kestirimlerini hesaplar. Go'nun `rand.New(rand.NewPCG(s, 2026))` üreteci için bir $s$ tohumu belirtirler. Şekil programları numpy üretecini kullanır, bu yüzden örneklemleri Go örneklerinin örneklemlerinden farklıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir binom toplamının kesin kuyruğunu hesaplamak ve merkezî limit teoreminin ortalamadan uzakta neden geçersiz kaldığını açıklamak;
- yaygın dağılımlar için $\Lambda$ kümülant üreten fonksiyonunu ve onun Legendre dönüşümü $I$'yı hesaplamak ve $I$'nın özelliklerini ispatlamak;
- Cramér üst sınırını her $n$ için ispatlamak ve kapalı kümeler için kullanmak;
- bir dağılımı üstel olarak eğmek ve ortalaması verilen bir değer olan eğilmiş dağılımı bulmak;
- alt sınırı eğmeyle elde ederek Cramér teoremini ispatlamak;
- sonlu bir alfabenin tiplerini saymak ve Sanov teoremini tipler yöntemiyle ispatlamak;
- Cramér oranını en küçük göreli entropi olarak elde etmek;
- bir seyrek olasılığı önem örneklemesiyle kestirmek ve bir sigorta şirketinin iflas olasılığını sınırlamak.

## Ön koşullar

P1'den Markov eşitsizliğine, Jensen eşitsizliğine, moment üreten fonksiyona ve Chernoff sınırına ihtiyacınız var (Bölüm 4, 9 ve 10). N6'dan Hölder eşitsizliğine ihtiyacınız var (Bölüm 8). N1'den dışbükey fonksiyonlara ve Stirling formülüne ihtiyacınız var. Bölüm 2'den olasılık değişimlerine ve @eq:pexp-tilt içindeki üstel eğmeye, Bölüm 6'dan merkezî limit teoremine ihtiyacınız var.
