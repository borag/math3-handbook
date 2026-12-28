---
title: Bir tablo ve üç test
source: content/P7-mathematical-statistics/06-delta-method/01-dlth-opening.md
source_hash: "408c8602"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir tedavi $20$ hastanın $12$'sine, kontrol ise $20$ hastanın $5$'ine yarar sağlıyor:

| | Başarı | Başarısızlık |
| --- | --- | --- |
| Tedavi | 12 | 8 |
| Kontrol | 5 | 15 |

İki başarı olasılığı $p_1$ ve $p_2$ eşit midir? Fisher'in kesin testinin p-değeri $0.054$'tür (@ex:umpt-table). P2'de iki istatistik daha vardır: Pearson'ın $X^2$'si ve [[likelihood-ratio-test|olabilirlik oranının]] logaritmasının iki katı olan $G$. Hipotez altında ortak olasılığın kestirimi $\frac{17}{40}$'tır, bu yüzden beklenen sayımlar her satırda $8.5$ ve $11.5$'tir. $O$ gözlenen, $E$ beklenen sayımlar olmak üzere şu sağlanır:
$$ \begin{aligned} X^2 &= \sum \frac{(O - E)^2}{E} = 3.5^2 \Big( \frac{2}{8.5} + \frac{2}{11.5} \Big) = 5.013 , \\ G &= 2 \sum O \ln \frac OE = 5.134 . \end{aligned} $$
Üçüncü bir test, bahis oranlarının oranının logaritmasının $\hat\beta = \ln \frac{12 \cdot 15}{8 \cdot 5} = 1.504$ kestiriminden başlar. Varyansının olağan kestirimi, sayımların terslerinin toplamı olan $0.475$'tir. Bu, $W = 1.504^2/0.475 = 4.763$ istatistiğini verir.

Her değer aynı dağılımla, $\chi^2_1$ ile karşılaştırılır. p-değerleri $0.025$, $0.023$ ve $0.029$'dur. Farklı istatistiklerin limit dağılımı neden aynıdır ve $1$ sayısı nereden gelir? Bir kestirimin bir fonksiyonunun, örneğin $\hat\beta$'nın, varyansı nedir?

## Bir eğri, üç uzaklık

Bahis oranlarının oranının logaritması için $\beta = \ln \frac{p_1 (1 - p_2)}{(1 - p_1) p_2}$ yazın. Her $\beta$ için, bu değeri veren bütün $(p_1, p_2)$ çiftleri üzerinden en büyük log-olabilirliği alın (@fig:dlth-three-tests). Bu eğrinin en yüksek noktası $\hat\beta$'dır, hipotez ise $\beta = 0$ noktasıdır. Aralarında üç uzaklık vardır:

- yüksekliklerin farkı, yani $\frac12 G$;
- standart hatası cinsinden $\hat\beta$ yatay uzaklığı; bunun karesi $W$'dir;
- eğrinin $0$'daki eğimi, hipotez altındaki standart sapması cinsinden. Eğim $12 - 8.5 = 3.5$, varyansı $2.44375$'tir ve $3.5^2/2.44375 = 5.013$ Pearson istatistiğidir.

Eğriliği doğru olan bir parabol için üç cevap uyuşurdu. En yüksek noktasının yakınında pürüzsüz bir eğri neredeyse bir paraboldür ve büyük bir örneklemde yalnızca kısa bir parça önemlidir. Kısım 6.6 bunu kesinleştirir. Serbestlik derecesi, hipotezin koyduğu koşulların sayısıdır, burada tek koşul olan $\beta = 0$.

## Bildiklerimiz

P2'de tek değişken için delta yöntemi vardır (@prop:sdist-delta-method). P2 üç sonucu tam bir ispat vermeden ifade eder: birkaç parametre için Wilks teoremi (@thm:hyt-wilks), Pearson istatistiğinin serbestlik derecesi (@prop:hyt-pearson-df) ve büyük örneklemlerde $F$ testi (@prop:nlm-large-sample). Bunları burada ispatlıyoruz.

Kısımları tek bir düşünce birleştirir. Karmaşık bir istatistik, bağımsız terimlerin bir ortalaması ya da böyle ortalamaların pürüzsüz bir fonksiyonu artı limitte yok olan bir hatadır. Ortalamaları bulur, hatayı sınırlar ve merkezî limit teoremini uygularız.

::: check chk:dlth-opening
1. Satırları $(10, 10)$ ve $(5, 15)$ olan bir tablo için $G$'yi hesaplayın.
2. Bir tablonun iki sütunu yer değiştiriyor. $X^2$, $G$ ve $W$'nin hangileri değişir?
3. Bir tablonun bir hücresinde sayım $0$'dır. Üç istatistikten hangisi tanımlı değildir?
:::
