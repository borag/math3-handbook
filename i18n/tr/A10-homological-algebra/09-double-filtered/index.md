---
title: "Bir çift kompleksin ve filtrelenmiş bir kompleksin spektral dizileri"
source: content/A10-homological-algebra/09-double-filtered/index.md
source_hash: "4ad0c106"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir çift kompleks sütun sütun ya da satır satır okunabilir. İki okuma farklı sayfalardan geçer ve aynı kohomolojide biter (@fig:dbcx-opening).

::: figure fig:dbcx-opening {fig=a10-dbcx-opening width=0.95}
Bir çift kompleks ve önce sütunlar, önce satırlar alındığında ilk adımdan sonra ondan kalan. Noktalar bir tabanın elemanlarıdır ve bir ok bir elemanı görüntüsüyle birleştirir. Toplam kohomolojinin boyutu $2$'dir.
:::

Bu bölüm, filtrelenmiş bir kompleksin spektral dizisini açık sayfalarla kurar ve onun kohomolojiyi ne zaman bulduğunu ispatlar. Bir çift kompleks bunlardan iki tane verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- filtrelenmiş bir kompleksin her sayfasını bir bölüm modülü olarak yazmak ve diferansiyelini temsilciler üzerinde hesaplamak;
- bir filtrasyonun dizisinin ne zaman yakınsadığını söylemek ve aksi hâlde neyin bozulduğunu bir örnekle göstermek;
- bir çift kompleksin iki ikinci sayfasını da yazmak ve $d_2$'yi bir merdivenle bulmak;
- diyagram lemmalarını ve denge teoremlerini iki sayfayı karşılaştırarak ispatlamak;
- iki halka üzerindeki $\operatorname{Tor}$ ve $\operatorname{Ext}$'i ilişkilendirmek ve tek bir elemana göre bölüm halkasıyla hesap yapmak;
- esas ideal bölgesi olmayan bir halka üzerinde Künneth spektral dizisini kullanmak.

## Ön koşullar

Bölüm 8 gerekir: sayfalar ve çift dereceleri (@def:spsq-spectral-sequence), filtrelenmiş bir kompleksin çifti (@eq:spsq-filtered-couple) ve yakınsama (@def:spsq-convergence). Bölüm 1'den toplam kompleksi ve işaretini (@def:chcx-total) kullanırız. Bölüm 5'ten $\operatorname{Tor}$'u, $\operatorname{Ext}$'i ve dengelerini (@thm:exto-tor-balance, @thm:exto-ext-balance) kullanırız. Halkalar ve modüller A6'dakilerdir.
