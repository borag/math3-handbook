---
title: Basit bağlantılı bölgeler
source: content/N5-complex-analysis/10-riemann-mapping/06-rmt-simply-connected.md
source_hash: "4b600382"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3, basit bağlantılı bir bölgeyi homotopiyle tanımladı: her kapalı eğri bir noktaya büzülebilir (@def:cint-simply-connected). Başka kitaplarda başka koşullar görülür: dolanım sayıları, ilkeller, logaritmalar. Dönüşüm teoremi bir gerektirmeler döngüsünü tamamlar ve bütün bu koşulların denk olduğunu gösterir.

::: theorem thm:rmt-simply-connected (Basit bağlantılı bölgeler) {lean="none: rests on thm:rmt-riemann-mapping"}
$U \subseteq \mathbb{C}$ bölgesi için aşağıdakiler denktir.

1. $U$ basit bağlantılıdır: $U$ içindeki her kapalı eğri, $U$ içinde sıfır-homotopiktir.
2. $U$ içindeki her kapalı parçalı pürüzsüz $\gamma$ eğrisi ve her $b \notin U$ için $n(\gamma, b) = 0$ olur.
3. $U$ üzerindeki her holomorf fonksiyonun $U$ üzerinde bir ilkeli vardır.
4. $U$ üzerindeki sıfırı olmayan her holomorf fonksiyonun holomorf bir logaritması vardır.
5. $U$ üzerindeki sıfırı olmayan her holomorf fonksiyonun holomorf bir karekökü vardır.
6. $U = \mathbb{C}$ olur ya da $U$, $\mathbb{D}$ ile konform denktir.
7. $U$, $\mathbb{D}$ ile homeomorftur.
:::

::: proof
Madde 1'den madde 2 çıkar. $b \notin U$ için $\frac{1}{z - b}$ fonksiyonu $U$ üzerinde holomorftur. Basit bağlantılı bölgeler için Cauchy teoremi (@thm:cint-simply-connected) gereğince bu fonksiyonun $\gamma$ boyunca integrali $0$ olur, dolayısıyla $n(\gamma, b) = 0$ bulunur.

Madde 2'den madde 3 çıkar. $f$, $U$ üzerinde holomorf olsun ve $\gamma$, $U$ içinde kapalı parçalı pürüzsüz bir eğri olsun. Madde 2 gereğince $\gamma$ çevrimi @thm:cif-general-formula içindeki varsayımı sağlar, dolayısıyla $\oint_\gamma f \, dz = 0$ olur. @thm:cint-primitive-exists gereğince $f$'nin bir ilkeli vardır.

Madde 3'ten madde 4 çıkar. $f$'nin sıfırı olmasın. O zaman $f'/f$ holomorftur, dolayısıyla bir $L$ ilkeli vardır. $f e^{-L}$ fonksiyonunun türevi $(f' - f L') e^{-L} = 0$ olur, dolayısıyla $U$ bölgesi üzerinde bir $C \ne 0$ sabitine eşittir. $e^c = C$ olacak şekilde bir $c$ seçin. O zaman $e^{L + c} = f$ olur.

Madde 4'ten madde 5 çıkar. $e^{L} = f$ ise $h = e^{L/2}$ için $h^2 = f$ olur.

Madde 5'ten madde 6 çıkar. $U \ne \mathbb{C}$ olsun. @sec:rmt-proof kısmındaki Riemann dönüşüm teoreminin ispatı, basit bağlantılılığı yalnızca sıfırı olmayan fonksiyonların karekökünü almak için kullandı ve madde 5 bu kökleri sağlar. Dolayısıyla $U$, $\mathbb{D}$ ile konform denktir.

Madde 6'dan madde 7 çıkar. Konform dönüşüm bir homeomorfizmadır ve $z \mapsto \frac{z}{1 + |z|}$, $\mathbb{C}$'yi $\mathbb{D}$ üzerine götüren bir homeomorfizmadır.

Madde 7'den madde 1 çıkar. $\Phi \colon U \to \mathbb{D}$ bir homeomorfizma olsun ve $\gamma$, $U$ içinde kapalı bir eğri olsun. Dışbükey $\mathbb{D}$ kümesindeki $\Phi \circ \gamma$ eğrisi, $H(s, t) = (1 - t) \, \Phi(\gamma(s))$ ile sıfır-homotopiktir. O zaman $\Phi^{-1} \circ H$, @def:cint-homotopy tanımındaki gibi, $U$ içinde $\gamma$'dan $\Phi^{-1}(0)$ noktasındaki sabit eğriye bir homotopidir.
:::

Teoremin şaşırtıcı bir yanı vardır: 3, 4 ve 5 numaralı analitik koşullar, 1 ve 7 numaralı topolojik koşulları gerektirir. İspat dönüşüm teoreminden, dolayısıyla Montel teoreminden geçer. Topolojinin içinde kalan ispatlar vardır ama daha uzundur.

2 numaralı koşul pratik bir test verir. Bir bölgenin dışındaki bir noktanın çevresinde dolanan bir kapalı eğri varsa, bölge basit bağlantılı değildir. $\{ 1 < |z| < 2 \}$ dairesel halkası bu testi geçemez: $|z| = 3/2$ çemberi $0$ çevresinde bir kez dolanır. Dolayısıyla halka, diskle konform denk değildir ve 5 numaralı koşula göre $z$ fonksiyonunun halka üzerinde karekökü yoktur.

::: example ex:rmt-complement (Bağlantılı kümelerin tümleyenleri)
$E \subseteq \mathbb{C}$ kapalı, bağlantılı ve sınırsız olsun ve $U = \mathbb{C} \setminus E$ bağlantılı olsun. O zaman $U$ basit bağlantılıdır. Gerçekten, $\gamma$, $U$ içinde kapalı bir eğri olsun ve $b \in E$ olsun. $n(\gamma, \cdot)$ indisi, $\gamma$'nın izinin tümleyeninde bulunan bağlantılı $E$ kümesi üzerinde sabittir (@thm:cint-index-integer). $E$ sınırsız olduğu için bu tümleyenin sınırsız bileşeniyle kesişir ve orada indis $0$'dır. Dolayısıyla $n(\gamma, b) = 0$ olur ve 2 numaralı koşul sağlanır. Bu, $\mathbb{C} \setminus (-\infty, 0]$ yarıklı düzlemini ve düzlemden herhangi bir ışının ya da ilmek içermeyen herhangi bir sınırsız eğrinin çıkarılmasıyla elde edilen kümeleri kapsar.
:::

::: check chk:rmt-simply-connected
Bu bölgelerden hangileri basit bağlantılıdır: (a) $\mathbb{C} \setminus [0, 1]$; (b) $\mathbb{C} \setminus [0, \infty)$; (c) $\mathbb{D} \setminus [0, 1)$; (d) $\mathbb{D} \setminus \{ 0 \}$?
:::
