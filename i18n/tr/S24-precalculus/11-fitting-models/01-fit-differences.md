---
title: "Tablolar ve farkları"
source: content/S24-precalculus/11-fitting-models/01-fit-differences.md
source_hash: "793f20e5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Veriler çoğu zaman bir tablo olarak gelir: hızlar ve durma mesafeleri, zamanlar ve sıcaklıklar, yıllar ve nüfuslar. Bir fonksiyon seçmeden önce değerlerin satırdan satıra nasıl değiştiğine bakarız. S20'de bir dizinin farkları, formülünün doğrusal mı yoksa ikinci dereceden mi olduğunu bize söylemişti. Burada aynı test, bir veri tablosundan bir model okur.

## Eşit adımlı tablolar

Bir tablo, bir değişkenin $x_1, x_2, \dots, x_n$ değerlerini ve ölçülen $y_1, y_2, \dots, y_n$ değerlerini sıralar. Her $i$ için $x_{i+1} - x_i = h$ ise, yani adım hep aynı $h > 0$ ise tablonun *eşit adımlı* olduğunu söyleriz. O zaman $x_i = x_1 + (i - 1)h$ olur ve $y_1, y_2, \dots$ değerleri bir dizi oluşturur.

::: definition def:fit-differences (Bir tablonun farkları)
Bir tablo eşit adımlı olsun. Tablonun *birinci farkları* $y_{i+1} - y_i$ sayılarıdır, *ikinci farkları* ise birinci farkların farklarıdır. Aynı biçimde $k$. farklar, $(k-1)$. farkların farklarıdır.
:::

Bunlar, $y$ sütununa uygulanmış S20'deki [[difference-sequence|farklar]] ve [[second-differences|ikinci farklardır]]. $n$ satırlı bir tablonun $n - 1$ birinci farkı ve $n - 2$ ikinci farkı vardır.

## Sabit birinci farklar

::: proposition prop:fit-linear (Tablolardan doğrular)
Bir tablo eşit adımlı olsun ve adım $h$ olsun. $(x_i, y_i)$ noktaları, ancak ve ancak bütün birinci farklar aynı $d$ sayısı ise bir $y = mx + c$ doğrusu üzerinde bulunur. O zaman eğim $m = \frac{d}{h}$ olur.
:::

::: proof
Her $i$ için $y_i = mx_i + c$ ise her $i$ için $y_{i+1} - y_i = m(x_i + h) + c - (mx_i + c) = mh$ olur. Yani bütün birinci farklar $d = mh$ olur.

Tersine, bütün birinci farklar $d$ olsun. S20'deki @prop:npt-linear gereğince $y_i = y_1 + (i - 1)d$ olur. $i - 1 = \frac{x_i - x_1}{h}$ olduğundan şu eşitlik elde edilir:
$$ y_i = y_1 + \frac{d}{h}\,(x_i - x_1), $$
yani her nokta, $(x_1, y_1)$ noktasından geçen ve eğimi $\frac{d}{h}$ olan doğru üzerindedir.
:::

## Sabit ikinci farklar

::: theorem thm:fit-quadratic (Tablolardan paraboller)
Bir tablo eşit adımlı olsun ve adım $h$ olsun. Noktaları, ancak ve ancak bütün ikinci farklar aynı $s \ne 0$ sayısı ise $a \ne 0$ olmak üzere bir $y = ax^2 + bx + c$ ikinci dereceden fonksiyonunun grafiği üzerinde bulunur. O zaman $a = \frac{s}{2h^2}$ olur.
:::

::: proof
$y_i = ax_i^2 + bx_i + c$ olsun. O zaman şu eşitlik geçerlidir:
$$ y_{i+1} - y_i = a(x_i + h)^2 + b(x_i + h) - ax_i^2 - bx_i = 2ah\,x_i + ah^2 + bh. $$
Birinci farklar, $2ah\,x + ah^2 + bh$ doğrusal fonksiyonunun, adımları eşit ve $h$ olan $x_i$ noktalarındaki değerleridir. @prop:fit-linear gereğince bunların farkları sabittir ve $2ah \cdot h = 2ah^2$ olur. Yani bütün ikinci farklar $s = 2ah^2$ olur ve $s \ne 0$ olur.

Tersine, bütün ikinci farklar $s$ olsun. S20'deki @thm:npt-second gereğince öyle $q$ ve $r$ sayıları vardır ki her $i$ için $y_i = \frac{s}{2}i^2 + qi + r$ olur. $i = \frac{x_i - x_1}{h} + 1$ yazın. O zaman $y_i$, $x_i$ cinsinden ikinci dereceden bir ifade olur ve $x_i^2$'nin katsayısı $\frac{s}{2} \cdot \frac{1}{h^2} = \frac{s}{2h^2}$ olur.
:::

S20'deki ispat aynı zamanda bir yöntemdir. $a = \frac{s}{2h^2}$ değerini bulun, her $y_i$ değerinden $ax_i^2$ çıkarın ve geriye kalanlardan geçen doğruyu bulun.

::: example ex:fit-stopping (Durma mesafeleri)
Bir sürücü kursu, saatte $v$ kilometre hızla giden bir arabanın metre cinsinden $d$ durma mesafesini yayımlıyor.

| $v$ | 20 | 40 | 60 | 80 | 100 | 120 |
|---|---|---|---|---|---|---|
| $d$ | 8 | 20 | 36 | 56 | 80 | 108 |

Birinci farklar 12, 16, 20, 24 ve 28'dir, ikinci farkların hepsi 4'tür. Adım $h = 20$ olduğundan $a = \frac{4}{2 \cdot 400} = 0.005$ olur. Mesafelerden $0.005v^2$ çıkarınca $6, 12, 18, 24, 30, 36$ kalır. Bunlar $0.3v$ değerleridir. Yani model şudur:
$$ d = 0.3v + 0.005v^2. $$
İki terimin de bir anlamı vardır. Saatte $v$ km hızla giden bir araba bir saniyede $\frac{v}{3.6}$ metre yol alır. Bu yüzden $0.3v$ metre, sürücü tepki verirken geçen yaklaşık 1.1 saniyede alınan yoldur. $0.005v^2$ terimi ise fren mesafesidir. Hız iki katına çıkınca bu terim dört katına çıkar.
:::

@fig:fit-stopping tabloyu iki biçimde gösteriyor. Mesafeler bir parabol üzerindedir. Birinci farklar ise her adımın ortasına çizildiğinde bir doğru üzerinde yer alır.

::: figure fig:fit-stopping {fig=s24-fit-stopping width=0.9}
(a) @ex:fit-stopping içindeki durma mesafeleri, $d = 0.3v + 0.005v^2$ parabolü üzerinde. (b) Her adımın ortasına çizilen birinci farklar, 20'lik her adımda 4 yükselen bir doğru üzerindedir.
:::

## Daha yüksek farklar

Aynı fikir her polinom için işler. Üçüncü dereceden bir polinomun üçüncü farkları sabittir. Genel olarak $k$. dereceden bir polinomun $k$. farkları sabittir.

::: proposition prop:fit-degree (Bir polinomun farkları)
$p(x) = ax^k + \dots$, baş katsayısı $a$ olan, $k \ge 1$ dereceli bir polinom olsun. Bir tablo eşit adımlı olsun, adım $h$ olsun ve $y_i = p(x_i)$ olsun. O zaman tablonun bütün $k$. farkları $k!\,a\,h^k$ olur.
:::

::: proof
$k$ üzerinde [[mathematical-induction|tümevarım]] kullanırız. $k = 1$ için @prop:fit-linear, farkların $ah$ olduğunu verir. $k \ge 2$ olsun. [[binomial-theorem-school|Binom teoremi]] gereğince $(x + h)^k = x^k + kh\,x^{k-1} + \dots$ olur. Burada noktalar, $x$'in daha küçük kuvvetlerini gösterir. Böylece $q(x) = p(x + h) - p(x)$, baş katsayısı $kah$ olan $k - 1$ dereceli bir polinom olur. Tablonun birinci farkları $q(x_i)$ değerleridir. Tümevarım hipotezine göre bunların $(k-1)$. farkları $(k - 1)!\,(kah)\,h^{k-1} = k!\,a\,h^k$ olur. Bunlar tablonun $k$. farklarıdır.
:::

$k = 2$ için önerme, @thm:fit-quadratic teoremindeki gibi $2ah^2$ verir.

## Farklar sabitlenmediğinde

Bazı tablolar hiçbir zaman sabit fark vermez. Yıllık $\%10$ faizle 1000 liralık birikim 1000, 1100, 1210, 1331 değerlerini ve 100, 110, 121 farklarını, sonra da 10, 11 farklarını verir. Her satır, üstündeki satırın onda biridir, bu yüzden hiçbir satır sabit olmaz. Bunun yerine ne yapılacağını @sec:fit-ratios gösterir.

::: pitfall pit:fit-equal-steps (Farklar eşit adım ister)
$x = 0, 1, 2, 4, 8$ ve $y = 1, 3, 5, 9, 17$ olan tablonun birinci farkları $2, 2, 4, 8$'dir. Bunlar sabit değildir, ama her nokta $y = 2x + 1$ doğrusu üzerindedir. $x$'in adımları $1, 1, 2, 4$'tür. Adımlar farklı olduğunda bunun yerine $\frac{y_{i+1} - y_i}{x_{i+1} - x_i}$ eğimlerini karşılaştırın. Burada hepsi 2'dir.
:::

::: pitfall pit:fit-noise (Ölçülen farklar dalgalanır)
Ölçülen değerler küçük hatalar taşır. Her değer en fazla $e$ kadar yanlışsa bir birinci fark en fazla $2e$, bir ikinci fark en fazla $4e$ kadar yanlış olur. Hataların büyüklüğü içinde, hemen hemen sabit olan farkları arayın.
:::

::: check chk:fit-differences
1. Tabloda $x = 0, 1, 2, 3, 4$ ve $y = 5, 8, 11, 14, 17$ var. Bir model bulun.
2. Tabloda $x = 0, 2, 4, 6, 8$ ve $y = 1, 9, 33, 73, 129$ var. Bir model bulun.
3. $y = x^3$ için $x = 0, 2, 4, 6, 8$ noktalarında üçüncü farklar kaçtır?
4. $1, 2, 4, 8, 16, \dots$ dizisinin farkları, kaç kez alırsak alalım neden hiçbir zaman sabit olmaz?
:::
