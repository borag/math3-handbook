---
title: İzotopi
source: content/G9-differential-topology/05-tubular-neighbourhoods/03-tubn-isotopy.md
source_hash: "485df51b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İpten kapalı bir eğri suyun içinde durur. İpi hareket ettirdiğinizde ip yakınındaki suyu da beraberinde sürükler, uzakta ise su durgun kalır. Bu kısım, kompakt bir altmanifoldun her pürüzsüz hareketinin bu yolla bütün manifoldun bir hareketine genişletilebileceğini ispatlar.

## İki tür hareket

$M$ sınırı olmayan bir manifold, $S$ de sınırı olan ya da olmayan bir manifold olsun.

::: definition def:tubn-isotopy (Gömmelerin izotopisi) {lean="none: Mathlib has smooth embeddings as IsSmoothEmbedding, and no isotopies between them"}
$S$'nin $M$ içine **gömmelerin izotopisi** (isotopy of embeddings), pürüzsüz bir $F \colon S \times J \to M$ dönüşümüdür; burada $J$, $[0, 1] \subseteq J$ olan bir açık aralıktır ve her $t \in J$ için $F_t = F(\cdot, t)$ bir pürüzsüz gömmedir. Bu durumda $F_0$ ve $F_1$ *izotop*tur. İki altmanifold, izotop gömmelerin görüntüleri ise *izotop*tur.
:::

Koşulun iki parçası vardır. Her $F_t$ dönüşümü bir gömmedir ve $F$ iki değişkene birlikte bağlı olarak pürüzsüzdür.

Bir $F$ dönüşümü yalnızca $t \in [0, 1]$ için verilmişse ve orada pürüzsüzse, @lem:pou-step içindeki $h$ basamağıyla kurulan $F(x, h(t))$, $S \times \mathbb{R}$ üzerinde uçları aynı olan bir izotopidir. $t \leq 0$ için ve $t \geq 1$ için $t$'ye göre sabittir. Böylece biri $F_0$'dan $F_1$'e, öbürü $F_1$'den $F_2$'ye giden iki izotopi birleşerek $F_0$'dan $F_2$'ye giden bir izotopi verir. Demek ki izotop olmak bir denklik bağıntısıdır.

::: definition def:tubn-ambient-isotopy (Çevreleyen uzayın izotopisi) {lean="none: Mathlib has no isotopies between smooth embeddings"}
$M$ için bir **çevreleyen uzayın izotopisi** (ambient isotopy), her $\Phi_t$'nin $M$'nin bir difeomorfizması ve $\Phi_0$'ın özdeşlik olduğu pürüzsüz bir $\Phi \colon M \times \mathbb{R} \to M$ dönüşümüdür. Bütün $t$ ve bütün $y \notin K$ için $\Phi_t(y) = y$ olacak şekilde kompakt bir $K \subseteq M$ varsa, bu izotopi *kompakt destekli*dir. Bu durumda desteğinin $K$ içinde olduğunu söyleriz.
:::

$\Phi$ çevreleyen uzayın bir izotopisi ve $S \subseteq M$ bir altmanifold ise $\Phi_t|_S$ gömmelerin bir izotopisidir. Soru, her izotopinin bu biçimde olup olmadığıdır. Çevreleyen uzayın izotopileri bileşke altında korunur: $\Phi$ ve $\Psi$ ile birlikte $\Psi_t \circ \Phi_t$ de böyle bir izotopidir ve $\Psi_1 \circ \Phi_1$'de biter.

## Zamana bağlı akışlar

Çevreleyen uzayın izotopilerini, zamanla değişen alanların akışları olarak buluruz. Sonraki kullanımlar için sınıra izin veririz.

::: lemma lem:tubn-time-flow (Kompakt destekli alanlar) {lean="none: Mathlib has local flows of time dependent fields on vector spaces, and no global statement for manifolds"}
$X$ sınırı olan ya da olmayan bir manifold ve $K \subseteq X$ kompakt olsun. Her $t \in \mathbb{R}$ için $V_t$, $X$ üzerinde $K$ dışında sıfır olan ve $\partial X$'in noktalarında $\partial X$'e teğet olan bir vektör alanı olsun; $V_t(x)$ de $(x, t)$'ye göre pürüzsüz olsun. O hâlde şu koşulları sağlayan yalnız bir $\Phi \colon X \times \mathbb{R} \to X$ dönüşümü vardır:
$$ \Phi_0(x) = x , \qquad \frac{\partial}{\partial t} \Phi_t(x) = V_t(\Phi_t(x)) . $$ {#eq:tubn-time-flow}
Bu dönüşüm pürüzsüzdür, her $\Phi_t$, $X$'in $\partial X$'i $\partial X$ üzerine örten olarak götüren bir difeomorfizmasıdır ve $x \notin K$ için $\Phi_t(x) = x$ olur.
:::

::: proof
$Y = X \times \mathbb{R}$ üzerinde $(V_t(x), \partial/\partial t)$ alanını ele alalım. Bu alan zamanla değişmez ve $\partial Y = \partial X \times \mathbb{R}$'ye teğettir.

*Yerel eğriler.* $Y$'nin $\partial Y$ dışındaki bir noktasında kısa bir süre için integral eğrileri vardır ve bunlar başlangıç noktasına pürüzsüz biçimde bağlıdır (@thm:vff-fundamental-flows). $\partial Y$'nin bir noktasında, bir yarı uzaya giden bir harita alın ve alanı $\mathbb{R}^{n + 1}$'in bir açık kümesine pürüzsüz olarak genişletin. Genişletilmiş alan yarı uzayın sınırına teğettir, bu yüzden bu sınırın içinde kalan integral eğrileri vardır. İntegral eğrileri biriciktir. Dolayısıyla açık yarı uzayda başlayan bir eğri sınıra ulaşmaz, sınırda başlayan bir eğri de orada kalır. Demek ki genişletilmiş alanın yarı uzayda başlayan eğrileri kısa bir süre yarı uzayda kalır ve başlangıç noktasına göre pürüzsüzdür.

*Bütün zamanlar.* $T > 0$ olsun. @lem:vff-uniform-time içindeki gibi, kompakt $K \times [-T, T]$ kümesi için öyle bir $\varepsilon > 0$ vardır ki kümenin her noktasından geçen eğri $|s| < \varepsilon$ için vardır. $x \notin K$ için $(x, t)$'den geçen eğri, bütün $s$ için $(x, t + s)$'dir. Böylece $X \times [-T, T]$'nin her noktasının $|s| < \varepsilon$ için bir eğrisi vardır. Bir maksimal eğrinin ikinci bileşeni zamandır. Eğrinin sonlu bir ucu olduğunu varsayalım ve $T$'yi oradaki zamanın mutlak değerinden büyük seçelim. Eğrinin, uçtan önce $\varepsilon$'dan daha yakın olan bir noktası daha uzun bir eğri verir; bu bir çelişkidir. Demek ki eğriler bütün zamanlar için vardır ve $Y$ üzerindeki $\theta_s$ akışı, kısa süreli akışların bileşkesi olarak pürüzsüzdür.

Şimdi $\theta_t(x, 0) = (\Phi_t(x), t)$ eşitliği $\Phi$'yi tanımlar ve @eq:tubn-time-flow, integral eğrilerinin denklemidir. $\Phi_t$'nin tersi, $x \mapsto \theta_{-t}(x, t)$ dönüşümünün birinci bileşenidir ve bu pürüzsüzdür. $\partial Y$'de başlayan eğriler, pozitif ve negatif zamanlar için $\partial Y$'de kalır.
:::

Çevreleyen uzayın kompakt destekli her izotopisi bu yolla, $x = \Phi_t^{-1}(y)$ olmak üzere $V_t(y) = \frac{\partial}{\partial t}\Phi_t(x)$ alanından ortaya çıkar.

## Genişleme teoremi

$S$'nin bir $F$ izotopisi, hareket eden altmanifoldun noktalarında bir $\partial F/\partial t$ hızı verir, başka hiçbir yerde vermez. $F$'nin *izi*, $\widehat{F}(x, t) = (F(x, t), t)$ dönüşümünün $M \times J$ içindeki görüntüsüdür. Farklı zamanların altmanifoldları $M$ içinde kesişebilse de iz içinde ayrıktır. Bu yüzden hız, iz üzerinde iyi tanımlı bir fonksiyondur. Onu genişletiriz.

::: lemma lem:tubn-extend (Fonksiyonları birebir bir daldırmadan genişletme) {lean="none: Mathlib has the partitions of unity that the proof uses, and no statement in this form"}
$P$ sınırı olan ya da olmayan bir manifold, $Q$ sınırı olmayan bir manifold, $i \colon P \to Q$ birebir bir daldırma ve $C \subseteq P$ kompakt bir küme olsun. $g \colon P \to \mathbb{R}^K$ pürüzsüz olsun. Kompakt destekli ve bütün $p \in C$ için $G(i(p)) = g(p)$ eşitliğini sağlayan pürüzsüz bir $G \colon Q \to \mathbb{R}^K$ vardır.
:::

::: proof
$p \in C$ olsun. $p$'nin çevresinde bir harita alın; $p \in \partial P$ ise haritanın değerleri bir yarı uzayda olsun. Bu haritada $i$ ve $g$ dönüşümleri $\mathbb{R}^m$'nin bir açık kümesine pürüzsüz olarak genişler ve genişletilmiş $i$, $p$'nin yakınında hâlâ bir daldırmadır. @cor:sie-local-forms gereğince, $i(p)$'nin bir açık $Q'$ komşuluğundan bu açık kümeye giden ve $p$'nin $P$ içindeki bir $P_p$ komşuluğundaki bütün $p'$ için $r(i(p')) = p'$ eşitliğini sağlayan pürüzsüz bir $r$ dönüşümü vardır. $Q'$ üzerinde $G_p = g \circ r$ olsun. $i$ birebir olduğundan, kompakt $i(C \setminus P_p)$ kümesi $i(p)$'yi içermez. Böylece $Q_p = Q' \setminus i(C \setminus P_p)$, $i(p)$'nin bir açık komşuluğudur ve $i(p') \in Q_p$ olan bütün $p' \in C$ için $G_p(i(p')) = g(p')$ olur.

$Q_p$ kümeleri ve $Q \setminus i(C)$, $Q$'yu örter. Bu örtüye bağlı bir $(\psi_p)$, $\psi$ birimin ayrışımı ile $G = \sum_p \psi_p G_p$ koyalım. $p' \in C$ olan bir $i(p')$ noktasında, ortaya çıkan bütün $G_p$ fonksiyonlarının değeri $g(p')$'dür ve $\psi = 0$ olur. Demek ki $G(i(p')) = g(p')$. $G$'yi, $i(C)$ üzerinde $1$ olan kompakt destekli pürüzsüz bir fonksiyonla çarpın.
:::

::: theorem thm:tubn-isotopy-extension (İzotopi genişleme teoremi) {lean="none: Mathlib has no isotopies between smooth embeddings"}
$M$ sınırı olmayan bir manifold, $S$ sınırı olan ya da olmayan, boyutu en çok $\dim M$ olmak üzere herhangi bir boyuttan kompakt bir manifold ve $F \colon S \times J \to M$ gömmelerin bir izotopisi olsun.

1. $M$ için çevreleyen uzayın öyle bir kompakt destekli $\Phi$ izotopisi vardır ki bütün $t \in [0, 1]$ için $\Phi_t \circ F_0 = F_t$ olur.
2. $U \subseteq M$ açıksa ve bütün $t \in [0, 1]$ için $F_t(S) \subseteq U$ ise, $\Phi$'nin desteği $U$ içinde seçilebilir.
3. $A \subseteq M$ kapalı ve $O \supseteq A$ açık olsun. Her $x \in S$ için ya $F_t(x)$'in bütün $t \in J$ için aynı nokta olduğunu ya da bütün $t \in J$ için $F_t(x) \notin O$ olduğunu varsayalım. O hâlde $\Phi$, bütün $t$ ve $A$'nın bir komşuluğundaki bütün $y$ için $\Phi_t(y) = y$ olacak şekilde seçilebilir.
:::

Bu teoreme **izotopi genişleme teoremi** (isotopy extension theorem) denir. @fig:tubn-isotopy, hareket eden bir kapalı eğriyi ve kurduğumuz alanı gösterir.

::: figure fig:tubn-isotopy {fig=g9-tubn-isotopy width=1.0}
Düzlemde bir çemberin izotopisi. (a) $t$'nin beş değeri için $F_t(S)$ konumları. (b) Bir anda eğrinin kendi boyunca $\partial F/\partial t$ hızı vardır. (c) $V_t$ alanı bu hızı genişletir. Kesikli eğrinin dışında sıfırdır ve akışı bütün düzlemi beraberinde taşır.
:::

::: proof
*Madde 1.* $M \subseteq \mathbb{R}^K$ olsun. $S \times J$'den $M \times J$'ye giden $\widehat{F}(x, t) = (F(x, t), t)$ dönüşümü birebirdir. Bu dönüşüm bir daldırmadır: diferansiyelinin çekirdeğindeki bir $(u, a)$ vektörü için $a = 0$ olur, o zaman $d(F_t)(u) = \mathbf{0}$, dolayısıyla $u = \mathbf{0}$ olur. @lem:tubn-extend lemmasını $\widehat{F}$'ye, kompakt $S \times [0, 1]$ kümesine ve değerleri $\mathbb{R}^K$'de olan $\partial F/\partial t$ fonksiyonuna uygulayın. Kompakt destekli pürüzsüz bir $G \colon M \times J \to \mathbb{R}^K$ elde ederiz ve onu $\mathbf{0}$ ile $M \times \mathbb{R}$'ye genişletiriz. $V_t(y)$, $G(y, t)$'nin $T_yM$ üzerine ortogonal izdüşümü olsun. Bu, kompakt bir $K \subseteq M$ için $K \times \mathbb{R}$ dışında sıfır olan pürüzsüz bir alandır ve şu eşitliği sağlar:
$$ V_t(F_t(x)) = \frac{\partial F}{\partial t}(x, t) \qquad \text{şu değerler için: } x \in S , \ 0 \leq t \leq 1 , $$ {#eq:tubn-track-field}
çünkü bu hız zaten $M$'nin bir teğet vektörüdür. $\Phi$, @lem:tubn-time-flow ile verilen akış olsun. $x \in S$ için $\Phi_t(F_0(x))$ ve $F_t(x)$ eğrilerinin her ikisi de $0 \leq t \leq 1$ için aynı başlangıçla @eq:tubn-time-flow denklemini çözer. Demek ki eşittirler.

*Madde 2.* $F_t(S) \subseteq U$ olan $t \in J$'lerin kümesi açıktır, çünkü $S$ kompakttır. Böylece $J$ küçültüldükten sonra $F$, $U$ manifoldunda bir izotopidir. $U$ içinde Madde 1, $U$ için çevreleyen uzayın kompakt destekli bir izotopisini verir ve onu özdeşlikle genişletiriz.

*Madde 3.* $A$'nın bir komşuluğunda $0$, $O$ dışında $1$ olan pürüzsüz bir $\chi \colon M \to [0, 1]$ seçin. $\chi V_t$ alanı @eq:tubn-track-field eşitliğini yine sağlar. $F_t(x) \notin O$ ise orada $\chi = 1$ olur; $F_t(x)$ hareket etmiyorsa iki taraf da $\mathbf{0}$'dır. $\chi V_t$'nin akışı, $\chi = 0$ olan yerde sabittir.
:::

Teorem $\dim S = \dim M$ durumunu da içerir; örneğin $M$ içinde hareket eden bir kapalı yuvar. Madde 2 ve 3 birlikte kullanılabilir. $M$, sınırı olan bir $X$ manifoldunun içi ise $\Phi$, özdeşlikle $X$'e genişler.

::: corollary cor:tubn-complements (Tümleyenler) {lean="none: Mathlib has no isotopies between smooth embeddings"}
$S_0$ ve $S_1$, $M$'nin sınırı olan ya da olmayan izotop kompakt altmanifoldları olsun. $M$'nin, $S_0$'ı $S_1$ üzerine örten olarak götüren kompakt destekli bir difeomorfizması vardır. Özel olarak $M \setminus S_0$ ve $M \setminus S_1$ difeomorftur.
:::

Demek ki tümleyenin bir değişmezi, örneğin tümleyene ait [[fundamental-group|temel grup]], iki altmanifoldun izotop olmadığını ispatlayabilir.

::: example ex:tubn-two-knots (Çember ve yonca düğümü)
$\mathbb{R}^3$ içindeki yuvarlak bir çemberin tümleyeninin grubu $\mathbb{Z}$'dir (@prop:svk-circle-complement). Bir yonca düğümünün tümleyeninin grubu $\langle x, y \mid x^2 = y^3 \rangle$'tür (@prop:svk-trefoil) ve bu grup değişmeli değildir (@ex:svk-amalgam-23). Demek ki çemberden yonca düğümüne giden hiçbir izotopi yoktur. Her iki eğri de $S^1$'in görüntüsüdür ve iki gömme homotoptur, çünkü $\mathbb{R}^3$'e giden her dönüşüm sabit bir dönüşüme homotoptur.
:::

## Hile yapmanın iki yolu

Her iki varsayım da gereklidir: $S$ kompakttır ve $F$ iki değişkene birlikte bağlı olarak pürüzsüzdür. Örnekler için bir *uzun düğüme* ihtiyacımız var: $|u| \geq 1$ için $k(u) = (u, 0, 0)$ ve $|u| \leq 1$ için $|k(u)| \leq 1$ olan, tümleyeninin grubu yonca düğümününki olan pürüzsüz bir $k \colon \mathbb{R} \to \mathbb{R}^3$ gömmesi.

Böyle bir $k$ vardır. $\mathbb{R}^3$ içinde bir yonca düğümü alın ve noktalarından biri olan $p$'nin çevresindeki kısa bir yayı, oradaki teğet doğrunun bir parçasıyla değiştirin. Yay yeterince kısaysa bu, eğriyi ve türevini az değiştirir ve @thm:trnv-stability gereğince eski eğriden yenisine giden düz yol üzerindeki bütün eğriler gömmedir. Böylece yeni eğri yonca düğümüne izotoptur ve $S^3 = \mathbb{R}^3 \cup \{\infty\}$ içindeki tümleyeninin grubu aynıdır. $x \mapsto p + (x - p)/|x - p|^2$ evirtimi, $S^3$'ün $p$ ile $\infty$'u yer değiştiren bir difeomorfizmasıdır. Eğriyi, $\infty$'dan geçen ve bir yuvarın dışında bir doğru olan bir eğriye gönderir. Bir benzerlik dönüşümünden ve yeni bir parametreden sonra bu, $\mathbb{R}^3$ içinde $k$'dir ve şu eşitlik geçerlidir:
$$ \mathbb{R}^3 \setminus k(\mathbb{R}) = S^3 \setminus (k(\mathbb{R}) \cup \{\infty\}) . $$ {#eq:tubn-long-knot}

::: example ex:tubn-long-knot (Kaçıp giden bir düğüm)
$t > 0$ için $F_t(u) = k(u - \tfrac1t) + (\tfrac1t, 0, 0)$ olsun, $t \leq 0$ için de $F_t(u) = (u, 0, 0)$ olsun. $t > 0$ için görüntü, düğümlü parçası $(\tfrac1t, 0, 0)$ noktasının çevresinde olan uzun düğümdür. Bir $(u_0, 0) \in \mathbb{R} \times \mathbb{R}$ noktasının yakınında, küçük $t$ için düğümlü parça çok uzaktadır: $|u| \leq |u_0| + 1$ ve $\tfrac1t > |u_0| + 2$ ise $F_t(u) = (u, 0, 0)$ olur. Demek ki $F$, $\mathbb{R} \times \mathbb{R}$ üzerinde pürüzsüzdür ve her $F_t$, görüntüsü kapalı olan bir gömmedir. Bu, doğru ile başlayıp uzun düğümle biten bir izotopidir.

Doğrunun tümleyeninin grubu $\mathbb{Z}$'dir, çünkü $x$ ekseni çıkarılmış $\mathbb{R}^3$, bir doğru ile bir noktası çıkarılmış bir düzlemin çarpımıdır. $k(\mathbb{R})$'nin tümleyeninin grubu değişmeli değildir. Demek ki $\mathbb{R}^3$'ün hiçbir difeomorfizması bir görüntüyü öbürünün üzerine örten olarak götürmez ve çevreleyen uzayın hiçbir izotopisi $F_0$'ı $F_1$'e taşımaz. Teorem uygulanamaz, çünkü $S = \mathbb{R}$ kompakt değildir. İzin noktalarının hızı, $t \to 0$ iken sınırsız büyür.
:::

::: example ex:tubn-pulled-knot (Çekilip sıkılan bir düğüm)
Şimdi $0 < t \leq 1$ için $G_t(u) = t \, k(u/t)$ ve $G_0(u) = (u, 0, 0)$ olsun. Düğümlü parça, @fig:tubn-shrink içindeki gibi, $\mathbf{0}$ çevresindeki $t$ yarıçaplı yuvarın içindedir. $|G_t(u) - (u, 0, 0)| \leq 2t$ olduğundan $G$ dönüşümü $\mathbb{R} \times [0, 1]$ üzerinde süreklidir. Her $G_t$ bir pürüzsüz gömmedir. Birim yuvarın dışında hiçbir şey hareket etmez, bu yüzden $\infty$ noktasını ekleyip çemberin $S^3$ içine gömmelerinin bir ailesini elde edebiliriz. $t = 1$'de bu bir yonca düğümü, $t = 0$'da ise bir büyük çemberdir. $S^3$'ün hiçbir difeomorfizması birini öbürüne götürmez, çünkü tümleyenlerin grupları farklıdır.

Demek ki kompakt bir $S$'nin pürüzsüz gömmelerinin sürekli bir ailesi bir izotopi olmak zorunda değildir. Bozulan şey, $G$'nin $(0, 0)$'da iki değişkene birlikte bağlı pürüzsüzlüğüdür. $\partial G_t/\partial u = k'(u/t)$ türevi, her $t > 0$ için $k'$'nün aldığı her değeri alır. Demek ki $(0, 0)$'da limiti yoktur.
:::

::: figure fig:tubn-shrink {fig=g9-tubn-shrink width=1.0}
Bir düğüm çekilerek bir noktaya toplanır. $G_t$ eğrisi, $t = 1$, $t = 1/2$, $t = 1/4$ ve $t = 0$ için uzun düğümün ölçeklenmiş bir kopyasıdır. Her eğri pürüzsüzdür ve sondaki doğru da pürüzsüzdür. Çemberin yarıçapı $t$'dir.
:::

Boyut $2$ iken resim bunu gizler. Düzlemde, kıvrımını aynı yolla küçülten bir eğri de sonunda bir doğru olur, ama orada iki eğri başka bir hareketle izotoptur.

::: check chk:tubn-isotopy
1. $F_t(x) = x + t(y - x)$, $\mathbb{R}^n$'nin bir $x$ noktasını $y$'ye götürsün. @thm:tubn-isotopy-extension teoreminin 1. maddesi $\mathbb{R}^n$ üzerinde hangi alanı genişletir ve nereden genişletir?
2. $F_0(x)$ ve $F_1(x')$ noktaları, hızın biricikliğiyle bir çelişki olmadan $x \neq x'$ için neden eşit olabilir?
3. $\mathbb{R}^3$ içinde iki ayrık çemberin kenetlenme sayısı $1$'dir. Başka bir çiftin kenetlenme sayısı $0$'dır. $S^1 \sqcup S^1$'in bir çiftten öbürüne giden bir izotopisi var mıdır?
4. @ex:tubn-long-knot örneğinde, düğümlü parçanın ortasındaki noktada $\partial F/\partial t$ hızı nedir?
:::
