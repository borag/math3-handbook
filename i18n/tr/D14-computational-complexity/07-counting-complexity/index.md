---
title: "Sayma: #P, permanent ve Toda teoremi"
source: content/D14-computational-complexity/07-counting-complexity/index.md
source_hash: "20af43fa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üç kişi üç işe başvuruyor. Her kişi işlerin bazılarını yapabilir ve her iş bir kişi gerektirir. Bütün işleri doldurmanın bir yolu var mıdır? Eşlemeler için bir algoritma bunu polinom zamanda cevaplar. Kaç yol vardır? Üç kişi için elle sayarız (@fig:shrp-matchings). Yüz kişi için böyle bir algoritma yardımcı olmaz ve @sec:shrp-opening kısmındaki formülün yaklaşık $2^{100}$ terimi vardır.

::: figure fig:shrp-matchings {fig=d14-shrp-matchings width=1}
Üç kişili ve üç işli iki parçalı bir çizge, matrisi ve üç mükemmel eşlemesi. Her eşleme, her satırda bir ve her sütunda bir tane olmak üzere, $1$ olan üç eleman seçer.
:::

Bu bölüm, her türden sertifika için “kaç tane?” sorusunu inceler. Bulmanın kolay olduğu yerlerde bile saymanın zor olduğu ortaya çıkar. Bir kez yapılan bir sayım, polinom hiyerarşisinin bütün sorularının cevaplarını içerir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- permanentları hesaplamak ve onları eşlemelerin ve döngü örtülerinin sayısı olarak okumak;
- bir sayma probleminin #P-tam olduğunu göstermek;
- bir formülü, permanentı onu sağlayan atamaları sayan bir matrise dönüştürmek;
- rastgele bir doğru kullanarak bir permanentı, rastgele matrislerin permanentlarından bulmak;
- büyüklüğü bilinmeyen bir kümeyi rastgele doğrusal denklemlerle bir elemana indirmek;
- bir sayma kâhinine sorulan tek bir sorunun polinom hiyerarşisinin her kümesine karar verdiğini ispatlamak;
- bir sayıyı, $\mathrm{NP}$ içindeki bir kâhinle ya da rastgele örneklerle yaklaşık olarak bulmak.

## Ön koşullar

Makinelerden formüllere indirgemeyi (@sec:npcr-short), kâhinleriyle birlikte polinom hiyerarşisini (@sec:phie-levels) ve rastgele seçimler yapan makineler için hata azaltmayı (@sec:bppr-amplify) bilmeniz gerekir. A1'den permütasyonlar üzerinde bir toplam olarak determinantı (@thm:det-formula), P1 ve P3'ten de Markov, Chebyshev ve Hoeffding eşitsizliklerini bilmeniz gerekir.
