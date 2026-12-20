---
title: Operatörlerin polinomları
source: content/A2-advanced-linear-algebra/05-polynomials-of-operators/index.md
source_hash: "d262a65f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ olsun. Gerçek $2 \times 2$ matrisler $4$ boyutlu bir uzay oluşturur ve $I$, $A$, $A^2$, $A^3$ bu uzayın dört noktasıdır. Bu noktalar bağımsız değildir. Kısa bir hesap şunu verir:
$$ A^2 = \begin{bmatrix} 7 & 10 \\ 15 & 22 \end{bmatrix} = 5A + 2I, \qquad A^3 = \begin{bmatrix} 37 & 54 \\ 81 & 118 \end{bmatrix} = 27A + 10I. $$
Demek ki $A^2$ ve $A^3$, $I$ ve $A$'nın gerdiği düzlemde yer alır (@fig:minp-opening) ve $A$'nın her kuvveti de öyledir. $m(x) = x^2 - 5x - 2$ polinomu $A$'yı sıfırlar: $m(A) = A^2 - 5A - 2I = 0$. Kökleri olan $\tfrac{1}{2}(5 \pm \sqrt{33})$, $A$'nın özdeğerleridir. $A(A - 5I) = 2I$ eşitliğinden ters matrisi okuruz: $A^{-1} = \tfrac{1}{2}(A - 5I)$. Satır indirgemeye gerek kalmaz.

::: figure fig:minp-opening {fig=a2-minp-opening width=0.8}
$I$, $A$, $A^2$ ve $A^3$'ün koordinatları. Bunlar, $2 \times 2$ matrislerin $4$ boyutlu uzayı içinde $I$ ve $A$'nın gerdiği düzlemde gösterilir. $A^2 = 5A + 2I$ ve $A^3 = 27A + 10I$ kuvvetleri bu düzlemden çıkmaz.
:::

Her kare matris böyle davranır. $n$ boyutlu bir uzayda bir $T$ operatörünün kuvvetleri $n^2$ boyutlu bir uzayda yer alır, bu yüzden bir polinom $T$'yi sıfırlar. $T$'yi sıfırlayan en küçük dereceli polinom, $T$'nin minimal polinomudur. Bu polinom $T$'nin özdeğerlerini taşır, $T$'nin köşegenleştirilebilir olup olmadığını söyler ve çarpanları $V$'yi değişmez alt uzaylara ayırır. Bu bölüm önce herhangi bir cisim üzerindeki polinomların aritmetiğini ispatlar: kalanlı bölme, Öklid algoritması ve tek türlü çarpanlara ayırma. Sonra bu aritmetiği operatörlere uygular ve Cayley-Hamilton teoremini ispatlar: karakteristik polinom operatörü sıfırlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- herhangi bir cisim üzerinde polinomları bölmek, en büyük ortak bölenlerini Öklid algoritmasıyla bulmak ve Bézout polinomlarını bulmak;
- küçük dereceli bir polinomun $\mathbb{Q}$, $\mathbb{R}$, $\mathbb{C}$ ya da $\mathbb{F}_p$ üzerinde indirgenemez olup olmadığına karar vermek;
- $p(A)$'yı hesaplamak ve $T$'nin polinomlarının birbirleriyle değişmeli olduğunu kullanmak;
- bir matrisin minimal polinomunu elle ve Krylov dizisiyle bulmak;
- Cayley-Hamilton teoremini ispatlamak ve tersler ile bir matrisin yüksek kuvvetleri için kullanmak;
- bir uzayı, minimal polinomun çarpanlarıyla, $T$'nin polinomu olan izdüşümler yardımıyla değişmez alt uzaylara ayırmak;
- minimal polinomdan bir operatörün köşegenleştirilebilir olup olmadığına karar vermek;
- bir operatörü, değişmeli olan köşegenleştirilebilir bir operatörle nilpotent bir operatörün toplamı olarak yazmak.

## Ön koşullar

Okul ciltlerinden polinomları, derecelerini, uzun bölmeyi ve iki polinomun en büyük ortak bölenini gerçek sayılar üzerinde kullanıyoruz. Kısım 5.1 bu bilgileri herhangi bir cisim üzerinde yeniden ispatlar. F1'den tam sayılar için [[euclidean-algorithm|Öklid algoritmasını]] ve [[bezout-identity|Bézout özdeşliğini]] kullanıyoruz, çünkü polinomlar için ispatlar aynı biçimdedir. A1'den [[determinant]] ve [[adjugate|ek matris]], bir matrisin [[eigenvalue|özdeğerleri]] ve [[eigenvector|özvektörleri]], [[characteristic-polynomial|karakteristik polinom]], [[diagonalizable|köşegenleştirilebilir]] matrisler ve [[matrix-exponential|matris üsteli]] kullanılır. Bölüm 4'ten birçok alt uzayın [[direct-sum-family|direkt toplamlarını]], [[projection-operator|izdüşümleri]], [[invariant-subspace|değişmez alt uzayları]] ve karakteristik polinomu parçalanan bir operatörün üçgen biçimini kullanıyoruz.
