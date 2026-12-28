---
title: Koşul sayısını kestirmek
source: content/C3-numerical-linear-algebra/03-lu-cholesky/06-luc-estimate.md
source_hash: "6823a752"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:dls-wilkinson ile verilen sınır, $\hat{x}$ için bir hata sınırına ancak koşul sayısı üzerinden dönüşür: $\kappa_1(A) = \lVert A \rVert_1 \lVert A^{-1} \rVert_1$. $\lVert A \rVert_1$ normu, $\lvert A \rvert$ matrisinin en büyük sütun toplamıdır (@sec:cond-matrix-norms) ve $n^{2}$ işlem tutar. Tersin normu daha zordur. $A^{-1}$'i ayrışım çarpanlarından hesaplamak yaklaşık $\frac{4}{3} n^{3}$ flop tutar. Bu, ayrışımın iki katıdır ve yalnızca büyüklük mertebesi önem taşıyan tek bir sayıyı öğrenmek için harcanır.

::: definition def:luc-condition-estimator (Koşul kestiricisi) {lean="none: an informal definition, since within a modest factor in practice is not a mathematical condition"}
Bir **koşul kestiricisi** (condition estimator), $A$'nın bir ayrışımından ve $O(n^{2})$ ek işlemden, $\gamma \le \lVert A^{-1} \rVert$ olan ve uygulamada $\lVert A^{-1} \rVert$'e makul bir çarpan içinde yakın kalan bir $\gamma$ sayısı hesaplayan algoritmadır. O zaman $\kappa(A)$ için kestirim $\lVert A \rVert \gamma$ olur.
:::

Kullanılan kestiriciler bir alt sınır verir. Çoğu zaman kesin çıkan bir alt sınır yeterince iyidir: büyük bir kestirim, matrisin kötü koşullu olduğunu kanıtlar.

## Hager yöntemi

W. Hager, 1-normun bu iş için uygun olduğunu buldu [@hager1984]. $B$, mertebesi $n$ olan bir matris olsun. Bizim kullanımımızda $B = A^{-1}$'dir. Şu fonksiyonu ele alın:
$$ f(x) = \lVert B x \rVert_1 \quad \text{şu yuvar üzerinde:} \quad \lVert x \rVert_1 \le 1 . $$
$f$ fonksiyonu dışbükeydir ve yuvardaki en büyük değeri $\lVert B \rVert_1$'dir. Yuvar, $\pm e_j$ biçimindeki $2n$ vektörün dışbükey örtüsüdür ve bir politop üzerindeki dışbükey fonksiyon en büyük değerini bir köşede alır. Burada $f(\pm e_j) = \lVert B e_j \rVert_1$, $j$. sütunun mutlak değerlerinin toplamıdır. Yani iş, bir politop üzerinde dışbükey bir fonksiyonu maksimize etmektir. Hager bunu gradyanıyla tırmanır. $y = B x$ olsun, $\xi$ da $y$'nin işaretlerinden oluşan vektör olsun; $y_i = 0$ iken $\xi_i = 1$ alınır. $z = B^{\mathsf T} \xi$ olsun. O zaman $\lVert \xi \rVert_\infty = 1$ olduğundan her $x'$ için
$$ f(x') \ge \xi^{\mathsf T} B x' = z^{\mathsf T} x' , \qquad f(x) = \xi^{\mathsf T} B x = z^{\mathsf T} x . $$ {#eq:luc-hager-linear}
$z^{\mathsf T} x'$ doğrusal fonksiyonu $f$'nin altında kalır ve ona $x$ noktasında dokunur. Bu fonksiyonun yuvardaki en büyük değeri $\lVert z \rVert_\infty$'dir ve bir $e_j$ ya da $-e_j$ köşesinde alınır.

Yöntem yalnızca $B$ ile ve $B^{\mathsf T}$ ile çarpımlara ihtiyaç duyar ve $\lVert B \rVert_1$ için bir $\gamma$ kestirimi verir.

::: algorithm alg:luc-hager (1-normun Hager kestirimi)
1. $x \leftarrow (1/n, \dots, 1/n)$
2. tekrarlayın:
3. | $y \leftarrow B x$, $\gamma \leftarrow \lVert y \rVert_1$, $\xi \leftarrow \operatorname{sign}(y)$, $z \leftarrow B^{\mathsf T} \xi$
4. | $\lVert z \rVert_\infty \le z^{\mathsf T} x$ ise durun ve $\gamma$ değerini döndürün
5. | $x \leftarrow e_j$; burada $\lvert z_j \rvert = \lVert z \rVert_\infty$
:::

$B = A^{-1}$ için $B x$ çarpımı, $A$'nın çarpanlarıyla bir çözümdür ve $B^{\mathsf T} \xi$ devrik çarpanlarla bir çözümdür. Bu yüzden her adım yaklaşık $4 n^{2}$ flop tutar. `lu` paketindeki `Hager` fonksiyonu en çok beş adımda durur.

::: theorem thm:luc-hager (Hager yöntemi) {lean="none: the statement is about the steps of an algorithm that the text gives in pseudocode, and Mathlib does not model it"}
Kesin aritmetikte @alg:luc-hager şu özelliklere sahiptir.

1. Her kestirim $\gamma \le \lVert B \rVert_1$ koşulunu sağlar.
2. Kestirim adımdan adıma kesinlikle artar ve yöntem en çok $n + 1$ adımda durur.
3. Yöntem $x$ noktasında durursa ve $B x$ vektörünün hiçbir elemanı 0 değilse, $x$ noktası $f$'nin yuvar üzerindeki yerel bir maksimumudur.
:::

::: proof
1. Algoritmanın her $x$ vektörü için $\lVert x \rVert_1 = 1$ olduğundan $\gamma = \lVert B x \rVert_1 \le \lVert B \rVert_1$ olur.
2. Yöntemin $x$ noktasında durmadığını ve $e_j$ noktasına geçtiğini varsayalım. Yani $\lvert z_j \rvert > z^{\mathsf T} x = f(x)$ olur. @eq:luc-hager-linear bağıntısını, işareti $z_j$'nin işareti olan $x' = \pm e_j$ için uygulayın: $f(e_j) = f(\pm e_j) \ge \lvert z_j \rvert > f(x)$. Yani $f$'nin değerleri kesinlikle artar. İlk adımdan sonra her $x$, $n$ tane $e_j$ vektöründen biridir ve hiçbir vektör geri dönemez, çünkü değerinin kendisini aşması gerekirdi. Bu yüzden ilk adımdan sonra en çok $n$ adım vardır.
3. $y = B x$ vektörünün hiçbir elemanı 0 değilse, $x$'e yakın her $x'$ için $B x'$ vektörünün işaretleri $y$'nin işaretleriyle aynıdır. O zaman $f(x') = \xi^{\mathsf T} B x' = z^{\mathsf T} x'$ olur. Durma testine göre, yuvardaki böyle her $x'$ için $z^{\mathsf T} x' \le \lVert z \rVert_\infty \lVert x' \rVert_1 \le z^{\mathsf T} x = f(x)$ olur.
:::

Yerel bir maksimum, global maksimum olmak zorunda değildir ve $B x$ sıfır eleman içerdiğinde 3. madde hiçbir şey söylemez. Bu yüzden kestirim fazla küçük çıkabilir. N. Higham yöntemi LAPACK için iyileştirdi. İşaret vektörü tekrar ettiğinde durur. Ayrıca sonucu, işareti dönüşümlü ve büyüklüğü artan elemanlara sahip bir $v$ vektörü için $\lVert B v \rVert_1 / \lVert v \rVert_1$ ile karşılaştırır. Bu, bilinen kötü durumlara karşı korur [@higham1988].

@fig:luc-hager, yöntemi $B = \begin{pmatrix} 1 & 2 \\ -3 & 1 \end{pmatrix}$ matrisi üzerinde gösterir; bu matris için $\lVert B \rVert_1 = 4$'tür. $x = (\frac12, \frac12)$ noktasından $y = (\frac32, -1)$, $\gamma = \frac52$, $\xi = (1, -1)$ ve $z = (4, 1)$ buluruz. $\lVert z \rVert_\infty = 4 > z^{\mathsf T} x = \frac52$ olduğundan yöntem $e_1$ noktasına geçer. Orada $y = (1, -3)$, $\gamma = 4$, $\xi = (1, -1)$ ve yine $z = (4, 1)$ olur. $z^{\mathsf T} e_1 = 4 = \lVert z \rVert_\infty$ olduğundan yöntem kesin normla durur.

::: figure fig:luc-hager {fig=c3-luc-hager width=0.8}
$B = \begin{pmatrix} 1 & 2 \\ -3 & 1 \end{pmatrix}$ üzerinde Hager yöntemi. 1-normun birim yuvarı, köşeleri $\pm e_1$ ve $\pm e_2$ olan karedir. Gri doğrular $f(x) = \lVert B x \rVert_1 = 1, 2, 3$ seviye doğrularıdır. Yöntem, $f = \frac52$ olan $(\frac12, \frac12)$ noktasında başlar ve $f = 4 = \lVert B \rVert_1$ olan $e_1$ köşesine (vurgulu) geçer. $\pm e_2$ köşelerinde $f = 3$'tür.
:::

## Kestirim ne kadar iyi?

`TestHager` testi, yöntemi Hilbert matrisi $H_n$'nin tersine $H_n$'nin çarpanlarından uygular ve sonucu rasyonel aritmetikle hesaplanan $\lVert H_n^{-1} \rVert_1$ ile karşılaştırır. $n \le 8$ için kestirim kesin normla altı basamağa kadar uyuşur. $n = 9$, 10, 11 ve 12 için oranlar 0.999997, 0.999897, 0.9975 ve 0.931'dir. Her çalıştırma iki adımda durur. Büyük $n$ için görülen kayıplar çarpanlardan gelir, çünkü $\kappa_1(H_{12}) \approx 4 \cdot 10^{16}$'dır. Küçük $n$ için görülen kesinlik, $H_n^{-1}$'in dama tahtası biçimindeki işaretlerinden gelir (@exr:luc-hager-sign).

Elemanları standart normal olan, mertebesi 20 olan 200 rastgele matris için $\lVert A^{-1} \rVert_1$ kestirimi 166 durumda kesindir. Kestirimin norma oranının ortalaması 0.970, en küçüğü 0.206'dır ve hiçbir kestirim normu aşmaz. 5 çarpanı içinde kalan bir kestirim, $\hat{x}$'in kaç basamağına güvenileceğine karar vermek için yeterince iyidir.

::: check chk:luc-estimate
1. @alg:luc-hager algoritmasını $B = \begin{pmatrix} 2 & 0 \\ 0 & 1 \end{pmatrix}$ üzerinde elle çalıştırın.
2. Yöntem neden 2-normu değil de 1-normu kullanır?
3. $\kappa_1(A) = 10^{12}$ kestirimi, çift duyarlıkla hesaplanan bir çözüm hakkında ne söyler?
:::
