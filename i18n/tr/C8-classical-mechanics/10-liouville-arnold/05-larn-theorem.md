---
title: "Liouville ve Arnold teoremi"
source: content/C8-classical-mechanics/10-liouville-arnold/05-larn-theorem.md
source_hash: "93a3e903"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi parçaları bir araya getiriyoruz. Sonuç **Liouville-Arnold teoremi**dir (Liouville-Arnold theorem) [@arnold1989, §49].

## Teorem

::: theorem thm:larn-liouville-arnold (Liouville-Arnold teoremi) {lean="none: math3-lean proves this for a phase space that is an open set of a vector space, not yet for every symplectic manifold"}
$(N, \omega)$, $2n$ boyutlu bir simplektik manifold, $F_1, \dots, F_n$, $H$'nin involüsyondaki integralleri ve $\mathcal{T}$, bir $M_f$ seviye kümesinin kompakt bir regüler bileşeni olsun.

1. $\mathcal{T}$ gömülü bir altmanifolddur, $H$'nin akışı altında değişmezdir ve $T^n$ toruna difeomorftur.
2. $\mathcal{T}$ üzerinde $2\pi$ modülünde $\varphi = (\varphi_1, \dots, \varphi_n)$ açıları ve bir $\nu \in \mathbb{R}^n$ vektörü vardır, öyle ki $\mathcal{T}$ üzerindeki her hareket şudur:
$$ \varphi(t) = \varphi(0) + t\nu . $$ {#eq:larn-linear-motion}
3. Açılar, @eq:larn-stabilizer içindeki $\Gamma$ kafesinin bir tabanından ve bir $x_0$ noktasından gelir. Başka bir taban ve başka bir nokta, $A \in \mathrm{GL}_n(\mathbb{Z})$ ve bir $c$ sabitiyle $\varphi' = A\varphi + c$ açılarını ve $\nu' = A\nu$ vektörünü verir.
:::

::: proof
@lem:larn-regular-component ve @prop:larn-commuting gereğince $\mathcal{T}$, her noktada bağımsız olan $n$ tam değişmeli alanı olan gömülü bir altmanifolddur. Bağlantılı ve kompakttır, dolayısıyla $Y = \mathcal{T}$ ile @thm:larn-tori, $d = n$'yi ve $\Psi \colon T^n \to \mathcal{T}$ difeomorfizmasını verir. $\mathcal{T}$'de başlayan bir hareket $M_f$'de bağlantılı bir eğridir, dolayısıyla $\mathcal{T}$ bileşeninde kalır.

$\mathcal{T}$ üzerinde $a_i$ sabitleriyle $X_H = \sum_ia_iX_{F_i}$'dir. @prop:larn-action gereğince $x$'ten geçen hareket, $a = (a_1, \dots, a_n)$ ile $g^{ta}(x)$'tir. $\Gamma$'nın tabanında $a = \sum_j\frac{\nu_j}{2\pi}v_j$ yazın. O zaman @eq:larn-psi gereğince $g^{ta}$, $\varphi_j$'ye $t\nu_j$ ekler.

$v_j = \sum_iA_{ij}v'_i$ ise $\sum_j\varphi_jv_j = \sum_i(\sum_jA_{ij}\varphi_j)v'_i$'dir. Demek ki aynı $x_0$ noktası için $\varphi' = A\varphi$'dir ve başka bir nokta bir sabit ekler. $t$'ye göre türev $\nu' = A\nu$ verir.
:::

Teoremdeki gibi bir tora $H$'nin bir **değişmez tor**u (invariant torus) denir. Varsayımların hepsi gereklidir. Kompaktlık olmadan, alanlar tamsa $T^d \times \mathbb{R}^{n - d}$'yi elde ederiz, tam değilse hiçbir sonuç elde etmeyiz. Regülerlik olmadan bileşen, $H$'nin bir minimumundaki gibi bir nokta ya da bir ayırıcı eğri olabilir.

$\nu_j$ sayıları torun frekanslarıdır. Açıların seçimine bağlıdırlar. $\nu = (1, 0)$ ve $\varphi' = (\varphi_1 + \varphi_2, \varphi_2)$ için değişmezler, ama $\varphi' = (\varphi_1, \varphi_1 + \varphi_2)$ için $(1, 1)$ olurlar. Seçime bağlı olmayan şey, $z \in \mathbb{Z}^n$ olmak üzere bütün $\langle z, \nu\rangle = \sum_jz_j\nu_j$ sayılarının kümesidir.

## Yarı periyodik hareket

::: definition def:larn-quasi-periodic (Yarı periyodik hareket)
Bir $x(t)$ hareketi, $T^m$ toru üzerinde sürekli bir $u$ dönüşümüyle
$$ x(t) = u(\nu_1t, \dots, \nu_mt) , \qquad t \in \mathbb{R} , $$ {#eq:larn-quasi-periodic}
eşitliğini sağlıyorsa ona frekansları $\nu_1, \dots, \nu_m$ olan bir **yarı periyodik hareket** (quasi-periodic motion) denir. $z \ne 0$ olan bütün $z \in \mathbb{Z}^n$'ler için $\langle z, \nu\rangle \ne 0$ ise $\nu \in \mathbb{R}^n$ vektörü rezonanssızdır. Aksi hâlde rezonanslıdır.
:::

::: lean def:larn-quasi-periodic
:::

Demek ki bir değişmez tor üzerindeki bütün hareketler yarı periyodiktir. Bu kitapta periyodik hareketler, $m = 1$ olan özel bir durumdur.

::: example ex:larn-two-oscillators (İki oranlı iki osilatör)
@ex:larn-oscillators örneğinde $n = 2$ ve $f_1, f_2 > 0$ olsun. @ex:larn-action-oscillators gereğince $\Gamma$'nın tabanı $v_1 = (2\pi/\nu_1, 0)$, $v_2 = (0, 2\pi/\nu_2)$'dir. $H = F_1 + F_2$ olduğundan $a = (1, 1)$'dir ve frekanslar $\nu_1$ ve $\nu_2$'dir. $q^i$'nin genliği $r_i$ olmak üzere
$$ q^1 = r_1\sin(\nu_1t + c_1) , \qquad q^2 = r_2\sin(\nu_2t + c_2) . $$
$\nu = (1, 2)$ için her hareketin periyodu $2\pi$'dir ve $\langle(2, -1), \nu\rangle = 0$'dır. $\nu = (1, \sqrt2)$ için, $\sqrt2$ irrasyonel olduğundan, vektör rezonanssızdır. Hareket hiçbir zaman yinelenmez. Yörüngesi @prop:vff-kronecker gereğince torda yoğundur, dolayısıyla $q^1$ ve $q^2$ düzlemindeki eğri $\lvert q^i\rvert \le r_i$ dikdörtgeninde yoğundur. Bu, @fig:larn-opening içindeki resimdir.
:::

$n = 2$ ve $\nu_1 \ne 0$ için yörüngeler, $\alpha = \nu_2/\nu_1$ ile $\partial_1 + \alpha\,\partial_2$'nin yörüngeleridir. @prop:vff-kronecker gereğince rasyonel $\alpha$ için kapalı, irrasyonel $\alpha$ için yoğundurlar (@fig:larn-kronecker).

::: figure fig:larn-kronecker {fig=c8-larn-kronecker width=0.95}
$T^2$ toru üzerinde bir yörünge, açıların $[0, 2\pi]^2$ karesinde çizilmiş. (a) $\nu = (3, 2)$: yörünge, $\varphi_1$'de üç, $\varphi_2$'de iki turdan sonra kapanır. (b) $\nu = (1, \sqrt2)$: $\varphi_1$'deki ilk $18$ tur. Yörünge hiçbir zaman kapanmaz ve noktaları her noktanın yakınına gelir.
:::

## Zaman ortalamaları

Bir hareket torun bir parçasında ne kadar zaman geçirir? Rezonanssız bir $\nu$ için cevap şudur: bu parçanın hacminin gerektirdiği kadar.

::: proposition prop:larn-weyl (Zaman ortalaması ve uzay ortalaması)
$\nu \in \mathbb{R}^n$ rezonanssız ve $u \colon T^n \to \mathbb{C}$ sürekli olsun. O zaman
$$ \lim_{T \to \infty}\frac1T\int_0^Tu(\varphi + t\nu)\,dt = \frac1{(2\pi)^n}\int_{[0, 2\pi]^n}u\,d\varphi_1 \cdots d\varphi_n , $$ {#eq:larn-weyl}
ve yakınsama $\varphi \in T^n$'ye göre düzgündür. Özel olarak her $\{\varphi + t\nu \mid t \ge 0\}$ yörüngesi $T^n$'de yoğundur.
:::

::: proof
Soldaki zaman ortalaması için $A_T(u)$, sağ taraf için $\bar u$ yazın. Önce $z \in \mathbb{Z}^n$ ile $u = e^{i\langle z, \varphi\rangle}$ olsun. $z = 0$ için ikisi de $1$'dir. $z \ne 0$ için $\bar u = 0$'dır ve $\langle z, \nu\rangle \ne 0$ ile
$$ \lvert A_T(u)\rvert = \left\lvert\frac{e^{iT\langle z, \nu\rangle} - 1}{iT\langle z, \nu\rangle}\right\rvert \le \frac2{T\lvert\langle z, \nu\rangle\rvert} \to 0 . $$ {#eq:larn-weyl-rate}
İki taraf da $u$'ya göre doğrusaldır, dolayısıyla iddia böyle fonksiyonların bütün sonlu toplamları için geçerlidir. Bu toplamlar, kompakt tor üzerindeki sürekli fonksiyonların bir karmaşık cebirini oluşturur. Cebir $1$'i içerir, noktaları ayırır ve eşlenik alma altında kapalıdır. @thm:sw-complex gereğince $C(T^n, \mathbb{C})$'de yoğundur. $u$ ve $\varepsilon > 0$ verilsin; her yerde $\lvert u - w\rvert \le \varepsilon$ olan bir $w$ toplamı seçin. O zaman $\lvert A_T(u) - A_T(w)\rvert \le \varepsilon$ ve $\lvert\bar u - \bar w\rvert \le \varepsilon$'dur. Demek ki yeterince büyük bütün $T$'ler ve bütün $\varphi$'ler için $\lvert A_T(u) - \bar u\rvert \le 3\varepsilon$'dur.

Bir yörünge bir $V \ne \varnothing$ açık kümesiyle kesişmiyorsa, $V$'nin dışında $0$ ve içinde bir yerde pozitif olan sürekli bir $u \ge 0$ alın. Zaman ortalaması bütün $T$'ler için $0$'dır, ama $\bar u > 0$'dır. Bu bir çelişkidir.
:::

::: lean prop:larn-weyl
:::

Akışlar yerine diziler için böyle ortalamalar, Weyl'in eşit dağılım teoreminin konusudur [@weyl1916]. $z \ne 0$ ile $\langle z, \nu\rangle = 0$ ise $2\pi$ modülünde $\langle z, \varphi\rangle$ fonksiyonu her yörünge üzerinde sabittir. Demek ki hiçbir yörünge yoğun değildir ve ifade $u = e^{i\langle z, \varphi\rangle}$ için bozulur. İspat, bütün $u$'lar için bir hız vermez. Bir $\lvert\langle z, \nu\rangle\rvert$ küçük olduğunda @eq:larn-weyl-rate sınırı zayıftır. Bu küçük bölenler @sec:kam-small-divisors kısmında geri döner; orada @def:kam-diophantine onları alttan sınırlar.

::: check chk:larn-theorem
1. Boyutu 3 olan bir tor için $\nu = (1, \sqrt2, 1 + \sqrt2)$'dir. $\nu$ rezonanslı mıdır? Bir yörünge kapalı mıdır, yoğun mudur?
2. $\nu = (2, 3)$'ü $(1, 0)$'a götüren bir $A \in \mathrm{GL}_2(\mathbb{Z})$ bulun.
3. $\nu = (1, \sqrt2)$ için $\cos^2\varphi_1 \sin^2\varphi_2$'nin herhangi bir yörünge boyunca zaman ortalamasını bulun.
:::
