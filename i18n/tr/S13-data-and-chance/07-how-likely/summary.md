---
title: Özet
source: content/S13-data-and-chance/07-how-likely/summary.md
source_hash: "3f4616f3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bölümün başında Leo, bir torbadaki üç rengin her birinin olabilirliğinin $\tfrac{1}{3}$ olduğunu söyledi. Ama torbada 3 kırmızı, 2 mavi ve 1 yeşil pul vardı. Altı pul eş olasılıklıdır, renkler ise değildir, bu yüzden $P(\text{kırmızı}) = \tfrac{3}{6} = \tfrac{1}{2}$ olur.
- Bir deneyin çıktıları, o deneyin bütün olası sonuçlarıdır. Hiçbir çıktının olabilirliği ötekinden daha fazla değilse çıktılar eş olasılıklı çıktılardır. Bir çarkı eşit parçalara bölün ve renkleri değil, torbadaki pulları sayın.
- Eş olasılıklı çıktılarda bir A olayının olasılığı, A içindeki çıktıların sayısının bütün çıktıların sayısına bölümüdür. Bu, parçanın bütüne oranıdır ve $P(A)$ diye yazarız. Kesir, ondalık gösterim ya da yüzde olarak verilebilir.
- Her çıktıyı eşit daha küçük çıktılara bölmek olasılığı değiştirmez (@prop:prb-finer).
- Her olasılık 0 ile 1 arasındadır. İmkânsız olayın olasılığı 0, kesin olayın olasılığı 1'dir (@thm:prb-zero-one).
- İki olasılığı karşılaştırmak için sayıları değil, kesirleri karşılaştırın.
- Tümleyen olay olan “değil A”, A içinde olmayan çıktıları içerir ve $P(\text{değil } A) = 1 - P(A)$ olur (@thm:prb-not).
- A ile B'nin ortak çıktısı yoksa $P(A \text{ veya } B) = P(A) + P(B)$ olur (@prop:prb-or).
- İki zarın on bir toplamı eş olasılıklı değildir. 36 ikiliyi kullanın: $P(\text{toplam } 7) = \tfrac{6}{36} = \tfrac{1}{6}$ ve $P(\text{toplam } 2) = \tfrac{1}{36}$.

## Semboller

- $P(A)$: A olayının olasılığı. A yerine olayı sözcüklerle de yazabiliriz, örneğin $P(\text{kırmızı})$.
