---
title: "Bir eğri üzerinde rezidüler ve iz"
source: content/G14-cohomology-of-schemes/05-serre-duality/08-sdua-residues.md
source_hash: "acf2e3b8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Esas kısımlarla H¹

$H^n(X, \omega^\circ_X) \to k$ izi, bir ispatın içindeki bir seçimden geldi. Eğriler için onu açıkça yazabiliriz. Bu kısımda $k$, karakteristiği ne olursa olsun, cebirsel kapalı bir cisim, $C$ ise $k$ üzerinde, tamlık şeması olan, fonksiyon cismi $K$ ve jenerik noktası $\eta$ olan pürüzsüz bir projektif eğridir. $P$ harfi her zaman $C$'nin kapalı bir noktasını gösterir. $\Omega = \Omega_C = \omega_C$ yazar, bunun $\eta$'daki sapı, yani rasyonel formlar için $\Omega_K$ yazarız.

$\mathcal{E}$, $C$ üzerinde sonlu ranklı yerel serbest bir demet olsun. $\mathcal{E}_\eta$ sapı $K$ üzerinde bir vektör uzayıdır ve her $\mathcal{E}_P$ onun bir alt grubudur. $e \in \mathcal{E}_\eta$'nın $P$'deki *esas kısmı*, onun $\mathcal{E}_\eta/\mathcal{E}_P$'deki sınıfıdır. $\mathcal{E} = \mathcal{O}_C$ için bu, bir fonksiyonun $P$'deki kutup terimlerini kaydeder.

::: proposition prop:sdua-repartitions (Esas kısımlarla kohomoloji) {lean="none: not in Mathlib at the pinned version"}
$C$, cebirsel kapalı bir cisim üzerinde, tamlık şeması olan pürüzsüz bir projektif eğri ve $\mathcal{E}$, $C$ üzerinde sonlu ranklı yerel serbest bir demet olsun. Şu tam dizi vardır:
$$ 0 \to H^0(C, \mathcal{E}) \to \mathcal{E}_\eta \to \bigoplus_{P \in C} \mathcal{E}_\eta/\mathcal{E}_P \xrightarrow{\ \delta\ } H^1(C, \mathcal{E}) \to 0 . $$ {#eq:sdua-repartitions}
Bu dizi $\mathcal{E}$'ye göre doğaldır.
:::

::: proof
$\mathcal{E}_\eta$ sabit demeti de göstersin. $\mathcal{Q} = \mathcal{E}_\eta/\mathcal{E}$ demetinin $P$'deki sapı $\mathcal{E}_\eta/\mathcal{E}_P$, $\eta$'daki sapı $0$'dır. $\mathcal{E}_\eta$'nın bir kesiti, sonlu sayıda $P$ dışında bütün $P$'ler için $\mathcal{E}_P$'dedir. Demek ki $\mathcal{Q}$'nun bir $U$ açık kümesi üzerindeki kesitleri $\bigoplus_{P \in U} \mathcal{E}_\eta/\mathcal{E}_P$'nin elemanlarıdır. Bu, $\mathcal{Q}$'nun gevşek olduğunu gösterir. $C$ indirgenemez olduğundan sabit demet gevşektir. Demek ki $0 \to \mathcal{E} \to \mathcal{E}_\eta \to \mathcal{Q} \to 0$ gevşek bir çözülümdür ve @thm:drvf-flasque gereğince global kesitleri $H^\bullet(C, \mathcal{E})$'yi hesaplar.
:::

Demek ki $H^1(C, \mathcal{E})$, Mittag-Leffler probleminin önündeki engeldir: sonlu sayıda noktada esas kısımları veririz ve esas kısımları bunlar olan bir global kesit isteriz (@fig:sdua-repartition). $\mathcal{E} = \mathcal{O}_C(D)$ için bu grup, G7'deki [[repartition|repartisyonların]] $\mathcal{R}/(\mathcal{R}(D) + K)$ bölüm grubudur (@def:cdiv-repartition).

::: figure fig:sdua-repartition {fig=g14-sdua-repartition width=0.95}
Bir eğrinin üç noktasında esas kısımlar. Bunlar $\bigoplus_P K/\mathcal{O}_{C, P}$'nin bir elemanıdır. Global fonksiyonlar bu elemanların bir bölümünü verir, ötekiler ise $H^1(C, \mathcal{O}_C)$'deki sınıfları verir.
:::

## Her karakteristikte rezidüler

$t$, $P$'de bir yerel parametre olsun. O zaman $\Omega_{C, P} = \mathcal{O}_{C, P}dt$ ve $\Omega_K = K dt$'dir. $\mathcal{O}_{C, P}$'nin tamlaması $k[[t]]$'dir, dolayısıyla $K \subset k((t))$'dir. $\omega = h \, dt$ ve $h = \sum_i a_it^i$ için rezidü şudur:
$$ \operatorname{Res}_P\omega = a_{-1} . $$ {#eq:sdua-residue}
$\omega \in \Omega_{C, P}$ için $0$'dır, dolayısıyla yalnızca $\omega$'nın esas kısmına bağlıdır.

Rezidü $t$'ye bağlı değildir. $s$ başka bir parametre olsun; $c_1 \neq 0$ olmak üzere $t = c_1s + c_2s^2 + \cdots$ olsun. Serinin türevi için $\frac{dt}{ds} = c_1 + 2c_2s + \cdots$ yazın. O zaman $\Omega_K$'de $dt = \frac{dt}{ds}ds$'dir. Gerçekten her $n$ için $t$ ile $c_1s + \cdots + c_ns^n$'nin farkı $s^{n+1}\mathcal{O}_{C, P}$'dedir, dolayısıyla diferansiyeli $s^n\Omega_{C, P}$'dedir. Demek ki iki taraf, $s$'nin her kuvvetine kadar uyuşur.

Yukarıdaki gibi $h = \sum_i a_it^i$ olsun. $i \geq 0$ olan terimlerin toplamı $s$'ye göre bir kuvvet serisidir ve bunlar hiçbir şey vermez. Geriye yalnızca sonlu sayıda terim kalır. Demek ki doğrusallık gereğince, $i < 0$ için $t^i\frac{dt}{ds}$'de $s^{-1}$'in katsayısına ihtiyacımız vardır. $i = -1$ için, $v(0) \neq 0$ olmak üzere $t = sv$ yazın. O zaman $\frac{1}{t}\frac{dt}{ds} = \frac{1}{s} + \frac{1}{v}\frac{dv}{ds}$'dir ve katsayı $1$'dir. $i \leq -2$ için $0$ olmalıdır. Katsayı, $c_1^{-1}, c_1, c_2, \dots$'ye göre tam sayı katsayılı bir polinomdur ve bu polinom her cisim üzerinde aynıdır. Bu yüzden onu, değişkenleri $c_j$ olan $\mathbb{Z}[c_1^{\pm 1}, c_2, \dots]$ halkası üzerinde hesaplarız. Orada $(i + 1)t^i\frac{dt}{ds} = \frac{d}{ds}t^{i+1}$'dir ve bir türevde $s^{-1}$ terimi yoktur. Halkanın sıfır böleni yoktur ve $i + 1 \neq 0$'dır, dolayısıyla katsayı $0$'dır. Karakteristik $p$ iken doğrudan $i + 1$'e bölemezdik. $\mathbb{Z}$ üzerinden dolaşmak bunu olanaklı kılar.

::: example ex:sdua-residues (Bir form, üç karakteristik)
$\mathbb{P}^1_k$ üzerinde $\omega = \frac{dz}{z^3 - z}$ olsun. $\operatorname{char} k \neq 2$ ise $0$, $1$ ve $-1$'de basit kutupları vardır. $a$'daki rezidü $\frac{1}{3a^2 - 1}$'dir. $\infty$'da $u = 1/z$ ile $\omega = -\frac{u\,du}{1 - u^2}$ elde ederiz ve orada kutup yoktur.

| karakteristik | $\operatorname{Res}_0$ | $\operatorname{Res}_1$ | $\operatorname{Res}_{-1}$ | toplam |
| --- | --- | --- | --- | --- |
| $0$ | $-1$ | $\frac{1}{2}$ | $\frac{1}{2}$ | $0$ |
| $3$ | $-1$ | $-1$ | $-1$ | $-3 = 0$ |
| $5$ | $-1$ | $3$ | $3$ | $5 = 0$ |

Karakteristik $2$ iken $1$ ve $-1$ noktaları, $2$ mertebeli bir kutbu olan tek bir noktadır. Rezidüler $0$'da $1$, çift katlı kutupta $1$'dir; toplamları $2 = 0$'dır.
:::

$\mathbb{P}^1$ üzerinde rezidülerin toplamı her zaman $0$'dır. Kısmi kesirlere ayırarak görürüz ki her form, $j \geq 0$ olan $z^j\,dz$'lerin ve $j \geq 1$ olan $\frac{dz}{(z - a)^j}$'lerin bir doğrusal birleşimidir. Birinci formun yalnızca $\infty$'da kutbu vardır; orada $-u^{-j-2}du$'dur ve rezidüsü $0$'dır. $j \geq 2$ için ikinci formun yalnızca $a$'da kutbu vardır ve rezidüsü $0$'dır. $j = 1$ için rezidüler $a$'da $1$, $\infty$'da $-1$'dir.

## Bir formun izi

Bunu $C$'ye taşımak için $\mathbb{P}^1$'e bir dönüşüm alır ve onun lifleri üzerinde toplarız. $K/F$, eğrilerin fonksiyon cisimlerinin sonlu ayrılabilir bir genişlemesi olsun. @prop:smo-fields gereğince $\Omega_K = K \otimes_F \Omega_F$'dir. **Diferansiyellerin izi** (trace of differentials) şu dönüşümdür:
$$ \operatorname{Tr} : \Omega_K \to \Omega_F , \qquad \operatorname{Tr}(h\theta) = \operatorname{Tr}_{K/F}(h)\,\theta \quad \text{burada } h \in K, \ \theta \in \Omega_F . $$ {#eq:sdua-trace}

::: lemma lem:sdua-trace-residue (İz ve rezidü) {lean="none: not in Mathlib at the pinned version"}
$f : C \to \mathbb{P}^1_k$, $K$'nin $F = k(\mathbb{P}^1)$ üzerinde ayrılabilir olduğu, sabit olmayan bir morfizma olsun. O zaman her kapalı $Q \in \mathbb{P}^1$ noktası ve her $\omega \in \Omega_K$ için şu geçerlidir:
$$ \sum_{f(P) = Q} \operatorname{Res}_P\omega = \operatorname{Res}_Q\operatorname{Tr}(\omega) . $$ {#eq:sdua-trace-residue}
:::

::: proof
*$Q$'nun üstündeki noktalar.* $A = \mathcal{O}_{\mathbb{P}^1, Q}$, bir parametresi $u$ ve $B$, $A$'nın $K$'deki tam kapanışı olsun. @prop:dede-closure gereğince $B$ bir Dedekind bölgesi ve sonlu üreteçli bir $A$-modülüdür, dolayısıyla rankı $[K : F]$ olan bir serbest modüldür. $Q$'nun üstündeki $P$ noktaları, $\mathcal{O}_{C, P} = B_\mathfrak{m}$ olacak biçimde $B$'nin $\mathfrak{m}$ maksimal ideallerine karşılık gelir. Gerçekten böyle bir $P$ için $\mathcal{O}_{C, P}$ halkası $A$'yı içerir ve tam kapalıdır, dolayısıyla $B$'yi ve bir $\mathfrak{m}$ için $B_\mathfrak{m}$'yi içerir. İkisi de $K$'nin ayrık değerleme halkalarıdır, dolayısıyla eşittirler. Tersine, $\mathfrak{m}$ verilsin. @thm:vlc-proper gereğince $\operatorname{Spec} K \to C$ morfizması $\operatorname{Spec} B_\mathfrak{m}$'ye genişler. $P$, kapalı noktanın görüntüsü olsun. O zaman $\mathcal{O}_{C, P} \subseteq B_\mathfrak{m}$ bir yerel homomorfizmadır, dolayısıyla $P \neq \eta$'dır ve halkalar eşittir. Biri $C$ üzerinden, öteki $\operatorname{Spec} A$ üzerinden giden iki $\operatorname{Spec} B_\mathfrak{m} \to \mathbb{P}^1$ morfizması jenerik noktada uyuşur, dolayısıyla eşittir. Bu, $f(P) = Q$'yu verir.

*Tamlama.* $\hat{A} = k[[u]]$ ve $u B = \prod_P \mathfrak{m}_P^{e_P}$ olsun. Çin kalan teoremi gereğince $B/u^mB = \prod_P \mathcal{O}_{C, P}/\mathfrak{m}_P^{me_P}$'dir. Limitte, $t_P$ parametreleriyle $B \otimes_A \hat{A} = \prod_P k[[t_P]]$'dir (@prop:acmp-tensor). Demek ki $K \otimes_F k((u)) = \prod_P k((t_P))$'dir ve $\operatorname{Tr}_{K/F}(h)$, $h$'nin $k((t_P))$'den $k((u))$'ya izlerinin toplamıdır. Bu nedenle bir nokta için, $t = t_P$ ve $e = e_P$ ile, şunu göstermek yeter:
$$ \operatorname{Res}_t(h \, du) = \operatorname{Res}_u(\operatorname{Tr}(h)\,du) \qquad \text{şunların hepsi için: } h \in k((t)) . $$ {#eq:sdua-local-trace}
Burada $c_e \neq 0$ olmak üzere $u = c_et^e + c_{e+1}t^{e+1} + \cdots$'dir ve yukarıda $dt$ için yaptığımız akıl yürütme gereğince, bu serinin türeviyle, $du = \frac{du}{dt}dt$'dir. $1, t, \dots, t^{e-1}$ kuvvetleri, $k[[t]]$'nin $k[[u]]$ üzerinde ve $k((t))$'nin $k((u))$ üzerinde bir tabanıdır.

*Yerel iddia.* $h \in k[[t]]$ için iki taraf da $0$'dır, çünkü o zaman $\operatorname{Tr}(h) \in k[[u]]$'dur. Doğrusallık gereğince $i < 0$ ile $h = t^i$ alabiliriz. Yine iki taraf da $c_e^{-1}, c_e, c_{e+1}, \dots$'ye göre tam sayı katsayılı polinomlarla verilir. Sağ taraf için bu geçerlidir, çünkü $R = \mathbb{Z}[c_e^{\pm 1}, c_{e+1}, \dots]$ üzerinde de $1, t, \dots, t^{e-1}$ kuvvetleri $R((t))$'nin $R((u))$ üzerinde bir tabanıdır. Demek ki iddiayı, karakteristiği $0$ olan ve $R$'yi ve $c_e$'nin bir $e$. dereceden kökünü içeren bir $L$ cismi üzerinde ispatlamak yeter. $L$ üzerinde, binom serisi gereğince, $\tau^e = u$ olan bir $\tau = c_e^{1/e}t(1 + \cdots)$ parametresi vardır. Rezidü parametreye bağlı değildir. İki taraf da $L[[\tau]]$ üzerinde sıfırdır, dolayısıyla $j < 0$ ile $h = \tau^j$ olsun. $1, \tau, \dots, \tau^{e-1}$ tabanında, $e$, $j$'yi bölüyorsa $\operatorname{Tr}(\tau^j) = eu^{j/e}$, bölmüyorsa $\operatorname{Tr}(\tau^j) = 0$ olduğunu görürüz. Demek ki $\operatorname{Res}_u(\operatorname{Tr}(\tau^j)du)$, $j = -e$ için $e$, öteki $j$'ler için $0$'dır. $\tau^jdu = e\tau^{j+e-1}d\tau$'nun rezidüsü de aynıdır.
:::

::: example ex:sdua-trace (İki iz)
$f : \mathbb{P}^1 \to \mathbb{P}^1$, $\operatorname{char} k \neq 2$ olmak üzere $u = z^2$ ile verilsin ve $\omega = \frac{3z + 1}{z^2 - 1}dz$ olsun. $1$ ve $-1$'deki rezidüler $2$ ve $1$'dir. $dz = \frac{du}{2z}$'dir ve bir fonksiyonun izi, onun $z$ ve $-z$'deki değerlerini toplar. Demek ki
$$ \operatorname{Tr}(\omega) = \Bigl(\frac{3z + 1}{2z(z^2 - 1)} + \frac{-3z + 1}{-2z(z^2 - 1)}\Bigr)du = \frac{3\,du}{u - 1} , $$
ve bunun $u = 1$'deki rezidüsü $3 = 2 + 1$'dir (@fig:sdua-residues).

Şimdi $u = z^2 + z^3$ ve $\omega = z^{-3}du = (2z^{-2} + 3z^{-1})dz$ olsun. $u = 0$'ın üstünde, rezidüleri $3$ ve $0$ olan $z = 0$ ve $z = -1$ noktaları vardır. $w = 1/z$ elemanı $w^3 - \frac{1}{u}w - \frac{1}{u} = 0$'ı sağlar. Demek ki $\operatorname{Tr}(w) = 0$ ve $\operatorname{Tr}(w^3) = \frac{1}{u}\operatorname{Tr}(w) + \frac{3}{u} = \frac{3}{u}$'dur; rezidüsü $3$'tür. Bu, karakteristik $2$ iken de doğrudur. Orada $z = 0$'daki dallanma vahşidir: $u$ bir parametrenin karesi değildir.
:::

::: figure fig:sdua-residues {fig=g14-sdua-residues width=0.95}
$z \mapsto z^2$ dönüşümü ve $Q = 1$'in üstündeki iki nokta. $\omega = \frac{3z + 1}{z^2 - 1}dz$'nin $Q$'nun üstündeki noktalardaki rezidülerinin toplamı, $\operatorname{Tr}(\omega)$'nın $Q$'daki rezidüsüdür.
:::

## Rezidü teoremi

::: theorem thm:sdua-residues (Rezidüler ve iz) {lean="none: not in Mathlib at the pinned version"}
$C$, cebirsel kapalı bir $k$ cismi üzerinde, tamlık şeması olan ve fonksiyon cismi $K$ olan pürüzsüz bir projektif eğri olsun.

1. Her $\omega \in \Omega_K$ rasyonel formu için $\sum_{P \in C}\operatorname{Res}_P\omega = 0$'dır.
2. $(\omega_P)_P$ esas kısımlarının sınıfını $\sum_P\operatorname{Res}_P\omega_P$'ye gönderen $\operatorname{res} : H^1(C, \Omega_C) \to k$ dönüşümü iyi tanımlı bir izomorfizmadır.
3. $\Omega_C$ demeti, $\operatorname{res}$ iziyle, $C$'nin bir dualleyici demetidir. Sonlu ranklı her $\mathcal{E}$ yerel serbest demeti için
$$ H^0(C, \mathcal{E}^\vee \otimes \Omega_C) \times H^1(C, \mathcal{E}) \to k , \qquad \bigl(\varphi, (e_P)_P\bigr) \mapsto \sum_P\operatorname{Res}_P\varphi(e_P) , $$ {#eq:sdua-residue-pairing}
eşlemesi mükemmeldir.
:::

::: proof

1. $\Omega_K$ uzayının $K$ üzerindeki boyutu $1$'dir ve bu uzay diferansiyellerle üretilir. Demek ki $dz \neq 0$ olan bir $z \in K$ vardır. O zaman $\Omega_{K/k(z)} = 0$'dır ve @prop:smo-fields gereğince $K/k(z)$ sonlu ve ayrılabilirdir. @thm:vlc-extend gereğince $z$ bir $f : C \to \mathbb{P}^1$ morfizması tanımlar. @lem:sdua-trace-residue gereğince $\omega$'nın rezidülerinin toplamı, $\operatorname{Tr}(\omega)$'nın $\mathbb{P}^1$ üzerindeki rezidülerinin toplamıdır ve bu $0$'dır.
2. @eq:sdua-repartitions dizisini $\mathcal{E} = \Omega_C$ için kullanırız. Rezidülerin toplamı $\bigoplus_P \Omega_K/\Omega_{C, P}$ üzerinde tanımlıdır ve 1. madde gereğince $\Omega_K$'nin görüntüsü üzerinde $0$'dır. Demek ki $\operatorname{res}$ iyi tanımlıdır. $0$ değildir: bir noktada $\frac{dt}{t}$ esas kısmını alın. @cor:sdua-smooth gereğince $H^1(C, \Omega_C)$ uzayı $H^0(C, \mathcal{O}_C)$'nin dualidir ve bu, @cor:sfin-functions gereğince $k$'dir. Demek ki $\operatorname{res}$ bir izomorfizmadır.
3. @cor:sdua-smooth gereğince $\Omega_C$'nin, onu bir dualleyici demet yapan bir $\operatorname{tr}$ izi vardır. Bu, boyutu $1$ olan $H^1(C, \Omega_C)$ uzayı üzerinde sıfırdan farklı bir doğrusal formdur. Demek ki $c \in k^\times$ ile $\operatorname{res} = c \cdot \operatorname{tr}$'dir ve $\operatorname{res}$ de mükemmel eşlemeler verir. $\mathcal{F} = \mathcal{E}$ için eşleme $(\varphi, \beta)$'yı $\operatorname{res}(\varphi_\ast(\beta))$'ya gönderir. @eq:sdua-repartitions doğal olduğundan bu, yazdığımız formüldür.
:::

Demek ki $\mathcal{E}$'nin esas kısımlarından oluşan bir $(e_P)$ ailesi, ancak ve ancak bütün global $\varphi : \mathcal{E} \to \Omega_C$'ler için $\sum_P\operatorname{Res}_P\varphi(e_P) = 0$ ise bir rasyonel kesitten gelir. $\mathcal{E} = \mathcal{O}_C(D)$ için bu, $h^1(\mathcal{O}_C(D)) = h^0(\Omega_C(-D))$ olduğunu söyler; bu, Riemann-Roch teoreminin (@thm:cdiv-riemann-roch) içindeki dualitedir. G7, 1. maddeyi karakteristik $0$ iken ispatladı (@prop:cdiv-residues).

::: example ex:sdua-elliptic (Tek girdili bir sınıf)
$\operatorname{char} k \neq 2$, $C$, sonsuzdaki noktası $O$ olan $y^2 = x^3 - x$ eliptik eğrisi ve $\omega = \frac{dx}{y}$ olsun. $2y\,dy = (3x^2 - 1)dx$'ten $\omega = \frac{2\,dy}{3x^2 - 1}$ olduğunu da görürüz. $O$ dışında $\Omega_C$ demeti, $y \neq 0$ olan yerde $dx$ ile, $3x^2 - 1 \neq 0$ olan yerde $dy$ ile üretilir. $x^3 - x$'in çift katlı kökü olmadığından her noktada ikisinden biri geçerlidir. Demek ki $\omega$'nın $O$ dışında sıfırı ve kutbu yoktur.

$O$'da bir parametre $w = x/y$'dir. Denklemden, noktalar $w$'nin daha yüksek kuvvetlerini göstermek üzere, $x = w^{-2} + \cdots$ ve $y = w^{-3} + \cdots$ elde ederiz. Demek ki $\omega = (-2 + \cdots)dw$'nin $O$'da da sıfırı ve kutbu yoktur ve $\Omega_C = \mathcal{O}_C\omega$'dır.

$O$'daki tek esas kısmı $w^{-1}\omega$ olan ve başka yerde $0$ olan aileyi alın. Rezidüsü $-2 \neq 0$'dır, dolayısıyla sınıfı $H^1(C, \Omega_C)$'yi üretir. Şimdi $\omega$ bir $\mathcal{O}_C \to \Omega_C$ izomorfizmasıdır. Demek ki $O$'daki $w^{-1}$ esas kısmı $H^1(C, \mathcal{O}_C) \cong k$'yi üretir. Başka bir deyişle, $C$ üzerinde $O$'da basit kutbu olan ve başka kutbu olmayan hiçbir fonksiyon yoktur. $x$ ve $y$ fonksiyonlarının kutuplarının mertebeleri $2$ ve $3$'tür.
:::

::: example ex:sdua-canonical-extension (Her eğri üzerinde bir genişleme)
Bu kısmın $C$ eğrisi üzerinde, rezidü yoluyla, $\operatorname{Ext}^1(\mathcal{O}_C, \Omega_C) = H^1(C, \Omega_C) \cong k$'dir. Demek ki $k^\times$'te bir çarpan farkıyla, parçalanmayan bir tane
$$ 0 \to \Omega_C \to \mathcal{V} \to \mathcal{O}_C \to 0 $$ {#eq:sdua-canonical-extension}
genişlemesi vardır. $C = \mathbb{P}^1$ için bu, @ex:sdua-ext-extension örneğindeki $\mathcal{V} = \mathcal{O}(-1)^2$'dir. Onu rezidülerden kurmak için bir $P$ noktası ve bir $t$ parametresi seçin. $\mathcal{V}$'nin $U$ üzerindeki kesitleri, $\theta$, $U \setminus \{P\}$ üzerinde düzenli ve $P \in U$ ise $\theta - a\frac{dt}{t}$, $P$'de düzenli olacak biçimde, bir rasyonel form ile bir $a \in \mathcal{O}_C(U)$ fonksiyonunun $(\theta, a)$ ikilileridir. $1$ kesitinin bir kaldırması, bir basit kutbu olan ve başka kutbu olmayan bir form olurdu. @thm:sdua-residues teoreminin 1. maddesi gereğince böyle bir form yoktur.
:::

::: check chk:sdua-residues

1. $\mathbb{P}^1$ üzerinde, $0$, $1$, $\infty$'da basit kutupları olan ve oradaki rezidüleri $1$, $1$, $-2$ olan bir rasyonel form bulun.
2. Karakteristik $\neq 2$ iken $u = z^2$ için $\operatorname{Tr}(\frac{dz}{z})$'yi hesaplayın ve @eq:sdua-trace-residue eşitliğini $u = 0$'da kontrol edin.
3. $C$, @ex:sdua-elliptic örneğindeki eliptik eğri ve $P \neq O$, parametresi $t$ olan bir nokta olsun. Hangi $a \in k$ için $C$ üzerinde, esas kısımları $O$'da $w^{-1}$, $P$'de $at^{-1}$ olan ve başka kutbu olmayan bir fonksiyon vardır?
:::
