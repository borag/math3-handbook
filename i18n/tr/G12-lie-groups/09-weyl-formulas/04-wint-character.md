---
title: "Weyl karakter formülü"
source: content/G12-lie-groups/09-weyl-formulas/04-wint-character.md
source_hash: "00ef4865"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$V_m$'nin, $SU(2)$'nin simidi üzerindeki karakteri $\frac{\sin(m+1)t}{\sin t}$'dir. Hem pay hem payda, $t$ değişkenine göre tek fonksiyondur: $W$'nin $w \ne e$ elemanı işaretlerini değiştirir. Bütün gruplar için örüntü budur.

## Alterne toplamlar

$\nu \in \rho + X^*(T)$ için şöyle koyalım:
$$ A_\nu = \sum_{w \in W} \det(w)\, e^{w\nu} . $$ {#eq:wint-alternating}
$\rho$, $X^*(T)$'de değilse $e^\nu$, $T$ üzerinde bir fonksiyon değildir. $e^\nu$'yü ve $A_\nu$'yü, $e^\nu(H) = e^{\nu(H)}$ ile, $\mathfrak{t}$ üzerinde fonksiyonlar olarak görürüz. Ama $\mu, \mu' \in X^*(T)$ olmak üzere $\nu = \mu + \rho$ ve $\nu' = \mu' + \rho$ için
$$ e^{-\rho}A_\nu = \sum_{w \in W} \det(w)\, e^{w\mu + (w\rho - \rho)} , \qquad A_\nu\overline{A_{\nu'}} = \sum_{w, w' \in W} \det(ww')\, e^{w\nu - w'\nu'} $$ {#eq:wint-descend}
fonksiyonları yalnızca $X^*(T)$'deki ağırlıkları içerir, çünkü $w\rho - \rho \in \mathbb{Z}\Phi$'dir. Demek ki bunlar $T$ üzerinde fonksiyonlardır. @lem:wint-denominator gereğince
$$ e^{-\rho}A_\rho = \prod_{\alpha \in \Phi^+} (1 - e^{-\alpha}) , \qquad |A_\rho|^2 = J . $$ {#eq:wint-a-rho}
Demek ki $A_\rho$, düzenli elemanlarda $0$ değildir. $H \in \mathfrak{t}$ ve $w \in W$ için $A_\nu(wH) = \det(w)A_\nu(H)$'dir. Bu özelliği taşıyan bir fonksiyona alterne deriz.

::: lemma lem:wint-alternating (Ortogonal alterne toplamlar) {lean="none: the statement uses the alternating sums over the Weyl group, which this library has not defined yet"}
$\nu, \nu' \in \rho + X^*(T)$'nin bütün $\alpha_i^\vee$'ler üzerindeki değerleri pozitif olsun.

1. $A_\nu\overline{A_{\nu'}}$'nün $T$ üzerindeki ortalaması $\nu = \nu'$ ise $|W|$, değilse $0$'dır.
2. $f = \sum_\kappa c_\kappa e^\kappa$, $\kappa \in \rho + X^*(T)$ üzerinden sonlu bir toplam olsun ve $f$'nin alterne olduğunu varsayalım. O zaman $f = \sum_\nu c_\nu A_\nu$'dür; burada $\nu$, $\rho + X^*(T)$'nin bütün $\alpha_i^\vee$'ler üzerindeki değerleri pozitif olan elemanlarını dolaşır.
:::

::: proof
*Madde 1.* @eq:wint-descend içinde $e^{w\nu - w'\nu'}$'nün ortalaması $w\nu = w'\nu'$ ise $1$, değilse $0$'dır. @lem:wint-dominant gereğince $w\nu = w'\nu'$ yalnızca $\nu = \nu'$ ve $w = w'$ için geçerlidir. (Oradaki ispatlar $\rho + X^*(T)$'nin noktaları için de geçerlidir.) Demek ki $\nu = \nu'$ için ortalama $\sum_w \det(w)^2 = |W|$'dir.

*Madde 2.* $c_\kappa$ katsayılarını $f$ belirler: $e^{-\rho}$ ile çarpın ve farklı ağırlıkların $T$ üzerinde ortogonal fonksiyonlar olduğunu kullanın. $f(w^{-1}H) = \det(w)f(H)$'den $c_{w^{-1}\kappa} = \det(w)c_\kappa$ elde ederiz. Bir $\alpha$ kökü için $\kappa(\alpha^\vee) = 0$ ise $s_\alpha\kappa = \kappa$'dır, dolayısıyla $c_\kappa = -c_\kappa = 0$'dır. Öteki her $\kappa$, tek bir $w$ ve lemmadaki gibi tek bir $\nu$ için $w\nu$'dür ve o zaman $c_\kappa = \det(w)c_\nu$'dür. Bu terimlerin $w$ üzerinden toplamı $c_\nu A_\nu$'dür.
:::

## Formül

::: theorem thm:wint-character-formula (Weyl karakter formülü) {lean="none: the proof needs the Weyl integration formula, which this library has not stated yet"}
$V$, bir $G$ kompakt bağlantılı Lie grubunun indirgenemez bir temsili olsun. $V$'nin tam olarak bir $\lambda$ ağırlığı şu özelliği taşır: $V$'nin bütün $\mu$ ağırlıkları için $\mu \le \lambda$'dır. Bu ağırlık baskındır ve katlılığı $1$'dir. $T$'nin düzenli elemanları üzerinde
$$ \chi_V = \frac{A_{\lambda + \rho}}{A_\rho} = \frac{\sum_{w \in W} \det(w)\, e^{w(\lambda + \rho)}}{\sum_{w \in W} \det(w)\, e^{w\rho}} . $$ {#eq:wint-character-formula}
:::

$\lambda$'ya $V$'nin [[highest-weight-module|en yüksek ağırlığı]] deriz.

::: proof
*Tek bir terim.* $f = \chi_VA_\rho$ koyun. @eq:wint-character-sum gereğince bu, $\kappa \in \rho + X^*(T)$ olan $e^\kappa$'ların tam sayı katsayılı sonlu bir toplamıdır. $W$, $\chi_V$'yi koruduğundan $f$ fonksiyonu alternedir. Demek ki @lem:wint-alternating lemmasındaki gibi, $c_\nu$ tam sayılarıyla $f = \sum_\nu c_\nu A_\nu$'dür. Şimdi integral alırız. $|\chi_V|^2$'nin $G$ üzerindeki ortalaması $1$'dir (@cor:pewe-characters), dolayısıyla @eq:wint-class ve @eq:wint-a-rho gereğince
$$ 1 = \frac{1}{|W|}\int_T |\chi_V|^2|A_\rho|^2 \, dt = \frac{1}{|W|}\int_T |f|^2 \, dt = \sum_\nu c_\nu^2 . $$ {#eq:wint-one-term}
Tam sayıların karelerinin bir toplamı ancak bunlardan biri $\pm1$ ve ötekilerin hepsi $0$ ise $1$'dir. Demek ki tek bir $\lambda \in X^*(T)$ için $f = \pm A_{\lambda + \rho}$'dur ve $\lambda$, @lem:wint-dominant gereğince baskındır.

*En yüksek terim.* $\mu$, $V$'nin sıralamada maksimal olan bir ağırlığı olsun. Böyle bir ağırlık baskındır: $\mu(\alpha_i^\vee)$ negatif olsaydı $V$'nin $s_i\mu = \mu - \mu(\alpha_i^\vee)\alpha_i$ ağırlığı daha büyük olurdu. $f$'de $e^{\mu + \rho}$'nun katsayısını ararız. Bir $e^\kappa e^{w\rho}$ çarpımı, $\kappa = \mu + (\rho - w\rho)$ ise bu terimi verir. @lem:wint-dominant lemmasının ispatı gereğince, $\lambda$'nın yerine $\rho$ alındığında, $\rho - w\rho \ge 0$'dır. Demek ki $\kappa \ge \mu$'dür; bu nedenle $\kappa = \mu$ ve $w\rho = \rho$'dur, bu da $w = e$ demektir. Katsayı $\dim V_\mu > 0$'dır. $\pm A_{\lambda + \rho}$'da $\nu(\alpha_i^\vee)$ değerleri pozitif olan biricik $e^\nu$ terimi $\pm e^{\lambda + \rho}$'dur. Demek ki $\mu = \lambda$'dır, işaret $+$'dır ve $\dim V_\lambda = 1$'dir.

Demek ki $V$'nin yalnız bir maksimal ağırlığı vardır, o da $\lambda$'dır. $V$'nin her ağırlığı bir maksimal ağırlığın altındadır, dolayısıyla $\le \lambda$'dır.
:::

$A_\rho = 0$ olduğu yerde oranın anlamı yoktur. Orada $\chi_V$, oranın limitidir ya da @eq:wint-character-sum sonlu toplamının değeridir.

::: example ex:wint-characters (Üç karakter)
*Simit.* Burada $A_\nu = e^\nu$'dür, dolayısıyla $\chi_V = e^\lambda$'dır.

*$SO(3)$.* Baskın ağırlıklar $l \ge 0$ olan $\lambda = l\alpha$'lardır ve $\rho = \frac\alpha2$'dir. $e^\alpha = e^{i\theta}$ ile ve $e^{-\rho}$ ile çarptıktan sonra
$$ \chi_V(R(\theta)) = \frac{e^{il\theta} - e^{-i(l+1)\theta}}{1 - e^{-i\theta}} = e^{il\theta} + e^{i(l-1)\theta} + \dots + e^{-il\theta} . $$
Bu, @eq:sutw-character-so3 içindeki, boyutu $2l + 1$ olan karakterdir.

*$SU(3)$.* $V$, $\operatorname{Ad}$ ile karmaşıklaştırılmış Lie cebiri olsun. Boyutu $8$'dir. Altı kökün katlılığı $1$'dir, $0$'ın katlılığı $2$'dir. En büyük ağırlık $\lambda = \alpha_1 + \alpha_2 = \rho$'dur, dolayısıyla pay $A_{2\rho}$'dur. Sekiz terimli toplamın $A_\rho$'nun altı terimiyle çarpımının $48$ terimi vardır ve bunların $42$'si birbirini götürür. @fig:wint-alternating geriye kalanı gösterir.
:::

::: figure fig:wint-alternating {fig=g12-wint-alternating width=0.95}
$SU(3)$'ün boyutu $8$ olan temsili için iki alterne toplam. Solda: $\det(w)$ işaretleriyle, $A_\rho$'nun altı $w\rho$ noktası. Sağda: $\lambda = \rho$ olmak üzere $A_{\lambda + \rho}$'nun altı $w(\lambda + \rho)$ noktası. Doğrular aynalardır, küçük noktalar $P$'deki ağırlıklardır.
:::

@ex:mtor-su3-triangle gereğince $SU(3)$'ün sınıfları bir üçgenin noktalarına karşılık gelir. @fig:wint-character aynı karakterin oradaki değerlerini gösterir.

::: figure fig:wint-character {fig=g12-wint-character width=0.62}
Boyutu $8$ olan temsilin, $SU(3)$'ün $T/W$ üçgeni üzerindeki karakteri; üzerinde karakterin sabit olduğu eğrilerle birlikte. Karakter $|\operatorname{tr} g|^2 - 1$'dir. Demek ki merkezin elemanları olan köşelerde $8$, izin $0$ olduğu ortadaki noktada $-1$'dir.
:::

::: check chk:wint-character
1. $SU(2)$ ve $\lambda = m\frac\alpha2$ için $\chi_V$'yi bir oran olarak ve bir toplam olarak yazın.
2. $V$, $G$'nin herhangi bir temsili olsun ve @lem:wint-alternating lemmasındaki gibi $\chi_VA_\rho = \sum_\nu c_\nu A_\nu$ olsun. $c_\nu$ sayıları nedir?
3. $U(2)$'nin simidi üzerindeki $e^{\theta_1} + e^{\theta_2} - 1$ fonksiyonu $W$ altında değişmezdir. Bu, bir temsilin karakteri midir?
:::
