---
title: Hessenberg matrisi üzerinde QR adımı
source: content/C3-numerical-linear-algebra/07-qr-algorithm/03-qra-step.md
source_hash: "275a188b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A2, üst Hessenberg bir $H$ matrisi üzerinde düzlem dönmeleriyle bir QR adımı yaptı (@thm:nla-qr-step). $k$ ve $k + 1$ koordinatlarındaki $G_k$ [[givens-rotation|dönmesiyle]] adım şöyledir:
$$ R = G_{n - 1}^{\mathsf T} \cdots G_1^{\mathsf T} (H - s I) , \qquad Q = G_1 \cdots G_{n - 1} , \qquad H' = R Q + s I = Q^{\mathsf T} H Q . $$ {#eq:qra-step}
$G_k^{\mathsf T}$ dönmesi, mevcut matrisin $(k + 1, k)$ elemanını $(k, k)$ elemanına göre sıfırlar. Bu kısım maliyeti sayar ve adımın $H - sI$ matrisini oluşturmadan yürümesini sağlayan teoremi ispatlar.

## Maliyet

::: proposition prop:qra-step-cost (QR adımının maliyeti) {lean="none: a count of flops, and the book has no model of the cost of an algorithm in Lean"}
$H$, mertebesi $n$ olan bir üst Hessenberg matrisi olsun. @eq:qra-step adımı $6 n^{2} + O(n)$ flop tutar. $n$ satırlı bir $Z$ matrisini $Z \leftarrow Z Q$ biçiminde güncellemek $6 n^{2}$ flop daha tutar. $H'$ matrisi üst Hessenberg'dir. $H$ simetrik üç köşegenli ise $H'$ de öyledir ve adım $O(n)$ flop tutar.
:::

::: proof
Bir dönme, her eleman çifti için 6 flop ile iki satırı ya da iki sütunu değiştirir. $G_k^{\mathsf T}$ dönmesi $k$ ve $k + 1$ numaralı satırlara etki eder. Bu satırlar $k$ numaralı sütundan önce sıfırdır, bu yüzden dönme $6 (n - k + 1)$ flop tutar. Sonra $G_k$, mevcut çarpımın $k$ ve $k + 1$ numaralı sütunlarına etki eder. Orada yalnızca $1, \dots, k + 1$ numaralı satırlar sıfırdan farklıdır, bu yüzden dönme $6 (k + 1)$ flop tutar. $k$ üzerinden toplam $3 n^{2} + 3 n^{2} + O(n)$ eder.

$R G_1 \cdots G_k$ çarpımı, $R$'nin üçgen desenine ek olarak $j \le k$ için $(j + 1, j)$ elemanlarına sahiptir. $G_k$ dönmesi $k$ ve $k + 1$ numaralı sütunları birleştirir ve oluşturabileceği tek yeni sıfırdan farklı eleman $(k + 1, k)$ konumundadır. Yani $H'$ Hessenberg'dir. $H$ simetrikse $H' = Q^{\mathsf T} H Q$ de simetriktir ve simetrik bir Hessenberg matrisi üç köşegenlidir. O zaman her dönme sınırlı sayıda elemana dokunur, bu yüzden adım $O(n)$ tutar.
:::

Bir adım, indirgeme için gereken $10 n^{3} / 3$ flopa karşılık yaklaşık $n^{2}$ çarpı küçük bir sabit tutar. Her özdeğer için birkaç adım yapıldığında, adımların toplam maliyeti $n^{3}$ mertebesindedir. @fig:qra-step-givens içindeki resim, $n = 6$ için dönmeleri gösterir.

::: figure fig:qra-step-givens {fig=c3-qra-step-givens width=1.0}
$6 \times 6$ boyutlu bir Hessenberg matrisi üzerinde bir QR adımı. Soldan uygulanan $G_1^{\mathsf T}, \dots, G_5^{\mathsf T}$ dönmeleri $H$ matrisini üçgen $R$ matrisine çevirir. Sağdan uygulanan $G_1, G_2, \dots$ dönmeleri her biri bir alt köşegen elemanını geri getirir ve $H'$ yeniden Hessenberg olur. Renkli hücreler, son dönmenin değiştirdiği satırları ya da sütunları işaretler.
:::

## İndirgenmemiş Hessenberg matrisleri

::: definition def:qra-unreduced (İndirgenmemiş Hessenberg matrisi)
$j = 1, \dots, n - 1$ için $h_{j + 1, j} \ne 0$ ise $H$ üst Hessenberg matrisine **indirgenmemiş Hessenberg matrisi** (unreduced Hessenberg matrix) denir.
:::

::: lean def:qra-unreduced
:::

Önem taşıyan durum indirgenmemiş Hessenberg matrisidir. $h_{k + 1, k} = 0$ ise $H$ blok üst üçgendir ve özdeğerleri iki köşegen bloğun özdeğerleridir. Problem ikiye ayrılır ve blokları ayrı ayrı ele alırız.

İndirgenmemiş bir $H$ matrisinin, iki bağımsız özvektörü olan bir özdeğeri yoktur. Gerçekten de $H - \lambda I$ matrisinin ilk $n - 1$ sütunu, bir üçgenin altındaki köşegende $h_{21}, \dots, h_{n, n - 1}$ sıfırdan farklı elemanlarına sahiptir, dolayısıyla bağımsızdır. Buna göre $H - \lambda I$ matrisinin rankı en az $n - 1$'dir.

Kesin bir kaydırma matrisi tek adımda böler. $H$ indirgenmemiş ve $\lambda$ bir özdeğer olsun. @eq:qra-step içinde $s = \lambda$ alınırsa, $G_k^{\mathsf T}$ dönmesi $r_{kk}$ değerini, ikinci elemanı $h_{k + 1, k}$ olan bir vektörün uzunluğu yapar. Bu yüzden $k < n$ için $r_{kk} \ne 0$'dır ve $R$ tekil olduğundan $r_{nn} = 0$'dır. $R Q$ matrisinin son satırı sıfırdır ve $H'$ matrisinin son satırı $\lambda e_n^{\mathsf T}$'dir. İyi bir kaydırma bir özdeğere yakındır ve matrisi neredeyse böler.

## Kapalı Q teoremi

::: theorem thm:qra-implicit-q (Kapalı Q teoremi) {lean="none: the proof builds the columns of Q one at a time from a Krylov sequence, and Mathlib has no Krylov matrices and no uniqueness of the QR factorization"}
$Q$ ve $V$ ortogonal olsun. $H = Q^{\mathsf T} A Q$ ve $G = V^{\mathsf T} A V$ üst Hessenberg olsun. $H$ indirgenmemiş olsun ve $Q e_1 = V e_1$ olsun. O zaman elemanları $\pm 1$ olan bir köşegen $D$ için $V = Q D$ ve $G = D H D$ olur. Özel olarak her $j$ için $\lvert g_{j + 1, j} \rvert = \lvert h_{j + 1, j} \rvert$ olur.
:::

::: proof
$q_1 = Q e_1$ olsun ve $K = [q_1, A q_1, \dots, A^{n - 1} q_1]$ Krylov matrisi olsun. $A Q = Q H$ eşitliğinden $A^{j} q_1 = Q H^{j} e_1$ buluruz, dolayısıyla $K_H = [e_1, H e_1, \dots, H^{n - 1} e_1]$ için $K = Q K_H$ olur. $H$ Hessenberg olduğundan $H^{j} e_1$ vektörü $j + 1$ numaralı satırın altında sıfırdır. $j + 1$ numaralı elemanı $h_{21} h_{32} \cdots h_{j + 1, j}$ değeridir. Yani $K_H$ üst üçgendir ve $H$ indirgenmemiş olduğundan tersinirdir.

Aynı biçimde, $V e_1 = q_1$ olduğundan üst üçgen bir $K_G$ için $K = V K_G$ olur. $K$ tersinir olduğundan $K_G$ de tersinirdir. Şimdi $K = Q K_H = V K_G$, tek bir tersinir matrisin iki QR ayrışımıdır. Ayrışım işaretler farkıyla tektir, dolayısıyla $D$ köşegen ve $D^{2} = I$ olmak üzere $V = Q D$ olur. O zaman $G = V^{\mathsf T} A V = D Q^{\mathsf T} A Q D = D H D$ ve $g_{ij} = d_i d_j h_{ij}$ bulunur.
:::

Adımın tamamını $Q$'nun ilk sütununun belirlediğini söyleyen sonuca **kapalı Q teoremi** (implicit Q theorem) denir. $H$ matrisini Hessenberg biçimine döndüren ve ilk sütunu $Q e_1$ olan her ortogonal benzerlik, işaretler farkıyla $H'$ matrisini verir.

@eq:qra-step adımında $Q e_1 = G_1 e_1$ olur, çünkü $G_2, \dots, G_{n - 1}$ dönmeleri ilk koordinata dokunmaz. $G_1$ dönmesini, $H - s I$ matrisinin ilk sütunu olan $(h_{11} - s, h_{21}, 0, \dots, 0)^{\mathsf T}$ belirler. Kapalı adım şöyle ilerler.

1. $h_{11} - s$ ve $h_{21}$ değerlerinden $G_1$ dönmesini bulun ve $G_1^{\mathsf T} H G_1$ çarpımını oluşturun. Sağdaki dönme, $(3, 1)$ konumuna sıfırdan farklı bir eleman, yani tümsek koyar.
2. $k = 2, \dots, n - 1$ için, $(k + 1, k - 1)$ konumundaki tümseği $(k, k - 1)$ elemanına göre sıfırlayan $G_k$ dönmesini bulun ve $G_k^{\mathsf T} (\cdot) G_k$ çarpımını oluşturun. Tümsek $(k + 2, k)$ konumuna kayar.
3. $G_{n - 1}$ dönmesinden sonra tümsek matrisin ucundan düşer ve matris Hessenberg olur.

Kaydırma yalnızca $G_1$ içinden girer. $H - s I$ matrisi hiç oluşturulmaz, bu yüzden büyük bir kaydırma $H$ matrisinin küçük elemanlarındaki doğruluktan ödün verdirmez. $H'$ indirgenmemiş olduğu sürece, kapalı Q teoremi $H'$ matrisini işaretler farkıyla verir. İndirgenmemiş değilse matris bölünmüştür; istediğimiz de budur. @sec:qra-francis kısmında aynı fikir iki kaydırmayla kullanılır.

::: check chk:qra-step
1. Mertebesi 1000 olan bir Hessenberg matrisi üzerinde bir QR adımı, $Z$ güncellenerek ve güncellenmeden kaç flop tutar?
2. Satırları $(1, 2)$ ve $(0, 3)$ olan matrisin indirgenmiş olduğunu gösterin ve özdeğerlerini okuyun.
3. $4 \times 4$ boyutlu bir matris üzerindeki kapalı adımda, tümsek $G_1$ ve $G_2$ dönmelerinden sonra nerededir?
:::
