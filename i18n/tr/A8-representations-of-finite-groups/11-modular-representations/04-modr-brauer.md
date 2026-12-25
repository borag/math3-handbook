---
title: "Brauer karakterleri"
source: content/A8-representations-of-finite-groups/11-modular-representations/04-modr-brauer.md
source_hash: "62d322ae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $k[G]$-modülünün izi, karakteristik $p$'de zayıf bir değişmezdir. Örneğin $1$'in $k^p$ üzerindeki izi $0$'dır. Brauer özdeğerleri $\mathbb{C}$'ye yükseltti ve orada topladı.

## Birim köklerini yükseltme

$p \nmid m$ olmak üzere $|G| = n = p^am$ ve $\zeta = e^{2\pi i/n}$ olsun. $P$, $\mathbb{Q}$ üzerinde $P(\zeta) = 0$ olan en küçük dereceli monik polinom olsun. @prop:bpq-rational gereğince katsayıları tam sayıdır. $f$, $P$'nin $p$ modülünde monik indirgenemez bir çarpanı ve $F = \mathbb{F}_p[x]/(f)$ olsun. Bu seçimi bölümün geri kalanı için sabitliyoruz.

$\mathbb{Z}[\zeta]$'nın her elemanı bir $h \in \mathbb{Z}[x]$ için $h(\zeta)$'dır. $\theta(h(\zeta)) = \bar h(\bar x)$ koyun; burada $\bar h$, $p$ modülünde $h$'dir ve $\bar x$, $x$'in $F$'deki sınıfıdır. Bu iyi tanımlıdır. $h(\zeta) = 0$ ise $P$, $h$'yi böler ve $P$ monik olduğundan bölme sonucu $\mathbb{Z}[x]$'tedir. Demek ki $f$, $\bar h$'yi böler. Böylece $\theta: \mathbb{Z}[\zeta] \to F$ örten bir halka homomorfizmasıdır. $\mathfrak{p}$ bunun çekirdeği, $R$ de $a, b \in \mathbb{Z}[\zeta]$ ve $b \notin \mathfrak{p}$ olan $a/b$'lerin kümesi olsun. O zaman $\theta(a/b) = \theta(a)/\theta(b)$, $\theta$'yı $R$'ye genişletir.

$\mu_m$, karmaşık $m$. birim köklerinin grubu olsun. O zaman $\theta$, $\mu_m$ üzerinde birebirdir. Gerçekten $\prod_{j=1}^{m-1}(1 - \zeta_m^j) = m$'dir; bu, $\zeta_m = \zeta^{p^a}$ olmak üzere, $(x^m - 1)/(x - 1)$'in $1$'deki değeridir. $\theta(m) \ne 0$ olduğundan hiçbir $1 - \zeta_m^j$ çarpanı $\mathfrak{p}$'de değildir, dolayısıyla $0 < j < m$ için $\theta(\zeta_m^i) \ne \theta(\zeta_m^{i+j})$ olur. Demek ki $F$'de $x^m - 1$'in birbirinden farklı $m$ kökü vardır; bunlar $\theta(\mu_m)$ görüntüleridir. $\iota$, $\theta: \mu_m \to \theta(\mu_m)$'nin tersi olsun.

Burada $p$'nin $|G|$'yi bölmesi gerekmez. $|G| = 7$ için, $2$'nin $7$ modülündeki mertebesi $3$ olduğundan @prop:irrt-cyclotomic-mod-q önermesiyle uyumlu olarak, $2$ modülünde $\Phi_7 \equiv (x^3 + x + 1)(x^3 + x^2 + 1)$'dir. $f = x^3 + x + 1$ ile $F = \mathbb{F}_8$ elde ederiz ve $\iota$, $\bar x^j$'yi $\zeta^j$'ye gönderir (@fig:modr-lift).

::: figure fig:modr-lift {fig=a8-modr-lift width=0.9}
$x^7 - 1$'in $\mathbb{F}_8 = \mathbb{F}_2[x]/(x^3 + x + 1)$ içindeki, bit vektörleri olarak yazılmış yedi kökü ile çember üzerindeki yedinci birim köklerinin $\bar x^j \mapsto \zeta^j$ ile eşlenmesi.
:::

## Brauer karakteri

$k$, $F$'yi içeren bir cisim olsun. $V$ bir $k[G]$-modülü ve $g$ $p$-düzenli olsun. $g$'nin mertebesi $m$'yi böler, dolayısıyla $\rho(g)$, $x^m - 1$'in bir köküdür. Bu polinomun $F$'de birbirinden farklı $m$ kökü vardır. Demek ki $\rho(g)$ köşegenleştirilebilir ve $\lambda_1, \dots, \lambda_d$ özdeğerleri $\theta(\mu_m)$'dedir.

::: definition def:modr-brauer-character (Brauer karakteri)
$V$'nin **Brauer karakteri** (Brauer character), $G$'nin $p$-düzenli elemanları üzerindeki $\varphi_V(g) = \iota(\lambda_1) + \dots + \iota(\lambda_d)$ fonksiyonudur.
:::

::: lean def:modr-brauer-character
:::

Bu, $\varphi_V(1) = \dim V$ olan bir sınıf fonksiyonudur. Bir $U$ alt modülü, $\rho(g)$'nin blok üçgensel olduğu bir taban verir, dolayısıyla $\varphi_V = \varphi_U + \varphi_{V/U}$ olur. Demek ki $\varphi_V$, bileşim çarpanlarının Brauer karakterlerinin toplamıdır. $F$'nin $\mathbb{F}_p$ gibi bir alt cismi üzerindeki bir modülün skalerleri önce $F$'ye genişletilir.

$G = C_7 = \langle g \rangle$ ve $p = 2$ için, $g$'nin $\bar x$ olarak etki ettiği $F$ modülü $\varphi(g^j) = \zeta^j$ verir. $\mathbb{F}_2$ üzerinde aynı $F$ uzayı, boyutu $3$ olan bir basit $\mathbb{F}_2[G]$-modülüdür. $F$ üzerinde $g$'nin özdeğerleri $\bar x$, $\bar x^2$ ve $\bar x^4$'tür, dolayısıyla $\varphi(g) = \zeta + \zeta^2 + \zeta^4 = (-1 + i\sqrt 7)/2$ olur. Modül $\mathbb{F}_2$ üzerinde tanımlıdır, ama Brauer karakteri gerçek değildir.

## Mod p indirgeme

Bir $\rho: G \to \mathrm{GL}_d(\mathbb{C})$ temsili, elemanları $R$'de olan matrislerle verilebilir. Bu, ispatlamadığımız iki olguya dayanır [@serre1977, Kesim II ve III]. Birincisi, $\rho$, $\mathbb{Q}(\zeta)$ üzerindeki bir temsile denktir. İkincisi, bu $\mathbb{Q}(\zeta)$-uzayının, $R$ üzerinde gerdiği küme $G$ altında korunan bir tabanı vardır.

::: definition def:modr-reduction (Mod p indirgeme)
$\rho$'nun matrisleri $\mathrm{GL}_d(R)$'de olsun. O zaman $\bar\rho = \theta \circ \rho: G \to \mathrm{GL}_d(F)$'ye, $\rho$ için, bir **temsilin mod p indirgemesi** (reduction modulo p of a representation) denir. Modülü $F^d$'dir ya da $k \supseteq F$ için $k^d$'dir.
:::

::: lean def:modr-reduction
:::

::: proposition prop:modr-reduction-character (Bir indirgemenin Brauer karakteri) {lean="none: Mathlib has no theory of Brauer characters and modular representations of finite groups, and the proof is left to a later pass"}
Her $p$-düzenli $g$ için $\varphi_{\bar\rho}(g) = \chi_\rho(g)$'dir.
:::

::: proof
$\rho(g)$'nin karakteristik polinomu, $\varepsilon_i \in \mu_m$ olmak üzere $c(x) = \prod_i(x - \varepsilon_i)$'dir ve katsayıları $R$'dedir. Bunlara $\theta$'yı uygulayın. $\theta$ bir halka homomorfizması olduğundan sonuç, $\bar\rho(g)$'nin karakteristik polinomudur ve $\prod_i(x - \theta(\varepsilon_i))$'dir. Demek ki $\bar\rho(g)$'nin özdeğerleri $\theta(\varepsilon_i)$'lerdir ve $\varphi_{\bar\rho}(g) = \sum_i\varepsilon_i = \chi_\rho(g)$ olur.
:::

Bir temsilin birçok $R$-formu vardır ve bunların indirgemelerinin izomorf olması gerekmez. $C_2$ ve $p = 2$ için aşikâr modül ile işaret modülünün toplamı ve $\mathbb{Z}^2$'nin permütasyon modülü, $1 + \operatorname{sgn}$'nin iki $R$-formudur. İndirgemeleri $k \oplus k$ ve $J_2$'dir. Bileşim çarpanları aynıdır.

::: theorem thm:modr-brauer-nesbitt (Brauer ve Nesbitt) {lean="none: Mathlib has no theory of Brauer characters and modular representations of finite groups, and the proof is left to a later pass"}
$k \supseteq F$ cebirsel kapalı olsun. Basit $k[G]$-modüllerinin Brauer karakterleri $\mathbb{C}$ üzerinde doğrusal bağımsızdır. Demek ki iki $k[G]$-modülünün bileşim çarpanları ancak ve ancak Brauer karakterleri aynıysa aynıdır.
:::

Bunu ispatsız kullanıyoruz. @exr:modr-brauer-nesbitt bir ispata götürür. @prop:modr-reduction-character ile birlikte, $\bar\rho$'nun bileşim çarpanları yalnızca $\chi_\rho$'ya bağlıdır.

Bir indirgenemez karakterin gerçeklenmesi, $\mathbb{R}$ üzerinde kuaterniyonları gerektirebilir (Schur indeksini bu kitabın Bölüm 10'u açıklar). Sonlu bir cisim üzerinde bu olamaz. Basit bir $\mathbb{F}_q[G]$-modülünün endomorfizma halkası sonlu bir bölme halkasıdır, dolayısıyla @thm:csa-little-wedderburn gereğince bir cisimdir. Demek ki @thm:artw-artin-wedderburn teoreminde $\mathbb{F}_q[G]/J$'nin her çarpanı, sonlu bir cisim üzerindeki bir matris halkasıdır.

::: check chk:modr-brauer
1. $C_7$'nin her elemanı $V = \mathbb{F}_2^2$ üzerinde birim dönüşüm olarak etki etsin. $\varphi_V(1)$'i ve $1$'in $V$ üzerindeki izini bulun.
2. $p = 3$ ve $|G| = 8$ için hangi $F$ cismi ortaya çıkar?
3. $p \nmid |G|$ ise bir Brauer karakteri $G$'nin hangi elemanları üzerinde tanımlıdır ve orada @prop:modr-reduction-character ne verir?
:::
