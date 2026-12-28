---
title: Ulaşma olasılıkları ve birinci adım analizi
source: content/P1-probability/12-markov/04-markov-hitting.md
source_hash: "abdc07a4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir zincir nereye gider ve bu ne kadar sürer? Bir kumarbaz, iflas etme olasılığını ve oyunun uzunluğunu bilmek ister. Bunlar, zincirin bir durum kümesine ilk girdiği zamanla ilgili sorulardır. Bu kısım bu soruları tek bir fikirle yanıtlar: ilk adıma bakın, sonra zincirin yeniden başladığı gerçeğini kullanın.

::: definition def:hitting-probability (Ulaşma zamanı ve ulaşma olasılığı)
$A$ bir durum kümesi olsun. $A$'ya ulaşma zamanı şudur:
$$ H_A = \min\{n \ge 0 : X_n \in A\} , $$
zincir $A$'ya hiç girmezse $H_A = \infty$ alınır. Her $i$ durumu için, $i$'den $A$'ya **ulaşma olasılığı** (hitting probability) $h_i = \mathbb{P}_i(H_A < \infty)$ ile, ortalama ulaşma zamanı ise $k_i = \mathbb{E}_i[H_A]$ ile gösterilir. $k_i$, $[0, \infty]$ aralığında bir sayıdır.
:::

::: lean def:hitting-probability
:::

$i \in A$ ise $H_A = 0$ olur, dolayısıyla $h_i = 1$ ve $k_i = 0$ bulunur. $h_i < 1$ olduğunda $k_i = \infty$ olur, çünkü pozitif olasılıkla $H_A = \infty$ olur. $h_i = 1$ iken de $k_i = \infty$ olabilir.

## Birinci adım denklemleri

::: theorem thm:first-step-analysis (Birinci adım analizi)
$A$ bir durum kümesi olsun.

1. Ulaşma olasılıkları şu denklemleri sağlar:
$$ h_i = 1 \quad (i \in A) , \qquad h_i = \sum_{j \in S} P(i, j) \, h_j \quad (i \notin A) . $$ {#eq:markov-hit-eq}
Üstelik $(h_i)$, bu denklemlerin negatif olmayan en küçük çözümüdür: @eq:markov-hit-eq denklemlerini sağlayan ve her $i$ için $x_i \ge 0$ olan her $(x_i)$ ailesinde her $i$ için $x_i \ge h_i$ olur.
2. Ortalama ulaşma zamanları şu denklemleri sağlar:
$$ k_i = 0 \quad (i \in A) , \qquad k_i = 1 + \sum_{j \notin A} P(i, j) \, k_j \quad (i \notin A) , $$ {#eq:markov-time-eq}
ve $(k_i)$, değerleri $[0, \infty]$ aralığında olan en küçük çözümdür.
:::

::: proof
Madde 1, denklemler. $i \notin A$ olsun. O zaman $H_A \ge 1$ olur ve $H_A < \infty$ olması tam olarak $X_1, X_2, \dots$ zincirinin $A$'ya girmesi demektir. $X_1$'in değerine göre toplam olasılık kuralıyla (@thm:total-probability) ayıralım. $X_1 = j$ verildiğinde, 1. andan sonraki zincir, @prop:markov-restart gereğince $j$'den başlayan zincirdir. Dolayısıyla
$$ h_i = \sum_j \mathbb{P}_i(X_1 = j) \, \mathbb{P}_i(H_A < \infty \mid X_1 = j) = \sum_j P(i, j) \, h_j . $$
$P(i, j) = 0$ olan terimler 0'dır ve koşullu olasılıklara yalnızca $P(i, j) > 0$ olan yerlerde ihtiyaç vardır.

Madde 1, en küçüklük. $(x_i)$ negatif olmayan bir çözüm olsun. Her $n \ge 0$ ve her $i$ için $x_i \ge \mathbb{P}_i(H_A \le n)$ olduğunu $n$ üzerinden tümevarımla gösterelim. $n = 0$ için $\mathbb{P}_i(H_A \le 0)$, $i \in A$ ise 1, değilse 0'dır; $x_i$ ise $A$ üzerinde 1, başka yerde $x_i \ge 0$'dır. İddianın $n$ için doğru olduğunu varsayalım. $i \in A$ için iki taraf da 1'dir. $i \notin A$ için yukarıdaki birinci adım argümanı $\mathbb{P}_i(H_A \le n + 1) = \sum_j P(i, j) \mathbb{P}_j(H_A \le n)$ verir, dolayısıyla
$$ x_i = \sum_j P(i, j) \, x_j \ge \sum_j P(i, j) \, \mathbb{P}_j(H_A \le n) = \mathbb{P}_i(H_A \le n + 1) . $$
$\{H_A \le n\}$ olayları $n$ ile birlikte artar ve birleşimleri $\{H_A < \infty\}$ olayıdır. Olasılığın sürekliliğine (@thm:continuity-of-probability) göre $\mathbb{P}_i(H_A \le n) \to h_i$ olur, dolayısıyla $x_i \ge h_i$ bulunur.

Madde 2'nin ispatında kuyruk formülü (@prop:tail-formula) ve aynı birinci adım argümanı kullanılır. Bunu @exr:markov-mean-time-eq alıştırmasına bırakıyoruz.
:::

::: lean thm:first-step-analysis
:::

Bu yönteme **birinci adım analizi** (first step analysis) denir. Denklemlerin birden fazla çözümü olduğunda en küçüklük önem taşır. Bu, zincir bazı durumlardan başlayarak $A$'dan sonsuza kadar kaçabildiğinde olur.

::: example ex:markov-hitting (Yutucu bir duruma ulaşma)
@ex:markov-classes örneğindeki zincirde $A = \{5\}$ olsun. @eq:markov-hit-eq denklemleri şunlardır:
$$ h_1 = \tfrac12 h_2 + \tfrac12 h_3 , \quad h_2 = \tfrac13 h_1 + \tfrac13 h_2 + \tfrac13 h_5 , \quad h_3 = h_4 , \quad h_4 = \tfrac12 h_3 + \tfrac12 h_4 , \quad h_5 = 1 . $$
3 ve 4 için denklemler, $[0, 1]$ aralığındaki her $c$ için $h_3 = h_4 = c$ ile sağlanır. En küçük çözümde $c = 0$ olur ve bu doğrudur: $\{3, 4\}$ kümesinden zincir kendi kapalı sınıfını hiç terk etmez. $h_3 = 0$ ile ilk iki denklem $h_1 = \frac12 h_2$ ve $\frac23 h_2 = \frac13 h_1 + \frac13$ verir. Böylece $h_2 = \frac23$ ve $h_1 = \frac13$ bulunur; @fig:classes içindeki resimde de bu değerler vardır. 1'den başlayan zincir $\frac23$ olasılıkla $\{3, 4\}$ içinde son bulur.
:::

## Kumarbazın iflası

Kısım 1'deki kumarbazı alın: $i$ birimi var, her oyunu $p$ olasılıkla kazanıyor, $q = 1 - p$ olasılıkla kaybediyor ve 0'da ya da $N$'de duruyor. $r_i$ iflas olasılığı olsun, yani $i$'den $\{0\}$'a ulaşma olasılığı. $k_i$ de oyunun ortalama uzunluğu olsun, yani $\{0, N\}$'ye ortalama ulaşma zamanı.

::: proposition prop:gamblers-ruin (Kumarbazın iflası) {lean="none: Lean shows only that the two formulas satisfy the first step equations, not that they are the ruin probability and the mean length of the game"}
$\rho = q / p$ olsun. $0 \le i \le N$ için
$$ r_i = \begin{cases} \dfrac{\rho^i - \rho^N}{1 - \rho^N} , & p \ne \frac12 , \\[2ex] 1 - \dfrac{i}{N} , & p = \frac12 , \end{cases} \qquad k_i = \begin{cases} \dfrac{i}{q - p} - \dfrac{N}{q - p} \cdot \dfrac{1 - \rho^i}{1 - \rho^N} , & p \ne \frac12 , \\[2ex] i (N - i) , & p = \frac12 . \end{cases} $$
:::

::: proof
@thm:first-step-analysis gereğince $r_0 = 1$, $r_N = 0$ ve $0 < i < N$ için $r_i = p \, r_{i+1} + q \, r_{i-1}$ olur. Bu, 2. mertebeden $p \, r_{i+1} - r_i + q \, r_{i-1} = 0$ [[linear-recurrence|doğrusal indirgeme bağıntısı]]dır (@def:linear-recurrence). Karakteristik polinomu $p x^2 - x + q = (x - 1)(p x - q)$ olup kökleri 1 ve $\rho$'dur. $p \ne \frac12$ için kökler farklıdır ve @thm:distinct-roots-solution gereğince $r_i = a + b \rho^i$ olur. $a + b = 1$ ve $a + b \rho^N = 0$ koşulları $b = \frac{1}{1 - \rho^N}$ ve $a = -\frac{\rho^N}{1 - \rho^N}$ verir. $p = \frac12$ için 1 kökü iki katlıdır ve @thm:repeated-roots-solution gereğince $r_i = a + b i$ olur, dolayısıyla $a = 1$ ve $b = -\frac1N$ bulunur. Her iki durumda da iki sınır değeri $a$ ve $b$'yi belirler, bu yüzden $r_0 = 1$ ve $r_N = 0$ değerlerini taşıyan bağıntının tek bir çözümü vardır. Ulaşma olasılıkları bir çözümdür, o hâlde bu çözümdür.

$k_i$ için, $A = \{0, N\}$ ile @eq:markov-time-eq denklemi $k_0 = k_N = 0$ ve $0 < i < N$ için $k_i = 1 + p \, k_{i+1} + q \, k_{i-1}$ verir. Bu bağıntı homojen değildir (@thm:inhomogeneous-solution). $p \ne \frac12$ için $\frac{i}{q - p}$ dizisi bir çözümdür: $p \frac{i + 1}{q - p} + q \frac{i - 1}{q - p} + 1 = \frac{i - (q - p)}{q - p} + 1 = \frac{i}{q - p}$. $p = \frac12$ için $-i^2$ dizisi bir çözümdür: $-\frac12 (i + 1)^2 - \frac12 (i - 1)^2 + 1 = -i^2$. İspatın ilk yarısındaki homojen bağıntının genel çözümünü ekleyin ve 0 ile $N$ değerlerine uydurun; bu, formülleri verir. Formüllerin değerleri sonludur ve negatif değildir. Gerçek ortalamalar $k_i$ en küçük çözümdür, dolayısıyla sonludur ve aynı sınır değerlerini taşıyan bağıntının sonlu bir çözümüdür. Bu çözüm tek olduğundan $k_i$ formüllerle verilir.
:::

$k_i < \infty$ olduğundan oyun 1 olasılıkla biter. Dolayısıyla kumarbazın $N$'ye ulaşma olasılığı $1 - r_i$'dir. $N = 10$ ve $i = 5$ ile adil bir oyunda $\frac12$ olasılıkla iflas eder ve oyun ortalama $5 \cdot 5 = 25$ oyun sürer. @fig:gamblers-ruin içindeki resim küçük bir yanlılığın bunu nasıl değiştirdiğini gösteriyor. Adil bir oyuna yakın olan $p = 0.45$ ile 5'ten başlayan iflas olasılığı $0.7317$'ye çıkar. Her oyun kumarbaza ortalama $q - p = 0.1$ birime mal olur ve yaklaşık 23 oyun boyunca bu birikir.

::: figure fig:gamblers-ruin {fig=p1-gamblers-ruin width=1}
Hedef $N = 10$ olan kumarbazın iflası, $p = \frac12$, $0.45$ ve $0.4$ kazanma olasılıkları için. (a) Başlangıç $i$'ye göre iflas olasılığı $r_i$. $i = 5$'ten başlayınca $0.5$, $0.7317$ ve $0.8836$ olur. (b) Oyunun ortalama uzunluğu $k_i$. $i = 5$'ten başlayınca 25, 23.2 ve 19.2 oyun olur. Noktalar @prop:gamblers-ruin önermesindeki formüllerden gelir.
:::

Go paketindeki `TestRuin` testi, $N = 10$ ve $i = 5$ ile oyunu $10^5$ kez oynar. $p = \frac12$ için iflas oranı $0.4991$, ortalama uzunluk $24.88$'dir. $p = 0.45$ için oran, kesin değer $0.7317$ iken $0.7310$'dur; ortalama uzunluk ise $23.17$ yerine $23.16$'dır.

Şimdi kumarhane sonsuz zengin olsun: $i$ sabitken $N \to \infty$ olsun. 0'da duran ve $\{0, 1, 2, \dots\}$ üzerinde hareket eden yürüyüşün $N$'den önce 0'a ulaşması olayları $N$ ile birlikte büyür. Bu olayların birleşimi, yürüyüşün eninde sonunda 0'a ulaşması olayıdır, çünkü yürüyüşün $N$'ye ulaşması için en az $N - i$ adım gerekir. Olasılığın sürekliliğine göre iflas olasılığı $r_i$'nin limitidir:
$$ \lim_{N \to \infty} r_i = \begin{cases} 1 , & p \le \frac12 , \\ \rho^i = \left(\frac{q}{p}\right)^i , & p > \frac12 . \end{cases} $$
$p < \frac12$ için $\rho > 1$ olur ve $\frac{\rho^i - \rho^N}{1 - \rho^N} \to 1$ bulunur. Sonsuz zengin bir rakibe karşı adil bir oyun oynayan kumarbaz, oyun her adımda adil olduğu hâlde 1 olasılıkla iflas eder. $p = 0.6$ ve $i = 5$ ile sonsuza kadar ayakta kalma olasılığı $1 - (2/3)^5 \approx 0.868$'dir.

::: pitfall pit:markov-hit-not-unique
Birinci adım denklemleri tek başına ulaşma olasılıklarını belirlemez. @ex:markov-hitting örneğinde, $\{3, 4\}$ kapalı sınıfı için her $h_3 = h_4 = c$ sabiti denklemleri çözer. Bir başka durum, $p > \frac12$ iken $\{0, 1, 2, \dots\}$ üzerindeki yürüyüştür: $A = \{0\}$ için $h_i = 1$ sabiti @eq:markov-hit-eq denklemlerini çözer, $h_i = \rho^i$ de çözer. Gerçek yanıt, negatif olmayan en küçük çözüm olan $\rho^i$'dir. Problemin hangi çözümü istediğini her zaman kontrol edin.
:::

::: check chk:markov-hitting
1. $p = \frac12$ ve $N = 4$ olan kumarbazın iflasında, formül kullanmadan birinci adım denklemlerinden $r_1$ ve $k_2$ değerlerini bulun.
2. Üst üste üç tura gelene kadar hilesiz bir para atın. Ortalama atış sayısı için birinci adım denklemlerini yazın.
3. Hava durumu zincirinde, bulutlu bir günden ilk güneşli güne kadar geçen ortalama gün sayısını bulun.
:::
