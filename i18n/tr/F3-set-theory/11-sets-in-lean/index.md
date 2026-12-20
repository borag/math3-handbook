---
title: "Lean'de kümeler: tipler, Set, Cardinal, Ordinal ve ZFSet"
source: content/F3-set-theory/11-sets-in-lean/index.md
source_hash: "075e2b7e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu cildin her bölümü Lean ile ilgili bir kısımla bitti. Bu bölüm o kısımları bir araya getirir ve onların altındaki temeli açıklar. Lean, ZFC üzerine kurulu değildir. Nesneleri terimlerdir ve her terimin bir tipi vardır. Bu yüzden bu cildin soruları, yani kümeler, büyüklükler ve iyi sıralamalar hakkındaki sorular, Lean'de dört farklı biçim alır. @fig:stl-opening bu biçimleri gösteriyor.

::: figure fig:stl-opening {fig=f3-stl-opening width=0.95}
Bu bölümün, Lean'de büyüklükten söz etmenin dört yolu. `Set α`, bir tip üzerindeki bir yüklemdir. `Cardinal`, denklik farkıyla bir tiptir, `Ordinal`, izomorfizma farkıyla bir iyi sıralamadır ve `ZFSet`, genişleme anlamında eşitlik farkıyla bir ön kümedir.
:::

Kısım 11.1, bir tip üzerindeki yüklemlerin tipi olan `Set α` ifadesini ve bunun ZFC'deki bir kümeden nasıl ayrıldığını açıklar. Kısım 11.2 ve 11.3, kardinalleri ve ordinalleri bölüm olarak kurar ve Lean'in evrenleriyle karşılaşır. Kısım 11.4 seçimle ilgilidir ve seçim, Lean'in bir aksiyomudur. Kısım 11.5, Lean içinde ZFC'nin bir modeli olan `ZFSet` yapısını kurar. Kısım 11.6, bu cildin dönüm noktasını Lean'de yeniden ispatlar ve Kısım 11.7, ZFC'nin sınıflarını Lean'in evrenleriyle karşılaştırır.

Bu bölümdeki bütün listeler Lean 4 ve Mathlib ile kontrol edildi. Her alıştırma tamamlanacak bir Lean parçasıdır ve her çözüm derlenir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- `Set α` ifadesini `α` üzerindeki yüklemlerin tipi olarak okumak ve kümeler hakkındaki küçük olguları `ext` ve `simp` ile ispatlamak;
- Mathlib'in `Cardinal` ve `Ordinal` yapılarını nasıl bölüm olarak kurduğunu ve neden bir evren yukarıda yaşadıklarını açıklamak;
- Burali-Forti paradoksunu, evrenler hakkındaki `not_small_ordinal` önermesi olarak okumak;
- Lean'in üç aksiyomunu `#print axioms` ile bulmak ve bir ispatın seçimi nerede kullandığını söylemek;
- ön kümelerin ve onların bölümü olan `ZFSet` yapısının ZFC'nin bir modelini nasıl verdiğini açıklamak ve ZFC'nin aksiyomlarını Mathlib'in teoremleri olarak bulmak;
- $2^{\aleph_0} \ne \aleph_\omega$ ifadesinin Lean ispatını adım adım izlemek;
- ZFC'nin öz sınıflarını Lean'in evrenleriyle karşılaştırmak.

## Ön koşullar

Bölüm 1'deki aksiyomları, sınıfları ve evrensel kümenin olmadığını söyleyen teoremi bilmeniz gerekir (@def:zfc-class, @thm:zfc-no-universal-set, @def:zfc-zfc). Bölüm 3'ten sıra tiplerini ve Burali-Forti paradoksunu (@def:wo-order-type, @thm:wo-burali-forti), Bölüm 6'dan kardinalleri (@def:crd-cardinal, @thm:crd-hessenberg) ve Bölüm 7'den Zorn lemmasını (@thm:cho-zorn) bilmeniz gerekir. Kısım 11.6, Bölüm 8'deki König teoremini ve onun sonucunu kullanır (@thm:cof-konig, @cor:cof-continuum-not-aleph-omega). Kısa Lean ispatlarını okuyabilmeniz gerekir; bunu F1, Bölüm 12 öğretir.
