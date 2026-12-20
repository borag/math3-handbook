---
title: Alıştırmalar
source: content/S22-statistics/08-sampling-distributions/exercises.md
source_hash: "cac2fd7f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:sdi-name {level=1}
İtalik yazılmış her sayının bir parametre mi yoksa bir istatistik mi olduğunu söyleyin. (a) Bir okulun bütün 640 öğrencisinin *%35*'i okula otobüsle geliyor. (b) Onlardan 80 öğrencilik bir örneklemde ortalama yolculuk süresi *18.5* dakikadır. (c) Bir çiftlikten alınan 200 yumurtalık bir testte yumurtaların *%4*'ü kırıktı.
:::

::: exercise exr:sdi-phat {level=1}
Bir anket, rastgele seçilen 1500 yetişkine geçen ay bir kitap okuyup okumadıklarını soruyor ve 840 kişi evet diyor. Evreni, parametreyi ve istatistiği adlandırın ve $\hat{p}$ değerini hesaplayın.
:::

::: exercise exr:sdi-se-calc {level=1}
$p = 0.3$ için (a) $n = 100$, (b) $n = 400$ iken $\operatorname{SE}(\hat{p})$ değerini bulun. İki cevabı karekök kuralıyla karşılaştırın.
:::

::: exercise exr:sdi-se-mean {level=1}
Bir evrenin standart sapması $\sigma = 15$'tir. (a) 25, (b) 100 üyelik rastgele örneklemler için $\bar{x}$ değerinin standart hatasını bulun.
:::

::: exercise exr:sdi-four {level=1}
50 kişilik bir örneklem, $\hat{p}$ için 0.07 standart hata veriyor. Standart hatanın 0.035 olması için örneklem yaklaşık kaç kişi olmalıdır? 0.0175 olması için?
:::

::: exercise exr:sdi-var-sum {level=1}
$X$, $Y$ ve $Z$ rastgele değişkenleri bağımsızdır ve varyansları 1, 4 ve 4'tür. $X + Y + Z$ değişkeninin varyansını ve standart sapmasını bulun.
:::

::: exercise exr:sdi-exact-small {level=2}
$p = 0.2$ ve $n = 4$ olsun. $\hat{p}$ değerinin örnekleme dağılımını bir tablo olarak verin ve $E(\hat{p}) = 0.2$ olduğunu kontrol edin.
:::

::: exercise exr:sdi-four-rolls {level=2}
Hilesiz bir zarın 4 atışının ortalaması için beklenen değeri ve standart hatayı bulun. Sonucu @fig:sdi-dice içindeki resimle karşılaştırın.
:::

::: exercise exr:sdi-poll-normal {level=2}
Bir anket rastgele seçilen 400 seçmene soruluyor; bir partiyi destekleyenlerin gerçek oranı 0.5'tir. Anketin %55 ya da daha fazla vermesi olasılığını bulmak için normal eğriyi kullanın. $\Phi(2) \approx 0.977$ alın.
:::

::: exercise exr:sdi-bags {level=2}
Bir makine, ortalaması 500 g ve standart sapması 6 g olan pirinç torbaları dolduruyor. Bir denetçi rastgele 9 torbayı tartıyor ve ortalamalarını hesaplıyor. Ortalamanın standart hatasını bulun ve ortalamanın 497 g'ın altında olması olasılığını bulmak için normal eğriyi kullanın. $\Phi(1.5) \approx 0.933$ alın.
:::

::: exercise exr:sdi-rule {level=2}
10 başarı ve 10 başarısızlık kuralını kullanın. Bunlardan hangilerinde normal eğri $\hat{p}$ için iyi bir yaklaşımdır? (a) $n = 30$, $p = 0.2$. (b) $n = 200$, $p = 0.1$. (c) $n = 1000$, $p = 0.005$.
:::

::: exercise exr:sdi-total {level=2}
Bir çiftlikteki elmaların ortalama kütlesi 150 g, standart sapması 20 g'dır. Bir kutuda rastgele seçilmiş 25 elma var. Kutunun toplam kütlesinin beklenen değerini ve standart sapmasını bulun.
:::

::: exercise exr:sdi-town-country {level=2}
Bir anket, 20 000 seçmeni olan bir kasabada 1000 seçmene soruluyor. Bir başkası, 80 milyon seçmeni olan bir ülkede 1000 seçmene soruluyor. Her iki yerde de gerçek oran yaklaşık 0.5'tir. Hangi anketin standart hatası daha küçüktür? Açıklayın.
:::

::: exercise exr:sdi-margin {level=2}
Bir anket rastgele seçilen 2500 seçmene soruluyor ve gerçek oran 0.5'tir. $\operatorname{SE}(\hat{p})$ değerini bulun. Bu tür anketlerin yaklaşık %95'inde $\hat{p}$ hangi iki değer arasında kalır? Sonucu Kısım 5'teki 1000 seçmenlik anketle karşılaştırın.
:::

::: exercise exr:sdi-product-fail {level=3}
$X$, $-1$, 0 ve 1 değerlerini her biri $\frac13$ olasılıkla alsın ve $Y = X^2$ olsun. $E(XY) = E(X)E(Y)$ olduğunu ama $X$ ile $Y$ değişkenlerinin bağımsız olmadığını gösterin. Bu, @lem:sdi-product lemmasının karşıtı hakkında ne söylüyor?
:::

::: exercise exr:sdi-difference {level=3}
$X$ ve $Y$ sonlu sayıda değer alan bağımsız rastgele değişkenler olsun. $\operatorname{Var}(X - Y) = \operatorname{Var}(X) + \operatorname{Var}(Y)$ olduğunu ispatlayın.
:::

::: exercise exr:sdi-max-pq {level=3}
Her $p$ için $p(1 - p) \le \frac14$ olduğunu ve eşitliğin yalnızca $p = \frac12$ için sağlandığını ispatlayın. Buradan her $p$ için $\operatorname{SE}(\hat{p}) \le \frac{1}{2\sqrt{n}}$ olduğunu çıkarın.
:::

::: exercise exr:sdi-sample-size {level=3}
$p$ sayısının her değeri için $\operatorname{SE}(\hat{p}) \le 0.01$ olması için örneklem ne kadar büyük olmalıdır? @exr:sdi-max-pq alıştırmasını kullanın.
:::

::: exercise exr:sdi-two-groups {level=3}
İki bağımsız rastgele örneklemden biri $p_1$ ve $n_1$ olan bir evrenden $\hat{p}_1$ değerini, diğeri $p_2$ ve $n_2$ olan bir evrenden $\hat{p}_2$ değerini veriyor. $\hat{p}_1 - \hat{p}_2$ farkının standart sapmasının $\sqrt{\frac{p_1(1 - p_1)}{n_1} + \frac{p_2(1 - p_2)}{n_2}}$ olduğunu ispatlayın. Bunu $p_1 = 0.5$, $n_1 = 400$, $p_2 = 0.4$, $n_2 = 600$ için hesaplayın.
:::

::: exercise exr:sdi-sim-check {level=3}
@fig:sdi-simulate içinde $n = 25$ için simüle edilen 1000 $\hat{p}$ değerinin standart sapması 0.095'ti, ama @thm:sdi-proportion 0.098 veriyor. Bir yanlışlık mı var? Farkın nereden geldiğini ve 100 000 simüle örneklemle bu farka ne olacağını açıklayın.
:::

::: exercise exr:sdi-de-moivre {level=4 source=demoivre1756}
Hilesiz bir para 3600 kez atılıyor. (a) Tura sayısının beklenen değerini ve standart sapmasını bulun. (b) Tura sayısının 1770'ten 1830'a kadar olması olasılığını bulmak için normal eğriyi kullanın. (c) Bir bilgisayarla kesin binom olasılığını bulun ve karşılaştırın.
:::

::: exercise exr:sdi-without {level=4 source=freedman2007}
Bir evrenin $N \ge 2$ üyesi var ve bunlardan $M$ tanesi bir özelliğe sahip, yani $p = \frac{M}{N}$. Yerine koymadan rastgele 2 üye seçin ve $\hat{p}$ özelliğe sahip olanların oranı olsun. $E(\hat{p}) = p$ olduğunu ve şu eşitliği ispatlayın:
$$ \operatorname{Var}(\hat{p}) = \frac{p(1 - p)}{2} \cdot \frac{N - 2}{N - 1} . $$
$N$ büyük olduğunda bunun neden yerine koyarak seçimdeki $\frac{p(1 - p)}{2}$ değerine yakın olduğunu açıklayın.
:::

## Konuşalım

1. Bir zarın 25 atışının ortalamasının neden tek bir atıştan daha az değiştiğini bir arkadaşınıza kendi sözlerinizle açıklayın. “Örnekleme dağılımı” ve “standart hata” sözcüklerini kullanın.
2. 1000 kişilik bir anketin hatası küçük bir kasabada da büyük bir ülkede de yaklaşık aynıdır. Pek çok kişi buna inanmakta zorlanır. Onları nasıl ikna ederdiniz?
3. Proje. Her öğrenci on dakika boyunca okulun yakınında durur, geçen ilk 25 arabanın renklerini kaydeder ve beyaz arabaların oranını hesaplar. Sınıfın bütün oranlarını bir nokta grafiğine koyun. Bütün arabaların birlikte oranını $p$ olarak alın, $n = 25$ için $\operatorname{SE}(\hat{p})$ değerini hesaplayın ve nokta grafiğinin yayılımıyla karşılaştırın.
