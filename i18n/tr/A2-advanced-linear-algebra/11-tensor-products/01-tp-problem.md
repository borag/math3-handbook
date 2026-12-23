---
title: Çift doğrusal dönüşümleri doğrusal dönüşümlere çevirmek
source: content/A2-advanced-linear-algebra/11-tensor-products/01-tp-problem.md
source_hash: "22767790"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$v \in F^2$ ve $w \in F^3$ alın ve şu matrisi düşünün:
$$ M = \begin{bmatrix} 1 & 0 & 2 \\ 0 & 1 & -1 \end{bmatrix}. $$
$\beta(v, w) = v^{\mathsf T} M w = v_1 w_1 + 2 v_1 w_3 + v_2 w_2 - v_2 w_3$ sayısı altı sayıya, yani $v$ ve $w$'nin koordinatlarına bağlıdır. Bu sayı, bu altı sayının doğrusal bir fonksiyonu değildir: $\beta(2v, 2w) = 4\beta(v, w)$. Ama $w$'yi sabitlerseniz $v$'nin doğrusal bir fonksiyonudur, $v$'yi sabitlerseniz $w$'nin doğrusal bir fonksiyonudur. Her terim, $v$'nin bir koordinatı ile $w$'nin bir koordinatının çarpımıdır.

::: definition def:tp-bilinear (Çift doğrusal dönüşüm)
$V$, $W$ ve $U$, $F$ üzerinde vektör uzayları olsun. Bir $\beta : V \times W \to U$ dönüşümü, değişkenlerden biri sabitken öbür değişkende doğrusal ise bu dönüşüme **çift doğrusal dönüşüm** (bilinear map) denir:
$$ \beta(v + v', w) = \beta(v, w) + \beta(v', w), \qquad \beta(cv, w) = c\,\beta(v, w), $$
$$ \beta(v, w + w') = \beta(v, w) + \beta(v, w'), \qquad \beta(v, cw) = c\,\beta(v, w), $$
her $v, v' \in V$, $w, w' \in W$ ve $c \in F$ için.
:::

::: lean def:tp-bilinear
:::

$U = F$ ve $W = V$ olduğunda bu, Bölüm 10'un konusu olan bir çift doğrusal formdur. Burada iki uzay farklı olabilir ve değerler herhangi bir $U$ uzayında yer alabilir.

::: example ex:tp-bilinear-maps (Çarpımlar çift doğrusaldır)
Bu dönüşümlerin her biri çift doğrusaldır. Kontroller, dağılma özellikleri ve A1'deki skaler kuralları ile yapılır.

1. İç çarpım $F^n \times F^n \to F$, $(v, w) \mapsto v^{\mathsf T} w$.
2. Dış çarpım $F^m \times F^n \to F^{m \times n}$, $(v, w) \mapsto v w^{\mathsf T}$. Değeri, elemanları $v_i w_j$ olan $m \times n$ matristir.
3. Matris çarpımı $F^{m \times n} \times F^{n \times p} \to F^{m \times p}$, $(A, B) \mapsto AB$.
4. Polinomların çarpımı $P_a \times P_b \to P_{a+b}$. Burada $P_d$, derecesi en çok $d$ olan polinomların uzayıdır.
5. Vektörel çarpım $\mathbb{R}^3 \times \mathbb{R}^3 \to \mathbb{R}^3$.
:::

Çift doğrusal bir dönüşüm, ikililerin $V \times W$ uzayı üzerinde doğrusal bir dönüşüm değildir. $(v, w)$ ikilisi $(v, 0) + (0, w)$ toplamıdır ve $\beta(v, 0) = \beta(0, w) = 0$ olduğundan doğrusal bir dönüşüm $\beta(v, w) = 0$ verirdi. İki kavram yalnızca sıfır dönüşümde örtüşür. Yine de çift doğrusal bir dönüşüm, doğrusal bir dönüşüm gibi, sonlu bir değer tablosuyla anlatılabilir.

::: proposition prop:tp-bilinear-basis (Çift doğrusal dönüşüm, taban ikililerindeki değerleriyle belirlenir)
$e_1, \dots, e_m$, $V$'nin bir tabanı ve $f_1, \dots, f_n$, $W$'nin bir tabanı olsun. $U$'daki herhangi $mn$ tane $u_{ij}$ vektörü için, öyle tek bir $\beta : V \times W \to U$ çift doğrusal dönüşümü vardır ki her $i$ ve $j$ için $\beta(e_i, f_j) = u_{ij}$ olur. Bu dönüşüm şudur:
$$ \beta(v, w) = \sum_{i=1}^{m} \sum_{j=1}^{n} v_i w_j\, u_{ij}, \qquad v = \sum_i v_i e_i, \quad w = \sum_j w_j f_j. $$ {#eq:tp-bilinear-coordinates}
:::

::: proof
$\beta$ çift doğrusal ise önce birinci yuvadaki $v$'yi, sonra ikinci yuvadaki $w$'yi açın: $\beta(v, w) = \sum_i v_i \beta(e_i, w) = \sum_i \sum_j v_i w_j \beta(e_i, f_j)$. Demek ki $\beta(e_i, f_j)$ değerleri $\beta$'yı belirler. Tersine, @eq:tp-bilinear-coordinates eşitliğinin sağ tarafı çift doğrusaldır, çünkü $v_i$ koordinatları $v$'de, $w_j$ koordinatları $w$'de doğrusaldır ve bu ifade $(e_i, f_j)$ noktasında $u_{ij}$ değerini alır.
:::

::: lean prop:tp-bilinear-basis
:::

Böylece $V \times W \to U$ çift doğrusal dönüşümleri, boyutu $mn \dim U$ olan bir vektör uzayı oluşturur. Bu boyut, $mn$ boyutlu bir uzaydan $U$'ya giden doğrusal dönüşümlerin boyutuyla aynıdır. $V \times W \to F$ çift doğrusal dönüşümleri, $mn$ sayıdan oluşan tablolardır: yukarıdaki $\beta$ dönüşümü için $u_{ij}$, $M_{ij}$ elemanıdır. Bu durum bölümün problemini akla getirir.

*Problem.* $mn$ boyutlu bir $T$ uzayı ve şu özelliği taşıyan bir $\otimes : V \times W \to T$ çift doğrusal dönüşümü bulun: her $\beta : V \times W \to U$ çift doğrusal dönüşümü, $T$ üzerinde bir doğrusal dönüşümün $\otimes$ ile bileşkesidir.

$V = F^m$ ve $W = F^n$ için @ex:tp-bilinear-maps örneğindeki dış çarpım bir adaydır ve $T$, $m \times n$ matrislerin uzayıdır. Taban ikililerindeki değerleri $u_{ij}$ olan bir $\beta$ çift doğrusal dönüşümü, matrisler üzerinde $L(X) = \sum_{i, j} X_{ij} u_{ij}$ doğrusal dönüşümünü verir ve $L(v w^{\mathsf T}) = \sum v_i w_j u_{ij} = \beta(v, w)$ olur. Yani $\beta = L \circ \otimes$. Sonraki kısım bunu tabanlara bağlı olmayan bir tanıma dönüştürür.

Dış çarpımın görüntüsü bir alt uzay değildir. Bu görüntü $v w^{\mathsf T}$ matrislerinin, yani rankı en çok 1 olan matrislerin kümesidir ve bu tür iki matrisin toplamının rankı 2 olabilir:
$$ e_1 e_1^{\mathsf T} + e_2 e_2^{\mathsf T} = \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix} + \begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix} = I. $$
Yani $T$ uzayı $v \otimes w$ değerleri tarafından gerilir ama elemanlarının çoğu bu biçimde değildir. @fig:tp-rank-one-cone içindeki resim bunu simetrik $2 \times 2$ matrisler için çiziyor. Rankı en çok 1 olan matrisler bir koni oluşturur ve koninin iki noktasının toplamı koninin iç bölgesine düşer.

::: figure fig:tp-rank-one-cone {fig=a2-tp-rank-one-cone width=0.5}
Gerçek simetrik $\begin{bmatrix} a & b \\ b & c \end{bmatrix}$ matrisleri, uzayın $\bigl(\tfrac{a - c}{2}, b, \tfrac{a + c}{2}\bigr)$ noktaları olarak. Rankı en çok 1 olan ve $a, c \ge 0$ koşulunu sağlayanlar, yani $v v^{\mathsf T}$ matrisleri, $ac = b^2$ konisini doldurur. $P = e_1 e_1^{\mathsf T}$ ve $Q = e_2 e_2^{\mathsf T}$ noktaları koni üzerindedir ama $P + Q = I$ koninin içinde yer alır ve rankı 2'dir.
:::

::: check chk:tp-problem
1. $F^2 \times F^2$ üzerinde $(v, w) \mapsto v_1 w_2 - v_2 w_1$ çift doğrusal mıdır? $(v, w) \mapsto v_1 v_2$ çift doğrusal mıdır?
2. Kısmın başındaki $\beta(v, w) = v^{\mathsf T} M w$ dönüşümünün $\beta(e_i, f_j)$ değerlerini verin.
3. $F^2 \times F^3 \to F^4$ çift doğrusal dönüşümlerinin uzayının boyutu kaçtır?
:::
