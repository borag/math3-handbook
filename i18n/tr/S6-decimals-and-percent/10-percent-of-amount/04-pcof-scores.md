---
title: Puanlar yüzde olarak
source: content/S6-decimals-and-percent/10-percent-of-amount/04-pcof-scores.md
source_hash: "0eba0e66"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eren ile Canan iki sınava giriyor. Canan birinci sınavda 20 sorudan 17 soruyu doğru yapıyor. Eren ikinci sınavda 25 sorudan 21 soruyu doğru yapıyor. Eren'in doğru sayısı daha fazla. Hangisi daha başarılı oldu?

## 20 üzerinden ve 25 üzerinden

İki sınavın soru sayısı farklı olduğu için puanları karşılaştırmak zordur. Her puanı yüzde olarak yazın. Böylece ikisi de 100 üzerinden olur. @fig:pcof-scores içindeki resme bakın.

::: figure fig:pcof-scores {fig=s6-pcof-scores width=0.95}
İki yüzlük kare. (a) 20 soruluk bir sınav için kare, 5 hücreli 20 bloğa bölünmüştür. 17 blok boyalıdır: 85 hücre. (b) 25 soruluk bir sınav için kare, 4 hücreli 25 bloğa bölünmüştür. 21 blok boyalıdır: 84 hücre.
:::

\(a) karesinde her soru 5 hücrelik bir bloktur, çünkü $100 \div 20 = 5$. Canan'ın 17 doğru cevabı $17 \times 5 = 85$ hücreyi doldurur. Yani Canan'ın puanı %85'tir. (b) karesinde her soru 4 hücrelik bir bloktur, çünkü $100 \div 25 = 4$. Eren'in 21 doğru cevabı $21 \times 4 = 84$ hücreyi doldurur. Yani Eren'in puanı %84'tür.

Canan'ın doğru sayısı daha az ama yüzdesi biraz daha yüksek. Sınavında soru sayısı daha az olduğu için her cevap sınavın daha büyük bir parçasını oluşturuyordu.

Kesirlerle de aynı şeyi bir denk kesirle yaparsınız (Bölüm 9):
$$\frac{17}{20} = \frac{17 \times 5}{20 \times 5} = \frac{85}{100} = 85\,\%, \qquad \frac{21}{25} = \frac{21 \times 4}{25 \times 4} = \frac{84}{100} = 84\,\%.$$

::: example ex:pcof-out-of (10 üzerinden ve 50 üzerinden)
Kim bir potaya 10 top atıyor ve 9 tanesi giriyor. Başka bir gün 50 top atıyor ve 43 tanesi giriyor. İki puanı da yüzde olarak yazın. Hangi gün daha iyi oynadı?

*Cevap.* $\frac{9}{10} = \frac{90}{100} = \%90$. $\frac{43}{50} = \frac{86}{100} = \%86$. Kim ilk gün %90 ile daha iyi oynadı.
:::

10, 20, 25 ya da 50 üzerinden bir puanı yüzde olarak yazmak için toplamın 100'ün içine kaç kez girdiğini bulun. Sonra puanı bu sayıyla çarpın.

| Üzerinden | 10 | 20 | 25 | 50 | 100 |
|---|---|---|---|---|---|
| Çarpılacak sayı | 10 | 5 | 4 | 2 | 1 |

::: pitfall pit:pcof-not-score (20 üzerinden 17, %17 değildir)
Eren, Canan'ın 20 üzerinden 17 olan puanının %17 olduğunu söylüyor. Ama %17, 100 üzerinden 17 demektir. Canan 20 sorudan 17'sini doğru yapmıştır ve bu sınavın büyük bölümüdür. Yüzde olarak bu %85'tir. Bir puan, ancak toplam 100 olduğunda yüzdedir.
:::

::: example ex:pcof-goal (Sınav için bir hedef)
Bir sınavda 20 soru var. Canan en az %80 puan almak istiyor. Kaç soruyu doğru yapmalı?

*Cevap.* 20 sorunun %80'ine ihtiyacı var. 20'nin %10'u 2'dir, bu yüzden %80 $8 \times 2 = 16$ eder. En az 16 soruyu doğru yapmalıdır. Kontrol edin: $\frac{16}{20} = \frac{80}{100} = \%80$.
:::

::: check chk:pcof-scores
1. 10 üzerinden 7, 20 üzerinden 13 ve 50 üzerinden 46 puanını yüzde olarak yazın.
2. Eren 25 üzerinden 18 alıyor. Kim 20 üzerinden 15 alıyor. Hangi çocuğun yüzdesi daha yüksek?
3. Bir sınavda 25 soru var. Kaç doğru cevap %100 verir? Kaç doğru cevap %40 verir?
:::
