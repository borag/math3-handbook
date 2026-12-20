---
title: "Çarpanlara ayırma: çarpmanın geri alınması"
source: content/S15-polynomials-and-quadratic-equations/05-factoring/index.md
source_hash: "c3971d63"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kenarı $x$ olan bir kare karo, $x$ çarpı 1 boyutunda beş şerit ve altı birim kare alın. Toplam alanları $x^2 + 5x + 6$ eder. On iki karonun hepsini boşluk ve üst üste binme olmadan tek bir dikdörtgen içinde bir araya getirebilir misiniz? Dikdörtgenin kenarları nedir?

::: figure fig:fac-opening {fig=s15-fac-opening width=0.9}
(a) $x^2 + 5x + 6$ ifadesinin karoları: bir $x^2$ karesi, beş $x$ şeridi ve altı birim kare. (b) Aynı karolar tek bir dikdörtgende. Kenarları $x + 2$ ve $x + 3$ olduğundan $x^2 + 5x + 6 = (x + 2)(x + 3)$ olur.
:::

Birkaç denemeden sonra karolar yerine oturur (@fig:fac-opening). Kare bir köşeye gider, üç şerit bir kenar boyunca, iki şerit öbür kenar boyunca dizilir ve altı birim kare kalan köşeyi doldurur. Dikdörtgenin kenarları $x + 2$ ve $x + 3$ olur. Demek ki
$$ x^2 + 5x + 6 = (x + 2)(x + 3). $$
Bölüm 3'te sağ taraftan sol tarafa gittik: çarptık. Şimdi geri dönüyoruz, bir polinomdan bir çarpıma. Buna *çarpanlara ayırma* denir. Çarpmaktan daha zordur; tıpkı $391 = 17 \cdot 23$ eşitliğini bulmanın, kontrol etmekten daha zor olması gibi.

Çarpımları neden isteriz? Bir çarpım, bir toplamdan daha çok şey söyler. $(x + 2)(x + 3)$ ifadesinden değerin $x = -2$ ve $x = -3$ için 0 olduğunu hemen görürüz. Bölüm 6 bunu denklemleri çözmek için kullanır. Çarpım ayrıca bir kesirde daha kolay sadeleştirilir ve alanı verilen bir dikdörtgenin kenarlarını gösterir.

::: note {for=teachers}
Bu bölüm, Bölüm 3 ve 4'teki özdeşlikleri tersine çevirir. Kısım 1 ortak çarpanları dışarı alır ve terimleri gruplar. Kısım 2, $x^2 + bx + c$ ifadesini “çarpım $c$, toplam $b$” kuralıyla çarpanlarına ayırır ve kuralı ispatlar. Kısım 3 kuralı, orta terimi ayırarak $ax^2 + bx + c$ ifadesine genişletir. Yöntemin, tam sayılarla bir çarpanlara ayırma varsa onu bulduğunun ispatı da vardır. Kısım 4 özel çarpımları geriye doğru okur, Kısım 5 bütün yöntemleri tek bir planda toplar. Karolara bir ders ayırmaya değer: $x^2 + 5x + 6$ ifadesini dikdörtgen olarak kuran öğrenci, toplamın ve çarpımın neden önemli olduğunu bilir. Çarpanlara ayırma bir aramadır, bu yüzden deneme yanılmaya zaman tanıyın ve her cevaptan sonra açılımla kontrol etmeyi şart koşun. Tam sayılar üzerinde $x^2 + x + 1$ çarpanlarına ayrılmaz. Bölüm 8 bütün üç terimliler için bir test verir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir polinomun terimlerinin en büyük ortak çarpanını dışarı almak ve gruplandırarak çarpanlarına ayırmak;
2. toplamı $b$, çarpımı $c$ olan iki sayıyı bularak $x^2 + bx + c$ ifadesini çarpanlarına ayırmak ve bunun neden işe yaradığını ispatlamak;
3. orta terimi ayırarak $ax^2 + bx + c$ ifadesini çarpanlarına ayırmak;
4. iki kare farkını, tam kare üç terimliyi ve iki küpün toplamını ya da farkını tanımak ve çarpanlarına ayırmak;
5. bir polinomu tamamen çarpanlarına ayırmak için bir plan izlemek ve bazı üç terimlilerin tam sayılarla çarpanlarına ayrılmadığını ispatlamak.

## Başlamadan önce

Bölüm 3'teki polinomların çarpımını ve Bölüm 4'teki özel çarpımları bilmeniz gerekir: $(a \pm b)^2 = a^2 \pm 2ab + b^2$, $(a + b)(a - b) = a^2 - b^2$ ve $a^3 \pm b^3 = (a \pm b)\left(a^2 \mp ab + b^2\right)$. Önceki yıllardan dağılma özelliğini, bir doğal sayının çarpanlarını ve iki doğal sayının en büyük ortak bölenini bilmeniz gerekir.
