---
title: "Liouville-Arnold teoremi"
source: content/C8-classical-mechanics/10-liouville-arnold/index.md
source_hash: "977b2c9b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir gezegen bir periyottan sonra yerine döner. @fig:larn-opening içindeki eğri hiçbir zaman geri dönmez, ama düzensiz değildir: iki frekansı vardır ve bir dikdörtgeni düzgün biçimde doldurur. Serbest bir katı cisim de benzer biçimde hareket eder. Bölüm 2'deki çift sarkacın hareketleri farklı görünür: başlangıçları neredeyse aynı olan iki hareket hızla ayrılır. Farkı yaratan nedir?

::: figure fig:larn-opening {fig=c8-larn-opening width=0.95}
Birbirini etkilemeyen iki osilatörün, $q^1$ ve $q^2$ düzlemindeki hareketleri. (a) Frekanslar $1$ ve $2$'dir. Yörünge $2\pi$ süresinden sonra kapanır. (b) Frekanslar $1$ ve $\sqrt2$'dir; $80$ anına kadar. Yörünge hiçbir zaman kapanmaz ve dikdörtgenin her noktasının yakınına gelir.
:::

Bu bölümün cevabı bir sayımdır. Serbestlik derecesi $n$ olan ve involüsyonda $n$ bağımsız integrali olan bir sistem, $n$ boyutlu torlar üzerinde hareket eder. Uygun açılarda, böyle bir tor üzerindeki her hareket sabit hızlı bir doğrudur. Bu, Liouville ve Arnold teoremidir. Torlar üzerindeki $n$ kapalı eğrinin alanları en iyi momentumları verir. Bunlar etki değişkenleridir ve Hamilton denklemlerini $I' = 0$ ve $\varphi' = \nu(I)$'ya dönüştürür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- verilen fonksiyonların bir sistemi integrallenebilir yapıp yapmadığına karar vermek ve nerede bağımlı olduklarını bulmak;
- $n$ integralin kompakt bir regüler seviye kümesinin neden bir tor olduğunu açıklamak;
- $\mathbb{R}^n$'nin ayrık bir alt grubunun bir tabanını bulmak;
- bir tor üzerindeki hangi hareketlerin periyodik, hangilerinin yoğun olduğunu söylemek ve zaman ortalamalarını hesaplamak;
- etkileri alan olarak, periyotları da etkilerin türevleri olarak, elle ve bilgisayarda hesaplamak;
- etki-açı değişkenlerini kurmak ve nerede var olmadıklarını söylemek;
- bir merkezî alanın frekanslarını bulmak ve Kepler probleminin neden yalnızca bir frekansı olduğunu açıklamak.

## Ön koşullar

Bölüm 8'den Poisson parantezi (@def:cano-poisson-bracket), @prop:cano-bracket-fields ve kanonik koordinatlar (@def:cano-canonical-coordinates) gerekir. Bölüm 1'den etkin potansiyel (@def:nwtn-effective-potential) ve sarkacın periyodu (@prop:nwtn-pendulum-period) gerekir. G4'ten regüler seviye kümeleri (@thm:sie-regular-level-set), batırmaların yerel kesitleri (@thm:sie-submersion-sections), tam alanlar (@thm:vff-compact-complete), değişmeli akışlar (@thm:vff-commuting-flows), [[lie-group|Lie gruplarının]] pürüzsüz etkileri (@def:lgp-smooth-action) ve Poincaré lemması (@thm:drc-poincare-lemma) gerekir. Kısım 10.5, N3'ün Stone-Weierstrass teoremini (@thm:sw-complex) kullanır.
