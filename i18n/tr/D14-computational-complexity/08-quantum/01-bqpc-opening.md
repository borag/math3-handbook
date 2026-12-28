---
title: Birbirini götüren yollar
source: content/D14-computational-complexity/08-quantum/01-bqpc-opening.md
source_hash: "5ccc05b8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hilesiz para

Bir bitlik bir makine hilesiz bir para atar ve sonucu bitin üzerine yazar. $0$'dan, her biri $\frac12$ olasılıkla, $0$'a ya da $1$'e gider; $1$'den de öyle. İki adımdan sonra $0$'dan çıkan dört yol vardır. İkisi $0$'da, ikisi $1$'de biter. Bir yolun olasılığı, iki sayısının çarpımıdır ve $\frac14$'tür. Bir varışın olasılığı, ona giden yollar üzerindeki toplamdır. Demek ki, @fig:bqpc-paths içinde solda görüldüğü gibi, iki varışın da olasılığı $\frac12$'dir.

Olasılıklar hiçbir zaman negatif değildir. Bir varışa giden bir yolun olasılığı pozitifse, başka hiçbir yol onu yok edemez.

## Kuantum parası

Şimdi iki kuralı değiştiriyoruz.

1. Bir adımın bir *genliği* vardır; bu, negatif olabilen bir gerçek sayıdır. Bir yolun genliği genliklerinin çarpımı, bir varışınki de ona giden bütün yollar üzerindeki toplamdır.
2. Varışa bakarsak, onu genliğinin *karesi* olan bir olasılıkla görürüz.

Kuantum parasının genliği $0 \to 0$, $0 \to 1$ ve $1 \to 0$ adımları için $\frac{1}{\sqrt2}$, $1 \to 1$ adımı için ise $-\frac{1}{\sqrt2}$'dir. $0$'dan bir adım sonra iki varışın da genliği $\frac{1}{\sqrt2}$, dolayısıyla olasılığı $\frac12$'dir. $1$'den bir adım sonra genlikler $\frac{1}{\sqrt2}$ ve $-\frac{1}{\sqrt2}$'dir ve olasılıklar aynıdır. Her adımdan sonra bakarsak bu para hilesiz bir paradır.

::: example ex:bqpc-two-steps (Kuantum parasının iki adımı)
$0$ ile başlayın ve bakmadan iki adım atın. Dört yolun genlikleri şunlardır:
$$ 0 \to 0 \to 0 : \tfrac12 , \qquad 0 \to 1 \to 0 : \tfrac12 , \qquad 0 \to 0 \to 1 : \tfrac12 , \qquad 0 \to 1 \to 1 : -\tfrac12 . $$
$0$ varışının genliği $\frac12 + \frac12 = 1$'dir. $1$ varışınınki $\frac12 - \frac12 = 0$'dır. Demek ki $0$'ı $1$ olasılıkla görürüz. $1$'e giden iki yolun işaretleri zıttır ve bu yollar birbirini götürür.

Birinci adımdan sonra bakarsak $0$'ı ya da $1$'i $\frac12$ olasılıkla görürüz. O zaman ikinci adım bilinen bir bitten başlar ve her varışa yalnızca bir yol gider. Şimdi en sonda $1$'i $\frac12$ olasılıkla görürüz.
:::

Demek ki ortada bir bakış sonucu değiştirir. Birinci adımdan sonra bitin $0$ ya da $1$ olduğunu ve hangisi olduğunu bilmediğimizi söylemek yetmez. Toplama iki yol da katılır.

## Bölüm bununla ne yapar

Rastgele seçimler yapan bir makine, kabul eden yollarının sayısının bütün yolların sayısına bölümü olan olasılıkla kabul eder. Bir kuantum makinesi, işaretleri yanlış cevaplara giden yollar birbirini götürecek şekilde seçebilir. Bu, ancak yollar buluşuyorsa mümkündür: aynı kelimede bitmelidirler. Bu bölümün bütün algoritmaları böyle buluşmalar düzenler.

Kazanç ne kadar büyüktür? Toplamların üstel sayıda terimi vardır, ama polinom alanda bir makine onları toplayabilir.

::: check chk:bqpc-opening
1. $1$ ile başlayarak kuantum parasının iki adımını atın. İki varışın genlikleri nedir?
2. $0$ ile başlayarak kuantum parasının üç adımını atın. Kaç yol vardır ve her varışın olasılığı nedir?
3. Bir paranın genliği dört adımın hepsi için $\frac{1}{\sqrt2}$'dir. $0$'dan iki adım sonra genlikler nedir? Bu neden anlamlı bir para değildir?
:::
