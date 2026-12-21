---
title: "Tümevarımsal tipler ve özyineleyiciler"
source: content/F7-type-theory/08-inductive-types/index.md
source_hash: "72c14bdd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F4, Lean'in tümevarımsal tiplerini bildirimleri okuyan bir okuyucu olarak ele aldı: bir tip kurucularıyla, ondan çıkan bir fonksiyon da özyineleyicisiyle verilir. Bu bölüm okumayı oluşum, giriş, eleme ve hesaplama kurallarına dönüştürür. Özyineleyicinin tipi kuruculardan okunur: her kurucu için bir durum ve her özyinelemeli argüman için bir tümevarım hipotezi vardır (@fig:indt-opening).

::: figure fig:indt-opening {fig=f7-indt-opening width=1.0}
İkili ağaçların bildirimi ve özyineleyicisinin tipi. Her kurucu özyineleyicinin bir durumunu verir ve `Tree α` tipindeki her argüman o argüman için bir tümevarım hipotezi ekler. Motif ağaca bağlı olabilir, bu yüzden aynı özyineleyici hem fonksiyon tanımlar hem de teorem ispatlar.
:::

Bölüm, özyineleyicisi ℕ durumu olan Gödel'in T sistemiyle başlar. Sonra genel özyineleyicinin tipinin doğru olduğunu ispatlar ve bir kurucunun, yeni tipten bir argümanı okun soluna alamamasının nedenini gösterir. Diğer tipleri Martin-Löf'ün W-tiplerinden kurar. İndisli aileler `Vec α n` tipini ve çift olma yüklemini verir, yapılar ise tek kurucusu olan tümevarımsal tiplerdir. Son kısım, Lean'in örüntü eşlemeyi özyineleyiciye derleyişini izler.

`examples/F7/indt` Go paketi, kesin pozitifliği denetler, bir bildirimden özyineleyiciyi ve onun ι-kurallarını yazar ve T sistemini adımları sayarak değerlendirir. Lean 4.36.0 bölümdeki her bildirimi denetler ve Lean'in özyineleyicileri programınkilerle karşılaştırılır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- T sisteminin terimlerini yazmak, adımlarını saymak ve güçlü normalleşen olduklarını ispatlamak;
- bir tümevarımsal bildirimi kurallar olarak okumak, özyineleyicisini ve ι-kurallarını yazmak;
- `Prop` içine giden özyineleyiciyi tümevarım olarak kullanmak;
- kesin pozitifliği denetlemek ve negatif bir kurucunun normalleşmeyi neden bozduğunu söylemek;
- ℕ'yi, listeleri ve ağaçları W-tipleri olarak yazmak ve fonksiyon genişlemesinin nerede gerektiğini söylemek;
- indisleri parametrelerden ayırmak ve yapıları tek kurucusu olan tümevarımsal tipler olarak okumak;
- Lean'in örüntü eşlemeden `brecOn` ya da `WellFounded.fix` ile ürettiği terimleri okumak.

## Ön koşullar

F4'ten Lean'deki tümevarımsal tipleri ve özyineleyicilerini (@sec:typ-inductive, @def:typ-recursor, @thm:typ-nat-rec) ve yapıları ([[structure-type|yapı tiplerini]]) bilmeniz gerekir. Bölüm 2'den Tait yöntemini (@sec:stlc-tait) ve T sistemine geçişi (@sec:stlc-expressive) bilmeniz gerekir. Bölüm 7'den bağımlı fonksiyon tipi $(x : A) \to B$ (@def:dept-pi) ile Σ-tipini (@def:dept-sigma), F1'den ℕ üzerinde özyinelemeyi ve F3'ten iyi temelli bağıntıları bilmeniz gerekir.
