---
title: Sonlanan ondalık gösterimler
source: content/S6-decimals-and-percent/07-repeating-decimals/01-rep-decimals-that-end.md
source_hash: "ed2f01fa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 6'da $\frac{3}{4} = 3 \div 4 = 0.75$ olduğunu bulmuştunuz. Yazılı bölme 0 kalanla bitti ve ondalık gösterim iki rakamdan sonra durdu. Hangi kesirler böyle davranır?

## Paydayı 10, 100 ya da 1000 yapın

Paydası 10, 100 ya da 1000 olan bir kesri ondalık gösterim olarak yazmak kolaydır: $\frac{7}{10} = 0.7$, $\frac{35}{100} = 0.35$ ve $\frac{375}{1000} = 0.375$. 0.75 ya da 0.375 gibi, noktadan sonraki rakamları bir yerde biten ondalık gösterime **sonlu ondalık gösterim** denir.

$\frac{7}{20}$ kesrini ondalık gösterim olarak yazmak için paydası 100 olan denk bir kesir bulun. Şunu sorun: 20 ile hangi sayıyı çarparsak 100 eder? Cevap 5'tir. @fig:rep-power-of-ten içindeki resme bakın.

::: figure fig:rep-power-of-ten {fig=s6-rep-power-of-ten width=1}
Yeni paydalı iki kesir. Solda: $\frac{7}{20}$ ile $\frac{5}{5}$'in çarpımı $\frac{35}{100} = 0.35$ olur. Sağda: $\frac{3}{8}$ ile $\frac{125}{125}$'in çarpımı $\frac{375}{1000} = 0.375$ olur. Her kesrin altında payda, küçük çarpanların çarpımı olarak yazılmıştır.
:::

$\frac{3}{8}$ için, 8'i hiçbir doğal sayıyla çarparak 10 ya da 100 elde edemeyiz. Ama $8 \times 125 = 1000$ olduğundan $\frac{3}{8} = \frac{375}{1000} = 0.375$ olur.

::: example ex:rep-twenty-fifths (Yirmi beşte birler)
$\frac{9}{25}$ kesrini ondalık gösterim olarak yazın. $25 \times 4 = 100$ olduğundan payı ve paydayı 4 ile çarpın: $\frac{9}{25} = \frac{36}{100} = 0.36$. Yazılı bölmeyle kontrol edin: $9 \div 25 = 0.36$.
:::

## Çarpanlara bakın

1000 sayısı 8'e bölünüyor da 10, 100 ve 1000 neden 3'e bölünmüyor? 10'un kuvvetlerinin çarpanlarına bakın:
$$10 = 2 \times 5, \qquad 100 = 2 \times 2 \times 5 \times 5, \qquad 1000 = 2 \times 2 \times 2 \times 5 \times 5 \times 5.$$
Her biri 2'lerin ve 5'lerin çarpımıdır ve 2'lerin sayısı 5'lerin sayısına eşittir. @fig:rep-power-of-ten içinde $20 = 2 \times 2 \times 5$ ve $8 = 2 \times 2 \times 2$ olur. Bunlar da yalnızca 2'lerden ve 5'lerden oluşur.

::: proposition prop:rep-ends (Ondalık gösterimi sonlu olan kesirler)
Bir kesrin paydası yalnızca 2'lerin ve 5'lerin çarpımıysa kesrin ondalık gösterimi sonludur.
:::

::: proof (Neden işe yarar)
Paydadaki 2'leri ve 5'leri sayın. 5'ler 2'lerden azsa sayılar eşit olana kadar payı ve paydayı 5 ile çarpın. 2'ler azsa ikisini de 2 ile çarpın. Şimdi her 2, bir 5 ile eşleşir ve $2 \times 5 = 10$ olur. Böylece yeni payda 10, 100, 1000 ya da 10'un daha büyük bir kuvvetidir. Paydası böyle olan bir kesrin ondalık gösterimi sonludur.
:::

$\frac{3}{8}$ için payda üç tane 2 içerir ve hiç 5 içermez. @fig:rep-power-of-ten içindeki gibi $5 \times 5 \times 5 = 125$ ile çarparız.

## Payda için bir test

Bu önerme bir test verir. Kesri en sade biçimde yazın. Sonra:

1. Sonuç bir doğal sayı olduğu sürece paydayı tekrar tekrar 2'ye bölün.
2. Sonra aynı biçimde tekrar tekrar 5'e bölün.
3. 1'e ulaşırsanız ondalık gösterim sonludur. 1'den büyük bir sayıda kalırsanız ondalık gösterim sonlu değildir.

3\. adımın son kısmı da doğrudur ama nedeni, S10'da tanışacağınız asal sayıları kullanır. Sonraki kısımda payda 3 için nedeni göreceksiniz.

@fig:rep-test, 40 ve 12 paydaları için testi gösteriyor.

::: figure fig:rep-test {fig=s6-rep-test width=0.5}
40 ve 12 için test. Her ok bir bölmedir. 40 için test 1'e ulaşır. 12 için test 3'te durur.
:::

::: example ex:rep-test (İki kesir için test)
$\frac{1}{40}$ için: $40 \div 2 = 20$, $20 \div 2 = 10$, $10 \div 2 = 5$, sonra $5 \div 5 = 1$. 1'e ulaşırız, bu yüzden ondalık gösterim sonludur: $\frac{1}{40} = \frac{25}{1000} = 0.025$.

$\frac{1}{12}$ için: $12 \div 2 = 6$, $6 \div 2 = 3$. 3'ü ne 2'ye ne de 5'e bölebiliriz ve $3 > 1$. Bu yüzden $\frac{1}{12}$ kesrinin ondalık gösterimi sonlu değildir.
:::

Tablo, 2'den 12'ye kadar olan paydalar için testi gösteriyor.

| Payda | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Testin son sayısı | 1 | 3 | 1 | 1 | 3 | 7 | 1 | 9 | 1 | 11 | 3 |
| Ondalık gösterim sonlu mu? | evet | hayır | evet | evet | hayır | hayır | evet | hayır | evet | hayır | hayır |

::: pitfall pit:rep-simplest-first (Önce en sade biçimi kullanın)
Kim, $\frac{3}{12}$ kesrine bakıyor. 12 için test 3'te durur, bu yüzden Kim ondalık gösterimin sonlu olmadığını söylüyor. Ama $\frac{3}{12} = \frac{1}{4} = 0.25$ ve bu gösterim sonludur. Paydadaki 3 çarpanı pay ile sadeleşir. Testi kullanmadan önce kesri her zaman en sade biçimde yazın.
:::

::: check chk:rep-ends
1. $\frac{9}{20}$ ve $\frac{3}{25}$ kesirlerini ondalık gösterim olarak yazın.
2. Testi kullanın. $\frac{1}{50}$ kesrinin ondalık gösterimi sonlu mudur? $\frac{1}{30}$ kesrinin ondalık gösterimi sonlu mudur?
3. $\frac{6}{15}$ kesrinin ondalık gösterimi sonlu mudur? Önce kesri en sade biçimde yazın.
:::
