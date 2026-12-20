---
title: "Büyüyen para: basit faiz"
source: content/S9-ratio-and-rate/08-simple-interest/index.md
source_hash: "6839e215"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai bir bankaya 2000 yatırıyor. Banka, parasını kullandığı için ona her yıl 2000'in %5'ini ödüyor. 2000'in %5'i 100'dür. Böylece bir yıl sonra parası 2100, iki yıl sonra 2200 olur ve bu böyle sürer. @fig:sint-opening içindeki resim parasını yıl yıl gösteriyor.

::: figure fig:sint-opening {fig=s9-sint-opening width=1}
Bankada yıllık %5 ile 2000. Banka her yıl 2000'in %5'ini, yani 100 ekler. Sütunlar her yıl aynı adımla büyür: 2000, 2100, 2200, 2300, 2400. Gri kısım kısaltılmıştır, böylece 100'lük bloklar görünür.
:::

Para bankada böyle büyür. Borç aldığınızda borç da böyle büyür. Yatırdığınız ya da borç aldığınız para bir bütündür ve her yıl bunun bir [[percent|yüzdesi]] ödenir. Bu bölüm, Bölüm 6 ve 7'nin araçlarını kullanır: bir niceliğin yüzdesi, [[multiplier|değişim çarpanı]] ve art arda gelen değişimler. Bu bölümdeki bütün para tutarları doğal sayıdır. Gerçek bankalar en küçük madenî paranın parçalarıyla da çalışır ve yuvarlama yapar.

::: note {for=teachers}
Basit faiz, bir niceliğin yüzdesinin doğrudan bir kullanımıdır; ardından süreyle çarpılır. $I = P \times \tfrac{r}{100} \times t$ formülünü harflerle yazmadan önce iki adımda kurmak en iyisidir: önce bir yıllık faiz, sonra $t$ yıllık faiz. Oran yıllık bir oran olduğunda süre yıl cinsinden olmalıdır; ay cinsinden bir süre yılın bir kesridir. Kısım 5 bileşik faizi art arda gelen eşit yüzde değişimleri olarak gösterir, bu yüzden Bölüm 7'nin değişim çarpanlarını kullanır. Öğrenciler çoğu zaman faizin yalnızca borç almanın bir bedeli olduğunu düşünür; tasarruf etmek ile borçlanmak, iki taraftan görülen aynı hesaptır. Wu [@wu2016], faiz oranlarını yüzde olarak öğretmenler için ele alır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir borcun ya da birikimin anaparasını, faizini ve faiz oranını adlandırmak;
- bir tutarın birkaç yıl ya da ay için basit faizini bulmak;
- diğer sayıları bildiğinizde [[rate|oranı]], süreyi ya da anaparayı bulmak;
- basit faizi bir grafikte göstermek ve toplam tutarın neden süreyle orantılı olmadığını söylemek;
- bileşik faizi bir değişim çarpanıyla yıl yıl bulmak ve basit faizle karşılaştırmak.

## Başlamadan önce

Bir niceliğin yüzdesini (@prop:pct-of), bir parçadan bütünü (@prop:pct-whole) ve bir artışın değişim çarpanını (@prop:pch-increase) bilmeniz gerekir. Ayrıca doğal sayıları ve ondalık gösterimleri çarpıp bölmeniz gerekir (S6).
