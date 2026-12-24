---
title: Hopf'un dereceler üzerine teoremi
source: content/G9-differential-topology/04-oriented-intersection/04-oint-hopf.md
source_hash: "73a58f1b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S^n$'ye giden homotop iki dönüşümün derecesi aynıdır. Hopf 1927'de karşıtının da doğru olduğunu ispatladı, dolayısıyla bir tam sayı belirleyicidir [@hopf1927c]. İspatın planını söylemek kolaydır: bir dönüşümün sıfırlarını bir yuvarın içine taşıyın ve orada birbirlerini götürmelerini sağlayın.

## Noktaları taşımak

::: lemma lem:oint-move-points (Noktaları taşımak) {lean="none: Mathlib has no such statement for manifolds"}
$N$, boyutu $n \geq 1$ olan, bağlantılı ve sınırı olmayan bir manifold olsun. $x_1, \dots, x_r$, $N$'nin birbirinden farklı noktaları, $y_1, \dots, y_r$ de $N$'nin birbirinden farklı noktaları olsun. $n \geq 2$ ya da $r = 1$ olsun. O zaman öyle bir kompakt $K \subseteq N$ kümesi ve öyle bir pürüzsüz $\Phi \colon [0, 1] \times N \to N$ dönüşümü, $\phi_t = \Phi(t, \cdot)$, vardır ki

1. her $\phi_t$ bir difeomorfizmadır, $\phi_0$ özdeşliktir ve bütün $t$ ve bütün $x \notin K$ için $\phi_t(x) = x$ olur;
2. $i = 1, \dots, r$ için $\phi_1(x_i) = y_i$ olur.
:::

::: proof
*Bir nokta.* $\phi_1(x) = y$ olan böyle bir aile varsa $x$ ile $y$'ye ilişkili diyelim. İki $\phi_t$ ve $\psi_t$ ailesinin bileşkesi $\psi_t \circ \phi_t$'dir. $\phi_t^{-1}$ ailesi, $(t, x) \mapsto (t, \phi_t(x))$ için ters fonksiyon teoremi gereğince $(t, x)$'e göre pürüzsüzdür. Demek ki bu bağıntı bir denklik bağıntısıdır. @lem:pou-homogeneity ispatı, bir haritada $x = \mathbf{0}$ yakınındaki her $\mathbf{v}$ noktası için, bir $\beta$ tümsek fonksiyonuyla $\phi_t(\mathbf{x}) = \mathbf{x} + t\beta(\mathbf{x})\mathbf{v}$ ailesini verir. Bunlar difeomorfizmalardır, kompakt bir kümenin dışında özdeşliktirler ve $\phi_1(\mathbf{0}) = \mathbf{v}$ olur. Demek ki sınıflar açıktır. $N$ bağlantılı olduğu için tek bir sınıf vardır.

*Birkaç nokta, $n \geq 2$.* Onları birbiri ardına taşırız. Son dönüşümü $j < i$ için $x_j$'yi $y_j$'ye götüren bir aile bulunduğunu varsayalım ve $x'$, $x_i$'nin görüntüsü olsun. $N' = N \setminus \{y_1, \dots, y_{i-1}\}$ kümesi $x'$ ve $y_i$'yi içerir ve @prop:trnv-complement gereğince bağlantılıdır, çünkü noktaların koboyutu $n \geq 2$'dir. Demek ki $N'$ üzerinde $x'$'i $y_i$'ye götüren bir aile vardır. Bu aile, $N'$'nin kompakt bir alt kümesinin dışında özdeşliktir. Bu yüzden özdeşlikle $N$'ye devam eder ve $y_1, \dots, y_{i-1}$ noktalarını sabit bırakır. İki ailenin bileşkesini alın.
:::

Madde 1'deki gibi bir aile, kompakt destekli bir izotopidir. $1$ boyutunda lemma iki nokta için yanlıştır: $\mathbb{R}$'nin özdeşliğe izotop olan bir difeomorfizması noktaların sırasını korur.

## Teorem

$W$, boyutu $n + 1$ olan kompakt, yönlendirilmiş bir manifold ise $\partial W$'nin birkaç bileşeni olabilir. Bir $\partial W \to S^n$ dönüşümünün derecesi $I(f, \{y\})$ sayısıdır, dolayısıyla bileşenler üzerindeki derecelerin toplamıdır.

::: theorem thm:oint-hopf-degree (Hopf derece teoremi) {lean="none: Mathlib has no degree of maps between manifolds"}
$n \geq 1$ olsun.

1. $W$, boyutu $n + 1$ olan kompakt, bağlantılı, yönlendirilmiş ve sınırı olan bir manifold olsun. Sürekli bir $f \colon \partial W \to S^n$ dönüşümü ancak ve ancak $\deg f = 0$ ise sürekli bir $W \to S^n$ dönüşümüne genişler.
2. $M$, boyutu $n$ olan kompakt, bağlantılı, yönlendirilmiş ve sınırı olmayan bir manifold olsun. Sürekli iki $f_0, f_1 \colon M \to S^n$ dönüşümü ancak ve ancak $\deg f_0 = \deg f_1$ ise homotoptur.
3. Madde 2'deki gibi bir $M$ için her tam sayı bir $M \to S^n$ dönüşümünün derecesidir.
:::

Bu teoreme **Hopf derece teoremi** (Hopf degree theorem) denir. $f$ genişliyorsa @thm:oint-boundary gereğince $\deg f = 0$ olur. Madde 1'in geri kalanı iki adımdan oluşur. Adım 1, yuvar durumudur ve $n$ üzerinden tümevarımla yapılır. @fig:oint-hopf, $n = 1$ için her iki adımın fikrini gösterir.

::: figure fig:oint-hopf {fig=g9-oint-hopf width=1}
(a) Düzleme giden bir dönüşümün dört sıfırı bir yuvarın içine taşınıyor. İşaretlerinin toplamı $0$'dır. (b) Yuvar üzerinde, her işaretten bir sıfırı olan $f$ dönüşümü. Çember üzerinde yönünün derecesi $0$'dır. (c) Çember üzerinde aynı değerleri alan, sıfırı olmayan bir $g$ dönüşümü. Yuvarın içinde $f$'nin yerine $g$'yi koyarız.
:::

::: proof (Adım 1. Derecesi $0$ olan bir $f \colon S^n \to S^n$ dönüşümü $D^{n+1}$'e genişler)
@prop:htpy-nullhomotopic-extends gereğince bu, $f$'nin sabit bir dönüşüme homotop olduğunu söyler.

*$n = 1$ durumu.* $S^1$, $\mathbb{C}$ içindeki birim çember olsun. $f(e^{is}) = e^{i g(s)}$ olan sürekli bir $g \colon \mathbb{R} \to \mathbb{R}$ vardır ve bir $d$ tam sayısı için $g(s + 2\pi) = g(s) + 2\pi d$ olur. $e^{i((1 - t) g(s) + t d s)}$ dönüşümleri $f$'den $z \mapsto z^d$ dönüşümüne bir homotopidir. $d \neq 0$ için bu dönüşümün $1$ üzerinde $|d|$ noktası vardır ve her birinin işareti $d$'nin işaretidir, dolayısıyla her $d$ için $\deg f = d$ olur. $d = 0$ ise $z \mapsto z^d$ sabittir.

*$n \geq 2$ için $n - 1$'den $n$'ye adım.* @thm:trnv-whitney-approximation gereğince $f$'yi pürüzsüz alabiliriz. @thm:pou-sard gereğince $f$'nin iki farklı $a$ ve $b$ regüler değeri vardır. $f$, $a$ değerini almıyorsa $f$, büzülebilir olan $S^n \setminus \{a\}$ uzayına giden bir dönüşümdür ve ispat biter. Öbür durumda $f^{-1}(a)$ ve $f^{-1}(b)$ sonludur ve $U = S^n \setminus f^{-1}(b)$ bağlantılıdır (@prop:trnv-complement). $U$'nun bir haritasında kapalı bir $B$ yuvarı seçin. @lem:oint-move-points gereğince, $U$ içinde kompakt destekli öyle bir $\phi_t$ ailesi vardır ki $\phi_1$, $f^{-1}(a)$'nın noktalarını $B$'nin içine getirir. $f \circ \phi_1^{-1}$ dönüşümü $f$'ye homotoptur. Bu yüzden $f^{-1}(a)$'nın $B$'nin içinde bulunduğunu ve $f(B)$'nin $b$'yi içermediğini varsayabiliriz.

$S^n \setminus \{b\}$ ile $\mathbb{R}^n$'yi, yönlendirmeyi koruyan ve $a$'yı $\mathbf{0}$'a götüren bir difeomorfizmayla özdeşleştirin. Böylece $f|_B$, bir $F \colon B \to \mathbb{R}^n$ dönüşümüdür. Sıfırları $f^{-1}(a)$'nın noktalarıdır ve $\det dF$'nin bu noktalardaki işaretlerinin toplamı $\deg f = 0$'dır. @lem:oint-direction gereğince $F/|F| \colon \partial B \to S^{n-1}$ dönüşümünün derecesi $0$'dır. $n - 1$ durumu gereğince bu dönüşüm bir $u \colon B \to S^{n-1}$ dönüşümüne genişler. $c \colon B \to (0, \infty)$ sürekli olsun ve $\partial B$ üzerinde $c = |F|$ olsun. O zaman $g = cu$'nun sıfırı yoktur ve $\partial B$ üzerinde $g = F$ olur. $\mathbb{R}^n$ içindeki $(1 - t)F + tg$ homotopisi $\partial B$ üzerinde sabittir. Demek ki $f$, $B$ üzerinde $g$, $B$'nin dışında $f$ olan dönüşüme homotoptur. Bu dönüşüm $a$ değerini almaz, dolayısıyla bir sabite homotoptur.
:::

::: proof (Adım 2. Derecesi $0$ olan bir $f \colon \partial W \to S^n$ dönüşümü $W$'ye genişler)
*Sıfırları olan bir genişleme.* $f$'yi $\mathbb{R}^{n+1}$'e giden bir dönüşüm olarak görürüz. Her koordinat için Tietze teoremi (@thm:ury-tietze) gereğince $f$, sürekli bir $F \colon W \to \mathbb{R}^{n+1}$ dönüşümüne genişler. @prop:pou-cutoff gereğince $|F| \leq 5/8$ olan yerde $1$, $|F| \geq 3/4$ olan yerde $0$ olan pürüzsüz bir $\rho \colon W \to [0, 1]$ vardır. @thm:trnv-whitney-approximation ve @thm:pou-sard gereğince, $|G - F| < 1/4$ olan ve $\mathbf{0}$ noktası regüler değeri olan pürüzsüz bir $G \colon W \to \mathbb{R}^{n+1}$ vardır. $F_1 = F + \rho (G - F)$ olsun. $\partial W$ üzerinde $|F| = 1$'dir, dolayısıyla $F_1 = f$ olur. $|F| \geq 5/8$ olan yerde $|F_1| > 3/8$ olur. $|F| < 5/8$ olan yerde $F_1 = G$ olur. Demek ki $F_1$'in sonlu sayıda sıfırı vardır ve hepsi $W \setminus \partial W$ içindedir. Hiç sıfırı yoksa $F_1/|F_1|$ aranan genişlemedir.

*Bir yuvarın içine.* $W \setminus \partial W$ manifoldu bağlantılıdır. Gerçekten de $\partial W$'nin her noktasının $W$ içinde, $\partial W$ dışında kalan kısmı bağlantılı olan küçük komşulukları vardır, dolayısıyla $W \setminus \partial W$'nin iki açık parçaya bir ayrışımı $W$'nin de bir ayrışımını verirdi. Boyutu $n + 1 \geq 2$'dir. @lem:oint-move-points gereğince $W$'nin, $\partial W$ yakınında özdeşlik olan ve $F_1$'in bütün sıfırlarını bir haritadaki kapalı bir $B$ yuvarının içine getiren bir $\phi$ difeomorfizması vardır. $F_2 = F_1 \circ \phi^{-1}$ ve $u = F_2/|F_2|$ olsun. $u$ dönüşümü, $W$'den $B$'nin içi çıkarılınca kalan küme üzerinde tanımlıdır ve bu manifoldun yönlendirilmiş sınırı $\partial W - \partial B$'dir. @thm:oint-boundary gereğince $\deg u|_{\partial B} = \deg f = 0$ olur. Adım 1 gereğince $u|_{\partial B}$ dönüşümü $B$'ye genişler. Bu, $B$'nin dışındaki $u$ ile birlikte $f$'nin $W$'ye bir genişlemesidir.
:::

::: proof (Madde 2 ve 3)
$W = [0, 1] \times M$ olsun ve $f$, $\{0\} \times M$ üzerinde $f_0$, $\{1\} \times M$ üzerinde $f_1$ olsun. $f_0$'dan $f_1$'e bir homotopi, $f$'nin $W$'ye bir genişlemesidir. $\partial W = \{1\} \times M - \{0\} \times M$ olduğu için $\deg f = \deg f_1 - \deg f_0$ olur. Demek ki madde 2, bu $W$ için madde 1'dir.

Madde 3 için $q = (\mathbf{0}, 1) \in S^n$ olsun ve $B \subset \mathbb{R}^n$ kapalı birim yuvar olsun. Şu biçimde pürüzsüz bir $c \colon B \to S^n$ dönüşümü vardır:
$$ c(\mathbf{x}) = \Bigl( \sin(\pi s(|\mathbf{x}|)) \, \frac{\mathbf{x}}{|\mathbf{x}|}, \; -\cos(\pi s(|\mathbf{x}|)) \Bigr) , $$ {#eq:oint-collapse}
burada $0$ yakınında $s(r) = r$, $[0, 3/4)$ üzerinde $s' > 0$ ve $[3/4, 1]$ üzerinde $s = 1$'dir. Bu dönüşüm $\partial B$ yakınında $q$'dur ve $3/4$ yarıçaplı açık yuvarı $S^n \setminus \{q\}$ üzerine difeomorfik olarak götürür. Gerekirse $B$'nin bir yansımasından sonra, determinantlarının işareti istediğimiz işaret olur. $d \neq 0$ için $M$'nin pozitif haritalarında $|d|$ tane ayrık kapalı yuvar alın. $f$, her yuvar üzerinde $d$'nin işaretini taşıyan böyle bir $c$ dönüşümü olsun ve yuvarların dışında $f = q$ olsun. O zaman $f$ pürüzsüzdür ve her $y \neq q$, aynı işaretli $|d|$ noktası olan bir regüler değerdir. Demek ki $\deg f = d$ olur. $d = 0$ için sabit bir dönüşüm alın.
:::

::: example ex:oint-torus-sphere (Kürelerin görmediği bir dönüşüm)
$f \colon T^2 \to S^2$, madde 3'ün $d = 1$ için verdiği dönüşüm olsun. $\alpha \colon S^k \to T^2$ sürekli olsun, $k \geq 1$. $k = 1$ için $f \circ \alpha$ dönüşümü bir sabite homotoptur, çünkü $\pi_1(S^2)$ aşikârdır. $k \geq 2$ için $\alpha$ dönüşümü, büzülebilir olan düzleme yükselir. Demek ki bir küreden çıkan her $\alpha$ dönüşümü için $f \circ \alpha$ bir sabite homotoptur. Ama $\deg f = 1$'dir, dolayısıyla $f$ bir sabite homotop değildir. Teorem gereğince $T^2 \to S^2$ dönüşümlerinin homotopi sınıfları tam olarak tam sayılardır.
:::

*Yönlendirmeyi nerede kullandık?* $M$ kompakt, bağlantılı ve sınırı olmayan, ama yönlendirilemez bir manifold olsun. O zaman tam sayılar kaybolur ve *iki $M \to S^n$ dönüşümü ancak ve ancak $2$ modülüne göre dereceleri aynı ise homotoptur*. Bir yön @thm:pou-mod2-degree ile verilir. Öbür yönün fikri şudur. $n \geq 1$ için $W = [0, 1] \times M$ olsun ve Adım 2'yi tekrarlayın. Şimdi $F_1$'in sıfırlarının sayısı, $2$ modülüne göre aynı sayım gereğince çifttir. Bir yol boyunca $B$'nin içine taşınan bir sıfır, $B$'nin yönlendirmesine göre bir işaretle varır. Yolu, yönlendirmeyi ters çeviren bir ilmek boyunca dolaştırın; sıfır öbür işaretle varır. Böylece işaretlerin yarısının $+1$ olmasını sağlayabiliriz. Toplam $0$'dır ve ispat önceki gibi devam eder.

::: check chk:oint-hopf
1. $S^3$'ün antipodal dönüşümü özdeşliğe homotop mudur? Peki $S^2$'ninki?
2. $W$, iki delikli bir disk olsun. Hiçbir bileşen üzerinde sabit olmayan ve $W$'ye genişleyen bir $\partial W \to S^1$ dönüşümü verin.
3. Tümevarım, $n - 1 \geq 1$ olduğunu nerede kullanır?
:::
