---
title: Durumlara ayırarak ispat ve tüketme yoluyla ispat
source: content/F1-proofs/03-proofs/05-proof-by-cases.md
source_hash: "7ec06277"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazen tek bir akıl yürütme bütün nesnelere uymaz ama iki akıl yürütme uyar: biri çift sayılar için, öbürü tek sayılar için. @prop:even-or-odd gereğince her tam sayı bu iki gruptan birindedir. O hâlde önerme her grupta doğruysa bütün tam sayılar için doğrudur.

**Durumlara ayırarak ispat** (proof by cases), hipotezi bütün olasılıkları kapsayan durumlara böler ve hükmü her durumda ispatlar. Bunun arkasındaki mantık, Bölüm 1 anlamında bir totolojidir:
$$ \bigl( (P_1 \Rightarrow Q) \wedge (P_2 \Rightarrow Q) \bigr) \Rightarrow \bigl( (P_1 \vee P_2) \Rightarrow Q \bigr) . $$
Bunu sekiz satırlık bir doğruluk tablosuyla kontrol edebilirsiniz. Üç ya da daha fazla durum için de aynısı geçerlidir.

::: proposition prop:pf-consecutive-product (Ardışık iki tam sayı)
Her $n$ tam sayısı için $n(n + 1)$ çarpımı çifttir.
:::

::: proof
$n$ bir tam sayı olsun. @prop:even-or-odd gereğince $n$ çifttir veya $n$ tektir.

Durum 1: $n$ çifttir, diyelim $n = 2k$. O zaman $n(n + 1) = 2 \cdot k(2k + 1)$ olur ve $k(2k + 1)$ bir tam sayıdır, bu yüzden $n(n + 1)$ çifttir.

Durum 2: $n$ tektir, diyelim $n = 2k + 1$. O zaman $n + 1 = 2k + 2 = 2(k + 1)$ olur ve $n(n + 1) = 2 \cdot (2k + 1)(k + 1)$ çifttir.

İki durum bütün tam sayıları kapsar, bu yüzden her $n$ tam sayısı için $n(n + 1)$ çifttir.
:::

::: lean prop:pf-consecutive-product
:::

@fig:pf-cases-tree içindeki resim ispatı bir ağaç olarak gösterir. Kök hipotezdir, her dal bir durumdur ve her dal hükümde bitmelidir.

::: figure fig:pf-cases-tree {fig=f1-cases-tree width=0.75}
$n(n + 1)$ çarpımının çift olduğunu gösteren, durumlara ayırarak yapılan bir ispat. Tam sayılar çift ve tek olanlar diye ayrılır ve her dal hükme ulaşır.
:::

::: example ex:pf-squares-mod-four (Kareler ve 4 sayısı)
İddia: her $n$ tam sayısı için $n^2$ karesi, bir $j$ tam sayısıyla $4j$ veya $4j + 1$ biçimindedir.

Durum 1: $n = 2k$. O zaman $n^2 = 4k^2$ olur, bu da $j = k^2$ ile $4j$ biçimindedir.

Durum 2: $n = 2k + 1$. O zaman $n^2 = 4k^2 + 4k + 1 = 4(k^2 + k) + 1$ olur, bu da $j = k^2 + k$ ile $4j + 1$ biçimindedir.

Demek ki hiçbir kare $4j + 2$ veya $4j + 3$ biçiminde değildir. Örneğin $4 \cdot 500 + 3 = 2003$ bir kare değildir ve bunu hesap makinesi olmadan bilirsiniz.
:::

## Tüketme yoluyla ispat

Durum sayısı sonluysa her birini kontrol edebilirsiniz. Her durumun tek bir nesne ya da küçük bir nesne grubu olduğu ve her birini hesapla kontrol ettiğimiz, durumlara ayırarak yapılan ispata **tüketme yoluyla ispat** (proof by exhaustion) denir.

::: example ex:pf-last-digit (Bir karenin son basamağı)
İddia: hiçbir tam sayının karesi 2, 3, 7 veya 8 basamağıyla bitmez.

$n = 10a + b$ yazın. Burada $b$, $n$'nin son basamağıdır ($n \ge 0$ için). O zaman
$$ n^2 = 100a^2 + 20ab + b^2 = 10(10a^2 + 2ab) + b^2 , $$
yani $n^2$ ile $b^2$ aynı son basamağa sahiptir. $b$ için on durum vardır:

| $b$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $b^2$ | 0 | 1 | 4 | 9 | 16 | 25 | 36 | 49 | 64 | 81 |
| son basamak | 0 | 1 | 4 | 9 | 6 | 5 | 6 | 9 | 4 | 1 |

Son basamaklar 0, 1, 4, 5, 6 ve 9'dur. Bunların hiçbiri 2, 3, 7 veya 8 değildir. Negatif bir $n$ için $n^2 = (-n)^2$ ve $-n > 0$ olur, bu yüzden önerme bütün tam sayılar için geçerlidir.
:::

İspatın on durumu vardır ve hepsi kontrol edilmiştir. Bu bir ispattır; açılıştaki kontrollerden farklıdır: burada durumlar bütün tam sayıları kapsar, çünkü her tam sayının son basamağı bu on basamaktan biridir. Bir bilgisayar, milyonlarca durumu olan bir tüketme yoluyla ispatı yapabilir. O zaman zor kısım, durumların bütün olasılıkları kapsadığını gösteren akıl yürütmedir.

::: pitfall pit:pf-missing-case (Eksik kalan bir durum)
“$x$ bir gerçek sayı olsun. $x > 0$ ise ... . $x < 0$ ise ... .” Bu ispat $x = 0$ durumunu unutuyor. Durumlara başlamadan önce, yukarıda @prop:even-or-odd ile yaptığımız gibi, bunların bütün olasılıkları neden kapsadığını yazın. Unuttuğunuz durum çoğu zaman önermenin doğru olmadığı durumdur.
:::

::: check chk:pf-cases
1. Her $n$ tam sayısı için $n^2 + n + 1$ sayısının tek sayı olduğunu iki durumla ispatlayın.
2. Her $x$ gerçek sayısı için $|x| \ge x$ olduğunu ispatlayın. Hangi durumları kullanırsınız?
3. 4444447 bir kare midir? @ex:pf-squares-mod-four ya da @ex:pf-last-digit ile cevaplayın.
:::
