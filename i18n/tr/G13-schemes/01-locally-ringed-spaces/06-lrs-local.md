---
title: "Yerel halkalı uzaylar"
source: content/G13-schemes/01-locally-ringed-spaces/06-lrs-local.md
source_hash: "04987eb3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Değerler yalnız bir maksimal ideal gerektirir

Genel bir halkalı uzayın sapının birkaç maksimal ideali olabilir ya da hiç olmayabilir. Fonksiyonlu bir uzaydaki gibi yalnız bir tane isteriz.

A6'dan hatırlayın: değişmeli bir $A$ halkası, $A \ne 0$ olduğunda ve tersinir olmayan iki elemanın toplamı tersinir olmadığında bir [[local-ring|yerel halkadır]] (@def:flen-local-ring). O zaman tersinir olmayan elemanlar bir $\mathfrak{m}_A$ ideali oluşturur ve bu biricik maksimal idealdir (@prop:flen-local-ideal). Tersine, yalnız bir $\mathfrak{m}$ maksimal ideali olan bir halka yereldir, çünkü tersinir olmayan her eleman bir maksimal idealin (@cor:rquo-nonunit-maximal), dolayısıyla $\mathfrak{m}$'nin içindedir.

::: definition def:lrs-local-hom (Yerel homomorfizma)
$A$ ve $B$, maksimal idealleri $\mathfrak{m}_A$ ve $\mathfrak{m}_B$ olan yerel halkalar olsun. Bir $\varphi : A \to B$ halka homomorfizmasına, $\varphi(\mathfrak{m}_A) \subseteq \mathfrak{m}_B$ ise **yerel halkaların yerel homomorfizması** (local homomorphism of local rings) denir.
:::

::: lean def:lrs-local-hom
:::

::: lemma lem:lrs-local-hom (Koşulun üç biçimi)
Yerel halkaların bir $\varphi : A \to B$ homomorfizması için aşağıdakiler denktir.

1. $\varphi$ yereldir.
2. $\varphi^{-1}(\mathfrak{m}_B) = \mathfrak{m}_A$'dır.
3. $\varphi(a)$, $B$'nin bir tersinir elemanı ise $a$, $A$'nın bir tersinir elemanıdır.

Bu durumda $\varphi$, cisimlerin bir $A/\mathfrak{m}_A \to B/\mathfrak{m}_B$ homomorfizmasını indükler.
:::

::: proof
Tersinir elemanlar her halka homomorfizmasında tersinir elemanlara gider, dolayısıyla $\varphi^{-1}(\mathfrak{m}_B)$ hiçbir tersinir eleman içermez ve $\varphi^{-1}(\mathfrak{m}_B) \subseteq \mathfrak{m}_A$'dır. 1. koşul öteki kapsamadır, dolayısıyla 1. ve 2. koşullar denktir. Bu kapsama, tersinir olmayan bir $a$'nın $\varphi(a)$ görüntüsünün tersinir olmadığını söyler; bu, 3. koşuldur. Son iddia $\varphi(\mathfrak{m}_A) \subseteq \mathfrak{m}_B$'den çıkar.
:::

::: lean lem:lrs-local-hom
:::

$\mathbb{Z}_{(p)} \to \mathbb{Q}$ içermesi yerel değildir, çünkü $p$ tersinir olur. $\mathbb{Z}_{(p)} \to \mathbb{F}_p$ indirgemesi yereldir.

::: definition def:lrs-locally-ringed (Yerel halkalı uzay)
Bir **yerel halkalı uzay** (locally ringed space), her $x \in X$ için $\mathcal{O}_{X,x}$ sapı bir yerel halka olan bir $(X, \mathcal{O}_X)$ halkalı uzayıdır. Onun maksimal ideali için $\mathfrak{m}_x$, kalan sınıfı cismi için $\kappa(x) = \mathcal{O}_{X,x}/\mathfrak{m}_x$ yazarız. Bir $h \in \mathcal{O}_X(U)$ fonksiyonu ve $x \in U$ için $h(x) \in \kappa(x)$ *değeri*, $h_x$ filizinin sınıfıdır.

*Yerel halkalı uzayların bir morfizması*, her $x \in X$ için $f^\flat_x : \mathcal{O}_{Y,f(x)} \to \mathcal{O}_{X,x}$'i yerel bir homomorfizma olan, halkalı uzayların bir $(f, f^\flat) : X \to Y$ morfizmasıdır.
:::

::: lean def:lrs-locally-ringed
:::

Yerel halkalı bir uzayın hiçbir sapı sıfır halkası değildir. Demek ki boş olmayan her $U$ açık kümesi için $\mathcal{O}_X(U)$'da $1 \ne 0$'dır. $\mathcal{O}_X(\varnothing)$ halkası sıfırdır, ama boş kümenin hiç sapı yoktur. Demek ki boş uzay da bir yerel halkalı uzaydır.

Yerel homomorfizmaların bir bileşkesi yereldir (@exr:lrs-local-compose), dolayısıyla yerel halkalı uzaylar bir kategori oluşturur. Bunların ikisi arasındaki bir halkalı uzay izomorfizması bu kategoride bir morfizmadır, çünkü yerel halkaların bir izomorfizması yereldir.

## Koşulun anlamı

::: proposition prop:lrs-vanish (Sıfırlar sıfırlara geri çekilir) {lean="none: the proof is long and is left to a later pass"}
$f : X \to Y$ halkalı uzayların bir morfizması, $X$ ve $Y$ yerel halkalı uzaylar olsun. Aşağıdakiler denktir.

1. $f$, yerel halkalı uzayların bir morfizmasıdır.
2. Her açık $V \subseteq Y$, her $h \in \mathcal{O}_Y(V)$ ve $h(f(x)) = 0$ olan her $x \in f^{-1}(V)$ için $f^\flat(h)$ fonksiyonunun $x$'teki değeri $0$'dır.

Bu durumda, bütün $h$'ler için $h(f(x))$'i $f^\flat(h)(x)$'e gönderen bir $\kappa(f(x)) \to \kappa(x)$ cisim homomorfizması vardır. Demek ki $h(f(x)) = 0$ olması, ancak ve ancak $f^\flat(h)(x) = 0$ ise doğrudur.
:::

::: proof
$h$'nin $f(x)$'teki değeri, ancak ve ancak $h_{f(x)}$ filizi $\mathfrak{m}_{f(x)}$'te ise $0$'dır. @eq:lrs-stalk-ring gereğince $f^\flat(h)$'nin $x$'teki filizi $f^\flat_x(h_{f(x)})$'tir. $\mathcal{O}_{Y,f(x)}$'in her elemanı bir $h_{f(x)}$ filizidir. Demek ki 2. koşul, bütün $x$'ler için $f^\flat_x$'in $\mathfrak{m}_{f(x)}$'i $\mathfrak{m}_x$'in içine gönderdiğini söyler ve bu, 1. koşuldur. Cisimlerin homomorfizması @lem:lrs-local-hom içindekidir ve birebirdir.
:::

## Üç örnek

::: example ex:lrs-continuous (Sürekli fonksiyonlar)
$h$, bir $X$ topolojik uzayının bir $x$ noktasının yakınında sürekli bir gerçek fonksiyon olsun. $h(x) \ne 0$ ise $h$'nin $x$ çevresindeki bir açık küme üzerinde sıfırı yoktur ve $1/h$ orada süreklidir. Demek ki $h_x$ tersinirdir. $h(x) = 0$ ise $h_x$ tersinir değildir. Demek ki tersinir olmayan elemanlar, $\mathcal{C}_{X,x} \to \mathbb{R}$, $h_x \mapsto h(x)$ halka homomorfizmasının çekirdeğidir. Bu yüzden $\mathcal{C}_{X,x}$ bir yerel halkadır, $\mathfrak{m}_x$ bu çekirdektir ve $\kappa(x) = \mathbb{R}$'dir.

Demek ki $(X, \mathcal{C}_X)$ bir yerel halkalı uzaydır ve soyut $h(x) \in \kappa(x)$ değeri alışılmış değerdir. Sürekli bir $f : X \to Y$ için, $f^\flat(h) = h \circ f$ olan morfizma @prop:lrs-vanish önermesinin 2. koşulunu sağlar. Aynı yolla, @prop:lrs-functions önermesinden önceki açıklamalar gereğince, G7'nin bir fonksiyonlu uzayı $\kappa(x) = k$ olan bir yerel halkalı uzaydır.
:::

::: example ex:lrs-not-local (Yerel olmayan bir morfizma)
$R$, kesirler cismi $K$ olan bir ayrık değerleme halkası ve $X = \{s, \eta\}$, $R \to K$ içermesiyle birlikte @ex:lrs-two-point uzayı olsun. $R$ ve $K$ sapları yerel halkalardır, dolayısıyla $X$, $\kappa(s) = R/\mathfrak{m}_R$ ve $\kappa(\eta) = K$ olan bir yerel halkalı uzaydır. $T = (\{\ast\}, K)$ olsun. @ex:lrs-map-from-point gereğince halkalı uzayların bir $T \to X$ morfizması, $X$'in bir noktası ile o noktanın sapından $K$'ye giden bir homomorfizmadır. Bunlardan ikisini karşılaştırırız (@fig:lrs-local).

1. *Açık noktaya.* $\ast$'ı, $K \to K$ birim dönüşümüyle, $\eta$'ya gönderin. Bu homomorfizma yereldir. $X$ üzerindeki bir fonksiyon bir $a \in R$ elemanıdır ve $a \in K$'ye geri çekilir.
2. *Kapalı noktaya.* $\ast$'ı, $R \to K$ içermesiyle, $s$'ye gönderin. Bu, halkalı uzayların bir morfizmasıdır. Ama $\mathfrak{m}_R$'nin bir $\pi$ üreteci $K$'de tersinirdir, dolayısıyla içerme yerel değildir. $\pi$ fonksiyonunun $s$'deki değeri $0$'dır, geri çekmesinin değeri ise $\pi \ne 0$'dır.

Global fonksiyonlar üzerinde iki morfizma da aynı $R \to K$ homomorfizmasını verir. Saplar üzerindeki koşul ikincisini dışlar ve Bölüm 2 buna gereksinim duyar.
:::

::: figure fig:lrs-local {fig=g13-lrs-local width=0.95}
$K$ cismini taşıyan bir noktadan halkalı uzayların iki morfizması. Solda: nokta, $K$'nin birim dönüşümüyle $\eta$'ya gider. Sağda: nokta $s$'ye gider ve $R$'nin $K$ içine içermesi, tersinir olmayan $\pi$'yi bir tersinir elemana gönderir. Yalnızca soldaki, yerel halkalı uzayların bir morfizmasıdır. İçi boş bir daire bir açık noktadır.
:::

::: example ex:lrs-tangent (Çift katlı noktadan çıkan bir dönüşüm bir teğet yöndür)
$P = (\{\ast\}, k[\varepsilon])$ olsun. $a \ne 0$ olan bir $a + b\varepsilon$ elemanının tersi $a^{-1} - a^{-2}b\varepsilon$'dur ve $b\varepsilon$ elemanlarının karesi $0$'dır. Demek ki $k[\varepsilon]$, maksimal ideali $(\varepsilon)$ ve kalan sınıfı cismi $k$ olan bir yerel halkadır ve $P$ bir yerel halkalı uzaydır.

$k$ cebirsel kapalı ve $Y$, regüler fonksiyonlarıyla birlikte G7'nin $\mathbb{A}^1$ afin doğrusu olsun. Onun $a$'daki sapı, $t$'nin polinomlarının, $h(a) \ne 0$ olan $g/h$ kesirlerinin halkasıdır. Yerel halkalı uzayların $k$-doğrusal $P \to Y$ morfizmalarını arıyoruz. $\ast \mapsto a$ olsun. $t - a$ fonksiyonu $a$'da sıfır olur, dolayısıyla @prop:lrs-vanish gereğince geri çekmesinin değeri $0$'dır. Bu yüzden bir $b \in k$ için $t \mapsto a + b\varepsilon$'dur ve @eq:lrs-derivative içindeki gibi bir $g$ polinomu şuna gider:
$$ g(a + b\varepsilon) = g(a) + b \, g'(a) \, \varepsilon . $$
Her $b$ için bu, sapa yalnız bir biçimde genişler, çünkü $h(a) \ne 0$ olan her $h$ bir tersinir elemana gider. Demek ki $k$-doğrusal $P \to \mathbb{A}^1$ morfizmaları, bir nokta ile o noktadaki bir teğet vektörün $(a, b)$ ikilileridir.
:::

::: check chk:lrs-local
1. Yalnız bir noktası olan şu halkalı uzaylardan hangileri yerel halkalıdır: $\mathbb{Z}$, $\mathbb{Z}/8$, $\mathbb{Z}/6$, $k[\varepsilon]$ halkaları, sıfır halkası?
2. $k \to k[\varepsilon]$ içermesi yerel midir? $k[\varepsilon] \to k$ homomorfizması yerel midir?
3. @ex:lrs-not-local örneğinde $\ast \mapsto s$ olsun ve nokta üzerindeki $R/\mathfrak{m}_R$ cismiyle birlikte, içermenin yerini $R \to R/\mathfrak{m}_R$ homomorfizması alsın. Bu, yerel halkalı uzayların bir morfizması mıdır?
:::
