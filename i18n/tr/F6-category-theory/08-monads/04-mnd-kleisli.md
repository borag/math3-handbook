---
title: "Kleisli ve Eilenberg-Moore kategorileri"
source: content/F6-category-theory/08-monads/04-mnd-kleisli.md
source_hash: "aed92bcf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her eşleniklik bir monad verir. Bu kısım geri yönde gider: her monad bir eşleniklikten, hatta iki eşleniklikten gelir. Kleisli kategorisi yalnızca serbest cebirleri, Eilenberg-Moore kategorisi ise bütün cebirleri kullanır. Verilen bir monadı olan eşleniklikler arasında bu ikisi en küçük ve en büyük olandır.

## Kleisli kategorisi

::: definition def:mnd-kleisli (Kleisli kategorisi)
$(T, \eta, \mu)$, $\mathcal{C}$ üzerinde bir monad olsun. $\mathcal{C}_T$ **Kleisli kategorisi**nin (Kleisli category) nesneleri $\mathcal{C}$'nin nesneleridir. $\mathcal{C}_T$'de bir $X \to Y$ morfizması, $\mathcal{C}$'de bir $f \colon X \to T(Y)$ morfizmasıdır. $f \colon X \to T(Y)$ ile $g \colon Y \to T(Z)$'nin bileşkesi şudur:
$$ g \circ_T f = \mu_Z \circ T(g) \circ f , $$
ve $X$'in birim morfizması $\eta_X$'tir.
:::

::: lean def:mnd-kleisli
:::

Bir kategorinin yasaları monadın yasalarından çıkar. $f \colon X \to T(Y)$ için $\eta$'nın doğallığı ve sol birim yasası $f \circ_T \eta_X = \mu_Y \circ T(f) \circ \eta_X = \mu_Y \circ \eta_{T(Y)} \circ f = f$ verir. Sağ birim yasası $\eta_Y \circ_T f = \mu_Y \circ T(\eta_Y) \circ f = f$ verir. $h \colon Z \to T(W)$ için $\mu$'nün doğallığı ve birleşme yasası şunu verir:
$$ h \circ_T (g \circ_T f) = \mu_W \circ \mu_{T(W)} \circ T(T(h)) \circ T(g) \circ f = \mu_W \circ T(\mu_W \circ T(h) \circ g) \circ f = (h \circ_T g) \circ_T f . $$

Üç örnek verelim. Her birinde bir Kleisli morfizması, yan etkisi olan bir fonksiyondur: başarısız olabilir, birden çok değeri olabilir ya da bir değerler listesi verebilir.

::: proposition prop:mnd-maybe-partial (Kleisli morfizması olarak kısmi fonksiyonlar)
Belki monadının Kleisli kategorisi, kümelerin ve kısmi fonksiyonların $\mathsf{Par}$ kategorisine izomorftur. Funktör nesneler üzerinde birimdir ve $f \colon X \to Y + 1$ fonksiyonunu, $f(x) \ne \ast$ olan $x$'lerde tanımlı kısmi fonksiyon olarak okur.
:::

::: proof
$X$'ten $Y$'ye her kısmi fonksiyon tek bir $X \to Y + 1$ fonksiyonundan gelir, bu yüzden funktör her hom-kümesi üzerinde birebir örtendir. $\eta_X$ birim morfizması, her yerde tanımlı olan $X \to X + 1$ içermesidir. $f \colon X \to Y + 1$ ve $g \colon Y \to Z + 1$ olsun. $T(g)$ fonksiyonu $Y$ üzerinde $g$'dir ve $\ast$'ı dıştaki yeni noktaya gönderir, $\mu_Z$ ise iki yeni noktayı birleştirir. Demek ki $(g \circ_T f)(x)$, $f(x) \in Y$ olduğunda $g(f(x))$'tir ve $f(x) = \ast$ olduğunda $\ast$'dır. Bu, kısmi fonksiyonların bileşkesidir: $f$, $x$'te tanımlı ve $g$, $f(x)$'te tanımlı olduğunda $x$'te tanımlıdır.
:::

::: lean prop:mnd-maybe-partial
:::

@fig:mnd-kleisli içindeki resim, kısmi fonksiyonların bir bileşkesini bu yolla hesaplar.

::: figure fig:mnd-kleisli {fig=f6-mnd-kleisli width=0.95}
$X = \{0, 1, 2, 3\}$ üzerindeki belki monadı için iki kısmi fonksiyonun Kleisli bileşkesi. Solda: $f \colon X \to X + 1$, $0, 1, 3$'ü sırasıyla $1, 3, 0$'a ve $2$'yi yeni $\star$ noktasına gönderir; $g \colon X \to X + 1$, $0, 2, 3$'ü sırasıyla $2, 3, 1$'e ve $1$'i $\star$'a gönderir. $T(g)$ fonksiyonu $g$'yi $\star \mapsto \star$ ile genişletir ve $\mu$ iki yeni noktayı birleştirir. Sağda: $\mu \circ T(g) \circ f$ bileşkesi, kısmi fonksiyonların bileşkesidir. $1 \mapsto 1$ ve $3 \mapsto 2$ olmak üzere $4$ noktanın $2$'sinde tanımlıdır. Program bileşkeyi iki yolla da hesaplar ve sonuçların uyuştuğunu kontrol eder. Kleisli kategorisinin birim yasalarını $X$'ten $X + 1$'e giden $625$ fonksiyonun hepsi üzerinde, birleşme yasasını da $f$ bunların herhangi ikisinin arasındayken kontrol eder.
:::

Öbür iki örnek şunlardır.

1. *Bağıntılar.* Bir $f \colon X \to \mathcal{P}(Y)$ fonksiyonu, $X$'ten $Y$'ye bir $R_f = \{(x, y) : y \in f(x)\}$ [[relation|bağıntısıdır]]. Kleisli bileşkesi $x$'i $\bigcup_{y \in f(x)} g(y)$'ye gönderir. Demek ki $z \in (g \circ_T f)(x)$ olması, $(x, y) \in R_f$ ve $(y, z) \in R_g$ olan bir $y$ bulunması demektir. Bu, bağıntıların bileşkesidir, dolayısıyla kuvvet kümesi monadının Kleisli kategorisi, kümelerin ve bağıntıların $\mathsf{Rel}$ kategorisidir.
2. *Listeler.* Bir $f \colon X \to Y^\ast$ fonksiyonu her girdi için bir değerler listesi verir. Bileşke, $g$'yi $f(x)$'in her elemanına uygular ve listeleri art arda yazar. $f(1) = [2, 3]$, $g(2) = [5]$ ve $g(3) = [6, 7]$ için bileşke $1$'i $[5, 6, 7]$'ye gönderir.

`monad` paketi, Kleisli morfizmalarının bileşkesini @alg:mnd-kleisli algoritmasıyla alır.

::: algorithm alg:mnd-kleisli (Sonlu kümeler üzerinde Kleisli bileşkesi)
1. $T(g) \colon T(Y) \to T(T(Z))$ tablosunu ve $\mu_Z$ tablosunu hesaplayın
2. her $x \in X$ için:
3. | $h(x) = \mu_Z(T(g)(f(x)))$ olsun
4. $h$'yi döndürün
:::

::: lean alg:mnd-kleisli
:::

Maliyet, $O(|T(Y)| + |T(T(Z))|)$ adım alan adım 1'in tablolarından sonra $O(|X|)$ adımdır. Döngü şudur.

```go file=examples/F6/monad/monad.go region=kleisli
Tg := T.Map(g, T.Size(k)) // T(g): T(Y) → T(T(Z))
mu := T.Mult(k)           // μ: T(T(Z)) → T(Z)
h := make([]int, len(f))
for x, y := range f {
    h[x] = mu[Tg[y]]
}
```

## Eilenberg-Moore kategorisi

::: definition def:mnd-eilenberg-moore (Eilenberg-Moore kategorisi)
$T$, $\mathcal{C}$ üzerinde bir monad olsun. $\mathcal{C}^T$ **Eilenberg-Moore kategorisi**nin (Eilenberg-Moore category) nesneleri $T$'nin cebirleri, morfizmaları cebir morfizmalarıdır. $U^T \colon \mathcal{C}^T \to \mathcal{C}$ unutkan funktörü $(X, a)$'yı $X$'e gönderir.
:::

::: lean def:mnd-eilenberg-moore
:::

@sec:mnd-algebras gereğince liste monadının Eilenberg-Moore kategorisi $\mathsf{Mon}$'dur, belki monadınınki noktalı kümelerin kategorisidir. Kuvvet kümesi monadınınki, tam kafeslerin ve en küçük üst sınırları koruyan fonksiyonların kategorisidir.

::: theorem thm:mnd-eilenberg-moore (Her monad bir eşleniklikten gelir)
$T$, $\mathcal{C}$ üzerinde bir monad olsun.

1. $F^T(X) = (T(X), \mu_X)$ ve $F^T(f) = T(f)$ olan $F^T \colon \mathcal{C} \to \mathcal{C}^T$ funktörü, $U^T$'nin sol eşleniğidir. Birim $\eta$'dır, $(Y, b)$'deki kobirim $b$'dir ve $F^T \dashv U^T$ eşlenikliğinin monadı $T$'dir.
2. $F_T(X) = X$ ve $F_T(f) = \eta_Y \circ f$ olan $F_T \colon \mathcal{C} \to \mathcal{C}_T$ funktörü, $G_T(Y) = T(Y)$ ve $G_T(g) = \mu_Z \circ T(g)$ olan $G_T \colon \mathcal{C}_T \to \mathcal{C}$ funktörünün sol eşleniğidir. $F_T \dashv G_T$ eşlenikliğinin monadı $T$'dir.
:::

::: proof
1. $(T(X), \mu_X)$ çifti, @sec:mnd-algebras kısmındaki serbest cebirdir ve $T(f)$ bir cebir morfizmasıdır. $b \circ \mu_Y = b \circ T(b)$ birleşme yasası, $b \colon (T(Y), \mu_Y) \to (Y, b)$'nin bir cebir morfizması olduğunu söyler. Bir $h \colon (Y, b) \to (Y', b')$ cebir morfizması için kobirimin doğallığı $h \circ b = b' \circ T(h)$'dir ve bu, tanımın kendisidir. Üçgen özdeşlikleri $\mu_X \circ T(\eta_X) = 1$ ve $b \circ \eta_Y = 1$, yani sağ birim yasası ve cebirin birim yasasıdır. @thm:adj-unit-counit gereğince bu bir eşlenikliktir. Monadı, birimi $\eta$ ve çarpması $U^T(\mu_X) = \mu_X$ olan $U^T F^T = T$'dir.
2. $F_T$ funktörü bileşkeleri korur, çünkü birim yasası ve $\eta$'nın doğallığı gereğince $F_T(g) \circ_T F_T(f) = \mu \circ T(\eta) \circ T(g) \circ \eta \circ f = \eta \circ g \circ f$ olur. $G_T$ funktörü bileşkeleri korur, çünkü birleşme yasası ve $\mu$'nün doğallığı gereğince $G_T(g \circ_T f) = \mu \circ T(\mu) \circ T(T(g)) \circ T(f) = \mu \circ T(g) \circ \mu \circ T(f)$ olur. İkisi de birim morfizmaları korur, çünkü $F_T(1_X) = \eta_X$ ve $G_T(\eta_X) = \mu_X \circ T(\eta_X) = 1$. $\mathcal{C}_T(F_T(X), Y)$ ve $\mathcal{C}(X, G_T(Y))$ hom-kümelerinin ikisi de $X \to T(Y)$ morfizmalarının kümesidir. Birim ve kobirim diliyle, birim $\eta_X$'tir ve $Y$'deki kobirim, bir $T(Y) \to Y$ Kleisli morfizması olarak okunan $1_{T(Y)}$'dir. Üçgen özdeşlikleri $1_{T(X)} \circ_T (\eta_{T(X)} \circ \eta_X) = \eta_X$ ve $\mu_Y \circ \eta_{T(Y)} = 1$'dir. $g \colon Y \to T(Y')$ için kobirimin doğallığı $\mu_{Y'} \circ T(g) = \mu_{Y'} \circ \eta_{T(Y')} \circ \mu_{Y'} \circ T(g)$ olduğunu söyler ve bu, sol birim yasasıdır. Son olarak $G_T F_T(f) = \mu_Y \circ T(\eta_Y) \circ T(f) = T(f)$ ve $G_T(1_{T(X)}) = \mu_X$ olur.
:::

::: lean thm:mnd-eilenberg-moore
:::

## Kleisli başlangıç, Eilenberg-Moore son nesnedir

$\mathcal{C}$ üzerinde bir $T$ monadı sabitleyelim. $F \colon \mathcal{C} \to \mathcal{D}$ olan ve monadı $T$ olan bütün $F \dashv G$ eşlenikliklerini ele alalım. @thm:mnd-eilenberg-moore bunlardan ikisini verir ve @fig:mnd-adjunctions içindeki resim, onların herhangi bir başkasıyla nasıl karşılaştırıldığını gösterir.

::: figure fig:mnd-adjunctions {fig=f6-mnd-adjunctions width=0.85}
Kleisli eşlenikliği, Eilenberg-Moore eşlenikliği ve monadı aynı $T$ olan bir $F \dashv G$ eşlenikliği, iki karşılaştırma funktörüyle birleştirilmiştir. $F_T \dashv G_T$, $F \dashv G$ ve $F^T \dashv U^T$ eşlenikliklerinin üçünün de $\mathcal{C}$ üzerindeki monadı $T$'dir. $L$ karşılaştırma funktörü $\mathcal{C}_T$ Kleisli kategorisinden $\mathcal{D}$'ye, $K$ karşılaştırma funktörü $\mathcal{D}$'den $\mathcal{C}^T$ Eilenberg-Moore kategorisine gider. Bunlar $L \circ F_T = F$, $G \circ L = G_T$, $K \circ F = F^T$ ve $U^T \circ K = G$ eşitliklerini sağlar. Program bu dört eşitliği, $\mathcal{D}$ noktalı kümelerin kategorisi olmak üzere belki monadı için, en çok $3$ noktalı kümeler arasındaki bütün nesneler ve morfizmalar üzerinde kontrol eder.
:::

::: theorem thm:mnd-initial-terminal (Kleisli başlangıç, Eilenberg-Moore son nesnedir) {lean="none: this library has the comparison functor, but not its uniqueness and not the functor from the Kleisli category"}
$F \dashv G$, birimi $\eta$, kobirimi $\varepsilon$ ve monadı $T$ olan bir eşleniklik olsun; burada $F \colon \mathcal{C} \to \mathcal{D}$.

1. $U^T \circ K = G$ ve $K \circ F = F^T$ olan tek bir $K \colon \mathcal{D} \to \mathcal{C}^T$ funktörü vardır. Bu funktör $K(Y) = (G(Y), G(\varepsilon_Y))$ ve $K(h) = G(h)$ ile verilir.
2. $G \circ L = G_T$ ve $L \circ F_T = F$ olan tek bir $L \colon \mathcal{C}_T \to \mathcal{D}$ funktörü vardır. Bu funktör $L(X) = F(X)$ ve $f \colon X \to T(Y)$ için $L(f) = \varepsilon_{F(Y)} \circ F(f)$ ile verilir.
:::

$K$ funktörü, eşlenikliğin **karşılaştırma funktörü**dür (comparison functor).

::: proof
Madde 1'i ispatlarız, madde 2 ise @exr:mnd-initial-terminal alıştırmasıdır. Önce $K(Y)$ bir cebirdir. $G(\varepsilon_Y) \circ \eta_{G(Y)} = 1$ birim yasası bir üçgen özdeşliğidir. $\varepsilon$'nun $\varepsilon_Y$ morfizmasındaki doğallığı $\varepsilon_Y \circ \varepsilon_{F G(Y)} = \varepsilon_Y \circ F G(\varepsilon_Y)$ verir. $G$ uygulanınca birleşme yasası bulunur:
$$ G(\varepsilon_Y) \circ \mu_{G(Y)} = G(\varepsilon_Y) \circ T(G(\varepsilon_Y)) . $$
$h \colon Y \to Y'$ için $\varepsilon$'nun $h$'deki doğallığı $G(h) \circ G(\varepsilon_Y) = G(\varepsilon_{Y'}) \circ T(G(h))$ verir, dolayısıyla $G(h)$ bir cebir morfizmasıdır. Demek ki $K$ bir funktördür ve $U^T \circ K = G$ olur. Ayrıca $K(F(X)) = (T(X), G(\varepsilon_{F(X)})) = (T(X), \mu_X) = F^T(X)$ ve $K(F(f)) = T(f)$ olur.

Teklik için $K'$, bu iki özelliği taşıyan bir funktör olsun. O zaman $K'(h) = G(h)$ olur ve bir $b$ yapı dönüşümü için $K'(Y) = (G(Y), b)$ olur. $K' F = F^T$ olduğundan $K'$ funktörü $\varepsilon_Y \colon F(G(Y)) \to Y$ morfizmasını bir $G(\varepsilon_Y) \colon (T(G(Y)), \mu_{G(Y)}) \to (G(Y), b)$ cebir morfizmasına gönderir. Demek ki $G(\varepsilon_Y) \circ \mu_{G(Y)} = b \circ T(G(\varepsilon_Y))$ olur. İki tarafın sağdan $T(\eta_{G(Y)})$ ile bileşkesini alın. Sol taraf, sağ birim yasası gereğince $G(\varepsilon_Y)$ olur. Sağ taraf, bir üçgen özdeşliği gereğince $b \circ T(G(\varepsilon_Y) \circ \eta_{G(Y)}) = b$ olur. Demek ki $b = G(\varepsilon_Y)$ ve $K' = K$ olur.
:::

Üç örnek verelim.

1. Serbest monoid eşlenikliği için $K(M)$, bir listenin çarpımını hesaplayan fonksiyonla birlikte $M$ kümesidir. @thm:mnd-list-monoids gereğince $K \colon \mathsf{Mon} \to \mathsf{Set}^T$ kategorilerin bir izomorfizmasıdır.
2. @sec:mnd-definition kısmındaki noktalı kümeler için $K(Y, y_0)$, $a(\ast) = y_0$ olan belki cebiridir. $K$ yine bir izomorfizmadır. Burada $L$, bir $X \to Y$ kısmi fonksiyonunu, $\ast$'ı ve fonksiyonun tanımsız olduğu noktaları $\ast$'a gönderen $X + 1 \to Y + 1$ fonksiyonuna gönderir.
3. $\mathsf{Top}$ üzerindeki $D \dashv U$ için monad birim monaddır. Bir $X$ kümesi üzerindeki tek cebiri $(X, 1_X)$'tir, dolayısıyla $\mathsf{Set}^T = \mathsf{Set}$ ve $K = U$ olur. Bu $K$ tam değildir: $\{0, 1\}$ üzerindeki aşikâr uzaydan ayrık uzaya giden birim fonksiyon sürekli değildir. Demek ki $K$ bir denklik değildir (@thm:eqv-criterion).

::: check chk:mnd-kleisli
1. Kuvvet kümesi monadının Kleisli kategorisinde $X$'in birim morfizması, bağıntı olarak nedir?
2. Liste monadı için $\mathbb{N}$ üzerinde $f(x) = [x, x]$ ve $g(x) = [x, x + 1]$ olsun. $(g \circ_T f)(0)$ ve $(f \circ_T g)(0)$ değerlerini hesaplayın.
3. Serbest grup eşlenikliği için, bir $G$ grubuna karşılık gelen $K(G)$ cebiri nedir?
:::
