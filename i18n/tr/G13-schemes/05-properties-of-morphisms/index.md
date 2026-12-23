---
title: "Şemaların ve morfizmaların özellikleri"
source: content/G13-schemes/05-properties-of-morphisms/index.md
source_hash: "54a499da"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemi alın ve $(x, y)$ noktasını $(x, xy)$'ye gönderin. Düzlemin hangi noktalarına ulaşırsınız? Görüntü, $x = 0$ doğrusu çıkarılmış düzlem ile orijinin birleşimidir (@fig:mph-opening). Bu küme açık değildir ve kapalı değildir. Bir polinom dönüşümünün görüntüsü ne olabilir?

::: figure fig:mph-opening {fig=g13-mph-opening width=0.95}
$(x, y) \mapsto (x, xy)$ dönüşümü. Solda: kaynaktaki yatay doğrular ve $x = 0$ doğrusu. Sağda: bunların görüntüleri. Yatay doğrular orijinden geçen doğrular olur, $x = 0$ doğrusu ise tek bir nokta olur. İçi boş daireler, orijini çıkarılmış düşey eksenin görüntüde olmadığını gösterir.
:::

Cevap kısadır: görüntü, bir açık küme ile bir kapalı kümenin kesişimi olan kümelerin sonlu bir birleşimidir. Bu, Chevalley'nin bir teoremidir. Dönüşüm üzerinde tek bir koşul gerektirir: dönüşüm sonlu sayıda koordinatla betimlenmelidir. $\operatorname{Spec}\mathbb{Q} \to \operatorname{Spec}\mathbb{Z}$ dönüşümü bunu sağlamaz ve görüntüsü bu biçimde değildir.

Bu bölüm böyle koşullara ad verir. Çoğu, bir şema üzerinde değil, bir morfizma üzerinde koşullardır, çünkü bir morfizma bir şemalar ailesidir. Her koşul için aynı soruları sorarız. Onu afin parçalar üzerinde test edebilir miyiz? Bir bileşke için ve tabanın bir değişmesinden sonra kalır mı? Lifler ve görüntü hakkında ne söyler? İkinci yarıda kapalı noktaları sayar, liflerin boyutlarını ölçer, sonuçları rasyonel sayılardan hemen hemen bütün asallara taşır ve bir şemayı normal yaparız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir morfizmanın kuazi kompakt, afin, sonlu tipli ya da sonlu olup olmadığını bir afin örtü üzerinde test etmek;
- sonlu tipli bir morfizmanın görüntüsünü elle ve yok etmeyle bulmak;
- sonlu, tam ve kuazi sonlu morfizmaları, her fark için bir örnekle, birbirinden ayırmak;
- sonlu bir cisim üzerindeki bir şemanın her dereceden kapalı noktalarını saymak;
- bir cisim üzerindeki sonlu tipli bir şemanın boyutunu hesaplamak ve bir lifin boyutunun nerede sıçradığını söylemek;
- jenerik lifin bir özelliğini tabanın bir açık kümesine yaymak;
- bir eğrinin ve cebirsel sayılardan oluşan bir halkanın normalleştirmesini bulmak ve bunun ne zaman sonlu olduğunu söylemek.

## Ön koşullar

Bu kitabın Bölüm 3 ve 4'ü gerekir: afin iletişim (@lem:schm-communication), afin şemalar için ölçüt (@thm:schm-affine-criterion), lifler, taban değişimi ve kapalı alt şemalar. A7'den tam genişlemeler (Bölüm 5), Noether normalleştirmesi ve afin bölgelerin boyutu (Bölüm 6) ve lifler için boyut formülü (Bölüm 7) gerekir. Son kısım, onun Bölüm 13'ünün Gröbner tabanlarını kullanır. Metin, G7'den Bölüm 4'ün [[constructible-set|inşa edilebilir kümelerini]] hatırlatır.
