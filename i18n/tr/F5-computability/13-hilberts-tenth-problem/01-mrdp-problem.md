---
title: Problem
source: content/F5-computability/13-hilberts-tenth-problem/01-mrdp-problem.md
source_hash: "7b5795e1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda Hilbert'in problemini ifade ediyoruz, bilinmeyenlerin $\mathbb{N}$ üzerinde değer almasını belirliyoruz ve polinom denklemlerin betimlediği kümeleri tanımlıyoruz.

## Hilbert'in sorusu

Hilbert'in 1900'de Paris'te ortaya koyduğu problemlerden onuncusu, herhangi sayıda bilinmeyeni ve tam sayı katsayıları olan bir Diofant denklemiyle ilgilidir [@hilbert1902b]. Hilbert, “denklemin rasyonel tam sayılarda çözülebilir olup olmadığının sonlu sayıda işlemle belirlenebileceği bir yöntem” istedi. Bizim sözlerimizle, tam sayı katsayılı bir $p(x_1, \dots, x_k)$ polinomunu alan ve $p = 0$ denkleminin $\mathbb{Z}^k$ içinde bir çözümü olup olmadığına karar veren bir algoritma istedi. Hilbert olumlu bir cevap bekliyordu. Olumsuz bir cevap ise Bölüm 1-6'daki algoritma kavramını gerektiriyordu.

Bu bölümde her polinomun katsayıları tam sayıdır ve aksini söylemedikçe bilinmeyenler $\mathbb{N}$ üzerinde değer alır. Problemin iki sürümü denktir. $p = 0$ denkleminin $\mathbb{Z}$ içinde bir çözümü, ancak ve ancak $p(\pm x_1, \dots, \pm x_k)$ biçimindeki $2^k$ polinomun çarpımının $\mathbb{N}$ içinde bir sıfırı varsa vardır. Tersine, $p = 0$ denkleminin $\mathbb{N}$ içinde bir çözümü, ancak ve ancak $p(y_1^2 + z_1^2 + u_1^2 + v_1^2, \dots) = 0$ denkleminin $\mathbb{Z}$ içinde bir çözümü varsa vardır, çünkü dört karenin toplamları doğal sayılardır (@thm:sqs-four-squares). Böylece sürümlerden biri için bir yöntem, öbürü için de bir yöntem verir.

## Diofant kümeleri

::: definition def:mrdp-diophantine (Diofant kümesi)
Bir $S \subseteq \mathbb{N}^n$ kümesi için tam sayı katsayılı ve şu koşulu sağlayan bir $p(a_1, \dots, a_n, x_1, \dots, x_k)$ polinomu varsa, $S$ kümesine **Diofant kümesi** (Diophantine set) denir: her $a \in \mathbb{N}^n$ için
$$ a \in S \iff p(a, x) = 0 \text{ şu değerlerden biri için: } x \in \mathbb{N}^k . $$
$n \ge 2$ için Diofant bağıntısı da deriz. $a_i$ sayıları parametreler, $x_j$ sayıları bilinmeyenlerdir.
:::

::: lean def:mrdp-diophantine
:::

Bilinmeyenlerin $\mathbb{N}$ içinde olduğu dört örnek:

1. $a$ ancak ve ancak bir $x_1, x_2$ için $a = (x_1 + 2)(x_2 + 2)$ ise bileşiktir.
2. $a \le b$ ancak ve ancak bir $x_1$ için $a + x_1 = b$ ise geçerlidir. $a < b$ de ancak ve ancak bir $x_1$ için $a + x_1 + 1 = b$ ise geçerlidir.
3. $a \mid b$ ancak ve ancak bir $x_1$ için $b = a x_1$ ise geçerlidir.
4. $a$ ancak ve ancak bir $x_1$ için $x_1^2 < a < (x_1 + 1)^2$ ise, yani bazı $x_1, x_2, x_3$ için $a = x_1^2 + x_2 + 1$ ve $(x_1 + 1)^2 = a + x_3 + 1$ ise bir kare değildir.

Son örnek iki denklem kullanır. $\mathbb{Z}$ üzerinde olduğu gibi $\mathbb{N}$ üzerinde de $p = 0$ ve $q = 0$ denklemleri ancak ve ancak $p^2 + q^2 = 0$ ise birlikte sağlanır. @fig:mrdp-examples içindeki resim ilk örneği gösteriyor.

::: figure fig:mrdp-examples {fig=f5-mrdp-examples width=1.0}
Bileşik sayılar, $(x_1 + 2)(x_2 + 2)$ ifadesinin değerleri olarak. Solda: $x_1, x_2 \le 6$ olan her $(x_1, x_2)$ noktasındaki değer. Sağda: $40$'a kadar olan sayılar ve $x_1, x_2 \le 18$ olan noktalardaki değerler işaretlenmiş. Bunlar tam olarak bileşik sayılardır, çünkü $40$'a kadar bir bileşik sayının, iki çarpanı da en az $2$ ve en çok $20$ olan bir çarpan çifti vardır.
:::

::: proposition prop:mrdp-closure (Kapalılık özellikleri)
1. $R, S \subseteq \mathbb{N}^n$ Diofant ise $R \cap S$ ve $R \cup S$ de Diofant'tır.
2. $R \subseteq \mathbb{N}^{n + 1}$ Diofant ise izdüşümü $\{ a : \text{bir } y \text{ için } (a, y) \in R \}$ de Diofant'tır.
3. $R \subseteq \mathbb{N}^m$ Diofant ise ve $q_1, \dots, q_m$ polinomları $a_1, \dots, a_n$ değişkenlerinde doğal sayı katsayılı polinomlarsa, $\{ a : (q_1(a), \dots, q_m(a)) \in R \}$ kümesi Diofant'tır.
:::

::: proof
$R$ kümesi $p(a, x) = 0$ ile, $S$ kümesi $q(a, z) = 0$ ile tanımlansın ve bilinmeyenler ayrık olsun. O zaman $p^2 + q^2 = 0$ denklemi $R \cap S$ kümesini tanımlar, çünkü kareler toplamı ancak her kare $0$ olduğunda $0$ olur. $pq = 0$ denklemi ise $R \cup S$ kümesini tanımlar. Madde 2 için $y$'yi bir bilinmeyen yapın. Madde 3 için $p$'nin $i$-inci parametresinin yerine $q_i(a)$ koyun.
:::

::: lean prop:mrdp-closure
:::

Böylece denklemlerden ve $a < b$, $a \mid b$ gibi koşullardan oluşan, “ve” ile “veya” ile bağlanmış ve önüne “bazı değerler için” konmuş bir liste, bir Diofant bağıntısı tanımlar.

## Dördüncü dereceden tek bir denklem

Derece en çok $4$ yapılabilir. $p = p^+ - p^-$ yazın; burada $p^+$ ve $p^-$ doğal sayı katsayılıdır. $p^+$ ve $p^-$ değerlerini $+$ ve $\cdot$ ile adım adım hesaplayın ve her ara değere, derecesi en çok $2$ olan $u = v + w$, $u = v w$ ya da $u = c$ denklemiyle birlikte yeni bir $u$ bilinmeyeni verin. İki son bilinmeyenin eşit olduğunu söyleyen denklemi ekleyin. Bu denklemler, ancak ve ancak yeni bilinmeyenler istenen değerlerini aldığında ve $p = 0$ olduğunda sağlanır. Bunların karelerinin toplamının derecesi en çok $4$'tür.

::: check chk:mrdp-problem
1. Çift sayıları ve $a \equiv 1 \pmod 3$ olan sayıları Diofant kümeleri olarak yazın.
2. $\{ (a, b) : a \ne b \}$ kümesinin Diofant olduğunu gösterin.
3. İlk örnek neden $x_1$ yerine $x_1 + 2$ kullanıyor?
:::
