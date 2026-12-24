---
title: Rastgele matrisler ve epsilon-ağlar
source: content/P8-high-dimensional-probability/06-random-matrices/index.md
source_hash: "f36a7cb1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1-4'ün eşitsizlikleri her seferinde bir rastgele sayıyı sınırlar. Bir matrisin normu ise bir küre üzerinde bir maksimumdur. Bu bölümde bu normu elemanları, satırları ya da ayrıtları rastgele olan matrisler için sınırlıyoruz. İlk araç, kürenin her noktasına yaklaşan sonlu bir nokta kümesidir.

@fig:rmn-opening, rastgele bir $m \times n$ matrisi $A$ için sabit yönleri bütün yönlerle karşılaştırıyor.

::: figure fig:rmn-opening {fig=p8-rmn-opening width=1.0 panels=2}
$1000 \times 250$ rastgele işaretten oluşan bir $A$ matrisi. (a) $250$ bağımsız rastgele birim vektör $x$ için $\lvert Ax \rvert$ uzunluklarının histogramı. (b) $250$ tekil değerin histogramı. Kesikli doğrular $\sqrt m - \sqrt n$ ve $\sqrt m + \sqrt n$ değerlerinde, her paneldeki kesiksiz doğru $\sqrt m$ değerindedir.
:::

Elemanları bağımsız, hafif kuyruklu ve $1$ varyanslı olan, $m \ge n$ koşulunu sağlayan büyük bir rastgele $m \times n$ matrisinin bütün tekil değerleri, $1$'e yakın bir olasılıkla, $\sqrt m - \sqrt n$ ile $\sqrt m + \sqrt n$ arasındaki aralığın içinde ya da yakınındadır. Demek ki uzun bir rastgele matris bütün uzunlukları neredeyse aynı çarpanla değiştirir. Ayrıca bir tablodaki gürültü bir sinyalin yanında küçüktür, öyle ki tablonun özvektörleri sinyali gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- örtme ve paketleme sayılarını hacimlerle ve sayarak sınırlamak;
- rastgele bir matrisin normunu bir ağ ile sınırlamak;
- satırları bağımsız, izotrop ve alt Gauss olan uzun bir matrisin neredeyse bir izometri olduğunu ispatlamak;
- bir kuadratik formu bağımsızlaştırma ve Hanson-Wright eşitsizliği ile ele almak;
- bir özvektörün değişimini özdeğerler arasındaki boşluk ile sınırlamak ve bir ağda iki grubu bulmak;
- kare bir Gauss matrisinin tersini sınırlamak;
- en büyük ve en küçük tekil değeri hesaplamak.

## Ön koşullar

Bölüm 1: @thm:sgv-equivalence, @prop:sgv-norm, @thm:sgv-hoeffding, @lem:sgv-product, @thm:sgv-bernstein. Bölüm 2: @thm:rvd-norm, @def:rvd-isotropic, @def:rvd-sub-gaussian, @thm:rvd-sphere. P1: @thm:union-bound, @thm:markov-inequality, @thm:chebyshev-inequality, @thm:hoeffding. P3: @prop:lind-gaussian-linear, @thm:cexp-conditional-jensen. A1 ve A2: @thm:svd, @thm:norm-sigma, @thm:spectral-real, @cor:man-weyl. N3: @def:cpt-epsilon-net. N6: @thm:fub-tonelli, @prop:lsp-jensen.

Bu bölümde $\lvert x \rvert$ Öklid uzunluğu, $\lVert A \rVert$ $A$'nın en büyük tekil değeri, $\lVert A \rVert_F$ ise Frobenius normudur. Bir $m \times n$ matrisinin tekil değerleri $s_1(A) \ge \cdots \ge s_n(A)$ ile gösterilir. $C$ ve $c$ harfleri pozitif evrensel sabitlerdir ve bir önermeden sonrakine değişebilirler. Rastgele bir işaretin $\varepsilon_1$ örneğindeki gibi bir indisi vardır, indissiz $\varepsilon$ ise küçük bir sayıdır.

Programlar `examples/P8/matrices/` içindedir.
