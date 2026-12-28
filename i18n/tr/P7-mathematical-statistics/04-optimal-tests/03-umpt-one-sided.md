---
title: Bir aralığın içinde reddeden testler
source: content/P7-mathematical-statistics/04-optimal-tests/03-umpt-one-sided.md
source_hash: "1361630a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yeni bir tablet eskisi gibi etki etmelidir. Etkisi $\theta$ bir fark olarak ölçülür ve yetkili kurum $-0.2$ ile $0.2$ arasındaki bir farkı kabul eder. İspat yükü üreticidedir. Bu yüzden hipotez $\lvert \theta \rvert \ge 0.2$'dir ve bir ret, iki tabletin neredeyse eşit olduğunu söyler. Bu *eşdeğerlik* testi için bir UMP test vardır.

## Tek bir gerçek parametre

Bu kısımda ve sonrakinde model, tek parametreli bir üstel ailedir:
$$ p_\theta(x) = e^{\theta T(x) - A(\theta)} \, h(x) , \qquad \theta \in \Theta , $$ {#eq:umpt-one-parameter}
Yoğunluklar σ-sonlu bir $\mu$ ölçüsüne göredir. $\Theta$ kümesi doğal parametre uzayının içinde bir aralıktır ve $T$ hemen hemen kesin olarak sabit değildir. Bütün $P_\theta$'ların sıfır kümeleri aynıdır.

Çarpımları da integrallenebilir olan iki integrallenebilir $a(T)$ ve $b(T)$ fonksiyonu için ve $T$'nin bağımsız bir kopyası $T'$ için
$$ \operatorname{Cov}\big( a(T), b(T) \big) = \tfrac12 \, E \big[ \big( a(T) - a(T') \big) \big( b(T) - b(T') \big) \big] . $$ {#eq:umpt-two-copies}
olur. Bunu görmek için sağ tarafı çarparak açın. $a$ ve $b$ azalmayansa sağdaki çarpım hiçbir yerde negatif değildir, bu yüzden kovaryans en az $0$'dır. $a$ kesin artan ise ve $b(T)$ hemen hemen kesin olarak sabit değilse kovaryans pozitiftir.

::: lemma lem:umpt-monotone (Monoton bir fonksiyonun ortalaması monotondur) {lean="none: Mathlib has no exponential families of this kind"}
$\psi$ sınırlı ve azalmayan olsun ve $\psi(T)$ hemen hemen kesin olarak sabit olmasın. O zaman $\theta \mapsto E_\theta \psi(T)$, $\Theta$ üzerinde kesin artandır.
:::

::: proof
$\theta < \theta'$ için $g(t) = e^{(\theta' - \theta) t - A(\theta') + A(\theta)}$ olsun. O zaman $E_{\theta'} \psi(T) = E_\theta \, g(T) \psi(T)$ ve $E_\theta \, g(T) = 1$'dir. Demek ki $E_{\theta'} \psi(T) - E_\theta \psi(T)$ farkı, $g(T)$ ve $\psi(T)$'nin $P_\theta$ altındaki kovaryansıdır. $g$ kesin artan olduğundan @eq:umpt-two-copies gereğince kovaryans pozitiftir.
:::

## İki kesim noktası

Bir aralığın içinde reddeden bir testin iki kesim noktası ve belki kesim noktalarında iki olasılığı vardır. Sıradaki lemma, atomlu ya da atomsuz her $T$ dağılımı için, iki denkleme uyan kesim noktalarını bulur. Olasılık ölçeğinde sabit genişlikte bir pencereyi kaydırır.

$T$'nin dağılım fonksiyonu $F$, $F(t-) = P(T < t)$ ve kantil fonksiyonu $Q(v) = \inf \{t : F(t) \ge v\}$ olsun. $V$, $(0, 1)$ üzerinde düzgün dağılımlıysa $Q(V)$'nin dağılımı $T$'ninkidir. $0 < w < 1$ ve $0 \le a \le 1 - w$ için $\psi_a(t)$, $(F(t-), F(t))$ aralığının $(a, a + w)$ penceresinin içinde kalan payı olsun. $F(t-) = F(t)$ ise, $F(t) \in (a, a + w)$ için $\psi_a(t) = 1$, değilse $\psi_a(t) = 0$ olsun.

::: lemma lem:umpt-constants (İki koşul için iki kesim noktası) {lean="none: Mathlib has quantile functions, but no tests with two conditions"}
$0 < w < 1$ olsun.

1. Her $a \in [0, 1 - w]$ için, $(C_1, C_2)$ üzerinde $\psi_a = 1$ ve $[C_1, C_2]$ dışında $\psi_a = 0$ olacak biçimde $-\infty \le C_1 \le C_2 \le \infty$ kesim noktaları vardır. Ayrıca $E \, \psi_a(T) = w$'dir.
2. $g$ azalmayan ve $E \lvert g(T) \rvert < \infty$ olsun. O zaman $a \mapsto E \, g(T) \psi_a(T)$, $[0, 1 - w]$ üzerinde sürekli ve azalmayandır ve bir $a$ için $w \, E \, g(T)$'ye eşittir.
:::

::: proof
*Madde 1.* $C_1 = \inf \{t : F(t) > a\}$ ve $C_2 = \sup \{t : F(t-) < a + w\}$ olsun. $t < C_1$ için $F(t) \le a$, $t > C_2$ için $F(t-) \ge a + w$ olur. İki durumda da $\psi_a(t) = 0$'dır. $C_1 < t < C_2$ olsun. Bir $s < t$ için $F(s) > a$'dır, bu yüzden $F(t-) > a$ olur. Bir $s > t$ için $F(s-) < a + w$'dir, bu yüzden $F(t) < a + w$ olur. Buradan bütün $[F(t-), F(t)]$ aralığı pencerenin içindedir ve $\psi_a(t) = 1$'dir.

Şimdi $V$ düzgün dağılımlı olsun. Bir $t$ atomu için $Q(V) = t$ verildiğinde $V$, $(F(t-), F(t))$ üzerinde düzgün dağılımlıdır. $Q(V)$ bir atom değilse $V = F(Q(V))$'dir. Demek ki $\psi_a(Q(V))$, $Q(V)$ verildiğinde $a < V < a + w$ olayının koşullu olasılığıdır. Buradan $E \lvert g(T) \rvert < \infty$ olan her $g$ için şu çıkar:
$$ E \, g(T) \psi_a(T) = E \big[ g(Q(V)) \, ; \, a < V < a + w \big] = \int_a^{a + w} g(Q(v)) \, dv . $$ {#eq:umpt-window}
$g = 1$ için bu $w$'dir. Özellikle $C_1 \le C_2$'dir, çünkü $\psi_a$, $0$ değildir.

*Madde 2.* @eq:umpt-window içindeki integral $a$'ya göre süreklidir. $g \circ Q$ fonksiyonu azalmayandır, bu yüzden bir pencere üzerindeki integral, pencere sağa kayarsa azalmaz. Birinci pencere $(0, w)$ üzerindeki ortalaması en çok $(0, 1)$ üzerindeki ortalaması kadar, son pencere üzerindeki ortalaması ise en az o kadardır. Demek ki integral $a = 0$ için en çok $w \, E \, g(T)$, $a = 1 - w$ için en az bu sayıdır. Ara değer teoremi (@thm:intermediate-value) $a$'yı verir.
:::

## En iyi eşdeğerlik testi

::: theorem thm:umpt-equivalence (En iyi eşdeğerlik testi) {lean="none: Mathlib has no optimal tests"}
@eq:umpt-one-parameter modelinde $\theta_1 < \theta_2$, $\Theta$ içinde ve $0 < \alpha < 1$ olsun. Şunu test edin:
$$ H_0 : \theta \le \theta_1 \text{ ya da } \theta \ge \theta_2 \qquad \text{alternatif:} \qquad H_1 : \theta_1 < \theta < \theta_2 . $$

1. Açık bir $(C_1, C_2)$ aralığı üzerinde $\psi = 1$ ve $[C_1, C_2]$ dışında $\psi = 0$ olan, $E_{\theta_1} \phi^* = E_{\theta_2} \phi^* = \alpha$ koşulunu sağlayan bir $\phi^* = \psi(T)$ testi vardır. Kesim noktaları sonludur.
2. Böyle her test $\alpha$ düzeyinde UMP'dir.
3. $\theta < \theta_1$ için ve $\theta > \theta_2$ için, $E_{\theta_1} \phi = E_{\theta_2} \phi = \alpha$ olan bütün $\phi$ testleri arasında ret olasılığı en küçük olan bu testtir.
:::

::: proof
*Madde 1.* @lem:umpt-constants lemmasını $T$'nin $\theta_1$ altındaki dağılımı için $w = \alpha$ ve $g(t) = e^{(\theta_2 - \theta_1) t - A(\theta_2) + A(\theta_1)}$ ile kullanın. O zaman $E_{\theta_1} g(T) = 1$'dir ve $E_{\theta_1} g(T) \psi_a(T) = \alpha$ koşulu $E_{\theta_2} \psi_a(T) = \alpha$ demektir. $\psi$, madde 1'deki gibi herhangi bir fonksiyon olsun. $C_1 = -\infty$ ise $\psi$ artmayandır. Hemen hemen kesin olarak sabit değildir, çünkü ortalaması $\alpha \in (0, 1)$'dir, $T$ sabit değildir ve $\psi$ bir nokta dışında $0$ ya da $1$'dir. $-\psi$ için @lem:umpt-monotone gereğince $E_{\theta_2} \psi(T) < E_{\theta_1} \psi(T)$ elde ederiz; bu bir çelişkidir. Aynı yolla $C_2 < \infty$ olur.

*Madde 2.* $\theta_1 < \theta < \theta_2$, $s_1 = \theta - \theta_1$ ve $s_2 = \theta_2 - \theta$ olsun. $k_1, k_2 > 0$ olan $r(t) = k_1 e^{-s_1 t} + k_2 e^{s_2 t}$ fonksiyonu kesin dışbükeydir. $C_1 < C_2$ ise $r(C_1) = r(C_2) = 1$ denklemlerinin çözümü şudur:
$$ k_1 = \frac{e^{s_2 C_2} - e^{s_2 C_1}}{D} , \qquad k_2 = \frac{e^{-s_1 C_1} - e^{-s_1 C_2}}{D} , \qquad D = e^{s_2 C_2 - s_1 C_1} - e^{s_2 C_1 - s_1 C_2} , $$
burada bütün farklar pozitiftir. $C_1 = C_2 = C$ ise $k_1 = \frac{s_2}{s_1 + s_2} e^{s_1 C}$ ve $k_2 = \frac{s_1}{s_1 + s_2} e^{-s_2 C}$ alın; böylece $r(C) = 1$ ve $r'(C) = 0$ olur. İki durumda da $(C_1, C_2)$ üzerinde $r < 1$, $[C_1, C_2]$ dışında $r > 1$'dir. $e^{\theta t}$ ile çarpın: $\phi^*$, $e^{\theta T} > k_1 e^{\theta_1 T} + k_2 e^{\theta_2 T}$ olan yerde reddeder ve ters yöndeki kesin eşitsizliğin geçerli olduğu yerde kabul eder. $e^{-A(\cdot)}$ çarpanları sabitlere katılınca bu, $f_0 = p_\theta$, $f_1 = p_{\theta_1}$, $f_2 = p_{\theta_2}$ ve pozitif sabitlerle @eq:umpt-form biçimidir. @thm:umpt-generalized teoreminin 2. maddesi gereğince $\phi^*$'nın $\theta$ noktasındaki gücü, $E_{\theta_1} \phi \le \alpha$ ve $E_{\theta_2} \phi \le \alpha$ olan bütün testler arasında, dolayısıyla $\alpha$ düzeyindeki bütün testler arasında en büyüktür. $\phi^*$'nın kendi düzeyi de $\alpha$'dır; bu, sabit $\phi = \alpha$ testiyle karşılaştırırsak madde 3'ten çıkar.

*Madde 3.* $\theta < \theta_1$, $s = \theta_1 - \theta$ ve $d = \theta_2 - \theta_1$ olsun. Şu fonksiyon kesin dışbükeydir:
$$ r(t) = e^{-s t} + l \, e^{d t} - k , \qquad l > 0 , $$
$C_1 < C_2$ ise, $e^{-st} + l e^{dt}$'yi iki kesim noktasında eşit yapan $l = \frac{e^{-s C_1} - e^{-s C_2}}{e^{d C_2} - e^{d C_1}}$ değerini alın ve $k$ bu ortak değer olsun. $C_1 = C_2 = C$ ise $l = \frac{s}{d} e^{-(s + d) C}$ alın ve $k$'yi $r(C) = r'(C) = 0$ olacak biçimde seçin. O zaman $(C_1, C_2)$ üzerinde $r < 0$, $[C_1, C_2]$ dışında $r > 0$ olur. $e^{\theta_1 t}$ ile çarptıktan sonra bu, $\phi^*$'nın $-e^{\theta T} > -k e^{\theta_1 T} + l e^{\theta_2 T}$ olan yerde reddettiğini ve tersinin geçerli olduğu yerde kabul ettiğini söyler. $f_0 = -p_\theta$ ile @thm:umpt-generalized teoreminin 1. maddesi gereğince, $E_{\theta_1} \phi = E_{\theta_2} \phi = \alpha$ olan testler arasında $-E_\theta \phi$ değeri en büyük olan $\phi^*$ testidir. $\theta > \theta_2$ durumu, $T$ ve $\theta$ yerine $-T$ ve $-\theta$ konunca aynıdır.
:::

::: example ex:umpt-bioequivalence (Neredeyse eşit iki tablet)
$\bar X$, dağılımı $N(\theta, 1)$ olan $n$ bağımsız değerin ortalaması ve $H_0$, $\lvert \theta \rvert \ge 0.2$ olsun. Simetri gereğince $0.05$ düzeyindeki test $\lvert \bar X \rvert < c$ için reddeder; burada $c$ şu denklemi çözer:
$$ \Phi \big( \sqrt n \, (c - 0.2) \big) - \Phi \big( \sqrt n \, (-c - 0.2) \big) = 0.05 . $$
$n = 100$ için $c = 0.0425$ elde ederiz. $\theta = 0$ noktasındaki güç $0.329$'dur. Demek ki bu deney, iki eşit tablet için yalnızca üç seferde bir başarılı olur. $n = 200$ için güç $0.764$, $n = 400$ için $0.981$'dir (@fig:umpt-bioequivalence).
:::

::: figure fig:umpt-bioequivalence {fig=p7-umpt-bioequivalence width=0.8}
Varyansı $1$ olan $n = 100$ (noktalı), $n = 200$ (kesikli) ve $n = 400$ (düz) normal değer için, $\lvert \theta \rvert \ge 0.2$'nin en iyi testinin gücü. Açık renkli şerit alternatiftir. Üç eğri de $(\pm 0.2, 0.05)$ noktalarından geçer ve şeridin dışında $0.05$'in altında kalır.
:::

$0 < \alpha < 1$ olsun. Ters problem için, yani $\theta_1 \le \theta \le \theta_2$ hipotezinin ($\theta_1 = \theta_2$ durumu da içinde olmak üzere) $\Theta$'nın geri kalanı karşısında testi için, $\Theta$'nın $[\theta_1, \theta_2]$'nin iki yanında da noktaları varsa hiçbir UMP test yoktur. Nedeni @prop:hyt-no-two-sided-ump önermesindekidir. Bir $\theta' > \theta_2$ noktasında bir UMP test, $\theta_2$'deki büyüklüğü $\alpha$ olan ve büyük $T$ için reddeden test kadar iyi olmalıdır. O zaman @eq:umpt-gnp-identity içindeki eşitlik onu $C$ kesim noktasının üstünde reddetmeye, altında kabul etmeye zorlar. $T = C$ üzerinde yalnızca ortalama ret olasılığı bellidir, bu yüzden gücü her $\theta$ için tek yönlü testinkidir. @lem:umpt-monotone gereğince bir $\theta'' < \theta_1$ noktasındaki gücü $\alpha$'nın altındadır ve orada sabit $\alpha$ testi daha iyidir.

::: check chk:umpt-one-sided
1. $T$, $0, 1, 2$ değerlerini $0.2, 0.5, 0.3$ olasılıklarıyla alsın ve $w = 0.4$ olsun. $a = 0$ ve $a = 0.3$ için $\psi_a$'yı yazın.
2. @ex:umpt-bioequivalence içinde $0.2$'deki koşul sağlanırsa $-0.2$'deki koşul neden sağlanır?
3. $n = 100$ olan bir çalışma $\lvert \theta \rvert \ge 0.2$'yi reddetmiyor. Bu, tabletlerin farklı olduğunu gösterir mi?
:::
