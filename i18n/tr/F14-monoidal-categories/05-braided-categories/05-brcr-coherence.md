---
title: Örgülerle tutarlılık
source: content/F14-monoidal-categories/05-braided-categories/05-brcr-coherence.md
source_hash: "7481ba0e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birleştiriciler, birim dönüşümleri ve örgüler içeren bir formülün bir resmi vardır ve bu resim bir ip örgüsüdür. İki formülün ip örgüsünün aynı olduğunu varsayın. Her örgülü monoidal kategoride eşitler midir? Eşit olduklarını gösteriyoruz.

Bölüm 2'deki gibi, önce, burada ip örgülerinden kurulan, serbest katı kategoriyi buluruz ve sonra genel durumu katı duruma indirgeriz.

## İp örgüleri kategorisi

$A \otimes B \otimes A$ formülünde birinci ip ile üçüncü ip yer değiştirebilir, ama birinci ip ile ikinci ip değiştiremez. Bu yüzden her ipe bir renk verilir ve ipler yalnızca aynı renkteki yerlerde bitebilir.

::: definition def:brcr-braid-category (Örgü kategorisi)
$S$ bir küme olsun; elemanlarına *renk* deriz. Renkli ip örgülerinin $\mathcal{B}(S)$ kategorisinin nesneleri, $v_i \in S$ olmak üzere, sonlu $v = v_1 v_2 \cdots v_n$ sözcükleridir. $v$ ve $w$'nin ikisinin de uzunluğu $n$ ise bir $v \to w$ morfizması, aşağıdaki koşulu sağlayan bir $b \in B_n$ ip örgüsüdür:
$$ w_{\pi(b)(i)} = v_i \qquad (1 \le i \le n) . $$ {#eq:brcr-colour}
Uzunlukları farklı olan sözcükler arasında morfizma yoktur. Bileşke, ip örgülerinin çarpımıdır. $S$'nin bir tek elemanı varsa bu kategoriyi $\mathcal{B}$ ile gösterir ve ona **örgü kategorisi** (braid category) deriz. Nesneleri $0, 1, 2, \dots$ sayılarıdır ve $n \to n$ morfizmaları $B_n$'nin elemanlarıdır.
:::

Böyle iki ip örgüsünün bileşkesi @eq:brcr-colour koşulunu sağlar, çünkü $\pi(ab) = \pi(a) \circ \pi(b)$ olur.

Tensör çarpımı iki sözcüğü uç uca ekler ve iki ip örgüsünü yan yana koyar. $b \in B_m$ ve $b' \in B_n$ için $b \otimes b' \in B_{m + n}$, $b$ ile, her $s_j$'nin yerine $s_{m + j}$ konmuş $b'$ ip örgüsünün çarpımı olsun. Birinci çarpanın harfleri ikincininkilerle değişmelidir. Demek ki bu bir $B_m \times B_n \to B_{m + n}$ homomorfizmasıdır ve bir funktör verir. Bu çarpım katı biçimde birleşmelidir ve boş sözcük katı bir birimdir.

Örgü için, soldaki $m$ ip sağdaki $n$ ipin üzerinden geçer. $\beta_{m, n} \in B_{m + n}$ ip örgülerini $\beta_{0, n} = 1$ ve
$$ \beta_{1, n} = s_n \cdots s_2 s_1 , \qquad \beta_{m + 1, n} = (\beta_{1, n} \otimes 1_m) (1_1 \otimes \beta_{m, n}) . $$ {#eq:brcr-block}
ile tanımlarız. Demek ki soldaki iplerin sonuncusu ilk önce hareket eder. Uzunlukları $m$ ve $n$ olan $v$ ve $w$ sözcükleri için $\sigma_{v, w} = \beta_{m, n}$ olsun. Bu bir $v \, w \to w \, v$ morfizmasıdır, çünkü $\pi(\beta_{m, n})$, $i \le m$ için $i$'yi $n + i$'ye ve $j \le n$ için $m + j$'yi $j$'ye gönderir.

::: lemma lem:brcr-braid-category (İp örgüleri örgülü bir kategori oluşturur)
Bu $\sigma_{v, w}$ dönüşümleriyle $\mathcal{B}(S)$ kategorisi katı bir örgülü monoidal kategoridir.
:::

::: proof
Renkler hiçbir eşitlikte rol oynamaz, bu yüzden ip örgüleriyle hesap yaparız.

*İkinci altıgen.* İddia $\beta_{l + m, n} = (\beta_{l, n} \otimes 1_m)(1_l \otimes \beta_{m, n})$'dir. $l = 0$ için her iki taraf $\beta_{m, n}$'dir ve $l$'den $l + 1$'e geçiş @eq:brcr-block özyinelemesidir.

*Birinci altıgen.* İddia $\beta_{m, n + k} = (1_n \otimes \beta_{m, k})(\beta_{m, n} \otimes 1_k)$'dir. $m = 1$ için $s_{n + k} \cdots s_1 = (s_{n + k} \cdots s_{n + 1})(s_n \cdots s_1)$ der. $m$ için geçerliyse, @eq:brcr-block gereğince,
$$ \beta_{m + 1, n + k} = (1_n \otimes \beta_{1, k} \otimes 1_m) (\beta_{1, n} \otimes 1_{k + m}) (1_{1 + n} \otimes \beta_{m, k}) (1_1 \otimes \beta_{m, n} \otimes 1_k) . $$
Ortadaki iki çarpan farklı ipler üzerinde etki eder, bu yüzden yerlerini değiştirebiliriz. O zaman ilk iki çarpan $1_n \otimes \beta_{m + 1, k}$'yi, son iki çarpan $\beta_{m + 1, n} \otimes 1_k$'yi verir.

*Sağda doğallık.* $b' \in B_n$ için $\beta_{m, n} (1_m \otimes b') = (b' \otimes 1_m) \beta_{m, n}$ gerekir. $b' = s_j$ almak yeterlidir. $m = 1$ için bu, $s_n \cdots s_1 \, s_{j + 1} = s_j \, s_n \cdots s_1$'dir. Burada $s_{j + 1}$, $s_{j + 1} s_j$'ye rastlayana kadar sola gider. O zaman $s_{j + 1} s_j s_{j + 1} = s_j s_{j + 1} s_j$ olur ve yeni ilk harf $s_j$ en başa gider. Daha büyük $m$ için @eq:brcr-block ve tümevarım kullanın.

*Solda doğallık.* $B_m$ içindeki $b = s_j$ için $\beta_{m, n} (b \otimes 1_n) = (1_n \otimes b) \beta_{m, n}$ gerekir. @eq:brcr-block gereğince $\beta_{m, 1} = s_1 s_2 \cdots s_m$ olur. Demek ki $n = 1$ için bu, $j \le m - 1$ için $s_1 \cdots s_m \, s_j = s_{j + 1} \, s_1 \cdots s_m$'dir, yani @prop:brcr-full-twist ispatındaki birinci kuraldır. Daha büyük $n$ için $k = 1$ ile birinci altıgeni ve tümevarımı kullanın.
:::

::: theorem thm:brcr-free-braided (Serbest örgülü kategori)
$\mathcal{D}$, monoidal kategori olarak katı olan bir örgülü monoidal kategori ve $s \in S$ için $X_s$, $\mathcal{D}$'nin nesneleri olsun. Her $s \in S$ için $\Phi(s) = X_s$ ve bütün $v$ ve $w$ sözcükleri için $\Phi(\sigma_{v, w}) = \sigma_{\Phi(v), \Phi(w)}$ olan tam olarak bir $\Phi \colon \mathcal{B}(S) \to \mathcal{D}$ katı monoidal funktörü vardır.
:::

::: proof
Nesneler üzerinde $\Phi(v) = X_v = X_{v_1} \otimes \dots \otimes X_{v_n}$ almak zorundayız.

*Biriciklik.* $a$, $i$ numaralı yerde ve $b$, $i + 1$ numaralı yerde olmak üzere $v = u \, a \, b \, u'$ olsun. $s_i$ üreteci, $v$'den $u \, b \, a \, u'$'ye bir morfizma olarak, $1_u \otimes \sigma_{a, b} \otimes 1_{u'}$'dür. Demek ki
$$ \Phi(s_i) = 1 \otimes \sigma_{X_a, X_b} \otimes 1 . $$ {#eq:brcr-phi}
$\mathcal{B}(S)$'nin her morfizması böyle morfizmaların ve terslerinin bir bileşkesidir. Demek ki $\Phi$ belirlenmiştir.

*Varlık.* Bir ip örgüsü bir sözcük olarak birçok yolla yazılabilir ve değerler aynı olmalıdır. $n$'yi sabitleyin. $Q$, uzunluğu $n$ olan sözcüklerin $S^n$ kümesinin bir $p$ permütasyonu ile, her $v \in S^n$ için bir tane olmak üzere $\theta_v \colon X_v \to X_{p(v)}$ izomorfizmalarının bir $\theta$ ailesinden oluşan bütün $(p, \theta)$ ikililerinin kümesi olsun. Şu çarpımla bir gruptur:
$$ (p, \theta) \, (q, \eta) = \bigl( p \circ q , \ (\theta_{q(v)} \circ \eta_v)_v \bigr) . $$
$t_i \in Q$, $S^n$'nin $i$ ve $i + 1$ numaralı yerlerdeki harflerin yerini değiştiren permütasyonundan ve @eq:brcr-phi izomorfizmalarından oluşsun. $\lvert i - j \rvert \ge 2$ için, yer değiştirme yasası gereğince, $t_i t_j = t_j t_i$ olur. $t_i t_{i + 1} t_i = t_{i + 1} t_i t_{i + 1}$ bağıntısı, üç $X_a$, $X_b$, $X_c$ nesnesi için Yang-Baxter denkleminin (@thm:brcr-yang-baxter) birim morfizmalarla tensör çarpımıdır. @thm:pres-dyck gereğince $s_i \mapsto t_i$ olan bir $B_n \to Q$ homomorfizması vardır. Bu homomorfizma $b$'yi bir $(p, \theta)$ ikilisine gönderir ve $p$, $v$'yi @eq:brcr-colour koşulunu sağlayan $w$ sözcüğüne gönderir, çünkü bu her $s_i$ için geçerlidir. $b \colon v \to w$ morfizması için $\Phi(b) = \theta_v$ alırız. $Q$'nun çarpımı, $\Phi$'nin bir funktör olduğunu söyler.

*Çarpımlar.* $\Phi(b \otimes b') = \Phi(b) \otimes \Phi(b')$ gerekir. $b = s_i$ ve $b' = 1$ için ya da $b = 1$ ve $b' = s_j$ için bu, @eq:brcr-phi eşitliğidir. Öbür durumlar bileşke alınarak çıkar.

*Örgü.* $v$ ya da $w$ boşsa $\sigma_{v, w} = 1$ ve, @prop:brcr-unit gereğince, $\sigma_{X_v, X_w} = 1$ olur. İkisi de bir harfse @eq:brcr-phi eşitliğini kullanın. $v$ bir harfse $w$'nin uzunluğu üzerinde tümevarım kullanırız: birinci altıgen $\mathcal{B}(S)$'de ve $\mathcal{D}$'de geçerlidir ve $\sigma_{v, w c}$'yi $\sigma_{v, w}$ ve $\sigma_{v, c}$ ile yazar. Sonra $v$'nin uzunluğu üzerinde tümevarım ve ikinci altıgeni kullanırız.
:::

Demek ki $\mathcal{B}$, bir nesne üzerindeki serbest örgülü katı monoidal kategoridir. Özel olarak, $\mathcal{D}$'nin her $X$ nesnesi için $B_n$ grubu $X^{\otimes n}$ üzerinde etki eder.

## Tutarlılık teoremi

Şimdi bir formülün ne olduğunu söylüyoruz. Sözcükler, @def:mlch-word içindeki parantezli sözcüklerdir, örneğin $(a \otimes b) \otimes I$; $\bar v$ ise $v$ sözcüğünün parantezsiz ve birimsiz hâlidir.

::: definition def:brcr-formal (Formel bileşke)
$S$ bir küme olsun. $S$ üzerindeki sözcükler arasında bir $f \colon v \to w$ *formel bileşkesi*, $S$ üzerindeki bütün $u$, $u'$, $u''$ sözcükleri için, aşağıdaki türlerden bir ifadedir:

- alışılmış kaynakları ve hedefleriyle $1_u$, $\alpha_{u, u', u''}$, $\lambda_u$, $\rho_u$, $\sigma_{u, u'}$ ve $\alpha_{u, u', u''}^{-1}$, $\lambda_u^{-1}$, $\rho_u^{-1}$, $\sigma_{u, u'}^{-1}$;
- $f \colon u \to v$ ve $g \colon v \to w$ formel bileşkeleri için $g \circ f \colon u \to w$;
- $f \colon v \to w$ ve $f' \colon v' \to w'$ formel bileşkeleri için $f \otimes f' \colon v \otimes v' \to w \otimes w'$.

$s \in S$ için $X_s$ nesneleri verilmiş bir örgülü monoidal kategoride her $s$ harfinin yerine $X_s$ koyarız ve $f$ bir $f(X) \colon v(X) \to w(X)$ değeri alır. $f$'nin $\lvert f \rvert \colon \bar v \to \bar w$ *ip örgüsü*, $X_s = s$ nesneleri için $\mathcal{B}(S)$ içindeki değeridir.
:::

Demek ki $\alpha$, $\lambda$, $\rho$ ve $1$ dönüşümlerinin ip örgüsü aşikârdır, $\bar u$ ve $\bar u'$'nün $m$ ve $n$ uzunlukları için $\lvert \sigma_{u, u'} \rvert = \beta_{m, n}$'dir ve $\lvert g \circ f \rvert = \lvert g \rvert \, \lvert f \rvert$ olur.

Harfler adlardır ve teorem $\mathcal{C}$'nin morfizmalarını değil, ifadeleri karşılaştırır. Nesneler yineleniyorsa bu önemlidir. $1_{a \otimes a}$ ve $\sigma_{a, a}$ ifadelerinin kaynağı ve hedefi aynıdır, ip örgüleri $1$ ve $s_1$ ise farklıdır. Ama $\sigma_{a, b}$ ve $1_{a \otimes b}$'nin hedefi, daha sonra $X_a = X_b$ olsa bile, aynı değildir.

::: theorem thm:brcr-coherence (Örgülü monoidal kategoriler için tutarlılık)
$S$ bir küme, $f, g \colon v \to w$ de kaynağı ve hedefi aynı olan iki formel bileşke olsun.

1. $\lvert f \rvert = \lvert g \rvert$ ise her $\mathcal{C}$ örgülü monoidal kategorisinde ve $\mathcal{C}$'nin bütün $X_s$ nesneleri için $f(X) = g(X)$ olur.
2. Her $\mathcal{C}$ örgülü monoidal kategorisi ve bütün $X_s$ nesneleri için $f(X) = g(X)$ ise $\lvert f \rvert = \lvert g \rvert$ olur.
:::

Madde 1 için @prop:mlch-strict-functor içindeki, sonlu dizilerden oluşan katı $\mathcal{C}'$ kategorisini kullanırız. $\mathcal{C}$'nin örgüsünü ona taşırız ve @thm:brcr-free-braided bir $\Phi \colon \mathcal{B}(S) \to \mathcal{C}'$ funktörü verir. Sonra her ifade türü için $f(X)$'in, birleştiriciler ve birim dönüşümleri farkıyla, $\Phi(\lvert f \rvert)$ olduğunu gösteririz.

::: proof
Madde 2, $X_s = s$ ile $\mathcal{C} = \mathcal{B}(S)$ durumudur. Madde 1'i ispatlıyoruz. Bu ispatta *formel izomorfizma*, Bölüm 2'deki bir formel morfizmanın bir değeridir; yani $\sigma$ olmadan, $\alpha$, $\lambda$ ve $\rho$'dan kurulur. @thm:mlch-coherence gereğince verilen iki sözcük arasında en çok bir tane vardır.

*$\mathcal{C}'$'nün örgüsü.* $\mathcal{C}'$'nün bir nesnesi, $\mathcal{C}$'nin nesnelerinden oluşan sonlu bir $\mathbf{X} = (X_1, \dots, X_n)$ dizisidir. Bütün parantezleri sağda olan çarpım için $[\mathbf{X}]$ yazarız. Bir $\mathbf{X} \to \mathbf{Y}$ morfizması $\mathcal{C}$'nin bir $[\mathbf{X}] \to [\mathbf{Y}]$ morfizmasıdır ve nesnelerin tensör çarpımı dizileri uç uca ekler. Her yer için bir harf olmak üzere bir $c_{\mathbf{X}, \mathbf{Y}} \colon [\mathbf{X}] \otimes [\mathbf{Y}] \to [\mathbf{X} \otimes \mathbf{Y}]$ formel izomorfizması vardır ve @eq:mlch-word-product gereğince $f \otimes' g = c \circ (f \otimes g) \circ c^{-1}$ olur. Şöyle tanımlayalım:
$$ \sigma'_{\mathbf{X}, \mathbf{Y}} = c_{\mathbf{Y}, \mathbf{X}} \circ \sigma_{[\mathbf{X}], [\mathbf{Y}]} \circ c_{\mathbf{X}, \mathbf{Y}}^{-1} . $$ {#eq:brcr-sigma-prime}
Bu, $\mathcal{C}'$'nün bir $\mathbf{X} \otimes \mathbf{Y} \to \mathbf{Y} \otimes \mathbf{X}$ izomorfizmasıdır. Doğaldır, çünkü $\sigma$ doğaldır ve $f \otimes' g$ içindeki $c$ dönüşümleri ile $\sigma'$ içindekiler birbirini götürür.

$\mathbf{X}$, $\mathbf{Y}$, $\mathbf{Z}$ için birinci altıgeni kontrol ederiz. $A = [\mathbf{X}]$, $B = [\mathbf{Y}]$ ve $C = [\mathbf{Z}]$ olsun. $\sigma$'nın $c_{\mathbf{Y}, \mathbf{Z}} \colon B \otimes C \to [\mathbf{Y} \otimes \mathbf{Z}]$ için doğallığı, $d$ ve $d'$ formel izomorfizmalarıyla $\sigma'_{\mathbf{X}, \mathbf{Y} \otimes \mathbf{Z}} = d' \circ \sigma_{A, B \otimes C} \circ d$ verir. @eq:mlch-word-product ve @eq:brcr-sigma-prime gereğince, yine formel izomorfizmalarla,
$$ (1 \otimes' \sigma'_{\mathbf{X}, \mathbf{Z}}) \circ (\sigma'_{\mathbf{X}, \mathbf{Y}} \otimes' 1) = e'' \circ (1_B \otimes \sigma_{A, C}) \circ e' \circ (\sigma_{A, B} \otimes 1_C) \circ e , $$
olur. Burada $e'$, $(B \otimes A) \otimes C$'den $B \otimes (A \otimes C)$'ye gider, dolayısıyla $\alpha_{B, A, C}$'dir. Aynı nedenle $d = \alpha_{A, B, C} \circ e$ ve $d' \circ \alpha_{B, C, A}^{-1} = e''$ olur. Demek ki $\mathcal{C}$'nin $A$, $B$, $C$ için birinci altıgeni gereğince iki taraf eşittir. İkinci altıgen aynı şekilde ispatlanır.

*Funktör.* $\Phi \colon \mathcal{B}(S) \to \mathcal{C}'$, @thm:brcr-free-braided içindeki, $\Phi(s) = (X_s)$ olan funktör olsun. Bu funktör $s_1 \cdots s_n$ sözcüğünü $(X_{s_1}, \dots, X_{s_n})$ dizisine gönderir. Parantezli bir $v$ sözcüğü için $\mathbf{X}_v = \Phi(\bar v)$ ve $n_v \colon v(X) \to [\mathbf{X}_v]$ iki parantezleme arasındaki formel izomorfizma olsun. Bundan yalnızca bir tane olduğundan
$$ n_{v \otimes w} = c_{\mathbf{X}_v, \mathbf{X}_w} \circ (n_v \otimes n_w) . $$ {#eq:brcr-normal-product}

*İddia.* Her $f \colon v \to w$ formel bileşkesi için
$$ n_w \circ f(X) = \Phi(\lvert f \rvert) \circ n_v . $$ {#eq:brcr-claim}

- $f$, $1$, $\alpha$, $\lambda$, $\rho$ ya da bunlardan birinin tersi olsun. O zaman $\lvert f \rvert = 1$ olur; $n_w \circ f(X)$ ve $n_v$ aynı sözcükler arasındaki formel izomorfizmalardır. Demek ki eşittirler.
- $f = \sigma_{u, u'}$ olsun. İki sıranın $c$ dönüşümleri için $c$ ve $c'$ yazın. @eq:brcr-normal-product, @eq:brcr-sigma-prime ve $\sigma$'nın doğallığı gereğince
$$ \Phi(\lvert f \rvert) \circ n_{u \otimes u'} = \sigma' \circ c \circ (n_u \otimes n_{u'}) = c' \circ \sigma \circ (n_u \otimes n_{u'}) = c' \circ (n_{u'} \otimes n_u) \circ \sigma_{u(X), u'(X)} = n_{u' \otimes u} \circ f(X) . $$
- İddia bir $f$ izomorfizması için geçerliyse $f^{-1}$ için de geçerlidir. $f \colon u \to v$ ve $g \colon v \to w$ için geçerliyse $n_w \circ g(X) \circ f(X) = \Phi(\lvert g \rvert) \circ n_v \circ f(X) = \Phi(\lvert g \rvert \, \lvert f \rvert) \circ n_u$ olur.
- İddia $f \colon v \to w$ ve $f' \colon v' \to w'$ için geçerli olsun. $\Phi$ funktörü katıdır, dolayısıyla $\Phi(\lvert f \otimes f' \rvert) = \Phi(\lvert f \rvert) \otimes' \Phi(\lvert f' \rvert)$ olur. Buradan şu elde edilir:
$$ \begin{aligned} \Phi(\lvert f \otimes f' \rvert) \circ n_{v \otimes v'} &= c \circ \bigl( \Phi(\lvert f \rvert) \, n_v \otimes \Phi(\lvert f' \rvert) \, n_{v'} \bigr) \\ &= c \circ (n_w \otimes n_{w'}) \circ (f(X) \otimes f'(X)) = n_{w \otimes w'} \circ (f \otimes f')(X) . \end{aligned} $$

İddia gereğince $f(X) = n_w^{-1} \circ \Phi(\lvert f \rvert) \circ n_v$ olur. $\lvert f \rvert = \lvert g \rvert$ ise sağ taraf $f$ ve $g$ için aynıdır.
:::

$X \mapsto (X)$ ile verilen $E \colon \mathcal{C} \to \mathcal{C}'$ funktörü bir monoidal denkliktir ve $\sigma'_{(X), (Y)} = \sigma_{X, Y}$ olur. Demek ki her örgülü monoidal kategori katı bir örgülü monoidal kategoriye örgülü olarak denktir.

## Simetrik kategoriler

Simetrik bir kategoride iki kez yapılan bir çaprazlama ortadan kalkar ve $\lvert f \rvert$'den geriye yalnızca permütasyonu kalır.

::: corollary cor:brcr-symmetric-coherence (Simetrik monoidal kategoriler için tutarlılık)
$f, g \colon v \to w$ kaynağı ve hedefi aynı olan formel bileşkeler olsun.

1. $\pi(\lvert f \rvert) = \pi(\lvert g \rvert)$ ise her simetrik monoidal kategoride ve bütün $X_s$ nesneleri için $f(X) = g(X)$ olur.
2. Bütün simetrik monoidal kategoriler ve bütün $X_s$'ler için $f(X) = g(X)$ ise $\pi(\lvert f \rvert) = \pi(\lvert g \rvert)$ olur.
3. $\bar v$'nin harflerinin hepsi birbirinden farklıysa her simetrik monoidal kategoride $f(X) = g(X)$ olur.
:::

::: proof
1. $\mathcal{C}$ simetrik olsun. @eq:brcr-sigma-prime gereğince $\sigma'_{\mathbf{Y}, \mathbf{X}} \circ \sigma'_{\mathbf{X}, \mathbf{Y}} = 1$ olur, dolayısıyla @eq:brcr-phi gereğince her $s_i^2 \colon v' \to v'$ için $\Phi(s_i^2) = 1$ olur. $\lvert g \rvert^{-1} \lvert f \rvert \colon \bar v \to \bar v$ ip örgüsü $\pi$'nin çekirdeğindedir. @cor:brcr-pure gereğince $h s_i^{\pm 2} h^{-1}$ biçimindeki ip örgülerinin bir çarpımıdır. Bunların her biri bir $\bar v \to \bar v$ morfizmasıdır ve $h^{-1}$'in $\bar v$'yi gönderdiği sözcükten geçer. Demek ki $\Phi$ onu $\Phi(h) \circ 1 \circ \Phi(h)^{-1} = 1$'e gönderir. Buradan $\Phi(\lvert f \rvert) = \Phi(\lvert g \rvert)$ olur ve @eq:brcr-claim, $f(X) = g(X)$ verir.

2. @def:brcr-braid-category içinde $B_n$'nin yerine $S_n$ koyun ve her yapı dönüşümünün $\pi$ altındaki görüntüsünü alın. Bu, bir $\mathcal{S}(S)$ katı monoidal kategorisi verir. $\pi$ örten olduğundan @lem:brcr-braid-category içindeki bütün eşitlikler ona geçer. Örgüsünün karesi 1'dir, çünkü $\pi(\beta_{n, m}) \circ \pi(\beta_{m, n}) = 1$ olur. Demek ki $\mathcal{S}(S)$ simetriktir. $X_s = s$ için $f$'nin oradaki değeri $\pi(\lvert f \rvert)$'dir.

3. @eq:brcr-colour gereğince $\lvert f \rvert$'nin permütasyonu bir harfin $\bar v$ içindeki yerini $\bar w$ içindeki yerine gönderir. Demek ki $f$ ve $g$'nin permütasyonu aynıdır.
:::

::: example ex:brcr-use (İki kullanım)
1. @ex:brcr-reverse içindeki, $\sigma_{C, A}^{-1}$ içeren iki bileşke, $a \otimes b \otimes c \to c \otimes b \otimes a$ formel bileşkelerinin değerleridir. Madde 3 gereğince her simetrik monoidal kategoride eşittirler. $\mathcal{B}(\{a, b, c\})$ örgülü kategorisinde ise farklıdırlar.
2. Bir simetrik monoidal kategoride $a \otimes b \otimes a' \otimes b'$'den $a \otimes a' \otimes b \otimes b'$'ye giden bütün formel bileşkelerin değeri, $X_a = X_{a'} = A$ ve $X_b = X_{b'} = B$ için, $1 \otimes \sigma_{B, A} \otimes 1$'dir. $a = a'$ ve $b = b'$ alınırsa bunlardan bazıları iki $A$ çarpanının yerini değiştirir.
:::

::: check chk:brcr-coherence
1. $\beta_{2, 2}$'yi bir sözcük olarak bulun ve permütasyonunu bulun.
2. $\mathcal{B}(\{a, b\})$ içinde $a \, b$ sözcüğünün endomorfizmaları hangi ip örgüleridir, $a \, a$ sözcüğününkiler hangileridir?
3. $\sigma_{A, B}$ ve $\sigma_{B, A}^{-1}$ bileşkelerinin ikisi de $A \otimes B \to B \otimes A$ morfizmasıdır. Ne zaman eşittirler?
:::
