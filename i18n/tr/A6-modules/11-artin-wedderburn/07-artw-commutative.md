---
title: Değişmeli durum
source: content/A6-modules/11-artin-wedderburn/07-artw-commutative.md
source_hash: "7cca6850"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Cisimlerin çarpımı

Değişmeli bir halka için Artin-Wedderburn teoremi daha az şey söyler ve kullanması daha kolaydır. Matris halkaları kaybolur, bölme halkaları da cisim olur.

::: theorem thm:artw-commutative (Değişmeli yarı basit halkalar)
1. Değişmeli bir yarı basit halka, sonlu sayıda cismin çarpımıdır ve bu çarpım sıralama ve izomorfizma farkıyla tektir.
2. $0$ dışında nilpotent elemanı olmayan değişmeli bir Artin halkası, sonlu sayıda cismin çarpımıdır.
3. $k$ bir cisim ve $f \in k[x]$ derecesi en az $1$ olan bir polinom olsun. Bu durumda $k[x]/(f)$ ancak ve ancak $f$'nin kare çarpanı yoksa yarı basittir. $f = c \, p_1 \cdots p_m$ ise, burada $p_i$ farklı monik indirgenemez polinomlardır ve $c \in k^\times$'dir, $k[x]/(f) \cong \prod_{i=1}^{m} k[x]/(p_i)$ olur.
:::

::: proof
1. @thm:artw-artin-wedderburn gereğince $R \cong \prod M_{n_i}(D_i)$. Her çarpan değişmelidir. $n_i \geq 2$ olsaydı $E_{12} E_{21} = E_{11}$ ve $E_{21} E_{12} = E_{22}$ birbirinden farklı olurdu, bu yüzden $n_i = 1$ olur. O zaman $D_i$ değişmeli bir bölme halkasıdır, yani bir cisimdir. Teklik, @thm:artw-artin-wedderburn teoreminin bir parçasıdır.

2. $I^m = 0$ olan bir ideal nilpotent elemanlardan oluşur, bu yüzden $I = 0$ olur. @thm:artw-no-nilpotent gereğince halka yarı basittir ve Madde 1 uygulanır.

3. $f = c \, p_1 \cdots p_m$ olsun ve $p_i$ farklı olsun. $(p_i)$ idealleri ikişer ikişer aralarında asaldır, çünkü $p_i$ ile $p_j$'nin ortak bir çarpanı tersinir eleman olurdu. @thm:rcrt-crt gereğince $k[x]/(f) \cong \prod k[x]/(p_i)$ olur. Bu, cisimlerin çarpımıdır ve @prop:ssm-matrix-ring gereğince yarı basittir. Derecesi en az $1$ olan bir $p$ için $p^2$, $f$'yi bölüyorsa $g = f/p$ olsun. O zaman $g \notin (f)$ ve $g^2 = f \cdot (f/p^2) \in (f)$ olur. Yani $g$'nin sınıfı sıfırdan farklı bir nilpotent elemandır ve onun ürettiği ideal nilpotenttir. @thm:artw-no-nilpotent içindeki karşıt ifade gereğince $k[x]/(f)$ yarı basit değildir.
:::

::: lean thm:artw-commutative
:::

Madde 3 hızlı örnekler verir. $\mathbb{Q}$ üzerinde $x^3 - x = x(x - 1)(x + 1)$ olduğundan $\mathbb{Q}[x]/(x^3 - x) \cong \mathbb{Q}^3$ olur. $\mathbb{R}$ üzerinde $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$ olduğundan $\mathbb{R}[x]/(x^4 - 1) \cong \mathbb{R} \times \mathbb{R} \times \mathbb{C}$ olur, bu da $\mathbb{R}[C_4]$'tür. $\mathbb{F}_2$ üzerinde $x^3 + 1 = (x + 1)(x^2 + x + 1)$ olduğundan $\mathbb{F}_2[x]/(x^3 + 1) \cong \mathbb{F}_2 \times \mathbb{F}_4$ olur. $\mathbb{Z}/12$ halkası Artin halkasıdır ama cisimlerin çarpımı değildir, çünkü $6^2 = 36 \equiv 0$ olur. Madde 3'teki ispatın aynısı $\mathbb{Z}$ üzerinde de çalışır: $2^2$, $12$'yi böldüğü için $12/2 = 6$ sınıfı sıfırdan farklı bir nilpotent elemandır.

Karakteristik $p$ olduğunda $x^p - 1 = (x - 1)^p$ polinomunun kare çarpanı vardır. $\mathbb{F}_p[C_p] \cong \mathbb{F}_p[x]/((x - 1)^p)$ halkasında sıfırdan farklı $x - 1$ nilpotent elemanı bulunur, bu yüzden halka yarı basit değildir. Bu, @thm:ssm-cyclic-group teoreminin $\operatorname{char} k \mid n$ durumudur.

Madde 3'teki koşul “kare çarpan yok” koşuludur ve bu, “katlı kök yok” koşulundan daha zayıftır. $\mathbb{Q}$ üzerinde ikisi aynıdır ve @alg:ssm-test algoritmasındaki $\gcd(f, f')$ testi ikisini de belirler. $k = \mathbb{F}_p(t)$ üzerinde $f = x^p - t$ polinomu indirgenemezdir, bu yüzden $k[x]/(f)$ bir cisimdir. Yine de $f' = 0$ olur ve $f$'nin bir parçalanma cismi üzerinde katlılığı $p$ olan tek bir kökü vardır (@ex:sepn-xp-t). @pit:ssm-derivative-char-p aynı örnekle operatörler için karşılaşır.

Cisimlerin çarpımındaki idempotent elemanları listelemek kolaydır. $K_1 \times \dots \times K_m$ içinde $e^2 = e$ olan bir elemanın her koordinatı $0$ ya da $1$'dir, bu yüzden $2^m$ tane idempotent vardır. $\mathbb{Q}[x]/(x^3 - x)$ için üç ilkel idempotent Lagrange polinomlarıdır:
$$ e_0 = 1 - x^2 , \qquad e_1 = \tfrac{1}{2}(x^2 + x) , \qquad e_{-1} = \tfrac{1}{2}(x^2 - x) , $$
burada $b = a$ ise $e_a(b) = 1$, $x^3 - x$'in öbür kökleri $b$ için ise $0$'dır. Toplamları $1$ eder.

::: check chk:artw-commutative
1. $\mathbb{Q}[x]/(x^4 - 1)$ ve $\mathbb{C}[x]/(x^4 - 1)$ halkalarını cisimlerin çarpımı olarak yazın.
2. $\mathbb{F}_3[x]/(x^2 + 1)$ yarı basit midir? $\mathbb{F}_2[x]/(x^2 + 1)$ yarı basit midir?
3. Hangi $n$ için $\mathbb{Z}/n$ yarı basit bir halkadır?
:::
