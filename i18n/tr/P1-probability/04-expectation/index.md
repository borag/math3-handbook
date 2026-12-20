---
title: Beklenen değer
source: content/P1-probability/04-expectation/index.md
source_hash: "de4689eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir arkadaşınız size bir oyun öneriyor. Hilesiz bir zar atıyorsunuz ve arkadaşınız zarın gösterdiği sayı kadar avro ödüyor. Bir kez oynamak için ne kadar ödemelisiniz? Çok kez oynarsanız her yüz altı kabaca altıda bir kez gelir. Yani 600 turda yaklaşık $100 \cdot (1 + 2 + 3 + 4 + 5 + 6) = 2100$ avro kazanırsınız, bu da tur başına 3.5 avro eder. 3.5 avroluk bir fiyat adildir: uzun vadede iki taraf da kazanmaz. Christiaan Huygens böyle adil fiyatları 1657'de, olasılık üzerine basılan ilk kitapta hesapladı [@huygens1657].

3.5 sayısı, kazancın beklenen değeridir. Bu sayı, olası değerlerin ağırlıklı bir ortalamasıdır ve ağırlıklar olasılıklardır. @fig:exp-balance onu bir denge noktası olarak gösteriyor. Hafif bir çubuğun üzerinde her $x$ değerine bir $p(x)$ ağırlığı koyun. Çubuk, beklenen değerdeki bir desteğin üzerinde dengede durur, başka hiçbir yerde durmaz.

::: figure fig:exp-balance {fig=p1-expectation-balance width=1}
Ortalama bir denge noktası olarak. (a) Hilesiz bir zar: altı eşit ağırlık 3.5'te dengelenir. (b) 1'den 6'ya kadar yüzlere 0.05, 0.05, 0.1, 0.1, 0.2, 0.5 ağırlıkları konmuş hileli bir zar 4.85'te dengelenir. Üçgen desteği gösterir.
:::

Zarın altı değeri vardır ve ortalama sonlu bir toplamdır. İlgilendiğimiz rastgele niceliklerin çoğu bu kadar basit değildir. İlk turaya kadar yapılan atış sayısı herhangi bir pozitif tam sayı olabilir, bu yüzden beklenen değeri bir seridir. Bir otobüsün bekleme süresinin bir yoğunluğu vardır, bu yüzden beklenen değeri bir integraldir. Bazı rastgele niceliklerin hiç beklenen değeri yoktur: seri ya da integral ıraksar. 1738'den kalma bir oyun olan St Petersburg oyununun beklenen değeri sonsuzdur ve o dönemin en iyi matematikçilerini şaşırtmıştır [@bernoulli1738].

Bu bölüm beklenen değeri hesaplayabildiğimiz iki durumda tanımlar: kesikli rastgele değişkenler için toplam olarak, yoğunluğu olan rastgele değişkenler için integral olarak. Bütün rastgele değişkenleri kapsayan genel tanımı adlandırır ve onun her iki tanımla uyuştuğunu belirtir. Sonra beklenen değeri yararlı kılan kuralları ispatlar. Beklenen değer doğrusaldır ve $g(X)$'in beklenen değeri $X$'in dağılımından hesaplanabilir. Varyans, ortalama çevresindeki yayılımı ölçer. Markov ve Chebyshev eşitsizlikleri bir ortalamayı ve bir varyansı olasılıklar için sınırlara dönüştürür. Jensen eşitsizliği, dışbükey bir $g$ fonksiyonu için $g(\mathbb{E}[X])$ ile $\mathbb{E}[g(X)]$'i karşılaştırır. Sonda kuyruk formülü, bir beklenen değeri dağılım fonksiyonundan hesaplar ve St Petersburg oyununu açıklar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- kesikli bir rastgele değişkenin beklenen değerini toplam olarak hesaplamak ve onun var olup olmadığına mutlak yakınsaklıkla karar vermek;
- yoğunluğu olan bir rastgele değişkenin beklenen değerini integral olarak hesaplamak ve Cauchy dağılımının ortalamasının olmadığını göstermek;
- beklenen değerin genel tanımını alttan yaklaşımla ve “integrallenebilir” sözünün ne demek olduğunu açıklamak;
- doğrusallığı ve bilinçsiz istatistikçi kuralını, göstergelerle birlikte de, kullanmak;
- varyansları, standart sapmaları ve momentleri hesaplamak ve $\operatorname{Var}(X) = \mathbb{E}[X^2] - \mathbb{E}[X]^2$ eşitliğini kullanmak;
- Markov, Chebyshev ve Jensen eşitsizliklerini ispatlamak ve kullanmak;
- negatif olmayan değişkenlerin beklenen değerlerini kuyruklarından hesaplamak ve St Petersburg oyununu açıklamak.

## Ön koşullar

Bölüm 3'ten rastgele değişkenleri, dağılımlarını, dağılım fonksiyonlarını, olasılık kütle fonksiyonlarını ve yoğunlukları bilmeniz gerekir (@def:random-variable, @def:distribution-function, @def:pmf, @def:density). Bölüm 1'den aksiyomları ve olasılığın sürekliliğini bilmeniz gerekir (@thm:continuity-of-probability). Analiz dersinden serileri ve mutlak yakınsaklığı (@def:absolute-convergence, @prop:ser-rearrange-absolute), Riemann integralini ve has olmayan integralleri (N1, Bölüm 10, 11 ve 12) ve dışbükey fonksiyonları (@def:convex-function) bilmeniz gerekir.
