---
title: "Üreteçler ve bağıntılar"
source: content/A9-lie-algebras/10-enveloping-pbw/07-pbw-relations.md
source_hash: "1b088571"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sunumlar

Bir grubun sunumu, serbest bir grubun bir bölüm grubudur (@def:pres-presentation). Serbest Lie cebirleriyle aynısını yapabiliriz.

::: definition def:pbw-relations (Üreteçler ve bağıntılarla verilen Lie cebiri)
$X$ bir küme ve $R$, $\mathcal{L}(X)$'in bir alt kümesi olsun. Üreteçleri $X$ ve bağıntıları $R$ olan Lie cebiri şudur:
$$ \langle X \mid R \rangle = \mathcal{L}(X)/I , $$
burada $I$, $\mathcal{L}(X)$'in $R$'yi içeren en küçük idealidir. Bir bağıntıyı bir denklem olarak da yazarız: $u = v$, $u - v$ elemanının yerine geçer.
:::

::: lean def:pbw-relations
:::

@prop:pbw-free-universal gereğince bir $\langle X \mid R \rangle \to M$ homomorfizması, $g(x)$ elemanları $M$'de bağıntıları sağlayan bir $g \colon X \to M$ dönüşümüyle aynı şeydir. Her Lie cebirinin bir sunumu vardır: üreteç olarak bir $(x_i)$ tabanını, bağıntı olarak da bütün $[x_i, x_j] = \sum_l c_{ij}^l x_l$ denklemlerini alın. $\mathfrak{sl}_2$ için bu şunu söyler.

::: proposition prop:pbw-sl2-presentation ($\mathfrak{sl}_2$'nin bir sunumu) {lean="none: an isomorphism from a presented Lie algebra onto sl2; Mathlib does not have it"}
Her $k$ cismi üzerinde
$$ P = \langle e, h, f \mid [h, e] = 2e, \ [h, f] = -2f, \ [e, f] = h \rangle $$
Lie cebiri $\mathfrak{sl}_2(k)$'ye izomorftur.
:::

::: proof
$e$, $h$, $f$ matrisleri bağıntıları sağlar (@eq:lalg-sl2-table). Demek ki bir $\pi \colon P \to \mathfrak{sl}_2(k)$ homomorfizması vardır ve örtendir. $W \subseteq P$, $e$, $h$, $f$'nin sınıflarının gerdiği uzay olsun. Bağıntılar gereğince üç sınıfın herhangi ikisinin parantezi $W$'dedir. Demek ki $W$, üreteçleri içeren bir alt cebirdir ve $W = P$'dir. Demek ki $\dim P \le 3$'tür ve $\pi$ birebirdir.
:::

Bilinen bir cebir üzerine bir homomorfizma, sunumla verilen bir cebiri alttan sınırlar; bağıntılarla hesap yapmak ise onu üstten sınırlar.

::: example ex:pbw-heisenberg (Heisenberg cebiri)
$P = \langle p, q \mid [p, [p, q]] = 0, \ [q, [p, q]] = 0 \rangle$ ve $z = [p, q]$ olsun. O zaman $z$ her iki üreteçle değişmelidir. Jacobi özdeşliği gereğince $z$ ile değişmeli olan elemanlar bir alt cebir oluşturur, dolayısıyla $z$ merkezîdir. Demek ki $P$'yi $p$, $q$, $z$ gerer. Heisenberg cebiri (@def:lalg-heisenberg) bağıntıları sağlar ve boyutu $3$'tür. Demek ki $P$, Heisenberg cebiridir. $[p, [p, q]]$ ve $[q, [p, q]]$ bağıntı sözcükleri $\mathcal{L}_3(X)$'i gerer, dolayısıyla onu ve bütün daha yüksek parçaları kaldırırlar: $\dim P = 2 + 1$'dir.
:::

## Bir sunumun zarf cebiri

Sonraki ifade, sunumla verilen bir Lie cebiri hakkındaki bir soruyu birleşmeli bir cebir hakkındaki bir soruya dönüştürür. @thm:pbw-free-envelope teoremindeki $\mathcal{L}(X) \subseteq k\langle X \rangle$ içermesini kullanır.

::: proposition prop:pbw-relations-envelope (Bir sunumun zarf cebiri) {lean="none: needs the enveloping algebra of a quotient Lie algebra, which Mathlib does not describe"}
$(R)$, $k\langle X \rangle$'in $R$ ile üretilen iki yanlı ideali olsun. O zaman $U(\langle X \mid R \rangle) \cong k\langle X \rangle/(R)$'dir.
:::

::: proof
$P = \langle X \mid R \rangle$ ve $Q = k\langle X \rangle/(R)$ olsun. $X$'in $Q$ Lie cebirindeki görüntüleri bağıntıları sağlar. Demek ki bir $P \to Q$ Lie cebiri homomorfizması vardır ve $U(P) \to Q$'ya genişler. Öteki yönde, $x \mapsto \iota(x)$ olan $k\langle X \rangle \to U(P)$ homomorfizması $R$'nin her elemanını $0$'a gönderir, dolayısıyla $Q \to U(P)$'yi verir. Her iki bileşke üreteçleri sabit bırakır, dolayısıyla birim dönüşümdürler.
:::

$\mathfrak{sl}_2$ için, $he - eh = 2e$, $hf - fh = -2f$ ve $ef - fe = h$ bağıntılarıyla $U(\mathfrak{sl}_2) = k\langle e, h, f \rangle$ elde ederiz. Bunlar @eq:pbw-sl2-rules kurallarıdır. Heisenberg cebiri için, $pq - qp$'nin $p$ ve $q$ ile değişmeli olduğu, iki üreteci $p$, $q$ olan cebiri elde ederiz. Karakteristik $0$'da $pq - qp = 1$'i de istersek Weyl cebirini elde ederiz (@exr:pbw-weyl-quotient).

$\mathbb{C}$ üzerindeki her yarı basit Lie cebirinin bu türden kısa bir sunumu vardır. Bölüm 9, yalnızca Cartan matrisinin elemanlarını kullanan Serre bağıntılarını yazar. Onlar hakkında neyin ispatlandığını da söyler.

::: check chk:pbw-relations
1. $\langle x, y \mid [x, y] = y \rangle$ hangi Lie cebiridir? Boyutunu verin.
2. $\langle x, y \mid [x, y] = x, \ [x, y] = y \rangle$'nin $0$ olduğunu gösterin.
3. $U(\langle x, y \mid [x, y] = 0 \rangle)$ hangi cebirdir?
:::
