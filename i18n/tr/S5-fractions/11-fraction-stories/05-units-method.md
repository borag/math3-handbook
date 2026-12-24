---
title: Daha zor hikâyeler için birim yöntemi
source: content/S5-fractions/11-fraction-stories/05-units-method.md
source_hash: "dd661a46"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadarki hikâyelerde bir şerit bütündü ve öteki miktarlar onun birimleriydi. Daha zor hikâyelerde iki kesir aynı miktar hakkında bilgi verir. O zaman birimleri dikkatle seçmeliyiz. Birim yöntemi budur: hikâyenin bütün miktarlarına uyan bir birim buluruz.

## Aynı miktarın iki kesri

Kim'in bilyelerinin $\frac{2}{3}$'si, Eren'in bilyelerinin $\frac{3}{4}$'üyle aynı sayıdadır. İkisinin birlikte 85 bilyesi var. Her çocuğun kaç bilyesi var?

Kim'in şeridi 3 birim, Eren'in şeridi 4 birimse, Kim'in 2 birimi Eren'in 3 birimine eşit olmalıdır. Demek ki birimler aynı büyüklükte değildir ve onları toplayamayız. Aynı büyüklükte birimlere ihtiyacımız var.

Bölüm 3'teki gibi payları eşitleyin:

$$\frac{2}{3} = \frac{6}{9}, \qquad \frac{3}{4} = \frac{6}{8}.$$

Şimdi Kim'in bilyelerinin $\frac{6}{9}$'sı, Eren'in bilyelerinin $\frac{6}{8}$'sına eşittir. Kim'e 9 birimlik, Eren'e 8 birimlik bir şerit verin. O zaman Kim'in 6 birimi Eren'in 6 birimine eşittir, yani bütün birimler aynı büyüklüktedir. @fig:fst-equal-parts içindeki resme bakın.

::: figure fig:fst-equal-parts {fig=s5-story-equal-parts width=0.9}
Kim'in şeridi 9 birimden, Eren'in şeridi 8 birimden oluşur ve birimler aynı büyüklüktedir. Her şeritte boyalı 6 birim aynı sayıda bilyedir. 17 birimin hepsi 85 bilyedir.
:::

Şeritler birlikte $9 + 8 = 17$ birimdir ve bu 85 bilyedir. Demek ki 1 birim $85 \div 17 = 5$ bilyedir. Kim'in $9 \times 5 = 45$ bilyesi, Eren'in $8 \times 5 = 40$ bilyesi var.

Kontrol edin: 45'in $\frac{2}{3}$'si 30, 40'ın $\frac{3}{4}$'ü 30'dur. Aynıdır. Ayrıca $45 + 40 = 85$. Kim'in 45, Eren'in 40 bilyesi var.

::: pitfall pit:fst-unequal-units (Farklı büyüklükte birimler)
Kim'e 3 birim, Eren'e 4 birim verip $3 + 4 = 7$ birim diye toplamayın. Kim'in birimleri ile Eren'in birimleri aynı büyüklükte değildir, bu yüzden 7 birimlik bir sayım anlamlı olmaz. Önce birimleri aynı büyüklüğe getirin.
:::

## Bir şeritten ötekine bir şey geçer

Eren, bilyelerinin $\frac{1}{3}$'ini Kim'e verir. Sonra iki çocuğun bilye sayısı eşit olur. Birlikte 36 bilyeleri var. Başlangıçta her çocuğun kaç bilyesi vardı?

Eren'in bilyeleri bütündür, bu yüzden şeridi 3 birimdir. Kim'e 1 birim verir ve 2 birim kendinde kalır. Sonra Kim'in bilye sayısı Eren'inkine eşit olur: 2 birim. Kim'in 2 biriminden biri Eren'den gelmiştir. Demek ki başlangıçta Kim'in 1 birimi vardı. @fig:fst-transfer içindeki resme bakın.

::: figure fig:fst-transfer {fig=s5-story-transfer width=0.9}
(a) Önce: Eren'in 3 birimi, Kim'in 1 birimi var. (b) Sonra: her çocuğun 2 birimi var. Taralı birim Eren'den gelmiştir.
:::

Başlangıçta şeritler $3 + 1 = 4$ birimdir. Hediyeden sonra da 4 birimdir, çünkü hiç bilye girmedi ya da çıkmadı. Demek ki 4 birim 36 bilyedir ve 1 birim 9 bilyedir. Başlangıçta Eren'in $3 \times 9 = 27$ bilyesi, Kim'in 9 bilyesi vardı.

Kontrol edin: 27'nin $\frac{1}{3}$'i 9'dur. Eren, Kim'e 9 bilye verir. Eren'in $27 - 9 = 18$, Kim'in $9 + 9 = 18$ bilyesi olur. Eşittirler. Toplam 36 olarak kalır.

::: example ex:fst-jug (Bir sürahi)
Bir sürahinin $\frac{3}{4}$'ü suyla dolu. Kim 300 ml döküyor. Şimdi sürahinin $\frac{1}{2}$'i dolu. Dolu sürahi kaç ml alır?

Dolu sürahi için 4 birimlik bir şerit çizin. Başta su 3 birimi doldurur. Kim döktükten sonra su 2 birimi doldurur, çünkü $\frac{1}{2} = \frac{2}{4}$. Demek ki Kim 1 birim döktü ve 1 birim 300 ml'dir. Dolu sürahi $4 \times 300 = 1200$ ml alır, bu da $1\frac{1}{5}$ l eder.
:::

::: check chk:fst-units
1. Canan'ın deniz kabuklarının $\frac{1}{2}$'i, Eren'in deniz kabuklarının $\frac{1}{3}$'iyle aynı sayıdadır. Birlikte 60 deniz kabuğu var. Her çocuğun kaç deniz kabuğu var?
2. @fig:fst-transfer içindeki hikâyede, Kim'in başlangıçtaki bilyeleri bütün bilyelerin kaçta kaçıydı?
3. Bir kutunun $\frac{2}{3}$'si pirinçle dolu. 200 g pirinç eklenince kutu doluyor. Dolu kutu kaç g pirinç alır?
:::

## Oyun: Hikâye ustası

İki oyuncu için bir oyun. Üç deste kart yapın. Kesir kartları: $\frac{1}{2}$, $\frac{2}{3}$, $\frac{3}{4}$, $\frac{2}{5}$, $\frac{3}{5}$. Sayı kartları: 12, 30, 60. Soru kartları: “Parçayı bulun”, “Bütünü bulun”, “Kalanı bulun”. @fig:fst-game-cards bazı kartları gösteriyor.

::: figure fig:fst-game-cards {fig=s5-story-game-cards width=0.95}
Oyun için bazı kartlar: boyalı kesir kartları, beyaz sayı kartları ve soru kartları.
:::

1. Üç desteyi yüzü aşağı koyun.
2. İlk oyuncu her desteden bir kart alır. Kesir, sayı ve soruyla bir hikâye uydurur. Örneğin $\frac{2}{3}$, 30 ve “Bütünü bulun” ile: “Eren üzümlerin $\frac{2}{3}$'sini yedi. 30 üzüm yedi. Kaç üzüm vardı?”
3. İkinci oyuncu hikâyeyi dört adımla çözer. Şerit modeli kâğıtta olmalıdır.
4. İlk oyuncu cevabı hikâyeyle kontrol eder. Doğru bir şeritle verilen doğru cevap 2 puan getirir. Cevabı doğal sayı olmayan bir hikâye ikinci oyuncuya 1 puan kazandırır ve ilk oyuncu yeni bir hikâye uydurur.
5. Rolleri değiştirin. Her oyuncu 6 hikâye anlattıktan sonra puanı çok olan kazanır.
