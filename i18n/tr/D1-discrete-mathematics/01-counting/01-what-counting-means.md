---
title: Saymanın anlamı
source: content/D1-discrete-mathematics/01-counting/01-what-counting-means.md
source_hash: "1e3072c0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir odadaki sandalyeleri sayın. Bir sandalyeyi gösterip “bir”, başka bir sandalyeyi gösterip “iki” dersiniz ve her sandalyeye bir sayı verilene kadar, hiçbir sandalyeye iki sayı verilmeden devam edersiniz. Söylediğiniz son sayı 12 ise odada 12 sandalye vardır. Sayarken 1'den 12'ye kadar olan sayılarla sandalyeler arasında bir eşleme kurdunuz: her sayı bir sandalyeye gider ve her sandalye bir sayı alır. F1 Bölüm 5'teki sözlerle, $\{1, 2, \dots, 12\}$ kümesinden sandalyeler kümesine bir [[bijective|birebir örten fonksiyon]] kurdunuz.

Demek ki bir sayım, pozitif tam sayıların bir baş parçasıyla kurulan birebir eşlemedir. Bu cildin tamamı bu tanıma dayanır.

::: definition def:finite-count (Sonlu bir kümenin büyüklüğü)
$n \ge 0$ bir tam sayı olsun ve $[n] = \{1, 2, \dots, n\}$ ile $[0] = \varnothing$ yazalım. Bir $f \colon [n] \to A$ birebir örten fonksiyonu varsa $A$ kümesi $n$ elemanlı [sonlu]{.idx} bir kümedir. $n$ sayısı $A$'nın [büyüklük]{.idx} değeridir ve $\lvert A \rvert$ ile yazılır.
:::

::: lean def:finite-count
:::

$f$ birebir örten fonksiyonu, $A$'nın elemanlarının tekrarsız ve boşluksuz bir listesidir: $f(1)$ birinci eleman, $f(2)$ ikinci eleman olur ve böyle sürer. $A$'nın birçok listesi vardır, her sıra için bir tane. Hepsinin uzunluğu aynıdır. F1 Bölüm 10 bunu ispatlar: $m \ne n$ ise $[m]$'den $[n]$'ye birebir örten fonksiyon yoktur. Bu yüzden $\lvert A \rvert$ sayma sırasına bağlı değildir. Bir sayımdan herkesin beklediği budur ve bu cilt bunu F1'den alır.

::: example ex:cnt-range (15'ten 40'a kadar olan sayılar)
$15 \le k \le 40$ eşitsizliğini sağlayan kaç $k$ tam sayısı vardır? $f(i) = i + 14$ ile verilen $f \colon [26] \to \{15, 16, \dots, 40\}$ fonksiyonu birebir örtendir ve tersi $k \mapsto k - 14$ fonksiyonudur. Demek ki 26 tane böyle tam sayı vardır. Genel olarak, $a \le b$ iken $a$'dan $b$'ye kadar olan tam sayıların sayısı $b - a + 1$'dir.
:::

::: example ex:cnt-multiples (7'nin katları)
100 ile 1000 arasında 7'nin kaç katı vardır? En küçüğü $105 = 7 \cdot 15$, en büyüğü $994 = 7 \cdot 142$'dir. Katlar $j = 15, 16, \dots, 142$ için $7j$ sayılarıdır ve $j \mapsto 7j$ fonksiyonu $\{15, \dots, 142\}$ kümesinden katlar kümesine birebir örtendir. @ex:cnt-range gereğince bunların sayısı $142 - 15 + 1 = 128$ olur.
:::

İkinci örnek katları doğrudan saymadı. Büyüklüğü zaten bilinen bir kümeyle birebir eşleme buldu. Bu adım, bu ciltte çok kez kullanacağımız küçük bir olguya dayanır.

::: proposition prop:cnt-same-size (Birebir örten fonksiyon büyüklüğü korur)
$A$ sonlu bir küme ve $g \colon A \to B$ birebir örten bir fonksiyon olsun. O zaman $B$ sonludur ve $\lvert B \rvert = \lvert A \rvert$ olur.
:::

::: proof
$n = \lvert A \rvert$ olsun ve $f \colon [n] \to A$ birebir örten bir fonksiyon olsun. Birebir örten fonksiyonların bileşkesi birebir örten olduğu için (F1 Bölüm 5), $g \circ f \colon [n] \to B$ birebir örtendir. Demek ki $B$, $n$ elemanlı sonlu bir kümedir.
:::

::: lean prop:cnt-same-size
:::

Her liste bir sayım değildir. MISSISSIPPI kelimesinin 11 harfi vardır ama harflerinin kümesi $\{\mathrm{M}, \mathrm{I}, \mathrm{S}, \mathrm{P}\}$ 4 elemanlıdır. Tekrar içeren bir liste, değerlerinin kümesine birebir örten bir fonksiyon değildir. Bu yüzden uzunluğu, o kümenin büyüklüğü hakkında doğrudan bir şey söylemez. Bu bölümde ikisini ayrı tutarız: bir kümenin sırası ve tekrarı yoktur; @sec:functions-subsets-words kısmındaki bir kelimenin ise ikisi de vardır.

::: pitfall pit:cnt-fencepost (Bir eksik sayma)
Her 3 metrede bir direk bulunan 30 metrelik bir çitte 10 değil, 11 direk vardır. Direkler $0, 3, \dots, 30$ noktalarında, yani $j = 0, 1, \dots, 10$ için $3j$ noktalarındadır. Aynı hata “15'ten 40'a kadar olan tam sayılar” ifadesinde de gizlidir: $40 - 15 = 25$ farkı aralarındaki boşlukları sayar ve tam sayıların sayısı boşlukların sayısından bir fazladır.
:::

::: check chk:cnt-meaning
1. $37 \le k \le 213$ aralığında kaç tam sayı vardır?
2. $[500]$ içinde 6'nın kaç katı vardır?
3. $[50]$ kümesinden 1'den 99'a kadar olan tek sayılar kümesine birebir örten bir fonksiyon ve tersini verin.
:::
