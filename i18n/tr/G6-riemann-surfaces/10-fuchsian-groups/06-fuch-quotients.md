---
title: "Bölüm uzayları ve modüler eğriler"
source: content/G6-riemann-surfaces/10-fuchsian-groups/06-fuch-quotients.md
source_hash: "61b0fb18"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $H/\Gamma$'yı, eliptik noktalarda da, bir Riemann yüzeyi yapıyoruz. Modüler grubun alt grupları için sivri uçları ekler ve kompakt bir yüzey elde ederiz. O zaman cinsini sayabiliriz.

## Haritalar

$\Gamma \subset \operatorname{PSL}(2, \mathbb{Z})$ sonlu indeksli bir alt grup olsun. @prop:fuch-trace-types önermesinin ispatındaki ikinci derece denklem gereğince $\operatorname{PSL}(2, \mathbb{Z})$'nin parabolik elemanları $\mathbb{P}^1(\mathbb{Q}) = \mathbb{Q} \cup \{ \infty \}$'un noktalarını sabit bırakır. Böyle her nokta, $\sigma \in \operatorname{PSL}(2, \mathbb{Z})$ olmak üzere $\sigma \infty$'dur, çünkü en sade biçimdeki $\frac{a}{c}$, birinci sütunu $(a, c)$ olan bir matris altında $\infty$'un görüntüsüdür. $\sigma T \sigma^{-1}$'in bir kuvveti $\Gamma$'dadır. Demek ki $\mathbb{P}^1(\mathbb{Q})$, $\Gamma$'nın sivri uçlarının kümesidir. $\sigma T^h \sigma^{-1} \in \Gamma$ olan en küçük $h \geq 1$, $\sigma \infty$ sivri ucunun *genişliğidir*. $X(\Gamma) = (H \cup \mathbb{P}^1(\mathbb{Q}))/\Gamma$ olsun. $U_A = \{ \operatorname{Im} z > A \}$ ile, $A \geq 1$ olan $\sigma(U_A) \cup \{ \sigma \infty \}$ kümeleri $\sigma \infty$'un $H \cup \mathbb{P}^1(\mathbb{Q})$'daki temel komşuluklarıdır ve $X(\Gamma)$ bölüm topolojisini taşır.

::: theorem thm:fuch-quotient (Yarı düzlemin bölüm uzayları) {lean="none: Mathlib has no complex structure on a quotient of the upper half-plane at the elliptic points and at the cusps"}
1. $\Gamma$ bir Fuchs grubu olsun. O zaman $H/\Gamma$ bir Riemann yüzeyidir ve $q \colon H \to H/\Gamma$ holomorftur. $|\Gamma_p| = m$ ise ve $w$, $w(p) = 0$ olan bir disk koordinatıysa $w^m$, $q(p)$'de bir haritadır ve $q$'nun $p$'deki dallanma indeksi $m$'dir.
2. $\Gamma$'nın $\operatorname{PSL}(2, \mathbb{Z})$'deki indeksi sonlu olsun. O zaman $X(\Gamma)$, $H/\Gamma$'yı içeren kompakt bir Riemann yüzeyidir. Genişliği $h$ olan bir $\sigma \infty$ sivri ucunda $e^{2 \pi i \sigma^{-1}(z)/h}$ fonksiyonu bir haritadır.
:::

::: proof
1. $q$ dönüşümü açıktır (@prop:spq-orbit-open), dolayısıyla $H/\Gamma$ bağlantılıdır ve sayılabilir bir tabanı vardır. @thm:fuch-poincare-polygon teoreminin ispatında her Fuchs grubu için gördüğümüz gibi Hausdorff'tur. @thm:fuch-discrete içinden $p$'nin çevresindeki $U$'yu alın. $U$'nun iki noktası ancak ve ancak $\zeta^m = 1$ olan bir $w \mapsto \zeta w$ dönmesi birini ötekine taşıyorsa, yani $w^m$ aynıysa aynı yörüngededir. Demek ki $w^m$, $q(U)$'dan bir disk üzerine bir homeomorfizmadır. Merkezlerin dışında bir harita değişimi yerel olarak holomorf dönüşümlerin bir bileşkesidir: bir $m$'inci kök dalı, $\Gamma$'nın bir elemanı ve bir kuvvet. Bir merkezde süreklidir, dolayısıyla @thm:laur-riemann-removable gereğince holomorftur.

2. *Sivri uçlar.* $M \in \operatorname{PSL}(2, \mathbb{Z})$ için $c \neq 0$ olsun. @eq:fuch-imaginary-part gereğince
$$ \operatorname{Im}(Mz) \leq \frac{\operatorname{Im} z}{c^2 (\operatorname{Im} z)^2} \leq \frac{1}{\operatorname{Im} z} . $$ {#eq:fuch-horoball}
Demek ki $M \infty = \infty$ olmadıkça $M U_1 \cap U_1 = \varnothing$'dir; $M \infty = \infty$ ise $M$, $T$'nin bir kuvvetidir. $\sigma \infty$ ile $\tau \infty$ aynı yörüngede değilse bunu $M = \tau^{-1} \gamma \sigma$'ya uygulayın. Bu, hiçbir $\gamma \in \Gamma$'nın $\sigma U_1$'i $\tau U_1$ ile kesiştirmediğini gösterir. $K \subset H$ kompakt ise @eq:fuch-horoball gereğince sanal kısım, bütün $MK$'lerin birleşimi üzerinde sınırlıdır. Demek ki büyük $A$ için $\gamma K$, $\sigma U_A$ ile kesişmez. Demek ki $X(\Gamma)$ Hausdorff'tur. $\sigma U_1$'in iki noktası ancak ve ancak, bir $k \in \mathbb{Z}$ için, $\sigma T^{hk} \sigma^{-1}$ birini ötekine taşıyorsa aynı $\Gamma$ yörüngesindedir. Bu, $e^{2 \pi i \sigma^{-1}(z)/h}$'nin aynı olduğu anlamına gelir. Demek ki bu fonksiyon, $\sigma \infty$'daki değeri $0$ alınarak, bir komşuluktan bir disk üzerine bir homeomorfizmadır. $H$ üzerinde $z$'ye göre yerel olarak biholomorftur, dolayısıyla harita değişimleri holomorftur.

*Kompaktlık.* $\sigma_1, \dots, \sigma_\mu$, $\Gamma \sigma$ yan kümelerinin temsilcileri olsun. @prop:fuch-modular-domain gereğince $\gamma \sigma_i F$ kümeleri $H$'yi örter. Demek ki $X(\Gamma)$, kompakt $\sigma_i(F \cap \{ \operatorname{Im} z \leq 2 \})$ kümelerinin ve $\sigma_i(\{ \operatorname{Im} z \geq 2 \} \cup \{ \infty \})$ kümelerinin görüntülerinin birleşimidir. İkinciler, sivri uçlardaki haritalarda kapalı disklerdir. Bunlar sonlu sayıda kompakt kümedir.
:::

Demek ki eliptik elemanı olmayan Fuchs grupları, Kısım 10.2'nin söz verdiği gibi, bütün hiperbolik yüzeyleri verir.

::: definition def:fuch-modular-curve (Modüler eğri) {lean="none: the definition uses the complex structure on a quotient of the upper half-plane at the elliptic points and at the cusps, which Mathlib does not have"}
$\Gamma \subset \operatorname{PSL}(2, \mathbb{Z})$, bir $N$ için $\Gamma(N)$'nin görüntüsünü içeren bir alt grup olsun. $X(\Gamma)$ kompakt Riemann yüzeyine $\Gamma$'nın **modüler eğri**si (modular curve) denir. $\Gamma(1)$, $\Gamma_0(N)$ ve $\Gamma(N)$ için $X(1)$, $X_0(N)$ ve $X(N)$ yazarız.
:::

::: proposition prop:fuch-j-invariant ($X(1)$ eğrisi) {lean="none: the statement uses the modular curve and the Riemann sphere as complex manifolds, which Mathlib does not have"}
@def:ell-j-invariant tanımının $j$ fonksiyonu, $j(i) = 1728$, $j(\rho) = 0$ ve $j(\infty) = \infty$ olan biholomorf bir $X(1) \to \mathbb{P}^1$ dönüşümü verir.
:::

::: proof
N5, $j$'nin holomorf ve değişmez olduğunu ispatlar ve $i$ ile $\rho$'daki değerleri bulur. *$j$, $H/\operatorname{PSL}(2, \mathbb{Z})$ üzerinde birebirdir.* $j(\Lambda) = j(\Lambda')$ olsun. $g_2$ değişmezi ancak ve ancak $j = 0$ ise, $g_3$ ise ancak ve ancak $j = 1728$ ise sıfırdır. Demek ki @eq:ell-scaling gereğince $\Lambda'$'yı, iki kafesin $g_2$'si ve $g_3$'ü aynı olacak biçimde ölçekleyebiliriz. $g_2 \neq 0$ ise önce $g_2$'leri eşit yapın. O zaman $j$ uyuştuğundan $g_3^2$ de uyuşur; $c = i$ çarpanı da $g_3$'ün işaretini değiştirir ve $g_2$'yi korur. $g_2 = 0$ ise iki kafes için de $0$'dır ve $g_3$'leri eşit yaparız. @prop:ell-wp-laurent gereğince seri, $a_1 = \frac{g_2}{20}$ ve $a_2 = \frac{g_3}{28}$ ile $\wp(z) = z^{-2} + \sum_{n \geq 1} a_n z^{2n}$'dir. $\wp'' = 6 \wp^2 - \frac{1}{2} g_2$ (@eq:ell-wp-second) içinde $z^{2n - 2}$'nin katsayısı $n \geq 3$ için şunu verir:
$$ \big( 2n (2n - 1) - 12 \big) a_n = 6 \sum_{k = 1}^{n - 2} a_k a_{n - 1 - k} . $$
Demek ki $g_2$ ve $g_3$ bütün $a_n$'leri belirler. İki $\wp$ fonksiyonu $0$ yakınında, dolayısıyla her yerde uyuşur ve kutupları aynıdır. Demek ki ölçeklemeden sonra $\Lambda = \Lambda'$'dır. @prop:ell-similar-lattices gereğince noktalar aynı yörüngededir.

*Sivri uç.* $\infty$'daki haritada $j$ fonksiyonu delinmiş bir $D^*$ diski üzerinde birebirdir. $H/\operatorname{PSL}(2, \mathbb{Z})$'nin, $D^*$'dan uzaktaki açık bir kümesi üzerinde aldığı değerleri orada almaz. @thm:laur-casorati-weierstrass gereğince tekil nokta esaslı değildir. Demek ki $j$ holomorf bir $X(1) \to \mathbb{P}^1$ dönüşümüdür. $j(\infty)$ dışında her değer en çok bir kez alınır ve dal noktası olmayan böyle bir değerin ters görüntülerinin sayısı derecenin söylediği kadardır. Demek ki derece $1$'dir (@thm:brc-degree) ve $j$ biholomorftur. $H$ üzerinde sonludur ve $\infty$ değerini alır, dolayısıyla $j(\infty) = \infty$'dur.
:::

Bu, @thm:ell-uniformization teoreminin ispatsız ifade ettiği şeyi, yani $j$'nin $H$'yi $\mathbb{C}$ üzerine gönderdiğini ve yörüngeleri ayırdığını da ispatlar.

## Cins

::: theorem thm:fuch-genus-formula (Bir modüler eğrinin cinsi) {lean="none: the proof uses the Riemann-Hurwitz formula and the modular curve as a surface, which Mathlib does not have"}
$\Gamma$'nın $\operatorname{PSL}(2, \mathbb{Z})$'deki indeksi sonlu $\mu$ olsun. $\nu_2$ ve $\nu_3$, $H/\Gamma$'nın, mertebesi $2$ ve $3$ olan eliptik noktalardan gelen noktalarının sayıları, $\nu_\infty$ ise $X(\Gamma)$'nın sivri uçlardan gelen noktalarının sayısı olsun. $X(\Gamma)$'nın cinsi şudur:
$$ g = 1 + \frac{\mu}{12} - \frac{\nu_2}{4} - \frac{\nu_3}{3} - \frac{\nu_\infty}{2} . $$ {#eq:fuch-genus}
:::

::: proof
$\pi \colon X(\Gamma) \to X(1)$, $H$'nin birim dönüşümünün verdiği dönüşüm olsun. Haritalar gereğince holomorftur. $z \in H$'nin $\operatorname{PSL}(2, \mathbb{Z})$'deki sabitleyeni aşikâr ise yörüngesi $\Gamma$'nın $\mu$ yörüngesinden oluşur. Demek ki $\pi$'nin derecesi $\mu$'dür. $z$'nin görüntüsünde dallanma indeksi, $z$'nin $\operatorname{PSL}(2, \mathbb{Z})$'deki sabitleyeninin mertebesinin $|\Gamma_z|$'ye oranıdır; bir sivri uçta ise $h$ genişliğidir.

$j = 1728$'in üzerinde indeks $\nu_2$ noktada $1$, bütün ötekilerde $2$'dir. Demek ki orada $\sum (e - 1) = \frac{1}{2} (\mu - \nu_2)$'dir. $j = 0$'ın üzerinde $\nu_3$ noktada $1$, ötekilerde $3$'tür ve $\sum (e - 1) = \frac{2}{3} (\mu - \nu_3)$'tür. $\infty$'un üzerinde toplam $\mu - \nu_\infty$'dur. $X(1)$'in cinsi $0$'dır, dolayısıyla @thm:brc-riemann-hurwitz şunu verir:
$$ 2g - 2 = - 2 \mu + \frac{\mu - \nu_2}{2} + \frac{2 (\mu - \nu_3)}{3} + \mu - \nu_\infty = \frac{\mu}{6} - \frac{\nu_2}{2} - \frac{2 \nu_3}{3} - \nu_\infty . $$
:::

$\Gamma(7)$ için $\mu = 168$'dir ve eliptik nokta yoktur. Grup normaldir ve ancak ve ancak $7 \mid h$ ise $T^h \in \Gamma(7)$'dir. Demek ki her sivri ucun genişliği $7$'dir ve $\nu_\infty = \frac{168}{7} = 24$'tür. Demek ki $X(7)$'nin cinsi $1 + 14 - 12 = 3$'tür. $X(7)$'nin $x^3 y + y^3 z + z^3 x = 0$ Klein kuartiği olduğu bilinir [@klein1879; @elkies1999]. Bunu burada ispatsız ifade ediyoruz; @exr:fuch-klein-modular bir ispata götürür.

$\Gamma_0(N)$ için sayılar sonlu bir kümede sayılabilir. $\mathbb{P}^1(\mathbb{Z}/N)$, $\gcd(c, d, N) = 1$ olan $c, d \in \mathbb{Z}/N$ ikililerinin $(c : d)$ sınıflarının kümesi olsun; burada $\mathbb{Z}/N$'nin $u$ tersinir elemanları için $(uc : ud) = (c : d)$'dir.

::: proposition prop:fuch-x011 ($X_0(N)$ eğrileri) {lean="none: the statement uses the modular curves X0(N) as compact surfaces, which Mathlib does not have"}
1. $M$'yi ikinci satırı $(c : d)$'ye gönderen dönüşüm, $\Gamma_0(N) M$ yan kümelerinden $\mathbb{P}^1(\mathbb{Z}/N)$ üzerine birebir örten bir dönüşüm verir. $\nu_2$ sayısı $(d : -c) = (c : d)$ olan noktaların, $\nu_3$ ise $(d : d - c) = (c : d)$ olan noktaların sayısıdır. $\nu_\infty$ sayısı, $(c : d) \mapsto (c : c + d)$'nin devirlerinin sayısıdır; bu devirlerin uzunlukları genişliklerdir.
2. $N = p$ asal olsun. O zaman $\mu = p + 1$ ve $\nu_\infty = 2$'dir; sivri uçlar, genişliği $1$ olan $\infty$ ve genişliği $p$ olan $0$'dır. $\nu_2$ ve $\nu_3$ sayıları $x^2 + 1 = 0$'ın ve $x^2 - x + 1 = 0$'ın $\mathbb{F}_p$'deki çözümlerinin sayılarıdır.
3. $X_0(11)$ için $\mu = 12$, $\nu_2 = \nu_3 = 0$, $\nu_\infty = 2$ ve cins $1$'dir.
:::

::: proof
1. $M' M^{-1}$'in sol alt elemanı $c'd - d'c$'dir. Bu, $N$ modülünde ancak ve ancak $(c : d) = (c' : d')$ ise $0$'dır. Gerçekten de $0$ olsun, $xc + yd = 1$ olsun ve $u = xc' + yd'$ koyun. O zaman $N$ modülünde $uc = c'$ ve $ud = d'$'dür ve $\gcd(c', d') = 1$ olduğundan $u$ bir tersinir elemandır. Karşıtı açıktır. Her sınıf ortaya çıkar. $c \in \{ 1, \dots, N \}$ ve $\gcd(c, d, N) = 1$ olan $d$ için $k$'yi, $c$'nin hiçbir asal böleni $d + kN$'yi bölmeyecek biçimde seçin. Bu, Çin kalan teoremi gereğince olanaklıdır, çünkü $c$'yi ve $N$'yi bölen asallar $d$'yi bölmez. O zaman $c$ ile $d + kN$ bir matrisin ikinci satırıdır.

$X(\Gamma)$'nın $j = 1728$ üzerindeki noktaları, $Mi$ noktalarının yörüngeleridir. Bunlar, $\Gamma M \mapsto \Gamma M S$ ile, $i$'nin $\{ 1, S \}$ sabitleyeninin $\Gamma M$ yan kümeleri üzerindeki yörüngelerine karşılık gelir. $Mi$ noktası ancak ve ancak $M S M^{-1} \in \Gamma$, yani $\Gamma M S = \Gamma M$ ise $\Gamma$ için eliptiktir. $S$ ile çarpma $(c, d)$ satırını $(d, - c)$'ye taşır. Aynı yolla, $\rho$'yu sabit bırakan ve $(c, d)$'yi $(d, d - c)$'ye taşıyan $ST$'yi kullanırız. $M \infty$ sivri ucu için, $(c, d)$'yi $(c, c + d)$'ye taşıyan $T$'yi kullanırız; genişlik, $\Gamma M T^h = \Gamma M$ olan en küçük $h$'dir.

2. $p + 1$ nokta, $(0 : 1)$ ve $x \in \mathbb{F}_p$ olmak üzere $(1 : x)$'tir. $T$'nin dönüşümü, $M = 1$'in noktası olan $(0 : 1)$'i sabit bırakır ve $x$'i $x + 1$'e taşır; bu, $M = S$'nin $(1 : 0)$ noktasını içeren, $p$ uzunluğunda tek bir devirdir. $S$'nin dönüşümü $x \mapsto - \frac{1}{x}$, $ST$'ninki $x \mapsto \frac{x - 1}{x}$'tir. Bunlar $(0 : 1)$'i $(1 : 0)$'a ve $(1 : 1)$'e taşır.
3. $\mathbb{F}_{11}$'deki kareler $0, 1, 3, 4, 5, 9$'dur. Demek ki $-1 = 10$ bir kare değildir, $x^2 - x + 1$'in $-3 = 8$ diskriminantı da değildir. Cins $1 + 1 - 0 - 0 - 1 = 1$'dir.
:::

@fig:fuch-x011, $F$'nin $12$ kopyasını gösterir.

::: figure fig:fuch-x011 {fig=g6-fuch-x011 width=0.95}
$\Gamma_0(11)$'in, $F$ modüler bölgesinin $12$ görüntüsünden oluşan bir temel bölgesi: $F$ kümesinin kendisi (koyu) ve $-5 \leq k \leq 5$ olmak üzere, gerçek eksene $0$ sivri ucunda ulaşan $S T^k(F)$ kümeleri.
:::

[@cremona1997] gereğince $X_0(11)$ eğrisinin denklemi $y^2 + y = x^3 - x^2 - 10x - 20$'dir. Bunu ispatlamıyoruz.

::: algorithm alg:fuch-genus ($X_0(N)$'nin cinsi)
Girdi: bir $N \geq 1$ tam sayısı.

Çıktı: $\mu$, $\nu_2$, $\nu_3$, $\nu_\infty$ ve $X_0(N)$'nin $g$ cinsi.
1. $\mathbb{P}^1(\mathbb{Z}/N)$'nin $(c : d)$ noktalarını listeleyin. $\mu$ bunların sayısı olsun.
2. $\nu_2$ ve $\nu_3$, $(d : -c) = (c : d)$ olan ve $(d : d - c) = (c : d)$ olan noktaların sayıları olsun.
3. $\nu_\infty$, $(c : d) \mapsto (c : c + d)$'nin devirlerinin sayısı olsun.
4. Bu sayıları ve @eq:fuch-genus ile bulunan $g$'yi döndürün.
:::

::: lean alg:fuch-genus
:::

Algoritma, $N = 1$'den $10$'a kadar ve $12$, $13$, $16$, $18$, $25$ için cinsi $0$; $N = 11$, $14$, $15$, $17$, $19$, $20$, $21$, $24$, $27$, $32$, $36$ ve $49$ için cinsi $1$ bulur. Öteki bütün $N \leq 100$'ler için cins en az $2$'dir; örneğin $N = 37$ için $2$'dir. Sayıların $\mu = N \prod_{p \mid N} (1 + \frac{1}{p})$ gibi kapalı biçimleri vardır [@diamond2005, Bölüm 3]. Testler bunları $N \leq 100$ için programla karşılaştırır.

::: check chk:fuch-quotients
1. $X_0(13)$'ün cinsini elle bulun.
2. Neden $\Gamma(1)$'in $X(1)$'de yalnızca bir sivri ucu vardır ve genişliği nedir?
3. $\Gamma \subset \operatorname{PSL}(2, \mathbb{Z})$'nin indeksi $\mu$ olsun ve eliptik elemanı olmasın. $\mu$'nün $6$ ile bölündüğünü gösterin.
:::
