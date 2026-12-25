---
title: "Saplar ve filizler"
source: content/F6-category-theory/12-sheaves/04-shv-stalks.md
source_hash: "c46c6578"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, bir ön demetin bir noktayı içeren açık kümeler üzerinden filtreli kolimitini alır. Sonuç, yani sap, yalnızca noktanın yakınında olanları görür ve saplar demetlerin izomorfizmalarını saptar.

## Bir noktadaki sap

$x$, $X$'in bir noktası olsun. $x$'i içeren açık kümeler, ters çevrilmiş kapsamalarla bir filtreli kategori oluşturur (@def:lim-filtered). Bunlardan ikisi $U$ ve $V$ ise ikisi de $U \cap V$'yi içerir; iki nesne arasında da en çok bir morfizma vardır.

::: definition def:shv-stalk (Sap ve filiz)
$F$, $X$ üzerinde bir ön demet ve $x \in X$ olsun. $x$'i içeren $U$ açık kümeleri üzerinden alınan $F_x = \operatorname{colim}_{U \ni x} F(U)$ filtreli kolimitine $F$'nin $x$'teki **sap**ı (stalk) denir. Bir $s \in F(U)$ kesitinin $F_x$ içindeki görüntüsüne $s$'nin $x$'teki **filiz**i (germ) denir ve $[s]_x$ ile gösterilir.
:::

::: lean def:shv-stalk
:::

@prop:lim-filtered-set gereğince sap, $x$'i içeren açık kümeler üzerindeki kesitlerin, $x$ yakınında uyuşma farkıyla alınan kümesidir:
$$ [s]_x = [t]_x \iff s|_W = t|_W \text{ koşulunu sağlayan bir açık küme vardır: } W \text{, öyle ki } x \in W \subseteq U \cap V , \qquad s \in F(U), \ t \in F(V) . $$ {#eq:shv-germ}
$F_x$'in her elemanı bir filizdir ve $x \in W \subseteq U$ için $[s|_W]_x = [s]_x$ olur. Bir $\varphi \colon F \to G$ morfizması, $\varphi_x([s]_x) = [\varphi_U(s)]_x$ olan $\varphi_x \colon F_x \to G_x$ fonksiyonunu verir ve bu fonksiyon doğallık gereğince iyi tanımlıdır. Böylece $x$'teki sap bir $\mathsf{PSh}(X) \to \mathsf{Set}$ funktörüdür. Bir değişmeli grup ön demeti için sap bir değişmeli gruptur, çünkü değişmeli grupların filtreli kolimitleri altta yatan kümeler üzerinde hesaplanır.

::: example ex:shv-stalks (Üç tür sap)
1. *Fonksiyon filizleri.* $\mathbb{R}$ üzerindeki $C$ demeti için iki fonksiyonun $0$'daki filizi, $0$'ı içeren bir açık aralıkta uyuştuklarında aynıdır. $[f]_0 \mapsto f(0)$ değeri, iyi tanımlı bir $C_0 \to \mathbb{R}$ fonksiyonudur. @fig:shv-stalk içindeki resmin gösterdiği gibi örtendir ama birebir değildir.
2. *Sabitler.* $P_A$ sabit ön demeti için $x$'i içeren her açık küme boştan farklıdır ve bunlar arasındaki bütün dönüşümler birim fonksiyondur. Bu yüzden her uzay üzerinde, her $x$ için $(P_A)_x = A$'dır.
3. *Sonlu uzaylar.* Sonlu bir uzayda $U_x$ açık kümesi $x$'i içeren her açık kümenin içindedir, bu yüzden indis kategorisinin bir son nesnesidir. Son nesnesi olan bir kategori üzerindeki bir kolimit, oradaki değerdir. Dolayısıyla $F_x = F(U_x)$ ve $[s]_x = s|_{U_x}$ olur. Span uzayı üzerindeki $O$ ön demetinin $a$, $b$ ve $c$'deki saplarının $2$, $2$ ve $5$ elemanı vardır.
:::

::: figure fig:shv-stalk {fig=f6-shv-stalk width=0.95}
Sürekli fonksiyonların $0$'daki filizleri. Solda: $|x|$ ve $h(x) = \max(|x|, 2|x| - 1/2)$ fonksiyonları $(-1/2, 1/2)$ açık aralığında uyuşur. Bu yüzden, aralığın dışında farklı oldukları hâlde, $0$'daki filizleri aynıdır. Sağda: $|x|$ ve $x^2$ fonksiyonlarının ikisi de $0$'da $0$ değerini alır, ama $0 < |x| < 1$ için $|x| > x^2$'dir. Bu yüzden $0$'ı içeren hiçbir açık aralıkta uyuşmazlar ve $0$'daki filizleri farklıdır.
:::

Sonlu bir uzay üzerinde program, sapları ve filizleri üçüncü örneğe göre `Stalk` ve `Germ` fonksiyonlarıyla hesaplar.

::: algorithm alg:shv-stalks (Sonlu bir uzay üzerinde saplar ve filizler)
1. bir $x$ noktası için $U_x$, $x$'i içeren en küçük açık küme olsun
2. $F_x = F(U_x)$ sapını döndürün
3. $x \in U$ olan bir $s \in F(U)$ kesiti için $[s]_x = s|_{U_x}$ filizini döndürün
:::

::: lean alg:shv-stalks
:::

## Kesitleri filizler belirler

Bir demette bir kesiti filizleri belirler. Bir ön demette belirlemek zorunda değildir.

::: proposition prop:shv-germs-equal (Filizler kesitleri belirler)
$F$, $X$ üzerinde bir demet olsun ve her $x \in U$ için $[s]_x = [t]_x$ olan $s, t \in F(U)$ verilsin. O zaman $s = t$ olur.
:::

::: proof
Her $x \in U$ için @eq:shv-germ, $x \in W_x \subseteq U$ ve $s|_{W_x} = t|_{W_x}$ olan bir $W_x$ açık kümesi verir. $W_x$ kümeleri $U$'yu örter, bu yüzden yerellik $s = t$ verir.
:::

::: lean prop:shv-germs-equal
:::

$\{p, q\}$ ayrık uzayı üzerinde, @ex:shv-non-sheaves örneğindeki $F(\{p, q\}) = \{0, 1\}$ olan $F$ ön demetinin sapları birer noktadır. Bu yüzden iki global kesitin filizleri her yerde aynıdır, ama kesitler yine de farklıdır.

::: theorem thm:shv-stalks-iso (Saplar izomorfizmaları saptar)
$\varphi \colon F \to G$, $X$ üzerindeki demetlerin bir morfizması olsun. Bütün $\varphi_U$ fonksiyonları, ancak ve ancak bütün $\varphi_x$ fonksiyonları birebir ise birebirdir. $\varphi$ morfizması, ancak ve ancak her $\varphi_x$ birebir örten ise bir izomorfizmadır.
:::

::: proof
Her $\varphi_U$ birebir olsun. $\varphi_x([s]_x) = \varphi_x([t]_x)$ ise $x$'i içeren bir $W$ açık kümesi için $\varphi_W(s|_W) = \varphi_W(t|_W)$ olur, dolayısıyla $s|_W = t|_W$ ve $[s]_x = [t]_x$ olur. Tersine, her $\varphi_x$ birebir olsun ve $\varphi_U(s) = \varphi_U(t)$ olsun. O zaman $\varphi_x([s]_x) = \varphi_x([t]_x)$ olur, bu yüzden her $x \in U$ için $[s]_x = [t]_x$'tir ve @prop:shv-germs-equal gereğince $s = t$ olur.

Sap bir funktör olduğundan bir izomorfizma saplar üzerinde birebir örten fonksiyonlar verir. Tersine, her $\varphi_x$ birebir örten olsun. O zaman her $\varphi_U$ birebirdir ve örten olduğunu göstereceğiz. $t \in G(U)$ olsun. Her $x \in U$ için, $x$ yakınındaki bir $s$ kesitiyle $[t]_x = \varphi_x([s]_x)$ olur. @eq:shv-germ gereğince $x$'i içeren bir $W_x$ açık kümesi ve $\varphi_{W_x}(s^x) = t|_{W_x}$ olan bir $s^x \in F(W_x)$ vardır. $W_x \cap W_y$ üzerinde $s^x$ ve $s^y$'nin ikisi de $t$'nin kısıtlamasına gider, bu yüzden birebirlik gereğince orada uyuşurlar. $F$'de yapıştırma, $s|_{W_x} = s^x$ olan bir $s \in F(U)$ verir. O zaman $\varphi_U(s)$ ile $t$ her $W_x$ üzerinde uyuşur, dolayısıyla $G$'deki yerellik gereğince eşittir. Ters fonksiyonlar, @thm:fnt-componentwise-iso gereğince bir doğal dönüşüm oluşturur.
:::

::: lean thm:shv-stalks-iso
:::

::: example ex:shv-stalks-iso (Morfizmaları saplar üzerinde test etmek)
1. $\mathbb{R}$ üzerinde türevlenebilir fonksiyonların sürekli fonksiyonlara $D \to C$ içermesi saplar üzerinde birebirdir ve her $D(U) \to C(U)$ birebirdir. $0$'daki sap üzerinde örten değildir, çünkü $|x|$'in filizi hiçbir türevlenebilir fonksiyon içermez.
2. Span uzayı üzerinde, değeri $\{0, 1\}$ olan $P$ sabit ön demetinden, @prop:shv-finite önermesinin verdiği, her $x$ için $Q(U_x) = \{0, 1\}$ olan $Q$ demetine bir morfizma vardır. Bu morfizma her $U_x$ üzerinde birim fonksiyondur, bu yüzden saplar üzerinde birebir örtendir. Yine de $P(\{a, b\})$'nin $2$, $Q(\{a, b\})$'nin $4$ elemanı vardır; yani teorem $P$'nin bir demet olmasını gerektirir.
3. Yukarıdaki $\{p, q\}$ üzerindeki $F$ ön demeti için, $F$'den her açık küme üzerinde bir nokta olan demete giden morfizma saplar üzerinde birebir örtendir, ama global kesitler üzerinde değildir.
:::

Demetlerin saplar üzerinde örten olan bir morfizması kesitler üzerinde örten olmak zorunda değildir. @prop:shv-exponential standart örneği verir: karmaşık fonksiyonların üsteli.

::: check chk:shv-stalks
1. $\mathbb{R}$ üzerindeki sınırlı sürekli fonksiyonların $B$ ön demetinin $0$'daki sapı, $C$'nin sapıyla karşılaştırıldığında nedir?
2. Sierpiński uzayı üzerinde bir $F$ demetinin $0$'daki ve $1$'deki sapları nedir?
3. $0$ ve $x \mapsto \max(0, x)$ fonksiyonlarının $0$'daki filizi aynı mıdır? $-1$'deki filizi?
:::
