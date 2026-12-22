---
title: "Hamming ve Golay kodları"
source: content/D5-coding-theory/03-hamming-golay/index.md
source_hash: "2a22c2f4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birbiriyle örtüşen üç çember çizin ve çemberlerin buluştuğu dört yere dört veri biti yazın. Sonra her çemberin boş kısmına bir denetim biti yazın; öyle ki her çemberde çift sayıda 1 olsun. Bu, A1'in $[7, 4]$ Hamming kodudur. Yedi bitten biri değişirse, bazı çemberlerde tek sayıda 1 olur ve bu çemberler yanlış biti gösterir (@fig:hgol-opening).

::: figure fig:hgol-opening {fig=d5-hgol-opening width=0.8}
Üç çemberle $[7, 4]$ kodu; konumlar küçük yazılmıştır. Gösterilen kelime $y = 0110111$'dir. 1 ve 4 denetimlerinin çemberlerinde tek sayıda 1, 2 denetiminin çemberinde çift sayıda 1 vardır. Yalnızca 5. konum, 1'lerin sayısı tek olan iki çemberin içinde ve üçüncünün dışındadır.
:::

Üç çemberin yanıtlarının, yani 1'lerin sayısının tek mi çift mi olduğunun, $2^3 = 8$ birleşimi vardır ve 8 durumun her birine bir birleşim düşer: hata olmaması ve 7 konumdan birinde bir hata. Bu bölüm bu özelliği taşıyan bütün kodları arar. İki aile, yani aşikâr kodlar ve Hamming kodları, bir de M. J. E. Golay'in 1949'da yayımladığı iki istisna vardır. İstisnalar 23 bitte üç hatayı ve üçlü bir alfabenin 11 harfinde iki hatayı düzeltir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- mükemmel kodun ne olduğunu söylemek ve gerektirdiği sayı eşitliğini test etmek;
- herhangi bir sonlu cisim üzerinde Hamming kodunu kurmak ve onu tablo kullanmadan çözmek;
- bir kodu genişletmek, delmek ve kısaltmak ve $n$, $k$ ve $d$'ye ne olduğunu söylemek;
- sıfırdan farklı bütün kelimeleri aynı ağırlıkta olan, Hamming kodunun dualini betimlemek;
- genişletilmiş iki Golay kodunu 11 ve 5 modülündeki karelerden kurmak ve en küçük uzaklıklarını ispatlamak;
- mükemmel kodların hangi parametreleri alabileceğini ve teoremin neyi açık bıraktığını ifade etmek.

## Ön koşullar

Bölüm 1'den @def:chan-min-distance, @thm:chan-correct-detect ve @thm:chan-ball-volume gerekir. Bölüm 2'den [[generator-matrix|üreteç matrisleri]], [[parity-check-matrix|parite denetim matrisleri]] ve onların sütunları (@thm:lcod-columns), dual kodlar (@thm:lcod-dual-dimension), @prop:lcod-even-weights ile birlikte [[self-dual-code|öz-dual kodlar]] ve [[syndrome|sendrom]] gerekir.

A1'den Hamming kodu (@eq:hamming-matrix, @alg:hamming), A5'ten $q$ elemanlı cisim (@thm:ffld-existence) gerekir. Bu bölümde $\mathbb{F}_q$'nun geçtiği her yerde $q$ bir asal kuvvetidir ve programlar asal cisimleri kullanır.
