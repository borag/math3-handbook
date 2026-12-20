---
title: Tam diziler ve yılan lemması
source: content/A6-modules/02-exact-sequences/index.md
source_hash: "1ec5ac32"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Modüllerden oluşan, biri ötekinin üstünde duran iki kısa tam dizi alın. Birinciden ikinciye inen üç dönüşüm de olsun. Her dönüşümün bir çekirdeği ve bir eş çekirdeği vardır, yani toplam altı modül vardır. Yılan lemması bunları tek bir tam dizide birleştirir. Ortadaki bağlantı, sağdaki bir çekirdekten soldaki bir koçekirdeğe giden bir dönüşümdür. @fig:exsq-opening bu dönüşümün diyagramdaki yolunu çizer. Lemma adını bu yoldan alır.

::: figure fig:exsq-opening {fig=a6-exsq-opening width=0.95}
Yılan lemması. $0 \to A \to B \to C \to 0$ ve $0 \to A' \to B' \to C' \to 0$ kısa tam satırları $a$, $b$ ve $c$ dönüşümleriyle bağlanır. Bu dönüşümlerin çekirdekleri üstte, eş çekirdekleri altta yer alır. $\delta$ bağlantı dönüşümü, $\ker c$ modülünden diyagramın içinden geçerek $\operatorname{coker} a$ modülüne gider.
:::

A2 ve A4, bir modülün bir alt modülden ve bir bölüm modülünden kurulduğunu söylemek için tam dizileri kullandı. Bu bölüm onları ispatlar için bir araca dönüştürür. Diyagram kovalama bir elemanı diyagramda adım adım izler ve beş lemmasını ile yılan lemmasını ispatlar. Yılan lemması sonra sayım yapar: bir bileşke dönüşümün indeksini verir ve kompleksler arasındaki bir kısa tam diziyi homolojinin uzun bir tam dizisine çevirir. Bunların arasında bölüm şunu sorar: bir kısa tam dizi ne zaman parçalanır ve bir modül verilen iki modülden kaç farklı biçimde kurulabilir? Bölümün Go paketi, serbest $\mathbb{Z}$-modüllerinden oluşan bir kompleksin homolojisini Smith normal biçimlerinden hesaplar. Ayrıca sonlu değişmeli gruplar için bir yılanın altı terimini hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- modüllerin bir dizisinin tam olduğunu kontrol etmek, bir dönüşümün çekirdeğini ve eş çekirdeğini bulmak ve bir problem için değişmeli bir diyagram çizmek;
- beş lemmasını ve yılan lemmasını diyagram kovalamayla ispatlamak ve örneklerde bağlantı homomorfizmasını hesaplamak;
- bir kısa tam dizinin parçalanıp parçalanmadığına karar vermek ve bir bölme halkası üzerindeki her kısa tam dizinin parçalandığını ispatlamak;
- $\mathbb{Z}/p$ modülünün $\mathbb{Z}/p$ ile genişlemelerini denkliğe kadar listelemek ve denk genişlemeleri, izomorf orta terimlerden ayırmak;
- çekirdeği ve eş çekirdeği sonlu olan bir dönüşümün indeksini hesaplamak ve bir bileşkenin indeksinin indekslerin çarpımı olduğunu ispatlamak;
- serbest $\mathbb{Z}$-modüllerinden oluşan küçük bir kompleksin homolojisini hesaplamak ve homolojinin uzun tam dizisini kullanmak.

## Ön koşullar

A4, Bölüm 8'den [[module|modülleri]], [[quotient-module|bölüm modüllerini]], izomorfizma teoremlerini (@thm:modh-isomorphism-theorems), [[short-exact-sequence|kısa tam dizileri]] ve parçalanma lemmasını (@thm:modh-split) bilmeniz gerekir. A4, Bölüm 9'dan bir tam sayı matrisinin Smith normal biçimini (@thm:snf-smith) bilmeniz gerekir. A2, Bölüm 2'den vektör uzaylarının [[exact-sequence|tam dizilerini]] bilmeniz gerekir. Bölüm 1'den herhangi bir halka üzerindeki sol modülleri bilmeniz gerekir.
