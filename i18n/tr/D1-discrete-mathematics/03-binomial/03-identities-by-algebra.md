---
title: Binom teoremiyle özdeşlikler
source: content/D1-discrete-mathematics/03-binomial/03-identities-by-algebra.md
source_hash: "83338087"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\binom{n}{k}$ sayısının üçüncü okunuşu onu bir katsayı olarak okumaktır. Bir binom katsayısı bir polinomun içine yerleştiğinde cebirin araçları ona uygulanabilir: $x$ yerine değerler koyabilir, polinomları çarpabilir ve türev alabiliriz. Bu araçların her biri, polinomlar arasındaki tek bir özdeşliği sayılar arasındaki birçok özdeşliğe dönüştürür.

## $(1 + x)^n$ açılımı

::: proposition prop:bin-expansion ($1 + x$ kuvvetinin açılımı)
Her $n \ge 0$ için, $x$ cinsinden polinomlar olarak,
$$ (1 + x)^n = \sum_{k=0}^{n} \binom{n}{k} x^k . $$ {#eq:bin-expansion}
:::

::: proof
$(1 + x)^n$ ifadesini, 1'den $n$'ye numaralanmış $n$ tane $(1 + x)$ çarpanının çarpımı olarak yazın ve çarpımı açın. Çarpımın her terimi her çarpandan ya 1'i ya da $x$'i seçer. Bu yüzden terimler $[n]$ kümesinin $S$ alt kümeleriyle eşleşir; burada $S$, $x$ veren çarpanların kümesidir. $S$'nin terimi $x^{\lvert S \rvert}$'dir. Böylece $x^k$'nin katsayısı, $[n]$ kümesinin $k$ elemanlı alt kümelerinin sayısıdır ve bu sayı @thm:choose-counts-subsets gereğince $\binom{n}{k}$'dir.
:::

::: lean prop:bin-expansion
:::

Bu, F1 Bölüm 7'deki binom teoremi için $a = x$, $b = 1$ durumudur; aynı zamanda @thm:sel-multinomial-theorem içindeki multinom teoreminin iki harfli durumudur. Buradaki ispat sayarak yapılır; F1'deki ispat tümevarım ve Pascal kuralıyla yapılır. Hangi yolla olursa olsun @eq:bin-expansion bir polinom özdeşliğidir; bu yüzden her $x$ gerçek sayısı için geçerlidir, ayrıca çarpmanın değişmeli olduğu her ortamdaki $x$ için de geçerlidir, örneğin Kısım 6'daki $p$ modülündeki tam sayılar için.

## $x$ değerleri

$x = 1$ değeri, @cor:bin-row-sum içindeki $\sum_k \binom{n}{k} = 2^n$ satır toplamını bir kez daha verir. $x = -1$ değeri, $n \ge 1$ için şunu verir:
$$ \sum_{k=0}^{n} (-1)^k \binom{n}{k} = (1 - 1)^n = 0 . $$ {#eq:bin-alternating}
Bu, Bölüm 1'deki @prop:cnt-even-odd önermesidir: boş olmayan bir kümenin eleman sayısı çift olan alt kümelerinin sayısı, eleman sayısı tek olanlarınkine eşittir. İki toplamı toplayıp 2'ye bölün; bir satırın çift indisli elemanları, yani $\binom{n}{0} + \binom{n}{2} + \binom{n}{4} + \dots$, $n \ge 1$ olduğunda toplamda $2^{n-1}$ eder.

::: example ex:bin-three-to-n (3'ün kuvvetleri)
$x = 2$ koyun: $\sum_k \binom{n}{k} 2^k = 3^n$. Bir sayım bunu açıklar. Sağ taraf, $a, b, c$ harfleriyle yazılan $n$ uzunluğundaki kelimeleri sayar. Kelimeleri, $a$ içermeyen yerlerin kümesi $S$'ye göre ayırın. $k$ yerli bir $S$ kümesi $2^k$ kelime verir; bu yerlerin her birini $b$ ya da $c$ ile doldurmanın her yolu bir kelimedir. Böyle kümelerden de $\binom{n}{k}$ tane vardır.
:::

Bir satırın bir parçasının alterne toplamı 0 değildir ama kapalı bir biçimi vardır.

::: proposition prop:bin-partial-alternating (Kısmi alterne toplamlar)
$n \ge 1$ ve $m \ge 0$ için,
$$ \sum_{k=0}^{m} (-1)^k \binom{n}{k} = (-1)^m \binom{n-1}{m} . $$
:::

::: proof
Pascal kuralına göre, her $k$ için $\binom{n}{k} = \binom{n-1}{k} + \binom{n-1}{k-1}$ olur ve $\binom{n-1}{-1} = 0$ alınır. Dolayısıyla
$$ \sum_{k=0}^{m} (-1)^k \binom{n}{k} = \sum_{k=0}^{m} (-1)^k \binom{n-1}{k} - \sum_{k=0}^{m} (-1)^{k-1} \binom{n-1}{k-1} . $$
$b_k = (-1)^k \binom{n-1}{k}$ alın. Terimler ikişer ikişer sadeleştiği ve $b_{-1} = 0$ olduğu için toplam $\sum_{k=0}^{m} (b_k - b_{k-1}) = b_m - b_{-1} = b_m$ olur.
:::

::: lean prop:bin-partial-alternating
:::

$n = 6$ ve $m = 2$ için: $1 - 6 + 15 = 10 = \binom{5}{2}$. $m \ge n$ için sağ taraf 0'dır; bu da yine @eq:bin-alternating özdeşliğidir. Bu türden toplamlar Bölüm 5'te geri gelir. Orada içerme ve dışlama ilkesinin terimlerinin işareti dönüşümlü olur ve kısmi toplamlar sınırlar verir.

## Türevler

Bir polinom özdeşliğinin iki tarafının türevini alırsak özdeşlik doğru kalır. $x^k$'nin türevi $k x^{k-1}$ olduğundan türev, bir $k$ çarpanı getirir.

::: proposition prop:bin-moments (Ağırlıklı satır toplamları)
$n \ge 1$ için,
$$ \sum_{k=0}^{n} k \binom{n}{k} = n \, 2^{n-1} , $$ {#eq:bin-first-moment}
ve $n \ge 2$ için,
$$ \sum_{k=0}^{n} k (k-1) \binom{n}{k} = n (n-1) \, 2^{n-2} . $$ {#eq:bin-second-moment}
:::

::: proof
@eq:bin-expansion özdeşliğinin türevi $n (1 + x)^{n-1} = \sum_k k \binom{n}{k} x^{k-1}$ olur. @eq:bin-first-moment için $x = 1$ koyun. Bir kez daha türev alınca $n(n-1)(1 + x)^{n-2} = \sum_k k(k-1) \binom{n}{k} x^{k-2}$ elde edilir ve $x = 1$ değeri @eq:bin-second-moment özdeşliğini verir.
:::

::: lean prop:bin-moments
:::

Bir sayım da @eq:bin-first-moment özdeşliğini ispatlar. İki taraf da $(S, c)$ ikililerini sayar; burada $S$, $[n]$ kümesinin bir alt kümesi ve $c \in S$ onun başkanıdır. $S$'nin eleman sayısı $k$'ye göre ayrılırsa $k \binom{n}{k}$ ikili vardır. Başkana göre ayrılırsa $n$ başkan vardır ve her birine katılacak, diğer elemanların $2^{n-1}$ alt kümesi vardır. Aynı biçimde @eq:bin-second-moment, bir başkanı ve bir sekreteri olan alt kümeleri sayar.

Bu iki toplam, bir satırın elemanlarının nasıl dağıldığını söyler. @eq:bin-first-moment özdeşliğini $2^n$'ye bölün: $[n]$ kümesinin bir alt kümesinin ortalama eleman sayısı $n/2$'dir. $(k - n/2)^2 = k(k-1) + k - n k + n^2/4$ açılımını yapın ve @cor:bin-row-sum ile birlikte iki toplamı da kullanın. Şunu elde edersiniz:
$$ \sum_{k=0}^{n} \Bigl(k - \frac{n}{2}\Bigr)^2 \binom{n}{k} = n(n-1) 2^{n-2} + n 2^{n-1} - n^2 2^{n-1} + \frac{n^2}{4} 2^n = n \, 2^{n-2} . $$
Yani $(k - n/2)^2$ ifadesinin bütün alt kümeler üzerindeki ortalaması $n/4$'tür. Tipik bir alt kümenin eleman sayısı $n/2$'den yaklaşık $\sqrt{n}/2$ kadar farklıdır. $n$ büyüdükçe satır uzar ama ağırlığının çoğu ortanın çevresinde, genişliği yaklaşık $\sqrt{n}$ olan bir pencerede toplanır.

@fig:binomial-rows içindeki resim bunu gösterir. (b) paneli her satırı, bulduğumuz iki sayıyla, $n/2$ kadar kaydırır ve $\sqrt{n}/2$ ile ölçekler. Ölçek değişiminden sonra satırlar neredeyse çakışır. Ortak limit $e^{-t^2/2}/\sqrt{2\pi}$ çan eğrisidir; bu, P1 Bölüm 11'deki de Moivre-Laplace teoremidir.

::: figure fig:binomial-rows {fig=d1-binomial-rows width=0.95}
$n = 10, 40, 160$ için Pascal üçgeninin satırları eğri olarak. (a) $(k/n, \binom{n}{k}/2^n)$ noktaları: her satırın toplamı 1'dir, tepe $k/n = 1/2$ noktasındadır ve $n$ büyüdükçe eğri alçalır ve daralır. (b) Aynı satırlar; $k$ yerine $t = (k - n/2)/(\sqrt{n}/2)$ alınmış ve yükseklikler $\sqrt{n}/2$ ile çarpılmıştır. Üç satır, kesikli çizilen tek bir çan eğrisinin üzerine neredeyse oturur.
:::

::: check chk:bin-algebra
1. $\sum_k \binom{7}{k}$, $\sum_k (-1)^k \binom{7}{k}$ ve $\sum_k k \binom{7}{k}$ değerlerini hesaplayın.
2. $\binom{8}{0} - \binom{8}{1} + \binom{8}{2} - \binom{8}{3}$ değerini iki yolla hesaplayın.
3. @eq:bin-expansion eşitliğinde $x = 10$ değeri $11^n$ sayısı hakkında ne söyler? $11^4$'ün basamaklarının 4. satır olduğunu kontrol edin ve $11^5$'in basamaklarının neden 5. satır olmadığını açıklayın.
:::
