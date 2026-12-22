---
title: Çevrimler ve havzalar
source: content/N10-dynamical-systems/13-julia-sets/03-jul-basins.md
source_hash: "8e59416f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f$'nin bir periyodik noktası (@def:orb-periodic-point), bir $n \ge 1$ için $f^n(z_0) = z_0$ olan bir $z_0$ noktasıdır ve periyodu bu koşulu sağlayan en küçük $n$ sayısıdır. Bu noktanın $z_j = f^j(z_0)$ olmak üzere $z_0, z_1, \ldots, z_{n-1}$ yörüngesi, periyodu $n$ olan bir çevrimdir. Zincir kuralı, @prop:orb-cycle-derivative önermesinin karmaşık biçimini verir:
$$ \lambda = (f^n)'(z_0) = \prod_{j=0}^{n-1} f'(z_j) = 2^n z_0 z_1 \cdots z_{n-1} , $$ {#eq:jul-multiplier}
ve bu çarpım çevrimin her noktası için aynıdır. $\lambda$ sayısına çevrimin çarpanı denir. $|\lambda| < 1$ ise çevrime çeken, $\lambda = 0$ ise süperçeken, $|\lambda| > 1$ ise iten, $|\lambda| = 1$ ise nötr çevrim denir. @eq:jul-multiplier eşitliğinden, bir çevrim ancak ve ancak $0$ kritik noktası çevrimin üzerindeyse süperçekendir.

## Yerel resim

Doğru üzerindeki tahminlerin aynıları (@thm:orb-attracting, @prop:orb-repelling) $\mathbb{C}$ içinde de geçerlidir, yalnız Taylor açılımının yerine bir polinom kullanılır. $g = f^n$ ve $g(z_0) = z_0$ olsun. $g(z) - z_0$, $z_0$ noktasında sıfır olan ve orada türevi $\lambda$ olan bir polinom olduğundan, bir $q$ polinomu için şu eşitlik sağlanır:
$$ g(z) - z_0 = \lambda (z - z_0) + (z - z_0)^2 q(z) $$ {#eq:jul-local}
$Q$, $|z - z_0| \le 1$ diskinde $|q|$ için bir üst sınır olsun ve $0 < r \le 1$ alalım.

- $|\lambda| < 1$ ise $|\lambda| < k < 1$ olacak şekilde bir $k$ ve $|\lambda| + rQ \le k$ olacak şekilde bir $r$ seçin. $|z - z_0| \le r$ için @eq:jul-local eşitliğinden $|g(z) - z_0| \le k|z - z_0|$ bulunur. Böylece disk kendi içine gönderilir ve $g^m(z) \to z_0$ olur, yakınsama hızı $k^m$'dir.
- $|\lambda| > 1$ ise $1 < k < |\lambda|$ olacak şekilde bir $k$ ve $|\lambda| - rQ \ge k$ olacak şekilde bir $r$ seçin. O zaman $|z - z_0| \le r$ için $|g(z) - z_0| \ge k|z - z_0|$ olur. Diskteki her $z \ne z_0$ noktası, $g$ yinelenirken diskten çıkar. Çünkü nokta diskte kaldıkça $z_0$'a uzaklığı her adımda en az $k$ katına çıkar.

$|\lambda| = 1$ ise @eq:jul-local hiçbir şeyi belirlemez ve davranış $q$'ya bağlıdır. En basit durum, çarpanı $1$ olan $\frac12$ sabit noktasıyla $c = 1/4$ durumudur. Gerçek sayı doğrusunda $y = \frac12 - x$ için $y \mapsto y - y^2$ olur. Bu yüzden $0$'ın yörüngesi $\frac12$'ye doğru yükselir, ama yavaş yükselir. Go paketi $n = 10, 100, 10^3, 10^4$ için $n(\frac12 - f^n(0)) = 0.6945$, $0.9396$, $0.9914$ ve $0.9989$ değerlerini verir. Demek ki uzaklık $k^n$ gibi değil, $1/n$ gibi azalır. $c = -3/4$ için $-\frac12$ sabit noktasının çarpanı $-1$'dir. $z = -\frac12 + y$ ile dönüşüm $y \mapsto -y + y^2$ olur ve iki adım $y \mapsto y - 2y^3 + y^4$ verir. Böylece $0$'ın yörüngesi bir yandan öbür yana sıçrar ve daha da yavaş yaklaşır. Go paketi $n = 10^3, 10^4, 10^5$ için $\sqrt{2n}\,|f^n(0) + \frac12| = 1.0052$, $1.0028$ ve $1.0010$ değerlerini verir. İki yavaş yaklaşma da @pit:jul-slow içinde yeniden karşımıza çıkar.

Çeken bir çevrimin çekim havzası, yörüngesi çevrime yakınsayan $z$ noktalarının kümesidir. Yani $m \to \infty$ iken $\min_j |f^m(z) - z_j| \to 0$ olur.

Bir çevrimin havzası açıktır. $f^m(z)$, $z_j$ merkezli, $r$ yarıçaplı ve üzerinde $f^n$'nin büzdüğü açık diskte yer alıyorsa, $f^m$ sürekli olduğundan $z$'ye yakın her $w$ için $f^m(w)$ de bu diskte yer alır. Havzadaki yörüngeler sınırlıdır, bu yüzden açık bir havza $K_c$ içinde ve dolayısıyla $\operatorname{int} K_c$ içinde yer alır. Özellikle, çeken bir çevrim $J_c$ ile hiçbir zaman kesişmez.

$\infty$ noktası da çeker. @thm:jul-escape gereğince $K_c$ dışındaki her yörünge $\infty$'a ıraksar, bu yüzden sonsuzun havzası şu kümedir:
$$ A(\infty) = \{ z : f^n(z) \to \infty \} = \mathbb{C} \setminus K_c . $$
Bu küme açıktır ve $D_R$ dışındaki her şeyi içerir. Bir kümenin ve tümleyeninin sınırı aynı olduğundan şu eşitlik geçerlidir:
$$ J_c = \partial K_c = \partial A(\infty) . $$ {#eq:jul-boundary}
$c = 0$ için süperçeken $0$ sabit noktasının havzası açık birim disktir, $A(\infty)$ ise $|z| > 1$ kümesidir ve ortak sınırları $J_0$ çemberidir. Genel olarak $J_c$, kaçan yörüngeleri sınırlı yörüngelerden ayırır. $J_c$'nin her noktası hem kaçan noktaların hem de yörüngesi sonsuza dek sınırlı kalan noktaların bir limitidir.

## Bazilika ve tavşan

$c = -1$ için kritik yörünge $0, -1, 0, -1, \ldots$ dizisidir. Bu, $\lambda = 4 \cdot 0 \cdot (-1) = 0$ olan, periyodu $2$ olan bir çevrimdir ve süperçekendir. Sabit noktalar $z^2 - z - 1 = 0$ denkleminin çözümleridir. Bunlar $(1 \mp \sqrt5)/2$ noktalarıdır, çarpanları $1 \mp \sqrt5$ olup modülleri $1.2361$ ve $3.2361$'dir, yani ikisi de iter. @fig:jul-basilica içindeki resim, bazilika denen dolu Julia kümesini gösterir. İç kısmı açık bölgelerden oluşan bir zincirdir ve her bölgedeki yörüngeler çevrime yakınsar.

::: figure fig:jul-basilica {fig=n10-jul-basilica panels=1 width=0.9}
$K_{-1}$ bazilikası, yani $|f^{40}(z)| = 2$ eğrisinin içi. Dolu noktalar: $0 \to -1 \to 0$ süperçeken çevrimi. Boş noktalar: $J_{-1}$ içinde yer alan $(1 \mp \sqrt5)/2$ iten sabit noktaları.
:::

Periyot $3$ için $f^3(0) = 0$ olmasını isteriz. $0$'ın yörüngesi $c$, $c^2 + c$, $(c^2 + c)^2 + c$ noktalarıdır ve şu eşitlik vardır:
$$ (c^2 + c)^2 + c = c\,(c^3 + 2c^2 + c + 1) . $$
$c = 0$ kökü bir sabit nokta verir. Üçüncü dereceden polinomun tek bir gerçek kökü ve birbirinin eşleniği iki karmaşık kökü vardır. Go paketi bunları Newton yöntemiyle $c = -0.1226 \pm 0.7449 i$ ve $c = -1.7549$ olarak bulur. İlk ikisi tavşanlardır, üçüncüsü ise @sec:jul-mandelbrot kısmında gerçek sayı doğrusu üzerinde karşılaşacağımız uçaktır.

@fig:jul-rabbit içindeki resim, $\operatorname{Im} c > 0$ olan tavşanı gösterir. $0 \to c \to c^2 + c \to 0$ çevrimi süperçekendir ve baş ile iki kulak olmak üzere üç açık bölge şu sabit noktada buluşur:
$$ \alpha = \tfrac12 - \sqrt{\tfrac14 - c} = -0.276338 + 0.479728 i . $$
Çarpanı $2\alpha$'nın modülü $1.107251$'dir, yani $\alpha$ iter, argümanı ise bir turun $0.333176$ kadarıdır. $\alpha$ yakınında dönüşüm biraz genişlerken yaklaşık bir turun üçte biri kadar döner ve üç bölgenin her birini bir sonrakine taşır. Öbür sabit nokta $\beta = \frac12 + \sqrt{\frac14 - c}$ noktasının çarpanının modülü $2.727033$'tür.

::: figure fig:jul-rabbit {fig=n10-jul-rabbit panels=1 width=0.9}
Douady tavşanı: $f^3(0) = 0$ olan $c = -0.1226 + 0.7449 i$ için $K_c$. Dolu noktalar: süperçeken çevrim. Boş noktalar: üç parçanın buluştuğu $\alpha$ ve sağdaki uçta yer alan $\beta$ iten sabit noktaları. $0.2 - 0.1 i$ noktasının yörüngesi çevrimin etrafında dolanır ve ona yaklaşır.
:::

İki resimde de kritik nokta çeken çevrimin üzerindedir. $c$ biraz değişirse çevrim kalır ama artık süperçeken olmaz. $c = -11/10$ için periyodu $2$ olan noktalar, @sec:jul-mandelbrot kısmında gösterildiği gibi, $z^2 + z + c + 1 = z^2 + z - \frac1{10}$ polinomunun kökleridir. Köklerin çarpımı $-\frac1{10}$'dur, bu yüzden çarpan $4 \cdot (-\frac1{10}) = -\frac25$ olur. Çevrim çeker ve $0$ artık onun üzerinde değildir, ama $0$'ın yörüngesi yine de ona yakınsar. Bu bir rastlantı değildir.

::: remark rem:jul-one-cycle (Fatou)
$f_c$'nin çeken bir çevrimi varsa $0$'ın yörüngesi ona yakınsar. Dolayısıyla $f_c$'nin en çok bir çeken çevrimi vardır, çünkü $0$'ın yörüngesi iki çevrime birden yakınsayamaz. Bunu Fatou ispatlamıştır ve bölümün son kısmı onun ispatını verir [@fatou1919]. Bu, @cor:logi-one-cycle sonucunun karmaşık biçimidir, ama ispatı Schwarz türevi yerine karmaşık analizi kullanır.
:::

Tek bir noktanın yörüngesi bütün noktaların kaderini belirler. $f^n(0) \to \infty$ ise $f_c$'nin çeken çevrimi yoktur. $0$'ın yörüngesi bir çevrime yakınsıyorsa bu çevrim tek çeken çevrimdir. $c = -1$ için bunu doğrudan görebiliriz: bazilika içindeki $0.3 + 0.3i$ noktasının yörüngesi $0, -1$ çevrimine yaklaşır ve @fig:jul-basilica resmini çizen program bunu kontrol eder.

::: check chk:jul-basins
1. $z \mapsto z^2$ dönüşümünün $0$ sabit noktasının çarpanını ve $c = -1$ için $0, -1$ çevriminin çarpanını bulun.
2. $f_c$'nin sabit noktalarının $\lambda_1, \lambda_2$ çarpanları için $\lambda_1 + \lambda_2 = 2$ olduğunu gösterin.
3. İten bir sabit nokta neden hiçbir zaman çeken bir çevrimin havzasında olmaz?
:::
