---
title: Dual nesneler
source: content/F14-monoidal-categories/06-rigid-categories/02-rgpv-duals.md
source_hash: "d22cc7a3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Açılıştaki iki dönüşümü bir tanıma çeviriyoruz. Örgüsü olmayan bir kategoride $X^* \otimes X$ ve $X \otimes X^*$ farklı nesnelerdir, dolayısıyla dualin hangi yanda durduğunu söylemeliyiz. Bölüm 3'teki gibi $\alpha$, $\lambda$ ve $\rho$'yu yazmayız; @cor:mlch-diagrams buna izin verir.

## Sol ve sağ dualler

::: definition def:rgpv-dual (Dual nesne)
$X$, bir monoidal kategorinin bir nesnesi olsun. $X$'in bir *sol duali*, aşağıdaki eşitlikleri sağlayan
$$ \operatorname{ev}_X \colon X^* \otimes X \to I , \qquad \operatorname{coev}_X \colon I \to X \otimes X^* , $$
morfizmalarıyla, yani *değerlendirme* ve *kodeğerlendirme* ile birlikte bir $X^*$ nesnesidir:
$$ (1_X \otimes \operatorname{ev}_X) \circ (\operatorname{coev}_X \otimes 1_X) = 1_X , \qquad (\operatorname{ev}_X \otimes 1_{X^*}) \circ (1_{X^*} \otimes \operatorname{coev}_X) = 1_{X^*} . $$ {#eq:rgpv-zigzag}
$X$'in bir *sağ duali*, sol duali $X$ olan bir ${}^*X$ nesnesidir. Demek ki $X \otimes {}^*X \to I$ ve $I \to {}^*X \otimes X$ morfizmaları vardır. Bir sol ya da sağ duale **dual nesne** (dual object) denir; böyle bir duali olan nesne *duallenebilir*dir.
:::

@fig:rgpv-zigzag, @eq:rgpv-zigzag denklemlerini gösterir. Alttaki bir dönüş önce duali, üstteki bir dönüş önce nesneyi okur. $I$ birimi, birim morfizmalarla, kendisinin sol ve sağ dualidir.

::: pitfall pit:rgpv-sides (Yanların adları)
Kitaplar hangi yanın sol olduğu konusunda anlaşmaz. Mathlib bizim $X^*$'ımıza sağ dual der: `ExactPairing X Y` sınıfının $I \to X \otimes Y$ ve $Y \otimes X \to I$ dönüşümleri vardır ve o zaman $Y$, $X$'in sağ dualidir. Başka bir metindeki bir formülü kullanmadan önce oradaki değerlendirmenin kaynağına bakın.
:::

Bütün tensör çarpımlarının sırasını ters çevirirsek bir sol dual bir sağ dual olur. Demek ki aşağıda sol dualler hakkındaki her önermenin bir ayna görüntüsü vardır ve onu yeni bir ispat olmadan kullanırız.

## Bir ipi bükmek

::: theorem thm:rgpv-dual-adjunction (Bir dual iki eşleniklik verir)
$X$'in, bir $\mathcal{C}$ monoidal kategorisinde bir $X^*$ sol duali olsun. O zaman $- \otimes X$, $- \otimes X^*$'ın sol eşleniğidir ve $X^* \otimes -$, $X \otimes -$'nin sol eşleniğidir. Demek ki bütün $A$, $B$, $C$ ve $Z$ nesneleri için şu doğal birebir eşlemeler vardır:
$$ \operatorname{Hom}(A \otimes X, Z) \cong \operatorname{Hom}(A, Z \otimes X^*) , \qquad h \mapsto (h \otimes 1_{X^*}) \circ (1_A \otimes \operatorname{coev}_X) , $$ {#eq:rgpv-bend-right}
$$ \operatorname{Hom}(X^* \otimes B, C) \cong \operatorname{Hom}(B, X \otimes C) , \qquad h \mapsto (1_X \otimes h) \circ (\operatorname{coev}_X \otimes 1_B) . $$ {#eq:rgpv-bend-left}
Bunların tersleri $k \mapsto (1_Z \otimes \operatorname{ev}_X) \circ (k \otimes 1_X)$ ve $k \mapsto (\operatorname{ev}_X \otimes 1_C) \circ (1_{X^*} \otimes k)$'dir.
:::

::: proof
@thm:adj-unit-counit teoremini kullanırız. $L = - \otimes X$ ve $R = - \otimes X^*$ için $\eta_A = 1_A \otimes \operatorname{coev}_X \colon A \to A \otimes X \otimes X^*$ ve $\varepsilon_Z = 1_Z \otimes \operatorname{ev}_X \colon Z \otimes X^* \otimes X \to Z$ olsun. Yer değiştirme yasası gereğince bunlar doğaldır. Üçgen özdeşliklerinin iki bileşkesi şunlardır:
$$ \begin{aligned} \varepsilon_{A \otimes X} \circ (\eta_A \otimes 1_X) &= 1_A \otimes \bigl( (1_X \otimes \operatorname{ev}_X) (\operatorname{coev}_X \otimes 1_X) \bigr) , \\ (\varepsilon_Z \otimes 1_{X^*}) \circ \eta_{Z \otimes X^*} &= 1_Z \otimes \bigl( (\operatorname{ev}_X \otimes 1_{X^*}) (1_{X^*} \otimes \operatorname{coev}_X) \bigr) . \end{aligned} $$
@eq:rgpv-zigzag gereğince her ikisi de birim morfizmadır. $L = X^* \otimes -$ ve $R = X \otimes -$ için $\eta_B = \operatorname{coev}_X \otimes 1_B$ ve $\varepsilon_C = \operatorname{ev}_X \otimes 1_C$ olsun. Şimdi $\varepsilon L \circ L \eta$, @eq:rgpv-zigzag içindeki ikinci denklemin $1_B$ ile, $R \varepsilon \circ \eta R$ ise birincinin $1_C$ ile tensör çarpımıdır. @thm:adj-unit-counit teoreminin birebir eşlemeleri, iddia edilenlerdir.
:::

Sözle: kaynağın sağ ucundaki bir $X$ ipi dönüp hedefin sağ ucuna gidebilir ve orada $X^*$ olur. Sol uçta, kaynağın bir $X^*$ ipi, hedefin bir $X$ ipi olur. Bir sağ dual için ayna görüntüsü, $X \otimes -$'nin ${}^*X \otimes -$'nin sol eşleniği ve $- \otimes {}^*X$'in $- \otimes X$'in sol eşleniği olduğunu söyler.

::: proposition prop:rgpv-dual-unique (Dualler tektir)
$(X^*, \operatorname{ev}, \operatorname{coev})$ ve $(Y, \operatorname{ev}', \operatorname{coev}')$, $X$'in sol dualleri olsun. $\operatorname{ev}' \circ (u \otimes 1_X) = \operatorname{ev}$ olan tam olarak bir $u \colon X^* \to Y$ morfizması vardır. Bu bir izomorfizmadır ve $(1_X \otimes u) \circ \operatorname{coev} = \operatorname{coev}'$ olur.
:::

::: proof
$Y$ duali ve $Z = I$ için @eq:rgpv-bend-right gereğince $k \mapsto \operatorname{ev}' \circ (k \otimes 1_X)$ dönüşümü her $A$ için bir $\operatorname{Hom}(A, Y) \to \operatorname{Hom}(A \otimes X, I)$ birebir eşlemesidir. Demek ki iddia edildiği gibi tam olarak bir $u$ vardır. Aynı şekilde $\operatorname{ev} \circ (v \otimes 1_X) = \operatorname{ev}'$ olan tam olarak bir $v \colon Y \to X^*$ vardır. O zaman $\operatorname{ev}' \circ (u v \otimes 1_X) = \operatorname{ev}'$ olur, dolayısıyla $u v = 1_Y$ ve aynı argümanla $v u = 1_{X^*}$ elde edilir. Son iddia için, tersin formülü $u = (\operatorname{ev} \otimes 1_Y) \circ (1_{X^*} \otimes \operatorname{coev}')$ verir. Bunu $(1_X \otimes u) \circ \operatorname{coev}$ içine koyar ve $\operatorname{coev}'$'nü $\operatorname{coev}$'in üstüne taşırız:
$$ (1_X \otimes \operatorname{ev} \otimes 1_Y) \circ (\operatorname{coev} \otimes 1_X \otimes 1_Y) \circ \operatorname{coev}' = \operatorname{coev}' . $$
:::

Demek ki *tek* sol dual olarak $X^*$'dan söz edebiliriz. Bundan sonra, duali olan her nesne için, $I^* = I$ olacak şekilde, bir tane seçeriz.

## Eşler

Bir matrisin devriğinin, duallenebilir nesneler arasındaki her morfizma için bir benzeri vardır.

::: proposition prop:rgpv-mates (Bir morfizmanın eşi)
$X$, $Y$ ve $Z$'nin sol dualleri olsun. $f \colon X \to Y$ için şöyle tanımlayalım:
$$ f^* = (\operatorname{ev}_Y \otimes 1_{X^*}) \circ (1_{Y^*} \otimes f \otimes 1_{X^*}) \circ (1_{Y^*} \otimes \operatorname{coev}_X) \colon Y^* \to X^* . $$ {#eq:rgpv-mate}

1. Şunlar geçerlidir:
$$ \operatorname{ev}_X \circ (f^* \otimes 1_X) = \operatorname{ev}_Y \circ (1_{Y^*} \otimes f) , \qquad (1_Y \otimes f^*) \circ \operatorname{coev}_Y = (f \otimes 1_{X^*}) \circ \operatorname{coev}_X , $$ {#eq:rgpv-slide}
ve $f^*$, birinci eşitliği sağlayan tek morfizmadır.
2. $f \mapsto f^*$ dönüşümü bir $\operatorname{Hom}(X, Y) \to \operatorname{Hom}(Y^*, X^*)$ birebir eşlemesidir; $1_X^* = 1_{X^*}$ ve $g \colon Y \to Z$ için $(g f)^* = f^* g^*$ olur.
3. $Y^* \otimes X^*$ nesnesi, aşağıdaki morfizmalarla $X \otimes Y$'nin bir sol dualidir:
$$ \operatorname{ev}_{X \otimes Y} = \operatorname{ev}_Y \circ (1_{Y^*} \otimes \operatorname{ev}_X \otimes 1_Y) , \qquad \operatorname{coev}_{X \otimes Y} = (1_X \otimes \operatorname{coev}_Y \otimes 1_{X^*}) \circ \operatorname{coev}_X . $$ {#eq:rgpv-dual-tensor}
Bu duallerle, sol dualleri olan nesneler arasındaki $f \colon X \to X'$ ve $g \colon Y \to Y'$ morfizmaları için $(f \otimes g)^* = g^* \otimes f^*$ olur.
:::

$f^*$ morfizması $f$'nin *eşi*dir. Bir resimde $f$ kutusunu ipi üzerinde alır ve iki bükmeyle baş aşağı çeviririz (@fig:rgpv-mate). @eq:rgpv-slide eşitliği, bir kutunun bir dönüşten kayarak geçebileceğini ve öbür yanda eşine dönüştüğünü söyler.

::: figure fig:rgpv-mate {fig=f14-rgpv-mate width=0.95}
Eşler. Solda: $f \colon X \to Y$'nin eşi $f^* \colon Y^* \to X^*$. $Y^*$'ın ipi yukarıdan gelir, $\operatorname{ev}$'de yukarı döner, $f$ kutusundan yukarı geçer ve $\operatorname{coev}$'de aşağı döner. Sağda: $g f$'nin eşi $f^* g^*$'dır. $f$ ile $g$ arasındaki ipin iki dönüşü daha vardır ve bu ip çekilip düzleştirilebilir.
:::

::: proof
*Madde 1.* @thm:rgpv-dual-adjunction gereğince $k \mapsto \operatorname{ev}_X \circ (k \otimes 1_X)$, $\operatorname{Hom}(Y^*, X^*)$'dan $\operatorname{Hom}(Y^* \otimes X, I)$'ya, tersi $h \mapsto (h \otimes 1_{X^*}) \circ (1_{Y^*} \otimes \operatorname{coev}_X)$ olan bir birebir eşlemedir. @eq:rgpv-mate gereğince $f^*$, $h = \operatorname{ev}_Y \circ (1_{Y^*} \otimes f)$'nin bu ters altındaki görüntüsüdür. Demek ki birinci eşitliğin tek çözümüdür. İkinci eşitlik için @eq:rgpv-mate formülünü sol tarafa koyar ve $\operatorname{coev}_X$ ile $f$'yi $\operatorname{coev}_Y$'nin üstüne taşırız. Bu şunu verir:
$$ (1_Y \otimes \operatorname{ev}_Y \otimes 1_{X^*}) \circ (\operatorname{coev}_Y \otimes 1_Y \otimes 1_{X^*}) \circ (f \otimes 1_{X^*}) \circ \operatorname{coev}_X = (f \otimes 1_{X^*}) \circ \operatorname{coev}_X . $$

*Madde 2.* Dönüşüm, $f \mapsto \operatorname{ev}_Y \circ (1_{Y^*} \otimes f)$ ile madde 1'deki birebir eşlemenin bileşkesidir; birincisi, $Y^*$ duali için $B = X$ ve $C = I$ ile @eq:rgpv-bend-left eşlemesinin tersidir. $1_X$'in eşi ikinci zikzaktır. Bileşke için @eq:rgpv-slide içindeki birinci eşitliği iki kez kullanırız:
$$ \operatorname{ev}_X \circ (f^* g^* \otimes 1_X) = \operatorname{ev}_Y \circ (g^* \otimes f) = \operatorname{ev}_Z \circ (1_{Z^*} \otimes g f) . $$
$(gf)^*$ bu eşitliğin tek çözümü olduğundan $(gf)^* = f^* g^*$ olur.

*Madde 3.* @eq:rgpv-dual-tensor içindeki yaylar iç içedir; $\operatorname{coev}_{X \otimes Y}$'de $X$ dışarıda, $\operatorname{ev}_{X \otimes Y}$'de $Y$ dışarıdadır. Birinci zikzakta $\operatorname{ev}_X$'i $\operatorname{coev}_Y$'nin üstüne taşır ve şunu elde ederiz:
$$ \bigl( 1_X \otimes (1_Y \otimes \operatorname{ev}_Y)(\operatorname{coev}_Y \otimes 1_Y) \bigr) \circ \bigl( (1_X \otimes \operatorname{ev}_X)(\operatorname{coev}_X \otimes 1_X) \otimes 1_Y \bigr) = 1_X \otimes 1_Y . $$
İkinci zikzakta aynı hamle önce $X^*$'ın, sonra $Y^*$'ın ipini düzleştirir. Morfizmalar için, içeride $f$ için ve dışarıda $g$ için @eq:rgpv-slide, $\operatorname{ev}_{X \otimes Y} \circ (g^* \otimes f^* \otimes 1_{X \otimes Y}) = \operatorname{ev}_{X' \otimes Y'} \circ (1 \otimes f \otimes g)$ verir. $f \otimes g$ için madde 1 gereğince iddia elde edilir.
:::

$\mathsf{Vect}_K$ ve dual tabanlar için $f^*$'ın matrisi, $f$'ninkinin devriğidir. Çarpımın sırası $(gf)^* = f^* g^*$ içinde ve $(X \otimes Y)^* \cong Y^* \otimes X^*$ içinde de değişir.

## Funktörler dualleri korur

::: proposition prop:rgpv-functor-dual (Güçlü monoidal funktörler dualleri korur)
$(F, \varphi, \varphi_0) \colon \mathcal{C} \to \mathcal{D}$ bir güçlü monoidal funktör olsun ve $X$'in bir sol duali olsun. O zaman $F(X^*)$, aşağıdaki morfizmalarla $F(X)$'in bir sol dualidir:
$$ \operatorname{ev}^F_X = \varphi_0^{-1} \circ F(\operatorname{ev}_X) \circ \varphi_{X^*, X} , \qquad \operatorname{coev}^F_X = \varphi_{X, X^*}^{-1} \circ F(\operatorname{coev}_X) \circ \varphi_0 . $$ {#eq:rgpv-functor-dual}
:::

::: proof
@eq:mnct-lax-assoc gereğince üç çarpanı birleştirmenin iki yolu da aynı izomorfizmayı verir:
$$ \varphi_3 = \varphi_{X \otimes X^*, X} \circ (\varphi_{X, X^*} \otimes 1) = \varphi_{X, X^* \otimes X} \circ (1 \otimes \varphi_{X^*, X}) \colon F(X) \otimes F(X^*) \otimes F(X) \to F(X \otimes X^* \otimes X) . $$
$\varphi$ doğal olduğundan ve @eq:mnct-lax-unit gereğince birimlerle uyumlu olduğundan, birinci biçim $\varphi_3 \circ (\operatorname{coev}^F_X \otimes 1) = F(\operatorname{coev}_X \otimes 1_X)$ verir. Aynı şekilde ikinci biçim $1 \otimes \operatorname{ev}^F_X = F(1_X \otimes \operatorname{ev}_X) \circ \varphi_3$ verir. Demek ki
$$ (1 \otimes \operatorname{ev}^F_X) \circ (\operatorname{coev}^F_X \otimes 1) = F(1_X \otimes \operatorname{ev}_X) \circ \varphi_3 \circ \varphi_3^{-1} \circ F(\operatorname{coev}_X \otimes 1_X) = F(1_X) = 1_{F(X)} . $$
olur. İkinci zikzak benzerdir.
:::

::: definition def:rgpv-rigid (Rijit kategori)
Bir **rijit kategori** (rigid category), her nesnesinin bir sol duali ve bir sağ duali olan bir monoidal kategoridir. Bir monoidal kategorinin bir $X$ nesnesi, $X \otimes Y \cong I$ ve $Y \otimes X \cong I$ olan bir $Y$ nesnesi varsa bir **tersinir nesne**dir (invertible object).
:::

Tersinir bir nesnenin sol duali de sağ duali de $Y$'dir (@exr:rgpv-invertible). Bir rijit kategoride $X$, tanım gereğince $X^*$'ın bir sağ dualidir, dolayısıyla ${}^*(X^*) \cong X \cong ({}^*X)^*$ olur. Ama $X^{**}$'ın $X$'e izomorf olması gerekmez.

::: check chk:rgpv-duals
1. $f \colon X \to Y$, sol dualleri olan nesneler arasında bir izomorfizma olsun. $f^*$'ın tersi nedir?
2. $X$'in bir sol duali varsa $X \otimes -$, $- \otimes X$, $X^* \otimes -$ ve $- \otimes X^*$ dört funktöründen hangilerinin bir sol eşleniği vardır?
3. Sol duali olan bir nesnenin kuvvetlerinin sol dualleri vardır. $X \otimes X$ için $\operatorname{ev}$ ve $\operatorname{coev}$ resim olarak nedir?
:::
