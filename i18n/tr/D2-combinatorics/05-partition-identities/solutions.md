---
title: Çözümler
source: content/D2-combinatorics/05-partition-identities/solutions.md
source_hash: "b55a2141"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ptid-generating-functions
1. $\lambda_3 = 3 \ge 3$ ve $\lambda_4 = 3 < 4$ olduğundan Durfee karesinin kenarı 3'tür. Sağında $6 - 3$ ve $4 - 3$ hücre vardır, yani $3 + 1$ bölüntüsü. Altında $3 + 1$ parçaları vardır.
2. $d = 1$ terimi $q/(1 - q)^2$'dir ve $q^5$'in katsayısı 5'tir. $d = 2$ terimi $q^4/(q)_2^2$'dir ve $1/(q)_2^2 = 1 + 2q + \dots$ olduğundan katsayı 2'dir. Toplam $7 = p(5)$ olur.
3. Parçalar $1, 4, 7, \dots$ olduğundan seri $\prod_{n \ge 0} 1/(1 - q^{3n+1}) = 1/(q; q^3)_\infty$ olur.
:::

::: answer chk:ptid-bijections
1. 3 parçası $4 = 2^2$ kez geçer ve 12 olur, bu yüzden $G_2$ sonuç olarak $12 + 1$ verir. 2 parçası $4 = 1 + 1 \cdot 3$ kez geçer, bu yüzden $G_3$ sonuç olarak $6 + 2$ verir.
2. Burada $\ell = 3$, $m_1 = 1$ ve $\ell_3 = 3$ olduğundan $d_1 = 4$ ve $d_2 = 3$ bulunur. Kalan $1 + 1$ olur ve $d_3 = 2$ verir. $4 + 3 + 2$ görüntüsünün bir öbeği vardır, $3 + 3 + 3$ bölüntüsünün ise bir farklı parçası vardır.
3. Burada $S(\lambda^-) = 3$ olduğundan $\lambda^- = 1 + 1 + 1$ bölüntüsünün 3 parçası vardır. Sonra $m_1 = 4 - 3 = 1$ olur ve $\lambda$ bölüntüsünün $5 - 4 - 1 = 0$ tane 1 parçası vardır. Yani $\lambda = 3 + 3 + 3 + 3$.
:::

::: answer chk:ptid-pentagonal
1. İşaretlerle: $0 (+)$, $1, 2 (-)$, $5, 7 (+)$, $12, 15 (-)$, $22, 26 (+)$, $35, 40 (-)$.
2. $9 + 8 + 7 + 2$ için $s = 2 \le t = 3$ olduğundan A hamlesi $10 + 9 + 7$ verir. Orada $s = 7 > t = 2$ olduğundan B hamlesi $9 + 8 + 7 + 2$ bölüntüsünü geri verir.
3. $22 = 4 \cdot 11/2$ ve $k = 4$ olduğundan sabit nokta $7 + 6 + 5 + 4$ olur ve işareti $(-1)^4 = +1$ olur.
:::

::: answer chk:ptid-recurrence
1. $p(13) = p(12) + p(11) - p(8) - p(6) + p(1) = 77 + 56 - 22 - 11 + 1 = 101$.
2. 100'e kadar olan pozitif genelleştirilmiş beşgen sayılar $k = 1, \dots, 8$ için $k(3k \mp 1)/2$ sayılarıdır ve sonuncusu $100 = 8 \cdot 25/2$ olur. Yani 16 terim vardır.
3. $\sigma(13) = \sigma(12) + \sigma(11) - \sigma(8) - \sigma(6) + \sigma(1) = 28 + 12 - 15 - 12 + 1 = 14 = 1 + 13$.
:::

::: answer chk:ptid-triple-product
1. Burada $a = 2$, $b = 1$ ve $k = 1$ olur. Sonra $\alpha = (3 - 2, 1 - 1) = (1)$ ve $\beta = (0)$ bulunur. Dikdörtgen 2 hücreli tek bir satırdır ve $\alpha' = (1)$ altına gelir: $\lambda = 2 + 1$. Ağırlık $4 = 3 + 1 \cdot 2/2$ olur.
2. $f(1) = 2$, $f(2) = -1$ ve $f(3) = -3$ olduğundan $b = 2$ ve $a = 1$ bulunur. Sonra $\beta = (2, 0)$, $B = \{3, 0\}$ olur ve $\alpha$ boştur, $A = \{1\}$. Kontrol edin: $1 + 3 + 0 = 4 = |\lambda| + 0$.
3. $(q; q)_\infty / (-q; q)_\infty = 1 - 2q + 2q^4 + \dots$ olur ve @eq:ptid-gauss eşitliğinin söylediği gibi $q^2$ ve $q^3$ katsayıları sıfırdır.
:::

::: answer chk:ptid-rogers-ramanujan
1. Parçaları arasındaki fark en az 2 olanlar: $10$, $9 + 1$, $8 + 2$, $7 + 3$, $6 + 4$, $6 + 3 + 1$. Parçaları $\{1, 4, 6, 9\}$ kümesinden olanlar: $9 + 1$, $6 + 4$, $6 + 1 + 1 + 1 + 1$, $4 + 4 + 1 + 1$, altı tane 1 ile $4$ ve on tane 1. Her birinden altı tane vardır.
2. Parçaları en az 2 olan ve parçaları arasındaki fark en az 2 olanlar: $10$, $8 + 2$, $7 + 3$, $6 + 4$. Parçaları $\{2, 3, 7, 8\}$ kümesinden olanlar: $8 + 2$, $7 + 3$, $3 + 3 + 2 + 2$, $2 + 2 + 2 + 2 + 2$. Her birinden dört tane vardır.
3. $k = 1$ terimi 1 verir, $k = 2$ terimi 5'in parçaları en çok 2 olan 3 bölüntüsünü verir ve $k = 3$ terimi 1 verir. Toplam 5 olur.
:::

## Alıştırmalar

::: solution exr:ptid-partitions-of-seven
1. Parçaları birbirinden farklı olanlar: $7$, $6 + 1$, $5 + 2$, $4 + 3$, $4 + 2 + 1$. Bütün parçaları tek sayı olanlar: $7$, $5 + 1 + 1$, $3 + 3 + 1$, $3 + 1 + 1 + 1 + 1$ ve yedi tane 1.
2. $G_2$ bunları $7$, $5 + 2$, $6 + 1$, $4 + 3$, $4 + 2 + 1$ bölüntülerine gönderir. Sylvester dönüşümü bunları $4 + 3$, $5 + 2$, $4 + 2 + 1$, $6 + 1$, $7$ bölüntülerine gönderir. İkisi $5 + 1 + 1$ üzerinde aynı sonucu verir.
3. $4 + 3$, $5 + 2$, $4 + 2 + 1$, $6 + 1$, $7$ görüntülerinin öbek sayıları $1, 2, 2, 2, 1$'dir ve bölüntülerin farklı parça sayıları $1, 2, 2, 2, 1$'dir.
:::

::: solution exr:ptid-small-numbers
1. $p(0), \dots, p(15) = 1, 1, 2, 3, 5, 7, 11, 15, 22, 30, 42, 56, 77, 101, 135, 176$.
2. `Numbers(15)` aynı listeyi verir.
3. $p(m)$ değeri, $m$'ye kadar olan her pozitif genelleştirilmiş beşgen sayı için bir terim içerir. $m = 1, \dots, 15$ için bu terim sayıları $1, 2, 2, 2, 3, 3, 4, 4, 4, 4, 4, 5, 5, 5, 6$'dır ve toplamları 54'tür. Yani madde 1 için $54 - 15 = 39$ toplama ve çıkarma gerekir. @alg:partition-numbers algoritması $15 + 14 + \dots + 1 = 120$ toplama yapar.
:::

::: solution exr:ptid-durfee-small
1. Kenarlar 2, 4, 1 ve 2'dir.
2. $d = 2$ olan bölüntüler, 4 hücreli bir kare, en çok 2 parçalı bir $\alpha$ bölüntüsü ve parçaları en çok 2 olan bir $\beta$ bölüntüsünden oluşur ve $|\alpha| + |\beta| = 5$ olur. Bir $m$ sayısının her türden $\lfloor m/2 \rfloor + 1$ bölüntüsü vardır, bu yüzden sayı $c = 1, 1, 2, 2, 3, 3$ ile $\sum_{m=0}^{5} c_m c_{5-m}$ olur ve bu $3 + 3 + 4 + 4 + 3 + 3 = 20$ eder.
:::

::: solution exr:ptid-at-most-k
1. Eşlenik alarak parçaları en çok 2 olan bölüntüleri sayın. Böyle bir bölüntü, 2 parçalarının sayısı $j$ ile belirlenir ve $0 \le j \le \lfloor n/2 \rfloor$ olur.
2. $p_{\le 3}(0), \dots, p_{\le 3}(12) = 1, 1, 2, 3, 4, 5, 7, 8, 10, 12, 14, 16, 19$.
3. $(n + 3)^2/12$ değerleri $0.75, 1.33, 2.08, 3, 4.08, 5.33, 6.75, 8.33, 10.08, 12, 14.08, 16.33, 18.75$'tir ve en yakın tam sayılar madde 2'deki değerlerdir.
:::

::: solution exr:ptid-twice
1. Bu, $k = 3$ için @prop:ptid-k-regular önermesidir.
2. Hiçbir parçası ikiden çok kez geçmeyenler: $6$, $5 + 1$, $4 + 2$, $4 + 1 + 1$, $3 + 3$, $3 + 2 + 1$, $2 + 2 + 1 + 1$. 3'e bölünen parçası olmayanlar: $5 + 1$, $4 + 2$, $4 + 1 + 1$, $2 + 2 + 2$, $2 + 2 + 1 + 1$, $2 + 1 + 1 + 1 + 1$ ve altı tane 1. $G_3$ dönüşümü birinciyi, ikinciyi, üçüncüyü ve beşinciyi sabit bırakır; $2 + 2 + 2 \mapsto 6$, $2 + 1 + 1 + 1 + 1 \mapsto 3 + 2 + 1$ ve altı tane 1'i $3 + 3$ bölüntüsüne gönderir.
3. $\prod_{j \ge 1} (1 + q^j + q^{2j}) = (q^3; q^3)_\infty / (q; q)_\infty$.
:::

::: solution exr:ptid-franklin-twelve
1. $12$, $11 + 1$, $10 + 2$, $9 + 3$, $9 + 2 + 1$, $8 + 4$, $8 + 3 + 1$, $7 + 5$, $7 + 4 + 1$, $7 + 3 + 2$, $6 + 5 + 1$, $6 + 4 + 2$, $6 + 3 + 2 + 1$, $5 + 4 + 3$, $5 + 4 + 2 + 1$.
2. Çiftler $12 \leftrightarrow 11 + 1$, $10 + 2 \leftrightarrow 9 + 2 + 1$, $9 + 3 \leftrightarrow 8 + 3 + 1$, $8 + 4 \leftrightarrow 7 + 4 + 1$, $7 + 5 \leftrightarrow 6 + 5 + 1$, $7 + 3 + 2 \leftrightarrow 6 + 3 + 2 + 1$ ve $6 + 4 + 2 \leftrightarrow 5 + 4 + 2 + 1$'dir. Sabit nokta $5 + 4 + 3$'tür.
3. Sabit noktanın 3 parçası vardır ve işareti $-1$'dir. $12 = 3 \cdot 8/2$ ve $k = 3$ olduğundan $q^{12}$ katsayısı $(-1)^3 = -1$ olur.
:::

::: solution exr:ptid-sigma-small
1. $\sigma(0)$ olan bir terim için $[n]$ yazın ve bunu $n$ diye okuyun. O zaman $\sigma(1) = [1] = 1$, $\sigma(2) = \sigma(1) + [2] = 3$, $\sigma(3) = 3 + 1 = 4$, $\sigma(4) = 4 + 3 = 7$, $\sigma(5) = 7 + 4 - [5] = 6$, $\sigma(6) = 6 + 7 - 1 = 12$, $\sigma(7) = 12 + 6 - 3 - [7] = 8$, $\sigma(8) = 8 + 12 - 4 - 1 = 15$, $\sigma(9) = 15 + 8 - 7 - 3 = 13$, $\sigma(10) = 13 + 15 - 6 - 4 = 18$.
2. Örneğin 10'un bölenleri $1, 2, 5, 10$'dur ve toplamları 18'dir.
3. Program, $p$ yerine $\sigma$ koyarak @alg:ptid-euler-recurrence algoritmasını izler. $g = m$ olan bir terim $\pm m$ ekler.
:::

::: solution exr:ptid-pentagonal-dots
1. $n = k(3k - 1)/2$ için $24n + 1 = 36k^2 - 12k + 1 = (6k - 1)^2$ olur. Tersine, $24n + 1 = m^2$ ise $m$ sayısı 6 ile aralarında asaldır, yani $m \equiv \pm 1 \pmod 6$ olur. $k$ bir tam sayı olmak üzere $m = 6k - 1$ ya da $m = -(6k - 1)$ yazın ve $n$ için çözün.
2. $24 \cdot 70 + 1 = 41^2$ ve $41 = 6 \cdot 7 - 1$ olduğundan $70$ için $k = 7$ olur. $24 \cdot 80 + 1 = 1921$ bir kare değildir. $24 \cdot 100 + 1 = 49^2$ ve $-49 = 6 \cdot (-8) - 1$ olduğundan $100$ için $k = -8$ olur.
3. $k$ indisli beşgen, bir önceki beşgenle iki kenarı paylaşır. Üç yeni kenarının her birinde $k$ nokta vardır ve iki köşe ortaktır, bu yüzden $3k - 2$ nokta ekler.
:::

::: hint exr:ptid-franklin-full
1. En büyük $t$ parça bir öbek oluşturur ve sonraki parça, öbeğin sonundan en az 2 aşağıdadır. Bu yüzden her biri bir hücre kaybedince farklı kalırlar. $t < r$ ise taban $s$ değişmez ve $t < s$ olur. $t = r$ ise taban $s - 1$ olur ve $s = t + 1$ durumu dışlandığından $t < s - 1$ olur. Kısaltılmış $t$ parça yine bir öbek oluşturur, bu yüzden eğim en az $t$ olur.
2. $\mu$ bölüntüsünün tabanı $t$'dir, eğimi en az $t$'dir ve $\mu$ bölüntüsünün $r + 1 > t$ parçası vardır. Bu yüzden A hamlesi uygulanır. Bu hamle $t$ parçasını kaldırır ve en büyük $t$ parçanın her birine 1 ekler.
3. Metindeki A hamlesi durumunun ispatıyla birleştirin, sonra @thm:ptid-pentagonal ispatını tekrarlayın.
:::

::: hint exr:ptid-gauss
1. @cor:ptid-gauss-identities ispatını izleyin ve yerine koymaları @thm:ptid-triple-product ispatındaki gibi gerekçelendirin.
2. Çarpımı $(q; q)_\infty (q; q^2)_\infty$ olarak yazın. $q^n$ katsayısı, $\lambda$'nın parçaları birbirinden farklı, $\mu$'nün parçaları birbirinden farklı tek sayılar ve $|\lambda| + |\mu| = n$ olan $(\lambda, \mu)$ çiftlerini $(-1)^{\ell(\lambda) + \ell(\mu)}$ işaretiyle sayar.
3. $1 + q^0$ çarpanı 2 olduğundan sol taraf $2 \prod (1 - q^{2n})(1 + q^{2n})^2$ olur. Sağ taraf $2 \sum_{k \ge 0} q^{k(k+1)}$ olur. Sonra $(q^2; q^2)_\infty (-q^2; q^2)_\infty = (q^4; q^4)_\infty$ ve $(-q^2; q^2)_\infty = 1/(q^2; q^4)_\infty$ eşitliklerini kullanın.
:::

::: hint exr:ptid-sylvester-bijection
1. $r = 1$ ise $d_1$ tane 1 parçası alın. Aksi hâlde $(d_3, \dots, d_r)$ değerlerinden $\ell^-$ parçalı $\lambda^-$ bölüntüsünü kurun ve $m_1 = d_2 - \ell^-$ ile $d_1 - d_2 - 1$ tane 1 parçası koyun. $d_2 - d_3 \ge 1$ olduğundan $m_1 \ge 1$ ve $2m_1 + 1 \ge \lambda^-_1 + 2$ olduğunu gösterin.
2. Madde 1, $S$'nin tersini verir; bu yüzden $S$ hiçbir sayıma başvurmadan bir eşlemedir.
3. @thm:ptid-sylvester gereğince bunlar bir farklı parçası olan bölüntülerdir, yani $2m + 1$ parçasının $j$ kez geçtiği bölüntülerdir.
:::

::: hint exr:ptid-self-conjugate
1. Karenin sağındaki ve altındaki bölgeler birbirinin eşleniğidir. Sağdaki bölge, en çok $d$ parçalı herhangi bir bölüntüdür ve iki bölgenin toplam büyüklüğü onun büyüklüğünün iki katıdır.
2. Simetrik kancaları soymak, birbirinden farklı ve tek sayı olan parçalar verir. Parçaları birbirinden farklı tek sayılar olan bölüntülerin serisi $\prod_{j \ge 1} (1 + q^{2j - 1})$'dir.
3. $n = 0, \dots, 12$ için sayılar $1, 1, 0, 1, 1, 1, 1, 1, 2, 2, 2, 2, 3$'tür.
:::

::: hint exr:ptid-durfee-rectangle
1. Dikdörtgenin sağındaki hücreler en çok $b$ parçalı bir bölüntü oluşturur ve altındaki hücrelerin parçaları en çok $b + k$'dir.
2. Wright'ın $b$ değeri $\lambda_b \ge b + k$ ve $\lambda_{b+1} < b + 1 + k$ koşullarını sağlar. Bu, $b$ satırlı dikdörtgenin sığdığını, $b + 1$ satırlının sığmadığını söyler.
3. İki taraf da $1, 1, 2, 3, 5, 7, 11, 15, 22, 30, 42$ verir.
:::

::: hint exr:ptid-no-part-one
1. $(q; q)_\infty$ içinden $1 - q$ çarpanını çıkarın.
2. @eq:ptid-pentagonal eşitliğini $1/(1 - q) = 1 + q + q^2 + \dots$ ile çarpın. Böylece $c_n$, $n$'ye kadar olan genelleştirilmiş beşgen sayıların işaretlerinin toplamı olur. İşaretler $+, -, -, +, +, \dots$ biçiminde çiftler hâlinde gelir.
3. B hamlesi $t$ parçasını ekler ve bu parça yalnızca $t = 1$ iken 1'dir. Yani bunlar $s > t = 1$ olan bölüntülerdir, yani $\lambda_1 - \lambda_2 \ge 2$ olan ya da yalnızca bir parçası olan bölüntülerdir, sabit nokta $2$ hariç.
:::

::: hint exr:ptid-wright-proof
1. $f(r) = \lambda_r - r$ ifadesinin kesin azaldığını kullanın, @lem:ptid-wright ispatındaki gibi.
2. $k = 0$ için dikdörtgen Durfee karesidir. $i \le d$ satırında $d + \beta_i$ hücre vardır, bu yüzden $(i, i)$'nin sağında $d + \beta_i - i = B_i$ hücre bulunur. Sütunlar için de $\alpha$ ile aynısı geçerlidir.
3. $1 + x^{-1} q^0$ çarpanı sıfır olur ve sağ tarafta $k$ ve $-1 - k$ terimleri birbirini götürür.
:::

::: hint exr:ptid-sudler
1. Çarpanlar, pozitif tek sayılardan oluşan $A$ ve $B$ adlı iki küme verir ve ağırlık $x^{|A| - |B|} q^{\Sigma A + \Sigma B}$ olur.
2. $A$ kümesini $\{(a + 1)/2\}$ kümesine, $B$ kümesini $\{(b - 1)/2\}$ kümesine eşleyin, @lem:ptid-wright lemmasını uygulayın ve sonucun parçalarını ikiyle çarpın.
3. [@sudler1966] kaynağına bakın.
:::

::: hint exr:ptid-rogers
1. $F(x) - F(xq) = \sum_{k \ge 1} x^k q^{k^2} (1 - q^k)/(q)_k$ olur ve $(1 - q^k)/(q)_k = 1/(q)_{k-1}$ eşitliği geçerlidir. $k = j + 1$ koyun.
2. $x = 1$ koyun. $q F(q^2)$ serisi, parçaları arasındaki fark en az 2 olan ve 1 parçasını içeren bölüntüleri sayar. 1 parçasını çıkarın; kalan bölüntünün parçaları en az 3'tür ve aralarındaki fark en az 2'dir.
3. $n = 500$ için sayılar $11\,484\,904\,926\,075$ ve $7\,147\,613\,403\,419$'dur ve hesaptaki en büyük sayı $2^{63}$'ün altındadır, bu yüzden 64 bit yeter.
:::

::: hint exr:ptid-macmahon-mod-six
1. $j$ parçasının çarpanı $1 + q^{2j} + q^{3j} + \dots = (1 - q^j + q^{2j})/(1 - q^j)$ olur ve $1 - q^j + q^{2j} = (1 + q^{3j})/(1 + q^j)$ eşitliği geçerlidir. Çarpımı $(q; q)_\infty (-q; q)_\infty = (q^2; q^2)_\infty$ ve $(-q^3; q^3)_\infty = (q^6; q^6)_\infty / (q^3; q^3)_\infty$ eşitlikleriyle sadeleştirin.
2. $n = 0, \dots, 12$ için sayılar $1, 0, 1, 1, 2, 1, 4, 2, 6, 5, 9, 7, 16$'dır.
3. [@pak2006] kaynağına bakın.
:::
