---
title: '$\sqrt{2}$ bir kesir midir?'
source: content/S12-geometry-and-transformations/08-root-two/index.md
source_hash: "8c4dd670"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir zemin karosu, kenarı 1 m olan bir karedir. Bir usta bu karonun köşegeninin uzunluğunu öğrenmek istiyor. @fig:irr-opening karoyu, köşegenini ve her onda bir metrede işaret bulunan bir cetveli gösteriyor. Köşegen 1.4 m ile 1.5 m arasında bitiyor. Daha ince bir cetvelle köşegen 1.41 m ile 1.42 m arasında bitiyor. Köşegenin tam bittiği yerde işareti olan bir cetvel var mıdır? Böyle bir işaret metrenin bir kesridir, o hâlde soru şudur: köşegenin uzunluğu bir kesir midir?

::: figure fig:irr-opening {fig=s12-irr-opening width=0.6}
Kenarı 1 m olan kare bir karo ve köşegeni. Köşegen bir kenardan daha uzun, iki kenardan daha kısadır. Cetvelde 1.4 ile 1.5 işaretleri arasında biter.
:::

Bu bölümde köşegenin uzunluğunun $\sqrt{2}$ metre olduğunu bulacaksınız. Sonra $\sqrt{2}$'ye eşit bir kesir arayacak, ona yaklaşan kesirler bulacak ama tam doğru olan bir kesir bulamayacaksınız. Bir arama, hiçbir kesrin doğru olmadığını gösteremez, bu yüzden sonra bir ispat okuyacaksınız. İspat, işaretleri istediğiniz kadar sık olan hiçbir cetvelin $\sqrt{2}$ noktasında bir işareti olmadığını gösterir. Sonunda bu tür sayıları sayı doğrusuna yerleştirecek ve gerçek sayılarla tanışacaksınız.

::: note {for=teachers}
Bu bölüm $\sqrt{2}$'nin bir kesir olmadığını ispatlar. Bu, olmayana ergi yönteminin açıkça anlatıldığı ilk ispattır, bu yüzden bölüm yöntemi kullanmadan önce sözcüklerle anlatır. İspat yalnızca çift ve tek sayıları ve bir kesrin en sade biçimini kullanır. Karelerle yapılan ikinci bir ispat ve asal çarpanlarla yapılan üçüncü bir ispat aynı gerçeği başka yönlerden gösterir. Üçüncü ispat genel sonucu verir: bir $n$ doğal sayısı için $\sqrt{n}$ ya bir doğal sayıdır ya da irrasyoneldir. Öğrenciler çoğu kez hesap makinesinde çok ondalık basamaklı bir sayının irrasyonel olduğunu ya da her irrasyonel sayının bir kök olduğunu sanır. Son kısım iki hataya da cevap verir. Kodaira [@kodaira1992b], Japon programının 9. sınıfında irrasyonel sayıları ele alır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kenarı 1 olan bir karenin köşegeninin neden $\sqrt{2}$ uzunluğunda olduğunu açıklamak;
- $\sqrt{2}$'ye yaklaşan kesirler bulmak ve bir aramanın neden hiçbir kesrin ona eşit olmadığını ispatlayamayacağını açıklamak;
- $\sqrt{2}$'nin bir kesir olmadığının ispatını vermek ve her adımı açıklamak;
- bir doğal sayının karekökünün doğal sayı mı yoksa irrasyonel mi olduğuna, sayının asal çarpanlarıyla karar vermek;
- $\sqrt{2}$'yi pergelle sayı doğrusuna yerleştirmek ve sayıları rasyonel ve irrasyonel olarak ayırmak.

## Başlamadan önce

Bölüm 7'deki (@sec:sqr-roots) [[square-root|karekök]] kavramını bilmeniz gerekir: $\sqrt{a}$, 0 ya da pozitif olan ve karesi $a$ olan sayıdır. [[rational-number-on-line|Rasyonel sayıları]], yani iki tam sayının bölümlerini bilmeniz gerekir. Bir kesrin [[simplest-form|en sade biçimini]] de bilmeniz gerekir. Bir doğal sayının [[factorization-into-primes|asal çarpanlara ayrılışını]] ve bunun her çarpan ağacında aynı olduğunu bilmeniz gerekir. [[repeating-decimal|Devirli ondalık gösterimleri]] de bilmeniz gerekir: bir kesrin ondalık gösterimi ya sona erer ya da tekrar eder.
