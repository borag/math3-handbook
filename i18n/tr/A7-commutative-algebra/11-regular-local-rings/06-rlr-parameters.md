---
title: "Düzenli parametre sistemleri"
label: sec:rlr-parameters
source: content/A7-commutative-algebra/11-regular-local-rings/06-rlr-parameters.md
source_hash: "14707d83"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir noktada koordinatlar

::: definition def:rlr-regular-parameters (Düzenli parametre sistemi)
$(A, \mathfrak{m}, k)$, boyutu $d$ olan düzenli bir yerel halka olsun. $\mathfrak{m}$'yi üreten $d$ elemanlık bir $x_1, \dots, x_d$ dizisine $A$'nın bir **düzenli parametre sistemi** (regular system of parameters) denir.
:::

::: lean def:rlr-regular-parameters
:::

Bu bir [[system-of-parameters|parametre sistemidir]] ve tanım daha fazlasını ister. $k[x, y]_{(x, y)}$ içinde $x, y^2$ dizisi bir parametre sistemidir, ama düzenli bir parametre sistemi değildir. @prop:rlr-dim-edim gereğince $\mathfrak{m}$'nin $d$ elemanı ancak ve ancak sınıfları $\mathfrak{m}/\mathfrak{m}^2$'nin bir tabanını oluşturuyorsa düzenli bir parametre sistemidir. Bir DVR için bu tek bir elemandır, yani bir yerel üreteçtir.

::: proposition prop:rlr-quotient (Düzenli bölüm halkaları)
$(A, \mathfrak{m}, k)$, boyutu $d$ olan düzenli bir yerel halka olsun.

1. $x_1, \dots, x_i \in \mathfrak{m}$ olsun. Üç koşul denktir. $A/(x_1, \dots, x_i)$ halkası düzenlidir ve boyutu $d - i$'dir. $x_1, \dots, x_i$'nin $\mathfrak{m}/\mathfrak{m}^2$ içindeki sınıfları doğrusal bağımsızdır. $x_1, \dots, x_i$ elemanları $A$'nın düzenli bir parametre sisteminin bir parçasıdır.
2. $I \subseteq \mathfrak{m}$, $A/I$ düzenli olacak biçimde bir ideal olsun. O zaman $I$, $A$'nın düzenli bir parametre sisteminin bir parçasıyla üretilir.
:::

::: proof
1. Bağımsız sınıflar $\mathfrak{m}/\mathfrak{m}^2$'nin bir tabanına genişletilebilir ve bir tabanın kaldırılmışları düzenli bir parametre sistemidir. Demek ki son iki koşul denktir. $B = A/(x_1, \dots, x_i)$ koyun ve $w$, sınıfların gerdiği uzayın boyutu olsun. @lem:rlr-cut gereğince $\operatorname{edim} B = d - w \ge d - i$ olur. $B$ düzenli ve boyutu $d - i$ ise $w = i$'dir ve sınıflar bağımsızdır. Tersine, $w = i$ olsun. @prop:hsam-parameters-exist gereğince $\dim B \ge d - i = \operatorname{edim} B$ olur. $\dim B \le \operatorname{edim} B$ olduğundan $B$ düzenlidir ve boyutu $d - i$'dir.
2. $W$, $I$'nın $\mathfrak{m}/\mathfrak{m}^2$ içindeki görüntüsü ve $i = \dim_k W$ olsun. @lem:rlr-cut gereğince $\dim A/I = \operatorname{edim} A/I = d - i$ olur. Sınıfları $W$'nin bir tabanı olan $x_1, \dots, x_i \in I$ seçin. 1. madde gereğince $B = A/(x_1, \dots, x_i)$ düzenlidir ve boyutu $d - i$'dir, dolayısıyla @thm:rlr-domain gereğince bir tamlık bölgesidir. $J = I/(x_1, \dots, x_i)$ olsun; bu, $B$'nin $B/J = A/I$ olan bir idealidir. $J \neq 0$ ise $B$'nin $J$'yi içeren asallarının, uzunluğu $\dim B/J$ olan bir zincirini alın. $B$'nin $0$ asalı $J$'yi içermez, dolayısıyla zinciri uzatır ve $\dim B > \dim B/J = d - i$ olur; bu yanlıştır. Demek ki $J = 0$ ve $I = (x_1, \dots, x_i)$ olur.
:::

::: lean prop:rlr-quotient
:::

::: corollary cor:rlr-hypersurface (Bir elemana bölmek)
$A$ düzenli bir yerel halka ve $f \in \mathfrak{m}$ sıfırdan farklı olsun. O zaman $A/(f)$ ancak ve ancak $f \notin \mathfrak{m}^2$ ise düzenlidir.
:::

::: proof
$A$ bir tamlık bölgesi olduğundan $\dim A/(f) = \dim A - 1$'dir (@prop:hsam-hypersurface). @lem:rlr-cut gereğince $\operatorname{edim} A/(f)$, $f \notin \mathfrak{m}^2$ için $\dim A - 1$, $f \in \mathfrak{m}^2$ için $\dim A$'dır.
:::

::: lean cor:rlr-hypersurface
:::

@prop:rlr-polynomial-local ile birlikte bu, her cisim üzerinde hiperyüzeyler sorusunu çözer. $P = k[x_1, \dots, x_n]$ olsun ve $f \ne 0$, $P$'nin bir $\mathfrak{n}$ maksimal idealinin içinde olsun. $P/(f)$'nin $\mathfrak{n}$'deki yerel halkası ancak ve ancak $f$, $\mathfrak{n}^2P_{\mathfrak{n}}$ içinde değilse düzenlidir.

@fig:rlr-parameters içinde görüldüğü gibi, düzenli bir parametre sistemi $A$'nın boyutunu her seferinde bir düşürür. Yol üzerindeki her $A/(x_1, \dots, x_i)$ halkası düzenli bir yerel halkadır, dolayısıyla bir tamlık bölgesidir. Demek ki
$$ 0 \subset (x_1) \subset (x_1, x_2) \subset \dots \subset (x_1, \dots, x_d) = \mathfrak{m} $$ {#eq:rlr-chain}
asalları, uzunluğu $d$ olan bir zincir oluşturur. Her bölüm halkasında sıradaki $x_{i+1}$ sıfır bölen olmayan bir elemandır.

::: figure fig:rlr-parameters {fig=a7-rlr-parameters width=0.6}
Bir noktanın yakınında pürüzsüz bir yüzey ve üzerinde, noktada farklı yönlerde kesişen $x_1 = 0$ ve $x_2 = 0$ eğrileri. $x_1$ ve $x_2$ fonksiyonları düzenli bir parametre sistemidir. Bunlardan birine bölmek bir eğrinin yerel halkasını verir, ikisine birden bölmek ise noktayı bırakır.
:::

## Tamlama

::: proposition prop:rlr-completion (Düzenlilik ve tamlama)
$(A, \mathfrak{m}, k)$, $\mathfrak{m}$-adik tamlaması $\hat A$ olan bir yerel Noether halkası olsun. O zaman $A$ ancak ve ancak $\hat A$ düzenli ise düzenlidir. Bu durumda $A$'nın düzenli bir parametre sistemi $\hat A$'nın da düzenli bir parametre sistemidir.
:::

::: proof
@thm:acmp-noetherian ve @prop:acmp-local gereğince $\hat A$, maksimal ideali $\hat{\mathfrak{m}} = \mathfrak{m}\hat A$ ve kalan sınıfı cismi $k$ olan bir yerel Noether halkasıdır. @prop:acmp-complete gereğince $\hat A/\hat{\mathfrak{m}}^2 \cong A/\mathfrak{m}^2$ olur. Bu iki halkanın maksimal idealleri birbirine karşılık gelir, dolayısıyla $\hat{\mathfrak{m}}/\hat{\mathfrak{m}}^2 \cong \mathfrak{m}/\mathfrak{m}^2$ ve $\operatorname{edim} \hat A = \operatorname{edim} A$ olur. Ayrıca $\dim \hat A = \dim A$'dır (@cor:hsam-completion). Bu, birinci iddiayı ispatlar. $x_1, \dots, x_d$, $\mathfrak{m}$'yi üretiyorsa $\mathfrak{m}\hat A$'yı da üretir.
:::

::: lean prop:rlr-completion
:::

Demek ki düzenli bir yerel halkanın tamlaması yine bir tamlık bölgesidir (@thm:rlr-domain). Bu, $A$ için aynı önermeden daha fazlasını söyler. @ex:rlr-two-branches içindeki düğümün yerel halkası bir tamlık bölgesidir, ama $\operatorname{char} k \ne 2$ için tamlaması değildir. Bu anlamda düzenli bir noktadan yalnızca bir kol geçer.

Örneğin $k[x, y]_{(x, y)}$ ve $\mathbb{Q}$ üzerinde $x^2 + y^2 + z^2 = 1$ küresinin $(0, 0, 1)$'deki yerel halkası düzenlidir ve boyutları $2$'dir. İkisinin de tamlaması $k = \mathbb{Q}$ olmak üzere $k[[X, Y]]$'dir. Genel olarak, bölüm dönüşümüyle kalan sınıfı cismine izomorf olan bir cisim içeren, boyutu $d$ olan düzenli bir yerel halkanın tamlaması $k[[X_1, \dots, X_d]]$'dir (@exr:rlr-completion).

::: check chk:rlr-parameters
1. $(x + y, x - y)$, $(x + y^2, y)$ ve $(x, xy)$ çiftlerinden hangileri $\mathbb{Q}[x, y]_{(x, y)}$'nin düzenli parametre sistemidir?
2. $\mathbb{Z}[x]_{(p, x)}/(x^2 - p)$ hangi $p$ asalları için düzenlidir? $\mathbb{Z}[x]_{(p, x)}/(x^2 - p^2)$ hangileri için düzenlidir?
3. $x_1 = p$ olmak üzere $\mathbb{Z}[x]_{(p, x)}$ için @eq:rlr-chain zincirini verin.
:::
