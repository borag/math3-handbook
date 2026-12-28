---
title: Fonksiyonlardan bir galeri
source: content/N1-calculus/05-continuity/06-cont-gallery.md
source_hash: "ca6719c9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sürekli fonksiyonu kalemi kaldırmadan çizilen bir grafik olarak düşünmek, okuldaki fonksiyonlar için iyi bir kılavuzdur. $\varepsilon$ ve $\delta$ ile verilen tanım çok daha tuhaf fonksiyonlara izin verir ve bu kısım bunlardan üçünü gösterir. Her biri tanımı farklı bir biçimde test eder ve her biri kitabın ilerleyen yerlerinde yeniden karşımıza çıkar.

Birincisi @ex:cont-sequential-no-limit içindeki Dirichlet fonksiyonudur: rasyonel $x$ için $D(x) = 1$, irrasyonel $x$ için $D(x) = 0$. @fig:cont-dirichlet onu çizmeye çalışıyor. Bir çizim yalnızca sonlu sayıda nokta gösterebilir, bu yüzden noktalardan oluşan iki doğru gösteriyor. Gerçek grafiğin iki doğrusunda da görebileceğimiz bir boşluk yoktur, çünkü her aralık iki türden de noktalar içerir.

::: figure fig:cont-dirichlet {fig=n1-dirichlet width=0.8}
$[0, 1]$ üzerinde Dirichlet fonksiyonu: rasyonel sayılarda değer 1 (burada paydası en çok 30 olan kesirler), irrasyonel sayılarda değer 0 (burada $\sqrt2$'nin $[0, 1]$'e indirgenmiş 120 katı). Her aralık iki doğrunun da noktalarını içerir, bu yüzden fonksiyonun hiçbir noktada limiti yoktur.
:::

::: proposition prop:cont-dirichlet (Dirichlet fonksiyonu hiçbir yerde sürekli değildir)
Dirichlet fonksiyonu her gerçek sayıda süreksizdir.
:::

::: proof
@ex:cont-sequential-no-limit her $a$ için, rasyonellerden $x_n \to a$ ve irrasyonellerden $y_n \to a$ dizilerini verir ve her $n$ için $D(x_n) = 1$, $D(y_n) = 0$ olur. İki sabit diziden en çok biri $D(a)$'ya yakınsar, bu yüzden @cor:cont-sequential sağlanmaz.
:::

::: lean prop:cont-dirichlet
:::

$D$'yi $x$ ile çarpın: $x D(x)$ fonksiyonu yalnızca 0 noktasında süreklidir, başka hiçbir yerde değildir (@exr:cont-one-point). Daha küçük bir değişiklik, birçok noktada sürekli olan bir fonksiyon verir. Her rasyonel $x$ sayısını, $q \ge 1$ olmak üzere en sade biçimde $p/q$ kesri olarak yazın ve **Thomae fonksiyonu** (Thomae's function) şu olsun:
$$ T(x) = \begin{cases} 1/q & \text{eğer } x = p/q \text{ en sade biçimde ise}, \\ 0 & \text{eğer } x \text{ irrasyonel ise}. \end{cases} $$
Yani $T(0) = T(1) = 1$, $T(\tfrac12) = \tfrac12$, $T(\tfrac13) = T(\tfrac23) = \tfrac13$ ve $T(\tfrac{7}{10}) = \tfrac1{10}$. @fig:cont-thomae, grafiğe neden patlamış mısır fonksiyonu dendiğini gösteriyor. Büyük değerler azdır: herhangi bir $\varepsilon$ düzeyinin üstünde $[0, 1]$ içinde yalnızca sonlu sayıda nokta vardır.

::: figure fig:cont-thomae {fig=n1-thomae width=0.8}
$[0, 1]$ üzerinde Thomae fonksiyonu, paydası en çok 40 olan kesirlerde çizilmiştir. Kesikli $\varepsilon = \tfrac15$ düzeyinin üstünde yalnızca yedi nokta vardır: $q \le 4$ olan kesirler (daha büyük çizilmiştir). Bu yedi noktadan farklı herhangi bir $a$ yakınında bütün değerler $\varepsilon$'un altındadır.
:::

::: proposition prop:cont-thomae (Thomae fonksiyonu)
Her gerçek $a$ sayısı için $\lim_{x \to a} T(x) = 0$ olur. Dolayısıyla $T$ her irrasyonel sayıda süreklidir ve her rasyonel sayıda süreksizdir.
:::

::: proof
Fonksiyonun periyodu 1'dir, çünkü $p/q$ ile $p/q + 1 = (p + q)/q$ en sade biçimde aynı paydaya sahiptir. Bu yüzden $0 < a < 1$ olan bir $a$ almak yeter; öbür noktalar için yalnızca küçük değişiklikler gerekir. $\varepsilon > 0$ olsun ve $1/m < \varepsilon$ olacak biçimde bir $m$ tam sayısı seçelim. $[0, 1]$ içinde paydası $q \le m$ olan kesirler sonlu sayıdadır, en çok $2 + 3 + \dots + (m + 1)$ tane. Bu yüzden bunlardan $a$'dan farklı olanlar arasında $a$'ya en yakın olan bir tane vardır; uzaklığı $\delta > 0$ olsun. O zaman $|x - a| < \delta$ olan her $x \ne a$ ya irrasyoneldir ve $T(x) = 0$ olur ya da paydası $q > m$ olan bir kesirdir ve $T(x) = 1/q < 1/m < \varepsilon$ olur. Böylece $|T(x) - 0| < \varepsilon$ olur ve limit 0'dır.

$a$ irrasyonelse $T(a) = 0$ değeri limite eşittir ve $T$, $a$ noktasında süreklidir. $a = p/q$ rasyonelse $T(a) = 1/q > 0$ değeri limitten farklıdır ve $T$'nin $a$ noktasında kaldırılabilir süreksizliği vardır.
:::

::: lean prop:cont-thomae
:::

Thomae fonksiyonu irrasyonel sayılarda süreklidir, başka hiçbir yerde sürekli değildir. Tersi olamaz: hiçbir fonksiyon rasyonel sayılarda sürekli, irrasyonel sayılarda süreksiz olamaz. Bu, 4. düzeydeki @exr:cont-thomae-volterra alıştırmasıdır.

Üçüncü fonksiyon salınır, ama giderek daha az. Bölüm 16'da tanımlanan $\sin$ fonksiyonunu kullanır; burada yalnızca $\sin$'in $\mathbb{R}$ üzerinde tanımlı olduğunu ve $|\sin t| \le 1$ olduğunu bilmemiz yeter. Şu fonksiyonu alalım:
$$ g(x) = x \sin(1/x) \text{ şu değerler için: } x \ne 0 , \qquad g(0) = 0 . $$
@fig:cont-x-sin-inv-x içindeki grafik eksenle $1/(k\pi)$ noktalarında kesişir, yani 0 yakınında sonsuz kez. $\sin(1/x) = \pm 1$ olan yerlerde $y = x$ ve $y = -x$ doğrularına da 0 yakınında sonsuz kez dokunur ve bu doğruların arasındaki bölgeden hiç çıkmaz.

::: figure fig:cont-x-sin-inv-x {fig=n1-x-sin-inv-x width=0.8}
$x \sin(1/x)$ fonksiyonunun grafiği, kesikli $y = x$ ve $y = -x$ doğrularının arasında (Bölüm 16 $\sin$'i tanımlar). 0 yakınındaki salınımlar sonsuz çoktur ama büyüklükleri $|x|$ ile küçülür, bu yüzden fonksiyon 0 noktasında 0 değeriyle süreklidir.
:::

::: example ex:cont-x-sin (Sönen salınım)
$|\sin(1/x)| \le 1$ olduğundan $-|x| \le g(x) \le |x|$ olur. İki sınır da 0'a yakınsar, bu yüzden @prop:cont-squeeze $\lim_{x \to 0} g(x) = 0 = g(0)$ verir ve $g$, 0 noktasında süreklidir. $x \ne 0$ noktalarında, Bölüm 16 $\sin$'in sürekli olduğunu ispatladıktan sonra, @thm:continuity-algebra ve @thm:composition-continuous ile süreklidir. @ex:cont-sequential-no-limit içindeki $\sin(1/x)$ ile karşılaştırın: onun 0 noktasında limiti yoktur, bu yüzden 0'da hangi değeri alırsa alsın sürekli olmaz. $x$ çarpanı salınımı 0'a doğru sıkıştırır.
:::

Galeri sonraki bölümlerde yeniden karşımıza çıkar. Bölüm 7, $x \sin(1/x)$ fonksiyonunun 0 noktasında türevinin olmadığını, $x^2 \sin(1/x)$ fonksiyonunun ise türevinin olduğunu gösterir. Bölüm 10, Thomae fonksiyonunun Riemann integralinin olduğunu, Dirichlet fonksiyonunun ise olmadığını gösterir. İki olgu da aynı farktan gelir: $T$ birkaç nokta dışında küçüktür, $D$ ise hiçbir zaman tek bir değere yakın değildir.

::: pitfall pit:cont-pen-picture
Kalemi kaldırmadan çizilen grafik resmi iki yönde de yanıltabilir. Thomae fonksiyonu her irrasyonel sayıda süreklidir ama grafiğinin hiçbir parçası kalemle çizilemez. $\mathbb{R} \setminus \{0\}$ üzerinde $1/x$ ise grafiği iki çizgi gerektiren sürekli bir fonksiyondur. Süreklilik, her noktada $\varepsilon$ ve $\delta$ ile tanımlanan bir özelliktir. Bir aralık üzerindeki fonksiyonlar için kalem resmi bu özellikle uyuşur ve Bölüm 6 resmin geçerli kalan kısmını ispatlar: ara değer teoremini.
:::

::: check chk:cont-gallery
1. $T(0.75)$, $T(\tfrac{6}{9})$ ve $T(\sqrt2 - 1)$ değerlerini hesaplayın.
2. $\varepsilon = \tfrac14$ için, @prop:cont-thomae ispatında $a = 1/\sqrt2 \approx 0.7071$ noktasında işe yarayan bir $\delta$ bulun.
3. $x^2 D(x)$ fonksiyonu 0 noktasında sürekli midir? 1 noktasında sürekli midir?
:::
