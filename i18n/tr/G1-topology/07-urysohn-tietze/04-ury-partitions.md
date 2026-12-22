---
title: Birimin ayrışımları
source: content/G1-topology/07-urysohn-tietze/04-ury-partitions.md
source_hash: "52da4f96"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok kurulum küçük bir açık kümede kolaydır, bütün uzayda ise zordur. Birimin ayrışımı yerel parçaları birbirine yapıştırır: sabit $1$ fonksiyonunu, her biri verilen bir örtünün bir kümesinin dışında sıfır olan fonksiyonların toplamı olarak yazar.

::: definition def:ury-support (Destek)
Bir $f \colon X \to \mathbb{R}$ fonksiyonunun **destek** (support) kümesi şu kapalı kümedir:
$$ \operatorname{supp} f = \overline{\{ x \in X : f(x) \ne 0 \}} . $$
:::

::: lean def:ury-support
:::

Destek bir kapanış olduğu için $f \ne 0$ olan kümeden büyük olabilir. $\mathbb{R}$ üzerinde $f(x) = x$ için $f(0) = 0$ olsa da destek $\mathbb{R}$'dir. Fonksiyon, $X \setminus \operatorname{supp} f$ açık kümesinde sıfırdır.

::: definition def:ury-partition-of-unity (Birimin ayrışımı)
$X$ uzayında **birimin ayrışımı** (partition of unity), şu koşulu sağlayan sonlu bir $\varphi_1, \dots, \varphi_n \colon X \to [0, 1]$ sürekli fonksiyonlar ailesidir:
$$ \varphi_1(x) + \dots + \varphi_n(x) = 1 \qquad \text{şu noktaların her biri için: } x \in X . $$
Her $i$ için $\operatorname{supp} \varphi_i \subseteq U_i$ ise bu ayrışıma $X$'in $U_1, \dots, U_n$ açık örtüsüne bağlı denir.
:::

::: lean def:ury-partition-of-unity
:::

Sonsuz aileler de kullanılır. Bunlar yerel sonluluk koşulunu ister ve Bölüm 10'da karşımıza çıkar. Burada sonlu örtülerle kalıyoruz. İlk adım bir örtüyü daraltır.

::: lemma lem:ury-shrinking (Daraltma lemması)
$U_1, \dots, U_n$, normal bir $X$ uzayının bir açık örtüsü olsun. O zaman her $i$ için $\overline{V_i} \subseteq U_i$ olacak şekilde $X$'in bir $V_1, \dots, V_n$ açık örtüsü vardır.
:::

::: proof
Kümeleri tek tek değiştiririz. Her $i$ için $\overline{V_i} \subseteq U_i$ olacak şekilde $V_1, \dots, V_{k-1}$ seçilmiş olsun ve $V_1, \dots, V_{k-1}, U_k, \dots, U_n$ kümeleri $X$'i örtsün. Şu küme
$$ C = X \setminus (V_1 \cup \dots \cup V_{k-1} \cup U_{k+1} \cup \dots \cup U_n) $$
kapalıdır ve kümeler $X$'i örttüğü için $C \subseteq U_k$ olur. @prop:sax-regular-nbhd önermesinin 2. maddesi gereğince $C \subseteq V_k \subseteq \overline{V_k} \subseteq U_k$ olacak şekilde bir açık $V_k$ vardır. O zaman $V_1, \dots, V_k, U_{k+1}, \dots, U_n$ kümeleri $X$'i örter: diğer kümelerin dışında kalan bir nokta $C$ içindedir, dolayısıyla $V_k$ içindedir. $n$ adımdan sonra $V_1, \dots, V_n$ örtüsünü elde ederiz.
:::

::: lean lem:ury-shrinking
:::

::: theorem thm:ury-partition (Birimin ayrışımları vardır)
$U_1, \dots, U_n$, normal bir $X$ uzayının bir açık örtüsü olsun. O zaman $X$ üzerinde bu örtüye bağlı bir birimin ayrışımı vardır.
:::

::: proof
@lem:ury-shrinking lemmasını iki kez uygulayın: $\overline{W_i} \subseteq V_i$ ve $\overline{V_i} \subseteq U_i$ olacak şekilde $(V_i)$ ve $(W_i)$ açık örtülerini elde ederiz. $\overline{W_i}$ ve $X \setminus V_i$ kapalı kümeleri ayrıktır, bu yüzden @thm:ury-urysohn teoremi, $\overline{W_i}$ üzerinde $\psi_i = 1$ ve $X \setminus V_i$ üzerinde $\psi_i = 0$ olan sürekli bir $\psi_i \colon X \to [0, 1]$ verir. O zaman $\{ \psi_i \ne 0 \} \subseteq V_i$ olur, dolayısıyla $\operatorname{supp} \psi_i \subseteq \overline{V_i} \subseteq U_i$ olur. Her nokta bir $W_i$ içindedir, bu yüzden $X$ üzerinde $\psi = \psi_1 + \dots + \psi_n \ge 1$ olur. $\varphi_i = \psi_i / \psi$ fonksiyonları süreklidir, değerlerini $[0, 1]$ içinde alır, toplamları $1$ eder ve $\varphi_i$'nin desteği $\psi_i$'nin desteğiyle aynıdır.
:::

::: lean thm:ury-partition
:::

İspat iç içe üç örtü kullanır: $\psi_i$ fonksiyonları $\overline{W_i}$ üzerinde $1$'dir, $V_i$'nin dışında sıfırdır ve destekleri $U_i$'nin içinde kalır. @fig:ury-partition, bir aralığın örtüsü için bu fonksiyonları gösterir.

::: figure fig:ury-partition {fig=g1-ury-partition width=0.95}
Dört açık $U_i$ aralığından oluşan ve eksenin altında gösterilen örtü için $[0, 4]$ üzerinde bir birimin ayrışımı. (a) Destekleri $U_i$ içinde kalan $\psi_i$ fonksiyonları. (b) Her noktada toplamı $1$ eden $\varphi_i = \psi_i / (\psi_1 + \dots + \psi_4)$ oranları.
:::

## Manifoldlar

Birimin ayrışımlarının başlıca kullanımı, her noktanın yakınında $\mathbb{R}^n$'ye benzeyen uzaylar olan manifoldlardadır.

::: definition def:ury-manifold (Topolojik manifold)
$n$ boyutlu bir **topolojik manifold** (topological manifold), her noktasının, $\mathbb{R}^n$'nin bir açık kümesi üzerine bir $h \colon U \to h(U)$ homeomorfizması olan açık bir $U$ komşuluğuna sahip olduğu, Hausdorff ve ikinci sayılabilir bir $X$ uzayıdır. $(U, h)$ ikilisi bir haritadır.
:::

::: lean def:ury-manifold
:::

$\mathbb{R}^n$'nin bir açık kümesi, tek haritalı bir manifolddur. $S^n$ küresi $n$ boyutlu bir manifolddur: kuzey ve güney kutuplarından yapılan iki stereografik izdüşüm onu örten haritalardır. Simit $2$ boyutlu bir manifolddur. İki koşul kendiliğinden gelmez. İki orijinli doğru, yani $\mathbb{R}$'nin iki kopyasının $x \ne 0$ noktalarında yapıştırılmasıyla elde edilen bölüm uzayı, her noktanın yakınında haritalara sahiptir ama Hausdorff değildir. Ayrık topolojili sayılamaz bir küme $0$ boyutlu haritalara sahiptir ama ikinci sayılabilir değildir.

Bir manifold haritalarla tanımlanır ve herhangi bir $\mathbb{R}^N$ içinde bulunması gerekmez. Kompakt bir manifold için birimin ayrışımı, bir $\mathbb{R}^N$ içinde bir yer verir.

::: theorem thm:ury-manifold-embedding (Öklid uzayında kompakt manifoldlar)
$X$, $n$ boyutlu kompakt bir manifold olsun. O zaman bir $N$ için $X$'in $\mathbb{R}^N$ içine bir gömmesi vardır.
:::

İşte dönüşüm; ayrıntıları @exr:ury-manifold-proof alıştırması istiyor. Sonlu sayıda $(U_1, h_1), \dots, (U_k, h_k)$ haritası $X$'i örter. @thm:sax-compact-normal teoremi gereğince $X$ normaldir, bu yüzden @thm:ury-partition teoremi, $(U_i)$ örtüsüne bağlı bir $(\varphi_i)$ birimin ayrışımı verir. $U_i$'nin dışında $0$ alınan $\varphi_i h_i$ fonksiyonu $X$ üzerinde süreklidir ve
$$ F = (\varphi_1, \dots, \varphi_k, \varphi_1 h_1, \dots, \varphi_k h_k) \colon X \to \mathbb{R}^{k(n+1)} $$
gömmedir. Her noktada bir $\varphi_i$ pozitiftir ve orada $h_i$ haritası $F$'den okunabilir. @fig:ury-circle-chart, iki haritalı çember için dönüşümü gösterir.

::: figure fig:ury-circle-chart {fig=g1-ury-circle-chart width=0.95}
İki haritalı çember. (a) Her biri açık bir aralığa homeomorf olan $U_1$ ve $U_2$ yayları. (b) $t$ açısının fonksiyonları olarak $\varphi_1$, $\varphi_2$ birimin ayrışımı. (c) Çemberin $\mathbb{R}^3$ içinde $(\varphi_1 h_1, \varphi_2 h_2, \varphi_1)$ altındaki görüntüsü. $\varphi_2 = 1 - \varphi_1$ olduğundan burada $F$'nin dört koordinatından üçü yeter. Görüntü, kendisiyle kesişmeyen kapalı bir eğridir.
:::

::: check chk:ury-partitions
1. $[0, \pi]$ üzerinde $\sin x$'e, $\mathbb{R}$'nin geri kalanında $0$'a eşit olan fonksiyonun desteğini verin.
2. @thm:ury-partition ispatında her noktada neden $\psi \ge 1$ olur?
3. İki orijinli doğru neden $\mathbb{R}$'ye yerel olarak homeomorftur?
:::
