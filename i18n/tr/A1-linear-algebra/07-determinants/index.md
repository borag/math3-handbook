---
title: Determinantlar
source: content/A1-linear-algebra/07-determinants/index.md
source_hash: "d7fde061"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir matris düzlemi hareket ettirir. Birim kareyi bir paralelkenara, ızgaranın her diğer karesini de bu paralelkenarın bir kopyasına gönderir. Böylece dönüşüm bütün alanları tek bir sayıyla çarpar: birim karenin görüntüsünün alanıyla. @fig:determinants-opening içindeki $\begin{bmatrix} 3 & 1 \\ 1 & 2 \end{bmatrix}$ matrisi için bu sayı $3 \cdot 2 - 1 \cdot 1 = 5$'tir. Sayının bir de işareti vardır. Dönüşüm düzlemi bir ayna gibi ters çevirdiğinde sayı negatiftir. Bu işaretli sayı, matrisin determinantıdır.

::: figure fig:determinants-opening {fig=a1-determinants-opening width=0.95}
Alan olarak determinant. (a) Birim kare, $A$ matrisinin $(3, 1)$ ve $(1, 2)$ sütunları üzerindeki paralelkenara gider ve bu paralelkenarın alanı $\det A = 5$'tir. Kenarların sırası saat yönünün tersinde kalır. (b) Sütunları $(1, 2)$ ve $(2, 1)$ olan $B$ matrisi düzlemi ters çevirir: $\mathbf{e}_1$'in görüntüsü, saat yönü sıralamasında $\mathbf{e}_2$'nin görüntüsünden sonra gelir ve $\det B = -3$'tür.
:::

Determinant, her kare matris için tek bir sayıdır ve birkaç soruyu aynı anda yanıtlar. Matris tersinir mi? Ancak ve ancak determinantı sıfırdan farklıysa. Dönüşüm hacimleri ne kadar değiştirir? Determinantın mutlak değeri kadar. Yönelimi korur mu, tersine çevirir mi? İşaret söyler. Determinantı hesaplamanın dört yolunu göreceğiz: satırlarla ilgili üç kural, yok etme, permütasyonlar üzerinden bir toplam ve daha küçük determinantlarla yapılan bir açılım. Önce kurallar gelir, çünkü diğer üç yolu onlar açıklar. Sonra $\det AB = \det A \det B$ çarpım kuralını ispatlarız, $A^{-1}$ için ve $A\mathbf{x} = \mathbf{b}$ çözümü için formüller buluruz ve en sonda hacme döneriz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir paralelkenarın alanını ve bir paralelyüzün hacmini, ayrıtlarının koordinatlarından, yönelim için bir işaretle hesaplamak;
- determinantı tanımlayan üç kuralı söylemek ve bunlardan her satır işleminin etkisini türetmek;
- bir determinantı yok etme ile hesaplamak ve programların neden bu yöntemi kullandığını açıklamak;
- determinantı permütasyonlar üzerinden bir toplam olarak yazmak ve bir permütasyonun işaretini inversiyonlarından bulmak;
- bir determinantı herhangi bir satır ya da sütun boyunca kofaktörlerle açmak;
- çarpım kuralını kullanmak ve bir matrisin tersinir olup olmadığına determinantla karar vermek;
- $A^{-1}$'i ek matris ile yazmak, küçük bir sistemi Cramer kuralıyla çözmek ve büyük sistemlerin neden yok etmeye ihtiyaç duyduğunu söylemek;
- bir doğrusal dönüşümün alanları ve hacimleri nasıl değiştirdiğini bulmak.

## Ön koşullar

Bölüm 3'ten [[elementary-matrix|elemanter matrisleri]], [[inverse-matrix|tersi]] ve [[transpose|devriği]], Bölüm 2'den [[row-operation|satır işlemlerini]] ve [[echelon-form|basamak biçimini]] bilmeniz gerekir. @sec:volume ve @sec:volume-scaling, Bölüm 1'deki [[cross-product|vektörel çarpımı]] ve karma çarpımı kullanır. @sec:permutations, [[permutation-matrix|permütasyon matrislerini]] kullanır ve ihtiyaç duyduğu permütasyon bilgilerini öğretir. İspatlar üzerine eşlik eden ciltten, bu bölüm tümevarımla ispatı kullanır.
