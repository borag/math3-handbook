---
title: "Hesaplamalar"
source: content/G5-algebraic-topology/08-cellular-homology/04-cell-computations.md
source_hash: "754fa7cf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sınır formülü her hesabı, ters görüntülerin işaretli bir sayımına dönüştürür. İşin çoğunu tek bir araç yapar. $f \colon S^n \to S^n$ olsun ve $g$, $S^n$'nin $f \circ g = f$ olan bir homeomorfizması olsun. $x$ bir noktanın yalıtılmış bir ters görüntüsü ise $g(x)$ de öyledir. $g(x)$ yakınında $f$ dönüşümü $f \circ g^{-1}$'e eşittir ve $g^{-1}$, $g(x)$'teki yerel grubu $x$'teki yerel gruba yerel derecesiyle gönderir. Bir homeomorfizma her noktayı bir kez örttüğünden, @lem:cell-local-sum gereğince bu yerel derece $\deg g^{-1} = \deg g$'dir. Demek ki
$$ \deg f |_{g(x)} = \deg g \cdot \deg f |_{x} . $$ {#eq:cell-symmetric}
Sözle söylersek, derecesi $1$ olan bir simetri yerel dereceyi kopyalar, derecesi $-1$ olan bir simetri ise onun işaretini tersine çevirir.

## Projektif uzaylar

@prop:cw-projective gereğince $\mathbb{R}P^n$'nin her $0 \le k \le n$ boyutunda bir $e_k$ hücresi vardır ve $e_k$'nin yapıştırma dönüşümü $\varphi \colon S^{k-1} \to \mathbb{R}P^{k-1}$ bölüm dönüşümüdür. Demek ki $0 \le k \le n$ için $C^{\mathrm{CW}}_k(\mathbb{R}P^n) = \mathbb{Z}$'dir ve her $d_k$ bir tam sayıyla çarpmadır.

::: proposition prop:cell-rpn (Gerçek projektif uzaylar) {lean="none: the statement uses the cellular chain complex, which this library has not defined yet"}
$d_k \colon C^{\mathrm{CW}}_k(\mathbb{R}P^n) \to C^{\mathrm{CW}}_{k-1}(\mathbb{R}P^n)$ hücresel sınırı $\pm (1 + (-1)^k)$ ile, yani $k$ tek iken $0$ ile, $k$ çift iken $\pm 2$ ile çarpmadır. Demek ki
$$ H_k(\mathbb{R}P^n) \cong \begin{cases} \mathbb{Z} & k = 0, \text{ ya da } k = n \text{ tek}, \\ \mathbb{Z}/2 & k \text{ tek}, \ 0 < k < n, \\ 0 & \text{öteki durumlarda}. \end{cases} $$
:::

::: proof
$k = 1$ için $1$-hücre, tek köşede bir ilmektir, dolayısıyla @thm:cell-boundary-formula teoreminin 2. maddesi gereğince $d_1 = 0$'dır. $k \ge 2$ olsun ve $f = q \circ \varphi \colon S^{k-1} \to \mathbb{R}P^{k-1} / \mathbb{R}P^{k-2} \cong S^{k-1}$ olsun. $\varphi$ dönüşümü $x$ ve $-x$'i aynı doğruya gönderir, dolayısıyla $S^{k-1}$'in $a$ antipodal dönüşümü için $f \circ a = f$'dir. $e_{k-1}$ açık hücresinin bir $y$ noktasının, $x_{k-1} > 0$ ve $x_{k-1} < 0$ açık yarım kürelerinin her birinde bir tane olmak üzere, $x$ ve $-x$ gibi iki ters görüntüsü vardır.

@prop:cw-projective ispatı gereğince $\varphi$, açık üst yarım küre üzerinde, $e_{k-1}$ açık hücresi üzerine bir homeomorfizmadır. $q$ da açık hücreyi, çökertilen nokta çıkarılmış küre üzerine homeomorf olarak gönderir. Demek ki $f$, $x$'in bir komşuluğunu $y$'nin bir komşuluğu üzerine homeomorf olarak gönderir ve $\deg f |_x = \varepsilon = \pm 1$'dir. @eq:cell-symmetric ve @prop:cell-antipodal önermesinin 1. maddesi gereğince $\deg f |_{-x} = \deg a \cdot \varepsilon = (-1)^k \varepsilon$'dur. Demek ki @lem:cell-local-sum ve @thm:cell-boundary-formula gereğince $d_k = \deg f = \varepsilon (1 + (-1)^k)$'dir. $k \ge 3$ tek sayı iken daha kısa bir yol vardır: $d_{k-1} d_k = 0$'dır ve $d_{k-1} = \pm 2$ birebirdir, dolayısıyla $d_k = 0$'dır.

Hücresel kompleks şudur:
$$ 0 \to \mathbb{Z} \xrightarrow{d_n} \cdots \xrightarrow{0} \mathbb{Z} \xrightarrow{\pm 2} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{\pm 2} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \to 0 , $$
burada $k$ tek sayı iken $d_k = 0$'dır. $0 < k < n$ olan $k$ tek sayıları için $\ker d_k = \mathbb{Z}$ ve $\operatorname{im} d_{k+1} = 2 \mathbb{Z}$'dir; bu $\mathbb{Z}/2$ verir. $0 < k \le n$ olan $k$ çift sayıları için $\ker d_k = 0$'dır. $k = n$ tek sayı iken $\ker d_n = \mathbb{Z}$'dir ve yukarıdan hiçbir şey gelmez. $d_1 = 0$ olduğundan $H_0 = \mathbb{Z}$'dir. @thm:cell-cellular-singular tekil grupları verir.
:::

@fig:cell-rpn-boundary, $k = 2$ ve $k = 3$ için iki ters görüntüyü gösterir. $k = 3$ için $S^2$'nin antipodal dönüşümünün derecesi $-1$'dir, dolayısıyla iki yarım küre $e_2$ hücresini zıt işaretlerle örter ve birbirini götürür. $k = 2$ için $S^1$'in antipodal dönüşümü bir dönmedir ve diskin sınır çemberi $\mathbb{R}P^1$'in çevresinde aynı yönde iki kez dolanır. Bu, @fig:cw-rp2 içindeki $a a$ kelimesidir.

::: figure fig:cell-rpn-boundary {fig=g5-cell-rpn-boundary width=0.9}
$\mathbb{R}P^n$'nin $k$-hücresinin yapıştırma dönüşümü, iki yarım küreyle görülüyor. (a) $k = 2$ için $S^1$ çemberinin iki yarısı da $\mathbb{R}P^1$'in çevresinde aynı yönde bir kez dolanır ve $d_2 = 2$'dir. (b) $k = 3$ için $S^2$'nin iki yarım küresi $2$-hücre üzerine gider ve derecesi $-1$ olan antipodal dönüşüm onları zıt yönlendirmelerle eşler, dolayısıyla $d_3 = 1 - 1 = 0$'dır.
:::

Demek ki $\mathbb{R}P^5$'in homolojisi $\mathbb{Z}$, $\mathbb{Z}/2$, $0$, $\mathbb{Z}/2$, $0$, $\mathbb{Z}$, $\mathbb{R}P^4$'ünki ise $\mathbb{Z}$, $\mathbb{Z}/2$, $0$, $\mathbb{Z}/2$, $0$'dır. $H_n(\mathbb{R}P^n)$ üst grubu $n$ tek iken $\mathbb{Z}$, $n$ çift iken $0$'dır. Bölüm 11 bunu yönlendirilebilirlik olarak okur: $\mathbb{R}P^n$, ancak ve ancak $n$ tek sayı ise yönlendirilebilirdir.

::: proposition prop:cell-cpn (Karmaşık projektif uzaylar) {lean="none: the statement uses the cellular chain complex, which this library has not defined yet"}
$k = 0, 2, \ldots, 2n$ için $H_k(\mathbb{C}P^n) \cong \mathbb{Z}$ ve öteki bütün $k$'ler için $H_k(\mathbb{C}P^n) = 0$'dır.
:::

::: proof
@prop:cw-projective gereğince $\mathbb{C}P^n$'nin $0, 2, \ldots, 2n$ çift boyutlarının her birinde bir hücresi vardır, boyutu tek sayı olan hücresi yoktur. Her $d_k$ bir sıfır grubunda başlar ya da biter, dolayısıyla bütün sınırlar $0$'dır ve $H^{\mathrm{CW}}_k = C^{\mathrm{CW}}_k$'dir. Sonra @thm:cell-cellular-singular teoremini kullanın.
:::

Bu ispatta hiçbir yapıştırma dönüşümü incelenmez. Tekil zincirler $H_k(\mathbb{C}P^n)$'yi bu kadar çabuk veremezdi ve $\mathbb{C}P^2$'nin en az köşeli simpleksel kompleksinin bile $9$ köşesi ve $36$ tane dört boyutlu simpleksi vardır. `cellular` paketi iki kompleks ailesini de kurar.

::: algorithm alg:cell-projective (Projektif uzayların hücresel kompleksleri)
1. girdi: $n \ge 1$ ve $\mathbb{R}$ ya da $\mathbb{C}$ cismi
2. $\mathbb{R}$ için: $0 \le k \le n$ için $c_k = 1$ alın ve $1 \le k \le n$ için $D_k$, $1 \times 1$ boyutlu $(1 + (-1)^k)$ matrisi olsun
3. $\mathbb{C}$ için: $0 \le k \le 2n$ olan çift $k$ sayıları için $c_k = 1$ ve tek $k$ sayıları için $c_k = 0$ alın ve her $D_k$, $c_{k-1} \times c_k$ boyutlu boş matris ya da sıfır matrisi olsun
4. $(c, D)$ kompleksinin homolojisini @alg:shom-homology ile bulup döndürün
:::

`examples/G5/cellular/cellular.go` dosyasındaki `RPn` ve `CPn` fonksiyonları @alg:cell-projective algoritmasını izler ve `Homology`, Bölüm 6'nın Smith normal biçimini çağırır. Testler $\mathbb{R}P^3$, $\mathbb{R}P^4$, $\mathbb{R}P^5$ ve $\mathbb{C}P^3$'ün homolojisini @prop:cell-rpn ve @prop:cell-cpn ile karşılaştırarak kontrol eder. Ayrıca $n \le 10$ için, $\mathbb{R}P^n$ ve $\mathbb{C}P^n$'nin hücrelerinden bulunan $\chi$'nin doğru olduğunu kontrol ederler.

## Mercek uzayları

$L$, @prop:cw-lens önermesindeki mercek uzayı, yani $\zeta = e^{2 \pi i / m}$ ve her $r_i$, $m$ ile aralarında asal olmak üzere, $\mathbb{Z}/m$'nin $S^{2n-1} \subseteq \mathbb{C}^n$ üzerindeki $g(z) = (\zeta^{r_1} z_1, \ldots, \zeta^{r_n} z_n)$ etkisinin yörünge uzayı olsun. $0, 1, \ldots, 2n - 1$ boyutlarının her birinde bir hücresi vardır ve $L(m, r)$; $n = 2$, $r_1 = 1$, $r_2 = r$ durumudur. $(2k - 2)$-hücre, $j > k$ için $z_j = 0$ olan ve $z_k$'si gerçek ve pozitif olan noktaların $\pi(z)$ yörüngelerinin kümesidir. Pozitif bir gerçek $z_k$ sayısının $g$ altındaki yörüngesi, $r_k$ ile $m$ aralarında asal olduğundan, $m$ ışından oluşur.

Demek ki açık $(2k - 1)$-hücre $\pi(W)$'dir; burada $W$, $S^{2k-1}$'in $0 < \arg z_k < 2 \pi / m$ olan noktalarının kümesidir. $W$'nin aynı yörüngedeki iki noktası, $j r_k \equiv 0 \pmod m$ olan bir $g^j$ kadar farklıdır, dolayısıyla $g^j$ birim dönüşümdür. Demek ki $\pi$, $W$'yi açık hücre üzerine homeomorf olarak gönderir ve $g^0 W, \ldots, g^{m-1} W$ ikişer ikişer ayrıktır.

$2k$-hücre, $\pi \colon S^{2k-1} \to \pi(S^{2k-1})$ yörünge dönüşümüyle yapıştırılır (@prop:cw-lens). Açık $(2k - 1)$-hücrenin tümleyenini çökertin ve bileşkeye $f$ deyin. Açık hücrenin bir $y$ noktasının, her $g^j W$ kümesinde bir tane olmak üzere $m$ ters görüntüsü vardır. Her $g^j$ dönüşümü $t \mapsto (e^{2 \pi i t j r_1 / m} z_1, \ldots, e^{2 \pi i t j r_k / m} z_k)$ ile birim dönüşüme homotoptur, dolayısıyla $\deg g^j = 1$'dir. $f$ dönüşümü $W$'yi, çökertilen nokta çıkarılmış küre üzerine homeomorf olarak gönderir, dolayısıyla $W$'deki ters görüntüdeki yerel derecesi bir $\varepsilon = \pm 1$'dir. $f \circ g = f$ olduğundan @eq:cell-symmetric, $m$ yerel derecenin hepsinin $\varepsilon$'a eşit olduğunu gösterir. Demek ki $1 \le k \le n - 1$ için $d_{2k} = \pm m$'dir.

İndisi tek sayı olan $d_{2k-1}$ sınırları $0$'dır. $k = 1$ için bu, $L$'nin tek köşesi olduğundan, @thm:cell-boundary-formula teoreminin 2. maddesidir. $k \ge 2$ için $d_{2k-2} d_{2k-1} = 0$'dır ve $d_{2k-2} = \pm m$ birebirdir, dolayısıyla $d_{2k-1} = 0$'dır. @exr:cell-lens aynısını @prop:cw-lens önermesinin 3. maddesindeki iki yarım küreden bulur. Demek ki $L$'nin hücresel kompleksi şudur:
$$ 0 \to \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{\pm m} \mathbb{Z} \xrightarrow{0} \cdots \xrightarrow{\pm m} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \to 0 , $$
ve $H_k(L)$, $k = 0$ ve $k = 2n - 1$ için $\mathbb{Z}$, $0 < k < 2n - 1$ olan $k$ tek sayıları için $\mathbb{Z}/m$, öteki durumlarda $0$'dır. $L(m, r)$ için bu, $r$ ne olursa olsun, $\mathbb{Z}$, $\mathbb{Z}/m$, $0$, $\mathbb{Z}$'dir. $L(5, 1)$ ile $L(5, 2)$ aynı homotopi tipinde bile değildir, ama homoloji onları birbirinden ayırmaz. $m = 2$ için liste $\mathbb{R}P^{2n-1}$'in listesidir. Sınırlar $r_i$'lere bağlı olmadığından `Lens` fonksiyonu bu kompleksi yalnızca $m$ ve $n$'den kurar. Testler, her $L(5, r)$'yi kapsayan $m = 5$, $n = 2$ durumunu ve $m = 3$, $n = 3$ durumunu kontrol eder.

## Kapalı yüzeyler

$w$, $E$ harfli bir çokgen kelimesi (@def:cw-polygon-word) ve $X_w$ onun yüzeyi olsun. @prop:cw-word-surface gereğince $X_w$, $V$ köşesi, $E$ ayrıtı ve bir $2$-hücresi olan bir CW kompleksidir. Bir $x$ harfi $w$'de iki kez aynı üsle geçiyorsa ona $w$'de *bükülmüş* deyin; böylece $w$, hiçbir harfi bükülmüş olmadığında yönlendirilebilirdir.

::: proposition prop:cell-surfaces (Kapalı yüzeyler) {lean="none: the statement uses the cellular chain complex, which this library has not defined yet"}
$w$, $E$ harfli ve $X_w$ yüzeyinin $V$ köşesi olan bir çokgen kelimesi ve $e$ $2$-hücre olsun.

1. $d_2(e) = \sum \pm 2 x$'tir; toplam, $w$'nin bükülmüş $x$ harfleri üzerindendir ve işaret, $x$ harfi $x \ldots x$ olarak geçtiğinde $+$, $x^{-1} \ldots x^{-1}$ olarak geçtiğinde $-$'dir.
2. $w$ yönlendirilebilir ise $H_2(X_w) \cong \mathbb{Z}$'dir ve onu $j_2 [X_w] = e$ olan $[X_w]$ sınıfı üretir. Ayrıca $H_1(X_w) \cong \mathbb{Z}^{E - V + 1}$'dir.
3. $w$ yönlendirilebilir değilse $H_2(X_w) = 0$ ve $H_1(X_w) \cong \mathbb{Z}^{E - V} \oplus \mathbb{Z}/2$'dir.

Özellikle $H_*(S^2) = (\mathbb{Z}, 0, \mathbb{Z})$, $H_*(M_g) = (\mathbb{Z}, \mathbb{Z}^{2g}, \mathbb{Z})$ ve $H_*(N_h) = (\mathbb{Z}, \mathbb{Z}^{h-1} \oplus \mathbb{Z}/2, 0)$'dır.
:::

::: proof
Madde 1 için @thm:cell-boundary-formula teoremini @sec:cell-cellular kısmındaki yerel derecelerle uygulayın. $x$ ayrıtının içindeki bir noktanın, çokgenin $x$ harfini taşıyan iki kenarının her birinde bir ters görüntüsü vardır. Her birinin yakınında yapıştırma dönüşümü ayrıt boyunca, $x$ harfi için ileri, $x^{-1}$ için geri gider. Bu $+1$ ve $-1$ yerel derecelerini verir, dolayısıyla $x$'in katsayısı iki üssün toplamıdır. $x \ldots x$ olarak geçen bir harf için $2$, $x^{-1} \ldots x^{-1}$ olarak geçen bir harf için $-2$ ve bükülmemiş bir harf için $0$'dır.

Çokgenin sınırı bütün köşelerden ve ayrıtlardan geçen tek bir kapalı yol olduğundan $1$-iskelet bağlantılı bir çizgedir. Demek ki $H_0 \cong \mathbb{Z}$'dir ve $d_1$'in rankı $V - 1$'dir. Onun $K$ çekirdeğinin rankı $E - V + 1$'dir. $\mathbb{Z}^E / K$, $\mathbb{Z}^V$ serbest Abel grubuna gömüldüğünden $K$, $\mathbb{Z}^E$'nin bir direkt toplam terimidir.

$w$ yönlendirilebilir ise $d_2 = 0$'dır. Demek ki $H_2 = \ker d_2 = \mathbb{Z} e$'dir ve @thm:cell-cellular-singular ispatındaki birebir $j_2$ dönüşümü bir üreteci $e$'ye gönderir. Ayrıca $H_1 = K \cong \mathbb{Z}^{E - V + 1}$'dir.

$w$ yönlendirilebilir değilse $u = \sum \pm x$, bükülmüş harflerinin madde 1'deki işaretlerle toplamı olsun. O zaman $d_2(e) = 2 u \neq 0$'dır, dolayısıyla $\ker d_2 = 0$ ve $H_2 = 0$'dır. $d_1(2 u) = 0$ olduğundan $u \in K$ da olur. $u$ vektörünün $\pm 1$ olan bir elemanı vardır, dolayısıyla $\mathbb{Z}^E / \mathbb{Z} u$ serbesttir ve onun $K / \mathbb{Z} u$ alt grubu da serbesttir. Demek ki $\mathbb{Z} u$, rankı $E - V$ olan serbest bir tümleyenle, $K$'nin bir direkt toplam terimidir ve $H_1 = K / 2 \mathbb{Z} u \cong \mathbb{Z}^{E - V} \oplus \mathbb{Z}/2$'dir.

Liste için, $S^2$ $V = 2$ ve $E = 1$ ile $a a^{-1}$ kelimesidir ve $M_g$ ile $N_h$ için $V = 1$'dir (@sec:svk-surfaces); $M_g$ için $E = 2 g$, $N_h$ için $E = h$'dir.
:::

@fig:cell-genus-two, $M_2$'nin sekizgenini gösterir. Sekiz kenarı $a_1 b_1 a_1^{-1} b_1^{-1} a_2 b_2 a_2^{-1} b_2^{-1}$ okunur ve her harf bir kez ileri, bir kez geri yönde geçer, dolayısıyla $d_2 = 0$'dır. $M_g$ yüzeyleri, @sec:svk-surfaces kısmındaki listenin kapalı yönlendirilebilir yüzeyleridir. Her birinde $[M_g]$, dereceler için kullandığımız $H_2$ üretecidir.

::: figure fig:cell-genus-two {fig=g5-cell-genus-two width=0.9}
Bir CW kompleksi olarak, cinsi $2$ olan $M_2$ yüzeyi. (a) $a_1 b_1 a_1^{-1} b_1^{-1} a_2 b_2 a_2^{-1} b_2^{-1}$ kelimeli sekizgen; sekiz köşesinin hepsi tek bir köşedir. (b) Hücreler: bir köşe, $a_1, b_1, a_2, b_2$ olmak üzere dört ilmek ve bir $2$-hücre. Her ilmekten her yönde bir kez geçilir, dolayısıyla $d_2 = 0$ ve $H_1 \cong \mathbb{Z}^4$'tür.
:::

Artık @sec:cell-degree kısmındaki sözü tutabiliriz. $X = M_g$ olsun ve $c \colon X \to X / X^1$ $1$-iskeleti çökertsin. Bölüm uzayı, sınırı çökertilmiş disktir, yani üreteci $\iota_2$ ile verilen bir küredir. @prop:exc-good-pair-quotient ve çiftin dizisinin doğallığı gereğince $c_*$ şu bileşkedir:
$$ H_2(X) \xrightarrow{j_2} H_2(X, X^1) \cong \tilde{H}_2(X / X^1) , $$
ve bu, $[X]$'i $e$'ye, sonra üretece gönderir. Demek ki $c$'nin derecesi $1$'dir. Aynı biçimde $1 \le h < g$ olsun ve $M_g$'nin son $g - h$ kulpunu sıkıştırın: $a_{h+1}, b_{h+1}, \ldots, a_g, b_g$ ilmeklerini köşeye çökertin. Bölüm uzayının bir köşesi, $2 h$ ayrıtı ve $M_h$'nin kelimesi boyunca yapıştırılmış bir $2$-hücresi vardır, dolayısıyla $M_h$'dir. Bölüm dönüşümü $e$'yi $e$'ye gönderir, dolayısıyla bu $M_g \to M_h$ sıkıştırma dönüşümünün derecesi $1$'dir.

## Kürelerin ve simitlerin çarpımları

Sonlu $X$ ve $Y$ CW kompleksleri için, hücrelerin $e_\alpha \times e_\beta$ çarpımları, $X \times Y$ üzerindeki bir CW yapısının hücreleridir [@hatcher2002, Teorem A.6]. Karakteristik dönüşümleri $D^p \times D^q \cong D^{p+q}$ üzerinde $\Phi_\alpha \times \Phi_\beta$'dır. $S^n$ küresinin hücreleri $e^0$ ve $e^n$'dir, dolayısıyla $S^n \times S^m$'nin dört hücresi vardır: $e^0$, $e^n \times e^0$, $e^0 \times e^m$ ve $e^n \times e^m$.

$n, m \ge 1$ için $S^n \times S^m$'nin bütün hücresel sınırları $0$'dır. $e^n \times e^0$ hücresi köşeye sabit bir dönüşümle yapıştırılır; bu $0$ derecesini, $n = 1$ için ise $d_1 = 0$'ı verir. Aynısı $e^0 \times e^m$ için de geçerlidir. En üst hücre, boyutu bir eksik olan bir hücreyle yalnızca $m = 1$ ya da $n = 1$ için kesişebilir. $m = 1$ olsun ve $f$, bu hücrenin $\partial (D^n \times D^1)$ üzerindeki yapıştırma dönüşümünün ardından $e^n \times e^0$ küresi üzerine çökertme olsun. Bu açık hücrenin bir noktasının iki ters görüntüsü vardır: $(x, -1)$ ve $(x, 1)$. Sınır küresinin $r(x, t) = (x, -t)$ yansıması bunların yerlerini değiştirir, derecesi $-1$'dir ve $f \circ r = f$'yi sağlar. Demek ki @eq:cell-symmetric gereğince iki yerel derece birbirini götürür. O hâlde
$$ H_k(S^n \times S^m) \cong \mathbb{Z}^{\#\{ i : k_i = k \}}, \qquad (k_1, k_2, k_3, k_4) = (0, n, m, n + m) , $$ {#eq:cell-sphere-product}
yani $k$ boyutlu hücreler üzerindeki serbest gruptur. Örneğin $S^2 \times S^2$'nin grupları $\mathbb{Z}$, $0$, $\mathbb{Z}^2$, $0$, $\mathbb{Z}$'dir ve $S^2 \times S^1$, @exr:cell-s2-s1 alıştırmasıdır.

$T^n = S^1 \times \cdots \times S^1$ $n$-simidinin, $\{ 1, \ldots, n \}$'nin her $I$ alt kümesi için, boyutu $|I|$ olan bir $e_I$ hücresi vardır. $e_I$ hücresi $i \in I$ için $e_{I \setminus i}$ ile kesişebilir ve $t_i$ koordinatındaki aynı yansıma, yerel derecelerin ikişer ikişer birbirini götürdüğünü gösterir. Demek ki bütün sınırlar $0$'dır ve
$$ H_k(T^n) \cong \mathbb{Z}^{\binom{n}{k}} . $$ {#eq:cell-torus}
Burada $C^{\mathrm{CW}}_*(T^n)$, dereceli grup olarak, derecesi $1$ olan $n$ üreteç üzerindeki dış cebirdir; Bölüm 10 çarpımı da bulur. `Product` fonksiyonu bir çarpımın hücrelerini, [@hatcher2002, Kısım 3.B]'nin ispatladığı $d(e \times f) = d e \times f + (-1)^{\dim e} e \times d f$ sınırıyla kurar. Testler $T^3$, $T^4$, $\mathbb{R}P^2 \times S^1$ ve $\mathbb{R}P^2 \times \mathbb{R}P^2$'yi kontrol eder.

::: check chk:cell-computations
1. $\mathbb{R}P^6$'nın hücresel kompleksini yazın ve homolojisini okuyun.
2. Klein şişesi, $a a b b$ kelimesiyle $N_2$'dir. $d_2$ ve $H_1$'i bulun ve @sec:cell-examples kısmındaki $a b a b^{-1}$ kelimesiyle karşılaştırın.
3. $S^3 \times S^1 \times S^1$'in homolojisini @eq:cell-sphere-product ve aynı yansıma argümanıyla bulun.
:::
