---
title: "Sayı yerine harf"
source: content/S8-patterns-rules-and-data/03-a-letter-for-a-number/index.md
source_hash: "ae506049"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim'in sınıfı okul şenliği için dondurma çubuklarından uzun bir kare sırası yapmak istiyor. Kim “100 kare yapalım. O zaman sıra bütün duvar boyunca uzanır” diyor. Öğretmen “Kaç çubuk almamız gerekiyor?” diye soruyor. @fig:ltr-opening planı gösteriyor.

::: figure fig:ltr-opening {fig=s8-ltr-opening width=1}
Dondurma çubuklarından 100 karelik bir sıra. Kaç çubuk gerekir?
:::

Bölüm 2'de bir kare sırasının kibrit çöplerini saydınız: solda bir çöp ve her kare için 3 çöp. Bu bakışı 10 kare için de 50 kare için de kullanabilirsiniz. Bu bölümde onu bir harfle bir kez yazacaksınız, böylece her kare sayısı için işe yarayacak. O zaman 100. adım kısa bir işlem olur.

## Hedefler

Bu bölümde şunları öğreneceksiniz:

- bir kuralı önce sözcüklerle, sonra adım numarasının yerini tutan bir harfle yazmak;
- harfin yerine bir sayı koymak ve ifadenin değerini doğru sırayla bulmak;
- $3 \times n$ ifadesini kısaca $3n$ diye yazmak;
- bir harfi bir nesne olarak değil, bir sayı olarak okumak;
- bir örüntünün kuralını resminden ya da listesinden bulmak.

## Başlamadan önce

Bir örüntüde aynı kalan parçayı ve büyüyen parçaları görebiliyorsunuz (@sec:grw-what-changes, @sec:grw-matchsticks). Bir listenin sıçramasını bulabiliyorsunuz (@sec:nxt-find-jump). $1 + 3 \times 4 = 13$ işleminde olduğu gibi toplamadan önce çarptığınızı biliyorsunuz (S4, Bölüm 7).

::: note {for=parents}
Bu bölüm cebire ilk adımdır. $n$ harfi her zaman bir sayıdır: 1, 2, 3 ya da 100 olabilen adım numarası. $3n + 1$ kuralı, “adım numarasının üç katı ve bir fazlası” demenin kısa yoludur. İki yaygın hataya dikkat etmek gerekir. Birincisi $3n$'yi iki basamaklı bir sayı gibi okumaktır, böylece $n = 5$ iken $3n$ 35 olur. İkincisi bir harfi bir nesnenin kısa adı gibi okumaktır, “elma için $e$” gibi. Nasıl yardım edebilirsiniz: çocuktan her kuralı sözcüklerle söylemesini isteyin. Bir kuralı, harfin yerine 1, 2 ve 3 koyup resimle karşılaştırarak kontrol etmesini isteyin.
:::
