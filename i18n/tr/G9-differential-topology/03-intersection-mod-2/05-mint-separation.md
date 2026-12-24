---
title: İçerisi ve dışarısı
source: content/G9-differential-topology/03-intersection-mod-2/05-mint-separation.md
source_hash: "dc25c252"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir nokta kapalı bir eğrinin içinde midir? Düzlemde bir ışın boyunca sonsuza yürür ve geçişleri sayarsınız. Aynı sayım $\mathbb{R}^{n+1}$ içindeki bir hiperyüzey için de işe yarar. Genel bir manifoldda yürünecek bir sonsuz yoktur, ama hiperyüzeyi bir kez geçen bir ilmek soruyu karara bağlar.

## Mod 2 dolanım sayısı

::: definition def:mint-winding-number (Mod 2 dolanım sayısı) {lean="none: Mathlib has no degree of a smooth map"}
$X$, boyutu $n \geq 1$ olan, sınırı olmayan kompakt bir manifold, $f \colon X \to \mathbb{R}^{n+1}$ sürekli ve $\mathbf{y} \notin f(X)$ olsun. $f$'nin $\mathbf{y}$ etrafındaki **mod 2 dolanım sayısı** (winding number modulo 2) şudur:
$$ W_2(f, \mathbf{y}) = \deg_2 u , \qquad u \colon X \to S^n , \quad u(x) = \frac{f(x) - \mathbf{y}}{|f(x) - \mathbf{y}|} . $$ {#eq:mint-winding}
:::

Gömülü kompakt bir hiperyüzey için bu, G4'teki sayıdır, @eq:stk-winding.

::: proposition prop:mint-winding (Saymanın üç yolu) {lean="none: Mathlib has no degree of a smooth map"}
$f$ ve $\mathbf{y}$, @def:mint-winding-number içindeki gibi olsun.

1. $W_2(f, \mathbf{y})$ sayısı, $\mathbf{y}$ noktası $\mathbb{R}^{n+1} \setminus f(X)$ kümesinin bir bileşeninde kaldıkça sabittir. Sınırlı olmayan bileşende $0$'dır.
2. $f$ pürüzsüz olsun. Hemen her $\mathbf{v} \in S^n$ için $R = \{\mathbf{y} + s\mathbf{v} : s > 0\}$ ışını $f$'ye transversaldir ve $W_2(f, \mathbf{y}) \equiv \# f^{-1}(R)$ olur.
3. $W$ kompakt olmak üzere $X = \partial W$ olsun, $F \colon W \to \mathbb{R}^{n+1}$ pürüzsüz ve $F|_X = f$ olsun, $\mathbf{y}$ de $F$'nin bir regüler değeri olsun. O zaman $W_2(f, \mathbf{y}) \equiv \# F^{-1}(\mathbf{y})$ olur.
:::

::: proof
1. Tümleyendeki $\mathbf{y}$ noktalarından oluşan bir yol, $u$'nun bir homotopisini verir. $|\mathbf{y}| > \max |f|$ ise $f(x) - \mathbf{y}$ vektörünün $\mathbf{y}$ ile çarpımı negatiftir. Bu yüzden $u$ örten değildir ve derecesi $0$'dır.

2. Sard teoremi gereğince hemen her $\mathbf{v}$, $u$'nun bir regüler değeridir. $u(x) = \mathbf{v}$ eşitliği ancak ve ancak $f(x) \in R$ ise sağlanır. $\mathbf{z} \mapsto (\mathbf{z} - \mathbf{y})/|\mathbf{z} - \mathbf{y}|$ dönüşümünün türevinin çekirdeği $R$ üzerinde $\mathbb{R}\mathbf{v}$'dir. Bu yüzden $u$, ancak ve ancak $df_x$'in görüntüsü ile $\mathbb{R}\mathbf{v}$ birlikte $\mathbb{R}^{n+1}$ uzayını geriyorsa $x$'te regülerdir.

3. $F^{-1}(\mathbf{y})$ kümesi sonludur ve $X$ ile kesişmez. $\mathbf{y}$ etrafındaki küçük bir kapalı $D$ yuvarı için ters görüntü, $W$'nin iç noktalarından oluşan ve her nokta için bir tane olan ayrık $D_1, \dots, D_k$ kümelerinden oluşur ve $F$ her $D_j$'yi $D$ üzerine difeomorfik olarak gönderir. $W'$, $W$'den $D_j$ kümelerinin içleri çıkarılınca kalan küme olsun. $W'$ üzerinde $(F - \mathbf{y})/|F - \mathbf{y}|$ yönü tanımlıdır, bu yüzden @thm:mint-boundary gereğince bu yönün $\partial W'$ sınırına kısıtlamasının derecesi $0$'dır. Sınır, derecesi $W_2(f, \mathbf{y})$ olan $X$'ten ve $k$ tane $\partial D_j$ küresinden oluşur. Her küre üzerinde yön, $S^n$ üzerine bir difeomorfizmadır ve derecesi $1$'dir. Bu yüzden $W_2(f, \mathbf{y}) + k$ çifttir.
:::

Nokta, $f$'nin birebir olduğu bir yerde $f(X)$'in pürüzsüz bir yaprağının içinden geçerse sayı $1$ değişir, çünkü yol boyunca giden bir ışın bir geçiş kaybeder. @fig:mint-winding içinde bu, bölgelerin iki renkle bir boyanmasını verir; öyle ki ortak bir kenarı olan bölgelerin renkleri farklıdır.

::: figure fig:mint-winding {fig=g9-mint-winding width=0.7}
Kendisiyle kesişmeleri olan kapalı bir eğri. $W_2$ sayısı boyalı bölgelerde $1$, ötekilerde $0$'dır. $\mathbf{y}$'den çıkan ışın eğriyi üç kez geçer ve $\mathbf{y}$ boyalı bir bölgededir. $\mathbf{z}$'den çıkan ışın eğriyi iki kez geçer.
:::

## Basit bağlantılı manifoldlarda hiperyüzeyler

::: theorem thm:mint-separation (Hiperyüzeyler için ayırma teoremi) {lean="none: Mathlib has no separation theorem for hypersurfaces"}
$N$, sınırı olmayan basit bağlantılı bir manifold olsun. $S \subset N$, koboyutu $1$ olan, sınırı olmayan, boş olmayan, bağlantılı ve $N$'nin kapalı bir alt kümesi olan bir altmanifold olsun. O zaman:

1. $N \setminus S$ kümesinin tam olarak iki bileşeni vardır ve $S$ bunların her birinin sınırıdır;
2. $\nu_S$ normal demeti aşikârdır ve $S$ yönlendirilebilirdir.
:::

Bu teoreme **hiperyüzeyler için ayırma teoremi** (separation theorem for hypersurfaces) denir. $S$ uzayının kompakt olması gerekmez. Plan şudur: $S$'nin haritaları en çok iki bileşen olduğunu gösterir. Bir tek bileşen olsaydı bir ilmek $S$'yi bir kez geçebilirdi, bu da @lem:mint-constant ile çelişirdi.

::: proof
*En çok iki.* @thm:sie-slice-chart gereğince her $p \in S$ noktasının $N$ içinde öyle bir $U$ komşuluğu vardır ki $U \setminus S$ iki bağlantılı yarıdan oluşur. $U \cap S$ kümesinin her noktası her iki yarının da kapanışındadır. $C$, $N \setminus S$ kümesinin bir bileşeni, $\overline{C}$ de onun $N$ içindeki kapanışı olsun. $\overline{C} \cap S$ boş olsaydı $C$, bağlantılı $N$ içinde hem açık hem kapalı olurdu, bu da $S \neq \emptyset$ ile çelişirdi. $\overline{C} \cap S$ kümesi $S$ içinde kapalıdır. $S$ içinde açıktır da: bu kümenin bir $p$ noktasının yakınında $C$, $U$'nun bir yarısını içerir, dolayısıyla $U \cap S \subset \overline{C}$ olur. $S$ bağlantılı olduğundan $S \subset \overline{C}$ ve böylece $\overline{C} \setminus C = S$ olur. Şimdi bir $p \in S$ noktasını sabit tutalım. Her bileşen, bu noktanın $U$ komşuluğunun iki yarısından birini içerir, bu yüzden en çok iki bileşen vardır.

*En az iki.* $N \setminus S$ kümesinin bağlantılı olduğunu varsayalım. $p$'den geçen, $S$'ye transversal olan ve $S$ ile yalnızca $p$'de kesişen kısa bir yay alalım. Uçlarını $N \setminus S$ içindeki bir yolla birleştirelim. Bu, $S$ üzerinde bir tek noktası olan bir $f \colon S^1 \to N$ ilmeğidir. Bu noktanın yakınında $f$ pürüzsüzdür ve $S$'ye transversaldir. Bu yüzden $I_2(f, S) = 1$ olur. Ama $N$ basit bağlantılıdır, dolayısıyla $f$ sabit bir dönüşüme homotoptur ve @lem:mint-constant gereğince $I_2(f, S) = 0$ olur. Bu bir çelişkidir.

*Madde 2.* $N_+$ bileşenlerden biri olsun. Madde 1 gereğince her $U$'nun bir yarısı $N_+$ içindedir, öteki yarısı değildir. $N$ üzerinde bir metrik seçelim ve $\mathbf{n}(p)$, $S$'nin $p$'deki, $N_+$'nın içine bakan birim normal vektörü olsun. Bu vektör bir dilim haritasında $p$'ye pürüzsüz biçimde bağlıdır, bu yüzden $\nu_S$ doğru demetinin sıfırı olmayan bir kesitidir. $N$ manifoldu basit bağlantılı olduğu için yönlendirilebilirdir (@prop:pdual-orientation-cover). $N$'nin bir yönlendirmesini alalım ve $T_pS$'nin bir tabanına, $\mathbf{n}(p)$ ile bu taban birlikte $T_pN$'nin pozitif bir tabanını oluşturuyorsa pozitif diyelim. Bu, $S$'yi yönlendirir.
:::

Koşulların her biri gereklidir. Bir meridyen simidi ayırmaz. $(0, 1) \times \{0\}$ açık doğru parçası düzlemde kapalı değildir ve tümleyeni bağlantılıdır. İki paralel doğru bağlantılı değildir ve geriye üç parça bırakır.

@thm:stk-jordan-brouwer, $\mathbb{R}^n$ içindeki kompakt bir $S$ durumudur. Teorem, Jordan'ın ifade ettiği gibi [@jordan1887], düzlemdeki sürekli basit kapalı eğriler için de geçerlidir, ama o zaman transversallik yardımcı olmaz. Madde 2 gereğince, yönlendirilebilir olmayan kompakt bağlantılı bir yüzey $\mathbb{R}^3$'ün ya da $S^3$'ün bir altmanifoldu değildir. Özel olarak bu, $\mathbb{R}P^2$ ve Klein şişesi için geçerlidir.

::: check chk:mint-separation
1. Düzlemdeki kapalı bir eğri $\mathbf{0}$ etrafında iki kez dolanıyor, örneğin $S^1$ üzerinde $z \mapsto z^2$. $\mathbf{0}$'da $W_2$ kaçtır? $\mathbf{0}$, tümleyenin sınırlı olmayan bileşeninde midir?
2. $S^3$ içinde, bir $T \subset S^3$ simidini tam olarak bir kez ve transversal olarak geçen bir ilmek var mıdır?
3. $\mathbb{R}P^2$ içindeki bir $L$ doğrusu için ispatın hangi adımı geçersiz olur?
:::
