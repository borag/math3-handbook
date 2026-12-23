---
title: "Abel teoremi"
source: content/G6-riemann-surfaces/07-abel-jacobi/05-ajac-abel.md
source_hash: "21ea0880"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Derecesi $0$ olan bir bölen, ancak ve ancak Jacobi varyetesindeki görüntüsü $0$ ise esastır. Bir yönün ispatı, $f - t$'nin bölenini $t$ ile hareket ettirir. Öteki yön fonksiyonu yollardan kurar.

## Bir lif üzerinden toplam

$f$, $X$ üzerinde, derecesi $d$ olan sabit olmayan bir meromorf fonksiyon, yani derecesi $d$ olan bir $f \colon X \to \mathbb{P}^1$ holomorf dönüşümü olsun (@prop:rsurf-meromorphic-maps, @thm:brc-degree). $t \in \mathbb{P}^1$ için $f^*[t]$, $t$'nin üzerindeki noktaların, her biri kendi katlılığıyla alınan böleni olsun. Bu bölen efektiftir, derecesi $d$'dir ve $\operatorname{div} f = f^*[0] - f^*[\infty]$'dur. @fig:ajac-trace, $d$ noktanın $t$ ile nasıl hareket ettiğini gösterir.

::: figure fig:ajac-trace {fig=g6-ajac-trace width=0.95}
Bir kare simit üzerinde, derecesi $3$ olan $f = \wp'$ fonksiyonu için $f^*[t]$ bölenleri. (a) $t$ değerleri düzlemde bir yol üzerinde, noktadan oka doğru ilerler. (b) $f^*[t]$'nin üç noktası simit üzerinde, her biri tek bir eğri boyunca, hareket eder. Kesikli eğri kareden sağda çıkar ve solda geri gelir. Simidin grubundaki toplamları her an $0$'dır.
:::

::: proposition prop:ajac-trace (Bir lif üzerinden toplam sabittir) {lean="none: the proof uses the Abel-Jacobi map and the degree of a holomorphic map, which Mathlib does not have"}
$X$ üzerindeki, sabit olmayan bir $f$ meromorf fonksiyonu için $A(f^*[t]) \in \operatorname{Jac} X$ noktası bütün $t \in \mathbb{P}^1$ için aynıdır.
:::

::: proof
$\Phi(t) = A(f^*[t])$ olsun.

*Süreklilik.* $t_0 \in \mathbb{P}^1$ olsun ve $p_1, \dots, p_r$, $t_0$'ın üzerindeki, katlılıkları $m_1, \dots, m_r$ olan noktalar olsun. @thm:rsurf-local-normal-form gereğince, $p_i$'lerin çevresinde, üzerlerinde $f$'nin $p_i$ ve $t_0$ çevresindeki haritalarda $w \mapsto w^{m_i}$ olduğu ayrık küçük $U_i$ diskleri vardır. $t_0$ yakınındaki $t \neq t_0$ için $U_i$ diski, $t$'nin üzerinde, her birinin katlılığı $1$ olan tam olarak $m_i$ nokta içerir. Bunlar $\sum_i m_i = d$ noktadır, dolayısıyla başkası yoktur. $t \to t_0$ iken $U_i$'deki $m_i$ nokta $p_i$'ye yaklaşır. $A$ sürekli olduğundan $\Phi(t) \to \sum_i m_i A(p_i) = \Phi(t_0)$'dır.

*Holomorfluk.* $t_0$ bir dal noktası değilse bütün $m_i$'ler $1$'dir ve $t_0$ yakınında, $t$'nin üzerindeki noktalar, $f$'nin $g_i$ holomorf tersleriyle, $g_1(t), \dots, g_d(t)$'dir. Demek ki $\Phi = \sum_i A \circ g_i$, $t_0$ yakınında holomorftur. Sonlu sayıda dal noktası vardır. Bir $t_0$ dal noktası yakınında, sürekli $\Phi$ dönüşümünün değerleri $\operatorname{Jac} X$'in, bir harita olan küçük bir yuvarındadır. Bu haritada $\Phi$, $t \neq t_0$ için holomorf olan $g$ sürekli fonksiyonun bir vektörüdür. @thm:laur-riemann-removable gereğince bunlar $t_0$'da da holomorftur.

*Yükseltme.* $\mathbb{P}^1$ basit bağlantılıdır ve $\mathbb{C}^g \to \operatorname{Jac} X$ bir örtü dönüşümüdür. @cor:covr-simply-connected-lift gereğince $\Phi$ dönüşümü sürekli bir $\tilde\Phi \colon \mathbb{P}^1 \to \mathbb{C}^g$ dönüşümüne yükselir; örtü dönüşümü yerel olarak biholomorf olduğundan bu dönüşüm holomorftur. @thm:rsurf-compact-constant gereğince $g$ bileşeni sabittir.
:::

Demek ki $A(\operatorname{div} f) = A(f^*[0]) - A(f^*[\infty]) = 0$'dır. İntegrallerin diliyle: $\gamma_1, \dots, \gamma_d$, $f$'nin kutuplarından sıfırlarına giden yollarsa, her $\omega \in \Omega(X)$ için $\sum_k \int_{\gamma_k} \omega$, $\omega$'nın bir periyodudur.

## Neredeyse holomorf olan fonksiyonlar

Öteki yön için önce sıfırları ve kutupları doğru olan pürüzsüz bir fonksiyon kurar, sonra onu düzeltiriz. Bu, Forster'ın yoludur [@forster1981].

::: lemma lem:ajac-weak-solution (Bir yol için pürüzsüz bir fonksiyon) {lean="none: the proof builds a smooth function with given logarithmic jumps along a path from cutoff functions in charts, and Mathlib has no such construction"}
$\gamma$, $X$ üzerinde $q$'dan $p$'ye bir yol olsun. Şu özellikleri olan pürüzsüz bir $\psi \colon X \setminus \{p, q\} \to \mathbb{C} \setminus \{0\}$ fonksiyonu vardır.

1. $p \neq q$ ise ve $z$, $p$'de ya da $q$'da, oradaki değeri $0$ olan bir haritaysa, $p$ yakınında $\psi = z u$ ve $q$ yakınında $\psi = z^{-1} u$'dur; burada $u$ pürüzsüzdür ve $0$ değildir. $p = q$ ise $\psi$, $X$ üzerinde sıfırı olmayan pürüzsüz bir fonksiyona genişler.
2. $\bar\partial \psi / \psi$ formu $X$ üzerinde $(0, 1)$ tipinde pürüzsüz bir forma genişler ve her $\omega \in \Omega(X)$ için
$$ \int_X \frac{\bar\partial \psi}{\psi} \wedge \omega = 2 \pi i \int_\gamma \omega . $$ {#eq:ajac-weak-integral}
:::

::: proof
*Bir diskteki yol.* $\gamma$'nın, haritanın $|z| < 1$ üzerine gönderdiği bir $U$ harita diskinde bulunduğunu varsayın. $z$'nin değerleri için de $p$ ve $q$ yazın ve $|p|, |q| < r$ olan bir $r < 1$ seçin. $|z| > r$ için $\ell(z) = \operatorname{Log}(1 - p/z) - \operatorname{Log}(1 - q/z)$ fonksiyonu holomorftur ve $e^{\ell(z)} = (z - p)/(z - q)$'dur. $\chi$, $r < r' < r'' < 1$ olmak üzere, $|z| \leq r'$ için $\chi = 1$ ve $|z| \geq r''$ için $\chi = 0$ olan, $U$ üzerinde pürüzsüz bir fonksiyon olsun. Şöyle tanımlayın:
$$ \psi = \frac{z - p}{z - q} \ \text{ eğer } |z| \leq r' , \qquad \psi = e^{\chi \ell} \ \text{ eğer } r < |z| < 1 , \qquad \psi = 1 \ \text{ şunun dışında: } U . $$ {#eq:ajac-weak-psi}
Parçalar örtüştükleri yerde uyuşur. Özellik 1, $\psi$'nin meromorf olduğu birinci parçadan açıktır. Demek ki orada $\bar\partial \psi = 0$'dır ve $\bar\partial\psi/\psi$, $p$ ve $q$'da $0$ ile genişletildikten sonra pürüzsüzdür.

$F$ holomorf olmak üzere $U$ üzerinde $\omega = dF$ olsun. İki çarpanın da tipi $(1, 0)$ olduğundan $\partial\psi/\psi \wedge \omega$ formu $0$'dır. $d\psi/\psi$ kapalı olduğundan, $U \setminus \{p, q\}$ üzerinde $\frac{\bar\partial \psi}{\psi} \wedge \omega = \frac{d\psi}{\psi} \wedge dF = - d\big( F \, \frac{d\psi}{\psi} \big)$'dir. $p$ ve $q$ çevresindeki iki küçük disk çıkarılmış $U$ üzerinde integral alın. Form $U$'nun sınırının yakınında $0$'dır ve $p$ ile $q$ çevresindeki çemberler, sınırın kısımları olarak, saat yönünde yönlüdür. $p \neq q$ ise sonuç, $F \, d\psi/\psi$'nin, saat yönünün tersine yönlü iki küçük çember üzerindeki integrallerinin limitidir. Orada $d\psi/\psi = \frac{dz}{z - p} - \frac{dz}{z - q}$ olduğundan limit $2 \pi i (F(p) - F(q)) = 2 \pi i \int_\gamma \omega$'dır. $p = q$ ise $\psi = 1$'dir ve iki taraf da $0$'dır.

*Genel bir yol.* $\gamma$'yı, her biri bir harita diskinde olan $\gamma_1, \dots, \gamma_m$ yollarına bölün ve $\psi$, bunların $\psi_1, \dots, \psi_m$ fonksiyonlarının çarpımı olsun. Ardışık iki parça arasındaki noktalar, $0$ olmayan pürüzsüz $u, u'$ ile, bir $z u$ çarpanı ve bir $z^{-1} u'$ çarpanı verir. Orada $\psi$, $0$ olmayan pürüzsüz bir fonksiyona genişler. $\gamma$ kapalıysa aynısı $p = q$'da da geçerlidir. $\bar\partial\psi_k/\psi_k$ formları ve integraller toplanır, dolayısıyla özellik 2 geçerlidir.
:::

## Teorem

::: theorem thm:ajac-abel (Abel teoremi) {lean="none: the proof needs the Abel-Jacobi map and the Hodge decomposition, which Mathlib does not have"}
$D$, kompakt bir $X$ Riemann yüzeyi üzerinde derecesi $0$ olan bir bölen olsun. $X$ üzerinde $\operatorname{div} f = D$ olan bir $f$ meromorf fonksiyonu ancak ve ancak $\operatorname{Jac} X$'te $A(D) = 0$ ise vardır.
:::

Bu, **kompakt Riemann yüzeyleri için Abel teoremi**dir (Abel's theorem for compact Riemann surfaces).

::: proof
*Gereklik.* $f$ sabitse $D = 0$ ve $A(D) = 0$'dır. Değilse @prop:ajac-trace önermesini $t = 0$ ve $t = \infty$ için kullanın.

*Yeterlik.* $A(D) = 0$ olsun.

*Adım 1. İntegralsiz yollar.* $D = \sum_{k=1}^n (p_k - q_k)$ yazın ve $q_k$'den $p_k$'ye $\gamma_k$ yolları seçin. @eq:ajac-chain gereğince $\sum_k \Pi(\gamma_k) \in \Lambda$'dır. Demek ki $\sum_k \Pi(\gamma_k) = \Pi(c)$ olan bir $c \in H_1(X, \mathbb{Z})$ sınıfı vardır. $X$ bağlantılı olduğundan $- c$, kapalı bir $\gamma_0$ yolunun sınıfıdır. O zaman
$$ \sum_{k=0}^n \int_{\gamma_k} \omega = 0 \qquad \text{şu formların hepsi için: } \omega \in \Omega(X) , $$ {#eq:ajac-zero-integrals}
olur; bu, önce $\omega_1, \dots, \omega_g$ tabanı için, sonra doğrusallık gereği bütün $\omega$'lar için doğrudur.

*Adım 2. Pürüzsüz bir çözüm.* $\psi$, @lem:ajac-weak-solution içindeki, $\gamma_0, \dots, \gamma_n$ için olan fonksiyonların çarpımı olsun. $z(p) = 0$ olan bir $z$ haritasıyla, bir $p$ noktasının yakınında $\psi$, $u$ pürüzsüz ve $0$'dan farklı olmak üzere, $z^{D(p)} u$'dur. $\eta = \bar\partial\psi/\psi$ formu $X$ üzerinde pürüzsüzdür ve @eq:ajac-weak-integral ile @eq:ajac-zero-integrals gereğince bütün $\omega \in \Omega(X)$ için $\int_X \eta \wedge \omega = 0$'dır.

*Adım 3. Düzeltme.* @cor:hodg-dbar gereğince $X$ üzerinde $\bar\partial G = \eta$ olan pürüzsüz bir $G$ fonksiyonu vardır. $f = e^{-G} \psi$ olsun. $D$'nin desteğinin dışında bu fonksiyon pürüzsüzdür, $0$ değildir ve $\bar\partial f = e^{-G} (\bar\partial\psi - \psi \, \bar\partial G) = 0$'dır. Demek ki $f$ orada holomorftur. Desteğin bir $p$ noktasının yakınında $z^{-D(p)} f = e^{-G} u$, $z \neq 0$ için sınırlı ve holomorftur, dolayısıyla @thm:laur-riemann-removable gereğince $p$'de holomorftur. $p$'de $0$ değildir. Demek ki $f$'nin $p$'deki mertebesi $D(p)$'dir ve $\operatorname{div} f = D$'dir.
:::

Kafes Adım 1'de işe karışır: $\gamma_0$ yolu, böleni değiştirmeden $\psi$'yi değiştirir. Yeterliğin daha eski bir ispatı, rezidüleri $D(p)$ olan üçüncü türden bir diferansiyel alır (@thm:hodg-singularities) ve $df/f$ olacak biçimde (@eq:sdf-residue-log) periyotlarını düzeltir. @exr:ajac-reciprocity bu ispatı verir.

::: example ex:ajac-abel-torus (İki durum)
1. $\mathbb{P}^1$ üzerinde Jacobi varyetesi bir noktadır ve derecesi $0$ olan her bölen esastır. $\mathbb{C}/\Lambda$ üzerinde teorem @prop:divl-torus-classes önermesidir.
2. $w_k = (\zeta^k, 0)$ ile $y^2 = x^5 - 1$ üzerinde, böleni $w_0 + \dots + w_4 - 5\infty$ olan $y$ fonksiyonu $A(w_0) + \dots + A(w_4) = 0$ verir. Beş noktanın boş olmayan hiçbir öz $S$ alt kümesi üzerinden toplam $0$ değildir. Çünkü $\sum_{k \in S} A(w_k) = 0$ ve $m = |S|$ ise bir $f$ fonksiyonunun böleni $\sum_{k \in S} w_k - m \infty$'dur. $m \leq 2$ için bu fonksiyon $L(2\infty)$'dadır. $dx/y$ diferansiyelinin böleni $2\infty$'dur, dolayısıyla $l(2\infty) = l(K) = 2$'dir ve $1, x$ bir tabandır. Demek ki $f$, bir $c$ için $x - c$'nin bir katıdır. Sıfırları, iki kez sayılan bir dallanma noktası ya da dallanma noktası olmayan iki noktadır, dolayısıyla $S$ değildir. $m = 3, 4$ için, beş noktanın hepsi üzerinden toplam $0$ olduğundan, $S$'nin tümleyenini kullanın.
:::

## Gömme

::: theorem thm:ajac-embedding (Abel-Jacobi gömmesi) {lean="none: the proof uses the theorem of Abel on compact surfaces, which Mathlib does not have"}
$X$, cinsi $g \geq 1$ olan kompakt bir Riemann yüzeyi olsun. $A \colon X \to \operatorname{Jac} X$ Abel-Jacobi dönüşümü birebir bir holomorf daldırmadır ve görüntüsü üzerine bir homeomorfizmadır.
:::

::: proof
$p \neq q$ ile $A(p) = A(q)$ olduğunu varsayın. O zaman $A(p - q) = 0$'dır ve @thm:ajac-abel gereğince $\operatorname{div} f = p - q$ olan bir $f$ fonksiyonu vardır. Bunun, mertebesi $1$ olan yalnız bir kutbu vardır, dolayısıyla @cor:brc-simple-pole gereğince $X$, $\mathbb{P}^1$'e biholomorftur. Bu, $g \geq 1$ ile çelişir. Demek ki $A$ birebirdir. @eq:ajac-derivative gereğince bir daldırmadır. Kompakt bir uzaydan bir Hausdorff uzayına giden birebir ve sürekli bir dönüşüm, görüntüsü üzerine bir homeomorfizmadır (@thm:tcpt-homeomorphism).
:::

::: check chk:ajac-abel
1. $X = \mathbb{C}/\Lambda$ ve $f = \wp$ olsun. @prop:ajac-trace önermesini $f$ için doğrudan bir akıl yürütmeyle doğrulayın.
2. @thm:ajac-abel teoreminin ispatının Adım 2'sinde, $\gamma_0$ yolunu dışarıda bırakırsak $\psi$'nin hangi özelliği bozulur?
3. Cinsi $g \geq 1$ olan bir yüzey üzerinde, $p \neq q$ ve $A(D) = 0$ olmak üzere $D = 2p - 2q$ olsun. Teoremdeki $f$ fonksiyonunun derecesi hakkında ve $g \geq 2$ ise $X$ hakkında ne söyleyebilirsiniz?
:::
