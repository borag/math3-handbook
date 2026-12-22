---
title: q-tam sayılar ve q-faktöriyeller
source: content/D2-combinatorics/04-q-analogues/01-qan-integers.md
source_hash: "79e50fb7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kombinatorikteki pek çok sayım, bir polinomun $q = 1$ noktasındaki değeridir. $[n]$ kümesinin permütasyonlarının sayısı olan $n!$, Bölüm 3'teki inversiyon polinomunun $q = 1$ noktasındaki değeridir. Bu polinom $n!$ sayısından daha fazla bilgi taşır: katsayıları, her inversiyon sayısı için o sayıda inversiyonu olan permütasyonların sayısını verir. Bu kısım, böyle polinomların yapı taşlarını adlandırır.

## q-analoglar

$q$ değişkenli polinomlar ya da kuvvet serileri hakkında olup $q = 1$ noktasında özgün hâlini veren bir önermeye, bir sayının, bir formülün ya da bir teoremin bir **q-analog**u (q-analogue) denir. Verilen bir önermenin $q$-analogunu üreten tek bir kural yoktur. İyi bir $q$-analogun kendine özgü bir anlamı vardır: katsayıları bir şeyi sayar ya da bir asaldaki değeri sonlu bir cisim üzerindeki nesneleri sayar. Bu bölümün $q$-analoglarının iki anlamı da vardır.

İlk örnek, bir doğal sayının $q$-analogudur.

::: definition def:qan-q-integer (q-tam sayı)
$n \ge 0$ tam sayısı için **q-tam sayı** (q-integer) $[n]_q$ şu polinomdur:
$$ [n]_q = 1 + q + q^2 + \dots + q^{n-1} , $$ {#eq:qan-q-integer}
ve $[0]_q = 0$.
:::

::: lean def:qan-q-integer
:::

Yani $[1]_q = 1$, $[2]_q = 1 + q$ ve $[3]_q = 1 + q + q^2$. $q = 1$ noktasında $n$ terimin her biri 1 olduğu için $[n]_1 = n$ olur. $q \ne 1$ için geometrik dizinin toplamı şunu verir:
$$ [n]_q = \frac{1 - q^n}{1 - q} = \frac{q^n - 1}{q - 1} . $$ {#eq:qan-q-integer-quotient}
Oran $q = 1$ noktasında $0/0$ biçimindedir, @eq:qan-q-integer toplamının ise orada bir sorunu yoktur. Bu yüzden $[n]_q$'yu toplamla tanımlarız ve oranı $q \ne 1$ için kullanırız.

$q$-tam sayılar, tam sayılar gibi toplanmaz. $m + n = (m + n)$ kuralı şuna dönüşür:
$$ [m + n]_q = [m]_q + q^m [n]_q , $$ {#eq:qan-q-add}
çünkü $[m + n]_q$ toplamının ilk $m$ terimi $[m]_q$'yu oluşturur, son $n$ terimi de $q^m (1 + q + \dots + q^{n-1})$ olur. Bu kuralı pek çok kez kullanırız. Bir çarpım kuralı da geçerlidir: @exr:qan-small-factorials alıştırmasında görüleceği gibi $[mn]_q = [m]_q \, [n]_{q^m}$.

$q = 2$ noktasında @eq:qan-q-integer-quotient oranı $2^n - 1$, bir $p$ asalında ise $(p^n - 1)/(p - 1)$ olur. @sec:qan-subspaces kısmında bunun $p$ elemanlı cisim üzerinde $n$ boyutlu bir uzayda orijinden geçen doğruların sayısı olduğu gösterilir.

## q-faktöriyeller

::: definition def:qan-q-factorial (q-faktöriyel)
$n \ge 0$ tam sayısı için **q-faktöriyel** (q-factorial) şu çarpımdır:
$$ [n]_q! = [1]_q \, [2]_q \cdots [n]_q , $$ {#eq:qan-q-factorial}
ve $[0]_q! = 1$.
:::

::: lean def:qan-q-factorial
:::

İlk değerler şunlardır:
$$ [2]_q! = 1 + q, \qquad [3]_q! = (1 + q)(1 + q + q^2) = 1 + 2q + 2q^2 + q^3 , $$
ve $[4]_q! = 1 + 3q + 5q^2 + 6q^3 + 5q^4 + 3q^5 + q^6$. $q = 1$ noktasında her $[j]_1$ çarpanı $j$ olduğu için $[n]_1! = n!$ olur. $[n]_q!$ polinomunun derecesi $0 + 1 + \dots + (n - 1) = \binom{n}{2}$ olur ve katsayılarının toplamı $n!$ eder.

Bunlar @thm:pst-inversion-gf içindeki polinomlardır. Oradaki $(1)(1 + q) \cdots (1 + q + \dots + q^{n-1})$ çarpımı tanım gereği $[n]_q!$ olduğundan
$$ [n]_q! = \sum_{w \in S_n} q^{\operatorname{inv}(w)} . $$ {#eq:qan-factorial-inversions}
$[n]_q!$ içinde $q^i$'nin katsayısı, $[n]$ kümesinin $i$ inversiyonlu permütasyonlarının sayısıdır. $n = 4$ için $1, 3, 5, 6, 5, 3, 1$ katsayıları, @fig:pst-opening içindeki satırların büyüklükleridir. Faktöriyel sıralamaları sayar, $q$-faktöriyel ise sıralamaları inversiyon sayılarına göre sayar.

@eq:qan-q-integer-quotient oran biçimi $q \ne 1$ için ikinci bir formül verir:
$$ [n]_q! = \frac{(1 - q)(1 - q^2) \cdots (1 - q^n)}{(1 - q)^n} . $$ {#eq:qan-factorial-quotient}
Pay, D1 Bölüm 7'deki bölüntü üreteç fonksiyonlarında görünür. @sec:qan-binomial-theorem bu bağlantıyı kullanır.

## q = 1 noktasındaki değer

Bu bölümdeki her $q$-analog, $q$ cinsinden tam sayı katsayılı bir polinomdur. Onun $q = 1$ noktasındaki değeri katsayılarının toplamıdır. Dolayısıyla katsayıların bir nesne ailesini bir ağırlığa göre saydığını söyleyen bir önerme, $q = 1$ noktasında tüm ailenin belli bir büyüklükte olduğunu söyleyen bir önerme verir. Bölümdeki her teoremi klasik bir sayımın inceltilmiş hâli olarak görebilirsiniz: klasik sayım katsayıları toplar, $q$-analog ise onları ayrı tutar.

Bir oranın $q = 1$ noktasındaki değeri dikkat ister. $[n]_q! / [k]_q!$ formülü $q$ cinsinden bir polinomdur, $[k + 1]_q \cdots [n]_q$ çarpımıdır ve $q = 1$ noktasındaki değeri $n!/k!$ olur. Ama @eq:qan-factorial-quotient ifadesi $q = 1$ noktasında $0/0$ biçimindedir. Her zaman polinomla çalışır ve $q = 1$ değerini onun içine koyarız, $q = 1$ noktasında ikisi de sıfır olan iki polinomun oranına asla koymayız.

::: check chk:qan-integers
1. $[5]_q!$ çarpımını açın ve katsayılarının toplamının $120$ ettiğini kontrol edin.
2. @eq:qan-q-add eşitliğini $m = 2$ ve $n = 3$ için kontrol edin.
3. $[3]_q$ değerini $q = 2$, $3$ ve $5$ için hesaplayın.
:::
