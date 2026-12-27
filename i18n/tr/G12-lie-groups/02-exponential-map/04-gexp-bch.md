---
title: "Baker, Campbell ve Hausdorff'un formülü"
source: content/G12-lie-groups/02-exponential-map/04-gexp-bch.md
source_hash: "61026f32"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\exp Z = \exp X \exp Y$ olan $Z$'yi arıyoruz. Plan, $\exp(sX) \exp(sY)$ eğrisini $s = 0$'dan $s = 1$'e kadar izlemektir. Önceki kısım, onun hızını $Z(s)$ için yalnızca parantezler içeren bir diferansiyel denkleme çevirir.

## Paranteze uyan bir norm

$\mathfrak{g}$ üzerinde bir norm ve şunu sağlayan bir $C > 0$ sabiti seçin:
$$ |[X, Y]| \le C \, |X| \, |Y| \qquad \text{şu elemanların hepsi için: } X, Y \in \mathfrak{g} . $$ {#eq:gexp-norm}
Her normun böyle bir sabiti vardır, çünkü parantez bilineerdir ve $\mathfrak{g}$'nin boyutu sonludur. $C|\cdot|$ normunun sabiti $1$'dir. @eq:gexp-norm gereğince $\operatorname{ad} X$ operatörünün normu en çok $C|X|$'tir.

::: example ex:gexp-constants (İki sabit)
1. Vektörlerin uzunluğuyla $\mathfrak{so}(3) \cong \mathbb{R}^3$ üzerinde $|\mathbf{a} \times \mathbf{b}| \le |\mathbf{a}| \, |\mathbf{b}|$'dir, dolayısıyla $C = 1$'dir. Birbirine dik vektörler için eşitlik vardır, dolayısıyla daha küçük hiçbir sabit işe yaramaz.
2. $\mathfrak{g}$, $|AB| \le |A| |B|$ koşulunu sağlayan bir normla birlikte matrislerin bir Lie cebiri olsun. O zaman $|AB - BA| \le 2|A||B|$'dir, dolayısıyla $C = 2$ işe yarar. $M(2, \mathbb{R})$ üzerindeki operatör normu için daha küçük hiçbir sabit işe yaramaz. $S = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ ve $D = \operatorname{diag}(1, -1)$ matrislerinin normu $1$, $SD - DS = 2\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$'nin normu $2$'dir.
:::

## İntegral

Şu seri
$$ \ell(w) = \frac{\log w}{w - 1} = \sum_{k \ge 0} \frac{(-1)^k (w - 1)^k}{k + 1} $$ {#eq:gexp-ell}
$|w - 1| < 1$ için yakınsar. $|z| < \ln 2$ için $|e^z - 1| \le e^{|z|} - 1 < 1$ ve $\log e^z = z$'dir, dolayısıyla
$$ \ell(e^z) \cdot \frac{e^z - 1}{z} = 1 . $$ {#eq:gexp-inverse-series}
Bu, $z$'ye göre yakınsak kuvvet serilerinin bir özdeşliğidir, dolayısıyla normu $\ln 2$'den küçük ise $z$'nin yerindeki bir doğrusal dönüşüm için de geçerlidir. Aynı biçimde $|A| < \ln 2$ ise $\log(e^A) = A$ ve $|W - 1| < 1$ ise $e^{\log W} = W$'dir.

::: theorem thm:gexp-bch-integral (Bir integral olarak çarpım) {lean="none: the statement uses the local product X * Y of the Baker, Campbell and Hausdorff formula, which this library has not defined yet"}
$X, Y \in \mathfrak{g}$ ve $C(|X| + |Y|) < \ln 2$ olsun ve $W(s) = e^{s \operatorname{ad} X} e^{s \operatorname{ad} Y}$ olsun. O zaman $0 \le s \le 1$ için $|W(s) - 1| < 1$'dir ve $\mathfrak{g}$'nin
$$ X * Y = \int_0^1 \ell\big( W(s) \big) \big( X + e^{s \operatorname{ad} X} Y \big) \, ds $$ {#eq:gexp-bch-integral}
elemanı $\exp(X * Y) = \exp X \exp Y$ eşitliğini sağlar.
:::

::: proof
$r = C(|X| + |Y|)$ ve $R(s) = X + e^{s \operatorname{ad} X} Y$ olsun. $r = 0$ ise $X = Y = 0$'dır ve her şey $0$'dır. Bu yüzden $r > 0$ olsun.

*Adım 1: kuvvet serileri.* $W(s) - 1$'i $s$'nin kuvvetlerine açar ve terim terim norm alırsak toplam en çok $e^{r|s|} - 1$'dir. Bu, $|s| < \rho = \frac{\ln 2}{r}$ için $1$'den küçüktür ve $\rho > 1$'dir. Demek ki $\ell(W(s))$, $\log W(s)$ ve $R(s)$, $(-\rho, \rho)$ üzerinde $s$'ye göre yakınsak kuvvet serileriyle verilir; $Z(s) = \int_0^s \ell(W) R \, d\sigma$ da öyledir. $\exp Z(1) = \exp X \exp Y$ olduğunu göstermeliyiz.

*Adım 2: küçük $s$.* $g(s) = \exp(sX) \exp(sY)$ olsun. @eq:gexp-ad gereğince $\operatorname{Ad}(g(s)) = W(s)$'dir. @lem:gexp-left-velocity gereğince $g$'nin sol hızı $e^{-s \operatorname{ad} Y} X + Y$'dir ve
$$ W(s) \big( e^{-s \operatorname{ad} Y} X + Y \big) = e^{s \operatorname{ad} X} X + e^{s \operatorname{ad} X} e^{s \operatorname{ad} Y} Y = R(s) , $$ {#eq:gexp-velocity}
çünkü $[X, X] = [Y, Y] = 0$'dır. Küçük $s$ için $\mathfrak{g}$ içinde $Z_1(0) = 0$ ve $\exp Z_1(s) = g(s)$ olan pürüzsüz bir $Z_1(s)$ eğrisi vardır. O zaman $e^{\operatorname{ad} Z_1} = \operatorname{Ad}(g) = W$'dir ve dolayısıyla küçük $s$ için $\operatorname{ad} Z_1 = \log W$'dir. $\exp Z_1$'in sol hızı $\beta(\operatorname{ad} Z_1) Z_1'$'dür. Buna $W = e^{\operatorname{ad} Z_1}$'i uygulayın ve @eq:gexp-velocity ile karşılaştırın. Bu, $\frac{e^{\operatorname{ad} Z_1} - 1}{\operatorname{ad} Z_1} \, Z_1' = R$ verir. @eq:gexp-inverse-series gereğince $Z_1' = \ell(W) R = Z'$'dür. Demek ki küçük $s$ için $Z = Z_1$'dir.

*Adım 3: bütün $s$.* Adım 2 gereğince küçük $s$ için $\operatorname{ad} Z(s) = \log W(s)$'dir. İki taraf da $s$'ye göre $(-\rho, \rho)$ üzerinde yakınsayan kuvvet serileridir, dolayısıyla orada eşittirler ve $e^{\operatorname{ad} Z(s)} = W(s)$'dir. $Z$'nin tanımı ve @eq:gexp-inverse-series gereğince
$$ W \beta(\operatorname{ad} Z) Z' = \frac{e^{\operatorname{ad} Z} - 1}{\operatorname{ad} Z} \, \ell(W) R = R . $$
Burada $\ell(w) \cdot (w - 1)/\log w = 1$, $w - 1$'e göre kuvvet serilerinin bir özdeşliği olarak kullanılır. Demek ki $\exp Z(s)$ ve $g(s)$'nin $(-\rho, \rho)$ üzerindeki sol hızı aynı $W^{-1} R$'dir ve $s = 0$'da ikisi de $e$'dir. @lem:gexp-left-velocity gereğince eşittirler. $s = 1$ koyun.
:::

İntegral $X$, $Y$ ve $\operatorname{ad}$'yi içerir ve gruba ait başka hiçbir şey içermez. Koşul yeterlidir, gerekli değildir. $\mathfrak{so}(3)$ için, iki açının toplamının $\ln 2$'den, yani $39.7^\circ$'den küçük olduğunu söyler. Operatör normuyla matrisler için $|X| + |Y| < \frac{1}{2} \ln 2$'dir (@fig:gexp-domain).

::: figure fig:gexp-domain {fig=g12-gexp-domain width=0.8}
Metnin yakınsaklığı ispatladığı $(|X|, |Y|)$ normları: $C = 1$ olan bir norm için dış doğrunun altı, $C = 2$ olan bir norm için iç doğrunun altı. Kesikli ve noktalı doğrular, $C = 1$ için, @thm:gexp-dynkin teoreminin derece $10$'dan sonraki hata için verdiği sınırın $0.1$ ve $0.01$ olduğu ikililerdir. İşaretli nokta @ex:gexp-small-turns örneğindeki ikilidir.
:::

## Dynkin serisi

$X$ ve $Y$ harflerinden oluşan bir kelime için, kelimenin parantezi sağa doğru iç içe olsun. Demek ki $[XYX] = [X, [Y, X]]$'tir, tek harfli bir kelime kendi parantezidir ve $[X^p Y^q]$, $p$ tane $X$ harfi ve ardından $q$ tane $Y$ harfi olan kelimeyi temsil eder.

::: theorem thm:gexp-dynkin (Dynkin serisi) {lean="none: the statement uses the local product X * Y of the Baker, Campbell and Hausdorff formula, which this library has not defined yet"}
$r = C(|X| + |Y|) < \ln 2$ olsun. O zaman
$$ X * Y = \sum_{k \ge 1} \frac{(-1)^{k - 1}}{k} \sum \frac{[X^{p_1} Y^{q_1} X^{p_2} Y^{q_2} \cdots X^{p_k} Y^{q_k}]}{(p_1 + q_1 + \dots + p_k + q_k) \; p_1! \, q_1! \cdots p_k! \, q_k!} , $$ {#eq:gexp-dynkin}
burada iç toplam, $p_i + q_i \ge 1$ olan $p_i, q_i \ge 0$ tam sayıları üzerindendir. Seri mutlak yakınsar. $Z_n$, serinin $n$ harfli terimlerinin toplamı olsun. O zaman
$$ C \, \Big| X * Y - \sum_{n \le N} Z_n \Big| \le \frac{\pi^2}{6} \Big( \frac{r}{\ln 2} \Big)^{N + 1} . $$ {#eq:gexp-remainder}
:::

::: proof
@eq:gexp-bch-integral içindeki iki çarpanı açın. Birincisi,
$$ W(s) - 1 = \sum_{p + q \ge 1} \frac{s^{p + q}}{p! \, q!} (\operatorname{ad} X)^p (\operatorname{ad} Y)^q , \qquad \ell(W) = \sum_{k \ge 1} \frac{(-1)^{k - 1}}{k} (W - 1)^{k - 1} . $$
İkincisi, $X + e^{s \operatorname{ad} X} Y = \sum_{p + q \ge 1} \frac{s^{p + q - 1}}{p! \, q!} [X^p Y^q]$'dir, çünkü $q \ge 2$ için ve $q = 0$, $p \ge 2$ için $[X^p Y^q] = 0$'dır. Çarpımda $n$ harfli bir terimin $s^{n - 1}$ çarpanı vardır ve $\int_0^1 s^{n - 1} ds = \frac{1}{n}$'dir. Bu, @eq:gexp-dynkin eşitliğidir.

Geriye normları toplamak kalır. $a$ tane $X$ ve $b$ tane $Y$ harfi olan bir kelimenin parantezinin normu en çok $C^{a + b - 1} |X|^a |Y|^b$'dir. Demek ki verilen bir $k$ için terimlerin normlarının toplamının $C$ katı en çok $\frac{1}{k} \int_0^1 (e^{rs} - 1)^k \frac{ds}{s}$'dir. $u = e^{rs} - 1$ koyun. O zaman $(1 + u) \ln(1 + u) \ge u$ olduğundan $\frac{ds}{s} = \frac{du}{(1 + u) \ln(1 + u)} \le \frac{du}{u}$'dur. Demek ki toplam en çok $(e^r - 1)^k / k^2$'dir ve $\sum_k \frac{1}{k^2} = \frac{\pi^2}{6}$'dır. Bu, mutlak yakınsaklığı ispatlar ve onunla birlikte toplam ile integralin sırası serbesttir.

Derecesi $n$ olan terimlerin normlarının toplamının $C$ katı, $X$, $Y$'ye bağlı olmayan $c_n \ge 0$ sayılarıyla en çok $c_n r^n$'dir. Yukarıdaki sınır her $x < \ln 2$ için, dolayısıyla $x = \ln 2$ için de $\sum_n c_n x^n \le \frac{\pi^2}{6}$ verir. $n \ge N + 1$ için $r^n \le (r/\ln 2)^{N + 1} (\ln 2)^n$'dir ve @eq:gexp-remainder çıkar.
:::

Her iki biçime de **Baker-Campbell-Hausdorff formülü** (Baker-Campbell-Hausdorff formula) denir. En düşük derecelerin homojen kısımları şunlardır:
$$ Z_1 = X + Y , \quad Z_2 = \tfrac{1}{2} [X, Y] , \quad Z_3 = \tfrac{1}{12} \big( [X, [X, Y]] + [Y, [Y, X]] \big) , \quad Z_4 = -\tfrac{1}{24} [Y, [X, [X, Y]]] . $$ {#eq:gexp-low}
Bunları @exr:gexp-degree-two ve @exr:gexp-degree-four bulur.

::: example ex:gexp-rotation-series (Yeniden iki küçük dönme)
@ex:gexp-small-turns örneğinde kısımlar $Z_1 = (0.3, 0.4, 0)$, $Z_2 = (0, 0, 0.06)$ ve $Z_3 = (-0.004, -0.003, 0)$'dır ve kısmi toplamların hataları $0.0602$, $0.00503$ ve $0.0000307$'dir. Burada $C = 1$ ve $|X| + |Y| = 0.7$'dir ve $\ln 2 = 0.6931$'dir. Demek ki nokta, teoremin bölgesinin biraz dışındadır (@fig:gexp-domain). Seri orada yine yakınsar: @exr:gexp-radius çözümü bunu dönmeler için bir argümanla gösterir. @fig:gexp-bch içindeki resim derece $12$'ye kadar hataları gösterir.
:::

::: figure fig:gexp-bch {fig=g12-gexp-bch width=0.9}
$X * Y$'nin kısmi toplamlarının dereceye göre hatası, logaritmik ölçekte. Alttaki eğri: @ex:gexp-small-turns örneğindeki $0.3$ ve $0.4$ radyanlık dönmeler. Üstteki eğri: $90^\circ$'lik iki dönme.
:::

## Sonlu seriler

Uzun parantezler sıfırsa $\ln 2$ sınırı gerekmez. Bölüm 11 bu durumu kullanır.

::: proposition prop:gexp-nilpotent (Nilpotent Lie cebirleri) {lean="none: the statement uses the local product X * Y of the Baker, Campbell and Hausdorff formula, which this library has not defined yet"}
$\mathfrak{g}$ [[nilpotent-lie-algebra|nilpotent bir Lie cebiri]] olsun ve $c + 1$ elemanın bütün $[X_1, [X_2, \dots, [X_c, X_{c + 1}] \dots ]]$ parantezleri $0$ olsun.

1. $n > c$ için $Z_n = 0$'dır, dolayısıyla $X * Y = Z_1 + \dots + Z_c$ polinom bir dönüşümdür ve bütün $X, Y \in \mathfrak{g}$ için $\exp(X * Y) = \exp X \exp Y$'dir.
2. $\mathfrak{g}$ vektör uzayı $*$ çarpımıyla birlikte bir Lie grubudur ve $\exp \colon (\mathfrak{g}, *) \to G$ bir homomorfizma ve her noktada yerel difeomorfizmadır. $G$ bağlantılı ise örtendir.
:::

::: proof
1. @eq:gexp-dynkin serisinin $n > c$ harfli bir terimi $0$'dır. $X$ ve $Y$'yi sabit tutun ve $Z(s) = \sum_{n \le c} s^n Z_n$ olsun. Küçük $s$ için teorem, @thm:gexp-bch-integral ispatındaki gibi $\operatorname{ad} Z(s) = \log W(s)$ ve $Z' = \ell(W) R$ verir. $\operatorname{ad} X$ ve $\operatorname{ad} Y$ dönüşümlerinden $c$ tanesinin bütün çarpımları $0$'dır. Demek ki $(W - 1)^c = 0$'dır ve $\log W$, $\ell(W)$ ve $R$, $s$'ye göre polinomdur. Küçük $s$ için eşit olan iki polinom bütün $s$ için eşittir. Demek ki o ispatın 3. adımı bütün $s \in \mathbb{R}$ için geçerlidir.
2. $(X * Y) * Z$ ve $X * (Y * Z)$ çarpımları polinomdur. Küçük $X$, $Y$, $Z$ için küçüktürler ve $\exp$ altındaki görüntüleri aynıdır, dolayısıyla eşittirler. O zaman polinomlar eşittir. $0$ elemanı birim elemandır ve $-X$, $X$'in tersidir. Demek ki $(\mathfrak{g}, *)$ bir Lie grubudur ve 1. madde gereğince $\exp$ bir homomorfizmadır. $\operatorname{ad} X$ dönüşümü nilpotenttir ve bütün özdeğerleri $0$'dır. Demek ki @cor:gexp-regular gereğince $\exp$ yerel difeomorfizmadır. Görüntüsü $e$'nin bir komşuluğunu içerir. $G$ bağlantılı ise @lem:lgp-generated gereğince görüntü $G$'dir.
:::

Heisenberg cebiri için (@eq:gliea-heisenberg) $c = 2$'dir ve tam olarak $X * Y = X + Y + \frac{1}{2} [X, Y]$'dir.

## Lie cebiri grubu birim elemanın yakınında belirler

::: definition def:gexp-locally-isomorphic (Yerel olarak izomorf gruplar)
$G$ ve $H$ iki Lie grubu olsun. $e$'nin $G$ ve $H$ içindeki komşulukları arasında, $gh \in U$ olan bütün $g, h \in U$ için $f(gh) = f(g) f(h)$ koşulunu sağlayan bir $f \colon U \to V$ difeomorfizması varsa $G$ ve $H$'ye **yerel olarak izomorf gruplar** (locally isomorphic groups) denir.
:::

::: lean def:gexp-locally-isomorphic
:::

::: corollary cor:gexp-local-group (Yerel izomorfizma) {lean="none: the proof needs the Baker, Campbell and Hausdorff formula, which Mathlib does not have"}
İki Lie grubu, ancak ve ancak Lie cebirleri izomorf ise yerel olarak izomorftur.
:::

::: proof
$\varphi \colon \mathfrak{g} \to \mathfrak{h}$ bir izomorfizma olsun. $\mathfrak{g}$ üzerinde bir norm alın ve onu $\varphi$ ile $\mathfrak{h}$'ye taşıyın; böylece ikisinin $C$ sabiti aynı olur. $\mathfrak{g}$ içinde $0$ çevresinde, $G$'nin $B'$ üzerindeki ve $H$'nin $\varphi(B')$ üzerindeki üstel dönüşümleri açık kümeler üzerine difeomorfizma olacak kadar küçük bir $B'$ yuvarı seçin. Sonra $X, Y \in B$ için $C(|X| + |Y|) < \ln 2$ ve $X * Y \in B'$ olan daha küçük bir $B$ yuvarı seçin. $U = \exp B$ ve $f(\exp X) = \exp \varphi(X)$ olsun. $X, Y, Z \in B$ olmak üzere $g = \exp X$, $h = \exp Y$ ve $gh = \exp Z$ olduğunu varsayalım. O zaman $\exp(X * Y) = \exp Z$'dir ve hem $X * Y$ hem $Z$, $B'$ içindedir, dolayısıyla $Z = X * Y$'dir. Seride yalnızca parantezler vardır, dolayısıyla $\varphi(X * Y) = \varphi(X) * \varphi(Y)$ ve $f(gh) = f(g) f(h)$'dir.

Tersine, $f \colon U \to V$ tanımdaki gibi olsun. O zaman $f(e) = f(e)^2$'dir, dolayısıyla $f(e) = e$'dir. $g \in U$ için $e$'nin yakınında $f \circ L_g = L_{f(g)} \circ f$'dir. Demek ki $\varphi = df_e$ olmak üzere, $U$ üzerindeki $X^L$ alanı $\varphi(X)^L$ ile $f$-ilişkilidir. @thm:vff-bracket-jacobi teoreminin 4. maddesi gereğince $\varphi([X, Y]) = [\varphi(X), \varphi(Y)]$'dir ve $f$ bir difeomorfizma olduğundan $\varphi$ birebir örtendir.
:::

Demek ki $SU(2)$ ve $SO(3)$ yerel olarak izomorftur, $T^n$ ve $\mathbb{R}^n$ de öyledir. $n \ge 1$ için iki çiftin ikisinde de gruplar birbirine izomorf değildir. Bölüm 4, verilen bir Lie cebirine hangi grupların ait olduğunu sorar.

::: check chk:gexp-bch
1. $\mathfrak{sl}(2, \mathbb{R})$ içinde $X = tE$ ve $Y = tF$ için $X * Y$'yi derece $2$'ye kadar hesaplayın.
2. Birbirine dik eksenler çevresindeki iki dönme için neden $Z_4 = 0$'dır? @eq:gexp-low eşitliğini ve vektörel çarpımı kullanın.
3. Bir Lie cebirinin $C = 3$ olan bir normu var. @thm:gexp-dynkin hangi $|X| + |Y|$ için yakınsaklık verir?
:::
