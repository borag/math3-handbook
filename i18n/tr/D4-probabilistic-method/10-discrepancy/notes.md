---
title: "Notlar"
source: content/D4-probabilistic-method/10-discrepancy/notes.md
source_hash: "6801bf9a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

@thm:dsc-random teoremindeki sınır, W. Hoeffding'in kuyruk sınırından çıkar [@hoeffding1963]. K. F. Roth 1964'te, $[n]$'nin her boyaması için, toplamı en az $n^{1/4}$ mertebesinde olan bir dizi bulunduğunu ispatladı [@roth1964]. J. Beck 1981'de bu mertebenin neredeyse keskin olduğunu gösterdi ve bunun için kısmi boyamalar yöntemini ortaya koydu. Aynı yıl Beck ve T. Fiala, @thm:dsc-beck-fiala teoremini yüzen boyamayla ispatladı ve sanılarını ifade etti [@beckfiala1981].

J. Spencer 1985'te, “Six standard deviations suffice” (Altı standart sapma yeter) başlıklı bir makalede, $n$ nokta üzerindeki $n$ kümenin diskrepansının en çok $6 \sqrt{n}$ olduğunu ispatladı [@spencer1985]. Birkaç yıl sonra E. D. Gluskin, dışbükey cisimlerin geometrisiyle başka bir ispat buldu. L. Lovász, J. Spencer ve K. Vesztergombi 1986'da kalıtsal ve doğrusal diskrepansı tanımladı ve @thm:dsc-lindisc teoremini ispatladı [@lovaszspencervesztergombi1986]. J. Matoušek ve J. Spencer 1996'da, $[n]$ içindeki dizilerin diskrepansının $n^{1/4}$ mertebesinde olduğunu gösterdi [@matousekspencer1996]. W. Banaszczyk 1998'de, her noktanın en çok $t$ kümede bulunduğu sistemler için $O(\sqrt{t \log n})$ sınırını ispatladı [@banaszczyk1998].

25 yıl boyunca Spencer teoreminin ispatları verimli bir algoritma vermedi. İlkini 2010'da N. Bansal verdi [@bansal2010]. S. Lovett ve R. Meka, @sec:dsc-algorithms kısmındaki ayrıt yürüyüşünü 2012'de buldu; dergideki biçimi 2015'te çıktı [@lovettmeka2015].

## Buradan nereye

Bu cildin Bölüm 11'i, @thm:dsc-random teoremindeki sınırı sağlayan bir boyamayı, kötümser kestiricilerle, deterministik bir algoritmayla bulur. Kutu sayımının arkasındaki entropi, daha sonraki bir cildin ele aldığı bilgi teorisinin konusudur.

## Başka kitaplar

[@alon2016, Bölüm 13] diskrepansı, Spencer teoremi, Beck-Fiala teoremi ve doğrusal diskrepansla birlikte ele alır. [@matousek1999, Bölüm 4] kombinatoryal diskrepansı, kısmi boyamalar ve Lovász, Spencer ve Vesztergombi'nin sınırlarıyla birlikte ele alır.
