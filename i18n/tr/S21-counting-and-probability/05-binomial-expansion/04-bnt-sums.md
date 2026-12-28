---
title: "Binom katsayılarının toplamları"
source: content/S21-counting-and-probability/05-binomial-expansion/04-bnt-sums.md
source_hash: "1491e1c8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Binom teoremi her $a$ ve $b$ sayısı için geçerlidir. $a = b = 1$ gibi özel sayılar koyduğumuzda sol taraf basit bir sayı olur, sağ taraf ise binom katsayılarının bir toplamı olur. Böyle her toplamın saymaya dayanan bir ispatı da vardır.

## Bir satırın toplamı

::: proposition prop:bnt-row-sum (Bir satırın toplamı)
Her $n \ge 0$ doğal sayısı için şu eşitlik geçerlidir:
$$ \binom{n}{0} + \binom{n}{1} + \binom{n}{2} + \dots + \binom{n}{n} = 2^n. $$
:::

::: proof
@thm:bnt-binomial içinde $a = b = 1$ alın. Sol taraf $(1 + 1)^n = 2^n$ olur ve sağ taraftaki her terim $\binom{n}{k} \cdot 1 \cdot 1$ olur.
:::

Sayarak yapılan ispat, $n$ elemanlı bir kümeye bakar. Bölüm 1'e göre bu kümenin $2^n$ alt kümesi vardır. Alt kümeleri eleman sayılarına göre ayırın. Tam olarak $k$ elemanlı $\binom{n}{k}$ alt küme vardır ve her alt kümenin tam olarak bir büyüklüğü vardır ve bu, 0'dan $n$'ye kadar bir sayıdır. Bu yüzden $\binom{n}{k}$ sayılarının toplamı bütün alt kümelerin sayısıdır, yani $2^n$. Örneğin @fig:bnt-row-ten içindeki 10. satırın toplamı $2^{10} = 1024$ eder.

## Çift ve tek

::: proposition prop:bnt-alternating (İşaretleri değişen toplam)
Her $n \ge 1$ doğal sayısı için şu eşitlik geçerlidir:
$$ \binom{n}{0} - \binom{n}{1} + \binom{n}{2} - \dots + (-1)^n \binom{n}{n} = 0. $$
Yani $n \ge 1$ elemanlı bir kümenin, çift sayıda elemanlı alt kümelerinin sayısı tek sayıda elemanlı alt kümelerinin sayısına eşittir. Her türden $2^{n-1}$ tane vardır.
:::

::: proof
@thm:bnt-binomial içinde $a = 1$ ve $b = -1$ alın. $n \ge 1$ olduğu için sol taraf $(1 - 1)^n = 0^n = 0$ olur. Sağ taraf ise işaretleri değişen toplamdır. $k$ tek olan terimleri öbür tarafa geçirin. O zaman $k$ çift olan $\binom{n}{k}$ sayılarının toplamı, $k$ tek olanların toplamına eşit olur. @prop:bnt-row-sum gereğince bu iki toplam birlikte $2^n$ eder, bu yüzden her biri $2^{n-1}$ olur.
:::

$n = 3$ için $\{1, 2, 3\}$ kümesinin çift sayıda elemanı olan alt kümeleri $\{\ \}$, $\{1, 2\}$, $\{1, 3\}$, $\{2, 3\}$, tek sayıda elemanı olan alt kümeleri $\{1\}$, $\{2\}$, $\{3\}$, $\{1, 2, 3\}$ olur: her türden dört tane vardır ve $1 - 3 + 3 - 1 = 0$.

## Başkanlı bir kurul

::: proposition prop:bnt-chair (Her katsayı kendi $k$ değeriyle çarpılır)
Her $n \ge 1$ doğal sayısı için şu eşitlik geçerlidir:
$$ 1 \cdot \binom{n}{1} + 2 \cdot \binom{n}{2} + 3 \cdot \binom{n}{3} + \dots + n \cdot \binom{n}{n} = n \cdot 2^{n-1}. $$
:::

::: proof
Bir kulübün $n$ üyesi var. Üyelerden bir kurul oluşturmanın ve kurulun bir üyesini başkan olarak seçmenin yollarını sayıyoruz. İki yolla sayarız.

Birincisi, kurulun $k$ büyüklüğüne göre ayırın. $k$ üyeli $\binom{n}{k}$ kurul vardır ve her birinde başkan için $k$ seçenek vardır. Böylece $k$ büyüklüğünde bir kurulla $k \binom{n}{k}$ yol olur ve sol taraf bütün yolları sayar.

İkincisi, önce başkanı $n$ yolla seçin. Sonra öbür $n - 1$ üyenin her biri ya kuruldadır ya değildir, bu yüzden kurulun geri kalanını seçmenin $2^{n-1}$ yolu vardır. Bu, $n \cdot 2^{n-1}$ yol verir. İki sayım da aynı seçimleri sayar, bu yüzden eşittirler.
:::

$n = 4$ için: $1 \cdot 4 + 2 \cdot 6 + 3 \cdot 4 + 4 \cdot 1 = 32 = 4 \cdot 2^3$. @thm:bdi-mean, binom dağılımının ortalamasını bulmak için bu toplamı kullanır.

## 11'in kuvvetleri

Artık bölümün başındaki soruyu cevaplayabiliriz. $x = 10$ ile @cor:bnt-special gereğince şu eşitlik geçerlidir:
$$ 11^n = (1 + 10)^n = \binom{n}{0} + \binom{n}{1} 10 + \binom{n}{2} 10^2 + \dots + \binom{n}{n} 10^n. $$
Yani $11^n$ sayısı, soldan okunan “rakamları” $\binom{n}{n}, \dots, \binom{n}{1}, \binom{n}{0}$ olan sayıdır. $n \le 4$ için bütün katsayılar 10'dan küçüktür, bu yüzden gerçek rakamlardır ve $11^4 = 14641$ olur. 5. satırda 10 sayıları tek bir basamağa sığmaz ve eldeyi aktarmamız gerekir:
$$ 11^5 = 1 \cdot 10^5 + 5 \cdot 10^4 + 10 \cdot 10^3 + 10 \cdot 10^2 + 5 \cdot 10 + 1 = 161\,051. $$
Örüntü bozulmaz. Eldeler onu gizler.

## Kuvvetler hızlı büyür

Bütün terimler pozitifken bazılarını atıp bir eşitsizlik elde edebiliriz.

::: proposition prop:bnt-lower (Bir kuvvet için alt sınır)
Her $x \ge 0$ sayısı ve her $n \ge 2$ doğal sayısı için şu eşitsizlik vardır:
$$ (1 + x)^n \ge 1 + nx + \frac{n(n - 1)}{2} x^2 \ge 1 + nx. $$
:::

::: proof
@cor:bnt-special gereğince $(1 + x)^n = 1 + nx + \binom{n}{2} x^2 + \dots + x^n$ ve $\binom{n}{2} = \frac{n(n - 1)}{2}$. $x \ge 0$ için her terim en az 0'dır. Üçüncü terimden sonraki bütün terimleri, sonra da üçüncü terimi atın.
:::

Örneğin $1.01^{100} \ge 1 + 100 \cdot 0.01 = 2$ olur. Yani $\%1$ faizle bir miktar 100 yılda en az iki katına çıkar. $x = 1$ ile bu önerme $2^n \ge 1 + n + \frac{n(n - 1)}{2} > \frac{n^2}{2}$ verir. Bu yüzden $\frac{n}{2^n} < \frac{2}{n}$ olur ve $n$ büyükken $\frac{n}{2^n}$ istediğimiz kadar küçülür: $2^n$, $n$'den çok daha hızlı büyür.

::: check chk:bnt-sums
1. $\binom{7}{0} + \binom{7}{1} + \dots + \binom{7}{7}$ ve $\binom{7}{0} + \binom{7}{2} + \binom{7}{4} + \binom{7}{6}$ toplamlarını bulun.
2. @prop:bnt-chair önermesini $n = 3$ için kontrol edin.
3. $101^3$ sayısını binom teoremiyle hesaplayın.
4. @prop:bnt-lower ile $1.1^{20} \ge 3$ olduğunu gösterin.
:::
