---
title: Lebesgue-Stieltjes ölçüleri
source: content/N6-measure/03-lebesgue-measure/06-omeas-stieltjes.md
source_hash: "00fac2ec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artan bir $F$ fonksiyonu, $(a, b]$ aralığına $F(b) - F(a)$ ağırlığını verebilir. N3'teki Riemann ve Stieltjes integralinde de böyledir. $F$'nin düz olduğu yerde aralıkların ağırlığı yoktur. $F$'nin sıçradığı yerde ise tek bir nokta ağırlık taşır. Bu kısım, bu tür ağırlıkları ölçülere dönüştürür. @fig:omeas-stieltjes, pürüzsüz bir parçası ve iki sıçraması olan bir $F$ fonksiyonunu ve onun verdiği ölçüyü gösteriyor.

::: figure fig:omeas-stieltjes {fig=n6-omeas-stieltjes width=0.95}
Solda: $[0, 3]$ üzerinde $F(x) = \frac14\big(1 - \cos\frac{\pi x}{3}\big) + 0.3\,[x \ge 1] + 0.2\,[x \ge 2]$, $0$'dan önce $F = 0$ ve $3$'ten sonra $F = 1$. Her sıçramada dolu nokta $F(x)$'tir, boş nokta soldan limittir. Sağda: $\mu_F$ ölçüsü; $(0, 3)$ üzerinde $F'(x) = \frac{\pi}{12} \sin\frac{\pi x}{3}$ yoğunluğu ile $1$'de $0.3$ ve $2$'de $0.2$ nokta kütleleri birlikte gösterilmiştir.
:::

Bu $F$ için $(0.5, 2]$ aralığı şu değeri alır:
$$ \mu_F((0.5, 2]) = F(2) - F(0.5) = 0.875 - 0.0335 = 0.8415. $$
Nokta kütleleri bunun $0.5$'ini verir. $(0.5, 2)$ aralığı $2$'deki kütleyi içermez ve $0.6415$ değerini alır.

## Sağdan süreklilik

Hangi fonksiyonlar bir ölçü verebilir? $\mu$, Borel kümeleri üzerinde bir ölçü olsun, sınırlı kümelerde sonlu olsun ve her $a < b$ için $\mu((a, b]) = F(b) - F(a)$ olsun. O zaman $F$ artandır. $(a, b + \frac1n]$ aralıkları azalarak $(a, b]$'ye yakınsar, bu yüzden yukarıdan süreklilikle $F(b + \frac1n) \to F(b)$ olur: $F$ sağdan süreklidir. $(b - \frac1n, b]$ aralıkları azalarak $\{b\}$'ye yakınsar, bu yüzden şunu buluruz:
$$ \mu(\{b\}) = F(b) - F(b-), $$ {#eq:omeas-atom}
Bu, $F$'nin $b$'deki sıçramasının büyüklüğüdür. Bu koşullar bize yeter.

::: definition def:omeas-stieltjes (Lebesgue-Stieltjes ölçüsü)
$F : \mathbb{R} \to \mathbb{R}$ artan ve sağdan sürekli olsun. $\mathbb{R}$'nin Borel kümeleri üzerinde tanımlı ve şu koşulu sağlayan bir $\mu_F$ ölçüsüne $F$'nin bir **Lebesgue-Stieltjes ölçüsü** (Lebesgue-Stieltjes measure) denir:
$$ \mu_F((a, b]) = F(b) - F(a) \quad \text{şu değerlerin hepsi için: } a < b. $$ {#eq:omeas-stieltjes}
:::

## Varlık ve teklik

::: theorem thm:omeas-stieltjes (Lebesgue-Stieltjes ölçüleri)
1. Artan ve sağdan sürekli her $F : \mathbb{R} \to \mathbb{R}$ için @eq:omeas-stieltjes koşulunu sağlayan tek bir $\mu_F$ Borel ölçüsü vardır. Böyle iki $F$ ve $G$ fonksiyonu ancak ve ancak $F - G$ sabitse aynı ölçüyü verir.
2. $\mathbb{R}$ üzerinde sınırlı kümelerde sonlu olan her $\mu$ Borel ölçüsü, kendi dağılım fonksiyonu için $\mu_F$ biçimindedir. Bu dağılım fonksiyonu şudur:
$$ F_\mu(x) = \mu((0, x]) \text{ eğer } x \ge 0, \qquad F_\mu(x) = -\mu((x, 0]) \text{ eğer } x < 0. $$ {#eq:omeas-distribution-function}
:::

İspat, $\mu_0$'ı @sec:omeas-extension içindeki $\mathcal{A}$ cebiri üzerinde tanımlar ve genişletir. Yalnızca $\mu_0$'ın sayılabilir toplamsallığı çaba ister. Bu, uzunluğun yerine $F$ konmuş hâliyle @thm:omeas-interval içindeki aralık zinciridir.

::: proof
*Ön ölçü.* $F$ artan olduğundan $[-\infty, \infty]$ içinde var olan $F(\infty) = \lim_{x \to \infty} F(x)$ ve $F(-\infty) = \lim_{x \to -\infty} F(x)$ ile $F$'yi genişletin. Ayrık bir $A = \bigcup_{i=1}^{p} (a_i, b_i]$ birleşimi için $\mu_0(A) = \sum_i (F(b_i) - F(a_i))$ olsun. $(a, b]$'nin bir parçalanışı üzerindeki toplamlar teleskop yaparak $F(b) - F(a)$ verir. $A$'yı yazmanın iki yolunun ortak bir inceltmesi vardır. Bu yüzden $\mu_0$ iyi tanımlıdır ve sonlu toplamsaldır.

*Sayılabilir toplamsallık.* $(a, b] = \bigcup_j (a_j, b_j]$ ayrık bir birleşim olsun; önce $a, b$ sonlu olsun. Her $n$ için ilk $n$ parça ayrıktır ve $(a, b]$ içindedir. Bu yüzden sonlu toplamsallık $\sum_{j \le n} (F(b_j) - F(a_j)) \le F(b) - F(a)$ verir ve limitte $\sum_j \mu_0((a_j, b_j]) \le \mu_0((a, b])$ olur.

Öbür eşitsizlik için $\varepsilon > 0$ sabitleyin. Burada sağdan sürekliliği kullanırız. $F(a + \delta) - F(a) < \varepsilon$ olacak şekilde $\delta > 0$ seçin ve her $j$ için $F(b_j + \eta_j) - F(b_j) < \varepsilon 2^{-j}$ olacak şekilde $\eta_j > 0$ seçin. $(a_j, b_j + \eta_j)$ açık aralıkları $[a + \delta, b]$ kompakt aralığını örter, bu yüzden bunların sonlu tanesi de örter. @thm:omeas-interval ispatındaki gibi, bunlardan $\alpha_1 < a + \delta$, $\beta_N > b$ ve $\alpha_{i+1} < \beta_i$ olan bir $(\alpha_1, \beta_1), \dots, (\alpha_N, \beta_N)$ zinciri seçin. $F$ artan olduğundan $F(\beta_i) - F(\alpha_{i+1}) \ge 0$ olur ve şunu buluruz:
$$ F(b) - F(a + \delta) \le F(\beta_N) - F(\alpha_1) \le \sum_{i=1}^{N} \big(F(\beta_i) - F(\alpha_i)\big) \le \sum_{j} \big(F(b_j + \eta_j) - F(a_j)\big). $$
Son toplam en çok $\sum_j (F(b_j) - F(a_j)) + \varepsilon$ kadardır. $\delta$ seçimiyle şunu buluruz:
$$ \mu_0((a, b]) = F(b) - F(a) < \sum_j \mu_0((a_j, b_j]) + 2\varepsilon. $$
$\varepsilon \to 0$ alın. $a = -\infty$ ya da $b = \infty$ ise sınırlı durumu $(a, b] \cap (-n, n] = \bigcup_j (a_j, b_j] \cap (-n, n]$ üzerine uygulayın ve $n \to \infty$ alın; sol taraf $F(b) - F(a)$'ya yakınsar. $\mathcal{A}$'nın genel bir kümesi, aralıkların sonlu ayrık bir birleşimidir ve onun sayılabilir ayrışımları her aralığın ayrışımlarına bölünür. Böylece $\mu_0$ bir ön ölçüdür. $\mu_0((-n, n]) = F(n) - F(-n) < \infty$ olduğundan $\sigma$-sonludur.

*Genişletme.* @thm:omeas-extension gereğince $\mu_0$, $\sigma(\mathcal{A})$ yani Borel kümeleri üzerinde bir ölçüye genişler ve bu genişleme tektir. @eq:omeas-stieltjes koşulunu sağlayan her Borel ölçüsü $\mathcal{A}$ üzerinde $\mu_0$ ile örtüşür, bu yüzden bu genişlemedir. $F$'ye bir sabit eklemek $\mu_0$'ı değiştirmez. $\mu_F = \mu_G$ ise $(0, x]$ ya da $(x, 0]$ aralıklarından her $x$ için $F(x) - F(0) = G(x) - G(0)$ bulunur.

*Madde 2.* $F_\mu$, bu kısmın başındaki gibi artan ve sağdan süreklidir. $0 \le a$, $a < 0 \le b$ ve $b < 0$ durumlarının her birinde $F_\mu(b) - F_\mu(a) = \mu((a, b])$ olur. Madde 1'deki teklik gereğince $\mu = \mu_{F_\mu}$ olur.
:::

## Örnekler

::: example ex:omeas-stieltjes-examples
1. $F(x) = x$, @cor:omeas-length-unique gereğince Borel kümeleri üzerinde Lebesgue ölçüsünü verir.
2. $F = 1_{[0, \infty)}$, Dirac ölçüsü $\delta_0$'ı verir: @eq:omeas-atom gereğince $0$ noktasına $1$ kütlesi verir ve $0$'ı içermeyen her aralık için $\mu_F((a, b]) = 0$ olur.
3. $F(x) = \lfloor x \rfloor$, $\mathbb{Z}$ üzerinde sayma ölçüsünü verir: her tam sayının kütlesi $1$'dir ve $(n, n + 1)$ açık aralıklarının kütlesi $0$'dır.
4. $F$'nin $f \ge 0$ sürekli türevi varsa $\mu_F((a, b]) = \int_a^b f$ olur. Bölüm 6, $B \mapsto \int_B f \, dm$ eşlemesinin bir ölçü olduğunu gösterir. Bu ölçü $(a, b]$ aralıklarında $\mu_F$ ile örtüşür, bu yüzden her Borel kümesinde ikisi eşittir (@prop:salg-sigma-finite-uniqueness).
:::

Cantor fonksiyonu yeni türden bir örnek verir. N3'teki (@prop:bv-cantor-function) Cantor fonksiyonu $c$'yi, $0$'ın solunda $0$ ile ve $1$'in sağında $1$ ile genişletin. Fonksiyon artan ve süreklidir, bu yüzden bir $\mu_c$ Lebesgue-Stieltjes ölçüsü vardır. @fig:omeas-cantor-measure, $c$'yi ve $\mu_c$'nin kütlesini nasıl dağıttığını gösteriyor.

::: figure fig:omeas-cantor-measure {fig=n6-omeas-cantor-measure width=0.95}
Solda: Cantor fonksiyonu $c$. Sağda: $\mu_c$'nin $4$. adımdaki kütlesi. $C_4$'ün her biri $\frac1{81}$ uzunluğundaki $16$ aralığının her biri $\frac1{16}$ kütlesi alır, bu yüzden ortalama yoğunluk çubuklarının yüksekliği $\frac{81}{16}$'dır. Boşlukların kütlesi $0$'dır. $n$. adımda çubukların yüksekliği $(3/2)^n$, toplam genişliği $(2/3)^n$'dir.
:::

::: proposition prop:omeas-cantor-measure
$\mu_c$ ölçüsünün atomu yoktur, Cantor kümesi $C$'ye $1$ ölçüsünü ve tümleyenine $0$ ölçüsünü verir. Yani $\mu_c$ ile Lebesgue ölçüsü ayrık kümeler üzerinde yaşar: $\mu_c(\mathbb{R} \setminus C) = 0$ ve $m(C) = 0$.
:::

::: proof
$c$ sürekli olduğundan, @eq:omeas-atom gereğince hiçbir noktanın kütlesi pozitif değildir. $C$'nin tümleyeni, $c$'nin sabit olduğu açık aralıkların sayılabilir bir birleşimidir: çıkarılan orta üçte birlikler ile $(-\infty, 0)$ ve $(1, \infty)$ yarı doğruları. $c$'nin sabit olduğu bir $(a, b)$ açık aralığı için $\mu_c((a, b)) = c(b-) - c(a) = 0$ olur. Böylece $\mu_c(\mathbb{R} \setminus C) = 0$ ve $\mu_c(C) = c(1) - c(0) = 1$ bulunur. @prop:omeas-cantor gereğince $m(C) = 0$'dır.
:::

Yani $\mu_c$ ne nokta kütlelerinin toplamıdır ne de bir yoğunlukla verilir, çünkü sıfır ölçülü $C$ kümesi üzerindeki bir integral $0$'dır (Bölüm 5). Bölüm 9 ve 10, her Lebesgue-Stieltjes ölçüsünü böyle üç parçaya ayırır: nokta kütleleri, yoğunluğu olan bir parça ve $\mu_c$ gibi bir parça.

## Bir aralık birleşiminde $\mu_F$'yi hesaplamak

$(a_i, b_i]$ aralıkları çakışıyorsa $\sum_i (F(b_i) - F(a_i))$ toplamı çakışmaları iki kez sayar, bu yüzden önce aralıkları birleştiririz.

::: example ex:omeas-stieltjes-merge
$F(x) = \frac{x}{2}$ ($[0, 1)$ üzerinde), $F = \frac34$ ($[1, 2)$ üzerinde), $F(x) = \frac34 + \frac{x - 2}{4}$ ($[2, 3)$ üzerinde) olsun; $0$'dan önce $F = 0$ ve $3$'ten itibaren $F = 1$ olsun. $F$, $1$'de $\frac14$ kadar sıçrar. $(\frac12, \frac32] \cup (0, 1]$ birleşimini alın. Düz toplam $(F(\frac32) - F(\frac12)) + (F(1) - F(0)) = \frac12 + \frac34 = \frac54$ olur ve $1$'deki atomuyla birlikte $(\frac12, 1]$'i iki kez sayar. Birleşim $(0, \frac32]$'dir ve ölçüsü $F(\frac32) - F(0) = \frac34$'tür.
:::

::: algorithm alg:omeas-stieltjes (Sonlu bir aralık birleşiminin Lebesgue-Stieltjes ölçüsü)
1. girdi: $F$ ve $(a_1, b_1], \dots, (a_p, b_p]$ aralıkları
2. boş aralıkları atın ve kalanları $a_i$'ye göre sıralayın
3. $s = 0$ ve $i = 1$ olsun
4. $i \le p$ olduğu sürece:
5. | $(a, b) = (a_i, b_i)$ ve $j = i + 1$ olsun
6. | $j \le p$ ve $a_j \le b$ olduğu sürece: $b = \max(b, b_j)$ ve $j = j + 1$ olsun
7. | $s = s + F(b) - F(a)$ ve $i = j$ olsun
8. $s$ değerini döndürün
:::

Go paketi `outer` bu adımları kesin kesirlerle çalıştırır. Testleri @ex:omeas-stieltjes-merge örneğini ve $F = \lfloor x \rfloor$ için $\mu_F((\frac12, 3]) = 3$ değerini kontrol eder.

::: check chk:omeas-stieltjes
1. @fig:omeas-stieltjes içindeki $F$ için $\mu_F(\{1\})$, $\mu_F([1, 2))$ ve $\mu_F((2, \infty))$ değerlerini bulun.
2. $(a, b]$ aralıklarını kullandığımıza göre, $F$ neden soldan değil sağdan sürekli olmalıdır?
3. $\mu_F = \delta_0 + \delta_1 + m|_{[0,1]}$ olan artan ve sağdan sürekli bir $F$ bulun; burada $m|_{[0,1]}(B) = m(B \cap [0, 1])$'dir.
:::
