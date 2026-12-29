---
title: "Bir hiperdüzlem üzerinde değerler, kutuplar ve noktalarda değerler"
source: content/N15-several-complex-variables/06-levi-problem/06-lvpb-cousin.md
source_hash: "14a16559"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısmın ilk üç sonucu için sınırlara ihtiyacımız yok. Yalnızca denklemin bir çözümü olması gerekir.

::: definition def:lvpb-condition-d ((D) koşulu) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ bir açık küme olsun. $\Omega$ üzerinde katsayıları pürüzsüz olan ve $\bar\partial f = 0$'ı sağlayan her $f$ $(0, 1)$-formu, bir $u \in C^\infty(\Omega)$ için $\bar\partial u$ ise $\Omega$ *(D) koşulunu* sağlar.
:::

@thm:dbar-smooth teoreminin 2. maddesi gereğince sözde dışbükey her $\Omega$, (D)'yi sağlar. Biholomorf bir dönüşüm (D)'yi bir kümeden ötekine taşır, çünkü @prop:hsev-dbar önermesinin 3. maddesi gereğince geri çekme $\bar\partial$ ile değişmelidir.

## Bir hiperdüzlemden genişletme

$z' \in \mathbb{C}^{n-1}$ olmak üzere $z = (z', z_n)$ yazalım. $\Omega$'nın *dilimi*, $\omega = \{ z' \in \mathbb{C}^{n-1} : (z', 0) \in \Omega \}$ açık kümesidir. Boş olabilir ve $\Omega$ bağlantılı olsa bile bağlantılı olması gerekmez.

::: theorem thm:lvpb-hyperplane (Bir hiperdüzlemden genişletme) {lean="none: not in Mathlib"}
$n \ge 2$ olsun, $\Omega \subseteq \mathbb{C}^n$, (D)'yi sağlayan bir açık küme, örneğin sözde dışbükey bir küme olsun ve $\omega = \{ z' \in \mathbb{C}^{n-1} : (z', 0) \in \Omega \}$ olsun. O zaman her $f \in \mathcal{O}(\omega)$ için, bütün $z' \in \omega$'lar için $F(z', 0) = f(z')$ olan bir $F \in \mathcal{O}(\Omega)$ vardır.
:::

$z_n$'ye bağlı olmayan $f(z')$ fonksiyonu zaten bir genişlemedir, ama yalnızca dilimin üstündeki ve altındaki noktalarda. Onu kesiyor ve $z_n$ çarpanı olan bir terimle düzeltiyoruz.

::: proof
*İki kapalı küme.* $E_1 = \Omega \cap \{ z_n = 0 \}$ ve $E_2 = \{ z \in \Omega : z' \notin \omega \}$ olsun. Birinci küme $\Omega$'da kapalıdır. İkincisi de $\Omega$'da kapalıdır, çünkü kapalı $\mathbb{C}^n \setminus \Omega$ kümesinin sürekli $z \mapsto (z', 0)$ dönüşümü altındaki ters görüntüsüdür. $E_1$'in bir noktası için $z' \in \omega$'dır, dolayısıyla $E_1 \cap E_2 = \emptyset$'dir.

*Kesme fonksiyonu.* $\Omega \setminus E_2$ ve $\Omega \setminus E_1$ açık kümeleri $\Omega$'yı örter. @thm:pou-partition-exists gereğince $\chi$ ve $1 - \chi$, destekleri bu iki kümenin içinde olan bir pürüzsüz birimin ayrışımı olsun. O zaman $E_1$ yakınında $\chi = 1$ ve $E_2$ yakınında $\chi = 0$'dır. Demek ki $E_2$'ye 0 ile genişletilen $\chi(z) f(z')$, $\Omega$ üzerinde pürüzsüz bir fonksiyondur.

*Hata.* Şu tanımı yapalım:
$$ g(z) = \frac{f(z')}{z_n} \, \bar\partial\chi(z) , $$ {#eq:lvpb-hyperplane}
$E_1$ yakınında ve $E_2$ yakınında $g = 0$ olsun. Bu, bütün $\Omega$ üzerinde pürüzsüz bir formdur: $1/z_n$ çarpanı zarar vermez, çünkü $E_1$ yakınında $\bar\partial\chi = 0$'dır. $E_1 \cup E_2$'nin dışında $g = \bar\partial(\chi f / z_n)$'dir, dolayısıyla $\bar\partial g = 0$'dır. (D) gereğince $\bar\partial u = g$ olan bir $u \in C^\infty(\Omega)$ vardır. Şu fonksiyonu alalım:
$$ F(z) = \chi(z) f(z') - z_n u(z) . $$
O zaman $\bar\partial F = f \, \bar\partial\chi - z_n g = 0$'dır, dolayısıyla $F \in \mathcal{O}(\Omega)$'dır. $z_n = 0$ için $\chi = 1$ ve $F(z', 0) = f(z')$'dür.
:::

Teorem $F$ için hiçbir sınır vermez. Bölüm 12, $L^2$ sınırı olan bir genişleme bulur.

::: example ex:lvpb-slice (Genişlemesi olmayan bir dilim)
$H$, @eq:dhol-figure içindeki Hartogs şekli, yani $\lvert z \rvert < a$ ya da $\lvert w \rvert > b$ olan bütün $(z, w) \in \Delta^2$'lerin kümesi olsun. $w = 0$ için dilimi $\lvert z \rvert < a$ diskidir. $f(z) = \frac{1}{z - a}$ fonksiyonu dilim üzerinde holomorftur. $F \in \mathcal{O}(H)$'nin $F(z, 0) = f(z)$'yi sağladığını varsayalım. @thm:hart-figure gereğince $F$, $\Delta^2$'ye genişler, dolayısıyla $F(z, 0)$, $z = a$ yakınında sınırlıdır. Ama $f$ orada sınırlı değildir. Demek ki $f$'nin genişlemesi yoktur ve $H$, (D)'yi sağlamaz. @fig:lvpb-slice dilimi gösteriyor.
:::

::: figure fig:lvpb-slice {fig=n15-lvpb-slice width=0.95 panels=2}
Solda: $\lvert z \rvert$ ve $\lvert w \rvert$ düzleminde, $a = 0.4$ ve $b = 0.6$ olan Hartogs şekli. $w = 0$ dilimi kalın doğru parçasıdır ve $H$'de olmayan bir $(a, 0)$ noktasında biter. Sağda: @prop:lvpb-converse önermesinin ispatı. $v$'den $p$'ye giden doğru parçası $q$'da $\Omega$'dan çıkar. $v$ ve $q$'dan geçen doğru üzerindeki fonksiyonun kutbu $q$'dadır.
:::

Örnekteki akıl yürütme, holomorfluk bölgesi olmayan her açık küme için işler. Bu, Kısım 6.4'te sözünü ettiğimiz karşıttır.

::: proposition prop:lvpb-converse (Denklemden bölgeye) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^2$ açık olsun ve (D)'yi sağlasın. O zaman $\Omega$ bir holomorfluk bölgesidir.
:::

::: proof
$\Omega$'nın bir holomorfluk bölgesi olmadığını varsayalım. O zaman @def:dhol-domain tanımındaki gibi öyle $V$ ve $W$ vardır ki her $f \in \mathcal{O}(\Omega)$ için, $W$ üzerinde $g = f$ olan bir $g \in \mathcal{O}(V)$ vardır. $C$, $V \cap \Omega$'nın $W$ ile kesişen bir bileşeni olsun. @lem:dhol-boundary gereğince $C$ üzerinde $g = f$'dir ve $p \notin \Omega$ olan bir $p \in V \cap \partial C$ noktası vardır.

*Kutbu olan bir doğru.* $B \subseteq V$, merkezi $p$ olan bir yuvar olsun ve $v \in B \cap C$ seçelim. $v$'den $p$'ye giden doğru parçası üzerinde $q$, $\Omega$'da olmayan ilk nokta olsun. Böyle bir nokta vardır, çünkü $\Omega$'nın tümleyeni kapalıdır ve $p$'yi içerir; ayrıca $q \ne v$'dir. $v$'den $q$'ya giden, $q$'suz doğru parçası $B \cap \Omega \subseteq V \cap \Omega$'nın içindedir. Bağlantılıdır ve $v \in C$'yi içerir, dolayısıyla $C$'nin içindedir.

*Fonksiyon.* Afin bir koordinat değişiminden sonra $q = (0, 0)$'dır ve $v$ ile $q$'dan geçen karmaşık doğru $\{ w = 0 \}$'dır. (D) koşulu hâlâ doğrudur. $\omega$ dilimi 0'ı içermez. Demek ki $\frac1z$, $\omega$ üzerinde holomorftur ve @thm:lvpb-hyperplane gereğince $F(z, 0) = \frac1z$ olan bir $F \in \mathcal{O}(\Omega)$ vardır. $g \in \mathcal{O}(V)$, $W$ üzerinde, dolayısıyla $C$ üzerinde de $g = F$ olan fonksiyon olsun. $q \in V$ olduğundan $g$ fonksiyonu $q$ yakınında sınırlıdır. Ama $C$'nin içinde olan doğru parçası üzerinde $g = F = \frac1z$'dir ve bu, $q$'da $\infty$'a gider. Bu bir çelişkidir.
:::

Demek ki $\mathbb{C}^2$'deki açık kümeler için (D) koşulu sözde dışbükeyliğe denktir. $n \ge 3$ için bu yanlıştır. @exr:lvpb-three bunu $\mathbb{C}^3 \setminus \{ (0, 0, 0) \}$ için gösterir; @exr:lvpb-converse-n ise her $n$ için yeterli olan bir koşul içerir.

## Birinci Cousin problemi

Tek değişkende bir fonksiyonun kutuplarını esas kısımlarıyla birlikte önceden belirleyebiliriz. Çok değişkende kutuplar yalıtılmış değildir ve esas kısım sonlu bir toplam değildir. Bu yüzden her noktanın yakınında, holomorf bir fonksiyon farkıyla, fonksiyonun kendisini belirleriz.

Açık bir $U \subseteq \mathbb{C}^n$ kümesi üzerinde bir *meromorf fonksiyon*, her noktanın yakınında holomorf fonksiyonların $g/h$ oranı olarak verilir; burada $h$, boş olmayan hiçbir açık küme üzerinde özdeş olarak 0 değildir. $g h_1 = g_1 h$ ise $g/h$ ve $g_1/h_1$ oranları aynıdır.

::: definition def:lvpb-cousin-one (Birinci Cousin problemi) {lean="none: not in Mathlib"}
$(U_i)$, açık $\Omega \subseteq \mathbb{C}^n$ kümesinin bir açık örtüsü olsun. $m_i$'ler, $U_i$ üzerinde, bütün $i, j$'ler için $m_i - m_j$ farkı $U_i \cap U_j$ üzerinde holomorf olan meromorf fonksiyonlar olsun. Bu veriler için **birinci Cousin problemi** (toplamsal; first Cousin problem), $\Omega$ üzerinde, bütün $i$'ler için $m - m_i$ farkı $U_i$ üzerinde holomorf olan bir $m$ meromorf fonksiyonunu sorar.
:::

::: theorem thm:lvpb-cousin-one (Birinci Cousin problemi) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$, (D)'yi sağlayan bir açık küme, örneğin sözde dışbükey bir küme olsun. O zaman $\Omega$ üzerindeki her birinci Cousin probleminin bir çözümü vardır.
:::

::: proof
$g_{ij} = m_i - m_j \in \mathcal{O}(U_i \cap U_j)$ olsun. O zaman $g_{ii} = 0$'dır ve @fig:lvpb-cover içindeki gibi, $U_i \cap U_j \cap U_k$ üzerinde şu geçerlidir:
$$ g_{ij} + g_{jk} + g_{ki} = 0 , \qquad g_{ij} = - g_{ji} . $$ {#eq:lvpb-cocycle}
$U_i$ üzerinde $a_i - a_j = g_{ij}$ olan holomorf $a_i$'ler arıyoruz. O zaman $U_i \cap U_j$ üzerinde $m_i - a_i = m_j - a_j$'dir ve bu fonksiyonlar birlikte $m$ çözümünü oluşturur.

*Pürüzsüz çözüm.* $(\phi_k)$, @thm:pou-partition-exists gereğince, $\phi_k$'nin desteği $U_k$'nin içinde olan bir pürüzsüz birimin ayrışımı olsun. $U_i$ üzerinde şu tanımı yapalım:
$$ h_i = \sum_k \phi_k \, g_{ik} , $$ {#eq:lvpb-split}
Burada $\phi_k g_{ik}$, $U_i$'nin $\phi_k$'nin desteği dışındaki noktalarında 0'dır. Toplam yerel sonludur, dolayısıyla $h_i \in C^\infty(U_i)$'dir. @eq:lvpb-cocycle gereğince $g_{ik} - g_{jk} = g_{ij}$'dir ve bu yüzden $U_i \cap U_j$ üzerinde $h_i - h_j = \sum_k \phi_k g_{ij} = g_{ij}$'dir.

*Holomorf çözüm.* $g_{ij}$ holomorf olduğundan $U_i \cap U_j$ üzerinde $\bar\partial h_i = \bar\partial h_j$'dir. Demek ki $\Omega$ üzerinde, her $U_i$ üzerinde $f = \bar\partial h_i$ olan bir pürüzsüz $f$ formu vardır ve $\bar\partial f = 0$'dır. $u \in C^\infty(\Omega)$, $\bar\partial u = f$'yi sağlasın ve $a_i = h_i - u$ olsun. O zaman $a_i \in \mathcal{O}(U_i)$ ve $a_i - a_j = h_i - h_j = g_{ij}$'dir.
:::

::: figure fig:lvpb-cover {fig=n15-lvpb-cover width=0.95 panels=2}
Solda: bir açık örtünün üç kümesi. Her kesişim üzerinde holomorf bir fark vardır ve üçlü kesişim üzerinde üç farkın toplamı 0'dır. Sağda: iki aralık için pürüzsüz $h_1$ ve $h_2$ fonksiyonları ve $g_{12} = 1$ farkı. $\phi_1$ fonksiyonu kesişimin içinde 1'den 0'a iner.
:::

Pürüzsüz $h_i$ fonksiyonlarının farkları doğrudur ve bu fonksiyonlar her açık küme üzerinde vardır. Yalnızca son adım (D)'yi kullanır.

::: example ex:lvpb-cousin-fails (Delinmiş uzayda iki veri parçası)
$m_1 = \frac{1}{zw}$ ve $m_2 = 0$ ile, $\Omega = \mathbb{C}^2 \setminus \{ (0, 0) \}$, $U_1 = \{ z \ne 0 \}$ ve $U_2 = \{ w \ne 0 \}$ olsun. $g_{12} = \frac{1}{zw}$ farkı $U_1 \cap U_2$ üzerinde holomorftur.

*Bu durumda ispat.* $N = \lvert z \rvert^2 + \lvert w \rvert^2$ olsun. Bir birimin ayrışımı yerine $\phi_1 = \lvert z \rvert^2 / N$ ve $\phi_2 = \lvert w \rvert^2 / N$ alalım. O zaman $h_1 = \frac{\bar w}{zN}$ ve $h_2 = - \frac{\bar z}{wN}$'dir. @eq:hart-first ve @eq:hart-second gereğince ikisinin de $\bar\partial$ altındaki görüntüsü aynıdır: @eq:hart-form içindeki form. @prop:hart-punctured gereğince bu form, $\Omega$ üzerinde $\bar\partial u$ değildir.

*Çözüm yoktur.* Demek ki ispat burada durur; gerçekten de bir çözüm yoktur. $a_i \in \mathcal{O}(U_i)$ ile $a_1 - a_2 = \frac{1}{zw}$ olduğunu varsayalım. $U_1$ kümesi $w = 0$ olan noktalar içerir. @thm:hart-laurent teoreminin 2. maddesi gereğince $a_1$'in Laurent serisinde $w$'nin negatif kuvvetleri yoktur. $a_2$'nin serisinde $z$'nin negatif kuvvetleri yoktur. Demek ki $a_1 - a_2$'de $z^{-1} w^{-1}$'in katsayısı 1 değil, 0'dır.
:::

## Noktalarda değerler

Bu kısmın son problemi yine ağırlık gerektirir, bu kez kutuplarla. $n + k$ mertebeli bir kutup, $k$. mertebeye kadar bütün türevleri sıfır yapar.

::: lemma lem:lvpb-jet (Ağırlıktan gelen yüksek mertebeli sıfırlar) {lean="none: not in Mathlib"}
$k \ge 0$ bir tam sayı olsun ve $u$, $a \in \mathbb{C}^n$'nin bir $U$ komşuluğunda holomorf olsun ve şunu sağlasın:
$$ \int_U \lvert u \rvert^2 \, \lvert z - a \rvert^{-2(n + k)} \, d\lambda < \infty . $$ {#eq:lvpb-jet}
O zaman $\lvert \nu \rvert \le k$ olan bütün $\partial^\nu u(a)$ türevleri 0'dır.
:::

::: proof
$a = 0$ alabiliriz. $B$, merkezi 0 ve yarıçapı $r$ olan, kapanışı 0 merkezli ve $\overline P \subset U$ olan bir $P$ polidiskinin içinde bulunan bir yuvar olsun. @thm:hsev-taylor gereğince $P$ üzerinde $u = \sum_j P_j$'dir; burada $P_j$, Taylor serisinin $j$. dereceden parçasıdır. Seri $\overline B$ üzerinde düzgün yakınsar.

*Ortogonallik.* $0 < \varrho \le r$ olsun ve $S_\varrho$, $\sigma$ yüzey ölçüsüyle, $\varrho$ yarıçaplı küre olsun. $z \mapsto e^{i\theta} z$ dönüşümü $\sigma$'yı korur. $P_j \overline{P_l}$'yi $e^{i(j - l)\theta}$ ile çarpar. Demek ki $j \ne l$ için $\int_{S_\varrho} P_j \overline{P_l} \, d\sigma = 0$'dır. Düzgün yakınsaklık terim terim integral almamıza izin verir ve şu elde edilir:
$$ \int_{S_\varrho} \lvert u \rvert^2 \, d\sigma = \sum_{j=0}^\infty \int_{S_\varrho} \lvert P_j \rvert^2 \, d\sigma = \sum_{j=0}^\infty c_j \, \varrho^{2j + 2n - 1} , \qquad c_j = \int_{S_1} \lvert P_j \rvert^2 \, d\sigma . $$

*İntegral.* Bütün terimler $\ge 0$'dır, dolayısıyla @thm:mct-monotone gereğince toplam ile $\varrho$ üzerinden integralin yerini değiştirebiliriz. Kutupsal koordinatlarda, @thm:cvar-polar, şu geçerlidir:
$$ \int_B \lvert u \rvert^2 \lvert z \rvert^{-2(n + k)} \, d\lambda = \sum_{j=0}^\infty c_j \int_0^r \varrho^{2j - 2k - 1} \, d\varrho . $$ {#eq:lvpb-jet-sum}
$j \le k$ için sağdaki integral $\infty$'dur. Demek ki bu $j$'ler için $c_j = 0$'dır. O zaman $S_1$ üzerinde $P_j = 0$'dır ve $P_j$ homojen olduğundan $P_j = 0$'dır.
:::

$k = 0$ için bu, holomorf $u$ için @lem:dbar-vanish lemmasıdır.

::: theorem thm:lvpb-interpolation (Noktalarda değerler ve türevler) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ sözde dışbükey olsun. $\{ a_j : j \in J \} \subset \Omega$, $\Omega$'da yığılma noktası olmayan, birbirinden farklı noktaların bir kümesi olsun. Her $j$ için $k_j \ge 0$ bir tam sayı ve $P_j$, derecesi en çok $k_j$ olan bir polinom olsun. O zaman şunu sağlayan bir $F \in \mathcal{O}(\Omega)$ vardır:
$$ \partial^\nu F(a_j) = \partial^\nu P_j(a_j) \qquad \text{şunların hepsi için: } j \in J \text{ ve bütün } \nu \text{'ler, burada } \lvert \nu \rvert \le k_j . $$ {#eq:lvpb-interpolation}
:::

$k_j$ sayıları sınırsız olabilir. $k_j = 0$ ile yalnızca değerleri belirleriz.

::: proof
Pürüzsüz bir çözümü, her $a_j$'de doğru mertebeli bir kutbu olan bir ağırlıkla düzeltiyoruz.

**Adım 1: küçük yuvarlar.** $4 r_j$; 1'in, $a_j$'nin öteki noktalara uzaklığının ve $a_j$'nin $\mathbb{C}^n \setminus \Omega$'ya uzaklığının en küçüğü olsun. O zaman $r_j > 0$'dır. Merkezi $a_j$ ve yarıçapı $r_j$ olan kapalı $B_j$ yuvarları $\Omega$'nın içindedir ve ayrıktır. Her kompakt $K \subset \Omega$ bunların yalnızca sonlu sayıda olanıyla kesişir. Aksi hâlde sonsuz sayıda $a_j$'nin $K$'ye uzaklığı en çok $r_j \le 1$'dir ve bunların bir $a \in \mathbb{C}^n$ yığılma noktası vardır. Varsayım gereğince $a \notin \Omega$'dır. Demek ki $a_j \to a$ olan bir dizi boyunca $r_j \to 0$'dır ve o zaman $a \in K$'dir; bu bir çelişkidir.

**Adım 2: pürüzsüz bir çözüm.** $\theta_j$, kompakt desteği $B_j$'nin iç noktaları kümesinde olan pürüzsüz bir fonksiyon olsun; $0 \le \theta_j \le 1$ ve $a_j$ yakınında $\theta_j = 1$ olsun. O zaman $G = \sum_j \theta_j P_j$, $\Omega$ üzerinde pürüzsüzdür ve @eq:lvpb-interpolation koşulunu sağlar. $g = \bar\partial G$ formu kapalıdır ve her $a_j$'nin yakınında 0'dır.

**Adım 3: ağırlık.** Şu tanımı yapalım:
$$ \psi(z) = \sum_j 2 (n + k_j) \, \theta_j(z) \log \lvert z - a_j \rvert . $$ {#eq:lvpb-poles}
Bu fonksiyon $a_j$ noktalarının dışında pürüzsüzdür ve $a_j$ yakınında $2(n + k_j) \log \lvert z - a_j \rvert$'ye eşittir. $\psi$'nin Levi formu, $a_j$ noktalarının yakınında, noktaların kendileri dışında, $\ge 0$'dır. Bu komşulukların dışında, sürekli bir $M \ge 0$ ile, $\ge -M(z) \lvert w \rvert^2$'dir. $p$, $K = \emptyset$ için @thm:plsh-exhaustion teoremindeki fonksiyon olsun. Bir minimumu vardır. @thm:dbar-hormander teoreminin 2. adımındaki gibi, dışbükey, artan ve pürüzsüz bir $\chi$'yi, o kadar hızlı büyüyecek biçimde seçiyoruz ki şunlar sağlanır:
$$ \chi'(p) \, L_p(z; w) \ge M \lvert w \rvert^2 \qquad \text{ve} \qquad \int_\Omega \lvert g \rvert^2 e^{-\psi - \chi(p)} \, d\lambda < \infty . $$ {#eq:lvpb-fast}
Bu yapılabilir, çünkü $M$, $\lvert g \rvert^2 e^{-\psi}$ ve $L_p$'nin en küçük özdeğerinin tersi, kompakt her $\{ p \le m \}$ kümesi üzerinde sınırlıdır. $\varphi = \psi + \chi(p)$ fonksiyonu $\Omega$ üzerinde çoklu alt harmoniktir: $a_j$'lerin dışında Levi formu nedeniyle, $a_j$ yakınında ise iki çoklu alt harmonik fonksiyonun toplamı olarak.

**Adım 4: düzeltme.** @thm:dbar-smooth teoreminin 3. maddesi gereğince $\bar\partial u = g$ olan ve $\lvert u \rvert^2 e^{-\varphi} (1 + \lvert z \rvert^2)^{-2}$'nin integrali sonlu olan bir $u \in C^\infty(\Omega)$ vardır. $a_j$ yakınında $g = 0$'dır, dolayısıyla $u$ orada holomorftur. $\lvert u \rvert^2$'nin çarpanı en az, pozitif bir sabit ile $\lvert z - a_j \rvert^{-2(n + k_j)}$'nin çarpımı kadardır. @lem:lvpb-jet gereğince $u$'nun mertebesi en çok $k_j$ olan türevleri $a_j$'de 0'dır. Demek ki $F = G - u$ holomorftur ve türevleri istenen türevlerdir.
:::

::: example ex:lvpb-growth (Bir dizi boyunca hızlı büyüme)
$m = 0, 1, 2, \ldots$ için $(m, 0) \in \mathbb{C}^2$ noktalarının yığılma noktası yoktur. Demek ki $\mathbb{C}^2$ üzerinde bütün $m$'ler için $F(m, 0) = m!$ olan bir $F$ tam fonksiyonu vardır. Böyle bir fonksiyon şudur:
$$ F(z, w) = \frac{\sin \pi z}{\pi} \biggl( \frac1z + \sum_{m=1}^\infty \frac{(-1)^m \, m!}{z - m} \Bigl( \frac zm \Bigr)^{2m} \biggr) . $$ {#eq:lvpb-factorial}
Bir $\lvert z \rvert \le R$ diski üzerinde $m! \, \lvert z/m \rvert^{2m} \le (R^2/m)^m$ çarpanı seriyi yakınsak yapar. $m \ge 0$ tam sayılarındaki kutupları sinüsün sıfırları kaldırır ve $z = m$ yakınında $\frac1\pi \sin \pi z \approx (-1)^m (z - m)$'dir. Demek ki $F(m, w) = m!$'dir. Tam sayılar arasında bu fonksiyon $\int_0^\infty t^z e^{-t} \, dt$ integraline eşit değildir: $F(\frac12, w) \approx 0.794$'tür, integral ise $z = \frac12$ için $\frac12 \sqrt\pi \approx 0.886$'dır.
:::

Teorem, $\Omega$'nın holomorf dışbükey olduğunun ikinci bir ispatını verir. $\hat K_\Omega$ kompakt olmasaydı $\Omega$'da yığılma noktası olmayan bir dizi içerirdi. Dizinin $j$. noktasındaki değeri $j$ olan bir fonksiyon örtü üzerinde sınırlı değildir, ama $K$ üzerinde sınırlıdır.

::: check chk:lvpb-cousin
1. @thm:lvpb-hyperplane teoreminin ispatında $\chi$'nin yalnızca $E_1$ üzerinde 1 olması neden yeterli değildir? $E_1$ yakınında $\chi = 1$ olmasına nerede ihtiyacımız var?
2. $\Omega = \mathbb{C}$ olsun. @thm:lvpb-cousin-one, tek değişken üzerine hangi teoremdir? Kutupların ve esas kısımların bir listesinden açık örtüyü nasıl elde ederiz?
3. $n = 2$ ve $k = 1$ olsun. $u = z$, $u = zw$, $u = w^2$, $u = z + w^3$ fonksiyonlarının hangileri için 0 yakınında @eq:lvpb-jet integrali sonludur?
4. @thm:lvpb-interpolation teoreminin 3. adımında, $e^{-\psi}$'nin kutupları olduğu hâlde, $\lvert g \rvert^2 e^{-\psi}$'nin kompakt bir küme üzerindeki integrali neden yakınsar?
:::
