---
title: "Bir lif çarpımının noktaları"
source: content/G13-schemes/04-fibre-products/04-fpr-points.md
source_hash: "a2877408"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir nokta ikilisi üzerindeki noktalar

$X \times_S Y$'nin bir $z$ noktası $(p(z), q(z))$ ikilisini verir. İki noktanın $S$'deki görüntüsü aynıdır. $z$, ikiliyle belirlenir mi? Değerleri sabit tutulan bir halkada olan noktalar için cevap, tanım gereğince, evettir. Uzayın noktaları için hayırdır. Sıradaki önerme bir ikili üzerinde kaç noktanın bulunduğunu söyler.

::: proposition prop:fpr-points (Bir ikili üzerindeki noktalar) {lean="none: the proof is long and is left to a later pass"}
$f : X \to S$ ve $g : Y \to S$ morfizmalar, $x \in X$ ve $y \in Y$ de $f(x) = g(y) = s$ olan noktalar olsun. @prop:schm-points önermesinin $i_x : \operatorname{Spec}\kappa(x) \to X$ ve $i_y : \operatorname{Spec}\kappa(y) \to Y$ morfizmaları şu morfizmayı verir:
$$ \operatorname{Spec}\big( \kappa(x) \otimes_{\kappa(s)} \kappa(y) \big) \to X \times_S Y . $$ {#eq:fpr-points}

1. Bu, $p(z) = x$ ve $q(z) = y$ olan $z$ noktalarının, alt küme topolojisiyle alınan kümesinin üzerine bir homeomorfizmadır. Sol taraftaki bir noktanın ve görüntüsünün kalan sınıfı cismi aynıdır.
2. $\kappa(x) \otimes_{\kappa(s)} \kappa(y)$ halkası sıfır değildir. Demek ki $f(x) = g(y)$ olan her $(x, y)$ ikilisinin üzerinde en az bir nokta vardır.
:::

::: proof
1. @thm:fpr-existence teoreminin 2. maddesi gereğince $(x, y)$ üzerindeki bütün noktalar tek bir $\operatorname{Spec}(A \otimes_R B)$ afin açık kümesindedir; burada $\operatorname{Spec} R$, $\operatorname{Spec} A$ ve $\operatorname{Spec} B$, $s$, $x$ ve $y$'nin komşuluklarıdır. Demek ki $S = \operatorname{Spec} R$, $X = \operatorname{Spec} A$ ve $Y = \operatorname{Spec} B$ olduğunu varsayabiliriz.

   *$x$ üzerindeki noktalar.* $p : \operatorname{Spec}(A \otimes_R B) \to \operatorname{Spec} A$ için @prop:aff-fibre önermesini kullanıyoruz. $(A \otimes_R B) \otimes_A \kappa(x) = \kappa(x) \otimes_R B$'nin spektrumu $p^{-1}(x)$ kümesine homeomorftur ve kalan sınıfı cisimleri aynıdır (@sec:aff-fibres).

   *$x$ ve $y$ üzerindeki noktalar.* Aynı önermeyi $\operatorname{Spec}(\kappa(x) \otimes_R B) \to \operatorname{Spec} B$ ve $y$ noktası için kullanıyoruz. $\kappa(x) \otimes_R \kappa(y)$'nin spektrumu, $x$ ve $y$ üzerindeki noktaların kümesine homeomorftur ve kalan sınıfı cisimleri, @sec:aff-fibres kısmındaki gibi, yine aynıdır.

   *Taban cismi.* $\kappa(s)$'den bir halkaya giden bir homomorfizma, $R \to \kappa(s)$ ile bileşkesiyle belirlenir, çünkü $\kappa(s)$'nin elemanları $R$'nin elemanlarının görüntülerinin kesirleridir. Demek ki $\kappa(x)$'ten ve $\kappa(y)$'den bir halkaya giden iki homomorfizma, ancak ve ancak $\kappa(s)$ üzerinde uyuşuyorsa $R$ üzerinde uyuşur. @thm:tnsm-algebra teoreminin 3. maddesi gereğince $\kappa(x) \otimes_R \kappa(y)$ ve $\kappa(x) \otimes_{\kappa(s)} \kappa(y)$ halkalarının evrensel özelliği aynıdır. Demek ki eşittirler.
2. İki çarpan da $\kappa(s)$ üzerinde sıfırdan farklı bir vektör uzayıdır. @thm:tnsm-free gereğince iki tabanın elemanlarının tensörleri tensör çarpımının bir tabanıdır.
:::

Demek ki $X \times_S Y$'nin $(x, y)$ üzerindeki noktaları, iki cismin bir tensör çarpımının asal idealleridir. Bu halkanın yalnız bir, birkaç ya da sonsuz sayıda asal ideali olabilir. İki çarpan da cisim olduğu hâlde nilpotent elemanları olabilir. Ama hiçbir zaman sıfır değildir.

::: example ex:fpr-fields (Cisimlerin spektrumlarının çarpımları)
1. *İki nokta.* @prop:tnsm-cc gereğince $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C} = \mathbb{C} \times \mathbb{C}$'dir. Demek ki $\operatorname{Spec}\mathbb{C} \times_{\mathbb{R}} \operatorname{Spec}\mathbb{C}$'nin tek bir ikili üzerinde iki noktası vardır. $\operatorname{Hom}_{\mathbb{R}}(\operatorname{Spec}\mathbb{C}, \operatorname{Spec}\mathbb{C})$ kümesinin iki elemanı, birim morfizma ve $c$ eşlenik alması, vardır. İki nokta $(\mathrm{id}, \mathrm{id})$ ve $(\mathrm{id}, c)$ morfizmalarının görüntüleridir.
2. *Nilpotent bir fonksiyon.* $k = \mathbb{F}_p(t)$ ve $u^p = t$ olmak üzere $K = k(u)$ olsun, dolayısıyla $K = \mathbb{F}_p(t^{1/p})$'dir. @ex:tnsm-inseparable gereğince $\varepsilon = u \otimes 1 - 1 \otimes u$ ile $K \otimes_k K = K[\varepsilon]/(\varepsilon^p)$'dir. Demek ki $\operatorname{Spec} K \times_k \operatorname{Spec} K$'nin yalnız bir noktası vardır ve indirgenmiş değildir.
3. *Sonsuz sayıda nokta.* $n \ge 1$ ve $K_n = \mathbb{Q}(\sqrt[n]{2}) = \mathbb{Q}[x]/(x^n - 2)$ olsun. $x^n - 2$ polinomu $\mathbb{Q}$ üzerinde indirgenemezdir ve $\mathbb{C}$'de $n$ kökü vardır. Demek ki @thm:tnsm-fields gereğince $K_n \otimes_{\mathbb{Q}} \mathbb{C} = \mathbb{C}^n$'dir. Buradan $\mathbb{C} \otimes_{\mathbb{Q}} \mathbb{C} = \mathbb{C} \otimes_{K_n} (K_n \otimes_{\mathbb{Q}} \mathbb{C})$'nin $n$ tane $\mathbb{C} \otimes_{K_n} \mathbb{C}$ halkasının bir çarpımı olduğu çıkar ve bunların hiçbiri $0$ değildir. Bu her $n$ için geçerlidir, dolayısıyla $\operatorname{Spec}\mathbb{C} \times_{\mathbb{Q}} \operatorname{Spec}\mathbb{C}$'nin sonsuz sayıda noktası vardır.
4. *Hiç nokta yok.* Farklı $p$ ve $q$ asal sayıları için $\mathbb{F}_p \otimes_{\mathbb{Z}} \mathbb{F}_q = 0$'dır, çünkü onun içinde $p$ ve $q$, $0$'dır. Demek ki $\operatorname{Spec}\mathbb{F}_p \times_{\mathbb{Z}} \operatorname{Spec}\mathbb{F}_q = \varnothing$'dir. İki noktanın $\operatorname{Spec}\mathbb{Z}$'deki görüntüleri farklıdır, dolayısıyla ikili yoktur. Aynı yolla $\mathbb{F}_p$ üzerindeki herhangi bir $X$ şeması ve $\mathbb{F}_q$ üzerindeki herhangi bir $Y$ şeması için $X \times_{\mathbb{Z}} Y = \varnothing$'dir.
:::

## İki doğrunun çarpımı

::: example ex:fpr-plane (İkililerden çok nokta)
$k$ cebirsel kapalı bir cisim olsun. Düzlem $\mathbb{A}^2_k = \mathbb{A}^1_k \times_k \mathbb{A}^1_k$'dir ve izdüşümler $x$ ve $y$ koordinatlarıdır. $\eta$, doğrunun jenerik noktası olsun. Düzlemin noktalarını ikililerine göre ayırıyoruz.

1. *Kapalı noktaların bir $(a, b)$ ikilisi üzerinde.* Burada $k \otimes_k k = k$'dir, dolayısıyla yalnız bir nokta, $(x - a, y - b)$, vardır.
2. *$(a, \eta)$ üzerinde.* Burada $k \otimes_k k(y) = k(y)$'dir. Biricik nokta, $x = a$ düşey doğrusunun jenerik noktasıdır. $(\eta, b)$ üzerinde bir yatay doğrunun jenerik noktasını buluruz.
3. *$(\eta, \eta)$ üzerinde.* $k(x) \otimes_k k(y)$ halkası, $k[x, y]$'nin, sıfırdan farklı polinomların $g(x)h(y)$ çarpımlarındaki yerelleştirmesidir. Asal idealleri, $k[x, y]$'nin böyle hiçbir çarpım içermeyen asallarıdır. Bunlar $(0)$ ve ne düşey ne de yatay doğru olan bütün indirgenemez $F = 0$ eğrilerinin $(F)$ idealleridir.

Demek ki $x = y$ köşegeninin, $y = x^2$ parabolünün ve bütün düzlemin jenerik noktalarının hepsi $(\eta, \eta)$ ikilisi üzerindedir (@fig:fpr-product-points). Topoloji de çarpım topolojisi değildir. Köşegen düzlemde kapalıdır. İki uzayın çarpımında, $a \neq b$ olan bir $(a, b)$ ikilisi çevresindeki her açık küme $(c, c)$ ikilileri içerir, çünkü doğrunun boş olmayan herhangi iki açık kümesi kesişir. Demek ki köşegen orada kapalı değildir.
:::

::: figure fig:fpr-product-points {fig=g13-fpr-product-points width=0.72}
Cebirsel kapalı bir $k$ cismi için, iki doğrunun nokta ikilileri üzerinde düzlemin noktaları. Doğruların jenerik noktaları uçlarda içi boş noktalar olarak çizilmiştir. $(\eta, \eta)$ üzerinde düzlemin jenerik noktası ve köşegen gibi, düşey ya da yatay doğru olmayan bütün eğrilerin jenerik noktaları vardır. Kutu, $(\eta, \eta)$ üzerindeki noktaların üçünü gösterir.
:::

Bir cismin spektrumundan çıkan bir morfizma üçüncü durumu açıklar. $k$ üzerinde bir $K$ cismi için $\operatorname{Spec} K$'den düzleme giden bir $k$-morfizması bir $(a, b) \in K^2$ ikilisidir. $a$ ve $b$'nin ikisi de $k$ üzerinde aşkın ise ikisi de $\eta$'ya gider. Düzlemin noktası, $a$ ve $b$'nin bir $F(a, b) = 0$ denklemini sağlayıp sağlamadığını yine de hatırlar.

## Bir nokta üzerindeki lif

::: definition def:fpr-fibre (Bir morfizmanın lifi)
$f : X \to S$ bir morfizma ve $s \in S$ olsun. $f$ için $s$ üzerindeki **morfizmanın lifi** (fibre of a morphism), şu $\kappa(s)$-şemasıdır:
$$ X_s = X \times_S \operatorname{Spec}\kappa(s) . $$ {#eq:fpr-fibre}
:::

::: lean def:fpr-fibre
:::

$\operatorname{Spec}\kappa(s)$'nin biricik noktasına uygulanan @prop:fpr-points gereğince $X_s$'nin noktaları, $f(x) = s$ olan $x \in X$ noktalarıdır; her $x$ için yalnız bir nokta vardır ve kalan sınıfı cisimleri aynıdır. $X_s \to X$ izdüşümü $f^{-1}(s)$ üzerine bir homeomorfizmadır. Bunu topoloji için kontrol etmek üzere $\operatorname{Spec} R \ni s$ ve $\operatorname{Spec} B \subseteq f^{-1}(\operatorname{Spec} R)$ afin açık kümelerini alın. $X_s$'nin $\operatorname{Spec} B$ üzerindeki açık parçası $\operatorname{Spec}(B \otimes_R \kappa(s))$'dir ve @prop:aff-fibre ona uygulanır. Demek ki yeni lif, afin parçalar üzerinde @sec:aff-fibres kısmının lifidir. Özel olarak, ancak ve ancak $s$, $f$'nin görüntüsünde değilse $X_s = \varnothing$'dir.

Bir $f : X \to S$ morfizması, her $s$ noktası üzerinde bir tane olmak üzere, bir $X_s$ şemaları ailesidir. İki doğru arasındaki bir dönüşüm için bile üyeler farklı olabilir.

::: example ex:fpr-square-map (Kare alma dönüşümünün lifleri)
$f : \mathbb{A}^1_{\mathbb{R}} \to \mathbb{A}^1_{\mathbb{R}}$, $x \mapsto x^2$ morfizması, yani $t \mapsto x^2$ ile $\mathbb{R}[t] \to \mathbb{R}[x]$ olsun. $t = a$ noktası üzerindeki lif $\operatorname{Spec}\mathbb{R}[x]/(x^2 - a)$'dır (@fig:fpr-square-map).

1. $a = 1$ için halka $\mathbb{R} \times \mathbb{R}$, yani kalan sınıfı cismi $\mathbb{R}$ olan iki noktadır.
2. $a = 0$ için $\mathbb{R}[x]/(x^2)$'dir. Lif, katlılığı $2$ olan tek bir noktadır.
3. $a = -1$ için $\mathbb{C}$'dir. Lif, kalan sınıfı cisminin derecesi $2$ olan tek bir noktadır.
4. Jenerik nokta üzerinde halka $\mathbb{R}(t)[x]/(x^2 - t) = \mathbb{R}(x)$'tir; bu, $\mathbb{R}(t)$ üzerindeki derecesi $2$ olan bir cisimdir.

Gerçek analiz iki nokta görür, tek bir nokta görür, hiç nokta görmez. @prop:aff-fibre-degree önermesinin söylediği gibi, liflerin halkalarının kalan sınıfı cismi üzerindeki boyutu bütün durumlarda $2$'dir.
:::

::: figure fig:fpr-square-map {fig=g13-fpr-square-map width=0.95}
$x \mapsto x^2$'nin $a = -1$, $0$ ve $1$ üzerindeki lifleri. Dönüşümün grafiği, bir lif $a$'nın yukarısındaki noktaların kümesi olacak biçimde döndürülmüştür. $-1$ üzerinde kalan sınıfı cismi $\mathbb{C}$ olan tek bir nokta, $0$ üzerinde çift katlı bir nokta, $1$ üzerinde ise iki nokta vardır.
:::

::: example ex:fpr-hyperbolas (Bir hiperbol ailesi)
$k$ bir cisim ve $f : \mathbb{A}^2_k \to \mathbb{A}^1_k$, $(x, y) \mapsto xy$ morfizması olsun. $t = c$ üzerindeki lif $xy = c$ eğrisidir (@fig:fpr-hyperbolas).

1. $c \in k^\times$ için halka, $y = cx^{-1}$ olduğundan, $k[x, y]/(xy - c) = k[x, x^{-1}]$'dir. Demek ki bütün bu lifler, bir noktası çıkarılmış doğruya izomorftur.
2. $c = 0$ için halka $k[x, y]/(xy)$'dir ve lif iki eksenin birleşimidir. Bağlantılıdır ve indirgenebilirdir.
3. Jenerik nokta üzerinde halka $k(t)[x, x^{-1}]$'dir. Burada $k[x, y] \otimes_{k[t]} k(t)$, $k[x, y]$'nin, $xy$'deki sıfırdan farklı polinomlardaki yerelleştirmesidir.

Jenerik lif, 1. maddedeki lifler gibi görünür. $0$ üzerindeki özel lif farklıdır: bir hiperbol, kesişen iki doğru olur.
:::

::: figure fig:fpr-hyperbolas {fig=g13-fpr-hyperbolas width=0.95}
$(x, y) \mapsto xy$'nin $t = -1$, $-1/4$, $0$, $1/4$ ve $1$ üzerindeki liflerinin gerçek noktaları. $t \to 0$ için hiperboller iki eksene yaklaşır.
:::

::: check chk:fpr-points
1. $\operatorname{Spec}\mathbb{Q}(\sqrt[3]{2}) \times_{\mathbb{Q}} \operatorname{Spec}\mathbb{Q}(\sqrt[3]{2})$'nin kaç noktası vardır? Kalan sınıfı cisimlerinin $\mathbb{Q}$ üzerindeki dereceleri nedir?
2. $k$ cebirsel kapalı olsun. $\mathbb{A}^2_k$'nin hangi noktaları, $xy = 1$'in jenerik noktasıyla aynı ikilinin üzerindedir?
3. $k$ bir cisim olmak üzere, $\mathbb{A}^1_k \to \mathbb{A}^1_k$, $x \mapsto x^3 - x^2$'nin $0$ üzerindeki liflerini bulun.
4. $\mathbb{A}^1_{\mathbb{R}} \times_{\mathbb{R}} \mathbb{A}^1_{\mathbb{R}}$'nin hangi noktaları $(x^2 + 1)$ ve $(y^2 + 1)$ noktalarının ikilisi üzerindedir?
:::
