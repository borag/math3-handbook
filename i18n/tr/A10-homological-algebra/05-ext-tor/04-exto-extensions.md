---
title: "Genişlemeler"
source: content/A10-homological-algebra/05-ext-tor/04-exto-extensions.md
source_hash: "ea42a699"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir genişlemenin sınıfı

$A$'nın $B$ ile bir genişlemesi şu biçimde bir kısa tam dizidir:
$$ \xi\colon \quad 0 \to B \xrightarrow{\ i\ } E \xrightarrow{\ p\ } A \to 0 . $$ {#eq:exto-extension}
Bunlardan ikisi, bir $\varphi\colon E \to E'$ homomorfizması $\varphi i = i'$ ve $p'\varphi = p$ eşitliklerini sağladığında *denktir* (@def:exsq-module-extension). Kısa beş lemması gereğince böyle bir $\varphi$ bir izomorfizmadır. Bu bir **modül genişlemelerinin denkliği**dir (equivalence of module extensions). A6, $\mathbb{Z}/p$'nin $\mathbb{Z}/p$ ile genişlemeleri için elle yapılan bir hesapla $p$ sınıf buldu ve bir grup sözü verdi.

$\xi$ dizisi, $M = A$ için @eq:exto-ext-long içinde bir $\delta\colon \operatorname{Hom}(A, A) \to \operatorname{Ext}^1(A, B)$ bağlantı morfizması verir.

::: definition def:exto-class (Bir genişlemenin sınıfı)
$\xi$ genişlemesinin *sınıfı* $c(\xi) = \delta(1_A) \in \operatorname{Ext}^1(A, B)$'dir.
:::

::: lean def:exto-class
:::

Sınıf, ancak ve ancak $1_A$, $\operatorname{Hom}(A, E)$'den geliyorsa, yani $\xi$ parçalanıyorsa $0$'dır. Demek ki $c(\xi)$, bir parçalanmanın önündeki engeldir. Sıradaki lemma onu hesaplar.

::: lemma lem:exto-class (Bir çözülümle sınıf) {lean="none: the proof is long and is left to a later pass"}
$\varepsilon\colon P \to A$ bir projektif çözülüm olsun. $\lambda\colon P_0 \to E$, $p\lambda = \varepsilon$ eşitliğini sağlasın ve $h\colon P_1 \to B$, $ih = \lambda d_1$ olan homomorfizma olsun. O zaman $hd_2 = 0$ ve $c(\xi) = -[h]$'dir.
:::

::: proof
$p\lambda d_1 = \varepsilon d_1 = 0$'dır, dolayısıyla $h$ vardır ve $ihd_2 = \lambda d_1d_2 = 0$'dır. $\operatorname{Hom}^\bullet(P, A)$'da $1_A$'nın koçevrimi $\varepsilon$'dur. O, $\lambda \in \operatorname{Hom}(P_0, E)$'ye kaldırılır. @eq:exto-ext-sign gereğince $d(\lambda) = -\lambda d_1 = -ih$'dir. Demek ki @prop:lexh-delta-formula gereğince $\delta[\varepsilon] = -[h]$'dir.
:::

@eq:exto-ext-sign içindeki işaretler olmadan sınıf $+[h]$'dir. Bu, @eq:exto-epsilon içindeki $\varepsilon_1 = -1$ çarpanıdır.

::: theorem thm:exto-extensions (Ext ve genişlemeler) {lean="none: Mathlib has Ext with the class of a short exact sequence, but not the bijection of the first Ext group with the classes of extensions"}
$\xi \mapsto c(\xi)$ dönüşümü, $A$'nın $B$ ile genişlemelerinin denklik sınıflarından $\operatorname{Ext}^1(A, B)$'ye birebir örten bir dönüşümdür. Parçalanan genişlemeler $0$'a gider.
:::

::: proof
Denk genişlemelerin sınıfı aynıdır, çünkü $\delta$ doğaldır. Bir $P \to A$ projektif çözülümünü sabit tutun ve $K = \operatorname{im} d_1 = \ker \varepsilon$ olsun. $hd_2 = 0$ olan bir $h\colon P_1 \to B$ homomorfizması, $\bar h\colon K \to B$ olmak üzere $h = \bar hd_1$ biçimindedir, çünkü $K \cong P_1/\operatorname{im} d_2$'dir.

*Örten.* $h$ böyle bir homomorfizma olsun. Şöyle koyun:
$$ E_h = (B \oplus P_0)/\{(\bar hk, -k) : k \in K\}, \qquad i(b) = [b, 0], \qquad p[b, x] = \varepsilon x . $$ {#eq:exto-pushout}
$[b, 0] = 0$ ise $k = 0$ ve $b = 0$'dır, dolayısıyla $i$ birebirdir. $p$ dönüşümü örtendir. $\varepsilon x = 0$ ise $x \in K$ ve $[b, x] = [b + \bar hx, 0]$'dır. Demek ki bu, bir $\xi_h$ genişlemesidir. $\lambda x = [0, x]$ kaldırması $\lambda d_1y = [0, d_1y] = [hy, 0]$ eşitliğini sağlar, dolayısıyla @lem:exto-class gereğince $c(\xi_h) = -[h]$'dir. $\operatorname{Ext}^1(A, B)$'nin her elemanı bir $h$ için $-[h]$'dir.

*Birebir.* $\xi$ ve $\xi'$ aynı sınıfa sahip olsun; $\lambda, h$ ve $\lambda', h'$ lemmadaki gibi olsun. O zaman bir $g\colon P_0 \to B$ için $h' - h = gd_1$'dir. $\lambda$ yerine $\lambda + ig$ koyun. Bu da $\varepsilon$'un bir kaldırmasıdır ve $h$ yerine $h + gd_1 = h'$ koyar. Demek ki $h = h'$ olduğunu kabul edebiliriz. $E$'nin her elemanı, $b \in B$ ve $x \in P_0$ olmak üzere $ib + \lambda x$'tir. Şöyle koyun:
$$ \varphi(ib + \lambda x) = i'b + \lambda'x . $$
Bu iyi tanımlıdır: $ib + \lambda x = 0$ ise $\varepsilon x = 0$'dır, dolayısıyla $x \in K$ ve $\lambda x = i\bar hx$'tir. Demek ki $b = -\bar hx$ ve $i'b + \lambda'x = 0$'dır. $\varphi i = i'$ ve $p'\varphi = p$'dir, dolayısıyla $\xi$ ve $\xi'$ denktir.
:::

::: example ex:exto-cyclic (Devirli grupların genişlemeleri)
$m, n \geq 1$, $A = \mathbb{Z}/m$ ve $B = \mathbb{Z}/n$ olsun. $P_1 = P_0 = \mathbb{Z}$ ve $d_1 = m$ ile bir $h\colon \mathbb{Z} \to \mathbb{Z}/n$ homomorfizması $k = h(1)$ ile verilir. @eq:exto-pushout gereğince
$$ E_k = \langle u, e \mid nu = 0,\ me = ku \rangle, \qquad i(1) = u, \qquad p(u) = 0,\ p(e) = 1 . $$ {#eq:exto-ek}
Sınıflar $\operatorname{Ext}^1(\mathbb{Z}/m, \mathbb{Z}/n) = (\mathbb{Z}/n)/m(\mathbb{Z}/n) \cong \mathbb{Z}/\gcd(m, n)$'nin elemanlarıdır. $E_k$'nin bağıntı matrisinin determinantı, işaret farkıyla, $mn$'dir ve elemanlarının en büyük ortak böleni $g = \gcd(m, n, k)$'dir. Demek ki $E_k \cong \mathbb{Z}/g \oplus \mathbb{Z}/(mn/g)$'dir.

$m = n = p$ asal ise, @fig:exto-classes içindeki resmin $p = 3$ için gösterdiği gibi, $p$ sınıf vardır. $k = 0$ sınıfı $\mathbb{Z}/p \oplus \mathbb{Z}/p$'dir. Öteki $p - 1$ sınıfın hepsinin grubu $\mathbb{Z}/p^2$'dir ve bunlar $i$ ve $p$ dönüşümleriyle ayrılır. Bu, @prop:exsq-zp-extensions önermesidir.
:::

::: figure fig:exto-classes {fig=a10-exto-classes width=0.95}
$\mathbb{Z}/3$'ün $\mathbb{Z}/3$ ile genişlemelerinin üç sınıfı. Her sütun $B$'nin bir yan kümesidir ve oklar, $1$'in $e$ kaldırmasını ekler. Üç adımdan sonra $B$'ye, $3e = ku$ noktasına geri döneriz. $k = 1$ ve $k = 2$ sınıflarının grubu aynıdır: $\mathbb{Z}/9$.
:::

## İleri itme ve geri çekme

Bir $b\colon B \to B'$ homomorfizması $\xi$'yi, $E'' = (B' \oplus E)/\{(bx, -ix) : x \in B\}$ olan $b_\ast\xi$ *ileri itmesine* dönüştürür. Bir $a\colon A' \to A$ homomorfizması onu, $E' = \{(e, y) \in E \oplus A' : pe = ay\}$ olan $a^\ast\xi$ *geri çekmesine* dönüştürür. İkisi de genişlemedir: birincisi $A$'nın $B'$ ile, ikincisi $A'$'nın $B$ ile. Bunlar, @fig:exto-extension içindeki resimdeki gibi, $\xi \to b_\ast\xi$ ve $a^\ast\xi \to \xi$ dönüşümleriyle birlikte gelir.

::: figure fig:exto-extension {fig=a10-exto-extension width=0.95}
Orta satır: $\xi$ genişlemesi. Üst satır: $a$ boyunca geri çekmesi. Alt satır: $b$ boyunca ileri itmesi. Renkli kareler, geri çekme karesi ve ileri itme karesidir.
:::

::: proposition prop:exto-morphism (Genişlemelerin morfizmaları)
$(b, e, a)$, $A$'nın $B$ ile bir $\xi$ genişlemesinden $A'$'nın $B'$ ile bir $\xi'$ genişlemesine bir morfizma olsun. O zaman $\operatorname{Ext}^1(A, B')$'de $b_\ast c(\xi) = a^\ast c(\xi')$'dir. Özel olarak $c(b_\ast\xi) = b_\ast c(\xi)$'dir ve $a\colon A' \to A$ için $c(a^\ast\xi) = a^\ast c(\xi)$'dir.
:::

::: proof
Genişlemelerin morfizması, $\operatorname{Hom}(A, -)$'nin uzun tam dizilerinin bir morfizmasını verir. Demek ki $\delta'\colon \operatorname{Hom}(A, A') \to \operatorname{Ext}^1(A, B')$ için $b_\ast\delta(1_A) = \delta'(a)$'dır. $a$ ile bileşke, bir $\operatorname{Hom}(A', -) \to \operatorname{Hom}(A, -)$ doğal dönüşümüdür ve bağlantı morfizmaları onunla değişmelidir. Demek ki $\delta'(a) = \delta'(a^\ast 1_{A'}) = a^\ast c(\xi')$'dir. Son iddialar $a = 1$ ve $b = 1$ durumlarıdır.
:::

::: lean prop:exto-morphism
:::

@sec:exto-opening kısmındaki $E$ genişlemesi, $0 \to \mathbb{Z} \xrightarrow{6} \mathbb{Z} \to \mathbb{Z}/6 \to 0$ dizisinin $g$ boyunca geri çekmesidir.

## İki genişlemenin toplamı

$\operatorname{Ext}^1(A, B)$ bir gruptur, dolayısıyla genişlemeleri toplayabiliriz. Baer bunu Ext funktörü ortaya çıkmadan önce yaptı.

::: definition def:exto-baer-sum (Baer toplamı) {lean="none: Mathlib has no the Baer sum of extensions"}
$\xi$ ve $\xi'$, orta terimleri $E$ ve $E'$ olan, $A$'nın $B$ ile genişlemeleri olsun. $\xi + \xi'$ **Baer toplamı** (Baer sum), orta terimi
$$ E'' = \{(e, e') \in E \oplus E' : pe = p'e'\} \,/\, \{(ix, -i'x) : x \in B\} , $$ {#eq:exto-baer}
olan genişlemedir; dönüşümleri $B \to E''$, $x \mapsto [ix, 0]$ ve $E'' \to A$, $[e, e'] \mapsto pe$'dir.
:::

::: theorem thm:exto-baer-sum (Baer toplamı) {lean="none: the statement uses the Baer sum of extensions, which Mathlib does not have"}
$\xi + \xi'$, $A$'nın $B$ ile bir genişlemesidir ve $c(\xi + \xi') = c(\xi) + c(\xi')$'dir. Demek ki genişlemelerin sınıfları, $\operatorname{Ext}^1(A, B)$'ye izomorf olan bir değişmeli grup oluşturur. Parçalanan genişleme onun sıfırıdır ve $(E, i, p)$'nin tersi $(E, -i, p)$'dir.
:::

::: proof
$i''$ ve $p''$, @eq:exto-baer için verilen iki dönüşüm olsun. $[ix, 0] = 0$ ise $(ix, 0) = (iy, -i'y)$'dir, dolayısıyla $y = 0$ ve $x = 0$'dır. $p''$ dönüşümü örtendir, çünkü $p$ ve $p'$ örtendir. $pe = 0 = p'e'$ ise $e = ix$ ve $e' = i'x'$'dir ve $[ix, i'x'] = [i(x + x'), 0]$'dır. Demek ki $\xi + \xi'$ bir genişlemedir.

$\varepsilon$'un, $h$ ve $h'$ @lem:exto-class lemmasındaki gibi olan $\lambda$, $\lambda'$ kaldırmalarını alın. O zaman $\lambda''x = [\lambda x, \lambda'x]$, $\varepsilon$'un $E''$'ye bir kaldırmasıdır ve
$$ \lambda''d_1y = [ihy,\ i'h'y] = i''(hy + h'y) . $$
Demek ki $h'' = h + h'$'dir ve sınıflar toplanır. $(E, -i, p)$'nin sınıfı $-c(\xi)$'dir, çünkü $h$'nin yerini $-h$ alır. Gerisi @thm:exto-extensions teoreminden çıkar.
:::

@fig:exto-baer içindeki resim bir toplamı gösterir. Genel olarak @eq:exto-ek içindeki $E_k$ ve $E_{k'}$'nin Baer toplamı $E_{k + k'}$'dir: $m(e, e') = (ku, k'u') \sim ((k + k')u, 0)$'dır.

::: figure fig:exto-baer {fig=a10-exto-baer width=0.95}
$\mathbb{Z}/3$'ün $\mathbb{Z}/3$ ile, ikisi de $k = 1$ sınıfından olan iki genişlemesinin Baer toplamı. $A$'nın aynı elemanının üzerindeki $(e, e')$ çiftleri üç blok oluşturur. Bölüm grubu, renkli bir doğru üzerindeki çiftleri özdeşleştirir. $(e, e')$ ile üç adım $(u, u) \sim (2u, 0)$'a götürür, dolayısıyla toplam için $k = 2$'dir.
:::

::: algorithm alg:exto-baer (Sonlu devirli grupların genişlemelerinin Baer toplamı)
Girdi: $m, n \geq 1$ ve $\mathbb{Z}/m$'nin $\mathbb{Z}/n$ ile, her biri @eq:exto-ek içindeki $k$'siyle verilen iki genişlemesi. Çıktı: $E''$ grubundan bulunan, Baer toplamının $k$'si.

1. $E_k$'nin elemanlarını, $0 \leq y < m$ ve $0 \leq x < n$ olmak üzere $ye + xu$ olarak yazın. Bir toplamda $y \geq m$ olduğunda $y$'den $m$ çıkarın ve $x$'e $k$ ekleyin.
2. $y$'si aynı olan $(e_1, e_2)$ çiftlerini listeleyin ve @eq:exto-baer içindeki her sınıfta $x_2 = 0$ olan çifti seçin.
3. $(e, e)$ çiftini kendisiyle $m$ kez toplayın ve sonucu $B$'nin görüntüsünde okuyun.
:::

```go file=examples/A10/exto/baer.go region=baer
// Add returns the sum of two elements of E, with the carry M e = K u.
func (e Extension) Add(a, b [2]int) [2]int {
    y, x := a[0]+b[0], a[1]+b[1]
    if y >= e.M {
        y, x = y-e.M, x+e.K
    }
    return [2]int{y, x % e.N}
}

// BaerSum returns the K of the Baer sum of e and f, which have the same M
// and the same N. A pair (a, b) with a[0] = b[0] is an element of the sum.
func BaerSum(e, f Extension) int {
    var a, b [2]int
    for range e.M {
        a, b = e.Add(a, [2]int{1, 0}), f.Add(b, [2]int{1, 0})
        a, b[1] = e.Add(a, [2]int{0, b[1]}), 0 // (a, b + x u) ~ (a + x u, b)
    }
    return a[1]
}
```

::: check chk:exto-extensions
1. $\mathbb{Z}/6$'nın $\mathbb{Z}/4$ ile genişlemelerinin kaç sınıfı vardır ve hangi gruplar ortaya çıkar?
2. $\operatorname{Ext}^1(\mathbb{Z}/4, \mathbb{Z}) = \mathbb{Z}/4$ içindeki hangi sınıf, işaret farkıyla, @sec:exto-opening kısmındaki $E$ genişlemesine aittir?
3. $B$ bölünebilir bir grup olsun. @thm:exto-extensions, $E$ hakkında ne söyler?
:::
