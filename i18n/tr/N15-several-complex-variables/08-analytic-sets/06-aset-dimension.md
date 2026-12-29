---
title: "Boyut"
source: content/N15-several-complex-variables/08-analytic-sets/06-aset-dimension.md
source_hash: "2343a1a5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzenli bir noktada $\mathcal{O}_{n, x}/\mathcal{I}(A_x)$ halkasının boyutu, @eq:aset-regular-ideal gereğince, altmanifoldun boyutudur. Bunu bütün noktalarda tanım olarak alırız.

::: definition def:aset-dimension (Boyut) {lean="none: the algebra is ringKrullDim in Mathlib"}
$A$ bir analitik küme ve $x \in A$ olsun. $A$'nın $x$'teki boyutu, yani **analitik kümenin boyutu** (dimension of an analytic set), bir halkanın [[krull-dimension|Krull boyutudur]]:
$$ \dim_x A = \dim \mathcal{O}_{n, x}/\mathcal{I}(A_x) . $$ {#eq:aset-dimension}
$\dim A = \sup_{x \in A} \dim_x A$ koyarız. Bütün $x \in A$ için $\dim_x A = d$ ise $A$'nın *saf boyutu* $d$'dir. Boş kümenin boyutu $-\infty$'dur.
:::

::: theorem thm:aset-dimension (Saymanın dört yolu) {lean="none: rests on thm:aset-parametrization"}
$A$ bir analitik küme ve $x \in A$ olsun. $A^1, \dots, A^s$, $A_x$'in indirgenemez bileşenleri olsun ve $d_i$, @thm:aset-parametrization teoremindeki $d$ sayısının $A^i$ için olanı olsun. $A$'nın düzenli noktaları $A$'da yoğundur ve şu sayılar eşittir:

1. $\dim_x A$;
2. $d_1, \dots, d_s$ sayılarının, yani yerel parametrelemelerdeki serbest koordinat sayılarının en büyüğü;
3. $x$'in her komşuluğu $A$'nın $d$ boyutlu düzenli noktalarını içerecek biçimdeki en büyük $d$;
4. $f_i(x) = 0$ olan ve $A$ üzerinde $x$ yakınındaki tek ortak sıfırları $x$ olan $f_1, \dots, f_r \in \mathcal{O}_{n, x}$ bulunacak biçimdeki en küçük $r$.
:::

::: proof
$\mathfrak{p}_i = \mathcal{I}(A^i)$ koyun. $i \ne j$ için $A^i \not\subseteq A^j$'dir, dolayısıyla $g_{ij} \notin \mathfrak{p}_i$ olan bir $g_{ij} \in \mathfrak{p}_j$ vardır. $G_i = \prod_{j \ne i} g_{ij}$ olsun. $\mathfrak{p}_i$ asal olduğundan $G_i \notin \mathfrak{p}_i$'dir. $G_i \ne 0$ olan yerden başka hiçbir bileşen geçmez.

*1 ve 2.* $\mathcal{I}(A_x) = \bigcap_i \mathfrak{p}_i$'yi içeren bir asal ideal, $\mathfrak{p}_i$'lerden en az birini içerir. Demek ki $\mathcal{I}(A_x)$'i içeren asal ideallerin her zinciri, bir $\mathfrak{p}_i$'yi içeren asal ideallerin bir zinciridir. O hâlde $\dim_x A = \max_i \dim \mathcal{O}_{n, x}/\mathfrak{p}_i = \max_i d_i$'dir.

*Düzenli noktalar.* $A^i$'lerin temsilcilerini $x$'in, içinde $A = A^1 \cup \dots \cup A^s$ olan ve $g_{ij}$'lerin holomorf olup $A^j$ üzerinde sıfır olduğu bir $U_0$ komşuluğunda seçeriz. Her $i$ için $P_i$, $i$'ye ait koordinatlarda, @thm:aset-parametrization teoremindeki gibi, $\bar P_i \subseteq U_0$ olan bir polidisk olsun. $G_i$ için @cor:aset-generic gereğince $A^i \cap P_i$'de yoğun, $A^i$ içinde açık, $d_i$ boyutlu bağlantılı bir altmanifold olan ve üzerinde $G_i$'nin sıfırı bulunmayan bir $S_i \subseteq A^i \cap P_i$ kümesi vardır. $S_i$'nin bir noktasının yakınında $A$ kümesi $A^i$'dir. Demek ki
$$ S_i \subseteq \operatorname{Reg} A \text{, boyutu: } d_i , \qquad S_1 \cup \dots \cup S_s \text{ şu kümede yoğundur: } A \text{, şu noktanın yakınında: } x . $$ {#eq:aset-good-parts}
Özellikle düzenli noktalar $A$'da yoğundur.

*2 ve 3.* $x$'in her komşuluğu $S_i$'nin noktalarını içerir ve bunlar $d_i$ boyutlu düzenli noktalardır. Tersine, $y$, $A$'nın $\bigcap P_i$'deki $e$ boyutlu düzenli bir noktası olsun. $y$ yakınında $A$'nın bütün noktaları $e$ boyutlu düzenli noktalardır ve bunların bazıları bir $S_i$'dedir. Demek ki $e = d_i$'dir. O hâlde $x$ yakınında düzenli noktalardaki boyutlar tam olarak $d_1, \dots, d_s$ sayılarıdır.

*1 ve 4.* $R = \mathcal{O}_{n, x}/\mathcal{I}(A_x)$ ve $\mathfrak{m}$ onun maksimal ideali olsun. $f_1, \dots, f_r$, $x$'te sıfır olsun. @thm:aset-nullstellensatz gereğince $A$ üzerinde $x$ yakınındaki tek ortak sıfırları ancak ve ancak $\mathcal{I}(A_x) + (f_1, \dots, f_r)$'nin radikali $\mathfrak{m}_{n, x}$ ise $x$'tir. Bu, $f_i$'lerin sınıflarının $R$'nin, radikali $\mathfrak{m}$ olan bir idealini ürettiği anlamına gelir. @thm:hsam-dimension gereğince böyle bir idealin en az üreteç sayısı $\dim R$'dir.
:::

::: example ex:aset-cone (Dört kez sayılan koni)
$A \subseteq \mathbb{C}^3$, $xy = z^2$ konisi olsun ve $0$ noktasına bakın. Boyutunu dört yoldan sayarız (@fig:aset-dimension).

1. $xy$ bir kare olmadığından $z^2 - xy$ polinomu indirgenemezdir. Demek ki @thm:aset-hypersurface gereğince $\mathcal{I}(A_0) = (z^2 - xy)$'dir. @prop:hsam-hypersurface gereğince halkanın boyutu $3 - 1 = 2$'dir.
2. $(x, y)$-düzlemine izdüşümün iki yaprağı vardır: $z = \pm\sqrt{xy}$. Diskriminant $4xy$'dir. İki koordinat serbesttir.
3. $(-y, -x, 2z)$ türevi yalnızca $0$'da $0$'dır. Demek ki öteki bütün noktalar düzenlidir ve boyut 2'dir.
4. $x$ ve $y$ fonksiyonlarının $A$ üzerindeki tek ortak sıfırı $0$'dır. Teorem gereğince bir fonksiyon yetmez. Örneğin $x = 0$, $z = 0$ verir ve bu bütün $y$-eksenidir.
:::

::: figure fig:aset-dimension {fig=n15-aset-dimension width=1.0 panels=4}
$xy = z^2$ konisi için $0$'da @ex:aset-cone içindeki dört sayı. (a) resmi halkadaki asal ideallerin bir zinciridir, (b) düzlem üzerindeki iki yaprağı gösterir. (c) resminde teğet düzlemiyle bir düzenli nokta, (d) resminde ise geriye yalnızca $0$'ı bırakan iki denklem vardır.
:::

Boyut noktaya bağlı olabilir, ama her biçimde değil.

::: corollary cor:aset-dimension (Boyut nasıl değişir?) {lean="none: rests on thm:aset-dimension"}
1. $x$ yakınındaki $y \in A$ için $\dim_y A \le \dim_x A$'dır.
2. $A_x$ indirgenemez ve $d$ boyutlu olsun. $x$'in bir komşuluğunda $A$ kümesinin saf boyutu $d$'dir. Daha genel olarak, $x$ yakınında her $A^i$ bileşeninin saf boyutu $d_i$'dir.
3. $B_x \subseteq A_x$, $B_x \ne A_x$ olan analitik küme filizleri olsun ve $A_x$ indirgenemez olsun. O zaman $\dim_x B < \dim_x A$'dır.
4. Bir $A_x$ filizi için $\dim_x A = n$, ancak ve ancak $A$, $x$'in bir komşuluğu ise geçerlidir. $A_x$'in bütün bileşenlerinin boyutu ancak ve ancak $f(x) = 0$ olan bir $f \ne 0$ için $\mathcal{I}(A_x) = (f)$ ise $n - 1$'dir.
:::

::: proof
1. $x$ yakınında düzenli noktalardaki boyutlar $d_1, \dots, d_s$ sayıları arasındadır. Demek ki iddia, $y$'de @thm:aset-dimension teoreminin 3. maddesinden çıkar.
2. @thm:aset-parametrization teoreminin $P$ polidiskinde, bir $y \in A \cap P$ noktasının her komşuluğu $A_\delta$'nın noktalarını içerir. Demek ki $y$ yakınındaki düzenli noktaların boyutu $d$'dir ve $\dim_y A = d$'dir.
3. $\mathfrak{p} = \mathcal{I}(A_x)$ ideali asaldır ve $\mathcal{I}(B_x)$'ten küçüktür. $\mathfrak{p}$'yi, $\mathcal{I}(B_x)$'i içeren asal ideallerin bir zincirinin başına koyarız. Demek ki $\dim_x A \ge 1 + \dim_x B$'dir.
4. $\dim_x A = n$ ise @lem:aset-coordinates gereğince bir $\mathfrak{p}_i$, $0$'dır. Şimdi bütün $d_i = n - 1$ olsun. O zaman $\mathfrak{p}_i \ne 0$'dır ve indirgenemez bir $p_i$ filizi içerir. $(p_i) \subseteq \mathfrak{p}_i$ ideallerinin ikisi de asaldır ve bölüm halkalarının boyutu $n - 1$'dir ($(p_i)$ için @prop:hsam-hypersurface), dolayısıyla eşittirler. O hâlde $\mathcal{I}(A_x) = \bigcap_i (p_i) = (p_1 \cdots p_s)$'dir.

   Tersine, $f \ne 0$ ve $f(x) = 0$ ile $\mathcal{I}(A_x) = (f)$ olsun. $\mathcal{O}_{n, x}$ halkası faktöriyeldir (@thm:wprp-noetherian) ve bir filizin ideali kendi radikaline eşittir. Demek ki $f$, tersinir çarpan farkıyla, indirgenemez filizlerin bir $p_1 \cdots p_s$ çarpımıdır; bu filizlerin hiçbiri bir başkası ile tersinir bir elemanın çarpımı değildir. O hâlde $(f) = \bigcap_i (p_i)$'dir, $(p_i)$ idealleri asaldır ve hiçbiri bir başkasını içermez. @cor:aset-primes ve @lem:aset-dictionary gereğince $\mathcal{V}(p_i)$'ler $A_x$'in bileşenleridir ve idealleri $(p_i)$'lerdir. @prop:hsam-hypersurface gereğince boyutları $n - 1$'dir.
:::

::: example ex:aset-plane-line (Bir düzlem ve bir doğru)
$A \subseteq \mathbb{C}^3$, $(z, w, v)$ koordinatlarıyla, $zw = 0$ ve $zv = 0$ ile verilsin. Bu, $z = 0$ düzlemi ile $w = v = 0$ doğrusunun birleşimidir. Düzlemin noktalarında, $0$'da da, boyut 2'dir. Doğrunun $z \ne 0$ olan noktalarında 1'dir. Demek ki $A$ bağlantılı olduğu hâlde $\dim_x A$ sabit değildir. $0$'da boyut, 1. maddenin izin verdiği gibi, yukarı sıçrar.
:::

## Denklemlerle kesmek

::: corollary cor:aset-cut (Her denklem en fazla bir boyuta mal olur) {lean="none: rests on thm:aset-dimension"}
$A$ ve $B$, $\Omega$'da analitik kümeler ve $x \in A$ olsun.

1. $A_x$ indirgenemez ve $d$ boyutlu olsun ve $f \in \mathcal{O}_{n, x}$ için $f(x) = 0$ ve $f \notin \mathcal{I}(A_x)$ olsun. O zaman $A_x \cap \mathcal{V}(f)$'nin her indirgenemez bileşeninin boyutu $d - 1$'dir.
2. $f_i(x) = 0$ olan $f_1, \dots, f_r \in \mathcal{O}_{n, x}$ alın. O zaman $\dim_x(A \cap \{f_1 = \dots = f_r = 0\}) \ge \dim_x A - r$'dir.
3. $x \in A \cap B$ ise $\dim_x(A \cap B) \ge \dim_x A + \dim_x B - n$'dir.
:::

::: proof
1. $R = \mathcal{O}_{n, x}/\mathcal{I}(A_x)$ olsun. Sıfır böleni yoktur ve $f$'nin sınıfı $0$ değildir. Demek ki @prop:hsam-hypersurface gereğince $\dim R/(f) = d - 1$'dir. @thm:aset-nullstellensatz gereğince $C_x = A_x \cap \mathcal{V}(f)$'nin ideali $\mathcal{I}(A_x) + (f)$'nin radikalidir ve ikisini içeren asal idealler aynıdır. Demek ki $\dim_x C = d - 1$'dir ve her bileşenin boyutu en çok budur. $C^1$, $C_x$'in $e$ boyutlu bir bileşeni olsun. @eq:aset-good-parts gereğince $x$ yakınında, $C$'nin, $C = C^1$ olan $e$ boyutlu düzenli $y$ noktaları vardır. $y$'yi, $A$'nın $y$ yakınındaki saf boyutu $d$ olacak kadar yakın seçeriz. $A'$, $A_y$ filizinin indirgenemez bir bileşeni olsun. @cor:aset-dimension gereğince boyutu $d$'dir. $f$, $A'$ üzerinde sıfırsa $A' \subseteq C_y$ ve $d \le e$'dir, ama $e \le d - 1$'dir. Demek ki $f \notin \mathcal{I}(A')$'dır. Önceki gibi, $A' \cap \mathcal{V}(f)$'nin boyutu $d - 1$'dir ve bu küme $C_y$'nin bir parçasıdır. O hâlde $d - 1 \le e$'dir.
2. $r = 1$ için $R$, herhangi bir $A_x$ filizi için, 1. maddenin ispatındaki gibi olsun. @prop:hsam-hypersurface gereğince $\dim R/(f_1) \ge \dim R - 1$'dir. $r > 1$ için bunu yineleriz.
3. $A \times B \subseteq \Omega \times \Omega$ kümesi analitiktir. $(x, x)$ yakınında, $y$ ve $y'$ en büyük boyutlu düzenli noktalar olmak üzere, $(y, y')$ noktalarını içerir. Bunlarda $A \times B$, $\dim_x A + \dim_x B$ boyutlu bir altmanifolddur. Demek ki $\dim_{(x, x)}(A \times B) \ge \dim_x A + \dim_x B$'dir. Köşegenin $n$ tane $z_j - w_j = 0$ denklemiyle keser ve 2. maddeyi kullanırız. $z \mapsto (z, z)$ doğrusal dönüşümü $A \cap B$'yi $(A \times B) \cap \{z = w\}$'ye götürür, dolayısıyla boyutlar uyuşur.
:::

3\. madde tekil bir kümenin içinde yanlıştır. $\mathbb{C}^4$'te $Q$, 3 boyutlu $xy = zw$ konisi olsun. Bu koni $x = z = 0$ ve $y = w = 0$ düzlemlerini içerir. Düzlemler yalnızca $0$'da buluşur, ama $2 + 2 - 3 = 1$'dir. $\mathbb{C}^3$'te $0$'dan geçen iki düzlemin her zaman ortak bir doğrusu vardır. İspat, $\mathbb{C}^n$'nin köşegenini $n$ denklemin betimlediğini kullandı. $Q$'nun köşegeni daha fazlasını gerektirir.

2\. madde denklemlerin sayısı için bir test verir. $\mathbb{C}^n$'de $x$'ten geçen bir eğrinin $x$ yakınında en az $n - 1$ denklemi vardır. $n - 2$ boyutlu bir küme hiçbir zaman bir fonksiyonun sıfır kümesi değildir.

::: check chk:aset-dimension
1. $A = \{(z, w, v) : zw = 0\}$ ve $B = \{(z, w, v) : z = w\}$ olsun. $A \cap B$'yi ve $0$'daki bütün boyutları bulun. @cor:aset-cut sonucunun 3. maddesiyle karşılaştırın.
2. $\mathbb{C}^4$'te $0$ yakınında iki fonksiyonun sıfır kümesi bir eğri olabilir mi? Üç fonksiyonunki bir düzlem olabilir mi?
:::
