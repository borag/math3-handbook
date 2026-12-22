---
title: "Kök sistemleri"
source: content/A9-lie-algebras/07-root-systems/index.md
source_hash: "425a18f4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemde sonlu bir vektör kümesi alın ve her vektörün bir aynası olsun: $0$'dan geçen, vektöre ortogonal doğru. Her aynanın kümeyi kendisine gönderdiğini ve kümenin her vektörünü, aynanın ait olduğu vektörün bir tam sayı katı kadar kaydırdığını varsayın. Ayrıca kümenin tek bir doğrunun içinde olmadığını ve $0$'dan geçen bir doğrunun bu vektörlerden en çok ikisini içerdiğini varsayın. Böyle kaç küme vardır? Bu tam sayıları koruyan doğrusal dönüşümler farkıyla dört tanedir (@fig:rsys-opening).

::: figure fig:rsys-opening {fig=a9-rsys-opening width=1}
Rankı $2$ olan dört kök sistemi: (a) $4$ köklü $A_1 \times A_1$, (b) $6$ köklü $A_2$, (c) $8$ köklü $B_2$, (d) $12$ köklü $G_2$. (c) ve (d)'de uzun kökler mürekkep renginde çizilmiştir. Öteki bütün kökler renkli çizilmiştir.
:::

Bölüm 6 böyle kümeleri yarı basit Lie cebirlerinin içinde buldu. Bu bölüm cebirleri unutur ve vektör kümelerini düzlem geometrisi ve Öklid geometrisiyle inceler. Her boyuta izin veririz. Vektörlerden birkaçının, yani basit köklerin, ötekilerin hepsini belirlediğini buluruz. Sonunda cebirlere döneriz: yarı basit bir cebir ancak ve ancak köklerinin kümesi birbirine ortogonal iki parçaya ayrılmıyorsa basittir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- verilen bir vektör kümesi için kök sistemi aksiyomlarını kontrol etmek;
- iki kökün açısını ve uzunluklarının oranını iki tam sayıdan bulmak;
- rankı $2$ olan tam olarak dört kök sistemi olduğunu ispatlamak;
- bir vektöre ait pozitif kökleri ve basit kökleri bulmak ve basit köklerin bir taban oluşturduğunu ispatlamak;
- tabanları Weyl odalarıyla eşlemek;
- bütün pozitif kökleri basit köklerden kurmak ve yüksekliklerini hesaplamak;
- bir kök sistemini indirgenemez parçalara ayırmak ve yarı basit bir Lie cebirinin basit olup olmadığına köklerinden karar vermek;
- $A_n$, $B_n$, $C_n$ ve $D_n$ kök sistemlerini, her biri için bir tabanla birlikte yazmak.

## Ön koşullar

Bölüm 6'dan yarı basit bir cebirin [[lie-algebra-root|kökleri]], eş kökler, köklerin Öklid uzayı (@thm:rtsp-euclidean) ve @prop:rtsp-classical-roots önermesinin tablosu gerekir. Kısım 7.8, yarı basit bir cebirin Bölüm 4'teki ideallerini kullanır. A1'den [[inner-product|iç çarpımlar]] ve [[householder-reflection|Householder yansımaları]] (Bölüm 10) gerekir. F1'den [[equivalence-relation|denklik bağıntıları]] ve [[hasse-diagram|Hasse diyagramları]] (Bölüm 6) gerekir. Kısım 7.3-7.7'deki ispatlar hiçbir Lie cebiri kullanmaz.

## Gösterim kuralları

Öklid uzayı, $(\,\cdot\,, \cdot\,)$ iç çarpımı olan sonlu boyutlu gerçek bir $E$ vektör uzayıdır ve $E \neq 0$ alırız. $v \in E$'nin uzunluğu $\sqrt{(v, v)}$'dir. $\mathbb{R}^n$'de standart iç çarpımı kullanırız ve $\varepsilon_1, \dots, \varepsilon_n$ standart tabandır. $v \in E$ ve sıfırdan farklı bir $\alpha \in E$ için şöyle yazarız:
$$ \langle v, \alpha \rangle = \frac{2(v, \alpha)}{(\alpha, \alpha)} . $$ {#eq:rsys-pairing}
Bu, Bölüm 6'nın sembolüdür. Birinci yerde doğrusaldır, ikinci yerde değildir. İç çarpımı pozitif bir sayıyla çarptığımızda değişmez.
