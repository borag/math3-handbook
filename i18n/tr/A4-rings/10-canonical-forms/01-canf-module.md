---
title: Bir operatörün modülü
source: content/A4-rings/10-canonical-forms/01-canf-module.md
source_hash: "197a7374"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$V$, bir $F$ cismi üzerinde sonlu boyutu $n$ olan bir vektör uzayı ve $T$ de $V$ üzerinde bir operatör olsun. Bölüm 8, $V$'yi $F[x]$ üzerinde bir modül yaptı (@ex:modh-examples). Önce tanımı hatırlıyoruz, sonra Bölüm 8 ve 9'un bu modül hakkında söylediklerini listeliyoruz.

::: definition def:canf-module-of-operator (Operatörün modülü)
$T$ operatörünün [[module-of-operator|modülü]], elemanları $V$'nin vektörleri, toplamı $V$'nin toplamı ve çarpımı şu olan $V_T$ $F[x]$-modülüdür:
$$ f \cdot v = f(T)\,v \qquad (f \in F[x],\ v \in V) . $$
$F$ üzerinde $n \times n$ bir $A$ matrisi için $V_A$, $F^n$ üzerinde $T(v) = Av$ operatörünün $V_T$ modülüdür.
:::

::: lean def:canf-module-of-operator
:::

$F[x]$'in sabitleri $V$'nin skalerleri gibi etki eder. Bu yüzden $V$'nin $F$ üzerindeki bir tabanı, $V_T$'yi $F[x]$ üzerinde üretir. Dolayısıyla $V_T$ sonlu üreteçlidir. $V_T$ modülü $T$'yi de hatırlar, çünkü $x \cdot v = Tv$. @ex:modh-homomorphisms gereğince ancak ve ancak $A$ ile $B$ benzer ise $V_A \cong V_B$ olur. Yani matrislerin benzerlik farkıyla sınıfları, $V_A$ modüllerinin izomorfizma farkıyla sınıflarıdır.

::: proposition prop:canf-submodules-invariant (Alt modüller ve devirli alt modüller)
$T$, $V$ üzerinde bir operatör olsun ve $\dim V = n$ olsun.

1. $V_T$'nin alt modülleri, $V$'nin $T$-değişmez alt uzaylarıdır.
2. $V_T$'nin $F[x]\,v$ devirli alt modülü, A2'deki $Z(v) = \operatorname{span}(v, Tv, T^2 v, \dots)$ devirli alt uzayıdır.
3. $V_T$'nin her elemanı bir burulma elemanıdır. Yani $V_T$, $F[x]$ üzerinde sonlu üreteçli bir burulma modülüdür ve rankı $0$'dır.
:::

::: proof
1. Bir alt modül, her $f \in F[x]$ ile çarpma altında kapalı olan bir alt gruptur. Sabitlerle çarpma altında kapalı olmak alt uzay olmak demektir, $x$ ile çarpma altında kapalı olmak ise $T$-değişmez olmak demektir. O zaman her $f$ polinomuyla çarpma altında da kapalıdır, çünkü $f(T)$, $T$'nin kuvvetlerinin bir bileşimidir.
2. $F[x]\,v = \{ f(T) v : f \in F[x] \}$ ve bu küme, $T^k v$ vektörlerinin gerdiği uzaydır.
3. $v, Tv, \dots, T^n v$ olan $n + 1$ vektör bağımlıdır, yani en az biri sıfırdan farklı $c_k$ katsayıları için $\sum_{k=0}^{n} c_k T^k v = 0$ olur. O zaman $f = \sum c_k x^k$ sıfırdan farklı bir polinomdur ve $f \cdot v = 0$ olur. Bir burulma modülünün rankı, @thm:snf-uniqueness içindeki rankın tekliği gereğince $0$'dır.
:::

::: lean prop:canf-submodules-invariant
:::

Madde 3'ün ispatı Cayley-Hamilton teoremini kullanmaz. @sec:canf-cayley-hamilton bu teoremi yapı teoreminden yeniden ispatlar, bu yüzden teorem araçlar arasında yer almamalıdır.

Bir modülün sıfırlayanı, her elemanı sıfırlayan halka elemanlarının idealidir (@sec:modh-torsion). $V_T$ için bu, eski bir tanıdıktır.

::: proposition prop:canf-annihilator-minpoly (Sıfırlayan, minimal polinomdur)
$\operatorname{Ann}(V_T) = (m_T)$ olur; burada $m_T$, $T$'nin minimal polinomudur. $v \in V$ için $\operatorname{Ann}(v) = (m_{T,v})$ olur.
:::

::: proof
Bir $f$ polinomu ancak ve ancak her $v$ için $f(T) v = 0$, yani $f(T) = 0$ ise $\operatorname{Ann}(V_T)$ içindedir. @thm:minp-minimal-polynomial gereğince bu $f$ polinomları $m_T$'nin katlarıdır. Aynı biçimde ancak ve ancak $m_{T,v} \mid f$ ise $f \cdot v = 0$ olur.
:::

::: lean prop:canf-annihilator-minpoly
:::

Yani A2'deki minimal polinom, Bölüm 8'deki sıfırlayandır ve bir vektörün minimal polinomu, bir elemanın sıfırlayanıdır. @prop:modh-cyclic gereğince $F[x]\,v$ devirli alt modülü $F[x]/(m_{T,v})$ ile izomorftur. $F[x]/(f)$ bölüm halkasının $F$ üzerindeki boyutu, kalanlı bölme gereğince $\deg f$ olur. Dolayısıyla @thm:rcf-cyclic-companion içindeki gibi $\dim Z(v) = \deg m_{T,v}$ olur.

::: example ex:canf-module (Devirli bir vektör ve devirli olmayan bir vektör)
$A$ şu matris olsun:
$$ A = \begin{pmatrix} 0 & 0 & 1 \\ -2 & 3 & 0 \\ -2 & 2 & 1 \end{pmatrix} $$
Bu, @fig:canf-opening içindeki matristir ve $\mathbb{Q}^3$ üzerinde etki eder.

1. $v = e_3$ için $Av = (1, 0, 1)$ ve $A^2 v = (1, -2, -1)$ olur. Bu üç vektör bağımsızdır: sütunları bu vektörler olan matrisin determinantı $-2$'dir. Yani $Z(e_3) = \mathbb{Q}^3$ olur ve $e_3$, $V_A$'yı üretir. O zaman $V_A \cong \mathbb{Q}[x]/(m_{A,e_3})$ devirli bir modüldür. Sonraki vektör $A^3 v = (-1, -8, -7) = 4A^2 v - 5Av + 2v$ olduğundan $m_{A,e_3} = x^3 - 4x^2 + 5x - 2 = (x - 1)^2 (x - 2)$ olur.
2. $u = e_1$ için $Au = (0, -2, -2)$ ve $A^2 u = (-2, -6, -6) = 3Au - 2u$ olur. Yani $m_{A,e_1} = x^2 - 3x + 2 = (x - 1)(x - 2)$ olur ve $Z(e_1)$ bir düzlemdir. Bu düzlem, $V_A$'nın $\mathbb{Q}[x]/((x - 1)(x - 2))$ ile izomorf bir alt modülüdür.

$V_A$ devirli olduğundan ve sıfırlayanı $((x - 1)^2(x - 2))$ olduğundan $m_A = (x - 1)^2 (x - 2)$ olur. @fig:canf-cyclic-vectors içindeki resim iki diziyi gösteriyor.
:::

::: figure fig:canf-cyclic-vectors {fig=a4-canf-cyclic-vectors width=0.95}
@ex:canf-module içindeki $A$ matrisi için $v$, $Av$ ve $A^2 v$ vektörleri. Solda: üç vektörü de aynı düzlemde duran $u = e_1$; bu düzlem $Z(e_1)$ devirli alt uzayıdır. Sağda: üç vektörü $\mathbb{Q}^3$'ü geren $v = e_3$. $v, Av, A^2 v$ tabanında $A$'nın matrisi, $(x - 1)^2(x - 2)$'nin eşlik matrisidir.
:::

::: check chk:canf-module
1. $A = \operatorname{diag}(1, 2)$ olsun. $V_A$ devirli midir? $\operatorname{Ann}(V_A)$ ve $\operatorname{Ann}(e_1)$'i bulun.
2. $A = I_2$ olsun. $V_A \cong F[x]/(x - 1) \oplus F[x]/(x - 1)$ olduğunu ve $V_A$'nın devirli olmadığını gösterin.
3. $A = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ için $\mathbb{R}^2$'nin hangi alt uzayları $V_A$'nın alt modülleridir?
:::
