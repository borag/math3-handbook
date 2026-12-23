---
title: "Entropi ve Kolmogorov-Sinai teoremi"
source: content/N16-ergodic-theory/08-entropy/index.md
source_hash: "bec9db57"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hilesiz bir para, her birinin olasılığı $\frac12$ olan iki sonuç verir; hilesiz, üç yüzlü bir para ise her birinin olasılığı $\frac13$ olan üç sonuç verir. İki paradan birini zamanın iki yönünde de sonsuza kadar atın. Bu, ölçü koruyan iki sistem verir. Bunlar, noktalarının adları farklı olan aynı sistem midir? Ergodiklik, karıştırma ve spektrum ikisi için de aynı cevabı verir. Bu bölümde her sistem bir sayı daha alır: entropisi. Bu, bir adımın ortalama bilgisidir: burada $\log 2$ ve $\log 3$. Demek ki iki sistem farklıdır.

Bu sayı bundan fazlasını yapar. Olasılıkları $0.9$ ve $0.1$ olan hileli bir para için kütlenin hemen hemen tamamı, @fig:kse-opening içindeki resmin gösterdiği gibi, kelimelerin küçük bir kısmı üzerindedir. Entropi, bu kelimelerin sayısının büyüme hızıdır. Aynı zamanda, bir kelimenin geri gelmesi için gereken zamanın büyüme hızıdır. Bir aralığın bir dönüşümü için entropi, eğimin logaritmasının ortalamasıdır. Kompakt bir uzayın sürekli bir dönüşümü için değişmez ölçülerin entropilerinin supremumu, topolojik entropidir.

::: figure fig:kse-opening {fig=n16-kse-opening width=0.85}
İki para için, kütlenin yüzde $99$'unu taşıyan $n$ uzunluğundaki kelimelerin sayısı, logaritmik ölçekte. Kesikli çizginin eğimi, ikinci paranın entropisinin verdiği eğimdir: sembol başına $0.469$ bit.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bölüntülerin entropisi ve koşullu entropisiyle hesap yapmak;
- bir sistemin bir üretecini bulmak ve kaydırmaların, dönmelerin, simidin otomorfizmalarının ve aralık dönüşümlerinin entropisini hesaplamak;
- Kolmogorov ve Sinai teoremini ve Shannon, McMillan ve Breiman teoremini ispatlamak;
- entropiyi tek bir uzun diziden kestirmek ve kestirimin nerede yanıldığını söylemek;
- varyasyon ilkesini ispatlamak ve sonlu tipte bir alt kaydırmanın maksimal entropili ölçüsünü bulmak.

## Ön koşullar

Bu ciltten sistemlere, çarpanlara ve kaydırmalara (@def:mps-system, @def:mps-factor, @def:mps-bernoulli, @def:mps-markov), doğal genişlemeye (@thm:mps-natural-extension), Kac teoremine (@thm:prc-kac) ve Fekete lemmasına (@lem:bkh-fekete) ihtiyacınız var. Ayrıca noktasal ergodik teoreme (@thm:bkh-birkhoff) ve değişmez ölçülerin $M(X, T)$ kümesine (@prop:uqe-set) ihtiyacınız var. P3'ten koşullu beklenen değerlere (@thm:cexp-existence-l1, @thm:cexp-properties) ve Lévy'nin yukarı doğru teoremine (@thm:mconv-levy-upward) ihtiyacınız var. Kısım 8.9, N10'un topolojik entropisini kullanır (@def:chao-entropy).

Bu bölümde $\log$ doğal logaritmadır ve $0 \log 0 = 0$'dır. Bit cinsinden bir entropi, $\log 2$'ye bölünmüş entropidir. Aksini söylemedikçe $T$ dönüşümü tersinir olmayabilir.
