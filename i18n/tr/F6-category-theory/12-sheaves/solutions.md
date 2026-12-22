---
title: "Çözümler"
source: content/F6-category-theory/12-sheaves/solutions.md
source_hash: "4ea0e2b4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:shv-opening
1. Evet. Yapıştırılan $f$ fonksiyonu süreklidir ve $x \in U_i$ olan bir $i$ için $f(x) = f_i(x) > 0$ olur. Pozitiflik yerel bir koşuldur.
2. Yerel sabit bir fonksiyon $3$ aralığın her biri üzerinde sabittir, bu yüzden bunlardan $2^3 = 8$ tane vardır ve $2$'si sabittir.
3. $i = 1, \dots, n$ için $U_i$ üzerinde $|f_i| \le M_i$ ise yapıştırılan fonksiyon $|f| \le \max(M_1, \dots, M_n)$ eşitsizliğini sağlar.
:::

::: answer chk:shv-presheaves
1. Alt kümelerin her $U \subseteq V$ çifti için bir morfizma vardır. Her nokta ya ikisinde de değildir ya yalnızca $V$'dedir ya da ikisindedir, bu yüzden $3^3 = 27$ morfizma vardır.
2. Evet, çünkü birim fonksiyonların bileşkeleri birim fonksiyonlardır. Bir demet değildir, çünkü $F(\varnothing)$'nin $2$ elemanı vardır.
3. $W \cap \{a, b\} = \{a\}$ olan $W$ açık kümeleri. $X \cap \{a, b\} = \{a, b\}$ olduğundan yalnızca $W = \{a\}$.
:::

::: answer chk:shv-sheaves
1. Hayır. Bu, $P_{\mathbb{R}}$ sabit ön demetidir ve $(0, 1) \cup (2, 3)$ boş olmayan, bağlantılı olmayan bir açık kümedir, bu yüzden @prop:shv-constant-connected uygulanır.
2. Evet. $F(\varnothing)$ bir noktadır, bu yüzden @prop:shv-sierpinski gereğince bir demettir.
3. @ex:shv-span gereğince $F(\{a, b\}) \cong F(\{a\}) \times F(\{b\})$ olur ve $2 \cdot 3 = 6$ elemanı vardır.
:::

::: answer chk:shv-stalks
1. Aynıdırlar. Sürekli bir fonksiyon $[-1/2, 1/2]$ üzerinde sınırlıdır, bu yüzden $0$'daki filizi, $(-1/2, 1/2)$ üzerindeki sınırlı bir fonksiyonun filizidir. Dolayısıyla $B_0 \to C_0$ fonksiyonu birebir örtendir.
2. $U_0 = S$ ve $U_1 = \{1\}$'dir, bu yüzden $F_0 = F(S)$ ve $F_1 = F(\{1\})$ olur.
3. $0$'da hayır: $x > 0$ için $\max(0, x) > 0$'dır, bu yüzden fonksiyonlar $0$'ı içeren her aralıkta farklıdır. $-1$'de evet: ikisi de $(-2, 0)$ üzerinde $0$'dır.
:::

::: answer chk:shv-etale
1. Kümenin $3$ bileşeni vardır, bu yüzden $2^3 = 8$ kesit vardır.
2. $\mathbb{R}$ üzerindeki $t \mapsto t^2$ dönüşümü $0$'ı içeren hiçbir açık küme üzerinde birebir değildir, bu yüzden bir yerel homeomorfizma değildir. $\mathbb{R} \setminus \{0\}$ üzerinde iki yarı doğrunun her birini $(0, \infty)$ açık kümesine homeomorf olarak götürür, bu yüzden bir yerel homeomorfizmadır.
3. $\pi$, $s \in F(U)$'nun temel açık kümesini $U$'nun tamamına götürür ve $\operatorname{Et}(F)$'nin her açık kümesi temel açık kümelerin bir birleşimidir.
:::

::: answer chk:shv-sheafification
1. $C$ demetidir. Sürekli bir fonksiyon her noktayı içeren bir açık küme üzerinde sınırlıdır, bu yüzden $B \to C$ içermesi saplar üzerinde birebir örtendir. Dolayısıyla indüklediği $B^{\#} \to C$ morfizması saplar üzerinde birebir örtendir ve @thm:shv-stalks-iso gereğince bir izomorfizmadır.
2. $a \notin \{b\}$ olduğundan $(a_\ast A)(\{b\})$ bir noktadır. $c$'deki sap $(a_\ast A)(U_c) = (a_\ast A)(X) = A$'dır.
3. Evet. @thm:shv-abelian gereğince koçekirdeğin sapları $G_x / \varphi_x(F_x) = 0$'dır, bu yüzden @thm:shv-stalks-iso gereğince koçekirdek $0$'dır; koçekirdeği $0$ olan bir morfizma da bir epimorfizmadır.
:::

::: answer chk:shv-images
1. $f_\ast F = F(p) \times F(q)$, $6$ elemanlı bir kümedir ve onun $f^{-1}$ altındaki görüntüsü, değeri bu küme olan sabit demettir. $p$ ve $q$'daki saplarının $6$, global kesitlerinin kümesinin $36$ elemanı vardır.
2. $j_\ast \underline{\mathbb{Z}}((-1, 2)) = \underline{\mathbb{Z}}((-1, 2) \cap (0, 1)) = \underline{\mathbb{Z}}((0, 1)) = \mathbb{Z}$.
3. @eq:shv-inverse-stalk gereğince sap her $x$'te $G_y$'dir.
:::

## Alıştırmalar

::: solution exr:shv-continuous-presheaf
Sürekli fonksiyonların toplamları ve çarpımları ile sabitler süreklidir ve kısıtlama bunları korur, bu yüzden kısıtlama bir halka homomorfizmasıdır. $0$ ve $\max(0, x - 1)$ fonksiyonları $(0, 1)$ üzerinde uyuşur, bu yüzden kısıtlama birebir değildir. $(0, 1)$ üzerindeki $1/x$ fonksiyonu sınırlı değildir; $\mathbb{R}$ üzerindeki sürekli bir fonksiyon ise $[0, 1]$ üzerinde sınırlıdır, bu yüzden kısıtlama örten değildir.
:::

::: solution exr:shv-two-components
Aralıklar kesişmez ve $P(\varnothing)$ bir noktadır, bu yüzden $4$ çiftin hepsi uyumludur. $P(X) = \{0, 1\}$'in $2$ elemanı vardır ve bunların kısıtlamaları sabit çiftlerdir. @prop:shv-constant gereğince $P^{\#}(X)$ yerel sabit fonksiyonların kümesidir ve $2^2 = 4$ elemanı vardır.
:::

::: solution exr:shv-constant-stalks
Yerel sabit bir $f$, $x$'i içeren bir $V$ açık kümesi üzerinde sabittir, bu yüzden $x$'teki filizi $f(x)$ sabitinin filizidir. Dolayısıyla $[f]_x \mapsto f(x)$ iyi tanımlı bir $\underline{A}_x \to A$ fonksiyonudur. Örtendir, çünkü sabitler yerel sabittir. $f(x) = g(x)$ ise $f$ ve $g$, $x$'i içeren ve üzerinde ikisinin de sabit olduğu bir açık kümede uyuşur, bu yüzden fonksiyon birebirdir.
:::

::: solution exr:shv-section-restriction
$U$ üzerindeki bir $s$ kesiti her $x \in U$ için $s(x) = x$ eşitliğini sağlar. Bu yüzden yalnızca $U \subseteq E$ ise vardır ve o zaman, alt uzay topolojisi için sürekli olan içermedir. $V \subseteq U$ için kısıtlama dönüşümü, $U \subseteq E$ olduğunda noktayı noktaya gönderir, $U \not\subseteq E$ olduğunda boş fonksiyondur. $x$'teki sap, ancak ve ancak $x \in U \subseteq E$ olan bir $U$ açık kümesi varsa, yani $x$ bir iç nokta ise boştan farklıdır ve o zaman bir noktadır.
:::

::: solution exr:shv-indiscrete
$X$'in bir örtüsünün birleşimi $X$'tir, bu yüzden $X$'i içerir ve hiçbir koşul getirmez. Dolayısıyla tek koşul $\varnothing$'nin boş örtüsüdür: $F(\varnothing)$ bir noktadır. O zaman demetlerin bir morfizması bir $F(X) \to G(X)$ fonksiyonudur, çünkü $\varnothing$'deki bileşen zorunludur. Her $A$ kümesi, $F(X) = A$ ve $F(\varnothing)$ bir nokta olan demet için $F(X)$'tir, bu yüzden $F \mapsto F(X)$ bir denkliktir. $x$'i içeren tek açık küme $X$'tir, bu yüzden $F_x = F(X)$ olur.
:::

::: solution exr:shv-sierpinski-morphisms
$0$'ı yalnızca $S$ içerdiğinden $S$'nin her örtüsü $S$'yi içerir, $\{1\}$'in her örtüsü de $\{1\}$'i içerir. $U$'nun kendisini içeren bir örtü hiçbir koşul getirmez, çünkü uyumlu bir aile, $U$ üzerindeki bileşeninin kısıtlamasıdır. Bu yüzden $F$, ancak ve ancak $F(\varnothing)$ bir nokta ise bir demettir ve o zaman $F$, $F(S) \to F(\{1\})$ fonksiyonudur. Bir morfizmanın bileşenleri $\varphi_S$ ve $\varphi_{\{1\}}$'dir, $\varnothing$'deki bileşen zorunludur ve $\{1\} \subseteq S$ için doğallık karenin değişmeli olduğunu söyler. $|F(S)|, |F(\{1\})| \in \{1, 2\}$ olduğunda fonksiyonların sayısı $1^1 + 1^2 + 2^1 + 2^2 = 8$'dir.
:::

::: solution exr:shv-locally-bounded
$L(U)$, $U$ üzerindeki yerel sınırlı fonksiyonların kümesi olsun. Kısıtlama bir fonksiyonu yerel sınırlı bırakır. Fonksiyonlar için yerellik sağlanır. Yapıştırılan bir fonksiyon, $x$'i içeren ve bir $U_i$'nin içinde olan bir açık küme üzerinde sınırlıdır, bu yüzden yapıştırma sağlanır. $B' \to L$ içermesi saplar üzerinde birebirdir; örtendir de, çünkü yerel sınırlı bir fonksiyon $x$'i içeren bir açık küme üzerinde sınırlıdır. Bu yüzden $B'^{\#} \to L$ morfizması saplar üzerinde birebir örtendir ve @thm:shv-stalks-iso gereğince bir izomorfizmadır. $(0, 1)$ üzerindeki $1/x$ fonksiyonu yerel sınırlıdır ve sınırlı değildir.
:::

::: solution exr:shv-skyscraper-image
$(i_\ast A)(U) = A(i^{-1}(U))$'dur; bu, $x \in U$ olduğunda $A$, $x \notin U$ olduğunda tek noktalı $A(\varnothing)$ kümesidir. Bunlar $x_\ast A$'nın kümeleri ve dönüşümleridir. @thm:shv-image-adjunction ve @eq:shv-inverse-stalk gereğince $O \to a_\ast A$ morfizmaları $O_a \to A$ fonksiyonlarıyla eşlenir. Burada $O_a = O(\{a\}) = \{\varnothing, \{a\}\}$'dır, bu yüzden $2^2 = 4$ morfizma vardır.
:::

::: solution exr:shv-germ-units
$f(x) \ne 0$ ise $x$'i içeren bir $V$ açık kümesi üzerinde $f \ne 0$'dır ve $1/f \in C(V)$ ters filizi verir. $[f]_x [g]_x = 1$ ise $f(x) g(x) = 1$, dolayısıyla $f(x) \ne 0$ olur. $f(x) = 0$ olan filizler $C_x \to \mathbb{R}$ değerlendirme homomorfizmasının çekirdeğini oluşturur. Bu, bölüm halkası $\mathbb{R}$ cismi olan bir idealdir, dolayısıyla maksimal bir idealdir. Her has ideal tersinir olmayan elemanlardan oluşur, bu yüzden bu çekirdeğin içindedir; demek ki tek maksimal ideal bu çekirdektir.
:::

::: solution exr:shv-equalizer-ab
Homomorfizmalar için ancak ve ancak $p(t) = q(t)$ ise $(p - q)(t) = 0$ olur, bu yüzden $p - q$'nun çekirdeği uyumlu ailelerin kümesidir. $F(U)$'daki tamlık $e$'nin birebir olduğunu, $\prod F(U_i)$'deki tamlık ise görüntüsünün bu çekirdek olduğunu söyler. İkisi birlikte $e$'nin uyumlu ailelere birebir örten bir fonksiyon olduğunu söyler ve bu, @thm:shv-equalizer teoreminin koşuludur.
:::

::: solution exr:shv-separated
Yerellik sağlansın ve $\eta_U(s) = \eta_U(t)$ olsun. O zaman $s$ ile $t$'nin her $x \in U$'daki filizleri aynıdır, bu yüzden noktaları içeren ve $U$'yu örten $W_x$ açık kümeleri üzerinde uyuşurlar. Yerellik $s = t$ verir. Tersine, her $\eta_U$ birebir olsun ve bir örtü için $s|_{U_i} = t|_{U_i}$ olsun. O zaman $s$ ile $t$'nin filizleri aynıdır, bu yüzden $\eta_U(s) = \eta_U(t)$ ve $s = t$ olur.
:::

::: solution exr:shv-double-cover
$\beta - \alpha \le 2 \pi$ olmak üzere bir $A = \{ e^{i \theta} : \alpha < \theta < \beta \}$ açık yayı üzerinde $e^{i \theta} \mapsto \pm e^{i \theta / 2}$ dönüşümleri iki kesittir ve $p$, $p^{-1}(A)$'nın iki yayının her birini $A$'ya homeomorf olarak götürür. Bu yüzden $p$ bir yerel homeomorfizmadır. $A$ üzerindeki iki sürekli karekök $s$ ve $s'$ için $s / s'$ oranı, bağlantılı bir küme üzerinde $\pm 1$ değerlerini alan sürekli bir fonksiyondur. Dolayısıyla sabittir ve tam $2$ kesit vardır. $S^1$ üzerindeki bir $s$ kesiti, $0 \le \theta < 2 \pi$ için sabit bir $\varepsilon$ işaretiyle $s(e^{i \theta}) = \varepsilon e^{i \theta / 2}$ verirdi. $\theta \to 2 \pi$ iken bu $-\varepsilon \ne s(1)$ değerine yakınsar ve bu bir çelişkidir. $r$ kökü olan bir $A$ yayı üzerinde $s \mapsto s / r$, $\{\pm 1\}$'e giden yerel sabit fonksiyonlara bir izomorfizmadır, bu yüzden demet yerel sabittir. Yaylar üzerinde $2$ kesiti olan sabit bir demetin bağlantılı $S^1$ üzerinde $0$ değil, $2$ kesiti olurdu.
:::

::: solution exr:shv-polynomial
İki kez kısıtlamak bir kez kısıtlamaktır, bu yüzden $\mathrm{Pol}$ bir ön demettir; kesitler fonksiyon olduğundan yerellik sağlanır. Yerel olarak polinom olan fonksiyonlar bir $L$ demeti oluşturur, çünkü koşul yereldir. $\mathrm{Pol} \to L$ içermesi saplar üzerinde birebir örtendir, bu yüzden indüklenen $\mathrm{Pol}^{\#} \to L$ morfizması saplar üzerinde birebir örtendir ve @thm:shv-stalks-iso gereğince $\mathrm{Pol}^{\#} \cong L$ olur. Bir aralık üzerinde, yakınında $f$'nin sabitlenmiş bir $q$ polinomuna eşit olduğu noktaların kümesi açıktır. Tümleyeni de açıktır, çünkü bir açık küme üzerinde uyuşan iki polinom eşittir. Bu yüzden bütün aralık üzerinde $f = q$ olur. $(0, 1) \cup (2, 3)$ üzerinde, $(0, 1)$'de $0$ ve $(2, 3)$'te $x$ olan fonksiyon $L$'dedir; $(0, 1)$ üzerinde sıfır olan bir polinom ise $0$'dır.
:::

::: solution exr:shv-images-compose
$(g \circ f)_\ast F(W) = F(f^{-1}(g^{-1}(W))) = (g_\ast f_\ast F)(W)$'dir ve kısıtlama dönüşümleri aynıdır. @thm:shv-image-adjunction gereğince $f^{-1} \circ g^{-1}$, $g_\ast \circ f_\ast = (g \circ f)_\ast$'in sol eşleniğidir; $(g \circ f)^{-1}$ de öyledir. Bir funktörün iki sol eşleniği izomorftur. $W \subseteq U$ açık olduğunda @ex:shv-images gereğince $j^{-1} G(W) = G(W)$'dir, bu yüzden $j^{-1} j_\ast F(W) = j_\ast F(W) = F(W \cap U) = F(W)$ olur ve kısıtlama dönüşümleri aynıdır. Dolayısıyla $j^{-1} j_\ast F \cong F$ olur.
:::

::: solution exr:shv-leray
$K$'nin tümleyeni açık aralıkların ayrık birleşimidir. $f$'yi, $a, b \in K$ olan her sınırlı $(a, b)$ boşluğunda doğrusal olarak, sınırsız bir boşlukta ise sabit olarak genişletin. Bir $x \in K$ noktasında genişleme her iki yandan süreklidir. $x$'te biten bir boşlukta doğrusal fonksiyon $f(x)$'e yakınsar; öbür durumda yakındaki yeni değerler, $f$'nin $K$'nin $x$ yakınındaki noktalarındaki değerlerinin arasındadır. Bu genişlemeyi her $U \supseteq K$ açık kümesine kısıtlamak, kolimitten çıkan fonksiyonun örten olduğunu gösterir. $K = \{0\}$ için kolimit $C_0$ sapıdır; $0$'ın ve $x$'in filizlerinin ikisi de $0 \in C(\{0\}) = \mathbb{R}$'ye gider, ama bu filizler farklıdır.
:::

::: solution exr:shv-godement
Merkezi $z_0$ olan bir $D$ diski üzerinde, $t \mapsto g(z_0 + t (z - z_0))$'ı $\exp$ boyunca, $g(z_0)$'ın sabitlenmiş bir logaritmasından başlayarak yükseltin. Yükseltmeler tektir ve bir kompaktlık argümanı, uç noktaların $z$'ye sürekli bağlı olduğunu gösterir. Bu yüzden $g$'nin $D$ üzerinde sürekli bir logaritması vardır ve $Q(D) = 0$ olur. $X$ üzerindeki $g$ için aynı argüman gereğince $[0, 2 \pi]$ üzerinde bir $L$ yükseltmesi vardır ve $\exp(L(2 \pi)) = \exp(L(0))$'dır, bu yüzden $(L(2 \pi) - L(0)) / (2 \pi i)$ sayısı bir tam sayıdır. Bu sayı çarpımlarda toplanır ve $g = \exp \circ f$ için $L(t) = f(e^{it})$ ile $0$'dır, bu yüzden $Q(X)$ üzerinde tanımlıdır. $g(z) = z^n$ için $n$'dir, bu yüzden fonksiyon örtendir. Sayı $0$ ise, çemberden çıkan ışınlar boyunca yükseltmek $X$ üzerinde $g$'nin sürekli bir logaritmasını verir, bu yüzden fonksiyon birebirdir.
:::

::: solution exr:shv-compute
Program $904$ ve $26$ yazdırır. @ex:shv-span gereğince bir demette $F(\{a, b\}) \cong F(\{a\}) \times F(\{b\})$'dir, bu yüzden en çok $2$ elemanlı kümelerle $F(\{a\})$ ve $F(\{b\})$'den biri bir noktadır. İkisi de birer nokta ise $F(X)$'in $1$ ya da $2$ elemanı vardır: $2$ demet. $|F(\{b\})| = 2$ ise $F(\{a, b\}) \to F(\{b\})$ fonksiyonu $2$ birebir örten fonksiyondan biridir ve $F(X) \to F(\{a, b\})$, $2 + 4$ fonksiyondan biridir: $12$ demet. $|F(\{a\})| = 2$ durumu $12$ tane daha verir, bu yüzden $2 + 12 + 12 = 26$ olur. Sierpiński uzayı üzerinde, $F(\varnothing)$, $F(\{1\})$ ve $F(S)$'nin $e, o, s \in \{1, 2\}$ büyüklükleri üzerinden $\sum o^s e^o = 36$'dır ve $8$ demet, $e = 1$ olan terimlerdir.
:::

::: solution exr:shv-lean
`TopCat.Sheaf.eq_of_locally_eq` teoreminin ifadesi tam olarak budur, bu yüzden ispat bir satırdır.

```lean
example {X : TopCat.{0}} (F : TopCat.Sheaf (Type 0) X) {ι : Type} (U : ι → Opens X)
    (s t : F.1.obj (op (iSup U)))
    (h : ∀ i, F.1.map (Opens.leSupr U i).op s = F.1.map (Opens.leSupr U i).op t) :
    s = t :=
  F.eq_of_locally_eq U s t h
```
:::
