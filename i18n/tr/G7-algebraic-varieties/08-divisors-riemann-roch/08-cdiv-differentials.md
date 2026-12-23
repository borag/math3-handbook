---
title: "Diferansiyeller"
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/08-cdiv-differentials.md
source_hash: "b7092e9f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Fonksiyon cisminin diferansiyelleri

Verilen bir eğri üzerinde kanonik sınıfı bulmak istiyoruz. $\mathbb{P}^1$ üzerinde @ex:cdiv-line-form içindeki form, $\infty$'daki bir açılımın bir katsayısını okur. Bu, bir diferansiyelin rezidüsüdür.

$k(C)$'nin bir *türetmesi*, $\delta(fg) = f\delta(g) + g\delta(f)$ olan $k$-doğrusal bir $\delta : k(C) \to k(C)$ dönüşümüdür. Doğru üzerinde bir örnek $d/dt$'dir. Türetmeler $k(C)$ üzerinde bir vektör uzayı oluşturur.

::: lemma lem:cdiv-derivations (Fonksiyon cisminin türetmeleri) {lean="none: Mathlib has derivations, but not that the derivations of a function field of transcendence degree 1 form a space of dimension 1, which needs a separating transcendental element"}
$k(C)$'nin türetmelerinin uzayının $k(C)$ üzerindeki boyutu $1$'dir.
:::

::: proof
@lem:vdim-separating gereğince, $k(C)$, $k(x)$ üzerinde sonlu ve ayrılabilir olacak biçimde bir $x$ vardır. O zaman bir $y$ için $k(C) = k(x)(y)$'dir (A5, @thm:sepn-primitive-element). $G(x, Y)$, $y$'nin $k(x)$ üzerindeki minimal polinomu olsun. O zaman $G_Y(x, y) \ne 0$'dır. Bir $\delta$ türetmesi için $0 = \delta(G(x, y)) = G_x(x, y)\delta(x) + G_Y(x, y)\delta(y)$'dir. Demek ki $\delta(x)$, $\delta(y)$'yi ve onunla birlikte $\delta$'yı belirler. Boyut en çok $1$'dir.

Tersine, $a \in k(x)[Y]$ için $\delta(a(x, y)) = a_x(x, y) - a_Y(x, y) \, G_x(x, y)/G_Y(x, y)$ koyun. $a(x, y) = 0$ ise $a = bG$'dir. Bu durumda $a_x(x, y) = b(x, y)G_x(x, y)$ ve $a_Y(x, y) = b(x, y)G_Y(x, y)$'dir ve sağ taraf $0$'dır. Demek ki $\delta$ iyi tanımlıdır. $\delta(x) = 1$ olan bir türetmedir.
:::

::: definition def:cdiv-differential (Rasyonel diferansiyel)
$C$ üzerinde bir **rasyonel diferansiyel** (rational differential), $k(C)$'nin türetmelerinin uzayından $k(C)$'ye giden $k(C)$-doğrusal bir dönüşümdür. $f \in k(C)$ için $df$ diferansiyeli $\delta \mapsto \delta(f)$ dönüşümüdür.
:::

::: lean def:cdiv-differential
:::

Lemma gereğince rasyonel diferansiyeller $k(C)$ üzerinde, boyutu $1$ olan bir vektör uzayı oluşturur. $d(fg) = f \, dg + g \, df$'dir ve $c \in k$ için $dc = 0$'dır. $dx \ne 0$ ise her rasyonel diferansiyel, yalnız bir $f \in k(C)$ ile $f \, dx$'tir. Karakteristik $0$'da, sabit olmayan her $x$ için $dx \ne 0$'dır, çünkü $k(C)$, $k(x)$ üzerinde ayrılabilirdir. Karakteristik $p > 0$'da $d(x^p) = px^{p - 1}dx = 0$'dır.

::: lemma lem:cdiv-uniformizer-differential (Bir noktadaki diferansiyeller) {lean="none: Mathlib has no Taylor series in a uniformizer at a point of a curve, so the differential of f in terms of dt has no statement there"}
$t$, $p \in C$'de bir yerel üreteç olsun.

1. $dt \ne 0$'dır.
2. $f$, $p$'de regüler olsun ve Taylor serisi $\sum_n c_nt^n$ olsun. O zaman $df = h \, dt$'dir; burada $h$, $p$'de regülerdir ve Taylor serisi $\sum_n nc_nt^{n - 1}$'dir.
:::

::: proof
$\delta$ sıfırdan farklı bir türetme olsun. $\mathcal{O}_{C,p}$ halkası bir $k[y_1, \dots, y_m]$ halkasının bir yerelleştirmesidir. Sonlu sayıdaki $\delta(y_i)$ fonksiyonlarının $p$'deki mertebeleri, bir $N \ge 0$ için en az $-N$'dir. Çarpım ve bölüm kuralları gereğince bütün $f \in \mathcal{O}_{C,p}$'ler için $\operatorname{ord}_p\delta(f) \ge -N$'dir. @prop:tspc-power-series gereğince her $M \ge 1$ için, $h_M \in \mathcal{O}_{C,p}$ olmak üzere, $f = \sum_{n < M}c_nt^n + t^Mh_M$'dir. Demek ki
$$ \delta(f) = \Bigl( \sum_{n < M}nc_nt^{n - 1} + Mt^{M - 1}h_M \Bigr) \delta(t) + t^M\delta(h_M) . $$ {#eq:cdiv-derivation-series}
$\delta(t) = 0$ ise bütün $M$'ler için $\operatorname{ord}_p\delta(f) \ge M - N$'dir. Demek ki bütün $f \in \mathcal{O}_{C,p}$'ler için $\delta(f) = 0$ ve $\delta = 0$ olur, bu ise yanlıştır. Bu, 1. maddeyi ispatlar. Şimdi $\delta$'nın yerine $\delta/\delta(t)$ koyun; böylece $\delta(t) = 1$ ve $df = \delta(f)dt$ olur. @eq:cdiv-derivation-series gereğince $\delta(f) - \sum_{n < M}nc_nt^{n - 1}$'in mertebesi her $M$ için en az $M - 1 - N$'dir. Büyük $M$ için bu, $\delta(f)$'nin regüler olduğunu ve serisinin iddia edilen seri olduğunu gösterir.
:::

$\omega \ne 0$ bir rasyonel diferansiyel ve $p$'de bir $t$ yerel üreteciyle $\omega = h \, dt$ olsun. $\operatorname{ord}_p\omega = \operatorname{ord}_ph$ koyarız. $s$ başka bir yerel üreteç ise $c_1 \ne 0$ ile $s = c_1t + \dots$'dır. 2. madde gereğince $h'(p) = c_1 \ne 0$ olmak üzere $ds = h'dt$'dir. Demek ki mertebe $t$'ye bağlı değildir. $\operatorname{ord}_p\omega \ge 0$ ise $\omega$'nın $p$'de *regüler* olduğunu söyleriz.

Bu mertebelerden yalnızca sonlu sayıda olanı $0$ değildir. Bunu görmek için $\omega = f \, dx$ olsun ve $\delta$, $\delta(x) = 1$ olan türetme olsun. $k[y_1, \dots, y_m]$, $C$'nin, üzerinde $x$'in regüler olduğu afin açık bir $U$ alt kümesinin halkası olsun. $U$'nun sonlu bir alt kümesinin dışında bütün $\delta(y_i)$'ler regülerdir. Böyle bir $p$ noktası için $\delta$, $\mathcal{O}_{C,p}$'yi kendisine gönderir. $s$, $p$'de bir yerel üreteç ve $dx = a \, ds$ olsun. O zaman lemma gereğince $a$, $p$'de regülerdir. $1/a = \delta(s)$ fonksiyonu da $p$'de regülerdir, dolayısıyla $\operatorname{ord}_p dx = 0$'dır. Demek ki şu bölen vardır:
$$ \operatorname{div}\omega = \sum_{p \in C}(\operatorname{ord}_p\omega) \, p , \qquad \operatorname{div}(f\omega) = \operatorname{div} f + \operatorname{div}\omega . $$ {#eq:cdiv-differential-divisor}
Sıfırdan farklı diferansiyellerin bölenleri tek bir sınıf oluşturur.

::: example ex:cdiv-cubic-differential (Sıfırı ve kutbu olmayan bir diferansiyel)
$\operatorname{char} k \ne 2$ ile $y^2 = x^3 - x$ üzerinde $2y \, dy = (3x^2 - 1)dx$'tir. $\omega = dx/y$ olsun. $b \ne 0$ olan bir $(a, b)$ noktasında $x - a$ fonksiyonu bir yerel üreteçtir ve $y$, $0$ değildir. Demek ki $\omega$'nın mertebesi $0$'dır. $y = 0$ olan bir noktada $y$ fonksiyonu bir yerel üreteçtir. $x^3 - x$'in $x$ kökü basit olduğundan orada $\omega = 2 \, dy/(3x^2 - 1)$'in mertebesi $0$'dır. $O$'da $x = w^{-2}(1 + wv)$'dir ve $wv$'nin mertebesi $4$'tür. Demek ki $dx = (-2w^{-3} + \dots)dw$'nin mertebesi, $y$'ninki gibi, $-3$'tür. $\omega$'nın mertebesi yine $0$'dır. Demek ki $\operatorname{div}(dx/y) = 0$'dır.
:::

## Rezidüler

$p$'de $\omega = h \, dt$ olsun. $h$'nin $p$'de mertebesi $N$ olan bir kutbu varsa $t^Nh$'nin bir Taylor serisi vardır. Demek ki $h$'nin, katsayıları $k$'de olan bir $\sum_{n \ge -N}a_nt^n$ Laurent serisi vardır. $\operatorname{char} k = 0$ ise bütün $n \ne -1$'ler için $t^ndt$ terimi $d(t^{n + 1})$'in bir katıdır. Geriye $a_{-1}$ katsayısı kalır.

::: definition def:cdiv-residue (Rezidü)
$\operatorname{char} k = 0$ olsun. Bir $\omega = h \, dt$ için, $p$'deki **rasyonel diferansiyelin rezidüsü** (residue of a rational differential) $\operatorname{Res}_p\omega = a_{-1}$'dir, yani $h$'nin $p$'deki bir $t$ yerel üretecine göre Laurent serisindeki $t^{-1}$'in katsayısıdır.
:::

::: lean def:cdiv-residue
:::

::: lemma lem:cdiv-residue (Rezidü $t$'ye bağlı değildir) {lean="none: Mathlib has Laurent series, but not the invariance of the residue under a change of the variable s = c_1 t + c_2 t^2 + ..."}
$\operatorname{char} k = 0$ olsun. $c_1 \ne 0$ ile $s = c_1t + c_2t^2 + \dots \in k[[t]]$ olsun ve $s'$ onun türevi olsun. $h = \sum a_nt^n$ ve $\sum b_ns^n$ Laurent serileri $h = s' \sum b_ns^n$ eşitliğini sağlarsa $a_{-1} = b_{-1}$'dir.
:::

::: proof
$t$'ye göre bir Laurent serisinin türevinde $t^{-1}$ terimi yoktur. $n \ne -1$ için $s^ns' = (s^{n + 1}/(n + 1))'$'dir, dolayısıyla bu seride $t^{-1}$ terimi yoktur. $n = -1$ için, $v$, $v(0) = c_1$ olan bir kuvvet serisi olmak üzere, $s = tv$ yazın. O zaman $s'/s = 1/t + v'/v$'dir ve $v'/v$ bir kuvvet serisidir. Demek ki katsayı $1$'dir. $n \ge 0$ olan terimler birlikte bir kuvvet serisidir. Demek ki $a_{-1} = b_{-1}$'dir.
:::

$s$, $\mathcal{O}_{C,p}$'de başka bir yerel üreteç olsun. @lem:cdiv-uniformizer-differential gereğince $ds = s'dt$'dir, dolayısıyla lemma $\operatorname{Res}_p\omega$'nın iyi tanımlı olduğunu gösterir. $\omega$, $p$'de regüler ise rezidü $0$'dır. Lemma, $C$ üzerinde bir fonksiyon olmayan bir $s$ serisine de izin verir. Buna bir sonraki ispatta ihtiyacımız var.

::: proposition prop:cdiv-residues (Rezidü teoremi) {lean="none: Mathlib has no residues of rational differentials at the points of a curve, so the residue theorem has no statement there"}
$\operatorname{char} k = 0$ olsun. Pürüzsüz bir projektif $C$ eğrisi üzerindeki her $\omega$ rasyonel diferansiyeli için $\sum_{p \in C}\operatorname{Res}_p\omega = 0$'dır.
:::

::: proof
*Doğru.* Bir $f \in k(t)$ fonksiyonu, $j \ge 0$ olan $t^j$ ve $j \ge 1$ olan $(t - a)^{-j}$ fonksiyonlarının bir doğrusal bileşimidir. İkinci ailede $j = 1$ dışında, bir $F$ fonksiyonu için $f \, dt = dF$'dir ve bütün rezidüler $0$'dır. $dt/(t - a)$ diferansiyelinin $a$'daki rezidüsü $1$'dir. $\infty$'da $u = 1/t$ olsun. O zaman $dt = -u^{-2}du$'dur ve $dt/(t - a) = -u^{-1}(1 - au)^{-1}du$'nun rezidüsü $-1$'dir. Başka yerlerde regülerdir.

*Doğruya indirgeme.* $x \in k(C)$ sabit olmasın ve onu bir $x : C \to \mathbb{P}^1$ morfizması olarak ele alın. $\omega = f \, dx$ olsun ve $\operatorname{Tr}$, $k(C)$'nin $k(x)$ üzerindeki [[field-trace|izi]] olsun. Her $q \in \mathbb{P}^1$ için şunu gösteriyoruz:
$$ \sum_{p \in x^{-1}(q)}\operatorname{Res}_p(f \, dx) = \operatorname{Res}_q(\operatorname{Tr}(f) \, dx) . $$ {#eq:cdiv-trace-residue}
O zaman bütün $q$'lar üzerinden toplam, birinci parça gereğince $0$'dır. $s \in k(x)$, $q$'da bir yerel üreteç olsun. $dx$ diferansiyeli, $ds$ ile $k(x)$'teki bir fonksiyonun çarpımıdır ve $\operatorname{Tr}$, $k(x)$ üzerinde doğrusaldır. Demek ki @eq:cdiv-trace-residue eşitliğinde $f \, dx$'in yerine $h \, ds$ koyabiliriz.

*İzin yerel biçimi.* $p \in x^{-1}(q)$ ve $e = e_p$ olsun. $p$'deki bir $t$ yerel üreteci $s = t^ev$ verir; burada $v$, $t$'nin, $v(0) \ne 0$ olan bir kuvvet serisidir. Karakteristik $0$'da böyle bir serinin bir $e$. kökü vardır: $k$ cebirsel kapalıdır ve kökün katsayılarını, her seferinde $e$'ye bölerek, birbiri ardına buluruz. Demek ki $t$'nin, mertebesi $1$ olan ve $\tau^e = s$ sağlayan bir $\tau = \tau_p$ kuvvet serisi vardır. $h = \sum_jb_j\tau^j$, $h$'nin $p$'de $\tau$'ya göre Laurent serisi olsun. $s$'nin Laurent serileri olarak şunu iddia ediyoruz:
$$ \operatorname{Tr}(h) = \sum_{p \in x^{-1}(q)} \ \sum_i e_p \, b_{ie_p}^{(p)}s^i $$ {#eq:cdiv-trace-series}
İki taraf da $s$'nin kuvvetleriyle çarpmayla uyumludur, dolayısıyla $h$'nin $q$'nun üzerindeki bütün noktalarda regüler olduğunu varsayabiliriz. @thm:cdiv-degree teoreminin ispatındaki $B_q$ halkasını kullanırız. $\mathcal{O}_{\mathbb{P}^1,q}$ üzerinde serbesttir ve $h \in B_q$'dur. Demek ki $s^M$ modülünde $\operatorname{Tr}(h)$, $k[s]/(s^M)$ üzerindeki $B_q/s^MB_q$ serbest modülünde $h$ ile çarpmanın izidir. Çin kalan teoremi gereğince bu modül, $\mathcal{O}_{C,p}/(t^{Me_p}) = k[\tau]/(\tau^{Me_p})$ halkalarının çarpımıdır. $1, \tau, \dots, \tau^{e_p - 1}$ kuvvetleri $k[s]/(s^M)$ üzerinde bir tabandır. $e_p$, $j$'yi bölmüyorsa $\tau^j$ ile çarpma bu taban elemanlarını başka taban elemanlarının katlarına taşır ve izi $0$'dır. $j = ie_p$ ise bu, $s^i$ ile çarpmadır ve izi $e_ps^i$'dir. Bu, @eq:cdiv-trace-series eşitliğini her $M$ için $s^M$ modülünde ispatlar.

*Bitiş.* @eq:cdiv-trace-residue eşitliğinin sağ tarafı, @eq:cdiv-trace-series içindeki $s^{-1}$'in katsayısı, yani $e_pb_{-e_p}^{(p)}$ sayılarının toplamıdır. Solda $ds = e\tau^{e - 1}\tau'dt$'dir. Demek ki $h \, ds$, $\tau$'nun $\sum_jeb_j\tau^{j + e - 1}$ serisine aittir ve @lem:cdiv-residue gereğince rezidüsü $j = -e$ olan katsayıdır. Bu, $eb_{-e}$'dir.
:::

::: proposition prop:cdiv-canonical (Diferansiyeller kanonik sınıfı verir) {lean="none: Mathlib has no residues of rational differentials at the points of a curve and no duality of repartitions, so this statement is not there"}
$\operatorname{char} k = 0$ olsun ve $\omega \ne 0$, $C$ üzerinde bir rasyonel diferansiyel olsun. Şu dönüşüm
$$ r \mapsto \sum_{p \in C}\operatorname{Res}_p(r_p \, \omega) $$ {#eq:cdiv-residue-pairing}
$\Omega$'nın sıfırdan farklı bir elemanıdır ve @lem:cdiv-form-divisor anlamındaki böleni $\operatorname{div}\omega$'dır. Demek ki $\operatorname{div}\omega$ bir kanonik bölendir ve her kanonik bölen bu biçimdedir.
:::

::: proof
Sonlu sayıda $p$ dışında hem $r_p$ hem $\omega$, $p$'de regülerdir, dolayısıyla toplam sonludur. $r$'ye göre $k$-doğrusaldır. $r = f \in k(C)$ için, $f\omega$'ya uygulanan rezidü teoremi gereğince $0$'dır. $r \in \mathcal{R}(\operatorname{div}\omega)$ ise her $r_p\omega$, $p$'de regülerdir ve toplam $0$'dır. Demek ki dönüşüm $\Omega(\operatorname{div}\omega)$'dadır.

$D$, $\le \operatorname{div}\omega$ olmayan bir bölen olsun. O zaman, $m = \operatorname{ord}_p\omega$ olmak üzere, bir $p$ noktasında $n_p(D) \ge m + 1$'dir. $t$, $p$'de bir yerel üreteç ve $c \ne 0$ ile $\omega = (ct^m + \dots)dt$ olsun. $r_p = t^{-m - 1}$ olan ve başka yerlerdeki bileşenleri $0$ olan $r$ repartisyonu $\mathcal{R}(D)$'dedir ve dönüşümün $r$'deki değeri $c \ne 0$'dır. Demek ki dönüşüm $\Omega(D)$'de değildir. O hâlde $\operatorname{div}\omega$ bu dönüşüm için en büyük bölendir ve bir kanonik bölendir. Kanonik bölenler tek bir sınıf oluşturur ve $\operatorname{div}(f\omega)$ bölenleri bu sınıftır.
:::

Demek ki karakteristik $0$'da $L(\operatorname{div}\omega)$ uzayı, $f \mapsto f\omega$ ile, kutbu olmayan diferansiyellerin uzayına karşılık gelir. Boyutu cinstir. Kübik üzerinde bu uzay $k \cdot dx/y$'dir. $r_O \, dx/y$ ve $r_p \, dx/y$'nin rezidüleri @ex:cdiv-cubic-condition içindeki $a + b = 0$ koşulunu verir.

$\operatorname{char} k = p > 0$ ise ne bozulur? @lem:cdiv-residue içinde $n + 1$'e böldük; bu, $k$'de $0$ olabilir. Ayrıca $p$, $e$'yi bölüyorsa bir $s = t^ev$ serisinin $e$. kökü bulunmayabilir. İki önerme de doğru kalır. @exr:cdiv-tate alıştırmasında $a_{-1}$'in $t$'ye bağlı olmadığını ve rezidülerin toplamının $0$ olduğunu, başka bir yöntemle her karakteristikte ispatlarsınız. O zaman @prop:cdiv-canonical önermesinin ispatı değişmeden işler.

## Düzlem eğrileri

Bir sonraki teorem her karakteristikte geçerlidir ve ispatı diferansiyelleri kullanmaz.

::: theorem thm:cdiv-plane-genus (Pürüzsüz bir düzlem eğrisinin cinsi) {lean="none: Mathlib has no Riemann-Roch theorem and no differentials on plane curves with their divisors, so the genus formula has no statement there"}
$F$, üç değişkenli, derecesi $d \ge 1$ olan pürüzsüz bir form, $C = V(F) \subseteq \mathbb{P}^2$ ve $H$, $C$'nin bir doğru kesiti olsun. $C$'nin cinsi
$$ g = \frac{(d - 1)(d - 2)}{2} , $$ {#eq:cdiv-plane-genus}
sayısıdır ve $(d - 3)H$ bir kanonik bölendir.
:::

::: proof
@cor:bzt-smooth-irreducible gereğince $C$ indirgenemezdir ve $I(C) = (F)$'dir (@prop:tspc-smooth-form). $L$, $C$ üzerinde özdeş olarak $0$ olmayan bir doğrusal form olsun. $H = \operatorname{div} L$ alabiliriz. O zaman $\deg H = d$'dir.

*Adım 1. $m \ge 0$ için $L(mH)$ uzayları.* Bir $G \in S_m$ formu $G/L^m \in L(mH)$ fonksiyonunu verir. Bu fonksiyon ancak ve ancak $F$, $G$'yi bölüyorsa $0$'dır. Sıfırdan farklı her $f \in L(mH)$'nin bu biçimde olduğunu gösteriyoruz. $B$, $C$ üzerinde özdeş olarak $0$ olmamak üzere, aynı $b$ dereceli $A$ ve $B$ formlarıyla $f = A/B$ yazın (@prop:mrat-function-field). $b = 0$ ise ikisini de $L$ ile çarparız, dolayısıyla $b \ge 1$'dir. Varsayım gereğince $\operatorname{div}(AL^m) - \operatorname{div} B = \operatorname{div} f + mH \ge 0$'dır. Bu, her $p \in C$'de $i_p(F, AL^m) \ge i_p(F, B)$ demektir. $F$ formu indirgenemezdir ve $B$'yi bölmez, dolayısıyla $F$ ve $B$'nin ortak çarpanı yoktur. $C$'nin bütün noktaları $F$ üzerinde pürüzsüzdür. @cor:bzt-noether-smooth gereğince $P$ ve $Q$ formlarıyla
$$ AL^m = PF + QB $$ {#eq:cdiv-noether}
olur ve $\deg Q = m$'dir. $C$ üzerinde bu $f = A/B = Q/L^m$ verir.

*Adım 2. Cins.* Adım 1 gereğince, $j < 0$ için $S_j = 0$ olmak üzere, $l(mH) = \dim S_m - \dim S_{m - d}$'dir. $m \ge d - 2$ için $\dim S_{m - d} = (m - d + 1)(m - d + 2)/2$ formülü geçerlidir; iki tarafın da $0$ olduğu $m = d - 1$ ve $m = d - 2$ için de geçerlidir. Demek ki
$$ l(mH) = \frac{(m + 1)(m + 2) - (m - d + 1)(m - d + 2)}{2} = dm + 1 - \frac{(d - 1)(d - 2)}{2} . $$ {#eq:cdiv-plane-count}
$\deg mH = dm$ olduğundan Riemann teoreminin 2. maddesi büyük $m$ için cinsi verir.

*Adım 3. Kanonik sınıf.* $(d - 3)H$'nin derecesi $d(d - 3) = (d - 1)(d - 2) - 2 = 2g - 2$'dir. $d \ge 3$ ise adım 1 gereğince $l((d - 3)H) = \dim S_{d - 3} = (d - 2)(d - 1)/2 = g$'dir. $d \le 2$ ise $g = 0$'dır. İki durumda da $l((d - 3)H) \ge g$'dir ve @lem:cdiv-canonical-test uygulanır.
:::

$g$ sayısı, @fig:cdiv-genus-table içindeki tek terimlilerin sayısıdır. Aşağıdaki @prop:cdiv-plane-differentials gereğince, bu tek terimlilerin bir tek diferansiyelle çarpımları, kutbu olmayan diferansiyellerin bir tabanıdır.

::: figure fig:cdiv-genus-table {fig=g7-cdiv-genus-table width=0.95}
Derecesi $d$ olan pürüzsüz bir düzlem eğrisinin cinsi, $i + j \le d - 3$ olan $x^iy^j$ tek terimlilerinin sayısıdır. $d = 1, \dots, 7$ için bu $0, 0, 1, 3, 6, 10, 15$'tir. $2, 4, 5, 7, 8, 9$ sayıları ortaya çıkmaz.
:::

$\operatorname{char} k \ne 2, 5$ iken $y^2 = x^5 - 1$ eğrisinin cinsi $2$'dir. Demek ki pürüzsüz bir düzlem eğrisine izomorf değildir.

::: proposition prop:cdiv-plane-differentials (Bir düzlem eğrisi üzerindeki diferansiyeller) {lean="none: Mathlib has no differentials on plane curves with their divisors, so the differential dx/f_y has no statement there"}
$C = V(F)$, @thm:cdiv-plane-genus içindeki gibi olsun ve $z$'nin $F$'yi bölmediğini varsayın. $f(x, y) = F(x, y, 1)$ ve $H_\infty = \operatorname{div} z$ olsun. O zaman $C$ üzerinde $f_x \, dx = -f_y \, dy$'dir ve
$$ \omega = \frac{dx}{f_y} = -\frac{dy}{f_x} $$ {#eq:cdiv-plane-differential}
diferansiyelinin böleni $(d - 3)H_\infty$'dur. Kutbu olmayan diferansiyeller, $h$, $x$ ve $y$'nin derecesi en çok $d - 3$ olan bir polinomu olmak üzere, $h\omega$'lardır.
:::

::: proof
Birinci eşitlik $df = 0$'dır. $f_x$ ve $f_y$ fonksiyonlarının ikisi birden $C$ üzerinde özdeş olarak $0$ değildir, dolayısıyla @eq:cdiv-plane-differential içindeki iki ifadeden en az biri anlamlıdır ve ikisi de anlamlıysa çakışırlar. $p = (a, b)$ afin eğrinin bir noktası olsun. $f_y(p) \ne 0$ ise $p$'deki teğet doğru $x = a$ değildir ve $x - a$ bir yerel üreteçtir (@thm:pcrv-dvr). Demek ki $\operatorname{ord}_p\omega = 0$'dır. $f_y(p) = 0$ ise $f_x(p) \ne 0$'dır ve $y - b$ bir yerel üreteçtir. Yine $\operatorname{ord}_p\omega = 0$'dır.

$p \in C$, $z = 0$ ve $x \ne 0$ olan bir nokta olsun. Orada $u = z/x$ ve $v = y/x$ koyun; böylece afin koordinatlarda $x = 1/u$ ve $y = v/u$'dur. Orada eğrinin denklemi $\tilde f(u, v) = F(1, v, u) = u^df(1/u, v/u)$'dur. Demek ki $\tilde f_v = u^{d - 1}f_y$'dir ve
$$ \omega = \frac{dx}{f_y} = \frac{-u^{-2} \, du}{u^{1 - d}\tilde f_v} = -u^{d - 3} \, \frac{du}{\tilde f_v} . $$ {#eq:cdiv-differential-infinity}
İspatın birinci parçası gereğince $du/\tilde f_v$'nin $p$'deki mertebesi $0$'dır. Demek ki $\operatorname{ord}_p\omega = (d - 3)\operatorname{ord}_pu$'dur ve $\operatorname{ord}_pu$, $p$'nin $H_\infty$'daki katsayısıdır. $C$ üzerinde $\tilde f_v = 0$ ise $du/\tilde f_v$'nin yerine $-dv/\tilde f_u$ kullanın; $dy$ ve $f_x$ ile yapılan hesap benzerdir. $p$'de $x = 0$ ise $y \ne 0$'dır ve $x$ ile $y$'nin yerlerini değiştiririz.

Bir $h\omega$ diferansiyelinin ancak ve ancak $h \in L((d - 3)H_\infty)$ ise kutbu yoktur. $d \ge 3$ ise, son ispatın $L = z$ ile alınan 1. adımı gereğince bunlar, derecesi $d - 3$ olan $G$ formlarıyla $G/z^{d - 3}$'lerdir, yani derecesi en çok $d - 3$ olan $h(x, y)$ polinomlarıdır. $d \le 2$ ise iki küme de $\{ 0 \}$'dır.
:::

::: example ex:cdiv-fermat-quartic (Fermat kuartiği)
$F = x^4 + y^4 + z^4$ ve $\operatorname{char} k \ne 2, 3$ olsun. $4x^3, 4y^3, 4z^3$ kısmi türevlerinin ortak sıfırı yoktur, dolayısıyla $F$ pürüzsüz bir formdur. Cins $3$'tür ve $K = H$'dir: $\ge 0$ olan kanonik bölenler doğru kesitleridir. Demek ki $\varphi_K$, bir koordinat değişikliği farkıyla, $C \subseteq \mathbb{P}^2$ içermesidir (@fig:cdiv-canonical). Bu, her pürüzsüz düzlem kuartiği için geçerlidir.

$C$'nin $xyz = 0$ olan noktaları özeldir. $x = 0$ olan $4$ tane, hepsi birlikte $12$ tane vardır. $b^4 = -c^4$ ile $p = [0 : b : c]$ olsun. $p$'deki teğet doğru $b^3y + c^3z = 0$, yani $cy = bz$'dir. Bu doğru üzerinde $y^4 + z^4 = 0$'dır, dolayısıyla $F$'nin kısıtlaması $x^4$'tür. Teğet $C$'yi yalnızca $p$'de keser ve $4p$ bir kanonik bölendir. $F$'nin ikinci türevlerinin determinantı $12^3x^2y^2z^2$'dir ve bunun $C$ üzerindeki böleni şudur:
$$ \operatorname{div}(x^2y^2z^2) = 2 \sum_{xyz(p) = 0}p , \qquad \deg = 6 \cdot 4 = 24 = 2 \cdot 12 . $$ {#eq:cdiv-fermat-flexes}
Demek ki $12$ büküm noktasının her biri $24$ içinde iki kez sayılır.
:::

::: figure fig:cdiv-canonical {fig=g7-cdiv-canonical width=0.62}
Pürüzsüz bir düzlem kuartiğinin gerçek noktaları ve bir doğru. Doğrunun dört noktası bir kanonik bölen oluşturur ve $\varphi_K$ dönüşümü, eğrinin düzleme içermesidir. Başka kuartikler ya da doğrular için dört noktadan bazıları gerçek değildir.
:::

::: check chk:cdiv-differentials
1. $\operatorname{char} k \ne 2, 3$ iken $y^2 = x^3 - x$ üzerinde $dy$'nin bölenini bulun.
2. Karakteristik $0$'da $\mathbb{P}^1$ üzerindeki $\omega = \frac{dt}{t^2 - 1}$'in bütün rezidülerini bulun.
3. $p$, Fermat kuartiğinin $12$ özel noktasından biri olsun. $l(4p)$'yi ve $l(3p)$'yi bulun.
:::
