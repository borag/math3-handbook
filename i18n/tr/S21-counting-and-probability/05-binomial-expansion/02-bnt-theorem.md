---
title: "Binom teoremi"
source: content/S21-counting-and-probability/05-binomial-expansion/02-bnt-theorem.md
source_hash: "2173a6f4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$a + b$, $x + 2$ ya da $2x - 3$ gibi iki terimli bir toplama binom denir. Bu kısım, bir binomun kuvvetinin bütün terimlerini bir seferde verir.

## Teoremin ifadesi

@prop:bnt-strings önermesine göre $(a + b)^n$ içinde $a^{n-k} b^k$ teriminin katsayısı, tam olarak $k$ tane b harfi bulunan, uzunluğu $n$ olan dizgilerin sayısıdır. Böyle bir dizgi, $n$ yerden hangi $k$ tanesinde b harfi olduğunu bildiğimizde belirlenir. Bu seçimleri Bölüm 3 sayar: sayıları $\binom{n}{k}$ olur.

::: theorem thm:bnt-binomial (Binom teoremi)
Her $n \ge 0$ doğal sayısı ve bütün $a$ ve $b$ sayıları için şu eşitlik geçerlidir:
$$ (a + b)^n = \sum_{k=0}^{n} \binom{n}{k} a^{n-k} b^k = a^n + \binom{n}{1} a^{n-1} b + \binom{n}{2} a^{n-2} b^2 + \dots + \binom{n}{n-1} a b^{n-1} + b^n. $$
:::

Bu ifadeye **binom teoremi** denir. Toplamda $n + 1$ terim vardır. $k$, 0'dan $n$'ye giderken $a$'nın kuvveti $n$'den 0'a düşer, $b$'nin kuvveti 0'dan $n$'ye çıkar. Her terimde iki kuvvetin toplamı $n$'dir. Katsayılar, Pascal üçgeninin $n$. satırıdır. Burada $a$ ya da $b$ 0 olsa da $a^0 = b^0 = 1$ alınır.

::: proof
$n = 0$ için iki taraf da 1'dir. $n \ge 1$ olsun. @prop:bnt-strings önermesine göre $a^{n-k} b^k$ teriminin katsayısı, tam olarak $k$ tane b harfi bulunan, uzunluğu $n$ olan dizgilerin sayısıdır. Böyle bir dizgi yapmak için b harflerinin $k$ yerini $n$ yer arasından seçin ve diğer yerlere a harfini koyun. $k$ yerin her seçimi tam olarak bir dizgi verir ve farklı seçimler farklı dizgiler verir. Demek ki böyle $\binom{n}{k}$ dizgi vardır ve katsayı da $\binom{n}{k}$ olur.
:::

## Tümevarımla ikinci bir ispat

İlk ispat sayar. İkinci ispat yalnızca Pascal kuralını (@thm:pas-rule) ve S20'deki tümevarımı kullanır. Her kuvvetin katsayılarının, Pascal üçgeninin satırlarında olduğu gibi, bir önceki kuvvetin katsayılarından neden geldiğini açıklar.

::: proof
İfadeyi $n$ üzerinden tümevarımla ispatlarız. $n = 0$ için iki taraf da 1'dir.

İfadenin bir $n \ge 0$ için doğru olduğunu varsayalım. O zaman şunu buluruz:
$$ (a + b)^{n+1} = a(a + b)^n + b(a + b)^n = \sum_{k=0}^{n} \binom{n}{k} a^{n+1-k} b^k + \sum_{k=0}^{n} \binom{n}{k} a^{n-k} b^{k+1}. $$
İkinci toplamda $k + 1$ yerine $j$ yazın. O zaman bu toplam $\sum_{j=1}^{n+1} \binom{n}{j-1} a^{n+1-j} b^j$ olur. Şimdi $a^{n+1-j} b^j$ içeren terimleri bir araya toplayalım:

- $j = 0$ için yalnızca birinci toplam bir terim verir ve katsayısı $\binom{n}{0} = 1 = \binom{n+1}{0}$ olur;
- $1 \le j \le n$ için iki toplam da bir terim verir ve Pascal kuralına göre katsayı $\binom{n}{j} + \binom{n}{j-1} = \binom{n+1}{j}$ olur;
- $j = n + 1$ için yalnızca ikinci toplam bir terim verir ve katsayısı $\binom{n}{n} = 1 = \binom{n+1}{n+1}$ olur.

Böylece $(a + b)^{n+1} = \sum_{j=0}^{n+1} \binom{n+1}{j} a^{n+1-j} b^j$ olur. Bu, ifadenin $n + 1$ için hâlidir. Tümevarımla ifade her $n \ge 0$ için doğrudur.
:::

## Teoremi kullanmak

::: example ex:bnt-x-plus-two ($(x + 2)^5$ ifadesini açın)
Pascal üçgeninin 5. satırı 1, 5, 10, 10, 5, 1'dir. $a = x$ ve $b = 2$ alırsak şunu buluruz:
$$ (x + 2)^5 = x^5 + 5 \cdot 2x^4 + 10 \cdot 4x^3 + 10 \cdot 8x^2 + 5 \cdot 16x + 32 = x^5 + 10x^4 + 40x^3 + 80x^2 + 80x + 32. $$
Sonucu kontrol etmek için $x = 1$ alın. Sol taraf $3^5 = 243$, sağ taraf $1 + 10 + 40 + 80 + 80 + 32 = 243$'tür.
:::

Binomda eksi işareti varsa işareti $b$'nin içine alın. O zaman negatif bir $b$'nin kuvvetleri işaret değiştirir: $k$ tek sayı olan terimler negatiftir.

::: example ex:bnt-minus ($(2x - 3)^4$ ifadesini açın)
$a = 2x$ ve $b = -3$ alın ve 1, 4, 6, 4, 1 olan 4. satırı kullanın. Şunu buluruz:
$$ (2x - 3)^4 = (2x)^4 + 4(2x)^3(-3) + 6(2x)^2(-3)^2 + 4(2x)(-3)^3 + (-3)^4 = 16x^4 - 96x^3 + 216x^2 - 216x + 81. $$
$x = 1$ ile deneyin: sol taraf $(-1)^4 = 1$, sağ taraf $16 - 96 + 216 - 216 + 81 = 1$'dir.
:::

İki özel durum o kadar sık kullanılır ki onları ayrıca yazıyoruz.

::: corollary cor:bnt-special (İki özel durum)
Her $n \ge 0$ doğal sayısı ve bütün $a$, $b$ ve $x$ sayıları için şu eşitlikler geçerlidir:
$$ (1 + x)^n = \sum_{k=0}^{n} \binom{n}{k} x^k \quad \text{ve} \quad (a - b)^n = \sum_{k=0}^{n} (-1)^k \binom{n}{k} a^{n-k} b^k. $$
:::

::: proof
@thm:bnt-binomial içinde $a = 1$ ve $b = x$ alın ve $1^{n-k} = 1$ eşitliğini kullanın. İkinci formül için $b$ yerine $-b$ koyun ve $(-b)^k = (-1)^k b^k$ eşitliğini kullanın.
:::

::: pitfall pit:bnt-whole-power (Terimin tamamının kuvvetini alın)
$(2x - 3)^4$ içinde $k = 1$ olan terim $4(2x)^3(-3)$'tür ve $(2x)^3 = 8x^3$'tür, $2x^3$ değil. Ayrıca $(-3)^3 = -27$'dir, 27 değil ve $-9$ da değil. Binomun her parçasını, sayısı ve işaretiyle birlikte, kuvvetini almadan önce parantez içine alın. Sonra bütün açılımı $x = 1$ ile deneyin.
:::

::: check chk:bnt-theorem
1. $(x + 1)^6$ ifadesini Pascal üçgeninin 6. satırıyla açın.
2. $(x - 2)^3$ ve $(3 + y)^4$ ifadelerini açın.
3. Tümevarım ispatında $(a + b)^3$ içindeki hangi iki terim toplanarak $(a + b)^4$ içindeki $6a^2 b^2$ terimini verir?
4. 2\. sorunun cevabını $x = 1$ ve $y = 1$ ile deneyin.
:::
