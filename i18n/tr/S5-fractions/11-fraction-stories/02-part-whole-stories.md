---
title: Parça ve bütün hikâyeleri
source: content/S5-fractions/11-fraction-stories/02-part-whole-stories.md
source_hash: "099e3db2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Pek çok hikâyede bir bütün ve onun bir parçası vardır. Hikâye bize üç şeyden ikisini söyler: bütünü, kesri ve parçayı. Üçüncüsünü biz buluruz. @sec:read-draw-work-check kısmında bütünü biliyorduk ve parçayı bulduk. Şimdi bütünü bulacağız.

## Bütünü bulun

Bir sınıfta çocukların $\frac{2}{3}$'si kızdır. 18 kız var. Sınıfta kaç çocuk var?

Payda 3'tür, bu yüzden sınıfın şeridinde 3 birim vardır. Kızlar 2 birimdir. Boyalı 2 birimin altına 18 yazarız, bütün şeridin üstüne de “?” koyarız. @fig:fst-find-whole içindeki resme bakın.

::: figure fig:fst-find-whole {fig=s5-story-find-whole width=0.7}
Sınıf, 3 eşit birim olarak. Boyalı 2 birim 18 kızdır, bu yüzden her birim 9'dur.
:::

İki birim 18 çocuktur, bu yüzden 1 birim $18 \div 2 = 9$ çocuktur. Sınıf 3 birimdir, bu yüzden $3 \times 9 = 27$ çocuk vardır. Kontrol edin: 27'nin $\frac{2}{3}$'si $2 \times 9 = 18$ eder. Sınıfta 27 çocuk var.

İşlemi tek satırda söyleyebiliriz: parçayı paya bölün, paydayla çarpın.

::: proposition prop:fst-whole-from-part (Parçadan bütünü bulma)
Bir sayının $\frac{a}{b}$ kadarı $p$ ise bu sayı $p \div a \times b$ olur.
:::

::: proof (Neden işe yarar)
Sayıyı $b$ eşit birimden oluşan bir şerit olarak çizin. Sayının $\frac{a}{b}$ kadarı bu birimlerden $a$ tanesidir ve hikâyeye göre bu $p$'dir. Bu yüzden bir birim $p \div a$ olur. Bütün şerit $b$ birimdir, bu yüzden sayı $(p \div a) \times b$ olur. @fig:fst-find-whole içinde $a = 2$, $b = 3$ ve $p = 18$ olduğundan sayı $18 \div 2 \times 3 = 27$ olur.
:::

Bu kural, Bölüm 10'daki bölmedir: sayı $p \div \frac{a}{b} = p \times \frac{b}{a}$ olur. Şerit bunun nedenini gösterir. Ama bir hikâyede önce şeridi çizin. Şerit, hangi sayının $p$ olduğunu gösterir.

## Kalandan bütünü bulun

Bazen hikâye geriye kalan parçayı verir. Canan'ın bazı boncukları var. Boncukların $\frac{3}{7}$'ü kırmızı, diğer 28 boncuk mavi. Canan'ın kaç boncuğu var?

7 birimlik bir şerit çizin ve kırmızı boncuklar için 3 birimi boyayın. Mavi boncuklar öteki 4 birimdir. Onların altına 28 yazın. @fig:fst-rest içindeki resme bakın.

::: figure fig:fst-rest {fig=s5-story-rest width=0.9}
Canan'ın boncukları, 7 eşit birim olarak. Boyalı 3 birim kırmızıdır. Öteki 4 birim 28 mavi boncuktur.
:::

Dört birim 28 boncuktur, bu yüzden 1 birim $28 \div 4 = 7$ boncuktur. Şerit 7 birimdir, bu yüzden Canan'ın $7 \times 7 = 49$ boncuğu vardır. Kontrol edin: 49'un $\frac{3}{7}$'ü 21 kırmızı boncuktur ve $49 - 21 = 28$ mavi boncuk kalır. Canan'ın 49 boncuğu var.

::: pitfall pit:fst-wrong-part (Sayı hangi parçadır?)
Canan'ın boncukları hikâyesinde 28, kırmızı parça değil mavi parçadır. Mavi parça boncukların $\frac{4}{7}$'üdür. 28'i 3 kırmızı birimin altına yazarsanız cevap yanlış olur. Bir şeride sayı yazmadan önce sorun: bu sayı hangi birimlere ait?
:::

::: example ex:fst-time (Bir saatin bir parçası)
Eren ödevini 45 dakika yaptı. Bu bir saatin $\frac{3}{4}$'üdür. Bunu bir şeritle kontrol edin. Bir saat 60 dakikadır. 60 dakika için 4 birimlik bir şeritte her birim 15 dakikadır. Üç birim 45 dakikadır. Demek ki 45 dakika bir saatin $\frac{3}{4}$'üdür.
:::

::: check chk:fst-part-whole
1. Eren kitabının $\frac{3}{5}$'ünü okudu. 60 sayfa okudu. Kitapta kaç sayfa var?
2. Bir parktaki ağaçların $\frac{1}{4}$'i yaşlıdır. Öteki 36 ağaç gençtir. Parkta kaç ağaç var?
3. @prop:fst-whole-from-part kuralını kullanın: bir sayının $\frac{5}{6}$'i 40'tır. Bu sayı kaçtır?
:::
