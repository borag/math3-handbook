---
title: "Fonksiyonlu uzaylar olarak varyeteler, şemalara bir köprü"
source: content/G7-algebraic-varieties/12-spaces-with-functions/index.md
source_hash: "b060fb16"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir atlastaki yeryüzü haritası düzdür ve hiçbir sayfa yerkürenin tamamını göstermez. Atlas yine de eksiksizdir, çünkü iki sayfanın hangi noktalarının aynı yer olduğunu söyler. Aynısını varyetelerle yapabiliriz. Afin doğrunun, biri $t$ koordinatıyla, öteki $s$ koordinatıyla iki kopyasını alın ve $t$ ile $s = 1/t$'nin aynı nokta olduğunu ilan edin. Sonuç projektif doğrudur. Bir denklem yazmadık, çevresinde bir uzay da belirtmedik (@fig:vspc-opening).

::: figure fig:vspc-opening {fig=g7-vspc-opening width=0.95}
Afin doğrunun, orijinleri dışında iki biçimde yapıştırılmış iki kopyası. $s = 1/t$ ile sonuç $\mathbb{P}^1$'dir. $s = t$ ile sonuç, iki orijini $o_1$ ve $o_2$ olan bir doğrudur.
:::

Hiçbir projektif uzay iki orijinli doğruyu içermez. Demek ki iyi yapıştırmalar için bir kurala da gereksinimimiz vardır.

Çevreleyen uzaydan neden ayrılalım? Bir eğrinin tekil noktalarını cebirle ortadan kaldırırsak ya da bir yüzeyi bir simetri grubuna bölersek yanıt, her afin parça için bir halkadır. Parçaların sonra bir araya getirilmesi gerekir. 1946'da André Weil “soyut varyeteler”i bu yolla tanımladı.

Bu özgürlüğü üç kez kullanırız: bir varyeteyi normalleştirmek, onu sonlu bir gruba bölmek ve doğru demetleri kurmak için. Son kısım şemaların ne eklediğini anlatır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir varyeteyi regüler fonksiyonlarıyla betimlemek ve bir afin varyeteyi halkasından yeniden bulmak;
- afin varyeteleri yapıştırmak ve sonucun ayrılmış olup olmadığına karar vermek;
- tam ve pürüzsüz bir eğrinin projektif olduğunu ispatlamak;
- bir varyetenin normalleştirmesini hesaplamak ve normalliği kullanmak;
- sonlu bir grubun değişmezlerini ve bir varyetenin bu gruba göre bölümünü bulmak;
- doğru demetlerini geçiş fonksiyonlarıyla betimlemek ve $\mathbb{P}^n$ üzerindeki ve eğriler üzerindeki kesitlerini hesaplamak.

## Ön koşullar

Bu kitaptan Bölüm 1-5 ve Bölüm 8'in birinci yarısı gerekir.

- Bölüm 1 ve 3: bir afin varyetenin sözlüğü, regüler fonksiyonlar, morfizmalar, tamlık, rasyonel dönüşümler.
- Bölüm 4 ve 5: boyut, sonlu morfizmalar, ayıran aşkınlık tabanları, pürüzsüz noktalar.
- Bölüm 8: pürüzsüz eğrilerden rasyonel dönüşümler, bir cismin pürüzsüz projektif modeli, bölenler ve sınıf grubu ve bir yanıt için, bir noktası çıkarılmış bir eğrinin afin olduğu (@cor:cdiv-affine).

A7'den [[integral-closure|tam kapanış]], [[noether-normalization|Noether normalleştirmesi]] ve [[discrete-valuation-ring|ayrık değerleme halkaları]] gerekir. A3'ten [[group-action|grup etkileri]] ve [[orbit|yörüngeler]], G1'den ise [[quotient-topology|bölüm topolojisi]] gerekir. A4'ten [[ring-chinese-remainder|Çin kalan teoremi]], A5'ten [[primitive-element-theorem|ilkel eleman teoremi]] ve A6'dan [[nakayama-lemma|Nakayama lemması]] gerekir.
