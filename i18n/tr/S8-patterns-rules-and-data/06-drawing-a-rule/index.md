---
title: Bir kuralı çizmek
source: content/S8-patterns-rules-and-data/06-drawing-a-rule/index.md
source_hash: "53bc0709"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim'in elinde çubuklardan yapılmış kare dizilerinin tablosu var: 1 kare için 4 çubuk, 2 kare için 7 çubuk, 3 kare için 10 çubuk gerekir ve böyle devam eder. Kim tablonun her sütununu ızgara üzerinde bir noktaya çevirir. 1 karenin noktası $(1, 4)$, 2 karenin noktası $(2, 7)$'dir. @fig:drw-opening Kim'in resmini gösteriyor. Eren, “Bakın, noktaların hepsi bir doğru üzerinde. Üzerlerine bir cetvel koyabilirim.” diyor.

::: figure fig:drw-opening {fig=s8-drw-opening width=1}
Solda: çubuklardan yapılmış 1, 2 ve 3 karelik diziler. Sağda: tablonun $(1, 4)$, $(2, 7)$, $(3, 10)$, $(4, 13)$ ve $(5, 16)$ noktaları. Bir cetvel hepsinin üzerinden geçiyor.
:::

Bölüm 4'te bir kuralı tablo olarak yazdınız, Bölüm 5'te ise noktalar çizdiniz. Bu bölümde ikisini bir araya getiriyorsunuz: bir kuralı ızgara üzerinde noktalar olarak çiziyorsunuz. Birçok kuralın noktalarının neden bir doğru üzerinde olduğunu görüyorsunuz ve yeni değerleri okumak için doğruyu kullanıyorsunuz. İki kuralı tek bir ızgarada karşılaştırıyorsunuz ve noktaları ne zaman birleştireceğinize karar veriyorsunuz.

## Hedefler

Bu bölümde şunları öğreneceksiniz:

- bir girdi-çıktı tablosunun her sütununu bir noktaya çevirmek ve çizmek;
- düşey çizgi için bir ölçek seçmek;
- “$\times d$, sonra $+ c$” kuralının noktalarının neden bir doğru üzerinde olduğunu görmek;
- bir kuralın grafiğinden değerleri ileriye ve geriye doğru okumak;
- iki kuralı tek bir ızgarada karşılaştırmak;
- bir kuralın noktalarını ne zaman bir doğruyla birleştireceğinize karar vermek.

## Başlamadan önce

Bir girdi-çıktı tablosunu doldurabilir ve bir tablonun kuralını bulabilirsiniz (@sec:iro-tables, @sec:iro-find-rule). Koordinatlarından bir nokta çizebilirsiniz (@sec:pog-across-up). Bir çizgi grafiğinin ölçeğini seçebilir ve okuyabilirsiniz (@sec:lgraph-scale).

::: note {for=parents}
Bu bölüm bir kuralı grafik olarak çizer. Tablo, kural ve resim tek bir şeyin üç görünümüdür ve bunlar arasında geçiş yapmak, sonraki yıllarda cebirin özüdür. Temel bilgi şudur: “$d$ ile çarpın, sonra $c$ ekleyin” kuralı bir doğru üzerinde noktalar verir, çünkü sağa atılan her adım aynı miktar yükselir. Sık görülen hatalar şunlardır: çıktıyı yatay çizgiye, girdiyi düşey çizgiye koymak, aralıkları eşit olmayan bir ölçek kullanmak ve ayrı kalması gereken noktaları birleştirmek. Nasıl yardım edebilirsiniz: otobüs biletlerinin fiyatı gibi günlük hayattan bir tablo alın ve onu birlikte kareli kâğıda çizin.
:::
