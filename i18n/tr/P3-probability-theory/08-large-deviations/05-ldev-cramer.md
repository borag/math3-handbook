---
title: Cramér teoremi
source: content/P3-probability-theory/08-large-deviations/05-ldev-cramer.md
source_hash: "6ac63c32"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:ldev-upper içindeki üst sınırın eşleşen bir alt sınırı vardır ve ikisi birlikte, uygun $A$ kümeleri için $\frac1n \log \mathbb{P}(S_n/n \in A)$ ifadesinin $-\inf_A I$ değerine yakınsadığını söyler. Bu kısım teoremi eğme yöntemiyle ispatlar: önce para için, sonra moment üreten fonksiyonu sonlu olan her dağılım için.

## Para için alt sınır

@eq:ldev-coin-tilt denklemine $\theta = \log 1.5$ ve $I = I(0.6)$ ile dönün. $\delta > 0$ seçin ve yalnızca $0.6n \le S_n < (0.6 + \delta) n$ penceresine bakın. Bu pencerede
$$ W = e^{-\theta S_n + n\Lambda(\theta)} = e^{-nI} \, e^{-\theta (S_n - 0.6n)} \ge e^{-nI} \, e^{-\theta\delta n} , $$
olur ve buradan şu elde edilir:
$$ \mathbb{P}(S_n \ge 0.6n) \ge e^{-n(I + \theta\delta)} \, \mathbb{P}_\theta\big(0.6n \le S_n < (0.6 + \delta) n\big) . $$ {#eq:ldev-window}
$\mathbb{P}_\theta$ altında atışların beklenen değeri $0.6$ ve varyansı $0.24$'tür. Merkezî limit teoremine (@thm:chf-clt) göre pencere olasılığı $\frac12$ değerine yakınsar: bu, $(S_n - 0.6n)/\sqrt{0.24 n}$ ifadesinin $[0, \delta\sqrt{n/0.24})$ aralığında olma olasılığıdır. $\delta = 0.05$ için Go programı $n = 100$'de $0.36383$, $n = 1000$'de $0.51308$ verir. @eq:ldev-window eşitsizliğinin $\frac1n \log$ değerini alın:
$$ \liminf_{n \to \infty} \frac1n \log \mathbb{P}(S_n \ge 0.6n) \ge -I - \theta\delta . $$
Bu, her $\delta > 0$ için geçerlidir. Bu yüzden sol taraf en az $-I$ olur ve @eq:ldev-coin-limit bir kez daha hiçbir sayım yapmadan çıkar.

@fig:ldev-proof içindeki resim fikri gösteriyor. Hilesiz madenî paranın dağılımı, bir $k$ noktasında, eğilmiş dağılımın o noktadaki değeri ile $W(k)$ ağırlığının çarpımıdır. $k = 60$ civarında eğilmiş dağılım büyüktür ve ağırlık, dar bir pencerede $1$'e yakın olan $e^{-\theta(k - 60)}$ çarpanı dışında $e^{-nI}$'dir.

::: figure fig:ldev-proof {fig=p3-ldev-proof width=1.0 panels=2}
$n = 100$ atış ve $x = 0.6$ için eğme yoluyla alt sınır. (a) $S_n$ dağılımı, hilesiz madenî para altında (noktalar) ve tura olasılığı $0.6$ olan eğilmiş para altında (daireler); gölgeli $60 \le k < 65$ penceresi eğilmiş dağılımın $0.364$ kütlesini tutar. (b) $\log_{10}$ ölçeğinde hilesiz madenî paranın dağılımı (noktalar), eğilmiş dağılım (daireler) ile $\log_{10} W(k)$ ağırlığının (çizgi) toplamıdır; ağırlık $k = 60$'ta $-nI(0.6)/\log 10 = -0.874$ değerindedir.
:::

## Büyük sapmalar ilkesi

Genel bir ifade için tek noktalar çok küçüktür: $X$'in yoğunluğu varsa her $x$ için $\mathbb{P}(S_n/n = x) = 0$ olur. Bu yüzden ifade, üst sınır için kapalı kümeleri, alt sınır için açık kümeleri kullanır.

::: definition def:ldev-ldp (Büyük sapmalar ilkesi)
$I : \mathbb{R} \to [0, \infty]$ alttan yarı sürekli olsun. $\mathbb{R}$ üzerindeki $\nu_1, \nu_2, \ldots$ olasılıkları şu iki koşulu sağlıyorsa bunlar $I$ oran fonksiyonuyla **büyük sapmalar ilkesi**ni (large deviation principle) sağlar:
$$ \begin{gathered} \limsup_{n \to \infty} \frac1n \log \nu_n(F) \le -\inf_{x \in F} I(x) \quad \text{şu kapalı kümelerin her biri için: } F , \\ \liminf_{n \to \infty} \frac1n \log \nu_n(G) \ge -\inf_{x \in G} I(x) \quad \text{şu açık kümelerin her biri için: } G . \end{gathered} $$
Aynı tanım, @sec:ldev-sanov içindeki sonlu küme üzerindeki dağılımların kümesi gibi, bir metrik uzay üzerindeki olasılıklar için de geçerlidir.
:::

$A$, $\inf_{\bar A} I = \inf_{A^\circ} I$ koşulunu sağlayan bir küme ise ($\bar A$ kapanış, $A^\circ$ iç), iki sınır buluşur ve $\frac1n \log \nu_n(A) \to -\inf_A I$ olur. $x$ ortalamanın üstündeyse ve $I$ fonksiyonu $x$'te sürekliyse $[x, \infty)$ aralığı böyle bir kümedir.

## Teorem ve ispatı

::: theorem thm:ldev-cramer (Cramér teoremi)
$X_1, X_2, \ldots$, bağımsız ve aynı dağılımlı gerçek rastgele değişkenler olsun. Kümülant üreten fonksiyonları $\Lambda$, tüm $\mathbb{R}$ üzerinde sonlu olsun; ortalaması $m$, oran fonksiyonu $I$ olsun. $S_n = X_1 + \cdots + X_n$ olsun.

1. $S_n / n$ dağılımları, $I$ oran fonksiyonuyla büyük sapmalar ilkesini sağlar.
2. $\mathbb{P}(X_1 \ge x) > 0$ olan her $x \ge m$ için $\frac1n \log \mathbb{P}(S_n \ge nx) \to -I(x)$ olur.
:::

Bu teoreme **Cramér teoremi** (Cramér's theorem) denir. İspat beş adımdır. $r$ ve $s$, $X_1$'in esas infimum ve esas supremum anlamındaki en küçük ve en büyük değerleri olsun: $\mathbb{P}(r \le X_1 \le s) = 1$ ve her $a < s$ için $\mathbb{P}(X_1 \ge a) > 0$, her $b > r$ için $\mathbb{P}(X_1 \le b) > 0$. Bunlar sonsuz olabilir. $X_1$ sabitse $S_n/n = m$ olur ve $I$, $m$'de $0$, başka yerde $\infty$ değerini alır; iki madde de doğrudan çıkar. O hâlde $r < s$ olsun.

::: proof
Adım 1, üst sınır. @thm:ldev-upper teoreminin 3. maddesi $\frac1n \log \mathbb{P}(S_n/n \in F) \le \frac1n \log 2 - I(F)$ verir ve $\frac1n \log 2 \to 0$ olur.

Adım 2, bir indirgeme. $G$ açık olsun. Her $x \in G$ için $(x - \delta, x + \delta) \subseteq G$ olacak bir $\delta > 0$ vardır. Bu yüzden, $I(x) < \infty$ olan her $x$ ve her $\delta > 0$ için
$$ \liminf_{n \to \infty} \frac1n \log \mathbb{P}\big(\lvert S_n/n - x \rvert < \delta\big) \ge -I(x) , $$ {#eq:ldev-local-lower}
eşitsizliğini ispatlamak yeterlidir; sonra $x \in G$ üzerinden $-I(x)$'in supremumu alınır.

Adım 3, $I(x) < \infty$ olan noktalar $[r, s]$ içindedir. $x > s$ olsun. $X_1 \le s$ olduğundan $\theta \ge 0$ için $\Lambda(\theta) \le \theta s$ olur. Bu yüzden $\theta \to \infty$ iken $\theta x - \Lambda(\theta) \ge \theta (x - s) \to \infty$ ve $I(x) = \infty$ çıkar. $x < r$ durumu aynıdır.

Adım 4, $r < x < s$ olan $x$ noktaları. $g(\theta) = \theta x - \Lambda(\theta)$ olsun; @prop:ldev-convex gereğince $g$, $\mathbb{R}$ üzerinde içbükey ve türevlenebilirdir. $x < a < s$ olacak şekilde bir $a$ seçin. $\theta \ge 0$ için $\mathbb{E}[e^{\theta X_1}] \ge e^{\theta a} \mathbb{P}(X_1 \ge a)$ olduğundan
$$ g(\theta) \le \theta (x - a) - \log \mathbb{P}(X_1 \ge a) \to -\infty \qquad (\theta \to \infty) . $$
Aynı biçimde $\theta \to -\infty$ iken $g(\theta) \to -\infty$ olur. Böylece sürekli $g$ fonksiyonu bir $\theta$ noktasında maksimuma ulaşır; orada $g'(\theta) = 0$, yani $\Lambda'(\theta) = x$ ve $I(x) = g(\theta)$ olur. Bu $\theta$ ile eğin. @prop:ldev-tilted-mean önermesinin 3. maddesine göre, $A = \{\lvert S_n - nx \rvert < n\delta\}$ ile,
$$ \mathbb{P}(A) = \mathbb{E}_\theta\big[ e^{-\theta S_n + n\Lambda(\theta)} \mathbf{1}_A \big] \ge e^{-n(\theta x - \Lambda(\theta)) - n\lvert\theta\rvert\delta} \, \mathbb{P}_\theta(A) = e^{-n I(x) - n\lvert\theta\rvert\delta} \, \mathbb{P}_\theta(A) , $$
olur; çünkü $A$ üzerinde $-\theta S_n \ge -\theta n x - \lvert\theta\rvert n\delta$ geçerlidir. @prop:ldev-tilted-mean önermesinin 2. maddesine göre, $\mathbb{P}_\theta$ altında $X_i$ bağımsız ve aynı dağılımlıdır; beklenen değerleri $x$, varyansları sonlu $\Lambda''(\theta)$'dır. Zayıf yasa (@thm:weak-law) gereğince $\mathbb{P}_\theta(A) \to 1$ olur. Böylece @eq:ldev-local-lower eşitsizliğinin sol tarafı en az $-I(x) - \lvert\theta\rvert\delta$ olur. Pencere olasılığı $\delta$ küçüldükçe azalır, bu yüzden aynı sınır, sağ tarafta $\delta$ yerine her daha küçük $\delta' > 0$ için de geçerlidir. $\delta' \to 0$ alın.

Adım 5, uç noktalar. $s$ sonlu olsun. $\theta \ge 0$ için $\theta s - \Lambda(\theta) = -\log \mathbb{E}[e^{\theta(X_1 - s)}]$ olur ve $e^{\theta(X_1 - s)}$, $\theta \to \infty$ iken $1$ ile sınırlı kalarak $\mathbf{1}\{X_1 = s\}$ değerine azalır. Baskın yakınsaklık ve @prop:ldev-rate-properties önermesinin 3. maddesi ile (burada $s \ge m$), $I(s) = -\log \mathbb{P}(X_1 = s)$ bulunur. Bu sonluysa
$$ \mathbb{P}\big(\lvert S_n/n - s \rvert < \delta\big) \ge \mathbb{P}(X_1 = \cdots = X_n = s) = e^{-n I(s)} , $$
olur ve bu, $x = s$ için @eq:ldev-local-lower eşitsizliğini verir. $r$ noktası da aynıdır. Bu, 1. maddeyi ispatlar.

2\. madde için üst sınır, @thm:ldev-upper teoreminin 1. maddesidir. $x < s$ ise Adım 4'e göre $I$, $[m, s)$ üzerinde sonludur ve dışbükey bir fonksiyon, sonlu olduğu bir aralığın içinde süreklidir. 1. maddenin $G = (x, \infty)$ açık kümesiyle uygulanması $\liminf \frac1n \log \mathbb{P}(S_n \ge nx) \ge -\inf_{y > x} I(y) = -I(x)$ verir. $x = s$ ise $\mathbb{P}(S_n \ge ns) = \mathbb{P}(X_1 = s)^n = e^{-nI(s)}$ eşitliği kesin olarak geçerlidir.
:::

Demek ki Chernoff sınırı üs bakımından keskindir: daha iyi bir üstel hız mümkün değildir. İspat bir resim de düşündürür. $S_n/n$ değerinin $x$ civarında olduğu bilindiğinde terimler, ortalaması $x$ olan en ucuz dağılım olan $\mu_\theta$ eğilmiş dağılımından alınmış bir örneklem gibi davranır. @sec:ldev-sanov bunu sonlu dağılımlar için kesinleştirir.

Teorem, $\Lambda$ üzerinde hiçbir koşul olmadan geçerlidir [@dembozeitouni1998, Teorem 2.2.3]. $D_\Lambda \ne \mathbb{R}$ olduğunda $\Lambda'$ görüntü kümesi, desteğin içinden daha küçük olabilir. Bir örnek, $[0, \infty)$ üzerinde $e^{-x}/(1 + x)^3$ ile orantılı yoğunluktur; burada $\Lambda'$, $D_\Lambda$'nın $\theta = 1$ kenarında sınırlı kalır. O zaman Adım 4, $\Lambda'$ görüntü kümesinin dışındaki $x$ noktalarında geçersiz kalır ve genel ispat orada $X_1$'i keser. Cauchy dağılımında olduğu gibi $D_\Lambda = \{0\}$ ise oran her yerde $0$'dır ve teorem yalnızca olasılıkların üstel olarak azalmadığını söyler.

::: check chk:ldev-cramer
1. Hilesiz madenî para için @thm:ldev-cramer teoreminin 2. maddesi $x = 1$ için ne verir? Sonucu $\mathbb{P}(S_n = n)$ ile kontrol edin.
2. $X$ standart normal olsun. $\mathbb{P}(S_n \ge nx)$ değerini $\Phi$ ile kesin olarak hesaplayın ve $x > 0$ için 2. maddeyi doğrudan kontrol edin.
3. Adım 4 neden yalnızca $x \le s$ değil, $x < s$ ister?
:::
