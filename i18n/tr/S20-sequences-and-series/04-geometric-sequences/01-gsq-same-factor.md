---
title: "Aynı çarpanlı diziler"
source: content/S20-sequences-and-series/04-geometric-sequences/01-gsq-same-factor.md
source_hash: "ec78802d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şu dört diziye ve ardışık terimlerin oranlarına, yani her terimin kendinden önceki terime bölümüne bakın.

| dizi | oranlar |
|---|---|
| $3, 6, 12, 24, 48, \dots$ | $2, 2, 2, 2, \dots$ |
| $81, 27, 9, 3, 1, \dots$ | $\frac13, \frac13, \frac13, \frac13, \dots$ |
| $5, -10, 20, -40, \dots$ | $-2, -2, -2, \dots$ |
| $1, 2, 3, 4, 5, \dots$ | $2, \frac32, \frac43, \frac54, \dots$ |

İlk üç dizide her terim, kendinden önceki terimin sabit bir sayıyla çarpımıdır: 2 ile, $\frac13$ ile, $-2$ ile çarpım. Son satırda sabit bir çarpan yok, sabit bir adım var. @fig:gsq-factors ilk iki satırı gösteriyor.

::: figure fig:gsq-factors {fig=s20-gsq-factors width=0.85}
Sabit çarpanlı iki dizi. (a) $3, 6, 12, 24, 48$: her ok 2 ile çarpar. (b) $81, 27, 9, 3, 1$: her ok $\frac13$ ile çarpar. Çubuklar her terimin mutlak değerini gösterir.
:::

## Tanım

::: definition def:gsq-sequence (Geometrik dizi)
$a_1 \ne 0$ ise ve her $n \ge 1$ için şu eşitliği sağlayan bir $r \ne 0$ sayısı varsa, $a_1, a_2, a_3, \dots$ dizisine **geometrik dizi** denir:
$$ a_{n+1} = r \cdot a_n \quad \text{koşul: } n \ge 1. $$
$r$ sayısı dizinin **ortak oran**ıdır; buna ortak çarpan da denir.
:::

Hiçbir terim 0 olmasın diye $a_1 \ne 0$ ve $r \ne 0$ koşullarını koyarız. Böylece her terime bölebiliriz ve her $n$ için $r = \frac{a_{n+1}}{a_n}$ olur.

Bir geometrik dizi, ilk terimi $a_1$ ve ortak oranı $r$ ile belirlenir. S18 pozitif bir oranı [[growth-factor|büyüme çarpanı]] olarak adlandırmıştı. Burada oran negatif de olabilir ve o zaman terimlerin işaretleri her adımda değişir.

Bölüm 2, aritmetik dizileri farklarla inceledi. Geometrik diziler için ölçüt ise bölümleri kullanır.

::: proposition prop:gsq-ratio-test (Oran ölçütü)
0 olmayan sayılardan oluşan bir dizi, ancak ve ancak her $n \ge 1$ için $\frac{a_{n+1}}{a_n}$ bölümü aynı sayı ise geometriktir. Bu sayı ortak orandır.
:::

::: proof
Dizi $r$ oranlı geometrik ise $a_{n+1} = r a_n$ olur ve $a_n \ne 0$ olduğundan bölme her $n$ için $\frac{a_{n+1}}{a_n} = r$ verir. Tersine, her $n$ için $\frac{a_{n+1}}{a_n} = r$ ise her $n$ için $a_{n+1} = r a_n$ olur. Burada varsayıma göre $a_1 \ne 0$'dır ve $a_2 \ne 0$ olduğundan $r = \frac{a_2}{a_1} \ne 0$'dır.
:::

Bölüm 2'deki gibi, birkaç terime bakmak yalnızca bir dizinin geometrik olmadığını gösterebilir. Geometrik olduğunu göstermek için $\frac{a_{n+1}}{a_n}$ bölümünü $n$ harfiyle hesaplarız.

::: example ex:gsq-tests (Üç dizi)
Bu dizilerden hangileri geometriktir?

(a) $a_n = 5 \cdot 3^n$. (b) $a_n = (-1)^n \cdot 4$. (c) $a_n = n \cdot 2^n$.

(a) $\frac{a_{n+1}}{a_n} = \frac{5 \cdot 3^{n+1}}{5 \cdot 3^n} = 3$. Dizi $r = 3$ ve $a_1 = 15$ ile geometriktir.

(b) $\frac{a_{n+1}}{a_n} = \frac{(-1)^{n+1} \cdot 4}{(-1)^n \cdot 4} = -1$. $-4, 4, -4, 4, \dots$ dizisi $r = -1$ ile geometriktir.

(c) $\frac{a_{n+1}}{a_n} = \frac{(n + 1) 2^{n+1}}{n \cdot 2^n} = \frac{2(n + 1)}{n}$. Bu, $n$'ye bağlıdır: $n = 1$ için 4, $n = 2$ için 3 olur. Demek ki $2, 8, 24, 64, \dots$ dizisi geometrik değildir.
:::

::: pitfall pit:gsq-ratio-order (Kendinden önceki terime bölün)
Ortak oran $\frac{a_{n+1}}{a_n}$ bölümüdür, yani sonraki terimin öncekine oranıdır. $81, 27, 9, \dots$ dizisi için oran $\frac{27}{81} = \frac13$'tür, 3 değil. Ters yönde bölerseniz sonraki kısmın formülü $81, 243, 729, \dots$ dizisini verir. Bu dizi küçülmez, büyür.
:::

## Karelerin içinde kareler

@fig:gsq-nested kenarı 1 olan bir kareyi gösteriyor. Kenarlarının orta noktalarını birleştirerek daha küçük bir kare elde edin, sonra aynısını yeni karenin içinde yapın ve böyle sürdürün.

::: figure fig:gsq-nested {fig=s20-gsq-nested width=0.42}
Karelerin içinde kareler. Her kare, kendinden önceki karenin kenarlarının orta noktalarını birleştirir. Alanlar $1, \frac12, \frac14, \frac18, \frac1{16}$'dır.
:::

::: example ex:gsq-nested (Karelerin alanları)
Karelerin alanlarının geometrik bir dizi oluşturduğunu gösterin.

Kenarı $s$ olan bir karede yeni kenar, dik kenarları $\frac{s}{2}$ ve $\frac{s}{2}$ olan bir dik üçgenin hipotenüsüdür. Uzunluğu $\sqrt{\frac{s^2}{4} + \frac{s^2}{4}} = \frac{s}{\sqrt2}$ olur. Böylece kenarlar oranı $\frac{1}{\sqrt2}$ olan geometrik bir dizi oluşturur. $1, \frac12, \frac14, \dots$ alanları ise oranı $\left(\frac{1}{\sqrt2}\right)^2 = \frac12$ olan bir dizi oluşturur.
:::

## Eski dizilerden yeni diziler

Bölüm 2, aritmetik dizilerin toplamlarının aritmetik olduğunu göstermişti. Geometrik dizilerde toplamların yerini çarpımlar alır.

::: proposition prop:gsq-combine (Çarpımlar, bölümler ve katlar)
$a_n$, oranı $r$ olan bir geometrik dizi, $b_n$ de oranı $s$ olan bir geometrik dizi olsun. $c \ne 0$ bir sayı olsun. O zaman $a_n b_n$ oranı $rs$ olan geometrik bir dizidir, $\frac{a_n}{b_n}$ oranı $\frac{r}{s}$ olan geometrik bir dizidir ve $c \, a_n$ oranı $r$ olan geometrik bir dizidir.
:::

::: proof
$a_n$ ve $b_n$ dizilerinin hiçbir terimi 0 değildir, bu yüzden yeni dizilerin hiçbir terimi de 0 değildir. Her $n$ için
$$ \frac{a_{n+1} b_{n+1}}{a_n b_n} = \frac{a_{n+1}}{a_n} \cdot \frac{b_{n+1}}{b_n} = rs, \qquad \frac{a_{n+1} / b_{n+1}}{a_n / b_n} = \frac{a_{n+1}}{a_n} \cdot \frac{b_n}{b_{n+1}} = \frac{r}{s}, $$
ve $\frac{c \, a_{n+1}}{c \, a_n} = r$ olur. @prop:gsq-ratio-test gereğince bu üç dizi geometriktir.
:::

İki geometrik dizinin toplamı çoğunlukla geometrik değildir. $1, 2, 4, 8, \dots$ ve $1, 3, 9, 27, \dots$ dizileri toplanınca $2, 5, 13, 35, \dots$ olur. Oranlar $\frac52$ ve $\frac{13}{5}$'tir ve birbirinden farklıdır.

$7, 7, 7, \dots$ sabit dizisi, farkı 0 olan aritmetik bir dizidir ve oranı 1 olan geometrik bir dizidir. 0'dan farklı sabit dizilerden başka örnek yoktur.

::: proposition prop:gsq-both (Aritmetik ve geometrik)
Hem aritmetik hem geometrik olan bir dizi sabittir.
:::

::: proof
Dizinin ortak farkı $d$, ortak oranı $r$ olsun. İlk üç terimi $a$, $a + d$, $a + 2d$ ve aynı zamanda $a$, $ar$, $ar^2$'dir. Bu yüzden $a + d = ar$ ve $a + 2d = ar^2$ olur. O zaman $(a + d)^2 = a^2 r^2 = a \cdot ar^2 = a(a + 2d)$ olur. Açın: $a^2 + 2ad + d^2 = a^2 + 2ad$, buradan $d^2 = 0$ ve $d = 0$ bulunur. Ortak farkı 0 olan bir dizi sabittir.
:::

::: check chk:gsq-same-factor
1. Bunlardan hangileri geometriktir? Varsa $r$ değerini verin. (a) $a_n = 2 \cdot 5^{n-1}$ ile $2, 10, 50, 250, \dots$; (b) $a_n = n^2$ ile $1, 4, 9, 16, \dots$; (c) $a_n = \frac{3}{(-4)^n}$.
2. $a_1 = 48$ ve $r = -\frac12$ olan geometrik dizinin ilk beş terimini yazın.
3. Bir dizi $2, 4, 8$ ile başlıyor. Sonraki terimi mutlaka 16 mı olmalı? Bu üç terimle başlayan başka bir kural verin.
4. @prop:gsq-combine önermesini kullanın: $a_n$ oranı 3 olan geometrik bir dizi ise $a_n^2$ dizisinin oranı nedir? $\frac{1}{a_n}$ dizisinin oranı nedir?
:::
