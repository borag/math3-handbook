---
title: Göreli entropi ve Sanov teoremi
source: content/P3-probability-theory/08-large-deviations/06-ldev-sanov.md
source_hash: "1d655b26"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Cramér teoremi bir örneklemin ortalaması hakkındadır. Sonlu sayıda değer alan bir değişken için daha fazlasını sorabiliriz: sıklıklardan oluşan bütün bir profilin olasılığı nedir? Yanıt yine üsteldir ve üs, göreli entropidir. İspat, hiç eğme kullanmadan dizileri sayar.

## Bir zarın sıklıkları

Hilesiz bir zarı $n$ kez atın ve her yüzün oranını kaydedin. @fig:ldev-sanov içindeki (a) paneli, $n = 30$, $300$ ve $3000$ uzunluklarının her biri için $20$ deneme boyunca bu altı oranı çiziyor. Büyük sayılar yasasına göre bu oranlar $\frac16$'e yaklaşır ve yayılma $1/\sqrt{n}$ gibi küçülür. Düzgün profilden uzak bir profil, örneğin altıların üçte bir olması, üstel biçimde seyrek hâle gelir.

::: figure fig:ldev-sanov {fig=p3-ldev-sanov width=1.0 panels=2}
Hilesiz bir zarın ampirik dağılımı. (a) $n = 30$, $300$ ve $3000$ uzunluklarının her biri için $20$ denemede $1, \ldots, 6$ yüzlerinin oranları (numpy tohumu $8$), her uzunluk için bir renk, çizgilerle birleştirilmiş; kesikli çizgi $\frac16$'dir. (b) $n$ zarın toplamı $S_n$ için $-\frac1n \log \mathbb{P}(S_n \ge 4n)$ üssü (noktalar), kesin olarak hesaplanmış, $0.043253$ limitine (çizgi) karşı; bu limit @fig:ldev-tilting içindeki eğilmiş zarın göreli entropisidir.
:::

$A = \{1, \ldots, k\}$ sonlu bir alfabe olsun ve $X_1, X_2, \ldots$, $A$ üzerinde $\mu$ dağılımıyla bağımsız ve aynı dağılımlı olsun; her $a$ için $\mu_a > 0$ olsun. $A$ üzerindeki bir dağılımı $\Delta = \{\nu \in \mathbb{R}^k : \nu_a \ge 0, \ \sum_a \nu_a = 1\}$ simpleksindeki bir vektör olarak düşünürüz.

::: definition def:ldev-type (Tipler)
$x = (x_1, \ldots, x_n) \in A^n$ dizisinin tipi, $A$ üzerinde $L(x)_a = \#\{i : x_i = a\}/n$ kütleleriyle verilen $L(x)$ dağılımıdır. $A$ üzerindeki bir $\nu$ dağılımı, her $n\nu_a$ bir tam sayı ise $n$ uzunluğunda bir tiptir. Tip sınıfı $T_n(\nu) = \{x \in A^n : L(x) = \nu\}$ kümesidir. Örneklemin ampirik dağılımı $L_n = L(X_1, \ldots, X_n)$'dir.
:::

## Göreli entropi

::: definition def:ldev-relative-entropy (Göreli entropi)
$\nu$ ve $\mu$, $A$ üzerinde dağılımlar olsun. $\nu$'nün $\mu$'ye göre **göreli entropi**si (relative entropy) şudur:
$$ H(\nu \mid \mu) = \sum_{a \in A} \nu_a \log \frac{\nu_a}{\mu_a} , $$
Burada $0 \log 0 = 0$'dır ve bir $a$ için $\nu_a > 0 = \mu_a$ ise $H(\nu \mid \mu) = \infty$'dur. Herhangi bir uzay üzerindeki dağılımlar için, $\nu$'nün $\mu$'ye göre bir yoğunluğu varsa $H(\nu \mid \mu) = \int \log \frac{d\nu}{d\mu} \, d\nu$ ve yoksa $\infty$'dur (@thm:radn-radon-nikodym).
:::

İki para için, tura olasılığı $x$ olan paranın hilesiz madenî paraya göre $H$ değeri, @eq:ldev-coin-rate içindeki $I(x)$'tir. Genel olarak $H(\nu \mid \mu) \ne H(\mu \mid \nu)$'dir ve @chk:ldev-sanov bir örnek ister.

::: proposition prop:ldev-gibbs (Gibbs eşitsizliği)
$\nu$ ve $\mu$, $A$ üzerinde dağılımlar olsun.

1. $H(\nu \mid \mu) \ge 0$'dır ve eşitlik yalnızca $\nu = \mu$ için sağlanır.
2. $f : A \to \mathbb{R}$ olsun, $\theta \in \mathbb{R}$ olsun, $\Lambda(\theta) = \log \sum_a \mu_a e^{\theta f(a)}$ olsun ve $\mu_\theta$, kütleleri $\mu_a e^{\theta f(a) - \Lambda(\theta)}$ olan eğilmiş dağılım olsun. O zaman
$$ H(\nu \mid \mu) = \theta \sum_a \nu_a f(a) - \Lambda(\theta) + H(\nu \mid \mu_\theta) . $$ {#eq:ldev-gibbs}
:::

::: proof
1. $H(\nu \mid \mu) = \infty$ ise gösterilecek bir şey yoktur. Değilse $B = \{a : \nu_a > 0\}$ olsun. $\log t \le t - 1$ olduğundan ve eşitlik yalnızca $t = 1$'de sağlandığından,
$$ -H(\nu \mid \mu) = \sum_{a \in B} \nu_a \log \frac{\mu_a}{\nu_a} \le \sum_{a \in B} \nu_a \Big( \frac{\mu_a}{\nu_a} - 1 \Big) = \sum_{a \in B} \mu_a - 1 \le 0 . $$
Eşitlik için her $a \in B$ için $\mu_a = \nu_a$ gerekir; o zaman $\sum_{a \in B} \mu_a = 1$ olur, yani $\mu = \nu$.
2. $\mu$ ve $\mu_\theta$ aynı harflere pozitif kütle verir, bu yüzden iki taraf birlikte sonsuzdur. Değilse, $\nu_a > 0$ olan her $a$ için
$\log \frac{\nu_a}{\mu_a} = \log \frac{\nu_a}{\mu_\theta(a)} + \theta f(a) - \Lambda(\theta)$ olur. $\nu_a$ ile çarpın ve $a$ üzerinden toplayın.
:::

## Tipler yöntemi

Bir dizinin olasılığı yalnızca tipine bağlıdır. Her tipteki dizileri saymak keskin sınırlar verir; buna **tipler yöntemi** (method of types) denir.

::: proposition prop:ldev-types-count (Tipleri saymak)
1. $k$ harf üzerinde $n$ uzunluğunda $\binom{n + k - 1}{k - 1}$ tip vardır ve bu sayı en çok $(n + 1)^k$'dir.
2. $\nu$, $n$ uzunluğunda bir tip olsun ve $x \in T_n(\nu)$ olsun. O zaman $\mathbb{P}\big((X_1, \ldots, X_n) = x\big) = e^{-n(h(\nu) + H(\nu \mid \mu))}$'dür; burada $h(\nu) = -\sum_a \nu_a \log \nu_a$'dır.
3. $n$ uzunluğundaki her $\nu$ tipi için,
$$ (n + 1)^{-k} \, e^{-n H(\nu \mid \mu)} \le \mathbb{P}(L_n = \nu) \le e^{-n H(\nu \mid \mu)} . $$ {#eq:ldev-types}
:::

::: proof
1. Bir tip, toplamı $n$ olan $n_1, \ldots, n_k \ge 0$ sayımlarının seçimidir ve yıldızlar ve çubuklar sayımı $\binom{n + k - 1}{k - 1}$ verir. Her sayım $\{0, \ldots, n\}$ içindedir, bu yüzden en çok $(n + 1)^k$ seçim vardır.
2. Dizide $n\nu_a$ tane $a$ harfi vardır, bu yüzden olasılığı $\prod_a \mu_a^{n\nu_a} = \exp\big(n \sum_a \nu_a \log \mu_a\big)$'dır ve $\sum_a \nu_a \log \mu_a = -h(\nu) - H(\nu \mid \mu)$'dür.
3. $X_i$'lerin $\nu$ dağılımıyla bağımsız ve aynı dağılımlı olduğu olasılığa $\mathbb{P}^\nu$ diyelim. 2. madde, $\mu$ için ve $\mu$ yerine $\nu$ için uygulanınca şu elde edilir:
$$ \mathbb{P}(L_n = \nu) = \# T_n(\nu) \, e^{-n h(\nu)} e^{-n H(\nu \mid \mu)} = \mathbb{P}^\nu(L_n = \nu) \, e^{-n H(\nu \mid \mu)} . $$
Üst sınır $\mathbb{P}^\nu(L_n = \nu) \le 1$ eşitsizliğinden çıkar. Alt sınır için $\nu$'nün $\mathbb{P}^\nu$ altında en olası tip olduğunu gösteririz. $\nu'$, $n$ uzunluğunda başka bir tip olsun ve $m_a = n\nu_a$, $l_a = n\nu'_a$ yazalım. O zaman
$$ \frac{\mathbb{P}^\nu(L_n = \nu')}{\mathbb{P}^\nu(L_n = \nu)} = \prod_a \frac{m_a!}{l_a!} \, \nu_a^{\,l_a - m_a} . $$
$m, l \ge 0$ tam sayıları için $m!/l! \le m^{m - l}$'dir; çünkü $m \ge l$ iken bu, her biri en çok $m$ olan $m - l$ çarpanın çarpımıdır, $m < l$ iken ise $m$'den büyük $l - m$ çarpanın çarpımının tersidir. Böylece oran en çok $\prod_a (n\nu_a)^{m_a - l_a} \nu_a^{l_a - m_a} = n^{\sum_a (m_a - l_a)} = 1$'dir. $\nu_a = 0$ olan bir harfte $m_a = 0$ olur ve çarpan, $l_a > 0$ ise $0$, $l_a = 0$ ise $1$'dir. Demek ki $\mathbb{P}^\nu(L_n = \nu)$, toplamı $1$ olan en çok $(n + 1)^k$ sayının en büyüğüdür ve en az $(n + 1)^{-k}$'dır.
:::

$n = 10$ zar atışı için $\binom{15}{5} = 3003$ tip vardır, $n = 100$ için ise $96\,560\,646$ tip vardır. Sayı, $n$'nin bir kuvveti gibi büyür; olasılıklar ise üstel olarak değişir. @fig:ldev-types, üç harf üzerinde $20$ uzunluğundaki tipleri gösteriyor.

::: figure fig:ldev-types {fig=p3-ldev-types width=1.0 panels=2}
$\mu = (0.5, 0.3, 0.2)$ ile üç harf üzerinde $n = 20$ uzunluğundaki tipler. (a) $\Delta$ üçgeninin noktaları olarak $231$ tip ve $\mu$ (çarpı) çevresinde $H(\nu \mid \mu) = 0.05$, $0.2$ ve $0.5$ eğrileri. (b) Her tip için $\frac1n \log \mathbb{P}(L_n = \nu)$, $-H(\nu \mid \mu)$'ye karşı. Bütün noktalar $y = -H$ doğrusu ile @eq:ldev-types içindeki $y = -H - 3\log(21)/20$ doğrusu arasında yer alır.
:::

## Sanov teoremi

::: theorem thm:ldev-sanov (Sonlu alfabede Sanov teoremi)
$\mu$, $A$ üzerinde her $a$ için $\mu_a > 0$ olan bir dağılım olsun ve $L_n$, $\mu$ dağılımıyla $n$ bağımsız ve aynı dağılımlı harfin ampirik dağılımı olsun. Her $\Gamma \subseteq \Delta$ kümesi için, $\Delta$'ya göre içi $\Gamma^\circ$ olmak üzere,
$$ -\inf_{\nu \in \Gamma^\circ} H(\nu \mid \mu) \le \liminf_{n \to \infty} \frac1n \log \mathbb{P}(L_n \in \Gamma) \le \limsup_{n \to \infty} \frac1n \log \mathbb{P}(L_n \in \Gamma) \le -\inf_{\nu \in \Gamma} H(\nu \mid \mu) . $$
Özel olarak, $L_n$'nin dağılımları $\Delta$ üzerinde $H(\cdot \mid \mu)$ oran fonksiyonuyla büyük sapmalar ilkesini sağlar.
:::

Buna **Sanov teoremi** (Sanov's theorem) denir.

::: proof
Üst sınır. $L_n$ yalnızca $n$ uzunluğundaki tipleri değer olarak alır. @prop:ldev-types-count gereğince
$$ \mathbb{P}(L_n \in \Gamma) = \sum_{\nu \in \Gamma, \ \nu \text{ bir tip}} \mathbb{P}(L_n = \nu) \le (n + 1)^k \, e^{-n \inf_\Gamma H(\cdot \mid \mu)} , $$
olur ve $\frac1n \log (n + 1)^k \to 0$'dır.

Alt sınır. $\nu \in \Gamma^\circ$ olsun. $n$ uzunluğunda bir $\nu^{(n)}$ tipini, $a < k$ için $\nu^{(n)}_a = \lfloor n\nu_a \rfloor / n$ ve $\nu^{(n)}_k = 1 - \sum_{a < k} \nu^{(n)}_a$ ile tanımlayın. Her kütle $\nu_a$'dan en çok $(k - 1)/n$ kadar farklıdır, bu yüzden $\nu^{(n)} \to \nu$ olur ve büyük $n$ için $\nu^{(n)} \in \Gamma$'dır. Her $\mu_a > 0$ olduğundan $\nu \mapsto H(\nu \mid \mu)$ fonksiyonu $\Delta$ üzerinde süreklidir, yani $H(\nu^{(n)} \mid \mu) \to H(\nu \mid \mu)$ olur. @eq:ldev-types gereğince şu bulunur:
$$ \frac1n \log \mathbb{P}(L_n \in \Gamma) \ge \frac1n \log \mathbb{P}(L_n = \nu^{(n)}) \ge -\frac{k \log(n + 1)}{n} - H(\nu^{(n)} \mid \mu) \to -H(\nu \mid \mu) . $$
$\nu \in \Gamma^\circ$ üzerinden supremum alın. Büyük sapmalar ilkesi için, $H(\cdot \mid \mu)$ sürekli olduğundan özel olarak alttan yarı sürekli olduğuna dikkat edin ve iki sınırı kapalı bir $F$ kümesi için $\Gamma = F$'ye, açık bir $G$ kümesi için $\Gamma = G$'ye uygulayın. O zaman birinci durumda $\bar\Gamma = F$, ikinci durumda $\Gamma^\circ = G$ olur.
:::

Sanov, teoremi $\mathbb{R}$ üzerindeki dağılımlar için, topoloji olarak dağılımların zayıf yakınsamasıyla ispatladı [@sanov1957]. Sonlu durum ana fikri zaten içerir: bir profil kümesinin olasılığını en olası profili belirler ve üstel ölçekte profillerin sayısı önemli değildir.

## Cramér oranı, en küçük göreli entropi olarak

Örneklem ortalaması ampirik dağılımın bir fonksiyonudur: $A \subseteq \mathbb{R}$ iken $S_n/n = \sum_a a \, (L_n)_a$'dır. Böylece Sanov teoremi, sonlu dağılımlar için Cramér teoremini içerir ve oran bir minimumla verilir.

::: theorem thm:ldev-contraction (Sonlu alfabede daraltma ilkesi)
$A \subseteq \mathbb{R}$ sonlu olsun, $\mu$ her $a$ için $\mu_a > 0$ olan bir dağılım olsun ve $I$ onun oran fonksiyonu olsun. $\min A$ ile $\max A$ arasında kesin olarak yer alan her $x$ için
$$ I(x) = \min \Big\{ H(\nu \mid \mu) : \nu \in \Delta, \ \sum_a a \, \nu_a = x \Big\} , $$
olur ve minimum yalnızca $\Lambda'(\theta) = x$ olan $\mu_\theta$ eğilmiş dağılımında sağlanır.
:::

::: proof
$\nu$'nün ortalaması $x$ olsun. $f(a) = a$ ile @eq:ldev-gibbs gereğince her $\theta$ için
$$ H(\nu \mid \mu) = \theta x - \Lambda(\theta) + H(\nu \mid \mu_\theta) \ge \theta x - \Lambda(\theta) , $$
olur, yani $H(\nu \mid \mu) \ge I(x)$'dir. @thm:ldev-cramer ispatının 4. adımına göre $\Lambda'(\theta) = x$ olan bir $\theta$ vardır. O zaman @prop:ldev-tilted-mean gereğince $\mu_\theta$'nın ortalaması $x$'tir ve $\nu = \mu_\theta$ ile @eq:ldev-gibbs gereğince $H(\mu_\theta \mid \mu) = \theta x - \Lambda(\theta) = I(x)$'tir. $H(\nu \mid \mu) = I(x)$ ise $H(\nu \mid \mu_\theta) = 0$ olur ve @prop:ldev-gibbs içindeki 1. madde gereğince $\nu = \mu_\theta$'dır.
:::

Ad, genel bir olgudan gelir. $\nu_n$ dağılımları, iyi bir $J$ oranıyla, yani $\{J \le a\}$ kümeleri kompakt olan bir oranla, büyük sapmalar ilkesini sağlasın. $f$ sürekli ise $\nu_n$'nin $f$ altındaki görüntüleri, $y \mapsto \inf\{J(\nu) : f(\nu) = y\}$ oranıyla bir büyük sapmalar ilkesini sağlar [@dembozeitouni1998, Teorem 4.2.1]. Kompakt $\Delta$ simpleksinde alttan yarı sürekli her oran iyidir. $f$ fonksiyonu, $L_n$ içindeki bilgiyi tek bir sayıya daraltır.

Zar ve $x = 4$ için, Go fonksiyonu `Gibbs`, @fig:ldev-tilting içindeki eğilmiş dağılımı $\theta = 0.174629$ ile bulur ve `RelEntropy` $H(\mu_\theta \mid \mu) = 0.043253$ verir. Test, bunun `Rate` ile hesaplanan $I(4)$ değerine eşit olduğunu kontrol eder. Ayrıca ortalaması $4$ olan başka bir dağılımın, yani $3$ ve $5$ üzerinde $\frac12$ kütlesi olan dağılımın, daha büyük bir göreli entropisi olduğunu da kontrol eder. Teorem, @sec:ldev-upper kısmındaki tabloları da açıklar: zarların ortalamasının $4$ ya da daha fazla olduğu bilindiğinde, en olası yol her yüzün eğilmiş dağılımın sıklığıyla görünmesidir. @fig:ldev-sanov içindeki (b) paneli, $\mathbb{P}(S_n \ge 4n)$ üssünün $0.043253$'e yaklaştığını gösteriyor.

::: check chk:ldev-sanov
1. $\nu = (0.4, 0.6)$ ve $\mu = (0.5, 0.5)$ olan paralar için $H(\mu \mid \nu)$ değerini hesaplayın ve $H(\nu \mid \mu) = 0.020136$ ile karşılaştırın.
2. $3$ harf üzerinde $4$ uzunluğunda kaç tip vardır? $\nu_1 = 0$ olanları sıralayın.
3. Hilesiz zar için $\Gamma = \{\nu : \nu_6 \ge \frac13\}$ olsun. $\Gamma$ içinde hangi dağılımın göreli entropisi en küçüktür? Simetriyle tahmin edin.
:::
