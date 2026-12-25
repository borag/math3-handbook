---
title: Genel Δ-sistemi lemması
source: content/F9-forcing/07-chain-conditions/03-pcar-delta-system.md
source_hash: "49091f6e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir antizincirin küçük olduğunu nasıl gösteririz? Bölüm 6'da sonlu koşullardan oluşan sayılamaz bir aile aldık ve tanım kümeleri bir Δ-sistemi oluşturan sayılamaz bir alt aile bulduk (@def:cnch-delta-system): bu tanım kümelerinin herhangi ikisi aynı $R$ kökünde kesişir. O zaman $R$ üzerinde aynı olan iki koşul bağdaşır. Şimdi ise koşulların büyüklüğü, sonsuz bir $\kappa$ kardinali için, $\kappa$'dan küçüktür. Yöntemin yine işe yaraması için bir aile ne kadar büyük olmalıdır?

Aile, küçük kümelerin *küçük* alt kümelerinin sayısına göre büyük olmalıdır. $\lambda \ge 2$ kardinalleri ve sonsuz bir $\kappa$ kardinali için şöyle tanımlayalım:
$$ \lambda^{<\kappa} = \sup \{\lambda^\mu : \mu < \kappa \text{ bir kardinal}\} . $$ {#eq:pcar-weak-power}
Örneğin $\lambda$ sonsuzsa $\lambda^{<\omega} = \lambda$ olur; ayrıca $\lambda^{<\omega_1} = \lambda^{\aleph_0}$ olur. Her $\mu < \kappa$ için $2^\mu > \mu$ olduğundan, her zaman $\lambda^{<\kappa} \ge \kappa$ olur.

::: theorem thm:pcar-delta-system (Δ-sistemi lemması, genel biçim)
$\kappa$ sonsuz bir kardinal olsun ve $\theta > \kappa$, her $\alpha < \theta$ için $|\alpha|^{<\kappa} < \theta$ olacak şekilde düzenli bir kardinal olsun. $(A_i)_{i \in I}$, $|I| = \theta$ ve her $i \in I$ için $|A_i| < \kappa$ olan bir kümeler ailesi olsun. O zaman $|J| = \theta$ olan öyle bir $J \subseteq I$ kümesi vardır ki $(A_i)_{i \in J}$ bir Δ-sistemidir.
:::

$\kappa = \omega$ için koşul $|\alpha|^{<\omega} < \theta$ der ve bu, sayılamaz ve düzenli her $\theta$ için doğrudur. Demek ki @lem:cnch-delta-system, $\kappa = \omega$, $\theta = \omega_1$ durumudur.

İspatın fikri, her şeyi $\theta$ doğrusunun üzerine taşımaktır. O zaman @fig:pcar-delta-system içindeki gibi, her $A_\delta$ kümesinin $\delta$'nın altında kalan bir parçası ve $\delta$'dan başlayan bir parçası olur. Fodor lemması alt parçaları sabit bir $\gamma$ ordinalinin altında tutar. $\gamma$'nın küçük alt kümeleri azdır, bu yüzden birçok alt parça birbirine eşittir. Üst parçaları ise birbiri ardına ayırırız. İlk okumada ispatı atlayıp @cor:pcar-fn ile devam edebilirsiniz.

::: figure fig:pcar-delta-system {fig=f9-pcar-delta-system width=0.95}
$\theta$ doğrusu üzerinde ispat. Her satır, durağan $S$ kümesinin bir $\delta$ noktası için bir $A_\delta$ kümesidir. $A_\delta$'nın $\delta$'nın altında kalan parçası $\gamma$'nın altındadır ve her satırda aynı $R$ kümesidir. Sonraki $\delta'$, $A_\delta$'nın bütün elemanlarının üstünde alınır. Bu yüzden üst parçaların ortak noktası yoktur.
:::

::: proof
$I$ kümesi, $\mu < \kappa$ bir kardinal olmak üzere $I_\mu = \{i \in I : |A_i| = \mu\}$ kümelerinin birleşimidir. Bunlar en çok $\kappa < \theta$ tane kümedir ve $\theta$ düzenlidir. Bu yüzden bir $I_\mu$ kümesinin büyüklüğü $\theta$'dır. Öbür indisleri atarız ve kalanları yeniden adlandırırız: elimizde büyüklükleri aynı $\mu < \kappa$ olan kümelerden oluşan bir $(A_\delta)_{\delta < \theta}$ ailesi vardır. Bütün $A_\delta$ kümelerinin birleşiminin en çok $\theta \cdot \kappa = \theta$ elemanı vardır (@thm:crd-union-bound). Bu yüzden her $\delta$ için $A_\delta \subseteq \theta$ olduğunu da varsayabiliriz.

*Durağan bir küme.* $\mu$ sonsuzsa $\nu = \mu^+$, $\mu$ sonluysa $\nu = \omega$ olsun. O zaman $\nu$, $\mu < \nu \le \kappa < \theta$ olan düzenli bir kardinaldir. Şu kümeyi alalım:
$$ S = \{\delta < \theta : \operatorname{cf} \delta = \nu\} . $$
$S$, $\theta$ içinde durağandır. $C$ bir club olsun ve $c: \theta \to C$ onun artan numaralandırması olsun. O zaman $c(\nu) \in C$, artan $(c(\xi))_{\xi < \nu}$ dizisinin en küçük üst sınırıdır, bu yüzden kofinalitesi $\operatorname{cf} \nu = \nu$ olur.

*Alt parçalar için bir sınır.* $\delta \in S$ olsun. $A_\delta \cap \delta$ kümesinin en çok $\mu < \operatorname{cf} \delta$ elemanı vardır. Bu yüzden bu küme $\delta$ içinde kofinal değildir ve bir $f(\delta) < \delta$ üst sınırı vardır. @thm:club-fodor gereğince, üzerinde $f$'nin sabit bir değer aldığı durağan bir $S' \subseteq S$ kümesi vardır. Demek ki sonsuz bir $\gamma < \theta$ için, bütün $\delta \in S'$ noktalarında $A_\delta \cap \delta \subseteq \gamma$ olur.

*Kök.* $\gamma$'nın en çok $\mu$ elemanlı, boş olmayan bir alt kümesi, $\mu$'den $\gamma$'ya bir fonksiyonun görüntü kümesidir. Bu yüzden $\gamma$'nın bu büyüklükte en çok $|\gamma|^\mu + 1$ alt kümesi vardır. $\theta$ üzerindeki koşul gereğince bu sayı $\theta$'dan küçüktür. Durağan $S'$ kümesinin büyüklüğü $\theta$'dır. $\theta$ düzenli olduğundan, bütün $\delta \in S''$ için $A_\delta \cap \delta = R$ olacak şekilde bir $R \subseteq \gamma$ kümesi ve büyüklüğü $\theta$ olan bir $S'' \subseteq S'$ kümesi vardır.

*Üst parçalar.* Her $A_\delta$ kümesinin $\theta$'dan az elemanı vardır, bu yüzden $\theta$ içinde sınırlıdır. $\delta_\xi \in S''$ noktalarını $\xi < \theta$ üzerinde özyinelemeyle seçeriz: $\delta_\xi$, $S''$ kümesinin, bütün $\eta < \xi$ için, bütün $\delta_\eta$'lardan ve $A_{\delta_\eta}$ kümelerinin bütün elemanlarından büyük olan en küçük elemanı olsun. Böyle bir eleman vardır, çünkü $\theta$'nın $\theta$'dan az sayıda sınırlı alt kümesinin birleşimi sınırlıdır. $J = \{\delta_\xi : \xi < \theta\}$ olsun. $\eta < \xi$ için $A_{\delta_\eta} \subseteq \delta_\xi$ olur. Bu yüzden şu elde edilir:
$$ A_{\delta_\eta} \cap A_{\delta_\xi} = A_{\delta_\eta} \cap (A_{\delta_\xi} \cap \delta_\xi) = A_{\delta_\eta} \cap R = R . $$
Demek ki $(A_\delta)_{\delta \in J}$, kökü $R$ olan bir Δ-sistemidir.
:::

$|\alpha|^{<\kappa} < \theta$ koşulu yalnızca bir yerde, olası köklerin sayımında kullanılır. $\theta$'nın düzenliliği ise her yerde kullanılır. $\kappa$ kardinali tekil olabilir.

::: example ex:pcar-theta (Hangi θ yeterince büyüktür?)
$A_i$ kümeleri sayılabilir olsun, yani $\kappa = \omega_1$ olsun. Lemma, bütün $\alpha < \theta$ için $|\alpha|^{\aleph_0} < \theta$ olmasını gerektirir. $\theta = \omega_2$ için bu, $\aleph_1^{\aleph_0} < \aleph_2$ der ve ancak ve ancak CH doğruysa doğrudur, çünkü $\aleph_1^{\aleph_0} = 2^{\aleph_0}$ olur. CH olmadan $\theta = (2^{\aleph_0})^+$ alınabilir. Genel olarak, $\kappa$ düzenliyse ve $\lambda \ge 2$ ise, sonraki ispatın gösterdiği gibi $\theta = (\lambda^{<\kappa})^+$ iyi bir seçimdir.

GCH, düzenli her $\theta > \kappa$ kardinalini yeterince büyük yapmaz. $\kappa = \omega_1$ ve $\theta = \omega_{\omega + 1}$ olsun. @thm:cof-konig gereğince $\aleph_\omega^{\aleph_0} > \aleph_\omega$ olur. Demek ki $\alpha = \omega_\omega$, koşula bir karşı örnektir.
:::

## Büyüklüğü κ'dan küçük kısmi fonksiyonlar

::: corollary cor:pcar-fn (Fn(I, J, κ) için zincir koşulu)
$\kappa$ sonsuz bir kardinal olsun, $I$ ve $J$ de $|J| \ge 2$ olan kümeler olsun. O zaman $\operatorname{Fn}(I, J, \kappa)$, $(|J|^{<\kappa})^+$-cc özelliğini sağlar.
:::

::: proof
$\lambda = |J|^{<\kappa}$ ve $\theta = \lambda^+$ olsun. O zaman $\theta$ düzenlidir ve $\theta > \lambda \ge \kappa$ olur.

*$\kappa$ düzenli olsun.* Önce $\lambda^{<\kappa} = \lambda$ olduğunu gösterelim. $\kappa$'nın altındaki bir ordinalden $J$'ye giden bütün fonksiyonların $H$ kümesinin büyüklüğü $\kappa \cdot \lambda = \lambda$'dır. $\mu < \kappa$ bir kardinal olsun ve $h: \mu \to H$ olsun. $\kappa$ düzenli olduğundan, $h(\xi)$ fonksiyonlarının uzunluklarının bir $\beta < \kappa$ sınırı vardır. Sabit bir $\beta$ için böyle bir $h$, $\beta$'nın parçalarından $J$'ye giden $\mu$ tane fonksiyonla verilir. Bu yüzden bunlardan en çok $(|J| + 1)^{|\beta| \cdot \mu} \le \lambda$ tane vardır (sonlu $|J|$ için, her sonsuz $\rho$ için $(|J| + 1)^\rho = 2^\rho$ olduğuna dikkat edin). $\beta$ için $\kappa$ tane seçim vardır. Demek ki $\lambda^\mu = |H|^\mu \le \kappa \cdot \lambda = \lambda$ olur.

Her $\alpha < \theta$ için $|\alpha| \le \lambda$, dolayısıyla $|\alpha|^{<\kappa} \le \lambda < \theta$ olur. @thm:pcar-delta-system sonucunu kullanabiliriz. $(p_i)_{i < \theta}$ bir koşullar ailesi olsun. Büyüklüğü $\theta$ olan öyle bir $K \subseteq \theta$ kümesi vardır ki $i \in K$ için $\operatorname{dom}(p_i)$ tanım kümeleri, kökü $R$ olan bir Δ-sistemi oluşturur. Burada $|R| < \kappa$ olur. $R$'den $J$'ye en çok $|J|^{|R|} \le \lambda < \theta$ fonksiyon vardır. Bu yüzden $K$ içinde $p_i \restriction R = p_j \restriction R$ olan $i \ne j$ vardır. O zaman $p_i \cup p_j$, $\kappa$'dan az elemanlı bir fonksiyondur. Bu fonksiyon $p_i$ ile $p_j$'nin ortak bir genişlemesidir. Demek ki hiçbir antizincirin büyüklüğü $\theta$ değildir.

*$\kappa$ tekil olsun.* $(p_i)_{i < \theta}$ bir koşullar ailesi olsun. $\theta > \kappa$ düzenli olduğundan, $\theta$ tane $i$ için $|p_i| \le \mu$ olacak şekilde sonsuz bir $\mu < \kappa$ kardinali vardır. Bu $p_i$'ler $\operatorname{Fn}(I, J, \mu^+)$ kısmi sıralı kümesinin koşullarıdır ve $\mu^+ < \kappa$ düzenlidir. Birinci durum gereğince bu kısmi sıralı küme $(|J|^\mu)^+$-cc özelliğini sağlar ve $(|J|^\mu)^+ \le \theta$ olur. Demek ki $p_i$'lerden ikisi bağdaşır.
:::

Üç durum sürekli kullanılır.

- $2 \le |J| \le \aleph_0$ olmak üzere $\operatorname{Fn}(I, J)$: burada $|J|^{<\omega} = \aleph_0$ olur ve yeniden ccc elde ederiz.
- $\operatorname{Fn}(I, 2, \omega_1)$: burada $2^{<\omega_1} = 2^{\aleph_0}$ olur, bu yüzden kısmi sıralı küme $(2^{\aleph_0})^+$-cc özelliğini sağlar. CH altında bu, $\omega_2$-cc özelliğidir. $I$ kümesinin büyüklüğü herhangi bir kardinal olabilir.
- $|J| = \lambda \ge \kappa$ olmak üzere $\operatorname{Fn}(I, J, \kappa)$: kısmi sıralı küme $(\lambda^{<\kappa})^+$-cc özelliğini sağlar.

Bu, olabilecek en iyi sınıra yakındır. $|I| \ge \kappa$ olsun. Her $\mu < \kappa$ için, tanım kümesi büyüklüğü $\mu$ olan sabit bir küme olan fonksiyonlar, büyüklüğü $|J|^\mu$ olan bir antizincir oluşturur.

::: check chk:pcar-delta-system
1. İkişer ikişer ayrık kümelerden oluşan bir Δ-sisteminin kökü nedir? Bütün $A_\delta$ kümeleri eşitse ispat ne yapar?
2. İspat neden kofinalitesi $\omega$ olan noktaları değil de kofinalitesi $\mu^+$ olan $\delta$ noktalarını kullanır?
3. GCH'yi varsayın. @cor:pcar-fn hangi $\theta$ için $\operatorname{Fn}(\omega_7, 2, \omega_3)$ kısmi sıralı kümesinin $\theta$-cc özelliğini verir?
4. $A_\alpha = \alpha$ olan $(A_\alpha)_{\alpha < \omega_1}$ ailesi sayılabilir kümelerden oluşur. Bu ailenin Δ-sistemi olan sayılamaz bir alt ailesi var mıdır?
:::
