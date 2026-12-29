---
title: "Yaklaşım"
source: content/N15-several-complex-variables/06-levi-problem/05-lvpb-runge.md
source_hash: "59f86439"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f$ yalnızca kompakt bir $K$ kümesinin yakınında holomorf olsun. Ona $K$ üzerinde, bütün $\Omega$ üzerinde holomorf olan fonksiyonlarla yaklaşabilir miyiz? Tek değişkende neyin ters gidebileceğini biliyoruz.

::: example ex:lvpb-circle (Bir delikte bir kutup)
$K$ birim çember ve $f(z) = \frac1z$ olsun. Her $P$ polinomu için $P$'nin $K$ üzerindeki integrali 0'dır, dolayısıyla şu geçerlidir:
$$ 2\pi = \Bigl\lvert \int_{\lvert z \rvert = 1} \Bigl( \frac1z - P(z) \Bigr) \, dz \Bigr\rvert \le 2\pi \, \max_K \Bigl\lvert \frac1z - P \Bigr\rvert . $$ {#eq:lvpb-circle}
Demek ki $\frac1z$'nin $K$ üzerinde polinomlara uzaklığı en az 1'dir. Uzaklık tam olarak 1'dir, çünkü $P = 0$ bu değeri verir.
:::

Aynı yolla $\lvert z \rvert = \frac32$ çemberi, $1 < \lvert z \rvert < 2$ dairesel halkası için $\frac23$ sınırını verir. @sec:hart-dolbeault kısmının sonunda bu halka, yaklaşımın başarısız olabileceğini göstermişti.

Çemberin örtüsü kapalı disktir ve $f$, bu örtünün yakınında holomorf değildir. Tek engel budur, $n > 1$ için de.

::: theorem thm:lvpb-runge (Yaklaşım) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ sözde dışbükey olsun ve $K \subset \Omega$, $\hat K_\Omega = K$ olan kompakt bir küme olsun. $f$, açık bir $U \supseteq K$ kümesi üzerinde holomorf ve $\varepsilon > 0$ olsun. O zaman $K$ üzerinde $\lvert F - f \rvert \le \varepsilon$ olan bir $F \in \mathcal{O}(\Omega)$ vardır.
:::

İspat, @lem:lvpb-separate lemmasının ispatının kutupsuz biçimidir. Hatayı, ağırlığın büyük olduğu yere koymamız gerekir. Bu yüzden önce tüketme fonksiyonunu, ondan sonra kesme fonksiyonunu seçiyoruz.

::: proof
$K = \emptyset$ için gösterilecek bir şey yoktur. $U$ yerine $U \cap \Omega$ koyabiliriz. @cor:lvpb-hulls gereğince $\hat K_\Omega^{\mathrm{psh}} = K \subseteq U$'dur. Demek ki @thm:plsh-exhaustion, $\Omega$ üzerinde pürüzsüz, çoklu alt harmonik, $K$ üzerinde $p < 0$ ve $\Omega \setminus U$ üzerinde $p > 0$ olan ve $L = \{ p \le 0 \}$ kümesi kompakt olan bir $p$ verir. $L \subset U$'dur.

*Hata.* $L$'nin bir komşuluğunda $\chi = 1$ olan bir $\chi \in C^\infty_c(U)$ alalım ve $\chi f$'yi 0 ile $\Omega$'ya genişletelim. O zaman $g = \bar\partial(\chi f) = f \, \bar\partial\chi$, $\Omega$ üzerinde $\bar\partial g = 0$ olan pürüzsüz bir formdur. $S$ desteği kompakttır ve $L$ ile kesişmez. Demek ki $S$ üzerinde $p > 0$'dır ve $S$ üzerinde $p \ge 2c$ olan bir $c > 0$ vardır.

*Düzeltme.* $t > 0$ için $\varphi_t = t \max(p - c, 0)$ olsun. Önceki gibi $\varphi_t \in \operatorname{PSH}(\Omega)$'dır. $S$ üzerinde $\varphi_t \ge tc$'dir. Demek ki $A = \int_S \lvert g \rvert^2 \, d\lambda$ ile, @thm:dbar-smooth teoreminin 3. maddesi, $\bar\partial u = g$ olan ve şunu sağlayan bir $u \in C^\infty(\Omega)$ verir:
$$ \int_\Omega \frac{\lvert u \rvert^2 e^{-\varphi_t}}{(1 + \lvert z \rvert^2)^2} \, d\lambda \le \frac A2 \, e^{-tc} . $$ {#eq:lvpb-runge-bound}
O zaman $F = \chi f - u$, $\Omega$ üzerinde holomorftur.

*$K$ yakınında.* $V$, $\{ \chi = 1 \}$'in $p < c$ olan iç noktalarının kümesi olsun. Bu, $K$'nin açık bir komşuluğudur ve orada $F - f = -u$ holomorftur. $V$ üzerinde ağırlık 0'dır. @lem:lvpb-separate lemmasının 4. adımındaki gibi, @eq:hsev-l2-bound, $K$ üzerinde, $t$'ye bağlı olmayan bir $C$ sabitiyle $\lvert u \rvert^2 \le C e^{-tc}$ verir. $t$'yi büyük alalım.
:::

Tehlike, $S$'nin $p$'nin küçük olduğu bir parçasıdır. Yalnızca $K$ yakınında 1 olan bir $\chi$ fonksiyonunun böyle bir parçası olabilir. $\chi$'nin daha büyük olan $\{ p \le 0 \}$ kümesinin yakınında 1 olmasının nedeni budur.

## Polinomlar

$\Omega = \mathbb{C}^n$ için $\hat K_\Omega$ örtüsü, @def:dhol-polynomial tanımındaki polinom örtüsüdür. Bir tam fonksiyon, $K$ üzerinde, Taylor serisinin kısmi toplamlarının düzgün limitidir. Demek ki teorem şunu söyler: *$K$, $\mathbb{C}^n$'de polinomlara göre dışbükey bir kümeyse $K$ yakınında holomorf olan her fonksiyon, $K$ üzerinde polinomların düzgün limitidir.* Bu, **Oka-Weil teoremi**dir (Oka-Weil theorem).

Örneğin $K_2 = \{ (\zeta, \bar\zeta) : \lvert \zeta \rvert = 1 \}$, @ex:dhol-circles içindeki ikinci çember olsun. Polinomlara göre dışbükeydir. $\frac1z$ fonksiyonu $K_2$ yakınında holomorftur ve $K_2$ üzerinde $w$ polinomuna eşittir. Birinci çember, $w = 0$, üzerinde ise @ex:lvpb-circle hiçbir yaklaşımın olanaklı olmadığını gösterir.

Düzlemde polinomlara göre dışbükeyliği $K$'nin tümleyeninde görebiliriz.

::: corollary cor:lvpb-runge-plane (Düzlemde polinomlara göre dışbükey kümeler) {lean="none: rests on thm:lvpb-runge"}
Kompakt bir $K \subset \mathbb{C}$ kümesi ancak ve ancak $\mathbb{C} \setminus K$ bağlantılıysa polinomlara göre dışbükeydir. Bu durumda açık bir $U \supseteq K$ kümesi üzerinde holomorf olan her fonksiyon, $K$ üzerinde polinomların düzgün limitidir.
:::

::: proof
İkinci ifade Oka-Weil teoremidir. $K = \emptyset$ için iki koşul da doğrudur. Bu yüzden $K \ne \emptyset$ olsun. Polinomlara göre dışbükey bir kümenin tümleyeninin bağlantılı olduğunu @sec:dhol-polynomial kısmında gördük. Şimdi $\mathbb{C} \setminus K$ bağlantılı olsun. @fig:lvpb-runge içinde soldaki gibi, bir kutbu, çok uzaktan başlayarak, verilen her noktaya taşıyoruz.

*$A$ kümesi.* $A$, $K$ üzerinde $\frac{1}{z - a}$'nın polinomların düzgün limiti olduğu bütün $a \in \mathbb{C} \setminus K$'lerin kümesi olsun. O zaman $\frac{1}{z - a}$'nın kuvvetleri de böyle limitlerdir. $d_K(a)$, $a$'nın $K$'ye uzaklığı olsun.

*Uzakta.* $\lvert a \rvert > \max_K \lvert z \rvert$ için $\frac{1}{z - a} = - \sum_{k \ge 0} z^k a^{-k-1}$ serisi $K$ üzerinde düzgün yakınsar. Demek ki $a \in A$'dır.

*Adımlar.* $a \in A$ ve $\lvert b - a \rvert < d_K(a)$ olsun. O zaman
$$ \frac{1}{z - b} = \sum_{k=0}^\infty \frac{(b - a)^k}{(z - a)^{k+1}} $$ {#eq:lvpb-pole}
serisi $K$ üzerinde düzgün yakınsar. Demek ki $b \in A$'dır ve $A$ açıktır.

*Limitler.* $b \in \mathbb{C} \setminus K$, $a_j \in A$ noktalarının bir limiti olsun. Büyük $j$ için $\lvert b - a_j \rvert < \frac12 d_K(b)$'dir, dolayısıyla $d_K(a_j) > \frac12 d_K(b) > \lvert b - a_j \rvert$'dir. @eq:lvpb-pole gereğince $b \in A$'dır. Demek ki $A$, $\mathbb{C} \setminus K$'de kapalıdır.

$\mathbb{C} \setminus K$ bağlantılı ve $A \ne \emptyset$ olduğundan $A = \mathbb{C} \setminus K$'dir.

*Örtü.* $a \in \mathbb{C} \setminus K$ ve $M = \max_K \lvert z - a \rvert > 0$ olsun. $K$ üzerinde $\bigl\lvert \frac{1}{z - a} - P(z) \bigr\rvert \le \frac{1}{2M}$ olan bir $P$ polinomu vardır. $q(z) = 1 - (z - a) P(z)$ polinomu için $q(a) = 1$'dir ve $K$ üzerinde şu geçerlidir:
$$ \lvert q(z) \rvert = \lvert z - a \rvert \, \Bigl\lvert \frac{1}{z - a} - P(z) \Bigr\rvert \le \frac12 . $$
Demek ki $a \notin \hat K$'dir. Buradan $\hat K = K$ çıkar.
:::

::: figure fig:lvpb-runge {fig=n15-lvpb-runge width=0.95 panels=2}
Solda: birim çemberin bir yayı. Tümleyeni bağlantılıdır ve bir kutup çok uzaktan 0 noktasına adım adım gelebilir. Her adımda yeni merkez, eski merkezin çevresindeki, yayla kesişmeyen diskin içindedir. Sağda: çemberin tamamı. Hiçbir disk zinciri dışarıdan 0'a götürmez.
:::

::: example ex:lvpb-arc (Yaydan çembere)
$0 < \alpha < \pi$ ile, @fig:lvpb-runge içinde sol parçadaki gibi, $K_\alpha = \{ e^{i\theta} : \lvert \theta \rvert \le \alpha \}$ olsun. Tümleyeni bağlantılıdır, dolayısıyla $\frac1z$, $K_\alpha$ üzerinde polinomların düzgün limitidir. Ne kadar hızlı? $E_m(\alpha)$, derecesi en çok $m$ olan $P$ polinomları için $\max_{K_\alpha} \lvert \frac1z - P \rvert$'nin en küçük değeri olsun. Program onu ağırlıklı en küçük karelerle adım adım hesaplar.

| $m$ | 0 | 5 | 10 | 20 |
|---|---|---|---|---|
| $E_m(\pi/2)$ | 1.000 | 0.213 | 0.0377 | 0.00118 |
| $E_m(3\pi/4)$ | 1.000 | 0.854 | 0.579 | 0.262 |

Hata her adımda, $\alpha = \pi/2$ için yaklaşık $0.707$ ile, $\alpha = 3\pi/4$ için yaklaşık $0.924$ ile çarpılır. Bu sayılar $\sin(\alpha/2)$'dir. $\alpha \to \pi$ için çarpan 1'e gider ve çemberin tamamı üzerinde hiç ilerleme olmaz. @exr:lvpb-arc hesabı ister.
:::

## Bölge çiftleri

::: definition def:lvpb-runge-pair (Runge çifti) {lean="none: not in Mathlib"}
$\Omega_1 \subseteq \Omega_2$, $\mathbb{C}^n$'nin açık alt kümeleri olsun. Her $f \in \mathcal{O}(\Omega_1)$, her kompakt $K \subset \Omega_1$ ve her $\varepsilon > 0$ için, $K$ üzerinde $\lvert F - f \rvert \le \varepsilon$ olan bir $F \in \mathcal{O}(\Omega_2)$ varsa bunlar bir **Runge bölge çifti** (Runge pair of domains) oluşturur.
:::

::: proposition prop:lvpb-runge-pair (Örtülerle test) {lean="none: not in Mathlib"}
$\Omega_1 \subseteq \Omega_2$, $\mathbb{C}^n$'nin sözde dışbükey alt kümeleri olsun. Şu ifadeler denktir.

1. $(\Omega_1, \Omega_2)$ bir Runge çiftidir.
2. Her kompakt $K \subset \Omega_1$ için $\hat K_{\Omega_2} \cap \Omega_1$ kümesi kompakttır.
3. Her kompakt $K \subset \Omega_1$ için $\hat K_{\Omega_2} = \hat K_{\Omega_1}$'dir.
:::

::: proof
$K \ne \emptyset$ olsun. $\Omega_2$ üzerindeki fonksiyonlar $\Omega_1$'e kısıtlanır, dolayısıyla $\hat K_{\Omega_1} \subseteq \hat K_{\Omega_2} \cap \Omega_1$'dir. @thm:lvpb-levi gereğince $\Omega_1$'deki ve $\Omega_2$'deki bütün örtüler kompakttır.

*(1), (2)'yi gerektirir.* $a \in \Omega_1 \setminus \hat K_{\Omega_1}$ olsun. $\lvert f(a) \rvert > \max_K \lvert f \rvert$ olan bir $f \in \mathcal{O}(\Omega_1)$ vardır. $f$'ye kompakt $K \cup \{ a \}$ kümesi üzerinde bir $F \in \mathcal{O}(\Omega_2)$ fonksiyonuyla o kadar iyi yaklaşırız ki eşitsizlik $F$ için de geçerli olur. Demek ki $a \notin \hat K_{\Omega_2}$'dir. O hâlde $\hat K_{\Omega_2} \cap \Omega_1 = \hat K_{\Omega_1}$'dir ve bu kompakttır.

*(2), (3)'ü gerektirir.* $L = \hat K_{\Omega_2}$ kümesi $\Omega_2$'de kendi örtüsüdür. Kompakt $L_1 = L \cap \Omega_1$ kümesi ile kompakt $L_2 = L \setminus \Omega_1$ kümesinin birleşimidir. Bunlar ayrıktır, dolayısıyla $L_1$ yakınında 0, $L_2$ yakınında 1 olan bir fonksiyon vardır ve bu fonksiyon $L$ yakınında holomorftur. @thm:lvpb-runge gereğince $L_1$ üzerinde $\lvert F \rvert \le \frac13$ ve $L_2$ üzerinde $\lvert F - 1 \rvert \le \frac13$ olan bir $F \in \mathcal{O}(\Omega_2)$ vardır. $K \subseteq L_1$ olduğundan $L_2$'nin bir noktası $K$'nin örtüsünde olamazdı. Demek ki $L_2 = \emptyset$ ve $L \subset \Omega_1$'dir.

Şimdi $a \in L$ ve $f \in \mathcal{O}(\Omega_1)$ olsun. $f$ fonksiyonu $L$ yakınında holomorftur, dolayısıyla @thm:lvpb-runge gereğince $L$ üzerinde $F \in \mathcal{O}(\Omega_2)$ fonksiyonlarının düzgün limitidir. $\lvert F(a) \rvert \le \max_K \lvert F \rvert$'den limitte $\lvert f(a) \rvert \le \max_K \lvert f \rvert$ elde ederiz. Demek ki $a \in \hat K_{\Omega_1}$'dir.

*(3), (1)'i gerektirir.* $f \in \mathcal{O}(\Omega_1)$ ve $K \subset \Omega_1$ kompakt olsun. $L = \hat K_{\Omega_2} = \hat K_{\Omega_1}$ kümesi $\Omega_1$'in kompakt bir alt kümesidir ve $\Omega_2$'de kendi örtüsüdür. $f$ fonksiyonu $L$ yakınında holomorftur. @thm:lvpb-runge teoremini kullanın.
:::

Düzlemde $\Delta$ diski ile $\mathbb{C}$ bir Runge çifti oluşturur, $\Delta \setminus \{ 0 \}$ ile $\mathbb{C}$ oluşturmaz. Daha genel olarak $\Omega$ sözde dışbükey, $v$ de $\Omega$ üzerinde sürekli ve çoklu alt harmonik olsun. O zaman $\{ v < c \}$ ile $\Omega$ bir Runge çifti oluşturur: küçük kümedeki kompakt bir $K$ için $\hat K_\Omega$ örtüsü, @cor:lvpb-hulls gereğince $\{ v \le \max_K v \}$'nin içindedir, dolayısıyla $\{ v < c \}$'nin kompakt bir alt kümesidir.

::: check chk:lvpb-runge
1. $K = \{ z \in \mathbb{C} : \lvert z \rvert = 1 \}$ ve $\Omega = \mathbb{C} \setminus \{ 0 \}$ olsun. $\hat K_\Omega = K$ midir? @thm:lvpb-runge, $f(z) = \frac{1}{z - 2}$ için ne söyler?
2. @thm:lvpb-runge teoreminin ispatında $f$'nin bütün $U$ üzerinde holomorf olduğunu nerede kullanıyoruz?
3. $\Omega_1 = \Delta \times \Delta$ ve $\Omega_2 = \mathbb{C}^2$ olsun. Bu bir Runge çifti midir? Yaklaşan fonksiyonları doğrudan bulun.
:::
