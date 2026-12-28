---
title: "Evren, parametre ve istatistik"
source: content/S22-statistics/01-studies-experiments/01-sty-population.md
source_hash: "9d6719c7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kasabada 40 000 yetişkin var. Belediye meclisi bunların kaçta kaçının işe bisikletle gittiğini öğrenmek istiyor. 40 000 kişinin hepsine soramaz, bu yüzden bir anket şirketi 500 yetişkine soruyor ve bunların 85'i bisikletle gittiğini söylüyor. Şirket, kasabadaki yetişkinlerin yaklaşık %17'sinin işe bisikletle gittiğini bildiriyor. Bu raporda iki sayı gizlidir: 40 000 yetişkinin tamamı için bilinmeyen oran ve 500 kişide 85 kişi olan oran. İstatistik bu ikisini birbirinden ayrı tutar.

## İki tür sayı

S13'te bir sorunun [[population|evreni]], sorunun ilgili olduğu bütün gruptu; örneklem ise bu grubun verilerini topladığımız parçasıydı (@def:smp-population). Her üyeyi kapsayan bir ankete sayım denir. Şimdi her grubu anlatan sayılara ad veriyoruz.

::: definition def:sty-parameter (Parametre ve istatistik)
Bütün evreni anlatan bir sayıya **parametre** denir. Örneğin bir değişkenin bütün üyeler üzerindeki ortalaması ya da bir özelliği taşıyan üyelerin oranı bir parametredir. Bir örneklemin verilerinden hesaplanan bir sayıya **istatistik** denir.
:::

Kasaba örneğinde 40 000 yetişkinin tamamı içinde bisikletle gidenlerin oranı bir parametredir. Örneklemdeki $\frac{85}{500} = 0.17$ oranı ise bir istatistiktir. Parametre sabittir ama biz onu bilmeyiz. İstatistik, veriler elimize geçer geçmez bilinir ama başka bir örneklem alınca değişir. S13'te bu değişime [[sampling-variation|örneklem değişkenliği]] demiştik (@def:smp-variation).

::: example ex:sty-names (Bir çalışmanın parçalarını adlandırmak)
(a) Bir fabrika günde 20 000 ampul üretiyor. Bir denetçi bir günün ampullerinden 50 tanesini test ediyor ve ortalama ömürlerinin 1180 saat olduğunu buluyor. Evren o günün 20 000 ampulüdür. Parametre, 20 000 ampulün tamamının ortalama ömrüdür. Örneklem test edilen 50 ampuldür ve istatistik 1180 saattir. Burada sayım yapmak imkânsızdır, çünkü test ampulleri yakıp bitirir.

(b) Bir okul, 900 öğrencisinden 60'ına ertesi gün okul olan gecelerde ne kadar uyuduklarını soruyor. Parametre 900 uyku süresinin ortancasıdır, istatistik ise 60 cevabın ortancasıdır.
:::

Bir çalışmanın amacı parametreyi öğrenmektir. İstatistiği parametrenin bir tahmini olarak kullanırız. Örneklem rastgele seçildiğinde tahminin parametreden ne kadar uzak olabileceğini Bölüm 9 anlatır. Bu bölüm ise ondan önce gelen bir soruyu sorar: örneklem, istatistik yanlı bir tahmin olmayacak biçimde seçilmiş mi?

## Oranlar birer ortalamadır

Birçok çalışma bir özelliği sayar, örneğin bir kişinin bisikletle gidip gitmediğini. O zaman parametre, bu özelliği taşıyan üyelerin oranıdır. Özelliği taşıyan her üyeye 1, taşımayan her üyeye 0 değerini verin.

::: proposition prop:sty-proportion-mean (Oran, sıfırların ve birlerin ortalamasıdır)
Bir grubun $n$ üyesi var. $i$. üye bir özelliği taşıyorsa $x_i = 1$, taşımıyorsa $x_i = 0$ olsun. O zaman özelliği taşıyan üyelerin oranı $\frac{1}{n}\sum_{i=1}^{n} x_i$ ortalamasıdır.
:::

::: proof
$\sum_{i=1}^{n} x_i$ toplamında, özelliği taşıyan her üye 1, taşımayan her üye 0 ekler. Bu yüzden toplam, özelliği taşıyan üyelerin $a$ sayısıdır. Ortalama $\frac{a}{n}$'dir, yani orandır.
:::

Önerme hem bütün evren için hem de bir örneklem için geçerlidir. Yani evren oranı, evren ortalaması ile aynı türden bir parametredir ve örneklem oranı, örneklem ortalaması ile aynı türden bir istatistiktir. Kasaba için 500 cevap, 85 tane 1 ve 415 tane 0'dır, ortalamaları da $\frac{85}{500} = 0.17$'dir. Böylece ortalamalar hakkındaki bir bilgi oranlar hakkında da bir bilgi verir.

::: pitfall pit:sty-statistic-is-parameter (İstatistik parametre değildir)
“Yetişkinlerin %17'si bisikletle gidiyor” diyen bir rapor, kasaba hakkında bir gerçek gibi görünür. Oysa bu, 500 kişi hakkında bir gerçektir. 500 kişilik başka bir örneklem başka bir sayı verir, belki %15 ya da %19. Her istatistiği bir parametrenin tahmini olarak okuyun ve örneklemin nasıl seçildiğini sorun.
:::

## Sayım mı, örneklem mi

Neden hep sayım yapmayalım? Büyük bir evrende sayım çok zaman ve para ister. Ampullerde gördüğümüz gibi, bazı ölçümler ölçtükleri şeyi yok eder. Sayım, iyi bir örneklemden daha az doğru bile olabilir, çünkü çok sayıda yardımcı gerektirir ve bunlardan bazıları hata yapar ya da bazı kişileri atlar. Bölümün geri kalanı iyi bir örneklemin nasıl seçileceği hakkındadır.

::: check chk:sty-population
1. Bir hastane, bir yıl içinde orada doğan 312 bebeğin hepsini tartıyor ve ortalama ağırlığı 3.4 kg buluyor. Soru o hastanede o yıl doğan bebekler hakkındaysa 3.4 kg bir parametre mi, yoksa bir istatistik midir?
2. Bir anket, bir ülkenin 7 milyon yetişkininden 1200'üne haberlere güvenip güvenmediklerini soruyor ve 492 kişi evet diyor. Evreni, parametreyi, örneklemi ve istatistiği adlandırın ve istatistiği hesaplayın.
3. Beş kişinin “bisikletiniz var mı?” sorusuna verdiği cevapları, ortalamaları 0.6 olacak biçimde 1 ve 0 olarak yazın.
:::
