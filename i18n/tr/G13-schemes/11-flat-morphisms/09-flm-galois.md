---
title: "Galois inişi"
source: content/G13-schemes/11-flat-morphisms/09-flm-galois.md
source_hash: "b2b80115"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yarı doğrusal etkiler

$L/K$, [[galois-group|Galois grubu]] $G$ olan sonlu bir Galois cisim genişlemesi olsun. $K \to L$ dönüşümü sadık düzdür, dolayısıyla @thm:flm-descent uygulanır. Bu durumda bir iniş verisi, $G$ grubunun bir etkisidir.

$G$'nin bir $V$ $L$-vektör uzayı üzerindeki bir *yarı doğrusal etkisi*, $G$'nin $V$'nin toplamsal grubu üzerindeki, şunu sağlayan bir etkisidir:
$$ s(cv) = s(c)s(v) \qquad (s \in G,\ c \in L,\ v \in V) . $$ {#eq:flm-semilinear}
Örneğin bir $W$ $K$-vektör uzayı için $G$, $L \otimes_K W$ üzerinde $s(c \otimes w) = s(c) \otimes w$ ile etki eder. Bütün $s \in G$'lerin sabit bıraktığı vektörlerin $V^G$ kümesi, $V$'nin bir $K$-alt uzayıdır.

Sözlük şudur. $L \otimes_K L \to \prod_{s \in G} L$, $a \otimes b \mapsto (s(a)b)_s$ dönüşümü, @thm:ftgt-dedekind gereğince bir izomorfizmadır. Demek ki $L \otimes_K L$-doğrusal bir $\varphi : V \otimes_K L \to L \otimes_K V$ dönüşümü, $\varphi_s(cv) = s(c)\varphi_s(v)$ olan toplamsal $\varphi_s : V \to V$ dönüşümlerinin bir ailesidir ve koçevrim koşulu $\varphi_{st} = \varphi_s\varphi_t$ olur. Bu, bir yarı doğrusal etkidir. Doğrudan bir ispat veriyoruz.

::: theorem thm:flm-galois (Vektör uzayları için Galois inişi) {lean="none: Mathlib has no Galois descent for vector spaces"}
$V$, üzerinde $G$'nin bir yarı doğrusal etkisi olan, herhangi bir boyutta bir $L$-vektör uzayı olsun. O zaman
$$ \lambda : L \otimes_K V^G \to V, \qquad c \otimes v \mapsto cv $$ {#eq:flm-galois}
$L$-vektör uzaylarının bir izomorfizmasıdır ve $G$'nin etkileriyle uyumludur. Özel olarak $\dim_K V^G = \dim_L V$'dir.
:::

::: proof
*Birebir.* $V^G$'nin, $K$ üzerinde bağımsız olan vektörlerinin $L$ üzerinde bağımsız olduğunu gösteriyoruz. Olmadığını varsayalım. $v_i \in V^G$'ler $K$ üzerinde bağımsız, $c_i \in L$'lerin en az biri $0$'dan farklı ve $r$ mümkün olduğunca küçük olmak üzere bir $c_1v_1 + \dots + c_rv_r = 0$ bağıntısı alın. O zaman bütün $c_i \neq 0$'dır ve $c_1 = 1$ alabiliriz. $s \in G$ için $s$'yi uygulayıp çıkarırız. Bu, $\sum_{i \ge 2} (s(c_i) - c_i)v_i = 0$ verir. Bu bağıntı daha kısadır, dolayısıyla bütün $i$ ve $s$'ler için $s(c_i) = c_i$'dir. Bu yüzden $c_i \in K$'dir ve bu, $K$ üzerindeki bağımsızlıkla çelişir.

*Örten.* $G = \{s_1, \dots, s_n\}$ olsun ve $c_1, \dots, c_n$, $L$'nin $K$ üzerinde bir tabanı olsun. $v \in V$ için
$$ w_i = \sum_{j = 1}^{n} s_j(c_iv) = \sum_{j = 1}^{n} s_j(c_i)s_j(v) $$
vektörleri $V^G$'dedir. $(s_j(c_i))_{i,j}$ matrisi tersinirdir: bütün $i$'ler için bir $\sum_j a_js_j(c_i) = 0$ bağıntısı, $L$ üzerinde $\sum_j a_js_j = 0$ verirdi ve [[independence-of-characters|karakterlerin bağımsızlığı]] gereğince bütün $a_j$'ler $0$'dır (@thm:ftgt-dedekind). Demek ki her $s_j(v)$, $w_i$'lerin, katsayıları $L$'de olan bir doğrusal bileşimidir. $s_j$'lerden biri birim dönüşümdür, dolayısıyla $v$, $\lambda$'nın görüntüsündedir.

Uyumluluk, $v \in V^G$ için @eq:flm-semilinear eşitliğidir.
:::

Demek ki $W \mapsto L \otimes_K W$ ve $V \mapsto V^G$, izomorfizma farkıyla birbirinin tersidir. Buna **Galois inişi** (Galois descent) denir.

::: example ex:flm-real-structure (Karmaşık düzlem üzerinde iki yarı doğrusal dönüşüm)
$K = \mathbb{R}$, $L = \mathbb{C}$ ve $V = \mathbb{C}^2$ olsun. $G$'nin bir etkisi, $\sigma(cv) = \bar{c}\sigma(v)$ ve $\sigma^2 = \operatorname{id}$ olan tek bir $\sigma$ dönüşümüyle verilir.

$\sigma(z, w) = (\bar{w}, \bar{z})$ için sabit kalan vektörler, $z \in \mathbb{C}$ olmak üzere $(z, \bar{z})$'dir. Bunlar, tabanı $(1, 1)$, $(i, -i)$ olan bir gerçek düzlem oluşturur ve bu aynı zamanda $\mathbb{C}^2$'nin bir karmaşık tabanıdır. Bu, $\mathbb{C}^2$ üzerinde, standart $\mathbb{R}^2$ olmayan bir gerçek yapıdır.

$j(z, w) = (-\bar{w}, \bar{z})$ dönüşümü de yarı doğrusaldır, ama $j^2 = -\operatorname{id}$'dir. Demek ki $G$'nin bir etkisi değildir ve sabit bıraktığı biricik vektör $0$'dır. Ama $\mathbb{C}^2$'deki *doğrular* üzerinde $j$'nin karesi birim dönüşümdür. Bu, gerçek noktası olmayan bir eğri verecektir.
:::

## Formlar

$X$, $K$ üzerinde bir şema olsun. $K$ üzerindeki bir $Y$ şemasına, $Y_L$ ve $X_L$, $L$ üzerinde izomorf ise, $L/K$ genişlemesi için $X$'in bir formu, genel olarak **şemanın formu** (form of a scheme) denir. $K$ üzerindeki iki farklı şema $L$ üzerinde eşit hâle gelebilir ve $G$ grubu farkı görür. $G$, $Y_L = Y \times_{\operatorname{Spec} K} \operatorname{Spec} L$ üzerinde ikinci çarpan aracılığıyla etki eder. $s \in G$ için $\rho_s$, $Y_L$'nin $s^{-1} : L \to L$'den gelen otomorfizması olsun. O zaman $\rho_{st} = \rho_s\rho_t$'dir.

::: proposition prop:flm-galois-morphisms (Morfizmalar iner) {lean="none: the proof needs Galois descent for vector spaces, which Mathlib does not have"}
$X$ ve $Y$, $K$ üzerinde şemalar olsun. $f \mapsto f_L$ taban değişimi, $K$ üzerindeki $X \to Y$ morfizmalarından, $L$ üzerindeki, bütün $s \in G$ için $g\rho_s = \rho_sg$ olan $g : X_L \to Y_L$ morfizmalarına bir birebir eşlemedir.
:::

::: proof
$q : X_L \to X$ izdüşüm olsun. @eq:fpr-base-change gereğince $L$ üzerindeki bir $g : X_L \to Y_L$ morfizması, $K$ üzerindeki bir $g' : X_L \to Y$ morfizmasıyla aynı şeydir. $g$ üzerindeki koşul, bütün $s$'ler için $g'\rho_s = g'$ demektir. Böyle bir $g'$'nün, yalnız bir $f : X \to Y$ için $f \circ q$ olduğunu göstermeliyiz.

$\operatorname{Spec} R \subseteq X$ açık ve $R' = R \otimes_K L$ olsun. O zaman $R = (R')^G$'dir, çünkü $R'$'nün elemanlarını $R$'nin $K$ üzerindeki bir tabanında yazabiliriz. $q$ morfizması sonlu ve örtendir, dolayısıyla kapalıdır (@prop:mph-finite-closed). Lifleri $G$'nin yörüngeleridir. Gerçekten, $\mathfrak{P}, \mathfrak{P}'$, $R'$'nün, $R$'nin aynı asalı üzerindeki asalları olsun. $a \in \mathfrak{P}'$ için $\prod_s s(a)$ çarpımı $\mathfrak{P}' \cap R \subseteq \mathfrak{P}$'dedir, dolayısıyla $a$, $s(\mathfrak{P})$ asallarından birindedir. Asaldan kaçınma (@prop:kpit-avoidance) gereğince bir $s$ için $\mathfrak{P}' \subseteq s(\mathfrak{P})$'dir ve bu asallar @prop:intx-incomparability gereğince eşittir.

Demek ki $g'$, $q$'nun lifleri üzerinde sabittir. $g' = fq$ olan biricik bir $f$ küme dönüşümü vardır ve $q$ kapalı ve örten olduğundan $f$ süreklidir. $h$, bir $W \subseteq Y$ açık kümesi üzerinde bir fonksiyon ise $q^{-1}(f^{-1}(W))$'ye geri çekmesi $G$ tarafından sabit bırakılır, dolayısıyla $f^{-1}(W)$ üzerinde bir fonksiyondur. Saplar üzerindeki dönüşümler yereldir, çünkü $q$'nun yerel homomorfizmalarıyla bileşkeleri $g'$'nünkilerdir. Bu, $f$'yi şemaların bir morfizması yapar ve $f$, $g' = fq$ olan biricik morfizmadır.
:::

$g$ bir izomorfizma ise $g^{-1}$ de $\rho_s$'lerle değişmelidir, dolayısıyla $f$ bir izomorfizmadır. Bu yüzden $X$'in bir formu, izomorfizma farkıyla, $G$'nin $X_L$ üzerindeki, bu formdan gelen etkisiyle belirlenir.

## Gerçek noktası olmayan bir konik

::: example ex:flm-conic (Projektif doğrunun iki formu)
$Q \subseteq \mathbb{P}^2_{\mathbb{R}}$, $x^2 + y^2 + z^2 = 0$ koniği olsun. Hiçbir gerçek noktası yoktur, dolayısıyla $\mathbb{P}^1_{\mathbb{R}}$'ye izomorf değildir. $\mathbb{C}$ üzerinde şu morfizma vardır:
$$ \mathbb{P}^1_{\mathbb{C}} \to Q_{\mathbb{C}}, \qquad (u : v) \mapsto \bigl(u^2 - v^2 : 2uv : i(u^2 + v^2)\bigr) , $$ {#eq:flm-conic}
çünkü $(u^2 - v^2)^2 + (2uv)^2 = (u^2 + v^2)^2$'dir. Üç form, $2$ dereceli formların bir tabanıdır. Demek ki bu, @ex:lbd-twisted-cubic içindeki gibi, düzleme bir kapalı daldırmadır ve görüntüsü, bir tamlık şeması olan $Q_{\mathbb{C}}$ eğrisidir. Bu yüzden $Q$, $\mathbb{P}^1_{\mathbb{R}}$'nin bir formudur.

$Q_{\mathbb{C}}$ üzerindeki karmaşık eşlenik alma, $u, v$ koordinatlarında nedir? @eq:flm-conic içinde $(u, v)$ yerine $(-\bar{v}, \bar{u})$ koyarsak
$$ (\bar{v}^2 - \bar{u}^2 : -2\bar{u}\bar{v} : i(\bar{u}^2 + \bar{v}^2)) = (\bar{u}^2 - \bar{v}^2 : 2\bar{u}\bar{v} : -i(\bar{u}^2 + \bar{v}^2)) , $$
yani eşlenik noktayı elde ederiz. Demek ki eşlenik alma $(u : v) \mapsto (-\bar{v} : \bar{u})$'dur. Bu, @ex:flm-real-structure örneğinin $j$ dönüşümünün doğrular üzerindeki hâlidir. $c = u/v$ koordinatında $c \mapsto -1/\bar{c}$'dir.
:::

Karmaşık sayılar küresi üzerinde $c \mapsto -1/\bar{c}$ antipodal dönüşümdür (@fig:flm-conic). Sabit noktası yoktur ve bu, yine $Q$'nun gerçek noktası olmadığı olgusudur. $\mathbb{P}^1_{\mathbb{R}}$ için eşlenik alma $c \mapsto \bar{c}$'dir; bu, kürenin, sabit noktaları bir çember oluşturan bir yansımasıdır. İki durumda da eğrinin bir kapalı noktası eşlenik almanın bir yörüngesidir: bir sabit nokta ya da kalan sınıfı cismi $\mathbb{C}$ olan bir nokta çifti. $\mathbb{P}^1_{\mathbb{R}}$'nin $\mathbb{C}$ üzerinde üçüncü bir formu yoktur (@exr:flm-real-forms).

::: figure fig:flm-conic {fig=g13-flm-conic width=0.9}
Karmaşık noktaların küresi üzerinde karmaşık eşlenik alma. Solda: $x^2 + y^2 + z^2 = 0$ koniği için antipodal dönüşümdür ve her nokta yer değiştirir. Sağda: $\mathbb{P}^1_{\mathbb{R}}$ için bir yansımadır ve bir çemberin noktaları sabit kalır. İçi boş noktalar kürenin arkasındadır.
:::

::: check chk:flm-galois
1. $\sigma(z) = i\bar{z}$'nin, Galois grubunun $\mathbb{C}$ üzerinde bir yarı doğrusal etkisi olduğunu gösterin. Sabit kalan vektörleri bulun.
2. $X$, $\operatorname{Spec} \mathbb{R}$'nin iki kopyası olsun. $X$'in $\mathbb{C}$ üzerinde, $X$'e izomorf olmayan bir formunu bulun. İki nokta üzerindeki etki nedir?
3. $\mathbb{R}$ üzerindeki $x^2 + y^2 = z^2$ koniği $Q$'ya mı, yoksa $\mathbb{P}^1_{\mathbb{R}}$'ye mi izomorftur?
4. @eq:flm-galois içinde $G$, $V = L^n$ üzerinde $s(c_1, \dots, c_n) = (c_1, \dots, c_n)$ ile etki etsin. Teorem $L \neq K$ için neden uygulanmaz?
:::
