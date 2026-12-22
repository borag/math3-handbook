---
title: Eşleniklik galerisi
source: content/F6-category-theory/06-adjunctions/03-adj-gallery.md
source_hash: "48e78ce4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Neye bakacağımızı bildiğimizde, eşleniklikler önceki ciltlerin her yerinde karşımıza çıkar. Bu kısım gruplardan, halkalardan, uzaylardan, vektör uzaylarından ve kümelerden örnekleri bir araya toplar. Her örnek için hom-kümeleri arasındaki birebir örten fonksiyonu, çoğu zaman da birimi ve kobirimi veririz.

## Değişmelileştirme

$G'$, bir $G$ grubunun komütatör alt grubu, $\pi_G \colon G \to G/G'$ de bölüm dönüşümü olsun. $G^{\mathrm{ab}} = G/G'$ [[abelianization|değişmelileştirmesi]] değişmelidir ve A3, @prop:hom-abelianization gereğince, $G$'den bir değişmeli gruba giden her homomorfizma $\pi_G$ üzerinden tek bir biçimde çarpanlara ayrılır. Bir $f \colon G \to H$ homomorfizması komütatörleri komütatörlere gönderir, bu yüzden bir $f^{\mathrm{ab}} \colon G^{\mathrm{ab}} \to H^{\mathrm{ab}}$ homomorfizması indükler. Bu da değişmelileştirmeyi bir funktör yapar (@prop:fnt-abelianization-natural).

::: proposition prop:adj-abelianization (Değişmelileştirme bir sol eşleniktir)
$I \colon \mathsf{Ab} \to \mathsf{Grp}$ içerme funktörü olsun. O zaman $(-)^{\mathrm{ab}} \dashv I$ olur ve birebir örten fonksiyon şudur:
$$ \mathsf{Ab}(G^{\mathrm{ab}}, A) \to \mathsf{Grp}(G, I(A)), \qquad h \mapsto h \circ \pi_G . $$
Birim $\pi_G \colon G \to G^{\mathrm{ab}}$ homomorfizmasıdır; $\varepsilon_A \colon A^{\mathrm{ab}} \to A$ kobirimi ise $A/\{0\} \cong A$ izomorfizmasıdır.
:::

::: proof
A3, @prop:hom-abelianization önermesinin 3. maddesi gereğince $\pi_G$ bölüm dönüşümü, $G$'den $I$'ya giden bir evrensel oktur. Bu yüzden @thm:adj-universal-arrows, birimi $\pi$ olan bir sol eşlenik verir. Teoremin kurduğu funktör, $f$'yi $h \circ \pi_G = \pi_H \circ f$ eşitliğini sağlayan tek $h$ homomorfizmasına gönderir ve bu $f^{\mathrm{ab}}$'dir. Değişmeli bir $A$ grubunun komütatör alt grubu aşikârdır. @thm:adj-unit-counit gereğince $\varepsilon_A$ kobirimi, $1_A$'nın devriğidir: $\varepsilon_A \circ \pi_A = 1_A$ olan $A^{\mathrm{ab}} \to A$ homomorfizmasıdır. $\pi_A$, $A \to A/\{0\}$ izomorfizması olduğundan $\varepsilon_A$ onun tersidir.
:::

::: lean prop:adj-abelianization
:::

Örneğin $S_3^{\mathrm{ab}} = S_3/A_3 \cong \mathbb{Z}/2$ olur; bu, işarettir. Dolayısıyla $S_3$'ten bir değişmeli $A$ grubuna giden homomorfizmalar, $\mathbb{Z}/2 \to A$ homomorfizmalarıdır; $2a = 0$ olan her $a \in A$ elemanı için bir tane vardır. $S$ üzerindeki serbest grubun değişmelileştirmesi $\mathbb{Z}^{(S)}$'dir; @sec:adj-preserves kısmı bunu eşlenikliklerin bileşkesini alarak gösterir.

## Grup halkası ve tersinir elemanlar

Bir $R$ halkasının tersinir elemanları bir $R^{\times}$ grubu, yani [[group-of-units|tersinir elemanlar grubunu]] oluşturur ve bir halka homomorfizması tersinir elemanları tersinir elemanlara gönderir. Böylece $R \mapsto R^{\times}$, bir $\mathsf{Ring} \to \mathsf{Grp}$ funktörüdür. Bu funktörün bir sol eşleniği vardır.

$G$ bir grup olsun. $\mathbb{Z}[G]$ grup halkası, $g \in G$ için $e_g$ tabanıyla $\mathbb{Z}^{(G)}$ serbest Abel grubudur ve çarpımı şudur:
$$ \Big(\sum_g a_g e_g\Big) \Big(\sum_h b_h e_h\Big) = \sum_{g, h} a_g b_h \, e_{gh} . $$
Çarpım çift doğrusaldır, $G$ birleşmeli olduğu için birleşmelidir ve $G$'nin $1$ birimi için $e_1$ çarpımın birimidir. Böylece $\mathbb{Z}[G]$ bir halkadır ve ancak ve ancak $G$ değişmeli ise değişmelidir. Her $e_g$ tersinir bir elemandır ve tersi $e_{g^{-1}}$'dir. @exr:adj-group-ring alıştırması, bir $\mathbb{Z}[G] \to R$ halka homomorfizmasının bir $G \to R^{\times}$ grup homomorfizmasıyla aynı şey olduğunu gösterir; yani $\mathbb{Z}[G] \dashv (-)^{\times}$ olur. Örneğin $\mathbb{Z}/n$ grubunu toplamsal yazalım; böylece $e_0$, $\mathbb{Z}[\mathbb{Z}/n]$'nin birimi olur. $\mathbb{Z}[\mathbb{Z}/n]$'den değişmeli bir $R$ halkasına giden bir homomorfizma, $u^n = 1$ olan bir $u \in R$ elemanıdır: $\mathbb{Z}/n$'nin $1$ üretecine karşılık gelen $e_1$ taban elemanının görüntüsü. A4, @prop:pring-universal gereğince, $\mathbb{Z}[x]/(x^n - 1)$'den $R$'ye giden bir homomorfizma da aynı şeydir. Yani iki halka $\mathsf{CRing}$ üzerinde aynı funktörü temsil eder ve karşıt kategoride uygulanan @cor:yon-iso gereğince $\mathbb{Z}[\mathbb{Z}/n] \cong \mathbb{Z}[x]/(x^n - 1)$ olur.

## Ayrık, unutkan ve aşikâr

$U \colon \mathsf{Top} \to \mathsf{Set}$ unutkan funktörünün hem bir sol hem bir sağ eşleniği vardır. Bir $S$ kümesi için $D(S)$, her alt kümenin açık olduğu [[discrete-topology|ayrık topolojiyle]] donatılmış $S$ olsun; $I(S)$ ise yalnızca $\varnothing$ ve $S$'nin açık olduğu [[indiscrete-topology|aşikâr topolojiyle]] donatılmış $S$ olsun. Kümeler arasında bir $S \to T$ fonksiyonu hem $D(S) \to D(T)$ hem de $I(S) \to I(T)$ olarak süreklidir, bu yüzden $D$ ve $I$, $\mathsf{Set} \to \mathsf{Top}$ funktörleridir.

::: proposition prop:adj-discrete-indiscrete (Ayrık ve aşikâr uzaylar)
$D \dashv U \dashv I$ eşleniklikleri vardır. Bir $S$ kümesi ve bir $X$ uzayı için
$$ \mathsf{Top}(D(S), X) = \mathsf{Set}(S, U(X)) , \qquad \mathsf{Set}(U(X), S) = \mathsf{Top}(X, I(S)) , $$
olur; burada iki birebir örten fonksiyon da bir fonksiyonu kendisine gönderir.
:::

::: proof
Her $V$ için $f^{-1}(V)$, $D(S)$'de açık olduğundan her $f \colon D(S) \to X$ fonksiyonu süreklidir. $g^{-1}(\varnothing) = \varnothing$ ve $g^{-1}(S) = X$ açık olduğundan her $g \colon X \to I(S)$ fonksiyonu süreklidir. Dolayısıyla iki eşitlikte de iki taraf aynı fonksiyonları içerir. Birebir örten fonksiyonlar birim fonksiyonlar olduğundan doğallık şunu söyler: sürekli bir $u$ dönüşümüyle bileşke alıp sonra topolojiyi unutmak, önce unutup sonra $U(u)$ ile bileşke almakla aynıdır. $U$ fonksiyonları değiştirmediği için bu doğrudur.
:::

::: lean prop:adj-discrete-indiscrete
:::

$D \dashv U$ eşlenikliğinin birimi $S \to U(D(S))$ birim fonksiyonudur; $D(U(X)) \to X$ kobirimi ise noktalar üzerindeki birim fonksiyondur ve ayrık topolojiden $X$'in topolojisine süreklidir. $U \dashv I$ için birim, aşikâr topolojiye sürekli olan $X \to I(U(X))$ birim fonksiyonudur. @fig:adj-gallery içindeki resim üç funktörü çizer; üstteki funktör alttakinin sol eşleniği olduğunda iki funktörün arasında $\bot$ sembolü vardır.

::: figure fig:adj-gallery {fig=f6-adj-gallery width=0.6}
Kümeler ile uzaylar arasındaki $D \dashv U \dashv I$ funktörleri. Ayrık $D$ funktörü ve aşikâr $I$ funktörü $\mathsf{Set}$'ten $\mathsf{Top}$'a gider, unutkan $U$ funktörü geri döner. $D$, $U$'nun sol eşleniğidir ve $U$, $I$'nın sol eşleniğidir. Program, en çok $3$ noktalı kümeler üzerindeki bütün topolojileri listeler: bunların sayısı $1$, $1$, $4$ ve $29$'dur. Her $X$ uzayı ve en çok $3$ elemanlı her $S$ kümesi için $D(S) \to X$ ve $X \to I(S)$ sürekli dönüşümlerini sayar ve bunların kümeler arasındaki $S \to U(X)$ ve $U(X) \to S$ fonksiyonlarının tamamı olduğunu kontrol eder.
:::

@sec:adj-preserves gereğince, $D$ ayrık funktörünün bütün $\mathsf{Top}$ üzerinde sol eşleniği yoktur. Yerel yol bağlantılı uzaylar üzerinde vardır. Böyle bir $X$ uzayından ayrık bir uzaya giden sürekli bir dönüşüm her [[path-component|yol bileşeni]] üzerinde sabittir, dolayısıyla yol bileşenlerinin $\pi_0(X)$ kümesinden çıkan bir fonksiyondur. Tersine, böyle bir uzayın yol bileşenleri açıktır, bu yüzden onların her biri üzerinde sabit olan her fonksiyon süreklidir (@exr:adj-pi0).

## Köşegen, çarpım ve koçarpım

$\mathcal{C}$ bir kategori, $\Delta \colon \mathcal{C} \to \mathcal{C} \times \mathcal{C}$ de $\Delta(Z) = (Z, Z)$ ve $\Delta(f) = (f, f)$ ile verilen köşegen funktörü olsun. $\mathcal{C} \times \mathcal{C}$ içindeki bir $\Delta(Z) \to (X, Y)$ morfizması, $Z \to X$ ve $Z \to Y$ morfizmalarından oluşan bir çifttir. @def:lim-product gereğince bu çiftler, $(f, g) \mapsto \langle f, g \rangle$ ile $Z \to X \times Y$ morfizmalarına karşılık gelir. Yani
$$ (\mathcal{C} \times \mathcal{C})(\Delta(Z), (X, Y)) \cong \mathcal{C}(Z, X \times Y) . $$
$\mathcal{C}$'nin ikili çarpımları olduğunda, her çift için bir çarpım seçmek, @thm:adj-universal-arrows teoreminin dual biçimi gereğince bir $\times \colon \mathcal{C} \times \mathcal{C} \to \mathcal{C}$ funktörü verir ve $\Delta \dashv \times$ olur. Aynı biçimde, $\mathcal{C}$'nin ikili koçarpımları olduğunda $\sqcup \dashv \Delta$ olur:
$$ \mathcal{C}(X \sqcup Y, Z) \cong (\mathcal{C} \times \mathcal{C})((X, Y), \Delta(Z)) , \qquad [f, g] \mapsto (f, g) . $$
$\Delta \dashv \times$ eşlenikliğinin $(X, Y)$ noktasındaki kobirimi, $(p_X, p_Y) \colon \Delta(X \times Y) \to (X, Y)$ izdüşüm çiftidir; $Z$ noktasındaki birimi ise $\langle 1_Z, 1_Z \rangle \colon Z \to Z \times Z$ köşegen morfizmasıdır. @fig:adj-diagonal içindeki resim iki eşlenikliği de çizer.

::: figure fig:adj-diagonal {fig=f6-adj-diagonal width=0.85}
Koçarpım, köşegen ve çarpım: $\sqcup \dashv \Delta \dashv \times$. Solda: $X \to Z$ ve $Y \to Z$ fonksiyonlarından oluşan bir çift, yani $\mathsf{Set} \times \mathsf{Set}$ içindeki bir $(X, Y) \to \Delta(Z)$ morfizması, tek bir $X \sqcup Y \to Z$ fonksiyonudur. Sağda: $Z \to X$ ve $Z \to Y$ fonksiyonlarından oluşan bir çift, yani bir $\Delta(Z) \to (X, Y)$ morfizması, tek bir $Z \to X \times Y$ fonksiyonudur. Program, en çok $3$ elemanlı bütün $X$, $Y$, $Z$ kümelerini alır. $X \sqcup Y = (X \times \{1\}) \cup (Y \times \{2\})$ olmak üzere $X \sqcup Y \to Z$ fonksiyonlarının, kısıtlama yoluyla $X \to Z$ ve $Y \to Z$ fonksiyon çiftleriyle birebir eşlendiğini kontrol eder. Ayrıca $Z \to X \times Y$ fonksiyonlarının, iki izdüşüm yoluyla $Z \to X$ ve $Z \to Y$ çiftlerine karşılık geldiğini de kontrol eder.
:::

$\mathsf{Set}$'te sol eşlenik ayrık birleşim, sağ eşlenik ise Kartezyen çarpımdır. $\mathsf{Ab}$'de ikisi de $X \oplus Y$ direkt toplamıdır, ama birimleri ve kobirimleri farklıdır. Bir kısmi sıralı kümenin kategorisinde köşegenin iki eşleniği de, ancak ve ancak kısmi sıralı kümede herhangi iki elemanın en büyük alt sınırı ve en küçük üst sınırı varsa vardır.

## Üstel nesneler

$\mathsf{Set}$'te iki değişkenli bir fonksiyon, değerleri fonksiyon olan tek değişkenli bir fonksiyondur. $X$, $Y$ ve $Z$ kümeleri için $Z^Y$, bütün $Y \to Z$ fonksiyonlarının kümesi olsun. Bir $f \colon X \times Y \to Z$ fonksiyonu, $\hat f(x)(y) = f(x, y)$ ile tanımlanan $\hat f \colon X \to Z^Y$ curry biçimini verir.

::: proposition prop:adj-exponential (Eşleniklik olarak üstel yasa)
1. Her $Y$ kümesi için $- \times Y \colon \mathsf{Set} \to \mathsf{Set}$ funktörü $(-)^Y$ funktörünün sol eşleniğidir; birebir örten fonksiyon, $\mathsf{Set}(X \times Y, Z)$'den $\mathsf{Set}(X, Z^Y)$'ye giden $f \mapsto \hat f$ fonksiyonudur.
2. $Y$ yerel kompakt bir Hausdorff uzayı, $C(Y, Z)$ de kompakt-açık topolojiyle donatılmış sürekli $Y \to Z$ dönüşümlerinin uzayı olsun. O zaman $- \times Y \colon \mathsf{Top} \to \mathsf{Top}$ funktörü, aynı $f \mapsto \hat f$ birebir örten fonksiyonuyla $C(Y, -)$ funktörünün sol eşleniğidir.
:::

::: proof
1. $f \mapsto \hat f$ fonksiyonunun tersi, $g \colon X \to Z^Y$ fonksiyonunu $(x, y) \mapsto g(x)(y)$ fonksiyonuna gönderir. $u \colon X' \to X$ ve $k \colon Z \to Z'$ için @eq:adj-natural eşitliğinin iki tarafı da $(x', y)$ çiftini $k(f(u(x'), y))$ değerine gönderir, bu yüzden birebir örten fonksiyon doğaldır.
2. G1, @thm:fsp-exponential-law teoreminin 1. maddesi gereğince, $f$ sürekliyse her $\hat f(x)$ süreklidir ve $\hat f \colon X \to C(Y, Z)$ süreklidir. Aynı teoremin 2. maddesi gereğince, $Y$ yerel kompakt Hausdorff olduğunda sürekli bir $g \colon X \to C(Y, Z)$ dönüşümü, $f(x, y) = g(x)(y)$ sürekli dönüşümü için $\hat f$'dir. Yani $f \mapsto \hat f$, sürekli dönüşümler arasında birebir örten bir fonksiyondur. $C(Y, k)$, $k$ ile bileşke almak olduğundan ve $u \times 1_Y$ sürekli olduğundan doğallık, madde 1'deki hesaptır.
:::

::: lean prop:adj-exponential
:::

$Z$ noktasındaki kobirim, $1_{Z^Y}$'nin devriği olan $\mathrm{ev} \colon Z^Y \times Y \to Z$, $(g, y) \mapsto g(y)$ değerlendirme fonksiyonudur. $X$ noktasındaki birim $X \to (X \times Y)^Y$, $x \mapsto (y \mapsto (x, y))$ fonksiyonudur. @eq:adj-transpose gereğince her $f \colon X \times Y \to Z$ fonksiyonu $\mathrm{ev} \circ (\hat f \times 1_Y)$ biçimindedir; @fig:adj-exponential içindeki resim bunu üç küçük küme için gösterir. Önerme, sonlu kümeler için $|Z|^{|X| |Y|} = (|Z|^{|Y|})^{|X|}$ sayımını verir.

::: figure fig:adj-exponential {fig=f6-adj-exponential width=0.85}
Sonlu kümeler üzerinde bir $X \times Y \to Z$ fonksiyonu ve onun curry biçimi. Solda: bir $f \colon X \times Y \to Z$ fonksiyonu $\mathrm{ev} \circ (\hat f \times 1_Y)$ biçiminde çarpanlara ayrılır; burada $\mathrm{ev} \colon Z^Y \times Y \to Z$ değer hesaplar, $\hat f \colon X \to Z^Y$ de curry biçimidir. $\hat f \times 1_Y$ oku kesikli çizilmiştir. Sağda: $X = \{0, 1, 2\}$, $Y = \{0, 1\}$ ve $Z = \{0, 1\}$; $x + y$ tek sayı olduğunda $f(x, y) = 1$ olur. Izgara $f$'nin değerlerini gösterir ($1$ için dolu bir nokta) ve her sütun $\hat f(x) \colon Y \to Z$ fonksiyonudur. Program, curry'lemenin $2^6 = 64$ tane $X \times Y \to Z$ fonksiyonundan $(2^2)^3 = 64$ tane $X \to Z^Y$ fonksiyonuna birebir örten bir fonksiyon olduğunu ve her $f$ için $\mathrm{ev} \circ (\hat f \times 1_Y) = f$ olduğunu kontrol eder. $X$'te doğallığı da kontrol eder: $u \colon X' \to X$ için $f \circ (u \times 1_Y)$ fonksiyonunun curry biçimi $\hat f \circ u$'dur.
:::

@prop:adj-exponential önermesinin 2. maddesi, G1'deki üstel yasanın eşleniklik diliyle ifadesidir. $\mathbb{Q}$ gibi bazı $Y$ uzayları için $- \times Y$ funktörünün $\mathsf{Top}$ üzerinde sağ eşleniği yoktur. $\mathbb{Q}$ ile çarpım bazı bölüm dönüşümlerini korumaz ve @sec:adj-preserves kısmı bir sol eşleniğin bölüm uzayları gibi kolimitleri koruduğunu gösterir.

Aynı örüntü vektör uzayları için de geçerlidir. $V$, bir $K$ cismi üzerinde bir vektör uzayı, $\operatorname{Hom}(V, W)$ de $V \to W$ doğrusal dönüşümlerinin uzayı olsun. [[tensor-product|Tensör çarpımının]] tanımı gereğince (A2, @thm:tp-universal), bir $U \otimes V \to W$ doğrusal dönüşümü bir $U \times V \to W$ çift doğrusal dönüşümüdür. Bir $\beta$ çift doğrusal dönüşümü, $U$'dan $\operatorname{Hom}(V, W)$'ye giden $u \mapsto \beta(u, -)$ doğrusal dönüşümüdür. Böylece $U$'da ve $W$'de doğal olarak şu geçerlidir:
$$ \mathsf{Vect}_K(U \otimes V, W) \cong \mathsf{Vect}_K(U, \operatorname{Hom}(V, W)) , $$
dolayısıyla $- \otimes V \dashv \operatorname{Hom}(V, -)$ olur.

## Görüntüler ve ters görüntüler

Kısmi sıralı bir küme bir kategoridir: $x \le y$ olduğunda tek bir $x \to y$ morfizması vardır ve monoton bir fonksiyon bir funktördür. Kısmi sıralı kümeler arasında morfizmalardan oluşan her kare değişmelidir, bu yüzden bir eşlenikliğin doğallığı kendiliğinden sağlanır. Monoton fonksiyonların bir $F \dashv G$ eşlenikliği şunu söyler:
$$ F(x) \le y \iff x \le G(y) . $$

$f \colon X \to Y$ kümeler arasında bir fonksiyon olsun ve $X$'in ve $Y$'nin alt kümelerini içerme ile sıralayalım. $f_\ast(A) = f(A)$ [[set-image|görüntüsü]] ve $f^\ast(B) = f^{-1}(B)$ [[preimage|ters görüntüsü]] monotondur ve şu geçerlidir:
$$ f(A) \subseteq B \iff A \subseteq f^{-1}(B) , $$
çünkü ikisi de her $a \in A$ için $f(a) \in B$ olduğunu söyler. Yani $f_\ast \dashv f^\ast$ olur. Ters görüntünün bir sağ eşleniği de vardır. $\forall_f(A) = \{y \in Y : f^{-1}(\{y\}) \subseteq A\}$ olsun. O zaman $f^{-1}(B) \subseteq A$ ancak ve ancak her $y \in B$ elemanının lifi $A$ içinde ise, yani $B \subseteq \forall_f(A)$ ise doğrudur. Böylece $f_\ast \dashv f^\ast \dashv \forall_f$ olur.

$f \colon X \times Y \to Y$ izdüşümü için $X \times Y$'nin bir $A$ alt kümesi bir bağıntıdır. O zaman $f_\ast(A)$, en az bir $x$ için $(x, y) \in A$ olan $y$'lerin kümesidir; $\forall_f(A)$ ise her $x$ için $(x, y) \in A$ olan $y$'lerin kümesidir. Mantığın iki niceleyicisi, ters görüntünün iki eşleniğidir; bu gözlem Lawvere'e aittir (@exr:adj-lawvere). @sec:adj-galois kısmında kısmi sıralı kümeler arasındaki eşleniklikler genel olarak incelenir.

::: check chk:adj-gallery
1. $Q_8$ kuaterniyon grubunun değişmelileştirmesini hesaplayın ve $Q_8$'den $\mathbb{Z}/4$'e giden homomorfizmaları sayın.
2. $f \colon \{1, 2, 3\} \to \{a, b\}$, $1, 2$'yi $a$'ya ve $3$'ü $b$'ye göndersin. $f_\ast(\{1\})$, $f^\ast(\{a\})$, $\forall_f(\{1, 3\})$ ve $\forall_f(\{1, 2\})$ kümelerini hesaplayın.
3. $Y = \{0, 1\}$ olsun. $X = \{\ast\}$ için $X \to (X \times Y)^Y$ birimini açıklayın ve $|X| = 2$, $|Z| = 3$ için $X \times Y \to Z$ fonksiyonlarını sayın.
:::
