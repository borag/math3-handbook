---
title: "Sıfırlar ve ikinci Cousin problemi"
source: content/N15-several-complex-variables/06-levi-problem/07-lvpb-cousin-two.md
source_hash: "ce494d8c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi sıfırları önceden belirliyoruz. Tek değişkende katlılıklarıyla birlikte bir nokta listesi yeterlidir. Çok değişkende bir fonksiyonun sıfırları yalıtılmış değildir; bu yüzden her noktanın yakınında, sıfırı olmayan holomorf bir çarpan farkıyla, bir fonksiyon belirleriz.

::: definition def:lvpb-cousin-two (İkinci Cousin problemi) {lean="none: not in Mathlib"}
$(U_i)$, açık $\Omega \subseteq \mathbb{C}^n$ kümesinin bir açık örtüsü olsun. $f_i \in \mathcal{O}(U_i)$'ler, $U_i$'nin hiçbir bileşeni üzerinde özdeş olarak 0 olmayan fonksiyonlar olsun ve şunu sağlasın:
$$ f_i = g_{ij} f_j \quad \text{şu küme üzerinde: } U_i \cap U_j , $$ {#eq:lvpb-two-data}
burada $g_{ij} \in \mathcal{O}(U_i \cap U_j)$'nin sıfırı yoktur. Bu veriler için **ikinci Cousin problemi** (çarpımsal; second Cousin problem), her $U_i$ üzerinde, sıfırı olmayan bir $e_i \in \mathcal{O}(U_i)$ ile $f = f_i e_i$ olan bir $f \in \mathcal{O}(\Omega)$ fonksiyonunu sorar. Şunu sağlayan sürekli $c_i \colon U_i \to \mathbb{C} \setminus \{0\}$ fonksiyonları varsa problem *sürekli fonksiyonlarla çözülebilir*:
$$ c_i = g_{ij} \, c_j \quad \text{şu küme üzerinde: } U_i \cap U_j \text{, bütün şu indisler için: } i, j . $$ {#eq:lvpb-two}
:::

@thm:hsev-identity gereğince $f_j$'nin sıfırları boş olmayan hiçbir açık küme içermez. Demek ki @eq:lvpb-two-data, $g_{ij}$'yi belirler ve $U_i \cap U_j \cap U_k$ üzerinde $g_{ij} \, g_{jk} = g_{ik}$'dir. $f$ bir çözümse $c_i = 1/e_i$ fonksiyonlarının sıfırı yoktur ve bunlar @eq:lvpb-two koşulunu sağlar. Tersine, sıfırı olmayan holomorf $c_i$'ler @eq:lvpb-two koşulunu sağlıyorsa $f_i / c_i$ fonksiyonları kesişimler üzerinde uyuşur ve birlikte bir çözüm oluşturur.

Logaritma, @eq:lvpb-two koşulunu birinci Cousin problemine dönüştürür.

::: lemma lem:lvpb-log (Sürekli logaritmalar) {lean="none: not in Mathlib in this form"}
$X \subseteq \mathbb{R}^N$ dışbükey, ayrıca açık ya da kompakt olsun. $g \colon X \to \mathbb{C} \setminus \{0\}$ sürekli olsun. O zaman $g = e^\beta$ olan sürekli bir $\beta \colon X \to \mathbb{C}$ vardır. Böyle iki fonksiyonun farkı, $2\pi i \mathbb{Z}$'de bir sabittir.
:::

::: proof
Böyle iki fonksiyonun farkı süreklidir ve değerleri $2\pi i \mathbb{Z}$'dedir; $X$ ise bağlantılıdır. Demek ki fark sabittir. Varlık için $0 \in X$ ve $g(0) = e^{\beta_0}$ olsun.

$X$ kompakt olsun. $g$ düzgün sürekli olduğundan ve $\lvert g \rvert$'nin pozitif bir minimumu olduğundan öyle bir $M$ vardır ki $x \in X$ ve $1 \le k \le M$ olan her $q_k(x) = g(\frac kM x) / g(\frac{k-1}M x)$ oranının 1'e uzaklığı 1'den küçüktür. O zaman esas logaritmayla $\beta = \beta_0 + \sum_k \operatorname{Log} q_k$ istenen özelliği taşır. $X$ açıksa 0'ı içeren kompakt dışbükey kümelerin artan bir dizisinin birleşimidir ve bu kümelerin iç noktaları $X$'i örter. Bu kümeler üzerindeki, $\beta(0) = \beta_0$ olan $\beta$ fonksiyonları uyuşur.
:::

::: theorem thm:lvpb-cousin-two (İkinci Cousin problemi) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ sözde dışbükey olsun. $\Omega$ üzerindeki bir ikinci Cousin probleminin ancak ve ancak sürekli fonksiyonlarla çözülebilirse bir çözümü vardır.
:::

::: proof
Bir çözüm, @eq:lvpb-two koşulunu sağlayan holomorf $c_i = 1/e_i$ fonksiyonlarını verir. Karşıtı için $c_i$'ler, @eq:lvpb-two koşulunu sağlayan sürekli fonksiyonlar olsun.

*Küçük yuvarlar.* Her noktanın çevresinde, $U_i$ kümelerinden birinin içinde olan bir yuvar vardır. Açık örtünün yerine $V_k \subseteq U_{i(k)}$ yuvarlarını koyuyoruz. Yuvarlar için bir $f$ çözümü, $U_i$'ler için de bir çözümdür, çünkü $g_{i(k) i}$'nin $U_i \cap V_k$ üzerinde sıfırı yoktur. Demek ki her $U_i$'nin bir yuvar olduğunu varsayabiliriz.

*Logaritmalar.* @lem:lvpb-log gereğince, $\beta_i$, $U_i$ üzerinde sürekli olmak üzere, $c_i = e^{\beta_i}$'dir. $U_i \cap U_j$ üzerinde $e^{\beta_i - \beta_j} = c_i / c_j = g_{ij}$'dir. Her noktanın yakınında $g_{ij}$'nin holomorf bir logaritması vardır ve bunun $\beta_i - \beta_j$'den farkı bir sabittir. Demek ki $\beta_i$ yalnızca sürekli olduğu hâlde $\beta_i - \beta_j$ holomorftur.

*Pürüzsüz fonksiyonlar.* $(\phi_k)$, $\phi_k$'nin desteği $U_k$'nin içinde olan bir pürüzsüz birimin ayrışımı olsun. @eq:lvpb-split içindeki gibi,
$$ b_i = \sum_k \phi_k \, (\beta_i - \beta_k) $$ {#eq:lvpb-two-split}
fonksiyonu $U_i$ üzerinde pürüzsüzdür ve $U_i \cap U_j$ üzerinde $b_i - b_j = \beta_i - \beta_j$'dir.

*Holomorf fonksiyonlar.* $\bar\partial b_i$ formları kesişimler üzerinde uyuşur. Demek ki @thm:dbar-smooth teoreminin 2. maddesi gereğince her $U_i$ üzerinde $\bar\partial u = \bar\partial b_i$ olan bir $u \in C^\infty(\Omega)$ vardır. $a_i = b_i - u$ fonksiyonları holomorftur ve $a_i - a_j = \beta_i - \beta_j$'dir. Demek ki $e^{a_i} = g_{ij} e^{a_j}$'dir ve $f_i e^{-a_i}$ fonksiyonları birlikte bir çözüm oluşturur.
:::

Demek ki sözde dışbükey bir küme üzerindeki tek engel topolojiktir. $\Omega$, $\mathbb{R}^{2n}$'ye homeomorfsa hiçbir engel yoktur: @exr:lvpb-cousin-ball sürekli fonksiyonları bulur. Başka kümeler için bir engel olabilir.

::: example ex:lvpb-oka (Birbirinden ayrılamayan sıfırlar)
$A = \{ z \in \mathbb{C} : \frac34 < \lvert z \rvert < \frac54 \}$ ve $\Omega = A \times A$ olsun. Düzlem kümelerinin çarpımı olarak $\Omega$ bir holomorfluk bölgesidir. $Z = \{ (z, w) \in \Omega : w = z + 1 \}$ olsun.

*İki parça.* $z \in A$ ve $z + 1 \in A$ olan gerçek bir $z$ yoktur: $z > \frac34$ ise $z + 1 > \frac74$ olur, $-\frac54 < z < -\frac34$ ise $\lvert z + 1 \rvert < \frac14$ olur. Demek ki $Z$, $\operatorname{Im} z > 0$ olan $Z_+$ parçası ile $\operatorname{Im} z < 0$ olan $Z_-$ parçasının ayrık birleşimidir ve ikisi de $\Omega$'da kapalıdır. Her parça bağlantılıdır. $\operatorname{Im} z > 0$ için $r = \lvert z \rvert$ ve $s = \lvert z + 1 \rvert$ sayıları, $-1$'den 0'a giden doğru parçası üzerindeki bir üçgenin kenarlarıdır. $z$'yi belirlerler ve bütün $(r, s) \in (\frac34, \frac54)^2$'ler ortaya çıkar. @fig:lvpb-oka iki parçayı gösteriyor.

*Veriler.* $w - z - 1$'in $Z_+$ üzerindeki sıfırlarını istiyoruz, başka hiçbir sıfır istemiyoruz. $U_1 = \Omega \setminus Z_-$ ve $f_1 = w - z - 1$, $U_2 = \Omega \setminus Z_+$ ve $f_2 = 1$ olsun. $U_1 \cap U_2$ üzerinde $w - z - 1$ oranının sıfırı yoktur. Çözüm olmadığını, sürekli fonksiyonlarla bile olmadığını gösterelim.

*Bir dolanım sayısı.* Sürekli $c_1$ ve $c_2$ bulunduğunu varsayalım. $f_i / c_i$ fonksiyonları birlikte sürekli bir $F \colon \Omega \to \mathbb{C}$ oluşturur. Bunun sıfırları yalnızca $Z_+$ üzerindedir ve $q = F/(w - z - 1)$, $U_1$ üzerinde sıfırı olmayan sürekli bir fonksiyona devam eder. $\lvert z \rvert = \lvert w \rvert = 1$ simidi üzerinde $w = z + 1$ denklemi iki noktada sağlanır: üçgenin bütün kenarları 1'dir, dolayısıyla $z = e^{\pm 2\pi i/3}$ ve $w = e^{\pm \pi i/3}$'tür. Üstteki işaretler $Z_+$'daki noktayı verir.

Simit üzerindeki bir $h$ fonksiyonu için $n_h(\theta)$, kapalı $t \mapsto h(e^{i\theta}, e^{it})$, $0 \le t \le 2\pi$, eğrisinin 0 etrafındaki dolanım sayısı olsun. Dikdörtgenler üzerinde @lem:lvpb-log gereğince bu, $h$'nin çember üzerinde sıfırı olmadığı sürece $\theta$'ya sürekli bağlı olan bir tam sayıdır. Demek ki böyle $\theta$'ların aralıkları üzerinde sabittir.

- $h = w - z - 1$ için eğri, merkezi $-1 - e^{i\theta}$ olan bir birim çemberdir. Ancak ve ancak $\lvert 1 + e^{i\theta} \rvert < 1$ ise 0'ın çevresini dolanır. Demek ki $\lvert \theta \rvert < \frac{2\pi}3$ için $n_h = 0$ ve $\frac{2\pi}3 < \theta < \frac{4\pi}3$ için $n_h = 1$'dir.
- $h = q$ ve $\frac{2\pi}3$ yakınındaki $\theta$ için sıfır yoktur, dolayısıyla $n_q$ orada sabittir.
- Bir çarpımın dolanım sayısı toplamdır. Demek ki $\theta$, $\frac{2\pi}3$'ten geçerken $n_F = n_h + n_q$ 1 artar.
- Ama $F$'nin simit üzerinde yalnızca bir sıfırı vardır. Demek ki $n_F$, $\frac{2\pi}3 < \theta < \frac{2\pi}3 + 2\pi$ üzerinde sabittir ve $\frac{2\pi}3$'ün iki tarafında aynı değeri alır.

Bu bir çelişkidir. @fig:lvpb-torus, $h$ için sıçramayı gösteriyor.
:::

::: figure fig:lvpb-oka {fig=n15-lvpb-oka width=0.95 panels=2}
İki dairesel halkanın çarpımında $w = z + 1$ kümesi. Solda: $A$ ile birlikte $z$-düzlemi, boyalı iki parça hâlinde $z + 1 \in A$ olan $z \in A$ noktaları ve $e^{\pm 2\pi i/3}$ noktaları. Sağda: 1 kadar kaydırılmış aynı iki parça, $w$-düzleminde.
:::

::: figure fig:lvpb-torus {fig=n15-lvpb-torus width=0.95 panels=2}
Solda: $z = e^{i\theta}$, $w = e^{it}$ simidi, karşılıklı kenarları birleştirilmiş bir kare olarak. İşaretli iki nokta $w - z - 1$'in sıfırlarıdır ve $n$, düşey çemberler üzerindeki dolanım sayısıdır. Sağda: $\theta = \frac{\pi}2$ ve $\theta = \frac{5\pi}6$ için $w - z - 1$ eğrileri. Yalnızca ikincisi 0'ın çevresini dolanır.
:::

Bu $\Omega$ üzerinde birinci Cousin probleminin bütün veriler için bir çözümü vardır. İkincisinin, örnekteki veriler için hiçbir çözümü yoktur. Bölüm 10'da engel, $H^2(\Omega, \mathbb{Z})$ kohomoloji grubunda bir sınıf olur.

::: check chk:lvpb-cousin-two
1. @thm:lvpb-cousin-two teoreminin ispatında $\bar\partial$'yi $\beta_i$'ye uygulamak neden yeterli değildir?
2. @ex:lvpb-oka içinde $Z_+$ ve $Z_-$ parçalarının ikisini birlikte alın. Şimdi neden çelişki yoktur?
3. $U_1 = \{ (z, w) \in \Omega : \lvert z - \frac32 \rvert < \frac14 \}$ ve $U_2 = \{ (z, w) \in \Omega : z \ne \frac32 \}$ açık örtüsüyle $\Omega = \{ (z, w) : 1 < \lvert z \rvert < 2 \}$ olsun. $f_1 = z - \frac32$ ve $f_2 = 1$ olsun. Bir çözüm verin.
:::
