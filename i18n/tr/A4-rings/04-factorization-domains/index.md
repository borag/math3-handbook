---
title: Öklid bölgeleri, esas ideal bölgeleri ve tek türlü çarpanlama bölgeleri
source: content/A4-rings/04-factorization-domains/index.md
source_hash: "0ba70cdb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tam sayılarda $6 = 2 \cdot 3$ olur ve asal çarpanlara başka bir ayrılış yoktur. Şimdi $a$ ve $b$ tam sayılar olmak üzere $a + b\sqrt{-5}$ biçimindeki sayıların oluşturduğu $\mathbb{Z}[\sqrt{-5}]$ halkasında çalışın. Orada $6$'nın ikinci bir çarpanlara ayrılışı vardır:
$$ 6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5}) . $$
Dört çarpanın hiçbiri daha fazla ayrılmaz ve soldaki hiçbir çarpan, sağdaki bir çarpanın bir tersinir elemanla çarpımı değildir (@fig:ufd-opening). Demek ki bu halkada, ayrılmayan parçalara çarpanlara ayırma tek türlü değildir.

::: figure fig:ufd-opening {fig=a4-ufd-opening width=0.9}
$6$'nın $\mathbb{Z}[\sqrt{-5}]$ içindeki iki çarpan ağacı. Solda: $6 = 2 \cdot 3$. Sağda: $6 = (1 + \sqrt{-5})(1 - \sqrt{-5})$. Her yaprağın altında onun $a^2 + 5b^2$ normu vardır. Normlar 4, 9, 6 ve 6'dır ve halkanın hiçbir elemanının normu 2 ya da 3 değildir, bu yüzden hiçbir yaprak ayrılmaz.
:::

Bu bölüm, hangi tamlık bölgelerinin $\mathbb{Z}$ gibi davrandığını sorar. Önce tam sayılarda birbirine denk olan iki özelliği ayırır: indirgenemez bir eleman parçalanamaz, asal bir eleman ise böldüğü her çarpımın çarpanlarından birini böler. Sonra her biri öncekinden daha zayıf olan bir koşullar zinciri kurar. Bir Öklid bölgesinde kalanlı bölme vardır. Bir esas ideal bölgesinde yalnızca esas idealler vardır. Bir tek türlü çarpanlama bölgesinde indirgenemez elemanlara çarpanlama tek türlüdür. Her koşul bir sonrakini gerektirir ve ispatlar, F1'deki tam sayı ispatlarının ideallere uyarlanmış hâlidir.

Gauss tam sayıları $\mathbb{Z}[i]$ ana örnektir. Onlarda kalanlı bölme vardır, bu yüzden çarpanlama tek türlüdür. $\mathbb{Z}[i]$'nin asalları eski bir soruyu yanıtlar: hangi asallar iki karenin toplamıdır? Bir Go paketi $\mathbb{Z}[i]$ içinde en büyük ortak bölenleri ve çarpanlara ayırmaları hesaplar. Bölüm, çarpanlamanın başarısız olduğu halkalarla ve Kummer ile Dedekind'in bunu onarmak için bulduğu ideallerle biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bölünebilirliği esas ideallerin kapsanmasına çevirmek ve iki elemanın ne zaman ilişkili olduğuna karar vermek;
- indirgenemez elemanları asal elemanlardan ayırmak ve 2'nin $\mathbb{Z}[\sqrt{-5}]$ içinde indirgenemez ama asal olmadığını göstermek;
- $\mathbb{Z}[i]$ içinde kalanlı bölme yapmak ve orada genişletilmiş Öklid algoritmasını çalıştırmak;
- bir Öklid bölgesinin bir esas ideal bölgesi, bir esas ideal bölgesinin de bir tek türlü çarpanlama bölgesi olduğunu ispatlamak;
- $\mathbb{Z}[i]$'nin asallarını bulmak, bir Gauss tam sayısını çarpanlarına ayırmak ve hangi asalların iki karenin toplamı olduğuna karar vermek;
- çarpanlamanın $\mathbb{Z}[\sqrt{-5}]$, $\mathbb{Z}[\sqrt{-3}]$ ve $x$ terimi olmayan polinomlar halkasında başarısız olduğunu göstermek.

## Ön koşullar

Bölüm 3'ten [[integral-domain|tamlık bölgelerini]], [[quadratic-integer-ring|kuadratik tam sayılar halkalarını]] $\mathbb{Z}[\sqrt d]$ ve onların [[ring-norm|normunu]] bilmeniz gerekir. Bölüm 1 ve 2'den [[ring-unit|tersinir elemanları]], [[ideal|idealleri]], [[principal-ideal|esas idealleri]], [[prime-ideal|asal idealleri]] ve [[maximal-ideal|maksimal idealleri]] bilmeniz gerekir. F1'den [[divides|bölünebilirliği]], [[greatest-common-divisor|en büyük ortak böleni]], [[euclidean-algorithm|Öklid algoritmasını]], [[bezout-identity|Bézout özdeşliğini]], [[euclid-lemma|Öklid lemmasını]] ve [[prime-factorization|asal çarpanlara ayırmayı]] (Bölüm 8 ve 9) bilmeniz gerekir. A2'nin Bölüm 5'inden [[irreducible-polynomial|indirgenemez polinomları]] ve $F[x]$ içindeki tek türlü çarpanlamayı bilmeniz gerekir.
