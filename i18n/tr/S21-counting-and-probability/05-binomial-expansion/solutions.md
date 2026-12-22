---
title: Çözümler
source: content/S21-counting-and-probability/05-binomial-expansion/solutions.md
source_hash: "97365255"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bnt-expand
1. $(a + b)^5 = a^5 + 5a^4 b + 10a^3 b^2 + 10a^2 b^3 + 5ab^4 + b^5$.
2. $baaa$, $abaa$, $aaba$ ve $aaab$. Bunlar 4 tanedir, bu yüzden katsayı 4'tür.
3. $2^6 = 64$ çarpım vardır. $a^3 b^3$ çarpımı üç tane b harfi içeren dizgilerden gelir ve bunlardan $\binom{6}{3} = 20$ tane vardır.
4. Hayır. $(x + 2)^2 = x^2 + 4x + 4$ ve bu ifade $x^2 + 4$ ifadesine ancak $4x = 0$ olduğunda, yani yalnızca $x = 0$ için eşittir.
:::

::: answer chk:bnt-theorem
1. $(x + 1)^6 = x^6 + 6x^5 + 15x^4 + 20x^3 + 15x^2 + 6x + 1$.
2. $(x - 2)^3 = x^3 - 6x^2 + 12x - 8$ ve $(3 + y)^4 = 81 + 108y + 54y^2 + 12y^3 + y^4$.
3. $a(a + b)^3$ ifadesinden gelen $a \cdot 3ab^2$ terimi ve $b(a + b)^3$ ifadesinden gelen $b \cdot 3a^2 b$ terimi. Birlikte $6a^2 b^2$ verirler. Pascal kuralı $\binom{4}{2} = \binom{3}{2} + \binom{3}{1}$ de bunu söyler.
4. $x = 1$ için: $(-1)^3 = -1$ ve $1 - 6 + 12 - 8 = -1$. $y = 1$ için: $4^4 = 256$ ve $81 + 108 + 54 + 12 + 1 = 256$.
:::

::: answer chk:bnt-terms
1. $(x + 3)^6$ açılımında $x^3$ içeren terimde $k = 3$ olur: $\binom{6}{3} \cdot 3^3 = 20 \cdot 27 = 540$. $(1 - 2x)^7$ açılımında $x^2$ içeren terimde $k = 2$ olur: $\binom{7}{2}(-2)^2 = 21 \cdot 4 = 84$.
2. Beşinci terimde $k = 4$ olur: $\binom{9}{4} a^5 (-b)^4 = 126a^5 b^4$.
3. Genel terim $\binom{6}{k} x^{6-k} \left(\frac{2}{x}\right)^k = \binom{6}{k} 2^k x^{6 - 2k}$ olur. $k = 3$ için $x$ kalmaz ve terim $20 \cdot 8 = 160$ olur.
4. $1.01^6 \approx 1 + 6 \cdot 0.01 + 15 \cdot 0.0001 = 1.0615$. Sonraki terim $20 \cdot 0.000001 = 0.00002$ olduğundan dördüncü ondalık basamak doğrudur.
5. $1$, $1 \cdot \frac{8}{1} = 8$, $8 \cdot \frac{7}{2} = 28$, $28 \cdot \frac{6}{3} = 56$, $56 \cdot \frac{5}{4} = 70$, simetriyle de 56, 28, 8, 1.
:::

::: answer chk:bnt-sums
1. $2^7 = 128$ olur. @prop:bnt-alternating gereğince çift $k$ değerleri üzerindeki toplam bunun yarısıdır: $2^6 = 64$.
2. $1 \cdot 3 + 2 \cdot 3 + 3 \cdot 1 = 12$ ve $3 \cdot 2^2 = 12$.
3. $(100 + 1)^3 = 100^3 + 3 \cdot 100^2 + 3 \cdot 100 + 1 = 1\,000\,000 + 30\,000 + 300 + 1 = 1\,030\,301$.
4. $x = 0.1$ ve $n = 20$ ile: $1.1^{20} \ge 1 + 20 \cdot 0.1 = 3$.
:::

## Alıştırmalar

::: solution exr:bnt-expand
(a) $x^4 + 4x^3 + 6x^2 + 4x + 1$. (b) $x^4 - 8x^3 + 24x^2 - 32x + 16$. (c) $32 + 80y + 80y^2 + 40y^3 + 10y^4 + y^5$. Kontrol: $x = 1$ ve $y = 1$ için toplamlar $2^4 = 16$, $(-1)^4 = 1$ ve $3^5 = 243$'tür.
:::

::: solution exr:bnt-six
6\. satır 1, 6, 15, 20, 15, 6, 1'dir. Bu yüzden $(a + b)^6 = a^6 + 6a^5 b + 15a^4 b^2 + 20a^3 b^3 + 15a^2 b^4 + 6ab^5 + b^6$ ve $(a - b)^6 = a^6 - 6a^5 b + 15a^4 b^2 - 20a^3 b^3 + 15a^2 b^4 - 6ab^5 + b^6$.
:::

::: solution exr:bnt-coefficients
(a) $x$'in kuvveti $7 - k = 4$ için $k = 3$ olur, bu yüzden katsayı $\binom{7}{3} 3^3 = 35 \cdot 27 = 945$'tir. (b) $\binom{6}{2}(-2)^2 = 15 \cdot 4 = 60$.
:::

::: solution exr:bnt-third
Üçüncü terimde $k = 2$ olur: $\binom{10}{2} x^8 (-2)^2 = 45 \cdot 4x^8 = 180x^8$.
:::

::: solution exr:bnt-estimate-two
$1.01^8 \approx 1 + 8 \cdot 0.01 + 28 \cdot 0.0001 + 56 \cdot 0.000001 = 1.082856$, yani $1.01^8 \approx 1.0829$. Sonra, $0.98^5 = (1 - 0.02)^5 \approx 1 - 5 \cdot 0.02 + 10 \cdot 0.0004 - 10 \cdot 0.000008 = 0.90392$, yani $0.98^5 \approx 0.9039$. Hesap makinesi $1.0828567\dots$ ve $0.9039208\dots$ verir.
:::

::: solution exr:bnt-hundred-one
$101^4 = (100 + 1)^4 = 100^4 + 4 \cdot 100^3 + 6 \cdot 100^2 + 4 \cdot 100 + 1 = 104\,060\,401$. Ayrıca $1001^3 = 1000^3 + 3 \cdot 1000^2 + 3 \cdot 1000 + 1 = 1\,003\,003\,001$.
:::

::: solution exr:bnt-no-x
(a) Genel terim $\binom{8}{k} x^{8-k} x^{-k} = \binom{8}{k} x^{8 - 2k}$ olur. $k = 4$ için $x$ kalmaz ve terim $\binom{8}{4} = 70$ olur. (b) Genel terim $\binom{6}{k} (2x)^{6-k} (-x^{-2})^k = (-1)^k \binom{6}{k} 2^{6-k} x^{6 - 3k}$ olur. $k = 2$ için $x$ kalmaz ve terim $15 \cdot 16 = 240$ olur.
:::

::: solution exr:bnt-plus-minus
$(a - b)^4$ açılımında $b$ ve $b^3$ içeren terimlerin işareti değişir, bu yüzden toplamda birbirini götürürler: $(a + b)^4 + (a - b)^4 = 2a^4 + 12a^2 b^2 + 2b^4$. $a = \sqrt{2}$ ve $b = 1$ ile: $2 \cdot 4 + 12 \cdot 2 + 2 = 34$.
:::

::: solution exr:bnt-find-n
(a) $\binom{n}{2} = \frac{n(n - 1)}{2} = 45$ eşitliğinden $n(n - 1) = 90 = 10 \cdot 9$ olur, yani $n = 10$. (b) $x$'in katsayısı $\binom{n}{1} \cdot 2 = 2n = 24$ olduğundan $n = 12$'dir. $x^2$'nin katsayısı $\binom{12}{2} \cdot 4 = 66 \cdot 4 = 264$'tür.
:::

::: solution exr:bnt-middle
11 terim vardır ve ortadaki altıncı terimdir, $k = 5$ ile: $\binom{10}{5} x^5 \left(-\frac{1}{x}\right)^5 = -252$.
:::

::: solution exr:bnt-largest
@prop:bnt-rise gereğince, $n = 15$ tek sayı olduğundan ortadaki iki katsayı, yani $\binom{15}{7}$ ve $\binom{15}{8}$ en büyüktür. Değerleri $\binom{15}{7} = \frac{15 \cdot 14 \cdot 13 \cdot 12 \cdot 11 \cdot 10 \cdot 9}{7!} = 6435$ olur.
:::

::: solution exr:bnt-three
Binom teoreminde $a = 1$ ve $b = 2$ alın: $3^n = (1 + 2)^n = \sum_{k=0}^{n} \binom{n}{k} 2^k$. Sayarak ispat için: her öğrenci 3 rozetten birini alır, bu yüzden $3^n$ yol vardır. Bu yolları bir kez daha, kırmızı ya da mavi rozet alan öğrencilerin kümesine göre sayın. Bu küme $k$ öğrenciden oluşuyorsa onu seçmenin $\binom{n}{k}$ yolu vardır, sonra her birine kırmızı ya da mavi vermenin $2^k$ yolu vardır. Diğer öğrenciler beyaz alır. $k$ üzerinden toplamak sol tarafı verir.
:::

::: solution exr:bnt-odd-committee
@prop:bnt-alternating gereğince $2^{10}$ alt kümenin yarısında tek sayıda eleman vardır, bu yüzden $2^9 = 512$ kurul vardır.
:::

::: hint exr:bnt-two-chairs
Bir kurul oluşturmanın ve kurulun iki farklı üyesini başkan ve sekreter olarak belirlemenin yollarını sayın.
:::

::: solution exr:bnt-two-chairs
Bir kulübün $n$ üyesi vardır. Başkanı ve sekreteri olan bir kurul seçmenin yollarını sayın. Başkan ile sekreter, kurulun iki farklı üyesidir. $k$ üyeli bir kurulda başkan için $k$, sonra sekreter için $k - 1$ seçenek vardır, bu yüzden sayı $\sum_{k=2}^{n} k(k - 1) \binom{n}{k}$ olur. Ters sırayla: başkanı $n$ yolla, sekreteri $n - 1$ yolla seçin, sonra diğer $n - 2$ üyenin her biri katılır ya da katılmaz, bu $2^{n-2}$ yol eder. Yani sayı aynı zamanda $n(n - 1) 2^{n-2}$ olur.
:::

::: hint exr:bnt-thousand
$(1 + 0.01)^{1000}$ açılımının bütün terimleri pozitiftir. İlk altısını toplayın.
:::

::: solution exr:bnt-thousand
Evet. $(1 + 0.01)^{1000}$ açılımının bütün terimleri pozitiftir, bu yüzden $1.01^{1000}$, ilk altı teriminin toplamından büyüktür. Bu toplam şudur:
$$ 1 + 1000 \cdot 0.01 + \binom{1000}{2} 0.01^2 + \binom{1000}{3} 0.01^3 + \binom{1000}{4} 0.01^4 + \binom{1000}{5} 0.01^5. $$
Terimler $1$, $10$, $49.95$, yaklaşık $166.2$, yaklaşık $414.2$ ve yaklaşık $825.0$ olur. Toplamları 1400'den fazladır. Aslında $1.01^{1000} \approx 20\,959$ olur.
:::

::: hint exr:bnt-divisible
$6 = 5 + 1$ ve $9 = 8 + 1$ yazın.
:::

::: solution exr:bnt-divisible
$6^n = (1 + 5)^n = 1 + \binom{n}{1} 5 + \binom{n}{2} 5^2 + \dots + 5^n$. Bu yüzden $6^n - 1$, her biri 5 çarpanını içeren terimlerin toplamıdır ve 5'e bölünebilir. Aynı biçimde $9^n - 1 = \binom{n}{1} 8 + \binom{n}{2} 8^2 + \dots + 8^n$ sayısı 8'e bölünebilir.
:::

::: hint exr:bnt-last-digits
$11 = 10 + 1$ ve $9 = 10 - 1$ yazın. Hangi terimler 100'ün katıdır?
:::

::: solution exr:bnt-last-digits
$11^{10} = (1 + 10)^{10} = 1 + 10 \cdot 10 + \binom{10}{2} 10^2 + \dots$ ve üçüncü terimden sonraki bütün terimler 100'ün katıdır. Bu yüzden $11^{10}$, $1 + 100$ ile 100'ün bir katının toplamıdır ve son iki rakamı 01'dir. Sonra, $9^{10} = (-1 + 10)^{10} = 1 - 10 \cdot 10 + \binom{10}{2} 10^2 - \dots$ sayısı, 1 ile 100'ün bir katının toplamıdır. Yani son iki rakamı da 01'dir. Hesap makinesi doğrular: $11^{10} = 25\,937\,424\,601$ ve $9^{10} = 3\,486\,784\,401$.
:::

::: hint exr:bnt-vandermonde
Solda $x^r$ içeren bir terim, birinci parantezdeki $x^k$ ile ikinci parantezdeki $x^{r-k}$ teriminden gelir. Son kısım için $m = n = r$ alın ve binom katsayılarının simetrisini kullanın.
:::

::: solution exr:bnt-vandermonde
@cor:bnt-special gereğince $(1 + x)^m (1 + x)^n = \left(\sum_{k} \binom{m}{k} x^k\right) \left(\sum_{j} \binom{n}{j} x^j\right)$. $x^k \cdot x^j$ çarpımı, $j = r - k$ olduğunda $x^r$ olur, bu yüzden solda $x^r$ teriminin katsayısı $\sum_{k=0}^{r} \binom{m}{k} \binom{n}{r - k}$ olur. Sağda ise $\binom{m + n}{r}$ olur. Her $x$ için eşit olan iki polinomun katsayıları aynıdır, bu yüzden iki sayı eşittir.

Sayarak ispat için $m$ kadın ve $n$ erkek arasından $r$ kişi seçin. Bunun $\binom{m + n}{r}$ yolu vardır. Kurulları kadın sayısı $k$'ye göre ayırın: kadınları seçmenin $\binom{m}{k}$ yolu ve erkekleri seçmenin $\binom{n}{r - k}$ yolu vardır. $k$ üzerinden toplamak sol tarafı verir.

$m = n = r$ ve $\binom{n}{n - k} = \binom{n}{k}$ ile formül $\sum_{k=0}^{n} \binom{n}{k}^2 = \binom{2n}{n}$ olur.
:::

::: hint exr:bnt-root-three
İki kuvveti de açın. $\sqrt{3}$'ün üssü tek sayı olan kuvvetlerini içeren terimlere ne olur?
:::

::: solution exr:bnt-root-three
Binom teoremine göre $\left(2 + \sqrt{3}\right)^n = \sum_k \binom{n}{k} 2^{n-k} \sqrt{3}^{\,k}$ ve $\left(2 - \sqrt{3}\right)^n = \sum_k \binom{n}{k} 2^{n-k} \left(-\sqrt{3}\right)^k$. İkisinin toplamında tek $k$'li terimler birbirini götürür, çift $k$'li terimler ise iki kez görünür. Çift $k$ için $\sqrt{3}^{\,k} = 3^{k/2}$ bir doğal sayıdır. Bu yüzden toplam, bir doğal sayının 2 katıdır, yani çift bir $S_n$ doğal sayısıdır.

$0 < 2 - \sqrt{3} < 1$ olduğundan $\left(2 - \sqrt{3}\right)^n$ sayısı 0 ile 1 arasındadır ve hızla küçülür. Bu yüzden $\left(2 + \sqrt{3}\right)^n = S_n - \left(2 - \sqrt{3}\right)^n$ sayısı, $S_n$ doğal sayısından biraz küçüktür. $n = 5$ için $k = 0, 2, 4$ terimleri $S_5 = 2\left(32 + 10 \cdot 8 \cdot 3 + 5 \cdot 2 \cdot 9\right) = 2 \cdot 362 = 724$ verir. Yani $\left(2 + \sqrt{3}\right)^5 \approx 723.9986$, 724'ten biraz küçüktür.
:::
