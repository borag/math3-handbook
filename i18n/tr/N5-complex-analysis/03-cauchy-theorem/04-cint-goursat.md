---
title: Goursat teoremi
source: content/N5-complex-analysis/03-cauchy-theorem/04-cint-goursat.md
source_hash: "2222189d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir disk üzerindeki holomorf bir fonksiyonun ilkeli olmalıdır ve @cor:cint-primitive-star gereğince fonksiyonun üçgenlerin sınırları boyunca integrallerinin sıfır olduğunu göstermek yeterlidir. $f'$ sürekli olduğunda Green teoremi bunu hemen verir; bunu @sec:cint-disc kısmında göreceğiz. Goursat, yalnızca her noktada karmaşık türevin var olmasını kullanan bir ispat buldu.

## Üçgenler ve sınırları

$T$, köşeleri $z_0, z_1, z_2$ olan bir üçgen olsun ve $\partial T = [z_0, z_1, z_2, z_0]$ olsun. $m_0, m_1, m_2$, sırasıyla $[z_1, z_2]$, $[z_2, z_0]$ ve $[z_0, z_1]$ kenarlarının orta noktaları olsun. Orta noktalar arasındaki doğru parçaları $T$'yi dört üçgene böler:
$$ T^{(1)} = [z_0, m_2, m_1] , \quad T^{(2)} = [m_2, z_1, m_0] , \quad T^{(3)} = [m_1, m_0, z_2] , \quad T^{(4)} = [m_0, m_1, m_2] , $$
Burada köşelerin sıralanışı sınırın yönlendirmesini verir. Her iç doğru parçası dört sınırdan ikisinde, her yönde bir kez olmak üzere yer alır. @prop:cint-reparametrization gereğince iki integral birbirini götürür ve böylece $T$ üzerinde sürekli her $f$ fonksiyonu için şu eşitlik geçerlidir:
$$ \oint_{\partial T} f(z) \, dz = \sum_{j=1}^{4} \oint_{\partial T^{(j)}} f(z) \, dz $$ {#eq:cint-four-triangles}
Her küçük üçgen, $T$'ye $\frac12$ oranıyla benzerdir. Dolayısıyla çapı ve çevre uzunluğu, $T$'nin çapı $d$ ile çevre uzunluğu $\ell$'nin yarısıdır.

Üç köşe bir doğru üzerinde yer alıyorsa üçgen bir doğru parçasıdır ve sınırı bu doğru parçası boyunca gidip geri gelir. O zaman $\partial T$ boyunca bütün integraller @prop:cint-reparametrization önermesinin madde 3 ve 4'ü gereğince sıfırdır. Bu yüzden ispat yalnızca içi olan üçgenler için gereklidir.

## Teorem

Sıradaki sonuç **Goursat teoremi**dir (Goursat's theorem). İkinci maddesi, $f$'nin yalnızca sürekli olduğu bir noktaya izin verir.

::: theorem thm:cint-goursat (Goursat teoremi) {lean="none: Mathlib has the integral over the boundary of a rectangle, but not over the boundary of a triangle"}
$U$ açık bir küme olsun ve $T \subseteq U$ bir üçgen olsun.

1. $f$, $U$ üzerinde holomorf ise $\oint_{\partial T} f(z) \, dz = 0$ olur.
2. $f$, $U$ üzerinde sürekli ve bir $p \in U$ noktası için $U \setminus \{p\}$ üzerinde holomorf ise aynısı geçerlidir.
:::

::: proof
Madde 1. $\eta = \big| \oint_{\partial T} f \big|$ olsun. @eq:cint-four-triangles gereğince dört üçgenden biri, ona $T_1$ diyelim, $\big| \oint_{\partial T_1} f \big| \ge \eta / 4$ koşulunu sağlar. $T$ yerine $T_1$ ile aynı işlemi yineleyin ve böyle sürdürün. Böylece iç içe $T \supseteq T_1 \supseteq T_2 \supseteq \cdots$ üçgenleri elde edilir ve şunlar sağlanır:
$$ \Big| \oint_{\partial T_n} f(z) \, dz \Big| \ge \frac{\eta}{4^n} , \qquad \operatorname{diam} T_n = \frac{d}{2^n} , \qquad L(\partial T_n) = \frac{\ell}{2^n} . $$
$T_n$ kümeleri kapalı, boş olmayan ve iç içedir, çapları da $0$'a yakınsar. $\mathbb{C}$ tam olduğundan @thm:cmpl-cantor-intersection gereğince bu kümelerin tek bir ortak noktası $z_0$ vardır ve $z_0 \in T \subseteq U$ olur.

$f$ fonksiyonunun $z_0$ noktasında karmaşık türevi vardır. Dolayısıyla şunu yazabiliriz:
$$ f(z) = f(z_0) + f'(z_0)(z - z_0) + \varepsilon(z)(z - z_0) , $$
Burada $z \to z_0$ iken $\varepsilon(z) \to 0$ olur. $f(z_0) + f'(z_0)(z - z_0)$ doğrusal fonksiyonunun ilkeli vardır, bu ikinci dereceden bir polinomdur. Kapalı $\partial T_n$ eğrisi boyunca integrali @thm:cint-primitive-integral gereğince $0$'dır. $z_0 \in T_n$ olduğundan $z \in \partial T_n$ için $|z - z_0| \le \operatorname{diam} T_n$ olur. $\varepsilon_n = \sup_{z \in T_n} |\varepsilon(z)|$ olsun. Uzunluk kestirimi şunu verir:
$$ \frac{\eta}{4^n} \le \Big| \oint_{\partial T_n} \varepsilon(z)(z - z_0) \, dz \Big| \le \varepsilon_n \, \frac{d}{2^n} \, \frac{\ell}{2^n} . $$
Böylece her $n$ için $\eta \le d \, \ell \, \varepsilon_n$ olur. $T_n$ üçgenleri $z_0$'a büzüştüğünden $\varepsilon_n \to 0$ olur ve $\eta = 0$ bulunur.

Madde 2. $p \notin T$ ise madde 1, $f$ fonksiyonuna $U \setminus \{p\}$ açık kümesi üzerinde uygulanır. $p$ bir köşe olsun, örneğin $p = z_0$. $0 < s < 1$ için $q = z_0 + s(z_1 - z_0)$ ve $r = z_0 + s(z_2 - z_0)$ olsun. $T$ üçgeni, $[z_0, q, r]$, $[q, z_1, z_2]$ ve $[q, z_2, r]$ üçgenlerinin birleşimidir ve iç kenarlar daha önceki gibi birbirini götürür. Son iki üçgen $p$ noktasını içermez, dolayısıyla integralleri $0$'dır. İlkinin çevre uzunluğu $s \ell$'dir. $M$, $|f|$'nin $T$ üzerindeki maksimumu olsun. O zaman her $s > 0$ için şu eşitsizlik geçerlidir:
$$ \Big| \oint_{\partial T} f(z) \, dz \Big| = \Big| \oint_{[z_0, q, r, z_0]} f(z) \, dz \Big| \le M s \ell , $$
bu yüzden integral $0$'dır. $p$, $T$ içinde ama köşe değilse $p$'den üç köşeye giden doğru parçaları $T$'yi $p$ köşesine sahip üç üçgene böler. Bunlardan bazıları doğru parçası olabilir. Sınırlarının toplamı $\partial T$'dir ve her birinin integrali $0$'dır.
:::

@fig:cint-goursat iç içe üçgenleri gösteriyor. Kestirime yalnızca tek bir $z_0$ noktasındaki $f'(z_0)$ girer, ama $z_0$ önceden bilinmez.

::: figure fig:cint-goursat {fig=n5-cint-goursat width=0.55}
@thm:cint-goursat ispatındaki bölmenin dört adımı; köşeleri $0$, $4$ ve $1 + 3i$ olan üçgen için. Her adımda üçgen, kenarlarının orta noktaları arasındaki doğru parçalarıyla dörde bölünür ve dörtten biri tutulur. Tutulan $T_1, \dots, T_4$ üçgenleri giderek daha koyu gölgelenir. $T_4$'ün çevre uzunluğu, $T$'nin çevre uzunluğu olan $4 + \sqrt{10} + \sqrt{18} \approx 11.405$ sayısının $\frac{1}{16}$'idir.
:::

## Dikdörtgenler ve başka şekiller

Aynı ispat dikdörtgenler için de işler. Kenarları eksenlere paralel bir dikdörtgen, merkezinden geçen doğrularla dört dikdörtgene bölünür ve sınır integralleri @eq:cint-four-triangles eşitliğindeki gibi toplanır. Ayrıntılar @exr:cint-goursat-rectangle alıştırmasında istenir. Goursat'nın makalesindeki ve Mathlib'deki biçim budur.

Teorem, karmaşık türevi olmayan fonksiyonlar için geçerli değildir. $f(z) = \bar z$ ve köşeleri $0$, $1$ ve $i$ olan $T$ üçgeni için üç kenar boyunca yapılan bir hesap $\oint_{\partial T} \bar z \, dz = i$ verir; bu, $T$'nin alanının $2i$ katıdır. @exr:cint-conjugate-area, $2i$ çarpanını Green teoremi ile açıklar.

::: check chk:cint-goursat
1. Madde 1'in ispatında, $z \in \partial T_n$ için neden $|z - z_0| \le \operatorname{diam} T_n$ olur?
2. Köşeleri $0$, $1$ ve $i$ olan üçgen için $\oint_{\partial T} z^2 \, dz$ integralini bir kez Goursat teoremi ile, bir kez de bir ilkel ile hesaplayın.
3. Madde 1'in ispatı, yalnızca $\partial T \subseteq U$ değil, $T \subseteq U$ olduğunu nerede kullanır?
:::
