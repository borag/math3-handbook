---
title: "Laurent kuyrukları ve birinci biçim"
source: content/G6-riemann-surfaces/06-riemann-roch/03-rroc-laurent-tails.md
source_hash: "6f346cd6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Riemann'ın sayımı diferansiyellerden başlar. İkinci bir yol kutupların kendisinden başlar: bir fonksiyonun sahip olması gereken Laurent kuyruklarını yazın ve fonksiyonu bulmanın önündeki engeli ölçün.

## Filiz aileleri

$p$'de bir meromorf fonksiyon filizi, $p$'nin bir komşuluğu üzerinde bir meromorf fonksiyondur ve bunlardan ikisi, $p$ yakınında aynıysa aynı filizdir. $p$ merkezli bir $z$ haritasında filiz, sonlu sayıda negatif kuvveti olan yakınsak bir Laurent serisidir. $p$'de bir mertebesi vardır; $\operatorname{ord}_p 0 = \infty$'dur.

$\mathcal{M}(X)$, $X$ üzerindeki meromorf fonksiyonların cismi olsun. $\mathcal{R}$, $r_p$'nin $p$'de bir meromorf fonksiyon filizi olduğu ve sonlu sayıda $p$ dışında bütün $p$'ler için $r_p$'nin $p$'de holomorf olduğu $r = (r_p)_{p \in X}$ ailelerinin kümesi olsun. Farklı noktalardaki $r_p$ filizlerinin birbiriyle hiçbir ilgisi yoktur. Aileler nokta nokta toplanır ve çarpılır, dolayısıyla $\mathcal{R}$ bir halka ve karmaşık bir vektör uzayıdır. Bir $f \in \mathcal{M}(X)$ fonksiyonunun yalnızca sonlu sayıda kutbu vardır, dolayısıyla filizleri bir aile oluşturur; bu aileyi de $f$ ile gösteririz. Böylece $\mathcal{M}(X) \subseteq \mathcal{R}$ olur. Bir $D$ böleni için şu küme verilsin:
$$ \mathcal{R}(D) = \{ r \in \mathcal{R} : \operatorname{ord}_p r_p \geq - D(p) \text{, şu noktaların her birinde: } p \in X \} . $$ {#eq:rroc-families-bounded}
O zaman $\mathcal{R}(D) \cap \mathcal{M}(X) = L(D)$'dir. Daha büyük olan $\mathcal{R}(D)$ uzayı her noktada aynı şeyi ister, ama filizlerin birbirine uymasını istemez.

::: definition def:rroc-laurent-tail (Laurent kuyruk böleni)
$D$, $X$ üzerinde bir bölen olsun. $\mathcal{T}(D) = \mathcal{R}/\mathcal{R}(D)$ bölüm uzayının bir elemanına $D$ için bir **Laurent kuyruk böleni** (Laurent tail divisor) denir.
:::

::: lean def:rroc-laurent-tail
:::

Her $p$'de $p$ merkezli bir $z_p$ haritası seçin. $r_p$ filizinden mertebesi en az $-D(p)$ olan terimleri çıkarmak $r$'nin sınıfını değiştirmez. Demek ki $\mathcal{T}(D)$'nin her elemanı, sonlu sayıdakiler dışında hepsi $0$ olan
$$ \sum_{j < - D(p)} c_{p, j} \, z_p^{\, j} , $$ {#eq:rroc-tail}
sonlu toplamlarının yalnız bir ailesiyle verilir (@fig:rroc-tails). $D = 0$ için bunlar $r_p$'lerin esas kısımlarıdır. $D(p) > 0$ için bir kutbun ilk terimleri kaydedilmez, $D(p) < 0$ için ise düzenli kısmın bazı terimleri de kaydedilir.

::: figure fig:rroc-tails {fig=g6-rroc-tails width=0.95}
$D = 2 p_1 - p_2$ için bir Laurent kuyruk böleni. $p_1$'de $j < -2$ olan $z^j$ terimleri, $p_2$'de $j < 1$ olanlar ve $p_3$ gibi bütün öteki noktalarda $j < 0$ olanlar kaydedilir. Dolu nokta kaydedilen, içi boş nokta atılan bir terimdir.
:::

## Birinci kohomoloji

Bir $f$ meromorf fonksiyonunun, filizlerinin kuyrukları vardır. Hangi kuyrukların bu yolla ortaya çıktığını soruyoruz. Bu, kompakt bir yüzey üzerinde Mittag-Leffler problemidir. $\mathbb{C}$ üzerinde her esas kısım seçimi bir fonksiyondan gelir (@thm:ent-mittag-leffler). $X$ üzerinde bir engel vardır.

::: definition def:rroc-h1 (Birinci kohomoloji)
$X$ üzerindeki bir $D$ böleninin birinci kohomolojisi, yani **bölenin birinci kohomolojisi** (first cohomology of a divisor),
$$ H^1(D) = \mathcal{R}/(\mathcal{R}(D) + \mathcal{M}(X)) , $$ {#eq:rroc-h1}
bölüm uzayıdır, yani $\mathcal{T}(D)$'nin meromorf fonksiyonların kuyruklarına göre bölüm uzayıdır. Başlangıçta sonsuz olabilecek boyutu $h^1(D)$ ile gösterilir.
:::

::: lean def:rroc-h1
:::

$r$'nin $H^1(D)$'deki sınıfı, ancak ve ancak $\operatorname{ord}_p(r_p - f) \geq - D(p)$ eşitsizliğini her $p$ için sağlayan bir $f \in \mathcal{M}(X)$ varsa $0$'dır.

::: example ex:rroc-h1-sphere (Küre)
$X = \mathbb{P}^1$ olsun. $r \in \mathcal{R}$ olsun. $\mathbb{C}$'nin noktalarındaki esas kısımlarını ve $\infty$'daki esas kısım için bir polinomu toplayın. Toplam, bütün $r_p - f$'ler holomorf olacak biçimde bir $f$ rasyonel fonksiyonudur. Demek ki $H^1(0) = 0$'dır. Şimdi $D = -2 [0]$ olsun. $r_0 - f$'nin $0$'da $2$. mertebeden sıfır olması gerekir. $f$ fonksiyonu bir sabit farkıyla belirlidir, dolayısıyla $(r_0 - f)(0) = 0$'ı sağlayabiliriz. O zaman $r_0 - f$'deki $z$'nin katsayısı, $r$'ye doğrusal olarak bağlı bir sayıdır. Bu sayı ancak ve ancak $r \in \mathcal{R}(D) + \mathcal{M}(X)$ ise $0$'dır. Demek ki $h^1(-2 [0]) = 1$'dir. $r_0 = z$ ve $p \neq 0$ için $r_p = 0$ olan aile bir taban verir.
:::

## İki bölen

::: lemma lem:rroc-add-point (İki böleni karşılaştırmak) {lean="none: the proof needs that l(D) is finite, which rests on the degree of a holomorphic map that Mathlib does not have"}
$D \leq E$, $X$ üzerinde bölenler olsun. $H^1(D) \to H^1(E)$ doğal dönüşümü örtendir ve çekirdeğinin boyutu
$$ (\deg E - \deg D) - (l(E) - l(D)) . $$ {#eq:rroc-kernel}
sayısıdır. Demek ki $h^1(D)$ ancak ve ancak $h^1(E)$ sonluysa sonludur ve o zaman
$$ l(E) - h^1(E) - \deg E = l(D) - h^1(D) - \deg D . $$ {#eq:rroc-invariant}
:::

::: proof
$\mathcal{R}(D) \subseteq \mathcal{R}(E)$ olduğundan dönüşüm tanımlıdır ve örtendir. Çekirdeği şudur:
$$ \frac{\mathcal{R}(E) + \mathcal{M}(X)}{\mathcal{R}(D) + \mathcal{M}(X)} \cong \frac{\mathcal{R}(E)}{\mathcal{R}(E) \cap (\mathcal{R}(D) + \mathcal{M}(X))} . $$
$r = s + f$, $s \in \mathcal{R}(D)$ ve $f \in \mathcal{M}(X)$ ile, son paydadaki uzayda olsun. O zaman $f = r - s \in \mathcal{R}(E) \cap \mathcal{M}(X) = L(E)$'dir. Demek ki bu uzay $\mathcal{R}(D) + L(E)$'dir ve çekirdek, $\mathcal{R}(E)/\mathcal{R}(D)$'nin $L(E)$'nin görüntüsüne göre bölüm uzayıdır.

$\mathcal{R}(E)/\mathcal{R}(D)$'nin bir elemanı, $-E(p) \leq j < -D(p)$ olan $z_p^{\, j}$'lerin katsayılarıyla verilir. Demek ki boyutu $\sum_p (E(p) - D(p)) = \deg E - \deg D$'dir. $L(E) \cap \mathcal{R}(D) = L(D)$ olduğundan $L(E)$'nin buradaki görüntüsü $L(E)/L(D)$'dir. Bu, @eq:rroc-kernel ifadesini ispatlar. Gerisi $h^1(D) = h^1(E) + \dim(\text{çekirdek})$ eşitliğinden çıkar.
:::

$E = D + p$ için derecelerin farkı $1$'dir. Demek ki, $D$ efektif olsun ya da olmasın, bir nokta eklendiğinde iki şeyden yalnız biri olur: ya $l$ sayısı $1$ artar ve $h^1$ aynı kalır ya da $l$ aynı kalır ve $h^1$ sayısı $1$ azalır. Yeni bir kutup yeni bir fonksiyon verir ya da bir engeli kaldırır (@fig:rroc-add-point).

::: figure fig:rroc-add-point {fig=g6-rroc-add-point width=0.85}
$y^2 = x^5 - 1$ üzerinde $n \infty$'dan $(n + 1) \infty$'a geçen adım. Eksenin üstündeki çubuklar $l(n \infty)$'u, altındaki çubuklar $h^1(n \infty)$'u gösterir. Her adımda ikisinden yalnız biri değişir: üst çubuk bir birim büyür ya da alt çubuk bir birim yitirir.
:::

Lemma, herhangi bir $h^1(D)$'nin sonlu olduğunu söylemez. Bunun için, $h^1$'i bilinen bir bölene ihtiyacımız var.

## D = 0 durumu

$r \in \mathcal{R}$ ve $\omega \in \Omega(X)$ için $\operatorname{Res}_p(r_p \omega)$ rezidüsü, $r_p$'nin holomorf olduğu her $p$'de $0$'dır. Demek ki bu rezidülerin $X$ üzerinden toplamı sonludur.

::: proposition prop:rroc-h1-zero (0'ın birinci kohomolojisi) {lean="none: the proof needs the residue theorem on a compact surface and differentials with given singularities, which Mathlib does not have"}
$X$, cinsi $g$ olan kompakt bir Riemann yüzeyi ve $r \in \mathcal{R}$ olsun. $r$'nin $H^1(0)$'daki sınıfı ancak ve ancak şu koşul sağlanırsa $0$'dır:
$$ \sum_{p \in X} \operatorname{Res}_p(r_p \, \omega) = 0 \qquad \text{şu formların her biri için: } \omega \in \Omega(X) . $$ {#eq:rroc-mittag-leffler}
$H^1(0)$ uzayı bu eşleşmeyle $\Omega(X)$'in dualidir ve $h^1(0) = g$'dir.
:::

::: proof
*Adım 1. Bir kuyruktan bir forma.* $S$, $r_p$'nin holomorf olmadığı noktaların sonlu kümesi olsun. $p \in S$ için, birbirinden ayrık $|z_p| \leq \delta$ kapalı harita disklerini, $r_p$, diskinin bir komşuluğu üzerinde meromorf olacak ve orada $p$ dışında kutbu olmayacak biçimde seçin. $\chi_p$, $X$ üzerinde $p$ yakınında $1$, $p$'nin diskinin dışında $0$ olan pürüzsüz bir fonksiyon olsun. O zaman
$$ \rho = \sum_{p \in S} \chi_p \, r_p $$ {#eq:rroc-rho}
$X \setminus S$ üzerinde pürüzsüz bir fonksiyondur. $p \in S$ yakınında, $p$'nin dışında, $r_p$ holomorf fonksiyonudur, dolayısıyla orada $\bar\partial \rho = 0$'dır. $\eta$, $X \setminus S$ üzerinde $\bar\partial \rho$, $S$ üzerinde $0$ olsun. Bu, $X$ üzerinde $(0, 1)$ tipinde pürüzsüz bir formdur.

*Adım 2. $r$'nin sınıfı ancak ve ancak $X$ üzerindeki pürüzsüz bir $F$ fonksiyonu için $\eta = \bar\partial F$ ise $0$'dır.* $f \in \mathcal{M}(X)$ ile, bütün $p$'ler için $r_p - f$'nin holomorf olduğunu varsayın. O zaman $f$, $S$'nin dışında holomorftur. $F = \rho - f$ fonksiyonu $S$'nin dışında pürüzsüzdür ve $p \in S$ yakınında, $p$'de holomorf olan $r_p - f$'dir. Demek ki $F$, $X$ üzerinde pürüzsüzdür ve $\bar\partial F = \eta$'dır. Tersine, $\eta = \bar\partial F$ olsun ve $X \setminus S$ üzerinde $f = \rho - F$ olsun. Orada $\bar\partial f = 0$'dır, dolayısıyla $f$ holomorftur. $p \in S$ yakınında $\bar\partial F = \eta = 0$'dır, dolayısıyla $F$ orada holomorftur ve $f = r_p - F$'dir. Demek ki $f \in \mathcal{M}(X)$'tir ve her $p$ için $r_p - f$ holomorftur.

*Adım 3. İntegral.* $\omega \in \Omega(X)$ olsun ve $X_\varepsilon$, $p \in S$ için $|z_p| < \varepsilon$ açık diskleri çıkarılmış $X$ olsun; burada $\varepsilon$, bu disklerin üzerinde $\eta = 0$ olacak kadar küçüktür. $d \omega = 0$ ve $\partial \rho \wedge \omega = 0$ olduğundan $X_\varepsilon$ üzerinde $d(\rho \, \omega) = \bar\partial \rho \wedge \omega$'dır. $X_\varepsilon$'un sınırı $|z_p| = \varepsilon$ çemberlerinden oluşur ve bunların her biri, $X_\varepsilon$'un sınırı olarak, saat yönünde döner. Stokes teoremi (@eq:sdf-stokes) gereğince
$$ \int_X \eta \wedge \omega = \int_{\partial X_\varepsilon} \rho \, \omega = - \sum_{p \in S} \int_{|z_p| = \varepsilon} r_p \, \omega = - 2 \pi i \sum_{p \in X} \operatorname{Res}_p(r_p \, \omega) , $$ {#eq:rroc-residue-integral}
olur; burada üçüncü terimdeki çemberler saat yönünün tersine döner.

*Adım 4. Birinci iddia.* @cor:hodg-dbar gereğince, pürüzsüz bir $F$ için $\eta = \bar\partial F$ olması, ancak ve ancak bütün $\omega \in \Omega(X)$ için $\int_X \eta \wedge \omega = 0$ ise doğrudur. Adım 2 ve 3 ile bu, @eq:rroc-mittag-leffler koşuludur.

*Adım 5. Dualite.* Adım 4 gereğince, $r$'nin sınıfını $\omega \mapsto \sum_p \operatorname{Res}_p(r_p \, \omega)$ fonksiyoneline gönderen dönüşüm, $H^1(0)$'dan $\Omega(X)$'in dual uzayına iyi tanımlı ve birebirdir. Örten olmasaydı, görüntünün bütün fonksiyonellerinin üzerinde $0$ olduğu, sıfırdan farklı bir $\omega \in \Omega(X)$ bulunurdu. Ama $p$ herhangi bir nokta, $z$, $p$ merkezli bir harita ve $a \neq 0$ ile $\omega = (a z^k + \cdots) \, dz$ olsun. $r_p = z^{-k - 1}$ ve $q \neq p$ için $r_q = 0$ olan aile $a \neq 0$ değerini verir. Demek ki dönüşüm bir izomorfizmadır ve $h^1(0) = \dim \Omega(X) = g$'dir.
:::

Bu, esas kısımlar için Mittag-Leffler problemini çözer ve Kısım 3.6'nın bir sözünü yerine getirir.

::: corollary cor:rroc-mittag-leffler (Kompakt bir yüzey üzerinde esas kısımlar) {lean="none: the proof uses that the first cohomology of the divisor 0 is zero, which needs the residue theorem on a compact surface that Mathlib does not have"}
$X$'in sonlu sayıdaki $p_1, \dots, p_k$ noktalarında esas kısımlar $r_1, \dots, r_k$ filizleriyle verilmiş olsun. $X$ üzerinde esas kısımları bunlar olan ve başka kutbu olmayan bir meromorf fonksiyon, ancak ve ancak her $\omega \in \Omega(X)$ için $\sum_i \operatorname{Res}_{p_i}(r_i \, \omega) = 0$ ise vardır. Bu fonksiyon bir toplamsal sabit farkıyla biriciktir.
:::

::: proof
$p_i$'lerde $r_i$ filizleri, başka yerlerde $0$ olan ailenin $H^1(0)$'daki sınıfı, ancak ve ancak böyle bir fonksiyon varsa $0$'dır. İki çözümün farkı $X$ üzerinde holomorftur, dolayısıyla sabittir.
:::

Demek ki esas kısımlar üzerindeki $g$ doğrusal koşul gerekli ve yeterlidir. $\mathbb{C}/\Lambda$ üzerinde, $\omega = dz$ için, tek bir koşul vardır: $r_i$ fonksiyonlarının $z$ koordinatındaki rezidülerinin toplamı $0$'dır.

## Birinci biçim

::: theorem thm:rroc-first-form (Riemann-Roch, birinci biçim) {lean="none: the proof uses that the first cohomology of the divisor 0 is zero, which needs the residue theorem on a compact surface that Mathlib does not have"}
$D$, cinsi $g$ olan kompakt bir $X$ Riemann yüzeyi üzerinde bir bölen olsun. O zaman $h^1(D)$ sonludur ve
$$ l(D) - h^1(D) = \deg D + 1 - g . $$ {#eq:rroc-first-form}
:::

::: proof
$D = 0$ için @prop:rroc-h1-zero gereğince $l(0) - h^1(0) = 1 - g$'dir. $D$ herhangi bir bölen ve $E$, $E(p) = \max(D(p), 0)$ olan bölen olsun. O zaman $0 \leq E$ ve $D \leq E$'dir. $0 \leq E$ için @lem:rroc-add-point gereğince $h^1(E)$ sonludur ve @eq:rroc-first-form, $E$ için geçerlidir. $D \leq E$ için aynı lemma gereğince $h^1(D)$ sonludur ve @eq:rroc-first-form, $D$ için geçerlidir.
:::

$h^1(D) \geq 0$ olduğundan @eq:rroc-riemann-inequality ile verilen Riemann eşitsizliği şimdi, efektif olsun ya da olmasın, her $D$ böleni için geçerlidir. $l(D)$'nin $\deg D + 1 - g$'ye göre fazlalığı $h^1(D)$'dir. Bu, engelleri sayar. Bir sonraki kısım onu diferansiyellerle hesaplar.

::: check chk:rroc-laurent-tails
1. $\mathbb{P}^1$ üzerindeki, $\deg D \geq -1$ olan her $D$ böleni için $H^1(D) = 0$ olduğunu gösterin.
2. $\mathbb{C}/\Lambda$ üzerinde $r$'nin $0$'daki filizi $1/z$, başka yerlerdeki filizleri $0$ olsun. $H^1(0)$'daki sınıfının $0$ olmadığını, ama $H^1([0])$'daki sınıfının $0$ olduğunu gösterin.
3. $D \leq E$ ve $h^1(D) = 0$ olsun. $h^1(E) = 0$ ve $l(E) - l(D) = \deg E - \deg D$ olduğunu gösterin.
:::
