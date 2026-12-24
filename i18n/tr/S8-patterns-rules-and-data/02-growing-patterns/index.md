---
title: "Noktalardan ve karolardan oluşan büyüyen örüntüler"
source: content/S8-patterns-rules-and-data/02-growing-patterns/index.md
source_hash: "ad87dff1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan kare karolarla artı şekilleri yapıyor. Her artının ortasında bir karo ve dört kolu var. @fig:grw-opening Canan'ın ilk üç artısını gösteriyor. Canan, “Her artı kendinden öncekinden daha büyük” diyor. “10 numaralı artı için kaç karo gerekir? Benim yalnızca 30 karom var.”

::: figure fig:grw-opening {fig=s8-grw-opening width=1}
Canan'ın karolardan artıları: 1. adım, 2. adım ve 3. adım. 10. adım nasıl görünür?
:::

Bölüm 1'deki örüntüler tekrarlıyordu. Bu örüntüler ise büyüyor: her adımda kendinden önceki adımdan daha çok karo var. Bu bölümde büyüyen örüntüler kuracak ve her adımın nasıl yapıldığını görmeyi öğreneceksiniz. Sonra 10. adımı ya da 50. adımı kurmadan bulabileceksiniz.

## Hedefler

Bu bölümde şunları öğreneceksiniz:

- büyüyen bir örüntünün sonraki adımını kurmak;
- her adımda aynı kalan parçayı ve büyüyen parçayı görmek;
- bir adımı birden fazla yolla saymak ve sayımların aynı çıktığını kontrol etmek;
- kare sayıları ve üçgensel sayıları noktalarla kurmak;
- bir örüntünün 10. adımını çizmeden bulmak.

## Başlamadan önce

Bir listenin sıçramasını bulabiliyor ve bir adım kuralını kullanabiliyorsunuz (@sec:nxt-step-rule, @sec:nxt-find-jump). Çarpım tablolarını biliyorsunuz (@sec:table-of-nine). Bir dikdörtgenin alanını satır sayısı çarpı bir satırdaki kare sayısı olarak bulabiliyorsunuz (@sec:rows-times-squares).

::: note {for=parents}
Bu bölümün amacı büyüyen bir örüntüdeki yapıyı görmektir: hangi parça aynı kalıyor, hangi parça adım numarasıyla birlikte büyüyor. Artıyı “ortada bir karo ve 3 karoluk dört kol” diye gören bir çocuk, 10. adımı zihninde kurabilir: bir karo ve 10 karoluk dört kol. Bu görme, Bölüm 3'teki harfli kurala giden köprüdür. Sık yapılan hatalar, yapıya bakmadan her adımı tek tek saymak ve 10. adımın sayısını bulmak için 5. adımın sayısının iki katını almaktır. Nasıl yardım edebilirsiniz: örüntüleri karolarla, madenî paralarla ya da kibrit çöpleriyle kurun ve “Sen bunu nasıl görüyorsun? 3. adım, 4. adımın neresinde?” diye sorun.
:::
