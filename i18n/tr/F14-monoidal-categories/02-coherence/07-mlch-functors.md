---
title: Funktörler için tutarlılık
source: content/F14-monoidal-categories/02-coherence/07-mlch-functors.md
source_hash: "3b8bdc0c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$F$ bir monoidal funktör, $X$, $Y$, $Z$ de üç nesne olsun. $F(X) \otimes F(Y) \otimes F(Z)$ nesnesinden $F(X \otimes Y \otimes Z)$ nesnesine kaç dönüşüm kurabiliriz? Önce $X$ ile $Y$'yi ya da önce $Y$ ile $Z$'yi birleştirebiliriz. Ayrıca $\varphi_0$ ile birimler ekleyip onları yeniden kaldırabiliriz. Bütün bu yollar aynı sonucu verir mi?

## Yinelenmiş yapı dönüşümü

Bir $(F, \varphi, \varphi_0) \colon \mathcal{C} \to \mathcal{D}$ gevşek monoidal funktörüyle çalışıyoruz. $X_s$, $s \in S$ için $\mathcal{C}$'nin nesneleri olsun ve $F X$, $\mathcal{D}$'nin $F(X_s)$ nesnelerinin ailesi olsun. Bir $v$ sözcüğü için $\mathcal{C}$'nin $v(X)$ nesnesi ve $\mathcal{D}$'nin $v(F X)$ nesnesi vardır. $v = (a \otimes b) \otimes I$ için bunlar $(X_a \otimes X_b) \otimes I$ ve $(F(X_a) \otimes F(X_b)) \otimes I$ nesneleridir. *Standart dönüşüm* $\varphi_v \colon v(FX) \to F(v(X))$, @thm:mlch-coherence ispatındaki gibi, özyinelemeyle şöyle tanımlanır:
$$ \varphi_s = 1 , \qquad \varphi_I = \varphi_0 , \qquad \varphi_{v \otimes w} = \varphi_{v(X), w(X)} \circ (\varphi_v \otimes \varphi_w) . $$ {#eq:mlch-standard-map}

Başka hangi dönüşümler kurulabilir? $\mathcal{D}$'nin $F(X \otimes Y) \otimes (F(Z) \otimes I)$ gibi nesnelerini ele alalım. Böyle bir nesne, harflerinin hepsi birbirinden farklı olan bir $u$ sözcüğü ve $u$'nun her $t$ harfi için bir $w_t$ sözcüğü ile verilir: $t$'nin yerine $F(w_t(X))$ koyarız. Buna bir *karma sözcük* $P$ deriz. $F(w_t(X))$ yerine $w_t(FX)$ alırsak, $S$'nin harfleriyle yazılmış, $F$ içermeyen bir sözcük elde ederiz; bu, $P$'nin *açılımı* $P^\circ$ olur. $P = F(X \otimes Y) \otimes (F(Z) \otimes I)$ örneğinde açılım $(x \otimes y) \otimes (z \otimes I)$ sözcüğüdür. Bir $P \to Q$ *adımı*, aşağıdaki dönüşümlerden birinin birim morfizmalarla tensör çarpımıdır:

- $\mathcal{D}$'nin bir $\alpha$, $\lambda$ ya da $\rho$ dönüşümü veya bir tersi;
- bir çarpanın içinde bir $F(g(X))$ dönüşümü; burada $g$ bir formel morfizmadır;
- bir $\varphi \colon F(v(X)) \otimes F(w(X)) \to F((v \otimes w)(X))$ dönüşümü ya da $\varphi_0 \colon I \to F(I)$ dönüşümü.

::: theorem thm:mlch-iterated (Bir monoidal funktör için tutarlılık)
$(F, \varphi, \varphi_0) \colon \mathcal{C} \to \mathcal{D}$ bir gevşek monoidal funktör olsun ve $X_s$, $s \in S$ için $\mathcal{C}$'nin nesneleri olsun.

1. $S$ üzerindeki her $f \colon v \to w$ formel morfizması için
$$ F(f(X)) \circ \varphi_v = \varphi_w \circ f(FX) . $$ {#eq:mlch-iterated}
2. $v$ ve $w$ aynı yalın sözcüğe sahip sözcükler, $c \colon v \to w$ de formel morfizma olsun. O zaman $v(FX)$ nesnesinden $F(w(X))$ nesnesine giden adımların her bileşkesi $\varphi_w \circ c(FX)$ dönüşümüne eşittir. Özel olarak böyle herhangi iki bileşke eşittir.

$F$ güçlü ise, $\varphi$ ve $\varphi_0$ dönüşümlerinin terslerine adım olarak izin verdiğimizde de madde 2 geçerlidir.
:::

::: proof
*Madde 1.* İspat, birim morfizmanın yerine $f(FX)$ konularak, @eq:mlch-claim iddiasının ispatıdır. $f = \alpha_{u, v, w}$ için eşitlik, @def:mcc-monoidal-functor içindeki birinci eşitliğin $u(X)$, $v(X)$ ve $w(X)$ nesneleri için yazılıp $(\varphi_u \otimes \varphi_v) \otimes \varphi_w$ ile bileşkesi alınmış hâlidir. Burada $\alpha$'nın $\mathcal{D}$'deki doğallığı, $\varphi_u$, $\varphi_v$, $\varphi_w$ dönüşümlerinin üçünü $\alpha$'nın öbür yanına geçirir. $f = \lambda_v$ için
$$ F(\lambda) \circ \varphi_{I \otimes v} = F(\lambda) \circ \varphi_{I, v(X)} \circ (\varphi_0 \otimes 1) \circ (1_I \otimes \varphi_v) = \lambda \circ (1_I \otimes \varphi_v) = \varphi_v \circ \lambda , $$
eşitlikleri, @def:mcc-monoidal-functor içindeki ikinci eşitlik ve $\lambda$'nın doğallığı gereğince geçerlidir. $\rho_v$ dönüşümü benzerdir. @eq:mlch-iterated eşitliği $f$ için geçerliyse, $f^{-1}$ için de elde etmek üzere soldan $F(f(X))^{-1}$ ile, sağdan $f(FX)^{-1}$ ile bileşkesini alın. Burada $\varphi$'nin hiçbir tersi ortaya çıkmaz. Bir bileşke için, eşitliği iki parçanın her birine uygulayın. $f \otimes f'$ için $\varphi$'nin doğallığını ve yer değiştirme yasasını kullanın.

*Madde 2.* $u$ ve $w_t$ sözcükleriyle verilen bir $P$ karma sözcüğü için $\varphi_P \colon P^\circ(FX) \to P$, $\varphi_{w_t}$ dönüşümlerinin $u$'nun parantezleriyle alınan tensör çarpımı olsun. İddiamız şudur: her $h \colon P \to Q$ adımı için, aşağıdaki eşitliği sağlayan bir $h^\circ \colon P^\circ \to Q^\circ$ formel morfizması vardır:
$$ h \circ \varphi_P = \varphi_Q \circ h^\circ(FX) . $$ {#eq:mlch-step}
$\mathcal{D}$'nin bir $\alpha$, $\lambda$, $\rho$ dönüşümü ya da bir tersi için bu, $h^\circ$ olarak açılımlar üzerindeki aynı dönüşüm alındığında, doğallıktır. $F(g(X))$ için bu, $h^\circ = g$ ile madde 1'dir. $\varphi$ ve $\varphi_0$ için bu, @eq:mlch-standard-map tanımıdır ve $h^\circ$ bir birim morfizmadır. $h$'nin birim morfizmalarla tensör çarpımı alınırsa, $h^\circ$ için de aynısı yapılır.

@eq:mlch-step özelliği bileşkelere geçer. Öyleyse $h$, $P = v(FX)$ nesnesinden $Q = F(w(X))$ nesnesine giden adımların bir bileşkesi olsun. Burada $\varphi_P = 1$ ve $\varphi_Q = \varphi_w$ olduğundan, bir $h^\circ \colon v \to w$ formel morfizması ile $h = \varphi_w \circ h^\circ(FX)$ elde ederiz. @thm:mlch-coherence gereğince yalnız bir formel morfizma vardır: $h^\circ = c$. $F$ güçlü ise bütün $\varphi_P$ dönüşümleri izomorfizmadır ve @eq:mlch-step özelliğini taşıyan bir $h$ adımının aynı özelliği taşıyan bir tersi vardır.
:::

Bütün parantezleri sağda olan ve birim içermeyen bir $v$ sözcüğü için bir standart dönüşüm elde ederiz:
$$ F(X_1) \otimes F(X_2) \otimes \dots \otimes F(X_n) \to F(X_1 \otimes X_2 \otimes \dots \otimes X_n) , $$
$n = 0$ için ise bu dönüşüm $\varphi_0$'dır. Serbest vektör uzayı funktörü için bu dönüşüm $e_{x_1} \otimes \dots \otimes e_{x_n}$ elemanını $e_{(x_1, \dots, x_n)}$ elemanına gönderir. Gevşek bir funktör öbür yönde, yani çarpımın $F$ altındaki görüntüsünden çarpanlara, dönüşüm vermez. Epstein, simetrisi olan kategoriler için bu türden bir teorem ispatladı [@epstein1966b].

## Katı bir funktör

@thm:mlch-strictification gereğince bir monoidal kategorinin yerine katı bir monoidal kategori koyabiliriz. Güçlü bir monoidal funktörün yerine de katı bir funktör koyabilir miyiz? $\mathcal{E}(\mathcal{C})$ inşası işe yaramaz: bir $F \colon \mathcal{C} \to \mathcal{D}$ funktörü, $\mathcal{C}$'nin bir endofunktörünü $\mathcal{D}$'nin bir endofunktörüne göndermez. Nesneleri sonlu diziler olan başka bir katılaştırma kullanırız.

::: proposition prop:mlch-strict-functor (Bir funktörün katılaştırılması)
$(F, \varphi, \varphi_0) \colon \mathcal{C} \to \mathcal{D}$ bir güçlü monoidal funktör olsun. Öyle $\mathcal{C}'$ ve $\mathcal{D}'$ katı monoidal kategorileri, $E \colon \mathcal{C} \to \mathcal{C}'$ ve $E' \colon \mathcal{D} \to \mathcal{D}'$ monoidal denklikleri ve bir $G \colon \mathcal{C}' \to \mathcal{D}'$ katı monoidal funktörü vardır ki monoidal funktörler olarak $G \circ E = E' \circ F$ olur.
:::

::: proof
*$\mathcal{C}'$ kategorisi.* Bir nesne, $n \ge 0$ olmak üzere, $\mathcal{C}$'nin nesnelerinden oluşan sonlu bir $\mathbf{X} = (X_1, \dots, X_n)$ dizisidir. $[\mathbf{X}] = X_1 \otimes (X_2 \otimes (\cdots \otimes X_n))$ bütün parantezleri sağda olan çarpım ve $[()] = I$ olsun. Bir $\mathbf{X} \to \mathbf{Y}$ morfizması, $\mathcal{C}$'nin bir $[\mathbf{X}] \to [\mathbf{Y}]$ morfizmasıdır. $\mathbf{X} \otimes \mathbf{Y}$ çarpımı, uç uca eklenmiş $(X_1, \dots, X_n, Y_1, \dots, Y_m)$ dizisidir. @thm:mlch-coherence gereğince tek bir formel izomorfizma vardır:
$$ c_{\mathbf{X}, \mathbf{Y}} \colon [\mathbf{X}] \otimes [\mathbf{Y}] \to [\mathbf{X} \otimes \mathbf{Y}] , $$
burada, bazı nesneler eşit olsa bile, iki dizinin her yeri için ayrı bir harf kullanırız. $f \colon \mathbf{X} \to \mathbf{X}'$ ve $g \colon \mathbf{Y} \to \mathbf{Y}'$ morfizmaları için şöyle tanımlayalım:
$$ f \otimes' g = c_{\mathbf{X}', \mathbf{Y}'} \circ (f \otimes g) \circ c_{\mathbf{X}, \mathbf{Y}}^{-1} . $$ {#eq:mlch-word-product}
Bu bir funktördür, çünkü $\otimes$ bir funktördür. Nesnelerin çarpımı katı biçimde birleşmelidir ve $()$ katı bir birimdir.

$f$, $g$ ve $h$ morfizmaları için $(f \otimes' g) \otimes' h$ ile $f \otimes' (g \otimes' h)$ morfizmalarını karşılaştırırız. @eq:mlch-word-product gereğince birincisi $d' \circ ((f \otimes g) \otimes h) \circ d^{-1}$ morfizmasıdır; burada $d \colon ([\mathbf{X}] \otimes [\mathbf{Y}]) \otimes [\mathbf{Z}] \to [\mathbf{X} \otimes \mathbf{Y} \otimes \mathbf{Z}]$ formeldir ve $d'$ hedefler için aynı dönüşümdür. İkincisi, öbür parantezlemeden gelen $e$ ve $e'$ formel dönüşümleriyle $e' \circ (f \otimes (g \otimes h)) \circ e^{-1}$ morfizmasıdır. Tutarlılık $d = e \circ \alpha$ ve $d' = e' \circ \alpha$ olduğunu söyler. Demek ki $\alpha$'nın doğallığı gereğince ikisi eşittir. $c_{(), \mathbf{X}} = \lambda$ ve $c_{\mathbf{X}, ()} = \rho$ olduğundan, $\lambda$ ve $\rho$'nun doğallığı $1_{()} \otimes' f = f = f \otimes' 1_{()}$ verir. Öyleyse $\mathcal{C}'$ bir katı monoidal kategoridir.

*$E$ funktörü.* $E(X) = (X)$, yani tek terimli dizi, ve $E(f) = f$ olsun. $(X, Y) \to (X \otimes Y)$ ve $() \to (I)$, $\mathcal{C}'$ kategorisinin $X \otimes Y$ ve $I$ nesnelerinin birim morfizmalarıyla verilen morfizmaları olsun. Bunlar doğal izomorfizmalardır. @def:mcc-monoidal-functor içindeki eşitliklerin $E$ için yazılan hâllerinde bütün dönüşümler, her çarpan için bir harf içeren sözcükler arasındaki, $\mathcal{C}$'nin formel morfizmalarıdır. Öyleyse bu eşitlikler @cor:mlch-diagrams gereğince geçerlidir. $E$ funktörü, morfizmaların tanımı gereğince tam ve sadıktır. Her $\mathbf{X}$, $[\mathbf{X}]$ nesnesinin birim morfizması aracılığıyla $E([\mathbf{X}])$ nesnesine izomorftur. Öyleyse $E$ bir monoidal denkliktir. $\mathcal{D}'$ kategorisi ve $E'$ funktörü $\mathcal{D}$'den aynı yolla kurulur.

*$G$ funktörü.* $G(X_1, \dots, X_n) = (F(X_1), \dots, F(X_n))$ olsun. $\varphi_{\mathbf{X}} \colon [F\mathbf{X}] \to F([\mathbf{X}])$, bütün parantezleri sağda olan sözcük için @eq:mlch-standard-map ile verilen standart dönüşüm olsun. $F$ güçlü olduğundan bu bir izomorfizmadır. $f \colon \mathbf{X} \to \mathbf{Y}$ için şöyle tanımlayalım:
$$ G(f) = \varphi_{\mathbf{Y}}^{-1} \circ F(f) \circ \varphi_{\mathbf{X}} \colon [F\mathbf{X}] \to [F\mathbf{Y}] . $$
Bu bir funktördür ve nesneler üzerinde $()$ nesnesini ve çarpımı korur. Morfizmaların çarpımı için @thm:mlch-iterated içindeki madde 1'e, $c_{\mathbf{X}, \mathbf{Y}}$ formel morfizması için ihtiyacımız vardır:
$$ F(c_{\mathbf{X}, \mathbf{Y}}) \circ \varphi_{[\mathbf{X}], [\mathbf{Y}]} \circ (\varphi_{\mathbf{X}} \otimes \varphi_{\mathbf{Y}}) = \varphi_{\mathbf{X} \otimes \mathbf{Y}} \circ c_{F\mathbf{X}, F\mathbf{Y}} . $$
Bunu $f$ ve $g$'nin kaynakları için ve hedefleri için, ikisinin arasında da $\varphi$'nin doğallığını kullanırız:
$$ \begin{aligned} \varphi_{\mathbf{X}' \otimes \mathbf{Y}'} \circ (G(f) \otimes' G(g)) &= \varphi_{\mathbf{X}' \otimes \mathbf{Y}'} \circ c_{F\mathbf{X}', F\mathbf{Y}'} \circ (G(f) \otimes G(g)) \circ c_{F\mathbf{X}, F\mathbf{Y}}^{-1} \\ &= F(c_{\mathbf{X}', \mathbf{Y}'}) \circ \varphi_{[\mathbf{X}'], [\mathbf{Y}']} \circ (F(f) \otimes F(g)) \circ (\varphi_{\mathbf{X}} \otimes \varphi_{\mathbf{Y}}) \circ c_{F\mathbf{X}, F\mathbf{Y}}^{-1} \\ &= F(c_{\mathbf{X}', \mathbf{Y}'}) \circ F(f \otimes g) \circ F(c_{\mathbf{X}, \mathbf{Y}})^{-1} \circ \varphi_{\mathbf{X} \otimes \mathbf{Y}} = F(f \otimes' g) \circ \varphi_{\mathbf{X} \otimes \mathbf{Y}} . \end{aligned} $$
Öyleyse $G(f) \otimes' G(g) = G(f \otimes' g)$ olur ve $G$ bir katı monoidal funktördür.

*Kare.* Nesneler üzerinde $G(E(X)) = (F(X)) = E'(F(X))$ olur. Tek terimli bir dizi için standart dönüşüm birim morfizmadır, bu yüzden $G(E(f)) = F(f) = E'(F(f))$ olur. @prop:mnct-compose gereğince $G \circ E$ funktörünün yapısı, $X \otimes Y$ nesnesinin birim morfizmasına, bir $(X, Y) \to (X \otimes Y)$ morfizması olarak, $G$'nin uygulanmasıdır. Bu, $1^{-1} \circ F(1) \circ \varphi_{X, Y} = \varphi_{X, Y}$ morfizmasıdır. $E' \circ F$ funktörünün yapısı da $\varphi_{X, Y}$ dönüşümüdür. Birim için her ikisi de $\varphi_0$'dır.
:::

Karenin çevresindeki iki yol yalnızca izomorf değil, eşittir. Bunun bedeli büyük bir kategoridir: $(X, Y)$ dizisi $(X \otimes Y)$ dizisine izomorftur ama ona eşit değildir.

::: check chk:mlch-functors
1. $F$ gevşek olsun. $F(X) \otimes F(Y)$ nesnesinden $F(X \otimes Y)$ nesnesine giden adımların iki bileşkesini yazın: biri yalnızca $\varphi$ ile, öbürü çarpanların arasına bir birim ekleyerek.
2. $F$, bir monoidal funktör olarak görülen bir monoid homomorfizması olsun. Bir $M$ monoidi için $\mathcal{C}'$ nedir ve $G$ nedir?
:::
