---
title: Zincir koşulları, uzunluk ve Krull-Schmidt teoremi
source: content/A6-modules/09-length-krull-schmidt/index.md
source_hash: "52731109"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{Z}/12$ grubunun altı alt grubu vardır ve $0$'dan $\mathbb{Z}/12$'ye giden, daha uzatılamayan her zincirin üç adımı vardır (@fig:flen-opening). Adımların büyüklükleri, bir sıralamayla, $2$, $2$ ve $3$'tür. Bu bölüm, iki zincir koşulunu sağlayan her modülde aynı şeyin geçerli olduğunu gösterir: adım sayısı, yani uzunluk, ve basit çarpanlar zincire bağlı değildir. Sonra uzunluğu kullanarak bir modülü daha fazla ayrılmayan parçalara ayırırız ve bu parçaların izomorfizma farkıyla tek olduğunu gösteririz. Bir matrisin Jordan biçimi bu sonucun bir özel durumudur.

::: figure fig:flen-opening {fig=a6-flen-opening width=0.8}
$\mathbb{Z}/12$ grubunun alt grupları; $(d)$, $d$ ile üretilen alt gruptur. Bir alt grup, ötekinin asal indeksli alt grubu ise iki alt grubu bir doğru birleştirir ve indeks doğrunun üzerindedir. Vurgu rengi, $\mathbb{Z}/12 \supset (2) \supset (4) \supset 0$ bileşim serisini ve $\mathbb{Z}/2$, $\mathbb{Z}/2$ ve $\mathbb{Z}/3$ çarpanlarını işaretler.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir modülü, solda ve sağda, artan ve azalan zincir koşulları için test etmek;
- bir bileşim serisi ile bir modülün uzunluğunu bulmak ve uzunluğun toplamsal olduğunu kullanmak;
- sonlu uzunluklu bir modülün endomorfizması için Fitting ayrışımını bulmak;
- bir halkanın yerel olup olmadığını test etmek;
- sonlu uzunluklu bir modülü ayrışmaz modüllerin direkt toplamı olarak yazmak ve toplam terimlerinin tek olduğunu kullanmak.

## Ön koşullar

[[noetherian-module|Noether modülleri]] ile [[artinian-ring|Artin halkaları]] (@thm:noeth-equivalent, @prop:noeth-module-extension), grupların [[composition-series|bileşim serileri]] (@thm:jh-schreier) gerekir. Ayrıca modüller için izomorfizma teoremleri (@thm:modh-isomorphism-theorems), [[endomorphism-ring|endomorfizma halkaları]] ve idempotentleri (@thm:lmod-summands-idempotents), [[prufer-group|Prüfer grupları]] (@prop:injf-prufer) ve esas ideal bölgesi üzerinde elemanter bölen biçimi (@thm:snf-elementary) gerekir. @sec:flen-krull-schmidt kısmı, @sec:proj-ideal kısmındaki $I = (2, 1 + \sqrt{-5})$ idealini kullanır.
