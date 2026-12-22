---
title: Pell denklemi
source: content/T1-elementary-number-theory/08-pell/index.md
source_hash: "f865dca1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hangi kareler, bir karenin iki katından bir fazladır? Küçük sayıları denerseniz $3^2 = 2 \cdot 2^2 + 1$ ve $17^2 = 2 \cdot 12^2 + 1$ bulursunuz; aradaki $7^2 = 2 \cdot 5^2 - 1$ ise öbür yönde bir eksik kalır. $(x, y)$ ikilileri, @fig:pell-opening içindeki $x^2 - 2y^2 = \pm 1$ hiperbollerinin üzerindeki kafes noktalarıdır. $1/1$, $3/2$, $7/5$, $17/12$ kesirleri $\sqrt 2$ sayısının yakınsayanlarıdır.

::: figure fig:pell-opening {fig=t1-pell-opening width=0.8}
$x^2 - 2y^2 = 1$ (mavi) ve $x^2 - 2y^2 = -1$ (turuncu) hiperbolleri ve ilk kafes noktaları. İkisi de kesikli $y = x/\sqrt 2$ doğrusuna yaklaşır ve noktalar bu ikisi arasında sırayla değişir: $(1, 1)$, $(3, 2)$, $(7, 5)$, sonra resmin dışında $(17, 12)$.
:::

$x^2 - d y^2 = 1$ denklemi Pell denklemidir. Hindistan'da Brahmagupta ve II. Bhaskara'dan Fermat, Euler ve Lagrange'a uzanan, bin yıldan uzun bir tarihi vardır. En küçük çözümü çok büyük olabilir: $d = 61$ için $x = 1\,766\,319\,049$ olur. Bu bölüm denklemin her zaman bir çözümü olduğunu gösterir, en küçük çözümü $\sqrt d$ sayısının sürekli kesrinden bulur ve bütün öbür çözümleri ondan kurar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $x^2 - d y^2 = 1$ denkleminin iki çözümünü bir üçüncü çözümde bileştirmek ve çözümleri normu 1 olan $x + y\sqrt d$ sayıları olarak okumak;
- $\sqrt d$ sayısının periyodundan esas çözümü bulmak ve var olduğunu ispatlamak;
- her çözümü esas çözümün bir kuvveti olarak yazmak ve çözümleri bir indirgeme bağıntısıyla hesaplamak;
- Bhaskara'nın chakravala yöntemini elle uygulamak;
- $x^2 - d y^2 = -1$ denkleminin ne zaman çözümü olduğuna karar vermek ve $x^2 - d y^2 = N$ denkleminin çözümlerini anlatmak.

## Ön koşullar

Asıl ön koşul Bölüm 7'dir: [[cf-convergent|yakınsayanlar]] ve onların indirgeme bağıntısı (@thm:cfr-recurrence), Legendre ölçütü (@thm:cfr-legendre-criterion) ve $\sqrt d$ sayısının tam sayılı açılımı ile periyodu (@prop:cfr-sqrt-algorithm, @prop:cfr-galois). F1'den [[bezout-identity|Bézout özdeşliğini]] ve [[proof-by-induction|tümevarımı]] bilmeniz gerekir. @sec:pell-general kısmı, Bölüm 3'teki $-1$ için tamamlayıcı yasayı (@thm:qres-supplements) kullanır.
