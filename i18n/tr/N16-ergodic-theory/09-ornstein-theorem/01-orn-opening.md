---
title: "Aynı entropili iki kaynak"
source: content/N16-ergodic-theory/09-ornstein-theorem/01-orn-opening.md
source_hash: "4a3276e7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$p = (\frac14, \frac14, \frac14, \frac14)$ ve $q = (\frac12, \frac18, \frac18, \frac18, \frac18)$ olsun. Bit cinsinden entropiler $4 \cdot \frac14 \cdot 2 = 2$ ve $\frac12 \cdot 1 + 4 \cdot \frac18 \cdot 3 = 2$'dir. Demek ki entropi, $p$ ile $q$'nun kaydırmalarını ayırmaz. Bu cildin başka hiçbir değişmezi de ayırmaz. İkisi de ergodik ve karıştırıcıdır, hatta her mertebeden karıştırıcıdır ve üniter bir dönüşüm farkıyla ikisinin Koopman operatörü aynıdır.

## Üç deneme

*Semboller için bir sözlük.* İlk metnin her sembolünün yerine ikinci metnin bir sembolünü koyun. O zaman her yeni sembolün olasılığı $\frac14$'ün bir katıdır ve hiçbir zaman $\frac18$ değildir.

*Kelimeler için bir sözlük.* İlk metni uzunluğu $n$ olan kelimelere bölün ve her kelimenin yerine ikinci türden, uzunluğu $n$ olan bir kelime koyun. Geri dönebilmek için farklı kelimelerin görüntüleri farklı olmalıdır. Ama ilk metnin her kelimesinin olasılığı $4^{-n}$'dir. İkinci metinde, sık görülen sembolü tekrarlayan kelimenin olasılığı $2^{-n}$'dir. Demek ki kelimelerin birebir örten hiçbir eşlemesi birinci dağılımı ikinciye çevirmez. Entropi yalnızca *tipik* kelimelerden söz eder: ikinci metnin kelimelerinin çoğunun olasılığı, @cor:kse-typical anlamında, $4^{-n}$'ye yakındır.

*Pencereli bir sözlük.* $i$ yerindeki yeni sembol $i - n, \dots, i + n$ yerlerindeki sembollere bağlı olabilir. Geri dönüş yolunun da bir penceresi varsa bu da başarısız olur, çünkü bir yandaki $4$ sabit metni öbür yandaki $5$ sabit metinle eşlerdi (@sec:orn-codes).

## Geriye kalan

Sözlük istenildiği kadar uzağa, ama yalnızca seyrek olarak bakmalıdır. Ayrıca sabit metinler gibi metinlerden oluşan sıfır ölçülü bir kümede başarısız olabilir. Bu yüzden @sec:orn-isomorphism önce, iki sistemin sıfır ölçülü kümeler farkıyla aynı olmasının ne demek olduğunu söyler. Sonra @sec:orn-meshalkin kısmının kodu parantezleri okur ve bir parantez eşini sonlu ama sınırsız bir süre sonra bulur.

Aynı entropili başka dağılım çiftleri, parantezler gibi bir ipucu vermez. $(\frac12, \frac12)$ dağılımının entropisi $1$ bittir. $H(s, 1 - s) = s \log 2$ denkleminin çözümü olan $s = 0.77290780\ldots$ için $(s, \frac{1-s}{2}, \frac{1-s}{2})$ dağılımınınki de öyledir. @thm:orn-ornstein gereğince bu iki kaynak için bir sözlük vardır.

::: check chk:orn-opening
1. İki kaydırmada uzunluğu $3$ olan hangi kelimenin olasılığı en büyüktür ve bu olasılık nedir?
2. Entropisi $\frac32$ bit olan, üç sembollü bir dağılım bulun.
3. $(\frac12, \frac12)$'nin kaydırması neden $(\frac14, \frac14, \frac14, \frac14)$'ün kaydırmasına izomorf değildir?
:::
