---
title: Noktadan sonrasına devam etmek
source: content/S6-decimals-and-percent/06-dividing-decimals/02-ddiv-past-the-point.md
source_hash: "bec0eefa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim'in 7 m uzunluğunda bir kurdelesi var. Onu 4 hediye için 4 eşit parçaya kesiyor. Her parça kaç metre uzunluğunda?

## Kalan sonu değildir

S3'te $7 \div 4 = 1$ kalan 3 yazmıştınız. Kurdele için bu şunu söyler: her parça 1 m ve 3 m kurdele artıyor. Ama Kim kurdele artmasını istemiyor. Kalan 3 m'yi de kesebilir. @fig:ddiv-ribbon içindeki resme bakın.

::: figure fig:ddiv-ribbon {fig=s6-ddiv-ribbon width=1}
Metre bölmeli bir cetvelin üzerinde 7 m'lik bir kurdele. Kurdele, her biri 1.75 m olan 4 eşit parçaya kesilmiş.
:::

7'yi 7.00 diye yazarız. Bu sayıyı değiştirmez: 7 birlik 70 tane onda birdir ve 70 tane onda bir 700 tane yüzde birdir. Şimdi bölme ondalık noktadan sonrasına devam edebilir. @fig:ddiv-long-7by4 içindeki resme bakın.

::: figure fig:ddiv-long-7by4 {fig=s6-ddiv-long-7by4 width=0.4}
$7.00 \div 4 = 1.75$ yazılı bölmesi.
:::

- 7 birliği 4'e bölünce 1 birlik olur, kalan 3 birliktir.
- 3 birlik 30 tane onda birdir. 30 tane onda biri 4'e bölünce 7 tane onda bir olur, kalan 2 tane onda birdir.
- 2 tane onda bir 20 tane yüzde birdir. 20 tane yüzde biri 4'e bölünce 5 tane yüzde bir olur, kalan 0'dır.

Böylece $7 \div 4 = 1.75$ olur ve her kurdele parçası 1.75 m uzunluğundadır. Kontrol edin: $4 \times 1.75 = 7$.

::: pitfall pit:ddiv-remainder-point (Kalan bir ondalık gösterim değildir)
Eren, cevap “1 kalan 3” olduğu için $7 \div 4 = 1.3$ yazıyor. Bu yanlıştır. Kalan 3, henüz paylaşılmamış 3 birlik demektir. 3 tane onda bir demek değildir. Kontrol edin: $4 \times 1.3 = 5.2$, 7 değil. Kalanı paylaştırmak için onu onda birlere çevirin ve bölmeye devam edin.
:::

Noktadan sonra ihtiyacınız olduğu kadar sıfır ekleyebilirsiniz. Kalan 0 olunca durun. Bölüm 7'de bazı bölmelerde kalanın hiçbir zaman 0 olmadığını göreceksiniz.

::: example ex:ddiv-rice (9'u 8'e paylaştırın)
Canan, 9 kg pirinci 8 eşit torbaya paylaştırıyor. 9'u 9.000 diye yazın. Sonra $9 \div 8$: 9 birlik 1 birlik verir, kalan 1. 10 tane onda bir 1 tane onda bir verir, kalan 2. 20 tane yüzde bir 2 tane yüzde bir verir, kalan 4. 40 tane binde bir 5 tane binde bir verir, kalan 0. Her torbada 1.125 kg pirinç vardır.
:::

## Ondalık gösterim olarak kesirler

S5, Bölüm 10'da bir kesrin bir bölme olduğunu görmüştünüz: $\frac{3}{4} = 3 \div 4$. Yani bir bölme, bir kesri ondalık gösterime çevirir. 3'ü 3.00 diye yazın. Sonra $3 \div 4 = 0.75$ olur ve $\frac{3}{4} = 0.75$'tir.

@fig:ddiv-three-quarters aynı sonucu yüzlük karelerle gösteriyor. 3 bütünü 4 kişiye paylaştırın. Her bütünü 25 hücrelik 4 eşit bloğa kesin ve her bütünden bir bloğu bir paya verin. Pay 3 blok alır. Onları tek bir yüzlük karenin üzerinde bir araya getirin: 100 hücrenin 75'ini doldururlar.

::: figure fig:ddiv-three-quarters {fig=s6-ddiv-three-quarters width=0.95}
(a) Üç bütün. Her yüzlük kare 25 hücrelik 4 eşit bloğa kesilmiş ve her bütünden bir blok boyanmış: bu, bir payın parçasıdır. (b) Payın 3 bloğu tek bir yüzlük karenin üzerinde bir araya getirilmiş: 75 tane yüzde bir.
:::

::: proposition prop:ddiv-fraction-division (Kesir bir bölmedir)
$b$ sıfırdan farklı olmak üzere $a$ ve $b$ doğal sayıları için $\frac{a}{b}$ kesri ile $a \div b$ bölümü aynı sayıdır. Bu yüzden $a$'nın $b$'ye noktadan sonrasına devam eden yazılı bölmesi, $\frac{a}{b}$ kesrinin ondalık gösterimini verir.
:::

::: proof (Neden işe yarar)
$a$ bütünü $b$ eşit paya paylaştırın. Her bütünü $b$ eşit parçaya kesin ve her bütünün bir parçasını her paya verin. Böylece her pay, büyüklüğü $\frac{1}{b}$ olan $a$ parçadır, bu da $\frac{a}{b}$ eder. @fig:ddiv-three-quarters içinde 3 bütün 4 kişiye paylaştırılıyor. Bir pay her bütünden bir blok alır, yani $\frac{1}{4}$ büyüklüğünde 3 blok, bu da $\frac{3}{4}$ eder. 3 blok birlikte bir yüzlük karenin 75 hücresini doldurur, bu yüzden $\frac{3}{4} = 0.75$ olur. Yazılı bölme aynı payı onda birler, yüzde birler ve binde birler cinsinden bulur.
:::

Bölmenin ondalık gösterime çevirdiği başka kesirler şunlardır:

$$\frac{1}{2} = 0.5, \qquad \frac{1}{4} = 0.25, \qquad \frac{1}{5} = 0.2, \qquad \frac{3}{8} = 0.375, \qquad \frac{7}{20} = 0.35.$$

$\frac{1}{2}$, $\frac{1}{5}$ ve $\frac{7}{20}$ için ikinci bir yol vardır: S5, Bölüm 3'te olduğu gibi paydayı 10 ya da 100 yapın. Örneğin $\frac{7}{20} = \frac{35}{100} = 0.35$. Bölme her kesir için işe yarar. Böyle bir paydanın kolayca görülemediği durumlarda da, örneğin $\frac{3}{8}$ için de işe yarar.

::: check chk:ddiv-past-point
1. $5 \div 4$ ve $3 \div 8$ işlemlerini bulun.
2. Eren, $11 \div 2 = 5.1$ diyor. Hatasını ve doğru cevabı bulun.
3. $\frac{9}{20}$ ve $\frac{5}{8}$ kesirlerini ondalık gösterim olarak yazın.
:::
