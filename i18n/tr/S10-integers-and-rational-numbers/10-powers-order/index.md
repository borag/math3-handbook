---
title: Kuvvetler ve işlem önceliği
source: content/S10-integers-and-rational-numbers/10-powers-order/index.md
source_hash: "03ddd11f"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Bir deney kabındaki hücre her saat iki hücreye bölünür. Her yeni hücre de bir saat sonra yeniden bölünür. Bir hücreyle başlayın. 1 saat sonra 2 hücre, 2 saat sonra $2 \times 2 = 4$ hücre, 3 saat sonra da $2 \times 2 \times 2 = 8$ hücre olur. @fig:pwr-opening ilk beş saati gösteriyor. 10 saat sonra kaç hücre olur? Peki cevabı, 2'lerden oluşan uzun bir dizi kullanmadan nasıl yazarız?

::: figure fig:pwr-opening {fig=s10-pwr-opening width=0.95}
Her saatin sonunda hücre sayısı iki katına çıkar. 5 saat sonra $2 \times 2 \times 2 \times 2 \times 2 = 2^{5} = 32$ hücre vardır.
:::

Matematikte eşit çarpanların çarpımını kısa yazmanın bir yolu vardır. $2^{5}$ ifadesi, $2 \times 2 \times 2 \times 2 \times 2$ çarpımının kısa yazımıdır. 10 saat sonra $2^{10} = 1024$ hücre olur. Bu yazımı Bölüm 7'de, $72 = 2^{3} \times 3^{2}$ gibi asal çarpanlara ayırma örneklerinde gördünüz. Bu bölümde bu yazıma bir ad verilir ve kuralları, negatif sayılar ile kesirler için de verilir.

Bununla birlikte ikinci bir soru da gelir. $2 + 3 \times 4$ kaçtır? Bazıları 20 der, çünkü $2 + 3 = 5$ ve $5 \times 4 = 20$. Bazıları 14 der, çünkü $3 \times 4 = 12$ ve $2 + 12 = 14$. Yalnızca bir cevap doğru olabilir. Aksi hâlde bir hesap, farklı okuyucular için farklı anlamlara gelir. Bölümün ikinci yarısı, herkesin kullandığı kuralları verir. Ayrıca $-3^{2}$ ifadesinin neden 9 değil de $-9$ olduğunu gösterir.

::: note {for=teachers}
Bu bölümde üssü en az 1 olan bir doğal sayı olan kuvvet, tekrarlanan çarpım olarak tanımlanır. 0 üssü ve negatif üsler S15'e kalır. Negatif bir sayının kuvvetinin işareti, Bölüm 5'teki negatif çarpan sayısı kuralından çıkar. İşlem önceliği bir uzlaşımdır ve bölüm bunu belirtir. Bu bir doğa yasası değil, her ifadenin tek bir sayı anlamına gelmesini sağlayan ortak bir anlaşmadır. İkinci yarıdaki ispatlar, bu uzlaşımdan çıkan sonuçlarla ilgilidir; örneğin $-a^{2} = (-1) \times a^{2}$ eşitliği. Sık görülen hatalar şunlardır: $2^{5}$ ifadesini $2 \times 5$ olarak okumak, $-3^{2}$ ifadesini 9 olarak hesaplamak ve işlemleri dikkate almadan soldan sağa ilerlemektir. Öğrenciler ayrıca kesir çizgisinin ya da hesap makinesinin gerektirdiği parantezleri atlar.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- eşit çarpanların çarpımını kuvvet olarak yazmak, kuvvetin tabanını ve üssünü söylemek;
- doğal sayıların, negatif sayıların, kesirlerin ve 10'un kuvvetlerini hesaplamak;
- negatif bir sayının kuvvetinin işaretini üssüne bakarak belirlemek;
- parantez, kuvvet ve dört işlem içeren hesaplarda işlem önceliğini kullanmak;
- $-3^{2}$ ile $(-3)^{2}$ ifadelerini birbirinden ayırmak ve uzun hesapları hesap makinesine doğru girmek.

## Başlamadan önce

Bölüm 5'teki çarpmanın işaret kurallarını, özellikle de tek sayıda negatif çarpanı olan bir çarpımın negatif olduğunu bilmeniz gerekir. Ayrıca Bölüm 7'den [[factorization-into-primes|asal çarpanlara ayırma]] ve Bölüm 9'dan [[rational-number-on-line|rasyonel sayılar]] konularını bilmeniz gerekir. Önceki kitaplardan doğal sayılar, kesirler ve ondalık gösterimlerle dört işlemi ve parantez kullanımını bilmeniz gerekir.
