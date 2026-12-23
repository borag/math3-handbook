---
title: Monodromi teoremi
source: content/N5-complex-analysis/12-gamma-zeta/02-gz-monodromy.md
source_hash: "0923f3c8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@ex:gz-log-chain, bir kapalı yol boyunca yapılan devamın yeni değerlerle bitebileceğini gösterir. Bu kısım, değerlerin yalnızca yol, devamın yapıldığı bölge içinde uçları oynatılmadan sürekli biçimde değiştirilemediğinde değiştiğini gösterir.

## Uçları sabit yollar

$a$ noktasından $b$ noktasına giden $\gamma_0, \gamma_1 \colon [0, 1] \to U$ yolları, $H(s, 0) = \gamma_0(s)$, $H(s, 1) = \gamma_1(s)$, $H(0, t) = a$ ve $H(1, t) = b$ olacak biçimde sürekli bir $H \colon [0, 1] \times [0, 1] \to U$ dönüşümü varsa $U$ içinde *uçları sabit homotopiktir*. Bu durumda her $\gamma_t = H(\cdot, t)$, $U$ içinde $a$'dan $b$'ye giden bir yoldur. @def:cint-homotopy içindeki kapalı eğriler başlangıç noktalarını oynatır, bu yollar ise oynatmaz. Basit bağlantılı bir bölgede (@def:cint-simply-connected) uçları aynı olan herhangi iki yol, uçları sabit homotopiktir. $\gamma_0$ yolunun ardından $\gamma_1$ yolunun tersi bir kapalı eğridir ve bu eğrinin sabit bir eğriye homotopisi, böyle bir $H$ dönüşümüne çevrilebilir.

::: theorem thm:gz-monodromy (Monodromi teoremi) {lean="none: rests on thm:gz-uniqueness"}
$U$ bir bölge olsun ve $(f, D)$, merkezi $U$ içindeki $a$ noktası olan bir fonksiyon elemanı olsun. $(f, D)$ elemanının, $U$ içinde $a$'dan başlayan her yol boyunca devam ettirilebildiğini varsayın.

1. $\gamma_0$ ve $\gamma_1$, $U$ içinde $a$'dan $b$'ye giden ve $U$ içinde uçları sabit homotopik olan yollar olsun. O zaman $(f, D)$ elemanının $\gamma_0$ boyunca ve $\gamma_1$ boyunca devamları, $b$ yakınında birbiriyle uyuşan elemanlarla biter.
2. $U$ basit bağlantılı ise, $a$ yakınında $F = f$ olacak biçimde $U$ üzerinde holomorf bir $F$ fonksiyonu vardır.
:::

::: proof
Madde 1. @thm:gz-uniqueness gereğince, her $\gamma_t$ boyunca devam, $b$ yakınında tek olan bir $(g_t, E_t)$ elemanıyla biter. $t$'yi ve $\gamma_t$ için bir zinciri sabitleyin. $\varepsilon > 0$ sayısı, her $\gamma_t([s_j, s_{j+1}])$ parçasından kendi $D_j$ diskinin tümleyenine olan uzaklıktan küçük olsun. Eğer $a$'dan $b$'ye giden bir $\sigma$ yolu her $s$ için $|\sigma(s) - \gamma_t(s)| < \varepsilon$ koşulunu sağlıyorsa, aynı $s_j$ noktalarıyla aynı diskler $\sigma$ için de bir zincir oluşturur. Böylece $\sigma$ boyunca devam, $b$ yakınında $g_t$ ile biter. $H$ kare üzerinde düzgün süreklidir, bu yüzden $t$'ye yakın her $u$ için $\gamma_u$, $\gamma_t$'ye $\varepsilon$'dan daha yakındır. Demek ki $b$ yakınında $g_t = g_0$ olan $t$ değerlerinin kümesi $[0, 1]$ içinde hem açık hem kapalıdır. Bu küme $0$'ı içerir, dolayısıyla $[0, 1]$'in kendisidir. Ayrıntılar @exr:gz-monodromy-proof alıştırmasında isteniyor.

Madde 2. $b \in U$ için $a$'dan $b$'ye giden bir $\gamma$ yolu seçin ve $F(b)$, $\gamma$ boyunca devamın son elemanının $b$ noktasındaki değeri olsun. Madde 1 ve yukarıdaki açıklama gereğince $F(b)$ yola bağlı değildir. $b$ yakınında, önce $b$'ye gidip sonra kısa bir doğru parçası boyunca devam eden yollar, $F$'nin $b$ çevresindeki bir diskte son elemanla uyuştuğunu gösterir. Böylece $F$ holomorftur.
:::

Madde 2, en sık kullanılan biçimiyle **monodromi teoremi**dir (monodromy theorem). @cor:cint-log-simply-connected sonucunu başka bir yoldan verir. $0$ içermeyen basit bağlantılı bir $U$ bölgesinde $\log z$ fonksiyonunun her elemanı her yol boyunca devam eder, çünkü $U$ içindeki her disk bir dal taşır. Böylece $\log z$ fonksiyonunun $U$ üzerinde tek değerli bir dalı vardır.

## Yollar boyunca logaritma ve karekök

$\gamma$, $\mathbb{C} \setminus \{0\}$ içinde $a$'dan $b$'ye giden bir yol olsun ve $L$, $\log a$ değerlerinden biri olsun. $\log$ fonksiyonunun $\gamma$ boyunca devamının her elemanı $e^{g} = z$ eşitliğini sağlar, dolayısıyla $g' = \frac{1}{z}$ olur. Bu yüzden son değer şudur:
$$ \log b = L + \int_\gamma \frac{dz}{z} . $$ {#eq:gz-log-path}
Kapalı bir yol için integral, @def:cint-index içindeki indise göre $2\pi i \, n(\gamma, 0)$ olur. @fig:gz-log-paths içindeki resim, $1$'den $-1$'e giden iki yolu gösterir. İki uç $2\pi i$ kadar farklıdır, çünkü birinci yolun ardından ikinci yolun tersi, $0$ çevresinde bir kez döner.

::: figure fig:gz-log-paths {fig=n5-gz-log-paths width=0.38}
$\mathbb{C} \setminus \{0\}$ içinde $1$'den $-1$'e giden iki yol: birim çemberin üst yarısı ve alt yarısı (kesikli). Esas logaritmanın üst yol boyunca devamı $i\pi$ değeriyle, alt yol boyunca devamı $-i\pi$ değeriyle biter. Bu iki yol $\mathbb{C} \setminus \{0\}$ içinde uçları sabit homotopik değildir.
:::

İki yol $\mathbb{C}$ içinde homotopiktir, ama $\log$ elemanı $0$'dan geçen yollar boyunca devam ettirilemez. Bu yüzden @thm:gz-monodromy teoreminin varsayımı $\mathbb{C}$ içinde sağlanmaz ve teorem yalnızca basit bağlantılı olmayan $\mathbb{C} \setminus \{0\}$ içinde uygulanır.

$z^\alpha = e^{\alpha \log z}$ kuvveti için (@def:cps-power), kapalı bir yol boyunca devam, başlangıç değerini $e^{2\pi i \alpha \, n(\gamma, 0)}$ ile çarpar. $\alpha = \frac12$ için bir tur $\sqrt z$ fonksiyonunun işaretini değiştirir, iki tur onu geri getirir. $\alpha = \frac13$ için üç tur gerekir. İrrasyonel bir $\alpha$ için değerler hiçbir zaman geri dönmez.

::: example ex:gz-sqrt-two-points (İki dal noktalı bir kök)
$f(0) = 1$ olacak biçimde $f(z) = \sqrt{1 - z^2}$ olsun. $-1$ çevresinde dönmeden yalnızca $1$ çevresinde atılan bir tur, $\sqrt{1 - z}$ fonksiyonunun işaretini değiştirir ama $\sqrt{1 + z}$ fonksiyonunun işaretini değiştirmez, dolayısıyla $f$ fonksiyonunun işaretini değiştirir. Büyük bir çember hem $1$ hem $-1$ çevresinde döner ve iki işaret birbirini götürür. Böylece $f$ fonksiyonunun $C(0, 2)$ boyunca devamı $f$ fonksiyonuna döner. Demek ki bu bölge basit bağlantılı olmadığı hâlde, $f$ fonksiyonunun $\mathbb{C} \setminus [-1, 1]$ üzerinde tek değerli bir dalı vardır.
:::

## Bir resim olarak Riemann yüzeyleri

$(f, D)$ elemanından yollar boyunca devamla gelen bütün elemanları toplayın. Aynı merkezli iki eleman, $\log$ örneğindeki gibi farklı olabilir. Her elemanı kendi diskinin üstüne yerleştirin ve iki elemanı, birbirinin doğrudan devamı oldukları yerde birbirine yapıştırın. Sonuç, düzlemin üstünde duran bir yüzeydir. Her noktanın üstünde, devamların farklı değerlerinin sayısı kadar katman vardır. $\sqrt z$ için $\mathbb{C} \setminus \{0\}$ üzerinde, bir kesim boyunca birbirini geçen iki katman vardır. $\log z$ için sonsuz sayıda katman vardır ve bunlar $\mathbb{C} \setminus \{0\}$ üzerinde bir spiral merdiven oluşturur. Bu yüzeyde devam ettirilen fonksiyon tek değerlidir. Bu türden yüzeyler Riemann yüzeyleridir ve geometri cildi bunları ele alır. Bu bölüm onları yalnızca bir resim olarak kullanır.

::: check chk:gz-monodromy
1. $\log z$ fonksiyonunu $\log 1 = 0$ değerinden başlayarak, $C(0, 1)$ çemberi boyunca saat yönünün tersine iki kez dolaşarak devam ettirin. $1$ noktasında hangi değere ulaşır?
2. $\sqrt z$ fonksiyonunu $\sqrt 4 = 2$ değerinden başlayarak, $C(0, 4)$ çemberi boyunca saat yönünün tersine bir kez dolaşarak devam ettirin. Hangi değere ulaşır?
3. $\sqrt{z(z - 1)}$ fonksiyonu, $0$ ve $1$ noktalarını içeren bir çember boyunca devam ettirilip ilk değerleriyle dönebilir mi?
:::
