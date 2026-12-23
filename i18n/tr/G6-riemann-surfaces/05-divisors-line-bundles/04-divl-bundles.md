---
title: "Holomorf doğru demetleri"
source: content/G6-riemann-surfaces/05-divisors-line-bundles/04-divl-bundles.md
source_hash: "28f6c399"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kompakt bir yüzey üzerinde bir fonksiyonun kutupları olmadan sıfırları olamaz. Bir doğru demetinin bir kesitinin olabilir. Bu kısım bir böleni bir doğru demetine çevirir; böylece $L(D)$'deki fonksiyonlar kutbu olmayan kesitler olur.

## Doğru demetleri ve kesitler

G4, pürüzsüz geçiş fonksiyonları olan gerçek vektör demetlerini tanımladı. Burada lifler karmaşık doğrulardır ve geçiş fonksiyonları holomorftur.

::: definition def:divl-line-bundle (Holomorf doğru demeti)
Bir $X$ Riemann yüzeyi üzerinde **holomorf doğru demeti** (holomorphic line bundle), her $L_p = \pi^{-1}(p)$ lifi boyutu $1$ olan bir karmaşık vektör uzayı olacak biçimde bir $\pi \colon L \to X$ dönüşümü olan bir $L$ kümesi, $X$'in bir $(U_i)$ açık örtüsü ve birebir örten $\Phi_i \colon \pi^{-1}(U_i) \to U_i \times \mathbb{C}$ dönüşümleridir. Her $\Phi_i$, $L_p$'yi doğrusal olarak $\{ p \} \times \mathbb{C}$ üzerine gönderir ve
$$ \Phi_i \circ \Phi_j^{-1}(p, v) = (p, g_{ij}(p) \, v) , \qquad p \in U_i \cap U_j , $$ {#eq:divl-transition}
eşitliği holomorf $g_{ij} \colon U_i \cap U_j \to \mathbb{C} \setminus \{ 0 \}$ fonksiyonlarıyla, yani geçiş fonksiyonlarıyla sağlanır.
:::

::: lean def:divl-line-bundle
:::

Bu, @def:vbd-transition tanımındaki uylaşımdır: $g_{ij}$, $U_j$ üzerindeki koordinattan $U_i$ üzerindeki koordinata gider (@fig:divl-transition). Geçiş fonksiyonları, ikincisi $U_i \cap U_j \cap U_k$ üzerinde olmak üzere, şu eşitlikleri sağlar:
$$ g_{ii} = 1 , \qquad g_{ij} \, g_{jk} = g_{ik} \quad \text{küme: } U_i \cap U_j \cap U_k . $$ {#eq:divl-cocycle}
Tersine, sıfırı olmayan ve @eq:divl-cocycle koşulunu sağlayan holomorf $g_{ij}$ fonksiyonları, @thm:vbd-cocycle teoreminin ispatındaki gibi $U_i \times \mathbb{C}$ kümelerini yapıştırarak bir doğru demeti tanımlar. $\mathbb{C} = \mathbb{R}^2$ ile bir holomorf doğru demeti aynı zamanda rankı $2$ olan pürüzsüz bir gerçek vektör demetidir.

::: figure fig:divl-transition {fig=g6-divl-transition width=0.85}
Örtünün iki $U_i$ ve $U_j$ kümesi ve şeritler olarak çizilmiş $U_i \times \mathbb{C}$ ve $U_j \times \mathbb{C}$ çarpımları. Kesişimin bir $p$ noktasının üzerinde, $L_p$'nin aynı elemanının sağdaki şeritteki koordinatı $s_j$, soldaki şeritteki koordinatı $s_i = g_{ij}(p) \, s_j$'dir.
:::

$L$'nin $X$ üzerindeki bir $s$ kesiti her $p$ için bir $s(p) \in L_p$ elemanı seçer. Koordinatlarda bu, $U_i$ üzerindeki $s_i$ fonksiyonlarının, $U_i \cap U_j$ üzerinde şunu sağlayan bir ailesidir:
$$ s_i = g_{ij} \, s_j \quad \text{küme: } U_i \cap U_j . $$ {#eq:divl-section}
Bütün $s_i$'ler holomorf ise kesit holomorftur. Meromorf bir kesit, @eq:divl-section eşitliğini sağlayan meromorf $s_i$ fonksiyonlarının bir ailesidir. $g_{ij}$'nin sıfırı ve kutbu olmadığından $\operatorname{ord}_p s = \operatorname{ord}_p s_i$, $i$'ye bağlı değildir. $X$ kompakt ise ve $s$, $0$ değilse, @prop:rsurf-identity, fonksiyonlar için olduğu gibi, $s$'nin sonlu sayıda sıfırı ve kutbu olduğunu gösterir. Demek ki bir $\operatorname{div} s = \sum_p (\operatorname{ord}_p s) \, p$ böleni vardır ve $s$ ancak ve ancak $\operatorname{div} s \geq 0$ ise holomorftur.

İki doğru demeti arasında, her lif üzerinde doğrusal olan ve koordinatlarda sıfırı olmayan holomorf fonksiyonlarla verilen birebir örten bir dönüşüm varsa bu demetler izomorftur. Ortak daha ince bir örtüye geçildikten sonra bu, şunu sağlayan holomorf $\lambda_i \colon U_i \to \mathbb{C} \setminus \{ 0 \}$ fonksiyonlarının var olduğunu söyler:
$$ g_{ij}' = \lambda_i \, g_{ij} \, \lambda_j^{-1} . $$ {#eq:divl-isomorphic}
O zaman $s_i' = \lambda_i s_i$, kesitleri mertebeleri aynı olan kesitlere taşır. $L \otimes M$ tensör çarpımının geçiş fonksiyonları, iki demetinkilerin çarpımı olan $g_{ij} h_{ij}$'dir ve $L^{-1}$ dual demetininkiler $1/g_{ij}$'dir. $X \times \mathbb{C}$ aşikâr demeti için $g_{ij} = 1$'dir ve kesitleri fonksiyonlardır. $\otimes$ ile izomorfizma sınıfları bir değişmeli grup oluşturur.

## Bir bölenin demeti

$D$, kompakt $X$ yüzeyi üzerinde bir bölen olsun. $D$'nin bir $U$ açık kümesi üzerindeki bir yerel denklemi, $U$ üzerinde, her $p \in U$ için $\operatorname{ord}_p f_U = D(p)$ olan meromorf bir $f_U \neq 0$ fonksiyonudur. $D \neq 0$ olan başka nokta içermeyen, $p$ merkezli bir harita diski üzerinde $z^{D(p)}$ böyle bir denklemdir. Demek ki $X$'in, $f_i$ yerel denklemleri olan $U_i$ açık kümelerinden oluşan bir örtüsü vardır.

::: definition def:divl-bundle-of-divisor (O(D) doğru demeti) {lean="none: Mathlib has no line bundle of a divisor on a Riemann surface"}
Bir örtünün $U_i$ kümeleri üzerinde $D$'nin $f_i$ yerel denklemleri için, geçiş fonksiyonları
$$ g_{ij} = \frac{f_i}{f_j} $$ {#eq:divl-bundle-of-divisor}
olan $O(D)$ doğru demetine $D$ **bölenin doğru demeti** (line bundle of a divisor) denir.
:::

$f_i/f_j$ oranının $U_i \cap U_j$ üzerinde her yerde mertebesi $0$'dır, dolayısıyla holomorftur ve sıfırı yoktur; @eq:divl-cocycle geçerlidir. Aynı örtü üzerindeki başka yerel denklemler, $\lambda_i$ holomorf ve sıfırsız olmak üzere $f_i' = \lambda_i f_i$'dir ve @eq:divl-isomorphic, demetin izomorfizma farkıyla aynı olduğunu gösterir. İki örtünün ortak daha ince bir örtüsü vardır. Demek ki $O(D)$'nin sınıfı yalnızca $D$'ye bağlıdır. Bölenler toplandığında yerel denklemler çarpılır, dolayısıyla $O(D) \otimes O(E) \cong O(D + E)$ ve $O(D)^{-1} \cong O(-D)$'dir.

::: theorem thm:divl-bundle-divisor (Bölenler ve demetleri) {lean="none: the statement uses the line bundle of a divisor, which Mathlib does not have"}
$D$ ve $E$, kompakt $X$ Riemann yüzeyi üzerinde bölenler olsun.

1. Meromorf bir $f$ fonksiyonunu $s_i = f f_i$ kesitine gönderen dönüşüm, $X$ üzerindeki meromorf fonksiyonlardan $O(D)$'nin meromorf kesitlerine bir doğrusal izomorfizmadır. $f \neq 0$ için kesitin böleni $\operatorname{div} f + D$'dir. Demek ki $O(D)$'nin holomorf kesitleri $L(D)$'ye karşılık gelir.
2. $X$ üzerindeki bir $L$ holomorf doğru demetinin sıfırdan farklı bir $s$ meromorf kesiti varsa $L \cong O(\operatorname{div} s)$'dir.
3. $O(D) \cong O(E)$ ancak ve ancak $D \sim E$ ise sağlanır.
:::

::: proof
1. $f f_i = (f_i/f_j) \, f f_j$'dir, dolayısıyla $s_i$'ler bir kesit oluşturur. Tersine, $(s_i)$ meromorf bir kesit olsun. O zaman $U_i \cap U_j$ üzerinde $s_i/f_i = s_j/f_j$'dir, dolayısıyla bu oranlar $X$ üzerinde tek bir meromorf $f$ fonksiyonu oluşturur. $p \in U_i$'de $s_i$'nin mertebesi $\operatorname{ord}_p f + D(p)$'dir. Demek ki $s$ ancak ve ancak $\operatorname{div} f + D \geq 0$ ya da $f = 0$ ise holomorftur.
2. $s$'nin koordinatları $s_i$ olsun. Tanım gereğince $s_i$, $\operatorname{div} s$'nin $U_i$ üzerindeki bir yerel denklemidir ve @eq:divl-section gereğince $g_{ij} = s_i/s_j$'dir. Bunlar $O(\operatorname{div} s)$'nin geçiş fonksiyonlarıdır.
3. İzomorf demetlerin meromorf kesitlerinin bölenleri aynıdır. Madde 1 gereğince $O(D)$ için bunlar $\operatorname{div} f + D$'lerdir, yani $D$'ye denk olan bölenlerdir. Demek ki $O(D) \cong O(E)$, $D \sim E$'yi gerektirir. Tersine, $D \sim E$ olsun. O zaman $E$, $O(D)$'nin bir kesitinin bölenidir ve madde 2 gereğince $O(D) \cong O(E)$'dir.
:::

$f = 1$ fonksiyonu, koordinatları $f_i$ ve böleni $D$ olan kesiti verir. Demek ki her bölen bir kesitin bölenidir ve her esas bölen aşikâr demetin bir kesitinin bölenidir. $X$ üzerindeki her holomorf doğru demeti bu yolla ortaya çıkar:

::: theorem thm:divl-meromorphic-section (Meromorf kesitler vardır) {lean="none: Mathlib has no theorem that each holomorphic line bundle on a compact surface has a meromorphic section"}
Kompakt bir Riemann yüzeyi üzerindeki her holomorf doğru demetinin $0$ olmayan bir meromorf kesiti vardır.
:::

Bu teoremi ispatlamıyoruz. İspat, bu kitabın bu noktaya kadar kurduğundan daha çok analiz gerektirir; Forster onu kendi kitabının Kısım 29'unda verir [@forster1981]. @thm:divl-bundle-divisor teoreminin 2. maddesiyle birlikte bu, $D \mapsto O(D)$'nin $\operatorname{Cl}(X)$'ten, $\otimes$ ile, $X$ üzerindeki doğru demetlerinin izomorfizma farkıyla grubuna bir izomorfizma olduğunu gösterir. O grup Picard grubudur. Teoreme ihtiyaç duyan az sayıdaki yeri belirtiriz. Bölüm 6-8 yalnızca bölenleri ve $O(D)$ demetlerini kullanır, dolayısıyla ona bağlı değildir.

## Kanonik demet

$(U_i, z_i)$, $X$'in bir atlasının haritaları olsun. $(1, 0)$ tipinde bir $\omega$ diferansiyeli $U_i$ üzerinde $s_i \, dz_i$'dir ve kesişimlerde $s_i = (dz_j/dz_i) \, s_j$'dir. $K_X$ **kanonik demet**i (canonical bundle), geçiş fonksiyonları şunlar olan doğru demetidir:
$$ g_{ij} = \frac{dz_j}{dz_i} . $$ {#eq:divl-canonical-bundle}
Bunlar holomorftur, sıfırları yoktur ve zincir kuralı @eq:divl-cocycle kuralıdır. $K_X$'in $p$'deki lifi, $p$'deki $(1, 0)$ tipinde kovektörlerin uzayıdır.

::: proposition prop:divl-canonical-bundle (Kanonik demetin kesitleri) {lean="none: the statement uses the line bundle of a divisor, which Mathlib does not have"}
$K_X$'in holomorf kesitleri $X$ üzerindeki holomorf diferansiyellerdir ve meromorf kesitleri meromorf diferansiyellerdir. $X$ kompakt ise ve sıfırdan farklı meromorf bir $\omega$ diferansiyeli için $K = \operatorname{div} \omega$ ise $K_X \cong O(K)$ ve $\dim \Omega(X) = l(K)$'dir.
:::

::: proof
Birinci cümle, holomorf ya da meromorf bir diferansiyelin @eq:divl-section ile yazılmış tanımıdır. $\omega$ kesitinin böleni $\operatorname{div} \omega = K$'dir, dolayısıyla @thm:divl-bundle-divisor teoreminin 2. maddesi gereğince $K_X \cong O(K)$'dir. Madde 1 gereğince holomorf kesitlerin boyutu $l(K)$'dir. Doğrudan, $f \mapsto f \omega$ bir $L(K) \to \Omega(X)$ izomorfizmasıdır.
:::

$y^2 = x^5 - 1$ üzerinde $K = 2 \infty$ alabiliriz ve $L(2 \infty)$'un tabanı $1, x$'tir. $\omega = dx/y$ ile bu, yine $\Omega(X)$'in $dx/y$, $x \, dx/y$ tabanını verir.

## Küre üzerindeki demetler

$\mathbb{P}^1$ üzerinde, $z$ haritasıyla $U_0 = \mathbb{C}$ ve $w = 1/z$ haritasıyla $U_1 = \mathbb{P}^1 \setminus \{ 0 \}$ olsun. $O(n \infty)$ için $O(n)$ yazarız. @prop:divl-sphere-classes gereğince $\mathbb{P}^1$ üzerindeki her $O(D)$, $n = \deg D$ olmak üzere $O(n)$'ye izomorftur. $n \infty$'un $f_0 = 1$ ve $f_1 = w^n$ yerel denklemleri şu geçiş fonksiyonunu verir:
$$ g_{10} = \frac{f_1}{f_0} = z^{-n} , \qquad s_1 = z^{-n} s_0 . $$ {#eq:divl-on}
$n \geq 0$ için holomorf kesitler, derecesi en çok $n$ olan $s_0(z)$ polinomlarıdır, çünkü $s_1 = w^n s_0(1/w)$, $w = 0$'da holomorf olmalıdır. $n < 0$ için yalnızca $0$ kesiti vardır.

::: example ex:divl-tautological (Totolojik demet O(-1)'dir)
$\mathbb{P}^1$'in noktaları $\mathbb{C}^2$'de $0$'dan geçen doğrulardır; burada $(t : 1)$, $t$ sayısıdır. Totolojik demetin $p$ noktasının üzerindeki lifi, $\ell_p \subset \mathbb{C}^2$ doğrusunun kendisidir. Bu, @def:vbd-tautological tanımının karmaşık biçimidir. $U_0$ üzerinde lifi $e_0(z) = (z, 1)$ vektörü, $U_1$ üzerinde $e_1 = (1, w)$ vektörü gerer. $e_0 = z \, e_1$ olduğundan bir $s_0 e_0 = s_1 e_1$ elemanının koordinatları $s_1 = z \, s_0$'ı sağlar. $n = -1$ ile @eq:divl-on gereğince demet $O(-1)$'dir. $s_0 = 1$, yani $z \mapsto (z, 1)$ kesitinin $\mathbb{C}$ üzerinde sıfırı yoktur. Öteki çatıda bu, $s_1 = z = 1/w$'dir, yani $\infty$'da basit bir kutuptur (@fig:divl-tautological). Holomorf bir kesit, holomorf bir $\mathbb{P}^1 \to \mathbb{C}^2$ dönüşümü, dolayısıyla sabit olurdu ve yalnızca $0$ vektörü bütün doğruların üzerindedir.

$\mathbb{C}^2$'nin $X$ ve $Y$ koordinatları her $\ell_p$ doğrusu üzerinde doğrusaldır, dolayısıyla $O(1)$ dual demetinin kesitleridir. $e_0$ üzerinde $z$ ve $1$ değerlerini alırlar ve bunlar $L(\infty)$'daki, derecesi en çok $1$ olan polinomlardır.
:::

::: figure fig:divl-tautological {fig=g6-divl-tautological width=0.62}
Totolojik demetin gerçek bir resmi: düzlemde $0$'dan geçen doğrular; her biri, $(X, Y)$ noktalarının $X/Y$ oranının üzerindeki liftir. $z \mapsto (z, 1)$ kesiti, bir doğrunun kesikli $Y = 1$ doğrusuyla kesiştiği noktayı işaretler. Kesitin sıfırı yoktur. Doğru, $\infty$'un üzerindeki lif olan yatay doğruya döndüğünde nokta sonsuza gider ve bu, kutuptur.
:::

::: example ex:divl-canonical-sphere (Kürenin kanonik demeti O(-2)'dir)
@eq:sdf-sphere-dz gereğince $dz = - dw/w^2$ diferansiyelinin $\infty$'da çift katlı bir kutbu vardır ve başka sıfırı ya da kutbu yoktur. Demek ki $K_{\mathbb{P}^1} \cong O(-2 \infty) = O(-2)$'dir. Koordinatlarda $g_{10} = dz/dw = - z^2$'dir ve bu, işaret farkıyla, $n = -2$ ile @eq:divl-on eşitliğidir. @eq:divl-isomorphic içindeki $\lambda_0 = 1$, $\lambda_1 = -1$ sabitleri işareti yok eder.
:::

::: check chk:divl-bundles
1. $\mathbb{P}^1$ üzerindeki $O([1])$'in, $U_0 = \mathbb{C}$, $U_1 = \mathbb{P}^1 \setminus \{ 1 \}$ örtüsü için yerel denklemlerini ve geçiş fonksiyonunu yazın. $L([1])$'deki hangi fonksiyon yalnızca $\infty$'da sıfır olan bir kesit verir?
2. $\mathbb{C}/\Lambda$'nın kanonik demetinin aşikâr olduğunu gösterin.
3. $L$, kompakt bir yüzey üzerinde sıfırdan farklı iki $s$ ve $t$ holomorf kesiti olan bir doğru demeti olsun. $\operatorname{div} s \sim \operatorname{div} t$ olduğunu gösterin.
:::
