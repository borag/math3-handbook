---
title: "Poisson süreçleri"
source: content/P4-stochastic-processes/05-poisson-processes/index.md
source_hash: "81f05029"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Clarke, güney Londra'nın $144$ kilometrekaresini, her biri bir kilometrekarenin dörtte biri olan $576$ kareye böldü. Her kareye isabet eden uçan bombaları saydı [@clarke1946]. $537$ isabet vardı, dolayısıyla bir kareye ortalama $\lambda = 537/576 \approx 0.9323$ isabet düşer. Tablo, sayıları $576 \, e^{-\lambda} \lambda^k / k!$ ile, yani ortalaması $\lambda$ olan Poisson dağılımının öngördüğü sayılarla karşılaştırır.

| isabet $k$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ ya da daha çok |
| --- | --- | --- | --- | --- | --- | --- |
| gözlenen kareler | $229$ | $211$ | $93$ | $35$ | $7$ | $1$ |
| öngörülen kareler | $226.74$ | $211.39$ | $98.54$ | $30.62$ | $7.14$ | $1.57$ |

::: figure fig:ppp-opening {fig=p4-ppp-opening width=1.0}
Güney Londra'nın $k$ isabet alan kareleri: Clarke'ın gözlediği ve ortalaması $0.9323$ olan Poisson dağılımının öngördüğü sayılar.
:::

Tek bir sayı, ortalama, altı sınıfı altı karelik bir hatayla öngörür (@fig:ppp-opening). Kareler Clarke'ın bir seçimidir ve bombalar onlardan habersizdir. Demek ki bir model yalnızca onun karelerinde değil, her bölgede Poisson dağılımlı bir sayı vermelidir. Her bölgede verilen bir ortalama için, bu özelliği taşıyan rastgele bir nokta kümesi var mıdır? Yalnız bir tane mi vardır? Bu bölüm doğru üzerinde, düzlemde ve her Polonya uzayı üzerinde iki soruya da evet yanıtını verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- σ-sonlu bir yoğunluğu verilen bir Poisson nokta sürecini kurmak ve simüle etmek;
- Poisson süreçlerini kısıtlamak, birleştirmek, dönüştürmek, seyreltmek ve işaretlemek ve yeni yoğunlukları bulmak;
- noktalar üzerinden bir toplamın ortalamasını, varyansını ve karakteristik fonksiyonunu hesaplamak;
- zamanla değişen bir hızı olayların tarihlerine uydurmak;
- bileşik Poisson süreçlerini Lévy süreçleri olarak betimlemek ve bir iflas olasılığını hesaplamak;
- Poisson sayılarını veri üzerinde sınamak ve sınamanın neyi açık bıraktığını söylemek.

## Ön koşullar

P1'den Poisson, üstel ve gama dağılımlarına (Bölüm 5 ve 6), N6'dan σ-sonlu ölçülere, görüntü ölçülerine, yakınsaklık teoremlerine ve Tonelli teoremine (Bölüm 2, 4, 6 ve 7) ihtiyacınız var. P3'ten bağımsızlığa, güçlü yasaya, karakteristik fonksiyonlara, çekirdeklere, durdurulmuş martingallere ve doğru üzerindeki Poisson sürecine (Bölüm 3, 4, 6, 9, 10 ve 12) ihtiyacınız var. Bu ciltteki Bölüm 1, bir sürecin sonlu boyutlu dağılımlarını ve bağımsız aileleri verir.
