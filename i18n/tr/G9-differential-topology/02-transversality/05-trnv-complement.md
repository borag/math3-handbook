---
title: Genel konum iş başında
source: content/G9-differential-topology/02-transversality/05-trnv-complement.md
source_hash: "307580e7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzaydaki bir eğri bir ipliğin etrafından dolaşabilir ama bir duvarın etrafından dolaşamaz. Bir ilmeği geren bir zar bir noktadan kaçınabilir ama bir iplikten kaçınamaz. Bu kısım altmanifoldlar için bu tür olguları ispatlar. Sonra, yeterince yer olduğunda bir yüzeyin çift noktalarını ortadan kaldırır.

## Tümleyenler

::: proposition prop:trnv-complement (Altmanifoldların tümleyenleri) {lean="none: Mathlib has no transversality of maps to a submanifold"}
$M$ sınırı olmayan bağlantılı bir manifold, $Z \subseteq M$ koboyutu $k$ olan ve kapalı bir alt küme olan bir altmanifold ve $x_0 \in M \setminus Z$ olsun. $Z$ altmanifoldunun sonsuz sayıda bileşeni olabilir.

1. $k \geq 2$ ise $M \setminus Z$ bağlantılıdır ve içerme dönüşümü örten bir $\pi_1(M \setminus Z, x_0) \to \pi_1(M, x_0)$ homomorfizması verir.
2. $k \geq 3$ ise bu homomorfizma bir izomorfizmadır.
:::

::: proof
*Yollar.* $k \geq 2$ olsun ve $a \colon [0, 1] \to M$, $M \setminus Z$'nin iki noktası arasında bir yol olsun. $a_1(t) = a(h(3t - 1))$ yolu $a$'ya yol homotoptur ve $0$ yakınında ve $1$ yakınında sabittir, dolayısıyla orada pürüzsüzdür. $A = \{0, 1\}$ ile @thm:trnv-whitney-approximation gereğince, $a_1$'e yol homotop olan pürüzsüz bir $a_2$ yolu vardır. $C = \{0, 1\}$ kümesinin noktalarında $a_2$ dönüşümü ve onun sınır dönüşümü $Z$'ye değmez. Bu yüzden @thm:trnv-extension, $a_2$'ye yol homotop olan bir $a_3 \pitchfork Z$ yolu verir. $1 < k$ olduğundan $a_3$ yolu $Z$'ye değmez.

Bağlantılı bir manifold yol bağlantılıdır. Dolayısıyla $M \setminus Z$'nin herhangi iki noktası $M$ içinde bir yolla, sonra da $M \setminus Z$ içinde bir yolla birleştirilir. $x_0$'daki bir ilmek için sonuç, ilmeğin sınıfının $\pi_1(M \setminus Z, x_0)$'dan geldiğini söyler. Bu, birinci maddeyi ispatlar.

*Diskler.* $k \geq 3$ olsun ve $a$, $M \setminus Z$ içinde $x_0$'da bir ilmek olsun; bu ilmek $\pi_1(M, x_0)$ içinde aşikâr olsun. $M \setminus Z$ manifoldunda kullanılan ilk adım gereğince, $a$'yı pürüzsüz ve $0$ ile $1$ yakınında sabit alabiliriz. O zaman $\varphi(e^{2\pi i t}) = a(t)$ pürüzsüz bir $\varphi \colon S^1 \to M \setminus Z$ dönüşümüdür. $a$ aşikâr olduğundan $\varphi$, sürekli bir $u \colon D^2 \to M$ dönüşümüne genişler (@prop:htpy-nullhomotopic-extends). Şu dönüşüm
$$ u_1(x) = \begin{cases} u(2x) & \text{eğer } |x| \leq 1/2, \\ \varphi(x/|x|) & \text{eğer } |x| \geq 1/2 \end{cases} $$
$D^2$ üzerinde süreklidir ve $|x| > 1/2$ için pürüzsüzdür. $A = \{ |x| \geq 3/4 \}$ ile @thm:trnv-whitney-approximation gereğince, $S^1$ üzerinde $\varphi$'ye eşit olan pürüzsüz bir $u_2 \colon D^2 \to M$ vardır. $C = S^1$ üzerinde $u_2$ ve $\partial u_2$ dönüşümleri $Z$'ye değmez. Bu yüzden @thm:trnv-extension, $S^1$ üzerinde $u_3 = \varphi$ olacak şekilde bir $u_3 \pitchfork Z$ verir. $2 < k$ olduğundan $u_3$ dönüşümü $Z$'ye değmez. Dolayısıyla $\varphi$, bir $D^2 \to M \setminus Z$ dönüşümüne genişler. $a$ ilmeği, $D^2$ içindeki $t \mapsto e^{2\pi i t}$ ilmeğinin $u_3$ altındaki görüntüsüdür ve bu ilmek aşikârdır. O hâlde $a$, $\pi_1(M \setminus Z, x_0)$ içinde aşikârdır.
:::

Her iki sınır da keskindir. $\mathbb{R}^n$ içindeki bir $S^{n-1}$ küresinin koboyutu $1$'dir ve küre uzayın bağlantılılığını bozar. İkinci madde için $Z$, $S^3 = \mathbb{R}^3 \cup \{\infty\}$ içinde yuvarlak bir çember olsun; koboyutu $2$'dir. $\mathbb{R}^3$ içinde tümleyeninin grubu $\mathbb{Z}$'dir (@prop:svk-circle-complement). Bu uzay, $\infty$ noktası çıkarılmış $S^3 \setminus Z$'dir. Bir noktanın koboyutu $3$'tür, dolayısıyla ikinci madde gereğince $S^3 \setminus Z$'nin grubu da $\mathbb{Z}$'dir. Ama $\pi_1(S^3)$ aşikârdır (@prop:fgrp-sphere).

## Eğrilerin çift noktaları

$f \colon S^1 \to \mathbb{R}^n$ pürüzsüz olsun. Çift nokta, $f(x) = f(y)$ olan bir $x \neq y$ ikilisidir. $f$'yi küçük bir $L \colon \mathbb{R}^2 \to \mathbb{R}^n$ doğrusal dönüşümüyle, $x \in S^1 \subset \mathbb{R}^2$ için $f_L(x) = f(x) + Lx$ olacak şekilde değiştirelim. $x \neq y$ olan $(x, y)$ ikilileri boyutu $2$ olan bir manifold oluşturur; bu ikililer üzerinde $d(x, y, L) = f(x) - f(y) + L(x - y)$ dönüşümünü ele alalım. $x \neq y$ sabit tutulduğunda $L \mapsto L(x - y)$ dönüşümü $\mathbb{R}^n$ üzerine örtendir. Dolayısıyla $d$ bir batırmadır ve @prop:pou-parametric gereğince $d(\cdot, \cdot, L)$ dönüşümü hemen her $L$ için $\mathbf{0}$ regüler değerine sahiptir. $n \geq 3$ için bu, dönüşümün $\mathbf{0}$ değerini almadığı anlamına gelir, çünkü $2 < n$. Dolayısıyla $f_L$ birebirdir ve $\mathbb{R}^3$ içinde kesişen iki yay, @fig:trnv-double-point içindeki gibi, küçük bir değişiklikle ayrılabilir. $n = 2$ için çift noktalar yalıtılmış ikililerdir ve küçük bir değişiklik onları ortadan kaldırmaz. Örneğin $(\sin t, \sin 2t)$ sekiz eğrisi $\mathbf{0}$'dan $t = 0$ ve $t = \pi$ anlarında, $(1, 2)$ ve $(-1, 2)$ hız vektörleriyle geçer. Dolayısıyla $(x, y) \mapsto f(x) - f(y)$ dönüşümünün orada tersinir bir türevi vardır. Kapalı fonksiyon teoremi gereğince $f_L$'nin her küçük $L$ için yakında bir çift noktası vardır.

::: figure fig:trnv-double-point {fig=g9-trnv-double-point width=0.95}
$\mathbb{R}^3$ içinde iki resim. (a) Bir yüzeyin iki yaprağı bir eğri boyunca kesişir. Küçük bir değişiklik eğriyi hareket ettirir ama ortadan kaldırmaz, çünkü $2 + 2 > 3$. (b) Bir eğrinin iki yayı bir noktada buluşur. Yaylardan birinin kesikli çizilen küçük bir değişikliği onları ayırır, çünkü $1 + 1 < 3$.
:::

Boyutu $s$ olan bir manifoldun nokta ikililerinin boyutu $2s$'dir. $\mathbb{R}^3$ içindeki yüzeyler için çift noktalar eğriler oluşturur, boyut $4$'te ise yalıtılmıştır. Boyut $5$'ten itibaren ortadan kalkarlar.

## Yüzeyler gömülü hâle gelir

::: proposition prop:trnv-discs (Boyut 5 veya daha fazlasında yüzeyler) {lean="none: Mathlib has no transversality of maps to a submanifold"}
$S$ sınırı olan veya olmayan kompakt bir yüzey, $N$ sınırı olmayan, boyutu $n \geq 5$ olan bir manifold ve $f \colon S \to N$ sürekli olsun. $f$'nin, $\partial S$'nin açık bir $V$ komşuluğu üzerinde pürüzsüz birebir bir daldırma olduğunu varsayalım. $\delta > 0$ olsun. O zaman $f$, pürüzsüz bir $g$ gömmesine, $\partial S$'nin bir komşuluğu üzerinde sabit olan ve $f$'ye $\delta$'dan yakın kalan bir homotopiyle homotoptur.

Ayrıca $Z_1, \dots, Z_r$, $N$'nin koboyutu en az $3$ olan altmanifoldları olsun ve $f(V \setminus \partial S)$'nin bunlara değmediğini varsayalım. O zaman $g$'yi, $g(S \setminus \partial S)$ de bunlara değmeyecek şekilde seçebiliriz.
:::

Bölüm 9'un ikinci kısma ihtiyacı vardır. Orada $S$, sınırı önceden verilmiş altmanifoldların üzerinde bulunan bir disktir ve diskin geri kalanı onlardan uzak durmalıdır.

::: proof
*Plan.* $f$'yi, iki farklı noktayı birbirinden bağımsız hareket ettirebilen ve her noktadaki teğet düzlemi döndürebilen bir aileyle iteriz. $S$'nin birim teğet vektörleri boyutu $3$ olan bir küme, nokta ikilileri ise boyutu $4$ olan bir küme oluşturur. Her iki sayı da $5$'ten küçüktür.

*Hazırlık.* $A$ kümesi olarak $\partial S$'nin $V$ içindeki kapalı bir komşuluğu ve $\delta/2$ ile @thm:trnv-whitney-approximation gereğince, bir ilk homotopi $f$'yi pürüzsüz yapar. $V$'yi, $f$ orada değişmemiş olacak şekilde küçültürüz. $\gamma \colon S \to [0, 1]$ pürüzsüz, $\partial S$'nin bir komşuluğu üzerinde $0$ ve $S \setminus V$ üzerinde $1$ olsun. $j \colon S \to \mathbb{R}^q$ birebir bir daldırma olsun. @eq:pou-compact-embedding ile verilen dönüşüm, sınırı olan bir yüzey için de böyle bir daldırmadır. Parametreler, $\mathbb{R}^q$'dan $\mathbb{R}^K$'ye giden ve $S$ üzerinde $|\sigma(j(x))| < 1$ koşulunu sağlayan $\sigma(\mathbf{u}) = \mathbf{a} + L\mathbf{u}$ afin dönüşümleridir. Bunlar bir vektör uzayının açık bir $\Pi$ kümesini oluşturur. $\rho$ ve $\eta$, yeni $f$ ve $\delta/2$ için @eq:trnv-family içindeki gibi olmak üzere, şöyle tanımlayalım:
$$ f_\sigma(x) = \rho\bigl( f(x) + \eta(x) \gamma(x)^2 \sigma(j(x)) \bigr) . $$ {#eq:trnv-affine-family}
$S' = \{ x \in S : \gamma(x) > 0 \}$ olsun; bu, sınır noktası içermeyen açık bir kümedir. $x \notin S'$ için $x \in V$, $f_\sigma(x) = f(x)$ ve $d(f_\sigma)_x = df_x$ olur, çünkü $\gamma^2$'nin $x$'teki türevi $0$'dır.

*Daldırma.* $T$, $dj_x(v)$'nin uzunluğuna göre $x \in S'$, $v \in T_xS$ ve $|v| = 1$ olan $(x, v)$ ikililerinin manifoldu olsun. Boyutu $3$'tür. $(x, v, \sigma)$'yı $d(f_\sigma)_x(v)$'ye gönderen $T \times \Pi \to TN$ dönüşümünü ele alalım. Bu vektörün bir $(x, v, \sigma)$'da $0$ olduğunu varsayalım ve $y = f_\sigma(x)$ olsun. $\sigma$'yı, $\tau(j(x)) = \mathbf{0}$ olan ve doğrusal kısmı $\Lambda$ olan bir $\tau$ afin dönüşümüyle değiştirelim. O zaman $f_\sigma(x)$ değişmez ve $d\rho$'yu aldığımız nokta aynı kalır. $\eta \gamma^2$'nin türevini içeren terimin $\tau(j(x)) = \mathbf{0}$ çarpanı vardır. Dolayısıyla $d(f_\sigma)_x(v)$'deki değişim $\eta(x) \gamma(x)^2 \, d\rho( \Lambda \, dj_x(v) )$ kadardır. $dj_x(v) \neq \mathbf{0}$ olduğundan ve $d\rho$, $T_yN$ üzerine örten olduğundan bu değişimler $T_yN$'yi doldurur. Dolayısıyla diferansiyelin görüntüsü, $TN$'nin $T_yN$ lifi boyunca bütün vektörleri içerir. Bunlar, sıfır kesitinin teğet uzayıyla birlikte $TN$'nin teğet uzayını gerer. Bu yüzden dönüşüm, $TN$ içindeki koboyutu $n$ olan sıfır kesitine transversaldir. @prop:pou-parametric gereğince, hemen her $\sigma$ için $T \to TN$ dönüşümü sıfır kesitine transversaldir. $3 < n$ olduğundan ona değmez. Dolayısıyla $f_\sigma$, $S'$ üzerinde bir daldırmadır; $S$'nin geri kalanında da daldırmadır, çünkü $f$ öyledir.

*Birebirlik.* $Q$, $S$'nin farklı noktalarından oluşan ve $x \in S'$ olan $(x, y)$ ikililerinin kümesi olsun. Bunun $y \notin \partial S$ olan $Q_1$ parçası boyutu $4$ olan bir manifold, $y \in \partial S$ olan $Q_2$ parçası ise boyutu $3$ olan bir manifolddur. $(x, y, \sigma) \mapsto (f_\sigma(x), f_\sigma(y))$ dönüşümünün, $N \times N$'nin $\Delta$ köşegenine $Q_1 \times \Pi$ üzerinde ve $Q_2 \times \Pi$ üzerinde transversal olduğunu gösterelim. $f_\sigma(x) = f_\sigma(y) = w$ olsun. $j(x) \neq j(y)$ olduğundan, $\tau(j(y)) = \mathbf{0}$ olan ve $j(x)$'te verilen herhangi bir değeri alan bir $\tau$ afin dönüşümü vardır. $\sigma$'yı böyle dönüşümlerle değiştirmek $f_\sigma(y)$'yi korur ve $f_\sigma(x)$'i $T_wN$'nin her yönünde hareket ettirir. Dolayısıyla diferansiyelin görüntüsü $T_wN \times \{\mathbf{0}\}$'ı içerir; bu da $T\Delta$ ile birlikte $T_wN \times T_wN$'yi gerer. $\Delta$'nın koboyutu $n > 4$'tür. Dolayısıyla hemen her $\sigma$ için $Q$ içinde $f_\sigma(x) = f_\sigma(y)$ olan hiçbir ikili yoktur. $S'$ dışındaki iki nokta için $f_\sigma = f$ olur ve her iki nokta da $f$'nin birebir olduğu $V$ içindedir.

*Son.* $S' \times \Pi$ üzerinde $(x, \sigma) \mapsto f_\sigma(x)$ dönüşümü bir batırmadır. Dolayısıyla hemen her $\sigma$ için $S'$ üzerinde her $Z_i$'ye transversaldir ve $2 < 3$ olduğundan $Z_i$'ye değmez. $S \setminus S'$'nin $\partial S$ üzerinde olmayan noktaları $V \setminus \partial S$ içindedir ve $f$ orada $Z_i$'ye değmez. Bütün koşullar için uygun olan bir $\sigma$ seçelim ve $g = f_\sigma$ olsun. $S$ kompakt olduğundan birebir $g$ daldırması görüntüsü üzerine bir homeomorfizmadır, dolayısıyla bir gömmedir. G4 bunu sınırı olmayan manifoldlar için ifade eder (@thm:sie-proper-embedding) ve ispat burada da aynıdır. Homotopi önce hazırlıktaki homotopi, sonra $f_{h(t)\sigma}$'dır. Her parça noktaları $\delta/2$'den az hareket ettirir.
:::

İspat, $n \geq 2s + 1$ ise ve her $Z_i$'nin koboyutu $s$'den büyükse, herhangi bir $s$ boyutundaki kompakt bir $S$ için işler. $n = 4$ için bir yüzeyin yalıtılmış çift noktaları olan bir daldırmasını yine verir, sonra orada durur. Bölüm 9, güçlü varsayımlar altında çift noktaları ikişer ikişer ortadan kaldırır.

::: check chk:trnv-complement
1. $L$, $\mathbb{R}^n$ içinde bir doğru olsun. Hangi $n$ için $\mathbb{R}^n \setminus L$ bağlantılıdır? Hangi $n$ için basit bağlantılıdır?
2. @prop:trnv-complement ispatı, $Z$'nin kapalı olduğunu nerede kullanır?
3. @prop:trnv-discs ispatında, $\sigma = \mathbf{a}$ ötelemeleri iki noktayı ayırmak için neden yeterli değildir?
:::
