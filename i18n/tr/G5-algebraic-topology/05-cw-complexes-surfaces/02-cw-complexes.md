---
title: "CW kompleksleri"
source: content/G5-algebraic-topology/05-cw-complexes-surfaces/02-cw-complexes.md
source_hash: "dbce8c18"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:cw-examples kısmındaki simit ve küreler aşama aşama kuruldu: önce noktalar, sonra $1$-hücreler, sonra $2$-hücreler. Bu kısım aşamaları bir tanıma dönüştürür. Sonra projektif uzaylara, her boyutta bir hücresi olan bir yapı verir ve her boyutta hücreleri olan iki uzay kurar.

## Tanım

::: definition def:cw-complex (CW kompleksi)
Bir **CW kompleksi** (CW complex), üç koşulu sağlayan bir $X^0 \subseteq X^1 \subseteq X^2 \subseteq \cdots$ alt uzaylar dizisiyle birlikte bir $X$ uzayıdır.

1. $X^0$ ayrık topolojili bir uzaydır.
2. Her $n \ge 1$ için $X^n$ uzayı, $X^{n-1}$'den, bir $J_n$ kümesindeki $\alpha$'lar için $D^n_\alpha$ $n$-hücrelerini $\varphi_\alpha \colon S^{n-1} \to X^{n-1}$ dönüşümleri boyunca yapıştırarak elde edilir.
3. $X$, $X^n$'lerin birleşimidir ve bir $F \subseteq X$ kümesi, ancak ve ancak her $n$ için $F \cap X^n$, $X^n$ içinde kapalı ise kapalıdır.

$X^n$ uzayı $X$'in **$n$-iskeleti**dir ($n$-skeleton). Bir $n$ için $X = X^n$ ise böyle en küçük $n$, $X$'in *boyutudur*. Hepsi birlikte sonlu sayıda hücresi varsa kompleks *sonludur*.
:::

::: lean def:cw-complex
:::

Koşul 3'teki topoloji, iskeletlerin *zayıf topolojisidir*. $X = X^n$ ise koşul 3 kendiliğinden sağlanır, çünkü $F \cap X^n = F$ olur. Demek ki bu koşul yalnızca $X$'in her boyutta hücreleri olduğunda önemlidir.

Bir CW kompleksi kurmak için $J_n$ kümelerini ve $\varphi_\alpha$ dönüşümlerini her seferinde bir boyut olmak üzere seçer, sonra birleşime zayıf topolojiyi veririz. @sec:cw-examples kısmındaki simitte $J_0$, $J_1$ ve $J_2$'nin $1$, $2$ ve $1$ elemanı vardır. $S^n$ küresinin iki yapısı vardır: bir $0$-hücre ve bir $n$-hücre, ya da $n$'ye kadar her boyutta iki hücre. Topolojik çizge (@def:svk-graph), boyutu en çok $1$ olan bir CW kompleksidir.

::: definition def:cw-characteristic-map (Karakteristik dönüşüm ve yapıştırma dönüşümü)
$X$ bir CW kompleksi ve $\alpha \in J_n$ olsun. $\alpha$ hücresinin **karakteristik dönüşüm**ü (characteristic map) $\Phi_\alpha \colon D^n \to X$, yapıştırmanın $D^n_\alpha \to X^n$ dönüşümü ile ardından gelen, $X^n$'nin $X$'e içerme dönüşümünün bileşkesidir. Bunun $S^{n-1}$'e kısıtlaması $\varphi_\alpha \colon S^{n-1} \to X^{n-1}$ dönüşümüdür; bu, hücrenin **yapıştırma dönüşümü**dür (attaching map). $e_\alpha = \Phi_\alpha(\operatorname{int} D^n)$ görüntüsü *açık hücre*, $\Phi_\alpha(D^n)$ ise *kapalı hücredir*. Bir $x \in X^0$ $0$-hücresi için açık hücre, kapalı hücre ve $\Phi_x \colon D^0 \to X$'in görüntüsü $x$ noktasıdır.
:::

::: lean def:cw-characteristic-map
:::

@lem:cw-attach gereğince $\Phi_\alpha$ dönüşümü $\operatorname{int} D^n$'yi homeomorfizmayla $e_\alpha$ üzerine gönderir ve $e_\alpha$, $X^n$ içinde açıktır. Ama $e_\alpha$'nın $X$ içinde açık olması gerekmez, çünkü ona daha yüksek boyutlu hücreler yapışır. Örneğin simidin $a$ $1$-hücresi $T^2$ içinde açık değildir, çünkü $a$'nın bir noktasının çevresindeki her disk $2$-hücreyle kesişir. Kapalı hücre kompakt bir kümenin görüntüsüdür, bu yüzden kompakttır (@thm:tcpt-image). Süreklilik gereğince $e_\alpha$'nın kapanışı içindedir.

::: lemma lem:cw-topology (Bir CW kompleksinin topolojisi) {lean="none: this library has parts 2 and 3 in another form, but not part 1"}
$X$ bir CW kompleksi olsun.

1. Her $X^n$ iskeleti $X$'in kapalı bir alt kümesidir ve $X^n$'nin topolojisi alt uzay topolojisidir.
2. $X$, bütün boyutlardaki açık hücrelerinin ayrık birleşimidir.
3. Bir $F \subseteq X$ kümesi, ancak ve ancak her $n$ boyutundaki her $\alpha$ hücresi için $\Phi_\alpha^{-1}(F)$, $D^n$ içinde kapalı ise kapalıdır. Demek ki $X$, karakteristik dönüşümlerinin varış topolojisini taşır (@def:tmap-final) ve $X$'ten bir uzaya giden bir $f$ dönüşümü, ancak ve ancak her $f \Phi_\alpha$ sürekli ise süreklidir.
:::

::: proof
Madde 1 için, @lem:cw-attach $X^{m-1}$'in $X^m$'nin kapalı bir alt uzayı olduğunu söyler. Tümevarımla, $n \le m$ için $X^n$, $X^m$'nin kapalı bir alt uzayıdır. $C \subseteq X^n$, $X^n$ içinde kapalı olsun. $m \le n$ için $C \cap X^m$ kümesi, $X^n$'nin $X^m$ alt uzayı içinde kapalıdır. $m > n$ için $C$ kümesi $X^n$ içinde, $X^n$ de $X^m$ içinde kapalıdır, bu yüzden $C$, $X^m$ içinde kapalıdır. @def:cw-complex tanımının 3. koşulu gereğince $C$, $X$ içinde kapalıdır. $C = X^n$ ile bu, $X^n$'nin $X$ içinde kapalı olduğunu gösterir. Tersine, $F$, $X$ içinde kapalı ise koşul 3 gereğince $F \cap X^n$, $X^n$ içinde kapalıdır. Demek ki $X^n$'nin kapalı kümeleri, $X$'in kapalı kümelerinin izleridir.

Madde 2 için $x \in X$ olsun ve $n$, $x \in X^n$ olan en küçük sayı olsun. $n = 0$ ise $x$ bir $0$-hücredir. $n \ge 1$ ise $x \in X^n \setminus X^{n-1}$ olur. @lem:cw-attach lemmasının 2. maddesi gereğince bu küme açık $n$-hücrelerin ayrık birleşimidir. Demek ki her nokta tek bir açık hücrenin içindedir.

Madde 3 için, $F$ kapalı ise her $\Phi_\alpha^{-1}(F)$ kapalıdır, çünkü $\Phi_\alpha$ süreklidir. Tersine, bütün bu ters görüntüler kapalı olsun. $F \cap X^n$'nin $X^n$ içinde kapalı olduğunu $n$ üzerinde tümevarımla gösteriyoruz. $n = 0$ için bu sağlanır, çünkü $X^0$ ayrık topolojilidir. $n \ge 1$ için @lem:cw-attach lemmasının 3. maddesi, $F \cap X^{n-1}$, $X^{n-1}$ içinde ve $\alpha \in J_n$ olan her $\Phi_\alpha^{-1}(F)$, $D^n$ içinde kapalı olduğunda $F \cap X^n$'nin kapalı olduğunu söyler. Birincisi tümevarım, ikincisi varsayım gereğince sağlanır. Demek ki koşul 3 gereğince $F$ kapalıdır. Son iddia @thm:tmap-final-universal teoremidir.
:::

Madde 3, topolojinin en çok kullandığımız biçimidir. Bir CW kompleksinden çıkan bir dönüşüm her seferinde bir hücre olmak üzere kurulabilir ve her $D^n_\alpha$ kapalı yuvarı üzerinde sürekli olduğunda süreklidir. Aynısı bir $H \colon X \times I \to Z$ homotopisi için de geçerlidir. Madde 3 gereğince $D^n_\alpha$ yuvarlarının ayrık birleşiminden $X$ üzerine giden dönüşüm bir bölüm dönüşümüdür. Demek ki @lem:htpy-quotient-product gereğince $H$, ancak ve ancak $D^n_\alpha \times I$ üzerindeki her $H \circ (\Phi_\alpha \times \mathrm{id})$ dönüşümü sürekli ise süreklidir.

@fig:cw-skeleta, simit üzerindeki ikinci bir yapının iskeletlerini gösterir. Her çarpan çembere, @sec:cw-examples kısmındaki gibi, iki $0$-hücre ve iki $1$-hücre verin. Hücrelerin çarpımları $4$ nokta, $2 \cdot 2 + 2 \cdot 2 = 8$ açık aralık ve $4$ açık karedir. Alterne sayım $4 - 8 + 4 = 0$'dır; bu, $1$, $2$ ve $1$ hücreli yapınınkiyle aynıdır.

::: figure fig:cw-skeleta {fig=g5-cw-skeleta width=0.95}
Simit üzerinde daha ince bir yapı: her birinin iki $0$-hücresi ve iki $1$-hücresi olan iki çemberin çarpımı. Kare simidi temsil eder ve karşılıklı kenarlar yapıştırılmıştır. (a) $4$ noktalı $0$-iskelet. (b) $8$ ayrıtlı $1$-iskelet. (c) $2$-hücreler olarak $4$ kareyle simit.
:::

## Alt kompleksler

::: definition def:cw-subcomplex (Alt kompleks)
Bir $X$ CW kompleksinin, $X$'in açık hücrelerinin bir birleşimi olan bir $A \subseteq X$ kapalı alt kümesi, $X$'in bir **alt kompleks**idir (subcomplex). O zaman $(X, A)$ çifti bir *CW çiftidir*.
:::

::: lean def:cw-subcomplex
:::

@lem:cw-topology gereğince her $X^n$ iskeleti bir alt komplekstir. $S^n$ üzerindeki, her boyutta iki hücreli yapıda, $k \le n$ olan her $S^k$ bir alt komplekstir. Bir çizgenin bir köşesi, bir açık ayrıtla birlikte bir alt kompleks değildir, çünkü kapalı değildir: ayrıtın öteki ucu onun kapanışı içindedir.

$A$ bir alt kompleks ve $e_\alpha \subseteq A$ bir açık $n$-hücre olsun. $\Phi_\alpha(D^n)$ kapalı hücresi $e_\alpha$'nın kapanışı içindedir ve $A$ kapalı olduğundan bu kapanış $A$ içindedir. Özel olarak $\varphi_\alpha$ yapıştırma dönüşümünün değerleri $A^{n-1} = A \cap X^{n-1}$ içindedir. Demek ki $A$'nın hücreleri $A$'nın hücrelerine yapıştırılır. Sonraki sonuç, $A$'nın kendi başına bir CW kompleksi olduğunu söyler.

::: proposition prop:cw-subcomplex-complex (Bir alt kompleks bir CW kompleksidir)
$A$, bir $X$ CW kompleksinin bir alt kompleksi olsun ve $A^n = A \cap X^n$ olsun. O zaman $A$; $A^n$ iskeletleri, $X$'in $A$ içindeki hücreleri ve bunların yapıştırma dönüşümleriyle bir CW kompleksidir. Kompleks olarak topolojisi, $X$'ten gelen alt uzay topolojisidir.
:::

::: proof
$A^0$ kümesi, $X^0$'ın bir alt kümesi olarak ayrık topolojilidir. $n \ge 1$ olsun ve $J'_n \subseteq J_n$, $A$'daki $n$-hücrelerin kümesi olsun. $q \colon X^{n-1} \sqcup \bigsqcup_{J_n} D^n_\alpha \to X^n$ bölüm dönüşümü, son paragraf gereğince, $A^{n-1} \sqcup \bigsqcup_{J'_n} D^n_\alpha$'yı $A^n$ üzerine gönderir. Bu alt küme üzerinde tam olarak, $J'_n$ hücrelerinin $A^{n-1}$'e yapıştırılmasının yapıştırdığı noktaları yapıştırır. Geriye topolojileri karşılaştırmak kalır. $F \subseteq A^n$; $A^{n-1}$ ile ve $\alpha \in J'_n$ olan her $D^n_\alpha$ ile kapalı kümelerde kesişsin. $n$ üzerinde tümevarımla, $A^{n-1}$ kümesi alt uzay topolojisini taşır ve $X^{n-1}$ içinde kapalıdır, bu yüzden $F \cap A^{n-1}$, $X^{n-1}$ içinde kapalıdır. $\beta \in J_n \setminus J'_n$ için $e_\beta$ açık hücresi $A$ ile kesişmez. Bu yüzden $F$'nin $D^n_\beta$ içindeki ters görüntüsü $S^{n-1}$ içindedir ve orada $\varphi_\beta^{-1}(F \cap A^{n-1})$'dir; bu kapalı bir kümedir. @lem:cw-attach lemmasının 3. maddesi gereğince $F$, $X^n$ içinde kapalıdır. Böylece $A^n$, alt uzay topolojisiyle birlikte, yapıştırma uzayıdır ve $X^n$ içinde kapalıdır.

Zayıf topoloji için $F \subseteq A$, her $A^n$ ile $A^n$'nin kapalı bir kümesinde kesişsin. $A^n$, $X^n$ içinde kapalı olduğundan $F \cap X^n = F \cap A^n$ kümesi $X^n$ içinde kapalıdır. Demek ki $F$, $X$ içinde kapalıdır.
:::

::: lean prop:cw-subcomplex-complex
:::

## Projektif uzaylar

G1, gerçek projektif uzay $\mathbb{R}P^n$'yi $S^n / \{ \pm 1 \}$ yörünge uzayı olarak, yani $\mathbb{R}^{n+1}$'in başlangıç noktasından geçen doğruların uzayı olarak tanımladı. Bir $x$ birim vektörünün sınıfı için $[x]$ yazıyoruz, dolayısıyla $[x] = [-x]$ olur. $\mathbb{R}^n \to \mathbb{R}^{n+1}$, $x \mapsto (x, 0)$ dönüşümü $S^{n-1}$'i $S^n$'nin içine gönderir ve bir $\mathbb{R}P^{n-1} \to \mathbb{R}P^n$ dönüşümü indükler. Bu dönüşüm birebirdir ve $\mathbb{R}P^{n-1}$'i $\mathbb{R}P^n$'nin bir alt kümesi sayıyoruz. İki olgu, bu uzayları @lem:cw-recognize lemmasına uygun kılar. $\mathbb{R}P^n$ uzayı, $S^n$'nin görüntüsü olarak kompakttır. Ayrıca Hausdorff'tur. Simetrik matrislere giden $[x] \mapsto x x^{\mathsf{T}}$ dönüşümü @thm:spq-quotient-universal gereğince süreklidir. Birebirdir: $x x^{\mathsf{T}} = y y^{\mathsf{T}}$ ise iki tarafı da $x$'e uygulayın; $x = (y^{\mathsf{T}} x) \, y$ elde edilir, dolayısıyla $y = \pm x$ olur. Bir Hausdorff uzayına giden sürekli ve birebir bir dönüşümü olan bir uzay Hausdorff'tur.

**Karmaşık projektif uzay** (complex projective space) $\mathbb{C}P^n$, $\mathbb{C}^{n+1}$'in başlangıç noktasından geçen karmaşık doğruların uzayıdır. Bu, $S^{2n+1} \subseteq \mathbb{C}^{n+1}$ birim küresinin, $\lambda \in S^1$'in $z \mapsto \lambda z$ ile etki ettiği çember grubu altındaki yörünge uzayıdır. $z$'nin sınıfı için $[z]$ yazıyoruz, dolayısıyla $|\lambda| = 1$ için $[z] = [\lambda z]$ olur. Aynı akıl yürütmeler $\mathbb{C}P^n$'nin kompakt ve Hausdorff olduğunu gösterir: $w^*$ eşlenik devrik olmak üzere $z z^* = w w^*$ ise $|w^* z| = 1$ ile $z = (w^* z) \, w$ olur. Yine $[z] \mapsto [z, 0]$ ile $\mathbb{C}P^{n-1} \subseteq \mathbb{C}P^n$ olur. $\mathbb{C}P^0$ uzayı tek bir noktadır.

::: proposition prop:cw-projective (Projektif uzaylar) {lean="none: Mathlib has no CW structure on the projective spaces"}
1. $\mathbb{R}P^n$, $0, 1, \ldots, n$ boyutlarının her birinde bir hücresi olan bir CW kompleksidir. $k$-iskeleti $\mathbb{R}P^k$'dir ve $k$-hücrenin yapıştırma dönüşümü $S^{k-1} \to \mathbb{R}P^{k-1}$ bölüm dönüşümüdür.
2. $\mathbb{C}P^n$, $0, 2, \ldots, 2n$ boyutlarının her birinde bir hücresi olan bir CW kompleksidir. $2k$-iskeleti $\mathbb{C}P^k$'dir ve $2k$-hücrenin yapıştırma dönüşümü $S^{2k-1} \to \mathbb{C}P^{k-1}$ bölüm dönüşümüdür.
:::

::: proof
Madde 1 için, $n$ üzerinde tümevarımla, $\mathbb{R}P^n$'nin $\mathbb{R}P^{n-1}$'den, $\pi \colon S^{n-1} \to \mathbb{R}P^{n-1}$ bölüm dönüşümü boyunca bir $n$-hücre yapıştırarak elde edildiğini göstermek yeter. $\mathbb{R}P^{n-1} \sqcup D^n$ üzerinde $g$'yi, $\mathbb{R}P^{n-1}$ üzerinde içerme dönüşümüyle, $D^n$ üzerinde ise şöyle tanımlayın:
$$ g(x) = \bigl[ x, \sqrt{1 - |x|^2} \, \bigr] \qquad (x \in D^n) . $$
$x \mapsto (x, \sqrt{1 - |x|^2})$, $D^n$'yi $S^n$'nin kapalı üst yarım küresi üzerine gönderdiğinden $g$ süreklidir. Başlangıç noktasından geçen her doğru kapalı üst yarım küreyle kesişir, bu yüzden $g$ örtendir. $t \neq 0$ olan bir $[y, t]$ noktasının $t > 0$ olan tek bir temsilcisi vardır, bu yüzden $g$, $\operatorname{int} D^n$ üzerinde birebirdir ve oradaki görüntüsü $\mathbb{R}P^{n-1}$'den ayrıktır. $x \in S^{n-1}$ için $g(x) = [x, 0] = \pi(x)$ elde ederiz; bu, yapıştırmanın verdiği özdeşleştirmedir. Demek ki $g$ tam olarak, hücre yapıştırmanın yapıştırdığı noktaları yapıştırır ve @lem:cw-recognize iddiayı verir.

Madde 2 için $D^{2n}$, $\mathbb{C}^n = \mathbb{R}^{2n}$'nin birim yuvarı olsun ve onun üzerinde $g(z) = [z, \sqrt{1 - |z|^2}]$, $\mathbb{C}P^{n-1}$ üzerinde ise içerme dönüşümünü tanımlayın. $s \neq 0$ olan bir $[w, s]$ noktasının, $s$'nin gerçek ve pozitif olduğu tek bir temsilcisi vardır: $\lambda = |s|/s$ ile çarpın. $s = 0$ olan noktalar $\mathbb{C}P^{n-1}$'i oluşturur. Madde 1'in ispatının geri kalanı kelimesi kelimesine geçerlidir.
:::

$n = 2$ için $S^1 \to \mathbb{R}P^1$ yapıştırma dönüşümü $x$'i $-x$'e yapıştırır. G1'deki $\mathbb{R}P^1 \cong S^1$ homeomorfizması altında bu, karmaşık gösterimle $z \mapsto z^2$ dönüşümüdür. Demek ki $\mathbb{R}P^2$, antipodal sınır noktaları yapıştırılmış disktir, yani @sec:svk-surfaces kısmındaki $a b a b$ karesi ve @fig:cw-rp2 içindeki $a a$ çokgenidir. Aynı biçimde $\mathbb{C}P^1$, bir $2$-hücre yapıştırılmış bir noktadır, bu yüzden @ex:cw-sphere-one-cell gereğince $\mathbb{C}P^1 \cong S^2$ olur.

::: figure fig:cw-rp2 {fig=g5-cw-rp2 width=0.85}
CW kompleksi olarak $\mathbb{R}P^2$ projektif düzlemi. (a) Her $x$ sınır noktası $-x$'e yapıştırılmış $D^2$ diski. Sınırın iki yarısı da $a$ harfini okur, bu yüzden kelime $a a$'dır. (b) Hücreler: bir $v$ noktası, kapanışı $\mathbb{R}P^1$ çemberi olan bir $a$ $1$-hücresi ve $a a$ ilmeği boyunca yapıştırılmış bir $2$-hücre.
:::

Bölüm 4'ün mercek uzaylarının da her boyutta bir hücresi vardır, ama yapıştırma dönüşümleri bölüm dönüşümleri değildir [@hatcher2002, Örnek 2.43]. $n \ge 2$, $m \ge 2$, $\zeta = e^{2 \pi i / m}$ olsun ve $r_1, \ldots, r_n$, $m$ ile aralarında asal tam sayılar olsun. $L$, @exr:covr-lens-higher alıştırmasındaki, $S^{2n-1} \subseteq \mathbb{C}^n$ üzerindeki $k \cdot z = (\zeta^{k r_1} z_1, \ldots, \zeta^{k r_n} z_n)$ etkisinin yörünge uzayı ve $\pi$ yörünge dönüşümü olsun. $n = 2$, $r_1 = 1$ ve $r_2 = r$ için bu, @eq:covr-lens-action içindeki $L(m, r)$ mercek uzayıdır. $m = 2$ için $\mathbb{R}P^{2n-1}$'dir. $k \le n$ için $S^{2k-1}$'i, $S^{2n-1}$'in, $j > k$ için $z_j = 0$ olan noktalarının kümesi olarak görüyoruz.

::: proposition prop:cw-lens (Bir mercek uzayının hücreleri) {lean="none: Mathlib has no lens spaces"}
$L$ uzayı, $0, 1, \ldots, 2n - 1$ boyutlarının her birinde bir hücresi olan bir CW kompleksidir. $1 \le k \le n$ için şunlar sağlanır.

1. $(2k-1)$-iskelet $\pi(S^{2k-1})$'dir.
2. $(2k-2)$-hücrenin karakteristik dönüşümü, $\mathbb{C}^{k-1}$'in $D^{2k-2}$ yuvarı üzerinde $\Phi_k(x) = \pi(x, \sqrt{1 - |x|^2})$'dir. Yapıştırma dönüşümü $S^{2k-3} \to \pi(S^{2k-3})$ yörünge dönüşümüdür.
3. $b r_k \equiv -1 \pmod m$ olan bir $b$ seçin ve $\rho(x) = (\zeta^{b r_1} x_1, \ldots, \zeta^{b r_{k-1}} x_{k-1})$ olsun. $(2k-1)$-hücre, $S^{2k-2} \subseteq \mathbb{C}^{k-1} \times \mathbb{R}$'nin $u \le 0$ olan $(x, u)$ noktalarında $\Phi_k(x)$ ile, $u \ge 0$ olan noktalarında $\Phi_k(\rho(x))$ ile yapıştırılır.
:::

::: proof
Etki üniter dönüşümlerledir, bu yüzden uzaklıkları korur. Önce, $L$ Hausdorff'tur. $\pi(y) \neq \pi(y')$ olsun. İki yörünge sonlu ve ayrıktır. $\varepsilon$, aralarındaki en küçük uzaklığın yarısından küçük olsun ve $U$ ve $U'$, iki yörüngenin noktalarının çevresindeki açık $\varepsilon$-yuvarların birleşimleri olsun. Bu kümeler açık, ayrık ve değişmezdir, bu yüzden $\pi(U)$ ve $\pi(U')$ iki noktayı ayıran ayrık açık kümelerdir. Her $\pi(S^j)$ kümesi, kompakt bir kümenin görüntüsü olarak kompakttır.

$H_k$, $S^{2k-1}$'in, $z_k$'nin gerçek ve $z_k \ge 0$ olduğu noktalarının kümesi olsun; böylece $\pi(H_k) = \Phi_k(D^{2k-2})$ olur. $j = 0, \ldots, m - 1$ için $\zeta^{j r_k}$ ile çarpmak $z_k$'yi $m$. dereceden bütün birim kökler kadar döndürür, çünkü $r_k$, $m$ ile aralarında asaldır. Demek ki $z_k \neq 0$ olan noktaların her yörüngesinin, $0 \le \arg z_k < 2 \pi / m$ olan tek bir noktası vardır. $\pi(H_k)$'nin $\pi(S^{2k-3})$'ten $(2k-2)$-hücreyi yapıştırarak ve $\pi(S^{2k-1})$'in $\pi(H_k)$'den $(2k-1)$-hücreyi yapıştırarak elde edildiğini tümevarımla gösteriyoruz. $k = 1$ için $\pi(H_1)$ kümesi $\pi(1, 0, \ldots, 0)$ noktasıdır. Bütün bu uzaylar kompakt Hausdorff olduğundan her adım @lem:cw-recognize lemmasını kullanır.

$\Phi_k$ dönüşümü $D^{2k-2}$'yi $\pi(H_k)$ üzerine gönderir. $|x| < 1$ için $(x, \sqrt{1 - |x|^2})$'nin $z_k$ koordinatı pozitiftir, bu yüzden yörüngenin $H_k$'de başka hiçbir noktası ve $S^{2k-3}$'te hiçbir noktası yoktur. $|x| = 1$ için $\pi(x, 0)$ elde ederiz. Demek ki $\Phi_k$ tam olarak madde 2'deki yapıştırma dönüşümü gibi yapıştırır.

Boyutu tek sayı olan hücre için, $(x, u) \in D^{2k-1}$ olmak üzere $t = \sqrt{1 - |x|^2}$ yazın; böylece $|u| \le t$ olur. Şu dönüşümü alın:
$$ h(x, u) = \bigl( x, \ t \, e^{\pi i (1 + u / t) / m} \bigr) \quad (t > 0) , \qquad h(x, u) = (x, 0) \quad (t = 0) . $$
$|h(x, u) - (x, 0)| = t$ olduğundan süreklidir ve değerleri $S^{2k-1}$ içindedir. $u$, $-t$'den $t$'ye giderken $z_k$'nin argümanı $0$'dan $2 \pi / m$'ye gider. $\pi h$ dönüşümü $D^{2k-1}$'in içini birebir olarak $0 < \arg z_k < 2 \pi / m$ olan yörüngeler üzerine gönderir ve bu yörüngeler $\pi(H_k)$ ile kesişmez. $\pi(H_k)$'deki yörüngelerle birlikte bu, $\pi(S^{2k-1})$'in tamamıdır. $u = -t$'de $\pi h(x, u) = \Phi_k(x)$ elde ederiz. $u = t$'de $h(x, u) = (x, t \zeta)$ noktasının yörüngesi $b \cdot (x, t \zeta) = (\rho(x), t)$'nin yörüngesiyle aynıdır, bu yüzden $\pi h(x, u) = \Phi_k(\rho(x))$ olur. Bunlar madde 3'teki yapıştırmalardır. Tümevarım $\pi(S^{2n-1}) = L$ ile biter.
:::

$k = 2$ için $2$-hücre, $S^1 \to S^1 / (\mathbb{Z}/m)$ yörünge dönüşümü boyunca yapıştırılır. $S^1 / (\mathbb{Z}/m)$'den $S^1$'e giden $z \mapsto z^m$ homeomorfizmasından sonra bu ilmek çemberin çevresinde $m$ kez dolanır. Demek ki $2$-iskelet, $z \mapsto z^m$ ilmeğiyle @ex:svk-cyclic örneğindeki uzaydır. O zaman @thm:cw-two-skeleton, @prop:covr-lens önermesindeki gibi, yine $\pi_1(L) \cong \mathbb{Z}/m$ verir.

## Sonsuz boyutlu kompleksler

Küreler iç içe durur: $S^n \subseteq S^{n+1}$, son koordinatın $0$ olduğu kümedir. Her boyutta iki hücreli yapıda $S^{n+1}$, $S^n$'den iki $(n+1)$-hücre, yani yarım küreleri yapıştırarak elde edilir. Bunların birleşimi, @def:cw-complex tanımının 3. koşulundaki zayıf topolojiyle, $S^\infty$ CW kompleksidir. Küme olarak $S^\infty$, yalnızca sonlu sayıda terimi sıfırdan farklı olan ve $\sum x_i^2 = 1$ koşulunu sağlayan $(x_1, x_2, \ldots)$ gerçek dizilerinin kümesidir. Bir küme, her $S^n$ ile kapalı bir kümede kesiştiğinde kapalıdır.

Aynı biçimde $\mathbb{R}P^{n+1}$, @prop:cw-projective gereğince, $\mathbb{R}P^n$'den bir hücre yapıştırarak elde edilir. Bunların birleşimi, zayıf topolojiyle, her boyutta bir hücresi olan $\mathbb{R}P^\infty$ CW kompleksidir. $S^\infty$'un $x \mapsto -x$ dönüşümü her boyuttaki iki hücrenin yerlerini değiştirir ve $\mathbb{R}P^\infty$, uzay olarak da, $S^\infty$'un bu dönüşüme göre bölüm uzayıdır. Gerçekten, $\mathbb{R}P^n = S^n / \{ \pm 1 \}$ olduğundan, her iki topolojide de bir $F$ kümesi, ancak ve ancak her $F \cap \mathbb{R}P^n$'nin $S^n$ içindeki ters görüntüsü kapalı ise kapalıdır. Karmaşık projektif uzaylar, her çift boyutta bir hücresi olan $\mathbb{C}P^\infty$'u verir. @sec:cw-properties kısmında, hiçbir $S^n$ küresi büzülebilir olmadığı hâlde $S^\infty$'un büzülebilir olduğunu gösteriyoruz.

::: check chk:cw-complexes
1. $S^1$'e üç $0$-hücreli ve üç $1$-hücreli yapıyı verin. Bağlantılı olan bütün alt komplekslerini listeleyin.
2. $\mathbb{R}P^1$'in $e$ açık hücresi neden $\mathbb{R}P^2$'nin bir alt kompleksi değildir ve onu içeren en küçük alt kompleks nedir?
3. @prop:cw-projective önermesinin ispatındaki $g(\frac12, 0)$, $\mathbb{R}^3$'te bir doğru olarak, $\mathbb{R}P^2$'nin hangi noktasıdır?
:::
