---
title: Alıştırmalar
source: content/F9-forcing/07-chain-conditions/exercises.md
source_hash: "4d273fb9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu alıştırmalarda $M$, ZFC'nin sayılabilir geçişken bir modelidir.

::: exercise exr:pcar-finite {level=1}
$\mathbb{P}$, uzunluğu en çok $3$ olan bütün sıfır ve bir dizilerinin kısmi sıralı kümesi olsun; daha uzun diziler daha güçlüdür.

1. En büyük antizincirin büyüklüğü nedir? $\mathbb{P}$ hangi sonsuz $\theta$ kardinalleri için $\theta$-cc'ye sahiptir?
2. $\mathbb{Q}$, $\omega$-cc'ye sahip herhangi bir kısmi sıralı küme olsun. Her koşulun, bütün genişlemeleri ikişer ikişer bağdaşan bir $q$ genişlemesi olduğunu gösterin.
3. $\mathbb{Q} \in M$ kısmi sıralı kümesi $M$'de $\omega$-cc'ye sahipse, $\mathbb{Q}$ üzerinde $M$ üzerine jenerik olan her filtrenin $M$'de olduğunu gösterin.
:::

::: exercise exr:pcar-closed-antichain {level=1}
$\mathbb{P}$ atomsuz ve $\sigma$-kapalı bir kısmi sıralı küme olsun. $\mathbb{P}$'nin $2^{\aleph_0}$ büyüklüğünde bir antizinciri olduğunu gösterin. (Sıfır ve birlerden oluşan sonlu $s$ dizileri için $p_s$ koşulları kurun.) Atomsuz ve $\sigma$-kapalı hiçbir kısmi sıralı kümenin ccc'ye sahip olmadığı sonucuna varın.
:::

::: exercise exr:pcar-powers {level=1}
$M[G]$, GCH'nin bir $M$ modeli üzerinde, @ex:pcar-aleph-three içindeki genişleme olsun. $M[G]$'de $2^{\aleph_1}$, $2^{\aleph_2}$ ve $2^{\aleph_3}$ değerlerini bulun. $\mu \le \aleph_4$ olan hangi sonsuz $\mu$ kardinalleri $M[G]$'de $2^\mu = \mu^+$ eşitliğini sağlar?
:::

::: exercise exr:pcar-countable-product {level=1}
$\mathbb{P}, \mathbb{Q} \in M$ sayılabilir ve atomsuz kısmi sıralı kümeler olsun ve $G \times H$, $\mathbb{P} \times \mathbb{Q}$ üzerinde $M$ üzerine jenerik olsun. $\mathbb{P} \times \mathbb{Q}$'nun ccc'ye sahip olduğunu ve $M$ üzerine bir $c$ Cohen gerçek sayısı için $M[G][H] = M[c]$ olduğunu gösterin.
:::

::: exercise exr:pcar-theta-necessary {level=2}
$2^{\aleph_0} \ge \aleph_2$ olsun. $x \in 2^\omega$ için $A_x = \{x \restriction n : n < \omega\}$ olsun. Bu sayılabilir kümelerden hiçbir üçünün bir Δ-sistemi oluşturmadığını gösterin. Demek ki @thm:pcar-delta-system içindeki $|\alpha|^{<\kappa} < \theta$ koşulu, $\kappa = \omega_1$ ve $\theta = \omega_2$ için atılamaz.
:::

::: exercise exr:pcar-suslin-branch {level=2}
$\mathbb{P} \in M$, $M$'de $\sigma$-kapalı olsun; $T \in M$, $M$'de yüksekliği $\omega_1$ olan ve düzeyleri sayılabilir olan bir ağaç olsun ve $T$'nin $M$'de kofinal dalı olmasın. $\mathbb{P}$ üzerinde $M$ üzerine jenerik olan $G$ için, $T$'nin $M[G]$'de kofinal dalı olmadığını gösterin. Demek ki $M$'nin bir Suslin ağacı $M[G]$'de sayılamaz bir dal kazanmaz. ($p$'nin, $\dot{b}$'nin kofinal bir dal olduğunu zorladığını varsayın. Her $q \le p$ koşulunun, aynı düzeyin farklı düğümlerini $\dot{b}$'nin içine zorlayan iki genişlemesi olduğunu gösterin. Sonra @exr:pcar-closed-antichain alıştırmasının fikrini kullanın.)
:::

::: exercise exr:pcar-sigma-stationary {level=2}
$\mathbb{P}$, $M$'de $\sigma$-kapalı olsun ve $S \in M$, $M$'de $\omega_1$'in durağan bir alt kümesi olsun. $S$'nin $M[G]$'de durağan olduğunu elemanter alt modeller kullanmadan gösterin. Bunun için $p$, $\dot{C}$'nin $\check{\omega}_1$ içinde bir club olduğunu zorlasın. $p$'nin altında azalan bir $(p_\alpha)_{\alpha < \omega_1}$ dizisi ve ordinallerden oluşan artan ve sürekli bir $(\gamma_\alpha)_{\alpha < \omega_1}$ dizisi kurun; öyle ki her $\alpha > 0$ limit ordinali için $p_\alpha \Vdash \check{\gamma}_\alpha \in \dot{C}$ olsun.
:::

::: exercise exr:pcar-chain-union {level=2}
$M$'nin ordinallerinin kümesi sayılabilir bir limit ordinaldir. $M$'nin, bu ordinalde kofinal olan $\delta_0 < \delta_1 < \dots$ kardinallerini seçin. $M_0 = M$ olsun ve $M_{n + 1} = M_n[G_n]$ olsun; burada $G_n$, $\operatorname{Fn}(\omega, \delta_n)$ üzerinde $M_n$ üzerine jeneriktir. $M$'nin hiçbir $M[H]$ jenerik genişlemesinin bütün $M_n$'lerin birleşimini içermediğini gösterin.
:::

::: exercise exr:pcar-no-amalgam {level=2}
$M$ üzerine öyle $c$ ve $d$ Cohen gerçek sayıları kurun ki, ZFC'nin $M$ ile aynı ordinallere sahip hiçbir geçişken $N$ modeli bunların her ikisini birden içermesin. ($z \subseteq \omega$, $\omega$'nın, tipi $M$'de olmayan en küçük ordinal olan bir iyi sıralamasını kodlasın. $c$, yerlerden oluşan bir blokta bir yoğun kümeyle kesişsin, bu sırada $d$ orada sıfır olsun; sonra rolleri değiştirin. Her bloğun sonunu işaretleyin ve $z$'nin sonraki basamağını oraya yazın.)
:::

::: exercise exr:pcar-cohen-knaster {level=2}
1. Bir $C$ koşullar kümesinin her sonlu alt kümesinin ortak bir genişlemesi varsa $C$'ye *merkezlenmiş* denir. Sayılabilir sayıda merkezlenmiş kümenin birleşimi olan bir kısmi sıralı kümenin Knaster özelliğine sahip olduğunu gösterin.
2. $\operatorname{Fn}(\omega, 2)$'nin Knaster özelliğine sahip olduğunu bu yolla gösterin.
3. $\operatorname{Fn}(2^\omega, 2)$'nin bu özelliğe sahip olduğunu aynı yolla, Δ-sistemi lemması olmadan gösterin. ($2^\omega$'nın sonlu sayıda farklı noktasının ikişer ikişer ayrık $N_s$ komşulukları vardır; burada $N_s$, $s$ ile başlayan $x$'lerin kümesidir.)
:::

::: exercise exr:pcar-collapse-cohen {level=2}
$G$, $\operatorname{Fn}(\omega, \omega_1)^M$ üzerinde $M$ üzerine jenerik olsun ve $g = \bigcup G$ olsun. Her $\alpha < \omega_1^M$ ordinali, $k < \omega$ olmak üzere $\omega \cdot \xi + k$ biçimindedir. $\alpha = g(n)$ için bu $k$ çiftse $c(n) = 0$, tekse $c(n) = 1$ olsun. $c$'nin $M$ üzerine bir Cohen gerçek sayısı olduğunu gösterin. $M[c] = M[G]$ midir?
:::

::: exercise exr:pcar-levy-homogeneous {level=2}
$\kappa$ düzenli bir sonsuz kardinal ve $\theta > \kappa$ olsun. $\operatorname{Col}(\kappa, {<}\theta)$'nın zayıf homojen olduğunu gösterin (@def:fpos-homogeneous). (Sütunların yerini değiştirin.)
:::

::: exercise exr:pcar-least-theta {level=3 source=erdostarski1943}
$\mathbb{P}$ bir kısmi sıralı küme olsun ve $s(\mathbb{P})$, hiçbir antizincirin büyüklüğü $\theta$ olmayacak şekildeki en küçük $\theta$ kardinali olsun. $s(\mathbb{P})$'nin sonsuz olduğunu varsayın. Bunun düzenli ve sayılamaz olduğunu gösteriyoruz. $p \in \mathbb{P}$ için $s(p)$, bütün $q \le p$ koşullarının kısmi sıralı kümesi için aynı sayı olsun. Bütün $q \le p$ için $s(q) = s(p)$ ise $p$'ye *kararlı* deyin.

1. Kararlı koşulların yoğun olduğunu gösterin. $W$, kararlı koşullardan oluşan bir maksimal antizincir olsun.
2. $s = s(\mathbb{P})$ tekil ya da $\omega$ olsun. Bir $p \in W$ için $s(p) = s$ olduğunu varsayın. $p$'nin altında $s$ büyüklüğünde bir antizincir kurun.
3. Bütün $p \in W$ için $s(p) < s$ olduğunu varsayın. $s = \omega$ ise bir çelişki bulun. $s$ tekilse, bu sayıların supremumunun $s$ olduğunu gösterin ve yine $s$ büyüklüğünde bir antizincir kurun.
:::

::: exercise exr:pcar-shooting-complement {level=3}
$S \in M$, $S$ ve $\omega_1 \setminus S$ kümeleri $M$'de durağan olacak şekilde verilsin ve $G$, $\mathbb{C}_S^M$ üzerinde $M$ üzerine jenerik olsun.

1. $X$, $\mathbb{P} = \mathbb{C}_S$ için @def:pcar-proper içindeki gibi olsun ve $\delta_X \notin S$ olsun. $X$'in ana koşulu olmadığını doğrudan gösterin.
2. $M$'nin her durağan $S' \subseteq S$ kümesinin $M[G]$'de durağan olduğunu gösterin.
3. $S' \subseteq \omega_1$ olan bir $S' \in M$ kümesinin $M[G]$'de ancak ve ancak $S' \cap S$, $M$'de durağan ise durağan olduğu sonucuna varın.
:::

::: exercise exr:pcar-sigma-size {level=3}
CH'yi varsayın. $\mathbb{P}$, büyüklüğü $\aleph_1$ olan atomsuz ve $\sigma$-kapalı bir kısmi sıralı küme olsun. $\operatorname{RO}(\mathbb{P})$'nin $\operatorname{RO}(\operatorname{Fn}(\omega_1, 2, \omega_1))$ ile izomorf olduğunu gösterin. ($\mathbb{T}$, $\beta$'dan $\omega_1$'e giden bütün fonksiyonların kümesi olsun; burada $\beta < \omega_1$, $0$ ya da bir ardıl ordinaldir ve daha uzun fonksiyonlar daha güçlüdür. Bir $i: \mathbb{T} \to \mathbb{P}$ yoğun gömmesi kurun. $\mathbb{P} = \{p_\alpha : \alpha < \omega_1\}$ olsun ve $\operatorname{dom}(s) = \alpha + 1$ olan her $i(s)$'nin $p_\alpha$'nın altında olmasına ya da onunla bağdaşmamasına dikkat edin.) CH nerede gereklidir?
:::

::: exercise exr:pcar-not-proper {level=4 source=fengjech1998}
Bu alıştırma, $\omega_1$'in hiçbir durağan alt kümesini yok etmeyen ve has olmayan bir kısmi sıralı küme verir. $T$ ve $T'$, $\{\delta < \omega_2 : \operatorname{cf} \delta = \omega\}$ kümesinin ayrık durağan alt kümeleri olsun; böyle kümeler [@jech2003, Bölüm 8] gereğince vardır. $\mathbb{P}$, en büyük elemanı olan bütün sayılabilir kapalı $c \subseteq T$ kümelerinin, $\emptyset$ ile birlikte, kümesi olsun ve uç genişleme ile sıralansın.

1. Her $\beta < \omega_2$ için $\{c : \max c > \beta\}$ kümesinin yoğun olduğunu gösterin.
2. $\theta$ büyük olsun. Büyüklüğü $\aleph_1$ olan ve $T, \mathbb{P} \in N$, $\omega_1 \subseteq N$ ve $\delta = N \cap \omega_2 \in T'$ koşullarını sağlayan bir $N \preccurlyeq H(\theta)$ olduğunu gösterin. $T, \mathbb{P} \in X$ ve $\sup(X \cap \omega_2) = \delta$ olan sayılabilir bir $X \preccurlyeq N$ alın. $X$'in ana koşulu olmadığını gösterin.
3. $S \subseteq \omega_1$ durağan olsun ve $p$, $\dot{C}$'nin $\check{\omega}_1$ içinde bir club olduğunu zorlasın. $N$'yi madde 2'deki gibi alın, ama $\delta \in T$ olsun ve $p$ ile $\dot{C}$'nin yeterli bir kısmı $N$'de olsun. $N$'yi, $\xi < \omega_1$ ve $\sup(X_0 \cap \omega_2) = \delta$ olmak üzere, sayılabilir $X_\xi \preccurlyeq N$ modellerinin artan ve sürekli bir zincirinin birleşimi olarak yazın. $X_\xi \cap \omega_1 = \xi$ olan bir $\xi \in S$ bulun ve bu $X_\xi$ için bir ana koşul kurun.
4. $\mathbb{P}$'nin $\omega_1$'i ve $\omega_1$'in bütün durağan alt kümelerini koruduğu ve has olmadığı sonucuna varın.
:::

::: exercise exr:pcar-seven {level=2 compute=true}
$\mathcal{F}$, $\{0, \dots, 6\}$ kümesinin üç elemanlı 35 alt kümesinin hepsinden oluşan aile olsun. Kökün olanaklı her büyüklüğü için $\mathcal{F}$ içindeki en büyük Δ-sistemini önce elle, sonra bir programla bulun. @alg:pcar-delta en büyüğünü bulur mu?
:::

::: exercise exr:pcar-lean {level=2 lean=true}
$\theta = \omega_1$ ve sayılabilir bir $\alpha$ ordinali için, @thm:pcar-cc ispatındaki $U$ kümesi sayılabilir sayıda sayılabilir kümenin birleşimidir. Böyle bir $U \subseteq \omega_1$ kümesinin $\omega_1$'de bir üst sınırı olduğunu Mathlib ile Lean'de ispatlayın. Mathlib, $\omega_1$ ordinali için `Ordinal.omega 1` yazar.
:::

## Konuşalım

- İki arkadaş anlaşamıyor. Biri şöyle diyor: “Çökertmeden sonra $\omega_2^M$ gerçek $\omega_1$'dir.” Öbürü ise $M$ sayılabilir olduğu için $\omega_1^M$'nin hiçbir zaman sayılamaz olmadığını söylüyor. Onlara ne söylerdiniz?
- *Öğretin.* Zincir koşullarının neden büyük kardinalleri, kapalılığın ise neden küçük kardinalleri koruduğunu @fig:pcar-spectrum içindeki iki satırla açıklayın.
- Bir zincir koşulu neden yalnızca kısmi sıralı küme hakkında değil de bir model ile bir kısmi sıralı kümeden oluşan ikili hakkında bir önermedir?
- Proje: kısmi fonksiyonlardan oluşan üç kısmi sıralı küme seçin ve her biri için $M$'nin kardinallerinin satırını, boşluğu ve $M[G]$'deki adları çizin; bunu önce GCH altında, sonra $2^{\aleph_0} = \aleph_5$ için yapın.
