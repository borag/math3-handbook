---
title: Bir küme üzerinde sıfır olan fonksiyonlar
source: content/G9-differential-topology/01-sard-theorem/03-msrd-flat.md
source_hash: "74ef49f5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f$, düzlemde $C^k$ sınıfından ve bir $A$ kümesi üzerinde sıfır olan bir fonksiyon olsun. $f$, $A$'nın bir noktasının yakınında ne kadar küçüktür? $f(x, y) = y$ alalım ve $A$, $y = 0$ doğrusu olsun. O zaman $f$, $A$'ya olan uzaklık kadar büyüktür, ama $A$ üzerinde yürürsek $f$ hep $0$'dır. Öte yandan, @fig:msrd-opening içindeki $C$ Cantor kümesiyle $A = C \times C$ alalım. Bu küme üzerinde sıfır olan bir fonksiyonun her iki kısmi türevi de bu küme üzerinde $0$'a eşittir, çünkü $A$'nın her noktası, her iki yönde de $A$'nın noktalarının bir limitidir. Bunu yineleyerek $f$'nin ve $k$ mertebesine kadar (bu mertebe dahil) bütün türevlerinin $A$ üzerinde sıfır olduğunu görürüz.

Genel olarak bir küme bir karışımdır. Bu kısmın A. P. Morse'a ait olan lemması iki tür noktayı birbirinden ayırır [@morse1939]. İspatın Norton'ın verdiği biçimini izliyoruz [@norton1986].

## Lemma

$B \subseteq \mathbb{R}^d$ pozitif yarıçaplı kompakt bir yuvar ve $U \subseteq \mathbb{R}^m$ açık olsun. $B$'nin $U$ içine bir $C^1$ gömmesi, $B$'nin bir komşuluğu üzerinde $C^1$ sınıfından, türevleri birebir olan birebir bir dönüşüme genişleyen bir $\psi \colon B \to U$ dönüşümüdür.

::: lemma lem:msrd-flat (Morse ayrışım lemması) {lean="none: Mathlib has no decomposition lemma of this kind"}
$m, k \geq 0$ tam sayılar, $U \subseteq \mathbb{R}^m$ açık ve $A \subseteq U$ herhangi bir alt küme olsun. O zaman $A = A_0 \cup A_1 \cup A_2 \cup \cdots$ olacak şekilde sayılabilir bir $A_0$ kümesi ve en çok sayılabilir sayıda $A_1, A_2, \dots$ kümesi vardır. Her $i \geq 1$ için, $1 \leq m_i \leq m$ olmak üzere $m_i$ boyutlu kompakt bir $B_i$ yuvarının $A_i \subseteq \psi_i(B_i)$ koşulunu sağlayan bir $\psi_i \colon B_i \to U$ $C^1$ gömmesi vardır. Bunların şu özelliği vardır. $f \colon U \to \mathbb{R}$, $C^k$ sınıfından olsun ve $A$ üzerinde $f = 0$ olsun. O zaman her $i$ ve her $\varepsilon > 0$ için öyle bir $\delta > 0$ vardır ki şu sağlanır:
$$ |f(\psi_i(x))| \leq \varepsilon |x - y|^k \qquad \text{bütün } x, y \in B_i \text{ için; burada } \psi_i(y) \in A_i \text{ ve } |x - y| < \delta . $$ {#eq:msrd-flat}
:::

Buna **Morse ayrışım lemması** (Morse's decomposition lemma) denir. Parçalar $A$'ya ve $k$'ye bağlıdır, ama $f$'ye bağlı değildir. @fig:msrd-flat içinde bir parça bir eğri üzerinde durur.

::: figure fig:msrd-flat {fig=g9-msrd-flat width=0.95}
(a) Bir kısmı bir $\psi(B)$ eğrisinde olan bir $A$ kümesi. (b) $A$ üzerinde $f = 0$ olan bir $f$ fonksiyonu, eğri boyunca. Parçanın her $y$ noktasının yakınında grafik $-\varepsilon|x - y|^k$ ile $\varepsilon|x - y|^k$ arasında kalır.
:::

::: proof
İspat her seferinde bir boyutu ya da bir türevi ortadan kaldırır. $A$'nın bazı noktalarında, $A$ üzerinde sıfır olan bir fonksiyonun $0$ olmayan bir türevi vardır. Orada $A$ bir grafiğin içinde yatar ve bir boyut kaybederiz. Öbür noktalarda bütün birinci türevler sıfırdır ve bir türev kaybederiz.

$P(m, k)$, $m$ ve $k$ sayıları için ve bütün $U$ ve $A$ için iddia olsun. $k = 0$ için $|x - y|^0$ ifadesini $1$ olarak okuruz.

*$m = 0$ durumu.* O zaman $U$'nun en çok bir noktası vardır ve $A_0 = A$ alınır.

*$k = 0$, $m \geq 1$ durumu.* $U$ açık kümesi, sayılabilir sayıda $B_i \subseteq U$ kompakt yuvarının birleşimidir. $\psi_i$ içerme dönüşümü ve $A_i = A \cap B_i$ olsun. Sürekli bir $f$ fonksiyonu $B_i$ üzerinde düzgün süreklidir ve $y \in A_i$ için $f(y) = 0$ olur. Bu, @eq:msrd-flat eşitsizliğidir.

*Adım.* $m, k \geq 1$ olsun ve $P(m-1, k)$ ile $P(m, k-1)$ iddialarının geçerli olduğunu varsayalım. $\mathcal{F}$, $U$ üzerinde $C^k$ sınıfından olan ve $A$ üzerinde sıfır olan fonksiyonların kümesi olsun. $A'$, bir $g \in \mathcal{F}$ için $dg_p \neq 0$ olan $p \in A$ noktalarının kümesi ve $A'' = A \setminus A'$ olsun. Her ikisini de ayrıştırırız.

*$A'$'nın noktaları.* $p \in A'$ olsun ve $dg_p \neq 0$ olan bir $g \in \mathcal{F}$ alalım. $A$'nın bütün noktaları $g$'nin sıfırlarıdır. $m = 1$ ise $g$, $p$ yakınında birebirdir, dolayısıyla $p$, $A$'nın yalıtılmış bir noktasıdır. $A$'nın yalıtılmış noktalarının kümesi sayılabilirdir, çünkü $\mathbb{R}$ ikinci sayılabilirdir. Bu noktaları $A_0$'a koyarız. $m \geq 2$ olsun. Kapalı fonksiyon teoremi (@thm:implicit-function) gereğince $p$'nin $U$ içinde bir $V$ komşuluğu, bir $W \subseteq \mathbb{R}^{m-1}$ açık kümesi ve $C^k$ sınıfından bir $h \colon W \to \mathbb{R}$ fonksiyonu vardır ve bunlar için şu geçerlidir. Koordinatların bir permütasyonundan sonra, $g$'nin $V$ içindeki sıfırları $w \in W$ olmak üzere $(w, h(w))$ noktalarıdır. Buna göre $\varphi(w) = (w, h(w))$, $C^k$ sınıfından, türevi birebir olan birebir bir $W \to U$ dönüşümüdür ve $A \cap V \subseteq \varphi(W)$ olur. $\mathbb{R}^m$'nin her alt kümesi bir [[lindelof-space|Lindelöf uzayı]]dır. Bu yüzden bu $V$ kümelerinin sayılabilir sayıda olanı $A'$'yı örter ve bir $A \cap V$ kümesini ayrıştırmak yeterlidir.

Şimdi $P(m-1, k)$ iddiasını $W$'ye ve $E = \varphi^{-1}(A)$ kümesine uygulayalım. Bu, sayılabilir bir $E_0$ kümesi, $E_i$ parçaları ve $\chi_i \colon B_i \to W$ $C^1$ gömmelerini verir. Sayılabilir küme olarak $\varphi(E_0)$ kümesini, parçalar olarak $\varphi(E_i) \subseteq A$ kümelerini ve dönüşümler olarak $\psi_i = \varphi \circ \chi_i$ dönüşümlerini alırız. $\chi_i$ dönüşümü $B_i$'nin bir komşuluğuna genişler ve daha küçük bir komşuluk $W$ içine gider. Dolayısıyla $\psi_i$ bir $C^1$ gömmesidir.

$f \in \mathcal{F}$ olsun. O zaman $f \circ \varphi$, $W$ üzerinde $C^k$ sınıfındandır ve $E$ üzerinde sıfırdır. Bu yüzden @eq:msrd-flat eşitsizliği $f \circ \varphi$, $\chi_i$ ve $E_i$ için geçerlidir. $(f \circ \varphi)(\chi_i(x)) = f(\psi_i(x))$ olur. $\varphi$ birebir olduğundan, $\chi_i(y) \in E_i$ ile $\psi_i(y) \in \varphi(E_i)$ aynı anlama gelir. Dolayısıyla bu, $f$, $\psi_i$ ve $\varphi(E_i)$ parçası için @eq:msrd-flat kestirimidir.

*$A''$'nün noktaları.* $P(m, k-1)$ iddiasını $U$'ya ve $A''$ kümesine uygulayalım. Bu, sayılabilir bir küme ve $\psi_i \colon B_i \to U$ $C^1$ gömmeleriyle birlikte $D_i \subseteq A''$ parçalarını verir. Bu parçaların $k$ üssü için de @eq:msrd-flat eşitsizliğini sağladığını gösterelim. $f \in \mathcal{F}$ olsun. $A''$'nün tanımı gereğince $\partial_1 f, \dots, \partial_m f$ kısmi türevleri $A''$ üzerinde sıfırdır. Bunlar $C^{k-1}$ sınıfındandır. $\varepsilon > 0$ olsun. Her $i$ için öyle bir $\delta > 0$ vardır ki şu sağlanır:
$$ |\partial_j f(\psi_i(z))| \leq \varepsilon |z - y|^{k-1} \qquad \text{şu değerler için: } z, y \in B_i, \ \psi_i(y) \in D_i, \ |z - y| < \delta \text{ ve bütün } j . $$ {#eq:msrd-flat-gradient}
$x, y \in B_i$, $\psi_i(y) \in D_i$ ve $|x - y| < \delta$ olsun. $B_i$ yuvarı dışbükeydir, bu yüzden $0 \leq t \leq 1$ olmak üzere $z_t = y + t(x - y)$ noktaları $B_i$ içindedir ve $|z_t - y| = t|x - y|$ olur. $F(t) = f(\psi_i(z_t))$ fonksiyonu $C^1$ sınıfındandır. $\Lambda$, $\psi_i$'nin türevinin normunun $B_i$ üzerindeki maksimumu olsun. Zincir kuralı ve @eq:msrd-flat-gradient gereğince şu elde edilir:
$$ |F'(t)| \leq \sqrt{m} \, \varepsilon |z_t - y|^{k-1} \cdot \Lambda |x - y| \leq \sqrt{m} \, \Lambda \varepsilon |x - y|^k . $$ {#eq:msrd-flat-integral}
$F(0) = f(\psi_i(y)) = 0$ olduğundan, $0$'dan $1$'e integral almak $|f(\psi_i(x))| \leq \sqrt{m} \, \Lambda \varepsilon |x - y|^k$ verir. $\sqrt{m} \, \Lambda$ çarpanı yalnızca $m$'ye ve $i$'ye bağlıdır ve $\varepsilon$ keyfîdir. Bu, @eq:msrd-flat eşitsizliğidir.

$m$ üzerinde ve her $m$ için $k$ üzerinde tümevarımla lemma geçerlidir.
:::

::: pitfall pit:msrd-c1-parameter (Gömmeler yalnızca C¹ sınıfındandır)
$f \circ \psi_i$ için Taylor formülü @eq:msrd-flat eşitsizliğini ispatlamaz. $\psi_i$ dönüşümü, sınıfları $C^k$'den $C^1$'e kadar inen grafiklerin bir bileşkesidir. Bu yüzden $f \circ \psi_i$ genel olarak yalnızca $C^1$ sınıfındandır. İspat her seferinde bir türev alır ve her biri için zincir kuralını yalnızca bir kez kullanır.
:::

::: example ex:msrd-flat-mixture (Bir tarak)
$C$ bir Cantor kümesi olmak üzere $A = C \times \mathbb{R}$ olsun. $A$ üzerinde sıfır olan $C^1$ sınıfından bir $f$ fonksiyonu için $A$ üzerinde $\partial_y f = 0$ olur, çünkü $A$ düşey doğrulardan oluşur. Ayrıca $A$ üzerinde $\partial_x f = 0$ olur, çünkü $C$'nin hiçbir noktası yalıtılmış değildir. Dolayısıyla $A' = \varnothing$ olur ve parçalar düzlemdeki disklerdir. Her doğru doğal bir parça olurdu, ama sayılamaz sayıda doğru vardır.
:::

::: check chk:msrd-flat
1. $A$, $\mathbb{R}^2$'deki iki koordinat ekseninin birleşimi ve $k = 1$ olsun. $A'$ ve $A''$ kümelerini bulun.
2. $m = 1$ ve $k = 2$ olsun. $A = K$ için ve $A = \mathbb{Z}$ için parçaları betimleyin.
3. İspat, $B_i$ yuvarlarının dışbükey olduğunu nerede kullanır?
:::
