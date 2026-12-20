---
title: En büyüğü alın
source: content/D11-olympiad-combinatorics/04-extremal/01-xtr-largest.md
source_hash: "33c3b9a5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümdeki yöntemin işlemesi iki olguya dayanır. Sonlu ve boş olmayan bir gerçek sayı kümesinin bir en büyük, bir de en küçük elemanı vardır: sayıları ikişer ikişer karşılaştırın ve kazananı tutun. Doğal sayılardan oluşan boş olmayan bir kümenin, küme sonsuz olsa bile, F1 Bölüm 7'deki [[well-ordering-principle|iyi sıralama ilkesi]] gereğince bir [[least-element|en küçük elemanı]] vardır. Başka kümelerin ekstremal elemanları olmayabilir. Pozitif gerçek sayılar kümesinin en küçük elemanı yoktur, doğal sayılar kümesinin de en büyük elemanı yoktur.

## Yöntem

::: definition def:xtr-extremal-principle (Ekstremal ilke)
Bir özelliğe sahip bir nesnenin var olduğunu ya da bir konfigürasyonun var olamayacağını ispatlamak için üç adımı izleyin.

1. Nesneleri ölçen bir nicelik seçin: bir büyüklük, bir uzunluk, bir uzaklık, bir sayı.
2. Bir nesnenin bu niceliği en büyük ya da en küçük yaptığını kontrol edin. Bu, nesneler sonlu sayıda olduğunda ya da nicelik değerlerini doğal sayılardan aldığında geçerlidir.
3. Böyle bir ekstremal nesne alın ve onun özelliğe sahip olduğunu gösterin. Olağan ispat çelişkiyle yapılır: ekstremal nesne özelliğe sahip olmasaydı, küçük bir değişiklik daha büyük ya da daha küçük bir değere sahip bir nesne verirdi.
:::

::: lean def:xtr-extremal-principle
:::

Bu yönteme **ekstremal ilke** (extremal principle) denir. İnsanlar en çok 2. adımı unutur. Sonsuz bir gerçek sayı kümesinin “en büyüğünü” alan bir argüman hiçbir şey ispatlamaz, çünkü en büyük eleman olmayabilir. Fikirler 1. adımdadır. Aynı problem bir nicelik seçimine boyun eğerken başka bir seçime direnebilir ve bu bölümün büyük kısmı hangi niceliğin seçileceği hakkındadır.

İlke, Bölüm 3'teki monovaryantlara yakındır. Orada bir süreç çalıştırıp bir niceliğin durana kadar azalmasını izlemiştik. Burada doğrudan niceliğin zaten en küçük olduğu bir nesneye atlarız ve ondan atılacak bir adımın niceliği daha da düşüreceğini gösteririz. Kısım 5 aynı ispatı iki yolla anlatır.

## Çember üzerindeki sayılar

::: example ex:xtr-circle (Çember üzerinde ortalamalar)
$x_1, \dots, x_n$ gerçek sayıları bir çemberin çevresinde duruyor ve $n \ge 3$. Her biri iki komşusunun ortalamasıdır. Hepsinin eşit olduğunu gösterin.
:::

Sayılar sonlu sayıda olduğu için bunlardan biri en büyüktür. Ona $M = x_i$ deyin. Komşuları $x_{i-1}$ ve $x_{i+1}$ en çok $M$ kadardır ve ortalamaları $M$'dir. Biri $M$'den küçük olsaydı ortalama $M$'den küçük olurdu. Demek ki iki komşu da $M$'ye eşittir. Aynı argüman her komşuya uygulanır, çünkü o da bir en büyük sayıdır ve $M$ adım adım bütün çembere yayılır. Bütün sayılar $M$'ye eşittir.

Burada ekstremal nesne en büyük sayıdır ve 3. adımdaki küçük değişiklik onun komşularına bakmaktır. Argümanın sık sık geri dönen bir özelliği daha vardır: ekstremal bir nesne ekstremal özelliğini komşularına aktarır ve gerisini bağlantılılık halleder.

## Sonsuz bir tahta üzerindeki sayılar

::: example ex:xtr-board (Tahta üzerinde ortalamalar)
Sonsuz bir satranç tahtasının her karesinde bir doğal sayı var. Her sayı, yanındaki, yani üstündeki, altındaki, solundaki ve sağındaki dört karedeki sayıların ortalamasıdır. Bütün sayıların eşit olduğunu gösterin.
:::

Şimdi sonsuz sayıda sayı var ve bir en büyük sayı olmayabilir. Ama sayılar doğal sayılardır, bu yüzden iyi sıralama ilkesi gereğince biri en küçüktür. Ona $s$ karesindeki $m$ deyin. $s$'nin dört komşusunda $m$'den küçük olmayan sayılar vardır ve ortalamaları $m$'dir, bu yüzden dördü de $m$'ye eşittir. Tahtanın her karesine $s$'den komşu karelere adım atarak ulaşılabilir. Böyle bir yol boyunca her kare aynı argümanla $m$ tutar, dolayısıyla her kare $m$ tutar.

İspatın tamamını “doğal” sözcüğü taşır. Kareler herhangi tam sayılar tutabilirse iddia yanlıştır. Sütunları tam sayılarla numaralayın ve her kareye sütununun numarasını yazın. $c$ sütunundaki bir karenin komşuları $c$, $c$, $c - 1$ ve $c + 1$'dir ve ortalamaları $c$'dir. Sayıların hepsi eşit değildir ve en küçük olan da yoktur. Burada yöntemin 2. adımı başarısız olur, sonuç da öyle.

## İlk olimpiyat problemi

Yöntem bir şeyin imkânsız olduğunu da ispatlar. İşte kısa bir örnek.

::: example ex:xtr-sums (Başka elemanların toplamları)
Pozitif tam sayılardan oluşan sonlu ve boş olmayan bir $A$ kümesi şu özelliğe sahip: $A$'nın her elemanı, $A$'nın birbirinden farklı olması gerekmeyen iki başka elemanının toplamıdır. Böyle bir kümenin olmadığını gösterin.
:::

$a$, $A$'nın en küçük elemanı olsun. $a = b + c$ ve $b$, $c$ sayıları $A$'da ise $b$ ve $c$ pozitiftir, dolayısıyla $b < a$ olur ve $a$ en küçük değildir. Demek ki $a$ böyle bir toplam değildir ve özellik sağlanmaz.

İspat $A$'nın sonlu olmasına gerek duymaz. Pozitif tam sayılardan oluşan boş olmayan her kümenin bir en küçük elemanı vardır. Elemanlar herhangi tam sayılar olabilirse iddia yine yanlıştır: $\{-2, -1, 1, 2\}$ kümesinde $-2 = (-1) + (-1)$, $-1 = (-2) + 1$, $1 = 2 + (-1)$ ve $2 = 1 + 1$ olur. Üç örneğin her birinde sonuç 2. adımla ayakta kalır ya da yıkılır.

::: check chk:xtr-largest
1. @ex:xtr-circle ispatı çemberi nerede kullanır? Sayılar bir sıra hâlinde duruyor ve iki uçtaki sayı dışında her sayı iki komşusunun ortalaması. Eşit olmak zorunda mıdırlar?
2. Gerçek sayılar sonlu ve bağlantılı bir çizgenin köşelerinde duruyor ve her biri komşularındaki sayıların ortalaması. Hepsinin eşit olduğunu gösterin.
3. Her elemanı iki başka elemanın toplamı olan, pozitif gerçek sayılardan oluşan bir küme verin.
:::
