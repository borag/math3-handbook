---
title: Kapalı ve rijit
source: content/F14-monoidal-categories/06-rigid-categories/04-rgpv-closed.md
source_hash: "9382e739"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$V$'den $W$'ye doğrusal dönüşümler bir vektör uzayı oluşturur ve sonlu boyutta bu uzay $W \otimes V^*$'dır. Dualler varsa her iç hom böyle bir çarpımdır.

## İç hom

::: proposition prop:rgpv-rigid-closed (Rijit kategoriler kapalıdır)
$\mathcal{C}$, her nesnesinin bir sol duali olan bir monoidal kategori olsun. O zaman $\mathcal{C}$, $[X, Z] = Z \otimes X^*$ ve $1_Z \otimes \operatorname{ev}_X \colon [X, Z] \otimes X \to Z$ değerlendirmesiyle bir kapalı monoidal kategoridir.
:::

::: proof
@thm:rgpv-dual-adjunction gereğince $- \otimes X^*$, $1_Z \otimes \operatorname{ev}_X$ kobirimiyle $- \otimes X$'in sağ eşleniğidir. Bu, @def:mcc-closed tanımıdır.
:::

Karşıtı doğru değildir. Kümeler kategorisi $[X, Z] = \operatorname{Map}(X, Z)$ ile kapalıdır, ama yalnızca tek elemanlı kümelerin dualleri vardır.

## Tamlık

Modüllerin tensör çarpımı sağdan tamdır ve genel olarak soldan tam değildir. Doğru yandaki bir dual, eksik yarıyı verir.

::: proposition prop:rgpv-exact (Dualler tensör çarpımını iki yandan tam yapar)
$\mathcal{C}$, $\otimes$ her değişkende toplamsal olacak şekilde bir monoidal yapısı olan bir Abel kategorisi olsun.

1. $X$'in bir sol duali varsa $- \otimes X$ sağdan tam, $X \otimes -$ soldan tamdır.
2. $X$'in bir sağ duali varsa $- \otimes X$ soldan tam, $X \otimes -$ sağdan tamdır.
3. $\mathcal{C}$ rijitse $\otimes$ her değişkende iki yandan tamdır. Ayrıca $X \mapsto X^*$ iki yandan tamdır: bir $0 \to A \to B \to C \to 0$ kısa tam dizisi bir $0 \to C^* \to B^* \to A^* \to 0$ kısa tam dizisi verir.
:::

::: proof
*Madde 1 ve 2.* Bir sol eşlenik sağdan tam, bir sağ eşlenik soldan tamdır (@prop:abc-adjoint-exact). $X$'in bir sol duali varsa, @thm:rgpv-dual-adjunction gereğince $- \otimes X$ bir sol eşlenik, $X \otimes -$ bir sağ eşleniktir. $X$'in bir sağ duali varsa ayna görüntüsü gereğince $X \otimes -$ bir sol eşlenik, $- \otimes X$ bir sağ eşleniktir.

*Madde 3.* Birinci iddia, madde 1 ve 2'nin birleşimidir. $D(X) = X^*$ ve $D(f) = f^*$ olan $D \colon \mathcal{C}^{\mathrm{op}} \to \mathcal{C}$ funktörü, @prop:rgpv-mates içindeki madde 2 gereğince tam sadıktır. Her $Y$ nesnesi $({}^*Y)^*$'a izomorftur. Demek ki $D$ bir denkliktir (@thm:eqv-criterion). @eq:rgpv-mate gereğince toplamsaldır. Bir denklik hem bir sol hem bir sağ eşleniktir, dolayısıyla $D$ iki yandan tamdır. $0 \to C \to B \to A \to 0$ dizisi $\mathcal{C}^{\mathrm{op}}$'un bir kısa tam dizisidir ve $D$ onu iddia edilen diziye gönderir.
:::

$\mathsf{Mod}_R$ ve sonlu üreteçli projektif bir modül için bu, @prop:injf-projective-flat önermesinin bir parçasıdır: böyle bir modül düzdür.

::: definition def:rgpv-tensor-category (Tensör kategorisi)
$K$ bir cisim olsun. $K$ üzerinde bir **tensör kategorisi** (tensor category), $\operatorname{End}(I) = K$ olan, $K$ üzerinde rijit bir doğrusal monoidal kategori olan ve her nesnesinin uzunluğu sonlu, her $\operatorname{Hom}(X, Y)$ uzayının boyutu sonlu olan bir Abel kategorisidir.
:::

Alt nesnelerin $0 = X_0 \subsetneq X_1 \subsetneq \dots \subsetneq X_n = X$ zincirlerinin $n$ uzunluğu için bir sınır varsa bir nesnenin uzunluğu sonludur. Bir örnek, $V^*$'ın dual temsil olduğu $\operatorname{Rep}_K(G)$'dir (@exr:rgpv-representation). Bir başkası, $\mathsf{Vect}_K(G, \omega)$'nın sonlu boyutlu nesnelerinin kategorisidir. Bu kategorideki her doğru tersinirdir, dolayısıyla dualleri vardır (@exr:rgpv-invertible) ve duallenebilir nesnelerin sonlu bir doğrudan toplamı duallenebilirdir.

## Birim basittir

Bir tensör kategorisinde $\operatorname{End}(I)$ bir cisimdir. Bu, bir halka üzerinde bir koşuldur, ama $I$'nın $0$ ve $I$ dışında alt nesnesi olmadığını söyler.

::: proposition prop:rgpv-unit-simple (Birim basittir)
$\mathcal{C}$, $\otimes$ her değişkende toplamsal olmak üzere, Abel kategorisi olan bir rijit monoidal kategori olsun. $\operatorname{End}(I)$ bir cisimse $I$ basit bir nesnedir.
:::

::: proof
$1_I \neq 0$ olduğundan $I \neq 0$ olur. $i \colon U \to I$ bir monomorfizma, $q \colon I \to V$ de onun koçekirdeği olsun. Plan şudur: $I$'nın, $U \otimes U = 0$ olan bir $U$ alt nesnesinin $0$ olduğunu gösteririz. Sonra $I$'yı $U$'ya ve bir tümleyene parçalarız. Parçalanış, bir cismin bir idempotentidir. $\otimes$'in her değişkende iki yandan tam olmasını kullanırız (@prop:rgpv-exact).

*Adım 1: $U \otimes U = 0$ ise $U = 0$ olur.* $q \otimes 1_U \colon U \to V \otimes U$ morfizması bir epimorfizma, $1_V \otimes i \colon V \otimes U \to V$ ise bir monomorfizmadır. Bileşkeleri $q \otimes i = q \circ i = 0$'dır. Demek ki $V \otimes U = 0$ olur. $U \otimes U \to U \to V \otimes U \to 0$ tam dizisi gereğince $i \otimes 1_U \colon U \otimes U \to U$ morfizması bir epimorfizmadır. Kaynağı $0$ ise $U = 0$ olur.

*Adım 2: tümleyen.* $i^* \colon I \to U^*$ eşi, @prop:rgpv-exact içindeki madde 3 gereğince bir epimorfizmadır. $n \colon N \to I$ onun çekirdeği olsun. İddiamız $U \otimes N = 0$ olduğudur. Önce
$$ (n \otimes 1_{U^*}) \circ (1_N \otimes i^*) = n \otimes i^* = i^* \circ n = 0 , $$
olur ve $n \otimes 1_{U^*}$ bir monomorfizmadır, dolayısıyla $1_N \otimes i^* = 0$ olur. @eq:rgpv-slide gereğince $i^* = (i \otimes 1_{U^*}) \circ \operatorname{coev}_U$'dur. Demek ki $1_N \otimes i^*$, $1_N \otimes i \colon N \otimes U \to N$'nin @eq:rgpv-bend-right birebir eşlemesi altındaki görüntüsüdür. Buradan $1_N \otimes i = 0$ elde edilir. Bu bir monomorfizmadır, dolayısıyla $N \otimes U = 0$ olur. Şimdi $i \otimes n = i \circ (1_U \otimes n)$, $W = U \otimes N$'den $I$'ya bir monomorfizmadır ve $W \otimes W = U \otimes (N \otimes U) \otimes N = 0$ olur. $W$ için adım 1 gereğince $W = 0$ elde ederiz.

*Adım 3: parçalanış.* Adım 2 ve $0 \to U \otimes N \to U \to U \otimes U^* \to 0$ tam dizisi gereğince $j = 1_U \otimes i^* \colon U \to U \otimes U^*$ morfizması bir izomorfizmadır. Onu $\operatorname{coev}_U \circ i$ ile karşılaştırırız:
$$ (i \otimes 1_{U^*}) \circ \operatorname{coev}_U \circ i = i^* \circ i = i \otimes i^* = (i \otimes 1_{U^*}) \circ j . $$
$i \otimes 1_{U^*}$ bir monomorfizma olduğundan $\operatorname{coev}_U \circ i = j$ olur. $p = j^{-1} \circ \operatorname{coev}_U \colon I \to U$ olsun. O zaman $p \circ i = 1_U$ olur, dolayısıyla $i p$, $\operatorname{End}(I)$'nın bir idempotentidir. Bir cisimde bu $0$ ya da $1$'dir. $i p = 0$ ise $i = i p i = 0$ ve $U = 0$ olur. $i p = 1$ ise $i$ bir epimorfizmadır ve $U = I$ olur.
:::

$\operatorname{End}(I)$ üzerindeki varsayım gereklidir. İki cismin bir $K \times K$ çarpımı için sonlu üreteçli modüller bir rijit Abel kategorisi oluşturur ve $K \times K$ birimi, iki basit modülün toplamıdır.

::: corollary cor:rgpv-faithful (Uzaylara giden iki yandan tam funktörler sadıktır)
$\mathcal{C}$, @prop:rgpv-unit-simple içindeki gibi olsun ve $F \colon \mathcal{C} \to \mathsf{Vect}_K$, bir $K$ cismi için, iki yandan tam bir güçlü monoidal funktör olsun. O zaman her $F(X)$ sonlu boyutludur, $X \neq 0$ için $F(X) \neq 0$ olur ve $F$ sadıktır.
:::

::: proof
@prop:rgpv-functor-dual gereğince $F(X)$'in bir sol duali vardır, dolayısıyla @thm:rgpv-dualizable-modules gereğince boyutu sonludur. $X \neq 0$ olsun. $\operatorname{ev}_X$, $0$ olsaydı @eq:rgpv-zigzag gereğince $1_X = 0$ olurdu. Demek ki $\operatorname{ev}_X \neq 0$'dır ve $I$ basit olduğundan bir epimorfizmadır. İki yandan tam $F$ funktörü epimorfizmaları korur, dolayısıyla $F(X^*) \otimes F(X) \to F(I) \cong K$ örtendir ve $F(X) \neq 0$ olur. Şimdi $f \colon X \to Y$ sıfırdan farklı ve görüntüsü $J \neq 0$ olsun. İki yandan tamlık gereğince $F(f)$'nin görüntüsü $F(J) \neq 0$'a izomorftur, dolayısıyla $F(f) \neq 0$ olur. $F$ toplamsal olduğundan sadıktır.
:::

::: lemma lem:rgpv-length (Uzaylara giden bir funktör uzunluğu sınırlar)
$\mathcal{A}$ bir Abel kategorisi ve $F \colon \mathcal{A} \to \mathsf{Vect}_K$, değerlerinin boyutu sonlu olan, iki yandan tam ve sadık bir funktör olsun. O zaman her $X$ nesnesinin uzunluğu sonludur ve en çok $\dim F(X)$'tir.
:::

::: proof
$0 = X_0 \subsetneq X_1 \subsetneq \dots \subsetneq X_n = X$ alt nesnelerin bir zinciri olsun. $Q_k = X_k / X_{k-1}$ bölüm nesneleri $0$ değildir, dolayısıyla $1_{Q_k} \neq 0$ ve, $F$ sadık olduğundan, $1_{F(Q_k)} \neq 0$ olur. İki yandan tamlık gereğince $\dim F(X) = \sum_k \dim F(Q_k) \ge n$ olur.
:::

## Bir projektif üreteç

Bir Abel kategorisi ne zaman bir modül kategorisidir? Bir Abel kategorisinin bir $P$ nesnesine, $\operatorname{Hom}(P, -)$ iki yandan tam ise *projektif*, $\operatorname{Hom}(P, -)$ sadık ise *üreteç* denir.

::: lemma lem:rgpv-generator (Projektif üreteçler)
$\mathcal{A}$, bütün $\operatorname{Hom}(X, Y)$ uzaylarının boyutu sonlu olan, $K$-doğrusal bir Abel kategorisi olsun. $P$ bir projektif üreteç ve $A = \operatorname{End}(P)^{\mathrm{op}}$ olsun. O zaman $H = \operatorname{Hom}(P, -)$, $\mathcal{A}$'dan sonlu boyutlu sol $A$-modülleri kategorisine bir denkliktir.
:::

::: proof
$\operatorname{End}(P)$ cebiri $H(Y)$ üzerinde sağdan $h \cdot a = h \circ a$ ile etki eder. Demek ki $H(Y)$ sonlu boyutlu bir sol $A$-modülüdür ve $H(P) = A$'dır. $H$ funktörü $K$-doğrusaldır ve iki yandan tamdır. Plan şudur: her nesneye $P$'nin kuvvetleriyle bir sunum veririz ve iddiaları $P$'den bütün nesnelere taşırız.

*Sunumlar.* $h_1, \dots, h_n$, $H(Y)$'nin bir tabanı ve $h \colon P^n \to Y$, bileşenleri bunlar olan morfizma olsun. $c \colon Y \to C$ onun koçekirdeği olsun. Her $h' \in H(Y)$, $h_i$'lerin bir doğrusal kombinasyonudur, dolayısıyla $c \circ h' = 0$ olur. Buradan $H(c) = 0$ ve, $P$ bir üreteç olduğundan, $c = 0$ elde edilir. Demek ki $h$ bir epimorfizmadır. $h$'nin çekirdeği için aynısını yapar ve bir $P^m \to P^n \to Y \to 0$ tam dizisi elde ederiz.

*$P$'nin kuvvetleri için tam ve sadık.* $A$-modüllerinin bir $\varphi \colon A \to H(Y)$ doğrusal dönüşümü $g = \varphi(1_P)$ ile belirlenir ve $\varphi(a) = g \circ a = H(g)(a)$ olur. Demek ki $H \colon \operatorname{Hom}(P, Y) \to \operatorname{Hom}_A(H(P), H(Y))$ bir birebir eşlemedir. $H$ sonlu toplamları koruduğundan aynısı $P$'nin yerine $P^n$ için de geçerlidir.

*Tam ve sadık.* $P^m \to P^n \to Y \to 0$ tam olsun ve $Z$ bir nesne olsun. $\operatorname{Hom}(-, Z)$ ve $\operatorname{Hom}_A(-, H(Z))$ soldan tam (@thm:abc-hom-left-exact) ve $H$ iki yandan tam olduğundan iki tam satırımız vardır:
$$ \begin{array}{ccccccc} 0 & \to & \operatorname{Hom}(Y, Z) & \to & \operatorname{Hom}(P^n, Z) & \to & \operatorname{Hom}(P^m, Z) \\ & & \downarrow & & \downarrow & & \downarrow \\ 0 & \to & \operatorname{Hom}_A(H(Y), H(Z)) & \to & \operatorname{Hom}_A(H(P^n), H(Z)) & \to & \operatorname{Hom}_A(H(P^m), H(Z)) \end{array} $$
Düşey dönüşümler $H$ ile verilir ve kareler değişmelidir. İkinci ve üçüncü düşey dönüşümler birebir eşlemedir, dolayısıyla iki çekirdeği özdeşleştirirler. Birincisi de bir birebir eşlemedir.

*Her modül ortaya çıkar.* $M$ sonlu boyutlu bir $A$-modülü olsun. $M$'nin bir tabanı örten bir $A^n \to M$ dönüşümü verir. Çekirdeğinin boyutu sonludur, dolayısıyla $M$, bir $A^m \to A^n$ dönüşümünün koçekirdeğidir. Bu dönüşüm bir $g \colon P^m \to P^n$ için $H(g)$'dir. $Y$, $g$'nin koçekirdeği olsun. $H$ iki yandan tam olduğundan $H(Y) \cong M$ olur. Şimdi @thm:eqv-criterion iddiayı verir.
:::

$A$ halkası tek değildir. Sonlu boyutlu uzaylar için $P = K$, $A = K$'yi verir; $P = K^2$ ise $W \mapsto W^2$ ile $A = M_2(K)^{\mathrm{op}}$'u verir.

::: check chk:rgpv-closed
1. $V \otimes -$'nin iki yandan tamlığının hangi yarısı $V$'nin sağ dualini gerektirir?
2. $\mathcal{C}$, sonlu üreteçli değişmeli gruplar kategorisi olsun. @prop:rgpv-unit-simple neden ona uygulanmaz?
3. Hangi $n$ için $K^n$, sonlu boyutlu uzaylar kategorisinin bir projektif üretecidir?
:::
