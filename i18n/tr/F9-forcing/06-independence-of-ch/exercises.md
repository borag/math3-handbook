---
title: Alıştırmalar
source: content/F9-forcing/06-independence-of-ch/exercises.md
source_hash: "0dc46deb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu alıştırmalarda $M$, ZFC'nin sayılabilir geçişken bir modelidir.

::: exercise exr:cnch-chain {level=1}
$\{1, 2\}$, $\{2, 3\}$, $\{3, 4\}$, $\{4, 5\}$, $\{5, 6\}$, $\{6, 7\}$, $\{7, 8\}$ kümeleri arasında üç üyeli bir Δ-sistemi bulun. Bunun kökü boş olmayan bir küme olabilir mi? Bu ailedeki bir Δ-sisteminin kaç üyesi olabilir?
:::

::: exercise exr:cnch-countable-family {level=1}
1. $\{0\}, \{0, 1\}, \{0, 1, 2\}, \dots$ ailesinin üç üyeli hiçbir Δ-sistemi içermediğini, dolayısıyla sonsuz bir Δ-sistemi de içermediğini gösterin.
2. $n \in \omega$ olsun ve $(A_i)_{i \in I}$, en çok $n$ elemanlı kümelerden oluşan sonsuz bir aile olsun. Öyle bir sonsuz $J \subseteq I$ bulunduğunu gösterin ki $(A_i)_{i \in J}$ bir Δ-sistemi olsun. İspatınız $n$ sınırını nerede kullanıyor?
:::

::: exercise exr:cnch-collapse-antichain {level=1}
$\operatorname{Fn}(\omega, \omega_1)$ içinde büyüklüğü $\aleph_1$ olan bir antizincir bulun. Sonra bu büyüklükte, her koşulu tam iki elemanlı olan *maksimal* bir antizincir bulun. Büyüklüğü $\aleph_2$ olan bir antizincir neden yoktur?
:::

::: exercise exr:cnch-aleph-three {level=1}
$M$'de GCH doğru olsun ve $G$, $\operatorname{Fn}(\omega_3^M \times \omega, 2)$ üzerinde $M$'ye göre jenerik olsun. $M[G]$'de $2^{\aleph_0}$ nedir? $M[G]$'de kaç gerçek sayı $M$'dedir, kaçı değildir?
:::

::: exercise exr:cnch-power-omega-one {level=2}
$M$'de GCH doğru olsun ve $G$, $\operatorname{Fn}(\omega_2^M \times \omega, 2)$ üzerinde $M$'ye göre jenerik olsun. $2^{\aleph_1} = \aleph_2$ eşitliğinin $M[G]$'de doğru olduğunu gösterin. Demek ki orada $\omega$ ile $\omega_1$'in alt kümelerinin sayısı eşittir. $2^{\aleph_2}$, $M[G]$'de nedir?
:::

::: exercise exr:cnch-aleph-omega-rows {level=2}
$\kappa$, $M$'nin sonsuz bir kardinali olsun ve $G$, $\operatorname{Fn}(\kappa \times \omega, 2)$ üzerinde $M$'ye göre jenerik olsun. Başka bir varsayım yoktur.

1. $2^{\aleph_0}$ kardinalinin $M[G]$'deki değerinin, $M$'nin $\kappa^{\aleph_0}$ dediği kardinal olduğunu gösterin.
2. $M$'de $2^{\aleph_0} = \aleph_{\omega + 5}$ olsun ve $\kappa = \omega_\omega^M$ olsun. $M[G]$'de $2^{\aleph_0}$ nedir?
:::

::: exercise exr:cnch-perfect-set {level=2}
$c$, $M$ üzerinde bir Cohen gerçek sayısı olsun. Bir $T \subseteq 2^{< \omega}$ ağacı boş değilse ve $T$'nin her elemanının $T$ içinde bağdaşmayan iki genişlemesi varsa, bu ağaca *mükemmel* denir. $M[c]$'nin öyle bir mükemmel $T$ ağacı içerdiğini gösterin ki her $x \in [T]$, $M$ üzerinde bir Cohen gerçek sayısı olsun.
:::

::: exercise exr:cnch-null-sets {level=2}
$c$, $M$ üzerinde bir Cohen gerçek sayısı olsun.

1. $c$'nin, kodu $M$'de olan ve ölçüsü sıfır olan hiçbir kapalı kümede bulunmadığını gösterin: $T \in M$ bir ağaçsa ve $[T]$'nin ölçüsü sıfırsa $c \notin [T]$ olur.
2. Ölçüsü sıfır olan, $c \in H$ koşulunu sağlayan ve $M$'de bir kodu olan bir $H$ kümesi bulun. Kod, sonlu $s$ kelimelerinin dizilerinden oluşan ve $M$'de bulunan bir dizidir. Hangi $N_s$ kümelerinin $H$'yi örttüğünü söyler.
:::

::: exercise exr:cnch-ch-stays {level=2}
$c$, $M$ üzerinde bir Cohen gerçek sayısı olsun. $2^{\aleph_0}$'ın $M$'de ve $M[c]$'de aynı kardinal olduğunu gösterin. Demek ki CH $M$'de doğruysa $M[c]$'de de doğrudur. Bu durumda, $M[c]$'de büyüklüğü $2^{\aleph_0}$ ve ölçüsü sıfır olan, $M$'nin bütün gerçek sayılarını içeren bir gerçek sayılar kümesi bulunduğunu gösterin.
:::

::: exercise exr:cnch-stationary {level=2}
$\mathbb{P}$, $M$'de sayılabilir zincir koşulunu sağlasın ve $G$, $\mathbb{P}$ üzerinde $M$'ye göre jenerik olsun.

1. $C \in M[G]$, $\omega_1$'de bir club olsun. $\omega_1$'de $D \subseteq C$ olan bir $D \in M$ club'ı bulunduğunu gösterin.
2. $S \in M$, $M$'de $\omega_1$'in durağan bir alt kümesi olsun. $S$'nin $M[G]$'de durağan olduğunu gösterin.
:::

::: exercise exr:cnch-diamond {level=2}
$\mathbb{P} = \operatorname{Fn}(\omega_1, 2, \omega_1)^M$ olsun, $G$, $\mathbb{P}$ üzerinde $M$'ye göre jenerik olsun ve $g = \bigcup G$ olsun. $\alpha < \omega_1$ için $A_\alpha = \{\xi < \alpha : g(\alpha + \xi) = 1\}$ olsun. $(A_\alpha : \alpha < \omega_1)$ dizisinin $M[G]$'de bir elmas dizisi olduğunu gösterin. Demek ki $\Diamond$, $M[G]$'de doğrudur ve @thm:gchl-suslin-tree gereğince $M[G]$'de bir Suslin ağacı vardır.
:::

::: exercise exr:cnch-no-list {level=2}
$N$ ve $A = \{a_n : n \in \omega\}$, @sec:cnch-symmetric kısmındaki gibi olsun.

1. @ex:cnch-list-name içindeki $\dot{\ell}$ adının desteği olmadığını doğrudan gösterin. Bu, $n \mapsto a_n$ listesinin $N$'de olmadığını neden henüz ispatlamaz?
2. $A \in N$ olduğunu ve $N$'deki her $f: \omega \to A$ fonksiyonunun görüntü kümesinin sonlu olduğunu gösterin.
3. $N$'de $A$ kümesinin, sonlu kümelerden oluşan bir $(F_n)_{n \in \omega}$ dizisinin birleşimi olmadığını gösterin.
:::

::: exercise exr:cnch-continuity {level=3}
$N$'de şu iki özelliği taşıyan bir $b \in \mathbb{R}$ noktası ve bir $f: \mathbb{R} \to \mathbb{R}$ fonksiyonu bulunduğunu gösterin: $f(x_n) \to f(b)$ yakınsaması $x_n \to b$ olan her dizi için geçerlidir ve $f$, $b$'de sürekli değildir. Bunun olanaksız olduğunu gösteren alışılmış ispat seçimi nerede kullanır?
:::

::: exercise exr:cnch-one-real {level=3}
$\kappa$, $M$'nin sonsuz bir kardinali olsun ve $G$, $\operatorname{Fn}(\kappa \times \omega, 2)$ üzerinde $M$'ye göre jenerik olsun. $M[G]$'deki her $x \subseteq \omega$ için, $x$'in $M[c]$'de olduğu ve $M$ üzerinde Cohen olan bir $c \in M[G]$ gerçek sayısı bulunduğunu gösterin.
:::

::: exercise exr:cnch-aleph-omega-one {level=3}
$M$'de GCH doğru olsun ve $\kappa = \omega_{\omega_1}^M$ olsun; bu, $\omega_\alpha^M$ kardinallerinin $\alpha < \omega_1^M$ için en küçük üst sınırıdır.

1. $M$'de $\kappa^{\aleph_0} = \kappa$ olduğunu gösterin. @prop:cof-gch-powers sonucunu $\kappa$ için kullanmayın. Bir $\omega \to \kappa$ fonksiyonunun görüntü kümesinin nerede bulunabileceğini sorun.
2. Şu sonuca varın: ZF tutarlıysa $2^{\aleph_0} = \aleph_{\omega_1}$ ile birlikte ZFC de tutarlıdır. Demek ki kontinuum tekil bir kardinal olabilir.
3. $2^{\aleph_1} = \aleph_{\omega_1 + 1}$ eşitliğinin, $\operatorname{Fn}(\kappa \times \omega, 2)$ üzerinde jenerik olan $G$ için $M[G]$'de doğru olduğunu gösterin.
:::

::: exercise exr:cnch-linear-order {level=4 source=halpernlevy1971}
Halpern ve Lévy, $N$'de her Boole cebirinin bir asal ideali olduğunu ispatladı. İspatları uzundur ve onu vermiyoruz. ZF'de asal ideal teoremi, her kümenin bir tam sıralaması olmasını gerektirir. Bu alıştırma son önermeyi $N$ için doğrudan ispatlar. @sec:cnch-symmetric kısmının gösterimini kullanıyoruz. Sonlu bir $E \subseteq \omega$ için $p \restriction E$, $p$ koşulunun $E$'nin satırlarındaki parçası olsun.

1. $E$, $\bar{\tau}$ içindeki bütün adların bir desteği olsun. $p \Vdash_N \varphi(\bar{\tau})$ ise $p \restriction E \Vdash_N \varphi(\bar{\tau})$ olduğunu gösterin.
2. $x \in N$, $\mathrm{HS}$ içindeki $E_1$ destekli bir adın ve ayrıca $E_2$ destekli bir adın değeri olsun. $x$'in, $\mathrm{HS}$ içindeki $E_1 \cap E_2$ destekli bir adın değeri olduğunu gösterin. Demek ki $x$'in bir adına destek olan en küçük bir sonlu $e(x)$ kümesi vardır.
3. $X \in N$ olsun. İki özelliği olan bir $\alpha$ ordinali ve bir $K \in N$ fonksiyonu bulun. $K$'nin argümanları $(s, \xi)$ ikilileridir; burada $s$, $A$'nın farklı elemanlarından oluşan sonlu bir dizidir ve $\xi < \alpha$ olur. Her $x \in X$ ve $x$'in bir adının her $E$ desteği için, $K(s, \xi) = x$ olan öyle bir $(s, \xi)$ argümanı vardır ki $s$'nin terimleri, $n \in E$ olan $a_n$ satırlarıdır.
4. $N$'de $X$'ten $A^{< \omega} \times \alpha$ içine birebir bir fonksiyon bulunduğunu gösterin; burada $A^{< \omega}$, $A$'daki sonlu dizilerin kümesidir. $X$'in $N$'de bir tam sıralaması olduğu sonucuna varın.
5. Bu, @thm:cnch-no-choice ile neden çelişmez?
:::

::: exercise exr:cnch-largest {level=2 compute=true}
`examples/F9/cohen` paketini kullanın ya da kendi programınızı yazın.

1. $3, 4, 5, 6$ ve $7$ nokta üzerinde, üç üyeli bir Δ-sistemi içermeyen en büyük ikililer ailesinin büyüklüğünü bulun; aynısını $4$, $5$ ve $6$ nokta üzerindeki üçlüler için yapın.
2. $6$ nokta üzerindeki üçlüler için bu sayı $20$'den küçüktür. Nedenini açıklayın. Sonra @ex:cnch-twenty içindeki $20$ üçlüden oluşan aileyi kontrol edin ve bu ailenin $12$ noktası üzerindeki diğer her üçlünün, ailenin iki üyesiyle birlikte bir Δ-sistemi oluşturduğunu kontrol edin.
:::

::: exercise exr:cnch-lean {level=2 lean=true}
İkililer için sonlu Δ-sistemi lemmasını Lean'de ispatlayın: `F : Finset (Finset ℕ)` en az yedi üyeliyse ve her üyesinin iki elemanı varsa, `F`'nin `A ∩ B = A ∩ C` ve `A ∩ B = B ∩ C` koşullarını sağlayan üç farklı `A`, `B`, `C` üyesi vardır. @sec:cnch-delta-system kısmının başındaki ispatı izleyin.
:::

## Konuşalım

- *Bir arkadaşınıza açıklayın.* Sayılabilir bir $M[G]$ kümesi “$\aleph_2$ gerçek sayı” içerir. Bunun ne söylediğini “zorlama” sözcüğünü kullanmadan açıklayın.
- CH artık çözülmüş müdür, çözülmemiş midir, yoksa kötü bir soru mudur? Her cevap için bir gerekçe toplayın.
- *Öğretin.* Her karta $1$ ile $6$ arasından iki farklı sayı yazın ve hiçbir kartı iki kez yazmayın. Ortak bir sayıyı paylaşan ya da ikişer ikişer ayrık olan üç kartı kaç kart garanti eder? İki üçgeni grubun bulmasını sağlayın.
- Proje: $4$ satırlı ve $20$ sütunlu bir tablo çizin. Tabloyu yazı tura atışlarıyla doldurun ve her satır ikilisinde fark bulunan ilk sütunu işaretleyin. Bütün satırların farklı olduğunu görmek için tablonun kaç elemanına ihtiyacınız var?
