---
title: "Spektral diziler"
source: content/A10-homological-algebra/08-spectral-sequences/index.md
source_hash: "60a1eced"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek bir alt kompleksi verilmiş bir kompleksin bir uzun tam dizisi vardır. Bu dizi alt kompleksin, bölüm kompleksinin ve bütünün kohomolojilerini karşılaştırır ve her şeyi tek bir bağlantı morfizması belirler. Birçok kompleks ise daha uzun bir alt kompleksler zinciriyle birlikte gelir. @fig:spsq-opening üç katmanlı küçük bir tanesini gösterir. Her katmanın kohomolojisini bulmak kolaydır. Bunun ne kadarı bütün kompleksin kohomolojisinde hayatta kalır?

::: figure fig:spsq-opening {fig=a10-spsq-opening width=0.95}
Üç katmanlı bir kompleks. Her nokta bir taban elemanıdır ve her ok diferansiyelin bir parçasıdır. Önce bir katmanın içindeki oklar, sonra bir katman düşen oklar, sonra iki katman düşen oklar götürülür. İçi boş iki nokta hayatta kalır.
:::

Cevap turlar hâlinde gelir. Her turda bir diferansiyel, sınıfları çiftler hâlinde kaldırır ve sonraki turların diferansiyelleri birbirinden daha uzak katmanları bağlar. Bir *spektral dizi* bu turların kaydıdır. Bu bölüm makineyi, uygulamaları olmadan inceler. Sayfaları ve limitlerini tanımlar ve onları bir tam çiftten kurar. Limitin cevap hakkında ne söylediğini ve ne söylemediğini gösterir. Bölüm 9 makineyi çift komplekslerle, Bölüm 10 ise iki funktörün bileşkesiyle besler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir spektral dizinin bir sayfasını okumak ve her diferansiyelin nerede başlayıp nerede bittiğini söylemek;
- bir tam çiftin türetilmiş çiftini almak ve bir cisim üzerinde filtrelenmiş bir kompleksin sayfalarını bulmak;
- yakınsamanın ne demek olduğunu söylemek, kenarları ve karşılaştırma teoremini kullanmak;
- düşük dereceli beş terimin tam dizisini ve iki satırlı bir sayfanın uzun tam dizisini yazmak;
- limit sayfasının cevabı ne zaman belirlediğini görmek ve diferansiyelleri bulmak için bir çarpım kullanmak.

## Ön koşullar

Bölüm 1'den kompleksler ve yılan lemması, Bölüm 2'den bağlantı morfizmasıyla birlikte uzun tam dizi gerekir. Bölüm 4'ün türetilmiş limiti bir alıştırmada geçer. Örneklerin çoğu bir cisim üzerindeki vektör uzaylarıdır; $k$ bir dönüşümün adı olduğundan bu bölümde cisme $K$ deriz.
