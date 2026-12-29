---
title: "Sonlu dönüşümler ve Chow teoremi"
source: content/N15-several-complex-variables/08-analytic-sets/08-aset-chow.md
source_hash: "bb156b89"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:aset-parametrization kısmındaki parametreleme, lifleri sonlu olan bir dönüşümdür. Bu kısımda böyle dönüşümleri bütün analitik kümeler üzerinde inceliyoruz. Hedef, projektif uzay üzerine bir teoremdir: orada her analitik küme polinomlarla verilir.

$A$, $\Omega \subseteq \mathbb{C}^n$'de bir analitik küme ve $D \subseteq \mathbb{C}^m$ açık olsun. Bir $F : A \to D$ dönüşümü $A$'nın her noktasının yakınında, $\mathbb{C}^n$'nin açık bir alt kümesinden gelen holomorf bir dönüşümün kısıtlaması ise *holomorftur*.

::: definition def:aset-finite (Sonlu dönüşüm) {lean="none: rests on def:aset-analytic"}
Bir **sonlu holomorf dönüşüm** (finite holomorphic map) $F : A \to D$, [[proper-map|has]] olan ve lifleri sonlu olan holomorf bir dönüşümdür.
:::

Burada has olmak yeter. $y$ üzerindeki lif, $\Omega$'da bir analitik kümedir. $F$ has ise lif kompakttır ve @prop:aset-compact gereğince sonludur. $\mathbb{C}$'den $\mathbb{C}$'ye giden $z \mapsto z^2$ dönüşümü sonludur. $zw = 1$ hiperbolünün $z$-eksenine izdüşümünün lifleri sonludur, ama izdüşüm has değildir ve $\{z \ne 0\}$ görüntüsü $\mathbb{C}$'de analitik değildir.

## Sonlu dönüşümler altında görüntüler

Asıl nokta yok etmedir: her seferinde bir değişkeni kaldırırız.

::: lemma lem:aset-projection (Bir noktanın yakınında izdüşüm) {lean="none: rests on thm:wprp-division"}
$B$, $(y, x)$ koordinatlarıyla $\mathbb{C}^m \times \mathbb{C}^n$'de $0$'ın bir komşuluğunda bir analitik küme olsun. $B$'nin $0$ yakınındaki $(0, x)$ biçimli tek noktasının $0$ olduğunu varsayalım. O zaman $0$ merkezli, istediğimiz kadar küçük öyle $E \subseteq \mathbb{C}^m$ ve $V \subseteq \mathbb{C}^n$ polidiskleri vardır ki $p : B \cap (E \times V) \to E$ izdüşümü hastır, görüntüsü $E$'de bir analitik kümedir ve $\dim_0 p(B \cap (E \times V)) = \dim_0 B$'dir.
:::

::: proof
*Bir değişken, $n = 1$.* $B$, $0$ yakınında $x$-eksenini içermediğinden bir $g \in \mathcal{I}(B_0)$ filizi $x$'e göre düzenlidir. Demek ki $\mathcal{I}(B_0)$, $x$'e göre, derecesi $k \ge 1$ olan bir $W$ Weierstrass polinomu içerir. $W, g_1, \dots, g_r$ bu ideali üretsin. $E \times V$, $W$ için iyi ve bütün fonksiyonlar kapanışının yakınında holomorf olacak ve $B$ orada $W = g_1 = \dots = g_r = 0$ ile verilecek kadar küçük olsun. İzdüşüm, @thm:aset-parametrization teoreminin 1. maddesinin ispatındaki gibi, hastır. $y \in E$ için $t_1, \dots, t_k \in V$, $W(y, \cdot)$'nin sıfırları olsun. $\lambda \in \mathbb{C}^r$ için şunu koyun:
$$ R(y, \lambda) = \prod_{i = 1}^{k} \sum_{j = 1}^{r} \lambda_j \, g_j(y, t_i) = \sum_\alpha c_\alpha(y) \, \lambda^\alpha . $$ {#eq:aset-elimination}
$c_\alpha$ fonksiyonları $E$ üzerinde holomorftur. Bunu görmek için $g_j$'nin yerine onun $W$'ye bölümünden kalanı koyun (@thm:wprp-division). Bu, hiçbir $g_j(y, t_i)$ değerini değiştirmez. O zaman $c_\alpha$'lar, katsayıları $\mathcal{O}(E)$'de olan, $t_1, \dots, t_k$'ye göre simetrik polinomlardır ve @thm:splf-symmetric-fundamental gereğince $W$'nin katsayılarının polinomlarıdır. $\lambda$'ya göre $R(y, \cdot)$ polinomu ancak ve ancak çarpanlarından en az biri $0$ ise $0$'dır. Bu, $t_i$'lerden en az birinin $g_1(y, \cdot), \dots, g_r(y, \cdot)$'nin ortak bir sıfırı olduğu anlamına gelir. Demek ki görüntü, bütün $c_\alpha$'ların $0$ olduğu kümedir.

*Boyut, $n = 1$.* $B' \subseteq E$ görüntü olsun. $y$'ye göre bir filiz ancak ve ancak $0$ yakınında $B$ üzerinde sıfırsa $0$ yakınında $B'$ üzerinde sıfırdır, çünkü $B$'nin $y$ üzerindeki noktaları $y \to 0$ için $0$'a gider. Demek ki $\mathcal{O}_m/\mathcal{I}(B'_0) \to \mathcal{O}_{m + 1}/\mathcal{I}(B_0)$ birebirdir. $W$'ye bölme gereğince ikinci halkayı, birincisi üzerinde bir modül olarak, $1, x, \dots, x^{k - 1}$ üretir. @cor:intx-dimension gereğince boyutlar eşittir.

*Daha çok değişken.* $n > 1$ olsun ve lemma $n - 1$ için geçerli olsun. Önce, $E_1 \subseteq \mathbb{C}^{m + n - 1}$ olmak üzere $E_1 \times V_n$ polidiskleriyle, $x_n$ boyunca izdüşüm alırız. $B_1$ görüntüsü $E_1$'de analitiktir. $(0, x_1, \dots, x_{n - 1}) \in B_1$ ise bir $(0, x) \in B$ vardır, dolayısıyla $x = 0$'dır. Tümevarım gereğince $B_1$ için $E \times V' \subseteq E_1$ buluruz. O zaman $E$ ve $V = V' \times V_n$'nin istenen özellikleri vardır: $B \cap (E \times V)$'nin izdüşümü iki has dönüşümün bir bileşkesidir ve boyut iki adımda da aynı kalır.
:::

::: theorem thm:aset-finite (Sonlu dönüşümler altında görüntüler) {lean="none: rests on lem:aset-projection"}
$F : A \to D$ sonlu holomorf bir dönüşüm olsun. O zaman $F(A)$, $D$'de bir analitik kümedir ve her $y \in F(A)$ için
$$ \dim_y F(A) = \max_{x \in F^{-1}(y)} \dim_x A . $$ {#eq:aset-image-dimension}
:::

::: proof
$y_0 \in D$ ve $F^{-1}(y_0) = \{x_1, \dots, x_s\}$ olsun; bu küme boş olabilir. $U_1, \dots, U_s$, $x_i$'lerin ayrık komşulukları olsun. $A \setminus \bigcup_i U_i$ kümesi $A$ içinde kapalıdır, dolayısıyla has $F$ dönüşümü altındaki görüntüsü kapalıdır. Bu görüntü $y_0$'ı içermez. Demek ki $y_0$'ın, $F^{-1}(E_0) \subseteq \bigcup_i U_i$ olan bir $E_0$ komşuluğu vardır. $s = 0$ için $E_0$'ın hiçbir noktası $F(A)$'da değildir.

$i \le s$ için $U_i$, $F$, $U_i$ üzerinde holomorf bir $\tilde F$ dönüşümünün kısıtlaması olacak kadar küçük olsun. $B_i = \{(y, x) : x \in A \cap U_i, \ y = \tilde F(x)\}$ kümesi $\mathbb{C}^m \times U_i$'de analitiktir. Biholomorf $(y, x) \mapsto (y - \tilde F(x), x)$ dönüşümü onu $\{0\} \times (A \cap U_i)$'ye götürür, dolayısıyla $(y_0, x_i)$'deki boyutu $\dim_{x_i} A$'dır. $y_0$ üzerindeki tek noktası $(y_0, x_i)$'dir. @lem:aset-projection gereğince öyle küçük $E_i \ni y_0$ ve $V_i \ni x_i$ polidiskleri vardır ki $F(A \cap V_i) \cap E_i$, $E_i$'de analitiktir ve $y_0$'daki boyutu $\dim_{x_i} A$'dır. $U_i$'lerin yerine $V_i$'leri alır ve onlar için, bütün $E_i$'lerin içinde, $E_0$'ı seçeriz. O zaman $F(A) \cap E_0$, $s$ tane $F(A \cap V_i) \cap E_0$ kümesinin birleşimidir.
:::

Bir durumda bir denklem yeter ve onu yalnızca bir yolla seçebiliriz.

::: lemma lem:aset-monic (Bir monik denklem) {lean="none: rests on thm:aset-finite"}
$e \ge 1$ olmak üzere $E \subseteq \mathbb{C}^e$ bir bölge olsun. $B \ne \emptyset$, $E \times \mathbb{C}$'de, saf boyutu $e$ olan ve $p : B \to E$ izdüşümü has olan bir analitik küme olsun. O zaman sıfır kümesi $B$ olan ve diskriminantı özdeş olarak $0$ olmayan tam olarak bir monik $H \in \mathcal{O}(E)[t]$ polinomu vardır.
:::

::: proof
@thm:aset-finite gereğince $p(B)$, $E$'de saf boyutu $e$ olan bir analitik kümedir. Demek ki bir yuvar içerir ve @lem:aset-identity gereğince $p(B) = E$'dir.

*Yerel varlık.* $y_0 \in E$ olsun ve $t_1, \dots, t_s$, $t$'nin $y_0$ üzerindeki değerleri olsun. @cor:aset-dimension gereğince $B$'nin $(y_0, t_i)$'deki idealini bir $f_i$ filizi üretir ve $f_i$'nin katlı çarpanı yoktur. Lif sonlu olduğundan $f_i$, $t - t_i$'ye göre düzenlidir. @thm:wprp-preparation gereğince $t - t_i$'ye göre bir $H_i$ Weierstrass polinomu alabiliriz. @prop:wprp-discriminant gereğince diskriminantı özdeş olarak $0$ değildir. $H = H_1 \cdots H_s$ olsun. $y_0$ çevresindeki küçük bir $E_0$ polidiski üzerinde $B$'nin bütün noktaları $(y_0, t_i)$ noktalarından birinin yakınındadır, çünkü $p$ hastır. Demek ki $B \cap (E_0 \times \mathbb{C})$, $H$'nin sıfır kümesidir. $i \ne j$ için $H_i$ ve $H_j$'nin $E_0$ üzerindeki sıfırları farklıdır, dolayısıyla $H$'nin diskriminantı özdeş olarak $0$ değildir.

*Teklik.* $H$ ve $\tilde H$, açık bir $E_0$ kümesi üzerinde, diskriminantlarının $0$ olmadığı noktalar yoğun kümeler oluşturan böyle iki polinom olsun. Yoğun ve açık bir kümenin $y$ noktaları üzerinde ikisinin de sıfırları basittir ve bunlar $B$'nin $y$ üzerindeki noktalarıdır. Demek ki orada, süreklilikle de $E_0$ üzerinde, $H = \tilde H = \prod (t - b)$'dir. O hâlde yerel polinomlar, ikisinin tanımlı olduğu yerde uyuşur. $E$ bağlantılı, dolayısıyla derece sabit olduğundan bunlar $E$ üzerinde bir polinom olarak birleşir.
:::

## Chow teoremi

$\mathbb{P}^n$ projektif uzayının bir noktası, $z \in \mathbb{C}^{n + 1} \setminus \{0\}$ vektörlerinin, $\mathbb{C}^* = \mathbb{C} \setminus \{0\}$'daki çarpanlar farkıyla, bir $[z_0 : \dots : z_n]$ sınıfıdır. $z_i \ne 0$ olan noktalar, $j \ne i$ için $z_j/z_i$ koordinatlarıyla, $\mathbb{C}^n$'nin bir kopyasını oluşturur. Bir $V \subseteq \mathbb{P}^n$ alt kümesinin bu $n + 1$ kopyanın her birindeki parçası orada analitikse $V$ bir *analitik kümedir*. $V$'nin *konisi* şudur:

$$ C(V) = \{z \in \mathbb{C}^{n + 1} \setminus \{0\} : [z] \in V\} . $$ {#eq:aset-cone}

$V$ analitikse $C(V)$, $\mathbb{C}^{n + 1} \setminus \{0\}$'da analitiktir: $z_i \ne 0$ olan yerde $V$'nin denklemlerine $z_j/z_i$ koyun.

Homojen bir $p(z_0, \dots, z_n)$ polinomunun sıfırları bütün sınıflardan oluşur. Demek ki sonlu sayıda homojen polinom $\mathbb{P}^n$'de bir küme tanımlar ve bu küme analitiktir. Karşıtı **analitik kümeler üzerine Chow teoremi**dir (Chow's theorem on analytic sets).

::: theorem thm:aset-chow (Chow teoremi) {lean="none: rests on thm:aset-finite and lem:aset-monic"}
Her $V \subseteq \mathbb{P}^n$ analitik kümesi, sonlu sayıda homojen polinomun ortak sıfırlarının kümesidir.
:::

İspatın planı: $e$ boyutlu bir koninin, izdüşümün has olduğu koordinatlar boyunca, $\mathbb{C}^e$'ye izdüşümü alınır. Düzlemdeki bir eğri için bu, bir noktadan izdüşümdür (@fig:aset-projection). Bir doğrusal koordinat daha monik bir denklem verir. Katsayıları homojen ve holomorftur, dolayısıyla polinomdur. Bütün bu denklemlerin birlikte başka sıfırı yoktur.

::: figure fig:aset-projection {fig=n15-aset-projection width=0.9}
$V$ eğrisi üzerinde olmayan bir $q$ noktasından izdüşüm. $q$'dan geçen her doğru $V$ ile sonlu sayıda, burada iki, noktada buluşur. Doğru üzerindeki bir koordinatın iki değeri ikinci dereceden bir polinomun sıfırlarıdır ve polinomun katsayıları doğruya bağlıdır. Düşey doğru, $q$'dan geçen bütün doğruların $\mathbb{P}^1$'ini, içi boş her nokta da bunlardan birini gösterir.
:::

::: proof
$V = \emptyset$ için $z_0, \dots, z_n$'yi, $V = \mathbb{P}^n$ için $0$ polinomunu alın. Öteki bütün durumlarda $C = C(V)$ olsun.

*Adım 1: saf boyut.* $\lambda \in \mathbb{C}^*$ için $z \mapsto \lambda z$ dönüşümü $C$'yi kendisine ve $\operatorname{Reg} C$'yi kendisine götürür. $\mathbb{C}^*z$ kümesi bağlantılıdır, dolayısıyla $z \in \operatorname{Reg} C$ için $\operatorname{Reg} C$'nin bir bileşeninde kalır. O hâlde $C$'nin her indirgenemez bileşeni de bir konidir: $\mathbb{C}^*$ altında değişmez. Her koni, kompakt olan $|z| = 1$ küresiyle kesişir. @thm:aset-global-components gereğince sonlu sayıda bileşen vardır. Bunların her biri sonlu sayıda homojen polinomun sıfır kümesiyse bunların çarpımları $C$'yi verir. Demek ki $C$'nin indirgenemez ve $e$ boyutlu olduğunu varsayabiliriz. Bir $\mathbb{C}^*z$ kümesi içerir, dolayısıyla $e \ge 1$'dir ve $C \ne \mathbb{C}^{n + 1} \setminus \{0\}$ olduğundan $e \le n$'dir.

*Adım 2: koordinatlar.* $\mathbb{C}^{n + 1}$ üzerinde, doğrusal bağımsız ve $C$ üzerinde ortak sıfırı olmayan $u_1, \dots, u_e$ doğrusal formlarını buluruz. $C^0 = C$ olsun. $u_1, \dots, u_i$ bulunmuşsa $C^i$, onların $C$ üzerindeki ortak sıfırlarının kümesi olsun. Bu bir konidir ya da boştur ve Adım 1'deki gibi sonlu sayıda bileşeni vardır. Bunların her birinde bir nokta seçin ve bu noktalarda $0$ olmayan, $u_1, \dots, u_i$'nin bir bileşimi de olmayan bir $u_{i + 1}$ doğrusal formu seçin. @lem:aset-identity gereğince $u_{i + 1}$, $C^i$'nin bir filizinin hiçbir indirgenemez bileşeni üzerinde özdeş olarak $0$ değildir. Demek ki @cor:aset-cut gereğince boyut en az 1 düşer: $\dim C^{i + 1} \le \dim C^i - 1$. $e$ adımdan sonra $\dim C^e \le 0$'dır. Ama boş olmayan bir koninin boyutu en az 1'dir. O hâlde $C^e = \emptyset$'dir.

Doğrusal bir koordinat değişiminden sonra $z' = (u_1, \dots, u_e) \in \mathbb{C}^e$ ve $z'' \in \mathbb{C}^{n + 1 - e}$ ile $z = (z', z'')$'dir ve $C$ üzerinde $z' \ne 0$'dır. $|z'|$ fonksiyonunun kompakt $C \cap \{|z| = 1\}$ kümesi üzerinde bir $c > 0$ minimumu vardır. Demek ki
$$ c \, |z| \le |z'| \le |z| \text{, bütün şunlar için: } z \in C . $$ {#eq:aset-cone-bound}

*Adım 3: her doğrusal form için bir denklem.* $E = \mathbb{C}^e \setminus \{0\}$ bir bölge olsun. @eq:aset-cone-bound gereğince $C \to E$, $z \mapsto z'$ izdüşümü hastır. $\ell$, $z''$'ye göre bir doğrusal form olsun. $F_\ell : C \to E \times \mathbb{C}$, $z \mapsto (z', \ell(z''))$ dönüşümü de hastır. Demek ki @thm:aset-finite gereğince onun $C_\ell$ görüntüsü saf boyutu $e$ olan bir analitik kümedir. $C$ üzerinde $|\ell(z'')| \le |\ell||z'|/c$ olduğundan $C_\ell \to E$ izdüşümü hastır. @lem:aset-monic gereğince sıfır kümesi $C_\ell$ olan ve diskriminantı özdeş olarak $0$ olmayan tam olarak bir monik polinom vardır:
$$ H_\ell(z', t) = t^k + a_1(z') \, t^{k - 1} + \dots + a_k(z') , \qquad a_j \in \mathcal{O}(E) , $$ {#eq:aset-chow-equation}
$\lambda \in \mathbb{C}^*$ için, $C_\ell$ değişmez olduğundan, $\lambda^{-k}H_\ell(\lambda z', \lambda t)$ polinomunun özellikleri aynıdır. Demek ki $H_\ell$'ye eşittir. Bu, $a_j(\lambda z') = \lambda^ja_j(z')$ demektir.

*Adım 4: katsayılar polinomdur.* Bu formül gereğince $|a_j(z')| \le |z'|^j \max_{|v| = 1} |a_j(v)|$'dir. Demek ki $a_j$, $0$ yakınında sınırlıdır. $0$ noktası $\mathbb{C}^e$'de boyutu $0 \le e - 1$ olan bir analitik kümedir. @thm:aset-riemann gereğince $a_j$, $\mathbb{C}^e$ üzerinde holomorf bir fonksiyona genişler. $a_j(\lambda z') = \lambda^ja_j(z')$'nin iki tarafının Taylor serilerini karşılaştırırız. Yalnızca derecesi $j$ olan terimler kalır. Demek ki $a_j$, $j$. dereceden homojen bir polinomdur ya da $0$'dır ve $h_\ell(z) = H_\ell(z', \ell(z''))$, $k$. dereceden homojen bir polinomdur. $C$ üzerinde sıfırdır.

*Adım 5: başka sıfır yoktur.* $q = (q', q'') \ne 0$, $C$'de olmasın. $q' = 0$ ise $\ell(q'') \ne 0$ olan bir $\ell$ seçin. $j \ge 1$ olan bütün $a_j$'ler $0$'da sıfırdır, dolayısıyla $h_\ell(q) = \ell(q'')^k \ne 0$'dır. $q' \ne 0$ ise $(q', x_1), \dots, (q', x_m)$, $C$'nin $q'$ üzerindeki noktaları olsun. Bunlar $q$'dan farklıdır. Bütün $i$'ler için $\ell(q'') \ne \ell(x_i)$ olan bir $\ell$ seçin. O zaman $(q', \ell(q''))$, $C_\ell$'de değildir, dolayısıyla $h_\ell(q) \ne 0$'dır. O hâlde $C$, bütün $h_\ell$'lerin $\mathbb{C}^{n + 1} \setminus \{0\}$'daki ortak sıfırlarının kümesidir. @thm:noeth-hilbert-basis gereğince $h_\ell$'lerden sonlu sayıdası, hepsinin idealini üretir. Bu sonlu sayıda polinom $V$'yi tanımlar.
:::

::: example ex:aset-twisted-cubic (Burulmuş kübik)
$V \subseteq \mathbb{P}^3$, $[s^3 : s^2t : st^2 : t^3]$ noktalarının kümesi olsun. Onun konisi üzerinde $z_0 = z_3 = 0$, $s = t = 0$ verirdi. Demek ki $z' = (z_0, z_3)$ ve $z'' = (z_1, z_2)$ alırız. Burada $e = 2$'dir. $\ell = z_1 + cz_2$ olsun. Koni üzerinde $z_1^3 = z_0^2z_3$, $z_2^3 = z_0z_3^2$ ve $z_1z_2 = z_0z_3$'tür. Demek ki
$$ \ell^3 = z_1^3 + c^3z_2^3 + 3c \, z_1z_2 \, \ell = z_0^2z_3 + c^3z_0z_3^2 + 3c \, z_0z_3 \, \ell . $$
İspattaki polinom şudur:
$$ H_\ell(z_0, z_3, t) = t^3 - 3c \, z_0z_3 \, t - z_0^2z_3 - c^3z_0z_3^2 . $$ {#eq:aset-cubic}
$z_0z_3 \ne 0$ olan bir nokta üzerinde koninin üç noktası vardır; $z_0^2z_3$'ün $z_1$ kökünün her seçimi için bir tane. Demek ki derecenin 3 olması doğrudur. $t = z_1 + cz_2$ koyar ve $c$'nin kuvvetlerine göre sıralarız. Katsayılar şunlardır:
$$ z_1^3 - z_0^2z_3 , \quad 3z_1(z_1z_2 - z_0z_3) , \quad 3z_2(z_1z_2 - z_0z_3) , \quad z_2^3 - z_0z_3^2 . $$ {#eq:aset-cubic-equations}
Bütün $h_\ell$'ler bir noktada ancak ve ancak bu dört polinom orada sıfırsa sıfırdır. Teorem gereğince $V$'yi tanımlarlar. $V$'nin alışılmış denklemleri ikinci dereceden üç tanedir: $z_0z_2 - z_1^2$, $z_1z_3 - z_2^2$ ve $z_0z_3 - z_1z_2$. İspat yalnızca üçüncü dereceden denklemler bulur, ama sıfır kümesi aynıdır.
:::

$\mathbb{C}^n$'de teorem yanlıştır. $A = \{e^z = w\}$ kümesi $\mathbb{C}^2$'de analitiktir. $p$, $A$ üzerinde $p = 0$ olan bir polinom olsun. $w \ne 0$ için $e^{z_0} = w$ olan bir $z_0$ seçin. O zaman bütün $m$ tam sayıları için $p(z_0 + 2\pi im, w) = 0$'dır, dolayısıyla $p(\cdot, w) = 0$'dır. O hâlde $p = 0$'dır. Projektif uzayın kompaktlığı gereklidir: $A$ kümesinin $\mathbb{P}^2$'de analitik bir kapanışı yoktur.

`examples/N15/analytic-sets/` içindeki programlar $t \mapsto (t^a, p(t))$ eğrileri için böyle denklemleri kesin rasyonel sayılarla bulur. $x$ üzerindeki noktalar $t^a = x$'in $a$ tane $t$ köküne aittir. Program $p(t)$ değerlerinin kuvvet toplamlarını ve bunlardan katsayıları bulur:

```go file=examples/N15/analytic-sets/curve.go region=eliminate
// Eliminate returns c[0] = 1, c[1], ..., c[a] such that
// T^a + c[1](x) T^(a-1) + ... + c[a](x) is the product of T - p(t) over the
// a roots t of t^a = x.
func Eliminate(a int, p Poly) []Poly {
    s := make([]Poly, a+1) // s[m] is the sum of p(t)^m over the roots t
    power := P(1)
    for m := 1; m <= a; m++ {
        power = power.Times(p)
        for i := 0; i < len(power); i += a {
            term := new(big.Rat).Mul(power[i], big.NewRat(int64(a), 1))
            s[m] = append(s[m], term) // only powers of t^a have a sum
        }
    }
    c := make([]Poly, a+1)
    c[0] = P(1)
    for m := 1; m <= a; m++ {
        for j := range m {
            c[m] = c[m].Plus(c[j].Times(s[m-j]), big.NewRat(-1, int64(m)))
        }
    }
    return c
}
```

::: check chk:aset-chow
1. $V \subseteq \mathbb{P}^2$, $[s^3 : st^2 : t^3]$ noktalarının kümesi olsun. $z_0, z_1, z_2$ koordinatlarından hangileri $z'$ olabilir? $V$'nin polinomunu ispatın yöntemiyle bulun.
2. $\{[1 : z : w] : zw = 1\}$ neden $\mathbb{P}^2$'de bir analitik küme değildir? Hangi noktalar eksiktir?
:::
