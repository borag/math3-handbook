---
title: "Verinin ortası: aritmetik ortalama, ortanca ve tepe değer"
source: content/S13-data-and-chance/03-mean-median-mode/index.md
source_hash: "1a7cdef7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

On öğrenci bir haftalık harçlıklarını yazıyor. Miktarlar 5, 10, 10, 10, 15, 15, 20, 20, 25 ve 120 lira. Eren on miktarı toplar ve toplamı eşit paylaştırır, ortalamanın 25 olduğunu söyler. Mai miktarları sıraya dizer ve ortadakini alır, ortalamanın 15 olduğunu söyler. Kim en sık görülen miktarı arar, ortalamanın 10 olduğunu söyler. Kimin dediği doğru? Üçü de doğru bir hesap yaptı ve @fig:mid-opening üç sayıyı tek bir nokta grafiği üzerinde gösteriyor.

::: figure fig:mid-opening {fig=s13-mid-opening width=1}
10 öğrencinin bir haftalık harçlığı. Tepe değer 10, ortanca 15 ve aritmetik ortalama 25'tir. Bir öğrenci diğerlerinden çok daha fazla, 120 alır ve bu değer aritmetik ortalamayı sağa çeker.
:::

Eren aritmetik ortalamayı, Mai ortancayı, Kim de tepe değeri buldu. Her biri verinin ortasını tek bir sayıyla vermenin bir yoludur. On öğrenciden yalnızca ikisi 25 ya da daha fazla alıyor, bu yüzden Eren'in sayısı tipik bir öğrenciyi iyi anlatmıyor. Bu bölümde üç sayıyı, bunları bir listeden ya da tablodan nasıl bulacağımızı ve doğru olanı nasıl seçeceğimizi öğreneceksiniz.

::: note {for=teachers}
Aritmetik ortalama S8'den bilinir, orada öğrenciler kuleleri eşitlemiş ve “topla, sonra paylaştır” kuralını öğrenmişti. İlk kısım, aritmetik ortalamayı bir sıklık tablosundan bulur ve gruplandırılmış bir tablodan tahmin eder. İkinci kısım ortancayı tanımlar ve değerlerin en çok yarısının ortancanın altında, en çok yarısının üstünde olduğunu ispatlar. Üçüncü kısım tepe değeri tanımlar, üç merkezî eğilim ölçüsünü adlandırır ve her değere bir sayı eklemenin üçünü de o sayı kadar kaydırdığını ispatlar. Dördüncü kısım, bir aykırı değerin aritmetik ortalamayı oynattığını ama ortancayı oynatmadığını gösterir ve simetrik verinin aritmetik ortalamasının simetri merkezi olduğunu ispatlar. Sık görülen hatalar, sıralanmamış bir listeden ortanca almak ve bir tablodan aritmetik ortalamayı satır sayısına bölerek bulmaktır. Diğerleri, tepe değer yerine sıklığı vermek ve güçlü biçimde çarpık veride aritmetik ortalamayı kullanmaktır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- verinin aritmetik ortalamasını bir listeden ve bir sıklık tablosundan bulmak, gruplandırılmış bir sıklık tablosundan tahmin etmek;
- verinin ortancasını, değer sayısı tek ve çift olduğunda bulmak;
- verinin tepe değerini, kategorik veri için de bulmak;
- bir aykırı değerin aritmetik ortalamayı ve ortancayı nasıl değiştirdiğini söylemek;
- veriye uygun bir merkezî eğilim ölçüsü seçmek ve seçiminizi açıklamak.

## Başlamadan önce

S8'deki aritmetik ortalamayı bilmeniz gerekir: değerleri toplayın ve toplamı değer sayısına bölün. Bölüm 1'den [[numerical-data|nicel veri]], [[categorical-data|kategorik veri]] ve [[frequency-table|sıklık tablosu]] kavramlarına, Bölüm 2'den [[dot-plot|nokta grafiği]] ve [[grouped-frequency-table|gruplandırılmış sıklık tablosu]] kavramlarına, [[symmetric-data|simetrik veri]] ile [[skewed-data|çarpık veri]] biçimlerine ihtiyacınız var.
