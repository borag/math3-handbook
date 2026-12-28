---
title: Pertürbasyon altında tekil değer ayrışımı
source: content/C3-numerical-linear-algebra/05-singular-value-decomposition/02-svdc-perturbation.md
source_hash: "cd4a3c84"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$A$, $m \ge n$ olan gerçek bir $m \times n$ matris olsun. Tekil değerleri $\sigma_1 \ge \dots \ge \sigma_n \ge 0$ olsun. Hangi matrisin söz konusu olduğu önemliyse $\sigma_i(A)$ yazarız. Tekil değer ayrışımı vardır (@thm:svd); $A v_i = \sigma_i u_i$ ve $A^{\mathsf T} u_i = \sigma_i v_i$ olur. Normlar $\lVert A \rVert_2 = \sigma_1$ ve $\lVert A \rVert_F^{2} = \sum \sigma_i^{2}$ ile verilir (@thm:norm-sigma). Kesik toplam $A_k$, $k$ ranklı en iyi yaklaşımdır (@thm:eckart-young). Weyl eşitsizliği @lem:weyl-singular, $\sigma_{i + j - 1}(X + Y)$ değerini $\sigma_i(X) + \sigma_j(Y)$ ile sınırlar.

## Özdeğerleri tekil değerler olan simetrik bir matris

::: proposition prop:svdc-jordan-wielandt (Jordan-Wielandt matrisi)
$m + n$ mertebeli
$$ J(A) = \begin{pmatrix} 0 & A \\ A^{\mathsf T} & 0 \end{pmatrix} $$ {#eq:svdc-jw}
simetrik matrisinin özdeğerleri $\pm \sigma_1, \dots, \pm \sigma_n$ ile $m - n$ tane sıfırdır. $\pm \sigma_i$ için özvektörler $(u_i, \pm v_i)/\sqrt{2}$ vektörleridir. Sıfırlar için özvektörler, $j > n$ olmak üzere $(u_j, 0)$ vektörleridir. Burada $u_j$, tam tekil değer ayrışımından gelir.
:::

::: lean prop:svdc-jordan-wielandt
:::

İspat, çarpımları açarak yapılır (@exr:svdc-jordan-wielandt). Önerme, tekil değerlerle ilgili soruları simetrik matrislerin özdeğerleriyle ilgili sorulara çevirir. A2 ve C1 bu sorulara cevap verir.

## Tekil değerler iyi koşulludur

::: theorem thm:svdc-perturbation (Tekil değerlerin pertürbasyonu) {lean="none: Mathlib has no singular values of a rectangular matrix in decreasing order, and the proof uses the minimax characterization, which Mathlib does not have"}
$A$ ve $E$ gerçek $m \times n$ matrisler olsun. Her $i = 1, \dots, \min(m, n)$ için
$$ \lvert \sigma_i(A + E) - \sigma_i(A) \rvert \le \lVert E \rVert_2 . $$ {#eq:svdc-weyl}
:::

::: proof
$m \ge n$ olsun; değilse devriğini alın. @eq:svdc-jw içindeki $J$ dönüşümü doğrusaldır, bu yüzden $J(A + E) = J(A) + J(E)$ olur. @prop:svdc-jordan-wielandt gereğince $J(A)$ matrisinin özdeğerleri azalan sırada $\sigma_1(A) \ge \dots \ge \sigma_n(A) \ge 0$ ile başlar ve geri kalanların hepsi en çok 0'dır. Bu yüzden $J(A)$ matrisinin $i$-inci en büyük özdeğeri, $i \le n$ için $\sigma_i(A)$ olur. Aynısı $A + E$ için de geçerlidir. Ayrıca $\lVert J(E) \rVert_2 = \sigma_1(E) = \lVert E \rVert_2$ olur, çünkü $J(E)$ matrisinin özdeğerleri $\pm \sigma_i(E)$ ve sıfırlardır. Simetrik $J(A)$ ve $J(E)$ matrisleri için Weyl teoremi (@cor:man-weyl) istenen sonucu verir.
:::

Sınır mutlaktır: her tekil değerin aynı miktarda kaymasına izin verir. Büyük tekil değerler yüksek bağıl doğrulukla belirlenir. $\lVert E \rVert_2$ değerinin altındaki bir tekil değer ise sıfır olabilir. Geriye doğru kararlı bir tekil değer ayrışımı algoritması, $\lVert E \rVert_2$ değeri $u \lVert A \rVert_2$ değerinin ılımlı bir katı olan bir $A + E$ matrisinin kesin tekil değer ayrışımını hesaplar. Bu yüzden her $\sigma_i$ değerini yaklaşık $u \sigma_1$ hatayla bulur. @fig:svdc-opening içindeki değerlerin düzleştiği düzey budur.

@fig:svdc-perturbation içindeki resim tipik bir durumu gösterir: sınır rahatlıkla sağlanır.

::: figure fig:svdc-perturbation {fig=c3-svdc-perturbation width=0.9}
$\sigma(A) = (4, 3.2, 3, 1.5, 0.8, 0.3)$ olan $8 \times 6$ boyutlu $A$ matrisinin tekil değerleri (siyah noktalar) ve normu $\lVert E \rVert_2 = 0.25$ olan rastgele bir $E$ ile $A + E$ matrisinin tekil değerleri (renkli noktalar). Her $\sigma_i(A + E)$, @thm:svdc-perturbation içindeki $\sigma_i(A) \pm 0.25$ aralığında (gri) yer alır. En büyük değişim 0.095'tir.
:::

Birçok amaç için bütün değişimleri birlikte sınırlayan bir sınır daha iyidir. Bütün ortogonal $Q$ ve $Z$ için $\lVert Q A Z \rVert = \lVert A \rVert$ koşulunu sağlayan bir norma [[unitarily-invariant-norm|üniter değişmez]] dendiğini hatırlayın.

::: theorem thm:svdc-mirsky (Mirsky) {lean="none: the statement is for every unitarily invariant norm and rests on symmetric gauge functions, and Mathlib has neither these nor ordered singular values"}
$p = \min(m, n)$ olmak üzere, köşegeninde $\sigma_1(A), \dots, \sigma_p(A)$ bulunan $m \times n$ matris $\Sigma(A)$ olsun. Her üniter değişmez norm için $\lVert \Sigma(A + E) - \Sigma(A) \rVert \le \lVert E \rVert$ olur. Frobenius normunda şu eşitsizlik geçerlidir:
$$ \sum_{i = 1}^{p} \bigl( \sigma_i(A + E) - \sigma_i(A) \bigr)^{2} \le \lVert E \rVert_F^{2} . $$ {#eq:svdc-mirsky}
:::

Mirsky bunu 1960'ta ispatladı [@mirsky1960]. Bölüm 6, Frobenius durumunu simetrik matrisler için Hoffman-Wielandt teoreminden türetir ve teoremi @eq:svdc-jw matrisine uygular. @fig:svdc-perturbation içindeki resimde @eq:svdc-mirsky eşitsizliğinin sol tarafı $0.16^{2}$ değerinin altındadır, oysa $\lVert E \rVert_F \approx 0.40$ olur.

## Tekil vektörler boşluğa bağlıdır

@fig:svdc-perturbation içindeki resimde $\sigma_2 = 3.2$ ve $\sigma_3 = 3$ değerleri yalnızca 0.2 arayla durur. Bu, $\lVert E \rVert_2$ değerinden küçüktür. $A + E$ matrisinin $v_2$ ve $v_3$ vektörleri, $A$ matrisinin vektörleriyle 16 ile 18 derece arasında açı yapar. Diğer $v_i$ vektörleri ise 6 dereceden az döner. Pertürbasyonun koruduğu şey, $v_2$ ve $v_3$ vektörlerinin düzlemidir: $v_1, v_2, v_3$ vektörlerinin germesi yalnızca 2.5 derece döner.

Wedin teoremi [@wedin1972] bunu kesin hâle getirir. $V_k$ ve $\tilde V_k$, $A$ ve $A + E$ matrislerinin ilk $k$ sağ tekil vektörünü, $U_k$ ve $\tilde U_k$ ise sol olanları içersin. $\delta = \sigma_k(A + E) - \sigma_{k + 1}(A) > 0$ ise $V_k$ ile $\tilde V_k$ ve $U_k$ ile $\tilde U_k$ germeleri arasındaki açıların sinüsleri en çok $\lVert E \rVert_2 / \delta$ olur. Resimdeki $k = 3$ için sınır $0.25 / (\sigma_3(A + E) - 1.5) = 0.25 / 1.496 < 0.17$ olur. Tek bir $v_i$, $\sigma_i$ çevresindeki boşluğun izin verdiği ölçüde iyi belirlenir. Birbirine yakın değerlerden oluşan bir küme ise yalnızca kendi alt uzayını belirler.

::: check chk:svdc-perturbation
1. Bir matrisin $\sigma_n = 10^{-10}$ değeri var ve geriye doğru kararlı bir program onun tekil değer ayrışımını $\lVert E \rVert_2 \le 10^{-15}$ ile hesaplıyor. Hesaplanan $\sigma_n$ değerinin en az kaç doğru basamağı vardır?
2. $A = \begin{pmatrix} 3 & 0 \\ 4 & 5 \end{pmatrix}$ için $J(A)$ matrisinin özdeğerleri nelerdir?
3. $\sigma_2$ neredeyse kıpırdamazken $v_2$ neden büyük bir açıyla dönebilir?
:::
