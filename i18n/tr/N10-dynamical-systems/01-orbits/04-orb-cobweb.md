---
title: Grafiksel çözümleme
source: content/N10-dynamical-systems/01-orbits/04-orb-cobweb.md
source_hash: "0e4791e6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir aralığın dönüşümünün yörüngesi, tek bir sayı hesaplamadan dönüşümün grafiği üzerinde çizilebilir. Resim, bir yörüngenin bir sabit noktaya yaklaşıp yaklaşmadığını hemen gösterir ve buna karar veren şey, grafiğin sabit noktadaki eğimidir.

## Örümcek ağı diyagramları

$x_n$ noktasından $x_{n+1} = f(x_n)$ noktasına geçmek için köşegen üzerindeki $(x_n, x_n)$ noktasından grafik üzerindeki $(x_n, f(x_n))$ noktasına düşey olarak gidin. Sonra yatay olarak köşegene, $(x_{n+1}, x_{n+1})$ noktasına dönün. İki hareketi tekrarlamak, düşey ve yatay doğru parçalarından oluşan bir yol çizer. Bu yola yörüngenin **örümcek ağı diyagramı** (cobweb diagram) denir. Yolun köşegenle kesiştiği noktalar yörüngenin noktalarıdır. Sabit nokta, grafiğin köşegeni kestiği noktadır.

::: algorithm alg:orb-cobweb (Bir örümcek ağı diyagramının köşeleri)
1. girdi: bir $f$ dönüşümü, bir $x_0$ noktası ve bir $n$ adım sayısı
2. yola $(x_0, 0)$ noktasında başlayın ve $x \leftarrow x_0$ olsun
3. $n$ kez tekrarlayın: $y \leftarrow f(x)$; yola $(x, y)$ ve $(y, y)$ noktalarını ekleyin; $x \leftarrow y$
4. yolu döndürün
:::

İlk doğru parçası eksenden grafiğe yükselir. Ondan sonra yol grafikle köşegen arasında gidip gelir. `iterate` paketinin `Cobweb` fonksiyonu köşeleri döndürür ve bu kitabın resimleri bu köşelerden geçen çokgeni çizer.

```go file=examples/N10/iterate/iterate.go region=cobweb
pts := [][2]float64{{x0, 0}}
x := x0
for k := 0; k < n; k++ {
    y := f(x)
    pts = append(pts, [2]float64{x, y}, [2]float64{y, y})
    x = y
}
return pts
```

@fig:orb-cobweb içindeki resim, lojistik dönüşümün $p_\mu = 1 - 1/\mu$ sabit noktası yakınındaki iki örümcek ağını gösterir. Orada $f_\mu'(x) = \mu (1 - 2x)$ olduğundan $f_\mu'(p_\mu) = 2 - \mu$ olur. $\mu = 2.8$ için eğim $-0.8$'dir ve yol $p_\mu$ çevresinde küçülen bir kare sarmalla dolanır. $\mu = 3.3$ için eğim $-1.3$'tür ve sarmal büyür. Sabit noktadaki eğim $0$ ile $1$ arasındaysa yol, dolanmadan sabit noktaya doğru çıkan ya da inen bir merdiven olur.

::: figure fig:orb-cobweb {fig=n10-orb-cobweb panels=2 width=1.0}
Lojistik dönüşümün köşegenle (kesik çizgi) birlikte örümcek ağı diyagramları. (a) $\mu = 2.8$, $x_0 = 0.15$ ile: $p = \frac{9}{14}$ sabit noktasında $f'(p) = -0.8$ olur ve yol içe doğru sarmallanır. (b) $\mu = 3.3$, $x_0 = 0.69$ ile: $p = \frac{23}{33}$ sabit noktasında $f'(p) = -1.3$ olur ve yol bir $2$-çevrime doğru dışa sarmallanır.
:::

## Çeken ve iten sabit noktalar

::: definition def:orb-attracting-point (Çeken ve iten sabit noktalar)
$p$, sürekli bir $f \colon X \to X$ dönüşümünün sabit noktası olsun. $p$'nin, $f(U) \subseteq U$ olacak ve her $x \in U$ için $f^n(x) \to p$ olacak şekilde bir $U$ komşuluğu varsa $p$'ye **çeken sabit nokta** (attracting fixed point) denir. $p$'nin, $x \ne p$ olan her $x \in U$ için bir $n$ değerinde $f^n(x) \notin U$ olacak şekilde bir $U$ komşuluğu varsa $p$'ye **iten sabit nokta** (repelling fixed point) denir. $f$ bir aralığın $C^1$ dönüşümüyse ve $|f'(p)| = 1$ ise $p$'ye **nötr sabit nokta** (neutral fixed point) denir.
:::

$n$ periyotlu bir $x$ periyodik noktası, $f^n$ için çeken ya da iten bir sabit noktaysa çeken ya da iten bir periyodik noktadır. $f$ ne olursa olsun, bir yörüngenin limiti sabittir: $f^n(x) \to p$ ve $f$ sürekliyse $f(p) = \lim f(f^n(x)) = \lim f^{n+1}(x) = p$ olur.

N1'de $x_{n+1} = g(x_n)$ yinelemesi, $|g'(p)| < 1$ olan bir $p$ sabit noktasının yakınında yakınsar (@cor:num-local-fixed-point). Bu bölümün diliyle sabit nokta çekendir ve ona olan uzaklık geometrik olarak küçülür.

::: theorem thm:orb-attracting (Çeken sabit noktalar)
$f$, açık bir $I$ aralığının kendi içine $C^1$ dönüşümü olsun ve $p \in I$, $|f'(p)| < 1$ olan bir sabit nokta olsun. O zaman $p$ çekendir. Daha kesin olarak, $|f'(p)| < k < 1$ olan her $k$ için şu koşulu sağlayan bir $r > 0$ vardır:
$$ |f^n(x) - p| \le k^n |x - p| \qquad (|x - p| \le r , \ n \ge 0) . $$ {#eq:orb-attracting-rate}
:::

::: proof
$f'$ sürekli olduğundan, $J = [p - r, p + r] \subseteq I$ olacak ve her $y \in J$ için $|f'(y)| \le k$ olacak şekilde bir $r > 0$ vardır. $x \in J$ için ortalama değer teoremi, $x$ ile $p$ arasında şu eşitsizliği sağlayan bir $y$ noktası verir:
$$ |f(x) - p| = |f(x) - f(p)| = |f'(y)| \, |x - p| \le k |x - p| . $$
Yani $f(x) \in J$ olur ve tümevarımla $|f^n(x) - p| \le k^n |x - p|$ bulunur. $k^n \to 0$ olduğundan $J$'nin her noktasının yörüngesi $p$'ye yakınsar ve $U$ olarak $J$'nin içi alınabilir.
:::

N1'deki ifadenin karşıtı güçlü bir biçimde geçerlidir: bir yörünge, sabit noktanın üzerine düşmedikçe $|f'(p)| > 1$ olan bir sabit noktaya yakınsayamaz.

::: proposition prop:orb-repelling (İten sabit noktalar)
$f$, açık bir $I$ aralığının kendi içine $C^1$ dönüşümü olsun ve $p \in I$, $|f'(p)| > 1$ olan bir sabit nokta olsun. O zaman $p$ itendir. Bir $x \in I$ için $f^n(x) \to p$ ise bir $N$ için $f^N(x) = p$ olur.
:::

::: proof
$1 < k < |f'(p)|$ olacak şekilde bir $k$ seçin ve $J = [p - r, p + r] \subseteq I$ olacak ve $J$ üzerinde $|f'(y)| \ge k$ olacak şekilde bir $r > 0$ seçin. $x \in J$ için ortalama değer teoremi $|f(x) - p| \ge k |x - p|$ verir. $x \in J$ ve $x \ne p$ olsun. $0 \le j < m$ için $f^j(x) \in J$ ise $|f^m(x) - p| \ge k^m |x - p|$ olur. $k^m |x - p| \to \infty$ olduğundan bir yineleme $J$'nin dışına çıkar ve $U$ olarak $J$'nin içi alınırsa $p$ itendir.

$f^n(x) \to p$ olsun. O zaman her $n \ge N$ için $f^n(x)$ değeri $J$'nin içinde kalacak şekilde bir $N$ vardır. $f^N(x) \ne p$ ise ilk kısım $f^N(x)$ noktasına uygulandığında $J$'nin dışında bir yineleme verir ve bu olanaksızdır. Demek ki $f^N(x) = p$ olur.
:::

Yani $|f'(p)| \ne 1$ olan bir sabit nokta, türevin değerine göre çeker ya da iter ve örümcek ağı hangisi olduğunu gösterir. $0 < f'(p) < 1$ ya da $f'(p) > 1$ ise $p$'ye yakın yörüngeler ona bir yandan yaklaşır ya da bir yandan uzaklaşır, $f'(p) < 0$ ise iki yan arasında gidip gelir. Bölüm 2 böyle bir sabit noktaya hiperbolik der. $f'(p) = 0$ olan bir sabit nokta *süperçekendir*: $f$, $C^2$ sınıfındaysa $p$ yakınında $|f(x) - p| \le C |x - p|^2$ olur ve doğru basamak sayısı her adımda kabaca iki katına çıkar.

::: example ex:orb-cosine
$\cos$ dönüşümü $[0, 1]$ aralığını $[\cos 1, 1] \subseteq [0, 1]$ aralığına gönderir ve orada tek bir sabit noktası vardır: $p = 0.7390851332\ldots$. Türevi $-\sin p = -0.6736$ olduğundan $p$ çeker ve yörüngeler onun çevresinde iki yan arasında gidip gelir. `iterate` paketinin testleri, $1$'in yörüngesini $p$ ile $15$ basamağa kadar uyuşana dek izler.
:::

@eq:orb-newton ile verilen Newton yöntemi, süperçeken sabit noktaları olan bir dönüşümdür. Türevi $N'(x) = g(x) g''(x)/g'(x)^2$ biçimindedir ve $g$'nin basit bir $r$ kökünde sıfır olur. $g(x) = x^2 - 2$ için dönüşüm $N(x) = \frac12 (x + 2/x)$ olur ve $3$'ün yörüngesi $3, \frac{11}{6}, 1.4621, 1.414998, 1.4142138$ olur. Bu sayıların sırasıyla $0, 1, 2, 4$ ve $7$ basamağı $\sqrt2$'nin basamaklarıyla aynıdır. @fig:orb-newton içindeki (a) resmi örümcek ağını gösterir.

::: figure fig:orb-newton {fig=n10-orb-newton panels=2 width=1.0}
Köşegenle (kesik çizgi) birlikte, bir dönüşüm olarak Newton yöntemi. (a) $x^2 - 2$ için $N(x) = \frac12 (x + 2/x)$: $N'(\sqrt2) = 0$ olduğundan $x_0 = 3$ noktasından başlayan örümcek ağı birkaç adımda $\sqrt2$'ye iner. (b) Gerçek kökü olmayan $x^2 + 1$ için $N(x) = \frac12 (x - 1/x)$: $x_0 = 1.3$ noktasından ilk $10$ adım $0$'ın iki yanında dolaşır ve hiçbir yerde durmaz.
:::

## Nötr sabit noktalar

$|f'(p)| = 1$ olduğunda türev hiçbir şeye karar vermez ve Taylor açılımının sonraki terimleri devreye girir. @fig:orb-neutral içindeki resim, grafiğin köşegene değdiği $0$ noktasında iki nötr sabit nokta gösterir.

::: example ex:orb-neutral
1. $f(x) = x + x^2$ için $f(0) = 0$ ve $f'(0) = 1$ olur. $0$'a yakın $x < 0$ için $f(x) - x = x^2 > 0$ olur ve $x > -1$ iken $f(x) < 0$ olur. Dolayısıyla $x \in (-1, 0)$ noktasının yörüngesi artarak $[x, 0]$ içindeki bir sabit noktaya yakınsar ve bu nokta ancak $0$ olabilir. $x > 0$ için yörünge artar ve $0$'ın her komşuluğunu terk eder. Yani $0$ ne çekendir ne de itendir: soldan çeker, sağdan iter.
2. $g(x) = \sin x$ için $g(0) = 0$ ve $g'(0) = 1$ olur ve $0 < x \le \pi/2$ için $0 < \sin x < x$ olur. Dolayısıyla $x \in (0, \pi/2]$ noktasının yörüngesi azalarak bir sabit noktaya yakınsar ve bu nokta $0$'dır. Simetriden dolayı aynısı $x < 0$ için de geçerlidir. Yani $g'(0) = 1$ olmasına rağmen $0$ çekendir.
:::

Nötr bir noktada yakınsama yavaştır. $g(x) = \sin x$ için $\sin x = x - x^3/6 + O(x^5)$ açılımı şunu verir:
$$ \frac{1}{\sin^2 x} = \frac{1}{x^2} + \frac13 + O(x^2) , $$
dolayısıyla $0$'a yakınsayan bir yörünge boyunca $1/x_{n+1}^2 - 1/x_n^2 \to \frac13$ olur. Bu farkların ortalamasını almak $1/x_n^2 \sim n/3$ verir, yani $x_n \sim \sqrt{3/n}$ olur. Aynı biçimde $f(x) = x + x^2$ için $1/f(x) = 1/x - 1 + O(x)$ elde ederiz ve $x_n \sim -1/n$ olur. @fig:orb-neutral içindeki resmin programı iki hızı da kontrol eder: $n = 20\,000$ için $n x_n^2$ değeri $3$'ten en çok $\%10$ farklıdır ve $n = 2000$ için $n x_n$ değeri $-1$'den en çok $\%10$ farklıdır. Bunu, $f'(p) \ne 0$ olan çeken bir sabit noktadaki $k^n$ ile karşılaştırın: $\sin$ ile $20\,000$ adımdan sonra yörünge hâlâ $0$'dan yaklaşık $0.012$ uzaktadır.

::: figure fig:orb-neutral {fig=n10-orb-neutral panels=2 width=1.0}
$0$ noktasındaki nötr sabit noktalar, köşegenle (kesik çizgi) birlikte. (a) $f(x) = x + x^2$: $-0.5$'in yörüngesi $0$'a kabaca $-1/n$ gibi yavaşça yükselir, $0.06$'nın yörüngesi ise ondan uzaklaşarak yükselir. (b) $g(x) = \sin x$: $1.3$'ün yörüngesi $0$'a kabaca $\sqrt{3/n}$ gibi azalır.
:::

## Periyodik yörüngeler ve zincir kuralı

$n$ periyotlu bir periyodik nokta $f^n$ için bir sabit noktadır, bu yüzden yukarıdaki teorem ve önerme $f^n$ için de geçerlidir. $f^n$'nin türevi çevrim boyunca hesaplanabilir.

::: proposition prop:orb-cycle-derivative (Bir çevrim boyunca türev)
$f$ bir aralığın $C^1$ dönüşümü olsun ve $x_0$, yörüngesi $x_j = f^j(x_0)$ olan $n$ periyotlu bir periyodik nokta olsun. O zaman şu eşitlik geçerlidir:
$$ (f^n)'(x_0) = \prod_{j=0}^{n-1} f'(x_j) , $$ {#eq:orb-cycle-derivative}
ve her $j$ için $(f^n)'(x_j) = (f^n)'(x_0)$ olur.
:::

::: proof
$f^n = f \circ f^{n-1}$ eşitliğine uygulanan zincir kuralı $(f^n)'(x_0) = f'(f^{n-1}(x_0)) \, (f^{n-1})'(x_0)$ verir ve tümevarım @eq:orb-cycle-derivative sonucunu verir. $x_j$ noktasının yörüngesi aynı çevrimdir, yalnızca başka bir noktadan dolaşılır. Bu yüzden $x_j$ için çarpım aynı çarpanlara başka bir sırayla sahiptir.
:::

@eq:orb-cycle-derivative ile verilen sayı, çevrimin çarpanıdır. @thm:orb-attracting ve @prop:orb-repelling gereğince bir çevrim, çarpanının modülü $1$'den küçükse çeker, $1$'den büyükse iter ve bu, çevrimin bütün noktaları için birlikte geçerlidir.

::: example ex:orb-logistic-two-cycle
Lojistik dönüşümün $2$-çevrimleri, $f_\mu^2$'nin sabit noktaları olup $f_\mu$'nün sabitlemediği noktalardır. Açarsak şunu buluruz:
$$ f_\mu^2(x) - x = -x \big( \mu x - (\mu - 1) \big) \big( \mu^2 x^2 - \mu (\mu + 1) x + (\mu + 1) \big) . $$
İlk iki çarpan $0$ ve $p_\mu$ sabit noktalarını verir. İkinci dereceden çarpanın gerçek kökleri $(\mu + 1)(\mu - 3) > 0$ iken vardır, yani $\mu > 3$ için bir $2$-çevrim vardır:
$$ q_{1,2} = \frac{(\mu + 1) \mp \sqrt{(\mu + 1)(\mu - 3)}}{2\mu} , $$
ve $q_1 + q_2 = (\mu + 1)/\mu$ ile $q_1 q_2 = (\mu + 1)/\mu^2$ olur. @eq:orb-cycle-derivative gereğince çevrimin çarpanı şudur:
$$ \mu^2 (1 - 2q_1)(1 - 2q_2) = \mu^2 \big( 1 - 2(q_1 + q_2) + 4 q_1 q_2 \big) = 4 + 2\mu - \mu^2 . $$
Bu değer $3 < \mu < 1 + \sqrt6 = 3.449$ için $(-1, 1)$ aralığındadır ve orada çevrim çeker. $\mu = 3.3$ için çevrim $\{ 0.4794, 0.8236 \}$ kümesidir ve çarpanı $-0.29$'dur (@fig:orb-two-cycle). $\mu = 3$ için çevrim, türevi $2 - \mu$ orada $-1$'den geçen $p_\mu$ sabit noktasından doğar. Bölüm 5 bu periyot ikilenmesi çatallanmasını inceler, Bölüm 7 ise bu tür çatallanmaların çağlayanını izler.
:::

::: figure fig:orb-two-cycle {fig=n10-orb-two-cycle panels=2 width=1.0}
$\mu = 3.3$ için lojistik dönüşümün $2$-çevrimi. (a) Örümcek ağı diyagramında $\{ q_1, q_2 \}$ çevrimi, iki köşesi grafik üzerinde ve iki köşesi köşegen üzerinde olan bir karedir. (b) $f^2$'nin grafiği köşegenle dört kez kesişir: $f$'nin $0$ ve $p$ sabit noktalarında ve $q_1$ ile $q_2$ noktalarında. $f^2$'nin $q_1$ ve $q_2$ noktalarındaki eğimi $4 + 2\mu - \mu^2 = -0.29$'dur.
:::

::: check chk:orb-cobweb
1. $\mu = 0.5$, $\mu = 2$ ve $\mu = 3.5$ için $f_\mu$'nün sabit noktalarını çeken, iten ya da nötr olarak sınıflandırın.
2. $x \mapsto 2x - x^2$ dönüşümünün sabit noktalarını bulun ve çekip çekmediklerini söyleyin.
3. $0$ ve $-1$ noktaları $x \mapsto x^2 - 1$ dönüşümünün bir $2$-çevrimini oluşturur. Çevrimin çarpanını hesaplayın.
:::
