---
title: Yarı logaritmik grafikler
source: content/S18-exponentials-and-logarithms/10-half-lives/05-hlf-semi-log.md
source_hash: "e9f922b7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazı ölçümler üstel bir modele uyar mı? Sıradan bir grafikte noktalar bir eğri üzerinde bulunur ve birçok eğri birbirine benzer. Logaritma, üstel bir modelin eğrisini bir doğruya çevirir. Bir doğruyu tanımak ve ölçmek kolaydır.

## Doğru üzerindeki üstel veriler

::: proposition prop:hlf-straight (Üstel bir modelin logaritması)
$a > 0$ ve $b > 0$ olmak üzere $Q(t) = a \cdot b^t$ olsun. O zaman her $t$ için şu eşitlik geçerlidir:
$$ \log Q(t) = \log a + t \log b, $$
yani $(t, \log Q(t))$ noktaları eğimi $m = \log b$ ve y-keseni $c = \log a$ olan doğru üzerinde bulunur. Tersine, her $t$ için $\log Q(t) = m t + c$ ise $Q(t) = 10^c \cdot \left(10^m\right)^t$ olur.
:::

::: proof
Çarpım kuralı ve kuvvet kuralı ile (@thm:logl-product, @thm:logl-power), $\log\left(a \, b^t\right) = \log a + \log b^t = \log a + t \log b$ olur. Tersine, $\log Q(t) = mt + c$ ise [[common-logarithm|onluk logaritmanın]] tanımı gereğince $Q(t) = 10^{mt + c} = 10^c \cdot 10^{mt} = 10^c \cdot \left(10^m\right)^t$ olur. Bunun için üs kurallarını kullandık (@thm:rexp-laws).
:::

@fig:hlf-semilog-pair, $Q(t) = 50 \cdot 1.5^t$ modelini iki kez gösteriyor. Solda düşey eksen $Q$ değerini taşır ve grafik bir eğridir. Sağda düşey eksen $\log Q$ değerini taşır ve grafik, eğimi $\log 1.5 \approx 0.176$ olan bir doğrudur.

::: figure fig:hlf-semilog-pair {fig=s18-hlf-semilog-pair width=0.9}
(a) $Q(t) = 50 \cdot 1.5^t$ modelinin $t = 0, 1, \ldots, 8$ için noktaları, sıradan bir grafikte. (b) Aynı noktalar, yükseklik olarak $\log Q$ alınarak. Noktalar $y = 1.699 + 0.176\,t$ doğrusu üzerindedir.
:::

## Yarı logaritmik kâğıt

Özel bir düşey ölçeği olan kâğıt, her $\log Q$ değerini hesaplamaktan bizi kurtarır.

::: definition def:hlf-semi-log-graph (Yarı logaritmik grafik)
$Q$ değerli noktayı $\log Q$ yüksekliğine koyan ama ekseni $Q$ değerleriyle işaretleyen grafiğe **yarı logaritmik grafik** denir. Yatay eksen eşit aralıklı, bildiğimiz ölçekle çizilir. Bu ızgaralı kâğıda yarı logaritmik kâğıt denir.
:::

Yarı logaritmik bir grafikte 1, 10, 100 ve 1000 işaretleri eşit uzaklıklardadır, çünkü logaritmaları 0, 1, 2 ve 3'tür (@fig:hlf-semilog-paper). Düşey eksende 1 birimlik (1'den 10'a kadar olan uzunluktaki) her adım değeri 10 ile, $\log 2 \approx 0.301$ birimlik her adım ise 2 ile çarpar.

::: figure fig:hlf-semilog-paper {fig=s18-hlf-semilog-paper width=0.65}
1'den 1000'e kadar değerler için yarı logaritmik kâğıt. Izgara çizgileri $1, 2, \ldots, 9, 10, 20, \ldots$ değerlerindedir ve kalın çizilmiş 1, 10, 100 ve 1000 çizgileri eşit uzaklıklardadır. Noktalar, her saat ikiye katlanan, 3 hücreden 768 hücreye giden bir kültürdür. Noktalar, her saat $\log 2$ yükselen bir doğru üzerindedir.
:::

@prop:hlf-straight gereğince, yarı logaritmik grafikteki doğrunun eğimi büyüme çarpanını verir: $b = 10^m$. $\log 2$ kadar yükseliş bir ikiye katlanmadır, bu yüzden ikiye katlanma süresini ve yarı ömrü eğimden okuruz:
$$ T = \frac{\log 2}{m} \ \text{ eğer } m > 0, \qquad H = \frac{\log 2}{-m} \ \text{ eğer } m < 0. $$

::: pitfall pit:hlf-no-zero (Yarı logaritmik eksende 0 yoktur)
Yarı logaritmik bir eksende 0 için de negatif sayılar için de işaret yoktur. Bunların logaritması yoktur. Bir ölçüm 0 ise onu yarı logaritmik kâğıda çizemeyiz ve üstel bir model buna uymaz.
:::

## Verilere model uydurmak

Gerçek veriler bir doğrunun tam üzerinde bulunmaz. Yarı logaritmik grafikte noktalardan geçen bir [[trend-line|eğilim doğrusu]] çizeriz, sonra modeli bu doğrudan okuruz.

::: example ex:hlf-dice (Zarlarla bir yarı ömür)
Bir sınıf 200 zar atıyor. Her atıştan sonra 6 gelen zarları ayırıyor ve kalanları yeniden atıyor. $n = 0, 1, \ldots, 12$ atışlarından sonraki sayılar 200, 166, 141, 118, 99, 80, 69, 57, 45, 38, 33, 26 ve 21'dir. Bir model ve yarı ömrü bulun.

@fig:hlf-dice sayıları yarı logaritmik bir grafikte gösteriyor. Noktalar bir doğrunun yakınındadır, bu yüzden üstel bir model uyar. Gözle çizilen doğrunun iki noktası $(0, \log 200) = (0, 2.30)$ ve $(12, 1.33)$'tür. Eğim $m = \frac{1.33 - 2.30}{12} \approx -0.081$ olur, bu yüzden $b = 10^{-0.081} \approx 0.830$ ve $N(n) \approx 200 \cdot 0.830^n$ bulunur. Yarı ömür $H = \frac{0.301}{0.081} \approx 3.7$ atıştır.
:::

::: figure fig:hlf-dice {fig=s18-hlf-dice width=0.7}
@ex:hlf-dice örneğindeki zar sayıları, yarı logaritmik bir grafikte ve gözle çizilmiş eğilim doğrusuyla. Doğru yaklaşık 3.7 atışta $\log 2$ düşer, bu yüzden zar sayısı her 3.7 atışta yarıya iner.
:::

Her zar $\frac16$ olasılıkla 6 gösterir, bu yüzden her atıştan sonra zarların $\frac56$ kadarının kalmasını bekleriz. Teori $b = \frac56 \approx 0.833$ ve $H = \frac{\log 2}{\log 1.2} \approx 3.80$ atış verir. Bunlar ölçülen değerlere yakındır.

::: remark rem:hlf-not-straight (Noktalar eğrildiğinde)
Yarı logaritmik bir grafikte noktalar eğriliyorsa model üstel değildir. $Q = 10 + 5t$ doğrusal büyümesi, yarı logaritmik grafikte gittikçe daha yavaş yükselen (eğimi azalan) bir eğri verir, çünkü 5'lik her artış, bir öncekinden daha küçük bir çarpana karşılık gelir. Bölüm 11 yatay ekseni de logaritmik bir ölçeğe koyar.
:::

::: check chk:hlf-semi-log
1. Yarı logaritmik kâğıtta 1 ile 10 çizgileri arasındaki uzaklığı 1 birim alalım. 3 çizgisi, 1 çizgisinden kaç birim yukarıdadır? Ya 30 çizgisi?
2. Yarı logaritmik bir grafikteki bir doğru, $Q$ değerleriyle $(0, 40)$ ve $(5, 640)$ noktalarından geçiyor. Modeli ve ikiye katlanma süresini bulun.
3. Bir veri kümesinin $(t, \log Q)$ noktaları $y = 3 - 0.15\,t$ doğrusu üzerinde bulunuyor. Modeli ve yarı ömrü bulun.
4. $Q = 2^t + 100$ eğrisi yarı logaritmik grafikte neden bir doğru vermez?
:::
