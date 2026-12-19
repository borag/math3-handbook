---
title: Bir ifadenin değeri
source: content/S11-expressions-and-equations/01-letters/03-value-of-an-expression.md
source_hash: "f9503163"
translator: agent:tr-claude-2026-12
reviewed_by: "Bora Gonul"
---

$3n + 2$ ifadesi bir makine gibidir. Makineye bir sayı girer, makine onu 3 ile çarpar ve 2 ekler, sonra bir sayı çıkar. @fig:let-machine makineye 5'i koyuyor: $5 \cdot 3 = 15$, sonra $15 + 2 = 17$.

::: figure fig:let-machine {fig=s11-let-machine width=0.6}
İki adımlı bir makine olarak $3n + 2$ ifadesi. $5$ girdiğinde $17$ çıkar: $17$, $3n + 2$ ifadesinin $n = 5$ için değeridir.
:::

::: definition def:let-value (Yerine koyma ve değer) {lean="none: a word of school algebra; in Lean the value is a computation"}
Bir sayıyı bir harfin **yerine koymak**, harfin bulunduğu her yere o sayıyı yazmak demektir. Bir ifadedeki her harfin yerine bir sayı koyup hesap yaptığınızda bulduğunuz sayı, bu sayılar için **ifadenin değeri**dir.
:::

Buna göre $3n + 2$ ifadesinin $n = 5$ için değeri $17$, $n = 10$ için değeri $32$'dir. Bir ifadenin birçok değeri vardır: yerine koyduğunuz her sayı için bir tane. $7$ ifadesinin değeri her $n$ için aynıdır.

## Parantezle yerine koyun

Yerine koyarken sayıyı parantez içinde yazın. Parantez sayıyı bir arada tutar ve en çok negatif sayılarda ve üslü ifadelerde önem taşır. Sonra her zamanki sırayla hesaplayın: parantezler, üslü ifadeler, çarpma ve bölme, toplama ve çıkarma.

::: example ex:let-value-steps (Adım adım bir değer)
$2a^2 - 3a + 1$ ifadesinin $a = 4$ ve $a = -2$ için değerini bulun.

$a = 4$ için:

$$
\begin{aligned} 2a^2 - 3a + 1 &= 2 \cdot (4)^2 - 3 \cdot (4) + 1 && \text{parantezle yerine koyma} \\ &= 2 \cdot 16 - 3 \cdot 4 + 1 && \text{önce üslü ifadeler} \\ &= 32 - 12 + 1 && \text{sonra çarpımlar} \\ &= 21 && \text{sonra soldan sağa toplamlar} \end{aligned}
$$

$a = -2$ için:

$$
\begin{aligned} 2a^2 - 3a + 1 &= 2 \cdot (-2)^2 - 3 \cdot (-2) + 1 && \text{parantezle yerine koyma} \\ &= 2 \cdot 4 + 6 + 1 && \text{üslü ifadeler ve çarpımlar} \\ &= 15 && \text{sonra toplamlar} \end{aligned}
$$

Her satırın sağ tarafını kapatın ve adımları kâğıt üzerinde yeniden yapın.
:::

Bir ifadede birden fazla harf olabilir. O zaman her harf için bir sayıya ihtiyacınız olur.

::: example ex:let-two-letters (İki harf)
Kenarları $a$ ve $b$ olan bir dikdörtgenin çevresi $2a + 2b$ ifadesiyle verilir. $a = 7$ ve $b = 4$ için değer $2 \cdot 7 + 2 \cdot 4 = 14 + 8 = 22$ olur. $a = 2.5$ ve $b = 1.5$ için değer $5 + 3 = 8$ olur.
:::

## Üslü ifadeler çarpımlardan önce gelir

$2n^2$ ifadesinde üs yalnızca $n$'ye aittir, $2n$'ye değil. Yani $2n^2$, $2 \cdot n \cdot n$ demektir. $2n$'nin karesini almak için parantez yazarsınız: $(2n)^2 = 2n \cdot 2n$. @fig:let-powers, $n = 3$ için farkı gösteriyor.

::: figure fig:let-powers {fig=s11-let-powers width=0.6}
$n = 3$ için: $2n^2$, her biri $9$ küçük kareden oluşan iki karedir, toplam $18$. $(2n)^2$ ise kenarı $6$ olan tek bir karedir ve $36$ küçük kare içerir.
:::

::: pitfall pit:let-digits (3n bir basamak dizisi değildir)
$n = 5$ için $3n$ ifadesinin değeri $3 \cdot 5 = 15$'tir, $35$ değil. $3n$ kısa yazımı bir çarpma işaretini gizler. Yerine koyarken işareti geri koyun: $3n = 3 \cdot (5)$.
:::

::: pitfall pit:let-minus-square (Negatif bir sayı parantez ister)
$x = -3$ için $x^2$ ifadesinin değeri $(-3)^2 = 9$'dur. $-3^2$ ifadesini parantezsiz yazarsanız işlem önceliği önce 3'ün karesini alır ve $-9$ verir. Yerine koyarken her zaman parantez kullanın.
:::

::: pitfall pit:let-equals-chain (“=” işareti “sonraki sonuç şudur” demek değildir)
$3n + 2$ ifadesinin $n = 5$ için değerini bulurken bazı öğrenciler $3 \cdot 5 = 15 + 2 = 17$ yazar. Baştan okuyun: bu satır $3 \cdot 5$'in $17$'ye eşit olduğunu söyler ve bu yanlıştır. “$=$” işareti, iki yanındaki ifadelerin aynı değere sahip olduğunu söyler. “ve cevap şudur” anlamına gelmez. Her adımı bir öncekine eşit olan yeni bir ifade olarak yazın: $3 \cdot 5 + 2 = 15 + 2 = 17$. Burada her “$=$” doğrudur.
:::

::: check chk:let-value
1. $4x - 7$ ifadesinin $x = 3$ ve $x = -1$ için değerini bulun.
2. $5n^2$ ve $(5n)^2$ ifadelerinin $n = 2$ için değerini bulun.
3. $ab - a$ ifadesinin $a = 6$ ve $b = 3$ için değerini bulun.
4. $2 \cdot 4 = 8 + 1 = 9$ satırı doğru mu? Doğru biçimde yazın.
:::
