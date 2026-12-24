---
title: h-kobordizm teoremi
source: content/G9-differential-topology/09-h-cobordism-theorem/index.md
source_hash: "0707c64f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Biri size $V$ ve $V'$ manifoldları arasındaki bir $W$ manifoldunu uzun bir kulp listesi olarak veriyor. Karmaşık görünüyor, ama @fig:hcob-opening içindeki gibi bütün kulplar gereksiz olabilir. $W$'nin yalnızca bir $V \times [0, 1]$ silindiri olup olmadığını tam sayılarla yapılan bir hesapla bulabilir misiniz?

::: figure fig:hcob-opening {fig=g9-hcob-opening width=1.0}
Aynı kobordizmin iki resmi. (a) $V$'den yukarıya $V'$'ye, birbirinin üzerinden geçen birçok kulpla. (b) $V \times [0, 1]$ silindiri. Boyut en az $6$ ise ve bütün temel gruplar aşikârsa, (a)'nın (b)'ye dönüştürülüp dönüştürülemeyeceğine homoloji karar verir.
:::

Smale'in h-kobordizm teoremi bu soruyu boyutu en az $6$ olan basit bağlantılı manifoldlar için yanıtlar. Yapılan hesap, bağıl homolojinin hesabıdır. İspat kulpları ikişer ikişer kaldırır. Ortada uzun bir tarihi olan bir hareket, Whitney hilesi durur: kesişim noktalarının cebirsel sayısını geometrik bir sayıya dönüştürür. Sonuçlardan biri, $3$ ve $4$ dışındaki bütün boyutlar için Poincaré sanısıdır.

İlk okumada teoremin ifadesini (@sec:hcob-statement), iki sadeleşme teoremini örnekleriyle birlikte, @sec:hcob-matrix kısmındaki ispatı ve @sec:hcob-spheres kısmındaki sonuçları okuyun. @thm:hcob-first-cancellation için verilen ispatta Adım 2, 4 ve 5'i, @sec:hcob-whitney kısmında da @lem:hcob-frame için verilen ispatı atlayabilirsiniz. @sec:hcob-limits ispatsız bir rapordur. Bölüm 10 için teorem ve homotopi küreleri hakkındaki sonuçlar gerekir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- h-kobordizmin ne olduğunu söylemek ve basit bağlantılı manifoldlar için bunu homolojiyle test etmek;
- h-kobordizm teoremini ifade etmek ve her varsayımın nerede devreye girdiğini söylemek;
- küreleri tek bir noktada kesişen iki kulbu sadeleştirmek;
- zıt işaretli iki kesişim noktası için bir Whitney diski bulmak ve $4$ boyutunun neden fazla küçük olduğunu açıklamak;
- bir 1-kulbu bir 3-kulpla değiş tokuş etmek;
- determinantı $\pm 1$ olan bir tam sayı matrisini kaydırmalarla, elle ve bir programla birim matrise getirmek;
- boyutu $6$ ve daha büyük olan diskleri ve küreleri homolojilerinden tanımak;
- başka temel gruplar için ve $5$ boyutunda neyin geçerli olmadığını gösteren örnekler vermek.

## Ön koşullar

Bölüm 7'den kulp ayrışımları ve sıraları (@thm:hndl-rearrangement), kulp zincir kompleksinin matrisleri (@thm:hndl-boundary-operator), dual ayrışım (@prop:hndl-dual, @thm:hndl-duality), kaydırmalar (@prop:hndl-slide) ve standart çift (@prop:hndl-standard-pair) gerekir. Bölüm 5'ten izotopi genişleme teoremi (@thm:tubn-isotopy-extension), disk teoremi (@thm:tubn-disc) ve yapıştırma (@prop:tubn-isotopic-gluing) gerekir. Bölüm 4'ten kesişim sayıları (@def:oint-intersection-number) gerekir. Bölüm 2'den diskler için genel konum (@prop:trnv-discs) ve altmanifoldların tümleyenleri (@prop:trnv-complement) gerekir. G5'ten van Kampen teoremiyle birlikte temel grup (@thm:svk-van-kampen) ve eksizyonla birlikte bağıl homoloji (@prop:exc-pair-sequence, @thm:exc-excision) gerekir. Kısım 9.1 ve 9.2, Bölüm 8'deki kobordizm sözcüğünü kullanır (@def:cobd-cobordism).
