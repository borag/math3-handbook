---
title: "Çözümler"
source: content/G6-riemann-surfaces/10-fuchsian-groups/solutions.md
source_hash: "924c6faf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fuch-tilings
1. Üç köşe de sonsuzdadır, dolayısıyla alan $\pi$'dir.
2. $4g$ eşit açının toplamı $2 \pi$'dir, dolayısıyla her biri $\frac{\pi}{2g}$'dir. Alan $(4g - 2) \pi - 2 \pi = 2 \pi (2g - 2)$'dir.
3. Alanı $2 \pi - 4 \cdot \frac{\pi}{2} = 0$ olurdu.
:::

::: answer chk:fuch-groups
1. Determinant $1$, iz $3$'tür, dolayısıyla hiperboliktir. Sabit noktalar $z^2 - z - 1 = 0$'ı sağlar, dolayısıyla $\frac{1 \pm \sqrt{5}}{2}$'dir.
2. Yalnızca $\lambda = 1$ için. $T(z) = z + 1$ ve $g(z) = \lambda z$ olsun. O zaman $g^n T g^{-n}$, $z \mapsto z + \lambda^n$'dir. $\lambda \neq 1$ için bu dönüşümler $n \to \infty$ ya da $n \to - \infty$ iken birim dönüşüme yakınsar ve birim dönüşüm değildirler.
3. $z \mapsto z + \frac{1}{n}$ dönüşümleri birim dönüşüme yakınsar.
:::

::: answer chk:fuch-dirichlet
1. $i$'nin görüntüleri $4^n i$'dir. $|z| = 2$ çemberine göre simetri gereğince $i$ ile $4i$'nin orta dikmesi bu çemberdir. Demek ki bölge $\frac{1}{2} \leq |z| \leq 2$'dir.
2. Çembere göre yansıma $z \mapsto 1 + \frac{1}{\bar{z} - 1} = \frac{\bar{z}}{\bar{z} - 1}$'dir. $2i$'yi $\frac{4 + 2i}{5}$'e taşır ve bu, $2i$'nin $z \mapsto \frac{z}{z + 1}$ altındaki görüntüsüdür. Gerekli değildir, çünkü bütün $z \in F$ için $|z - 1| \geq 1$'dir.
3. $S$, $- \frac{5}{2 + i} = -2 + i$ verir ve $T^2$, $i$ verir.
:::

::: answer chk:fuch-polygon
1. Açıların toplamı $2 \pi$ olurdu ve o zaman alan $0$'dır. $m = 2$ için açıların toplamı $\pi$'dir, dolayısıyla her biri $\frac{\pi}{4}$'tür ve alan $\pi$'dir.
2. Bütün $n \geq 3$ için. Koşul, alanın pozitif olması, yani $\frac{2 \pi}{n} < \frac{5 \pi}{7}$ olmasıdır (@exr:fuch-regular-polygon).
3. $2 \pi (1 - \frac{1}{2} - \frac{1}{4} - \frac{1}{5}) = \frac{\pi}{10}$.
:::

::: answer chk:fuch-area
1. $2 \pi (0 + 1 - \frac{1}{2}) = \pi$. $(0; m_1, m_2)$ için formül $- 2 \pi (\frac{1}{m_1} + \frac{1}{m_2}) < 0$ verir.
2. Otomorfizmanın bütün $\neq 1$ kuvvetleri aynı grubu üretir, dolayısıyla bu grup sabit noktasız etki eder. $X \to Y$ bölüm dönüşümü, derecesi $p$ olan bir örtüdür ve @thm:brc-riemann-hurwitz, $h$, $Y$'nin cinsi olmak üzere, $2 = p (2h - 2)$ verir. Demek ki $p (h - 1) = 1$'dir; bu ise olanaksızdır.
3. İndeks $168$'dir, dolayısıyla alan $168 \cdot \frac{\pi}{3} = 56 \pi$'dir.
:::

::: answer chk:fuch-quotients
1. $\mu = 14$ ve $\nu_\infty = 2$'dir. $\mathbb{F}_{13}$'te $5^2 = -1$'dir ve $x^2 - x + 1 = 0$'ın çözümleri $4$ ve $10$'dur. Demek ki $\nu_2 = \nu_3 = 2$ ve $g = 1 + \frac{7}{6} - \frac{1}{2} - \frac{2}{3} - 1 = 0$'dır.
2. $\mathbb{Q} \cup \{ \infty \}$'un her noktası $\infty$'un bir görüntüsüdür. $T \in \Gamma(1)$ olduğundan genişlik $1$'dir.
3. Mertebesi $2$ ve $3$ olan $S$ ve $ST$ elemanları $\mu$ tane $\Gamma M$ yan kümesi üzerinde sağdan etki eder. $S$ ya da $ST$, $\Gamma M$'yi sabit bırakıyorsa $\Gamma$, eliptik $M S M^{-1}$ ya da $M S T M^{-1}$ elemanını içerir. Demek ki $S$'nin bütün yörüngelerinin $2$, $ST$'nin bütün yörüngelerinin $3$ elemanı vardır ve $2 \mid \mu$ ve $3 \mid \mu$'dür.
:::

::: answer chk:fuch-moduli
1. Evet, çünkü $S$, $2i$'yi $\frac{i}{2}$'ye taşır.
2. $6 \cdot 3 - 6 = 12$ gerçek parametre vardır. Yüzey $3 \cdot 3 - 3 = 6$ jeodezik boyunca $2 \cdot 3 - 2 = 4$ pantolona kesilir.
:::

## Alıştırmalar

::: solution exr:fuch-types-examples
$2z$ dönüşümü hiperboliktir ve sabit noktaları $0$ ile $\infty$'dur. $z + 1$ dönüşümü paraboliktir ve sabit noktası $\infty$'dur. $- \frac{1}{z}$ dönüşümünün izi $0$'dır, dolayısıyla eliptiktir ve sabit noktası $i$'dir. Son dönüşümün determinantı $1$, izi $2$'dir. Paraboliktir ve $z = \frac{z}{3z + 1}$, $z^2 = 0$ verir, dolayısıyla sabit noktası $0$'dır.
:::

::: solution exr:fuch-area-examples
@cor:fuch-polygon-area gereğince alanlar $\pi (1 - \frac{1}{2} - \frac{1}{3} - \frac{1}{7}) = \frac{\pi}{42}$, sonra $4 \pi - 6 \cdot \frac{\pi}{2} = \pi$ ve $2 \pi - 0 = 2 \pi$'dir.
:::

::: solution exr:fuch-gamma-zero-two
$p = 2$ ile @prop:fuch-x011 gereğince indeks $3$'tür. $(0 : 1)$, $(1 : 0)$, $(1 : 1)$ satırları $1$, $S$, $ST$ temsilcilerine aittir. $x^2 + 1 = 0$ denkleminin $\mathbb{F}_2$'de yalnız bir çözümü, $1$, vardır, $x^2 - x + 1 = 0$'ın ise çözümü yoktur. Demek ki $\nu_2 = 1$, $\nu_3 = 0$, $\nu_\infty = 2$'dir ve cins $1 + \frac{3}{12} - \frac{1}{4} - 0 - 1 = 0$'dır.
:::

::: solution exr:fuch-signature-examples
1. $u = x^5$ fonksiyonunun derecesi $5 \cdot 2 = 10$'dur ve fonksiyon, grubun yörüngeleri üzerinde sabittir. Demek ki $\mathbb{P}^1$'e giden bölüm dönüşümüdür. $u = 0$'ın üzerinde $e = 5$ olan iki $(0, \pm i)$ noktası, $u = 1$'in üzerinde $e = 2$ olan beş $(\zeta^k, 0)$ noktası, $u = \infty$'un üzerinde ise $e = 10$ olan tek bir nokta vardır. $y^2 = u - 1$ gereğince başka dal noktası yoktur. Demek ki imza $(0; 2, 5, 10)$'dur ve alanı $2 \pi (1 - \frac{1}{2} - \frac{1}{5} - \frac{1}{10}) = \frac{2 \pi}{5}$'tir. Yüzeyin cinsi $2$ ve alanı $4 \pi = 10 \cdot \frac{2 \pi}{5}$'tir.
2. İmzanın alanı $2 \pi (1 - \frac{1}{2} - \frac{1}{3} - \frac{1}{2d}) = 2 \pi \cdot \frac{d - 3}{6d}$'dir. Bunun $6 d^2$ ile çarpımı $2 \pi d (d - 3)$'tür. Eğrinin cinsi $g = \frac{(d - 1)(d - 2)}{2}$'dir, dolayısıyla $2g - 2 = d (d - 3)$'tür ve alanlar uyuşur.
:::

::: solution exr:fuch-abelian
$\Gamma \neq 1$ değişmeli ve $h \neq 1$, $\Gamma$'da olsun. @prop:fuch-hurwitz-area önermesinin ispatı, üç normal biçimde, $h$ ile değişmeli olan bütün elemanları bulur.

1. $h$, sabit noktası $p$ olan bir eliptik elemansa $\Gamma$, $p$'yi sabit bırakır. Demek ki $\Gamma = \Gamma_p$, @thm:fuch-discrete gereğince sonlu ve devirlidir.
2. $h(z) = z \pm 1$ ise $\Gamma$, $z \mapsto z + b$ ötelemelerinden oluşur. $b$ sayıları $\mathbb{R}$'nin ayrık bir alt grubunu oluşturur, dolayısıyla tek bir sayının katlarıdır.
3. $h(z) = \lambda z$ ise $\Gamma$, $\mu > 0$ olan $z \mapsto \mu z$ dönüşümlerinden oluşur. $\log \mu$ sayıları $\mathbb{R}$'nin ayrık bir alt grubunu oluşturur ve $\Gamma$ yine devirlidir.

Simit hiperbolik olsaydı, $\Gamma \cong \pi_1 \cong \mathbb{Z}^2$ olan bir $\Gamma$ Fuchs grubuyla $H/\Gamma$ olurdu (@thm:unfm-quotients). Bu grup değişmelidir ve devirli değildir.
:::

::: solution exr:fuch-reduce-hand
1. $z = \frac{3 + i}{10}$'dur, dolayısıyla $Sz = - \frac{10}{3 + i} = - (3 - i) = - 3 + i$ ve $T^3 S z = i$'dir. Demek ki
$$ M = T^3 S = \begin{pmatrix} 1 & 3 \\ 0 & 1 \end{pmatrix} \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix} = \begin{pmatrix} 3 & -1 \\ 1 & 0 \end{pmatrix} . $$
2. $i$'yi sabit bırakan $2$ mertebeli eleman $S$'dir. Demek ki yanıt şudur:
$$ M^{-1} S M = \begin{pmatrix} 0 & 1 \\ -1 & 3 \end{pmatrix} \begin{pmatrix} -1 & 0 \\ 3 & -1 \end{pmatrix} = \begin{pmatrix} 3 & -1 \\ 10 & -3 \end{pmatrix} . $$
Sabit noktaları $10 z^2 - 6z + 1 = 0$'ı sağlar, dolayısıyla $z = \frac{3 \pm i}{10}$'dur.
:::

::: solution exr:fuch-regular-polygon
1. @cor:fuch-polygon-area gereğince alan $(n - 2) \pi - n \alpha > 0$'dır, dolayısıyla koşul gereklidir. Merkezi $0$ olan düzgün bir çokgen, merkezleri $c \, e^{2 \pi i k/n}$ ve yarıçapı $s = \sqrt{c^2 - 1}$ olan $n$ çemberle sınırlanır. @ex:fuch-octagon örneğindeki gibi $c \sin \frac{\pi}{n} = s \cos \frac{\alpha}{2}$'dir, dolayısıyla
$$ c^2 = \frac{\cos^2 \frac{\alpha}{2}}{\cos^2 \frac{\alpha}{2} - \sin^2 \frac{\pi}{n}} . $$
$0 < \alpha < \frac{(n - 2) \pi}{n}$ olsun. O zaman $\frac{\alpha}{2} < \frac{\pi}{2} - \frac{\pi}{n}$'dir, dolayısıyla $\cos \frac{\alpha}{2} > \sin \frac{\pi}{n}$'dir ve formül $c > 1$ verir. $c \sin \frac{\pi}{n} < s$ olduğundan komşu çemberler kesişir ve $\alpha$ açısıyla kesişirler.
2. $\frac{\alpha}{2} = \frac{\pi}{n}$ ile $c^2 = \cos^2 \frac{\pi}{4g} / \cos \frac{\pi}{2g}$ elde ederiz. Alan $(4g - 2) \pi - 2 \pi = 4 \pi (g - 1)$'dir.
:::

::: solution exr:fuch-prime-level
$\mathbb{F}_p^*$, mertebesi $p - 1$ olan devirli bir grup olduğundan, $x^2 + 1 = 0$ denkleminin $\mathbb{F}_p$'de $p \equiv 1 \bmod 4$ iken iki çözümü vardır, aksi hâlde çözümü yoktur. $x^2 - x + 1 = 0$'ın çözümleri, mertebesi $6$ olan elemanlardır. $p \equiv 1 \bmod 3$ iken iki tanedir, aksi hâlde hiç yoktur. @prop:fuch-x011 gereğince cins $\frac{p + 1}{12} - \frac{\nu_2}{4} - \frac{\nu_3}{3}$'tür. Bu, şunu verir:
$$ g = k - 1 , \quad k , \quad k , \quad k + 1 \qquad \text{sırasıyla şunlar için: } r = 1 , \; 5 , \; 7 , \; 11 . $$
Demek ki ancak ve ancak $p = 13$, $5$ ya da $7$ ise $g = 0$'dır. $p = 11$ için $k = 0$, $r = 11$ ve $g = 1$'dir.
:::

::: solution exr:fuch-level-two
$- I \equiv I \bmod 2$ olduğundan $\Gamma(2)$'nin $\operatorname{PSL}(2, \mathbb{Z})$'deki indeksi, $\operatorname{SL}_2(\mathbb{F}_2)$'nin mertebesi olan $6$'dır. $\Gamma(2)$'deki bir matrisin $a$ ve $d$ elemanları tek sayıdır, dolayısıyla izi çift sayıdır. Eliptik ise iz $0$ ve $d = - a$'dır, dolayısıyla $a^2 + bc = -1$'dir. Ama $a^2 \equiv 1$ ve $bc \equiv 0 \bmod 4$'tür; bu bir çelişkidir. Demek ki $\nu_2 = \nu_3 = 0$'dır. Grup normaldir, $T^2$'yi içerir ve $T$'yi içermez. Demek ki bütün sivri uçların genişliği $2$'dir ve $\frac{6}{2} = 3$ sivri uç vardır. Cins $1 + \frac{6}{12} - \frac{3}{2} = 0$'dır.

Demek ki $X(2) \cong \mathbb{P}^1$'dir (@prop:unfm-list). Bir Möbius dönüşümünden sonra sivri uçlar $0$, $1$ ve $\infty$'dur ve $H/\Gamma(2) \cong \mathbb{C} \setminus \{ 0, 1 \}$'dir. @thm:fuch-discrete teoreminin 2. maddesi gereğince $\Gamma(2)$, $H$ üzerinde bir örtü uzayı etkisiyle etki eder. Demek ki $H \to H/\Gamma(2)$ bir örtü dönüşümüdür ve $H$ basit bağlantılıdır. @thm:unfm-picard teoreminin ispatı böyle bir dönüşüm kullanır.
:::

::: solution exr:fuch-compact-quotient
@thm:fuch-dirichlet teoreminin ispatındaki gibi, $H$'de, görüntüleri $H$'yi örten kapalı bir $K$ diski vardır. $d(z_n, h_n z_n) \to 0$ olan $z_n \in H$ ve $\Gamma$'da $h_n \neq 1$ bulunduğunu varsayalım. $k_n = g_n z_n \in K$ olan $g_n$'yi seçin ve $f_n = g_n h_n g_n^{-1}$ koyun. O zaman $d(k_n, f_n k_n) \to 0$'dır. Demek ki büyük $n$'ler için $f_n k_n$ noktası daha büyük bir kapalı $K'$ diskindedir ve $f_n K' \cap K' \neq \varnothing$'dir. @thm:fuch-discrete gereğince yalnızca sonlu sayıda $f_n$ ortaya çıkar. Bir alt dizi için $f_n = f$ sabittir ve $k_n \to k \in K$'dir. Demek ki $fk = k$ ve $f \neq 1$'dir ve $f$ eliptiktir; alt dizinin $h_n$'leri de öyledir.

1. $\Gamma$ parabolik bir eleman içeriyorsa bunun $h(z) = z \pm 1$ olduğunu varsayabiliriz. $z_n = in$ ve $h_n = h$ koyun. @eq:unfm-cosh gereğince $\cosh d(z_n, h z_n) = 1 + \frac{1}{2 n^2}$'dir, dolayısıyla uzaklıklar $0$'a yakınsar. Demek ki $h$ eliptik olurdu; bu bir çelişkidir.
2. Böyle bir $\delta$ yoksa yukarıdaki gibi $z_n$ ve $h_n$ vardır ve $\Gamma$'nın eliptik bir elemanı vardır.
:::

::: solution exr:fuch-prove-dirichlet
$D_p$ kümesi, $gp \neq p$ olan $\{ d(z, p) \leq d(z, gp) \}$ kümelerinin kesişimidir. Bunlar @lem:fuch-bisector gereğince kapalı ve dışbükeydir. $z \in H$ için $gp$, yörüngenin $z$'ye en yakın bir noktası olsun. Yörüngenin $H$'de yığılma noktası olmadığından böyle bir nokta vardır. O zaman $g^{-1} z \in D_p$'dir.

$g \in \Gamma_p$ için $g D_p = D_{gp} = D_p$'dir. $z$, $D_p$'nin, $gp \neq p$ olan bir $g D_p$'de de bulunan bir iç noktası olsun. O zaman $d(z, p) \leq d(z, gp)$ ve $d(z, gp) \leq d(z, p)$'dir. Demek ki $z$, $p$ ile $gp$'nin orta dikmesi üzerindedir ve $z$'ye yakın, $gp$'ye daha yakın olan noktalar vardır. Bunlar $D_p$'de değildir; bu bir çelişkidir.

$\Gamma_p$ grubu $\frac{2 \pi}{m}$ kadar bir dönme tarafından üretilir. $W$, köşesi $p$ ve açısı $\frac{2 \pi}{m}$ olan kapalı bir dilim olsun. O zaman $D_p \cap W$ bir temel bölgedir. $\Gamma_p$ altındaki görüntüleri $D_p$'yi örter, dolayısıyla bütün görüntüler $H$'yi örter. $D_p \cap W$'nin bir iç noktası $g(D_p \cap W)$'nin de bir iç noktasıysa $g \in \Gamma_p$'dir ve $W$ ile $gW$'nin içleri kesişir, dolayısıyla $g = 1$'dir.
:::

::: solution exr:fuch-finite-index
1. $H/\Gamma'$ bölüm uzayı kompakttır, çünkü $D$, $\Gamma$'nın kompakt bir temel bölgesi olmak üzere, sonlu sayıda $h_i D$ kümesinin görüntüleriyle örtülür. İmzası $(g')$'dür. @thm:fuch-area gereğince
$$ 2g' - 2 = n \Big( 2h - 2 + \sum_{i=1}^r \Big( 1 - \frac{1}{m_i} \Big) \Big) . $$
2. @thm:fuch-quotient teoreminin 1. maddesi gereğince $H \to H/\Gamma$ dönüşümünün, mertebesi $m_i$ olan bir eliptik noktadaki dallanma indeksi $m_i$'dir; $H \to H/\Gamma'$ dönüşümünün indeksi ise her yerde $1$'dir. Demek ki $\pi \colon H/\Gamma' \to H/\Gamma$ dönüşümünün, $i$'inci eliptik noktanın üzerindeki her noktada indeksi $m_i$'dir. Derecesi, @thm:fuch-genus-formula teoreminin ispatındaki gibi, $n$'dir. Demek ki $m_i$, $n$'yi böler ve böyle $\frac{n}{m_i}$ nokta vardır. @thm:brc-riemann-hurwitz şunu verir:
$$ 2g' - 2 = n (2h - 2) + \sum_{i=1}^r \frac{n}{m_i} (m_i - 1) , $$
bu, aynı sayıdır. $\Gamma'$ normal ise mertebesi $n$ olan $\Gamma/\Gamma'$ grubu $H/\Gamma'$ üzerinde etki eder ve bu, @eq:brc-quotient-rh formülüdür.
:::

::: solution exr:fuch-prime-principal
$\operatorname{PSL}(2, \mathbb{Z})$'nin eliptik bir elemanının izi $0$ ya da $\pm 1$'dir. Bir $M \equiv \pm I \bmod p$ matrisinin izi $\pm 2 \bmod p$'dir. $p \geq 5$, $1, 2, 3$ sayılarının hiçbirini bölmediğinden bunlar uyuşmaz ve $\nu_2 = \nu_3 = 0$'dır. Grup normaldir ve $T^h$'yi ancak ve ancak $p \mid h$ ise içerir. Demek ki bütün sivri uçların genişliği $p$'dir ve @ex:fuch-modular-groups içindeki $\mu = \frac{p (p^2 - 1)}{2}$ ile $\nu_\infty = \frac{\mu}{p} = \frac{p^2 - 1}{2}$'dir. Demek ki
$$ g = 1 + \frac{p (p^2 - 1)}{24} - \frac{p^2 - 1}{4} = 1 + \frac{(p^2 - 1)(p - 6)}{24} . $$
Cins $p = 5$ için $0$, $p = 7$ için $3$ ve $p = 11$ için $26$'dır.
:::

::: solution exr:fuch-second-area
1. İmza, $m_1 \leq \dots \leq m_r$ olmak üzere $(g; m_1, \dots, m_r)$'dir. $a = \frac{A}{2 \pi} = 2g - 2 + \sum (1 - \frac{1}{m_i}) > 0$ koyun. $g \geq 1$ ya da $r \geq 5$ ise $a \geq \frac{1}{2}$'dir. $g = 0$ olsun. $r = 4$ ise $m_i$'lerin hepsi birden $2$ olamaz, dolayısıyla $a \geq - 2 + \frac{3}{2} + \frac{2}{3} = \frac{1}{6}$'dır. $r \leq 2$ için imza yoktur. $r = 3$ olsun. $m_1 \geq 3$ ise hepsi birden $3$ olamaz, dolayısıyla $a \geq 1 - \frac{2}{3} - \frac{1}{4} = \frac{1}{12}$'dir. $m_1 = m_2 = 2$ ise sayı $- \frac{1}{m_3} < 0$'dır, dolayısıyla bu ortaya çıkmaz. $m_1 = 2$ ve $m_2 \geq 5$ ise $a \geq 1 - \frac{1}{2} - \frac{2}{5} = \frac{1}{10}$'dur. $m_1 = 2$ ve $m_2 = 4$ ise $m_3 \geq 5$ ve $a \geq \frac{1}{4} - \frac{1}{5} = \frac{1}{20}$'dir. $m_1 = 2$ ve $m_2 = 3$ ise $a = \frac{1}{6} - \frac{1}{m_3}$ ve $m_3 \geq 7$'dir. Bu, $7$ için $\frac{1}{42}$, $8$ için $\frac{1}{24}$ ve $m_3 \geq 9$ için en az $\frac{1}{18}$'dir. Demek ki en küçük değerler $\frac{1}{42}$ ve $\frac{1}{24}$, yani $\frac{\pi}{21}$ ve $\frac{\pi}{12}$ alanlarıdır; bunlar yalnızca $(0; 2, 3, 7)$ ve $(0; 2, 3, 8)$ içindir. İkisi de @prop:fuch-triangle-groups gereğince ortaya çıkar.
2. @prop:fuch-hurwitz-area önermesinin ispatında, $H/N$ kompakt olmak üzere, $\operatorname{Aut}(X) = N/\Gamma$'dır. @thm:fuch-area gereğince $N$'nin alanı $\frac{4 \pi (g - 1)}{|\operatorname{Aut}(X)|} < \frac{4 \pi (g - 1)}{48 (g - 1)} = \frac{\pi}{12}$'dir. Demek ki $\frac{\pi}{21}$'dir ve $|\operatorname{Aut}(X)| = 84 (g - 1)$'dir.
:::

::: solution exr:fuch-klein-modular
1. $\Gamma(7)$ normal olduğundan $\operatorname{PSL}(2, \mathbb{Z})$'nin her elemanı $\Gamma(7)$'nin yörüngelerini permüte eder ve bu, haritalarda holomorftur. Demek ki $G$, $X = X(7)$ üzerinde etki eder. $X(7) \to X(1)$'in derecesi $168$ olduğundan etki aşikâr değildir. $G$ basit olduğundan yalnızca $1$ birim dönüşüm olarak etki eder. $X$, derecesi $2$ olan bir $f$ fonksiyonuyla hipereliptik olsun ve $J \neq 1$, $f$'nin her lifinin iki noktasının yerini değiştiren otomorfizma olsun. @prop:acrv-hyperelliptic-canonical gereğince $h \in \operatorname{Aut}(X)$ için $f \circ h$ fonksiyonu, $f$'nin bir Möbius dönüşümüdür. Demek ki $h$, $f$'nin liflerini permüte eder ve $J$ ile değişmelidir. $J \in G$ ise $G$'nin merkezi $\neq 1$'dir ve $G$ basit değildir. $J \notin G$ ise $G$ ve $J$, mertebesi $336$ olan bir grup üretir. Bu, $84 \cdot 2 = 168$'den çoktur. İkisi de olanaksızdır. Demek ki $X$ hipereliptik değildir. Grup, boyutu $3$ olan $\Omega(X)$ uzayı üzerinde, dolayısıyla kanonik dönüşümün koordinatları üzerinde etki eder.
2. Şu sağlanır:
$$ B A B^{-1} = \begin{pmatrix} 3 & 0 \\ 0 & 5 \end{pmatrix} \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} \begin{pmatrix} 5 & 0 \\ 0 & 3 \end{pmatrix} = \begin{pmatrix} 15 & 9 \\ 0 & 15 \end{pmatrix} = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix} = A^2 . $$
Aynısı doğrusal dönüşümler için de geçerlidir. Ayrıca $A^7 = 1$ ve $3^3 = 27 = -1$'dir, dolayısıyla $G$'de $B^3 = 1$'dir. Doğrusal dönüşüm olarak $A \neq 1$ ve $A^7 = 1$ olduğundan $A$, $\zeta \neq 1$, $\zeta^7 = 1$ olan bir $\zeta$ özdeğeriyle köşegenleştirilebilir. $x$ bir özvektör, $y = Bx$ ve $z = By$ olsun, dolayısıyla $Bz = x$'tir. $A^2 B x = B A x = \zeta B x$'ten $A y = \zeta^4 y$ elde ederiz, çünkü $A$, $A^2$'nin bir kuvvetidir: $A = (A^2)^4$. Aynı yolla $A z = \zeta^{16} z = \zeta^2 z$'dir. Üç özdeğer birbirinden farklıdır, dolayısıyla $x, y, z$ bir tabandır.
3. $h \in G$ için $F \circ h$ formu da $X$ üzerinde sıfırdır, dolayısıyla bir $\chi \colon G \to \mathbb{C}^*$ homomorfizmasıyla $F \circ h = \chi(h) F$'dir. $G$ basit olduğundan ve değişmeli olmadığından $\chi = 1$'dir. Demek ki $F$, $A$ ve $B$ altında değişmezdir. $A$ dönüşümü $x^a y^b z^c$'yi $\zeta^{a + 4b + 2c}$ ile çarpar. Derecesi $4$ olan $15$ tek terimli, $B$ altında beş yörünge oluşturur. $x^4$, $x^3 y$, $x^3 z$, $x^2 y^2$, $x^2 y z$ temsilcileri için üs $4$, $7$, $5$, $10$, $8$'dir ve $B$ onu $7$ modülünde bir tersinir elemanla çarpar. Demek ki $A$ altında yalnızca $x^3 y$, $y^3 z$, $z^3 x$ değişmezdir. $B$ altındaki değişmezlik gereğince katsayıları aynıdır. Demek ki $F = c \, (x^3 y + y^3 z + z^3 x)$'tir ve $X(7)$ Klein kuartiğidir.
:::

::: solution exr:fuch-pants
1. Jeodezik sanal eksen olsun ve parça $i$'den $e^t i$'ye gitsin. $i$'deki dikme birim çemberdir. $L$ jeodeziği ona, $i$'den sağa doğru $a > 0$ uzaklıkta diktir. Bir jeodeziğin iki farklı dikmesi kesişmez, çünkü iki dik açısı olan bir üçgenin alanı pozitif değildir. Demek ki $L$ eksenle kesişmez. $z \mapsto 1/\bar{z}$ evirmesi $L$'yi korur, dolayısıyla bir $r > 0$ ile $L$'nin uçları $e^{-r}$ ve $e^r$'dir. Aynı yolla $M$'nin uçları $e^{t - r'}$ ve $e^{t + r'}$'dür. $t > t_0 = r + r'$ olsun. $w(z) = \frac{z - e^r}{z - e^{-r}}$ dönüşümü $L$'yi sanal eksene, $M$'yi ise uçları $0 < u < v$ olan bir yarım çembere taşır. $|w| = \sqrt{uv}$ çemberi ikisine de diktir. $M$'yi, $\mathbb{R}$ ile açısı $\varphi$ olan bir noktada keser; burada $\cos \varphi = \frac{2 \sqrt{uv}}{u + v}$'dir. Ortak dikmenin uzunluğu şudur:
$$ \delta(t) = \int_\varphi^{\pi/2} \frac{d \theta}{\sin \theta} = \operatorname{artanh} \frac{2 \sqrt{uv}}{u + v} . $$
Bu, $t$'ye göre süreklidir. $t \to t_0$ iken $u \to 0$'dır ve $v$'nin pozitif bir limiti vardır, dolayısıyla $\delta \to 0$'dır. $t \to \infty$ iken $u$ ve $v$'nin ikisi de $1$'e yakınsar, dolayısıyla $\delta \to \infty$ olur. Demek ki bir $t$ için $\delta(t) = c$'dir.

   Bu $N$ ortak dikmesi öteki iki dikmeyle kesişmez, çünkü bunların her biri $N$ gibi $L$'ye ya da $M$'ye diktir ve $N$'den farklıdır. $N$'nin bir ucu $M$'nin uçlarının arasındadır. Demek ki $N$ birim çemberin dışında ve aynı yolla $|z| = e^t$'nin içindedir. Demek ki altı jeodezik, açıları dik olan bir altıgeni sınırlar.
2. Altıgeni ve ayna görüntüsünü alın ve $a, b, c$ olmayan üç kenar boyunca yapıştırın. Altı köşenin her birinde iki dik açı bir doğru açı oluşturur. Demek ki sınır, uzunlukları $2a, 2b, 2c$ olan üç kapalı jeodezikten oluşur. Böyle iki pantolonu, uzunluğu aynı olan eğriler boyunca yapıştırın. Her noktanın çevresinde parçalar $H$'nin bir diskini oluşturur: bir kenarda iki yarım disk, bir köşede ise dört dik açı ya da iki dik açı ve bir yarım disk. Bu haritaların değişimleri $H$'nin yönü koruyan izometrileridir, dolayısıyla holomorftur. Demek ki $X$ sonucu, haritalarda $m_H$ olan bir $m$ metriğiyle kompakt bir Riemann yüzeyidir. Köşeler köşelerle buluşsun diye burulmasız yapıştırın. $6$ köşe, $12$ ayrıt ve $4$ yüz vardır. Demek ki $2 - 2g = -2$ ve $g = 2$'dir.

   $m$ metriği, $X$'in $m_X = \lambda |dz|$ hiperbolik metriğidir. $m = e^u m_X$ yazın. İkisinin de eğriliği $-1$'dir, dolayısıyla @eq:unfm-curvature gereğince $\Delta u = \lambda^2 (e^{2u} - 1)$'dir. $u$'nun bir maksimumunda $\Delta u \leq 0$'dır, dolayısıyla orada $u \leq 0$'dır; bir minimumda ise $u \geq 0$'dır. Demek ki $u = 0$'dır.
3. $X = H/\Gamma$ olsun. $X$'in, uzunluğu $l$ olan kapalı bir jeodeziği, $H$'nin, üzerinde bir $g \in \Gamma$'nın $l$ kadar öteleme olarak etki ettiği bir jeodeziğine yükselir. Demek ki $g$, $z \mapsto e^l z$'ye eşleniktir ve $|\operatorname{tr} g| = 2 \cosh \frac{l}{2}$'dir. $\Gamma$ sayılabilir olduğundan $X$ üzerinde yalnızca sayılabilir sayıda uzunluk ortaya çıkar. @thm:unfm-quotients gereğince biholomorf yüzeylerin uzunlukları aynıdır. Biholomorf dönüşümler farkıyla, cinsi $2$ olan yalnızca sayılabilir sayıda yüzey olsaydı hepsinin üzerinde yalnızca sayılabilir sayıda uzunluk ortaya çıkardı. Ama madde 2 gereğince her $2a > 0$ sayısı ortaya çıkar.
:::

::: solution exr:fuch-compute
1. $N = 1$'den $10$'a kadar ve $12$, $13$, $16$, $18$, $25$ için cins $0$'dır. $11$, $14$, $15$, $17$, $19$, $20$, $21$, $24$, $27$, $32$, $36$, $49$ için $1$'dir. $22$, $23$, $26$, $28$, $29$, $31$, $37$, $50$ için $2$'dir. $30$, $33$, $34$, $35$, $39$, $40$, $41$, $43$, $45$, $48$ için $3$'tür. $38$, $44$, $47$ için $4$, $42$, $46$ için ise $5$'tir.
2. Paketin `TestGenusFormulas` testi bu karşılaştırmayı $N \leq 100$ için yapar ve bütün sayılar uyuşur. Örneğin $N = 50 = 2 \cdot 25$, $\mu = 50 \cdot \frac{3}{2} \cdot \frac{6}{5} = 90$ verir. $x^2 = -1$'in çözümleri $7$ ve $43$'tür, dolayısıyla $\nu_2 = 2$'dir. $2$ modülünde $x^2 - x + 1 = 0$'ın çözümü yoktur, dolayısıyla $\nu_3 = 0$'dır. $1, 2, 5, 10, 25, 50$ bölenleri $\nu_\infty = 1 + 1 + 4 + 4 + 1 + 1 = 12$ verir. Cins $1 + \frac{90}{12} - \frac{2}{4} - 6 = 2$'dir.
:::

::: solution exr:fuch-lean
$|x| \leq \frac{1}{2}$ ve $x^2 + y^2 \geq 1$ ise $y^2 \geq 1 - x^2 \geq \frac{3}{4}$'tür. İki koşul `ModularGroup.fd`'nin iki parçasıdır.

```lean
import Mathlib.NumberTheory.Modular

open scoped MatrixGroups
open UpperHalfPlane

example (z : ℍ) : ∃ g : SL(2, ℤ), g • z ∈ ModularGroup.fd := by
  exact ModularGroup.exists_smul_mem_fd z

example (z : ℍ) (hz : z ∈ ModularGroup.fd) : 3 / 4 ≤ z.im ^ 2 := by
  have h1 : 1 ≤ Complex.normSq (z : ℂ) := hz.1
  have h2 : |z.re| ≤ 1 / 2 := hz.2
  have h3 := abs_le.mp h2
  rw [Complex.normSq_apply] at h1
  simp only [UpperHalfPlane.coe_re, UpperHalfPlane.coe_im] at h1
  nlinarith [h3.1, h3.2]
```
:::
