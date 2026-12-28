---
title: "Geometrik bir dizinin toplamı"
source: content/S20-sequences-and-series/05-geometric-sums/01-gsm-formula.md
source_hash: "e1a4e4a8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Geometrik bir dizinin bilinen eski bir toplamı, Rhind papirüsündeki 79 numaralı problemdir. Mısırlı yazman Ahmose, problemlerle dolu bu tomarı MÖ 1650 dolaylarında daha eski yazılardan kopyalamıştır [@chace1927, s. 1]. 79 numaralı problem, beş sözcüğü beş sayıyla birlikte tek bir sütunda sıralar: ev 7, kedi 49, fare 343, kavılca 2401, hekat 16 807. Sonra bunları toplar ve toplam 19 607 olur [@chace1927, s. 112]. @fig:gsm-rhind, sözcüklerin bir okunuşunu gösteriyor.

::: figure fig:gsm-rhind {fig=s20-gsm-rhind width=0.95}
79 numaralı problemin bir okunuşu. 7 ev var, her evde 7 kedi var, her kedi 7 fare yer, her fare 7 kavılca başağı yerdi ve her başak 7 ölçek (hekat) tahıl verir. Resim bir evi, bir kediyi ve bir fareyi izler. Her düzeydeki sayı, bir önceki düzeydekinin 7 katıdır.
:::

Listedeki her sayı kendisinden önceki sayının 7 katıdır. Bu yüzden liste, ilk terimi 7 ve [[common-ratio|ortak oranı]] 7 olan bir [[geometric-sequence|geometrik dizidir]]. Chace sözcükleri bu okunuşla açıklar, ama yazman evleri, kedileri ve tahılı birlikte toplar. Onun derdi sayılardır. Bu kısımda böyle bir toplam için kısa bir formül buluyoruz.

## Formül

::: definition def:gsm-geometric-series (Geometrik seri)
Bir geometrik dizinin ilk $n$ teriminin toplamına **geometrik seri** denir:
$$ S_n = a + ar + ar^2 + \dots + ar^{n-1}. $$
İlk terim $a$, oran $r$, son terim $ar^{n-1}$'dir. Son terimin üssü $n - 1$'dir, yani terim sayısından bir eksiktir. Okul kitapları bu toplama geometrik dizinin ilk $n$ teriminin toplamı der.
:::

S18'de $m \ne 1$ için $1 + m + m^2 + \dots + m^{n-1} = \frac{m^n - 1}{m - 1}$ toplamını ispatlamıştınız (@prop:cmpd-sum). Geometrik seri, böyle bir toplamın $a$ katıdır.

::: theorem thm:gsm-sum (Bir geometrik serinin toplamı)
$a$ ile $r$ birer sayı, $n \ge 1$ bir doğal sayı olsun. $r \ne 1$ ise şu eşitlik geçerlidir:
$$ a + ar + \dots + ar^{n-1} = a \cdot \frac{r^n - 1}{r - 1} = a \cdot \frac{1 - r^n}{1 - r}. $$
$r = 1$ ise toplam $na$'dır.
:::

::: proof
Her terimden $a$'yı dışarı alın: $S_n = a\left(1 + r + \dots + r^{n-1}\right)$. $r \ne 1$ için, $m = r$ ile @prop:cmpd-sum birinci biçimi verir. İkinci biçim için kesrin payını ve paydasını $-1$ ile çarpın. $r = 1$ için $n$ terimin hepsi $a$'ya eşittir, bu yüzden toplam $na$'dır.
:::

S18'deki ispat, toplamı oranla çarpar ve çıkarır. @fig:gsm-shift bunun neden işe yaradığını gösteriyor. $rS_n$ toplamının terimleri, $S_n$ toplamının terimlerinin bir yer sağa kaydırılmış hâlidir. $rS_n$ toplamının son terimi ile $S_n$ toplamının ilk terimi dışında bütün terimler birbirini götürür, bu yüzden $rS_n - S_n = ar^n - a$ olur.

::: figure fig:gsm-shift {fig=s20-gsm-shift width=0.95}
Üst satırda $S_5 = 3 + 6 + 12 + 24 + 48$ toplamı, alt satırda $2S_5$. $2S_5$'in her terimi $S_5$'in bir sonraki terimidir, bu yüzden satırların dört terimi ortaktır. Çıkardığımızda yalnızca $96$ ile $3$ kalır ve $2S_5 - S_5 = 96 - 3 = 93$ olur.
:::

Sözle söylersek: toplam, ilk terim çarpı “oranın terim sayısı kadar kuvveti eksi 1”, bölü “oran eksi 1”dir. $r > 1$ iken $r^n - 1$ içeren biçimi, $0 < r < 1$ iken $1 - r^n$ içeren biçimi kullanın. O zaman hem pay hem payda pozitif olur.

::: example ex:gsm-rhind (Yazmanın sayıları)
79 numaralı problem için $a = 7$, $r = 7$ ve $n = 5$'tir. Toplam $7 \cdot \frac{7^5 - 1}{6} = 7 \cdot \frac{16\,806}{6} = 7 \cdot 2801 = 19\,607$ olur.

Papirüs toplamı $2801 \cdot 7$ olarak da bulur [@chace1927, s. 112]. 2801 çarpanı, $1 + 7 + 49 + 343 + 2401$ toplamıdır ve bu toplamın yedi katı problemdeki seridir. Yazmanın 2801'i nasıl bulduğunu bilmiyoruz.
:::

## Önce terimleri sayın

Formül, terim sayısı $n$'yi ister. Son terim $ar^{n-1}$ size $n$'yi söyler: içindeki $r$ kuvvetini bulun ve 1 ekleyin.

::: example ex:gsm-count ($3 + 6 + 12 + \dots + 1536$ toplamı)
Oran 2'dir ve $\frac{1536}{3} = 512 = 2^9$'dur. Yani son terim $3 \cdot 2^9$'dur ve $9 + 1 = 10$ terim vardır. Toplam şudur:
$$ 3 \cdot \frac{2^{10} - 1}{2 - 1} = 3 \cdot 1023 = 3069. $$
:::

::: pitfall pit:gsm-count (Kuvvet, terim sayısı değildir)
Tom, $1536 = 3 \cdot 2^9$ eşitliğini görür ve formülde $n = 9$ alır. $3(2^9 - 1) = 1533$ bulur ve son terim 1536'yı dışarıda bırakır. İlk terim $3 \cdot 2^0$'dır, bu yüzden kuvvetler 0'dan 9'a kadar gider ve bunlardan 10 tane vardır. Kuralı kısa bir toplamda deneyin: $3 + 6 = 9$ toplamının son terimi $3 \cdot 2^1$'dir, iki terimi vardır ve $3(2^2 - 1) = 9$ olur.
:::

## Toplamlar nasıl büyür

Bir geometrik dizinin $S_1, S_2, S_3, \dots$ toplamları yeni bir dizi oluşturur. @fig:gsm-sums iki durumu karşılaştırıyor. $r = 2$ için $1, 3, 7, 15, \dots$ toplamlarının her biri bir öncekinin iki katından 1 fazladır ve toplamlar sınırsız büyür. $r = \frac12$ için $1, 1.5, 1.75, 1.875, \dots$ toplamları da büyür, ama 2'nin altında kalır. Formül nedenini gösterir: $S_n = 2\left(1 - \frac{1}{2^n}\right)$ ve parantez 1'den küçüktür. Bölüm 11, böyle bir dizinin bütün terimlerini toplarsak ne olacağını sorar.

::: figure fig:gsm-sums {fig=s20-gsm-sums width=0.9}
$n = 1$ ile 6 arasında $S_n$ toplamları. (a) Oranı 2 olan $1, 2, 4, \dots$ dizisi: $2^n - 1$ toplamları gitgide daha hızlı büyür. (b) Oranı $\frac12$ olan $1, \frac12, \frac14, \dots$ dizisi: $2 - \frac{1}{2^{n-1}}$ toplamları 2'deki kesikli çizgiye doğru yavaşça tırmanır ve onun altında kalır.
:::

Aritmetik bir dizide toplamlar ikinci dereceden bir kurala uyar (@prop:gau-quadratic). Geometrik bir dizide ise bir kuvvet içeren bir kurala uyarlar.

::: proposition prop:gsm-sums-rule (Bir geometrik dizinin toplamları)
$r \ne 0$ ve $r \ne 1$ olsun.

1. İlk terimi $a$ ve oranı $r$ olan geometrik dizinin toplamları, $c = \frac{a}{r - 1}$ olmak üzere $S_n = c\left(r^n - 1\right)$'dir.
2. Tersine, $c \ne 0$ olsun. Bir dizinin toplamları her $n \ge 1$ için $S_n = c\left(r^n - 1\right)$ ise dizi geometriktir; ilk terimi $c(r - 1)$, oranı $r$'dir.
:::

::: proof
Birinci madde @thm:gsm-sum teoremidir. İkinci madde için ilk terim $a_1 = S_1 = c(r - 1)$'dir. $n \ge 2$ için her terimi, Bölüm 3'teki gibi iki toplamdan elde ederiz:
$$ a_n = S_n - S_{n-1} = c\left(r^n - r^{n-1}\right) = c(r - 1)r^{n-1}. $$
Bu, $n = 1$ için de geçerlidir. Yani $a_1 = c(r - 1) \ne 0$ olmak üzere $a_n = a_1 r^{n-1}$ olur ve dizi, oranı $r$ olan bir geometrik dizidir.
:::

Örneğin $S_n = 5\left(3^n - 1\right)$ ise $a_1 = 10$ ve $r = 3$ olur, dizi de $10, 30, 90, \dots$ dizisidir. Kontrol edin: $S_2 = 5 \cdot 8 = 40 = 10 + 30$.

::: check chk:gsm-formula
1. $2 + 10 + 50 + \dots + 2 \cdot 5^7$ toplamını bulun. Kaç terim var?
2. Bir geometrik seride $a = 4$, $r = 3$ ve $S_n = 4372$'dir. $n$'yi bulun.
3. Bir dizinin toplamları $S_n = 2^{n+1} - 2$'dir. $a_1$'i ve oranı bulun.
:::
