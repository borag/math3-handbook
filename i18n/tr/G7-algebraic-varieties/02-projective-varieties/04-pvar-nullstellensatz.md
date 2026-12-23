---
title: "Projektif Nullstellensatz"
source: content/G7-algebraic-varieties/02-projective-varieties/04-pvar-nullstellensatz.md
source_hash: "df2ebca9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sıfır kümesi ne zaman boştur?

Cebirsel kapalı $k$ cismi üzerindeki afin uzayda bir denklem sisteminin çözümünün olmaması, yalnızca ideal $1$'i içerdiğinde olur. $\mathbb{P}^1$'de $x^2$ ve $y^2$ formlarının ortak sıfırı yoktur ve $(x^2, y^2)$, $1$'i içermez. Afin uzaydaki tek ortak sıfırları orijindir ve o, $\mathbb{P}^1$'in bir noktası değildir. Sıradaki teorem, çözümün olmamasının tek yeni yolunun bu olduğunu söyler.

::: theorem thm:pvar-nullstellensatz (Projektif Nullstellensatz) {lean="none: Mathlib has the affine Nullstellensatz, but not the projective form with the irrelevant ideal and homogeneous ideals"}
$k$ cebirsel kapalı olmak üzere $J$, $S = k[x_0, \dots, x_n]$'nin homojen bir ideali olsun.

1. $V(J) = \emptyset$ olması için gerek ve yeter koşul, bir $d \ge 0$ için $S_d \subseteq J$ olmasıdır. O zaman her $e \ge d$ için $S_e \subseteq J$'dir.
2. $V(J) \ne \emptyset$ ise $I(V(J)) = \operatorname{rad}(J)$'dir.
:::

::: proof
$J = S$ ise $V(J) = \emptyset$ ve $S_0 \subseteq J$'dir, dolayısıyla $J \ne S$ olsun. @prop:pvar-cone gereğince $V_{\mathrm{aff}}(J) = C(V(J))$'dir. Güçlü Nullstellensatz (A7, @thm:nlst-strong), $V_{\mathrm{aff}}(J)$'nin $S$'deki idealinin $\operatorname{rad}(J)$ olduğunu söyler.

1. $V(J)$ ancak ve ancak $V_{\mathrm{aff}}(J) = \{0\}$ ise boştur. $0$ noktasının ideali $(x_0, \dots, x_n)$'dir. Demek ki $V(J) = \emptyset$ ise $\operatorname{rad}(J) = (x_0, \dots, x_n)$'dir ve öyle bir $m \ge 1$ vardır ki her $i$ için $x_i^m \in J$ olur. $d = (n + 1)(m - 1) + 1$ olsun. Derecesi $d$ olan bir tek terimlide en az bir değişkenin üssü en az $m$'dir, çünkü aksi hâlde derece en çok $(n + 1)(m - 1)$ olur. Demek ki derecesi $d$ olan her tek terimli $J$'dedir ve $S_d \subseteq J$'dir. Tersine $S_d \subseteq J$ olsun. O zaman her $i$ için $x_i^d \in J$'dir. Bir ortak sıfırda bütün koordinatlar $0$'dır ve bu, $\mathbb{P}^n$'nin bir noktası değildir. $S_d \subseteq J$ ise $J$, derecesi $d + 1$ olan bütün tek terimlileri içerir, çünkü her biri, bir değişken ile derecesi $d$ olan bir tek terimlinin çarpımıdır.
2. $V(J) \ne \emptyset$ olsun. @prop:pvar-cone gereğince $I(V(J))$, $C(V(J)) = V_{\mathrm{aff}}(J)$ afin varyetesinin idealidir ve bu $\operatorname{rad}(J)$'dir.
:::

Bu teoreme **projektif Nullstellensatz** (projective Nullstellensatz) denir. $\mathfrak{m} = (x_0, \dots, x_n)$ idealinin sıfır kümesi $\emptyset$'dir ve hiçbir $X$ projektif varyetesi için $I(X) = \mathfrak{m}$ değildir, çünkü $I(\emptyset) = S$'dir. Bu nedenle bazı kitaplar $\mathfrak{m}$'ye *ilgisiz ideal* der.

::: corollary cor:pvar-dictionary (Projektif varyeteler ve idealler) {lean="none: Mathlib has the affine Nullstellensatz, but not the projective form with the irrelevant ideal, so the bijection with homogeneous radical ideals is not there"}
$X \mapsto I(X)$ ve $J \mapsto V(J)$ dönüşümleri, $\mathbb{P}^n$'deki projektif varyeteler ile $S$'nin $\mathfrak{m}$'den farklı homojen radikal idealleri arasında birbirinin tersi olan birebir eşlemelerdir. Kapsamaları ters çevirirler ve indirgenemez varyeteler bunların arasındaki asal ideallerle eşleşir.
:::

::: proof
$V(I(X)) = X$ olduğunu biliyoruz. $I(X)$ ideali homojendir (@exr:pvar-ideal-homogeneous) ve $f^m(a) = 0$, $f(a) = 0$ verdiğinden radikaldir. $I(X) = \mathfrak{m}$ ise $X = V(\mathfrak{m}) = \emptyset$ ve $I(X) = S$'dir; bu bir çelişkidir. Şimdi $J \ne \mathfrak{m}$ homojen ve radikal olsun. $V(J) \ne \emptyset$ ise teoremin 2. maddesi gereğince $I(V(J)) = J$'dir. $V(J) = \emptyset$ ise $J$ her değişkenin bir kuvvetini içerir, dolayısıyla $\mathfrak{m} \subseteq \operatorname{rad}(J) = J$'dir. $J \ne \mathfrak{m}$ olduğundan $J = S = I(\emptyset)$ elde ederiz. Asallar hakkındaki önerme @exr:pvar-irreducible-cone alıştırmasının bir parçasıdır.
:::

Cisim cebirsel kapalı olmalıdır. $\mathbb{R}$ üzerinde $x^2 + y^2 + z^2$ formunun $\mathbb{P}^2(\mathbb{R})$'de sıfırı yoktur ve katları hiçbir derecenin bütün formlarını içermez. $\mathbb{C}$ üzerinde birçok sıfırı vardır, örneğin $[1 : i : 0]$.

## Bir doğru ve bir hiperyüzey

İşte cebirin temel teoreminin projektif biçimi. Sonsuzdaki noktalarla birlikte istisnası yoktur.

::: proposition prop:pvar-line-hypersurface (Doğrular hiperyüzeyleri keser) {lean="none: Mathlib has no factorization of a binary form over an algebraically closed field into linear forms, nor the zeros of a form on a line of P^n"}
1. $k$ üzerinde, iki değişkenli, derecesi $d \ge 1$ olan sıfırdan farklı bir $F(s, t)$ formu $d$ tane doğrusal formun çarpımıdır. Demek ki $F$'nin $\mathbb{P}^1$'de en az bir ve en çok $d$ sıfırı, her doğrusal çarpanı saydığımızda ise tam $d$ sıfırı vardır.
2. $F$, $\mathbb{P}^n$ üzerinde derecesi $d \ge 1$ olan bir form ve $L$, $\mathbb{P}^n$'de bir doğru olsun. O zaman ya $L \subseteq V(F)$'dir ya da $L$, $V(F)$'yi en az bir ve en çok $d$ noktada keser.
:::

::: proof
1. $t^e$, $t$'nin $F$'yi bölen en yüksek kuvveti olsun. O zaman $F = t^eG$'dir; burada $G$'nin derecesi $m = d - e$'dir ve $s^m$'nin $G$'deki katsayısı bir $c \ne 0$'dır. $G(s, 1)$ polinomunun derecesi $m$'dir ve $k$ cebirsel kapalı olduğundan $c(s - \beta_1) \cdots (s - \beta_m)$ biçiminde çarpanlarına ayrılır. @eq:pvar-scaling gereğince $G(s, t) = t^mG(s/t, 1) = c(s - \beta_1t) \cdots (s - \beta_mt)$'dir. Bir $\alpha s - \beta t \ne 0$ doğrusal formunun $\mathbb{P}^1$'de tek bir sıfırı vardır: $[\beta : \alpha]$ noktası.
2. $L$, $[a]$ ve $[b]$'den geçen, noktaları $[sa + tb]$ olan doğru olsun. $F(sa + tb)$ polinomu ya $0$'dır ya da $s$ ve $t$'nin derecesi $d$ olan bir formudur. Birinci durumda $L \subseteq V(F)$'dir. İkinci durumda 1. maddeyi uygulayın.
:::

Bir doğru, onu içermeyen bir koniği ya iki noktada ya da iki kez sayılan tek bir noktada keser. Gerçek afin düzlemde birbirlerini ıskalayabilirler de; bunun iki nedeni vardır. Noktaların koordinatları $\mathbb{R}$'nin dışında olabilir ya da noktalar sonsuzda olabilir. $x = 1$ doğrusu $y = x^2$ parabolünü tek bir afin noktada, $(1, 1)$'de keser. $x^2 = yz$'de $x = z$ koyun ve $z(z - y) = 0$ elde edin: ikinci nokta $[0 : 1 : 0]$'dır.

İkinci maddenin ispatı, sık kullandığımız bir kural da verir: derecesi $d$ olan ve bir doğru üzerinde $d$'den çok sıfırı olan bir form, doğrunun tamamında sıfır olur. Bu kural için cismin cebirsel kapalı olması gerekmez, çünkü iki değişkenli, derecesi $d$ olan sıfırdan farklı bir formun her cisim üzerinde en çok $d$ sıfırı vardır. Bunu görmek için cismi içeren cebirsel kapalı bir cisme geçin. Farklı noktalar orada da farklı kalır.

::: check chk:pvar-nullstellensatz
1. $(x^3, y^2)$, $k[x, y]$'de derecesi $d$ olan bütün formları içerecek biçimdeki en küçük $d$'yi bulun.
2. $\mathbb{P}^1$'deki $V(x^2y, \, xy^2)$ projektif varyetesinin ideali nedir?
3. $y = 0$ doğrusu ve @fig:pvar-cone içindeki $y^2z = x^3 - xz^2$ eğrisi: bunlar hangi noktalarda kesişir?
:::
