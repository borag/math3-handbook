---
title: "Ayna görüntüleri: ters işaretli sayılar ve mutlak değer"
source: content/S10-integers-and-rational-numbers/02-opposites-absolute-value/index.md
source_hash: "44c8bb8b"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Mai ve Leo, uzun ve düz bir yol üzerindeki aynı durakta otobüsten iner. Mai doğuya doğru 3 km, Leo da batıya doğru 3 km yürür. @fig:opp-opening yolu bir sayı doğrusu olarak gösterir; durak 0'dadır ve doğu pozitif taraftır. Mai $3$'te, Leo $-3$'tedir. Otobüs durağından kim daha uzaktadır? Peki bu iki konumun birbiriyle ilişkisini nasıl anlatabiliriz?

::: figure fig:opp-opening {fig=s10-opp-opening width=1}
Kilometre cinsinden sayı doğrusu olarak gösterilen düz bir yol; otobüs durağı 0'da ve doğu pozitif taraftadır. Leo $-3$'te, Mai $3$'tedir. İkisi de duraktan 3 km uzaktadır.
:::

Hiçbiri duraktan daha uzakta değildir: ikisi de 3 km uzaktadır. Konumları farklıdır ama durağa göre birbirlerinin ayna görüntüsüdür. Bu bölümde bu resimden doğan iki kavramla tanışacaksınız. Bir sayının ters işaretli sayısı, onun 0'a göre ayna görüntüsüdür. Böylece $-3$, $3$'ün ters işaretli sayısı; $3$ de $-3$'ün ters işaretli sayısıdır. Bir sayının mutlak değeri, onun 0'a uzaklığıdır. Bu yüzden $3$ ve $-3$ sayılarının mutlak değeri 3'tür. Bu iki kavramla, negatif işaretinin yaptığı iki işin aslında neden tek bir iş olduğunu açıklayabilir ve negatif sayıları resim kullanmadan karşılaştırabilirsiniz.

::: note {for=teachers}
Bir sayının ters işaretli sayısı, sayı doğrusunda 0'a göre ayna görüntüsü; mutlak değeri de 0'a uzaklığı olarak tanımlanır. İki tanım da geometrik olduğu için $-(-a) = a$, $\lvert -a \rvert = \lvert a \rvert$ ve $\lvert a \rvert \ge 0$ kuralları, hesap yapmadan doğrudan resimden çıkar. Temel hata, $-a$ ifadesini “negatif bir sayı” diye okumaktır. $a$ negatif olduğunda $-a$ pozitiftir. Bunu erken kavrayan öğrenci, S11'de harflerle çok daha az zorlanır. İkinci hata, mutlak değeri anlamını düşünmeden “işareti kaldırmak” olarak görmektir. O zaman $-\lvert -4 \rvert$ ifadesinin değeri 4 bulunur. Her zaman şunu sorun: uzaklık nedir? $a < 0$ için $\lvert a \rvert = -a$ formülünü tanım olarak değil, yalnızca bir sonuç olarak kullanırız. Wu [@wu2020] de kavramları aynı sırayla ele alır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- herhangi bir sayının ters işaretli sayısını bulmak ve ters işaretli sayının ters işaretli sayısının neden sayının kendisi olduğunu açıklamak;
- eksi işaretinin görevlerini birbirinden ayırt etmek: negatif işareti, ters işaretli sayı ve çıkarma;
- bir sayının mutlak değerini, onun 0'a uzaklığı olarak bulmak;
- iki sayıyı, bunlar iki negatif sayı olduğunda da, mutlak değerleriyle karşılaştırmak;
- mutlak değeri verilen bütün sayıları bulmak ve 0'a uzaklığı verilen bir uzaklığı aşmayan sayıları anlatmak.

## Başlamadan önce

Bölüm 1'den [[negative-number|negatif sayıları]], [[integer-on-number-line|tam sayıları]] ve sayıların sayı doğrusundaki sırasını bilmeniz gerekir. Özellikle @fig:front-two-sides içindeki ayna görüntüsünü ve iki negatif sayıdan 0'a daha uzak olanın daha küçük olduğu kuralını bilmeniz gerekir.
