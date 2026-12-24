---
title: Parçaları birleştirmek
source: content/S5-fractions/05-same-denominator/01-joining-parts.md
source_hash: "a8c1a82d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eren'in çitine bir kez daha bakalım. Çitin her tahtası çitin $\frac{1}{7}$'idir. Eren cumartesi günü 2 tane yedide bir boyar. Pazar günü 3 tane yedide bir boyar. Toplamda 2 tane yedide bir ile 3 tane yedide bir boyamış olur ve bunlar 5 tane yedide bir eder. Yani boyanan kısım çitin $\frac{5}{7}$'idir. Canan haklı.

Toplamı @fig:same-join içindeki gibi şeritlerle gösterebiliriz. Üstteki şerit $\frac{2}{7}$'yi gösterir. Ortadaki şerit $\frac{3}{7}$'ü gösterir. Alttaki şeritte parçaları bir araya koyarız.

::: figure fig:same-join {fig=s5-same-join width=0.95}
Aynı uzunlukta, her biri 7 eşit parçaya bölünmüş üç şerit. Üstteki şerit $\frac{2}{7}$'yi (boyalı), ortadaki şerit $\frac{3}{7}$'ü (taralı) gösterir. Alttaki şerit ikisini birlikte gösterir: $\frac{5}{7}$.
:::

Şöyle yazarız:
$$\frac{2}{7} + \frac{3}{7} = \frac{5}{7}.$$

Paydaları aynı olan kesirlere **paydaları eşit kesirler** denir. Örneğin $\frac{2}{7}$, $\frac{3}{7}$ ve $\frac{5}{7}$ paydaları eşit kesirlerdir, çünkü hepsi yedide birlerle yazılmıştır. $\frac{2}{7}$ ve $\frac{2}{5}$ kesirleri paydaları eşit kesirler değildir.

::: proposition prop:same-add (Paydaları eşit kesirleri toplamak)
Paydaları aynı olan iki kesri toplamak için payları toplayın ve paydayı koruyun. Örneğin $\frac{2}{7} + \frac{3}{7} = \frac{2 + 3}{7} = \frac{5}{7}$.
:::

::: proof (Neden işe yarar)
@fig:same-join içindeki resme bakın. Her şeridin her parçası şeridin $\frac{1}{7}$'idir. $\frac{2}{7}$'nin payı bu parçalardan 2 tanesini, $\frac{3}{7}$'ün payı 3 tanesini sayar. Parçaları bir araya koyduğumuzda $2 + 3 = 5$ parça sayarız. Parçalar bir araya gelince büyüklüklerini değiştirmez. Her parça hâlâ yedide birdir. Yani toplam 5 tane yedide birdir. Payda parçaların büyüklüğünü adlandırır ve bu büyüklük aynı kalır.
:::

## Payda neden değişmez

Toplamı sözle söyleyin: “2 tane yedide bir ile 3 tane yedide bir, 5 tane yedide bir eder.” Bu, “2 kedi ile 3 kedi 5 kedi eder” cümlesine benzer. “Yedide bir” bir addır, “kedi” de bir addır. Adı aynı olan şeyleri sayarız ve ad aynı kalır.

Şimdi Kim'in cevabına, $\frac{5}{14}$'e bakın. On dörtte bir, yedide birin yarısıdır, yani daha küçük bir parçadır. @fig:same-not-fourteenths, aynı uzunlukta iki şerit üzerinde $\frac{5}{7}$ ile $\frac{5}{14}$'i gösterir.

::: figure fig:same-not-fourteenths {fig=s5-same-not-fourteenths width=0.95}
Aynı uzunlukta iki şerit. Üstteki şerit $\frac{5}{7}$'i, alttaki şerit $\frac{5}{14}$'i gösterir. Kesikli çizgi her şeridin yarısını işaretler.
:::

Çitin boyanan kısmı çitin yarısından fazladır. Ama $\frac{5}{14}$ yarıdan azdır, çünkü 5'in iki katı 10'dur ve 10, 14'ten küçüktür. Yani $\frac{5}{14}$ cevap olamaz. Kim'in toplamı, Eren'in pazar günü boyadığı kısım olan $\frac{3}{7}$'ten bile küçüktür. İki miktarın toplamı her birinden büyük olmalıdır.

::: pitfall pit:same-add-denominators (Paydaları toplamayın)
$\frac{2}{7} + \frac{3}{7}$ toplamı $\frac{5}{14}$ değildir. Payda parçaların büyüklüğünü söyler. Parçaları birleştirdiğimizde aynı büyüklükte daha çok parça elde ederiz, bu yüzden payda 7 olarak kalır. Cevabınızı kontrol edin: toplam, iki kesrin her birinden büyük olmalıdır.
:::

::: example ex:same-pizza-slices (Pizza dilimleri)
Bir pizza 8 eşit dilime kesilmiş. Canan 3 dilim, Eren 2 dilim yiyor. İkisi birlikte pizzanın kaçta kaçını yer? Canan $\frac{3}{8}$, Eren $\frac{2}{8}$ yer. Birlikte pizzanın
$$\frac{3}{8} + \frac{2}{8} = \frac{5}{8}$$
kadarını yerler. Sözle: 3 tane sekizde bir ile 2 tane sekizde bir, 5 tane sekizde bir eder.
:::

::: example ex:same-three-fractions (Üç kesir)
$\frac{1}{10} + \frac{4}{10} + \frac{2}{10}$ toplamını bulun. Üçü de onda birlerle yazılmıştır, bu yüzden payları toplarız: $1 + 4 + 2 = 7$. Toplam $\frac{7}{10}$'dir.
:::

::: example ex:same-unit-fractions (Birim kesirler)
Birim kesir tek bir parçadır. Paydaları aynı olan birim kesirleri toplamak saymaktır: $\frac{1}{5} + \frac{1}{5} + \frac{1}{5} = \frac{3}{5}$. Aynı biçimde $\frac{3}{5}$, beşte birlik 3 parçadır ve $\frac{4}{9}$, dokuzda birlik 4 parçadır.
:::

::: check chk:same-joining-parts
1. $\frac{1}{6} + \frac{4}{6}$ toplamını bulun.
2. Eren $\frac{3}{10} + \frac{4}{10} = \frac{7}{20}$ diyor. Bunun doğru olamayacağını nasıl görürsünüz?
3. Şunlardan hangileri paydaları eşit kesirlerdir: $\frac{2}{9}$, $\frac{2}{3}$, $\frac{5}{9}$, $\frac{9}{5}$?
:::
