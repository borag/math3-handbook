---
title: "Yukarı, aşağı ya da hiçbiri"
source: content/S20-sequences-and-series/01-number-patterns/05-npt-behaviour.md
source_hash: "1870b122"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dizinin terimleri her adımda yükselebilir, her adımda alçalabilir ya da hem yükselip hem alçalabilir. Terimler bir sayıya gittikçe yaklaşabilir de. Bu kısımda bu davranış türlerine ad veriyoruz ve onları ispatlamayı öğreniyoruz.

## Artan ve azalan diziler

::: definition def:npt-monotone (Artan ve azalan)
Her $n$ için $a_{n+1} > a_n$ ise $(a_n)$ dizisine **artan dizi** denir. Her $n$ için $a_{n+1} < a_n$ ise **azalan dizi** denir.
:::

@fig:npt-kinds dört dizi gösteriyor. Karelerin 8'e bölümü olan $\frac{n^2}{8}$ artar, $\frac8n$ azalır. $2(-1)^n$ dizisi $-2$ ile 2 arasında sıçrar, bu yüzden ikisi de değildir. Son dizi yükselip alçalır, yani ne artandır ne azalandır, ama terimleri 2'ye gittikçe yaklaşır.

::: figure fig:npt-kinds {fig=s20-npt-kinds width=1}
$n = 1, \dots, 8$ için dört dizi. (a) $\frac{n^2}{8}$ artar. (b) $\frac8n$ azalır. (c) $2(-1)^n$, $-2$ ile 2 arasında sıçrar. (d) $2 + \frac{2(-1)^n}{n}$ yükselip alçalır ve 2 yüksekliğindeki kesikli doğruya gittikçe yaklaşır.
:::

$3, 3, 3, \dots$ gibi bir sabit dizi, bizim tanımımıza göre ne artandır ne azalandır.

S17'deki [[increasing-function|artan fonksiyon]] tanımı herhangi iki girdiyi karşılaştırır: $x_1 < x_2$ ise $f(x_1) < f(x_2)$. Bizim tanımımız yalnızca her terimi sonrakiyle karşılaştırır. Diziler için bu yeterlidir.

::: proposition prop:npt-chain (Komşular yeter)
$(a_n)$ artan bir dizi olsun. O zaman $m < n$ olan bütün konumlar için $a_m < a_n$ olur. Aynı biçimde, azalan bir dizide $m < n$ olan bütün konumlar için $a_m > a_n$ olur.
:::

::: proof
$m < n$ olsun. $a_m$'den $a_n$'ye kadar olan terimler $n - m$ adımlık bir zincir oluşturur:
$$ a_m < a_{m+1} < a_{m+2} < \dots < a_n. $$
Tanım gereği her adım yükselir. Bu yüzden son terim ilkinden büyüktür: $a_m < a_n$. Azalan bir dizide her adım alçalır ve $a_m > a_n$ olur.
:::

Demek ki $1, 2, 3, \dots$ üzerinde bir fonksiyon olarak görülen artan bir dizi artan bir fonksiyondur. Azalan bir dizi ile [[decreasing-function|azalan bir fonksiyon]] için de aynısı geçerlidir.

## İki ölçüt

Bir dizinin arttığını ispatlamak için her $a_{n+1} - a_n$ farkının pozitif olduğunu gösteririz. Azaldığını ispatlamak için her farkın negatif olduğunu gösteririz. Buna fark ölçütü denir.

::: example ex:npt-fraction-down
$a_n = \frac{n + 1}{n}$ dizisinin azalan olduğunu ispatlayın.

$a_n = 1 + \frac1n$ yazın. O zaman
$$ a_n - a_{n+1} = \frac1n - \frac{1}{n + 1} = \frac{(n + 1) - n}{n(n + 1)} = \frac{1}{n(n + 1)} > 0. $$
Böylece her $n$ için $a_{n+1} < a_n$ olur ve dizi azalır.
:::

Bütün terimler pozitifse bölerek karşılaştırabiliriz. $\frac{a_{n+1}}{a_n} > 1$ ise $a_{n+1} > a_n$, $\frac{a_{n+1}}{a_n} < 1$ ise $a_{n+1} < a_n$ olur. Buna oran ölçütü denir. Kuvvet içeren formüllerde işe yarar, çünkü kuvvetler sadeleşir.

::: example ex:npt-ratio
$a_n = \frac{n}{2^n}$ azalan bir dizi midir?

Bütün terimler pozitiftir ve
$$ \frac{a_{n+1}}{a_n} = \frac{n + 1}{2^{n+1}} \cdot \frac{2^n}{n} = \frac{n + 1}{2n}. $$
$n = 1$ için oran 1'dir, yani $a_2 = a_1 = \frac12$. $n \ge 2$ için $n + 1 < 2n$ olduğundan oran 1'den küçüktür. İlk iki terim eşit olduğu için dizi azalan değildir. İkinci terimden itibaren azalır: $\frac12 > \frac38 > \frac14 > \frac{5}{32} > \dots$
:::

Bir dizi dönüş de yapabilir. @fig:npt-dots içindeki $a_n = n^2 - 6n + 10$ dizisinin noktaları önce aşağı, sonra yukarı gider. @prop:npt-quadratic gereğince farkları $2n - 5$'tir. Bu fark $n = 1, 2$ için negatif, $n \ge 3$ için pozitiftir. Böylece terimler $a_3 = 1$'e kadar alçalır ve $a_3$'ten itibaren artar.

::: pitfall pit:npt-first-steps (İlk adımlar bütün adımlar değildir)
Minh, $a_n = 30n - n^3$ dizisini $n = 1, 2, 3$ için hesaplar ve $29, 52, 63$ bulur. “Dizi artıyor” diye yazar. Ama $a_4 = 56$ ve $a_5 = 25$'tir. Fark ölçütü her $n$ için sonuç ister, bu yüzden $a_{n+1} - a_n$ için bir formül ve işaretine dair bir gerekçe gerekir. Birkaç terim yalnızca cevabı düşündürür.
:::

## Bir sayıya yaklaşan terimler

$a_n = \frac{n + 1}{n} = 1 + \frac1n$ dizisinin terimleri 1'e doğru azalır ve ona hiç ulaşmaz. Ne kadar yaklaşırlar? $a_n$ ile 1 arasındaki fark $\frac1n$'dir. $n > 10$ olunca bu fark $0.1$'den, $n > 1000$ olunca $0.001$'den küçüktür. @fig:npt-settle, 0.9 ile 1.1 arasındaki yükseklik şeridini gösteriyor. $n = 11$'den itibaren her nokta şeridin içinde kalır.

::: figure fig:npt-settle {fig=s20-npt-settle width=0.85}
$n = 1, \dots, 20$ için $\frac{n + 1}{n}$ dizisinin noktaları. Düşey eksen 0.8'den başlar. Boyalı şerit 0.9 ile 1.1 arasındaki yükseklikleri içerir ve $n = 11$'den itibaren noktalar onun içinde kalır.
:::

1 çevresindeki her şerit için, ne kadar dar olursa olsun, noktalar bir konumda şeride girer ve sonra içinde kalır. Terimlerin 1'e yaklaştığını söyleriz. @fig:npt-kinds içindeki $2 + \frac{2(-1)^n}{n}$ dizisi de aynı biçimde, ama iki taraftan 2'ye yaklaşır. $2(-1)^n$ dizisi hiçbir sayıya yaklaşmaz, kareler dizisi ise her sayıyı aşacak kadar büyür. Bölüm 10 bu fikri sonsuz terimli toplamlar için kullanır, limitin kesin tanımını da N1 Analiz verir.

::: check chk:npt-behaviour
1. $a_n = 7 - 3n$ artan mı, azalan mı, yoksa hiçbiri mi? Cevabınızı fark ölçütüyle ispatlayın.
2. $a_n = \frac{3^n}{n + 1}$ dizisinin artan olduğunu oran ölçütüyle gösterin.
3. $a_n = (-1)^n n$ artan mı, azalan mı, yoksa hiçbiri mi?
4. $1 + \frac1n$ dizisinin terimleri hangi konumdan itibaren 1.01'den küçüktür?
:::
