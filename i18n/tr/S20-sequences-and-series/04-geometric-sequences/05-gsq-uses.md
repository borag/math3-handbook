---
title: "Kâğıt, müzik ve para"
source: content/S20-sequences-and-series/04-geometric-sequences/05-gsq-uses.md
source_hash: "fb64e9ea"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Geometrik diziler, her adımın aynı sayıyla çarpıldığı her yerde karşımıza çıkar. İşte üç örnek.

## Kâğıt boyutları

Bir A4 kâğıdı uzun kenarının ortasından ikiye katlarsanız A5 elde edersiniz. Onu da ikiye katlarsanız A6 elde edersiniz. A serisinin bütün kâğıtları aynı biçimdedir ve buna izin veren yalnızca tek bir dikdörtgen biçimi vardır.

::: proposition prop:gsq-paper (Aynı biçimli yarım kâğıt)
Bir dikdörtgenin kısa kenarı $w$, uzun kenarı $l$ olsun. Onu, uzun kenarının ortasından geçen ve kısa kenara paralel olan doğru boyunca iki eş parçaya kesin. İki yarım, ancak ve ancak $\frac{l}{w} = \sqrt2$ olduğunda bütün dikdörtgenle aynı biçime sahiptir.
:::

::: proof
Her yarının kenarları $w$ ve $\frac{l}{2}$'dir. $\frac{l}{2} > w$ ise yarının uzun kenarı $\frac{l}{2}$'dir ve oranı $\frac{l/2}{w} = \frac{l}{2w}$, $\frac{l}{w}$'den küçüktür. Yani biçimler farklıdır. Aksi hâlde yarının uzun kenarı $w$'dir ve biçimler ancak $\frac{w}{l/2} = \frac{l}{w}$ olduğunda, yani $l^2 = 2w^2$ olduğunda aynıdır. Bu, $\frac{l}{w} = \sqrt2$ demektir. Bu durumda varsaydığımız gibi $\frac{l}{2} = \frac{w}{\sqrt2} < w$ olur.
:::

A serisinde A0 kâğıdının alanı $1 \text{ m}^2$'dir ve kenarlarının oranı $\sqrt2$'dir [@kuhn2025]. Sonraki her boyut, @fig:gsq-paper içindeki resimde görüldüğü gibi, kendinden öncekinin yarısıdır.

::: figure fig:gsq-paper {fig=s20-gsq-paper width=0.5}
A1, A2, A3, A4, A5 ve A6'ya kesilmiş bir A0 kâğıdı. Her kesim kâğıdın uzun kenarını ortalar ve her parça A0 ile aynı biçime sahiptir.
:::

::: example ex:gsq-paper (A4'ün kenarları)
A0 ve A4'ün kenarlarını hesaplayın.

A0 için $w \cdot l = 1$ ve $l = \sqrt2 \, w$ olduğundan $\sqrt2 \, w^2 = 1$ olur. Buradan $w = 2^{-1/4} \approx 0.841$ m ve $l = 2^{1/4} \approx 1.189$ m bulunur. Her boyutun uzun kenarı, kendinden önceki boyutun kısa kenarıdır. Bu yüzden A0, A1, A2, $\dots$ boyutlarının kısa kenarları oranı $\frac{1}{\sqrt2}$ olan bir geometrik dizi oluşturur. Dört adım aşağıda, A4'ün kısa kenarı $2^{-1/4} \cdot \left(\frac{1}{\sqrt2}\right)^4 = 2^{-9/4} \approx 0.2102$ m, uzun kenarı $2^{-7/4} \approx 0.2973$ m'dir. Tam milimetre olarak A0, 841 mm $\times$ 1189 mm, A4 ise 210 mm $\times$ 297 mm'dir. Bunlar standardın boyutlarıdır [@kuhn2025].
:::

## Eşit adımlı bir gam

Bir notadan bir oktav yüksek olan notanın frekansı, onun frekansının iki katıdır. Eşit adımlı bir gam oktavı 12 adıma, yani yarım seslere böler ve her adım frekansı aynı $r$ çarpanıyla çarpar. On iki adım frekansı iki katına çıkarır, bu yüzden $r^{12} = 2$ olur ve şu eşitlik geçerlidir:
$$ r = 2^{1/12} \approx 1.0595. $$
Bir $f$ notasından oktavı $2f$'ye kadar olan 13 frekans bir geometrik dizi oluşturur: @prop:gsq-insert dilinde aradaki notalar, $f$ ile $2f$'nin 11 geometrik ortalamasıdır.

::: example ex:gsq-scale (On üç nota)
Bir telin 220 Hz'de ses verdiğini varsayın. Bu telden oktavına kadar olan 13 notanın frekanslarını bulun ve 8. notayı $\frac32 \cdot 220$ ile karşılaştırın.

$k$ adım yukarıdaki notanın frekansı $k = 0, 1, \dots, 12$ için $220 \cdot 2^{k/12}$ Hz'dir: 220, 233.1, 246.9 ve böyle devam ederek 440'a kadar. 7 adım yukarıdaki 8. notanın frekansı $220 \cdot 2^{7/12} \approx 329.6$ Hz'dir. $\frac32$ oranı 330 Hz verirdi. İkisi yakındır ama eşit değildir, çünkü $2^{7/12}$ bir rasyonel sayı değildir: $2^{7/12} = \frac{p}{q}$ olsaydı $2^7 q^{12} = p^{12}$ olurdu ve bu yanlıştır. $p^{12}$ içindeki 2 çarpanlarının sayısı 12'nin katıdır, ama $2^7 q^{12}$ içinde 12'nin bir katından 7 fazladır.
:::

@fig:gsq-scale 13 frekansı gösteriyor. Aralıklar büyür, çünkü her biri daha büyük bir sayının sabit bir yüzdesidir.

::: figure fig:gsq-scale {fig=s20-gsq-scale width=0.85}
$k = 0$ ile 12 arasında $220 \cdot 2^{k/12}$ biçimindeki 13 frekans, 200 Hz ile 450 Hz arasındaki bir doğru üzerinde noktalar olarak. Aralıklar 13.1 Hz'den 24.7 Hz'e büyür. 330 Hz'deki işaret $\frac32 \cdot 220$'dir ve $k = 7$ noktasının biraz sağındadır.
:::

## Birikim: basit ve bileşik faiz

Canan ile Minh'in her biri bir birikim hesabına yıllık $\%5$ faizle 1000 lira yatırır. Canan [[simple-interest|basit faiz]] alır: her yıl ilk 1000 liranın $\%5$'i, yani 50 lira eklenir. Minh [[compound-interest|bileşik faiz]] alır: her yıl hesaptaki paranın $\%5$'i eklenir, yani para 1.05 ile çarpılır.

$n$ yıl sonra Canan'ın parası $C_n = 1000 + 50n$, Minh'in parası $M_n = 1000 \cdot 1.05^n$ olur. Canan'ın tutarları ortak farkı 50 olan bir aritmetik dizi, Minh'in tutarları oranı 1.05 olan bir geometrik dizi oluşturur. Tablo ve @fig:gsq-interest bunları karşılaştırıyor.

| yıl | 0 | 10 | 20 | 30 |
|---|---|---|---|---|
| Canan | 1000 | 1500 | 2000 | 2500 |
| Minh | 1000 | 1628.89 | 2653.30 | 4321.94 |

::: figure fig:gsq-interest {fig=s20-gsq-interest width=0.62}
Canan'ın (içi boş noktalar, basit faiz) ve Minh'in (içi dolu noktalar, bileşik faiz) 30 yıl boyunca her 5 yıldaki tutarları. Canan'ın noktaları bir doğru üzerindedir. Minh'in noktaları yukarı doğru kıvrılır ve uzaklaşır.
:::

Bir yıl sonra ikisinde de 1050 lira vardır. Ondan sonra Minh hep öndedir: @prop:dbl-bernoulli önermesine göre $1.05^n \ge 1 + 0.05n$ olur ve eşitlik yalnızca $n = 0$ ve $n = 1$ için sağlanır; yani $n \ge 2$ için $M_n > C_n$'dir. Fark büyür: 30 yıl sonra Minh'in parası Canan'ınkinden 1821.94 lira fazladır. Bu, @sec:gsq-ratio-sign kısmındaki adımlar ile çarpanlar arasındaki yarışın gerçek parayla yapılmış hâlidir.

::: example ex:gsq-double (Para ne zaman iki katına çıkar?)
Minh'in parayı iki katına çıkarması kaç yıl sürer? Canan'ın ise?

Minh için $1.05^n \ge 2$ gerekir, yani $n \ge \frac{\log 2}{\log 1.05} \approx 14.2$. Demek ki Minh'in parası 15 yıl sonra 2000 liradan fazla olur. Canan için $1000 + 50n \ge 2000$ gerekir, yani $n \ge 20$.
:::

::: check chk:gsq-uses
1. Bir A3 kâğıdının alanı kaçtır? Kenarları tam milimetre olarak kaçtır?
2. Eşit adımlı gamda frekansı yaklaşık $1.26$ katı olan nota kaç yarım ses yukarıdadır? $2^{1/3} \approx 1.26$ değerini kullanın.
3. Bir kasabada 50 000 kişi var ve sayı her yıl $\%2$ artıyor. $n$ yıl sonraki sayıyı yazın. Bu bir aritmetik dizi midir, geometrik dizi midir?
4. Canan ile Minh örneğinde 40 yıl sonra her birinin ne kadar parası olur?
:::
