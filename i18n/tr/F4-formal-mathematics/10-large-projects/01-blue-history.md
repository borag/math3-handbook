---
title: İlk büyük ispatlar
source: content/F4-formal-mathematics/10-large-projects/01-blue-history.md
source_hash: "f8ebf492"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir makinenin koca bir matematik kitabını kontrol edebileceği fikri, bugünün ispat asistanlarının çoğundan daha eskidir. Bu kısım, ilk büyük biçimsel ispatların nasıl ortaya çıktığını ve her birinin ne öğrettiğini anlatır. @fig:blue-timeline içindeki resim bunları tek bir eksen üzerine koyar.

## Automath ve Grundlagen

1967'de Nicolaas de Bruijn, Eindhoven'da Automath dilini başlattı [@debruijn1970]. Automath'ta bir ispat bir terimdir ve bir önerme onun tipidir: Bölüm 2'nin anlattığı tip olarak önermeler fikri. Bir bilgisayar her satırı kontrol eder. De Bruijn, bütün matematiğin bu biçimde yazılabileceğini göstermek istedi. Bu yüzden grubunun bir test olarak gerçek bir kitaba ihtiyacı vardı. Bert van Benthem Jutting, Landau'nun *Grundlagen der Analysis* kitabını [@landau1930] aldı. Bu kitap doğal sayıları, kesirleri, gerçek sayıları ve karmaşık sayıları Peano aksiyomlarından kurar. 1977 tarihli tezinde kitabın tamamını Automath'a aktarmıştı ve bilgisayar onu kabul etti [@vanbenthemjutting1977]. Biçimsel metin kitaptan çok daha uzundu ama hiçbir adım okuyucuya bırakılmadı. Bir biçimsel metnin uzunluğunun, aynı metnin kâğıt üzerindeki uzunluğuna oranı, bir biçimselleştirmenin maliyeti için bugün de yaygın bir ölçüdür.

## Dört renk teoremi

1976'da Appel ve Haken, düzlemdeki her haritanın, ortak sınırı olan ülkeler farklı renk alacak biçimde dört renkle boyanabileceğini ispatladı [@appel1977]. Bir bilgisayar, ispatlarının binden fazla durumunu kontrol etti ve hiçbir insan hepsini kontrol edemezdi. Robertson, Sanders, Seymour ve Thomas 1997'de yine bir bilgisayarla daha kısa bir ispat verdi [@robertson1997]. 2005'te Georges Gonthier ve Benjamin Werner, ispatın tamamını, matematiği ve durumlar için yazılan programları birlikte, Coq ispat asistanında kontrol etti [@gonthier2008]. İspatın artık güvenmek gereken bir parçası kalmamıştı. Gonthier düzlemin topolojisinin yerine haritaların kombinatoryal bir modelini koydu ve bu çalışma için SSReflect ispat dilini geliştirdi.

## Tek mertebe teoremi

1963'te Feit ve Thompson, mertebesi tek sayı olan her sonlu grubun çözülebilir olduğunu 255 sayfalık bir makalede ispatladı [@feitthompson1963]. 2006'da Gonthier'in yönettiği on beş kişilik bir ekip bunu Coq'ta kontrol etmeye başladı ve Eylül 2012'de bitirdi [@gonthier2013]. Dosyaları 150 000 satırdan uzundu. Çalışmanın büyük kısmı kütüphanelere gitti: sonlu gruplar, doğrusal cebir, karakterler teorisi, Galois teorisi. Feit ve Thompson'ın ispatı bunların üzerine geldi. Büyük projelerin ilk dersi budur: büyük bir ispat büyük bir kütüphane ister ve kütüphane o tek teoremden daha değerlidir.

## Kepler sanısı

1611'de Kepler, uzayda eşit topların hiçbir dizilişinin, bir dükkândaki portakal yığınından daha sık olmadığını öne sürdü. 1998'de Thomas Hales ve Samuel Ferguson bir ispat duyurdu. İspat uzun hesaplamalar kullanıyordu: çok sayıda doğrusal program ve düzlemsel çizgelerden oluşan büyük bir listede arama. Hakemler dört yıl çalıştı. $\%99$ emin olduklarını söylediler ama bütün hesaplamaları kontrol edemediler. Bu yüzden Ocak 2003'te Hales, ispatın tamamını biçimsel olarak kontrol etmek için Flyspeck projesini başlattı. Proje 10 Ağustos 2014'te bitti. İki sistem kullandı: ispatın çoğu için HOL Light, düzlemsel çizgelerin listesi için Isabelle [@hales2017]. Proje hakkındaki makalenin çeşitli ülkelerden 22 yazarı var ve bu çalışma, kâğıt üzerindeki ispatın birçok küçük hatasını düzeltti. İkinci ders budur: büyük bir ispat çok insan ister ve bu insanların işi paylaşmak için bir plana ihtiyacı vardır.

::: figure fig:blue-timeline {fig=f4-blue-timeline width=1.0}
Bu kısmın ve bu bölümün büyük biçimsel ispatları, her birini kontrol eden sistemle birlikte bir zaman ekseninde. Çubuk, biliniyorsa çalışma yıllarını, nokta da bitişi gösterir. Kısım 10.5'teki FLT projesi hâlâ sürüyor, bu yüzden çubuğunun sonu yok.
:::

## Coq ve HOL'dan Lean'e

Bu kısmın projeleri, tek bir sistemde uzman olan küçük gruplardan geldi. Sonraki kısımların projeleri büyük ve açık bir topluluktan geldi: Lean ve Mathlib kullanıcıları, bunların birçoğu Lean'i yetişkinken öğrenen matematikçiler. Bir ispatı, yeni gelen birinin alabileceği küçük parçalara bölmenin bir yoluna ihtiyaçları vardı. Kısım 10.2 bu yolu açıklar.

::: check chk:blue-history
1. Van Benthem Jutting Automath'ta neyi kontrol etti ve hangi yıl bitirdi?
2. Flyspeck neden iki sisteme ihtiyaç duydu?
3. Bu kısmın iki dersini kendi sözlerinizle söyleyin.
:::
