---
title: "Eksik sayıyı bulun: kutulu denklemler"
source: content/S8-patterns-rules-and-data/07-missing-number/index.md
source_hash: "5e0b5827"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim'in Eren için bir bilmecesi var. Bir terazinin bir kefesine içinde küpler olan kapalı bir torba ve yanına 7 tek küp koyuyor. Öbür kefeye 15 küp koyuyor. Terazi, @fig:mbx-opening içindeki gibi dengede. “Torbada kaç küp var?” diye soruyor. Eren $\square + 7 = 15$ yazıyor ve “8 küp var” diyor.

::: figure fig:mbx-opening {fig=s8-mbx-opening width=1}
Dengede bir terazi. Sol kefede: içinde gizli sayıda küp olan bir torba ve 7 küp. Sağ kefede: 15 küp. Eren $\square + 7 = 15$ cümlesini yazıyor.
:::

S1'den beri bunun gibi kutuları dolduruyorsunuz. Bu bölümde kutular zorlaşıyor. Bir terazi size eşittir işaretinin ne dediğini gösterir. İki adımı doğru sırayla geri alırsınız. Geri alamayacağınız bir kutuyu da tahmin edip düzelterek bulursunuz. Son olarak hikâyeleri kutulu cümlelere çevirir ve çözersiniz.

## Hedefler

Bu bölümde şunları öğreneceksiniz:

- tek adımla bir kutudaki sayıyı bulmak ve kontrol etmek;
- eşittir işaretini “iki taraf da aynı sayıdır” diye okumak;
- bir terazinin dengede kalmasını sağlamak: iki tarafa da aynı işlemi yapmak;
- iki adımı, önce dıştaki adımdan başlayarak geri almak;
- bir kutuyu tahmin etme, kontrol etme ve düzeltme yoluyla bulmak;
- bir hikâyeyi kutulu bir cümleye çevirmek ve çözmek.

## Başlamadan önce

Bir şeridin eksik parçasını (@sec:find-a-part) ve çarpım tablolarındaki eksik çarpanı (@sec:divide-with-the-tables) bulabilirsiniz. Bir makineyi geriye doğru çalıştırabilirsiniz (@sec:iro-backwards). Bir harfin bir sayının yerine geçtiğini biliyorsunuz (@sec:ltr-number).

::: note {for=parents}
Bu bölüm, bilinmeyen sayı için bir kutu ya da harf kullanılan ilk denklemleri çözer. İki fikir vardır. Eşittir işareti, dengede bir terazi gibi, iki tarafın aynı sayı olduğunu söyler; bu yüzden iki tarafa da aynı işlemi yapabilirsiniz. Ayrıca adımlar ters sırayla geri alınır. Sık görülen hatalar şunlardır: “=” işaretini “cevap şimdi geliyor” diye okumak, adımları yanlış sırayla geri almak ve kontrol etmeyi unutmak. Nasıl yardım edebilirsiniz: arabada ya da yemekte “Sayı tutma” oyununu oynayın ve her zaman “Bunu nasıl kontrol edebilirsin?” diye sorun. Bir mutfak tartısı ve birkaç madenî para da iyi bir terazi olur.
:::
