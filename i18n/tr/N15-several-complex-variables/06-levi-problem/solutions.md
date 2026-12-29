---
title: "Çözümler"
source: content/N15-several-complex-variables/06-levi-problem/solutions.md
source_hash: "e943531f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lvpb-opening
1. $\frac{1}{z - p}$ fonksiyonu. $\mathbb{C} \setminus \{ p \}$ üzerinde holomorftur ve $p \notin \Omega$'dır, dolayısıyla bütün $\Omega$ üzerinde bir fonksiyondur.
2. $\chi$'nin sabit olduğu yerlerde, yani $p$ yakınında ve $\chi$'nin desteğinin dışında 0'dır. $\bar\partial\chi$'nin desteği $p$'yi çevreler, dolayısıyla $\partial\Omega$ ile kesişir. Genel olarak $\Omega$'nın kompakt bir alt kümesi değildir.
:::

::: answer chk:lvpb-separate
1. 3\. adımda. Kutup olmadan $u(a)$'yı bilmeyiz. Demek ki $F(a) = 1 - u(a)$'nın 1 olması gerekmez ve 0 olabilirdi.
2. Sağ tarafta, $a$ yakınında 0 olan $\lvert \bar\partial\chi \rvert^2$ çarpanı vardır. Onun $S$ desteği üzerinde $\lvert z - a \rvert^{-2n}$ fonksiyonu sınırlıdır.
3. $\hat K_\Omega$ örtüsü kapalı birim disktir ve 0'ı içerir. $\Omega' = \mathbb{C} \setminus \{ 0 \}$ ve $a = 0.1$ alın. $z$ ve $1/z$ fonksiyonları, $K$'nin $\Omega'$'deki örtüsünün $K$ olduğunu gösterir, dolayısıyla lemma $a$'ya uygulanır.
:::

::: answer chk:lvpb-theorem
1. $V$ ve $W$'nin @def:dhol-domain tanımındaki gibi olduğunu varsayın ve $C$ ile $p \in V \cap \partial C$'yi @lem:dhol-boundary lemmasından alın. $\frac{1}{z - p}$ fonksiyonu $C$ üzerinde $p$ yakınında sınırlı değildir, dolayısıyla $V$'ye genişlemesi yoktur.
2. Hayır. Bu, $v = - \log(1 + \lvert z \rvert^2)$ ile $\lvert w \rvert < e^{-v(z)}$ kümesidir. $-v$ fonksiyonu kesin alt harmoniktir, dolayısıyla $v$ alt harmonik değildir.
3. @prop:plsh-narasimhan gereğince $p$'nin, $\Omega \cap U$ dışbükey bir kümeye biholomorf olacak biçimde bir $U$ komşuluğu vardır. Demek ki $\Omega \cap U$ bir holomorfluk bölgesidir. @thm:lvpb-levi gereğince, öteki sınır noktaları zayıf olsa bile, bütün $\Omega$ da bir holomorfluk bölgesidir.
:::

::: answer chk:lvpb-consequences
1. Evet, @prop:dhol-operations önermesinin 2. maddesi gereğince. Bu Bölüm 3'tendir ve bu bölümden hiçbir şeye ihtiyacımız yoktur.
2. $U$, $p$'nin bir komşuluğu olsun. @cor:hart-isolated sonucunun 2. maddesi gereğince $\mathcal{O}(\Omega \cap U)$'daki her fonksiyon $p$'ye genişler, dolayısıyla $p$ yakınında sınırlıdır. Demek ki yeni varsayım $p$'de sağlanmaz. Bu, $\Omega$'nın bir holomorfluk bölgesi olmamasıyla uyuşur.
3. Her $k$ için $\{ (z, 0) : \lvert z \rvert \le 1 \}$ diskidir. $K$ üzerinde $w$ fonksiyonu 0'dır ve $z$'nin mutlak değeri 1'dir, dolayısıyla örtü diskin içindedir. Disk $\Omega_k$'nin içindedir ve onun üzerindeki maksimum ilkesi öteki kapsamayı verir. Örtü $k$'ye bağlı değildir.
:::

::: answer chk:lvpb-runge
1. Evet, $z$ ve $1/z$ fonksiyonları nedeniyle. Teorem, $f$'nin $K$ üzerinde, $\mathbb{C} \setminus \{ 0 \}$ üzerinde holomorf olan fonksiyonların düzgün limiti olduğunu söyler. Burada $f$'nin 0'daki Taylor serisinin kısmi toplamları böyle fonksiyonlardır.
2. $\bar\partial(\chi f) = f \, \bar\partial\chi$ için, $\chi$'nin desteği üzerinde $\bar\partial f = 0$ olmasına ihtiyacımız var ve bu destek, $U$'nun $\{ p \le 0 \}$'ı içeren kompakt bir alt kümesidir.
3. Evet. @thm:hsev-taylor gereğince 0'daki Taylor serisinin kısmi toplamları $\Omega_1$'in her kompakt alt kümesi üzerinde düzgün yakınsar ve bunlar polinomdur.
:::

::: answer chk:lvpb-cousin
1. $g$ formunun $1/z_n$ çarpanı vardır. Yalnızca $E_1$ üzerinde $\chi = 1$ ise $\bar\partial\chi / z_n$'nin $E_1$ yakınında sınırlı ya da pürüzsüz olması gerekmez. $E_1$ yakınında $\chi = 1$ ise orada $g = 0$'dır.
2. Mittag-Leffler teoremi. $a_j$'ler kutuplar, yani yığılma noktası olmayan bir küme, $q_j$ de $a_j$'deki esas kısım olsun. $U_j$, $a_j$ dışındaki bütün kutupların $\mathbb{C}$'den çıkarılmasıyla kalan küme ve $U_j$ üzerinde $m_j = q_j$ olsun.
3. Ağırlık $\lvert (z, w) \rvert^{-6}$'dır. @lem:lvpb-jet gereğince fonksiyon ve birinci türevleri başlangıç noktasında 0 olmalıdır; @eq:lvpb-jet-sum bunun yeterli olduğunu gösterir. Demek ki integral yalnızca $zw$ ve $w^2$ için sonludur.
4. $g$ formu her $a_j$'nin yakınında 0'dır ve kompakt kümede yalnızca sonlu sayıda $a_j$ vardır. Bu komşulukların dışında $e^{-\psi}$ süreklidir.
:::

::: answer chk:lvpb-cousin-two
1. $\beta_i$ fonksiyonu yalnızca süreklidir. Demek ki $\bar\partial\beta_i$ bir distribüsyondur, pürüzsüz bir form olması gerekmez ve @thm:dbar-smooth teoreminin 2. maddesi uygulanamaz.
2. İki parça birlikte alındığında $w - z - 1$ fonksiyonu bir çözümdür. Onun $n_h$ sayısı $\theta = \frac{2\pi}3$'te 1 artar, $\theta = \frac{4\pi}3$'te 1 azalır. Tam bir turdan sonra yeniden ilk değerini alır.
3. $f = z - \frac32$.
:::

::: answer chk:lvpb-limits
1. $j$. türevde, $k$ numaralı terim $\lvert z \rvert \le 1$ için en çok $2^{jk} 2^{-k^2}$'dir. $k$ üzerinden toplam yakınsar, dolayısıyla türevi alınmış seri düzgün yakınsar.
2. $- \log d_{\Omega_k}$'li adım. Sınıra uzaklık $\mathbb{C}^n$'nin normuyla tanımlanır ve bölgeler tek bir $\mathbb{C}^n$ uzayının içinde olmalıdır.
3. Burada $q = 0$'dır ve $g_1 \ne 0$ olan yerde $h_1 = f/g_1$'dir. Teorem şunu söyler: $\int \lvert f/g_1 \rvert^2 e^{-\psi}$ sonluysa $f/g_1$, $g_1$'in sıfırlarının üzerine holomorf olarak genişler.
:::

::: solution exr:lvpb-five
1. Evet. $B$ ile, $\mathbb{C} \setminus \{ 0 \}$'ın $z$ altındaki ters görüntüsünün kesişimidir. @prop:dhol-operations önermesinin 1., 2. ve 4. maddelerini kullanın.
2. Hayır. @cor:hart-isolated sonucunun 2. maddesi gereğince her holomorf fonksiyon $B$'ye genişler.
3. Evet. $\Delta$'nın $w e^{-z}$ altındaki ters görüntüsüdür. @prop:plsh-hartogs-domain önermesini $v = - \operatorname{Re} z$ ile de kullanabiliriz.
4. Hayır. @cor:hart-isolated sonucunun 1. maddesi gereğince her holomorf fonksiyon 2 yarıçaplı yuvara genişler.
5. Hayır. Bu bir tam Reinhardt bölgesidir ve logaritma altındaki görüntüsü $\{ s < 0 \text{ ya da } t < 0 \}$'dır. Bu küme $(2, -1)$'i ve $(-1, 2)$'yi içerir, ama orta nokta olan $(\frac12, \frac12)$'yi içermez. @thm:dhol-reinhardt teoremini kullanın.
:::

::: solution exr:lvpb-ball-point
$\ell(z) = \lvert a \rvert^{-2} \sum_j z_j \bar a_j$ olsun. O zaman $\ell(a) = 1$'dir ve Cauchy-Schwarz eşitsizliği gereğince $K$ üzerinde $\lvert \ell \rvert \le 1/\lvert a \rvert$'dır. Demek ki $F = \ell^m$, $K$ üzerinde $\lvert F \rvert \le \lvert a \rvert^{-m}$'yi sağlar ve $m$'yi büyük alırız.

$\lvert a \rvert = 2$ için $2^{-m} \le 0.001$ gerekir. $2^{-9} \approx 0.00195$ ve $2^{-10} \approx 0.00098$ olduğundan derece $m = 10$'dur.
:::

::: solution exr:lvpb-integer-poles
$U_n = \mathbb{C} \setminus \{ k \in \mathbb{Z} : k \ne n \}$ ve $U_n$ üzerinde $m_n = \frac{1}{z - n}$ olsun. Bu kümeler açıktır ve $\mathbb{C}$'yi örter. $n \ne k$ için $U_n \cap U_k$ kümesi hiçbir tam sayı içermez, dolayısıyla $m_n - m_k$ orada holomorftur.

Bir çözüm $\pi \cot \pi z = \pi \cos \pi z / \sin \pi z$'dir. Kutupları tam sayılardır ve $n$ yakınında oran, $\frac{1}{z - n}$ ile holomorf bir fonksiyonun toplamıdır, çünkü $\sin \pi z = (-1)^n \pi (z - n) + \cdots$ ve, doğrusal terim olmadan, $\cos \pi z = (-1)^n + \cdots$'dır.

İki çözümün farkı her $U_n$ üzerinde holomorftur, dolayısıyla bir tam fonksiyondur. Bütün çözümler, $h$ bir tam fonksiyon olmak üzere, $\pi \cot \pi z + h$'dir.
:::

::: solution exr:lvpb-plane-pairs
1. Evet, 0'daki Taylor serisinin kısmi toplamlarıyla.
2. Evet, 0'daki Laurent serisinin kısmi toplamlarıyla. Bunlar $\mathbb{C} \setminus \{ 0 \}$ üzerinde holomorftur ve dairesel halkanın kompakt alt kümeleri üzerinde düzgün yakınsar.
3. Hayır. $f = \frac1z$ ve $K = \{ \lvert z \rvert = \frac32 \}$ olsun. $\{ \lvert z \rvert < 2 \}$ üzerinde holomorf bir $F$ için $F$'nin $K$ üzerindeki integrali 0'dır, $f$'nin integrali ise $2\pi i$'dir. $K$'nin uzunluğu $3\pi$'dir, dolayısıyla $\max_K \lvert F - f \rvert \ge \frac23$'tür.
:::

::: solution exr:lvpb-convex-hull
Polinomlar $\mathcal{O}(\Omega)$'da fonksiyonlardır, dolayısıyla $\hat K_\Omega \subseteq \hat K$'dir.

$L$, $K$'nin kapalı dışbükey örtüsü olsun. Kompakttır, $\Omega$'nın içindedir ve Kısım 3.8 gereğince polinomlara göre dışbükeydir. Demek ki $\hat K \subseteq \hat L = L \subset \Omega$'dır. $a \in \hat K$ ve $f \in \mathcal{O}(\Omega)$ olsun. Oka-Weil teoremi gereğince $L$ üzerinde düzgün olarak $P_j \to f$ olan polinomlar vardır. $\lvert P_j(a) \rvert \le \max_K \lvert P_j \rvert$'den limitte $\lvert f(a) \rvert \le \max_K \lvert f \rvert$ elde ederiz. Demek ki $a \in \hat K_\Omega$'dır.
:::

::: solution exr:lvpb-two-functions
Payda hiç sıfır olmadığından $\phi_j$ fonksiyonları pürüzsüzdür ve $\phi_1 f_1 + \phi_2 f_2 = 1$'dir. Her $u$ fonksiyonu için $a_1 = \phi_1 - u f_2$ ve $a_2 = \phi_2 + u f_1$ fonksiyonları $a_1 f_1 + a_2 f_2 = 1$'i sağlar. Şu eşitlikler geçerliyse holomorfturlar:
$$ f_2 \, \bar\partial u = \bar\partial \phi_1 \qquad \text{ve} \qquad f_1 \, \bar\partial u = - \bar\partial \phi_2 . $$

$\theta = \phi_2 \, \bar\partial\phi_1 - \phi_1 \, \bar\partial\phi_2$ olsun. $\phi_1 f_1 + \phi_2 f_2 = 1$'den $f_1 \, \bar\partial\phi_1 + f_2 \, \bar\partial\phi_2 = 0$ elde ederiz. Demek ki şu geçerlidir:
$$ f_2 \, \theta = \phi_2 f_2 \, \bar\partial\phi_1 + \phi_1 f_1 \, \bar\partial\phi_1 = \bar\partial\phi_1 , \qquad f_1 \, \theta = - \phi_2 f_2 \, \bar\partial\phi_2 - \phi_1 f_1 \, \bar\partial\phi_2 = - \bar\partial\phi_2 . $$

Birinci denklem $f_2 \, \bar\partial\theta = 0$'ı, ikincisi $f_1 \, \bar\partial\theta = 0$'ı verir. $f_1$ ile $f_2$'nin ortak sıfırı olmadığından $\bar\partial\theta = 0$'dır. @thm:dbar-smooth teoreminin 2. maddesi gereğince $\bar\partial u = \theta$ olan pürüzsüz bir $u$ vardır.
:::

::: solution exr:lvpb-two-sets
$f_1, \ldots, f_k, g_1, \ldots, g_l$ fonksiyonlarının ortak sıfırı yoktur. @exr:lvpb-more-functions gereğince $\sum_j a_j f_j + \sum_j b_j g_j = 1$ olan $a_j, b_j \in \mathcal{O}(\Omega)$ vardır. $F = \sum_j a_j f_j$ olsun. $Z$ üzerinde bütün $f_j$'ler 0'dır, dolayısıyla $F = 0$'dır. $Z'$ üzerinde bütün $g_j$'ler 0'dır, dolayısıyla $F = 1$'dir.
:::

::: solution exr:lvpb-two-balls
Kümelerden biri boşsa öteki dışbükeydir ve Kısım 3.8 gereğince ispat biter. Ayrık, kompakt ve dışbükey iki kümeyi gerçek bir hiperdüzlem ayırır. Demek ki $K_1$ üzerinde $\operatorname{Re} \ell < c$ ve $K_2$ üzerinde $\operatorname{Re} \ell > c$ olan karmaşık doğrusal bir $\ell$ fonksiyonu ve bir $c \in \mathbb{R}$ vardır. $L_j = \ell(K_j)$ kümeleri kompakt ve dışbükeydir ve ayrıktır.

*Düzlemdeki küme.* $L = L_1 \cup L_2$'nin tümleyeni bağlantılıdır. $L_1$'in dışında olan ve $\operatorname{Re} \zeta \le c$'yi sağlayan her noktadan, $L_1$ ile kesişmeyen bir doğru geçer. Bu doğru boyunca, $\operatorname{Re} \zeta$'nın büyümediği bir yönde sonsuza gideriz ve $L$ ile karşılaşmayız. Aynısı öteki tarafta da doğrudur ve büyük bir diskin dışında her şey bağlantılıdır. @cor:lvpb-runge-plane gereğince $L$ polinomlara göre dışbükeydir.

*Örtü.* $K = K_1 \cup K_2$ ve $a \in \hat K$ olsun. Tek değişkenli her $q$ polinomu için $q \circ \ell$ bir polinomdur. Demek ki $\ell(a) \in \hat L = L$'dir; diyelim ki $\ell(a) \in L_1$ olsun. $a \notin K_1$ olduğunu varsayalım. $K_1$ polinomlara göre dışbükey olduğundan, $P(a)$'ya böldükten ve bir kuvvet aldıktan sonra, $P(a) = 1$ olan ve $K_1$ üzerinde $\lvert P \rvert \le \frac14$'ü sağlayan bir $P$ polinomu vardır. $M = \max_{K_2} \lvert P \rvert$ olsun.

$L_1$ yakınında 1, $L_2$ yakınında 0 olan fonksiyon $L$ yakınında holomorftur. Demek ki @cor:lvpb-runge-plane gereğince $L_1$ üzerinde $\lvert q - 1 \rvert \le \eta$'yı ve $L_2$ üzerinde $\lvert q \rvert \le \eta$'yı sağlayan bir $q$ polinomu vardır; burada $\eta > 0$ istediğimiz kadar küçüktür. $F = P \cdot (q \circ \ell)$ için $\lvert F(a) \rvert \ge 1 - \eta$'dır, ama $K_1$ üzerinde $\lvert F \rvert \le \frac14 (1 + \eta)$ ve $K_2$ üzerinde $\lvert F \rvert \le M \eta$'dır. Küçük $\eta$ için bu, $a \in \hat K$ ile çelişir. Demek ki $a \in K_1$'dir.
:::

::: solution exr:lvpb-cousin-ball
$\Omega$'dan $\mathbb{R}^{2n}$'ye bir homeomorfizma, açık örtüyü ve sürekli $g_{ij}$ fonksiyonlarını $\mathbb{R}^{2n}$'ye taşır. Yuvar için $z \mapsto z/(1 - \lvert z \rvert)$ alabiliriz. $X \subseteq \mathbb{R}^{2n}$ üzerinde bir *çözüm*, $c_i = g_{ij} c_j$ olan sürekli $c_i \colon U_i \cap X \to \mathbb{C} \setminus \{ 0 \}$ fonksiyonlarının bir ailesidir.

1. Bir $Q \subseteq U_k$ kutusu üzerinde $c_i = g_{ik}$ alın. O zaman $c_i = g_{ij} \, g_{jk} = g_{ij} c_j$'dir.
2. Hiperdüzlem $Q$'yu, ortak yüzleri $E$ olan $Q'$ ve $Q''$ kutularına kessin ve $c'$ ile $c''$ bunların üzerindeki çözümler olsun. $U_i \cap E$ üzerinde $c_i'/c_i''$ oranı $i$'ye bağlı değildir, dolayısıyla tek bir sürekli $r \colon E \to \mathbb{C} \setminus \{ 0 \}$ fonksiyonudur. @lem:lvpb-log gereğince, $\gamma$, $E$ üzerinde sürekli olmak üzere, $r = e^\gamma$'dır. $\pi \colon Q'' \to E$ ortogonal izdüşüm olsun ve $c_i''$ yerine $c_i'' \, e^{\gamma \circ \pi}$ koyun. Bu yine $Q''$ üzerinde bir çözümdür ve $E$ üzerinde $c'$ ile uyuşur. İkisi birlikte $Q$ üzerinde bir çözümdür; $Q'$ ve $Q''$ kapalı olduğu için süreklidir. Şimdi $[-m, m]^{2n}$'yi, her biri bir $U_k$'nin içinde olacak biçimde küçük eşit küplere kesin. Lebesgue örtü lemması gereğince bu olanaklıdır. Küpleri sıralara, sıraları katmanlara birleştirin ve böyle devam edin; her adımda bir ortak yüz vardır.
3. $c^m$, $Q_m = [-m, m]^{2n}$ üzerinde bir çözüm olsun. $Q_m$ üzerinde $c_i^m / c_i^{m+1}$ oranı tek bir sürekli $e^\gamma$ fonksiyonudur ve $\gamma$, $Q_m$ üzerinde süreklidir. $\pi \colon Q_{m+1} \to Q_m$ en yakın noktaya giden dönüşüm olsun; bu dönüşüm süreklidir. $c_i^{m+1}$ yerine $c_i^{m+1} e^{\gamma \circ \pi}$ koyun. O zaman bu, $c^m$'yi genişletir. Bunu $m = 1, 2, \ldots$ için yapar ve $\mathbb{R}^{2n}$ üzerinde bir çözüm elde ederiz.

Demek ki problem sürekli fonksiyonlarla çözülebilir ve @thm:lvpb-cousin-two holomorf bir çözüm verir.
:::

::: solution exr:lvpb-logarithm
$a \in \Omega$'yı ve $e^{h_0} = f(a)$ olan bir $h_0$'ı sabitleyelim. $z \in \Omega$ için $\gamma$, $\Omega$'da $a$'dan $z$'ye giden bir yol olsun. $[0, 1]$ üzerinde @lem:lvpb-log gereğince $e^\beta = f \circ \gamma$ ve $\beta(0) = h_0$ olan tam olarak bir sürekli $\beta$ vardır. $h(z) = \beta(1)$ olsun.

*Yolun seçimi.* $\gamma_1$, $a$'dan $z$'ye giden ikinci bir yol olsun. Varsayım gereğince $\gamma$ ile ters yönde alınan $\gamma_1$'den oluşan kapalı eğri sabit bir eğriye homotoptur ve bu yüzden $\gamma$ ile $\gamma_1$, uç noktaları sabit kalarak homotoptur. $H \colon [0, 1]^2 \to \Omega$ böyle bir homotopi olsun; $s$ onun parametresi, $t$ ise yolların parametresidir. Lemma gereğince sürekli bir $B$ ile $f \circ H = e^B$ ve $B(0, 0) = h_0$'dır. $t = 0$ için ve $t = 1$ için $f \circ H$ fonksiyonu $s$'ye bağlı değildir, dolayısıyla $B(s, 0)$ ve $B(s, 1)$, $s$'ye göre sabittir. Demek ki iki yol da aynı $h(z)$'yi verir.

*Holomorfluk.* Merkezi $z_0$ olan bir $B_0 \subseteq \Omega$ yuvarı üzerinde, $z_0$'a giden bir yolu ve ardından bir doğru parçasını kullanırız. Demek ki $B_0$ üzerinde $h$ fonksiyonu, $f$'nin $z_0$'daki değeri $h(z_0)$ olan sürekli logaritmasıdır. Her noktanın yakınında $f$'nin holomorf bir logaritması vardır ve bunun $h$'den farkı bir sabittir. Demek ki $h \in \mathcal{O}(\Omega)$ ve $e^h = f$'dir.

$\Omega$'nın sözde dışbükey olduğunu kullanmadık.
:::

::: solution exr:lvpb-arc
1. $K_\alpha$ üzerinde $\lvert z \rvert = 1$'dir, dolayısıyla $\lvert \frac1z - P(z) \rvert = \lvert 1 - z P(z) \rvert$'dir. Derecesi en çok $m$ olan her $P$ için $\lvert 1 - z P \rvert^2 w$'nin integrali en çok $\max_{K_\alpha} \lvert 1 - z P \rvert^2$'dir. Demek ki integralin en küçük değeri en çok $E_m(\alpha)^2$'dir.
2. `examples/N15/levi-problem` programı $z, z^2, \ldots, z^{m+1}$ fonksiyonlarını ağırlığa göre ortonormal yapar ve 1 fonksiyonunun izdüşümünü alır. En büyük hata alt sınırın en çok yüzde $0.1$ üzerinde olduğunda durur. @ex:lvpb-arc içindeki tabloyu verir. $m = 10$ ve $m = 20$ için oradaki değerler, gösterilen bütün basamaklarda $(1 + \cos\frac\alpha2) (\sin\frac\alpha2)^{m+1}$ ile uyuşur. Bu bir gözlemdir, bir ispat değildir. Örneğin $\alpha = \frac\pi2$ ve $m = 20$, $1.7071 \cdot 0.7071^{21} \approx 0.00118$ verir.
:::

::: solution exr:lvpb-more-functions
1. $\iota$ için olan kural, her $j$ için $\iota(e_j \wedge g) = f_j \, g - e_j \wedge \iota g$ verir. Demek ki $\iota g = 0$ ise $\iota(\phi \wedge g) = \sum_j \phi_j f_j \, g - \phi \wedge \iota g = g$'dir. $p = 0$ için her zaman $\iota g = 0$'dır.
2. $q = n + 1$ için yalnızca $g = 0$ formları vardır ve $h = 0$ alırız. İfade $q + 1$ ve bütün $p$'ler için doğru olsun. $\bar\partial g = 0$ ve $\iota g = 0$ olan bir $g \in L_{p,q}$ alalım. $L_{p+1,q}$'nun $h_0 = \phi \wedge g$ elemanı $\iota h_0 = g$'yi sağlar. $\phi_j$ fonksiyonları pürüzsüzdür, dolayısıyla $\bar\partial h_0 = \sum_j e_j \wedge (\bar\partial\phi_j \wedge g)$, $L_{p+1,q+1}$'dedir. $f_j$'ler holomorftur, dolayısıyla $\bar\partial$ ile $\iota$ değişmelidir ve $\iota(\bar\partial h_0) = \bar\partial g = 0$'dır. Tümevarım gereğince $\bar\partial k = 0$ ve $\iota k = \bar\partial h_0$ olan bir $k \in L_{p+2,q+1}$ vardır. Her katsayıya uygulanan @cor:dbar-local gereğince $\bar\partial v = k$ olan bir $v \in L_{p+2,q}$ vardır. $q + 1 > n$ için $k = 0$'dır ve $v = 0$ alırız. $h = h_0 - \iota v$ olsun. $\iota \iota = 0$ olduğundan $\iota h = g$ elde ederiz. Ayrıca $\bar\partial h = \bar\partial h_0 - \iota k = 0$'dır.
3. $g = f$ olsun; bu, $L_{0,0}$'ın $\bar\partial f = 0$ olan bir elemanıdır. 2\. madde, $h_j \in L^2_{\mathrm{loc}}(\Omega)$, $\bar\partial h_j = 0$ ve hemen her yerde $\sum_j f_j h_j = f$ olmak üzere $h = \sum_j h_j e_j$'yi verir. @lem:dbar-weyl gereğince $h_j \in \mathcal{O}(\Omega)$ alabiliriz. O zaman iki taraf da sürekli olduğundan eşitlik her yerde geçerlidir.
:::

::: solution exr:lvpb-peak
1. $U$, $\Psi$, $B$ ve $\tilde\rho$'yu @prop:plsh-narasimhan önermesinden alın ve $\zeta_0 = \Psi(p)$ olsun. $h(z) = 2 \sum_j \partial_j \tilde\rho(\zeta_0) \, (\Psi_j(z) - \zeta_{0,j})$ olsun. $h$'nin $\zeta = \Psi(z)$'deki gerçek kısmı, $\tilde\rho$'nun $\zeta_0$'daki doğrusal kısmıdır. $\tilde\rho$ kesin dışbükey olduğundan $\zeta \ne \zeta_0$ için $\tilde\rho(\zeta) > \tilde\rho(\zeta_0) + \operatorname{Re} h$'dir. $z \in \overline\Omega \cap U$ için $\tilde\rho(\Psi(z)) \le 0 = \tilde\rho(\zeta_0)$'dır. Demek ki $z \ne p$ için $\operatorname{Re} h(z) < 0$'dır.
2. $N$, $\overline\Omega$'nın bir komşuluğu olsun. @lem:plsh-strong lemmasının 2. maddesi gereğince $\partial\Omega$ yakınında, tanımlayıcı fonksiyon olan kesin çoklu alt harmonik bir $\rho$ vardır. $W' \subset N$, $\partial\Omega$'nın, üzerinde $\rho$'nun tanımlı olduğu ve tam olarak $\overline\Omega$'nın dışında pozitif olduğu kompakt bir komşuluğu olsun. $\partial W' \setminus \Omega$ kümesi kompakttır ve $\partial\Omega$ ile kesişmez, dolayısıyla bir $\delta > 0$ için bu küme üzerinde $\rho \ge 2\delta$'dır. $\Omega'$, $\Omega$ ile, $W'$'nün $\rho < \delta$ olan iç noktalarının kümesinin birleşimi olsun. Açıktır, $\overline\Omega$'yı içerir ve $N$'nin içindedir. $\Omega'$'nün bir $b$ sınır noktası $\overline\Omega$'da değildir, dolayısıyla $W'$'nün $\rho < \delta$ olan noktalarının bir limitidir. Bu yüzden $\rho(b) \le \delta$'dır ve $b$, $W'$'nün bir iç noktasıdır. $b$ yakınında $\Omega'$ kümesi $\{ \rho < \delta \}$'dır. @prop:plsh-operations önermesinin 5. maddesi gereğince bunun, $b$ çevresindeki küçük bir yuvarla kesişimi sözde dışbükeydir. Demek ki @cor:plsh-local gereğince $\Omega'$ sözde dışbükeydir.
3. $p$ yakınında $\chi = 1$ olan bir $\chi \in C^\infty_c(U)$ alalım ve $S$, $\bar\partial\chi$'nin desteği olsun. Kompakt $S \cap \overline\Omega$ kümesi üzerinde $\operatorname{Re} h < 0$'dır. Demek ki $S$'nin $\operatorname{Re} h \ge 0$ olan noktalarının kümesi kompakttır ve $\overline\Omega$ ile kesişmez. 2\. madde gereğince bu kümeyle kesişmeyen sözde dışbükey bir $\Omega' \supset \overline\Omega$ vardır. $\Omega'$ üzerinde, 0 ile devam ettirilen $\bar\partial\chi / h$ formu pürüzsüz ve kapalıdır. $u \in C^\infty(\Omega')$, $\bar\partial u = \bar\partial\chi / h$'yi sağlasın ve $M = \max_{\overline\Omega} \lvert u \rvert$ olsun. $G = \chi/h - u$ fonksiyonu $\overline\Omega \setminus \{ p \}$'nin her noktasının yakınında holomorftur ve orada $\operatorname{Re} G \le M$'dir, çünkü $\operatorname{Re} \frac1h < 0$ ve $\chi \ge 0$'dır.

Şimdi $c = M + 1$ ve $H = \frac{1}{G - c}$ olsun. $\overline\Omega \setminus \{ p \}$ üzerinde $\operatorname{Re}(G - c) \le -1$'dir. Demek ki $H$ bu noktaların yakınında holomorftur ve orada $\operatorname{Re} H < 0$'dır. $p$ yakınında $\chi = 1$'dir, dolayısıyla $u$ holomorftur ve $H = h / (1 - (u + c) h)$'dir. Bu, $p$ yakınında holomorftur ve $H(p) = 0$'dır. Demek ki $F = e^H$ için $F(p) = 1$'dir ve $\overline\Omega \setminus \{ p \}$ üzerinde $\lvert F \rvert < 1$'dir.
:::

::: solution exr:lvpb-converse-n
1. $E_1$, $E_2$ ve $\chi$, @thm:lvpb-hyperplane teoreminin ispatındaki gibi olsun; $\{ z' \in \omega \}$ üzerinde $\pi(z) = z'$ olsun ve $f$, $0 \le q \le n - 2$ olmak üzere, $\omega$ üzerinde pürüzsüz kapalı bir $(0, q)$-form olsun. 0 ile devam ettirilen $g = \frac{1}{z_n} \bar\partial\chi \wedge \pi^* f$ formu $\Omega$ üzerinde pürüzsüzdür ve $(0, q + 1)$ tipindendir. $E_1 \cup E_2$'nin dışında $\bar\partial(\chi \, \pi^* f / z_n)$'dir, dolayısıyla kapalıdır. $q + 1 \le n - 1$ olduğundan $\bar\partial u = g$ olan bir $u$ vardır. $F = \chi \, \pi^* f - z_n u$ olsun. O zaman $\bar\partial F = \bar\partial\chi \wedge \pi^* f - z_n g = 0$'dır. $\iota(z') = (z', 0)$, $\omega$'nın içerme dönüşümü olsun. $E_1$ yakınında $\chi = 1$'dir ve $\iota^*(z_n u) = 0$'dır. Demek ki $\iota^* F = f$'dir. $1 \le q \le n - 2$ için $\Omega$ üzerinde $\bar\partial v = F$ olan bir $v$ vardır ve o zaman $f = \iota^* \bar\partial v = \bar\partial(\iota^* v)$'dir. Demek ki $\omega$ varsayımı, $n$ yerine $n - 1$ ile sağlar.
2. Varsayım afin bir koordinat değişiminde değişmez. Bu yüzden $L$, $z_1$-ekseni olsun. $k = n, n - 1, \ldots, 1$ için $\omega_k \subseteq \mathbb{C}^k$, $(z_1, \ldots, z_k, 0, \ldots, 0) \in \Omega$ olan bütün $(z_1, \ldots, z_k)$'lerin kümesi olsun. 1\. madde gereğince $k \ge 2$ olan her $\omega_k$, varsayımı $k$ için sağlar ve özel olarak (D)'yi sağlar. @thm:lvpb-hyperplane gereğince $\omega_{k-1}$ üzerindeki her holomorf fonksiyon $\omega_k$'ye genişler. Demek ki $\omega_1 = \Omega \cap L$'den $\omega_n = \Omega$'ya $n - 1$ adımda gideriz.
3. @prop:lvpb-converse önermesinin ispatında boyutun 2 olması yalnızca $\frac1z$'nin $\Omega \cap L$'den $\Omega$'ya genişletilmesinde kullanıldı. 2\. madde bu genişlemeyi bütün $n$'ler için verir. İspatın geri kalanı değişmez.
:::

::: solution exr:lvpb-cousin-domain
$\omega = \{ z : (z, 0) \in \Omega \}$ ve $f \in \mathcal{O}(\omega)$ olsun. $U_1 = \{ (z, w) \in \Omega : z \in \omega \}$ ve $U_2 = \{ (z, w) \in \Omega : w \ne 0 \}$ olsun. Bu kümeler açıktır ve $\Omega$'yı örter. $U_1$ üzerinde $m_1 = f(z)/w$ ve $U_2$ üzerinde $m_2 = 0$ olsun. $U_1 \cap U_2$ üzerinde $f(z)/w$ farkı holomorftur. Varsayım gereğince $\Omega$ üzerinde $m - f(z)/w = a_1 \in \mathcal{O}(U_1)$ ve $m \in \mathcal{O}(U_2)$ olan meromorf bir $m$ vardır.

$F = w m$ olsun. Bu, $U_2$ üzerinde holomorftur ve $U_1$ üzerinde $f(z) + w \, a_1(z, w)$'dir. Demek ki $F \in \mathcal{O}(\Omega)$ ve $F(z, 0) = f(z)$'dir. Bu yüzden dilim üzerindeki her holomorf fonksiyon $\Omega$'ya genişler. Afin bir koordinat değişimi birinci Cousin problemlerini birinci Cousin problemlerine taşır, dolayısıyla bu, her karmaşık doğru için doğrudur. @prop:lvpb-converse önermesinin ispatı (D) koşulunu yalnızca bu genişleme için kullandı.
:::

::: solution exr:lvpb-division
1. $N = \lvert g \rvert^2$ olsun. $w \in \mathbb{C}^n$ için $x_j = \partial g_j(w)$ olsun. $\log N$'nin Levi formu $N^{-2} \bigl( N \sum_j \lvert x_j \rvert^2 - \lvert \sum_j \bar g_j x_j \rvert^2 \bigr)$'dir. Lagrange özdeşliği gereğince parantezin içi $\lvert g_2 x_1 - g_1 x_2 \rvert^2 = \lvert \eta(w) \rvert^2$'dir. @exr:lvpb-two-functions alıştırmasında $\phi_j = \bar g_j / N$ olsun. $\phi_2 \, \bar\partial\phi_1 - \phi_1 \, \bar\partial\phi_2$ içinde $N$'nin türevlerini içeren terimler birbirini götürür ve geriye $N^{-2} (\bar g_2 \, \bar\partial \bar g_1 - \bar g_1 \, \bar\partial \bar g_2) = \bar\eta / N^2$ kalır. Bu, $\theta$'dır.
2. $\beta = \alpha - 1 > 0$ olsun. $\varphi = \psi + \beta \log N$ ağırlığı pürüzsüz ve çoklu alt harmoniktir. $f \theta$ formu için @eq:dbar-h-condition koşulunun sol tarafı $\lvert f \rvert^2 \lvert \eta(w) \rvert^2 N^{-4}$'tür. $\varphi$'nin Levi formu en az $\beta \lvert \eta(w) \rvert^2 N^{-2}$'dir. Demek ki koşul $H = \lvert f \rvert^2 N^{-2} / \beta$ ile geçerlidir. $f\theta$ formu kapalıdır. @cor:dbar-degenerate gereğince $\bar\partial u = f \theta$ olan ve şunu sağlayan bir $u$ vardır:
$$ \int_\Omega \lvert u \rvert^2 N^{-\beta} e^{-\psi} \, d\lambda \le \frac1\beta \int_\Omega \lvert f \rvert^2 N^{-2 - \beta} e^{-\psi} \, d\lambda . $$
@thm:dbar-smooth teoreminin 1. maddesi gereğince $u$, ölçüsü 0 olan bir küme üzerinde değiştirildikten sonra, pürüzsüzdür.
3. $h_1 = f \phi_1 - u g_2$ ve $h_2 = f \phi_2 + u g_1$ fonksiyonları $h_1 g_1 + h_2 g_2 = f$'yi sağlar. @exr:lvpb-two-functions alıştırmasının denklemleri gereğince $\bar\partial h_1 = f g_2 \theta - g_2 f \theta = 0$'dır ve aynı yolla $\bar\partial h_2 = 0$'dır. $\bar g$ ve $(-g_2, g_1)$ vektörleri $\mathbb{C}^2$'de ortogonaldir. Demek ki $\lvert h \rvert^2 = \lvert f \rvert^2 N^{-1} + \lvert u \rvert^2 N$'dir. $N^{-\alpha} e^{-\psi}$ ile çarpar ve integral alırız. $N^{1 - \alpha} = N^{-\beta}$ ve $N^{-1-\alpha} = N^{-2-\beta}$ olduğundan şu geçerlidir:
$$ \int_\Omega \lvert h \rvert^2 N^{-\alpha} e^{-\psi} \, d\lambda \le \Bigl( 1 + \frac1\beta \Bigr) \int_\Omega \lvert f \rvert^2 N^{-\alpha - 1} e^{-\psi} \, d\lambda . $$
Burada $1 + \frac1\beta = \frac{\alpha}{\alpha - 1}$'dir. Bu, $q = 1$ için @eq:lvpb-skoda sınırıdır.
:::

::: solution exr:lvpb-three
Alıştırma bizimdir. @cor:hart-isolated sonucunun 2. maddesi gereğince $\mathcal{O}(\Omega)$'daki her fonksiyon $\mathbb{C}^3$'e genişler, dolayısıyla $\Omega$ bir holomorfluk bölgesi değildir.

1. $U_1 \cap U_2$ kümesi bir Reinhardt bölgesidir ve $z_3 = 0$ olan noktalar içerir. Demek ki @thm:hart-laurent teoreminin 2. maddesi gereğince $g_{12}$'nin serisinde yalnızca $\nu_3 \ge 0$ olan üsler vardır. Aynı yolla $g_{23}$'te yalnızca $\nu_1 \ge 0$ olan, $g_{31}$'de yalnızca $\nu_2 \ge 0$ olan üsler vardır. Katsayılar için $c_\nu(g)$ yazalım. $U_1 \cap U_2 \cap U_3$ üzerinde üç fonksiyonun toplamı 0'dır, dolayısıyla teoremin 4. maddesi gereğince bütün $\nu$'ler için $c_\nu(g_{12}) + c_\nu(g_{23}) + c_\nu(g_{31}) = 0$'dır. $\nu$ için $\nu_1 < 0$ ve $\nu_2 < 0$ olsun. O zaman ikinci ve üçüncü katsayı 0'dır, dolayısıyla $c_\nu(g_{12}) = 0$'dır. Aynı gerekçe $g_{23}$ ve $g_{31}$ için de işler.
2. Bir $g$ Laurent serisi için $g^j$, $\nu_j < 0$ olan ve öteki iki üssü $\ge 0$ olan terimlerinin toplamı, $g^0$ ise bütün üsleri $\ge 0$ olan terimlerinin toplamı olsun. 1\. madde gereğince şu geçerlidir:
$$ g_{12} = g_{12}^0 + g_{12}^1 + g_{12}^2 , \qquad g_{23} = g_{23}^0 + g_{23}^2 + g_{23}^3 , \qquad g_{31} = g_{31}^0 + g_{31}^3 + g_{31}^1 . $$
Üçünün toplamı 0'dır, dolayısıyla $g_{12}^1 = - g_{31}^1$, $g_{23}^2 = - g_{12}^2$, $g_{31}^3 = - g_{23}^3$ ve $g_{12}^0 + g_{23}^0 + g_{31}^0 = 0$'dır. Şu tanımı yapalım:
$$ a_1 = g_{12}^0 + g_{12}^1 , \qquad a_2 = g_{23}^2 , \qquad a_3 = - g_{23}^0 + g_{31}^3 . $$
O zaman $a_1 - a_2 = g_{12}^0 + g_{12}^1 + g_{12}^2 = g_{12}$'dir. Sonra $a_2 - a_3 = g_{23}^2 + g_{23}^0 + g_{23}^3 = g_{23}$ ve $a_3 - a_1 = g_{31}^0 + g_{31}^3 + g_{31}^1 = g_{31}$'dir.

*Yakınsaklık.* $g_{12}^1$'i kompakt bir $K \subset U_1$ kümesi üzerinde ele alalım. $K$ üzerinde $\lvert z_1 \rvert \ge \varepsilon$ ve $\lvert z_2 \rvert, \lvert z_3 \rvert \le R$ olan $\varepsilon, R > 0$ vardır. $\nu_1 < 0$ ve $\nu_2, \nu_3 \ge 0$ için $K$ üzerinde $\lvert z^\nu \rvert \le \varepsilon^{\nu_1} R^{\nu_2 + \nu_3}$'tür. Bu, $\lvert z^\nu \rvert$'nün, $g_{12}$ serisinin mutlak yakınsadığı $U_1 \cap U_2$'nin $(\varepsilon, R, R)$ noktasındaki değeridir. Demek ki $g_{12}^1$, $K$ üzerinde normal yakınsar ve $\mathcal{O}(U_1)$'dedir. Öteki parçalar için de aynı yol işler ve 0 indisli parçalar bütün $\mathbb{C}^3$ üzerinde yakınsar.

3. $(V_k)$, $\Omega$'nın, $m_k$ verileriyle bir açık örtüsü olsun. $U_j$ kümesi, $\mathbb{C} \setminus \{ 0 \}$'ın $z_j$ altındaki ters görüntüsü olarak, bir holomorfluk bölgesidir. Demek ki @thm:lvpb-cousin-one gereğince $U_j$ üzerinde, bütün $k$'ler için $\mu_j - m_k$ farkı $U_j \cap V_k$ üzerinde holomorf olan meromorf bir $\mu_j$ vardır. O zaman $g_{ij} = \mu_i - \mu_j$, $U_i \cap U_j$ üzerinde holomorftur ve üç fonksiyon 1. maddenin varsayımını sağlar. 2\. maddedeki $a_j$'lerle $\mu_j - a_j$ fonksiyonları kesişimler üzerinde uyuşur. $U_1$, $U_2$ ve $U_3$, $\Omega$'yı örttüğünden bunlar birlikte bir $m$ çözümüdür.

Şimdi $f$, $\Omega$ üzerinde pürüzsüz kapalı bir $(0, 1)$-form olsun. @thm:dbar-smooth teoreminin 2. maddesi gereğince $\bar\partial u_j = f$ olan $u_j \in C^\infty(U_j)$ vardır. $g_{ij} = u_i - u_j$ farkları holomorftur. $u_j - a_j$ fonksiyonları kesişimler üzerinde uyuşur ve birlikte $\Omega$ üzerinde pürüzsüz bir çözümdür.
:::

::: solution exr:lvpb-lean
$M$, $K$ üzerinde $\lvert z \rvert$ için bir sınır ve $C = \lvert M \rvert + \lvert a \rvert + 1$ olsun. $\varepsilon = \frac{1}{2C}$ alıyoruz. $P$, $K$ üzerinde $\frac{1}{z - a}$'ya $\varepsilon$'dan daha yakınsa $U$'nun sınırı üzerinde $\lvert 1 - (z - a) P(z) \rvert \le \frac12$'dir. Maksimum ilkesi gereğince bu, değerin 1 olduğu $a$'da da geçerlidir.

```lean
import Mathlib.Analysis.Complex.AbsMax
import Mathlib.Analysis.Calculus.Deriv.Polynomial

open Polynomial

theorem pole_in_hole {K U : Set ℂ} (hK : IsCompact K) (hU : IsOpen U)
    (hb : Bornology.IsBounded U) (hUK : frontier U ⊆ K) {a : ℂ} (ha : a ∈ U) :
    ∃ ε > 0, ∀ P : ℂ[X], ∃ z ∈ K, ε ≤ ‖(z - a)⁻¹ - P.eval z‖ := by
  obtain ⟨M, hM⟩ := hK.isBounded.exists_norm_le
  have hMa : 0 < |M| + ‖a‖ + 1 := by positivity
  refine ⟨1 / (2 * (|M| + ‖a‖ + 1)), by positivity, fun P => ?_⟩
  by_contra hcon
  push Not at hcon
  have hd : Differentiable ℂ (fun z : ℂ => 1 - (z - a) * P.eval z) := by
    have := P.differentiable
    fun_prop
  have hbound : ∀ z ∈ frontier U, ‖1 - (z - a) * P.eval z‖ ≤ 1 / 2 := by
    intro z hz
    have hzK := hUK hz
    have hza : z - a ≠ 0 := by
      intro h
      rw [sub_eq_zero] at h
      rw [hU.frontier_eq] at hz
      exact hz.2 (h ▸ ha)
    have h1 : 1 - (z - a) * P.eval z = (z - a) * ((z - a)⁻¹ - P.eval z) := by
      field_simp
    have h2 : ‖z - a‖ ≤ |M| + ‖a‖ + 1 := by
      have := norm_sub_le z a
      have := hM z hzK
      have := le_abs_self M
      linarith
    rw [h1, norm_mul]
    calc ‖z - a‖ * ‖(z - a)⁻¹ - P.eval z‖
        ≤ (|M| + ‖a‖ + 1) * (1 / (2 * (|M| + ‖a‖ + 1))) :=
          mul_le_mul h2 (hcon z hzK).le (norm_nonneg _) hMa.le
      _ = 1 / 2 := by field_simp
  have h := Complex.norm_le_of_forall_mem_frontier_norm_le hb hd.diffContOnCl hbound
    (subset_closure ha)
  norm_num at h
```
:::
