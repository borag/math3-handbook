---
title: Ki-kare testleri
source: content/P2-statistics/06-hypothesis-tests/07-hyt-chi-squared.md
source_hash: "f97f0a29"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

P1, bir sayım tablosunun [[chi-squared-statistic|ki-kare istatistiğini]] (@def:sim-chi-squared) bir simülasyonu kontrol etmek için kullandı ve Pearson'ın limit dağılımını ispatsız verdi. Bu kısım onu Wilks teoreminden türetir, sonra kestirilen parametreleri ve iki faktörlü tabloları ele alır.

$n$ değer, $p_1, \ldots, p_k$ olasılıklarıyla birbirinden bağımsız olarak $k$ hücreye düşsün ve $O_i$, $i$ hücresinin sayımı olsun. Sayım vektörü multinom dağılıma sahiptir ve log-olabilirliği bir sabit farkıyla $\sum_i O_i \ln p_i$'dir. Kısıtsız en çok olabilirlik kestirimi $\hat p_i = \frac{O_i}{n}$'dir.

## Sabit bir dağılım

Verilen bir $p^0$ vektörü için $H_0 : p = p^0$ hipotezini test etmek için $E_i = n p_i^0$ alın. Pearson istatistiği $X^2 = \sum_i \frac{(O_i - E_i)^2}{E_i}$'dir. Olabilirlik oranı istatistiği şudur:
$$ G = -2 \ln \Lambda_n = 2 \sum_{i=1}^k O_i \ln \frac{O_i}{E_i} , $$
burada $0 \ln 0 = 0$'dır.

::: proposition prop:hyt-pearson-lr (Pearson istatistiği olabilirlik oranına yaklaşır) {lean="none: needs the limit law of the multinomial counts in several dimensions and the second order expansion of the logarithm; the proof is long"}
Bütün $p_i^0 > 0$ olsun. $H_0$ altında, olasılıkta $G - X^2 \to 0$ olur ve hem $G$ hem $X^2$ dağılımda $\chi^2(k-1)$'e yakınsar.
:::

::: proof
$O_i = E_i + \Delta_i$ yazın. O zaman $\sum_i \Delta_i = 0$'dır ve $\frac{\Delta_i}{\sqrt n}$ merkezî limit teoremine (@thm:clt) göre dağılımda yakınsar, dolayısıyla olasılıkta $\frac{\Delta_i}{E_i} \to 0$ olur. $|u| \le \frac12$ için Taylor teoremi, $|\rho(u)| \le |u|^3$ olmak üzere $(1 + u) \ln(1 + u) = u + \frac{u^2}{2} + \rho(u)$ verir. $u_i = \frac{\Delta_i}{E_i}$ alınırsa, bütün $|u_i| \le \frac12$ olan olayda şu olur:
$$ G = 2 \sum_i E_i (1 + u_i) \ln(1 + u_i) = 2 \sum_i \Delta_i + \sum_i \frac{\Delta_i^2}{E_i} + 2 \sum_i E_i \rho(u_i) = X^2 + 2 \sum_i E_i \rho(u_i) . $$
Son terimin mutlak değeri en çok $2 \sum_i \frac{|\Delta_i|^3}{E_i^2}$'dir. Bu, $\frac{n^{3/2}}{n^2}$ mertebesindedir ve olasılıkta 0'a yakınsar. Bu olayın olasılığı 1'e yakınsar, dolayısıyla olasılıkta $G - X^2 \to 0$ olur.

Model, elemanları pozitif ve toplamı 1 olan $p$ vektörlerinin açık simpleksidir. Boyutu $k - 1$'dir ve $H_0$ serbest olan bütün $k - 1$ koordinatı sabitler. @thm:hyt-wilks teoreminin 2. maddesi dağılımda $G \to \chi^2(k-1)$ verir. Slutsky teoremi de $X^2 = G - (G - X^2)$ için aynı limiti verir.
:::

$X^2 > \chi^2_{k-1, \alpha}$ olduğunda reddeden test, Pearson'ın **uyum iyiliği testi**dir (goodness-of-fit test). Karl Pearson bunu 1900'de, istatistikle ve bu kadar büyük bir değerin olasılığıyla birlikte yayımladı. Bu olasılığa “P değeri” adını verdi [@pearson1900; @miller2026p].

## Kestirilen parametreler

Çoğu model tek bir dağılım değil, bir ailedir. Bir zar hilesiz olabilir. At tekmesi sayıları, ortalaması bilinmeyen bir Poisson dağılımına uyabilir. O zaman $H_0$, $\mathbb R^d$ içindeki bir açık kümede bir $\theta$ için $p = p(\theta)$ der; burada $d < k - 1$'dir.

::: proposition prop:hyt-pearson-df (Kestirilen parametrelerle serbestlik derecesi) {lean="none: the regularity conditions are not listed in the statement; Mathlib has no limit law of the maximum likelihood estimate of a multinomial model"}
$\hat\theta$, $\theta$'nın $O_1, \ldots, O_k$ sayımlarından elde edilen en çok olabilirlik kestirimi olsun ve $E_i = n p_i(\hat\theta)$ alın. $H_0$ ve düzenlilik koşulları altında $X^2 = \sum_i \frac{(O_i - E_i)^2}{E_i}$ dağılımda $\chi^2(k-1-d)$'ye yakınsar.
:::

::: proof
$H_0$ için olabilirlik oranı istatistiği, önermedeki $E_i$ ile $G = 2 \sum_i O_i \ln \frac{O_i}{E_i}$'dir. $p(\theta)$ kümesi, boyutu $k - 1$ olan simpleksin içinde $d$ boyutludur, bu yüzden @thm:hyt-wilks teoreminin 2. maddesi $G \to \chi^2(k-1-d)$ verir. @prop:hyt-pearson-lr önermesindeki Taylor akıl yürütmesi bu $E_i$ ile de uygulanır, çünkü $\hat\theta$ tutarlıdır ve $O_i - E_i$ yine $\sqrt n$ mertebesindedir. Dolayısıyla olasılıkta $G - X^2 \to 0$ olur.
:::

Kestirilen her parametre bir serbestlik derecesini azaltır: uyum, $E_i$ değerlerini $O_i$ değerlerine doğru çeker ve $X^2$ küçülür. Fisher, serbestlik derecelerini 1922'de, çapraz tabloların ki-kare testi üzerine bir makalede istatistiğe getirdi [@fisher1922b; @miller2026d].

::: example ex:hyt-horse-fit (At tekmeleri)
Bortkiewicz'in 200 kolordu-yılı (@ex:desc-horse-kicks) için 0, 1, 2, 3 ve 4 ölümün sayımları 109, 65, 22, 3 ve 1'dir. Hiçbir beklenen sayım çok küçük kalmasın diye 3 ve 4'ü sayımı 4 olan “3 ya da daha fazla” hücresinde birleştirin. Veriden kestirilen Poisson ortalaması $\hat\lambda = 0.61$'dir (@ex:cint-horse-kicks). $200\,e^{-0.61} \frac{0.61^j}{j!}$ beklenen sayımları ve son hücre için kalan şöyledir:

| ölüm | 0 | 1 | 2 | 3 ya da daha fazla |
|---|---|---|---|---|
| gözlenen | 109 | 65 | 22 | 4 |
| beklenen | 108.67 | 66.29 | 20.22 | 4.82 |

Buna göre $X^2 = 0.324$ ve serbestlik derecesi $4 - 1 - 1 = 2$'dir. p-değeri $P(\chi^2(2) > 0.324) = 0.851$'dir. Olabilirlik oranı istatistiği $G = 0.328$'dir. Poisson dağılımı veriye iyi uyar. Aslında $\hat\lambda$, gruplanmış dört sayımdan elde edilmelidir. Ham verinin ortalaması ondan çok az farklıdır.
:::

`examples/P2/hypothesis` içindeki `PearsonFit` fonksiyonu sayımları, hücre olasılıklarını ve kestirilen parametre sayısı $d$'yi alır. $X^2$'yi, $k - 1 - d$'yi ve p-değerini döndürür.

## Bir tabloda bağımsızlık

$n$ birimlik bir örneklem, $r$ ve $c$ düzeyli iki faktöre göre sınıflandırılır. $O_{ij}$ sayımı, birinci faktörün $i$ düzeyinde ve ikinci faktörün $j$ düzeyinde olan birimlerin sayısıdır. $R_i$ ve $C_j$ satır ve sütun toplamları olsun. Sıfır hipotezi, iki faktörün bağımsız olduğudur: bazı $a_i$ satır olasılıkları ve $b_j$ sütun olasılıkları için $p_{ij} = a_i b_j$.

::: proposition prop:hyt-independence-test (Bağımsızlık testi) {lean="none: rests on prop:hyt-pearson-df"}
Bağımsızlık altında ve bütün $a_i, b_j > 0$ iken,
$$ X^2 = \sum_{i=1}^r \sum_{j=1}^c \frac{(O_{ij} - E_{ij})^2}{E_{ij}} , \qquad E_{ij} = \frac{R_i C_j}{n} , $$
istatistiği dağılımda $\chi^2((r-1)(c-1))$'e yakınsar.
:::

::: proof
Tablonun $k = rc$ hücresi vardır. $H_0$ altında log-olabilirlik $\sum_i R_i \ln a_i + \sum_j C_j \ln b_j$'dir. Bunu $\hat a_i = \frac{R_i}{n}$ ve $\hat b_j = \frac{C_j}{n}$ kestirimleri maksimize eder, dolayısıyla $E_{ij} = n \hat a_i \hat b_j = \frac{R_i C_j}{n}$ olur. Sıfır hipotezinin $d = (r - 1) + (c - 1)$ serbest parametresi vardır ve @prop:hyt-pearson-df serbestlik derecesini $rc - 1 - (r - 1) - (c - 1) = (r - 1)(c - 1)$ olarak verir.
:::

$X^2 > \chi^2_{(r-1)(c-1), \alpha}$ olduğunda reddeden test, **ki-kare bağımsızlık testi**dir (chi-squared test of independence). `Independence` fonksiyonu bunu bir sayım tablosundan hesaplar.

::: example ex:hyt-study-places (Öğrenciler nerede çalışıyor)
Minh, yerleşkede kalan 100 öğrenciye ve evde kalan 100 öğrenciye en çok nerede çalıştıklarını soruyor: kütüphanede, evde ya da kafede. Buradaki sayımlar, birbirinden farklı iki olasılık kümesinden sabit bir tohumla simüle edilmiştir.

| | kütüphane | ev | kafe | toplam |
|---|---|---|---|---|
| yerleşke | 44 | 35 | 21 | 100 |
| ev | 28 | 36 | 36 | 100 |
| toplam | 72 | 71 | 57 | 200 |

Beklenen sayımlar her satırda 36, 35.5 ve 28.5'tir. $X^2$'nin altı terimi her satırda 1.778, 0.007 ve 1.974'tür, dolayısıyla $X^2 = 7.517$ ve serbestlik derecesi $(2 - 1)(3 - 1) = 2$'dir. p-değeri $P(\chi^2(2) > 7.517) = 0.0233$'tür ve veri $\%5$ düzeyinde bağımsızlığı reddeder. Terimler, tablonun bağımsızlıktan nerede ayrıldığını gösterir: yerleşkedeki öğrenciler kütüphaneyi daha çok, kafeleri daha az kullanır (@fig:hyt-table).
:::

::: figure fig:hyt-table {fig=p2-hyt-table width=1}
Minh'in tablosunun mozaik grafikleri. Her sütunun genişliği toplamına eşittir: kütüphane 72, ev 71, kafe 57. Gölgeli alt kısım, yerleşkede kalan öğrencilerin payıdır. Solda: bağımsızlık altında her pay 0.5'tir. Sağda: gözlenen paylar 0.61, 0.49 ve 0.37 soldan sağa düşer.
:::

::: pitfall pit:hyt-small-counts (Küçük beklenen sayımlar)
Ki-kare dağılımı bir limittir ve bazı $E_i$ değerleri küçük olduğunda zayıf kalabilir. Yaygın bir kural, P1'in söylediği gibi her $E_i \ge 5$ olmasını ister. Kural sağlanmadığında, at tekmelerinde olduğu gibi seyrek hücreleri birleştirin ya da P1, Bölüm 13'teki gibi p-değerini sıfır hipotezi dağılımından simülasyonla hesaplayın. Seyrek hücreleri atmayın: bu, hipotezi değiştirir.
:::

::: check chk:hyt-chi-squared
1. 6 hücreli bir tablo için kurulan modelde 2 parametre sayımlardan kestiriliyor. Pearson testinin serbestlik derecesi kaçtır?
2. $E_{ij}$ değerlerinin satır toplamlarının, tablonun $R_i$ satır toplamlarına eşit olduğunu gösterin.
3. 2'ye 2'lik bir tabloda dört $O_{ij} - E_{ij}$ farkının hepsinin mutlak değerinin aynı olduğunu gösterin.
:::
