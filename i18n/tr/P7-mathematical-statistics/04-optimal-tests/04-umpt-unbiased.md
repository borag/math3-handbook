---
title: Yansız testler
source: content/P7-mathematical-statistics/04-optimal-tests/04-umpt-unbiased.md
source_hash: "14315334"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\alpha$ düzeyindeki bir testin gücü alternatifin bazı noktalarında $\alpha$'nın altında olabilir. O zaman yanlış bir hipotezi, doğru bir hipotezi reddettiğinden daha seyrek reddeder. Tek yönlü testler bunu yanlış yanda yapar.

::: definition def:umpt-unbiased (Yansız test)
$\Theta_0$ ve $\Theta_1$ ayrık parametre kümeleri olsun. $\Theta_0$'ın $\Theta_1$ karşısındaki bir $\phi$ testi şu koşulu sağlıyorsa $\alpha$ düzeyinde bir **yansız test**tir (unbiased test):
$$ E_\theta \phi \le \alpha \ \text{ şu değerlerin her biri için: } \theta \in \Theta_0 \qquad \text{ve} \qquad E_\theta \phi \ge \alpha \ \text{ şu değerlerin her biri için: } \theta \in \Theta_1 . $$
Her $\theta \in \Theta_1$ için $\theta$ noktasındaki gücü, $\alpha$ düzeyindeki bütün yansız testler arasında en büyükse test bir **düzgün en güçlü yansız test**tir (uniformly most powerful unbiased test), kısaca bir UMPU testtir.
:::

Bir UMP test yansızdır, çünkü sabit $\phi = \alpha$ testi onun rakiplerinden biridir. Demek ki bir UMP test UMPU'dur.

## İki yön, tek parametre

Model yine @eq:umpt-one-parameter modelidir. $\theta_0$, $\Theta$'nın bir iç noktası olsun. Bir güç fonksiyonunun oradaki eğimine ihtiyacımız var.

::: lemma lem:umpt-power-slope (Gücün eğimi) {lean="none: Mathlib has derivatives of the moment generating function, but no exponential families"}
Her $\phi$ testi için $\beta(\theta) = E_\theta \phi$ güç fonksiyonu $\Theta$'nın iç noktalarında sürekli türevlenebilirdir ve şu geçerlidir:
$$ \beta'(\theta) = E_\theta \, T \phi - E_\theta T \cdot E_\theta \phi . $$ {#eq:umpt-slope}
:::

::: proof
Hemen her yerde $\phi = 0$ ise iki taraf da $0$'dır. Değilse $e^{B(\theta)} = \int e^{\theta T} \phi h \, d\mu$ olmak üzere $e^{\theta T(x) - B(\theta)} \phi(x) h(x)$ fonksiyonları, bütün $\theta \in \Theta$ için bir üstel ailenin yoğunluklarıdır. @thm:smod-cumulants gereğince $B$ iç noktalarda pürüzsüzdür ve $B'(\theta)$, $T$'nin bu yoğunluk altındaki ortalaması olan $E_\theta T \phi / E_\theta \phi$'dir. Aynı yolla $A'(\theta) = E_\theta T$'dir. $\beta = e^{B - A}$ olduğundan $\beta' = \beta (B' - A')$ elde ederiz. Bu, @eq:umpt-slope eşitliğidir.
:::

::: theorem thm:umpt-two-sided (En iyi yansız iki yönlü testler) {lean="none: Mathlib has no optimal tests"}
@eq:umpt-one-parameter modelinde $0 < \alpha < 1$ olsun.

1. $\theta_0$, $\Theta$'nın bir iç noktası olsun. $(C_1, C_2)$ üzerinde $\psi = 1$ ve $[C_1, C_2]$ dışında $\psi = 0$ olmak üzere, şu koşulları sağlayan bir $\phi^* = 1 - \psi(T)$ testi vardır:
$$ E_{\theta_0} \phi^* = \alpha , \qquad E_{\theta_0} \, T \phi^* = \alpha \, E_{\theta_0} T . $$ {#eq:umpt-two-sided}
Böyle her test, $\theta = \theta_0$'ın $\theta \ne \theta_0$ karşısında $\alpha$ düzeyinde UMPU testidir.
2. $\theta_1 < \theta_2$, $\Theta$'nın iç noktaları olsun. Aynı biçimde, $E_{\theta_1} \phi^* = E_{\theta_2} \phi^* = \alpha$ olan bir test vardır. Böyle her test, $\theta_1 \le \theta \le \theta_2$'nin $\Theta$'nın geri kalanı karşısında $\alpha$ düzeyinde UMPU testidir.
:::

::: proof
*Madde 1.* Varlık için @lem:umpt-constants lemmasını $\theta_0$ altında $w = 1 - \alpha$ ve $g(t) = t$ ile kullanın. $T$'nin ortalaması @thm:smod-cumulants gereğince vardır. Lemma, $E_{\theta_0} \psi = 1 - \alpha$ ve $E_{\theta_0} T \psi = (1 - \alpha) E_{\theta_0} T$ olan $\psi$'yi verir ve $\phi^* = 1 - \psi(T)$, @eq:umpt-two-sided koşullarını sağlar.

$\phi$ yansız bir test olsun. Güç fonksiyonu $\beta$ süreklidir, $\theta_0$'da en çok $\alpha$, bütün öteki noktalarda en az $\alpha$'dır. Demek ki $\beta(\theta_0) = \alpha$'dır ve $\beta$, $\theta_0$ iç noktasında minimum alır. Buradan $\beta'(\theta_0) = 0$ çıkar ve @lem:umpt-power-slope gereğince $\phi$, @eq:umpt-two-sided içindeki iki denklemi sağlar.

$\theta \ne \theta_0$ ve $b = \theta - \theta_0$ olsun. Kesim noktaları sonludur: $C_1 = -\infty$ ise $1 - \psi$ azalmayandır ve sabit değildir; @eq:umpt-two-copies gereğince $T$ ve $\phi^*$'nın kovaryansı pozitiftir ve bu @eq:umpt-two-sided ile çelişir. $C_2 = \infty$ durumu aynıdır. $t \mapsto e^{b t}$ fonksiyonu kesin dışbükeydir. $l_1 + l_2 t$, bu fonksiyonun $C_1$ ve $C_2$ üzerindeki noktalarından geçen doğru ya da $C_1 = C_2 = C$ ise $C$'deki teğeti olsun. O zaman $e^{b t}$, $[C_1, C_2]$ dışında doğrunun üstünde, $(C_1, C_2)$ üzerinde altındadır. $e^{\theta_0 t}$ ve öteki çarpanlarla çarptıktan sonra $\phi^*$, şunlarla @eq:umpt-form biçimindedir:
$$ f_0 = p_\theta , \qquad f_1 = p_{\theta_0} , \qquad f_2 = T p_{\theta_0} . $$
@thm:umpt-generalized teoreminin 1. maddesi gereğince, @eq:umpt-two-sided koşullarını sağlayan bütün testler arasında $\theta$ noktasındaki gücü en büyük olan odur. Bütün yansız testler bunların arasındadır. Sabit $\alpha$ testi de bunlardan biridir, bu yüzden $\phi^*$'nın $\theta$ noktasındaki gücü en az $\alpha$'dır ve $\phi^*$ yansızdır. $\theta$ iki yandan birindeki herhangi bir nokta olduğundan $\phi^*$ UMPU'dur.

*Madde 2.* $\psi(T)$, @thm:umpt-equivalence içindeki gibi, $E_{\theta_1} \psi = E_{\theta_2} \psi = 1 - \alpha$ olan bir test ve $\phi^* = 1 - \psi(T)$ olsun. Yansız bir $\phi$ testi için süreklilik gereğince $E_{\theta_1} \phi = E_{\theta_2} \phi = \alpha$'dır. Demek ki $1 - \phi$'nin iki noktadaki olasılığı da $1 - \alpha$'dır. O teoremin 3. maddesi gereğince böyle testler arasında $\psi$'nin $[\theta_1, \theta_2]$ dışındaki ortalaması en küçüktür, bu yüzden $\phi^*$'nın oradaki gücü en büyüktür. Sabit $\alpha$ testiyle karşılaştırma en az $\alpha$ kadar bir güç verir. $[\theta_1, \theta_2]$ üzerinde $\psi$ testinin ortalaması o teoremin 2. maddesi gereğince en az $1 - \alpha$'dır. Demek ki $\phi^*$'nın düzeyi $\alpha$'dır.
:::

$T$'nin $\theta_0$ altındaki dağılımı bir $m$ noktası etrafında simetrikse, büyüklüğü $\alpha$ olan simetrik bir test ikinci denklemi ek bir iş gerekmeden sağlar. $T - m$ ve $-(T - m)$ değişkenlerinin dağılımı aynıdır, bu yüzden $E_{\theta_0} (T - m) \phi^* = 0$'dır. Varyansı $\sigma^2$ bilinen $n$ normal değer için, $\sqrt n \, \lvert \bar X - \theta_0 \rvert > z_{\alpha/2} \, \sigma$ iken reddeden test UMP değildir. UMPU'dur.

## Eşit kuyruklar her zaman doğru değildir

$T$'nin dağılımı simetrik değilse, her kuyruğa $\frac{\alpha}{2}$ koyan olağan kural yanlı bir test verir.

::: example ex:umpt-variance (Normal bir varyans)
$S/\sigma^2$'nin dağılımı $\chi^2_r$ olsun ve $\sigma = \sigma_0$'ı $\sigma \ne \sigma_0$ karşısında test edin. Bu, $T = S$ olan ve parametresi $-\frac{1}{2 \sigma^2}$ olan bir üstel ailedir. $\sigma_0 = 1$ alın ve $f_r$, $\chi^2_r$'nin yoğunluğu olsun. $s f_r(s) = r f_{r + 2}(s)$'dir. Demek ki $C_1 < C_2$ kesim noktaları için @eq:umpt-two-sided denklemleri şunu söyler:
$$ P(C_1 < \chi^2_r < C_2) = P(C_1 < \chi^2_{r + 2} < C_2) = 1 - \alpha . $$ {#eq:umpt-variance-cuts}
Dağılım fonksiyonları $F_{r + 2} = F_r - 2 f_{r + 2}$ eşitliğini sağlar, bu yüzden birinci eşitlik $C_1^{r/2} e^{-C_1/2} = C_2^{r/2} e^{-C_2/2}$ ile aynıdır. $r = 9$ ve $\alpha = 0.05$ için iki yöntem şunları verir:

| Test | $C_1$ | $C_2$ | sol kuyruk | sağ kuyruk |
| --- | --- | --- | --- | --- |
| eşit kuyruklar | $2.700$ | $19.023$ | $0.0250$ | $0.0250$ |
| yansız | $2.953$ | $20.305$ | $0.0339$ | $0.0161$ |

Güç $\sigma^2/\sigma_0^2$'ye bağlıdır:

| $\sigma^2/\sigma_0^2$ | $0.5$ | $0.9$ | $1$ | $1.1$ | $2$ |
| --- | --- | --- | --- | --- | --- |
| eşit kuyruklar | $0.202$ | $0.048$ | $0.050$ | $0.062$ | $0.393$ |
| yansız | $0.251$ | $0.055$ | $0.050$ | $0.055$ | $0.341$ |

Eşit kuyruklu test yanlıdır. Gücü $\sigma^2 = 0.929 \, \sigma_0^2$ noktasında $0.0473$'e düşer (@fig:umpt-biased-power). Daha büyük varyanslar için gücü yansız testinkinden fazladır.
:::

::: figure fig:umpt-biased-power {fig=p7-umpt-biased-power width=0.8}
$9$ serbestlik derecesiyle $\sigma^2 = \sigma_0^2$'nin iki testinin hipotezin yakınındaki gücü. Eşit kuyruklu testin (kesikli) en düşük gücü $0.929$ noktasında $0.0473$'tür (nokta). Yansız testin (düz) en düşük gücü $1$ noktasında $0.05$'tir. İnce çizgi $0.05$ düzeyidir.
:::

Yansızlık bizim seçtiğimiz bir koşuldur. Hatanın bir yönü daha önemliyse yanlı bir test ya da tek yönlü bir test daha iyi bir seçim olabilir.

::: check chk:umpt-unbiased
1. Sabit $\phi = \alpha$ testi bir UMP testin yansız olduğunu neden gösterir?
2. $s f_r(s) = r f_{r + 2}(s)$ eşitliğinden, @eq:umpt-two-sided içindeki ikinci koşulun $\chi^2_{r + 2}$ için olan denklemi verdiğini kontrol edin.
3. Bir paranın $32$ atışı ve $p = \frac12$ hipotezi için $0.05$ büyüklüğündeki UMPU testin kesim noktaları nedir? Simetriyi, $P(X \le 9) = 0.0100$ ve $P(X = 10) = 0.0150$ değerlerini kullanın.
:::
