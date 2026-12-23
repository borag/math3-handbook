---
title: "Projektif uzayda derece"
source: content/G7-algebraic-varieties/07-bezout-theorem/07-bzt-degree.md
source_hash: "6df15bdb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hilbert polinomu

Genel bir düzlem burulmuş kübikle $3$ noktada kesişir. $C$ burulmuş kübiği $[s^3 : s^2t : st^2 : t^3]$ noktalarının kümesidir. Yerine koyma, derecesi $m$ olan formları, iki değişkenli, derecesi $3m$ olan formların üzerine gönderir ve çekirdek $I(C)_m$'dir. Demek ki homojen koordinat halkasının parçalarının boyutları $1, 4, 7, 10, \dots$, yani $3m + 1$'dir. $m$'nin çarpanı, genel bir düzlemdeki noktaların sayısıdır. Bu yolla her projektif varyetenin derecesini tanımlar ve @thm:bzt-bezout gibi bir sayım ispatlarız.

$S = k[x_0, \dots, x_n]$ olsun ve $X \subseteq \mathbb{P}^n$ boş olmayan, belki indirgenebilir bir projektif varyete olsun. $S(X) = S/I(X)$ homojen koordinat halkası dereceli bir halkadır. $\dim_k S(X)_m$ sayısı, derecesi $m$ olan formları, $X$ üzerinde sıfır olanlar farkıyla sayar. @thm:hsam-hilbert gereğince öyle tek bir $P_X \in \mathbb{Q}[m]$ polinomu vardır ki bütün büyük $m$'ler için $\dim_k S(X)_m = P_X(m)$ olur.

::: definition def:bzt-hilbert-polynomial (Hilbert polinomu)
$P_X$ polinomuna, $X \subseteq \mathbb{P}^n$ için **projektif varyetenin Hilbert polinomu** (Hilbert polynomial of a projective variety) denir.
:::

::: lean def:bzt-hilbert-polynomial
:::

::: proposition prop:bzt-hilbert-dimension (Boyut ve başkatsayı) {lean="none: the Lean files define the Hilbert polynomial, but Mathlib has no relation between its degree and the dimension of a projective variety"}
$X \subseteq \mathbb{P}^n$, boyutu $r$ olan boş olmayan bir projektif varyete olsun. O zaman $P_X$'in derecesi $r$'dir ve başkatsayısı, bir $\delta \ge 1$ tam sayısıyla $\delta/r!$'dir.
:::

::: proof
$S(X)$'i bir polinom halkasıyla karşılaştırırız. @thm:vdim-projection gereğince $X$ üzerinde ortak sıfırı olmayan $L_0, \dots, L_r$ doğrusal formları vardır ve $[L_0 : \dots : L_r] : X \to \mathbb{P}^r$ dönüşümü örtendir. $T = k[t_0, \dots, t_r]$, $t_i \mapsto L_i$ yoluyla $S(X)$ üzerinde etki etsin.

*Sonlu bir modül.* $I(X) + (L_0, \dots, L_r)$ idealinin $\mathbb{P}^n$'de sıfırı yoktur, dolayısıyla bir $c$ için $S_c$'yi içerir (@thm:pvar-nullstellensatz). Bu nedenle $m \ge c$ için $S(X)_m = \sum_i L_iS(X)_{m - 1}$'dir ve derecesi $c$'den küçük olan parçalar $S(X)$'i $T$ üzerinde üretir. Bir $P \in T$ formu $0$ olarak etki ediyorsa $P(L_0, \dots, L_r)$, $X$ üzerinde sıfırdır. Örtenlik gereğince $P$, $\mathbb{P}^r$ üzerinde sıfırdır, dolayısıyla $P = 0$'dır. Demek ki $T \to S(X)$ birebirdir.

*Sayım.* $\delta$, $S(X)$'in $T$ üzerinde doğrusal bağımsız homojen elemanlarının en büyük sayısı olsun. $1$ bağımsız olduğundan bu sayı en az $1$'dir. En çok üreteçlerin sayısı kadardır. $u_1, \dots, u_\delta$, dereceleri $a_1, \dots, a_\delta$ olan böyle elemanlar ve $N$, tabanı bunlar olan serbest alt modül olsun. Her homojen $v \in S(X)$ için $T$'de, $qv \in N$ olan bir $q \ne 0$ formu vardır. Bunu sonlu sayıda üretece uygularız. Demek ki ortak bir $q \ne 0$ formu $S(X)/N$'yi sıfırlar ve bu modül $T/(q)$ üzerinde sonlu üreteçlitir. Şimdi $\dim T_m = \binom{m + r}{r}$'dir ve $\dim (T/(q))_m$, büyük $m$ için $m$'nin derecesi $r$'den küçük olan bir polinomudur ya da $0$'dır. Bu nedenle
$$ \dim_k S(X)_m = \sum_{j = 1}^{\delta} \binom{m - a_j + r}{r} + (\text{en çok bir sabit çarpı } m^{r - 1}) , $$
ve baş terim $\delta m^r/r!$'dir. $r = 0$ için son terim büyük $m$'de $0$'dır.
:::

::: definition def:bzt-degree (Derece)
$X \subseteq \mathbb{P}^n$, boyutu $r$ olan boş olmayan bir projektif varyete olsun. $X$ için **projektif varyetenin derecesi** (degree of a projective variety) $\deg X$, $P_X$'in başkatsayısının $r!$ katıdır.
:::

::: lean def:bzt-degree
:::

::: example ex:bzt-degrees (Bazı dereceler)
1. $\mathbb{P}^n$ için $P(m) = \binom{m + n}{n}$'dir ve derece $1$'dir.
2. $F$, derecesi $d$ olan, katlı çarpanı olmayan bir form, $n \ge 1$ ve $X = V(F)$ olsun. Tek türlü çarpanlama gereğince $(F)$ bir radikal idealdir, dolayısıyla $I(X) = (F)$'dir (@thm:pvar-nullstellensatz) ve $P_X(m) = \binom{m + n}{n} - \binom{m - d + n}{n}$'nin baş terimi $dm^{n - 1}/(n - 1)!$'dir. Demek ki $\deg X = d$'dir. Bir düzlem eğrisi için $P_X(m) = dm - \frac{1}{2}d(d - 3)$'tür.
3. $s$ nokta ve büyük $m$ için, noktalardan birinde $0$ olmayan, ötekilerde $0$ olan, derecesi $m$ olan bir form vardır: doğrusal formların bir çarpımını alın. Demek ki $P_X = s$'dir ve derece noktaların sayısıdır.
4. $C$ burulmuş kübiği için $P_C(m) = 3m + 1$'dir ve derece $3$'tür (@fig:bzt-hilbert).
:::

::: figure fig:bzt-hilbert {fig=g7-bzt-hilbert width=0.6}
Burulmuş kübiğin (dolu) ve bir düzlem kübiğinin (içi boş) homojen koordinat halkalarının, derecesi $m$ olan parçalarının boyutları. $3m + 1$ ve $3m$ Hilbert polinomlarının başkatsayısı aynıdır: $3$, yani derece. Düzlem kübiği için $m = 0$'daki değer $0$ değil $1$'dir.
:::

## Uzunluklar

$X$'i bir hiperyüzeyle kesersek kesitin bir $Z$ bileşeni birkaç kez sayılabilir. Bu sayı bir uzunluktur, yani bölüm modülleri basit olan bir alt modüller zincirindeki bölüm modüllerinin sayısıdır (A6, @def:flen-length). Onu bulmak için dereceli bir modülü, $P$'ler asal idealler olmak üzere, $S/P$ parçalarına ayırırız. Dereceli bir $M$ modülü için $M(-a)$, dereceleri kaydırılmış modül olsun: $M(-a)_m = M_{m - a}$.

İşte küçük bir durum. Koordinatları $x, y, z, w$ olan $\mathbb{P}^3$'te $xy = z^2$ konisini $x = 0$ düzlemiyle keseriz. Kesitin halkası $S/(x, z^2)$'dir ve sıfır kümesi, ideali $P = (x, z)$ olan doğrudur. $z$'nin sınıfı, $(S/P)(-1)$'e izomorf bir alt modül üretir ve ona göre bölüm modülü $S/P$'dir. Demek ki iki parça vardır ve doğru iki kez sayılır.

::: lemma lem:bzt-filtration (Dereceli alt modüllerin bir zinciri) {lean="none: Mathlib has no filtrations of graded modules with quotients (S/P)(-a) by homogeneous prime ideals"}
$I \subset S$, $\mathbb{P}^n$'de $Y = V(I) \ne \emptyset$ olan homojen bir ideal ve $r = \dim Y$ olsun. $Y$'nin bir $Z$ bileşeni için $\mu_Z$, $(S/I)_{I(Z)}$ yerelleştirmesinin $S_{I(Z)}$ üzerindeki uzunluğu olsun.

1. $P_i \supseteq I$ homojen bir asal ideal olmak üzere, $M_i/M_{i - 1} \cong (S/P_i)(-a_i)$ olan $0 = M_0 \subset M_1 \subset \dots \subset M_l = S/I$ dereceli alt modülleri vardır.
2. $I(Z)$, $P_1, \dots, P_l$ arasında tam $\mu_Z$ kez bulunur ve $1 \le \mu_Z < \infty$'dur.
3. Büyük $m$ için $\dim_k (S/I)_m$ sayısı, $m$'nin derecesi $r$ ve başkatsayısı $\frac{1}{r!}\sum_{\dim Z = r} \mu_Z \deg Z$ olan bir polinomudur.
:::

::: proof
*Madde 1.* $M \ne 0$ sonlu üreteçli dereceli bir $S$-modül olsun. $M$'nin sıfırdan farklı homojen elemanlarının sıfırlayıcıları arasından maksimal bir tane seçin: $P = \operatorname{Ann}(u)$. Bu homojen bir idealdir. $a, b \notin P$ homojense $bu \ne 0$'dır. $P \subseteq \operatorname{Ann}(bu)$'dur ve $P$'nin seçimi gereğince ikisi eşittir. Demek ki $abu \ne 0$ ve $ab \notin P$'dir. Bu nedenle $P$ asaldır: keyfî $a, b \notin P$ için, $P$'nin içinde olmayan en yüksek dereceli parçalara bakın. $a$, $u$'nun derecesi olmak üzere, $Su$ alt modülü $(S/P)(-a)$'dır. $M/Su$ ile devam edin. $M$ Noether olduğundan süreç durur.

*Madde 2.* Zinciri $Q = I(Z)$'de yerelleştirin. $P_i \subseteq Q$ olsun. @thm:pvar-nullstellensatz gereğince, $W = V(P_i)$ indirgenemez olmak üzere, $P_i = I(W)$ ve $Z \subseteq W \subseteq Y$'dir. $Z$ bir bileşen olduğundan $W = Z$ ve $P_i = Q$'dur. O zaman $(S/P_i)_Q$, uzunluğu $1$ olan bir cisimdir. $P_i \not\subseteq Q$ ise $(S/P_i)_Q = 0$'dır. Uzunluk toplamsaldır (A6, @thm:flen-length-additive), dolayısıyla $Q$, $\mu_Z$ kez bulunur. $I \subseteq Q$ olduğundan $(S/I)_Q$ modülü $0$ değildir.

*Madde 3.* $\dim_k(S/I)_m$, $\dim_k(S/P_i)_{m - a_i}$ sayılarının toplamıdır. $V(P_i) = \emptyset$ ise bu sayı büyük $m$ için $0$'dır. Değilse indirgenemez bir $W \subseteq Y$ ile $P_i = I(W)$'dir ve sayı $P_W(m - a_i)$'dir. @prop:bzt-hilbert-dimension gereğince derecesi $\dim W$'dir. $r$ boyutu yalnızca $W$, boyutu $r$ olan bir $Z$ bileşeniyse ortaya çıkar. O zaman başkatsayı $\deg Z/r!$'dir ve 2. madde gereğince bu $\mu_Z$ kez olur.
:::

$I = I(X)$ için bütün $\mu_Z$'ler $1$'dir, çünkü bir radikal idealin minimal bir asalda yerelleştirmesi maksimal idealdir. Demek ki $\deg X$, boyutu en yüksek olan bileşenlerin derecelerinin toplamıdır.

::: definition def:bzt-component-multiplicity (Bir bileşenin katlılığı)
$X \subseteq \mathbb{P}^n$, $\dim X \ge 1$ olan indirgenemez bir projektif varyete ve $F$, derecesi en az $1$ olan ve $X$ üzerinde özdeş olarak $0$ olmayan bir form olsun. $X \cap V(F)$'nin bir $Z$ bileşeni için $i_Z(X, F)$, $S/(I(X) + (F))$'nin $I(Z)$'deki yerelleştirmesinin uzunluğu olsun.
:::

::: lean def:bzt-component-multiplicity
:::

Lemma gereğince bu, $\ge 1$ olan sonlu bir sayıdır. Onu hesaplamak için bir $p \in Z$ noktası ve $L(p) \ne 0$ olan bir $L$ doğrusal formu seçin. Derecesi $h$ olan bir $H$ formu $(H/L^h)L^h$'dir ve $H/L^h$, $p$'nin yakınında bir fonksiyondur. Demek ki
$$ S_{I(p)} \ \text{ şu halkanın yerelleştirmesidir: } \ \mathcal{O}_{\mathbb{P}^n, p}[L] \ \text{, şu asal idealde: } \ \mathfrak{m}\mathcal{O}_{\mathbb{P}^n, p}[L] , $$ {#eq:bzt-cone-ring}
burada $\mathfrak{m}$, $\mathcal{O}_{\mathbb{P}^n, p}$'nin maksimal idealidir. İdeal asaldır, çünkü ona göre bölüm halkası $k[L]$'dir. $L$'yi içermez, dolayısıyla $L$ tersinir bir eleman olur.

Düzlemde, $F_1$ indirgenemez olmak üzere $X = V(F_1)$ ve $Z = \{ p \}$ olsun. $S_{I(p)}$'de $F_1$ ve $G$ formları, $p$'nin yakınındaki fonksiyonlardan yalnızca $L$ tersinir elemanının kuvvetleriyle ayrılır ve bu fonksiyonlar $(F_1, G)_p$'yi üretir. $\mathcal{O}_p/(F_1, G)_p$ halkasının, $k$'ye izomorf $i_p(F_1, G)$ tane bölüm modülü olan bir idealler zinciri vardır. $\mathcal{O}_p[L]$, $\mathcal{O}_p$ üzerinde serbest olduğundan bunların her biri $\mathcal{O}_p[L]/(F_1, G)_p$'de $k[L]$ olur. Katsayıları $k$'de olan, sıfırdan farklı hiçbir polinom asal idealin içinde değildir. Demek ki bunların hepsi tersinir olur ve her bölüm modülü, uzunluğu $1$ olan $k(L)$ cismi olur. Bu nedenle $i_Z(X, G) = i_p(F_1, G)$'dir ve yeni sayı eskisini genişletir.

::: theorem thm:bzt-hypersurface (Bir hiperyüzeyle kesmek) {lean="none: Mathlib has no Hilbert polynomial of a projective variety with its degree, so the degree of a hypersurface section has no statement there"}
$X \subseteq \mathbb{P}^n$, boyutu $r \ge 1$ olan indirgenemez bir projektif varyete ve $F$, derecesi $e \ge 1$ olan ve $X$ üzerinde özdeş olarak $0$ olmayan bir form olsun. O zaman $X \cap V(F)$'nin her $Z$ bileşeninin boyutu $r - 1$'dir ve
$$ \sum_Z i_Z(X, F) \deg Z = e \cdot \deg X . $$
:::

::: proof
@thm:vdim-hypersurface gereğince kesit boş değildir ve bütün bileşenlerinin boyutu $r - 1$'dir. $I = I(X) + (F)$ koyun. $S(X)$ halkası bir tamlık bölgesidir ve $F$ onda $0$ değildir. Demek ki her $m$ için şu dizi
$$ 0 \longrightarrow S(X)_{m - e} \xrightarrow{\ F\ } S(X)_m \longrightarrow (S/I)_m \longrightarrow 0 $$
tamdır ve büyük $m$ için $\dim_k(S/I)_m = P_X(m) - P_X(m - e)$'dir. $P_X = \frac{\deg X}{r!}m^r + \cdots$ ile farkın baş terimi şudur:
$$ \frac{\deg X}{r!} \cdot re \cdot m^{r - 1} = \frac{e \deg X}{(r - 1)!}\,m^{r - 1} . $$
@lem:bzt-filtration lemmasının $I$ ve $r - 1$ boyutu için 3. maddesi gereğince başkatsayı $\frac{1}{(r - 1)!}\sum_Z i_Z(X, F)\deg Z$'dir.
:::

$\mathbb{P}^2$'deki indirgenemez bir $X$ eğrisi için bu, yine @thm:bzt-bezout teoremidir.

## Keserek noktalara inmek

Bir özellik, $W = (k^{n + 1})^r$ afin uzayının boş olmayan açık bir alt kümesinin bütün $(L_1, \dots, L_r)$ noktaları için geçerliyse, *genel* $L_1, \dots, L_r$ doğrusal formları için geçerlidir.

::: proposition prop:bzt-linear-section (Genel doğrusal kesitler) {lean="none: Mathlib has no degree of a projective variety and no general linear sections, so this statement is not there"}
$X \subseteq \mathbb{P}^n$, boyutu $r \ge 1$ olan indirgenemez bir projektif varyete olsun. Genel $L_1, \dots, L_r$ doğrusal formları için $X \cap V(L_1, \dots, L_r)$ kümesi tam $\deg X$ noktadan oluşur. Bu, her karakteristikte geçerlidir.
:::

::: proof
$p \in X$ için $p$'de sıfır olan doğrusal formlar, boyutu $n$ olan bir $p^\perp$ uzayı oluşturur. $p$, $X$ üzerinde pürüzsüz ve $\mathbb{T}_pX$, @def:tspc-projective tanımındaki, boyutu $r$ olan projektif teğet uzay olsun. $\mathbb{T}_pX$ üzerinde sıfır olan doğrusal formların $p^\perp$ içindeki koboyutu $r$'dir.

*Kötü $r$'liler.* $L_1, \dots, L_r \in p^\perp$ olsun. $p$, $X$ üzerinde tekilse ya da $p$ pürüzsüzse ve $c \ne 0$ olan bir $\sum c_iL_i$ bileşimi $\mathbb{T}_pX$ üzerinde sıfırsa, bu sıralı $r$'liye $p$'de kötü deriz. Kötü $r$'lilerin $W$'nin kapalı bir has alt kümesinde bulunduğunu gösteririz; burada $\dim W = (n + 1)r$'dir. Tekil bir $p$ noktası ile $(p^\perp)^r$'deki bir sıralı $r$'liden oluşan çiftler, boyutu en çok $(r - 1) + nr$ olan bir küme oluşturur. Pürüzsüz bir $p$ noktası, bir $[c] \in \mathbb{P}^{r - 1}$ noktası ve $(p^\perp)^r$'de, $\mathbb{T}_pX$ üzerinde $\sum c_iL_i = 0$ olan bir sıralı $r$'liden oluşan üçlüler, boyutu $r + (r - 1) + (nr - r)$ olan bir küme oluşturur, çünkü son koşul $r$ bağımsız doğrusal denklemdir. İki sayım için de @thm:vdim-fibres teoremini kümenin her bileşenine ve sıralı $r$'liyi unutan izdüşüm altındaki görüntüsünün kapanışına uygulayın. Genel lifin boyutu, bileşenin boyutu eksi görüntünün boyutudur. Demek ki bileşenin boyutu en çok, tabanın boyutu artı bir lifin en büyük boyutudur. İki sayı da $(n + 1)r$'den küçüktür. Demek ki iki görüntünün $W$'deki kapanışları $W$'nin tamamı değildir.

*Yerel halka.* Sıralı $r$'li bu kapanışların dışında olsun ve $p \in X$, bütün $i$'ler için $L_i(p) = 0$ sağlasın. O zaman $p$, $X$ üzerinde pürüzsüzdür. $M(p) \ne 0$ olan bir $M$ seçin ve $l_i = L_i/M$ koyun. $L_i$'lerin, $M \ne 0$ afin parçasında $X$'in $p$'deki teğet uzayı üzerinde sıfır olan bir bileşimi, onun $\mathbb{T}_pX$ kapanışı üzerinde de sıfırdır (@lem:tspc-chart). Demek ki $l_i$'lerin $p$'deki diferansiyelleri teğet uzay üzerinde doğrusal bağımsızdır. Bu nedenle $l_1, \dots, l_r$, $p$'de yerel parametrelerdir (@def:tspc-parameters) ve her $i$ için $\mathcal{O}_{X, p}/(l_1, \dots, l_i)$ halkası, boyutu $r - i$ olan düzenli bir yerel halkadır (A7, @prop:rlr-quotient). Demek ki bir tamlık bölgesidir (A7, @thm:rlr-domain).

*Tümevarım.* $X_i = X \cap V(L_1, \dots, L_i)$ olsun. $X_i$'nin saf boyutunun $r - i$ olduğunu ve bileşenlerinin derecelerinin toplamının $\deg X$ olduğunu iddia ediyoruz. $i = 0$ için ispatlanacak bir şey yoktur. İddia $i - 1$ için geçerli olsun ve $Z'$, $X_{i - 1}$'in bir bileşeni olsun. Boyutu $r - i + 1 \ge 1$'dir. @cor:vdim-many-equations gereğince $Z' \cap V(L_i, \dots, L_r)$'nin her bileşeninin boyutu en az $0$'dır ve küme bir $p$ noktası içerir. $\mathcal{O}_{X, p}$'nin $(l_1, \dots, l_{i - 1})$ ideali asaldır ve $p$'nin yakınında sıfır kümesi $X_{i - 1}$'dir. Demek ki bu, $X_{i - 1}$'in $p$'deki idealidir ve $Z'$, $p$'den geçen biricik bileşendir. $\mathcal{O}_{Z', p}$ bölüm halkasında $l_i$ fonksiyonu $0$ değildir, çünkü ona göre bölüm aldığımızda boyut $1$ azalır. Demek ki $L_i$, $Z'$ üzerinde özdeş olarak $0$ değildir ve @thm:bzt-hypersurface teoremini $Z'$ ve $L_i$ için kullanabiliriz.

$Z$, $Z' \cap V(L_i)$'nin bir bileşeni olsun. Önceki gibi $Z$, $V(L_1, \dots, L_r)$'nin bir $p$ noktasını içerir. $\mathcal{O}_{Z', p}/(l_i) = \mathcal{O}_{X, p}/(l_1, \dots, l_i)$ halkası bir tamlık bölgesidir. @eq:bzt-cone-ring gereğince $S/(I(Z') + (L_i))$'nin $I(p)$'deki yerelleştirmesi de bir tamlık bölgesidir. Demek ki $I(Z)$'deki yerelleştirmesi bir cisimdir ve $i_Z(Z', L_i) = 1$'dir. Ayrıca $p$ yalnızca $Z'$'nün içinde olduğundan $Z$, $X_{i - 1}$'in başka hiçbir bileşeninin içinde değildir. Demek ki $X_i$'nin bileşenleri, her biri bir kez olmak üzere, $Z' \cap V(L_i)$ kümelerinin bileşenleridir ve derecelerinin toplamı $\sum_{Z'} \deg Z' = \deg X$'tir.

$i = r$ için bileşenler, derecesi $1$ olan noktalardır. Demek ki bunlardan $\deg X$ tane vardır.
:::

Burulmuş kübik, $\sum a_ix_i = 0$ düzlemiyle $a_0s^3 + a_1s^2t + a_2st^2 + a_3t^3 = 0$ olan noktalarda kesişir. İki değişkenli kübik formun katlı bir çarpanı olmadıkça bunlar üç noktadır.

::: check chk:bzt-degree
1. İndirgenemez bir $X \subset \mathbb{P}^3$ eğrisi için $P_X(m) = 4m$'dir. Boyutu ve derecesi nedir? Genel bir düzlemle kaç ortak noktası vardır?
2. $X \subset \mathbb{P}^3$ pürüzsüz bir kuadrik yüzey ve $H$ onu iki doğruda kesen bir düzlem olsun. @thm:bzt-hypersurface teoremini $X$ ve $H$ için kontrol edin.
3. $x_0 = x_3$ düzlemi burulmuş kübikle kaç noktada kesişir? Karakteristik $3$'teki yanıt neden @prop:bzt-linear-section ile çelişmez?
:::
