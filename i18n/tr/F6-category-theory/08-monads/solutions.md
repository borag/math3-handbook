---
title: "Çözümler"
source: content/F6-category-theory/08-monads/solutions.md
source_hash: "df01e088"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mnd-examples
1. $\mu_X([[b], [\,], [a, b], [a]]) = [b, a, b, a]$ ve $\eta_X^\ast([b, a]) = [[b], [a]]$.
2. $\{\{a\}\}$ ve $\{\varnothing, \{a\}\}$ kümeleri.
3. $\mathbb{Z}/3$'te $4 = 1$ olduğundan $\mu_X(2, (2, x)) = (4, x) = (1, x)$. $\eta_{T(X)}(1, x) = (0, (1, x))$ olur ve $\mu_X$ bunu yeniden $(1, x)$'e gönderir.
:::

::: answer chk:mnd-definition
1. $G F(X) = (X \times Y)^Y$ ve $\eta_X(x)$, $y \mapsto (x, y)$ fonksiyonudur. Bu, @sec:mnd-programs kısmındaki durum monadının $S = Y$ hâlidir.
2. Birinci fonksiyon monotondur, her $x$ için $x \le c(x)$ ve $c(c(x)) = c(x)$ olur, dolayısıyla bir monaddır. İkincisi monoton değildir, çünkü $0 \le 1$ ama $c(0) = 2 > 1 = c(1)$. Demek ki bir funktör değildir.
3. $T(T(S))$'nin bir elemanı, $F(S)$ serbest grubunun elemanları ve bunların tersleriyle yazılmış bir kelimedir. $\mu_S$ fonksiyonu onun çarpımını $F(S)$'de hesaplar. İndirgenmiş kelimeleri art arda yazar ve sonra indirger. Üssü $-1$ olan bir kelime, harfleri ters sırada ve tersleri alınmış olarak yazılır.
:::

::: answer chk:mnd-algebras
1. Birimi $0$ olan $x y = \max(x, y)$ çarpımı.
2. Hayır. Sonsuz bir $A \subseteq \mathbb{N}$ kümesinin en büyük elemanı ve $\mathbb{N}$'de bir en küçük üst sınırı yoktur. @prop:mnd-power-set-algebras gereğince $a(A)$ onun en küçük üst sınırı olurdu.
3. $x_i$'ler kapalı olsun ve $m$ onların en büyük alt sınırı olsun. O zaman $m \le x_i$, her $i$ için $c(m) \le c(x_i) = x_i$ verir, dolayısıyla $c(m) \le m$ olur. $m \le c(m)$ ile birlikte bu $c(m) = m$ verir.
:::

::: answer chk:mnd-kleisli
1. Birim morfizma $\eta_X(x) = \{x\}$'tir ve bu, $\{(x, x) : x \in X\}$ köşegen bağıntısıdır.
2. $(g \circ_T f)(0) = g(0) \, g(0) = [0, 1, 0, 1]$ ve $(f \circ_T g)(0) = f(0) \, f(1) = [0, 0, 1, 1]$.
3. $K(G)$, $G$'nin elemanları ve bunların tersleriyle yazılmış bir kelimenin çarpımını $G$'de hesaplayan fonksiyonla birlikte $G$ kümesidir.
:::

::: answer chk:mnd-beck
1. $T(a) = a + 1$'dir. $T(X)$'te bulunan içteki yeni noktayı $a(\ast) = x_0$'a, dıştaki yeni noktayı da $T(X)$'in yeni noktasına gönderir.
2. Bir parçalanan koeşitleyici, her funktörün koruduğu, bileşkeler arasındaki dört eşitlikle verilir ve bu eşitlikler, başka bir koşul olmadan onu bir koeşitleyici yapar. Genel olarak bir koeşitleyici, kategorinin bütün morfizmalarına gönderme yapan bir evrensel özellikle verilir. Örneğin $\mathsf{Grp}$'de $\mathbb{Z}$ üzerindeki $0$ ile $n \mapsto 2n$'nin koeşitleyicisi $\mathbb{Z} \to \mathbb{Z}/2$'dir, ama $\mathsf{Set}$'te aynı fonksiyonların koeşitleyicisinin sonsuz sayıda elemanı vardır.
3. Hayır. Ayrık uzay funktörü $U \colon \mathsf{Haus} \to \mathsf{Set}$'in sol eşleniğidir ve $\mathsf{Top}$'ta olduğu gibi monad birim monaddır ve $K = U$'dur. Bu $K$ tam değildir: alışılmış topolojisiyle $\mathbb{R}$'den ayrık $\mathbb{R}$'ye birim fonksiyon sürekli değildir.
:::

::: answer chk:mnd-ultrafilter
1. $\widehat{A}$'nın tek bir elemanı vardır: $a$ noktasındaki esas ultrafiltre.
2. $\eta_{\mathbb{N}}$'nin görüntüsü esas ultrafiltrelerdir. $n$ noktasındaki esas ultrafiltre $\{n\}$'yi içerir, $\mathbb{N} \setminus \{n\}$'yi içeren bir ultrafiltre ise $\{n\}$'yi içermez.
3. $(0, 1/n]$ kümeleri bir filtre tabanı oluşturur, bu yüzden ultrafiltre lemması gereğince bir $\mathcal{U}$ ultrafiltresinin içindedirler. $\mathcal{U}$ bir $x \in (0, 1]$ noktasına yakınsasaydı $(x/2, 1]$ ile $(0, x/2]$'nin ikisi de $\mathcal{U}$ içinde olurdu, ama bunlar ayrıktır.
:::

::: answer chk:mnd-programs
1. $T(f)(m) = m \gg\!= (\eta \circ f)$. $f(x) = x + 1$ için $[1, 2]$'yi $[2] \, [3] = [2, 3]$'e gönderir.
2. Birinci Tick $3$ döndürür ve durumu $4$ yapar. İkincisi $4$ döndürür ve durumu $5$ yapar.
3. `safeDiv 7 2`, `some 3`'tür ve `safeDiv 3 0`, `none`'dır, dolayısıyla `twoSteps 7 2 0 = none` olur.
:::

## Alıştırmalar

::: solution exr:mnd-maybe-laws
$T(X) = \{a, \ast\}$, $T(T(X)) = \{a, \ast, \ast'\}$ ve $T(T(T(X))) = \{a, \ast, \ast', \ast''\}$ yazalım; burada her yeni nokta dıştan eklenir. O zaman $\eta_X(a) = a$ olur, $\mu_X$, $a$ ile $\ast$'ı yerinde bırakır ve $\ast'$'ı $\ast$'a gönderir, $\eta_{T(X)}$ içerme fonksiyonudur ve $T(\eta_X)$, $a \mapsto a$ ve $\ast \mapsto \ast'$ ile verilir. Demek ki $\mu_X \circ \eta_{T(X)}$ ve $\mu_X \circ T(\eta_X)$, $\{a, \ast\}$'ın birim fonksiyonudur.

$\mu_{T(X)}$ fonksiyonu $a$ ile $\ast$'ı yerinde bırakır ve $\ast'$ ile $\ast''$'ı $\ast'$'a gönderir. $T(\mu_X)$ fonksiyonu $a$'yı yerinde bırakır, $\ast$ ile $\ast'$'ı $\ast$'a, $\ast''$'ı da $\ast'$'a gönderir. İkisinin de $\mu_X$ ile bileşkesi $a$'yı $a$'ya, üç yeni noktayı $\ast$'a gönderir.

$f \colon \{a, b\} \to \{a\}$ için hem $T(f) \circ \mu_{\{a, b\}}$ hem $\mu_{\{a\}} \circ T(T(f))$, $a$ ile $b$'yi $a$'ya ve iki yeni noktayı $\ast$'a gönderir.
:::

::: solution exr:mnd-maybe-algebras
$a \circ \eta_X = 1$ birim yasası, $x \in X$ için $a(x) = x$ olduğunu söyler. Demek ki $a$, $x_0 = a(\ast)$ ile verilir ve $X$ boş değildir. Tersine, $a$, $X$ üzerinde birim fonksiyon ve $a(\ast) = x_0$ olsun. Birleşme yasası $X$ üzerinde geçerlidir. İçteki yeni noktada $\mu_X$ önce $\ast$, sonra $x_0$ verir; $T(a)$ ise önce $a(\ast) = x_0$, sonra $x_0$ verir. Dıştaki yeni noktada iki yol da önce $\ast$, sonra $x_0$ verir. Bir $f$ fonksiyonu, $f \circ a = b \circ T(f)$ olduğunda bir $(X, a) \to (Y, b)$ morfizmasıdır. Bu, $X$ üzerinde her zaman geçerlidir ve $\ast$'da $f(x_0) = y_0$ olduğunu söyler.
:::

::: solution exr:mnd-ab-monad
Monad $S$'yi, sonlu biçimsel $\sum n_s e_s$ toplamlarının $\mathbb{Z}^{(S)}$ kümesine, bir $f$ fonksiyonunu da $\sum n_s e_s \mapsto \sum n_s e_{f(s)}$'ye gönderir. Birim $\eta_S(s) = e_s$'dir. $\varepsilon_A$ kobirimi $\sum n_a e_a$'yı $A$'da hesaplanan $\sum n_a a$'ya gönderir, bu yüzden $\mu_S$, $\mathbb{Z}^{(S)}$'nin $v$ elemanlarının biçimsel $\sum n_v e_v$ toplamını $\mathbb{Z}^{(S)}$'deki $\sum n_v v$ toplamına gönderir. Burada $\mu_S(2 e_u + 3 e_v) = 2(e_x - e_y) + 3 e_y = 2 e_x + e_y$ olur.
:::

::: solution exr:mnd-two-point
@prop:mnd-closure-operator gereğince bir monad, $x \le c(x)$ ve $c(c(x)) = c(x)$ olan monoton bir $c$ fonksiyonudur. O zaman $c(1) = 1$ olur ve $c(0)$ ya $0$'dır ya da $1$'dir. İki seçim de monoton ve idempotenttir. Birincisi birim fonksiyondur. İkincisinde $c(0) = c(1) = 1$ olur ve $c(0) \not\le 0$ olduğundan tek cebiri $1$'dir.
:::

::: solution exr:mnd-kleisli-partial
Bir $f \colon X \to Y$ kısmi fonksiyonu için $L(f) = \varepsilon_{F(Y)} \circ F(f)$, $f$'nin tanımlı olduğu yerde $f$ ile uyuşan ve öbür noktaları ve $\ast$'ı $\ast$'a gönderen $X + 1 \to Y + 1$ fonksiyonudur. $f$ kısmi fonksiyonu, $L(f)$'nin $X$'e kısıtlamasıdır, dolayısıyla $L$ sadıktır. Noktalı kümeler arasındaki bir $g \colon X + 1 \to Y + 1$ fonksiyonu $\ast$'ı $\ast$'a gönderir, bu yüzden $g(x) \ne \ast$ olan $x$'lerde tanımlı kısmi fonksiyonun $L$ altındaki görüntüsüdür. Demek ki $L$ tamdır. Bir $(Y, y_0)$ noktalı kümesi, $Y \setminus \{y_0\}$ üzerinde birim olan ve $y_0$'ı $\ast$'a gönderen fonksiyonla $L(Y \setminus \{y_0\})$'a izomorftur. Demek ki $L$ [[essentially-surjective-functor|özünde örtendir]] ve @thm:eqv-criterion gereğince bir denkliktir. Her $X + 1$'in yeni $\ast$ noktasını, $\ast \ne 0$ olacak biçimde, baştan ve bir kez seçip sabitleyelim. O zaman $L$ bir izomorfizma değildir: $L(X)$'in taban noktası her zaman $\ast$'dır, dolayısıyla $(\mathbb{N}, 0)$ noktalı kümesi $L(X)$ biçiminde değildir.
:::

::: solution exr:mnd-power-set-algebras
$\sup \{x\} = x$ olduğundan birim yasası geçerlidir. Birleşme yasası için $\mathcal{A}$ alt kümelerden oluşan bir küme olsun. Bir $u$ elemanı, ancak ve ancak her $A \in \mathcal{A}$'nın bir üst sınırı ise, yani her $A \in \mathcal{A}$ için $u \ge \sup A$ ise $\bigcup \mathcal{A}$'nın bir üst sınırıdır. Demek ki $\sup \bigcup \mathcal{A} = \sup \{\sup A : A \in \mathcal{A}\}$ olur. İki inşa birbirinin tersidir, çünkü bir tam kafeste ancak ve ancak $x \le y$ ise $\sup \{x, y\} = y$ olur.

Böyle iki cebir arasındaki bir $f$ fonksiyonu, her $A$ için $f(\sup A) = \sup f(A)$ olduğunda bir morfizmadır ve bu, $f$'nin bütün en küçük üst sınırları koruduğunu söyler. Böyle bir fonksiyon monotondur: $x \le y$'den $f(y) = f(\sup \{x, y\}) = \sup \{f(x), f(y)\} \ge f(x)$ elde ederiz.
:::

::: solution exr:mnd-action-algebras
Birim yasası $a(e, x) = x$ olduğunu söyler. $(g, (h, x))$'teki birleşme yasası $a(g h, x) = a(g, a(h, x))$ olduğunu söyler, çünkü $\mu$, $(g h, x)$'i ve $T(a)$, $(g, a(h, x))$'i verir. Bunlar bir etkinin aksiyomlarıdır. Bir morfizma $f(a(g, x)) = b(g, f(x))$, yani $f(g x) = g f(x)$ eşitliğini sağlar.

$F(X) = G \times X$, $g (h, x) = (g h, x)$ etkisiyle verilsin. $G$-kümeleri arasındaki bir $\varphi \colon G \times X \to Y$ dönüşümü $\varphi(g, x) = g \varphi(e, x)$ eşitliğini sağlar, dolayısıyla $x \mapsto \varphi(e, x)$ fonksiyonuyla belirlenir ve her $X \to Y$ fonksiyonu böyle elde edilir. Demek ki $F$, unutkan funktörün sol eşleniğidir ve birim $\eta_X(x) = (e, x)$'tir. Kobirim $G \times Y \to Y$ etki dönüşümüdür, dolayısıyla $\mu_X(g, (h, x)) = (g h, x)$ olur.

$\mathbb{Z}/2$'nin $\{0, 1, 2\}$ üzerindeki bir etkisi, $1$'in görüntüsüyle, yani $p^2 = 1$ olan bir $p$ permütasyonuyla verilir. Bunlardan $4$ tane vardır: birim permütasyon ve üç transpozisyon.
:::

::: solution exr:mnd-ab-monadic
$\mathbb{Z}^{(S)}$ serbest Abel grubu $U$'nun sol eşleniğidir (@ex:adj-free-three). $f, g \colon A \to B$ değişmeli grupların homomorfizmaları olsun ve $e \colon B \to C$, $s$ ve $t$, $U(f)$ ile $U(g)$'nin bir parçalanan koeşitleyicisi olsun. @prop:mnd-grp-monadic ispatındaki gibi $c + c' = e(s(c) + s(c'))$ işlemi $e(b) + e(b') = e(b + b')$ eşitliğini sağlar ve $C$'yi bir grup, $e$'yi bir homomorfizma yapar. Grup değişmelidir, çünkü $e(b) + e(b') = e(b + b') = e(b' + b) = e(b') + e(b)$ olur ve $e$ örtendir. $h \circ f = h \circ g$ olan bir $h$ homomorfizmasının ayrılışı $h \circ s$'dir ve bu, aynı hesapla bir homomorfizmadır. Bir $q$ homomorfizması için $U(q)$ bir koeşitleyici ise $\varphi \circ q = e$ olan $\varphi$ birebir örten fonksiyonu bir homomorfizmadır. Demek ki $U$, $U$-parçalanan çiftlerin koeşitleyicilerini yaratır ve @thm:mnd-beck gereğince $U$ monadiktir.
:::

::: solution exr:mnd-comonad-product
Kobirim yasaları için $\varepsilon_{T(X)}(\delta_X(x, a)) = \varepsilon_{T(X)}((x, a), a) = (x, a)$ ve $T(\varepsilon_X)((x, a), a) = (\varepsilon_X(x, a), a) = (x, a)$ olur. Kobirleşme yasası için hem $T(\delta_X) \circ \delta_X$ hem $\delta_{T(X)} \circ \delta_X$, $(x, a)$'yı $(((x, a), a), a)$'ya gönderir.

$c(x) = (c_1(x), \varphi(x))$ yazalım. Kobirim yasası $c_1(x) = x$ olduğunu söyler, dolayısıyla bir $\varphi \colon X \to A$ fonksiyonu için $c(x) = (x, \varphi(x))$ olur. O zaman kobirleşme yasası her $\varphi$ için geçerlidir, çünkü iki taraf da $x$'i $((x, \varphi(x)), \varphi(x))$'e gönderir.

$\Sigma \colon \mathsf{Set}/A \to \mathsf{Set}$, bir $p \colon Y \to A$ fonksiyonunu $Y$'ye göndersin ve $R(X)$, $X \times A \to A$ izdüşümü olsun. $p$'den $R(X)$'e $A$ üzerinde bir dönüşüm, $u \colon Y \to X$ olan bir $(u, p)$ çiftidir, dolayısıyla $\mathsf{Set}(\Sigma(p), X) \cong (\mathsf{Set}/A)(p, R(X))$ ve $\Sigma \dashv R$ olur. $\Sigma R$ komonadı $X$'i, kobirimi izdüşüm olmak üzere, $X \times A$'ya gönderir.
:::

::: solution exr:mnd-from-adjunction
$\delta_Y = F(\eta_{G(Y)})$ olsun. $\eta$'nın $G(h)$'deki doğallığı $\eta_{G(Y')} \circ G(h) = G F G(h) \circ \eta_{G(Y)}$ verir ve $F$ uygulanınca $\delta$'nın doğal olduğu görülür. Birinci kobirim yasası $\varepsilon_{F G(Y)} \circ F(\eta_{G(Y)}) = 1$, $X = G(Y)$ için birinci üçgen özdeşliğidir. İkincisi, ikinci üçgen özdeşliği gereğince $F G(\varepsilon_Y) \circ F(\eta_{G(Y)}) = F(G(\varepsilon_Y) \circ \eta_{G(Y)}) = 1$'dir. Kobirleşme yasası için $\eta$'nın $\eta_{G(Y)}$ morfizmasındaki doğallığı $G F(\eta_{G(Y)}) \circ \eta_{G(Y)} = \eta_{G F G(Y)} \circ \eta_{G(Y)}$ verir. $F$ uygulanınca $F G(\delta_Y) \circ \delta_Y = \delta_{F G(Y)} \circ \delta_Y$ bulunur.

Serbest monoid eşlenikliği için $F G(M) = U(M)^\ast$, $M$'nin elemanları üzerindeki serbest monoiddir. $\varepsilon_M$ kobirimi bir kelimenin çarpımını hesaplar ve $\delta_M = F(\eta_{U(M)})$, her $(m)$ harfinin yerine tek harfli $((m))$ kelimesini koyar. Demek ki $\delta_M((m_1)(m_2)) = ((m_1))((m_2))$ olur; bu, harfleri uzunluğu $1$ olan kelimeler olan, uzunluğu $2$ olan bir kelimedir.
:::

::: solution exr:mnd-list-monoids
Birim yasası geçerlidir, çünkü tek bir elemanın çarpımı o elemandır. $L = [w_1, \dots, w_k]$ bir liste listesi olsun. O zaman $a(\mu_M(L))$, $w_i$'lerin art arda yazılmasıyla elde edilen listenin çarpımıdır. Birleşme yasasından tümevarımla çıkan genel birleşme yasası gereğince bu, $a(w_i)$ çarpımlarının çarpımına eşittir; burada boş bir liste birimi verir. Bu da $a(T(a)(L))$'dir. Demek ki $(M, a)$ bir cebirdir.

Bir monoidden başlanırsa cebir $a([\,]) = e$ ve $a([x, y]) = x y$'yi, yani aynı monoidi geri verir. Bir cebirden başlanırsa monoid, çarpım alan fonksiyonu verir ve @thm:mnd-list-monoids ispatı gereğince bu $a$'dır. O ispattaki morfizma eşlemesiyle birlikte, $M$'yi $(M, a)$'ya ve $h$'yi $h$'ye gönderen $\mathsf{Mon} \to \mathsf{Set}^T$ funktörü kategorilerin bir izomorfizmasıdır. Bu, karşılaştırma funktörüdür, çünkü $K(M) = (U(M), U(\varepsilon_M))$ olur ve $U(\varepsilon_M)$ bir listenin çarpımını hesaplar.
:::

::: solution exr:mnd-initial-terminal
$\varphi(h) = G(h) \circ \eta_X$, eşlenikliğin, tersi $f \mapsto \varepsilon_Y \circ F(f)$ olan $\mathcal{D}(F(X), Y) \to \mathcal{C}(X, G(Y))$ birebir örten fonksiyonu olsun. Demek ki $L$, her hom-kümesi üzerinde $\varphi^{-1}$'dir. Birim morfizmaları birim morfizmalara gönderir, çünkü $L(\eta_X) = \varepsilon_{F(X)} \circ F(\eta_X) = 1$. $f \colon X \to T(Y)$ ve $g \colon Y \to T(Z)$ için $\varepsilon$'nun $\varepsilon_{F(Z)}$'deki ve $F(g)$'deki doğallığı şunu verir:
$$ L(g \circ_T f) = \varepsilon_{F(Z)} \circ F G(\varepsilon_{F(Z)}) \circ F G F(g) \circ F(f) = \varepsilon_{F(Z)} \circ F(g) \circ \varepsilon_{F(Y)} \circ F(f) = L(g) \circ L(f) . $$
Sonra $G(L(f)) = G(\varepsilon_{F(Y)}) \circ G F(f) = \mu_Y \circ T(f) = G_T(f)$ ve bir üçgen özdeşliği gereğince $L(F_T(f)) = \varepsilon_{F(Y)} \circ F(\eta_Y) \circ F(f) = F(f)$ olur.

$L'$ böyle bir başka funktör olsun. O zaman $L'(X) = L'(F_T(X)) = F(X)$ olur. $f \colon X \to T(Y)$ için $L'(f) \colon F(X) \to F(Y)$ morfizması, $\eta$'nın doğallığı gereğince $\varphi(L'(f)) = G_T(f) \circ \eta_X = \mu_Y \circ \eta_{T(Y)} \circ f = f$ eşitliğini sağlar. $\varphi$ birebir örten olduğundan $L'(f) = \varphi^{-1}(f) = L(f)$ olur.

$L$ hom-kümeleri üzerinde $\varphi^{-1}$ olduğundan tam sadıktır. Görüntüsü, $\mathcal{D}$'nin $F(X)$ nesneleri üzerindeki tam alt kategorisinin içindedir ve bu nesnelerin her birine ulaşır. Demek ki @thm:eqv-criterion gereğince $L$, bu alt kategori üzerine bir denkliktir.
:::

::: solution exr:mnd-beck
$G = U^T$ olsun; $f, g \colon (A, \alpha) \to (B, b)$ ve $\mathcal{C}$'deki $e$, $s$, $t$ parçalanan koeşitleyicisi verilsin. $c = e \circ b \circ T(s)$ alın. Sırasıyla $s \circ e = g \circ t$'yi, $b \circ T(g) = g \circ \alpha$ eşitliğini, $e \circ g = e \circ f$'yi, $f \circ \alpha = b \circ T(f)$ eşitliğini ve $f \circ t = 1$'i kullanınca şu bulunur:
$$ c \circ T(e) = e \circ b \circ T(g) \circ T(t) = e \circ g \circ \alpha \circ T(t) = e \circ f \circ \alpha \circ T(t) = e \circ b \circ T(f \circ t) = e \circ b . $$
Birim yasası $c \circ \eta_C = e \circ b \circ \eta_B \circ s = e \circ s = 1$'dir. Birleşme yasası için, $T(T(e))$ bir parçalanan epimorfizmadır ve $c \circ T(e) = e \circ b$ eşitliği ile $(B, b)$'nin yasaları gereğince hem $c \circ \mu_C$ hem $c \circ T(c)$, $T(T(e))$'den sonra $e \circ b \circ T(b)$ verir. Demek ki $(C, c)$ bir cebirdir ve $e$ bir cebir morfizmasıdır. $T(e)$ bir epimorfizma olduğundan $c$ böyle tek yapıdır.

$h \colon (B, b) \to (Z, z)$, $h \circ f = h \circ g$ olan bir cebir morfizması olsun. $\mathcal{C}$'de, $k = h \circ s$ ile $h = k \circ e$ olur. O zaman $k \circ c \circ T(e) = h \circ b = z \circ T(h) = z \circ T(k) \circ T(e)$ olur ve $T(e)$'yi sadeleştirmek $k$'nin bir cebir morfizması olduğunu gösterir. Demek ki $e$, $\mathcal{C}^T$'de bir koeşitleyicidir. Bir $q \colon (B, b) \to (Y, y)$ cebir morfizması için $U^T(q)$ bir koeşitleyici ise $\varphi \colon Y \to C$, $\varphi \circ q = e$ olan izomorfizma olsun. O zaman $q$ bir parçalanan epimorfizmadır ve aynı sadeleştirme $\varphi$'nin bir cebir morfizması olduğunu gösterir. Demek ki $q$, $\mathcal{C}^T$'de bir koeşitleyicidir. Böylece $U^T$, $U^T$-parçalanan çiftlerin koeşitleyicilerini yaratır.

Monadik bir $G = U^T \circ K$ için $\mathcal{D}$'deki bir $G$-parçalanan $f, g$ çifti, $U^T$-parçalanan $K(f), K(g)$ çiftini verir. $K$ tam ve [[essentially-surjective-functor|özünde örten]] olduğundan bunun yaratılan $q \colon K(B) \to (C, c)$ koeşitleyicisi, bir $q' \colon B \to Y$ morfizması için $K(q')$'ye izomorftur. O zaman $q'$ bir koeşitleyicidir, çünkü bir denklik koeşitleyicileri yansıtır, ve $G(q')$, $e$'ye izomorftur. $U^T$ ve $K$ bu koeşitleyicileri yansıttığından $G$ de aynı biçimde yansıtır.
:::

::: solution exr:mnd-chaus
$\widehat{A}$ kümeleri $\beta X$'i örter ve $\widehat{A} \cap \widehat{B} = \widehat{A \cap B}$ olur, dolayısıyla bir taban oluştururlar. $\mathcal{U} \ne \mathcal{V}$ için $X \setminus A \in \mathcal{V}$ olan bir $A \in \mathcal{U}$ vardır ve $\widehat{A}$ ile $\widehat{X \setminus A}$ ayrık komşuluklardır. Demek ki $\beta X$ Hausdorff'tur. $\widehat{A_i}$ taban kümelerinin, sonlu bir alt örtüsü olmadan $\beta X$'i örttüğünü varsayalım. O zaman $X \setminus A_i$ kümelerinin her sonlu kesişimi boştan farklıdır, dolayısıyla bu kümeler bir filtre tabanı oluşturur ve @thm:club-ultrafilter-exists gereğince bu taban bir $\mathcal{U}$ ultrafiltresinin içindedir. Bu $\mathcal{U}$ hiçbir $\widehat{A_i}$'nin içinde değildir ve bu bir çelişkidir. Demek ki $\beta X$ kompakttır.

$K$ kompakt Hausdorff olmak üzere $f \colon X \to K$ olsun ve $\bar f(\mathcal{U}) = \lim f(\mathcal{U})$ alın. O zaman $\bar f(\eta_X(x)) = f(x)$ olur. Süreklilik için $V$, $\bar f(\mathcal{U}) \in V$ olan bir açık küme olsun. $K$ regüler olduğundan $\bar f(\mathcal{U}) \in W$ ve $\overline{W} \subseteq V$ olan bir açık $W$ vardır. O zaman $A = f^{-1}(W) \in \mathcal{U}$ olur. Her $\mathcal{U}' \in \widehat{A}$ için kapalı $\overline{W}$ kümesi $f(\mathcal{U}')$'nün içindedir, dolayısıyla $\lim f(\mathcal{U}') \in \overline{W} \subseteq V$ olur. Demek ki $\widehat{A} \subseteq \bar f^{-1}(V)$ olur. Boş olmayan her $\widehat{A}$ taban kümesi bir esas ultrafiltre içerir, dolayısıyla $\eta_X(X)$ yoğundur ve bir Hausdorff uzayına giden, onun üzerinde uyuşan iki sürekli dönüşüm eşittir. Demek ki $\eta_X$ bir evrensel oktur ve $X \mapsto \beta X$, unutkan funktörün sol eşleniğidir (@thm:adj-universal-arrows).

Monad $X$'i, birimi $\eta_X$ olmak üzere $\beta X$ kümesine gönderir. $K$'deki kobirim birim fonksiyonu genişletir, dolayısıyla $\mathcal{U} \mapsto \lim \mathcal{U}$'dur ve $\mu_X(\mathfrak{U})$, $\mathfrak{U}$'nun $\beta X$'teki limitidir. $\mathcal{V} = \{A : \widehat{A} \in \mathfrak{U}\}$ olsun. $\mathcal{V}$'nin taban komşulukları, $A \in \mathcal{V}$ olan $\widehat{A}$'lardır ve bunlar $\mathfrak{U}$'nun içindedir. Demek ki $\mathfrak{U}$, $\mathcal{V}$'ye yakınsar ve $\mu_X$, ultrafiltre monadının çarpmasıdır. Sonlu bir $X$ kümesi üzerinde $\beta X$ uzayı, ayrık topolojiyle $X$'tir, dolayısıyla monad, $\eta_X$ birebir örten fonksiyonu farkıyla, birim monaddır.
:::

::: solution exr:mnd-manes
$\varnothing$ ve $X$ kümeleri kapalıdır ve kapalı kümelerin her kesişimi kapalıdır. $A \cup B \in \mathcal{U}$ ise $A \in \mathcal{U}$ ya da $B \in \mathcal{U}$ olur, dolayısıyla $A$ ve $B$ kapalı olduğunda $a(\mathcal{U}) \in A \cup B$ olur. Demek ki kapalı kümeler bir topoloji oluşturur.

$c(A) = \{a(\mathcal{U}) : A \in \mathcal{U}\}$ olsun. Esas ultrafiltreler gereğince $A$'yı içerir ve $A$'yı içeren her kapalı küme $c(A)$'yı içerir. $c(A)$'nın kapalı olduğunu gösterelim. $c(A) \in \mathcal{U}$ olsun. $B \in \mathcal{U}$ için $B \cap c(A)$ kümesi boş değildir, bu yüzden $\beta X$'in $S_B = \widehat{A} \cap a^{-1}(B)$ kümesi boş değildir. $S_B$ kümeleri sonlu kesişimler altında kapalıdır, dolayısıyla $\beta X$ üzerindeki bir $\mathfrak{U}$ ultrafiltresinin içindedirler. O zaman $\beta a(\mathfrak{U}) \supseteq \mathcal{U}$, dolayısıyla $\beta a(\mathfrak{U}) = \mathcal{U}$ olur ve $\widehat{A} \in \mathfrak{U}$ olduğundan $A \in \mu_X(\mathfrak{U})$ olur. Birleşme yasası gereğince $a(\mathcal{U}) = a(\mu_X(\mathfrak{U})) \in c(A)$ olur. Demek ki $c(A)$, $A$'nın kapanışıdır.

$a(\mathcal{U}) = x$ ise ve $O$, $x$'i içeren bir açık küme ise $X \setminus O$ kapalıdır ve $a(\mathcal{U})$'yu içermez, dolayısıyla $X \setminus O \notin \mathcal{U}$ ve $O \in \mathcal{U}$ olur. Demek ki $\mathcal{U}$, $a(\mathcal{U})$'ya yakınsar. Tersine, $\mathcal{U}$, $x$'e yakınsasın. O zaman her $B \in \mathcal{U}$ için $x \in c(B)$ olur, dolayısıyla $B \in \mathcal{U}$ için $\widehat{B} \cap a^{-1}(\{x\})$ kümeleri boş değildir ve bir $\mathfrak{U}$ ultrafiltresinin içindedirler. O zaman $\beta a(\mathfrak{U}) = \eta_X(x)$ ve $\mu_X(\mathfrak{U}) = \mathcal{U}$ olur, bu yüzden birleşme yasası gereğince $a(\mathcal{U}) = a(\eta_X(x)) = x$ olur. Demek ki her ultrafiltre yakınsar ve tek bir noktaya, $a(\mathcal{U})$ noktasına yakınsar. Uzay @thm:fil-compact-ultrafilters gereğince kompakttır. İki limiti olan bir filtre, iki limiti olan bir ultrafiltrenin içindedir, bu yüzden uzay @thm:fil-closure-filters gereğince Hausdorff'tur.

Bir kompakt Hausdorff uzayında, @thm:fil-closure-filters ve @lem:fil-ultra-cluster gereğince, ancak ve ancak $A$'yı içeren bir ultrafiltre $x$'e yakınsıyorsa $x \in \overline{A}$ olur. Demek ki kapalı kümeler $\lim$ tarafından belirlenir ve topoloji tektir. Son olarak $f \colon (X, a) \to (Y, b)$ bir cebir morfizması ve $B \subseteq Y$ kapalı olsun. $f^{-1}(B) \in \mathcal{U}$ ise $B \in \beta f(\mathcal{U})$ olur, dolayısıyla $f(a(\mathcal{U})) = b(\beta f(\mathcal{U})) \in B$ olur. Demek ki $f^{-1}(B)$ kapalıdır ve $f$ süreklidir.
:::

::: solution exr:mnd-moggi
$i_x(y) = (x, y)$ yazalım, yani $t(x, w) = T(i_x)(w)$ olur. $g \colon Y \to Y'$ için $(1 \times g) \circ i_x = i_x \circ g$, dolayısıyla $T(1 \times g)(t(x, w)) = t(x, T(g)(w))$ olur. $h \colon X \to X'$ için $(h \times 1) \circ i_x = i_{h(x)}$, dolayısıyla $T(h \times 1)(t(x, w)) = t(h(x), w)$ olur. $\eta$'nın doğallığı gereğince $t(x, \eta_Y(y)) = \eta(i_x(y)) = \eta(x, y)$ olur. $\mu$'nün doğallığı gereğince $t(x, \mu_Y(W)) = \mu(T(T(i_x))(W))$ olur. Aksiyomun öbür tarafı, yani $\mu \circ T(t) \circ t_{X, T(Y)}$'nin $(x, W)$'deki değeri, $\mu(T(t(x, -))(W)) = \mu(T(T(i_x))(W))$'dir.

$t'$, $X$'te doğal olsun ve $t'_{1, Y}(\ast, w) = T(i_\ast)(w)$ olsun. $x \in X$ için $p_x \colon \{\ast\} \to X$ fonksiyonu $x$'i seçsin. $p_x$'teki doğallık $t'(x, w) = T(p_x \times 1)(T(i_\ast)(w)) = T(i_x)(w)$ verir.

$m \colon X \to T(Y)$ ve $f \colon X \times Y \to T(Z)$ için `do let y ← m x; f x y` programı şu fonksiyon anlamına gelir:
$$ x \mapsto \mu_Z\bigl(T(f)(t(x, m(x)))\bigr) . $$
$t$ kuvveti (strength), $x$ bağlamını $m(x)$ hesaplamasının içine taşır, böylece $f$ hem $x$'i hem $y$'yi kullanabilir. Liste monadı için bu, $m(x)$'in $y$ elemanları için $f(x, y)$ listelerinin art arda yazılmasıdır.
:::

::: solution exr:mnd-compute
`Algebras(Power{}, 3)`, $6$ fonksiyon döndürür. @prop:mnd-power-set-algebras gereğince $\{0, 1, 2\}$ üzerindeki bir cebir, $a = \sup$ olan bir tam kafestir. $3$ elemanlı bir kafesin bir $\sup \varnothing$ en küçük elemanı ve bir $\sup X$ en büyük elemanı vardır ve üçüncü eleman bunların arasındadır, dolayısıyla kafes bir zincirdir. Adlandırılmış $3$ eleman üzerindeki zincirler $3! = 6$ sıralamadır. Belki monadının, taban noktasının her seçimi için bir tane olmak üzere $3$ cebiri vardır. $\mathbb{Z}/3 \times -$ monadının, her $\mathbb{Z}/3 \to S_3$ homomorfizması için bir tane olmak üzere $3$ cebiri vardır: aşikâr olan ve $1$'i bir $3$-devire gönderen ikisi.
:::

::: solution exr:mnd-lean
Mathlib `adj.toMonad`'ı `F ⋙ G` funktörü, `adj.unit` birimi ve kobirimin `F.obj X`'teki değerine `G` uygulanarak elde edilen çarpmayla kurar. Demek ki iki ifade de tanım gereği geçerlidir:

```lean
import Mathlib.CategoryTheory.Monad.Adjunction
open CategoryTheory

example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C}
    (adj : F ⊣ G) (X : C) : adj.toMonad.obj X = G.obj (F.obj X) :=
  rfl

example {C D : Type*} [Category C] [Category D] {F : C ⥤ D} {G : D ⥤ C}
    (adj : F ⊣ G) (X : C) :
    adj.toMonad.μ.app X = G.map (adj.counit.app (F.obj X)) :=
  rfl
```
:::
