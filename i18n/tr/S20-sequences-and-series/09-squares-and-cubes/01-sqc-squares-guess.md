---
title: "Bir tablodan formül"
source: content/S20-sequences-and-series/09-squares-and-cubes/01-sqc-squares-guess.md
source_hash: "3e3db384"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İlk $n$ karenin toplamını $P_n$ ile gösteriyoruz:
$$ P_n = 1^2 + 2^2 + \dots + n^2 = \sum_{k=1}^{n} k^2. $$
P harfi, açılıştaki piramidin baş harfidir. Boş toplam olan $P_0 = 0$ değerini de ekliyoruz. Bir şeyi ispatlamadan önce sayıları toplar ve bir örüntü ararız.

## Toplamların tablosu

Her toplam, kendinden öncekinin üzerine bir kare daha eklenmiş hâlidir: $P_n = P_{n-1} + n^2$. Bu yüzden tabloyu yapmak kolaydır. Yanına Bölüm 3'teki $T_n = \frac{n(n + 1)}{2}$ üçgensel sayılarını da koyuyoruz.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| $n^2$ | 1 | 4 | 9 | 16 | 25 | 36 | 49 | 64 | 81 | 100 |
| $P_n$ | 1 | 5 | 14 | 30 | 55 | 91 | 140 | 204 | 285 | 385 |
| $T_n$ | 1 | 3 | 6 | 10 | 15 | 21 | 28 | 36 | 45 | 55 |

Son sütun açılıştaki soruyu cevaplıyor: 10 katlı piramitte 385 portakal var. Ama tablo, 30 kat için bir kural vermiyor. Toplamlar hızlı büyür ve $P_n$ satırında bir örüntü kolayca görülmez.

## Üçgensel sayılara bölün

$n \ge 2$ için her kareler toplamı, altındaki üçgensel sayıdan büyüktür. Ne kadar büyük? Bölelim:
$$ \frac{P_1}{T_1} = 1, \quad \frac{P_2}{T_2} = \frac53, \quad \frac{P_3}{T_3} = \frac{14}{6} = \frac73, \quad \frac{P_4}{T_4} = \frac{30}{10} = 3 = \frac93, \quad \frac{P_5}{T_5} = \frac{55}{15} = \frac{11}{3}. $$
Hepsini paydası 3 olan kesirler olarak yazın: $\frac33, \frac53, \frac73, \frac93, \frac{11}{3}$. Paylar $3, 5, 7, 9, 11$ tek sayılarıdır ve $n$ için pay $2n + 1$'dir. Diğer sütunlar da uyuyor: $\frac{P_{10}}{T_{10}} = \frac{385}{55} = 7 = \frac{21}{3}$. @fig:sqc-ratio içinde on oranın hepsi tek bir doğru üzerinde duruyor.

::: figure fig:sqc-ratio {fig=s20-sqc-ratio width=0.6}
$n = 1$ ile $10$ arasında $\frac{P_n}{T_n}$ oranları. Oranlar $1, \frac53, \frac73, 3, \dots, 7$'dir ve on noktanın hepsi $y = \frac{2n + 1}{3}$ doğrusu üzerindedir.
:::

Bu yüzden her $n$ için $P_n = \frac{2n + 1}{3}\,T_n$ olduğunu tahmin ediyoruz. $T_n = \frac{n(n + 1)}{2}$ ile tahmin şu hâle gelir:
$$ P_n = \frac{n(n + 1)(2n + 1)}{6}. $$
Tahmini, kullanmadığımız bir sütunda deneyin: $n = 8$ için $\frac{8 \cdot 9 \cdot 17}{6} = 204$ bulunur ve tabloda da 204 var.

## Farklar tablosu

Aynı formülü bulmanın ikinci bir yolu var: Bölüm 1'deki farklar. Toplamların farkları karelerdir: $P_n - P_{n-1} = n^2$. Karelerin farkları $2n + 1$ tek sayılarıdır ve tek sayıların farklarının hepsi 2'dir. Böylece $(P_n)$ dizisinin üçüncü farkları sabittir (@fig:sqc-differences).

::: figure fig:sqc-differences {fig=s20-sqc-differences width=0.75}
$P_0, P_1, \dots, P_7$ için farklar tablosu. Her sayı, üstündeki iki sayının farkıdır. Birinci farklar karelerdir, ikinci farklar 3'ten başlayan tek sayılardır ve üçüncü farkların hepsi 2'dir.
:::

@thm:npt-second içinde sabit ikinci farklar ikinci dereceden bir formül vermişti. Aynı biçimde sabit üçüncü farklar üçüncü dereceden bir formül verir: bu, Bölüm 1'deki @exr:npt-third alıştırmasıdır. $an^3 + bn^2 + cn + d$ biçimindeki bir üçüncü dereceden ifadenin üçüncü farkları $6a$'dır, burada $6a = 2$ ve $a = \frac13$ olur. Diğer üç sayıyı tablodan buluruz.

::: example ex:sqc-fit-cubic (Üçüncü dereceden ifadeyi uydurun)
$P_n = \frac13 n^3 + bn^2 + cn + d$ olsun. $P_0 = 0$ olduğundan $d = 0$ bulunur. $P_1 = 1$ ve $P_2 = 5$ değerlerinden şunu elde ederiz:
$$ \tfrac13 + b + c = 1, \qquad \tfrac83 + 4b + 2c = 5. $$
Böylece $b + c = \frac23$ ve $4b + 2c = \frac73$ olur. İkinci denklemden birinci denklemin iki katını çıkarın: $2b = 1$, yani $b = \frac12$ ve $c = \frac16$. O zaman şu eşitlik geçerlidir:
$$ P_n = \frac{n^3}{3} + \frac{n^2}{2} + \frac{n}{6} = \frac{2n^3 + 3n^2 + n}{6} = \frac{n(n + 1)(2n + 1)}{6}, $$
çünkü $(n + 1)(2n + 1) = 2n^2 + 3n + 1$ olur. Bu, oranlardan bulduğumuz formülün aynısıdır.
:::

::: example ex:sqc-twenty (Yirmi kare)
Bölüm 6, $\sum_{k=1}^{20} k^2$ toplamıyla açılmıştı. Formül $\frac{20 \cdot 21 \cdot 41}{6} = 2870$ verir. Satıcının 30 katı için $\frac{30 \cdot 31 \cdot 61}{6} = 9455$ portakal verir.
:::

::: pitfall pit:sqc-ten-columns (On sütun bir ispat değildir)
Sara formülün tablonun on sütununa da uyduğunu görüyor ve “o hâlde her $n$ için geçerli” yazıyor. @pit:npt-few-terms kutusunun uyardığı gibi, bu bir ispat değildir. On sütun birçok kurala uyar: bir kural on sütunla uyuşup on birincide yanlış çıkabilir. Üçüncü dereceden bir ifadenin uydurulması, ancak üçüncü farkların her $n$ için 2 olduğunu bilirsek bir ispattır. Bunun için de her $n$ için $P_n - P_{n-1} = n^2$ formülü gerekir. @sec:sqc-squares-proof kısmında tam ispatları veriyoruz.
:::

::: check chk:sqc-squares-guess
1. $P_{10} = 385$ değerinden $P_{11}$'i hesaplayın, sonra formülle hesaplayın.
2. Formülle $\frac{P_{12}}{T_{12}}$ oranını hesaplayın. $\frac{25}{3}$ mü?
3. Formülü kullanarak $1^2 + 2^2 + \dots + 50^2$ toplamını hesaplayın.
4. 1240, bir $n$ için ilk $n$ karenin toplamı mıdır? $n = 15$ ile deneyin.
:::
