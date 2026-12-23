---
title: "Yedi noktadan geçen yedi doğru"
source: content/D5-coding-theory/11-assmus-mattson/01-asm-opening.md
source_hash: "0d9ab1b9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdiye kadar her ağırlıktan kod kelimelerini saydık. Şimdi bu kelimelerin sıfırdan farklı harflerinin nerede olduğunu soruyoruz.

::: definition def:asm-support (Destek)
Bir $c \in \mathbb{F}_q^n$ **kod kelimesinin desteği** (support of a codeword), sıfırdan farklı konumlarının $\operatorname{supp}(c) = \{ i : c_i \ne 0 \}$ kümesidir.
:::

::: lean def:asm-support
:::

Desteğin $\operatorname{wt}(c)$ elemanı vardır. $q = 2$ için bir kelime desteğiyle belirlenir ve $x + y$'nin desteği, $x$ ve $y$'nin desteklerinden yalnızca birinde bulunan konumlardan oluşur. $q > 2$ için $c$ ve, $a \in \mathbb{F}_q$, $a \ne 0$ olmak üzere, $ac$ kelimelerinin destekleri aynıdır. Birbirinin katı olmayan kelimelerin destekleri de aynı olabilir; $\mathbb{F}_3$ üzerinde $11$ ve $12$ böyledir.

::: algorithm alg:asm-supports (Bir kodun destekleri)
1. girdi: uzunluğu $n$ olan bir doğrusal kodun bir üreteç matrisi
2. her $c$ kod kelimesi için: $\operatorname{supp}(c)$'yi hesaplayın ve onu, $w = \operatorname{wt}(c)$ olmak üzere, bir $S_w$ kümesine ekleyin; zaten oradaysa hiçbir şeyi değiştirmeyin
3. çıktı: $S_0, \dots, S_n$ kümeleri
:::

::: lean alg:asm-supports
:::

Denetim matrisi @eq:hamming-matrix olan $[7, 4]$ Hamming kodunu alın; bu matrisin $j$ sütunu, iki tabanında $j$ sayısıdır. Ağırlıkları $0, 3, 4, 7$, bunların sayıları $1, 7, 7, 1$'dir (@ex:hgol-three-ways). Ağırlığı 3 olan yedi kelimenin destekleri şunlardır:
$$ 123, \quad 145, \quad 167, \quad 246, \quad 257, \quad 347, \quad 356 . $$ {#eq:asm-seven}
Burada $123$, $\{1, 2, 3\}$'ün kısaltmasıdır. @fig:asm-opening içinde yedi konum nokta, yedi destek doğrudur.

::: proposition prop:asm-fano (Yedi nokta ve yedi doğru)
$[7, 4]$ Hamming kodunun ağırlığı 3 olan kelimelerinin @eq:asm-seven ile verilen yedi desteği için:

1. farklı iki desteğin tek bir ortak konumu vardır;
2. farklı iki konum tek bir destekte birlikte bulunur.
:::

::: proof
$x$ ve $y$, ağırlığı 3 olan ve desteklerinin $m$ ortak konumu bulunan iki farklı kod kelimesi olsun. O zaman $x + y$, ağırlığı $6 - 2m$ olan sıfırdan farklı bir kod kelimesidir. Kodun en küçük uzaklığı 3'tür, dolayısıyla $m \le 1$. Ağırlığı 6 olan kelimesi yoktur, dolayısıyla $m \ne 0$. Bu, madde 1'i ispatlar.

İki konum iki destekte birlikte bulunamaz, çünkü o zaman $m \ge 2$ olurdu. Her destek 3 konum ikilisi içerir, dolayısıyla yedi destek $7 \cdot 3 = 21$ farklı ikili içerir. $\binom{7}{2} = 21$ konum ikilisi vardır, dolayısıyla her biri ortaya çıkar.
:::

::: lean prop:asm-fano
:::

Bir projektif düzlemde iki nokta bir tek doğru üzerindedir, iki doğru bir tek noktada kesişir ve herhangi üçü aynı doğru üzerinde olmayan dört nokta vardır. Burada $1, 2, 4, 7$ noktaları bu son özelliği taşır. Demek ki yedi doğru bir projektif düzlem, mertebesi 2 olan düzlemi oluşturur.

Ağırlığı 4 olan yedi kelimenin de bir örüntüsü vardır. Kod $1111111$'i içerir, dolayısıyla bunların destekleri doğruların tümleyenleridir. Her konum ikilisinden bunların ikisinin geçtiğini görürüz, örneğin $1, 2$'den $1247$ ve $1256$ geçer. Yukarıdaki ispat, bulunmayan bir ağırlığı ve kesin bir sayımı kullandı. Daha uzun kodlar için daha iyi bir yöntem gerekir.

::: check chk:asm-opening
1. 3 ve 6'dan geçen doğrunun üçüncü noktasını ve 145 ile 246 doğrularının ortak noktasını bulun.
2. $x, y \in \mathbb{F}_2^n$'nin desteklerinin büyüklükleri 8 ve 8, ortak konumları 4 tane olsun. $x + y$'nin ağırlığı nedir?
3. $\mathbb{F}_3^3$'te kaç kelimenin desteği $\{1, 2, 3\}$'tür? Bunların kaçı $111$'in katıdır?
:::
