---
title: Çift ve tek tam sayılarla doğrudan ispat
source: content/F1-proofs/03-proofs/02-direct-proof.md
source_hash: "d4f22cae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:pf-even-odd içindeki noktalar fikri veriyor. Bunu bir ispata çevirmek için “nokta çiftleri” ve “artan bir nokta” için sözcüklere ihtiyacımız var. Bu sözcükler şu iki tanımdır.

::: definition def:even (Çift tam sayı)
$n = 2k$ olacak şekilde bir $k$ tam sayısı varsa $n$ tam sayısına **çift tam sayı** (even integer) denir.
:::

::: lean def:even
:::

::: definition def:odd (Tek tam sayı)
$n = 2k + 1$ olacak şekilde bir $k$ tam sayısı varsa $n$ tam sayısına **tek tam sayı** (odd integer) denir.
:::

::: lean def:odd
:::

Her tanım, @sec:for-all-there-exists kısmındaki gibi “vardır” içeren bir önermedir. Bu yüzden bir sayının çift olduğunu göstermek için bir $k$ tanığı verirsiniz. 14 sayısı çifttir, tanığı $k = 7$'dir. 0 sayısı çifttir, tanığı $k = 0$'dır. $-6$ da çifttir, tanığı $k = -3$'tür. 7 sayısı tektir, tanığı $k = 3$'tür, çünkü $7 = 2 \cdot 3 + 1$. $-3$ sayısı tektir, tanığı $k = -2$'dir, çünkü $-3 = 2 \cdot (-2) + 1$.

Örnek olmayan bir durum: $\frac12 \cdot 2 = 1$ eşitliği, 1'in çift olduğunun ispatı mıdır? Hayır. Tanık bir tam sayı olmalıdır ve $\frac12$ tam sayı değildir. Tanımlar yalnızca tam sayılardan söz eder, bu yüzden $\frac32$ gibi bir kesir ne çifttir ne de tek.

::: proposition prop:even-or-odd (Çift veya tek)
Her tam sayı çifttir veya tektir ve hiçbir tam sayı hem çift hem tek değildir.
:::

::: proof
$n$ bir tam sayı olsun. Kalanlı bölme, $n = 2q + r$ ve $r = 0$ veya $r = 1$ olacak şekilde $q$ ve $r$ tam sayılarını verir. $r = 0$ ise $n = 2q$ çifttir. $r = 1$ ise $n = 2q + 1$ tektir.

Şimdi $n$'nin hem çift hem tek olduğunu varsayalım. O zaman bazı $k$ ve $l$ tam sayıları için $n = 2k$ ve $n = 2l + 1$ olur. Yani $2k = 2l + 1$ ve $k - l = \frac12$ bulunur. Ama $k - l$ bir tam sayıdır ve $\frac12$ tam sayı değildir. Bu olanaksızdır, bu yüzden hiçbir tam sayı hem çift hem tek değildir.
:::

::: lean prop:even-or-odd
:::

@prop:even-or-odd gereğince “$n$ çift değildir” demek “$n$ tektir” demektir ve “$n$ tek değildir” demek “$n$ çifttir” demektir. Bunu sık kullanırız.

## Yöntem

“$P$ ise $Q$” önermesinin **doğrudan ispat**ı (direct proof), $P$'yi varsayar ve bir adım zinciriyle $Q$'ya ulaşır. Uygulamada üç parçası vardır:

1. Hipotezin ne söylediğini, tanımları açarak yazın.
2. Hükmün ne söylediğini, tanımları açarak yazın. Bu, neyi hedeflediğinizi gösterir.
3. İkisini cebirle birleştirin.

Açılıştaki ispat bu biçimde şöyledir.

::: proposition prop:sum-of-odds-even (Tek artı tek)
İki tek tam sayının toplamı çifttir.
:::

::: proof
$m$ ve $n$ tek tam sayılar olsun. @def:odd gereğince $m = 2k + 1$ ve $n = 2l + 1$ olacak şekilde $k$ ve $l$ tam sayıları vardır. O zaman
$$ m + n = 2k + 1 + 2l + 1 = 2k + 2l + 2 = 2(k + l + 1) . $$
$k + l + 1$ sayısı bir tam sayıdır, çünkü tam sayıların toplamı tam sayıdır. Yani $j = k + l + 1$ tam sayısı için $m + n = 2j$ olur ve @def:even gereğince $m + n$ çifttir.
:::

::: lean prop:sum-of-odds-even
:::

İspatı @fig:pf-even-odd içindeki resimle karşılaştırın. $2k + 1$ içindeki “$+1$”, artan noktadır ve iki “$+1$” birlikte “$+2$” çiftini oluşturur. Cebir resimle aynı şeyi söyler, ama bunu bütün tek tam sayılar için aynı anda söyler.

::: proposition prop:pf-odd-product (Tek çarpı tek)
İki tek tam sayının çarpımı tek sayıdır.
:::

::: proof
$k$ ve $l$ tam sayıları için $m = 2k + 1$ ve $n = 2l + 1$ olsun. O zaman
$$ mn = (2k + 1)(2l + 1) = 4kl + 2k + 2l + 1 = 2(2kl + k + l) + 1 . $$
Burada $2kl + k + l$ bir tam sayıdır, bu yüzden $mn$ tek sayıdır.
:::

::: lean prop:pf-odd-product
:::

$m = n$ alınca önerme, tek sayı olan bir tam sayının karesinin tek sayı olduğunu söyler. Aynı biçimde, çift sayı olan bir tam sayının herhangi bir tam sayıyla çarpımı çift sayıdır: $m = 2k$ ise $mn = 2(kn)$.

::: example ex:pf-scratch (Önce taslak çalışma)
İddia: $n$ tek sayı ise $n^2 - 1$, 8'in katıdır. Önce bazı sayıları deneyin: $3^2 - 1 = 8$, $5^2 - 1 = 24$ ve $7^2 - 1 = 48$. Bu taslak çalışmadır. İddiayı düşündürür ama ispat değildir.

İspat. Bir $k$ tam sayısı için $n = 2k + 1$ olsun. O zaman
$$ n^2 - 1 = 4k^2 + 4k = 4k(k + 1) . $$
$k$ ve $k + 1$ tam sayılarından biri çifttir, bu yüzden bir $j$ tam sayısı için $k(k + 1) = 2j$ olur. (Bu adım @sec:proof-by-cases kısmında eksiksiz ispatlanır.) Yani $n^2 - 1 = 8j$.
:::

::: pitfall pit:pf-same-letter (İki sayı için tek harf)
“$m$ ve $n$ tek sayı olsun, yani $m = 2k + 1$ ve $n = 2k + 1$.” Bu yanlıştır: $m$ ile $n$'yi eşit yapar. $m$'nin tanığı ile $n$'nin tanığı farklı olabilir, bu yüzden $k$ ve $l$ gibi farklı harfler gerekir. Tek harfli bir ispat, iddiayı yalnızca $m = n$ için ispatlar.
:::

::: check chk:pf-direct
1. $-11$'in tek olduğunu gösteren bir tanık ve 100'ün çift olduğunu gösteren bir tanık verin.
2. Çift sayı olan bir tam sayıyla tek sayı olan bir tam sayının toplamının tek sayı olduğunu ispatlayın.
3. @prop:sum-of-odds-even ispatında hangi adım tam sayıların toplamının tam sayı olduğunu kullanır? Bu adım neden gereklidir?
:::
