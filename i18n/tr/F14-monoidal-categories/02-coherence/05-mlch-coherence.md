---
title: Tutarlılık teoremi
source: content/F14-monoidal-categories/02-coherence/05-mlch-coherence.md
source_hash: "30cb7f9e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Katı bir monoidal kategoride bütün formel morfizmalar birim morfizmadır. Her monoidal kategori katı bir monoidal kategoriye denktir. Bu yüzden bütün formel diyagramlar değişmeli gibi görünür. Burada bir boşluk vardır: $\Lambda$ denkliği güçlü bir funktördür, katı bir funktör değildir. $\alpha$'yı, yalnızca $\varphi$ dönüşümleri farkıyla birim olan bir morfizmaya gönderir. Bu dönüşümleri izlememiz gerekir.

## Teoremin ifadesi

::: theorem thm:mlch-coherence (Mac Lane'in tutarlılık teoremi)
$S$ bir küme olsun, $v$ ve $w$ de $S$ üzerinde sözcükler olsun. $\bar v = \bar w$ ise $\mathcal{F}(S)$ serbest monoidal kategorisinde tek bir $v \to w$ morfizması vardır ve bu morfizma bir izomorfizmadır. $\bar v \neq \bar w$ ise böyle bir morfizma yoktur.
:::

::: corollary cor:mlch-diagrams (Formel diyagramlar değişmelidir)
$\mathcal{C}$ bir monoidal kategori olsun ve $X_s$, $s \in S$ için, $\mathcal{C}$'nin nesneleri olsun.

1. $f, g \colon v \to w$ formel morfizmalar ise $f(X) = g(X)$ olur. Dolayısıyla $\mathcal{C}$'deki her formel diyagram değişmelidir.
2. $f(X) \colon v(X) \to w(X)$ izomorfizmaları $X_s$ nesnelerine göre doğaldır.
:::

@thm:mlch-coherence için ispatın planı şudur:

1. Varlık: parantezleri sağa taşıyarak ve birimleri kaldırarak her sözcüğü normal biçimine getiririz.
2. Biriciklik için @thm:mlch-strictification içindeki $\Lambda$ funktörünü $\mathcal{C} = \mathcal{F}(S)$ kategorisine uygularız. Her $v$ sözcüğü için bir $\varphi_v \colon N(v) \to \Lambda(v)$ izomorfizması kurarız; burada $N(v)$ yalnızca $\bar v$'ye bağlıdır.
3. Her $f \colon v \to w$ üreteci $\Lambda(f) \circ \varphi_v = \varphi_w$ eşitliğini sağlar. Bu, bütün formel morfizmalara geçer.
4. Dolayısıyla $\Lambda(f) = \varphi_w \circ \varphi_v^{-1}$ yalnızca $v$ ve $w$'ye bağlıdır. $\Lambda$ funktörü sadıktır, bu yüzden $f$ de yalnızca $v$ ve $w$'ye bağlıdır.

## İspat

::: proof
*Yalın sözcükler farklıysa morfizma yoktur.* Her $\alpha$, $\lambda$ ve $\rho$ için kaynağın ve hedefin yalın sözcüğü aynıdır; birim morfizmalar ve tersler için de böyledir. Bu özellik bileşkelere geçer. $\overline{v \otimes v'} = \bar v \, \bar v'$ olduğundan $f \otimes f'$ morfizmasına da geçer. Dolayısıyla her formel morfizma, yalın sözcüğü aynı olan sözcükler arasındadır.

*Varlık.* Önce, harflerden oluşan bütün sonlu $p$ ve $q$ dizileri için normal biçimler arasında bir $j_{p, q} \colon r(p) \otimes r(q) \to r(p \, q)$ formel morfizması bulunduğunu gösterelim. $p = ()$ ise $\lambda$'yı alın. $q = ()$ ise $\rho$'yu alın. Şimdi her ikisi de boştan farklı olsun. $p$'nin uzunluğu üzerinde tümevarım kullanırız. $p = s$ tek bir harf ise $s \otimes r(q) = r(s \, q)$ olur ve birim morfizmayı alırız. $p = s \, p'$ ve $p' \neq ()$ ise şunu alın:
$$ (s \otimes r(p')) \otimes r(q) \xrightarrow{\alpha} s \otimes (r(p') \otimes r(q)) \xrightarrow{1 \otimes j_{p', q}} s \otimes r(p' \, q) = r(p \, q) . $$
Şimdi de her $v$ sözcüğünün bir $n_v \colon v \to r(\bar v)$ formel morfizması olduğunu gösterelim. Bir harf için ve $I$ için birim morfizmayı alın. $v = u \otimes w$ için $n_v = j_{\bar u, \bar w} \circ (n_u \otimes n_w)$ alın. Bütün formel morfizmalar izomorfizmadır. Dolayısıyla $\bar v = \bar w$ ise $n_w^{-1} \circ n_v \colon v \to w$ bir formel morfizmadır.

*$\varphi_v$ dönüşümleri.* $\Lambda \colon \mathcal{F}(S) \to \mathcal{D}$, $\mathcal{C} = \mathcal{F}(S)$ için @thm:mlch-strictification ile verilen funktör olsun; böylece $\mathcal{D} = \mathcal{E}(\mathcal{F}(S))$ katıdır. $\bar v = s_1, \dots, s_n$ olan bir $v$ sözcüğü için şöyle tanımlayalım:
$$ N(v) = \Lambda(s_1) \otimes \Lambda(s_2) \otimes \dots \otimes \Lambda(s_n) , $$
$n = 0$ için de $N(v) = I$ olsun. $\mathcal{D}$ katı olduğundan paranteze ihtiyacımız yoktur ve $N(v \otimes w) = N(v) \otimes N(w)$ olur. $\varphi_v \colon N(v) \to \Lambda(v)$ izomorfizmalarını özyinelemeyle tanımlarız. Bir harf için $\varphi_s$ birim morfizmadır. $I$ sözcüğü için $\varphi_0 \colon I \to \Lambda(I)$ dönüşümüdür. Bir çarpım için şudur:
$$ \varphi_{v \otimes w} = \varphi_{v, w} \circ (\varphi_v \otimes \varphi_w) \colon N(v) \otimes N(w) \to \Lambda(v) \otimes \Lambda(w) \to \Lambda(v \otimes w) . $$ {#eq:mlch-phi-recursion}

*İddia.* Her $f \colon v \to w$ formel morfizması için şu geçerlidir:
$$ \Lambda(f) \circ \varphi_v = \varphi_w . $$ {#eq:mlch-claim}
Her iki taraf da $N(v) = N(w)$ nesnesinden başlar. İddiayı önce üreteçler için, sonra da onları birleştirme yolları için kontrol ederiz.

*Birleştirici.* İki parantezleme şunları verir:
$$ \begin{aligned} \varphi_{(u \otimes v) \otimes w} &= \varphi_{u \otimes v, w} \circ (\varphi_{u, v} \otimes 1) \circ (\varphi_u \otimes \varphi_v \otimes \varphi_w) , \\ \varphi_{u \otimes (v \otimes w)} &= \varphi_{u, v \otimes w} \circ (1 \otimes \varphi_{v, w}) \circ (\varphi_u \otimes \varphi_v \otimes \varphi_w) . \end{aligned} $$
$\mathcal{D}$'nin birleştiricisi birim morfizmadır. Dolayısıyla @def:mcc-monoidal-functor içindeki birinci denklem $\Lambda$ için $\Lambda(\alpha_{u, v, w}) \circ \varphi_{u \otimes v, w} \circ (\varphi_{u, v} \otimes 1) = \varphi_{u, v \otimes w} \circ (1 \otimes \varphi_{v, w})$ olur. $\varphi_u \otimes \varphi_v \otimes \varphi_w$ ile bileşke alırız ve $\alpha_{u, v, w}$ için iddiayı elde ederiz. @fig:mlch-ladder bu adımı üç harf için gösterir.

*Birim dönüşümleri.* $\varphi_{I \otimes v} = \varphi_{I, v} \circ (\varphi_0 \otimes \varphi_v) = \varphi_{I, v} \circ (\varphi_0 \otimes 1) \circ \varphi_v$ eşitliği vardır. @def:mcc-monoidal-functor içindeki ikinci denklem, $\mathcal{D}$'de $\lambda = 1$ ile, $\Lambda(\lambda_v) \circ \varphi_{I, v} \circ (\varphi_0 \otimes 1) = 1$ olduğunu söyler. Dolayısıyla $\Lambda(\lambda_v) \circ \varphi_{I \otimes v} = \varphi_v$ olur. Üçüncü denklem $\rho_v$ için iddiayı verir.

*Birleştirmeler.* İddia birim morfizmalar için geçerlidir. $f \colon u \to v$ ve $g \colon v \to w$ için geçerliyse $\Lambda(g \circ f) \circ \varphi_u = \Lambda(g) \circ \varphi_v = \varphi_w$ olur. $f \colon v \to w$ için geçerliyse $\Lambda(f^{-1}) \circ \varphi_w = \Lambda(f)^{-1} \circ \Lambda(f) \circ \varphi_v = \varphi_v$ olur. $f \colon v \to w$ ve $f' \colon v' \to w'$ için geçerliyse $\varphi$'nin doğallığı şunu verir:
$$ \Lambda(f \otimes f') \circ \varphi_{v \otimes v'} = \varphi_{w, w'} \circ (\Lambda(f) \otimes \Lambda(f')) \circ (\varphi_v \otimes \varphi_{v'}) = \varphi_{w, w'} \circ (\varphi_w \otimes \varphi_{w'}) = \varphi_{w \otimes w'} . $$
Her formel morfizma bu yollarla kurulur, bu yüzden @eq:mlch-claim hepsi için geçerlidir.

*Biriciklik.* $f, g \colon v \to w$ formel morfizmalar olsun. @eq:mlch-claim gereğince $\Lambda(f) = \varphi_w \circ \varphi_v^{-1} = \Lambda(g)$ olur. $\Lambda$ funktörü sadıktır, bu yüzden $f = g$ olur.
:::

::: figure fig:mlch-ladder {fig=f14-mlch-ladder width=0.95}
Birleştirici için iddia. İki sütun, $v = (a \otimes b) \otimes c$ ve $w = a \otimes (b \otimes c)$ olmak üzere, $\varphi_v$ ve $\varphi_w$ için tariflerdir. Aynı $N$ nesnesinden başlarlar ve önce çarpanlardan ikisini birleştirirler: solda $a, b$, sağda $b, c$. Son satır $\Lambda(\alpha)$'dır. Dıştaki kare, katı kategorinin birleştiricisinin yerinde bir birim morfizma bulunmak üzere, bir monoidal funktörün üç çarpan için kuralıdır.
:::

::: proof
*@cor:mlch-diagrams için ispat.* @thm:mlch-coherence gereğince $\mathcal{F}(S)$ içinde $f = g$ olur, dolayısıyla $f(X) = \operatorname{ev}_X(f) = \operatorname{ev}_X(g) = g(X)$ olur. Bir formel diyagram, $\mathcal{F}(S)$ içindeki bir diyagramın görüntüsüdür ve orada kaynağı ve hedefi aynı olan herhangi iki bileşke eşittir.

Madde 2 için $h_s \colon X_s \to Y_s$, $\mathcal{C}$'nin morfizmaları olsun. Bir $v$ sözcüğü için $v(h) \colon v(X) \to v(Y)$, her harfin yerine $h_s$ ve her $I$'nın yerine $1_I$ koyduğumuzda elde ettiğimiz morfizma olsun. $w(h) \circ f(X) = f(Y) \circ v(h)$ olduğunu göstermeliyiz. $f = \alpha$, $\lambda$ ya da $\rho$ için bu, bu dönüşümlerin $\mathcal{C}$'deki doğallığıdır. Bu özellik terslere, bileşkelere ve yer değiştirme yasası gereğince tensör çarpımlarına geçer.
:::

Bu, @thm:mlch-strictification ile birlikte, tutarlılık teoremini F6'nın ifade ettiği biçimde ispatlar (@thm:mcc-coherence). Beşgeni, üçgeni ve Kelly'nin teoremini kullandık, başka hiçbir şey kullanmadık.

## Nasıl kullanılır

::: example ex:mlch-one-line (Tek satırda bir denklem)
Bir monoidal kategoride $((A \otimes I) \otimes B) \otimes C$ nesnesinden $A \otimes (B \otimes C)$ nesnesine giden iki dönüşümü karşılaştıralım. Birincisi birimi hemen kaldırır, sonra parantezleri taşır:
$$ \alpha_{A, B, C} \circ ((\rho_A \otimes 1_B) \otimes 1_C) . $$
İkincisi önce parantezleri taşır, birimi en sonda kaldırır:
$$ (1_A \otimes \lambda_{B \otimes C}) \circ (1_A \otimes \alpha_{I, B, C}) \circ \alpha_{A, I \otimes B, C} \circ (\alpha_{A, I, B} \otimes 1_C) . $$
Her ikisi de $((a \otimes I) \otimes b) \otimes c$ sözcüğünden $a \otimes (b \otimes c)$ sözcüğüne giden formel morfizmalardır, bu yüzden @cor:mlch-diagrams gereğince eşittirler. Elle yapılan bir ispat sırasıyla @thm:mnct-kelly içindeki birinci denklemi, $\alpha$'nın doğallığını ve üçgeni kullanır.
:::

*Bu cilt için bir uzlaşım.* Buradan itibaren $A \otimes B \otimes C$ ifadesini parantezsiz yazarız, $I \otimes A$ ve $A \otimes I$ yerine de $A$ yazarız. Tutarlılık teoreminin izin verdiği her yerde formüllerde $\alpha$, $\lambda$ ve $\rho$'yu yazmayız. Parantezsiz bir formül, gereken yerlere parantezler ve formel morfizmalar koyduğumuzda elde ettiğimiz herhangi bir formülün yerine geçer. Kaynağın ve hedefin parantezlerini sabitledikten sonra, @cor:mlch-diagrams gereğince bunu yapmanın her yolu aynı morfizmayı verir. Örneğin $f \colon A \otimes B \to C$ ve $g \colon D \to B \otimes E$ olsun. Şu formülde
$$ (f \otimes 1_E) \circ (1_A \otimes g) \colon A \otimes D \to C \otimes E $$
bir boşluk vardır, çünkü $1_A \otimes g$ morfizması $A \otimes (B \otimes E)$ nesnesinde biter, $f \otimes 1_E$ ise $(A \otimes B) \otimes E$ nesnesinde başlar. Buraya uyan yalnız bir formel morfizma vardır: $\alpha_{A, B, E}^{-1}$. Bu bölümün geri kalanında konu bu dönüşümlerin kendisidir ve onları yazmayı sürdürürüz.

::: check chk:mlch-coherence
1. İspatta $\Lambda$'nın sadık olmasına nerede, $\mathcal{D}$'nin katı olmasına nerede ihtiyaç duyarız?
2. $\lambda_I = \rho_I$ eşitliği @cor:mlch-diagrams için bir özel durum mudur? Bunu @thm:mnct-kelly içindeki üçüncü denklemin bir ispatı olarak kullanabilir miydik?
3. İspattaki $n_v$ dönüşümünü $v = (a \otimes b) \otimes (c \otimes d)$ için yazın.
:::
