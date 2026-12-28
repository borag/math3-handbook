---
title: "Ne kadar sürer ve hangi teklif?"
source: content/S20-sequences-and-series/05-geometric-sums/05-gsm-how-long.md
source_hash: "e3de0a44"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadar ödeme sayısını biliyorduk ve tutarı ya da ödemeyi buluyorduk. Soru çoğu zaman ters yönde gelir. Bir hedefe ulaşmak için kaç ay biriktirmeliyim? Karşılayabildiğim ödemeyle bir borcu geri ödemek ne kadar sürer? O zaman bilinmeyen $n$ bir üs olur ve bir [[logarithm]] gerekir.

## Ödeme sayısı

::: example ex:gsm-months-goal (Hedefe kaç ay)
Sara her ayın sonunda aylık %0.3 faizle 200 lira biriktiriyor. 20 000 liraya ilk ne zaman ulaşır?

@thm:gsm-annuity gereğince $n$ ay sonra elinde $200 \cdot \frac{1.003^n - 1}{0.003}$ lira olur. Bunu 20 000'e eşitleyin ve kuvveti yalnız bırakın:
$$ 1.003^n - 1 = \frac{20\,000 \cdot 0.003}{200} = 0.3, \qquad 1.003^n = 1.3. $$
S18'de yaptığımız gibi (@thm:xeq-solve) logaritma alın: $n = \frac{\log 1.3}{\log 1.003} \approx 87.6$. 87 ay sonra 19 848.03, 88 ay sonra 20 107.58 lirası olur. Demek ki hedefe 88. ödemeyle, 7 yıl 4 ay sonra ulaşır.
:::

Aynı adımlar bir borç için de işler. $P$ ödemesi biliniyorsa @thm:gsm-present, $n$ için bir denklem verir.

::: proposition prop:gsm-how-many (Kaç ödeme borcu bitirir)
Bir dönem için faiz oranı $i > 0$ olan bir $L$ borcu, dönem sonlarında yapılan $P$ ödemeleriyle geri ödeniyor.

1. $P \le iL$ ise borç hiçbir zaman $L$'nin altına düşmez.
2. $P > iL$ ise $n$ eşit ödeme, ancak ve ancak şu eşitlik doğruysa borcu bitirir:
$$ n = -\frac{\log\left(1 - \frac{iL}{P}\right)}{\log(1 + i)}. $$
:::

::: proof
1. Her dönemde borç önce kendisinin $i$ katı kadar artar. Borç en az $L$ ise bu faiz en az $iL \ge P$ olur, bu yüzden ödeme borcu önceki düzeyinin altına indirmez. Yani borç $L$ ya da daha fazla kalır.
2. @thm:gsm-present gereğince $n$ ödeme, ancak ve ancak $P \cdot \frac{1 - (1 + i)^{-n}}{i} = L$ ise borcu bitirir. Bu, $(1 + i)^{-n} = 1 - \frac{iL}{P}$ eşitliğini verir. $0 < iL < P$ olduğu için sağ taraf 0 ile 1 arasındadır, dolayısıyla logaritması vardır. Logaritma alın: $-n \log(1 + i) = \log\left(1 - \frac{iL}{P}\right)$, sonra $-\log(1 + i)$'ye bölün.
:::

Formüldeki $n$ nadiren doğal sayı çıkar. Yukarı yuvarlayın: son ödeme diğerlerinden küçük olur ve borcun kalanını öder.

::: example ex:gsm-card (Bir karttaki borç)
Tom'un aylık %1.5 faiz işleyen bir kredi kartında 3000 lira borcu var. İlk ayın faizi $0.015 \cdot 3000 = 45$ liradır.

Ayda 100 lira öderse $1 - \frac{45}{100} = 0.55$ olur ve $n = -\frac{\log 0.55}{\log 1.015} \approx 40.2$ bulunur. Yani 41 ödeme gerekir: 100 liralık 40 ödeme ve yaklaşık 15.49 liralık bir son ödeme. Ayda 60 lira öderse $n \approx 93.1$ olur, yani 94 ödeme gerekir, bu da neredeyse 8 yıl eder. Ayda 45 lira ya da daha az öderse borcu hiçbir zaman bitiremez.
:::

@fig:gsm-months her ödeme için ay sayısını gösteriyor. 45 liraya yakın yerde ay sayısı fırlar ve ödemedeki küçük bir değişiklik süreyi çok değiştirir. Faizden büyük her ödeme borcu azaltır ve borcu azaltan kısım $1 + i$ çarpanıyla büyür (@prop:gsm-principal). Bu yüzden faizden biraz büyük bir ödeme de borcu bitirir, ama ancak uzun bir süre sonra.

::: figure fig:gsm-months {fig=s20-gsm-months width=0.9}
Aylık %1.5 faizle 3000 liralık bir borcu bitirmek için gereken ay sayısı, aylık 50 lira ile 200 lira arasındaki ödemeler için. Kesikli çizgi bir ayın faizinde, yani 45 liradadır. 100 liralık ödemede 41 ay, 60 liralık ödemede 94 ay, 50 liralık ödemede 155 ay gerekir.
:::

::: pitfall pit:gsm-rate (Yanlış döneme ait bir oran)
6000 liralık bir kredi, faizi aylık eklenen yıllık %12 faizle, 12 aylık taksitle geri ödeniyor. Minh, @prop:gsm-payment önermesindeki formüle $i = 0.12$ ve $n = 12$ koyuyor ve 968.62 liralık bir ödeme buluyor. Oysa formülde $i$ bir dönemin oranıdır. Burada dönem bir aydır, yani $i = \frac{0.12}{12} = 0.01$ ve ödeme $\frac{6000 \cdot 0.01}{1 - 1.01^{-12}} \approx 533.09$ lira olur. Sonucun mantıklı olup olmadığına bakın: 968.62 liralık 12 ödeme, kredinin neredeyse iki katı olurdu. Faiz aylık eklendiğinde [[effective-rate|yıllık efektif faiz oranı]], $1.01^{12} - 1 \approx 0.1268$, yani yaklaşık $\%12.68$ olur; bu, %12'den fazladır.
:::

## Teklifleri karşılaştırmak

Sonra ödenen bir teklif, şimdi ödenen bir teklifle karşılaştırılmalıdır. Her tutarı tek bir zamana taşıyın ve toplamları karşılaştırın. Bugünkü değerler bunu yapar.

::: example ex:gsm-offers (Şimdi mi, sonra mı ödemeli?)
Bir arabanın fiyatı 1 800 000 lira. A teklifi: şimdi 1 800 000 lira ödemek. B teklifi: şimdi 500 000 lira ve sonraki 3 yılın her birinin sonunda 470 000 lira ödemek. Kim, yıllık %5 faizle para biriktirebiliyor ya da borç alabiliyor. Hangi teklif onun için daha ucuzdur?

B teklifinin bugünkü değeri $500\,000 + 470\,000 \cdot \frac{1 - 1.05^{-3}}{0.05} \approx 500\,000 + 1\,279\,926.57 = 1\,779\,926.57$ liradır. Bu, 1 800 000 liradan azdır, yani %5 faizle B teklifi daha ucuzdur. Oysa bu teklifte toplam olarak $500\,000 + 3 \cdot 470\,000 = 1\,910\,000$ lira ödenir.

Yıllık %3 faizle B teklifinin bugünkü değeri yaklaşık 1 829 447.34 liradır, bu yüzden A teklifi daha ucuzdur. Cevap orana bağlıdır.
:::

@fig:gsm-offers, B teklifinin bugünkü değerini %0 ile %10 arasındaki oranlar için gösteriyor. %0'da değer 1 910 000 liradır, yani ödemelerin düz toplamıdır. Oran büyüdükçe sonraki ödemeler şimdi daha az değer taşır ve eğri düşer. Eğri 1 800 000 lirayı yaklaşık %4.17'de keser. Bu oranın altında şimdi ödeyin, üstünde sonra ödeyin.

::: figure fig:gsm-offers {fig=s20-gsm-offers width=0.9}
B teklifinin bugünkü değeri (şimdi 500 000 lira ve 3 yılın her birinin sonunda 470 000 lira), oran yıllık %0 ile %10 arasında değişirken. Kesikli çizgi A teklifidir, yani şimdi 1 800 000 lira. Eğri onu yaklaşık %4.17'lik bir oranda keser.
:::

::: check chk:gsm-how-long
1. Aylık %1 faizli 5000 liralık bir borç, ayda 150 lira ile geri ödeniyor. Kaç ödeme gerekir?
2. Aylık %2 faizli 8000 liralık bir borç, ayda 150 lira ile geri ödeniyor. Ne olur?
3. A teklifi şimdi 10 000 lira. B teklifi sonraki 3 yılın her birinin sonunda 3600 lira. Yıllık %4 faizle hangi teklif daha ucuzdur?
:::
