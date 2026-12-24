---
title: "Kurallı bilmeceler"
source: content/S8-patterns-rules-and-data/11-puzzles-with-rules/index.md
source_hash: "92bd094c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim'in Eren için bir bilmecesi var. “1'den 9'a kadar olan sayıları kareye yerleştir, her hücreye bir sayı gelsin. Her satırın, her sütunun ve her köşegenin toplamı aynı olmalı.” @fig:pzr-opening içindeki resme bakın. Nereden başlarsınız?

::: figure fig:pzr-opening {fig=s8-pzr-opening width=0.6}
Kim'in bilmecesi: 9 hücreli boş bir kare ve 1'den 9'a kadar sayı kartları.
:::

Eren kartları rastgele deneyebilir ama onları yerleştirmenin çok fazla yolu var. İyi bir bilmecenin arkasında bir kural vardır. Kuralı bulduğunuzda bilmece kolaylaşır. Bu bölümde beş bilmecenin ve oyunun kurallarını bulacaksınız. Kitabın bütün araçlarını kullanacaksınız: örüntüler, tablolar, harfler ve denklemler.

## Hedefler

Bu bölümde şunları öğreneceksiniz:

- her satırın aynı toplama sahip olduğu kareleri çözmek;
- el sıkışmaları bir kuralla saymak;
- bir sayı numarasını bir harfle açıklamak;
- Hanoi kulelerini çözmek ve hamlelerini saymak;
- bir oyunu sondan başa doğru çalışarak kazanmak.

## Başlamadan önce

Bir adım kuralı (@sec:nxt-step-rule) bulabiliyor ve üçgensel sayıları (@sec:grw-square-triangle) biliyorsunuz. Bir kuralı harfle yazabiliyor (@sec:ltr-number) ve tablo kullanabiliyorsunuz (@sec:iro-tables). Bir denklemi kutuyla çözebiliyorsunuz (@sec:mbx-box).

::: note {for=parents}
Bu bölüm kitabın fikirlerini bilmecelerde bir araya getirir. Her bilmecenin onu kolaylaştıran bir kuralı vardır ve çocuk bu kuralı arar. Temel alışkanlıklar şunlardır: önce küçük durumları denemek, sonuçları bir tabloya koymak ve sondan başa doğru çalışmak. Sık yapılan hatalar, uzun süre rastgele denemek ve birkaç denemeden sonra bir kurala gerekçesiz inanmaktır. Nasıl yardım edebilirsiniz: bilmeceleri birlikte çözün ve “Cevap nedir?” sorusundan çok “Bu neden işe yarıyor?” diye sorun.
:::
