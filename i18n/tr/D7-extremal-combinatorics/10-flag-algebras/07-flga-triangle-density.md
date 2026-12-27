---
title: Üçgenler ve ayrıtlar
source: content/D7-extremal-combinatorics/10-flag-algebras/07-flga-triangle-density.md
source_hash: "70346765"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hangi yoğunluk ikilileri ortaya çıkar?

$\varphi$, bütün çizgelerin sınıfında bir çizge limiti olsun. Bu limit iki sayı verir: ayrıt yoğunluğu $\rho = \varphi(K_2)$ ve üçgen yoğunluğu $\tau = \varphi(K_3)$. Birim karenin hangi $(\rho, \tau)$ noktaları ortaya çıkar? Cevabı @fig:flga-triangle-density gösteriyor.

::: figure fig:flga-triangle-density {fig=d7-flga-triangle-density width=0.85}
Ayrıt yoğunluğu $\rho$ ile üçgen yoğunluğu $\tau$ ikililerinin bölgesi. Üst sınır $\tau = \rho^{3/2}$ eğrisidir. Alt sınır $\rho = \frac12$ değerine kadar 0'dır, sonra Razborov eğrisidir: Turán çizgelerinin noktaları arasındaki yaylardan oluşan bir zincir. Kesikli parabol Goodman sınırıdır, $\tau = \rho(2\rho - 1)$. Bu parabol alt sınıra yalnızca bu noktalarda değer.
:::

*Üst sınır.* Çok sayıda üçgen için çok sayıda ayrıt gerekir. $x \ge 3$ gerçek olmak üzere $\binom x2$ ayrıtı olan bir çizgenin, @exr:sset-lovasz-steps gereğince en çok $\binom x3$ üçgeni vardır. $n$ köşeli bir çizgenin $\rho \binom n2$ ayrıtı varsa ve $\rho > 0$ sabitse, $x = (\sqrt\rho + o(1))\, n$ olur. Demek ki üçgen yoğunluğu en çok $\rho^{3/2} + o(1)$ olur. $\sqrt\rho\, n$ köşeli bir klik, diğer köşeler yalıtılmış olmak üzere, bunun doğru değer olduğunu gösterir.

*Parabol.* @thm:flga-cauchy-schwarz gereğince, $f = e$ alınırsa $\rho^2 \le \varphi([\![ e^2 ]\!]) = \varphi(\frac13 D_2 + D_3)$ elde ederiz. Bu, ayrıt yoğunluğu $\rho = \varphi(\frac13 D_1 + \frac23 D_2 + D_3)$ ile birlikte $\tau \ge \rho (2\rho - 1)$ verir. Adımlar @exr:flga-many-triangles alıştırmasındadır. $n \ge 3$ köşeli sonlu bir çizge için @prop:tur-triangle-count, üçgen yoğunluğuna biraz daha küçük olan $\rho (2\rho - 1) - \frac{2 \rho (1 - \rho)}{n - 2}$ sınırını verir. $\rho > \frac12$ için $\rho (2\rho - 1)$ sayısı pozitiftir.

Parabol ne zaman keskindir? İspatta derecelerin varyansı 0 olmalı ve $D_1$'in yoğunluğu 0 olmalıdır. Demek ki, tam çok parçalı bir çizgede olduğu gibi, hemen hemen hiçbir köşe üçlüsü tam olarak bir ayrıt germez. $t$ eşit parça için $\rho = 1 - \frac1t$ ve $\tau = (1 - \frac1t)(1 - \frac2t)$ olur ve bu, parabolün bir noktasıdır. $\rho$'nun böyle iki değeri arasında parabol keskin değildir.

## Eşit olmayan parçalar

$1 - \frac1t$ ile $1 - \frac1{t+1}$ arasındaki $\rho$ için, $t$ eşit büyük parçası ve daha küçük bir parçası olan bir tam çok parçalı çizge alın.

::: proposition prop:flga-unequal-parts (Bir küçük parça)
$t \ge 1$ ve $1 - \frac1t \le \rho \le 1 - \frac1{t+1}$ olsun. Şöyle tanımlayalım:
$$ w = \sqrt{t \bigl( t - \rho (t + 1) \bigr)} , \qquad c = \frac{t + w}{t(t+1)} . $$
$n \to \infty$ için, $n$ köşeli, $t$ parçasının büyüklüğü $\lfloor cn \rfloor$ olan ve diğer köşeleri bir parça daha oluşturan tam $(t+1)$-parçalı çizgeleri alın. Bunların ayrıt yoğunlukları $\rho$'ya yakınsar, üçgen yoğunlukları ise şu değere yakınsar:
$$ g(\rho) = \frac{(t - 1)(t - 2w)(t + w)^2}{t^2 (t + 1)^2} . $$ {#eq:flga-razborov-curve}
:::

::: proof
$\rho \le 1 - \frac{1}{t+1} = \frac{t}{t+1}$ için kökün altındaki sayı en az 0'dır, $\rho \ge 1 - \frac1t$ için ise en çok 1'dir. Demek ki $0 \le w \le 1$ ve $\frac{1}{t+1} \le c \le \frac1t$ olur. Son parçanın göreli büyüklüğü $c' = 1 - tc \in [0, c]$ olur. $t = 1$ ve $\rho = 0$ için bu parça boştur.

Rastgele iki köşe aynı parçadaysa komşu değildir. Demek ki limitte ayrıt yoğunluğu $1 - tc^2 - (1 - tc)^2 = 2tc - t(t+1) c^2$ olur. $c$ sayısı $t(t+1) c^2 - 2tc + \rho = 0$ denkleminin bir köküdür, çünkü kökler $\frac{t \pm \sqrt{t^2 - \rho t (t+1)}}{t(t+1)}$ sayılarıdır. Demek ki yoğunluk $\rho$'dur.

Bir üçgenin köşeleri üç farklı parçadadır. Yoğunluğu $3! \bigl( \binom t3 c^3 + \binom t2 c^2 c' \bigr)$ olur ve bu şuna eşittir:
$$ t(t-1)c^2 \bigl( (t - 2) c + 3 (1 - tc) \bigr) = t (t - 1) c^2 \bigl( 3 - 2(t+1) c \bigr) . $$
Burada $2(t+1)c = \frac{2(t + w)}{t}$ olur, bu yüzden son çarpan $\frac{t - 2w}{t}$ olur. $c^2 = \frac{(t+w)^2}{t^2(t+1)^2}$ ile @eq:flga-razborov-curve eşitliğini elde ederiz.
:::

::: theorem thm:flga-razborov (Razborov, ispatsız verilmiştir)
$t \ge 1$ ve $1 - \frac1t \le \rho \le 1 - \frac{1}{t+1}$ olsun. $\varphi(K_2) = \rho$ olan her $\varphi$ çizge limiti için $\varphi(K_3) \ge g(\rho)$ olur; burada $g$, @eq:flga-razborov-curve eşitliğindeki fonksiyondur.
:::

Demek ki @prop:flga-unequal-parts içindeki kuruluş her $\rho$ için olabilecek en iyi kuruluştur [@razborov2008]. $t = 1$ için formül, olması gerektiği gibi, $g(\rho) = 0$ verir. $\rho = 1 - \frac1t$ için $w = 1$ olur ve $g$, parabol üzerindeki $\frac{(t-1)(t-2)}{t^2}$ değeridir. Bu noktalar arasında eğri parabolün üstünde kalır. Her yay içbükeydir. İspat, bayrak cebirini yeni bir araçla, bir türevle birlikte kullanır. Bu türev, $\tau$ değeri en küçük olan bir limitin bir köşesini ya da bir ayrıtını sildiğimizde yoğunluklara ne olduğunu söyler.

::: example ex:flga-sixty (Yüzde 60'lık bir ayrıt yoğunluğu)
$\rho = 0.6$ olsun. O zaman $t = 2$ ve $w = \sqrt{2(2 - 1.8)} = \sqrt{0.4} \approx 0.632$ olur. Bu, $c \approx 0.439$ verir; demek ki çizgenin yaklaşık yüzde $43.9$'luk iki parçası ve yüzde $12.3$'lük bir parçası vardır. @eq:flga-razborov-curve gereğince $g(0.6) = \frac{(2 - 2w)(2 + w)^2}{36} \approx 0.1415$ olur. Parabol yalnızca $0.6 \cdot 0.2 = 0.12$ verir. Üst sınır $0.6^{3/2} \approx 0.465$ olur.
:::

## Daha büyük klikler

$K_3$ yerine $K_r$ için sorulan aynı sorunun ekstremal çizgeleri de aynıdır. L. Lovász ve M. Simonovits şu sanıyı ortaya attı: her $r \ge 3$ için @prop:flga-unequal-parts içindeki çizgeler, ayrıt yoğunluğu $\rho$ olan bütün limitler arasında en küçük $K_r$ yoğunluğuna sahiptir. $r = 3$ için bu, @thm:flga-razborov ile verilen teoremdir. V. Nikiforov $r = 4$ durumunu ispatladı ve $r = 3$ için yeni bir ispat verdi [@nikiforov2011]. C. Reiher sanıyı bütün $r$ değerleri için ispatladı [@reiher2016]. Bu teoremleri ispatsız veriyoruz. Bundan önce B. Bollobás, Turán çizgelerinin noktalarından geçen parçalı doğrusal fonksiyonun bir alt sınır olduğunu göstermişti [@bollobas1976].

::: check chk:flga-triangle-density
1. $\rho = \frac34$ değerine hangi $t$ ve $w$ karşılık gelir ve $g(\frac34)$ kaçtır?
2. $\rho = \frac12$ olan ve $\tau$ değeri olabilecek en büyük değer olan bir çizge dizisi bulun. $\tau$ kaçtır?
3. Şekilde alt sınırın bütün yayları parabolün üstünde kalır. @thm:flga-razborov, parabol ile yay arasındaki bir nokta hakkında ne söyler?
:::
