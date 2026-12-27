---
title: Bir zincir koşulunun karesi
source: content/F9-forcing/07-chain-conditions/06-pcar-knaster.md
source_hash: "059c8625"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki kapalı kısmi sıralı kümenin çarpımı kapalıdır. İki ccc kısmi sıralı kümenin çarpımı da ccc midir? $\mathbb{P} \times \mathbb{Q}$ içindeki bir antizincir, herhangi ikisi birinci *ya da* ikinci yerde bağdaşmayan biçimde farklı olan ikililerden oluşan bir kümedir. Bu yüzden ne birinci bileşenler ne de ikinci bileşenler bir antizincir oluşturmak zorundadır. Önce güvenli olan daha güçlü bir özelliğe, sonra da başarısız olan bir çarpıma bakacağız.

::: definition def:pcar-knaster (Knaster özelliği)
Bir $\mathbb{P}$ zorlama kısmi sıralı kümesinin her sayılamaz alt kümesinin, elemanları ikişer ikişer bağdaşan sayılamaz bir alt kümesi varsa, $\mathbb{P}$'nin **Knaster özelliği** (Knaster property) vardır denir.
:::

Bu, ccc'yi verir: sayılamaz bir antizincirin bağdaşan iki elemanı yoktur. Tanım aileler için de işler. $(p_i)_{i \in I}$, $I$'sı sayılamaz olan bir aile olsun. Bir koşul sayılamaz çoklukta $i$ için ortaya çıkıyorsa bu $i$'ler yeterlidir. Çıkmıyorsa $\{p_i : i \in I\}$ kümesi sayılamazdır ve elemanları ikişer ikişer bağdaşan sayılamaz bir alt kümenin her elemanı için bir $i$ seçeriz. Demek ki öyle bir sayılamaz $K \subseteq I$ vardır ki $i, j \in K$ olan herhangi iki $p_i, p_j$ bağdaşır.

::: proposition prop:pcar-knaster (Çarpımlar ve Knaster özelliği)
$\mathbb{P}$ ve $\mathbb{Q}$ zorlama kısmi sıralı kümeleri olsun ve $\mathbb{P}$'nin Knaster özelliği olsun.

1. $\mathbb{Q}$ ccc'yi sağlıyorsa $\mathbb{P} \times \mathbb{Q}$ de ccc'yi sağlar.
2. $\mathbb{Q}$'nun Knaster özelliği varsa $\mathbb{P} \times \mathbb{Q}$ çarpımının da vardır. Bu yüzden Knaster özelliği olan kısmi sıralı kümelerin sonlu çarpımlarının da bu özelliği vardır.
3. Bütün $I$ kümeleri ve bütün sayılabilir $J \ne \emptyset$ kümeleri için $\operatorname{Fn}(I, J)$ kısmi sıralı kümesinin Knaster özelliği vardır.
:::

::: proof
$((p_i, q_i))_{i < \omega_1}$, çarpımın koşullarından oluşan bir aile olsun. Öyle bir sayılamaz $K \subseteq \omega_1$ alın ki $i \in K$ olan $p_i$'ler ikişer ikişer bağdaşsın.

*Madde 1.* $(p_i, q_i)$ ikililerinin ikişer ikişer bağdaşmadığını varsayalım. $K$ içindeki $i \ne j$ için $p_i$ ve $p_j$ koşulları bağdaşır, dolayısıyla $q_i \perp q_j$ olur. O zaman $\{q_i : i \in K\}$, $\mathbb{Q}$ içinde sayılamaz bir antizincirdir. Bu bir çelişkidir.

*Madde 2.* Öyle bir sayılamaz $K' \subseteq K$ alın ki $i \in K'$ olan $q_i$'ler ikişer ikişer bağdaşsın. O zaman $i \in K'$ olan $(p_i, q_i)$ ikilileri ikişer ikişer bağdaşır. Genel durum, çarpan sayısı üzerinden tümevarımla çıkar.

*Madde 3.* $X$ sayılamaz bir koşullar kümesi olsun. @lem:cnch-delta-system gereğince sayılamaz bir $X' \subseteq X$ kümesinin tanım kümeleri, sonlu bir $R$ kökü olan bir Δ-sistemi oluşturur. $R$'den $J$'ye yalnızca sayılabilir çoklukta fonksiyon vardır. Bu yüzden bir $s: R \to J$ için, $p \restriction R = s$ olan $p \in X'$ koşullarının kümesi sayılamazdır. Bunların herhangi ikisi bağdaşır. @rem:cnch-pairwise-compatible bunu söyler.
:::

Demek ki Cohen'in kısmi sıralı kümeleri güvenlidir: $\operatorname{Fn}(I, 2)$'nin herhangi bir ccc kısmi sıralı kümeyle çarpımı ccc'yi sağlar.

## Kısmi sıralı küme olarak bir ağaç

Şimdi Knaster özelliği olmayan bir ccc kısmi sıralı küme istiyoruz. Bir Suslin ağacı iyi bir adaydır, çünkü yüksekliği $\omega_1$'dir ve sayılamaz antizinciri yoktur. $T$ normal bir Suslin ağacı olsun (@def:gchl-normal-tree). Onu baş aşağı çeviririz: $\mathbb{P}_T$, ancak ve ancak $t \le_T s$ ise $s \le t$ olacak biçimde sıralanmış $T$ kümesidir. Yani bir düğüm, ağaçta daha yüksekteyse daha güçlü bir koşuldur. Kök en büyük elemandır.

İki $s$ ve $t$ düğümü, ancak ve ancak $T$ içinde karşılaştırılabilir ise $\mathbb{P}_T$ içinde bağdaşır. $s \le_T t$ ise $t$ ortak bir genişlemedir. Tersine, $r$ her ikisinin de üstündeyse $s$ ve $t$, $r$'nin altındaki ya da $r$'ye eşit düğümlerin iyi sıralı kümesindedir. Demek ki “antizincir” ağaçta ve kısmi sıralı kümede aynı anlama gelir.

::: proposition prop:pcar-suslin-square (Bir Suslin ağacı ve karesi)
$T$ normal bir Suslin ağacı olsun.

1. $\mathbb{P}_T$, ccc'yi sağlayan atomsuz bir kısmi sıralı kümedir ve Knaster özelliği yoktur.
2. $\mathbb{P}_T \times \mathbb{P}_T$ ccc'yi sağlamaz.
3. $T \in M$, $M$ içinde normal bir Suslin ağacı olsun ve $G$, $M$ üzerinde $\mathbb{P}_T$ için jenerik olsun. O zaman $\omega_1^{M[G]} = \omega_1^M$ olur ve $G$, $T$'nin sayılamaz bir dalıdır. Bu yüzden $T$, $M[G]$ içinde bir Suslin ağacı değildir.
:::

::: proof
*Madde 2.* Her $t \in T$ düğümünün iki farklı doğrudan ardılı $t_0$ ve $t_1$ vardır. Bunlar aynı düzeydedir, dolayısıyla karşılaştırılamaz. @fig:pcar-suslin-square içindeki gibi, $t \in T$ olan $(t_0, t_1)$ ikililerinin ikişer ikişer bağdaşmadığını gösterelim. $t \ne u$ olsun ve $(t_0, t_1)$ ile $(u_0, u_1)$ ikililerinin bağdaştığını varsayalım. O zaman $t_0$ ile $u_0$ karşılaştırılabilir ve $t_1$ ile $u_1$ karşılaştırılabilir.

*Durum 1: $t$ ve $u$ karşılaştırılamaz.* $t_0, u_0$ düğümlerinden biri öbürünün üstündedir ya da ona eşittir. Bu düğüm hem $t$'nin hem $u$'nun üstündedir. Bu yüzden $t$ ve $u$ karşılaştırılabilir; bu bir çelişkidir.

*Durum 2: $t <_T u$.* $t_0$ ve $t_1$ düğümleri karşılaştırılamaz, bu yüzden $u$'nun hem $t_0$'ın üstünde ya da ona eşit hem de $t_1$'in üstünde ya da ona eşit olması olanaksızdır. $i \in \{0, 1\}$, $t_i \not\le_T u$ olacak biçimde seçilsin. $t_i$ ve $u_i$ düğümleri karşılaştırılabilir; büyük olanı, yani $r$, $t_i$'nin üstündedir ya da ona eşittir ve $u$'nun üstündedir. Bu yüzden $t_i$ ve $u$ karşılaştırılabilir, dolayısıyla $u <_T t_i$ olur. O zaman $t <_T u <_T t_i$ olur. Ama $t_i$, $t$'nin doğrudan ardılıdır; bu bir çelişkidir. $u <_T t$ durumu, adlar değiştirilerek aynı biçimde görülür.

Demek ki ikililer birbirinden farklıdır ve bir antizincir oluşturur. Bunlardan $\aleph_1$ tane vardır, çünkü $T$ sayılamazdır.

*Madde 1.* İki doğrudan ardıl, $\mathbb{P}_T$'nin atomsuz olduğunu gösterir. $\mathbb{P}_T$'nin bir antizinciri $T$'nin bir antizinciridir, dolayısıyla sayılabilirdir. $\mathbb{P}_T$'nin Knaster özelliği olsaydı, @prop:pcar-knaster gereğince karesi ccc'yi sağlardı.

*Madde 3.* Madde 1 ve @thm:cnch-ccc-cardinals gereğince $\omega_1$ korunur. $G$ filtresinin herhangi iki elemanı bağdaşır, dolayısıyla $T$ içinde karşılaştırılabilir. $\alpha < \omega_1$ için yüksekliği en az $\alpha$ olan düğümlerin kümesi yoğundur, çünkü $T$ normaldir. Bu yüzden $G$, yüksekliği en az $\alpha$ olan bir düğüm içerir. $G$ bu düğümün altındaki bütün düğümleri de içerir, dolayısıyla her düzeyle kesişir. Demek ki $G$, her düzeyle kesişen sayılamaz bir zincirdir.
:::

::: figure fig:pcar-suslin-square {fig=f9-pcar-suslin-square width=0.9}
Kökü altta olan normal bir ağacın bir parçası. Solda: bir $t$ düğümü, daha yüksekteki bir $u$ düğümü ve bunların doğrudan ardıl ikilileri. $u$ düğümü $t_1$'in üstünde değildir, bu yüzden $t_1$ ve $u_1$ karşılaştırılamaz. Sağda: kalın çizgi, jenerik bir filtrenin verdiği türden bir daldır. Dalın her düğümünde, dalın dışında kalan bir ardıl işaretlenmiştir ve işaretli düğümler bir antizincir oluşturur.
:::

::: example ex:pcar-suslin-tree (Bir ağaç, bir dal, bir antizincir)
Madde 2'yi görmenin ikinci bir yolu vardır. $\mathbb{P}_T$'nin birinci kopyasıyla zorlayın ve @fig:pcar-suslin-square içindeki resmin sağ tarafındaki gibi bir $G$ dalı elde edin. Her $t \in G$ için $t$'nin $G$'de olmayan bir doğrudan ardılı $t'$'yü alın. $t \in G$ olan $t'$ düğümleri ikişer ikişer karşılaştırılamaz: $t <_T u$ düğümleri $G$'deyse, $t$'nin $u'$ altındaki doğrudan ardılı $G$'dedir, dolayısıyla $t'$ değildir. Demek ki $t'$, $u'$'nün altında değildir. $u'$ de $t'$'nün altında değildir, çünkü daha yüksektedir. Bu yüzden $M[G]$ içinde $\mathbb{P}_T$ kısmi sıralı kümesinin sayılamaz bir antizinciri vardır. ccc, $M$ içinde doğruydu ve $M[G]$ içinde yanlıştır.

@thm:pcar-product gereğince kareyle zorlamak, önce $M$ üzerinde $\mathbb{P}_T$ ile, sonra $M[G]$ üzerinde $\mathbb{P}_T$ ile zorlamak demektir. İkinci adım artık bir ccc zorlaması değildir. Genel neden şudur: bir zincir koşulu modele bağlıdır.
:::

$\Diamond$ doğruysa bir Suslin ağacı vardır (@thm:gchl-suslin-tree), dolayısıyla normal bir Suslin ağacı da vardır (@lem:gchl-normal-tree). Bu yüzden çarpımı ccc'yi sağlamayan iki ccc kısmi sıralı küme vardır. Özel olarak $\mathbf{L}$ içinde durum böyledir. ZFC tutarlıysa ZFC, ccc kısmi sıralı kümelerin çarpımlarının ccc'yi sağladığını ispatlamaz. ZFC bunun tersini de ispatlamaz. Kısım 9.4, $\aleph_1$ için Martin aksiyomu altında her ccc kısmi sıralı kümenin Knaster özelliği olduğunu gösterir. Böyle bir modelde iki ccc kısmi sıralı kümenin her çarpımı ccc'yi sağlar ve hiçbir Suslin ağacı yoktur.

::: check chk:pcar-knaster
1. Her sayılabilir kısmi sıralı kümenin Knaster özelliği olduğunu gösterin.
2. İspatın Durum 2'sinde $u = t_0$ olsun. İspat hangi $i$'yi alır ve $(t_0, t_1)$ ile $(u_0, u_1)$ ikililerinde sorun nedir?
3. $\mathbb{P}_T \times \operatorname{Fn}(\omega, 2)$ ccc'yi sağlar mı?
4. Madde 3'teki $M[G]$ içinde $\omega_2$, $M$ içindekiyle aynı mıdır?
:::
