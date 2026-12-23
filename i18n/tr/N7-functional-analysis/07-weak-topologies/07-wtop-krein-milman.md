---
title: "Uç noktalar ve Krein-Milman teoremi"
source: content/N7-functional-analysis/07-weak-topologies/07-wtop-krein-milman.md
source_hash: "d531205e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dışbükey bir çokgen köşelerinin dışbükey örtüsüdür ve bir disk, sınır çemberinin dışbükey örtüsüdür. İki durumda da küme, kümenin bir doğru parçasının içinde olmayan noktalarının dışbükey örtüsüdür. Bu kısım bu betimlemeyi zayıf ve zayıf-yıldız topolojilerdeki kompakt dışbükey kümelere genişletir.

::: definition def:wtop-extreme (Uç nokta)
$A$, bir vektör uzayının dışbükey bir alt kümesi olsun. Şu özelliği taşıyan $u \in A$ noktalarına, $A$ için, **dışbükey kümenin uç noktaları** (extreme points of a convex set) denir: $y, z \in A$ ve $0 < t < 1$ olmak üzere $u = (1 - t) y + t z$ ise $y = z = u$ olur. $A$'nın uç noktalarının kümesi için $\operatorname{ext} A$ yazarız.
:::

::: lean def:wtop-extreme
:::

@sec:bsp-isomorphism kısmındaki gibi, $t = \frac12$'yi test etmek yeterlidir. $y \ne z$ ve $t \le \frac12$ olmak üzere $u = (1 - t) y + t z$ ise $u$, $y$ ile $y + 2t (z - y)$'nin orta noktasıdır ve bunlar $y$'den $z$'ye giden doğru parçasındadır. $t > \frac12$ durumu, $y$ ile $z$ yer değiştirdiğinde aynıdır.

@fig:wtop-extreme içindeki resim üç küme gösteriyor. Dışbükey bir çokgenin uç noktaları köşeleridir. Kapalı bir diskin uç noktaları sınır çemberinin noktalarıdır. $\{ x^2 + y^2 \le 1, \ y \ge 0 \}$ kapalı yarım diski için uç noktalar, iki $(\pm 1, 0)$ ucu dahil, üst yarım çemberin noktalarıdır. Çapın öteki noktaları, çapın iki noktasının orta noktalarıdır.

::: figure fig:wtop-extreme {fig=n7-wtop-extreme width=0.95}
Dışbükey bir çokgen, kapalı bir disk ve kapalı bir yarım disk; uç noktaları kalın çizilmiştir: beş köşe, çemberin tamamı ve iki ucuyla birlikte üst yarım çember.
:::

Sıradaki algoritma, düzlemin sonlu bir kümesinin dışbükey örtüsünün uç noktalarını bulur. Noktaları sıralar ve bir noktayı yalnızca sınırın kesin olarak sola döndüğü yerde tutar.

::: algorithm alg:wtop-extreme (Düzlemdeki sonlu bir kümenin uç noktaları)
1. girdi: $\mathbb{R}^2$'nin, önce birinci sonra ikinci koordinata göre sıralanmış ve yinelenen noktaları çıkarılmış $p_1, \dots, p_n$ noktaları
2. alt zincir için noktaları sırayla dolaşın. Bir $q$ noktasını eklemeden önce, $a, b, q$ kesin olarak sola dönmediği sürece, yani $(b - a) \times (q - b) \le 0$ olduğu sürece zincirin son noktası olan $b$'yi çıkarın; burada $a$, $b$'den önceki noktadır
3. üst zinciri, noktaları ters sırada alarak aynı biçimde kurun
4. iki zinciri, yinelenen uçları olmadan birleştirip döndürün
:::

```go file=examples/N7/weak/weak.go region=hull
chain := func(pts []Point) []Point {
    c := make([]Point, 0, len(pts))
    for _, q := range pts {
        for len(c) >= 2 && cross(c[len(c)-2], c[len(c)-1], q) <= 0 {
            c = c[:len(c)-1]
        }
        c = append(c, q)
    }
    return c
}
lower := chain(pts)
slices.Reverse(pts)
upper := chain(pts)
hull := append(lower[:len(lower)-1], upper[:len(upper)-1]...)
```

Algoritmanın çıkardığı bir nokta, başka üç noktanın üçgeninde ya da bunlardan ikisi arasındaki bir doğru parçasındadır, dolayısıyla uç nokta değildir. Tuttuğu noktalar $\operatorname{conv} \{ p_1, \dots, p_n \}$ dışbükey çokgeninin köşeleridir.

## Krein-Milman teoremi

@fig:wtop-extreme içindeki resimlerin düzlemde yaptığı gibi, zayıf ve zayıf-yıldız topolojilerin kompakt dışbükey kümelerini uç noktalarıyla **Krein-Milman teoremi** (Krein-Milman theorem) betimler.

::: theorem thm:wtop-krein-milman (Krein-Milman teoremi)
$X$ bir normlu uzay olsun ve $A$, zayıf topolojiyle $X$ içinde ya da zayıf-yıldız topolojisiyle $X^*$ içinde kompakt olan, boş olmayan dışbükey bir küme olsun. O zaman $A$'nın bir uç noktası vardır ve $A$, $\operatorname{conv}(\operatorname{ext} A)$'nın aynı topolojideki kapanışıdır.
:::

::: proof
$E$, teoremdeki topolojiyle uzay olsun; $\Lambda$ da birinci durumda $X^*$, ikinci durumda $x \in X$ olmak üzere $f \mapsto f(x)$ dönüşümlerinin kümesi olsun. Üç olgu kullanırız.

- Her $\psi \in \Lambda$, $E$ üzerinde doğrusal ve süreklidir; toplama ve skalerle çarpma da $E$ üzerinde süreklidir. Demek ki, Kısım 7.3'teki gibi, dizilerin yerine ağlarla, dışbükey bir kümenin kapanışı dışbükeydir.
- $E$ içinde $p \ne q$ ise bir $\psi \in \Lambda$ için $\psi(p) \ne \psi(q)$ olur (Kısım 7.2 ve 7.4).
- $C \subseteq E$ dışbükey ve $E$ içinde kapalı ise ve $p \notin C$ ise, bir $\psi \in \Lambda$ için $\psi(p) > \sup_C \psi$ olur. İkinci durumda bu, @eq:wtop-separation sonucudur. Birinci durumda, zayıf topoloji daha kaba olduğundan $C$ normda kapalıdır ve @cor:hahn-closed-convex uygulanır. O da @thm:hahn-separation-strict sonucuna dayanır.

Boş olmayan kapalı bir $F \subseteq A$ kümesine, $y, z \in A$, $0 < t < 1$ ve $(1 - t) y + t z \in F$ koşulları $y, z \in F$ veriyorsa $A$'nın bir yüzü deyin. Tek noktalı bir $\{ u \}$ yüzü, bir $u$ uç noktasıyla aynı şeydir.

Adım 1. $F$ bir yüz ve $\psi \in \Lambda$ olsun. $A$'nın kapalı $F$ alt kümesi kompakttır, dolayısıyla $\psi$'nin $F$ üzerinde bir en büyük $M$ değeri vardır ve $F_\psi = \{ u \in F : \psi(u) = M \}$ boş değildir ve kapalıdır. Bu bir yüzdür. $y, z \in A$ olmak üzere $(1 - t) y + t z \in F_\psi$ ise $y, z \in F$, dolayısıyla $\psi(y), \psi(z) \le M$ olur ve $(1 - t) \psi(y) + t \psi(z) = M$, $\psi(y) = \psi(z) = M$ verir.

Adım 2. Yüzleri kapsamaya göre sıralayın. Bir yüz zincirinin kesişimi, kompakt $A$ uzayının kapalı kümelerinin sonlu kesişim özelliği (@thm:tcpt-fip) gereğince boş değildir ve bir yüzdür. Sıralama ters çevrilerek Zorn lemması (@thm:cho-zorn) gereğince minimal bir $F$ yüzü vardır. $F$'nin iki $p \ne q$ noktası olduğunu varsayın ve $\psi(p) < \psi(q)$ olan bir $\psi \in \Lambda$ alın. 1. adımın $F_\psi$ yüzü $F$'nin içindedir ve $p$'yi içermez; bu, $F$'nin minimalliğine aykırıdır. Demek ki $F = \{ u \}$ olur ve $u$, $A$'nın bir uç noktasıdır.

Adım 3. $A_0$, $\operatorname{conv}(\operatorname{ext} A)$'nın $E$ içindeki kapanışı olsun. $A_0$ dışbükeydir ve $A$ dışbükey ve $E$ Hausdorff uzayında kapalı olduğundan (@thm:tcpt-compact-closed) $A_0 \subseteq A$ olur. $p \in A \setminus A_0$ olduğunu varsayın ve $\psi(p) > \sup_{A_0} \psi$ olan bir $\psi \in \Lambda$ alın. 1. adımın $A_\psi$ yüzü kompakt ve dışbükeydir. $A$ yerine $A_\psi$'ye uygulanan 2. adım, $A_\psi$'nin bir $u$ uç noktasını verir. Bu, $A$'nın bir uç noktasıdır: $y, z \in A$ olmak üzere $u = (1 - t) y + t z$ ise, $A_\psi$, $A$'nın bir yüzü olduğundan $y, z \in A_\psi$, dolayısıyla $y = z = u$ olur. Buradan $u \in A_0$ çıkar. Ama $\psi(u) = \max_A \psi \ge \psi(p) > \sup_{A_0} \psi$ olur; bu yanlıştır. Demek ki $A_0 = A$'dır.
:::

::: lean thm:wtop-krein-milman
:::

@fig:wtop-krein-milman içindeki resim, adımları düzlemdeki bir küme için gösteriyor. Banach-Alaoglu teoremiyle birlikte teorem, her $X$ normlu uzayı için $\overline{B}_{X^*}$'a uygulanır. Refleksif bir uzayda, @thm:wtop-reflexive-ball gereğince $\overline{B}_X$'e uygulanır.

::: figure fig:wtop-krein-milman {fig=n7-wtop-krein-milman width=0.95}
Solda: bir disk ile onun dışındaki bir noktanın $A$ dışbükey örtüsü. Uç noktaları, kalın çizilen, bu nokta ve çemberin uzaktaki yayıdır ve $A$ onların dışbükey örtüsüdür. Sağda: bir $\psi$ fonksiyoneli, seviye doğruları ve $\psi$'nin $A$ üzerinde en büyük olduğu $A_\psi$ yüzü. Burada $A_\psi$ sınırın bir doğru parçasıdır ve iki ucu $A$'nın uç noktalarıdır.
:::

## Bazı birim yuvarların uç noktaları

::: proposition prop:wtop-extreme-ck ($C(K)$'nin dual yuvarı)
$K$ kompakt bir Hausdorff uzayı olsun. $\overline{B}_{C(K)^*}$'ın uç noktaları, $t \in K$ olmak üzere $\delta_t$ ve $-\delta_t$ ölçüleridir.
:::

::: proof
$|\mu|(K), |\nu|(K) \le 1$ olmak üzere $\delta_t = \frac12 (\mu + \nu)$ olsun. O zaman $|\mu(\{t\})|, |\nu(\{t\})| \le 1$ olmak üzere $1 = \frac12 (\mu(\{t\}) + \nu(\{t\}))$ olur, dolayısıyla $\mu(\{t\}) = \nu(\{t\}) = 1$'dir. O zaman $|\mu|(K \setminus \{t\}) \le 1 - 1 = 0$, dolayısıyla $\mu = \delta_t$ ve aynı biçimde $\nu = \delta_t$ olur. Demek ki $\delta_t$ bir uç noktadır, $-\delta_t$ de öyledir.

Tersine, $\mu$ bir uç nokta olsun. $|\mu|(K) < 1$ ise $\mu$, herhangi bir $s \in K$ ve $\varepsilon = 1 - |\mu|(K)$ için $\mu \pm \varepsilon \delta_s$'nin orta noktasıdır. Demek ki $|\mu|(K) = 1$'dir. $U$ açık olsun ve $a = |\mu|(U)$ için $0 < a < 1$ olduğunu varsayın. $D$ Borel kümeleri için $\mu_U(D) = \mu(D \cap U)$ olsun ve $\mu_{K \setminus U}$'yu aynı biçimde tanımlayın. O zaman şu geçerlidir:
$$ \mu = a \, \frac{\mu_U}{a} + (1 - a) \, \frac{\mu_{K \setminus U}}{1 - a} , $$
ve sağdaki iki ölçünün normu $1$'dir ve bunlar farklıdır. Demek ki her açık küme için $|\mu|(U) \in \{ 0, 1 \}$ olur. $K$'nin her noktasının $|\mu|(U) = 0$ olan açık bir $U$ komşuluğu olsaydı, bunların sonlu sayıda olanı $K$'yi örterdi ve $|\mu|(K) = 0$ olurdu. Demek ki öyle bir $t$ vardır ki her açık $U \ni t$ için $|\mu|(U) = 1$'dir. $|\mu|$ ölçüsü dıştan düzenlidir (@def:rmk-radon), dolayısıyla $|\mu|(\{t\}) = 1$ ve $|\mu|(K \setminus \{t\}) = 0$ olur. Buradan $|\mu(\{t\})| = 1$ olmak üzere $\mu = \mu(\{t\}) \, \delta_t$ çıkar.
:::

::: lean prop:wtop-extreme-ck
:::

Karmaşık skalerler için aynı ispat, uç noktaların $t \in K$, $a \in \mathbb{C}$ ve $|a| = 1$ olmak üzere $a \, \delta_t$ ölçüleri olduğunu gösterir. İspatın ilk parçasında $1$, $\mathbb{C}$'nin kapalı birim diskinin bir uç noktasıdır, dolayısıyla yine $\mu(\{t\}) = \nu(\{t\}) = 1$ olur.

@thm:wtop-alaoglu ve @thm:wtop-krein-milman gereğince $\overline{B}_{C(K)^*}$, $\sum_i |b_i| \le 1$ olan $\sum_i b_i \delta_{t_i}$ bileşimlerinin zayıf-yıldız kapanışıdır. Demek ki toplam değişimi en çok $1$ olan her işaretli ölçü, Kısım 7.4'teki Riemann toplamlarının Lebesgue ölçüsü için olduğu gibi, sonlu sayıda atomu olan ölçülerin bir ağının zayıf-yıldız limitidir.

::: proposition prop:wtop-c0-not-dual (Dual olmayan uzaylar)
1. Her $Y$ normlu uzayı için $\overline{B}_{Y^*}$ yuvarının bir uç noktası vardır.
2. $c_0$'ın ve $L^1[0, 1]$'in kapalı birim yuvarlarının hiçbir uç noktası yoktur.
3. Ne $c_0$ ne de $L^1[0, 1]$, bir normlu uzayın dualine izometrik izomorftur.
:::

::: proof
1\. madde @thm:wtop-alaoglu ve @thm:wtop-krein-milman sonuçlarından çıkar. $c_0$ için 2. madde @sec:bsp-isomorphism kısmında ispatlanmıştır ve @fig:wtop-ball-c0 içindeki resim akıl yürütmeyi hatırlatır. $L^1[0, 1]$ içinde $\lVert f \rVert_1 < 1$ olsun. O zaman $f$, $\varepsilon = 1 - \lVert f \rVert_1$ sabitiyle $f + \varepsilon$ ve $f - \varepsilon$ fonksiyonlarının orta noktasıdır. $\lVert f \rVert_1 = 1$ olsun. $I(s) = \int_0^s |f|$ fonksiyonu süreklidir ve $I(0) = 0$, $I(1) = 1$'dir, dolayısıyla bir $s$ için $I(s) = \frac12$ olur. İki aralığın gösterge fonksiyonlarıyla $f_1 = 2 f \mathbb{1}_{[0, s]}$ ve $f_2 = 2 f \mathbb{1}_{(s, 1]}$ olsun. O zaman $\lVert f_1 \rVert_1 = \lVert f_2 \rVert_1 = 1$, $f_1 \ne f_2$ ve $f = \frac12 (f_1 + f_2)$ olur.

3\. madde için, $Z$'den $Y^*$ üzerine bir $V$ izometrik izomorfizması $\overline{B}_Z$'yi $\overline{B}_{Y^*}$ üzerine gönderir ve dışbükey bileşimleri korur. Demek ki uç noktaları uç noktalara gönderir; 1. ve 2. maddeler $Z$'nin ne $c_0$ ne de $L^1[0, 1]$ olduğunu gösterir.
:::

::: lean prop:wtop-c0-not-dual
:::

::: figure fig:wtop-ball-c0 {fig=n7-wtop-ball-c0 width=0.95}
$c_0$'ın birim yuvarının, $0$'a yakınsayan ilk on iki koordinatıyla çizilen bir $x$ noktası. $|x_N| < \frac12$ olan bir $N$ yerinde, $x + \frac12 e_N$ ve $x - \frac12 e_N$ noktaları $x$'ten yalnızca $N$ koordinatında farklıdır ve yuvarda kalır. Demek ki $x$, yuvardaki bir doğru parçasının orta noktasıdır.
:::

## Stone-Weierstrass teoreminin de Branges ispatı

N3, Stone-Weierstrass teoremini karekökün polinom yaklaşımlarıyla ispatladı (@thm:sw-stone-weierstrass). De Branges 1959'da, cebir üzerinde sıfır olan ölçülerle bir ispat buldu [@debranges1959].

::: theorem thm:wtop-de-branges (Uç noktalarla Stone-Weierstrass)
$K$ kompakt bir Hausdorff uzayı olsun ve $\mathcal{A}$, $C(K)$'nin sabitleri içeren ve $K$'nin noktalarını ayıran bir alt cebiri olsun. O zaman $\mathcal{A}$, $C(K)$ içinde yoğundur.
:::

::: proof
$W$, her $g \in \mathcal{A}$ için $\int g \, d\mu = 0$ olan $\mu \in \overline{B}_{C(K)^*}$'ların kümesi olsun. $W$ dışbükey ve zayıf-yıldız kapalıdır, dolayısıyla @thm:wtop-alaoglu gereğince zayıf-yıldız kompakttır. $\mathcal{A}$'nın yoğun olmadığını varsayın ve $u \notin \overline{\mathcal{A}}$ olsun. @cor:hahn-closed-convex gereğince $\sup_{\overline{\mathcal{A}}} f < f(u)$ olan bir $f \in C(K)^*$ vardır. $\overline{\mathcal{A}}$ bir alt uzay olduğundan onun üzerinde $f = 0$'dır, dolayısıyla $f / \lVert f \rVert$, $W$'nin $0$'dan farklı bir noktasıdır. @thm:wtop-krein-milman gereğince $W$, $\operatorname{conv} \{ 0 \}$'ın kapanışı değildir, dolayısıyla $W$'nin bir $\mu \ne 0$ uç noktası vardır. O zaman $|\mu|(K) = 1$'dir, çünkü aksi hâlde $\mu$, $W$ içinde $0$'dan $\mu / |\mu|(K)$'ye giden doğru parçasının içinde olur.

$\lVert h \rVert_\infty \le 1$ olan bir $h \in \mathcal{A}$ alın ve $g = \frac14 (h + 2)$ olsun; böylece $g \in \mathcal{A}$ ve $\frac14 \le g \le \frac34$ olur. $a = \int g \, d|\mu|$ olsun; böylece $\frac14 \le a \le \frac34$ olur. $\mu_1 = g \mu / a$ ve $\mu_2 = (1 - g) \mu / (1 - a)$ ölçülerinin normu, @prop:radn-density-parts gereğince $1$'dir. $v \in \mathcal{A}$ için $v g \in \mathcal{A}$ ve dolayısıyla $\int v g \, d\mu = 0$ olduğundan bunlar $W$ içindedir. Ayrıca $\mu = a \mu_1 + (1 - a) \mu_2$'dir. $\mu$ bir uç nokta olduğundan $\mu_1 = \mu$, dolayısıyla $(g - a) \mu = 0$ ve $\int |g - a| \, d|\mu| = 0$ olur. Demek ki $|\mu|$, $h$'nin $4 a - 2$ sabitinden farklı olduğu $\{ g \ne a \}$ açık kümesi üzerinde $0$'dır.

Böyle her $h$ için $r_h = 4 a - 2$ olsun ve $P$, böyle her $h$ için $h(t) = r_h$ olan $t$ noktalarının kümesi olsun. $P$'nin tümleyeni, $|\mu|$-ölçüsü $0$ olan açık kümelerin bir birleşimidir. Tümleyenin her kompakt alt kümesi bunların sonlu sayıda olanının birleşiminin içindedir, dolayısıyla ölçüsü $0$'dır ve içten düzenlilik (@def:rmk-radon) gereğince $|\mu|(K \setminus P) = 0$ olur. Demek ki $P$ boş değildir. Her $h$, $P$ üzerinde sabittir ve $\mathcal{A}$ noktaları ayırır, dolayısıyla tek bir $t$ noktası için $P = \{ t \}$ olur. O zaman $|\mu| = \delta_t$ ve $\mu = \pm \delta_t$'dir. Ama $1 \in \mathcal{A}$ ve $\int 1 \, d\mu = \pm 1 \ne 0$'dır. Bu çelişki $\mathcal{A}$'nın yoğun olduğunu gösterir.
:::

::: lean thm:wtop-de-branges
:::

İspat hiçbir yaklaşım bulmaz. $\mathcal{A}$ üzerinde sıfır olan bir fonksiyonelin $C(K)$ üzerinde sıfır olduğunu gösterir ve uç noktalar ölçüyü, bunun görülebileceği kadar basit yapar. N3 kompakt bir metrik uzay gerektiriyordu; bu ispat ise her kompakt Hausdorff uzayında işler.

::: check chk:wtop-krein-milman
1. Köşeleri $(0, 0)$, $(1, 0)$, $(0, 1)$ olan üçgenin ve $[0, 1]^2$ karesinin uç noktalarını bulun.
2. $\mathbb{R}^2$ içindeki açık disk, uç noktalarının dışbükey örtüsü müdür? @thm:wtop-krein-milman teoreminin hangi varsayımı bozulur?
3. $K = \{ 1, 2 \}$ olsun. O zaman $C(K)^*$, $|\nu_1| + |\nu_2|$ normuyla $\mathbb{R}^2$'dir. Birim yuvarını çizin ve @prop:wtop-extreme-ck önermesini kontrol edin.
:::
