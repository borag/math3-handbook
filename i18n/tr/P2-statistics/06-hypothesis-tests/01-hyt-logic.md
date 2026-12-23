---
title: Bir testin mantığı
source: content/P2-statistics/06-hypothesis-tests/01-hyt-logic.md
source_hash: "92fa77fd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir test, Bölüm 3'teki gibi, $X$ verisi için kurulan bir [[statistical-model]] $\{P_\theta : \theta \in \Theta\}$ ile başlar. Veriyle ilgili bir soru, $\theta$ ile ilgili bir soruya dönüşür: $\theta$, $\Theta$'nın bir kısmında mıdır, yoksa öbür kısmında mı?

::: definition def:hyt-hypotheses (Hipotezler)
Gerçek parametrenin $\Theta$'nın verilen bir alt kümesinde olduğunu söyleyen önermeye **istatistiksel hipotez** (statistical hypothesis) denir. Bir test, $\Theta_0 \cup \Theta_1 = \Theta$ olacak şekilde ayrık $\Theta_0$ ve $\Theta_1$ kümeleri üzerindeki iki hipotezi karşılaştırır:
$$ H_0 : \theta \in \Theta_0 , \qquad H_1 : \theta \in \Theta_1 . $$
Testin reddedebileceği $H_0$ hipotezine **sıfır hipotezi** (null hypothesis) denir. Testin $H_0$'ı reddettiğinde kabul ettiği $H_1$ hipotezine **alternatif hipotez** (alternative hypothesis) denir. Kümesi tek noktadan oluşan hipoteze basit hipotez, öbürlerine bileşik hipotez denir.
:::

::: lean def:hyt-hypotheses
:::

S22, sıfır ve alternatif hipotezle bir evren hakkındaki önermeler olarak, bir okul testinin test istatistiği ve anlamlılık düzeyiyle birlikte karşılaşmıştı. Burada hipotezler, bir modeldeki parametre değerlerinin kümeleridir ve model herhangi bir dağılım ailesi olabilir.

İki hipotez eşit rol oynamaz. Sıfır hipotezi, veri aksini söylemedikçe koruduğumuz önermedir. Uyku çalışmasında $\Theta$, kazancın $\mu$ ortalamalarının kümesidir ve sıfır hipotezi $\mu = 0$'dır: ikinci ilaç hiçbir şey katmaz. $\mu > 0$ alternatifi ise bir araştırmacının desteklemek istediği iddiadır.

::: definition def:hyt-test (Test)
Verinin $H_0$'dan ne kadar uzak olduğunu ölçmek için seçilen bir [[statistic]] $T = T(X)$'e **test istatistiği** (test statistic) denir. Bir test, $T$ veri görülmeden önce belirlenen bir $R$ kümesine düştüğünde $H_0$'ı reddeder; bu kümeye **ret bölgesi** (rejection region) denir. $T$'nin büyük değerleri $H_0$'a karşı olduğunda bölge $R = \{t : t > c\}$ biçimindedir ve $c$ kritik değerdir. Test, $T(x) \in R$ ise $\phi(x) = 1$, aksi hâlde $\phi(x) = 0$ olan $\phi$ fonksiyonudur.
:::

::: lean def:hyt-test
:::

Test, $H_0$'ı güçlü anlamda “kabul” etmez. $T \notin R$ olduğunda test, verinin $H_0$'ı reddetmek için yeterli neden vermediğini söyler. @pit:hyt-accept bu noktaya geri döner.

::: example ex:hyt-tea (Çay tadan hanım)
R. A. Fisher, deneyler üzerine kitabına, bir fincana önce sütün mü yoksa çayın mı konulduğunu tadarak anlayabildiğini söyleyen bir hanımla başladı [@fisher1935]. Deney ona, her türden dört tane olmak üzere rastgele sırayla sekiz fincan verir ve hanım, önce süt konulan dört fincanı söylemelidir.

$T$, hanımın söylediği dört fincan içindeki önce süt konulanların sayısı olsun. $H_0$ altında hanım iki türü ayırt edemez. O zaman sekiz fincandan dört fincan seçmesi rastgele bir seçimdir ve $T$ [[hypergeometric-distribution|hipergeometrik dağılıma]] sahiptir:
$$ P_0(T = t) = \frac{\binom4t \binom4{4-t}}{\binom84} , \qquad t = 0, 1, 2, 3, 4 . $$
Paylar $\binom84 = 70$ üzerinden 1, 16, 36, 16 ve 1'dir. $H_0$'ı yalnızca $T = 4$ iken reddeden test, $\frac1{70} = 0.0143$ olasılıkla yanlış yere reddeder. $\{3, 4\}$ bölgesi, $H_0$ altında $\frac{17}{70} = 0.243$ olasılıkla reddederdi. Bu, becerinin ikna edici bir kanıtı için fazla sık bir reddetmedir.
:::

## İki hata

Bir test iki şekilde yanılabilir. $H_0$ doğruyken onu reddedebilir; S22 buna birinci tür hata demişti. $H_1$ doğruyken $H_0$'ı reddetmeyebilir; S22 buna ikinci tür hata demişti. Jerzy Neyman ve Egon Pearson 1933'te bu iki hatayı birinci ve ikinci tür hatalar olarak adlandırdı [@neyman1933]. @fig:hyt-opening, ikisinin olasılığını iki yoğunluğun altındaki alanlar olarak gösteriyor.

::: definition def:hyt-size (Büyüklük ve düzey)
$R$ ret bölgeli bir testin **büyüklüğü** (size), birinci tür hatanın en büyük olasılığıdır:
$$ \alpha^* = \sup_{\theta \in \Theta_0} P_\theta(T \in R) . $$
Büyüklüğü en çok $\alpha$ olan bir testin **anlamlılık düzeyi** (significance level) $\alpha$'dır.
:::

::: lean def:hyt-size
:::

Basit bir sıfır hipotezi için büyüklük, tek bir sayı olan $P_{\theta_0}(T \in R)$'dır. Bileşik bir sıfır hipotezi için büyüklük, $\Theta_0$ üzerindeki en kötü durumdur. Olağan düzeyler 0.05 ve 0.01'dir. Bunlar alışkanlıktır, doğa yasası değildir.

::: definition def:hyt-power-function (Güç fonksiyonu)
$R$ ret bölgeli bir testin **güç fonksiyonu** (power function) şudur:
$$ \beta(\theta) = P_\theta(T \in R) , \qquad \theta \in \Theta . $$
:::

::: lean def:hyt-power-function
:::

Güç fonksiyonu iki hatayı da içerir. $\Theta_0$ üzerinde birinci tür hata olasılığıdır ve büyüklük, $\beta$'nın orada supremumudur. $\Theta_1$ üzerinde testin $\theta$'daki gücüdür, yani doğru reddetme olasılığıdır ve $1 - \beta(\theta)$ ikinci tür hata olasılığıdır. İyi bir testte $\beta$, $\Theta_0$ üzerinde küçük, $\Theta_1$ üzerinde büyüktür.

## z testi

En basit durum, iki hata arasındaki ödünleşmeyi gösterir.

::: proposition prop:hyt-power-normal (Tek yönlü z testinin gücü)
$X_1, \ldots, X_n$, $\sigma$ bilinen $\mathcal N(\mu, \sigma^2)$ dağılımından bir [[iid-sample]] olsun. $H_0 : \mu \le \mu_0$ hipotezini $H_1 : \mu > \mu_0$ karşısında,
$$ Z = \frac{\sqrt n (\bar X_n - \mu_0)}{\sigma} > z_\alpha $$
olduğunda reddeden testin güç fonksiyonu $\beta(\mu) = \Phi\bigl(\sqrt n\, d - z_\alpha\bigr)$'dır; burada $d = \frac{\mu - \mu_0}{\sigma}$. $\beta$ fonksiyonu artandır ve testin büyüklüğü $\alpha$'dır.
:::

::: proof
$P_\mu$ altında $\bar X_n \sim \mathcal N(\mu, \frac{\sigma^2}{n})$ olduğundan $Z = \sqrt n\, d + W$ ve $W \sim \mathcal N(0, 1)$ olur. O zaman, $\Phi$'nin simetrisinden dolayı şu olur:
$$ \beta(\mu) = P(W > z_\alpha - \sqrt n\, d) = 1 - \Phi(z_\alpha - \sqrt n\, d) = \Phi(\sqrt n\, d - z_\alpha) , $$
$\Phi$ artan olduğundan $\beta$ da $\mu$'ye göre artandır. $\beta$'nın $\mu \le \mu_0$ üzerindeki supremumu $\beta(\mu_0) = \Phi(-z_\alpha) = \alpha$'dır.
:::

::: lean prop:hyt-power-normal
:::

$d$ sayısı, etkinin $\sigma$ birimi cinsinden değeridir. Güç, $\mu$, $\mu_0$, $\sigma$ ve $n$'ye yalnızca $\sqrt n\, d$ aracılığıyla bağlıdır. @fig:hyt-power, $\beta$'yı üç örneklem büyüklüğü için çiziyor.

::: figure fig:hyt-power {fig=p2-hyt-power width=1}
Büyüklüğü 0.05 olan tek yönlü z testinin $n = 10$, 40 ve 160 için $\Phi(\sqrt n\, d - 1.645)$ güç fonksiyonları, $d$ etkisine karşı. Üçü de $d = 0$'da 0.05'ten geçer. $n$ her dört katına çıktığında, testin verilen güçle saptadığı etki yarıya iner.
:::

Daha küçük bir $\alpha$ her eğriyi sağa kaydırır: daha seyrek yanlış yere reddeden bir test, aynı zamanda daha seyrek saptar. $n$ sabitken iki hata birbiriyle ödünleşir. İkisini birden yalnızca daha fazla veri düşürür.

Formül, seçilen bir güç için örneklem büyüklüğünü verir. $d$ etkisinde $1 - b$ gücü için $\sqrt n\, d - z_\alpha \ge z_b$ olmalıdır, yani
$$ n \ge \Bigl(\frac{z_\alpha + z_b}{d}\Bigr)^2 . $$
$\alpha = 0.05$, güç 0.9 ve $d = 0.5$ için $n \ge \bigl(\frac{1.645 + 1.282}{0.5}\bigr)^2 = 34.3$ bulunur, yani 35 gözlem gerekir. $d$'yi yarıya indirmek $n$'yi dörtle çarpar.

::: pitfall pit:hyt-accept (Reddetmemek, sıfır hipotezini ispatlamak değildir)
$H_0$'ı reddetmeyen bir test, $H_0$'ın doğru olduğunu göstermiş olmaz. $n = 10$ ve $d = 0.25$ etkisi için büyüklüğü 0.05 olan z testinin gücü $\Phi(\sqrt{10} \cdot 0.25 - 1.645) = 0.196$'dır ve test etkiyi 0.804 olasılıkla kaçırır. Bir etkiyi saptayamayacak kadar küçük bir çalışma, etkinin yokluğu hakkında çok az şey söyler. Fisher bunu şöyle dile getirdi: sıfır hipotezi hiçbir zaman ispatlanmaz ya da kesinleştirilmez, olsa olsa çürütülebilir [@fisher1935; @miller2026h]. Hükümle birlikte testin gücünü ya da etki için bir güven aralığını bildirin.
:::

::: check chk:hyt-logic
1. Çay deneyinde, $T \ge 3$ olduğunda reddeden testin büyüklüğünü verin ve Fisher'ın neden $\{4\}$ bölgesini kullandığını açıklayın.
2. $n = 25$, $\sigma = 2$ ve $\alpha = 0.05$ olan z testi için $\mu = \mu_0 + 1$ noktasındaki gücü verin.
3. Büyüklüğü 0.01 olan z testi, $d = 0.5$ için 0.9 gücüne ulaşmak üzere kaç gözlem ister? $z_{0.01} = 2.326$ alın.
:::
