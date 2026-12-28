---
title: Householder QR geriye doğru kararlıdır
source: content/C3-numerical-linear-algebra/04-qr-least-squares/04-qrl-stability.md
source_hash: "84e42610"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A2, Householder QR'nin geriye doğru kararlı olduğunu söyledi (@prop:nla-householder-stable) ve ispatı bu cilde bıraktı. İspat üç lemmadan oluşur ve [@higham2002] kaynağında Bölüm 19'u izliyoruz.

## İzini sürmediğimiz sabitler

Bu sınırlardaki sabitler, normun hesaplanma biçimi gibi ayrıntılara bağlıdır, bu yüzden onları gizleriz. Bir $k$ tam sayısı için şunu tanımlayalım:
$$ \tilde{\gamma}_k = \frac{c k u}{1 - c k u} , $$ {#eq:qrl-gamma-tilde}
Burada $c$, değerini belirtmediğimiz ve bir satırdan ötekine değişebilen küçük bir tam sayı sabitidir. @lem:bks-gamma-rules içindeki kurallar, gerektiğinde $c$ büyütülerek $\tilde{\gamma}_k$ için de geçerlidir. Özellikle $(1 + \tilde{\gamma}_k)(1 + \tilde{\gamma}_j) \le 1 + \tilde{\gamma}_{k + j}$ ve $j \tilde{\gamma}_k \le \tilde{\gamma}_{jk}$ olur. Her yerde, $x \in \mathbb{R}^m$ vektörü için yansıma $P = I - \beta v v^{\mathsf T}$ biçimindedir. Burada $v = x - \alpha e_1$, $\alpha = -\operatorname{sign}(x_1) \lVert x \rVert_2$ ve $\beta = 2/(v^{\mathsf T} v)$ alınır. `House` fonksiyonunun yaptığı gibi $v$'yi $v_1 = 1$ olacak biçimde ölçeklemek her elemana bir yuvarlama ekler ve aşağıda hiçbir şeyi değiştirmez.

## Tek bir yansıma

::: lemma lem:qrl-house-computed (Hesaplanan yansıma) {lean="none: the rounding model is an assumption about the hardware, as in A2"}
$x \in \mathbb{R}^m$ için @eq:bks-model altında hesaplanan vektör ve sayı $\hat{v}$ ve $\hat{\beta}$ olsun. O zaman eleman bazında $\lvert \Delta v \rvert \le \tilde{\gamma}_m \lvert v \rvert$ olmak üzere $\hat{v} = v + \Delta v$ olur ve $\lvert \tilde{\theta}_m \rvert \le \tilde{\gamma}_m$ olmak üzere $\hat{\beta} = \beta (1 + \tilde{\theta}_m)$ olur.
:::

::: proof
$i \ge 2$ için $v_i = x_i$ elemanları kesindir. $\lVert x \rVert_2$ normu, $m$ karenin toplamı ve ardından bir karekökten oluşur. Bu yüzden @lem:bks-gamma-rules gereğince en çok $\gamma_{m + 2}$ bağıl hatayla hesaplanır. O zaman $\hat{\alpha} = \alpha (1 + \theta_{m + 2})$ olur. $v_1 = x_1 - \alpha$ elemanı aynı işaretli iki sayının toplamıdır, bu yüzden her terimin bağıl hatası toplama geçer: $\hat{v}_1 = v_1 (1 + \theta_{m + 3})$. Son olarak @eq:qrl-beta hesabına göre $v^{\mathsf T} v = 2 \lVert x \rVert_2 (\lVert x \rVert_2 + \lvert x_1 \rvert)$ olur, dolayısıyla $\beta = 1/(\lVert x \rVert_2 (\lVert x \rVert_2 + \lvert x_1 \rvert))$ olur. Bu sayı, hesaplanan normdan iki pozitif sayının toplamı, bir çarpım ve bir bölmeyle oluşturulur. Böylece $\hat{\beta} = \beta (1 + \theta_{2m + 8})$ olur ve bu, istenen biçimdedir.
:::

Sonraki lemma ispatın kalbidir. Hesaplanan sonucu, ortogonal olmayan $\hat{P}$ ile değil, $x$ vektörü için kesin yansıma $P$ ile karşılaştırır.

::: lemma lem:qrl-apply-reflection (Hesaplanan bir yansımayı uygulamak) {lean="none: the rounding model is an assumption about the hardware, as in A2"}
$b \in \mathbb{R}^m$ olsun ve $\hat{y}$, @eq:bks-model altında $b - \hat{\beta} (\hat{v}^{\mathsf T} b) \hat{v}$ hesaplanarak elde edilen sonuç olsun. Burada $\hat{v}$ ve $\hat{\beta}$, @lem:qrl-house-computed içindeki gibidir. O zaman şunlar geçerlidir:
$$ \hat{y} = P b + f , \qquad \lVert f \rVert_2 \le \tilde{\gamma}_m \lVert b \rVert_2 . $$ {#eq:qrl-apply}
$b = x$ olduğunda ve program $\hat{y}$'nin ilk elemanını hesaplamak yerine $\hat{\alpha}$'ya, ötekileri sıfıra eşitlediğinde de aynısı geçerlidir.
:::

::: proof
@prop:bks-dot-order gereğince hesaplanan iç çarpım, $\lvert \Delta \rvert \le \gamma_m \lvert \hat{v} \rvert$ olmak üzere $(\hat{v} + \Delta)^{\mathsf T} b$ değeridir. @lem:qrl-house-computed ve $\tilde{\gamma}$ kurallarıyla, hesaplanan $\hat{s} = \operatorname{fl}(\hat{\beta} \, \hat{v}^{\mathsf T} b)$ sayısı ve $\hat{s} \hat{v}$ vektörü, eleman bazında şu eşitsizliği sağlar:
$$ \lvert \operatorname{fl}(\hat{s} \hat{v}) - \beta (v^{\mathsf T} b) v \rvert \le \tilde{\gamma}_m \, \beta \, (\lvert v \rvert^{\mathsf T} \lvert b \rvert) \, \lvert v \rvert $$
Sağ tarafın 2-normu, Cauchy-Schwarz eşitsizliği ve $\beta \lVert v \rVert_2^{2} = 2$ ile en çok $\tilde{\gamma}_m \beta \lVert v \rVert_2^{2} \lVert b \rVert_2 = 2 \tilde{\gamma}_m \lVert b \rVert_2$ olur. Son $b_i - (\cdot)_i$ çıkarması her elemana en çok $u$ bağıl hata ekler. Bu yüzden hataya en çok $u (\lVert P b \rVert_2 + 2 \tilde{\gamma}_m \lVert b \rVert_2)$ ekler ve $\lVert P b \rVert_2 = \lVert b \rVert_2$ olur. $c$ artırıldıktan sonra toplam en çok $\tilde{\gamma}_m \lVert b \rVert_2$ olur.

$b = x$ için kesin vektör $P x$, $\alpha e_1$'dir. Program $\hat{\alpha} e_1$'i saklar ve @lem:qrl-house-computed ispatına göre $\lvert \hat{\alpha} - \alpha \rvert \le \gamma_{m + 2} \lvert \alpha \rvert = \gamma_{m + 2} \lVert x \rVert_2$ olur. Böylece $f = (\hat{\alpha} - \alpha) e_1$ sınırı sağlar.
:::

## Bir yansıma dizisi

::: lemma lem:qrl-sequence (Bir yansıma dizisi)
$P_1, \dots, P_r$, $m$ mertebesinde kesin yansımalar olsun; $b_0 = b$ ve $\lVert f_k \rVert_2 \le \tilde{\gamma}_m \lVert \hat{b}_{k - 1} \rVert_2$ olmak üzere $\hat{b}_k = P_k \hat{b}_{k - 1} + f_k$ olsun. O zaman
$$ \hat{b}_r = P_r \cdots P_1 (b + \Delta b) , \qquad \lVert \Delta b \rVert_2 \le \bigl( (1 + \tilde{\gamma}_m)^{r} - 1 \bigr) \lVert b \rVert_2 \le \tilde{\gamma}_{rm} \lVert b \rVert_2 . $$ {#eq:qrl-sequence}
:::

::: proof
$P_k$ ortogonal olduğundan $\lVert \hat{b}_k \rVert_2 \le (1 + \tilde{\gamma}_m) \lVert \hat{b}_{k - 1} \rVert_2$ olur. Dolayısıyla $\lVert \hat{b}_{k - 1} \rVert_2 \le (1 + \tilde{\gamma}_m)^{k - 1} \lVert b \rVert_2$ olur. İndirgeme bağıntısı açılınca şu eşitlik elde edilir:
$$ \hat{b}_r = P_r \cdots P_1 b + \sum_{k = 1}^{r} P_r \cdots P_{k + 1} f_k = P_r \cdots P_1 \Bigl( b + \sum_{k = 1}^{r} P_1 \cdots P_k f_k \Bigr) , $$
Burada her $P_i$'nin kendi tersi olmasını kullandık. Toplam $\Delta b$'dir. Normu en çok $\sum_{k} \tilde{\gamma}_m (1 + \tilde{\gamma}_m)^{k - 1} \lVert b \rVert_2 = ((1 + \tilde{\gamma}_m)^{r} - 1) \lVert b \rVert_2$ olur. Ayrıca $\tilde{\gamma}$ için çarpım kuralı $r - 1$ kez uygulanınca $(1 + \tilde{\gamma}_m)^{r} \le 1 + \tilde{\gamma}_{rm}$ olur.
:::

::: lean lem:qrl-sequence
:::

@eq:qrl-sequence içindeki ortogonal çarpan $b$'ye bağlı değildir. Teoremdeki sınırı sütun bazında yapan budur.

## Teorem

::: theorem thm:qrl-householder-stable (Householder QR geriye doğru kararlıdır) {lean="none: the rounding model is an assumption about the hardware, as in A2"}
$m \ge n$ olmak üzere $A \in \mathbb{R}^{m \times n}$ olsun ve $\hat{R}$, @alg:qrl-householder-qr algoritmasının @eq:bks-model altında hesapladığı üst üçgen çarpan olsun. Öyle bir ortogonal $Q \in \mathbb{R}^{m \times m}$ matrisi vardır ki
$$ A + \Delta A = Q \begin{bmatrix} \hat{R} \\ 0 \end{bmatrix} , \qquad \lVert \Delta a_j \rVert_2 \le \tilde{\gamma}_{mn} \lVert a_j \rVert_2 \quad (j = 1, \dots, n) . $$ {#eq:qrl-householder-stable}
Programın saklanan yansımalardan oluşturduğu her $\hat{q}_j$ sütunu $\lVert \hat{q}_j - Q e_j \rVert_2 \le \tilde{\gamma}_{mn}$ sağlar. Dolayısıyla ilk $n$ sütundan oluşan $m \times n$ boyutlu $\hat{Q}$ matrisi, $Q$'nun ilk $n$ sütunundan Frobenius normunda en çok $\sqrt{n} \, \tilde{\gamma}_{mn}$ kadar farklıdır.
:::

::: proof
Algoritmanın $k$. adımı, hesaplanan $\hat{A}^{(k)}$ matrisinin $k$. sütunundan $\hat{v}_k$ ve $\hat{\beta}_k$ değerlerini hesaplar. $P_k$, hesaplanan o sütun için $m$ mertebesinde kesin yansıma olsun: ilk $k - 1$ koordinatta birim matris, $\hat{A}^{(k)}(k \colon m, k)$ vektörünün kesin $v$ ve $\beta$ değerleri için de $I - \beta v v^{\mathsf T}$. $P_1, \dots, P_n$ matrisleri yuvarlama hatalarına bağlıdır ama sabit ve kesindir. $Q = P_1 P_2 \cdots P_n$ olsun.

$A$'nın $j$. sütunu $1, \dots, n$ adımlarından geçer. $k$. adımda hesaplanan yansıma onu $k$'dan $m$'ye kadar olan satırlarda değiştirir. @lem:qrl-apply-reflection gereğince yeni sütun, eski sütunun $P_k$ ile çarpımı artı normu eski sütun normunun $\tilde{\gamma}_m$ katını aşmayan bir $f_k$ vektörüdür. $k = j$ için programın belirlediği elemanlar olan $\hat{\alpha}$ ve sıfırlar, o lemmanın ikinci kısmıyla karşılanır. $k > j$ için sütun değişmez ve $f_k = 0$ olur, çünkü $P_k$, $j$. satırın altındaki sıfır elemanları değiştirmez. Böylece @lem:qrl-sequence, $r = n$ ile uygulanır ve son matrisin $j$. sütunu, $\lVert \Delta a_j \rVert_2 \le \tilde{\gamma}_{nm} \lVert a_j \rVert_2$ olmak üzere $\hat{r}_j = Q^{\mathsf T} (a_j + \Delta a_j)$ olur. $Q$ ile çarpmak @eq:qrl-householder-stable sonucunu verir.

Program $\hat{Q}$'yu, saklanan yansımaları $n, \dots, 1$ sırasıyla birim matrisin $e_j$ sütunlarına uygulayarak oluşturur. Sıra ters çevrilerek aynı akıl yürütme, $\lVert \Delta e_j \rVert_2 \le \tilde{\gamma}_{mn}$ olmak üzere $\hat{q}_j = P_1 \cdots P_n (e_j + \Delta e_j) = Q (e_j + \Delta e_j)$ sonucunu verir. Frobenius normundaki sınır, $n$ sütun üzerinde karelerin toplanmasıyla çıkar.
:::

Böylece $\hat{Q}$, $A$'nın koşullanması ne olursa olsun çalışma duyarlığında ortogonaldir ve $\hat{Q} \hat{R}$, $A$'dan $\sqrt{n} \, \tilde{\gamma}_{mn} \lVert A \rVert_F$ mertebesinde bir terimle farklıdır. İki ifade de $\hat{R}$'nin kesin $R$'ye yakın olduğunu söylemez. Bu hata $A$'nın koşullanmasına bağlıdır (@thm:bks-forward-from-backward).

$\tilde{\gamma}_{mn}$ sınırı en kötü durumdur. $30 \times 10$ ile $75 \times 28$ arasındaki 10 rastgele Gauss matrisinde `TestHouseholderQR` testi en çok şu değerleri bulur:
$$ \frac{\lVert I - \hat{Q}^{\mathsf T} \hat{Q} \rVert_2}{n u} = 0.68 , \qquad \frac{\lVert A - \hat{Q} \hat{R} \rVert_F}{n u \lVert A \rVert_F} = 0.28 , $$
Burada $\hat{Q}$ ilk $n$ sütunu içerir. Sınırdaki $c m n$ sabitleri çok daha büyüktür, çünkü rastgele işaretli yuvarlama hataları kısmen birbirini götürür (@prop:bks-probabilistic).

## Givens QR

Üç lemma dönmeler için de geçerlidir (@exr:qrl-rotation-error). Bu yüzden Givens QR de geriye doğru kararlıdır. Sabit, bir sütuna dokunan dönme sayısıyla büyür [@higham2002, Bölüm 19].

::: check chk:qrl-stability
1. @lem:qrl-apply-reflection neden $\hat{y}$'yi, $\hat{v}$ ve $\hat{\beta}$'dan oluşturulan $\hat{P}$ matrisiyle değil, $x$ için kesin $P$ ile karşılaştırır?
2. @thm:qrl-householder-stable ispatında $Q$ neden her $j$ sütunu için aynıdır?
3. @thm:qrl-householder-stable, $\lVert \hat{R} - R \rVert$ değerinin küçük olduğunu söyler mi?
:::
