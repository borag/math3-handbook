---
title: "Rasyonel varyeteler"
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/08-mrat-rational-varieties.md
source_hash: "2849f28b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{P}^n$'nin noktalarını listelemek kolaydır. Bir varyete $\mathbb{P}^n$ ile birasyonel ise, çemberde olduğu gibi, hemen hemen bütün noktaları $n$ serbest parametreyle listelenebilir.

::: definition def:mrat-rational-variety (Rasyonel varyete) {lean="none: Mathlib has no birational equivalence of quasi-projective varieties, so rational varieties have no statement there"}
Bir $n \ge 0$ için $\mathbb{P}^n$ ile birasyonel olan indirgenemez bir kuazi projektif $X$ varyetesine **rasyonel varyete** (rational variety) denir. @cor:mrat-birational gereğince bu, $k(X)$'in $k$'nin bir $k(t_1, \dots, t_n)$ saf aşkın genişlemesi olduğu anlamına gelir.
:::

## Kuadrikler

Bir çemberin bir noktasından geçen doğrular öteki bütün noktaları bulur. Uzaydaki bir kuadrik için aynısını yaparız (@fig:mrat-projection).

::: proposition prop:mrat-quadric (İndirgenemez kuadrikler rasyoneldir) {lean="none: Mathlib has no birational equivalence of quasi-projective varieties, so the rationality of a quadric has no statement there"}
$\operatorname{char} k \ne 2$ ve $X \subseteq \mathbb{P}^n$, rankı $r \ge 3$ olan bir kuadrik olsun. O zaman $X$ indirgenemezdir ve $\mathbb{P}^{n - 1}$ ile birasyoneldir.
:::

::: proof
$r \ge 3$ olduğundan, @thm:pvar-quadrics gereğince $X$'in formu doğrusal formların bir çarpımı değildir. Demek ki indirgenemezdir, $I(X)$ asal idealini üretir ve $X$ indirgenemezdir (@exr:pvar-irreducible-cone). @thm:pvar-quadrics gereğince $X$'in şu formun sıfır kümesi olduğunu varsayabiliriz:
$$ Q = x_0x_1 + g(x_2, \dots, x_n) , \qquad g \ne 0 , $$ {#eq:mrat-quadric}
çünkü iki karenin toplamı uygun koordinatlarda bir $x_0x_1$ çarpımıdır. $g$ formunun rankı $r - 2 \ge 1$'dir. Kuadrik $p = [1 : 0 : \dots : 0]$ noktasını içerir. $p$'den izdüşüm ve tersi şunlardır:
$$ \begin{aligned} \pi &: X \dashrightarrow \mathbb{P}^{n - 1} , & [x_0 : x_1 : \dots : x_n] &\mapsto [x_1 : \dots : x_n] , \\ \rho &: \mathbb{P}^{n - 1} \dashrightarrow X , & [u_1 : \dots : u_n] &\mapsto [-g(u_2, \dots, u_n) : u_1^2 : u_1u_2 : \dots : u_1u_n] . \end{aligned} $$ {#eq:mrat-projection}
$-g(u) \cdot u_1^2 + g(u_1u_2, \dots, u_1u_n) = 0$ olduğundan $\rho([u])$ noktası $X$ üzerindedir. $u_1 \ne 0$ açık kümesi üzerinde $\pi \circ \rho = \mathrm{id}$ olur. $X$'in $x_1 \ne 0$ açık kümesi üzerinde $-g(x_2, \dots, x_n) = x_0x_1$ olur. Demek ki $\rho(\pi([x])) = [x_0x_1 : x_1^2 : x_1x_2 : \dots : x_1x_n] = [x]$'tir. İki açık küme de boş değildir, dolayısıyla iki dönüşüm bunlar arasında izomorfizmadır.
:::

İspat tekil kuadrikleri de kapsar. $r \le n$ ise $X$ bir konidir ve $p$, tepe noktasının dışında bir noktadır. Rankı $1$ olan bir kuadrik iki kez sayılan bir hiperdüzlemdir, rankı $2$ olan bir kuadrik ise iki hiperdüzlemin birleşimidir.

::: figure fig:mrat-projection {fig=g7-mrat-projection width=0.62}
En yüksek noktası $p$'den bir düzleme izdüşürülen bir küre. $p$'den ve düzlemin bir $u$ noktasından geçen doğru küreyle bir noktada daha, $\rho(u)$'da kesişir. $p$'den geçip küreye değen doğrular düzleme paraleldir, dolayısıyla resmin hiçbir noktasını vermezler.
:::

Açık kümelerin dışında ne olur? $\mathbb{P}^3$ içindeki $xw = yz$ kuadriği ve $p = [1 : 0 : 0 : 0]$ noktası için dönüşümler şunlardır:
$$ \pi([x : y : z : w]) = [y : z : w] , \qquad \rho([u : v : w]) = [uv : uw : vw : w^2] . $$ {#eq:mrat-segre-plane}
Kuadriğin $y = w = 0$ ve $z = w = 0$ doğruları $p$'den geçer. $\pi$ dönüşümü birinci doğrunun $p$ dışındaki bütün noktalarını $[0 : 1 : 0]$'a, ikincininkileri $[1 : 0 : 0]$'a gönderir. Bu iki noktada $\rho$ tanımlı değildir, çünkü onun dört formunun ortak çarpanı yoktur ve hepsi orada $0$'dır (@exr:mrat-pgln). Aynı biçimde $\pi$, $p$'de tanımlı değildir, çünkü iki doğru üzerinde farklı sabit değerleri vardır. Düzlemdeki $w = 0$ doğrusunun öteki bütün noktaları $p$'ye gider. Demek ki bir birasyonel dönüşüm eğrileri noktalara büzebilir ve tersi, bunu başka eğrilerle yapar.

Bir kuadrik için genel yöntem, bir $p$ noktasıyla başlar ve ondan geçen doğruları kullanır. $B(p, v) = Q(p + v) - Q(p) - Q(v)$ olsun. $Q(p) = 0$ ise $Q(\lambda p + v) = \lambda B(p, v) + Q(v)$ olur. Demek ki $p$ ve $v$'den geçen doğru üzerindeki ikinci nokta şudur:
$$ B(p, v)\,v - Q(v)\,p . $$ {#eq:mrat-second-point}
$B(p, v) = 0$ ve $Q(v) \ne 0$ ise doğru kuadriğe $p$'de değer ve formül yine $p$'yi verir.

::: algorithm alg:mrat-param (Noktalarından birinden bir kuadrik)
Girdi: katsayıları $\mathbb{Z}$ içinde ya da $m$ asal olmak üzere $\mathbb{F}_m$ içinde olan, derecesi $2$ olan bir $Q$ formu, $Q(p) = 0$ olan bir $p$ noktası ve $p$'nin bir katı olmayan bir $v$ vektörü. Çıktı: kuadriğin, $p$ ve $v$'den geçen doğru üzerindeki ikinci noktası.

1. $Q(v)$ ve $B(p, v) = Q(p + v) - Q(v)$'yi hesaplayın.
2. $B(p, v)\,v - Q(v)\,p$'yi hesaplayın. Bu $0$ ise doğrunun tamamı kuadriğin üzerindedir ve yanıt yoktur.
3. Elemanların en büyük ortak bölenine, $\mathbb{F}_m$ üzerinde ise $0$ olmayan ilk elemana bölün.
:::

```go file=examples/G7/maps/maps.go region=second
b := make([]int, len(p))
for i := range p {
    b[i] = p[i] + v[i]
}
qv := q.At(v)
bpv := q.At(b) - qv // Q(p) = 0
for i := range p {
    b[i] = bpv*v[i] - qv*p[i]
}
return normal(b, m)
```

$x^2 + y^2 - z^2$ çemberi, $p = (-1, 0, 1)$ noktası ve $v = (2, 1, 0)$ için fonksiyon, işaret farkıyla, $(3, 4, 5)$ döndürür ve $v = (3, 2, 0)$, $(5, 12, 13)$ verir. @exr:mrat-quadric-f7 algoritmayı $\mathbb{F}_7$ üzerinde kullanır.

## Kuadratik Cremona dönüşümü

::: proposition prop:mrat-cremona (Kuadratik Cremona dönüşümü) {lean="none: this library has only the identity of the coordinate vectors, not the rational map and its domain"}
Şu rasyonel dönüşümü alın:
$$ \kappa : \mathbb{P}^2 \dashrightarrow \mathbb{P}^2 , \qquad \kappa([x : y : z]) = [yz : xz : xy] $$ {#eq:mrat-cremona}
Bu, $\kappa \circ \kappa = \mathrm{id}$ eşitliğini sağlar, dolayısıyla birasyoneldir. Tanım bölgesi, $[1 : 0 : 0]$, $[0 : 1 : 0]$ ve $[0 : 0 : 1]$ noktaları çıkarılmış $\mathbb{P}^2$'dir.
:::

::: proof
$xyz \ne 0$ ise $\kappa([x : y : z]) = [\tfrac1x : \tfrac1y : \tfrac1z]$ olur. Demek ki $\kappa$ bu küme üzerinde kendi tersidir. $yz, xz, xy$ formlarının ortak sıfırları yalnızca üç köşedir, dolayısıyla $\kappa$ öteki bütün noktalarda tanımlıdır.

$\kappa$'nın $[0 : 0 : 1]$'de tanımlı olduğunu varsayın. Bu noktanın yakınında, aynı dereceden, noktada hepsi birden $0$ olmayan üç $F_0, F_1, F_2$ formuyla verilir. İki formül de aynı dönüşümü verir, dolayısıyla formlar olarak $F_0 \cdot xz = F_1 \cdot yz$ ve $F_0 \cdot xy = F_2 \cdot yz$ olur. Bu nedenle $xF_0 = yF_1$ ve $xF_0 = zF_2$ olur. Demek ki $F_0$ hem $y$ ile hem $z$ ile, $F_1$ ile $F_2$ ise $x$ ile bölünür. Üçü de $[0 : 0 : 1]$'de $0$'dır, bu bir çelişkidir. Öteki köşeler simetriyle çıkar.
:::

$\kappa$ dönüşümüne **kuadratik Cremona dönüşümü** (quadratic Cremona transformation) denir. $xyz = 0$ üçgeninin her kenarını, köşeleri çıkarılmış olarak, karşı köşeye gönderir. $abc \ne 0$ olan bir $ax + by + cz = 0$ doğrusu, üç köşeden geçen $ayz + bxz + cxy = 0$ koniğine gider (@fig:mrat-cremona). Bir köşeden geçen bir doğru için bu konik parçalanır ve yalnızca bir kısmı görüntüdür (@exr:mrat-cremona-line).

::: figure fig:mrat-cremona {fig=g7-mrat-cremona width=0.95}
Solda, hiçbiri $xyz = 0$ üçgeninin bir köşesinden geçmeyen üç doğru. Sağda, bunların $\kappa$ altındaki görüntüleri, üç köşeden geçen üç konik. Her koniğin rengi kendi doğrusunun rengidir. İki doğru tek bir noktada kesişir ve görüntüleri, o noktanın görüntüsünde ve köşelerde kesişir.
:::

Formlarla verilen dönüşümlerin bir bileşkesinin genellikle bir ortak çarpanı vardır. $\kappa \circ \kappa$ için yerine koyma, ortak çarpanı $xyz$ olan $[x^2yz : xy^2z : xyz^2]$'yi verir. Çarpan orada durduğu sürece formül tanım bölgesinin bir kısmını gizler.

::: algorithm alg:mrat-compose (Rasyonel dönüşümlerin bileşkesi)
Girdi: $n + 1$ değişkenli, aynı dereceden $F_0, \dots, F_m$ formları ve $m + 1$ değişkenli, aynı dereceden $G_0, \dots, G_l$ formları. Çıktı: $G \circ F$'yi veren, ortak çarpanı olmayan formlar ya da bütün $G_i(F_0, \dots, F_m)$'lerin $0$ olduğu yanıtı.

1. Yerine koyun: $H_i = G_i(F_0, \dots, F_m)$. Bütün $H_i$'ler $0$ ise durun.
2. Bütün $H_i$'lerin $D$ en büyük ortak bölenini hesaplayın. $H_0/D, \dots, H_l/D$'yi döndürün.
:::

```go file=examples/G7/maps/maps.go region=compose
h := make(Map, len(g))
var d Poly
for i := range g {
    h[i] = g[i].Subst(f)
    d = Gcd(d, h[i])
}
if d.IsZero() {
    return nil, false // the image of f lies where g is not defined
}
for i := range h {
    h[i], _ = h[i].Div(d)
}
return h, true
```

$\mathbb{P}^n$ için yanıt tanım bölgesini belirler: $S$ içinde tek türlü çarpanlama olduğundan, dönüşümün tanım bölgesi, ortak çarpanı olmayan formların hepsinin birden sıfır olmadığı kümedir. Gerekçe, $\kappa$ için kullandığımızın aynısıdır (@exr:mrat-pgln).

## Bir doğruyla örtülen eğriler

Bir $n$ için $\mathbb{P}^n \dashrightarrow X$ baskın rasyonel dönüşümü varsa $X$ varyetesi *ünirasyoneldir*. $n = 1$ için bu, rasyonel olmaktan daha genel değildir.

::: corollary cor:mrat-luroth (Kaynağı doğru olan bir dönüşümü bulunan eğriler) {lean="none: Mathlib has Luroth's theorem only for fields, not for rational maps from P^1 to a variety"}
$X$, bir nokta olmayan indirgenemez bir kuazi projektif varyete olsun. Bir $\mathbb{P}^1 \dashrightarrow X$ baskın rasyonel dönüşümü varsa $X$, $\mathbb{P}^1$ ile birasyoneldir.
:::

::: proof
@thm:mrat-function-fields gereğince $k$-cebirlerinin bir $k(X) \to k(\mathbb{P}^1) = k(t)$ homomorfizması vardır. Demek ki $k(X)$, $k \subseteq M \subseteq k(t)$ olan bir $M$ cismine izomorftur. $M = k$ ise $X$'in afin bir açık kümesi üzerinde bütün koordinatlar sabittir ve $X$ bir noktadır. Demek ki $M \ne k$'dir ve Lüroth teoremi gereğince (A5, @thm:aclo-luroth) $M = k(u) \cong k(t)$ olur.
:::

## Rasyonel olmayan bir kübik

$y^2 = x^3 + x^2$ düğümlü kübiğinin $(t^2 - 1, t^3 - t)$ parametrizasyonu vardır (@prop:avar-node-points). $y^2 = x^3 - x$ eğrisi benzer görünür, ama parametrizasyonu yoktur.

::: proposition prop:mrat-cubic-not-rational (Rasyonel olmayan bir kübik) {lean="none: Mathlib has no rational maps to a curve, and the proof needs the four squares lemma for polynomials, which is not there either"}
$\operatorname{char} k \ne 2$ olsun. $X = V(y^2 - x^3 + x) \subseteq \mathbb{A}^2$ eğrisi indirgenemezdir ve rasyonel değildir.
:::

İspat Fermat'nın inişidir. Bir denklemin büyük çözümlerinden daha küçük çözümler üretir; burada tam sayıların yerinde polinomlar vardır. Büyüklüğü derece ölçer.

::: lemma lem:mrat-four-squares (Bir demette dört kare) {lean="none: the descent argument with square roots in k[t] and the degrees of p and q is a long proof that Mathlib does not give"}
$\operatorname{char} k \ne 2$ ve $p, q \in k[t]$ aralarında asal olsun. Dört farklı $[\lambda : \mu] \in \mathbb{P}^1$ noktası için $\lambda p + \mu q$'nun $k[t]$ içinde bir kare olduğunu varsayın. O zaman $p$ ve $q$ sabittir.
:::

::: proof
$p$ ve $q$'nun ikisinin birden sabit olmadığı böyle ikililer bulunduğunu varsayın. Bunlar arasından $m = \max(\deg p, \deg q)$'nun olabildiğince küçük olduğu birini seçin. $p$ ve $q$'nun yerine onların bağımsız iki doğrusal bileşimini koyabiliriz. Bu, varsayımları ve $m$ sayısını korur. Sabitlerle çarptıktan sonra dört kareden üçünün $p$, $q$ ve $p - q$ olduğunu varsayabiliriz, çünkü $k$ içinde her sabit bir karedir. Aynı nedenle dördüncüyü, bir sabit çarpan farkıyla, $c \in k$ ve $c^2 \ne 0, 1$ olmak üzere $p - c^2q$ olarak yazabiliriz.

$p = a^2$ ve $q = b^2$ yazın. O zaman $a$ ile $b$ aralarında asaldır ve
$$ p - q = (a - b)(a + b) , \qquad p - c^2q = (a - cb)(a + cb) $$
karedir. $a - b$ ve $a + b$ çarpanları aralarında asaldır, çünkü toplamları $2a$, farkları ise işaret farkıyla $2b$'dir. Demek ki her biri bir karedir. Aynı biçimde, $c \ne 0$ olduğundan $a - cb$ ve $a + cb$ karedir. $c \ne 0$, $c \ne \pm 1$ ve $1 \ne -1$ olduğundan $a \pm b$, $a \pm cb$ dört bileşimi $\mathbb{P}^1$'in dört farklı noktasına aittir. Demek ki $a, b$ aynı türden bir ikilidir ve $\max(\deg a, \deg b) = m/2$'dir. Bu, $m$'den küçüktür ve $0$ değildir, bu bir çelişkidir.
:::

::: proof (@prop:mrat-cubic-not-rational önermesinin ispatı)
$x^3 - x = x(x - 1)(x + 1)$ polinomu $k(x)$ içinde bir kare değildir. Demek ki $y^2 - (x^3 - x)$, $k(x)[y]$ içinde indirgenemezdir ve Gauss lemması gereğince $k[x, y]$ içinde indirgenemezdir. Bu nedenle $X$ indirgenemezdir. $x$'in sıfırdan farklı hiçbir polinomu $X$ üzerinde sıfır olmaz, dolayısıyla $x$, $k(X)$ içinde $k$ üzerinde aşkındır ve $k(X)$, $k(x)$'in sonlu bir genişlemesidir.

$X$'in rasyonel olduğunu varsayın. $k(X)$'in aşkınlık derecesi $1$'dir, dolayısıyla $k(X) \cong k(t)$ olur. $x$ ve $y$'nin görüntüleri, $k[t]$'deki polinomların en sade biçimdeki $p/q$ ve $r/s$ oranlarıdır; $r^2/s^2 = (p/q)^3 - p/q$ olur ve $p/q$ sabit değildir. Paydalarla çarparız:
$$ r^2q^3 = s^2\,p\,(p - q)(p + q) . $$ {#eq:mrat-descent}
$p$ ile $q$ aralarında asal olduğundan $q^3$, $p(p - q)(p + q)$ ile aralarında asaldır. Ayrıca $r^2$, $s^2$ ile aralarında asaldır. Demek ki bir $c \ne 0$ sabitiyle $q^3 = cs^2$ ve $c\,r^2 = p(p - q)(p + q)$ olur. $q^3$ içinde her asal çarpanın üssü çift sayıdır, dolayısıyla $q$ içinde de üssü çift sayıdır. Bu nedenle $q$ bir karedir. $\operatorname{char} k \ne 2$ olduğundan $p$, $p - q$ ve $p + q$ çarpanları ikişer ikişer aralarında asaldır. Çarpımları bir karedir, dolayısıyla her biri bir karedir. Şimdi $p$, $q$, $p - q$ ve $p + q$ karedir ve @lem:mrat-four-squares, $p$ ile $q$'nun sabit olduğunu söyler. Ama $p/q$ sabit değildir, bu bir çelişkidir.
:::

::: pitfall pit:mrat-char-two (Karakteristik 2)
Karakteristik $2$'de eğri $y^2 = x(x + 1)^2$'dir. O zaman $u = y/(x + 1)$, $u^2 = x$ eşitliğini sağlar, dolayısıyla $k(X) = k(u)$ olur ve $X$ rasyoneldir.
:::

$X$'in, $X$ dışındaki kapalı alt kümeleri sonludur (@prop:avar-plane-closed), dolayısıyla $\mathbb{P}^1$'den $X$'e sabit olmayan bir rasyonel dönüşüm baskın olurdu. @cor:mrat-luroth gereğince böyle bir dönüşüm yoktur. Yüzeyler için, ispatlamadığımız benzer bir ifade geçerlidir: $\operatorname{char} k = 0$ ise her ünirasyonel yüzey rasyoneldir. $3$ boyutta bu yanlıştır: $\mathbb{P}^4$ içindeki pürüzsüz bir kübik hiperyüzey $\operatorname{char} k \ne 2$ için ünirasyoneldir (@exr:mrat-cubic-threefold) ve Clemens ile Griffiths'in bir teoremine göre $\mathbb{C}$ üzerinde hiçbir zaman rasyonel değildir [@clemensgriffiths1972].

::: check chk:mrat-rational-varieties
1. $\mathbb{P}^3$ içindeki (koordinatları $x, y, z, w$ olan) $xz = y^2$ kuadrik konisinden $\mathbb{P}^2$'ye bir birasyonel dönüşüm bulun.
2. $\kappa([1 : 2 : 3])$ ve $\kappa([0 : 1 : 1])$'i hesaplayın.
3. @prop:mrat-cubic-not-rational önermesinin ispatı $y^2 = x^3 + x^2$ için nerede bozulur?
:::
