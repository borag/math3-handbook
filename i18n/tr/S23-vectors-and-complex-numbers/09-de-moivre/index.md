---
title: "De Moivre formülü"
source: content/S23-vectors-and-complex-numbers/09-de-moivre/index.md
source_hash: "8a1387f0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$(1 + i)^{20}$ kaç eder? Elle yirmi çarpma yapmak uzun sürer ve tek bir hata sonucu bozar. Bölüm 8 daha kısa bir yol verir. Her $1 + i$ çarpanı düzlemi $\pi/4$ kadar döndürür ve uzunlukları $\sqrt{2}$ katına çıkarır. Böylece $1 + i$ sayısının kuvvetleri bir sarmal üzerinde durur (@fig:moivre-opening) ve yirminci kuvvetin modülü $(\sqrt{2})^{20} = 1024$, argümanı $20 \cdot \pi/4 = 5\pi$ olur. $5\pi$ açısı $\pi$ yönünü gösterir, bu yüzden $(1 + i)^{20} = -1024$.

::: figure fig:moivre-opening {fig=s23-moivre-opening width=0.75}
$n = 0, 1, \dots, 8$ için $(1 + i)^n$ kuvvetleri. Her adım $\pi/4$ kadar döndürür ve uzunluğu $\sqrt{2}$ katına çıkarır, bu yüzden noktalar bir sarmal üzerinde durur. Sekiz adımdan sonra dönüş $2\pi$ olur ve $(1 + i)^8 = 16$.
:::

Kuvvetler için bu kurala De Moivre formülü denir. Bu bölümde formülü ispatlıyoruz. Onu $\cos n\theta$ ve $\sin n\theta$ için formüller bulmakta ve birçok kosinüsü bir arada toplamakta kullanıyoruz. Sonunda $\cos\theta + i\sin\theta$ ifadesini $e^{i\theta}$ olarak yazıyoruz ve bölümün kuralları kuvvet kurallarına dönüşüyor.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. De Moivre formülüyle bir karmaşık sayının kuvvetlerini, negatif üslerle de olsa, hesaplamak;
2. $\cos n\theta$ ve $\sin n\theta$ için formüller bulmak ve $\cos\theta$'nın kuvvetlerini $\theta$'nın katlarının kosinüsleriyle yazmak;
3. $\cos\theta + \cos 2\theta + \dots + \cos n\theta$ gibi toplamları kapalı biçimde bulmak;
4. bir karmaşık sayıyı $re^{i\theta}$ üstel biçiminde yazmak ve bu biçimle hesap yapmak;
5. formülün neden yalnızca tam sayı üslerde geçerli olduğunu ve $e^{i\alpha} = e^{i\beta}$ eşitliğinin neden $\alpha = \beta$ vermediğini açıklamak.

## Başlamadan önce

Bölüm 8'e ihtiyacınız var: kutupsal biçim, @thm:polar-product çarpım kuralı ve @prop:polar-quotient bölüm kuralı. Önceki ciltlerden tümevarımla ispatı, küçük $n$ için $(a + b)^n$ açılımlarını ve geometrik serinin toplamını bilmeniz gerekir. Kısım 4'teki bir açıklama, $\sin$ ve $\cos$ fonksiyonlarının türevlerini kullanır.

::: note {for=teachers}
Kısım 1 formülü $n \ge 0$ için tümevarımla, sonra negatif $n$ için bölüm kuralıyla ispatlar. Birçok öğrenci formülü $n = 1/2$ için kullanmaya çalışır. Bu yüzden @pit:moivre-integer-only bir karekökün iki değerini gösterir ve Bölüm 10 kökleri ayrıntılı olarak işler. Kısım 2 ve 3 cebir alıştırmasıdır ve sınıf bunlardan birini seçebilir. Kısım 4 $e^{i\theta}$ ifadesini bir tanımla getirir ve bunu açıkça söyler. $(1 + i\pi/n)^n$ ifadesinin limiti ve $e^{it}$ ifadesinin hızı, gösterimin gerekçeleridir, ispat değildir.
:::
