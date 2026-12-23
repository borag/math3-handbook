---
title: Değerlerle polinomlar
source: content/D12-algorithms/03-divide-conquer/06-dac-point-value.md
source_hash: "14281a6c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:dac-karatsuba içindeki Toom yöntemi, polinomları değerleri üzerinden çarpar. Bu kısım fikri genel hâle getirir. Derecesi $n$'den küçük bir polinomun iki doğal biçimi vardır: $n$ katsayısı ve $n$ noktadaki değerleri. Çarpımlar ikinci biçimde ucuzdur. Sonraki kısım iki biçim arasında hızlı dönüşüm yapar.

## Bir polinomun iki biçimi

$A(x) = \sum_{j<n} a_j x^j$ polinomunun katsayı biçimi, $(a_0, \dots, a_{n-1})$ vektörüdür. Bu biçimde iki polinomun toplamı $n$ toplama ister. $C = AB$ çarpımının katsayıları
$$
c_k = \sum_{j=0}^{k} a_j b_{k-j} , \qquad 0 \le k \le 2n - 2 ,
$$
biçimindedir. Burada $j \ge n$ için $a_j = b_j = 0$ alınır. $c$ vektörü, $a$ ile $b$'nin evrişimidir ve bu formül $n^2$ çarpma ister. $A$'nın tek bir $x_0$ noktasındaki değeri, Horner algoritması ile $n - 1$ çarpma ve $n - 1$ toplama ister:
$$
A(x_0) = a_0 + x_0 \bigl( a_1 + x_0 ( a_2 + \dots + x_0 (a_{n-2} + x_0 a_{n-1}) \dots ) \bigr) .
$$

$x_0, \dots, x_{m-1}$ birbirinden farklı sayılar olsun. $(x_0, A(x_0)), \dots, (x_{m-1}, A(x_{m-1}))$ ikililerinin listesi, $A$'nın bir **nokta-değer gösterimi**dir (point-value representation). Aynı noktalardaki değerleriyle verilen iki polinom, nokta nokta toplanır ve çarpılır: $C(x_i) = A(x_i) B(x_i)$. Böylece çarpım yalnızca $m$ çarpma ister. $C$ çarpımının derecesi $2n - 2$'ye kadar çıkar. Bu yüzden $m \ge 2n - 1$ nokta gerekir ve $A$ ile $B$'nin bu noktaların hepsinde verilmiş olması gerekir.

@fig:dac-point-value, derecesi 2 olan iki polinomu ve derecesi 4 olan çarpımlarını beş noktada gösterir.

::: figure fig:dac-point-value {fig=d12-dac-point-value width=0.9}
(a) $A(x) = 1 + x/2 - x^2/4$ ve $B(x) = 1 - x/2 + x^2/4$ polinomlarının $x = -2, -1, 0, 1, 2$ beş noktasındaki değerleri. (b) Değerlerin çarpımları $-3, \frac{7}{16}, 1, \frac{15}{16}, 1$ ve bunlardan geçen, derecesi en çok 4 olan tek polinom: $C(x) = 1 - x^2/4 + x^3/4 - x^4/16$.
:::

## Bir polinomu değerleri belirler

Değerlerle verilen biçim tam bir betimlemedir. Bunu sonraki önerme gösterir. İspatı, katsayıları herhangi bir cisimde olan polinomlar için çalışır. Örneğin rasyonel, gerçek ya da karmaşık sayılar veya bir asal modülünde tam sayılar için.

::: proposition prop:dac-interpolation (Interpolasyon)
$x_0, \dots, x_{n-1}$ birbirinden farklı, $y_0, \dots, y_{n-1}$ ise herhangi sayılar olsun. Derecesi $n$'den küçük öyle tek bir $A$ polinomu vardır ki her $i$ için $A(x_i) = y_i$ olur.
:::

::: proof
Varlık: Lagrange formülü
$$
A(x) = \sum_{i=0}^{n-1} y_i \prod_{j \ne i} \frac{x - x_j}{x_i - x_j}
$$
en çok $n - 1$ dereceli bir polinomdur. $i$ için olan çarpım $x_i$'de 1, diğer her $x_j$ noktasında 0'dır. Bu yüzden $A(x_i) = y_i$ olur. Teklik: $A$ ve $A'$ ikisi de koşulu sağlıyorsa, $A - A'$ polinomunun derecesi $n$'den küçüktür ve $x_0, \dots, x_{n-1}$ olmak üzere $n$ kökü vardır. Derecesi $d$ olan sıfırdan farklı bir polinomun en çok $d$ kökü vardır, bu yüzden $A - A' = 0$ olur.
:::

::: lean prop:dac-interpolation
:::

Değerlerden katsayıları bulmaya interpolasyon yapmak denir. Böylece değerlerle çarpımın üç adımı vardır: $A$ ve $B$'yi $2n - 1$ noktada hesaplamak, değerleri çarpmak ve $C$'yi interpolasyonla bulmak. Ortadaki adım $O(n)$ işlem ister. Her noktada Horner algoritmasını ve Lagrange formülünü kullanırsak ilk ve son adım $\Theta(n^2)$ işlem ister. Bu, evrişim formülünden daha iyi değildir. Kazanç, hesaplamayı ve interpolasyonu hızlı yapan bir nokta seçiminden gelmelidir. $\pm x$ noktaları yardım eder: $A(x) = A_e(x^2) + x A_o(x^2)$ olur. Burada $A_e$ ve $A_o$, $A$'nın çift ve tek indisli katsayılarından oluşan polinomlardır. Böylece $x$ ve $-x$ noktalarındaki değerler, $x^2$ noktasındaki $A_e$ ve $A_o$ işini paylaşır. Bu bölmeyi her düzeyde yinelemek için kareler de yine $\pm x^2$ çiftleri hâlinde gelmelidir. Birim kökler bu özelliğe sahiptir.

::: check chk:dac-point-value
1. $2 + 3x - x^2 + 4x^3$ polinomunun $x = 2$ noktasındaki değerini Horner algoritması ile hesaplayın ve işlemleri sayın.
2. $0, 1, 2$ noktalarında 1, 0, 3 değerlerini alan, derecesi en çok 2 olan polinomu bulun.
3. Derecesi 3 olan $A$ ve $B$ için, değerlerle çarpım yapmak üzere kaç noktaya ihtiyacımız var?
:::
