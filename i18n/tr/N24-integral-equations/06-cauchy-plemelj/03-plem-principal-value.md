---
title: Esas değerler
source: content/N24-integral-equations/06-cauchy-plemelj/03-plem-principal-value.md
source_hash: "0ad22b61"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\varphi$, $\Gamma$ üzerinde bir fonksiyon ve $t \in \Gamma$ olsun. $\frac{\varphi(\tau)}{\tau - t}$ fonksiyonu genel olarak $\tau = t$'nin yakınında integrallenebilir değildir. Doğru parçası üzerindeki gibi, $t$'nin çevresinde küçük bir parçayı dışarıda bırakır ve onu küçültürüz. Parça, $t$'ye uzaklığı en çok $\varepsilon$ olan noktalardan oluşur (@fig:plem-principal).

::: definition def:plem-singular-operator (Esas değer ve tekil Cauchy operatörü) {lean="none: Mathlib has no principal value integrals over curves"}
$\psi$, $\Gamma \setminus \{t\}$ üzerinde, her $\varepsilon > 0$ için $|\tau - t| > \varepsilon$ üzerinde integrallenebilir olan bir fonksiyon olsun. Limit varsa esas değeri şudur:
$$ \operatorname{PV} \int_\Gamma \psi(\tau) \, d\tau = \lim_{\varepsilon \to 0} \int_{|\tau - t| > \varepsilon} \psi(\tau) \, d\tau , $$ {#eq:plem-principal}
$\varphi \in C^\alpha(\Gamma)$ için $S$ **tekil Cauchy operatörü** (singular Cauchy operator) şudur:
$$ (S\varphi)(t) = \frac{1}{\pi i} \operatorname{PV} \int_\Gamma \frac{\varphi(\tau)}{\tau - t} \, d\tau , \qquad t \in \Gamma . $$ {#eq:plem-singular}
:::

İntegrandın iki noktada, örneğin $t$'de ve $\tau_1$'de, tekilliği varsa her birinin çevresinde küçük bir parçayı dışarıda bırakırız.

::: figure fig:plem-principal {fig=n24-plem-principal width=0.72}
Esas değer için $\Gamma$'nın, $t$ çevresindeki bir çemberin içinde kalan parçasını dışarıda bırakırız. Boşluğun sol ucu ile sağ ucunun $t$'ye uzaklığı aynıdır: $\varepsilon$.
:::

$\frac{1}{\pi i}$ çarpanı formülleri basitleştirir: $S1 = 1$ ve $S^2 = I$ bulacağız. Bunların birincisi eğri üzerine bir ifadedir. $\frac{d\tau}{\tau - z}$'nin $\Gamma$ üzerindeki integrali içerideki $z$ için $2\pi i$, dışarıdaki $z$ için 0'dır. Eğri üzerindeki $z = t$ için esas değer ortalamadır: $\pi i$. Sonraki önerme, N5'in ispatlamadığı bir olguyu da içerir: $\Gamma$'nın içerideki bir noktaya göre [[index-of-curve|indis]]i 1'dir.

::: proposition prop:plem-principal-value (Esas değerin varlığı) {lean="none: Mathlib has no principal value integrals and no Jordan curve theorem"}
1. Eğrinin indisi $z \in D$ için $n(\Gamma, z) = 1$, dış bölgedeki $z$ için $n(\Gamma, z) = 0$'dır.
2. $S1 = 1$'dir. Daha genel olarak, $a, b \to 0$, $\frac ab \to \kappa > 0$ olan pozitif sayılar olsun. $t = \gamma(s)$ olmak üzere, $|\tau - t| \le \varepsilon$ olan noktalar yerine $s - a$ ile $s + b$ arasındaki parametreleri dışarıda bırakırsak
$$ \int \frac{d\tau}{\tau - t} \to \pi i + \log \kappa . $$ {#eq:plem-unequal}
3. $0 < \alpha \le 1$ ile $\varphi \in C^\alpha(\Gamma)$ olsun. O zaman her $t \in \Gamma$ için $(S\varphi)(t)$ vardır ve
$$ (S\varphi)(t) = \varphi(t) + \frac{1}{\pi i} \int_\Gamma \frac{\varphi(\tau) - \varphi(t)}{\tau - t} \, d\tau , $$ {#eq:plem-subtracted}
burada integral mutlak yakınsar. 2. maddenin boşluğuyla $\frac{\varphi(\tau)}{\tau - t}$'nin integralinin limiti $\pi i \, (S\varphi)(t) + \varphi(t) \log \kappa$'dır.
4. $\int_{|\tau - t| > \varepsilon} \frac{d\tau}{\tau - t}$ integralleri, bütün $\varepsilon > 0$ ve $t \in \Gamma$ için ortak bir sayıyla sınırlıdır.
:::

::: proof
*Madde 1.* $b_\rho(u) = \frac{\gamma'(s + u)}{\gamma(s + u) - z_\rho(s)} - \frac{1}{u - i\rho}$ koyun. @lem:plem-comparison gereğince $|b_\rho(u)| \le M$'dir. $0 < |\rho| \le \rho_0$ için eğrinin $z_\rho(s)$'ye göre indisi şudur:
$$ \begin{aligned} & n(\Gamma, z_\rho(s)) = \frac{1}{2\pi i} \int_{-\pi}^\pi \frac{du}{u - i\rho} + \frac{1}{2\pi i} \int_{-\pi}^\pi b_\rho(u) \, du , \\ & \int_{-\pi}^\pi \frac{du}{u - i\rho} = \int_{-\pi}^\pi \frac{u + i\rho}{u^2 + \rho^2} \, du = 2i \arctan \frac{\pi}{\rho} . \end{aligned} $$ {#eq:plem-index-line}
Birinci terim $\rho \to 0+$ için $\frac12$'ye, $\rho \to 0-$ için $-\frac12$'ye yakınsar. $u \ne 0$ için $b_\rho(u) \to b_0(u)$'dur, dolayısıyla @thm:mct-dominated gereğince ikinci terim iki durumda da aynı $\beta = \frac{1}{2\pi i} \int_{-\pi}^\pi b_0(u) \, du$ sayısına yakınsar. @thm:cint-index-integer gereğince eğrinin indisi $D$ üzerinde sabittir ve dış bölgede 0'dır. $\rho < 0$ için noktalar dış bölgededir, dolayısıyla $-\frac12 + \beta = 0$'dır. Buradan $\beta = \frac12$ çıkar ve $\rho > 0$ için $D$ üzerinde $\frac12 + \beta = 1$ indisini elde ederiz.

*Madde 2.* $s - a$ ile $s + b$ arasındaki parametreler olmadan integral şudur:
$$ \int_{-\pi}^{-a} \frac{du}{u} + \int_b^\pi \frac{du}{u} + \int_{-\pi}^{-a} b_0(u) \, du + \int_b^\pi b_0(u) \, du = \log \frac ab + \pi i + O(a + b) , $$ {#eq:plem-gap}
çünkü $\int_{-\pi}^\pi b_0 \, du = 2\pi i \beta = \pi i$'dir. Bu, @eq:plem-unequal ifadesini ispatlar. Geriye, $|\tau - t| \le \varepsilon$ boşluğunun $\frac ab \to 1$ olan parametrelere ait olduğunu göstermek kalır. $\rho = 0$ ile @eq:plem-taylor gereğince $|\gamma(s + u) - \gamma(s)| = |\gamma'(s)| \, |u| \, (1 + O(u))$'dur. $|\gamma(s + u) - \gamma(s)|^2$'nin $u$'ya göre türevi $2u |\gamma'(s)|^2 + O(u^2)$'dir, dolayısıyla, bütün $s$'ler için ortak bir $u_1$ ile, $0 < |u| \le u_1$ için işareti $u$'nun işaretidir. $|u| \ge u_1$ için uzaklık en az $cu_1$'dir. Demek ki $\varepsilon < cu_1$ için boşluk, $|\gamma'(s)| \, a \, (1 + O(a)) = \varepsilon = |\gamma'(s)| \, b \, (1 + O(b))$ olan, $s - a$'dan $s + b$'ye bir aralıktır. Buradan $\log \frac ab = O(\varepsilon)$ çıkar ve limit $\pi i$'dir.

*Madde 4.* 2. maddedeki bütün sınırlar bütün $s$'ler için aynı sabitlerle geçerlidir. Demek ki integral, $t$'ye bağlı olmayan bir $\varepsilon_1$ sayısıyla, $\varepsilon < \varepsilon_1$ için sınırlıdır. $\varepsilon \ge \varepsilon_1$ için modülü en çok, $\Gamma$'nın uzunluğunun $\varepsilon_1$'e bölümüdür.

*Madde 3.* Her boşluk için
$$ \int \frac{\varphi(\tau)}{\tau - t} \, d\tau = \varphi(t) \int \frac{d\tau}{\tau - t} + \int \frac{\varphi(\tau) - \varphi(t)}{\tau - t} \, d\tau . $$ {#eq:plem-split-value}
Son integrandın modülü en çok $\lVert \varphi \rVert_\alpha |\tau - t|^{\alpha - 1}$'dir, dolayısıyla son integral $\Gamma$'nın tamamı üzerinde mutlak yakınsar. Birinci integral için madde 2'yi kullanın.
:::

@eq:plem-subtracted formülü $S$ ile nasıl çalışılacağını gösterir: $\varphi(t)$ değerini yoğunluktan dışarı alın. Geriye olağan bir integral kalır.

::: example ex:plem-unequal-ellipse (Eşit olan ve olmayan boşluklar)
$\Gamma$, $\gamma(s) = 2 \cos s + i \sin s$ elipsi ve $s = 1$ olsun. Bir program $\int \frac{d\tau}{\tau - t}$'yi, $s - a$'dan $s + b$'ye kadar olan parametreler olmadan hesaplar.

| $a$ | $b = a$ | $b = 2a$ |
| --- | --- | --- |
| 0.1 | $-0.04366 + 3.07751 i$ | $-0.75445 + 3.04740 i$ |
| 0.01 | $-0.00437 + 3.13519 i$ | $-0.69965 + 3.13201 i$ |
| 0.001 | $-0.00044 + 3.14095 i$ | $-0.69380 + 3.14063 i$ |

Limitler $\pi i$ ve $\pi i - \log 2$'dir; burada $\log 2 = 0.69315$'tir.
:::

::: example ex:plem-pole (Eğri üzerinde olmayan bir kutbu olan yoğunluk)
$a \notin \Gamma$ ve $\varphi(\tau) = \frac{1}{\tau - a}$ olsun. $\tau \ne t$ için
$$ \frac{1}{(\tau - a)(\tau - t)} = \frac{1}{t - a} \left( \frac{1}{\tau - t} - \frac{1}{\tau - a} \right) . $$
Esas değeri alın ve $\pi i$'ye bölün. Birinci terim $\frac{1}{t - a} \, S1 = \frac{1}{t - a}$, ikincisi, eksi işaretiyle birlikte, $-\frac{2 n(\Gamma, a)}{t - a}$ verir. Demek ki
$$ S\varphi = -\varphi \quad \text{eğer } a \in D , \qquad S\varphi = \varphi \quad \text{eğer } a \text{ dış bölgedeyse} . $$ {#eq:plem-pole}
Demek ki $S$ böyle bir fonksiyonu 1 ile ya da $-1$ ile çarpar. Bu özelliğin hangi fonksiyonlarda olduğunu @sec:plem-involution gösterir.
:::

::: pitfall pit:plem-corner (Noktadaki açı)
$S1 = 1$ eşitliğinde teğet önemlidir. $\Gamma$'nın $t$'de, iç açısı $\vartheta$ olan bir köşesi varsa, $t$ çevresinde $D$'nin içindeki küçük yayın açısı $\pi$ değil $\vartheta$'dır ve $\int \frac{d\tau}{\tau - t}$'nin esas değeri $i\vartheta$'dır. O zaman @eq:plem-subtracted $t$'de değiştirilmelidir. Bu bölümde köşe yoktur.
:::

::: check chk:plem-principal-value
1. $\Gamma$ birim çember ve $\varphi(\tau) = \tau$ olsun. $S\varphi$'yi @eq:plem-subtracted eşitliğinden hesaplayın.
2. $\Gamma$'yı negatif yönde dolaşırsak $\operatorname{PV} \int_\Gamma \frac{d\tau}{\tau - t}$ nedir?
3. @eq:plem-unequal içinde $\kappa = 1$ olsun, ama $a - b$, $a^2$ büyüklüğünde olsun. Limit değişir mi?
:::
