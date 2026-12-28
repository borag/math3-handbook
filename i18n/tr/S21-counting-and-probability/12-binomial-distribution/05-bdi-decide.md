---
title: "Madenî para hilesiz mi?"
source: content/S21-counting-and-probability/12-binomial-distribution/05-bdi-decide.md
source_hash: "b00240d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir arkadaşınız size bir madenî para gösteriyor ve onu 20 kez atıyor. Para 16 kez tura geliyor. Para hilesiz mi? Hilesiz bir para 20 atışta 16 tura gösterebilir, hileli bir para da 10 tura gösterebilir. Bu yüzden hiçbir sonuç kesin bir şey ispatlamaz. Ama binom dağılımı, para hilesizse bir sonucun ne kadar şaşırtıcı olduğunu söyler. Bu kısım bu türden bir gerekçeye ilk kez bakar. S22 bunu kesin hâle getirir.

## Bir sonuç ne kadar şaşırtıcı

Paranın hilesiz olduğunu varsayın. O zaman 20 atıştaki tura sayısı $X$, ortalaması 10 ve standart sapması $\sqrt{5} \approx 2.24$ olan $\operatorname{Bin}(20, \frac{1}{2})$ dağılımına sahiptir. 16 sonucu ortalamanın 6 üstündedir. Tam olarak 16 tura gelme olasılığını sormayız, çünkü her tek değer düşük olasılıklıdır. Ortalamaya uzaklığı en az 16'nınki kadar olan bir sonucun olasılığını sorarız:
$$ \begin{aligned} P(X \ge 16) &= \frac{\binom{20}{16} + \binom{20}{17} + \binom{20}{18} + \binom{20}{19} + \binom{20}{20}}{2^{20}} \\ &= \frac{4845 + 1140 + 190 + 20 + 1}{1\,048\,576} = \frac{6196}{1\,048\,576} \approx 0.0059. \end{aligned} $$
Yazı lehine olan bir para, tura lehine olan bir para kadar şüphelidir. @sec:bdi-shape kısmındaki simetriye göre $P(X \le 4)$ de yaklaşık 0.0059'dur. Böylece hilesiz bir para, 10'a uzaklığı en az 16'nınki kadar olan bir sonucu yaklaşık 0.012 olasılıkla verir. Bu, 20 atışlık yaklaşık 85 seriden birine denk gelir. @fig:bdi-tail bu sonuçları gösterir.

::: figure fig:bdi-tail {fig=s21-bdi-tail width=0.85}
Hilesiz bir paranın 20 atışındaki tura sayısının $\operatorname{Bin}(20, \frac{1}{2})$ dağılımı. Koyu sütunlar, ortalama 10'dan en az 6 uzak olan sonuçlardır: 0-4 tura ve 16-20 tura. Birlikte olasılıkları yaklaşık 0.012'dir.
:::

Şimdi 16 turayı açıklamanın iki yolu var. Ya para hilesizdir ve nadir bir şey olmuştur, ya da para hilesiz değildir. 0.012 olasılığı küçüktür, bu yüzden çoğu kişi paranın hilesiz olduğundan şüphe eder. 13 turalık bir sonuçla karşılaştırın. O zaman $P(X \ge 13) \approx 0.13$ olur, öbür taraf da hesaba katılırsa yaklaşık 0.26 olur. Böyle bir sonuç, hilesiz bir parayla dört seriden yaklaşık birinde çıkar, bu yüzden şüphe için iyi bir neden vermez.

::: example ex:bdi-die (Altıyı seven bir zar)
Bir oyuncu bir zarı 30 kez atıyor ve 10 altı elde ediyor. Zar hilesizse altı gelme sayısı, ortalaması 5 ve standart sapması $\sqrt{30 \cdot \frac{1}{6} \cdot \frac{5}{6}} \approx 2.04$ olan $\operatorname{Bin}(30, \frac{1}{6})$ dağılımına sahiptir. Formüldeki toplam $P(X \ge 10) \approx 0.020$ verir. Yani hilesiz bir zar, 10 ya da daha fazla altıyı yaklaşık 50 seriden birinde verir. Bu, zardan şüphe etmek için bir neden verir. Burada yalnızca çok fazla altı gelmesini sorarız, çünkü oyuncu zarın altıyı sevdiğini söylüyor.
:::

::: example ex:bdi-arbuthnot (Londra'da erkek ve kız çocuklar)
1710'da John Arbuthnot, 1629'dan 1710'a kadar 82 yıl için Londra'daki doğum kayıtlarına baktı. Her yıl kızlardan fazla erkek doğmuştu [@arbuthnot1710]. Her yılın, birbirinden bağımsız olarak, $\frac{1}{2}$ olasılıkla daha fazla erkek içerdiğini varsayın. O zaman daha fazla erkek olan yıl sayısı $\operatorname{Bin}(82, \frac{1}{2})$ dağılımına sahiptir ve 82 böyle yılın olasılığı şudur:
$$ \left(\frac{1}{2}\right)^{82} \approx 2 \cdot 10^{-25}. $$
Arbuthnot, kayıtları rastlantının açıklayamayacağı sonucuna vardı. Bu gerekçe belki de ilk anlamlılık testidir [@oconnor2005ar].
:::

## Olasılık ne söyler

Para için bulduğumuz 0.012 sayısı, Bölüm 8'in diliyle bir [[conditional-probability-school|koşullu olasılıktır]]. Paranın hilesiz olduğu verildiğinde, ortalamadan bu kadar uzak bir sonucun olasılığıdır. Sonuç verildiğinde paranın hilesiz olma olasılığı değildir. Bu ikinci olasılığı bulmak için Bölüm 10'daki Bayes kuralına ve atışlardan önce hilesiz bir paranın olasılığına ihtiyacınız vardır.

S22 bu gerekçeyi, kuralı önceden belirlenmiş bir teste dönüştürür. Yaygın bir kural, olasılık 0.05'ten küçük olduğunda iddiadan şüphe eder. S22 ayrıca yanlış karar riskini iki yönde de ölçer.

::: pitfall pit:bdi-proof (Büyük bir olasılık ispat değildir)
20 atış 11 tura verirse sonuç ortalamaya yakındır ve paradan şüphe etmek için neden vermez. Ama paranın hilesiz olduğunu ispatlamaz. $p = 0.55$ olan bir para, 10, 11 ya da 12 turayı yaklaşık hilesiz bir para kadar sık verir. Az sayıda atış bu paraları ayırt edemez. $\frac{1}{2}$ ile arasındaki küçük bir farkı görmek için, @sec:bdi-mean kısmındaki $\sqrt{\frac{p(1 - p)}{n}}$ standart sapmasının gösterdiği gibi, çok sayıda atışa ihtiyacınız vardır.
:::

::: check chk:bdi-decide
1. Bir para 20 atışta 15 tura veriyor. Hilesiz bir para için, 10'dan her iki yönde en az bu kadar uzak bir sonucun olasılığını bulmak için $P(X \ge 15) \approx 0.021$ değerini kullanın. Paradan şüphe ediyor musunuz?
2. Bir para 10 atışta 7 tura veriyor. Hilesiz bir para için $P(X \ge 7)$ değerini bulun. Paradan şüphe ediyor musunuz?
3. $P(X = 16)$ yerine neden $P(X \ge 16)$ hesapladığımızı kendi sözlerinizle açıklayın.
4. Bir makine cıvata üretiyor ve cıvataların $\%5$'i bozuk. 20 cıvatalık bir örneklemde 4 tanesi bozuk. Makine iddia edildiği gibi çalışıyorsa en az 4 bozuk cıvata olma olasılığını bulun.
:::
