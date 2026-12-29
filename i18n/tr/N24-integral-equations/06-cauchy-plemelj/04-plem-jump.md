---
title: Sıçrama formülleri
source: content/N24-integral-equations/06-cauchy-plemelj/04-plem-jump.md
source_hash: "c8aaf994"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir yoğunluğun Cauchy integrali

::: definition def:plem-cauchy-integral (Cauchy integrali) {lean="none: Mathlib has cauchyPowerSeries for circles, but no Cauchy integral over a general curve"}
$\varphi$, $\Gamma$ üzerinde integrallenebilir olsun. $\varphi$ için **yoğunluğun Cauchy integrali** (Cauchy integral of the density) şu fonksiyondur:
$$ (C\varphi)(z) = \frac{1}{2\pi i} \int_\Gamma \frac{\varphi(\tau)}{\tau - z} \, d\tau , \qquad z \in \mathbb{C} \setminus \Gamma . $$ {#eq:plem-cauchy}
:::

$C\varphi$ için $\Phi$ de yazarız. İki olgu her integrallenebilir $\varphi$ için doğrudur.

- $\Phi$, $\Gamma$ üzerinde olmayan noktalarda holomorftur. $\Gamma$ üzerinde olmayan $z$ ve $z + h$ için $\frac{1}{\tau - z}$'nin fark bölümü $\frac{1}{(\tau - z)(\tau - z - h)}$'dir ve $h \to 0$ iken $\tau \in \Gamma$ için düzgün olarak $\frac{1}{(\tau - z)^2}$'ye yakınsar. Demek ki $\Phi'(z) = \frac{1}{2\pi i} \int_\Gamma \frac{\varphi(\tau)}{(\tau - z)^2} \, d\tau$'dur.
- $z \to \infty$ iken
$$ z \, \Phi(z) \to -\frac{1}{2\pi i} \int_\Gamma \varphi(\tau) \, d\tau , $$ {#eq:plem-infinity}
çünkü $\Gamma$ üzerinde düzgün olarak $\frac{z}{\tau - z} \to -1$'dir. Özel olarak $\Phi(\infty) = 0$'dır, yani $z \to \infty$ iken $\Phi(z) \to 0$'dır.

$\varphi$, $D$'yi ve $\Gamma$'yı içeren bir açık küme üzerinde holomorf olan bir fonksiyonun kısıtlamasıysa $D$'de $C\varphi = \varphi$, dış bölgede $C\varphi = 0$'dır. Bu, eğrinin @prop:plem-principal-value içindeki indisiyle @thm:cif-general-formula olur. Genel bir yoğunluk için $C\varphi$ iki tarafta da yine holomorftur, ama $\Gamma$ üzerinde iki farklı limiti vardır ve genel olarak bunların hiçbiri $\varphi$ değildir.

## İki limit

$z$, $D$'den, yani sol taraftan, $t$'ye giderken $\Phi(z)$'nin limiti için $\Phi^+(t)$, dış bölgeden, yani sağ taraftan, limit için $\Phi^-(t)$ yazarız.

::: theorem thm:plem-sokhotski-plemelj (Sokhotski ve Plemelj) {lean="none: new; Mathlib has no boundary values of Cauchy integrals"}
$0 < \alpha \le 1$ ile $\varphi \in C^\alpha(\Gamma)$ ve $\Phi = C\varphi$ olsun. $\Phi$'nin $D$'ye kısıtlamasının $D \cup \Gamma$'ya, dış bölgeye kısıtlamasının ise dış bölge ile $\Gamma$'nın birleşimine sürekli bir genişlemesi vardır. Bu genişlemelerin $\Gamma$ üzerindeki $\Phi^+$ ve $\Phi^-$ değerleri şunlardır:
$$ \Phi^+ = \tfrac12 \varphi + \tfrac12 S\varphi , \qquad \Phi^- = -\tfrac12 \varphi + \tfrac12 S\varphi . $$ {#eq:plem-jump}
Buna denk olarak
$$ \Phi^+ - \Phi^- = \varphi , \qquad \Phi^+ + \Phi^- = S\varphi . $$ {#eq:plem-jump-sum}
$\alpha < 1$ ise, yalnızca $\Gamma$ ve $\alpha$'ya bağlı olan ve aşağıdakini sağlayan bir $B$ sayısı vardır:
$$ |\Phi(z) - \Phi^\pm(t)| \le B \, \lVert \varphi \rVert_\alpha \, |z - t|^\alpha $$ {#eq:plem-rate}
burada $z$, $\Gamma$'nın yakınındaki herhangi bir nokta, $t$ ise $\Gamma$'nın ona en yakın noktasıdır; işaret $z \in D$ için $+$, dış bölgedeki $z$ için $-$'dir.
:::

Bunlar **Sokhotski-Plemelj formülleri**dir (Sokhotski-Plemelj formulas). İspatın fikri @eq:plem-subtracted içindedir: en yakın $t$ noktasındaki $\varphi(t)$ değerini yoğunluktan dışarı alırız. $\frac{1}{\tau - z}$'nin $2 \pi i$'ye bölünmüş integrali bilinir ve 1'den 0'a sıçrar. Kalanın yoğunluğu $t$'de 0'dır ve kalan sıçramaz.

::: proof
Önce $\alpha < 1$ olduğunu varsayın. $0 < |\rho| \le \rho_0$ ile $z = z_\rho(s)$ ve $t = \gamma(s)$ olsun. @prop:plem-principal-value gereğince
$$ \Phi(z) = \varphi(t) \, n(\Gamma, z) + \Psi(z) , \qquad \Psi(z) = \frac{1}{2\pi i} \int_\Gamma \frac{\varphi(\tau) - \varphi(t)}{\tau - z} \, d\tau , $$ {#eq:plem-nearest}
burada $n(\Gamma, z)$, $\rho > 0$ için 1, $\rho < 0$ için 0'dır. $\Psi(t)$, paydada $z$ yerine $t$ ile aynı integral olsun. @eq:plem-subtracted gereğince $\Psi(t) = \frac12 (S\varphi)(t) - \frac12 \varphi(t)$'dir. Fark şudur:
$$ \Psi(z) - \Psi(t) = \frac{1}{2\pi i} \int_\Gamma \big( \varphi(\tau) - \varphi(t) \big) \, \frac{z - t}{(\tau - z)(\tau - t)} \, d\tau . $$
$|u| \le \pi$ ile $\tau = \gamma(s + u)$ olsun. @lem:plem-chord-arc gereğince $|\varphi(\tau) - \varphi(t)| \le \lVert \varphi \rVert_\alpha A^\alpha |u|^\alpha$, $|\tau - z| \ge c(|u| + |\rho|)$ ve $|\tau - t| \ge c|u|$'dur. Lemmanın 1. maddesi $|\gamma'| \le A$ da verir, dolayısıyla $|z - t| \le A|\rho|$'dur. $u = |\rho| v$ değişken değiştirmesi şunu verir:
$$ |\Psi(z) - \Psi(t)| \le B \, \lVert \varphi \rVert_\alpha \int_0^\infty \frac{u^{\alpha - 1} |\rho|}{u + |\rho|} \, du = B \, \lVert \varphi \rVert_\alpha \, |\rho|^\alpha \int_0^\infty \frac{v^{\alpha - 1}}{1 + v} \, dv . $$ {#eq:plem-rate-integral}
Son integral $0 < \alpha < 1$ için sonludur. $|z - t| \ge c|\rho|$ olduğundan bu, $\Phi^+(t) = \varphi(t) + \Psi(t)$ ve $\Phi^-(t) = \Psi(t)$ ile @eq:plem-rate olur. Bunlar @eq:plem-jump içindeki fonksiyonlardır.

Her $\rho$ için $s \mapsto \Phi(z_\rho(s))$ fonksiyonu süreklidir ve @eq:plem-rate gereğince $\rho \to 0+$ iken ve $\rho \to 0-$ iken düzgün yakınsar. Demek ki $\Phi^+$ ve $\Phi^-$, $\Gamma$ üzerinde süreklidir. Şimdi $z_j \in D$, $z_j \to t_0 \in \Gamma$ olan herhangi noktalar olsun ve $t_j$, $\Gamma$'nın $z_j$'ye en yakın bir noktası olsun. O zaman $|t_j - t_0| \le |t_j - z_j| + |z_j - t_0| \le 2 |z_j - t_0|$'dır, dolayısıyla $\Phi^+(t_j) \to \Phi^+(t_0)$'dır. @eq:plem-rate gereğince $\Phi(z_j) - \Phi^+(t_j) \to 0$'dır. Buradan $\Phi(z_j) \to \Phi^+(t_0)$ çıkar. Demek ki $\Phi$, $\Gamma$ üzerindeki $\Phi^+$ değerleriyle, $D \cup \Gamma$ üzerinde süreklidir. Dış bölge için aynı yolla akıl yürütürüz.

$\alpha = 1$ için, her $\alpha' < 1$ için $\varphi \in C^{\alpha'}(\Gamma)$ olduğunu kullanın.
:::

Limit, $z$'nin bir taraftan $t$'ye yaklaştığı her yol için, $\Gamma$'ya teğet olan bir eğri boyunca da, vardır (bölümün başındaki @fig:plem-approach bir normali gösteriyor).

::: example ex:plem-pole-jump (Kutbu olan yoğunluk)
$a \notin \Gamma$ ile $\varphi(\tau) = \frac{1}{\tau - a}$ olsun. @ex:plem-pole içindeki gibi, $z \notin \Gamma$, $z \ne a$ için
$$ (C\varphi)(z) = \frac{1}{z - a} \big( n(\Gamma, z) - n(\Gamma, a) \big) . $$
$a$ dış bölgedeyse bu, $D$'de $\frac{1}{z - a}$, dış bölgede 0'dır. $a \in D$ ise $D$'de 0, dış bölgede $-\frac{1}{z - a}$'dır. İki durumda da $\Phi^+ - \Phi^-$ sıçraması $\frac{1}{t - a}$'dır ve limitlerin toplamı @eq:plem-pole içindeki $S\varphi$ fonksiyonudur.
:::

::: example ex:plem-real-part (Çember üzerinde gerçek kısım)
$\Gamma$ birim çember ve $\varphi(\tau) = \operatorname{Re} \tau$ olsun. Çember üzerinde $\bar\tau = \frac1\tau$'dur, dolayısıyla $\varphi(\tau) = \frac12 \big( \tau + \frac1\tau \big)$'dur. $\tau$ için Cauchy formülü, $\frac1\tau$ için $a = 0$ ile @ex:plem-pole-jump gereğince
$$ \Phi(z) = \frac z2 \quad (|z| < 1) , \qquad \Phi(z) = -\frac{1}{2z} \quad (|z| > 1) . $$ {#eq:plem-real-part}
Demek ki $\Phi^+(t) = \frac t2$ ve $\Phi^-(t) = -\frac{1}{2t}$'dir; ayrıca $S\varphi(t) = \frac12 \big( t - \frac1t \big) = i \operatorname{Im} t$'dir. Yoğunluk gerçektir, ama çemberin içinde $\Phi$, $z$'nin gerçek kısmı değildir. Cauchy integrali, $S\varphi = \varphi$ olmadıkça, $D$'de, $\Gamma$ üzerindeki değerleri verilen bir holomorf fonksiyon bulma problemini çözmez.
:::

## Limitler Hölder fonksiyonlarıdır

::: theorem thm:plem-privalov (Privalov) {lean="none: new; Mathlib has no theorem of Privalov"}
$0 < \alpha < 1$ ve $\varphi \in C^\alpha(\Gamma)$ olsun.

1. $S\varphi \in C^\alpha(\Gamma)$'dır ve yalnızca $\Gamma$ ve $\alpha$'ya bağlı bir $B$ sayısıyla $\lVert S\varphi \rVert_\alpha \le B \, \lVert \varphi \rVert_\alpha$'dır. Demek ki $\Phi^+$ ve $\Phi^-$, $C^\alpha(\Gamma)$'dadır.
2. $\Phi^+$ ile genişletilen $\Phi = C\varphi$, bütün $z, z' \in D \cup \Gamma$ için $|\Phi(z) - \Phi(z')| \le B \, \lVert \varphi \rVert_\alpha \, |z - z'|^\alpha$'yı sağlar. Dış bölge için, $\Phi^-$ ile, aynısı doğrudur.
:::

Bu, **Privalov teoremi**dir (Privalov's theorem). 1. maddede güçlük, $\frac{1}{|\tau - t|}$'nin integrallenebilir olmamasıdır; bu yüzden @prop:plem-weak-kernel önermesinin yöntemi işe yaramaz: bir logaritma verirdi. $t$'nin iki tarafının birbirini götürmesi onu ortadan kaldırır.

::: proof
Bu ispatta $B$, yalnızca $\Gamma$ ve $\alpha$'ya bağlı olan ve her yerde başka olabilen bir sayıdır. $\lVert \varphi \rVert_\alpha = 1$ olduğunu varsayabiliriz.

*Madde 1.* $f(\sigma) = \varphi(\gamma(\sigma))$ ve $g(s, \sigma) = \frac{\gamma'(\sigma)}{\gamma(\sigma) - \gamma(s)}$ olsun. @eq:plem-subtracted gereğince $S\varphi(\gamma(s)) = f(s) + \frac{1}{\pi i} I(s)$'dir; burada
$$ I(s) = \int_{s - \pi}^{s + \pi} (f(\sigma) - f(s)) \, g(s, \sigma) \, d\sigma . $$
$|f(\sigma) - f(s)| \le B |\sigma - s|^\alpha$ ve $|g(s, \sigma)| \le \frac{B}{|\sigma - s|}$ olduğundan $I$ fonksiyonu $B$ ile sınırlıdır. $0 < \delta \le 1$ ile $s' = s + \delta$ olsun. İntegrandın periyodu $2\pi$ olduğundan $I(s')$'de aynı aralık üzerinde integral alabiliriz. $J$, $|\sigma - s| < 2\delta$ olan $\sigma$'ların kümesi, $J'$ ise aralığın kalanı olsun. O zaman
$$ \begin{aligned} I(s) - I(s') = {} & \int_J (f(\sigma) - f(s)) \, g(s, \sigma) \, d\sigma - \int_J (f(\sigma) - f(s')) \, g(s', \sigma) \, d\sigma \\ & + \int_{J'} (f(\sigma) - f(s)) \, \big( g(s, \sigma) - g(s', \sigma) \big) \, d\sigma + (f(s') - f(s)) \int_{J'} g(s', \sigma) \, d\sigma . \end{aligned} $$ {#eq:plem-privalov-split}
Dört terimi $B\delta^\alpha$ ile sınırlarız.

*Birincisi* en çok $B \int_{|u| < 2\delta} |u|^{\alpha - 1} \, du \le B \delta^\alpha$'dır. *İkincisi*, $J$ üzerinde $|\sigma - s'| < 3\delta$ olduğundan aynı yolla sınırlanır.

*Üçüncü* terimde
$$ g(s, \sigma) - g(s', \sigma) = \gamma'(\sigma) \, \frac{\gamma(s) - \gamma(s')}{(\gamma(\sigma) - \gamma(s))(\gamma(\sigma) - \gamma(s'))} . $$
$J'$ üzerinde $\frac12 |\sigma - s| \le |\sigma - s'| \le \frac{3\pi}{2}$'dir. Demek ki @lem:plem-chord-arc içindeki madde 1 modülü $\frac{B\delta}{|\sigma - s|^2}$ ile sınırlar ve üçüncü terim en çok $B\delta \int_{2\delta}^\infty u^{\alpha - 2} \, du \le \frac{B \delta^\alpha}{1 - \alpha}$'dır. Burada $\alpha < 1$ gerekir.

*Dördüncü* terimde $|f(s') - f(s)| \le B\delta^\alpha$'dır, dolayısıyla integralinin sınırlı olması gerekir. @lem:plem-comparison gereğince $g(s', \sigma)$ yerine, en çok $2\pi M$ hatayla, $\frac{1}{\sigma - s'}$ koyabiliriz. Ve
$$ \int_{J'} \frac{d\sigma}{\sigma - s'} = \log \frac{3\delta}{\pi + \delta} + \log \frac{\pi - \delta}{\delta} = \log \frac{3(\pi - \delta)}{\pi + \delta} , $$ {#eq:plem-cancel}
bu, $0 < \delta \le 1$ için $\log \frac32$ ile $\log 3$ arasındadır. Demek ki iki büyük parça birbirini götürür ve dördüncü terim en çok $B\delta^\alpha$'dır.

Bu, $|s - s'| \le 1$ için $|I(s) - I(s')| \le B |s - s'|^\alpha$ olduğunu ispatlar. @lem:plem-chord-arc ile madde 1'i elde ederiz.

*Madde 2.* $d(z)$, $z$'nin $\Gamma$'ya uzaklığı olsun. Önce $\Phi'$'yü sınırlarız. $d(z) \le c\rho_0$ olsun, $t$ en yakın bir nokta ve $z = z_\rho(s)$ olsun. $\int_\Gamma \frac{d\tau}{(\tau - z)^2} = 0$ olduğundan
$$ |\Phi'(z)| = \left| \frac{1}{2\pi i} \int_\Gamma \frac{\varphi(\tau) - \varphi(t)}{(\tau - z)^2} \, d\tau \right| \le B \int_0^\infty \frac{u^\alpha}{(u + |\rho|)^2} \, du = B |\rho|^{\alpha - 1} \le B \, d(z)^{\alpha - 1} . $$ {#eq:plem-derivative}
$d(z) > c\rho_0$ için $|\Phi'(z)| \le B$'dir. Şimdi $z, z'$'nün ikisi de $D$'de ya da ikisi de dış bölgede olsun. $\Phi$ sınırlı olduğundan $|z - z'| \le 1$ olduğunu varsayabiliriz.

*Durum 1:* $|z - z'| < \frac12 d(z)$. O zaman $z$'den $z'$'ye giden doğru parçasının bütün noktalarının $\Gamma$'ya uzaklığı $\frac12 d(z)$'den büyüktür. Demek ki $|\Phi(z) - \Phi(z')| \le B \, |z - z'| \, (d(z)^{\alpha - 1} + 1)$'dir. $|z - z'|^{1 - \alpha} \le d(z)^{1 - \alpha}$ ve $|z - z'| \le 1$ olduğundan bu en çok $2B \, |z - z'|^\alpha$'dır.

*Durum 2:* $|z - z'| \ge \frac12 d(z)$. O zaman $d(z) \le 2 |z - z'|$ ve $d(z') \le 3|z - z'|$'dür. En yakın $t$ ve $t'$ noktaları için $|t - t'| \le 6|z - z'|$'dür. İki uzaklık da en çok $c\rho_0$ ise @eq:plem-rate, madde 1 ve yine @eq:plem-rate, $\Phi(z) - \Phi^\pm(t)$, $\Phi^\pm(t) - \Phi^\pm(t')$ ve $\Phi^\pm(t') - \Phi(z')$ farklarını sınırlar. Bunlardan biri daha büyükse $|z - z'| \ge \frac13 c\rho_0$'dır ve $\Phi$ sınırlı olduğundan sınır geçerlidir.

$z$ ya da $z'$, $\Gamma$ üzerindeyse limit alın.
:::

$\alpha = 1$ için madde 1 yanlıştır (@exr:plem-not-lipschitz) ve yalnızca sürekli olan fonksiyonlar için limitler var olmayabilir (@exr:plem-not-continuous).

## Eğriye yakın değerler

$C\varphi(z)$'yi nasıl hesaplarız? $\Gamma$'dan uzaktaki $z$ için parametreye göre yamuk kuralı iyidir. $\Gamma$'nın yakınında integrandın yüksek bir tepesi vardır ve kural, uzaklığın yanında küçük olan bir adım gerektirir. @eq:plem-nearest ayrışımı burada da yardımcı olur.

::: algorithm alg:plem-near (Eğrinin yakınında bir Cauchy integrali)
Girdi: `c` eğrisi, `phi` yoğunluğu, bir $z$ noktası ve onun $\Gamma$ üzerindeki en yakın $t$ noktasının `s0` parametresi, $\Gamma$'nın $z$'ye göre eğri indisi ve düğümlerin $n$ sayısı. Çıktı: $(C\varphi)(z)$'nin bir yaklaşık değeri. `Integral` fonksiyonu @eq:plem-cauchy için yamuk kuralıdır. Bu, `examples/N24/cauchy` paketinin `Near` fonksiyonudur.

```go file=examples/N24/cauchy/cauchy.go region=near
at := phi(c.G(s0))
rest := func(t complex128) complex128 { return phi(t) - at }
return complex(index, 0)*at + Integral(c, rest, z, n)
```
:::

::: example ex:plem-distances (Üç uzaklık)
$\Gamma$, $\gamma(s) = 2 \cos s + i \sin s$ elipsi ve $\varphi(\tau) = \operatorname{Re} \tau$ olsun. $\Phi$'yi elle hesaplayabiliriz. $\Gamma$ üzerinde $\operatorname{Re} \tau = \frac23 \tau + \frac23 \big( \tau - \sqrt{\tau^2 - 3} \big)$'tür; burada kök, sonsuzda $\tau$ gibi olan köktür. $\tau = 2 \cos s + i \sin s$ ile bu kök $\cos s + 2i \sin s$'dir. Birinci terim düzlemde holomorftur, ikincisi dış bölgede holomorftur ve sonsuzdaki değeri 0'dır. @sec:plem-involution kısmında bunun şunu verdiğini göreceğiz:
$$ \Phi(z) = \tfrac23 z \quad (z \in D) , \qquad \Phi(z) = -\tfrac23 \big( z - \sqrt{z^2 - 3} \big) \quad (z \text{ dışarıda}) . $$ {#eq:plem-ellipse}
$t = \gamma(1) = 1.08060 + 0.84147 i$'yi ve normal üzerinde $t$'ye $d$ uzaklığındaki noktaları alın.

| $d$ | içeride | dışarıda | fark |
| --- | --- | --- | --- |
| 0.1 | $0.70002 + 0.49751 i$ | $-0.34040 + 0.53089 i$ | $1.04042 - 0.03339 i$ |
| 0.01 | $0.71837 + 0.55463 i$ | $-0.35817 + 0.55782 i$ | $1.07653 - 0.00319 i$ |
| 0.001 | $0.72020 + 0.56035 i$ | $-0.36000 + 0.56066 i$ | $1.08020 - 0.00032 i$ |
| limit | $0.72040 + 0.56098 i$ | $-0.36020 + 0.56098 i$ | $1.08060$ |

Sonraki tablo, içeride hesaplanan değerin hatasını, çıkarma yapmayan ve yapan kural için gösteriyor.

| $d$ | yöntem | $n = 64$ | $n = 256$ | $n = 1024$ |
| --- | --- | --- | --- | --- |
| 0.1 | düz | $2.7 \cdot 10^{-2}$ | $4.3 \cdot 10^{-7}$ | $< 10^{-15}$ |
| 0.1 | @alg:plem-near | $2.5 \cdot 10^{-3}$ | $3.8 \cdot 10^{-8}$ | $< 10^{-15}$ |
| 0.01 | düz | $0.78$ | $0.24$ | $3.3 \cdot 10^{-3}$ |
| 0.01 | @alg:plem-near | $6.8 \cdot 10^{-3}$ | $2.2 \cdot 10^{-3}$ | $2.9 \cdot 10^{-5}$ |
| 0.001 | düz | $0.96$ | $0.69$ | $1.3$ |
| 0.001 | @alg:plem-near | $8.5 \cdot 10^{-4}$ | $6.1 \cdot 10^{-4}$ | $1.2 \cdot 10^{-3}$ |

Çıkarma yapılmazsa, $d$ düğümler arasındaki uzaklıktan küçükken sonuç işe yaramaz. Çıkarma yapılınca hata küçüktür, çünkü çekirdeğin büyük olduğu yerde yoğunluk 0'dır. Ama düğümler birbirinden fazla uzak olduğu sürece hata $n$ ile azalmaz. Bölüm 12 bu soruya geri döner.
:::

::: check chk:plem-jump
1. $\Gamma$ birim çember ve $\varphi(\tau) = 3 + \tau^{-2}$ olsun. $\Phi$'yi iki tarafta bulun ve @eq:plem-jump-sum eşitliklerini kontrol edin.
2. Bir $\varphi$ yoğunluğu için $\Phi$ fonksiyonu dış bölgede 0'dır. $S\varphi$ nedir?
3. @thm:plem-sokhotski-plemelj teoreminin ispatı neden sabit bir $t$ değil de $z$'ye en yakın bir $t$ noktası kullanır?
:::
