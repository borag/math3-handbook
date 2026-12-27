---
title: Aynı anda iki koşul
source: content/S14-linear-functions/06-two-conditions/01-tcs-systems.md
source_hash: "2c71f2af"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir okul bir oyun için 40 bilet alıyor. Öğrenci bileti 4 lira, yetişkin bileti 7 lira tutuyor. Okul toplam 196 lira ödüyor. Okul her türden kaç bilet aldı? İki bilinmeyen ve iki bilgi var. Bu kısımda bilgileri iki denklem olarak yazacağız ve ikisini de doğru yapan sayı ikilisini bulacağız.

## Sistemler ve çözümleri

İki bilinmeyen hakkındaki tek bir bilgi, bir [[linear-equation-in-two-variables|iki bilinmeyenli birinci dereceden denklemdir]] ve birçok çözümü vardır. Mai'nin puan kartları için “10 kart” bilgisi $x + y = 10$ denklemidir. $(0, 10)$, $(1, 9)$, $(2, 8)$ ve benzeri ikililerin hepsi çözümdür. İkinci bir bilgi bunların arasından tek bir ikili seçer.

::: definition def:tcs-system (Denklem sistemi) {lean="none: the school name for a finite list of equations in the same unknowns that must hold at the same time, and for a tuple of values that satisfies every equation of the list"}
Aynı bilinmeyenlerden oluşan ve hepsinin aynı anda sağlanması gereken denklemlerin listesine **denklem sistemi** denir. Bilinmeyenlere verilen ve sistemin her denklemini doğru yapan değerlere **sistemin çözümü** denir.
:::

Bu bölümde bir sistem, $x$ ve $y$ bilinmeyenli iki birinci dereceden denklemden oluşur. O zaman çözüm bir $(x, y)$ ikilisidir ve onu bir nokta olarak çizebiliriz. İki denklemi yan yana yazarız:
$$x + y = 10, \qquad 2x + 5y = 32.$$
Bir sistemi çözmek, bütün çözümlerini bulmak demektir.

::: example ex:tcs-check (Bir çözüm)
$(6, 4)$ ikilisi $x + y = 10$, $2x + 5y = 32$ sisteminin bir çözümüdür. $x = 6$ ve $y = 4$ değerlerini her denklemde yerine koyun. Birincisi $6 + 4 = 10$ verir, bu doğrudur. İkincisi $2 \times 6 + 5 \times 4 = 12 + 20 = 32$ verir, bu da doğrudur.
:::

::: example ex:tcs-not-solution (Örnek olmayan iki durum)
$(5, 5)$ ikilisi aynı sistemin çözümü değildir. Birinci denklemi sağlar, çünkü $5 + 5 = 10$. Ama $2 \times 5 + 5 \times 5 = 35$ olur, 32 değil. $(1, 6)$ ikilisi de çözüm değildir. İkinci denklemi sağlar, çünkü $2 + 30 = 32$, ama $1 + 6 = 7$ olur, 10 değil. Bir çözüm iki denklemi de sağlamalıdır.
:::

## Tabloyla çözmek

Denklemlerden biri $x + y = s$ olduğunda bir tablo çözümü bulur. Mai'nin puan kartları için $x + y = 10$ olan ikilileri sıralayın ve her birinin toplam puanını, yani $2x + 5y$ ifadesini hesaplayın.

| $x$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| $y$ | 10 | 9 | 8 | 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| $2x + 5y$ | 50 | 47 | 44 | 41 | 38 | 35 | 32 | 29 | 26 | 23 | 20 |

32 puan bir kez, $(6, 4)$ için görünür. Son satırda bir örüntü var: sağa doğru her adımda toplam puan 3 azalır. Bir adım, 5 puanlık bir kartın yerine 2 puanlık bir kart koyar, bu yüzden toplam puan $5 - 2 = 3$ azalır. @fig:tcs-steps aynı adımları $x + y = 10$ doğrusu üzerinde gösteriyor.

::: figure fig:tcs-steps {fig=s14-tcs-steps width=0.6}
$x + y = 10$ olan doğal sayı ikilileri, doğru üzerinde noktalar olarak. Her noktanın yanında toplam puanı, yani $2x + 5y$ yazılı. Bir noktadan sonrakine geçerken toplam puan 3 azalır, bu yüzden 32 puan yalnızca bir noktada, $(6, 4)$ noktasında görünür.
:::

Örüntü bu türden her sistem için geçerlidir. Bu da sistemi çözmenin kısa bir yolunu verir.

::: proposition prop:tcs-steps (x + y = s olan sistemler)
$a$, $b$, $c$ ve $s$, $a \neq b$ olan sayılar olsun. Şu sistemin
$$x + y = s, \qquad ax + by = c$$
tam olarak bir çözümü vardır. Çözüm şudur:
$$x = \frac{c - bs}{a - b}, \qquad y = s - x.$$
:::

::: proof
Bir $(x, y)$ ikilisi ancak ve ancak $y = s - x$ ise birinci denklemin çözümüdür. Böyle bir ikili için
$$ax + by = ax + b(s - x) = (a - b)x + bs.$$
Demek ki ikili ancak ve ancak $y = s - x$ ve $(a - b)x + bs = c$ ise sistemin çözümüdür. İkinci koşul tek bilinmeyenli birinci dereceden bir denklemdir. $a - b \neq 0$ olduğundan, S11'de olduğu gibi, tam olarak bir çözümü vardır: $x = \frac{c - bs}{a - b}$. Sonra $y = s - x$ tek bir $y$ değeri verir. Böylece sistemin tam olarak bir çözümü vardır.
:::

İspat tabloyu da açıklar. $x$ 1 arttığında $(a - b)x + bs$ değeri $a - b$ kadar değişir, her adımda aynı miktar. $bs$ değeri tablonun başlangıcıdır, yani $x = 0$ için değerdir. Bölüm 7 bu ispatın fikrini her sistem için bir yönteme dönüştürür.

::: example ex:tcs-tickets (Oyun biletleri)
Okul, öğrenci bileti 4 lira, yetişkin bileti 7 lira olmak üzere 40 bilet alıyor ve 196 lira ödüyor. Her türden bilet sayısını bulun.

Adım 1. Bilinmeyenlere ad verin. $x$ öğrenci biletlerinin sayısı, $y$ yetişkin biletlerinin sayısı olsun.

Adım 2. Her bilgi için bir denklem yazın: $x + y = 40$ ve $4x + 7y = 196$.

Adım 3. Tabloyla düşünün. 40 biletin hepsi öğrenci bileti olsaydı $4 \times 40 = 160$ lira tutardı. Bir öğrenci biletinin yerine bir yetişkin bileti koymak $7 - 4 = 3$ lira ekler. Okul $196 - 160 = 36$ lira fazla ödedi, bu yüzden $36 \div 3 = 12$ yetişkin bileti vardır.

Adım 4. @prop:tcs-steps ile doğrulayın: $x = \frac{196 - 7 \times 40}{4 - 7} = \frac{-84}{-3} = 28$ ve $y = 40 - 28 = 12$.

Adım 5. İki denklemde de kontrol edin: $28 + 12 = 40$ ve $4 \times 28 + 7 \times 12 = 112 + 84 = 196$. Okul 28 öğrenci bileti ve 12 yetişkin bileti aldı.
:::

$a = b$ olduğunda önerme uygulanamaz. O zaman $x + y = s$ olan her ikili için $ax + by = a(x + y) = as$ olur. $c = as$ ise birinci doğrunun her ikilisi sistemi sağlar. $c \neq as$ ise hiçbir ikili sağlamaz. Bu iki durumu Kısım 3 inceler.

::: pitfall pit:tcs-one-test (Tek kontrol yetmez)
Canan, $(1, 6)$ ikilisinin Mai'nin sistemini sağladığını söylüyor, çünkü $2 \times 1 + 5 \times 6 = 32$. Yalnızca ikinci denklemi kontrol etti. Birincisi tutmuyor: $1 + 6 = 7$, 10 değil. İkiliyi her zaman sistemin her denkleminde yerine koyun. Tek bir denklemi sağlayan ikili o denklemin çözümüdür, sistemin çözümü değildir.
:::

::: check chk:tcs-systems
1. $(3, 4)$, $(4, 3)$, $(5, 2)$ ve $(8, -1)$ ikililerinden hangisi $x + y = 7$, $x - y = 1$ sisteminin çözümüdür?
2. İki sayının toplamı 20, farkı 6'dır. Bunlar için bir sistem yazın ve sayıları bulun.
3. Hoa'nın 1 puanlık ve 2 puanlık 12 kartı var, kartların toplamı 19 puan. Bir sistem yazın ve @prop:tcs-steps ile her türden kart sayısını bulun.
4. $x + y = 5$, $3x + 3y = 15$ sisteminin neden birden fazla çözümü olduğunu açıklayın.
:::
