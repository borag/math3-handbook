---
title: "Sınırda büyüme"
source: content/N15-several-complex-variables/11-bergman-kernel/05-berg-boundary.md
source_hash: "9c50eda5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$B_2$ yuvarında $z$, $\lvert z \rvert = 1 - d$ olan bir nokta olsun. @eq:berg-ball gereğince şu geçerlidir:
$$ d^3 \, K_{B_2}(z, z) = \frac{2}{\pi^2 (2 - d)^3} \to \frac{1}{4 \pi^2} = 0.02533 \qquad (d \to 0) . $$ {#eq:berg-ball-growth}
$d = 0.1$ ve $d = 0.01$ için sol taraf $0.02954$ ve $0.02571$'dir. Bu kısımda, sınırlı ve sözde dışbükey her bölge için, güçlü sözde dışbükey bir sınır noktasında böyle bir limit buluyoruz.

$\rho$, $\partial\Omega$'nın $p$ yakınında bir tanımlayıcı fonksiyonu olsun ve gerçek gradyanın alışılmış uzunluğuyla $\lvert d\rho(p) \rvert = 1$ olsun. $w$ karmaşık teğet vektörleri üzerindeki $L_\rho(p; w)$ Levi formunun ortonormal bir tabanda $n - 1$ tane gerçek özdeğeri vardır: $\lambda_1, \ldots, \lambda_{n-1}$. @lem:plsh-change gereğince bunlar $\rho$'nun seçimine bağlı değildir. Birim yuvar için $\rho = \frac12 (\lvert z \rvert^2 - 1)$, $\lambda_j = \frac12$ verir.

::: theorem thm:berg-boundary (Güçlü sözde dışbükey bir noktada çekirdek) {lean="none: not in Mathlib"}
$\Omega \subset \mathbb{C}^n$ sınırlı ve sözde dışbükey bir açık küme olsun. $\partial\Omega$'nın $p \in \partial\Omega$ noktasının yakınında $C^2$ sınıfından olduğunu ve $p$'nin güçlü sözde dışbükey olduğunu varsayalım. $\nu$, $p$'deki dış birim normal ve $\lambda_1, \ldots, \lambda_{n-1}$ yukarıdaki özdeğerler olsun. O zaman şu geçerlidir:
$$ \lim_{d \to 0^+} d^{\, n+1} \, K_\Omega(p - d\nu, \, p - d\nu) = \frac{n!}{4 \pi^n} \prod_{j=1}^{n-1} \lambda_j . $$ {#eq:berg-boundary}
$n = 1$ için çarpım boştur ve limit $\frac{1}{4\pi}$'dir.
:::

İspatın planı şudur. Önce, yuvarın, $0$'da teğet düzlemlerine verilen özdeğerlerle değen afin görüntüleri için çekirdeği hesaplıyoruz. Sonra $\Omega$'nın yalnızca $p$ yakınındaki parçasının önemli olduğunu gösteriyoruz. Orada bir koordinat değişikliği $\Omega$'yı, biri içeride biri dışarıda olan iki model bölgenin arasına koyar (@fig:berg-compare). Monotonluk gereğince $\Omega$'nın çekirdeği iki model çekirdeğin arasındadır.

::: figure fig:berg-compare {fig=n15-berg-compare width=0.6}
$\operatorname{Re} w_n$ ile $w_1$'in bir gerçek yönünün düzleminde, $\Omega$'nın $p$ yakınındaki sınırı (kalın). Dış model bölge $\Omega$'yı $p$ yakınında içerir ve $p$ yakınında iç model bölge (gri) $\Omega$'nın içindedir.
:::

::: lemma lem:berg-model (Model bölgeler) {lean="none: not in Mathlib"}
$a_1, \ldots, a_{n-1}, \mu > 0$ ve $\mathbb{C}^n$ üzerinde $q(w) = \operatorname{Re} w_n + \sum_{j<n} a_j \lvert w_j \rvert^2 + \mu \lvert w_n \rvert^2$ olsun. $E = \{ q < 0 \}$ kümesi bir yuvarın afin bir dönüşüm altındaki görüntüsüdür ve şu geçerlidir:
$$ K_E(w, w) = \frac{n!}{4 \pi^n} \, \frac{a_1 \cdots a_{n-1}}{(-q(w))^{n+1}} . $$ {#eq:berg-model}
:::

::: proof
$j < n$ için $\zeta_j = 2 \sqrt{\mu a_j} \, w_j$ ve $\zeta_n = 2 \mu w_n + 1$ olsun. O zaman $\lvert \zeta \rvert^2 = 1 + 4 \mu \, q(w)$'dir. Demek ki bu afin dönüşüm $E$'yi $B_n$ üzerine götürür ve $1 - \lvert \zeta \rvert^2 = 4 \mu (-q)$'dur. Determinantının mutlak değerinin karesi $4^n \mu^{n+1} a_1 \cdots a_{n-1}$'dir. Şimdi @thm:berg-transform ve @eq:berg-ball sonuçlarını kullanın.
:::

$\mu$ sayısı sonuçta görünmez. @eq:berg-boundary içindeki limitin yalnızca karmaşık teğet yönlerdeki özdeğerleri içermesinin nedeni budur.

::: lemma lem:berg-local (Yerelleştirme) {lean="none: not in Mathlib"}
$\Omega$ ve $p$, @thm:berg-boundary içindeki gibi olsun ve $U$, $p$'nin açık bir komşuluğu olsun. O zaman şu geçerlidir:
$$ \frac{K_{\Omega \cap U}(z, z)}{K_\Omega(z, z)} \to 1 \qquad \text{şunun için: } z \to p , \ z \in \Omega . $$ {#eq:berg-local}
:::

::: proof
@thm:berg-kernel teoreminin 5. maddesi gereğince oran en az 1'dir. Bir üst sınıra ihtiyacımız var.

*Bir tepe fonksiyonu.* İspatı yerel olan @lem:plsh-strong gereğince, $p$ yakınında, $p$'deki Levi formu $\mathbb{C}^n$ üzerinde pozitif tanımlı olan bir $\rho$ tanımlayıcı fonksiyonu vardır. $P$, @eq:plsh-second-order içindeki gibi $\rho(z) = \operatorname{Re} P(z) + L_\rho(p; z - p) + o(\lvert z - p \rvert^2)$ olmak üzere, $p$'deki Taylor formülünde geçen, derecesi en çok 2 olan holomorf polinom olsun. Demek ki öyle $c, r > 0$ vardır ki merkezi $p$ ve yarıçapı $r$ olan kapalı yuvar, hem $U$'nun hem de $\rho$'nun tanım kümesinin içindedir ve orada şu geçerlidir:
$$ \operatorname{Re} P(z) \le \rho(z) - c \lvert z - p \rvert^2 . $$
$h = e^P$ fonksiyonu için $h(p) = 1$'dir. $\lvert z - p \rvert \le r$ olan $z \in \Omega$ için $\lvert h(z) \rvert < 1$'dir. Ayrıca $\lvert z - p \rvert \ge \frac r2$ ise $\lvert h(z) \rvert \le \eta = e^{-c r^2 / 4} < 1$'dir.

*Bir denklem.* $\chi$, değerleri $[0, 1]$'de ve desteği $\{ \lvert \zeta - p \rvert < r \}$'de kompakt olan ve $\lvert \zeta - p \rvert \le \frac r2$ için $\chi = 1$ olan pürüzsüz bir fonksiyon olsun. $\lvert z - p \rvert < \frac r4$ olan bir $z \in \Omega$ alın ve $f \in A^2(\Omega \cap U)$, $\lVert f \rVert \le 1$ ve $\lvert f(z) \rvert^2 = K_{\Omega \cap U}(z, z)$'yi sağlasın. $k \in \mathbb{N}$ olsun. 0 ile devam ettirilen $\alpha = h^k f \, \bar\partial\chi$ formu $\Omega$ üzerinde pürüzsüzdür ve $\bar\partial\alpha = 0$'dır. $\frac r2 \le \lvert \zeta - p \rvert \le r$ kabuğunun dışında 0'dır. Kabuğun üzerinde $\lvert h \rvert \le \eta$ ve $\lvert \zeta - z \rvert \ge \frac r4$'tür.

@thm:dbar-smooth teoreminin 3. maddesi gereğince, $\varphi(\zeta) = 2n \log \lvert \zeta - z \rvert$ ile, $\bar\partial u = \alpha$ olan ve şunu sağlayan bir $u \in C^\infty(\Omega)$ vardır:
$$ \int_\Omega \frac{\lvert u(\zeta) \rvert^2 \, d\lambda(\zeta)}{\lvert \zeta - z \rvert^{2n} (1 + \lvert \zeta \rvert^2)^2} \le \int_\Omega \frac{\lvert \alpha(\zeta) \rvert^2}{\lvert \zeta - z \rvert^{2n}} \, d\lambda(\zeta) \le \Bigl( \frac4r \Bigr)^{2n} \eta^{2k} \, \sup \lvert \bar\partial\chi \rvert^2 . $$
Sol taraf sonludur, dolayısıyla @lem:dbar-vanish gereğince $u(z) = 0$'dır. $\Omega$ sınırlı olduğundan, $z$'den, $f$'den ve $k$'den bağımsız bir $C$ ile $\lVert u \rVert \le C \eta^k$'dir.

*Son.* $F = \chi h^k f - u$ fonksiyonu $\Omega$ üzerinde holomorftur, $F(z) = h(z)^k f(z)$ ve $\lVert F \rVert \le 1 + C \eta^k$'dir. Demek ki şu geçerlidir:
$$ K_\Omega(z, z) \ge \frac{\lvert h(z) \rvert^{2k}}{(1 + C \eta^k)^2} \, K_{\Omega \cap U}(z, z) . $$
Sabit $k$ için $z \to p$ alın. O zaman $h(z) \to 1$'dir ve @eq:berg-local içindeki oranın en büyük limit değeri en çok $(1 + C \eta^k)^2$'dir. Bu, bütün $k$'ler için geçerlidir, dolayısıyla en büyük limit değeri en çok 1'dir.
:::

::: proof (@thm:berg-boundary teoreminin ispatı)
*Koordinatlar.* Bir öteleme ve üniter bir dönüşüm çekirdeği, uzaklıkları ve $\lambda_j$'leri değiştirmez. Demek ki $p = 0$ olsun, $\nu$ pozitif $\operatorname{Re} z_n$ ekseninin yönü olsun ve $\{ z_n = 0 \}$ karmaşık teğet uzayı üzerindeki Levi formu $\sum_{j<n} \lambda_j \lvert z_j \rvert^2$ olsun. $z' = (z_1, \ldots, z_{n-1})$ yazalım. @eq:plsh-second-order gereğince, şunu sağlayan, derecesi 2 olan homojen holomorf bir $Q$ polinomu vardır:
$$ \rho(z) = \operatorname{Re} \bigl( z_n + Q(z) \bigr) + L_\rho(0; z) + o(\lvert z \rvert^2) . $$ {#eq:berg-normal-form}
$0 < \varepsilon < \min_j \lambda_j$ olsun; $n = 1$ ise $\varepsilon = 1$ olsun. $L_\rho(0; z)$'nin, bir $z_n$ ya da $\bar z_n$ çarpanı olan terimleri en çok bir sabit çarpı $\lvert z' \rvert \lvert z_n \rvert$'dir. Demek ki $\varepsilon$'a bağlı olan ve şunu sağlayan bir $C$ sayısı vardır:
$$ \Bigl\lvert L_\rho(0; z) - \sum_{j<n} \lambda_j \lvert z_j \rvert^2 \Bigr\rvert \le \frac\varepsilon2 \lvert z' \rvert^2 + C \lvert z_n \rvert^2 . $$

*$\lvert z_n \rvert^2$'li bir terim.* $M = C + 2$ alın. $0$ yakınında $\rho + 2 M \rho^2$ fonksiyonunun işareti $\rho$'nunkiyle aynıdır. $\rho^2 = (\operatorname{Re} z_n)^2 + o(\lvert z \rvert^2)$ ve $2 (\operatorname{Re} z_n)^2 = \operatorname{Re} z_n^2 + \lvert z_n \rvert^2$ olduğundan bu fonksiyon şudur:
$$ \rho + 2 M \rho^2 = \operatorname{Re} \bigl( z_n + Q(z) + M z_n^2 \bigr) + L_\rho(0; z) + M \lvert z_n \rvert^2 + o(\lvert z \rvert^2) . $$
$w' = z'$ ve $w_n = z_n + Q(z) + M z_n^2$ olsun. @thm:hsev-inverse gereğince bu, $0$'ın bir $U$ komşuluğundan $0$'ın bir $V$ komşuluğu üzerine biholomorf bir $w = \Phi(z)$ dönüşümüdür ve $\det \Phi'(0) = 1$'dir. $w = z + O(\lvert z \rvert^2)$ olduğundan ikinci mertebeden terimlerde $z$ yerine $w$ yazabiliriz. Küçük $U$ için $o(\lvert w \rvert^2)$ hatası en çok $\frac\varepsilon2 \lvert w' \rvert^2 + \lvert w_n \rvert^2$'dir. Demek ki $V$ üzerinde $\rho + 2M\rho^2$ fonksiyonu şu iki fonksiyonun arasındadır:
$$ q_\pm(w) = \operatorname{Re} w_n + \sum_{j<n} (\lambda_j \pm \varepsilon) \lvert w_j \rvert^2 + \bigl( M \pm (C + 1) \bigr) \lvert w_n \rvert^2 . $$
$\lvert w_n \rvert^2$'nin iki çarpanı da pozitiftir. $E_\pm = \{ q_\pm < 0 \}$ ile bu, $E_+ \cap V \subseteq \Phi(\Omega \cap U) \subseteq E_-$ der.

*Karşılaştırma.* $z = -d\nu = (0, -d)$ ve $w = \Phi(z)$ olsun. O zaman $w' = 0$ ve $w_n = -d + O(d^2)$'dir, dolayısıyla $-q_\pm(w) = d + O(d^2)$'dir. Monotonluk ve @lem:berg-model gereğince şu geçerlidir:
$$ K_{\Phi(\Omega \cap U)}(w, w) \ge K_{E_-}(w, w) = \frac{n!}{4\pi^n} \, \frac{\prod_j (\lambda_j - \varepsilon)}{(d + O(d^2))^{n+1}} . $$
Öte yandan $K_{\Phi(\Omega \cap U)}(w, w) \le K_{E_+ \cap V}(w, w)$'dir. $E_+$ bölgesi bir yuvarın afin bir dönüşüm altındaki görüntüsüdür, dolayısıyla @lem:berg-local ona $0$ sınır noktasında uygulanır. Demek ki $E_+ \cap V$'nin yerine $E_+$ koyabiliriz.

@thm:berg-transform gereğince $K_{\Omega \cap U}(z, z) = \lvert \det \Phi'(z) \rvert^2 \, K_{\Phi(\Omega \cap U)}(w, w)$'dir ve birinci çarpan 1'e yaklaşır. @lem:berg-local gereğince $K_{\Omega \cap U}$'nun yerine $K_\Omega$ koyabiliriz. Demek ki $d \to 0$ için $d^{n+1} K_\Omega(z, z)$'nin bütün limit değerleri $\frac{n!}{4\pi^n} \prod_j (\lambda_j - \varepsilon)$ ile $\frac{n!}{4\pi^n} \prod_j (\lambda_j + \varepsilon)$ arasındadır. $\varepsilon \to 0$ alın.
:::

::: example ex:berg-boundary-ellipsoid (İki tür sınır noktası)
$E = \{ \lvert z \rvert^2 + \lvert w \rvert^4 < 1 \}$ olsun. $(0, 1)$'de $\rho = \frac14 (\lvert z \rvert^2 + \lvert w \rvert^4 - 1)$ fonksiyonunun gradyanının uzunluğu 1'dir ve karmaşık teğet $(1, 0)$ yönündeki Levi formu $\lambda = \frac14$'tür. Demek ki $d^3 K_E \to \frac{1}{8\pi^2} = 0.01267$'dir. @eq:berg-ellipsoid formülü $d = 0.1$ için $0.01618$, $d = 0.001$ için $0.01270$ verir.

$(1, 0)$'da Levi formu, karmaşık teğet $(0, 1)$ yönünde 0'dır. Teorem orada uygulanamaz. $z = 1 - d$ ve $w = 0$ için @eq:berg-ellipsoid içinde $s^2 = 2d - d^2$'dir ve şu geçerlidir:
$$ K_E = \frac{3}{2 \pi^2 s^5} \sim \frac{3}{2\pi^2 \, (2d)^{5/2}} . $$
Çekirdek yalnızca $d^{-5/2}$ gibi büyür ve $d^3 K_E \to 0$'dır. @fig:berg-limit üç eğriyi gösteriyor.
:::

::: figure fig:berg-limit {fig=n15-berg-limit width=0.75}
Sınıra olan $d$ uzaklığına karşı $d^3 K$ çarpımı: $B_2$ yuvarı için ve $(0, 1)$ ile $(1, 0)$ noktalarında $E$ elipsoidi için. Noktalar, $d \to 0$ için limitlerdir.
:::

## Pürüzsüz sınırlar

::: theorem thm:berg-fefferman (Fefferman) {lean="none: stated without proof"}
$\Omega \subset \mathbb{C}^n$, sınırı $C^\infty$ olan güçlü sözde dışbükey bir bölge olsun ve $\rho$, $\overline\Omega$'nın bir komşuluğu üzerinde, $\Omega = \{ \rho < 0 \}$ ve $\partial\Omega$ üzerinde $d\rho \ne 0$ olan bir $C^\infty$ fonksiyonu olsun.

1. $z \in \Omega$ için $K_\Omega(z, z) = a(z) \, \lvert \rho(z) \rvert^{-n-1} + b(z) \log \lvert \rho(z) \rvert$ olan $a, b \in C^\infty(\overline\Omega)$ fonksiyonları vardır.
2. $\Omega'$ bu türden ikinci bir bölge olsun. O zaman her biholomorf $F \colon \Omega \to \Omega'$ dönüşümü, $\overline\Omega$'dan $\overline{\Omega'}$ üzerine bir $C^\infty$ difeomorfizmaya genişler.
:::

İki madde de [@fefferman1974] içindedir ve onları ispatlamıyoruz. @thm:berg-boundary, $a$'nın $\partial\Omega$ üzerindeki değerlerini verir.

Bell ve Ligocka [@bellligocka1980] 2. maddeye daha kısa bir yol buldu. Bu yol, izdüşümün bir özelliğini kullanır: $P_\Omega$, $C^\infty(\overline\Omega)$'yı kendi içine götürür. Sınırı $C^\infty$ olan güçlü sözde dışbükey bir bölge için bu, Kohn'un $\bar\partial$-Neumann problemi teorisinden çıkar [@kohn1963; @kohn1964].

Bu özelliğin ispatlayabileceğimiz bir sonucu vardır. $w \in \Omega$'yı sabit tutun ve $\beta \ge 0$, $\lvert \zeta - w \rvert$'nin, desteği $w$ çevresindeki küçük bir yuvarda olan ve $\int \beta \, d\lambda = 1$'i sağlayan pürüzsüz bir fonksiyonu olsun. $z \in \Omega$ için, karmaşık eşleniği holomorf olan $\zeta \mapsto K_\Omega(z, \zeta)$ fonksiyonunun her $\theta \mapsto w + e^{i\theta}(\zeta - w)$ çemberi üzerindeki ortalamasını alıyoruz. Bu, $K_\Omega(z, w)$'dir, dolayısıyla şu geçerlidir:
$$ P_\Omega \beta (z) = \int_\Omega K_\Omega(z, \zeta) \, \beta(\zeta) \, d\lambda(\zeta) = K_\Omega(z, w) . $$ {#eq:berg-bump}
O hâlde $K_\Omega(\cdot, w) = P_\Omega \beta$ sınıra kadar pürüzsüzdür. Kerzman bunu güçlü sözde dışbükey bölgeler için ispatladı [@kerzman1971]. Dönüşüm kuralı gereğince biholomorf bir dönüşüm, sınıra kadar pürüzsüz olan iki fonksiyonu birbirine bağlar. Bell ve Ligocka'nın ispatı burada başlar.

::: check chk:berg-boundary
1. $\mathbb{C}^2$'deki $R$ yarıçaplı yuvar için @eq:berg-boundary limitini, teoremden ve çekirdeğin formülünden hesaplayın.
2. İspat @lem:berg-local lemmasına neden $E_+$ iç modeli için gerek duyar, ama $E_-$ dış modeli için duymaz?
3. $r < \lvert z \rvert < 1$ dairesel halkasının iki sınır çemberinde $d^2 K(z, z)$'nin limiti nedir?
:::
