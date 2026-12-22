---
title: Cayley-Hamilton teoremi
source: content/A2-advanced-linear-algebra/05-polynomials-of-operators/04-minp-cayley-hamilton.md
source_hash: "cf65264a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki kısımdaki boyut sayımı, derecesi en çok $n^2$ olan bir sıfırlayan polinom verir. Gerçek çok daha iyidir: derecesi $n$ olan $\chi_A(x) = \det(xI - A)$ karakteristik polinomu $A$'yı sıfırlar.

::: theorem thm:minp-cayley-hamilton (Cayley-Hamilton)
$F$ cismi üzerindeki $n \times n$ türünden her $A$ matrisi için $\chi_A(A) = 0$. Dolayısıyla $m_A$, $\chi_A$'yı böler ve $\deg m_A \leq n$. Aynı sonuç, boyutu $n$ olan bir uzay üzerindeki $T$ operatörü için de geçerlidir.
:::

::: lean thm:minp-cayley-hamilton
:::

$n = 2$ için teorem $A^2 - (\operatorname{tr} A) A + (\det A) I = 0$ olduğunu söyler. Bunu elemanlardan kontrol edebilirsiniz. Bölümün başındaki matris için $\operatorname{tr} A = 5$ ve $\det A = -2$ olur ve bu eşitlik $A^2 = 5A + 2I$ biçimini alır.

::: pitfall pit:minp-fake-proof (A'yı determinantın içine koymak)
“$\det(xI - A)$ ifadesinde $x = A$ alın, $\det(AI - A) = \det 0 = 0$ bulun.” Bu bir ispat değildir. $\det(AI - A)$ bir skalerdir, $\chi_A(A)$ ise bir matristir. $xI - A$ matrisinin elemanları skaler bir $x$ değişkeninin polinomlarıdır. Elemanların içinde $x$'in yerine bir matris koyup sonra determinantı alamayız.
:::

İspat ek matrisi kullanır. A1'de bir cisim üzerindeki matris için $M \operatorname{adj}(M) = \det(M) I$ olduğunu ispatlamıştık (A1, @prop:adjugate). İspat yalnızca kofaktör açılımını, yani elemanların toplamlarını ve çarpımlarını kullandı. Bu yüzden eşitlik, elemanları $x$'in polinomları olan matrisler için de geçerlidir, çünkü bu elemanlar aynı kurallarla toplanır ve çarpılır.

::: proof
$B(x) = \operatorname{adj}(xI - A)$ olsun. $B(x)$'in her elemanı $xI - A$'nın bir kofaktörü, yani boyutu $n - 1$ olan bir determinanttır. Bu yüzden derecesi en çok $n - 1$ olan bir polinomdur. Her $x$ kuvvetinin katsayılarını bir matriste toplayın:
$$ B(x) = B_0 + B_1 x + \dots + B_{n-1} x^{n-1}, $$
burada $B_k$, $F$ üzerinde matrislerdir. $\chi_A(x) = c_0 + c_1 x + \dots + c_{n-1} x^{n-1} + x^n$ yazın. $(xI - A) B(x) = \chi_A(x) I$ eşitliği, polinom elemanlı matrisler için geçerlidir. İki tarafta her $x$ kuvvetinin katsayılarını karşılaştırın:
$$ -AB_0 = c_0 I, \qquad B_{k-1} - AB_k = c_k I \;\; (1 \leq k \leq n - 1), \qquad B_{n-1} = I. $$
$x^k$ için olan eşitliği soldan $A^k$ ile çarpın ve hepsini toplayın:
$$ -AB_0 + (AB_0 - A^2 B_1) + (A^2 B_1 - A^3 B_2) + \dots + A^n B_{n-1} = c_0 I + c_1 A + \dots + c_{n-1} A^{n-1} + A^n. $$
Solda her terim bir sonrakini götürür (@fig:minp-cayley-hamilton-2x2) ve toplam $0$ olur. Sağ taraf $\chi_A(A)$'dır. Diğer iddialar @thm:minp-minimal-polynomial sonucundan ve $T$'nin bir tabandaki matrisinden çıkar.
:::

::: figure fig:minp-cayley-hamilton-2x2 {fig=a2-minp-cayley-hamilton-2x2 width=0.85}
$n = 2$ olmak üzere $A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ için ispat. Satırlar, $x^0$, $x^1$ ve $x^2$ için olan eşitliklerin $I$, $A$ ve $A^2$ ile çarpılmış hâlidir. Solda her çarpım bir sonraki satırdakini götürür. Sağda toplam $\chi_A(A) = A^2 - 5A - 2I$ olur.
:::

Teorem, 1858'de onu ifade eden ve $2 \times 2$ ile $3 \times 3$ matrisler için kontrol eden Arthur Cayley'nin ve kuaterniyonlar için bir özel durumunu bulan William Rowan Hamilton'un adını taşır. Ferdinand Georg Frobenius, 1878'de her $n$ için ilk ispatı verdi (notlara bakın).

## Sonuçlar

Minimal polinomun ve karakteristik polinomun $F$ içindeki kökleri aynıdır: ikisinin de kökleri özdeğerlerdir (@thm:minp-minimal-polynomial ve A1). $\chi_T$ parçalanıyorsa ve farklı özdeğerleri $\lambda_1, \dots, \lambda_k$ ise minimal polinom şu biçimde olmalıdır:
$$ \chi_T = \prod_{i=1}^{k} (x - \lambda_i)^{a_i}, \qquad m_T = \prod_{i=1}^{k} (x - \lambda_i)^{e_i}, \qquad 1 \leq e_i \leq a_i, $$
burada $a_i$, $\lambda_i$'nin cebirsel katlılığıdır. Bölüm 6, $e_i$'nin $\lambda_i$ için en büyük Jordan bloğunun boyutu olduğunu gösterir. Genel olarak $\chi_T$'nin her indirgenemez çarpanı $m_T$'yi böler (@exr:minp-same-factors).

Teorem hesap yapmaya da yarar. $\chi_A = c_0 + c_1 x + \dots + x^n$ ise $c_0 = \chi_A(0) = \det(-A) = (-1)^n \det A$ olur. $A$ tersinirse $c_0 \neq 0$ olur ve
$$ A(c_1 I + c_2 A + \dots + A^{n-1}) = -c_0 I \quad \text{eşitliğinden} \quad A^{-1} = -\frac{1}{c_0}\left(c_1 I + c_2 A + \dots + A^{n-1}\right). $$
Yani $A^{-1}$, $A$'nın bir polinomudur. Aynı yol $\chi_A$ yerine $m_A$ ile de işler ve $m_A \neq \chi_A$ olduğunda daha küçük dereceli bir polinom verir.

Yüksek kuvvetler de aynı yolla indirgenir. $A^N$'yi bulmak için $x^N$'yi $m_A$'ya (ya da $\chi_A$'ya) bölün: $\deg r < \deg m_A$ olmak üzere $x^N = q(x) m_A(x) + r(x)$. O zaman $A^N = q(A) m_A(A) + r(A) = r(A)$ olur.

::: example ex:minp-power (Bir kaymanın yüzüncü kuvveti)
$A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ olsun; bu matris için $m_A = (x - 1)^2$'dir. $x^{100}$'ü $(x - 1)^2$'ye bölün. $r(x) = \alpha + \beta x$ kalanı, $x^{100}$'ün $1$'deki değeri olan $r(1) = 1$ eşitliğini sağlar. $x^{100} = q(x)(x - 1)^2 + r(x)$ eşitliğinin türevini alın ve $x = 1$ koyun: $\beta = r'(1) = 100$. Böylece $r(x) = 100x - 99$ olur ve
$$ A^{100} = 100A - 99I = \begin{bmatrix} 1 & 100 \\ 0 & 1 \end{bmatrix}. $$
:::

Örnekteki yöntem, $m_A$ parçalandığı sürece çalışır: katlılığı $e$ olan bir $\lambda$ kökünde $r$ kalanı, $x^N$ ile değerinde ve ilk $e - 1$ türevinde aynıdır. Bölüm 6 bunu $e^{tA}$ için kullanır.

::: check chk:minp-cayley-hamilton
$A = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$ için Cayley-Hamilton teoremini kullanarak $A^{-1}$'i $A$'nın bir polinomu olarak yazın ve cevabı kontrol edin.
:::
