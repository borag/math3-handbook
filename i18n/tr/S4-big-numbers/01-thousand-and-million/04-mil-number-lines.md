---
title: Sayı doğrusunda büyük sayılar
source: content/S4-big-numbers/01-thousand-and-million/04-mil-number-lines.md
source_hash: "232c946c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bloklar kaç tane olduğunu gösterir. Sayı doğrusu ise bir sayının nerede olduğunu ve hangi sayıların ona yakın olduğunu gösterir. Bu kısımda büyük sayıları sayı doğrularına yerleştirecek ve büyük adımlarla ileriye doğru sayacaksınız.

## Adımı seçme

S2'de 0'dan 1000'e kadar bir sayı doğrusu kullandınız. Daha büyük sayılar için çentikler arasındaki adımı daha büyük seçeriz. @fig:mil-lines içindeki resme bakın.

::: figure fig:mil-lines {fig=s4-mil-lines width=1}
Üç sayı doğrusu. Üstte: 0'dan $10\,000$'e kadar, her binde bir çentik ve her 500'de kısa bir çentik. 4000'de ve 7500'de birer nokta. Ortada: 3000'den 4000'e kadar, her yüzde bir çentik. 3600'de bir nokta. Altta: 0'dan $1\,000\,000$'a kadar, her yüz binde bir çentik. $500\,000$'de bir nokta.
:::

Üstteki doğru 0'dan $10\,000$'e kadar gider. 10 adım var, bu yüzden her adım 1000'dir. 7500'deki nokta 7000 ile 8000'in tam ortasında, kısa bir çentiktedir.

Ortadaki doğru, üstteki doğrunun yalnızca bir adımını gösterir: 3000'den 4000'e kadar. Bu kısım yine 10 adıma bölünmüştür, bu yüzden her adım artık 100'dür. Nokta 3000'den sonra 6 adım ileridedir, yani 3600'dedir.

Alttaki doğru 0'dan bir milyona 10 adımda gider. Her adım $100\,000$'dir. Nokta tam ortada, $500\,000$'dedir. Yarım milyon $500\,000$'dir.

Bir doğruyu okumak için iki çentikteki sayılara bakın ve aralarındaki adımları sayın. Sonra bir adımın büyüklüğünü bulun.

::: example ex:mil-read-line (Adımı bulma)
Bir sayı doğrusu 0'dan $50\,000$'e kadar gidiyor. 10 eşit adımı var. (a) Bir adım kaçtır? (b) 0'dan sonraki üçüncü çentik nerededir? (c) $25\,000$ nerededir?

*Cevap.* (a) $50\,000$ 10 eşit adımda: her adım 5000'dir, çünkü $10 \times 5000 = 50\,000$. (b) $3 \times 5000 = 15\,000$. (c) $25\,000$, 5000'lik 5 adımdır. Bu yüzden beşinci çentikte, doğrunun tam ortasındadır.
:::

## Biner biner ileriye doğru sayma

7400'den başlayın ve biner biner ileriye doğru sayın: 8400, 9400, $10\,400$. Her adım 1000'dir ve her sayı 400 ile biter. 1000 eklediğinizde yalnızca binler basamağındaki rakam 1 artar. 9 binlikten sonra 10 tane binlik yeni bir basamak oluşturur: 9400'ün 1000 fazlası $10\,400$'dür. Aynı biçimde $10\,000$ eklediğinizde yalnızca on binler basamağındaki rakam 1 artar: $34\,500$, $44\,500$, $54\,500$.

Geriye doğru saymak için her seferinde bir bin çıkarın: 6250, 5250, 4250, 3250.

::: pitfall pit:mil-wrong-digit (Doğru rakamı değiştirin)
Eren 9400'e 1000 ekliyor ve 9500 yazıyor. Yüzler basamağındaki rakamı değiştirdi, yani yalnızca 100 ekledi. 1000'deki 1'in basamağına bakın: binler basamağındadır. Bu yüzden binlikler 1 artar: 9 binlik ve 1 binlik 10 tane binliktir. Cevap $10\,400$'dür.
:::

## Oyun: Tam on bine varma

Oyuncu sayısı: 2. Bir zar, bir kurşun kalem ve 0'dan $10\,000$'e kadar bir sayı doğrusu gerekir. Doğruda her binde uzun bir çentik ve her yüzde kısa bir çentik olmalıdır. Her oyuncunun bir pulu vardır. @fig:mil-game içindeki resme bakın.

::: figure fig:mil-game {fig=s4-mil-game width=1}
0'dan $10\,000$'e kadar bir yol. Eren'in pulu 3500'de, Kim'in pulu 6200'de. Zar 4'ü gösteriyor.
:::

1. İki pul da 0'dan başlar.
2. Sıra size gelince zarı atın. Zardaki sayı kadar yüz ya da o kadar bin ilerlemeyi seçin. 4 atarsanız 400 ya da 4000 ilerlersiniz.
3. Nereden başladığınızı, adımı ve nereye vardığınızı söyleyin: “3500'ün 4000 fazlası 7500'dür.”
4. $10\,000$'i geçemezsiniz. İki hamle de onu geçiyorsa sıranız geçer.
5. Tam $10\,000$'e ilk varan oyuncu kazanır.

@fig:mil-game içindeki resimde Kim 6200'de ve 4 atıyor. 4000 ilerlerse $10\,200$'e varır, bu da yolun sonunu geçer. Bu yüzden 400 ilerler ve 6600'e varır.

Oyun hakkında konuşun. Sona yakınken yüzlerle ilerlemek ne zaman daha iyidir? Kim 9600'de. Hangi atışlarla hemen kazanır?

::: check chk:mil-lines
1. Bir sayı doğrusu 0'dan $100\,000$'e kadar 10 eşit adımda gidiyor. Bir adım kaçtır?
2. 8700'den başlayarak biner biner ileriye doğru sayın. Sonraki üç sayıyı yazın.
3. 4000 ile 5000'in tam ortasındaki sayı kaçtır?
:::
