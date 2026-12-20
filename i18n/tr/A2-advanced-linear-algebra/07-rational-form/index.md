---
title: F[x] üzerinde modüller ve rasyonel kanonik biçim
source: content/A2-advanced-linear-algebra/07-rational-form/index.md
source_hash: "67c2b12e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 6'daki Jordan biçimi, karakteristik polinomun köklerine ihtiyaç duyar. $\mathbb{Q}$ ya da $\mathbb{R}$ üzerinde kökler olmayabilir, $\mathbb{C}$ üzerinde ise onları kesin olarak hesaplayamayız. İki gerçek $4 \times 4$ matrisi alın:
$$ A = \begin{bmatrix} 0 & -1 & 0 & 0 \\ 1 & 0 & 0 & 0 \\ 0 & 0 & 0 & -1 \\ 0 & 0 & 1 & 0 \end{bmatrix}, \qquad B = \begin{bmatrix} 0 & 0 & 0 & -1 \\ 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & -2 \\ 0 & 0 & 1 & 0 \end{bmatrix}. $$
İkisinin de karakteristik polinomu $\chi = (x^2 + 1)^2$'dir ve ikisinin de gerçek özdeğeri yoktur. Ama $A^2 = -I$ olduğu için $m_A = x^2 + 1$'dir, oysa $m_B = (x^2 + 1)^2$'dir. Yani $A$ ve $B$ benzer değildir. İkisi de köşegeninde eşlik matrisleri bulunan blok köşegen bir matristir ve blokların polinomları birbirini böler (@fig:rcf-opening).

::: figure fig:rcf-opening {fig=a2-rcf-opening width=1.0}
$A$ ve $B$ matrislerinin rasyonel kanonik biçimleri. Her bloğun sağında, bloğun eşlik matrisi olduğu polinom yazılıdır. $A$ için iki bloğun polinomu $x^2 + 1$'dir ve birincisi ikincisini böler. $B$ için tek blok vardır ve bu blok $(x^2 + 1)^2 = x^4 + 2x^2 + 1$ polinomuna aittir.
:::

Bu bölüm, bir $F$ cismi üzerindeki her kare matrisin bu biçimdeki tek bir matrise benzer olduğunu ispatlar: $C(d_1) \oplus \dots \oplus C(d_s)$, burada $d_1 \mid d_2 \mid \dots \mid d_s$ ve hepsi monik polinomlardır. Buna rasyonel kanonik biçim denir. $d_i$ polinomları $A$ matrisinin değişmez çarpanlarıdır. Bu polinomlar, $xI - A$ matrisinden $F[x]$ üzerinde satır ve sütun işlemleriyle elde edilir; kök gerekmez, taban aramak da gerekmez. Bu yüzden benzerlik testi her cisim üzerinde çalışır ve $\mathbb{Q}$ üzerinde kesin sonuç verir.

Araç, bakış açısının değişmesidir. $V$ üzerindeki bir $T$ operatörü her polinomun $V$ üzerinde etki etmesini sağlar, böylece $V$, $F[x]$ halkası üzerinde bir modüle dönüşür. Değişmez alt uzaylar alt modüller olur ve benzer operatörler izomorf modüller verir. Modülün yapısı, $T$'nin yapısıdır. Sonunda $d_i$ polinomlarının indirgenemez çarpanları, ikinci bir yoldan Jordan biçimini yeniden verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $V$ üzerindeki bir $T$ operatörünü $F[x]$ üzerinde bir modül olarak görmek ve iki dil arasında çeviri yapmak;
- devirli alt uzayları bulmak ve monik bir polinomun eşlik matrisini yazmak;
- $F[x]$ üzerindeki bir matrisi Smith biçimine indirgemek ve onu minörlerin EBOB'larından bulmak;
- bir kare matrisin değişmez çarpanlarını ve rasyonel kanonik biçimini bulmak;
- iki matrisin herhangi bir cisim üzerinde benzer olup olmadığına kesin aritmetikle karar vermek;
- değişmez çarpanlardan elemanter bölenlere geçmek ve geri dönmek, elemanter bölenlerden Jordan biçimini elde etmek;
- $\mathbb{C}$ üzerinde benzer olan iki gerçek matrisin $\mathbb{R}$ üzerinde de benzer olduğunu göstermek.

## Ön koşullar

A1'den [[similar-matrices|benzer matrisler]], [[row-operation|satır işlemleri]], [[elementary-matrix|elemanter matrisler]] ve [[determinant|determinantlar]] bilgisini kullanıyoruz. Bölüm 4'ten [[invariant-subspace|değişmez alt uzayları]], [[direct-sum-family|direkt toplamları]] ve bir vektörü içeren en küçük değişmez alt uzayı kullanıyoruz. Bölüm 5'ten [[minimal-polynomial|minimal polinomu]], bir vektörün minimal polinomu $m_{T,v}$'yi, polinomların EBOB'unu ve tek türlü çarpanlarına ayrılmasını, ayrıca [[characteristic-polynomial|karakteristik polinomu]] kullanıyoruz. Bölüm 6'dan [[jordan-form|Jordan biçimini]] kullanıyoruz.
