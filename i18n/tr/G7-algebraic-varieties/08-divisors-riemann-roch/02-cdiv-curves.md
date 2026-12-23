---
title: "Pürüzsüz projektif eğriler ve cisimleri"
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/02-cdiv-curves.md
source_hash: "44fbcb54"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Pürüzsüz bir eğri üzerinde mertebeler

::: definition def:cdiv-curve (Pürüzsüz projektif eğri)
İndirgenemez, pürüzsüz ve boyutu $1$ olan bir [[projective-variety|projektif varyeteye]] **pürüzsüz projektif eğri** (smooth projective curve) denir.
:::

::: lean def:cdiv-curve
:::

Bu bölümde *eğri* sözcüğü ve $C$ harfi, aksini söylemedikçe, pürüzsüz bir projektif eğri anlamına gelir. $\mathbb{P}^1$ doğrusu bir eğridir. @cor:bzt-smooth-irreducible gereğince, derecesi $d \ge 1$ olan pürüzsüz bir $F$ formunun $V(F) \subseteq \mathbb{P}^2$ sıfır kümesi bir eğridir ve ona derecesi $d$ olan *pürüzsüz düzlem eğrisi* deriz. İki olguyu tekrar tekrar kullanırız. $C$'nin, $C$ olmayan kapalı bir alt kümesi, boyutun tanımı gereğince sonludur. $C$ indirgenemez olduğundan, $C$'nin boş olmayan iki açık alt kümesi kesişir.

$p \in C$ olsun. $\mathcal{O}_{C,p}$ yerel halkası, $k(C)$'nin $p$'de regüler olan fonksiyonlarından oluşur. Kesirler cismi $k(C)$, Krull boyutu $1$'dir. $p$ pürüzsüz bir nokta olduğundan $\mathcal{O}_{C,p}$ bir [[regular-local-ring|düzenli yerel halkadır]] (@thm:tspc-cotangent). Boyutu $1$ olan düzenli bir yerel halka bir [[discrete-valuation-ring|ayrık değerleme halkasıdır]] (A7, @prop:rlr-dimension-one). Demek ki $\mathfrak{m}_p$ maksimal idealini üreten bir $t \in \mathcal{O}_{C,p}$ fonksiyonu vardır. Sıfırdan farklı her $f \in k(C)$, yalnız bir $n$ tam sayısı ve $\mathcal{O}_{C,p}$'nin yalnız bir $u$ tersinir elemanıyla $f = t^n u$'dur. $f \in \mathcal{O}_{C,p}$ için bu, A7, @lem:dede-powers lemmasıdır ve genel olarak $f$, böyle iki fonksiyonun bir oranıdır.

::: definition def:cdiv-order (Bir noktadaki mertebe)
Bu $n$ sayısına, sıfırdan farklı $f \in k(C)$ fonksiyonu için **bir noktadaki mertebe** (order at a point) denir; burada nokta $p \in C$'dir ve sayı $\operatorname{ord}_p f$ yazılır. $\operatorname{ord}_p 0 = \infty$ koyarız. $\operatorname{ord}_p t = 1$ olan bir $t$ fonksiyonu $p$'de bir [[uniformizer|yerel üreteçtir]]. $n > 0$ ise $p$, $f$'nin mertebesi $n$ olan bir *sıfırıdır*. $n < 0$ ise $p$, $f$'nin mertebesi $-n$ olan bir *kutbudur*.
:::

::: lean def:cdiv-order
:::

Mertebe bir [[discrete-valuation|ayrık değerlemedir]], dolayısıyla
$$ \operatorname{ord}_p(fg) = \operatorname{ord}_p f + \operatorname{ord}_p g , \qquad \operatorname{ord}_p(f + g) \ge \min(\operatorname{ord}_p f, \operatorname{ord}_p g) , $$ {#eq:cdiv-order-rules}
olur ve iki mertebe farklıysa sağda eşitlik vardır. Mertebesi en az $0$ olan fonksiyonlar $p$'de regüler olanlardır ve bunların bir $f(p) \in k$ değeri vardır. Mertebesi en az $1$ olan fonksiyonlar $f(p) = 0$ olanlardır.

Doğru üzerinde $t - a$, $a$'da, $1/t$ ise $\infty$'da bir yerel üreteçtir, dolayısıyla mertebeler Kısım 8.1'inkilerdir. Pürüzsüz bir düzlem eğrisinin bir $p$ noktasında $L$ ve $M$, $L(p) = 0$ ve $M(p) \ne 0$ olan doğrusal formlar olsun. @thm:pcrv-dvr gereğince, $L = 0$, $p$'deki teğet doğru değilse $L/M$ fonksiyonu $p$'de bir yerel üreteçtir.

::: example ex:cdiv-cubic-orders (Yine kübik)
$\operatorname{char} k \ne 2$ ve sonsuzdaki noktası $O$ olmak üzere $C : y^2 = x^3 - x$ olsun. $O$'daki teğet doğru $z = 0$'dır, dolayısıyla $w = x/y$ orada bir yerel üreteçtir. @eq:cdiv-cubic-infinity ve @eq:cdiv-cubic-orders gereğince $\operatorname{ord}_O x = -2$ ve $\operatorname{ord}_O y = -3$'tür. $(0, 0)$ noktasında teğet doğru $x = 0$'dır. Demek ki $y$ bir yerel üreteçtir ve $x = y^2/(x^2 - 1)$'in mertebesi $2$'dir. Aynı biçimde $x - 1$ ve $x + 1$'in sırasıyla $(1, 0)$ ve $(-1, 0)$'daki mertebeleri $2$'dir. $b \ne 0$ olan bir $(a, b)$ noktasında teğet doğru düşey değildir ve $x - a$ bir yerel üreteçtir.
:::

::: lemma lem:cdiv-finite (Sonlu sayıda sıfır ve kutup) {lean="none: Mathlib has no function field of a smooth projective curve with its orders at points, so the finiteness of zeros and poles has no statement there"}
Sıfırdan farklı bir $f \in k(C)$ fonksiyonunun yalnızca sonlu sayıda sıfırı ve kutbu vardır.
:::

::: proof
$f$'nin tanım bölgesi boş olmayan bir açık kümedir, dolayısıyla tümleyeni sonludur. Bu tümleyen kutupların kümesidir. $f$'nin sıfırları $1/f$'nin kutuplarıdır.
:::

## Rasyonel dönüşümler morfizmadır

Düzlemin $(x, y) \mapsto [x : y]$ dönüşümünün $(0, 0)$'da değeri yoktur ve orada hiçbir değer seçimi bir morfizma vermez. Pürüzsüz bir eğri üzerinde bu olamaz (@fig:cdiv-extend). $C$ yukarıdaki kübik ve $p = (0, 0)$ olsun. Afin eğrinin bir $q \ne p$ noktası için $p$ ve $q$'dan geçen doğruyu alın. Bu, $q \mapsto [x : y]$ rasyonel dönüşümüdür. İki koordinat da $p$'de sıfır olur. İkisini de, mertebesi daha küçük olan fonksiyona, yani $y$'ye böleriz. $x/y = y/(x^2 - 1)$ olduğundan dönüşüm $p$ yakınında $[y/(x^2 - 1) : 1]$'dir. $p$'deki değeri $[0 : 1]$'dir ve bu, teğet doğrudur.

::: figure fig:cdiv-extend {fig=g7-cdiv-extend width=0.72}
$y^2 = x^3 - x$'in gerçek noktaları ve $p = (0, 0)$ ile eğrinin ikinci bir $q$ noktasından geçen bazı doğrular. $q$'yu doğrusuna gönderen rasyonel dönüşümün başta $p$'de değeri yoktur. $q$, $p$'ye doğru ilerlerken doğrular $x = 0$ teğet doğrusuna döner ve $p$'deki değer budur.
:::

::: proposition prop:cdiv-extend (Pürüzsüz bir eğriden rasyonel dönüşümler) {lean="none: Mathlib has no rational maps from curves to projective varieties, so their extension at smooth points has no statement there"}
$U$, boyutu $1$ olan ve bütün noktaları pürüzsüz olan indirgenemez bir kuazi projektif varyete, $Y$ ise bir projektif varyete olsun. Her $\varphi : U \dashrightarrow Y$ rasyonel dönüşümü bir morfizmadır: tanım bölgesi $U$'dur.
:::

::: proof
$Y \subseteq \mathbb{P}^n$ ve $p \in U$ olsun. Dönüşüm, hepsi birden $0$ olmayan $f_i \in k(U)$ fonksiyonlarıyla, boş olmayan bir açık küme üzerinde $q \mapsto [f_0(q) : \dots : f_n(q)]$'dur. $k(U)$'daki fonksiyonların $p$'deki mertebeleri $C$ üzerindeki gibi tanımlanır, çünkü yalnızca $p$'deki yerel halka önemlidir. $m$, $\operatorname{ord}_p f_i$ sayılarının en küçüğü ve $t$, $p$'de bir yerel üreteç olsun. $g_i = t^{-m}f_i$ fonksiyonları $p$'de regülerdir ve bunlardan biri, diyelim ki $g_j$, $p$'de $0$ değildir. $V$, $p$'nin, bütün $g_i$'lerin regüler olduğu ve $g_j$'nin sıfırının olmadığı açık bir komşuluğu olsun. O zaman $\psi : q \mapsto [g_0(q) : \dots : g_n(q)]$ bir $V \to \mathbb{P}^n$ morfizmasıdır ve $V$'nin yoğun bir açık alt kümesi üzerinde $\varphi$ ile çakışır. $\psi^{-1}(Y)$ kümesi $V$ içinde kapalıdır ve bu yoğun kümeyi içerir. Demek ki $\psi$, $V$'yi $Y$'ye gönderir ve $p$, $\varphi$'nin tanım bölgesindedir.
:::

Varsayımların her biri gereklidir. Düzlemin boyutu $2$'dir. $\operatorname{char} k \ne 2$ için $y^2 = x^2 + x^3$ düğümlü eğrisi pürüzsüz değildir ve $[x : y]$ dönüşümünün onun çift katlı noktasında iki limiti vardır. $Y$ projektif değilse ve $\mathbb{A}^1$ ise $1/t$'nin $t = 0$'da değeri yoktur. $Y = \mathbb{P}^1$ ile değeri $\infty$'dur. Böylece sabit olmayan her $f \in k(C)$ bir $f : C \to \mathbb{P}^1$ morfizmasıdır ve kutupları $\infty$'un üzerindeki noktalardır.

::: corollary cor:cdiv-fields (Eğriler ve cisimler) {lean="none: Mathlib has no morphisms of smooth projective curves and no function fields of them, so the equivalence with fields has no statement there"}
$C$ ve $C'$ pürüzsüz projektif eğriler olsun.

1. Bir $\varphi : C \to C'$ morfizması sabit ya da örtendir.
2. $\varphi \mapsto \varphi^*$ eşlemesi, örten $C \to C'$ morfizmalarından $k$-cebirlerinin $k(C') \to k(C)$ homomorfizmalarına birebir örten bir eşlemedir.
3. $k$-cebirleri olarak $k(C) \cong k(C')$ ise $C \cong C'$'dir.
:::

::: proof
1. $\varphi(C)$ görüntüsü kapalıdır (@cor:mrat-image). $C'$ değilse sonludur. Aynı zamanda indirgenemezdir, dolayısıyla tek bir noktadır.
2. @thm:mrat-function-fields gereğince homomorfizmalar baskın rasyonel dönüşümlere aittir. @prop:cdiv-extend gereğince bunlar morfizmadır ve madde 1 gereğince baskın bir morfizma örtendir.
3. $\varphi$ ve $\psi$, cisimlerin bir izomorfizmasına ve onun tersine ait olsun. O zaman $\psi \circ \varphi$ ve $\varphi \circ \psi$, cisimlerin birim dönüşümlerine aittir. Madde 2 gereğince bunlar $C$ ve $C'$'nin birim dönüşümleridir.
:::

Demek ki pürüzsüz projektif eğrilerin birasyonel bir dönüşümü bir izomorfizmadır. Yüzeyler için bu yanlıştır ve Bölüm 9 bu fark hakkındadır.

## Noktalar değerleme halkalarıdır

::: proposition prop:cdiv-points (Noktalar ve ayrık değerleme halkaları) {lean="none: Mathlib has no local rings of a smooth projective curve at its points, so the bijection with discrete valuation rings of k(C) has no statement there"}
$p \mapsto \mathcal{O}_{C,p}$ eşlemesi, $C$'nin noktalarından, $k \subseteq V$ olan ve kesirler cismi $k(C)$ olan $V$ ayrık değerleme halkalarına birebir örten bir eşlemedir.
:::

::: proof
*Birebir.* $p \ne q$, $C \subseteq \mathbb{P}^n$'nin noktaları olsun. $L(p) = 0$, $L(q) \ne 0$ olan ve $M$'nin $p$'de ve $q$'da $0$ olmadığı $L$ ve $M$ doğrusal formları vardır. $L/M$ fonksiyonu $\mathfrak{m}_p$'dedir ve $\mathcal{O}_{C,q}$'nun bir tersinir elemanıdır. Demek ki iki halkanın maksimal idealleri farklıdır.

*Örten.* $V$, değerlemesi $v$ olan böyle bir halka ve $x_0, \dots, x_n$, $\mathbb{P}^n$'nin koordinatları olsun. $x_0$'ın $C$ üzerinde özdeş olarak $0$ olmadığını varsayabilir ve $f_i = x_i/x_0 \in k(C)$ koyabiliriz. $j$'yi, $v(f_j)$ mümkün olduğu kadar küçük olacak biçimde seçin. O zaman $f_0 = 1$ olduğundan $f_j \ne 0$'dır ve her $i$ için $f_i/f_j \in V$'dir. Bu fonksiyonlar $C \cap \{ x_j \ne 0 \}$ afin parçasının $A$ koordinat halkasını üretir, dolayısıyla $A \subseteq V$'dir. $\mathfrak{n}$, $V$'nin maksimal ideali olsun. $\mathfrak{n} \cap A$ asal ideali $0$ değildir. Aksi hâlde $A$'nın sıfırdan farklı bütün elemanları $V$'nin tersinir elemanları olurdu ve $V$, $A$'nın $k(C)$ kesirler cismini içerirdi. $A$'nın sıfırdan farklı bir asal ideali, afin parçanın indirgenemez kapalı bir has alt kümesine aittir ve bu küme bir $p$ noktasıdır. $A$'nın bu idealin dışındaki elemanları $V$'nin tersinir elemanlarıdır, dolayısıyla $\mathcal{O}_{C,p} \subseteq V$'dir.

$V$'nin bir $f \notin \mathcal{O}_{C,p}$ elemanı içerdiğini varsayın. O zaman $p$'de bir $t$ yerel üreteci, bir $u$ tersinir elemanı ve $n \ge 1$ ile $f = t^{-n}u$'dur. Demek ki $t^{-1} = t^{n - 1}u^{-1}f \in V$'dir ve $V$, $m \in \mathbb{Z}$ ve $\mathcal{O}_{C,p}$'nin $u'$ tersinir elemanları için bütün $t^{m}u'$'leri içerir. O zaman $V = k(C)$ olur, ama bir ayrık değerleme halkası bir cisim değildir. Demek ki $V = \mathcal{O}_{C,p}$'dir.
:::

$k(t)$ için bu, onun $k$ üzerindeki ayrık değerleme halkalarının $a \in k$ noktalarının halkaları ve bir tane daha, yani $\infty$'un halkası olduğunu söyler.

## Her cismin bir eğrisi vardır

$M$, $k$'nin aşkınlık derecesi $1$ olan, sonlu üreteçli bir genişleme cismi olsun. Fonksiyon cismi bu olan bir eğri arıyoruz. @thm:vdim-hypersurface-model gereğince bir düzlem eğrisi vardır, ama onun tekil noktaları olabilir. Tam kapanış bunları ortadan kaldırır.

::: theorem thm:cdiv-model (Pürüzsüz projektif model) {lean="none: Mathlib has no smooth projective model of a function field of transcendence degree 1, which needs the normalization of curves"}
$M$, $k$'nin $\operatorname{trdeg}_k M = 1$ olan sonlu üreteçli bir genişleme cismi olsun. $k$-cebirleri olarak $k(C) \cong M$ olan pürüzsüz bir projektif $C$ eğrisi vardır ve böyle herhangi iki eğri izomorftur. $C$'nin noktaları, $k \subseteq V$ olan ve kesirler cismi $M$ olan $V$ ayrık değerleme halkalarına karşılık gelir.
:::

::: proof
Biriciklik @cor:cdiv-fields sonucunun 3. maddesi, son cümle ise @prop:cdiv-points önermesidir. $C$'yi kuruyoruz.

*Adım 1. İki halka.* $k$ cismi, cebirsel kapalı olduğundan mükemmeldir. @lem:vdim-separating gereğince, $M$, $k(x)$'in sonlu ve ayrılabilir bir genişlemesi olacak biçimde bir $x \in M$ vardır ve $x$, $k$ üzerinde aşkındır. $B_1$ ve $B_2$, sırasıyla $k[x]$'in ve $k[1/x]$'in $M$ içindeki [[integral-closure|tam kapanışları]] olsun. $k[x]$ ve $k[1/x]$ halkaları esas ideal bölgeleridir. A7, @prop:dede-closure gereğince $B_1$ ve $B_2$, kesirler cismi $M$ olan [[dedekind-domain|Dedekind bölgeleridir]]. $k[x]$ ve $k[1/x]$ üzerinde modül olarak sonlu üreteçlidirler, dolayısıyla sonlu üreteçli $k$-cebirleridirler. $B_1$'de $x$'i, $B_2$'de $1/x$'i tersinir yaparız. İki kez de $k[x, 1/x]$'in $M$ içindeki tam kapanışını elde ederiz (A7, @prop:intx-normal-local), dolayısıyla
$$ B_1[1/x] = B_2[x] . $$ {#eq:cdiv-two-rings}

*Adım 2. Koordinatlar.* $b_1, \dots, b_r$, $x$ ile birlikte $B_1$'i $k$-cebiri olarak üreten elemanlar olsun ve $c_1, \dots, c_s$, $1/x$ ile birlikte $B_2$'yi üretsin. @eq:cdiv-two-rings gereğince, öyle bir $N \ge 1$ vardır ki bütün $i$ ve $j$ için $x^{-N}b_i \in B_2$ ve $x^Nc_j \in B_1$ olur. Her $b_i$ ve her $c_j$ şu biçimde bir denklemi sağlar:
$$ b_i^e + a_1(x) \, b_i^{e - 1} + \dots + a_e(x) = 0 , \qquad c_j^e + a_1'(1/x) \, c_j^{e - 1} + \dots + a_e'(1/x) = 0 $$ {#eq:cdiv-integral-equations}
burada $a_l$ ve $a_l'$, $e$ gibi, $i$ ve $j$'ye bağlı olan polinomlardır. $N$'yi, bu polinomların bütün dereceleri en çok $N$ oluncaya kadar büyütürüz. $M$'nin $f_0, \dots, f_m$ elemanlarının şu listesini ele alın:
$$ 1, \ x, \ x^2, \ \dots, \ x^N, \ b_1, \ \dots, \ b_r, \ x^Nc_1, \ \dots, \ x^Nc_s $$ {#eq:cdiv-model-list}
$J \subseteq k[X_0, \dots, X_m]$, $G(f_0, \dots, f_m) = 0$ olan $G$ formlarının ürettiği ideal olsun. Bu, $M[T]$ polinom halkasına giden $X_i \mapsto f_iT$ homomorfizmasının çekirdeğidir. Demek ki $J$ homojen bir asal idealdir ve $C = V(J) \subseteq \mathbb{P}^m$, $I(C) = J$ olan indirgenemez bir projektif varyetedir (@thm:pvar-nullstellensatz). $X_0$'ın hiçbir kuvveti $J$'de olmadığından $C$ boş değildir.

*Adım 3. İki afin parça.* $f_i \ne 0$ ise $C$'nin $X_i \ne 0$ parçasının koordinat halkası $k[f_0/f_i, \dots, f_m/f_i] \subseteq M$ halkasıdır. $f_0 = 1$ için bütün $f_j$'ler $B_1$'dedir ve aralarında $x$ ile $b_i$'ler vardır. Demek ki halka $B_1$'dir. $f_N = x^N$ için oranlar $x^{-N}, \dots, x^{-1}, 1$, $x^{-N}b_i$'ler ve $c_j$'lerdir. Bunlar $B_2$'dedir ve onu üretir. Demek ki halka $B_2$'dir. O hâlde $k(C) = M$ ve $\dim C = 1$'dir (@thm:vdim-trdeg). $C$'nin iki parçanın noktalarındaki yerel halkaları, $B_1$ ve $B_2$'nin maksimal ideallerdeki yerelleştirmeleridir. Bunlar ayrık değerleme halkalarıdır (A7, @prop:dede-local), dolayısıyla düzenlidir ve bu noktalar pürüzsüzdür.

*Adım 4. Başka nokta yoktur.* $q \in C$ için $X_0(q) = 0$ ve $X_N(q) = 0$ olduğunu varsayın. $0 < i < N$ için $X_i^N - X_0^{N - i}X_N^i$ formları $J$'dedir, dolayısıyla bu $i$'ler için de $X_i(q) = 0$'dır. $X$, $b_i$'nin koordinatı olsun. @eq:cdiv-integral-equations denklemlerinin birincisinde $\deg a_l \le N \le Nl$'dir. Demek ki $a_l(x)$'teki her $x$ kuvveti, $1, x, \dots, x^N$ elemanlarından $l$ tanesinin bir çarpımıdır ve derecesi $l$ olan bir $A_l$ formuyla $a_l(x) = A_l(1, x, \dots, x^N)$'dir. $X, X_0, \dots, X_N$ değişkenli $X^e + A_1X^{e - 1} + \dots + A_e$ formu $J$'dedir. $q$'da bütün $A_l$'ler $0$'dır, dolayısıyla $X(q) = 0$'dır. Şimdi $X$, $x^Nc_j$'nin koordinatı olsun. İkinci denklemi $x^{Ne}$ ile çarparız. O zaman katsayılar $x^{Nl}a_l'(1/x)$'tir. $\deg a_l' \le Nl$ olduğundan bu, $x$'in derecesi en çok $Nl$ olan bir polinomudur. Demek ki yine $1, x, \dots, x^N$'nin derecesi $l$ olan bir formudur ve önceki gibi $X(q) = 0$'dır. $q$'nun bütün koordinatları $0$'dır ve bu olanaksızdır.

Demek ki $C$ iki parçanın birleşimidir ve pürüzsüz bir projektif eğridir.
:::

::: example ex:cdiv-hyperelliptic-model (Bir polinomun iki karekökü)
$\operatorname{char} k \ne 2$ olsun, $h \in k[x]$'in derecesi, $m \ge 0$ olmak üzere, $2m + 1$ ya da $2m + 2$ ve bütün kökleri basit olsun ve $y^2 = h(x)$ olmak üzere $M = k(x, y)$ olsun. $y^2 = h(x)$ afin eğrisi pürüzsüzdür: tekil bir noktada $2y = 0$ ve $h'(x) = 0$ olurdu, dolayısıyla $x$ çift katlı bir kök olurdu. Demek ki $k[x, y]/(y^2 - h)$ tam kapalıdır (A7, @prop:dede-local) ve $B_1$'dir. $u = 1/x$ ve $c = y/x^{m + 1}$ olsun. O zaman
$$ c^2 = u^{2m + 2} \, h(1/u) = \tilde h(u) , $$ {#eq:cdiv-chart-infinity}
olur ve $\tilde h$, bütün kökleri basit olan, derecesi $2m + 2$ ya da $2m + 1$ olan bir polinomdur. Demek ki $B_2 = k[u, c]$'dir. $N = m + 1$ ve $b_1 = x^Nc_1 = y$ alabiliriz. Pürüzsüz projektif model, şu dönüşümün görüntüsünün kapanışıdır:
$$ (x, y) \mapsto [1 : x : x^2 : \dots : x^{m + 1} : y] \in \mathbb{P}^{m + 2} . $$ {#eq:cdiv-hyperelliptic-model}
Modelin $x = \infty$'un üzerinde bir ya da iki noktası vardır; bunlar $u = 0$ ve $c^2 = \tilde h(0)$ olan noktalardır. $\deg h = 2m + 1$ ise $\tilde h(0) = 0$'dır. $O$ dediğimiz tek bir nokta vardır ve $c$ orada bir yerel üreteçtir. $u$ fonksiyonunun mertebesi $2$'dir. Demek ki
$$ \operatorname{ord}_O x = -2 , \qquad \operatorname{ord}_O y = \operatorname{ord}_O (c \, u^{-m - 1}) = -(2m + 1) . $$ {#eq:cdiv-hyperelliptic-orders}
:::

Burada $N = m + 1$ yeterlidir: $y^2 - h(x) = 0$ denkleminin $a_2 = -h$ katsayısının derecesi en çok $2N$'dir ve adım 4 yalnızca $\deg a_l \le Nl$'yi gerektirir. $m \ge 2$ için $y^2 = h(x)$'in $\mathbb{P}^2$'deki projektif kapanışı pürüzsüz model *değildir*. $\deg h = 2m + 1 \ge 5$ ise denklemi $y^2z^{2m - 1} = \dots$'dır ve $y = 1$ parçasında her terimin $x$ ve $z$'ye göre derecesi en az $2$'dir. Demek ki $[0 : 1 : 0]$ tekil bir noktadır. Aynısı $\deg h = 2m + 2 \ge 4$ için de geçerlidir. Kısım 8.8, $m = 2$ için pürüzsüz modelin hiçbir pürüzsüz düzlem eğrisine izomorf olmadığını gösterir.

::: check chk:cdiv-curves
1. $\operatorname{char} k \ne 2$ iken $y^2 = x^3 - x$ üzerinde $p = (0, 0)$, $p = (1, 0)$ ve $p = O$ için $\operatorname{ord}_p(y - x)$'i bulun.
2. Bu eğri üzerindeki $x/y$ fonksiyonunu $p = (1, 0)$ yakınında $\mathbb{P}^1$'e giden bir morfizma olarak yazın ve oradaki değerini bulun.
3. Örnekte $h = x^6 + 1$ ve $\operatorname{char} k \ne 2, 3$ olsun. Pürüzsüz modelin hangi noktaları $x = \infty$'un üzerindedir?
:::
