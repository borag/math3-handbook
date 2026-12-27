---
title: "Bir üçgenin açılarının toplamı neden 180°?"
source: content/S12-geometry-and-transformations/02-triangle-angle-sum/index.md
source_hash: "bfef6f81"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mai, @fig:asum-opening içindeki gibi, kalemini kaldırmadan beş köşeli bir yıldız çiziyor. Açıölçeriyle beş uçtaki açıları ölçüyor: $37^\circ$, $36^\circ$, $38^\circ$, $35^\circ$ ve $34^\circ$. Toplamları $180^\circ$ ediyor. Kim, şişman ve çarpık bir yıldız çiziyor ve onun beş ucundaki açıların toplamı da yaklaşık $180^\circ$ ediyor. Bu bir rastlantı mı? Eren, beş ucundaki açıların toplamı $200^\circ$ olan bir yıldız çizebilir mi?

::: figure fig:asum-opening {fig=s12-asum-opening width=0.6}
Kalemi kaldırmadan çizilmiş beş köşeli bir yıldız. Mai'nin açıölçeri uçlardaki beş açıyı veriyor. Toplamları her zaman $180^\circ$ eder mi?
:::

Bu bir rastlantı değildir. Bu bölümde her üçgenin açılarının toplamının $180^\circ$ olduğunu ispatlayacaksınız. Bu tek bilgiden üçgenin dış açısını, her çokgenin açılarını ve bir zemini kaplayan karoları bulursunuz. Yıldızlarla ilgili bilgi de bundan çıkar.

::: note {for=teachers}
S7'de öğrenciler üçgenlerin açılarını ölçtüler, köşeleri yırtıp birleştirdiler ve Z biçimli kısa bir gerekçe gördüler. Bu bölüm o gerekçeyi, Bölüm 1'deki bilgilerden çıkan bir ispata dönüştürür. Her adımı ve arkasındaki bilgiyi gösterir: köşeden geçen paralel vardır, iç ters açılar eşittir ve köşedeki açılar bir doğru açıyı doldurur. Sık yapılan bir hata, dikkatli bir ölçümü ya da bir resmi ispat saymaktır. İlk kısımdaki top üzerindeki üçgen, bunun neden yetmediğini gösterir. İkinci sık hata, $n$ kenarlı bir çokgende $n - 2$ yerine $n$ üçgen saymaktır. Sonuçların sırası Öklid'in I. Kitabındaki 32. önermeyi [@joyce1996c] ve Kiselev'i [@kiselev2006] izler.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ölçmenin ve köşeleri yırtmanın, bir üçgenin açılarının toplamının $180^\circ$ olduğunu neden ispatlamadığını açıklamak;
- bir üçgenin iç açıları toplamını paralel doğrularla ilgili bilgilerden ispatlamak ve her adımın gerekçesini vermek;
- üçgenin iç açıları toplamı, dış açı ve bir denklem yardımıyla üçgenlerin bilinmeyen açılarını bulmak;
- bir çokgenin iç açıları toplamını ve düzgün bir çokgenin her açısını bulmak;
- bir çokgenin dış açılarını kullanmak ve hangi düzgün çokgenlerin bir zemini kapladığına karar vermek.

## Başlamadan önce

S7'den derece cinsinden [[angle-turn|açılar]], [[straight-angle|doğru açı]], [[right-angle|dik açı]], [[acute-angle|dar]] ve [[obtuse-angle|geniş]] açılar ile üçgen çeşitlerini bilmeniz gerekir. Ayrıca [[polygon|çokgenleri]], [[regular-polygon|düzgün çokgenleri]] ve [[diagonal|köşegenleri]] bilmeniz gerekir. Bu kitabın Bölüm 1'inden [[alternate-angles|iç ters açılar]] ve [[corresponding-angles|yöndeş açılar]], paralel doğrularla ilgili teoremler ve bir noktadan geçen paralel doğru (@thm:apl-one-parallel) bilgilerine ihtiyacınız var. S11'den $4x + 20 = 180$ gibi bir [[equation|denklemi]] çözmeyi bilmeniz gerekir.
