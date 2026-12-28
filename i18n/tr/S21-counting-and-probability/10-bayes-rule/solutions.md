---
title: Çözümler
source: content/S21-counting-and-probability/10-bayes-rule/solutions.md
source_hash: "2142ee95"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bay-test
1. Yanlış pozitif oranı $1 - 0.9 = 0.1$, yani $\%10$'dur.
2. 10 000 kişiden 500'ü hastadır: 400'ünün sonucu pozitif, 100'ünün sonucu negatiftir. Diğer 9500 kişi sağlıklıdır: 950'sinin sonucu pozitif, 8550'sinin sonucu negatiftir. Toplamda 1350 sonuç pozitif, 8650 sonuç negatiftir.
3. $P(I \mid T) = \frac{400}{1350} = \frac{8}{27} \approx 0.30$ ve $P(I \mid T^{c}) = \frac{100}{8650} = \frac{2}{173} \approx 0.012$.
:::

::: answer chk:bay-rule
1. $P(B) = 0.7 \cdot 0.2 + 0.1 \cdot 0.8 = 0.22$ ve $P(A \mid B) = \frac{0.14}{0.22} = \frac{7}{11}$.
2. $\frac{0.99 \cdot 0.01}{0.99 \cdot 0.01 + 0.01 \cdot 0.99} = \frac{1}{2}$. Bu kadar iyi bir testle bile pozitif bir sonuç yalnızca yarı yarıya bir şans verir.
3. Paydadaki $0.05 \cdot 0.99 = 0.0495$ terimi, yani “sağlıklı”dan “pozitif”e giden yol.
:::

::: answer chk:bay-causes
1. $P(\text{arızalı değil}) = 1 - 0.021 = 0.979$ ve 3 numaralı fabrikadan geçen yolun olasılığı $0.2 \cdot 0.95 = 0.19$'dur. Yani cevap $\frac{0.19}{0.979} = \frac{190}{979} \approx 0.19$'dur.
2. Her kutunun olasılığı $\frac{1}{3}$ olur ve $P(\text{altın} \mid \text{kutu } 1) = 1$, $P(\text{altın} \mid \text{kutu } 2) = \frac{1}{2}$, $P(\text{altın} \mid \text{kutu } 3) = 0$. Öbür para ancak ve ancak seçilen kutu 1 numaralı kutuysa altındır ve $P(\text{kutu } 1 \mid \text{altın}) = \frac{\frac{1}{3}}{\frac{1}{3} + \frac{1}{6}} = \frac{2}{3}$.
3. $P(H \mid C_1) = \frac{1}{3}$, $P(H \mid C_2) = P(H \mid C_3) = \frac{1}{2}$ ve $P(H \mid C_4) = 0$. Payda $\frac{1}{4} \left( \frac{1}{3} + \frac{1}{2} + \frac{1}{2} \right) = \frac{1}{3}$ olur. Yani $P(C_1 \mid H) = \frac{1}{4}$ ve $P(C_2 \mid H) = \frac{3}{8}$.
:::

::: answer chk:bay-update
1. Bahis oranları 1'e 4 ve 9'a 1'dir. 3'e 7 bahis oranı $\frac{3}{10}$ olasılığını verir.
2. Pozitif sonuç için $\frac{0.8}{0.1} = 8$. Negatif sonuç için $\frac{0.2}{0.9} = \frac{2}{9}$.
3. Önceki bahis oranı 5'e 95, yani $\frac{1}{19}$ olur. İki pozitif sonuçtan sonra $\frac{1}{19} \cdot 8 \cdot 8 = \frac{64}{19}$ olur, dolayısıyla olasılık $\frac{64}{83} \approx 0.77$'dir.
:::

## Alıştırmalar

::: solution exr:bay-table
10 000 kişiden 200'ü hastadır: 190'ı pozitif, 10'u negatif. 9800 sağlıklı kişiden 980'i pozitif, 8820'si negatiftir. Yani $P(I \mid T) = \frac{190}{190 + 980} = \frac{19}{117} \approx 0.16$ ve $P(I \mid T^{c}) = \frac{10}{10 + 8820} = \frac{1}{883} \approx 0.0011$.
:::

::: solution exr:bay-formula
$P(B) = 0.6 \cdot 0.3 + 0.2 \cdot 0.7 = 0.32$. $P(A \mid B) = \frac{0.18}{0.32} = \frac{9}{16}$. Ayrıca $P(B^{c}) = 0.68$ ve $P(B^{c} \mid A) \cdot P(A) = 0.4 \cdot 0.3 = 0.12$, dolayısıyla $P(A \mid B^{c}) = \frac{0.12}{0.68} = \frac{3}{17}$.
:::

::: solution exr:bay-words
Duyarlılık $\%85$, özgüllük $\%92$ ve temel oran $\%0.3$'tür. O zaman şu sonuç çıkar:
$$ P(I \mid T) = \frac{0.85 \cdot 0.003}{0.85 \cdot 0.003 + 0.08 \cdot 0.997} = \frac{0.00255}{0.08231} \approx 0.031. $$
Pozitif sonuçların yaklaşık 100'de 3'ü kanser olan kişilerden gelir.
:::

::: solution exr:bay-odds-convert
$\frac{1}{2}$ olasılığı 1'e 1, $\frac{3}{4}$ olasılığı 3'e 1 ve $0.01$ olasılığı 1'e 99 bahis oranını verir. 1'e 4 bahis oranı $\frac{1}{5}$, 5'e 2 bahis oranı $\frac{5}{7}$ olasılığını verir.
:::

::: solution exr:bay-bags
$P(\text{kırmızı} \mid A) = \frac{3}{5}$ ve $P(\text{kırmızı} \mid B) = \frac{1}{5}$ olur, her torbanın olasılığı $\frac{1}{2}$'dir. Yani $P(A \mid \text{kırmızı}) = \frac{\frac{3}{10}}{\frac{3}{10} + \frac{1}{10}} = \frac{3}{4}$.
:::

::: solution exr:bay-forecast
$\frac{0.9 \cdot 0.2}{0.9 \cdot 0.2 + 0.1 \cdot 0.8} = \frac{0.18}{0.26} = \frac{9}{13} \approx 0.69$.
:::

::: solution exr:bay-machines
“Kusurlu”ya giden yollar $0.25 \cdot 0.05 = 0.0125$, $0.35 \cdot 0.04 = 0.014$ ve $0.40 \cdot 0.02 = 0.008$'dir; toplamları $0.0345$'tir. Yani olasılıklar $\frac{125}{345} = \frac{25}{69} \approx 0.36$, $\frac{140}{345} = \frac{28}{69} \approx 0.41$ ve $\frac{80}{345} = \frac{16}{69} \approx 0.23$'tür.
:::

::: solution exr:bay-clinic
(a) 10 kişi; @ex:bay-table örneğindeki tablodan. (b) Klinikteki 10 000 kişiden 3000'i hastadır: 2700'ü pozitif, 300'ü negatif. 7000 sağlıklı kişiden 350'si pozitif, 6650'si negatiftir. Yani $P(I \mid T) = \frac{2700}{3050} = \frac{54}{61} \approx 0.89$ ve $P(I \mid T^{c}) = \frac{300}{6950} = \frac{6}{139} \approx 0.043$. Klinikte pozitif bir sonuç çok daha fazla anlam taşır, negatif bir sonuç ise daha az anlam taşır.
:::

::: solution exr:bay-rare
$$ P(I \mid T) = \frac{0.99 \cdot 0.0001}{0.99 \cdot 0.0001 + 0.01 \cdot 0.9999} = \frac{99}{99 + 9999} = \frac{99}{10\,098} = \frac{1}{102}. $$
Doğal sayıları elde etmek için payı ve paydayı $10^6$ ile çarpın.
:::

::: solution exr:bay-taxi
$M$ “taksi maviydi”, $S$ “tanık mavi diyor” olsun. O zaman $P(S \mid M) = 0.8$ ve $P(S \mid M^{c}) = 0.2$'dir. Yani $P(M \mid S) = \frac{0.8 \cdot 0.15}{0.8 \cdot 0.15 + 0.2 \cdot 0.85} = \frac{0.12}{0.29} = \frac{12}{29} \approx 0.41$. Tanık 100 denemenin 80'inde doğru söylese de taksinin yeşil olması daha olasıdır.
:::

::: solution exr:bay-what-specificity
(a) $P(I \mid T) \ge \frac{1}{2}$, “hasta”dan geçen yolun en az “sağlıklı”dan geçen yol kadar olması demektir: $s \cdot 0.01 \ge 0.05 \cdot 0.99 = 0.0495$. Bunun için $s \ge 4.95$ gerekir ama $s \le 1$ olur. (b) Yanlış pozitif oranına $f$ deyin. $0.9 \cdot 0.01 \ge f \cdot 0.99$ olmalıdır, yani $f \le \frac{0.009}{0.99} = \frac{1}{110}$. Özgüllük en az $\frac{109}{110} \approx \%99.1$ olmalıdır.
:::

::: solution exr:bay-plus-minus
Önceki bahis oranı $\frac{1}{19}$ olur. Olabilirlik oranları pozitif sonuç için 8, negatif sonuç için $\frac{2}{9}$ olur. Yani sonraki bahis oranı $\frac{1}{19} \cdot 8 \cdot \frac{2}{9} = \frac{16}{171}$ ve olasılık $\frac{16}{187} \approx 0.086$'dır.
:::

::: solution exr:bay-four-doors
Değiştirerek yalnızca araba 1 numaralı kapının arkasındaysa kaybedersiniz; bunun olasılığı $\frac{1}{4}$ olur. Diğer her durumda sunucu arabayı son kapalı kapının arkasında bırakmak zorundadır. Yani değiştirmek $\frac{3}{4}$ olasılıkla kazandırır. Bayes kuralıyla: sunucu 4 numaralı kapıyı kapalı bıraksın. O zaman $P(H \mid C_1) = \frac{1}{3}$, $P(H \mid C_4) = 1$ ve $P(H \mid C_2) = P(H \mid C_3) = 0$, dolayısıyla $P(C_4 \mid H) = \frac{\frac{1}{4}}{\frac{1}{12} + \frac{1}{4}} = \frac{3}{4}$.
:::

::: hint exr:bay-raise
\(a) için payların toplamı paydayı verir. (b) için @thm:cnd-swap teoremindeki eşitliği $P(A_j) \cdot P(B)$'ye bölün.
:::

::: solution exr:bay-raise
(a) $k$ cevabın paydası aynıdır ve payları toplamı $P(B \mid A_1) P(A_1) + \dots + P(B \mid A_k) P(A_k)$ eder; bu da paydanın kendisidir. Yani toplam 1'dir. (b) @thm:cnd-swap gereğince $\frac{P(A_j \mid B)}{P(A_j)} = \frac{P(B \mid A_j)}{P(B)}$. Sol taraf, ancak ve ancak sağ taraf 1'den büyükse 1'den büyüktür. Yani $B$ kanıtı, bir nedeni ancak ve ancak o neden $B$'yi ortalamadan daha olası yapıyorsa daha olası kılar.
:::

::: hint exr:bay-order
@thm:bay-odds teoremini iki kez kullanın ve $L_1 L_2 = L_2 L_1$ olduğuna dikkat edin. İkili için bağımsızlığı kullanarak $P(T_1 \cap T_2 \mid I) = P(T_1 \mid I) \cdot P(T_2 \mid I)$ yazın.
:::

::: solution exr:bay-order
Önceki bahis oranına $o$ deyin. Önce test 1, sonra test 2 sırasında @thm:bay-odds ilk sonuçtan sonra $L_1 o$, ikinci sonuçtan sonra $L_2 L_1 o$ verir. Diğer sırada $L_1 L_2 o$ verir. İki sayı eşittir, bu yüzden olasılıklar eşittir. Sonuç çifti için hasta kişilerde ve sağlıklı kişilerde bağımsızlık şunu verir:
$$ \frac{P(T_1 \cap T_2 \mid I)}{P(T_1 \cap T_2 \mid I^{c})} = \frac{P(T_1 \mid I) \, P(T_2 \mid I)}{P(T_1 \mid I^{c}) \, P(T_2 \mid I^{c})} = L_1 L_2. $$
:::

::: hint exr:bay-random-host
Araba 3 numaralı kapının arkasındaysa ve sunucu 3 numaralı kapıyı açarsa, arkasında keçi yoktur.
:::

::: solution exr:bay-random-host
Araba 1 numaralı kapının arkasındaysa sunucu 3 numaralı kapıyı $\frac{1}{2}$ olasılıkla açar ve arkasında her zaman keçi vardır: $P(G \mid C_1) = \frac{1}{2}$. Araba 2 numaralı kapının arkasındaysa sunucu 3 numaralı kapıyı $\frac{1}{2}$ olasılıkla açar ve arkasında keçi vardır: $P(G \mid C_2) = \frac{1}{2}$. Araba 3 numaralı kapının arkasındaysa $G$ olayı gerçekleşemez: $P(G \mid C_3) = 0$. Payda $\frac{1}{3} \left( \frac{1}{2} + \frac{1}{2} + 0 \right) = \frac{1}{3}$'tür, dolayısıyla $P(C_1 \mid G) = P(C_2 \mid G) = \frac{\frac{1}{6}}{\frac{1}{3}} = \frac{1}{2}$. Değiştirmek ne yarar sağlar ne zarar verir.
:::

::: hint exr:bay-blood
Şehirde bu kan grubuna sahip kişileri sayın.
:::

::: solution exr:bay-blood
Kanı bırakan kişi bu kan grubuna sahiptir. Diğer 199 999 kişiden yaklaşık $\frac{199\,999}{1000} \approx 200$ kişi de bu gruba sahiptir. Adam yalnızca bu gruba sahip olduğu için seçildi, bu yüzden bu gruptaki yaklaşık 201 kişi arasından rastgele seçilmiş biri gibidir. Kanı onun bırakmış olma olasılığı yaklaşık $\frac{1}{201}$'dir, $1 - \frac{1}{1000}$ değil.
:::

::: hint exr:bay-many-tests
Her pozitif sonuç bahis oranını 18 ile çarpar. (b) için $L^n o$ bahis oranı sınırsız büyür ve olasılık $\frac{\text{bahis oranı}}{1 + \text{bahis oranı}}$ olur.
:::

::: solution exr:bay-many-tests
(a) Önceki bahis oranı $\frac{1}{99}$ olur ve bahis oranı en az 999 olduğunda olasılık en az 0.999 olur. $n$ pozitif sonuçtan sonra bahis oranı $\frac{18^n}{99}$ olur. $n = 3$ için bu $\frac{5832}{99} \approx 59$ eder, yeterli değildir. $n = 4$ için $\frac{104\,976}{99} \approx 1060$ eder, yeterlidir. Yani 4 pozitif sonuç gerekir ve olasılık o zaman yaklaşık 0.9991'dir.

(b) Önceki bahis oranı $o > 0$ olsun. $n$ pozitif sonuçtan sonra bahis oranı $L^n o$ ve olasılık $p_n = \frac{L^n o}{1 + L^n o} = 1 - \frac{1}{1 + L^n o}$ olur. $L > 1$ olduğundan $L^n$ sınırsız büyür, bu yüzden $\frac{1}{1 + L^n o}$ sıfıra yaklaşır ve $p_n$ 1'e yaklaşır.

(c) $L_{+}$ ve $L_{-}$ sırasıyla pozitif ve negatif sonucun olabilirlik oranları, $o$ da önceki bahis oranı olsun. Her sonuç için sırayla @thm:bay-odds uygulanırsa sonraki bahis oranı $o \cdot L_{+}^{k} \cdot L_{-}^{m}$ olur. Sonuçların sırası önemli değildir.
:::
