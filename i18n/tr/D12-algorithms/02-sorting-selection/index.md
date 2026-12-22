---
title: Sıralama ve seçme
source: content/D12-algorithms/02-sorting-selection/index.md
source_hash: "5b7d2b70"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Rastgele seçilmiş $n$ sayıdan oluşan bir listeyi dört kez sıralayın: eklemeli sıralama, birleştirmeli sıralama, yığın sıralaması ve hızlı sıralama ile. Her yöntemin yaptığı karşılaştırmaları sayın. @fig:srt-opening, $n$'nin 2000'e kadar olan değerleri için karşılaştırma sayılarını gösteriyor. Eklemeli sıralama yaklaşık $n^2/4$ karşılaştırma yapar, bu yüzden $n = 2000$ için yaklaşık bir milyon karşılaştırma yapar. Diğer üç yöntem $n \log_2 n$ doğrusuna yakın kalır. Bu doğru $n = 2000$ için yaklaşık 22 000'dir. Bunların en düşüğü birleştirmeli sıralamadır. $n = 2000$ için hızlı sıralama, birleştirmeli sıralamadan yaklaşık $\%28$ daha fazla karşılaştırma yapar. Yığın sıralaması ise neredeyse iki katı kadar karşılaştırma yapar.

::: figure fig:srt-opening {fig=d12-srt-opening width=0.85}
Dört sıralama yönteminin, her $n$ uzunluğu için 50 rastgele liste üzerindeki ortalama karşılaştırma sayısı, logaritmik ölçeklerle. Eklemeli sıralama eğimi 2 olan $n^2/4$ doğrusunu izler. Birleştirmeli sıralama, yığın sıralaması ve hızlı sıralama, kesikli çizilen $n \log_2 n$ doğrusuna yakın, eğimi 1 olan doğruları izler.
:::

D1, birleştirmeli sıralamanın $O(n \log n)$ karşılaştırma yaptığını ve yalnızca anahtarları karşılaştıran hiçbir yöntemin en kötü durumda bundan az karşılaştırma yapamayacağını ispatladı. Bu bölüm bu iki sonuçtan devam eder. İki yöntemin daha $O(n \log n)$ adımda sıraladığını ispatlar. Yığın sıralaması ikinci bir diziye ihtiyaç duymaz, hızlı sıralama ise ortalamada ve uygulamada hızlıdır. Bölüm, alt sınırın ortalamada da geçerli olduğunu ispatlar ve anahtarlar küçük tam sayılar olduğunda bu sınırın nasıl aşılacağını gösterir. Son kısım sıralamadan seçmeye döner: $n$ anahtarın $k$. en küçüğünü, örneğin ortancayı, anahtarları sıralamadan bulmak. Rastgele bir pivot bunu beklenen değerde $O(n)$ karşılaştırmayla yapar. Ortancaların ortancası ise bunu en kötü durumda $O(n)$ karşılaştırmayla yapar.

Bölüm, Bölüm 1'deki maliyet türlerinin her birini kullanır. Yığın sıralaması ve ortancaların ortancası en kötü durumda çözümlenir. Eklemeli sıralama ve karar ağaçları, rastgele girdiler üzerinden ortalamada çözümlenir. Hızlı sıralama ve hızlı seçme, kendi rastgele seçimleri üzerinden beklenen değerde çözümlenir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir sıralama yönteminin kararlı olup olmadığını ve yerinde çalışıp çalışmadığını söylemek ve bir dizinin inversiyonlarını saymak;
- bir dizide $O(n)$ adımda bir ikili yığın kurmak ve onunla $O(n \log n)$ adımda sıralamak;
- bir diziyi bir pivot çevresinde bölmek, hızlı sıralamanın doğruluğunu ispatlamak ve beklenen karşılaştırma sayısını hesaplamak;
- bir karşılaştırmalı sıralamanın ortalamada en az $\log_2 n!$ karşılaştırma yaptığını ve $n$ anahtarlı iki listeyi birleştirmenin $2n - 1$ karşılaştırma gerektirdiğini ispatlamak;
- tam sayıları sayarak sıralama ve taban sıralaması ile doğrusal zamanda, gerçek sayıları ise kova sıralaması ile ortalamada sıralamak;
- en küçüğü ve en büyüğü birlikte $\lceil 3n/2 \rceil - 2$ karşılaştırmayla, $k$. en küçük anahtarı ise rastgele pivotlarla ya da ortancaların ortancası ile doğrusal zamanda bulmak.

## Ön koşullar

D1'in Bölüm 16'sından [[running-time|çalışma süresi]], [[big-o-notation|O gösterimi]], [[loop-invariant|döngü değişmezleri]], eklemeli sıralama ve birleştirmeli sıralama (@alg:insertion-sort, @alg:merge-sort), ayrıca [[decision-tree|karar ağacı]] ve @thm:comparison-lower-bound alt sınırı gerekir. D1'in Bölüm 15'inden [[indicator-variable|gösterge değişkenleri]] ve beklenen değerin doğrusallığı (@thm:linearity-expectation-finite) gerekir. D1'in Bölüm 11'inden [[rooted-tree|köklü ağaçlar]] gerekir. Bölüm 1'den kelime RAM (@def:amz-word-ram), en kötü durum ve ortalama durum maliyeti (@def:amz-worst-case, @def:amz-average-case) ile beklenen maliyet (@sec:amz-expected) gerekir. $H_n = 1 + \frac12 + \dots + \frac1n$ harmonik sayıları ve $H_n = \ln n + O(1)$ sınırı (@prop:harmonic-log) hızlı sıralamanın çözümlemesinde görünür.
