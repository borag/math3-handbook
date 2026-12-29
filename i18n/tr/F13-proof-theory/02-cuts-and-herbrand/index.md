---
title: Birinci mertebeden mantık için kesme elemesi ve Herbrand teoremi
source: content/F13-proof-theory/02-cuts-and-herbrand/index.md
source_hash: "f84e53a3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ispat, bir şeyin var olduğunu gösterip onun ne olduğunu söylemeyebilir. @fig:focl-opening içindeki ispat, $a^b$ kuvveti rasyonel olan irrasyonel $a$ ve $b$ sayılarının var olduğunu gösterir. İki ikilinin adını verir, ama hangisinin doğru olduğunu söylemez. Bu bölüm, uygun biçimdeki aksiyomlardan yapılan böyle her ispatın geriye sonlu bir aday listesi bıraktığını gösterir.

::: figure fig:focl-opening {fig=f13-focl-opening width=1.0}
İspatın iki durumu. Birinci durum $(\sqrt 2, \sqrt 2)$ ikilisini, ikinci durum $(\sqrt 2^{\sqrt 2}, \sqrt 2)$ ikilisini verir. Her durumun satırında işaretli ikili, kuvveti rasyonel olan bir irrasyonel sayı ikilisidir. Birinci durumda ikinci ikilinin kuvveti de rasyoneldir, ama ilk sayısı rasyoneldir.
:::

Liste, ispat değiştirilerek elde edilir. İspat, bir sekuent hesabında bir türetime dönüşür, bir program ondaki dolambaçları kaldırır ve adaylar o zaman varlıksal niceleyicinin adımlarında durur.

F7, önermeler mantığındaki türetimlerden kesmeleri kaldırdı. Niceleyicilerle üç yeni nokta ortaya çıkar. Evrensel niceleyicinin bir adımının, değişkeni üzerinde bir koşulu vardır. $\forall x \, A$'nın parçaları $A[t/x]$ örnekleridir ve bunlar sonsuz sayıdadır. Ayrıca türetimin yüksekliği, kesme formüllerinin her düzeyi için bir üstel fonksiyon kadar artabilir. Bölümün sonu, hiçbir yöntemin böyle bir büyümeden kaçınamayacağını gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir formülü değilleme normal biçiminde yazmak ve altı kurallı tek yanlı bir hesapta sekuentler türetmek;
- bir türetimin yüksekliğini ve kesme rankını hesaplamak ve terslenmeyi kullanmak;
- bir kesmeyi elle kaldırmak ve sonucun yüksekliğini sınırlamak;
- Herbrand teoreminin sözünü verdiği sonlu terim listesini elle ve bir programla bulmak;
- bir niceleyicinin yerine yeni bir fonksiyon sembolü koymak ve bunun neyi değiştirip neyi değiştirmediğini söylemek;
- bir türetimi, bütün niceleyici adımlarının sonda durduğu biçime getirmek;
- kesmesiz bir türetimden bir ara formül okumak;
- tek kesmeyle kısa türetimleri olan, ama kesmesiz türetimlerini hiçbir sabit üstel kulenin sınırlamadığı bir sekuent dizisi vermek.

## Ön koşullar

F2'den niceleyicili ve eşitlikli doğal çıkarım (@def:fnd-derivable), özdeğişken koşulu (@def:fnd-eigenvariable), prenex formüller (@def:fol-prenex) ve tamlık teoremi (@thm:henk-completeness) gerekir. F7'den LJ sekuent hesabı (@def:cutel-lj) ve onun kesme elemesinin fikri (@thm:cutel-hauptsatz) gerekir. Bölüm 1'den yalnızca korunumlu genişleme kavramı (@def:hilp-conservative) gerekir, o da @sec:focl-skolem kısmında.
