---
title: "Mükemmel kompleksler"
source: content/A10-homological-algebra/12-derived-categories/08-dcat-perfect.md
source_hash: "bd591537"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Büyük bir kategoride küçük nesneler

$\mathsf{D}(R)$'nin nesneleri büyük olabilir. Hangileri sonludur? Biri modüllerle, öteki yalnızca morfizmalarla olmak üzere iki yanıt vardır.

::: definition def:dcat-perfect (Mükemmel kompleks) {lean="none: Mathlib has no perfect complexes"}
$\mathsf{D}(R)$'nin, sonlu üreteçli projektif $R$-modüllerinin sınırlı bir kompleksine izomorf olan bir nesnesine **mükemmel kompleks** (perfect complex) denir.
:::

Morfizmalarla verilen yanıt, @def:tria-compact tanımındaki kompakt nesnedir. O, modüllerden söz etmez, dolayısıyla her $\mathsf{D}(R) \to \mathsf{D}(S)$ denkliği onu korur. İki yanıtın uyuştuğunu göreceğiz (@thm:dcat-perfect). İki lemma daha zor olan yarıyı hazırlar.

::: lemma lem:dcat-cells (Hücreler) {lean="none: the statement uses perfect complexes, which Mathlib does not have"}
$\mathsf{D}(R)$'deki her $X$, serbest modüllerin, birleşimi $P$ olan $0 = F_0 \subseteq F_1 \subseteq F_2 \subseteq \cdots$ alt kompleksleri bulunan bir $P$ kompleksine izomorftur; öyle ki her $F_n/F_{n-1}$, diferansiyeli sıfır olan bir serbest modüller kompleksidir.
:::

::: proof
$F_n$'yi, $f_{n+1}$, $f_n$'yi genişletecek biçimde, $f_n\colon F_n \to X$ kompleks morfizmalarıyla birlikte kurarız. $C$, $f_n$'nin konisi olsun. Her $i$ için, her $c = (z, x) \in Z^{i-1}(C) \subseteq F_n^i \oplus X^{i-1}$ koçevrimi, yani $dz = 0$ ve $f_n(z) + dx = 0$ olan her $c$ için tek bir $e_c$ taban elemanı alın. $e_c$'yi, $de_c = -z$ ve $f_{n+1}(e_c) = x$ ile $F_{n+1}$'in $i - 1$ derecesine koyun. $n = 0$ için $X$'in bütün $x$ koçevrimleri ortaya çıkar, dolayısıyla $f_1$ kohomolojide örtendir, sonraki bütün $f_n$'ler de öyledir. $z \in Z^i(F_n)$'nin sınıfı $H^i(X)$'te $0$'a gidiyorsa bir $x$ için $f_n(z) = -dx$'tir ve $z = -de_c$, $F_{n+1}$'de bir kosınırdır. Dolayısıyla $P \to X$ birleşimi kohomolojide birebirdir ve bir kuazi izomorfizmadır.
:::

$e_c$ taban elemanlarına $P$'nin *hücreleri* denir. $de$, daha alt katmanlardan sonlu sayıda hücrenin bir bileşimi olduğundan, katman üzerinde tümevarım, her hücrenin, sonlu sayıda hücrenin gerdiği bir alt komplekste olduğunu gösterir. Böyle bir alt komplekse sonlu deriz. O, sonlu üreteçli serbest modüllerin sınırlı bir kompleksidir.

::: lemma lem:dcat-summand (Direkt toplam terimleri) {lean="none: the statement uses perfect complexes, which Mathlib does not have"}
Mükemmel bir kompleksin $\mathsf{D}(R)$'deki bir direkt toplam terimi mükemmeldir.
:::

::: proof
$P$, $a, \dots, m$ derecelerindeki sonlu üreteçli projektif modüllerin bir kompleksi olmak üzere $X \oplus Y \cong P$ olsun. $m - a$ üzerinde tümevarım kullanırız. $m = a$ ise $X \cong H^m(X)[-m]$'dir ve $H^m(X)$, $P^m$'nin bir direkt toplam terimidir. Dolayısıyla $X$ mükemmeldir.

$m > a$ olsun. $H^m(P) = H^m(X) \oplus H^m(Y)$ modülü $P^m$'nin bir bölüm modülüdür. Dolayısıyla örten $R^s \to H^m(X)$ ve $R^t \to H^m(Y)$ dönüşümleri vardır. Bunlar, üçüncü nesneleri $X_1$ ve $Y_1$ olan $R^s[-m] \to X$ ve $R^t[-m] \to Y$ morfizmalarıdır. $X_1 \oplus Y_1$ toplamı, komplekslerin bir $R^{s+t}[-m] \to P$ morfizmasının konisidir. Bu koni
$$ P^a \to \cdots \to P^{m-2} \to P^{m-1} \oplus R^{s+t} \to P^m , $$
kompleksidir ve son dönüşümü örtendir. Dolayısıyla bu dönüşüm parçalanır ve $K$ çekirdeği sonlu üreteçli ve projektiftir. Koni, $m - 1$ derecesinde biten $P^a \to \cdots \to P^{m-2} \to K$'ye kuazi izomorftur. Tümevarımla $X_1$ mükemmeldir. Şimdi $X$, mükemmel kompleksler arasındaki bir $X_1[-1] \to R^s[-m]$ morfizmasının üçüncü nesnesidir. @prop:dcat-hom gereğince bu, projektif modüllerin komplekslerinin bir morfizmasıdır ve konisi mükemmeldir.
:::

::: theorem thm:dcat-perfect (Mükemmel, kompakt demektir) {lean="none: the statement uses perfect complexes, which Mathlib does not have"}
Bir $X$ kompleksi ancak ve ancak $\mathsf{D}(R)$'nin kompakt bir nesnesi ise mükemmeldir.
:::

::: proof
*Mükemmel bir kompleks kompakttır.* $\operatorname{Hom}_{\mathsf{D}(R)}(R, X) = H^0(X)$'tir ve kohomoloji direkt toplamlarla değişmelidir. Dolayısıyla $R$ kompakttır; kaydırmaları, bunların sonlu toplamları ve bunların direkt toplam terimleri de öyledir. Beş lemması gereğince, seçkin bir üçgenin öteki iki nesnesi kompakt ise üçüncü nesnesi de kompakttır. Sonlu üreteçli projektif modüllerin sınırlı bir kompleksi, terimlerinden böyle sonlu sayıda üçgenle kurulur.

*Kompakt bir kompleks mükemmeldir.* $X$ kompakt, $F_n$ ve $P \cong X$ de @lem:dcat-cells içindeki gibi olsun. @eq:dcat-telescope içindeki gibi $0 \to \bigoplus F_n \to \bigoplus F_n \to P \to 0$ dizisi, $P$'nin $F_n$'lerin homotopi kolimiti olduğunu gösterir. @prop:tria-hocolim gereğince $X \to P$ izomorfizması bir $F_n$ üzerinden çarpanlara ayrılır. Şunu ileri sürüyoruz: *her $g\colon X \to F_n$ morfizması $F_n$'nin sonlu bir alt kompleksi üzerinden çarpanlara ayrılır*. Bu, $n$ hücre katmanı olan her kompleks için geçerlidir ve $n$ üzerinde tümevarım kullanırız. $n = 0$ için açıktır.

$X \to F_n \to F_n/F_{n-1}$ bileşkesi, $R$'nin kaydırmalarının bir direkt toplamına gider. $X$ kompakt olduğundan sonlu sayıda toplam terimi yeter. $E \subseteq F_n$, bu toplam terimlerinin hücrelerini içeren sonlu bir alt kompleks olsun ve $E' = E \cap F_{n-1}$ koyun. $X \to F_n/E \to F_n/(E + F_{n-1})$ bileşkesi $0$'dır. Dolayısıyla $X \to F_n/E$, $(E + F_{n-1})/E \cong F_{n-1}/E'$ üzerinden çarpanlara ayrılır. Bu, $n - 1$ hücre katmanı olan bir komplekstir. Tümevarımla ona giden morfizma, $F_{n-1}$'in $E'$'yü içeren sonlu bir $E''$ alt kompleksi için $E''/E'$ üzerinden çarpanlara ayrılır. Dolayısıyla $X \to F_n \to F_n/(E + E'')$ bileşkesi $0$'dır ve $g$, sonlu $E + E''$ alt kompleksi üzerinden çarpanlara ayrılır.

Demek ki $X \to P$ izomorfizması $P$'nin sonlu bir $E$ alt kompleksi üzerinden çarpanlara ayrılır ve $1_X$, $X \to E \to X$ olarak çarpanlara ayrılır. @prop:tria-mono-splits ve @exr:tria-split gereğince $X$, $E$'nin bir direkt toplam terimidir ve @lem:dcat-summand gereğince mükemmeldir.
:::

@fig:dcat-perfect, mükemmel komplekslerin bütün değişmeli grup kompleksleri arasındaki yerini gösterir.

::: figure fig:dcat-perfect {fig=a10-dcat-perfect width=0.95}
Örneklerle, değişmeli grup komplekslerinin üç büyüklüğü. Mükemmel kompleksler, $0$ olmayan kohomoloji gruplarının sayısı sonlu ve bu grupların hepsi sonlu üreteçli olanlardır. Sonraki bölge sonlu sayıda derecede büyük gruplara izin verir, sonuncusu ise bütün komplekslere.
:::

::: example ex:dcat-perfect (İki halka üzerinde mertebesi iki olan grup)
$\mathbb{Z}$ üzerinde $\mathbb{Z}/2$ modülü mükemmeldir, çünkü $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$'ye izomorftur. $\mathbb{Z}/4$ üzerinde mükemmel değildir. $P$ projektif modüllerin sınırlı bir kompleksi ise bütün büyük $n$'ler için $\operatorname{Hom}(P, \mathbb{Z}/2[n]) = 0$'dır. Ama her $n \geq 0$ için $\operatorname{Ext}_{\mathbb{Z}/4}^n(\mathbb{Z}/2, \mathbb{Z}/2) \neq 0$'dır. @ex:dcat-z4-complex içindeki $\mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4$ kompleksi mükemmeldir, iki kohomoloji modülü ise mükemmel değildir.
:::

Sol Noether bir halka üzerinde böyle bir örnek sonsuz global boyut gerektirir.

::: proposition prop:dcat-perfect-finite (Global boyutu sonlu olan halkalar) {lean="none: the statement uses perfect complexes, which Mathlib does not have"}
$R$, global boyutu sonlu olan sol Noether bir halka olsun. Bir $X$ kompleksi ancak ve ancak $\bigoplus_i H^i(X)$ sonlu üreteçli ise mükemmeldir.
:::

::: proof
Mükemmel bir kompleksin kohomolojisi sınırlı ve sonlu üreteçlidir, çünkü $R$ Noether'dir. Tersine, $P \to X$, $i < n$ için $H^i(P) = 0$ olmak üzere, @prop:dcat-finitely-generated içindeki çözülüm olsun. $\cdots \to P^{n-1} \to P^n$ kompleksi, $M = P^n/B^n(P)$'nin bir çözülümüdür. $g$ global boyut olsun. @thm:resl-syzygy gereğince $L = P^{n-g}/B^{n-g}(P)$ modülü projektiftir. Dolayısıyla $P \to (L \to P^{n-g+1} \to \cdots)$, sonlu üreteçli projektif modüllerin sınırlı bir kompleksine bir kuazi izomorfizmadır.
:::

Bu, $\mathbb{Z}$'ye ve Bölüm 5'in syzygy teoremi gereğince $k[x_1, \dots, x_n]$'ye uygulanır. $\mathbb{Z}/4$ için geçersizdir ve $\mathsf{D}^b(\mathsf{mod}_{\mathbb{Z}/4})$'ün mükemmel komplekslere göre Verdier bölümü $0$ değildir.

::: check chk:dcat-perfect
1. $\bigoplus_{n \geq 0} \mathbb{Z}[n]$ mükemmel bir değişmeli grup kompleksi midir?
2. $R$ bir cisim olsun. Hangi kompleksler mükemmeldir?
3. $X$ mükemmel, $Y$ de bir modül olsun. Neden sonlu sayıda $n$ dışında $\operatorname{Hom}_{\mathsf{D}(R)}(X, Y[n]) = 0$'dır?
:::
