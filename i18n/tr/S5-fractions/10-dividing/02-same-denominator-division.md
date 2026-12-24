---
title: Paydaları eşit kesirleri bölmek
source: content/S5-fractions/10-dividing/02-same-denominator-division.md
source_hash: "fd8c49b5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi ikinci sayı birim kesir değil. $\frac{6}{8}$ içinde kaç tane $\frac{2}{8}$ var?

## Parça gruplarını sayın

@fig:fdiv-eighths içindeki resme bakın. Şeridin 8 eşit parçası var ve bunlardan 6'sı boyalı. Bu $\frac{6}{8}$ eder. Boyalı sekizde birleri ikişerli gruplara ayırıyoruz. 3 grup oluyor.

::: figure fig:fdiv-eighths {fig=s5-div-eighths width=0.95}
Altı sekizde bir, 2 tane sekizde birlik gruplara ayrılmış. 3 grup var.
:::

Demek ki $\frac{6}{8} \div \frac{2}{8} = 3$. Parçaların hepsi sekizde birdir. Yalnızca 6 içinde kaç tane 2 olduğunu soruyoruz. Bu $6 \div 2 = 3$ eder.

::: proposition prop:fdiv-same-denominator (Paydalar eşit olduğunda)
Paydası $c$ olan iki kesir için, $b$ sıfır değilse, $\frac{a}{c} \div \frac{b}{c} = a \div b = \frac{a}{b}$ olur.
:::

::: proof (Neden işe yarar)
İki kesir de aynı büyüklükteki $\frac{1}{c}$ parçalarını sayar. Birinci kesir bu parçalardan $a$ tanesidir, ikinci kesir ise $b$ tanesidir. Bunu @fig:fdiv-eighths içinde görüyoruz. $a$ parça içinde kaç tane $b$ parçalık grup olduğunu sormak, $a \div b$ işlemini yapmaktır. Parçaların büyüklüğü cevabı değiştirmez. Bir kesir olarak $a \div b$, $\frac{a}{b}$ olur. Bu, $a$ bütünü $b$ eşit parçaya paylaştırmakla aynıdır.
:::

## Grubun bir parçası

$\frac{3}{4}$ içinde kaç tane $\frac{2}{4}$ var? @fig:fdiv-part-group içindeki resme bakın. Üç tane dörtte birden 2 tane dörtte birlik bir grup olur ve 1 tane dörtte bir artar. Artan dörtte bir, grubun yarısıdır.

::: figure fig:fdiv-part-group {fig=s5-div-part-group width=0.9}
Üç tane dörtte bir, 2 tane dörtte birlik gruplara ayrılmış: 1 grup ve grubun $\frac{1}{2}$ kadarı.
:::

Demek ki $\frac{3}{4} \div \frac{2}{4} = 1\frac{1}{2}$. Kuralla: $3 \div 2 = \frac{3}{2} = 1\frac{1}{2}$. Cevap grupları sayar ve doğal sayı olmak zorunda değildir.

::: pitfall pit:fdiv-left-over (Artan parça nedir?)
@fig:fdiv-part-group içinde 1 tane dörtte bir artıyor. Cevap $1\frac{1}{4}$ değildir. 2 tane dörtte birlik grupları sayıyoruz, bu yüzden artan dörtte bir, grubun yarısıdır. Her zaman şunu sorun: bir grup nedir?
:::

## Farklı paydalar

$\frac{2}{3}$ içinde kaç tane $\frac{1}{4}$ var? Parçaların büyüklükleri farklı. Önce Bölüm 6'daki gibi iki kesri de aynı paydayla yazın. 3 ile 4'ün bir ortak paydası 12'dir. O zaman $\frac{2}{3} = \frac{8}{12}$ ve $\frac{1}{4} = \frac{3}{12}$ olur. Şimdi

$$\frac{2}{3} \div \frac{1}{4} = \frac{8}{12} \div \frac{3}{12} = 8 \div 3 = \frac{8}{3} = 2\tfrac{2}{3}.$$

$\frac{2}{3}$ içinde 2 tane dörtte bir ve bir dörtte birin üçte ikisi vardır.

::: example ex:fdiv-whole-by-three-quarters (İkiyi dörtte üçe bölmek)
$2 \div \frac{3}{4}$ bölümünü bulun. 2'yi $\frac{8}{4}$ diye yazın. O zaman $\frac{8}{4} \div \frac{3}{4} = 8 \div 3 = 2\frac{2}{3}$ olur.
:::

::: check chk:fdiv-same-denominator
1. $\frac{9}{10} \div \frac{3}{10}$ bölümünü bulun.
2. $\frac{5}{6} \div \frac{2}{6}$ bölümünü bulun. Bir şerit çizin.
3. $\frac{1}{2} \div \frac{1}{3}$ bölümünü bulun. Paydası 6 olan kesirleri kullanın.
:::
