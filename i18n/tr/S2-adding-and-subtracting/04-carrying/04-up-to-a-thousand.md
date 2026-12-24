---
title: Yüzün ötesi ve bine kadar
source: content/S2-adding-and-subtracting/04-carrying/04-up-to-a-thousand.md
source_hash: "4ec90264"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eren'in 85 bilyesi, Canan'ın 47 bilyesi var. Bilyeleri tek bir büyük kavanoza koyuyorlar. Kavanozda kaç bilye var? @fig:carry-new-place (a) içindeki gibi $85 + 47$ işlemini yaparız.

Birlikler: $5 + 7 = 12$. 2 yazın, 1'i onluklara elde olarak aktarın. Onluklar: $1 + 8 + 4 = 13$. Bu 13 onluktur ve 10 onluk bir yüzlük eder. Onlar basamağına 3 yazın, 1'i yüzlüklere elde olarak aktarın. Şimdi yüzlüklere bakın. 85'in de 47'nin de yüzlüğü yoktur, bu yüzden orada yalnızca elde olarak gelen 1 vardır. Yüzler basamağına 1 yazın. Demek ki $85 + 47 = 132$. İki basamaklı iki sayı, üç basamaklı bir sayı verebilir.

::: figure fig:carry-new-place {fig=s2-carry-new-place width=0.6}
Elde üstüne elde. (a) $85 + 47 = 132$: elde olarak gelen yüzlük, cevabın ilk rakamıdır. (b) $365 + 35 = 400$: onluklarda ve yüzlüklerde elde var, cevapta da iki sıfır var.
:::

## Eldeki 1 yine elde oluşturabilir

$365 + 35$ kaç eder? @fig:carry-new-place (b) içindeki resme bakın. Birlikler: $5 + 5 = 10$. 0 yazın, 1'i elde olarak aktarın. Onluklar: $1 + 6 + 3 = 10$. 0 yazın, 1'i elde olarak aktarın. Yüzlükler: $1 + 3 = 4$. Demek ki $365 + 35 = 400$. Birliklerden gelen elde, onlukları ona çıkardı, böylece onluklarda da elde oluştu.

Bir arabanın kilometreleri sayan sayacını düşünün. Sayaç 399'u gösterirken araba bir kilometre daha giderse üç çark birden döner: sayaç 400'ü gösterir. Bölüm 2'de aynı şeyi $999 + 1 = 1000$ işleminde görmüştünüz (@prop:thou-999-plus-one). Her basamak 9'du, bu yüzden eldeki 1 her basamakta yine elde oluşturdu ve son elde yeni bir basamak açtı: binler.

::: example ex:carry-to-a-thousand (Toplamı bin olan bir işlem)
$650 + 350$ kaç eder? Birlikler: $0 + 0 = 0$. Onluklar: $5 + 5 = 10$. 0 yazın, 1'i elde olarak aktarın. Yüzlükler: $1 + 6 + 3 = 10$. Bu on yüzlüktür, yani bir binliktir. Yüzler basamağına 0, binler basamağına 1 yazın. Demek ki $650 + 350 = 1000$.
:::

::: example ex:carry-three-numbers (Üç sayı)
Üç sayıyı da alt alta toplayabilirsiniz. $26 + 38 + 17$ kaç eder? Birlikler: $6 + 8 + 7 = 21$. Bu 2 onluk ve 1 birliktir. 1 yazın, 2'yi onluklara elde olarak aktarın. Onluklar: $2 + 2 + 3 + 1 = 8$. Demek ki $26 + 38 + 17 = 81$. Üç sayıyla elde 2 olabilir, çünkü birlikler 20 ya da daha fazla edebilir.
:::

::: pitfall pit:carry-last-carry (Son eldeyi yazın)
Eren, $85 + 47$ işlemini yapıyor. Birliklere 2, onluklara 3 yazıyor ve 32'de duruyor. Oysa yüzlüklerin üstündeki elde 1, gerçek bir yüzlüktür. 85 de 47 de 40'tan büyüktür, bu yüzden toplam 80'den büyük olmalıdır. Sona geldiğinizde hâlâ bir elde varsa, onu bir sonraki rakam olarak yazın. Demek ki $85 + 47 = 132$.
:::

## Oyun: Zar atın, onluk yapın

Her oyuncu için onluk taban blokları (ya da çubuklar ve lastikler), iki zar ve bir basamak tablosu gerekir. Sırayla oynayın. İki zarı da atın, noktaları toplayın ve o kadar küçük küp alın. Küpleri tablonuzun birler sütununa koyun. On ya da daha fazla küçük küpünüz olunca bir onluk yapmanız gerekir: on küçük küpü bir çubukla değiştirin ve çubuğu onlar sütununa koyun. Sonra sayınızı söyleyin.

@fig:carry-game içinde Canan'ın sayısı 38. Zarlarda 5 ve 4 geliyor, bu yüzden 9 küçük küp alıyor. Şimdi 3 onluğu ve 17 birliği var. On küçük küpü bir çubukla değiştiriyor ve “47” diyor. On çubuğa ilk ulaşan oyuncu onları bir plakayla değiştirir ve kazanır: bu oyuncu 100'e ulaşmıştır.

::: figure fig:carry-game {fig=s2-carry-game width=1}
Zar atın, onluk yapın. (a) Canan'ın sayısı 38. Zarlarda 5 ve 4 geliyor. (b) 9 küçük küp (beyaz) alıyor: 3 onluk ve 17 birlik. (c) Bir onluk yapıyor: on küçük küp bir çubuk oluyor. Şimdi sayısı 47.
:::

::: check chk:carry-new-place
1. $76 + 58$ işlemini yapın.
2. $498 + 2$ işlemini yapın. Kaç kez elde var?
3. $15 + 27 + 36$ işlemini yapın.
:::
