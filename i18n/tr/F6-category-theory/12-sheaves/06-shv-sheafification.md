---
title: "Demetleştirme"
source: content/F6-category-theory/12-sheaves/06-shv-sheafification.md
source_hash: "8ba4b316"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım her ön demeti, étalé uzayının sürekli kesitleriyle, mümkün olan en iyi biçimde bir demete dönüştürür. Sonucu sonlu uzaylar üzerinde hesaplar, gökdelen demetlerini verir ve değişmeli grup demetlerinin bir Abel kategorisi oluşturduğunu gösterir.

## Bir ön demetin demeti

::: definition def:shv-sheafification (Demetleştirme)
$F$, $X$ üzerinde bir ön demet olsun. $F^{\#}$ bir demet ve $\eta \colon F \to F^{\#}$ bir morfizma olsun; bir $G$ demetine giden her $\varphi \colon F \to G$ morfizması, tek bir $\psi \colon F^{\#} \to G$ morfizması için $\psi \circ \eta$ biçiminde olsun. O zaman $\eta$ ile birlikte $F^{\#}$ demetine $F$'nin bir **demetleştirme**si (sheafification) denir.
:::

::: lean def:shv-sheafification
:::

$F$'nin iki demetleştirmesi, her evrensel özellikte olduğu gibi, $\eta$'ya uyan tek bir izomorfizmayla izomorftur. Étalé uzayı bir demetleştirme verir.

::: theorem thm:shv-sheafification (Demetleştirme)
$F$, $X$ üzerinde bir ön demet, $F^{\#}(U)$, $\pi \colon \operatorname{Et}(F) \to X$ dönüşümünün $U$ üzerindeki sürekli kesitlerinin kümesi ve $\eta_U(s) = \hat{s}$ olsun. O zaman $(F^{\#}, \eta)$, $F$'nin bir demetleştirmesidir ve her $x \in X$ için $\eta_x \colon F_x \to F^{\#}_x$ birebir örtendir. Bu yüzden $\mathsf{Sh}(X)$, $\mathsf{PSh}(X)$'in yansıtıcı bir alt kategorisidir (@def:adj-reflective).
:::

::: proof
$F^{\#}$, @prop:shv-continuous gereğince bir demettir. Sürekli bir $\sigma$ kesiti, @thm:shv-etale-equivalence ispatı gereğince her $x$ noktasının yakınında bir $\hat{s}$ ile uyuşur, bu yüzden $\eta_x$ örtendir. $\hat{s}$ ile $\hat{t}$'nin $x$'teki filizleri aynı ise $[s]_x = \hat{s}(x) = \hat{t}(x) = [t]_x$ olur, bu yüzden $\eta_x$ birebirdir.

$G$ bir demet olmak üzere $\varphi \colon F \to G$ verilsin. $\varphi_x$ fonksiyonları $X$ üzerinde bir $\operatorname{Et}(F) \to \operatorname{Et}(G)$ dönüşümü oluşturur. Bu dönüşüm süreklidir, çünkü $s$'nin temel kümesini $\varphi_U(s)$'nin temel kümesine götürür. Kesitlerin bu dönüşümle bileşkesini almak $F^{\#} \to G^{\#}$ morfizmasını verir ve @thm:shv-etale-equivalence gereğince $G^{\#} \cong G$ olur. Bu, $\psi \circ \eta = \varphi$ olan bir $\psi$ morfizmasıdır. $\psi'$ böyle bir başka morfizma ise $\psi_x \circ \eta_x = \psi'_x \circ \eta_x$ olur, bu yüzden her $x$ için $\psi_x = \psi'_x$'tir. Dolayısıyla $\psi_U(\sigma)$ ile $\psi'_U(\sigma)$'nın filizleri aynıdır ve @prop:shv-germs-equal gereğince eşittirler. @thm:adj-universal-arrows gereğince $F \mapsto F^{\#}$, içermenin bir sol eşleniğidir.
:::

::: lean thm:shv-sheafification
:::

Özel olarak $\eta$, ancak ve ancak $F$ bir demet ise bir izomorfizmadır ve bir ön demet ile demetleştirmesinin sapları aynıdır.

## Sonlu uzaylar üzerinde demetleştirme

Sonlu bir uzayda $F_x = F(U_x)$'tir. $U$ üzerindeki sürekli bir $\sigma$ kesiti, $x$'i içeren ve dolayısıyla $U_x$'i kapsayan bir açık küme üzerinde bir $\hat{s}$'ye eşittir. Bu yüzden $y \in U_x$ için $\sigma(y) = s|_{U_y}$ olur ve $g_x = \sigma(x)$ değerleri $g_x|_{U_y} = g_y$ eşitliğini sağlar. Tersine, bu özelliği olan bir aile her $U_x$ üzerinde $\hat{g}_x$'tir, bu yüzden süreklidir. Demek ki
$$ F^{\#}(U) = \{ (g_x)_{x \in U} : g_x \in F(U_x), \ g_x|_{U_y} = g_y \text{ şu değerlerin her biri için: } x \in U, \ y \in U_x \} , \qquad \eta_U(s) = (s|_{U_x})_{x \in U} . $$ {#eq:shv-finite-sheafify}
Bu, @prop:shv-finite içindeki, değerleri $F(U_x)$ olan demettir. `Sheafify` fonksiyonu bu aileleri her seferinde bir nokta alarak listeler ve $\eta$ morfizmasını da döndürür.

::: algorithm alg:shv-sheafify (Sonlu bir uzay üzerinde demetleştirme) {lean="none: its spec is the description of sheaves on a finite space by families on the least open sets, which has no Lean form yet"}
1. her $U$ açık kümesi için
2. | $X$'in $x$ noktaları için sırayla, $U$ dışında $g_x = -1$ alın ve $U$ içinde her $g_x \in F(U_x)$ değerini deneyin
3. | uygulanabildiği her önceki $y \in U$ noktası için $g_x|_{U_y} = g_y$ ya da $g_y|_{U_x} = g_x$ sağlanıyorsa $g_x$'i tutun
4. | tamamlanan aileler $F^{\#}(U)$ kesitleridir ve $V$'ye kısıtlama, $V$ dışındaki bileşenleri $-1$ yapar
5. $\eta_U$, $s \in F(U)$ kesitini $(s|_{U_x})_{x \in U}$ ailesine göndersin
:::

```go file=examples/F6/sheaf/sheaf.go region=sheafify
g := make([]int, s.N)
var walk func(x int)
walk = func(x int) {
    if x == s.N {
        where[i][key(g)] = len(sections[i])
        sections[i] = append(sections[i], append([]int(nil), g...))
        return
    }
    if u>>x&1 == 0 {
        g[x] = -1
        walk(x + 1)
        return
    }
    for t := 0; t < p.Stalk(x); t++ {
        g[x] = t
        if p.compatible(g, u, x) {
            walk(x + 1)
        }
    }
}
walk(0)
```

Testler fonksiyonu, $3$ nokta üzerindeki $29$ topolojinin her biri için üç ön demet üzerinde çalıştırır. Her durumda sonuç @alg:shv-check testini geçer, saplar değişmez ve ön demet bir demet olduğunda $\eta$ her açık küme üzerinde birebir örtendir.

::: example ex:shv-sheafify (Üç demetleştirme)
1. *Span uzayı.* Değeri $\{0, 1\}$ olan $P$ sabit ön demeti için @eq:shv-finite-sheafify, @fig:shv-sheafification içindeki kümeleri verir. Tek değişiklik $\{a, b\}$ üzerindedir; orada $2$ sabit, $4$ çiftin hepsine dönüşür.
2. *Ayrık bir uzay.* $\{p, q\}$ ayrık uzayı üzerinde, değeri $\{0, 1\}$ olan $P$ sabit ön demeti için, @prop:shv-discrete önermesinin gerektirdiği gibi, $4$ elemanlı $P^{\#}(\{p, q\}) = \{0, 1\}^2$ kümesi elde edilir.
3. *Fazla kesit.* @ex:shv-non-sheaves örneğindeki, $F(\{p, q\}) = \{0, 1\}$ olan $F$ ön demetinin bütün sapları birer noktadır. Bu yüzden $F^{\#}$ her açık küme üzerinde bir noktadır ve $\eta$ global kesitler üzerinde birebir değildir.
:::

::: figure fig:shv-sheafification {fig=f6-shv-sheafification width=0.95}
Span uzayı üzerindeki sabit ön demet ve demetleştirmesi. Solda: $U \ne \varnothing$ için $P(U) = \{0, 1\}$ ve $P(\varnothing)$ bir nokta olan, boş olmayan açık kümeler arasındaki kısıtlamaları birim fonksiyonlar olan $P$ sabit ön demeti. Kümelerin $1$, $2$, $2$, $2$ ve $2$ elemanı vardır ve $\{a, b\}$'nin $\{a\}$ ve $\{b\}$ ile örtüsü için yapıştırma bozulur. Sağda: $P^{\#}$ demetleştirmesinin $1$, $2$, $2$, $4$ ve $2$ elemanı vardır. Burada $P^{\#}(\{a, b\})$, $4$ çiftin hepsinin kümesidir; buna karşılık $P^{\#}(X) = \{0, 1\}$'dir, çünkü $X$, $c$'yi içeren en küçük açık kümedir. $P \to P^{\#}$ birimi, $\{a, b\}$ dışında her açık küme üzerinde birebir örtendir.
:::

İlk iki örnek, her uzayda geçerli olan bir olgunun özel durumlarıdır.

::: proposition prop:shv-constant (Sabit ön demetin demeti) {lean="none: identifying the sheafification of the constant presheaf with the sheaf of locally constant maps needs the universal property of sheafification for this pair, which is long"}
Her $A$ kümesi için $P_A$ sabit ön demetinin demetleştirmesi $\underline{A}$ sabit demetidir. $U$'nun $n$ bileşeni varsa ve her biri açıksa $\underline{A}(U) \cong A^n$ olur.
:::

::: proof
@sec:shv-etale gereğince, $A$ ayrık olmak üzere $\operatorname{Et}(P_A) = X \times A$'dır. $U$ üzerindeki sürekli kesitleri sürekli $U \to A$ dönüşümleri, yani yerel sabit fonksiyonlardır. Böyle bir fonksiyon her bağlantılı küme üzerinde sabittir ve bileşenler açıktır, bu yüzden bu fonksiyon her bileşen üzerinde bir değer seçmektir.
:::

$3$ nokta üzerindeki $29$ topolojinin hepsinde program, $k$ bileşeni olan bir $U$ açık kümesi için $|\underline{\{0, 1\}}(U)| = 2^k$ bulur.

## Gökdelen demetleri

::: definition def:shv-skyscraper (Gökdelen demeti)
$x \in X$ ve $A$ bir küme olsun. $x \in U$ olduğunda $x_\ast A(U) = A$, $x \notin U$ olduğunda ise tek noktalı bir küme olan $x_\ast A$ demetine **gökdelen demeti** (skyscraper sheaf) denir. Kısıtlama dönüşümleri $A$'nın birim fonksiyonu ve bir noktaya giden fonksiyonlardır.
:::

::: lean def:shv-skyscraper
:::

Bu bir demettir: $x \in U$ olan bir $U$ açık kümesinin bir örtüsünün, $x$'i içeren bir $U_i$ elemanı vardır. $U_i$'ye kısıtlama $A$'nın birim fonksiyonudur, bu yüzden yerellik sağlanır ve uyumlu bir aile oradaki bileşenine yapışır. $y$'yi içeren her açık küme $x$'i de içerdiğinde, yani $y$, $\{x\}$'in kapanışında olduğunda $y$'deki sapı $A$'dır, öbür durumlarda bir noktadır. @fig:shv-skyscraper içindeki resim iki örnek gösterir. $\{1\}$'in açık olduğu Sierpiński uzayı üzerinde ise $1_\ast A$'nın iki noktadaki sapı da $A$'dır.

::: figure fig:shv-skyscraper {fig=f6-shv-skyscraper width=0.95}
Gökdelen demetleri. Solda: $\mathbb{R}$ üzerinde, $0$'da, değeri $A$ olan gökdelen demeti: $0 \in U$ olduğunda $F(U) = A$'dır, $0 \notin U$ olduğunda $F(U)$ bir noktadır. Sapı $0$'da $A$, her $x \ne 0$'da ise bir noktadır. Sağda: span uzayı üzerinde, $a$'da, $|A| = 3$ olan gökdelen demeti. $F(\varnothing)$, $F(\{a\})$, $F(\{b\})$, $F(\{a, b\})$, $F(X)$ kümelerinin $1$, $3$, $1$, $3$ ve $3$ elemanı vardır. Saplar $a$'da ve $c$'de $A$, $b$'de bir noktadır, çünkü $\{a\}$'nın kapanışı $\{a, c\}$'dir.
:::

## Değişmeli grup demetleri

Değişmeli grup demetleri, grup ön demetlerinin morfizmalarıyla bir $\mathsf{Sh}(X, \mathsf{Ab})$ kategorisi oluşturur. $F^{\#}$'nin inşası grup yapısını korur, çünkü saplar değişmeli gruplardır ve filizler noktasal olarak toplanır.

::: theorem thm:shv-abelian (Değişmeli grup demetleri bir Abel kategorisi oluşturur)
$\mathsf{Sh}(X, \mathsf{Ab})$ kategorisi bir Abel kategorisidir (@def:abc-abelian). $\varphi \colon F \to G$ morfizmasının çekirdeği $U \mapsto \ker \varphi_U$, koçekirdeği ise $U \mapsto G(U) / \varphi_U(F(U))$ ön demetinin demetleştirmesidir. Çekirdekler, koçekirdekler ve görüntüler sap almakla yer değiştirir ve bir dizi, ancak ve ancak her sap üzerinde tam ise tamdır.
:::

::: proof
Morfizmaların toplamları kesit kesit alınır ve $U \mapsto F(U) \times G(U)$ bir demettir, yani direkt toplamdır. $\varphi(s)$ bir örtünün her kümesi üzerinde $0$ ise yerellik gereğince $0$'dır. Bu yüzden $\ker \varphi_U$ çekirdekleri bir demet oluşturur ve bu demet $\mathsf{Sh}(X, \mathsf{Ab})$ içindeki çekirdektir. $Q$ bölüm ön demeti, ön demetler arasında bir koçekirdektir. Demetleştirme bir sol eşleniktir, bu yüzden kolimitleri korur (@thm:adj-preserves-limits) ve $Q^{\#}$ demetler arasındaki koçekirdektir. Bir sap bir filtreli kolimittir. Değişmeli grupların filtreli kolimitleri ve sonlu limitleri altta yatan kümeler üzerinde hesaplanır, bu yüzden @thm:lim-filtered-commute gereğince yer değiştirirler; kolimitler de kolimitlerle yer değiştirir. $Q_x \cong Q^{\#}_x$ ile birlikte, $\varphi$'nin çekirdeğinin ve koçekirdeğinin sapları $\ker \varphi_x$ ve $G_x / \varphi_x(F_x)$'tir.

$\varphi$ bir monomorfizma olsun; o zaman çekirdeği $0$'dır. $F$'den $G \to \operatorname{coker} \varphi$'nin çekirdeğine giden kanonik morfizma her sap üzerinde birebir örtendir, çünkü bu, değişmeli gruplar için doğrudur. Bu yüzden @thm:shv-stalks-iso gereğince bir izomorfizmadır. Dual olarak bir epimorfizma, çekirdeğinin koçekirdeğidir. Tamlık bir görüntüyü bir çekirdekle karşılaştırır ve ikisi de sap almakla yer değiştirir, bu yüzden @thm:shv-stalks-iso ona saplar üzerinde karar verir.
:::

::: lean thm:shv-abelian
:::

::: example ex:shv-abelian (Demetlerin çekirdekleri ve koçekirdekleri)
1. *Bir çekirdek.* $S$, $\mathbb{R}$'nin açık kümeleri üzerindeki pürüzsüz fonksiyonların demeti, $\partial \colon S \to S$ ise türev, yani değişmeli grup demetlerinin bir morfizması olsun. Türevi $0$ olan pürüzsüz bir fonksiyon her bileşen üzerinde sabittir, bu yüzden $\ker \partial = \underline{\mathbb{R}}$'dir.
2. *Demetleştirme gerektirmeyen bir koçekirdek.* $\mathbb{R}$'nin bir açık kümesi açık aralıkların ayrık birleşimidir ve her aralık üzerinde pürüzsüz bir fonksiyonun pürüzsüz bir ilkeli vardır. Bu yüzden her $\partial_U$ örtendir, ön demet koçekirdeği $0$'dır ve $0 \to \underline{\mathbb{R}} \to S \to S \to 0$ her açık küme üzerinde tamdır.
3. *Demetleştirme gerektiren bir koçekirdek.* @prop:shv-exponential önermesinde, $\exp$'nin ön demet koçekirdeği her küçük disk üzerinde $0$'dır, $\mathbb{C} \setminus \{0\}$ üzerinde ise $0$ değildir. $\mathsf{Sh}(X, \mathsf{Ab})$ içindeki koçekirdek onun demetleştirmesidir ve bu $0$'dır.
:::

Koçekirdek demetleştirmeyi gerektirir: saplardaki her fonksiyon örten olsa bile bölüm ön demeti bir demet olmak zorunda değildir.

::: proposition prop:shv-exponential (Üstel dönüşüm yalnızca yerel olarak örtendir) {lean="none: local logarithms give exactness on stalks, but the proof that the identity of the punctured complex plane has no continuous logarithm needs a winding argument, which is long"}
$X = \mathbb{C} \setminus \{0\}$ üzerinde, içerme ve $f \mapsto \exp \circ f$ ile değişmeli grup demetlerinin $0 \to \underline{2 \pi i \mathbb{Z}} \to C(-, \mathbb{C}) \to C(-, \mathbb{C}^\times) \to 0$ dizisi tamdır. $C(X, \mathbb{C}) \to C(X, \mathbb{C}^\times)$ fonksiyonu örten değildir.
:::

::: proof
Bu fonksiyon toplamadan çarpmaya bir homomorfizmadır. Çekirdeği, değerleri $2 \pi i \mathbb{Z}$ içinde olan sürekli fonksiyonlardan, yani yerel sabit olanlardan oluşur. Saplar üzerinde örtendir: $g \in C(U, \mathbb{C}^\times)$ ve $x \in U$ için $g$, $x$ çevresindeki küçük bir diski $g(x)$ çevresindeki, yarıçapı $|g(x)|$ olan diskin içine götürür. $e^c = g(x)$ olan bir $c \in \mathbb{C}$ seçin. O disk üzerinde $\ell(w) = c + \operatorname{Log}(w / g(x))$ süreklidir; burada $\operatorname{Log}$, sağ yarı düzlemdeki esas logaritmadır. Ayrıca $\exp \circ \ell$ özdeşliktir. Demek ki $\ell \circ g$, $x$'in yakınında $g$'nin sürekli bir logaritmasıdır. $X$ üzerinde $\exp \circ f = z$ olduğunu varsayalım. O zaman $f(e^{it}) - it \in 2 \pi i \mathbb{Z}$, $t \in [0, 2 \pi]$ için süreklidir, dolayısıyla sabittir. $t = 0$ ve $t = 2 \pi$'de bu $f(1) = f(1) - 2 \pi i$ verir ve bu bir çelişkidir.
:::

Demek ki ön demet koçekirdeği her küçük disk üzerinde $0$'dır ve $X$ üzerinde $0$ değildir. Demetleştirmesi $0$'dır, çünkü sapları $0$'dır; $\exp$ global kesitler üzerinde örten olmadığı hâlde dizi tamdır.

::: check chk:shv-sheafification
1. $\mathbb{R}$ üzerindeki sınırlı sürekli fonksiyonların ön demetinin demetleştirmesi nedir?
2. Span uzayı üzerinde $(a_\ast A)(\{b\})$ nedir ve $a_\ast A$'nın $c$'deki sapı nedir?
3. Değişmeli grup demetlerinin her sap üzerinde örten olan bir morfizması $\mathsf{Sh}(X, \mathsf{Ab})$ içinde bir epimorfizma mıdır?
:::
