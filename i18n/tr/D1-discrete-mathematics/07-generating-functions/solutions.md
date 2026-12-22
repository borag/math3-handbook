---
title: Çözümler
source: content/D1-discrete-mathematics/07-generating-functions/solutions.md
source_hash: "fba12f57"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gf-formal
1. $a_0 b_3 + a_1 b_2 + a_2 b_1 + a_3 b_0 = -1 + 2 - 3 + 4 = 2$.
2. Bu, $(1 + x)^4$ içindeki $x^3$ katsayısıdır ve $\binom{4}{3} = 4$'tür.
3. Türev $\sum_{n \ge 1} n x^{n-1} = \sum_{n \ge 0} (n + 1) x^n$ olur ve katsayıları $1, 2, 3, \dots$ dizisidir.
:::

::: answer chk:gf-inverses
1. Burada $a_0 = 1$, $a_1 = a_2 = -1$. O zaman $b_0 = 1$, $b_1 = 1$, $b_2 = -(a_1 b_1 + a_2 b_0) = 2$ ve $b_3 = -(a_1 b_2 + a_2 b_1) = 3$. Bunlar $F_{n+1}$ Fibonacci sayılarıdır.
2. $k = 2$ ve $c = -2$ ile @eq:gf-negative-powers gereğince katsayı $(n + 1)(-2)^n$ olur.
3. $2 + x$ ve $-1$ serilerinin tersi vardır. $x + x^2$ serisinin sabit terimi 0'dır, bu yüzden tersi yoktur.
:::

::: answer chk:gf-recurrences
1. $Q(x) = 1 - 3x + 2x^2$ ve $P(x) = a_0 + (a_1 - 3a_0) x = 2 - 3x$. Basit kesirlere ayırma da $a_n = 1 + 2^n$ verir.
2. $\frac{1}{(1 - x)(1 - 2x)} = \frac{2}{1 - 2x} - \frac{1}{1 - x}$, bu yüzden katsayı $2^{n+1} - 1$'dir.
3. $\lfloor 10/2 \rfloor + 1 = 6$ yol.
:::

::: answer chk:gf-catalan
1. $C_9 = \frac{34}{10} \cdot 1430 = 4862$.
2. $UDUDUD = U \, w(L) \, D \, w(R)$ ve burada $w(L)$ boştur, $w(R) = UDUD$ olur. Yani kökün yalnızca bir sağ çocuğu vardır ve bu çocuğun da yalnızca bir sağ çocuğu vardır.
3. Beş parantezleme $(((ab)c)d)$, $((a(bc))d)$, $((ab)(cd))$, $(a((bc)d))$ ve $(a(b(cd)))$ biçimindedir. Yalnızca sağ çocukları olan ağaç $(a(b(cd)))$ parantezlemesini verir.
:::

::: answer chk:gf-partitions
1. Farklı parçalar: $7$, $6 + 1$, $5 + 2$, $4 + 3$, $4 + 2 + 1$. Tek parçalar: $7$, $5 + 1 + 1$, $3 + 3 + 1$, $3 + 1 + 1 + 1 + 1$ ve yedi tane 1 parçası. Her türden beş tane vardır.
2. 3 parçası $3 = 2 + 1$ kez geçer ve $6$ ile $3$ verir. 1 parçası iki kez geçer ve $2$ verir. Görüntü $6 + 3 + 2$'dir. Ters için $12 = 3 \cdot 4$ dört tane 3 parçası verir ve $5$ kalır: $5 + 3 + 3 + 3 + 3$.
3. $k = 1$ için yapılan turdan sonra bütün $r_m$ değerleri 1 olur. $k = 2$ için yapılan tur $m = 0, \dots, 6$ için $r_m = 1, 1, 2, 2, 3, 3, 4$ verir.
:::

::: answer chk:gf-egf
1. $E(2x) = \sum 2^n x^n/n!$ ve $E(-x) = \sum (-1)^n x^n/n!$.
2. $D_4/4! = 1 - 1 + \frac12 - \frac16 + \frac{1}{24} = \frac{9}{24}$, bu yüzden $D_4 = 9$.
3. $S(4, 2) = 2^3 - 1 = 7$.
:::

::: answer chk:gf-convergence
1. Seri $\sum x^n$'dir ve yarıçapı 1'dir.
2. Katsayıları $3^{n+1} - 2^{n+1}$'dir (@ex:gf-extra-term). Ardışık katsayıların oranları 3'e yakınsar, bu yüzden yarıçap $\frac13$'tür.
3. $\binom{1/2}{2} = \frac{\frac12 \cdot (-\frac12)}{2} = -\frac18$ ve $-\frac12 \cdot (-\frac18) \cdot 16 = 1 = C_1$.
:::

## Alıştırmalar

::: solution exr:gf-simple-series
1. $\frac{1}{1 - x^2}$.
2. $\frac{1}{1 - 3x}$.
3. $\sum (n + 1) x^n + \sum x^n = \frac{1}{(1 - x)^2} + \frac{1}{1 - x} = \frac{2 - x}{(1 - x)^2}$.
4. $\frac{x^2}{1 - x}$, yani $\frac{1}{1 - x}$ serisinin $x^2$ kadar kaydırılmışı.
5. $\frac{1}{(1 + x)^2}$, $\frac{1}{(1 - x)^2}$ içinde $x$ yerine $-x$ konularak elde edilir.
:::

::: solution exr:gf-read-coefficients
1. $5^n$.
2. $n < 3$ için $0$; $n \ge 3$ için $\frac{1}{(1 - x)^2}$ içindeki $x^{n-3}$ katsayısı, yani $n - 2$.
3. $(1 + 2x + x^2) \sum x^j$ serisinin katsayıları $n = 0$ için $1$, $n = 1$ için $1 + 2 = 3$ ve $n \ge 2$ için $1 + 2 + 1 = 4$'tür.
4. 3, $n$'yi bölüyorsa $1$, bölmüyorsa $0$.
:::

::: solution exr:gf-small-catalan
1. $C_5 = 14 + 5 + 4 + 5 + 14 = 42$, $C_6 = 42 + 14 + 10 + 10 + 14 + 42 = 132$ ve $C_7 = 132 + 42 + 28 + 25 + 28 + 42 + 132 = 429$.
2. Sol çocuğu olan bir kök $U (UD) D = UUDD$ verir. Sağ çocuğu olan bir kök $U D (UD) = UDUD$ verir.
3. Bir beşgenin üçgenlemesinde iki köşegen vardır ve bunlar bir köşede buluşur. Yani her köşe için bir üçgenleme vardır: o köşeden çıkan iki köşegen. Bu, $5 = C_3$ üçgenleme verir.
:::

::: solution exr:gf-small-partitions
1. $6$, $5 + 1$, $4 + 2$, $4 + 1 + 1$, $3 + 3$, $3 + 2 + 1$, $3 + 1 + 1 + 1$, $2 + 2 + 2$, $2 + 2 + 1 + 1$, $2 + 1 + 1 + 1 + 1$ ve altı tane 1 parçası.
2. Farklı parçalar: $6$, $5 + 1$, $4 + 2$, $3 + 2 + 1$. Tek parçalar: $5 + 1$, $3 + 3$, $3 + 1 + 1 + 1$ ve altı tane 1 parçası. Her türden dört tane vardır.
3. Bölüntüyü 2 parçalarının sayısı belirler ve bu sayı $0, 1, 2, 3$ ya da $4$'tür. Yani 5 bölüntü vardır ve $\lfloor 8/2 \rfloor + 1 = 5$.
:::

::: solution exr:gf-solve-recurrences
1. $Q(x) = 1 - 5x + 6x^2 = (1 - 2x)(1 - 3x)$ ve $P(x) = 0 + (1 - 0) x = x$. $x = (1 - 2x) - (1 - 3x)$ olduğundan $A(x) = \frac{1}{1 - 3x} - \frac{1}{1 - 2x}$ ve $a_n = 3^n - 2^n$.
2. $Q(x) = 1 - 6x + 9x^2 = (1 - 3x)^2$ ve $P(x) = 1 + (6 - 6) x = 1$. Yani $A(x) = \frac{1}{(1 - 3x)^2}$ ve $a_n = (n + 1) 3^n$. Kontrol: $a_2 = 36 - 9 = 27 = 3 \cdot 9$.
3. $A(x) - 1 = x A(x) + \frac{1}{1 - 2x} - 1$, bu yüzden $A(x) = \frac{1}{(1 - x)(1 - 2x)} = \frac{2}{1 - 2x} - \frac{1}{1 - x}$ ve $a_n = 2^{n+1} - 1$.
:::

::: solution exr:gf-change
1. @prop:gf-change gereğince $\frac{1}{(1 - x^2)(1 - x^3)}$.
2. $1 + x^2 + x^4 + \dots$ serisini $1 + x^3 + x^6 + \dots$ ile çarpın ve aynı kuvvetleri toplayın: $c_0, \dots, c_{12} = 1, 0, 1, 1, 1, 1, 2, 1, 2, 2, 2, 2, 3$.
3. 3 sentlik madenî paraların sayısına $e$ deyin. Kalan $n - 3e$ tutarı 2 sentlik madenî paralarla ödenmelidir. Bu, $n - 3e$ çiftse ve en az 0 ise tek bir yolla, aksi hâlde hiçbir yolla mümkündür.
4. 9 yol. 10 sentlik madenî paraların sayısı 0, 1 ya da 2'dir. Her seçim için kalan $r = 20, 10$ ya da $0$ tutarı 1 ve 5 sentlik madenî paralarla $\lfloor r/5 \rfloor + 1$ yolla ödenir. Bu da $5 + 3 + 1 = 9$ verir.
:::

::: solution exr:gf-sum-of-squares
1. $\frac{1}{1 - x}$ serisinin türevi $\frac{1}{(1 - x)^2}$'dir (Kısım 2), bu yüzden $\sum n x^n = \frac{x}{(1 - x)^2}$. $A = \frac{1}{1 - x}$ için $(A^k)' = k A^{k-1} A'$ kuralıyla $\frac{1}{(1 - x)^2}$ serisinin türevi $\frac{2}{(1 - x)^3}$ olur. Çarpım kuralı şunu verir:
$$ \Bigl( \frac{x}{(1 - x)^2} \Bigr)' = \frac{1}{(1 - x)^2} + \frac{2x}{(1 - x)^3} = \frac{1 + x}{(1 - x)^3} , $$
ve $x$ ile çarpmak istenen sonucu verir.
2. $1^2 + \dots + n^2$ kısmi toplamlarının serisi $\frac{x + x^2}{(1 - x)^4}$'tür. $k = 4$ ile @eq:gf-negative-powers gereğince $x^n$ katsayısı $\binom{n + 2}{3} + \binom{n + 1}{3} = \frac{(n + 1) n}{6} \bigl( (n + 2) + (n - 1) \bigr) = \frac{n (n + 1)(2n + 1)}{6}$'dır.
:::

::: solution exr:gf-egf-basics
1. $E(2x)$; $\sum n \frac{x^n}{n!} = \sum_{n \ge 1} \frac{x^n}{(n - 1)!} = x E(x)$; ve $\sum (n + 1)! \frac{x^n}{n!} = \sum (n + 1) x^n = \frac{1}{(1 - x)^2}$.
2. Bir kelime, $a$ harflerinin konumlarının $S$ kümesiyle ve diğer konumlardaki $\{b, c\}$ üzerinde bir kelimeyle belirlenir. $S$ üzerinde, $\lvert S \rvert$ çiftse bir yapı vardır, değilse hiç yoktur. Serisi $\sum_{m \text{ çift}} \frac{x^m}{m!} = \frac{E(x) + E(-x)}{2}$'dir. Geri kalan konumlarda $2^m$ kelime vardır ve serisi $E(2x)$'tir. @prop:gf-binomial-convolution ve @prop:gf-exp-add gereğince çarpım $\frac{E(3x) + E(x)}{2}$ olur, bu yüzden $w_n = \frac{3^n + 1}{2}$.
:::

::: solution exr:gf-partitions-compute
`examples/D1/partitions` paketinde iki yol da vardır: `ByParts` @alg:partition-numbers algoritmasıdır, `Pentagonal` ise indirgeme bağıntısıdır. Paketin `TestAgree` testi, ikisinin $n \le 1000$ için uyuştuğunu ve $p(1000) = 24061467864032622473692149727991$ olduğunu kontrol eder. Beşgen indirgeme bağıntısı her $n$ için daha önceki yaklaşık $2\sqrt{2n/3}$ değeri kullanır, bu yüzden toplam yaklaşık $n^{3/2}$ toplama yapar. @alg:partition-numbers algoritmasında bu sayı $n^2/2$'dir. Yani büyük $n$ için daha hızlı olan yöntem budur.

1. İkisi uyuşur. Bütün $n \le 1000$ için `ByParts` büyük tam sayılarla yaklaşık $5 \cdot 10^5$ toplama, `Pentagonal` yaklaşık $3.5 \cdot 10^4$ toplama yapar. Çalışma süreleri bu sayıları izler.
2. $p(405)$ işaretli 64 bitlik bir tam sayıya sığar ve $p(406) > 2^{63} - 1$ olur, bu yüzden $n = 406$.
3. Kontrol başarılı olur: $p(4) = 5$, $p(9) = 30$, $p(14) = 135$ ve böyle $p(999)$'a kadar.
4. @alg:partition-numbers algoritmasındaki, $m$ değeri $n$'den $k$'ye inerken $r_m = r_m + r_{m-k}$ yapan döngü $1 + x^k$ ile çarpar. 100'ün parçaları birbirinden farklı olan 444793 bölüntüsü vardır.
:::

::: solution exr:gf-catalan-lean
```lean
example (n : ℕ) : catalan n = n.centralBinom / (n + 1) :=
  catalan_eq_centralBinom_div n

example : catalan 4 = 14 := by
  rw [catalan_eq_centralBinom_div]
  decide

example (n : ℕ) : (n + 1) * catalan n = n.centralBinom :=
  succ_mul_catalan_eq_centralBinom n
```
Madde 2 için $\binom{8}{4} = 70$ ve $70 / 5 = 14$. Madde 3 için son teorem, $n + 1$ sayısının $\binom{2n}{n}$'yi böldüğünü ve bölümün `catalan n` olduğunu söyler. Yani doğal sayılarda bölmenin kalanı 0'dır ve sonuç, @eq:gf-catalan-formula içindeki rasyonel sayılarda bölmeyle aynıdır.
:::

::: solution exr:gf-catalan-binomial
$m \ge 1$ için şu eşitlik geçerlidir:
$$ \binom{1/2}{m} = \frac{\frac12 \bigl( \frac12 - 1 \bigr) \cdots \bigl( \frac12 - m + 1 \bigr)}{m!} = \frac{(-1)^{m-1} \cdot 1 \cdot 3 \cdots (2m - 3)}{2^m \, m!} = \frac{(-1)^{m-1} (2m - 2)!}{2^{2m-1} \, m! \, (m - 1)!} , $$
çünkü $1 \cdot 3 \cdots (2m - 3) = \frac{(2m - 2)!}{2 \cdot 4 \cdots (2m - 2)} = \frac{(2m - 2)!}{2^{m-1} (m - 1)!}$. $m = n + 1$ koyun:
$$ -\frac12 \binom{1/2}{n+1} (-4)^{n+1} = -\frac12 \cdot \frac{(-1)^n (2n)!}{2^{2n+1} (n + 1)! \, n!} \cdot (-1)^{n+1} 2^{2n+2} = \frac{(2n)!}{(n + 1)! \, n!} . $$
İşaretler $(-1)^{2n+2} = 1$ verir ve 2'nin kuvvetleri sadeleşir.
:::

::: hint exr:gf-central-binomial
1. $\binom{2n+2}{n+1} / \binom{2n}{n}$ oranı $\frac{2(2n + 1)}{n + 1}$'dir. İki yandaki $x^n$ katsayılarını karşılaştırın.
2. Türev $-4B^2 + 2(1 - 4x) B B'$ olur; madde 1'i kullanın. Türevi 0 olan bir seri, sabit terimine eşittir; burada bu terim 1'dir. Sonra $1 - 4x$'e bölün.
3. $B(x)^2$ ve $\frac{1}{1 - 4x}$ içindeki $x^n$ katsayılarını karşılaştırın.
:::

::: hint exr:gf-motzkin
1. Boş olmayan bir yol, ya yatay bir adımla ve ardından uzunluğu $n - 1$ olan bir yolla başlar ya da yukarı bir adımla başlar. İkinci durumda, @prop:gf-dyck-count ispatındaki gibi eksene ilk dönüşte kesin.
2. Madde 1'den $x^2 M^2 = (1 - x) M - 1$ çıkar. $D^2$ içinden $x^4 M^2$ terimini atmak için bunu kullanın.
3. $D^2$'nin türevini alın ve $D$ ile çarpın: $(1 - 2x - 3x^2) D' = -(1 + 3x) D$. Burada $d_0 = 1$, $d_1 = -1$ ve $n \ge 2$ için $d_n = -2 M_{n-2}$. Değerler $1, 1, 2, 4, 9, 21, 51$'dir.
:::

::: hint exr:gf-glaisher-three
1. @thm:odd-equals-distinct ispatındaki gibi parçalar için bir $K$ sınırı alarak, $3 \mid k$ olan $1 - x^k$ çarpanlarını sadeleştirin.
2. Her pozitif tam sayı, $3 \nmid m$ olacak biçimde tek bir yolla $m \cdot 3^j$ olarak yazılır. $m$ parçalarının sayısını 3 tabanında yazın ve bir $e_j \in \{0, 1, 2\}$ basamağını $e_j$ tane $m \cdot 3^j$ parçasına çevirin.
3. Her türden yedi tane vardır. 3'e bölünen parçası olmayanlar: $5 + 1$, $4 + 2$, $4 + 1 + 1$, $2 + 2 + 2$, $2 + 2 + 1 + 1$, $2 + 1 + 1 + 1 + 1$, altı tane 1 parçası. Hiçbir parçası üç kez geçmeyenler: $6$, $5 + 1$, $4 + 2$, $4 + 1 + 1$, $3 + 3$, $3 + 2 + 1$, $2 + 2 + 1 + 1$.
:::

::: hint exr:gf-involutions
1. Ya $\sigma(n) = n$ olur ya da $\sigma$, $n$ ile diğer $n - 1$ sayıdan birinin yerini değiştirir.
2. $\hat{T}'$ içindeki $x^n/n!$ katsayısı $t_{n+1}$, $(1 + x) \hat{T}$ içindeki ise $t_n + n t_{n-1}$'dir.
3. $\sum \frac{x^{2k}}{2^k k!}$ serisinin türevi, aynı serinin $x$ katıdır. $G' = (1 + x) G$ denklemi $G$'nin her katsayısını önceki katsayılardan belirler ve $G$ ile $\hat{T}$'nin sabit terimi aynıdır, yani 1'dir.
4. @prop:gf-binomial-convolution önermesini kullanın. $2k$ noktayı $k$ çifte ayırmanın yol sayısı $\frac{(2k)!}{2^k k!}$'dir.
:::

::: hint exr:gf-sicherman
Yüzleri $f_1, \dots, f_6$ olan bir zarın serisi $x^{f_1} + \dots + x^{f_6}$'dır ve çift için $x^2 (1 + x)^2 (1 + x + x^2)^2 (1 - x + x^2)^2$ çarpımı gerekir. Yüzleri pozitif olduğundan her zarda $x$ çarpanı vardır ve $x = 1$ için değeri 6'dır. $1 + x$, $1 + x + x^2$ ve $1 - x + x^2$ çarpanları $x = 1$ için sırasıyla 2, 3 ve 1 değerlerini alır. Bu yüzden her zar bir $1 + x$ ve bir $1 + x + x^2$ çarpanı alır. İki $1 - x + x^2$ çarpanını da aynı zara koyun: yüzler $1, 2, 2, 3, 3, 4$ ve $1, 3, 4, 5, 6, 8$ olur.
:::

::: hint exr:gf-bell-egf
1. $B_n = \sum_k S(n, k)$ ve $x^n$ katsayısına yalnızca $k \le n$ olanlar katkı yapar.
2. $E' = E$, bu yüzden $\frac{(E - 1)^k}{k!}$ serisinin türevi $\frac{(E - 1)^{k-1}}{(k - 1)!} E$'dir. Toplamın her katsayısı sonlu bir toplamdır, bu yüzden toplamın türevi terim terim alınabilir.
3. $x^n/n!$ katsayılarını @prop:gf-binomial-convolution ile karşılaştırın. Değerler $1, 1, 2, 5, 15, 52, 203$'tür. Sayma ispatı için $k$, $[n]$ içinde $n + 1$'in bloğunda olmayan elemanların sayısı olsun.
:::

::: hint exr:gf-partition-radius
1. Her çarpan, pozitif terimli bir geometrik seridir. $K$ serinin çarpımı $\sum_m p_{\le K}(m) x^m$ olur ve $p_{\le K}(n) = p(n)$.
2. $-\ln(1 - t) = \sum_{m \ge 1} \frac{t^m}{m} \le \sum_{m \ge 1} t^m$.
3. Madde 1'deki çarpımın logaritmasını alın ve $1 - x^k \ge 1 - x$ eşitsizliğini kullanın.
4. $n$. dereceden kökü alın, $n \to \infty$ yapın ve sonra $x \to 1$ yapın. Cauchy-Hadamard formülü (@thm:cauchy-hadamard) yarıçapın en az 1 olduğunu verir, $p(n) \ge 1$ ise en çok 1 olduğunu verir.
:::

::: hint exr:gf-pentagonal
1. $\prod_{k \le K} (1 - x^k)$ çarpımını açın: her terim, farklı parçalardan oluşan bir küme seçer ve işareti $(-1)$'in parça sayısı kadar kuvvetidir.
2. Dönüşüm en küçük parçayı taşırsa yeni merdiven en az $s$ uzunluğundadır, bu yüzden ters dönüşüm onu yine kaldırır. $s \le \sigma$ ve $s > \sigma$ durumlarını birbirine karşı kontrol edin.
3. Merdiven en küçük parçayı içerdiğinde ve $s = \sigma$ ya da $s = \sigma + 1$ olduğunda dönüşüm işlemez. $j$ parçayla bu bölüntüler $(2j - 1) + \dots + j = \frac{j(3j - 1)}{2}$ ve $2j + \dots + (j + 1) = \frac{j(3j + 1)}{2}$'dir.
4. İki tarafın çarpımı 1'dir. $n \ge 1$ için $x^n$ katsayılarını karşılaştırın.
:::
