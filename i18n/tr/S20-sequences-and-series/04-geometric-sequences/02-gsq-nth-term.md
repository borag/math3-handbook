---
title: "n. terim"
source: content/S20-sequences-and-series/04-geometric-sequences/02-gsq-nth-term.md
source_hash: "4f3a2715"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir geometrik dizinin birinci teriminden $n$. terimine gitmek için $n - 1$ adım atarız ve her adım $r$ ile çarpar. Bu, her terim için bir formül verir.

::: theorem thm:gsq-nth (Genel terim)
Birinci terimi $a_1$ ve ortak oranı $r$ olan geometrik dizinin genel terimi her $n \ge 1$ için şudur:
$$ a_n = a_1 r^{n-1} \quad \text{koşul: } n \ge 1. $$
Daha genel olarak, bütün $m, n \ge 1$ için $a_n = a_m r^{n-m}$ olur.
:::

::: proof
$n = 1$ için formül $a_1 = a_1 r^0$ der ve bu doğrudur. Formül bir $n$ için geçerliyse $a_{n+1} = r a_n = r \cdot a_1 r^{n-1} = a_1 r^n$ olur ve bu, $n + 1$ için formüldür. Demek ki formül her $n$ için geçerlidir. Bölüm 8 buna tümevarımla ispat der. İkinci formül için, üs kurallarına göre $a_m r^{n-m} = a_1 r^{m-1} r^{n-m} = a_1 r^{n-1} = a_n$ olur. Bu, $n < m$ olduğunda da geçerlidir.
:::

Bu formül, S18'deki $Q_n = a b^n$ kuralıdır (@prop:dbl-formula). Tek bir fark var: terimleri 1'den başlayarak sayarız, bu yüzden birinci terimin üssü 0'dır. @fig:gsq-steps çarpanların sayımını gösteriyor.

::: figure fig:gsq-steps {fig=s20-gsq-steps width=0.9}
$a_1$'den $a_5$'e 4 ok vardır ve her biri “$r$ ile çarpın” demektir. Yani $a_5 = a_1 r^4$ olur ve genel olarak $a_n = a_1 r^{n-1}$ olur.
:::

::: example ex:gsq-terms (Formülden terimler)
Her dizi için $a_8$ değerini bulun. (a) $5, 15, 45, \dots$ (b) $64, -32, 16, \dots$

(a) $a_1 = 5$ ve $r = 3$ olduğundan $a_8 = 5 \cdot 3^7 = 10\,935$ olur.

(b) $a_1 = 64$ ve $r = -\frac12$ olduğundan $a_8 = 64 \cdot \left(-\frac12\right)^7 = -\frac{64}{128} = -\frac12$ olur.
:::

## İki terimden bir dizi

Bir aritmetik diziyi iki terimi belirler. Geometrik dizide cevap, iki terimin konumları arasındaki farka bağlıdır.

::: proposition prop:gsq-two-terms (İki terim)
$m < n$ olsun ve $p \ne 0$, $q \ne 0$ birer sayı olsun. $a_m = p$ ve $a_n = q$ olan bir geometrik dizinin oranı $r$, $r^{n-m} = \frac{q}{p}$ eşitliğini sağlar. $n - m$ tek sayı ise böyle yalnızca bir dizi vardır. $n - m$ çift sayı ise $\frac{q}{p} > 0$ olduğunda $r$ ve $-r$ oranlı iki dizi vardır, $\frac{q}{p} < 0$ olduğunda hiç dizi yoktur.
:::

::: proof
@thm:gsq-nth gereğince $q = a_n = a_m r^{n-m} = p r^{n-m}$ olur, yani $r^{n-m} = \frac{q}{p}$ olur. Bu denklemi sağlayan her $r$ oranı bir dizi verir: birinci terimi $a_1 = \frac{p}{r^{m-1}}$ olur ve bu durumda $a_m = p$ ve $a_n = p r^{n-m} = q$ olur. $k = n - m$ üssü tek sayı ise $r \mapsto r^k$ fonksiyonu artandır ve her gerçek değeri bir kez alır, bu yüzden denklemin tek bir çözümü vardır. $k$ çift sayı ise $r^k \ge 0$ olur ve $r^k = (-r)^k$ olur. Bu yüzden $\frac{q}{p} < 0$ olduğunda çözüm yoktur, $\frac{q}{p} > 0$ olduğunda $\pm \sqrt[k]{q/p}$ biçiminde iki çözüm vardır.
:::

::: example ex:gsq-two-odd (Konum farkı tek)
Bir geometrik dizide $a_2 = 12$ ve $a_5 = -96$ olsun. $a_1$ ve $r$ değerlerini bulun.

Konum farkı $5 - 2 = 3$ olduğundan $r^3 = \frac{-96}{12} = -8$ ve $r = -2$ olur. O hâlde $a_1 = \frac{12}{-2} = -6$ olur. Dizi $-6, 12, -24, 48, -96, \dots$ biçimindedir.
:::

::: example ex:gsq-two-even (Konum farkı çift)
Bir geometrik dizide $a_3 = 18$ ve $a_7 = 1458$ olsun. Diziyi bulun.

Konum farkı 4 olduğundan $r^4 = \frac{1458}{18} = 81$ olur ve $r = 3$ ya da $r = -3$ olur. Her iki durumda da $a_1 = \frac{18}{r^2} = 2$ olur. İki dizi $2, 6, 18, 54, 162, \dots$ ve $2, -6, 18, -54, 162, \dots$ dizileridir. @fig:gsq-two-answers ikisini de gösteriyor.
:::

::: figure fig:gsq-two-answers {fig=s20-gsq-two-answers width=0.6}
@ex:gsq-two-even örneğindeki iki dizi, $n = 1$ ile 4 arasında. İçi dolu noktalar: $r = 3$. İçi boş noktalar: $r = -3$. $n = 1$ ve $n = 3$'te aynıdırlar, $n = 2$ ve $n = 4$'te işaretleri zıttır.
:::

## Bir sayı terim midir?

Bir $x$ sayısı, bir $n \ge 1$ doğal sayısı için $a_1 r^{n-1} = x$ oluyorsa dizinin bir terimidir.

::: example ex:gsq-is-term (Terim midir?)
1536 ve 1000 sayıları, $3, 6, 12, 24, \dots$ dizisinin terimleri midir?

Burada $a_n = 3 \cdot 2^{n-1}$ olur. $3 \cdot 2^{n-1} = 1536$ eşitliğinden $2^{n-1} = 512 = 2^9$ bulunur, yani $n = 10$ olur ve 1536, 10. terimdir. $3 \cdot 2^{n-1} = 1000$ eşitliğinden $2^{n-1} = \frac{1000}{3}$ bulunur ve bu bir doğal sayı değildir. $k \ge 0$ için $2^k$ bir doğal sayıdır, bu yüzden 1000 bir terim değildir.
:::

## Bir düzeyi ilk aşan terim

[[logarithm|Logaritma]] bir üssü bulur. Bu yüzden bir geometrik dizinin terimlerinin bir düzeyi ilk ne zaman aştığını söyler.

::: example ex:gsq-million (Bir milyonu aşmak)
$3, 6, 12, \dots$ dizisinin bir milyondan büyük ilk terimi hangisidir?

$3 \cdot 2^{n-1} > 10^6$ olmalı, yani $2^{n-1} > \frac{10^6}{3}$ olmalı. 10 tabanındaki logaritma artandır, bu yüzden eşitsizlik yönünü korur: $(n - 1) \log 2 > 6 - \log 3$. $\log 2 > 0$ sayısına bölün: $n - 1 > \frac{6 - \log 3}{\log 2} \approx 18.35$. $n > 19.35$ olan ilk doğal sayı $n = 20$ olur. Kontrol edin: $a_{19} = 3 \cdot 2^{18} = 786\,432$ ve $a_{20} = 1\,572\,864$.
:::

Açılıştaki topun 1 cm'nin altına inmesi de aynı biçimde bulunur, ama burada dikkat edilecek bir nokta var.

::: example ex:gsq-ball-cm (1 cm'nin altı)
Top hangi sıçramadan sonra 1 cm'den az yükselir?

$k$. sıçramadan sonra top $h_k = 2 \cdot 0.75^k$ m yükselir. $2 \cdot 0.75^k < 0.01$ olmalı, yani $0.75^k < 0.005$ olmalı. Logaritma alın: $k \log 0.75 < \log 0.005$. Burada $\log 0.75 \approx -0.1249$ negatiftir. Negatif bir sayıya bölmek eşitsizliği ters çevirir: $k > \frac{\log 0.005}{\log 0.75} \approx 18.42$. Demek ki bu koşulu sağlayan ilk sıçrama 19. sıçramadır. Kontrol edin: $h_{18} \approx 0.0113$ m ve $h_{19} \approx 0.0085$ m.
:::

::: pitfall pit:gsq-log-sign (1'den küçük bir oranın logaritması)
$0 < r < 1$ için $\log r$ negatiftir, bu yüzden ona bölmek eşitsizliği ters çevirir. Bunu unutursanız yukarıdaki örnek $k < 18.42$ verir ve sanki alçak olanlar ilk sıçramalarmış gibi görünür.
:::

## Logaritmalar oranları adımlara çevirir

Logaritma çarpımları toplamlara çevirir. Bu yüzden bir geometrik diziyi bir aritmetik diziye çevirir.

::: proposition prop:gsq-log (Bir geometrik dizinin logaritmaları)
$a_n$, terimleri pozitif ve oranı $r$ olan bir geometrik dizi olsun. O zaman $\log a_n$, ortak farkı $\log r$ olan bir aritmetik dizidir. Tersine, $b_n$ ortak farkı $d$ olan bir aritmetik dizi ise $10^{b_n}$, oranı $10^d$ olan bir geometrik dizidir.
:::

::: proof
Terimler pozitiftir, bu yüzden logaritmaları tanımlıdır ve her $n$ için $\log a_{n+1} - \log a_n = \log \frac{a_{n+1}}{a_n} = \log r$ olur. Tersine, her $n$ için $\frac{10^{b_{n+1}}}{10^{b_n}} = 10^{b_{n+1} - b_n} = 10^d$ olur ve 10'un hiçbir kuvveti 0 değildir.
:::

@fig:gsq-log-line bunu $a_n = 3 \cdot 2^{n-1}$ için gösteriyor. $(n, \log a_n)$ noktaları, Bölüm 2'nin her aritmetik dizi için bulduğu gibi, eğimi $\log 2 \approx 0.301$ olan bir doğru üzerinde durur.

::: figure fig:gsq-log-line {fig=s20-gsq-log-line width=0.65}
$a_n = 3 \cdot 2^{n-1}$ ve $n = 1$ ile 20 için $(n, \log a_n)$ noktaları. Eğimi $\log 2 \approx 0.301$ olan bir doğru üzerindedirler. Bu doğru, $\log 10^6 = 6$ düzeyini $n = 19$ ile $n = 20$ arasında keser.
:::

::: check chk:gsq-nth-term
1. $\frac{1}{4}, \frac12, 1, \dots$ geometrik dizisi için $a_6$ değerini bulun.
2. Bir geometrik dizide $a_4 = 40$ ve $a_6 = 10$ olsun. Olası oranları ve birinci terimleri bulun.
3. Bir geometrik dizide $a_1 = 5$ ve $a_3 = -20$ olsun. Böyle bir dizi neden yoktur?
4. $1, 1.1, 1.21, \dots$ dizisinin 100'den büyük ilk terimi hangisidir?
:::
