---
title: "Küçük bir ordinal için büyük bir ad"
source: content/F13-proof-theory/12-beyond-predicativity/03-impd-collapsing.md
source_hash: "a997cd51"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ad sistemi sonlu sayıda fonksiyon altında kapalıdır ve adı olmayan ilk ordinal onun limitidir: toplamlar ve $\omega$'nın kuvvetleri için $\varepsilon_0$, Veblen fonksiyonları için $\Gamma_0$. Daha ileri gitmek için limite bir ad verilir ve yeniden başlanır. Bu limitleri sayarsak $\alpha$ ordinali, $\alpha$ numaralı limite bir ad verir. Ama önce $\alpha$'nın bir ada ihtiyacı vardır ve bir noktada sayma işi kendi sonucuna gerek duyar. Çıkış yolu Bachmann'a aittir [@rathjensieg2024, Kısım 5.3.1]. Çok fazla büyük olan ordinallerle sayarız ve bunların baştan beri adları vardır.

Bu kısım ve sonraki kısım, kümeler teorisi içinde olağan matematiktir. $\Omega$ ilk sayılamaz ordinal olsun.

## Fonksiyon

::: definition def:impd-psi ($\psi$ fonksiyonu) {lean="none: planned in math3-lean, Mathlib has no such function"}
$\alpha$ bir ordinal olsun ve $\psi(\xi)$ bütün $\xi < \alpha$ için tanımlanmış olsun. $C(\alpha)$ kümesi, şu özellikleri taşıyan en küçük ordinal kümesidir:

1. $0$ ve $\Omega$ onun içindedir;
2. $a$ ve $b$ onun içindeyse $a + b$ ve $\omega^a$ da içindedir;
3. $\xi < \alpha$ onun içindeyse $\psi(\xi)$ de içindedir.

$\psi(\alpha)$, $C(\alpha)$'da olmayan en küçük ordinaldir. Bu $\psi$, bizim kullandığımız **ordinal çökertme fonksiyonu**dur (ordinal collapsing function).
:::

Sözle söylersek, $C(\alpha)$'da toplamlarla, $\omega$'nın kuvvetleriyle ve $\psi$'nin önceki değerleriyle *kurulabilen* bütün ordinaller vardır. Kural 3'te $\xi$ argümanının da kurulmuş olması gerekir. $C(\alpha)$ kümesi sayılabilirdir, çünkü her elemanın sonlu bir tarifi vardır. Demek ki $\psi(\alpha)$ her $\alpha$ için sayılabilir bir ordinaldir: [[collapsing-function|Ordinal çökertme fonksiyonu]] büyük ordinalleri küçüklere götürür. İki olgu daha hemen çıkar. $\alpha \le \beta$ ise $C(\alpha) \subseteq C(\beta)$ ve $\psi(\alpha) \le \psi(\beta)$ olur. $\xi < \alpha$ ordinali $C(\alpha)$'daysa $\psi(\xi)$ de oradadır, dolayısıyla $\psi(\xi) < \psi(\alpha)$ olur.

::: example ex:impd-psi-walk (İlk değerler elle)

1. *$\alpha = 0$.* Kural 3 bir şey vermez. Toplamlar ve kuvvetlerle 0'dan $\varepsilon_0$'ın altındaki her ordinale varırız, $\varepsilon_0$'a varamayız. Demek ki $\psi(0) = \varepsilon_0$'dır. Çok yukarıda, $C(0)$'da $\Omega, \Omega + 1, \omega^{\Omega + 1}, \dots$ vardır ve arada büyük bir boşluk bulunur (@fig:impd-collapse).
2. *$\alpha = 1$.* Şimdi $\varepsilon_0 = \psi(0)$ kurulur, sonra $\varepsilon_0 + 1$, $\omega^{\varepsilon_0 + 1}$ ve $\varepsilon_1$'in altındaki bütün ordinaller. Demek ki $\psi(1) = \varepsilon_1$'dir ve böyle süreriz: $\psi(\alpha) = \varepsilon_{\alpha}$.
3. *Yürüyüş durur.* Bu, $\alpha$'nın kendisi kurulduğu sürece iyi gider. $\kappa = \varphi_2(0)$, $\varepsilon_{\alpha} = \alpha$ olan ilk $\alpha$ olsun. $\kappa$'nın altındaki bütün ordinaller kurulur, sonra da $\Omega$ ve daha büyükleri. Demek ki $\psi(\kappa)$'yı kullanamayız ve $\psi(\kappa + 1)$ yine $\kappa$'dır. Aynısı $\Omega$'ya kadar bütün $\alpha$'lar için geçerlidir.
4. *$\Omega$ yardım eder.* $\Omega$, kural 1 ile kurulur. Demek ki $\alpha = \Omega + 1$ için $\psi(\Omega) = \kappa$'yı kullanabiliriz ve $\psi$ yeniden yükselir: $\psi(\Omega + 1) = \varepsilon_{\kappa + 1}$ (@fig:impd-psi).
:::

::: figure fig:impd-collapse {fig=f13-impd-collapse width=0.95}
Ordinaller çizgisi üzerinde $C(0)$, $C(1)$ ve $C(\Omega + 1)$ kümeleri; resim ölçekli değildir. Her biri $\psi(\alpha)$'ya kadar bir başlangıç parçasını doldurur. Sonra $\Omega$'ya kadar bir boşluk gelir ve $\Omega$'nın üstünde yine elemanlar vardır.
:::

::: figure fig:impd-psi {fig=f13-impd-psi width=0.9}
$\psi$'nin grafiği; resim ölçekli değildir. Köşegenle $\varphi_2(0)$'da buluşur ve oradan $\Omega$'ya kadar sabittir. $\Omega$'dan sonra $\varphi_2(1)$'e yükselir, sonra $\Omega \cdot 2$'ye kadar yine sabittir.
:::

$\Omega$'dan başlayarak $\psi(\Omega + \alpha)$ sıradaki epsilon sayılarını tarar. Sıradaki $\varphi_2(1)$ sabit noktasında durur ve $\Omega \cdot 2$'yi bekler. Demek ki her $\Omega$ terimi, $\alpha \mapsto \varepsilon_{\alpha}$'nın bir sabit noktasını, yani $\varphi_2$'nin bir değerini sayar. $\varphi_2(\alpha) = \alpha$ olduğunda bu sayma da durur ve $\psi$, $\Omega^2$'yi bekler.

## Neler kurulur

$C(\alpha)$ hakkındaki her şey tek bir ordinalden, $\psi(\alpha)$'dan çıkar.

::: lemma lem:impd-closed ($C(\alpha)$ kümeleri) {lean="none: planned in math3-lean, Mathlib has no such function"}
Bir $\zeta \le \Omega$ epsilon sayısı için $D_{\zeta}$, $\Omega$'yı ve $\zeta$'nın altındaki bütün ordinalleri içeren ve $a + b$ ile $\omega^a$ altında kapalı olan en küçük küme olsun. Şu koşula bakarız:
$$ \psi(\nu) < \zeta \quad \text{her } \nu < \alpha \text{ için, ait olduğu küme: } D_{\zeta} . $$ {#eq:impd-psi-least}

1. $D_{\zeta}$'nın her elemanı $\zeta$'nın altındadır ya da en az $\Omega$'dır. $D_{\zeta}$, bir ordinalle birlikte onun Cantor normal biçimindeki $\omega^c$ terimlerini ve onların $c$ üslerini de içerir.
2. $\psi(\alpha)$ bir epsilon sayısıdır ve $C(\alpha) = D_{\psi(\alpha)}$'dır. Dahası $\psi(\alpha)$, @eq:impd-psi-least koşulunu sağlayan en küçük $\zeta$ epsilon sayısıdır.
3. $\alpha \in C(\alpha)$ ise $\psi(\alpha + 1)$, $\psi(\alpha)$'dan sonraki epsilon sayısıdır. Değilse $\psi(\alpha + 1) = \psi(\alpha)$'dır.
4. $\lambda$ bir limitse $\psi(\lambda) = \sup_{\alpha < \lambda} \psi(\alpha)$'dır.
:::

::: proof
*Madde 1.* $x < \zeta$ ya da $x \ge \Omega$ olan $x$ ordinalleri toplamlar ve $\omega$'nın kuvvetleri altında kapalıdır, çünkü $\zeta$ bir epsilon sayısıdır. Demek ki $D_{\zeta}$'yı içerirler. İkinci iddia $\Omega = \omega^{\Omega}$ için ve bütün $x < \zeta$ için geçerlidir. $a + b$'nin terimleri $a$'nın ya da $b$'nin terimleridir, $\omega^a$'nın ise üssü $a$ olan tek bir terimi vardır.

*Madde 2.* $\zeta = \psi(\alpha)$ olsun. $\zeta$'nın altındaki bütün ordinaller $C(\alpha)$'dadır, $\zeta$ değildir. Demek ki $\zeta$ daha küçük ordinallerin bir toplamı değildir, $c < \zeta$ olan bir $\omega^c$ değildir ve $\zeta \ne 0$'dır. Dolayısıyla $\zeta$ bir epsilon sayısıdır ve $D_{\zeta} \subseteq C(\alpha)$ olur. Öbür kapsama için $D_{\zeta}$'nın kural 3'ü sağladığını kontrol ederiz. $\xi < \alpha$ ordinali $D_{\zeta}$'daysa $C(\alpha)$'dadır. Demek ki $\psi(\xi) < \psi(\alpha) = \zeta$ ve $\psi(\xi) \in D_{\zeta}$ olur. Bu, $\zeta$ için @eq:impd-psi-least koşulunu da gösterir. Şimdi $\zeta'$, @eq:impd-psi-least koşulunu sağlayan herhangi bir epsilon sayısı olsun. $\zeta' < \Omega$ olduğunu varsayabiliriz. O zaman $D_{\zeta'}$ tanımdaki üç özelliği taşır, dolayısıyla $C(\alpha) \subseteq D_{\zeta'}$ olur. $\zeta' \notin D_{\zeta'}$ olduğundan $\psi(\alpha) \le \zeta'$ elde ederiz.

*Madde 3.* $\alpha \in C(\alpha)$ ise $\psi(\alpha) < \psi(\alpha + 1)$ olur. Sıradaki epsilon sayısı $\alpha + 1$ için @eq:impd-psi-least koşulunu sağlar, çünkü bütün $\nu \le \alpha$ için $\psi(\nu) \le \psi(\alpha)$'dır. $\alpha \notin C(\alpha) = D_{\psi(\alpha)}$ ise $\psi(\alpha)$'nın kendisi $\alpha + 1$ için @eq:impd-psi-least koşulunu sağlar, çünkü $\nu = \alpha$ hesaba katılmaz.

*Madde 4.* $\zeta$ supremum olsun. Bir epsilon sayısıdır ve $\zeta \le \psi(\lambda)$'dır. $\zeta$ ve $\lambda$ için @eq:impd-psi-least koşulunu kontrol ederiz. $\nu < \lambda$ ordinali $D_{\zeta}$'da olsun. $\nu$'yü kurmak için $\zeta$'nın altındaki yalnızca sonlu sayıda ordinal kullanılır. Demek ki $\nu \in D_{\psi(\alpha)} = C(\alpha)$ olan bir $\alpha < \lambda$ vardır ve $\alpha > \nu$ alabiliriz. O zaman $\psi(\nu) < \psi(\alpha) \le \zeta$ olur.
:::

## Adım

Amacımız $\psi(\sigma + \Omega^{\gamma})$'nın büyüklüğüdür. Büyük $\gamma$ için $\varphi_{1 + \gamma}$ doğru fonksiyon değildir, çünkü $\gamma$, karşılaştırdığımız ordinallerden büyük olabilir. Bu yüzden yalnızca zaten orada olan indisleri alırız. $E_{\gamma}$, şunu sağlayan $\eta$ epsilon sayılarının sınıfı olsun:
$$ \varphi_{1 + \delta}(x) < \eta \quad \text{her } x < \eta \text{ ve her } \delta < \gamma \text{ için, koşul: } \delta < \eta . $$ {#eq:impd-step-class}
$\gamma < \eta$ ise $\eta \in E_{\gamma}$, $\eta$'nın $\varphi_{1 + \gamma}$'nın bir değeri olduğunu söyler. Çünkü süreklilik gereğince bütün $\delta < \gamma$ için $\varphi_{1 + \delta}(\eta) \le \eta$'dır, dolayısıyla $\eta$ ortak bir sabit noktadır. $\varphi_{1 + \gamma}$'nın bir değeri her zaman $E_{\gamma}$'dadır. Aynı biçimde $\eta \in E_{\Omega}$, sayılabilir $\eta$ için $\varphi_{\eta}(0) = \eta$ olduğunu söyler. Böyle en küçük $\eta$, $\Gamma_0$'dır ve sıradakine $\Gamma_1$ denir.

İspat $\Omega$ tabanında normal biçimi kullanır (@thm:oar-cantor-normal-form). Terimleri, $1 \le \beta < \Omega$ olmak üzere $\Omega^{\delta} \cdot \beta$'dır. $\delta < \Omega$ olmak üzere, normal biçimde $\delta = \omega^{d_1} + \dots + \omega^{d_m}$ ve $\beta = \omega^{b_1} + \dots + \omega^{b_k}$ ise şu geçerlidir:
$$ \Omega^{\delta} \cdot \beta = \omega^{\Omega \cdot \delta + b_1} + \dots + \omega^{\Omega \cdot \delta + b_k} , \qquad \Omega \cdot \delta = \omega^{\Omega + d_1} + \dots + \omega^{\Omega + d_m} . $$ {#eq:impd-base-omega}
Lemmanın 1. maddesi gereğince terim, ancak ve ancak $\delta$ ve $\beta$, $\zeta$'nın altındaysa $D_{\zeta}$'dadır. $\nu$, $D_{\zeta}$'daysa $\nu$'nün $\Omega$ tabanındaki bütün terimleri ve ilk terimlerinin bütün toplamları da oradadır.

::: lemma lem:impd-step (Uzunluğu $\Omega^{\gamma}$ olan bir adım) {lean="none: planned in math3-lean, Mathlib has no such function"}
$\gamma \le \Omega$ olsun, $\sigma$, $\Omega^{\gamma}$'nın bir katı olsun ve $\sigma \in C(\sigma)$ olsun. O zaman $\psi(\sigma + \Omega^{\gamma})$, $E_{\gamma}$'nın $\psi(\sigma)$'nın üstündeki en küçük elemanıdır.
:::

::: proof
$\gamma$ üzerinde tümevarımla. $\zeta = \psi(\sigma)$ ve $\theta = \psi(\sigma + \Omega^{\gamma})$ olsun. $\sigma \in C(\sigma)$'dan $\zeta < \theta$ elde ederiz.

*Adım 1: $\theta \in E_{\gamma}$.* $x < \theta$, $\delta < \gamma$ ve $\delta < \theta$ olsun. $\varphi_{1 + \delta}$'nın $\theta$'nın altında birçok değerini arıyoruz.

$\alpha$, $x$ ve $\delta$'nın $\psi(\alpha)$'nın altında olduğu en küçük $\alpha \ge \sigma$ ordinali olsun. @lem:impd-closed içindeki madde 4 gereğince $\alpha < \sigma + \Omega^{\gamma}$'dır ve ya $\alpha = \sigma$'dır ya da $\alpha$ bir ardıldır. İkinci durumda $\psi(\alpha_0) < \psi(\alpha)$ olmak üzere $\alpha = \alpha_0 + 1$'dir, dolayısıyla madde 3 gereğince $\alpha_0 \in C(\alpha_0)$ olur. Demek ki iki durumda da $\alpha \in C(\alpha)$'dır.

$\alpha = \sigma + \rho_1 + \rho_2$ yazın; burada $\rho_1$, $\Omega^{\delta}$'nın bir katı ve $\rho_2 < \Omega^{\delta}$'dır. Şunu koyun:
$$ \tau_y = \sigma + \rho_1 + \Omega^{\delta} \cdot (1 + y) \quad \text{şunlar için: } y \le x + 1 . $$
O zaman $\alpha < \tau_y < \sigma + \Omega^{\gamma}$ olur. $\sigma + \rho_1$ toplamı $\alpha$'nın ilk terimlerinden oluşur, dolayısıyla $C(\alpha)$'dadır. $\delta$ ve $y$, $\psi(\alpha)$'nın altında olduğundan $\tau_y \in C(\alpha) \subseteq C(\tau_y)$ elde ederiz. Demek ki $\delta$ için hipotez gereğince $\psi(\tau_{y + 1})$, $E_{\delta}$'nın $\psi(\tau_y)$'den sonraki elemanıdır. $\delta$'nın üstündedir, dolayısıyla $\varphi_{1 + \delta}$'nın bir değeridir; şöyle yazalım:
$$ \psi(\tau_{y + 1}) = \varphi_{1 + \delta}(h(y)) \quad \text{şunlar için: } y \le x . $$
$h$ fonksiyonu kesin artandır, dolayısıyla, @ex:tfr-increasing içindeki gibi, $y \le h(y)$ olur. $y = x$ için bu, $\varphi_{1 + \delta}(x) \le \psi(\tau_{x + 1})$ verir. $\tau_{x + 1}$ kendi $C$'sinde olduğundan $\psi(\tau_{x + 1}) < \theta$'dır.

*Adım 2: bir sınır.* $\delta < \gamma$ ve $y < \Omega$ için şunu gösteririz:
$$ \psi(\sigma + \Omega^{\delta} \cdot y) \le \varphi_{1 + \delta}(\zeta + y) $$ {#eq:impd-step-bound}
Bunun için $y$ üzerinde tümevarım kullanırız. $y = 0$ için $\zeta \le \varphi_{1 + \delta}(\zeta)$ der. Bir $y$ limiti için iki taraf da süreklidir. Şimdi $y$ için geçerli olsun ve $\sigma' = \sigma + \Omega^{\delta} \cdot y$ olsun. $\sigma' \in C(\sigma')$ ise $\delta$ için hipotez gereğince $\psi(\sigma' + \Omega^{\delta})$ ordinali, $E_{\delta}$'nın $\psi(\sigma')$'nün üstündeki en küçük elemanıdır. $\varphi_{1 + \delta}(\zeta + y + 1)$ değeri böyle bir elemandır. $\sigma' \notin C(\sigma')$ ise $\sigma' \le \nu < \sigma' + \Omega^{\delta}$ olsun. O zaman $\sigma'$, $\nu$'nün ilk terimlerinin bir toplamıdır, dolayısıyla $\nu \notin C(\sigma')$ olur. Demek ki @eq:impd-psi-least gereğince $\psi$, $\sigma' + \Omega^{\delta}$'ya kadar değişmez.

*Adım 3: $E_{\gamma}$'daki her $\eta > \zeta$ için $\theta \le \eta$.* $\eta < \Omega$ alabiliriz. $\eta$ için @eq:impd-psi-least koşulunu kontrol ederiz. $\nu < \sigma + \Omega^{\gamma}$, $D_{\eta}$'da olsun. $\nu \le \sigma$ ise $\psi(\nu) \le \zeta < \eta$ olur. Değilse $\delta < \gamma$, $1 \le \beta < \Omega$ ve $\rho < \Omega^{\delta}$ olmak üzere $\nu = \sigma + \Omega^{\delta} \cdot \beta + \rho$'dur ve $\delta$ ile $\beta$, $\eta$'nın altındadır. Adım 2 gereğince $\psi(\nu) \le \varphi_{1 + \delta}(\zeta + \beta + 1)$ olur. Bu, @eq:impd-step-class gereğince $\eta$'nın altındadır.
:::

## Değerler

::: theorem thm:impd-psi-values ($\psi$'nin değerleri) {lean="none: planned in math3-lean, Mathlib has no such function"}
$\psi$ fonksiyonunun değerleri şunlardır.

| $\alpha$ | $\psi(\alpha)$ | sözle |
| --- | --- | --- |
| $\alpha \le \varphi_2(0)$ | $\varepsilon_{\alpha}$ | $\psi$ epsilon sayılarını sayar |
| $\varphi_2(0) \le \alpha \le \Omega$ | $\varphi_2(0)$ | $\psi$, $\Omega$'yı bekler |
| $\Omega + 1$ | $\varepsilon_{\varphi_2(0) + 1}$ | $\psi$ yeniden sayar |
| $\Omega \cdot 2$ | $\varphi_2(1)$ | her $\Omega$, $\varphi_2$'nin bir değeridir |
| $0 < \gamma < \Gamma_0$ için $\Omega^{\gamma}$ | $\varphi_{1 + \gamma}(0)$ | her üs bir fonksiyondur |
| $\Omega^{\Omega}$ | $\Gamma_0$ | $\psi$ bütün fonksiyonları kullanır |
| $\Omega^{\Omega} \cdot 2$ | $\Gamma_1$ | $\psi$, $\Gamma$ ordinallerini sayar |
:::

::: proof
*Satır 1 ve 2.* $\kappa = \varphi_2(0)$ olsun. @eq:impd-psi-least gereğince $\psi(0)$ en küçük epsilon sayısıdır. $\alpha < \kappa$ ve $\psi(\alpha) = \varepsilon_{\alpha}$ ise $\alpha < \varepsilon_{\alpha}$'dır, dolayısıyla $\alpha \in C(\alpha)$ ve @lem:impd-closed içindeki madde 3 gereğince $\psi(\alpha + 1) = \varepsilon_{\alpha + 1}$ olur. Limitler madde 4'tür. Demek ki $\psi(\kappa) = \varepsilon_{\kappa} = \kappa$'dır. Şimdi $\kappa \le \alpha \le \Omega$ olsun. $D_{\kappa}$'nın bir $\nu < \alpha$ elemanı $\kappa$'nın altındadır, dolayısıyla $\psi(\nu) = \varepsilon_{\nu} < \kappa$ olur. Demek ki $\kappa$, $\alpha$ için @eq:impd-psi-least koşulunu sağlar ve $\psi(\alpha) = \kappa$'dır.

*Satır 3 ve 4.* $\Omega \in C(\Omega)$'dır. @lem:impd-closed içindeki madde 3'ü, sonra $\sigma = \Omega$ ve $\gamma = 1$ ile @lem:impd-step lemmasını kullanın.

*Satır 5.* @lem:impd-step içinde $\sigma = 0$ alın. O zaman $\theta = \psi(\Omega^{\gamma})$, $E_{\gamma}$'nın $\varepsilon_0$'ın üstündeki en küçük elemanıdır. $\varphi_{1 + \gamma}(0)$ ordinali bunlardan biridir, dolayısıyla $\theta \le \varphi_{1 + \gamma}(0)$ olur. $\gamma < \theta$ ise $\theta$, $\varphi_{1 + \gamma}$'nın bir değeridir ve ikisi eşittir. $\theta \le \gamma$ ise $\theta$, bütün $\delta < \theta$ için @eq:impd-step-class koşulunu sağlar, dolayısıyla $\theta \in E_{\Omega}$ ve $\theta \ge \Gamma_0 > \gamma$ olur, çelişki.

*Satır 6 ve 7.* Bunlar, $\sigma = 0$ ve $\sigma = \Omega^{\Omega}$ ile, $\gamma = \Omega$ için @lem:impd-step lemmasıdır.
:::

Demek ki $\psi(\Omega^2) = \varphi_3(0)$ ve $\psi(\Omega^{\omega}) = \varphi_{\omega}(0)$'dır. $\Omega^{\Omega}$'da Bölüm 11'in bütün işi yapılmıştır ve yukarıda hâlâ çok yer vardır: $\Omega^{\Omega^{\Omega}}$ ve bu türden bütün kuleler.

::: definition def:impd-bachmann-howard (Bachmann-Howard ordinali) {lean="none: planned in math3-lean, Mathlib has no such function"}
$\varepsilon_{\Omega + 1}$, $\Omega$'dan sonraki ilk epsilon sayısı olsun. $\psi(\varepsilon_{\Omega + 1})$ ordinaline **Bachmann-Howard ordinali** (Bachmann-Howard ordinal) denir.
:::

Sıradaki epsilon sayısı $\Omega + 1$, $\omega^{\Omega + 1}$, $\omega^{\omega^{\Omega + 1}}, \dots$ dizisinin limitidir, dolayısıyla [[bachmann-howard-ordinal|Bachmann-Howard ordinali]], $\psi$'nin bu yerlerdeki değerlerinin limitidir. Yürüyüş orada temelli durur. $\zeta < \Omega$ olan hiçbir $D_{\zeta}$'nın $\varepsilon_{\Omega + 1}$'den başlayarak elemanı yoktur, dolayısıyla $\psi$ oradan sonra sabittir. Başka kitaplar başka $\psi$ ya da $\vartheta$ fonksiyonları kullanır ve bu bölümün notlarının açıkladığı gibi aynı ordinale varır. [@rathjensieg2024, Kısım 5.3.1] derleme makalesinde fonksiyonumuz daha genel bir biçimdedir; [@freund2022, Kısım 3] ise bir $\vartheta$ fonksiyonuyla çalışır.

::: check chk:impd-collapsing

1. $\varphi_2(0)$, $C(\Omega)$'da mıdır? $C(\Omega + 1)$'de midir?
2. $\psi(\alpha) = \varepsilon_{\varphi_2(0) + 2}$ olan bir $\alpha$ verin.
3. $\psi(\Omega^2 \cdot 2)$ nedir? @lem:impd-step içinde hangi $\sigma$ ve $\gamma$'yı kullanırsınız?
:::
