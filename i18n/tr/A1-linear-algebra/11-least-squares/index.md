---
title: En küçük kareler
source: content/A1-linear-algebra/11-least-squares/index.md
source_hash: "4bc63b0b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 4'te sütunları $\mathbf{a}_1 = (1, 1, 0)$ ve $\mathbf{a}_2 = (0, 1, 1)$, sağ tarafı $\mathbf{b} = (1, 0, 0)$ olan sistemin çözümü yoktu, çünkü $\mathbf{b}$ sütunların düzleminin dışındadır. Bu bölüm en yakın olan $\hat{\mathbf{x}}$ vektörünü bulur. Bu vektör $\hat{\mathbf{x}} = (\tfrac23, -\tfrac13)$'tür ve @fig:least-squares-opening ile gösterildiği gibi $A\hat{\mathbf{x}} = (\tfrac23, \tfrac13, -\tfrac13)$, $\mathbf{b}$'den düzleme inen dikmenin ayağıdır. Geriye kalan $\mathbf{b} - A\hat{\mathbf{x}} = (\tfrac13, -\tfrac13, \tfrac13)$ vektörünün uzunluğu $1/\sqrt3$'tür ve başka hiçbir $\mathbf{x}$ daha kısa bir vektör vermez.

::: figure fig:least-squares-opening {fig=a1-least-squares-opening width=0.7}
Sütunları $\mathbf{a}_1 = (1, 1, 0)$ ve $\mathbf{a}_2 = (0, 1, 1)$, sağ tarafı $\mathbf{b} = (1, 0, 0)$ olan $A\mathbf{x} = \mathbf{b}$ sisteminin çözümü yoktur. En küçük kareler çözümü $\hat{\mathbf{x}} = (\tfrac23, -\tfrac13)$, $A\hat{\mathbf{x}}$ vektörünü $\mathbf{b}$'nin $C(A)$ üzerindeki izdüşümü $\mathbf{p}$'ye gönderir. Artık $\mathbf{r} = (\tfrac13, -\tfrac13, \tfrac13)$ düzleme ortogonaldir.
:::

Veriler bu türden sistemleri sürekli üretir. Her ölçüm bir denklem verir ve ölçüm hataları birbirini götürsün diye ölçüm sayısı bilinmeyen sayısından fazladır. Bu durumda denklemler birbiriyle biraz çelişir ve hiçbir $\mathbf{x}$ hepsini sağlamaz. En küçük kareler yöntemi, hataların karelerinin toplamını olabildiğince küçük yapan $\mathbf{x}$ vektörünü alır. Bölüm 10'un diliyle, $\mathbf{b}$'yi sütun uzayı üzerine izdüşürür. Bu bölüm normal denklemleri bu resimden çıkarır, verilere doğrular, polinomlar, çemberler ve yörüngeler uydurur ve problemi $A = QR$ ile kararlı bir biçimde çözer. Aynı izdüşümlerle fonksiyonları sinüs ve kosinüs toplamlarıyla yaklaşık olarak ifade eder ve verideki hataların çözümü nasıl kaydırdığına ilk bir bakışla bitirir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- en küçük kareler çözümünün ne olduğunu ve bunun neden Bölüm 10'daki izdüşümün başka sözlerle ifadesi olduğunu açıklamak;
- $A^{\mathsf T}A\hat{\mathbf{x}} = A^{\mathsf T}\mathbf{b}$ normal denklemlerini yazıp çözmek ve çözümün ne zaman tek olduğuna karar vermek;
- veri noktalarına bir regresyon doğrusu, bir polinom, bir çember ya da bir konik uydurmak;
- bir en küçük kareler problemini $A = QR$ ayrışımıyla çözmek ve bir bilgisayarın bunu neden normal denklemlere tercih ettiğini açıklamak;
- örneklenmiş bir fonksiyonun sinüs ve kosinüs toplamıyla en iyi yaklaşımını Fourier katsayılarıyla bulmak;
- verideki bir hatanın bir en küçük kareler çözümünü ne kadar değiştirebileceğini tahmin etmek.

## Ön koşullar

Bölüm 10'daki [[inner-product|iç çarpım]], [[orthogonal-complement|ortogonal tümleyen]], [[orthogonal-projection|ortogonal izdüşüm]] ve [[projection-matrix|izdüşüm matrisi]] ile en iyi yaklaşım teoremini ve [[qr-factorization|QR ayrışımı]]nı bilmeniz gerekir. Bölüm 3 ile 5 arasındaki bölümlerden [[transpose|devrik]], [[column-space|sütun uzayı]], [[null-space|sıfır uzayı]], [[linear-independence|doğrusal bağımsızlık]] ve [[rank-of-matrix|rank]] kavramlarına ihtiyacınız vardır. @sec:normal-equations, alanları ölçmek için Bölüm 7'deki [[determinant|determinant]]ı bir kez kullanır.
