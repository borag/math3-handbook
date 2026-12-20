---
title: Özdeğerler ve özvektörler
source: content/A1-linear-algebra/08-eigenvalues/index.md
source_hash: "3a84dd2b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir matris hemen her vektörü kendi doğrusunun dışına taşır. $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ matrisi $(1, 0)$ vektörünü $(4, 2)$ vektörüne, $(0, 1)$ vektörünü $(1, 3)$ vektörüne gönderir ve iki görüntü de yeni yönlere bakar. Ama $(1, 1)$ vektörünü $(5, 5)$ vektörüne, $(1, -2)$ vektörünü $(2, -4)$ vektörüne gönderir. Bu iki vektör kendi doğruları üzerinde kalır: birincisi 5 katına, ikincisi 2 katına uzar. @fig:eigenvalues-opening bütün düzlemi $A$ altında gösteriyor. Izgara paralelkenarlardan oluşan bir ızgaraya eğilir ve yalnızca $(1, 1)$ ile $(1, -2)$ vektörlerinden geçen iki doğru kendi içine taşınır.

::: figure fig:eigenvalues-opening {fig=a1-eigenvalues-opening width=1}
Dönmeyen iki doğru. (a) Kare ızgara, $(1, 1)$ vektöründen geçen doğru, $(1, -2)$ vektöründen geçen doğru ve $\mathbf{v}_1 = (\tfrac12, \tfrac12)$, $\mathbf{v}_2 = (\tfrac12, -1)$ ile $\mathbf{x} = (\tfrac12, 0)$ vektörleri. (b) Izgaranın $A$ altındaki görüntüsü. $\mathbf{v}_1$ vektörü $5\mathbf{v}_1$ vektörüne, $\mathbf{v}_2$ vektörü $2\mathbf{v}_2$ vektörüne gider ve her biri kendi doğrusu üzerinde kalır. $\mathbf{x}$ vektörü ise $(2, 1)$ vektörüne gider ve doğrusundan çıkar.
:::

Böyle bir vektör bir özvektördür ve uzatma çarpanı bir özdeğerdir. Birkaç özel yönü neden önemseyelim? Çünkü her başka vektör bunların bir bileşimidir ve bu yönlerde matris bir sayıyla çarpmaya dönüşür. $(1, 0) = \tfrac23 (1, 1) + \tfrac13 (1, -2)$ yazın. O zaman $A^{10}$, $(1, 0)$ vektörünü hiç matris çarpımı yapmadan $\tfrac23 \cdot 5^{10} (1, 1) + \tfrac13 \cdot 2^{10} (1, -2)$ vektörüne gönderir. Bölümün sorusu şudur: bir matrisin döndürmediği yönleri nasıl buluruz ve bunlar $A^k$ kuvvetleri hakkında bize ne söyler? Bu kuvvetler, tek bir adımı çok kez tekrarlayan bir süreci anlatır.

Özdeğerleri, Bölüm 7'deki determinanttan kurulan bir polinomun, yani karakteristik polinomun kökleri olarak buluruz. Özvektörleri sıfır uzayları olarak buluruz. Bir taban oluşturmaya yetecek kadar özvektör varsa matris bu tabanda köşegen olur ve kuvvetleri kolaylaşır. Bazı matrislerin yeterince özvektörü yoktur ve bazı gerçek matrislerin karmaşık özdeğerleri vardır. İkisiyle de karşılaşacağız. Sonunda özdeğerleri kullanarak Fibonacci sayıları için bir formül bulacağız ve büyük bir matrisin en büyük özdeğerini tekrarlı çarpmayla hesaplayacağız. Bölüm 9 bütün bunları Markov zincirleri, çizgeler ve diferansiyel denklemler için kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir vektörün bir matrisin özvektörü olup olmadığına karar vermek ve izdüşümlerin, yansımaların, kaymaların ve dönmelerin özvektörlerini bir resimden bulmak;
- bir matrisin karakteristik polinomunu ve özdeğerlerini hesaplamak, iz ile determinantı kontrol olarak kullanmak;
- her özuzayın bir tabanını bulmak ve farklı özdeğerlere ait özvektörlerin bağımsız olduğunu ispatlamak;
- bir matrisin köşegenleştirilebilir olup olmadığına karar vermek, $A = PDP^{-1}$ yazmak ve $A^k$ hesaplamak;
- karmaşık özdeğerleri olan bir $2 \times 2$ matrisin gerçek biçimini hesaplamak ve onun dönmesini ve ölçeklemesini okumak;
- Fibonacci sayılarınınki gibi bir doğrusal indirgeme bağıntısını çözmek ve bir matrisin en büyük özdeğerini kuvvet yöntemiyle bulmak.

## Ön koşullar

Bölüm 4'teki [[null-space|sıfır uzayı]]na, Bölüm 5'teki [[basis|tabanlar]]a ve [[dimension|boyut]]a ihtiyacınız var. Bölüm 3'ten [[inverse-matrix|ters]]e ve @thm:invertible-elementary testine, Bölüm 7'den [[determinant]]a, @thm:det-invertible (yani $A$ matrisi ancak ve ancak $\det A \neq 0$ olduğunda tersinirdir) ile [[cofactor|kofaktör]] açılımına ihtiyacınız var. Bölüm 6, $A$ ve $P^{-1}AP$ matrislerinin tek bir doğrusal dönüşümü iki tabanda anlattığını gösterir. Bunun ihtiyacımız olan kısmını @sec:diagonalization kısmında hatırlatırız. @sec:complex-eigenvalues karmaşık sayıları kullanır ve kurallarını hatırlatır. Bu bölüm, ispatlar üzerine olan eşlik eden ciltten tümevarımı kullanır.
