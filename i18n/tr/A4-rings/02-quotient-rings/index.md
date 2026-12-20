---
title: Bölüm halkaları ve izomorfizma teoremleri
source: content/A4-rings/02-quotient-rings/index.md
source_hash: "8f0f9a94"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her $a + bi$ Gauss tam sayısını, $a - 2b$ sayısının 5'e bölümünden kalana göre renklendirin. Düzlem beş renge ayrılır (@fig:rquo-opening). Bir renkteki noktalar, yani $2 + i$ sayısının katları, eğik bir kare kafes oluşturur ve her öbür renk bu kafesin kaydırılmış bir hâlidir. İki noktayı toplarsanız ya da çarparsanız, sonucun rengi yalnızca iki noktanın renklerine bağlıdır. Böylece beş renk kendi başına bir halka oluşturur ve bu halka $\mathbb{Z}/5$ halkasıdır. Bu halka, $\mathbb{Z}[i]$ halkasının $(2 + i)$ idealine göre bölüm halkasıdır.

::: figure fig:rquo-opening {fig=a4-rquo-opening width=0.9}
$\lvert a \rvert, \lvert b \rvert \le 3$ olan $a + bi$ Gauss tam sayıları. Her biri $2 + i$ modülündeki sınıfıyla işaretlenmiştir. Büyük noktalar $2 + i$ sayısının katlarıdır. Köşeleri $0$, $2 + i$, $1 + 3i$ ve $-1 + 2i$ olan kesikli kare her sınıftan bir nokta içerir. Sağda: beş sınıfın adları.
:::

A3 bir grubu normal alt gruba böldü, A2 ise bir vektör uzayını alt uzaya böldü. Bu bölüm bir halkayı bir ideale böler. Bölüm 1'deki idealler, tam olarak iki sınıfın çarpımını iyi tanımlı yapan alt kümelerdir. Yine tam olarak halka homomorfizmalarının çekirdekleridir.

İki tür ideal en önemlisidir. Asal ideal, sıfır bölenleri olmayan bir bölüm halkası verir. Maksimal ideal ise bir cisim verir. $1$ elemanı olan her halkada maksimal idealler vardır, bu Zorn lemması ile gösterilir. Son ana kısım bunları yeni cisimler kurmak için kullanır: bir $F$ cismi üzerinde indirgenemez bir $f$ polinomu için $F[x]/(f)$ bölüm halkası, $f$ polinomunun bir kökünün bulunduğu daha büyük bir cisimdir. 4, 8, 9 ve 25 elemanlı cisimler böyle ortaya çıkar ve bu, A5'teki Galois teorisinin ilk adımıdır. Kısa bir Go paketi bu cisimlerde hesap yapar ve sonraki bölümler onu kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $R/I$ bölüm halkasını kurmak, bir temsilciler kümesiyle onda hesap yapmak ve $I$ kümesinin neden ideal olması gerektiğini açıklamak;
- bir bölüm halkasını, birinci izomorfizma teoremi ile bilinen bir halkayla özdeşleştirmek;
- bir bölüm halkasının ideallerini karşılık teoremi ile bulmak, ikinci ve üçüncü izomorfizma teoremlerini kullanmak;
- bir idealin asal ya da maksimal olup olmadığını verdiği bölüm halkasına bakarak belirlemek;
- maksimal ideallerin var olduğunu Zorn lemması ile ispatlamak;
- indirgenemez bir $f$ için $F[x]/(f)$ cismini kurmak, tablolarını yazmak ve genişletilmiş Öklid algoritmasıyla terslerini bulmak.

## Ön koşullar

Bölüm 1'den [[ring|halkalar]], [[ring-homomorphism|halka homomorfizmaları]] ve onların [[ring-kernel|çekirdekleri]], [[ideal|idealler]] ve [[generated-ideal|elemanların ürettiği idealler]], [[zero-divisor|sıfır bölenler]] ve [[ring-unit|tersinir elemanlar]] gerekir. A3, Bölüm 3'ten [[quotient-group|bölüm grupları]], gruplar için birinci izomorfizma teoremi ve karşılık teoremi gerekir. A2'den [[quotient-space|bölüm uzayları]] (Bölüm 2), [[zorns-lemma|Zorn lemması]] (Bölüm 1) ve bir cisim üzerinde kalanlı bölme, en büyük ortak bölen ve [[irreducible-polynomial|indirgenemez polinomlar]] (Bölüm 5) gerekir. İspatlar üzerine eşlik eden ciltten [[equivalence-class|denklik sınıfları]] ve [[residue-class|kalan sınıfları]] gerekir.
