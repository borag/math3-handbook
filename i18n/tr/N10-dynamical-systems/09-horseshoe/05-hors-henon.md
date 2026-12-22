---
title: Hénon dönüşümü
source: content/N10-dynamical-systems/09-horseshoe/05-hors-henon.md
source_hash: "ccade7d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 9.1'deki at nalı elle kurulmuştu. Bu kısım, tek bir kuadratik formülle verilen bir dönüşümde, yani @ex:hgr-henon içindeki Hénon dönüşümünde bir at nalı bulur ve at nalının dönüşümdeki küçük değişikliklerde korunduğunu ispatlar. İspat, diziler üzerinde bir büzülmedir ve her periyodik nokta için bir algoritma verir.

## Dönüşüm

::: definition def:hors-henon-map (Hénon dönüşümü)
Gerçek $a$ ve $b \ne 0$ için **Hénon dönüşümü** (Hénon map) şudur:
$$ H(x, y) = (1 - a x^2 + y, \ b x) , \qquad H^{-1}(x, y) = \Big( \frac{y}{b}, \ x - 1 + \frac{a y^2}{b^2} \Big) . $$ {#eq:hors-henon}
:::

$H^{-1}$ formülü bileşke alınarak kontrol edilir (@exr:hors-henon-inverse), dolayısıyla $H$ düzlemin bir difeomorfizmasıdır. Türevinin determinantı her noktada $-b$'dir. Bu yüzden $H$ alanları $\lvert b \rvert$ ile çarpar ve $b > 0$ ise yönlendirmeyi ters çevirir.

$a > 0$ için $L(x, y) = (ax, ay/b)$ değişken değişikliği $L \circ H = F \circ L$ eşitliğini verir. Burada
$$ F(u, w) = (a - u^2 + b w, \ u) , \qquad F^{-1}(u, w) = \Big( w, \ \frac{u - a + w^2}{b} \Big) . $$ {#eq:hors-henon-f}
Gerçekten, iki taraf da $(x, y)$ noktasını $(a - a^2 x^2 + ay, \ ax)$ noktasına gönderir. Demek ki $H$ ile $F$ eşleniktir ve $F$ ile çalışırız. Bir $F^k(z) = (u_k, u_{k-1})$ yörüngesi, şu bağıntıyı sağlayan iki yönlü bir diziyle aynı şeydir:
$$ u_{k+1} = a - u_k^2 + b u_{k-1} \qquad (k \in \mathbb{Z}) . $$ {#eq:hors-henon-recurrence}

## At nalı

$\beta = 1 + \lvert b \rvert$ olsun. $R > 0$, $R^2 = a + \beta R$ denkleminin çözümü olsun, yani $R = (\beta + \sqrt{\beta^2 + 4a})/2$. Ayrıca $Q = [-R, R]^2$ olsun. Bir yörüngenin tamamı $Q$ içinde kalıyorsa @eq:hors-henon-recurrence gereğince
$$ u_k^2 = a - u_{k+1} + b u_{k-1} \ge a - \beta R = m^2 , \qquad m = \sqrt{a - \beta R} , $$ {#eq:hors-floor}
olur (bu, $a > \beta R$ olduğunda geçerlidir). Böylece $Q$ içindeki hiçbir yörünge $u = 0$ doğrusuna yaklaşmaz ve $u_k$'nin işareti bir koddur. @fig:hors-henon-square, $a = 5$ ve $b = 0.3$ için bunun arkasındaki resmi gösterir; burada $R = 2.97863$ ve $m = 1.06197$'dir. Orada $F(Q)$, $Q$'yu iki yatay şeritte kesen bükülmüş bir banttır ve $F^{-1}(Q)$ onu iki düşey şeritte keser, tıpkı @fig:hors-opening içindeki gibi.

::: figure fig:hors-henon-square {fig=n10-hors-henon-square panels=2 width=1.0}
@eq:hors-henon-f ile verilen $F$ dönüşümü, $a = 5$ ve $b = 0.3$ için, $R = 2.97863$ olan $Q = [-R, R]^2$ karesi üzerinde. (a) Kesikli çizgiyle $Q$ ve görüntüsü $F(Q)$, yani bir parabol gibi bükülmüş bir bant. (b) $F(Q) \cap Q$ yatay şeritleri, $F^{-1}(Q) \cap Q$ düşey şeritleri ve $F^8(z) = z$ olan $256$ tane $z$ noktası; bu noktalar dört kesişimde yer alır.
:::

::: theorem thm:hors-henon (Hénon dönüşümünde bir at nalı)
$b \ne 0$ olsun ve
$$ a > \tfrac14 (5 + 2\sqrt5)\, \beta^2 . $$ {#eq:hors-threshold}
$\Lambda_F$, her $k \in \mathbb{Z}$ için $F^k(z) \in Q$ olan $z$ noktalarının kümesi olsun. $z \in \Lambda_F$ için, $F^k(z)$ noktasının birinci koordinatı $u_k$ negatifse $h(z)_k = 0$, pozitifse $h(z)_k = 1$ olsun. O zaman $h$, $\Lambda_F$ kümesinden $\Sigma_2^{\mathbb{Z}}$ kümesi üzerine bir homeomorfizmadır, $h \circ F = \sigma \circ h$ sağlanır ve $\Lambda_F$, $F$'nin bir hiperbolik kümesidir.
:::

::: proof
Önce, @eq:hors-threshold koşulu $m > \beta/2$ koşuludur. $a - \beta R$ sayısı $a$ ile artar, çünkü $dR/da = 1/(2R - \beta)$ ve $R > \beta$'dır. $a = \frac14 (5 + 2\sqrt5) \beta^2$ için $\beta^2 + 4a = (1 + \sqrt5)^2 \beta^2$ olur, dolayısıyla $R = \frac12 (2 + \sqrt5) \beta$ ve $a - \beta R = \frac14 \beta^2$ bulunur. Yani ancak ve ancak @eq:hors-threshold sağlanıyorsa $m^2 > \frac14 \beta^2$ olur. $\theta = \beta / (2m) < 1$ olsun.

$s \in \Sigma_2^{\mathbb{Z}}$ seçin. $s_k = 0$ ise $\epsilon_k = -1$, $s_k = 1$ ise $\epsilon_k = 1$ olsun. $X_s$, her $k$ için $\epsilon_k u_k \in [m, R]$ olan gerçek $u$ dizilerinin kümesi olsun; uzaklık $\lVert u - u' \rVert = \sup_k \lvert u_k - u'_k \rvert$ olsun. Bu uzay tamdır. Şunu tanımlayın:
$$ T_s(u)_k = \epsilon_k \sqrt{a - u_{k+1} + b u_{k-1}} . $$ {#eq:hors-contraction}
$u \in X_s$ için kökün içindeki sayı $a - \beta R = m^2$ ile $a + \beta R = R^2$ arasındadır, dolayısıyla $T_s$, $X_s$'yi kendi içine gönderir. $\lvert \sqrt{A} - \sqrt{B} \rvert = \lvert A - B \rvert / (\sqrt{A} + \sqrt{B}) \le \lvert A - B \rvert / (2m)$ eşitsizliğinden $\lVert T_s(u) - T_s(u') \rVert \le \theta \lVert u - u' \rVert$ elde ederiz. @thm:cmap-banach gereğince $T_s$'nin $X_s$ içinde tek bir sabit noktası vardır.

$T_s$'nin $X_s$ içindeki bir sabit noktası @eq:hors-henon-recurrence bağıntısını sağlar, yani işaretleri $s$ olan ve $Q$ içinde kalan bir yörüngedir. Tersine, işaretleri $s$ olan ve $Q$ içinde kalan bir yörünge @eq:hors-floor gereğince $X_s$ içindedir ve $T_s$'nin bir sabit noktasıdır. Demek ki $h$ birebir örtendir. $F(z)$ noktasının kodu, $z$ noktasının kaydırılmış kodudur, dolayısıyla $h \circ F = \sigma \circ h$ olur. Her $u_k$, $z$'nin sürekli bir fonksiyonudur ve $\Lambda_F$ üzerinde sıfır olmaz. Bu yüzden her $h(z)_k$ yerel olarak sabittir ve $h$ süreklidir. $\Lambda_F = \bigcap_k F^{-k}(Q)$ kümesi kapalı ve sınırlıdır, yani kompakttır; dolayısıyla $h$ bir homeomorfizmadır.

Hiperbolikliği göstermek için @prop:hors-cones kullanın. Türevler şunlardır:
$$ DF(u, w) = \begin{pmatrix} -2u & b \\ 1 & 0 \end{pmatrix} , \qquad DF^{-1}(u, w) = \begin{pmatrix} 0 & 1 \\ 1/b & 2w/b \end{pmatrix} . $$
$\Lambda_F$ içindeki bir noktada $\lvert u \rvert$ ve $\lvert w \rvert$ en az $m$'dir. $\lvert v_2 \rvert \le \lvert v_1 \rvert$ ise $DF\,v$ vektörünün birinci koordinatının modülü en az $(2m - \lvert b \rvert) \lvert v_1 \rvert$, ikinci koordinatı ise $v_1$'dir. $\lvert v_1 \rvert \le \lvert v_2 \rvert$ ise $DF^{-1} v$ vektörünün birinci koordinatı $v_2$, ikinci koordinatının modülü ise en az $(2m - 1) \lvert v_2 \rvert / \lvert b \rvert$'dir. $2m > \beta$ olduğundan iki çarpan da $1$'i aşar. Böylece (U) ve (S), $\mu = \min(2m - \lvert b \rvert, (2m - 1)/\lvert b \rvert) > 1$ ile sağlanır.
:::

Teorem ve eşiği Devaney ile Nitecki'ye aittir [@devaney1979]. $a = 5$ ve $b = 0.3$ için @eq:hors-threshold eşiği $4.00198$'dir ve $\theta = 0.61207$, $2m - \lvert b \rvert = 1.82395$ ile $(2m - 1)/\lvert b \rvert = 3.74648$ bulunur. @fig:hors-cones, $p_1 = (1.91329, 1.91329)$ sabit noktasında $C^u$ konisini ve görüntüsünü gösterir.

::: figure fig:hors-cones {fig=n10-hors-cones panels=2 width=1.0}
$a = 5$, $b = 0.3$ için $F$ dönüşümünün koni testi. (a) $Q$ karesi, $\Lambda_F$ kümesini içeren $m \le \lvert u \rvert \le R$ bantları, $F^8(z) = z$ olan $256$ nokta ve $p_0$ ile $p_1$ sabit noktaları. (b) $C^u = \{ \lvert v_2 \rvert \le \lvert v_1 \rvert \}$ konisi ve $DF(p_1)$ altındaki görüntüsü; bu görüntü, kararsız $E^u$ doğrusunun çevresinde ince bir konidir.
:::

## At nalını hesaplamak

İspat bir algoritmadır. Periyodik bir kod periyodik bir dizi verir ve $T_s$, indisler $n$ modülünde okunarak $u_0, \ldots, u_{n-1}$ olmak üzere $n$ sayıya etki eder. Büzülme $\theta$ hızıyla yakınsar, ardından Newton yönteminin birkaç adımıyla tam duyarlığa ulaşılır.

::: algorithm alg:hors-periodic (Verilen koda sahip periyodik nokta)
1. @eq:hors-threshold koşulunu kontrol edin ve $k = 0, \ldots, n - 1$ için $u_k = \epsilon_k R$ alın.
2. $u$ yerine, indisler $n$ modülünde olmak üzere, @eq:hors-contraction ile verilen $T_s(u)$ değerini yazın; bunu altmış kez yapın.
3. $G(u)_k = u_{k+1} - a + u_k^2 - b u_{k-1}$ üzerinde Newton yönteminin üç adımını uygulayın; Jacobi matrisinin köşegeninde $2 u_k$, $(k, k + 1)$ yerinde $1$ ve $(k, k - 1)$ yerinde $-b$ vardır.
4. Noktaları $(u_k, u_{k-1})$ olan yörüngeyi ve en büyük $\lvert G(u)_k \rvert$ değerini döndürün.

```go file=examples/N10/horseshoe/horseshoe.go region=periodic
u := make([]float64, n)
sign := func(k int) float64 {
    if w[k] == 0 {
        return -1
    }
    return 1
}
for k := range u {
    u[k] = sign(k) * Radius(a, b)
}
// the contraction T(u)_k = s_k sqrt(a - u_{k+1} + b u_{k-1})
for it := 0; it < 60; it++ {
    v := make([]float64, n)
    for k := range v {
        v[k] = sign(k) * math.Sqrt(a-u[(k+1)%n]+b*u[(k+n-1)%n])
    }
    u = v
}
// Newton's method on G(u)_k = u_{k+1} - a + u_k^2 - b u_{k-1}
for it := 0; it < 3; it++ {
    du := newton(a, b, u)
    for k := range u {
        u[k] -= du[k]
    }
}
```
:::

$a = 5$ ve $b = 0.3$ için $0$ ve $1$ kodları, $u^2 + (1 - b) u - a = 0$ denkleminin kökleri olan $u = -2.61329$ ve $u = 1.91329$ sabit noktalarını verir. $01$ kodu, $u_0 = -1.80232$ ve $u_1 = 2.50232$ olan $2$ periyotlu yörüngeyi, $001$ kodu ise $(-2.65265, -1.22687, 2.69900)$ yörüngesini verir. Bütün artıklar $10^{-15}$'in altındadır. Program $2^n$ kodun hepsini tarayarak, her $n \le 12$ için $F^n(z) = z$ olan $2^n$ farklı nokta bulur; @prop:symb-two-sided önermesi de bunu öngörür.

İkinci algoritma, $Q$'yu kutulara bölüp her kutuyu ileri ve geri izleyerek, bir tolerans farkıyla $\Lambda_F$ kümesinin kendisini bulur.

::: algorithm alg:hors-henon (Hayatta kalan kutular)
1. $Q$ kutusuyla başlayın.
2. Bir kutuyu aralık aritmetiğiyle $n$ kez ileri ve geri dönüştürün; bunun için @eq:hors-henon-f kullanın ve her işlemi aralıklar üzerindeki değeriyle değiştirin. Görüntülerden biri $Q$'yu kesmezse kutuyu atın.
3. Görüntülerin birinci koordinatlarının işaretlerini $s_{-n} \ldots s_{n-1}$ kodu olarak kaydedin; bir aralık $0$ içeriyorsa oraya bir işaret koyun.
4. Kutu toleranstan büyükse kutuyu uzun kenarı boyunca ikiye bölün ve her yarı için 2. adıma gidin. Kodunda işaret varsa ve kutu toleransın altmış dörtte birinden büyükse de aynısını yapın. Aksi hâlde kutuyu çıktı olarak verin.

```go file=examples/N10/horseshoe/horseshoe.go region=boxes
var visit func(B Box)
visit = func(B Box) {
    c := make([]int, 2*n)
    for _, back := range []bool{false, true} {
        C := B
        for k := 0; k <= n; k++ {
            if k > 0 {
                C = image(a, b, C, back)
            }
            if !meets(C, r) {
                return
            }
            i := n + k
            if back {
                i = n - k
            }
            if i >= 0 && i < 2*n {
                c[i] = signOf(C.U)
            }
        }
    }
    side := math.Max(B.U.Hi-B.U.Lo, B.W.Hi-B.W.Lo)
    if side <= tol && (decided(c) || side <= tol/64) {
        out, codes = append(out, B), append(codes, c)
        return
    }
    if B.U.Hi-B.U.Lo >= B.W.Hi-B.W.Lo {
        mid := (B.U.Lo + B.U.Hi) / 2
        visit(Box{Interval{B.U.Lo, mid}, B.W})
        visit(Box{Interval{mid, B.U.Hi}, B.W})
    } else {
        mid := (B.W.Lo + B.W.Hi) / 2
        visit(Box{B.U, Interval{B.W.Lo, mid}})
        visit(Box{B.U, Interval{mid, B.W.Hi}})
    }
}
visit(Box{Interval{-r, r}, Interval{-r, r}})
```
:::

$a = 5$, $b = 0.3$ ve tolerans $0.01$ için program, $n = 1$ iken uzunluğu $2$ olan $4$ kodu taşıyan $74847$ kutu tutar. $n = 2$ için $16$ kodun hepsini taşıyan $6433$ kutu, $n = 3$ için $64$ kodun hepsini taşıyan $1755$ kutu tutar. Karara bağlanmamış kutu kalmaz. Program en yakına yuvarlar, bu yüzden bu sayısal bir kontroldür, ispat değildir; dışa doğru yuvarlama onu ispat yapardı.

## Kalıcılık

::: theorem thm:hors-persistence (At nalı kalıcıdır)
$a$, @eq:hors-threshold koşulunu sağlasın ve $\varphi \colon \mathbb{R}^2 \to \mathbb{R}$, her yerde $\lvert \varphi \rvert \le \varepsilon$ ve $\lvert \partial_u \varphi \rvert + \lvert \partial_w \varphi \rvert \le \varepsilon$ olan bir $C^1$ fonksiyonu olsun. $G(u, w) = (a - u^2 + b w + \varphi(u, w), \ u)$ olsun. $\varepsilon$ yeterince küçükse, birinci koordinatların işaretleriyle, $G$'nin iki yönlü kaydırmaya eşlenik olduğu bir $\Lambda_G$ kompakt kümesi vardır. Yani $\Lambda_G$ üzerinde $G$, $\Lambda_F$ üzerinde $F$'ye eşleniktir.
:::

::: proof
$R'^2 = a + \beta R' + \varepsilon$ ve $m'^2 = a - \beta R' - \varepsilon$ olsun. Küçük $\varepsilon$ için hâlâ $\varepsilon < \lvert b \rvert$ ve $\theta' = (\beta + \varepsilon)/(2m') < 1$ olur, çünkü ikisi de $\varepsilon = 0$ iken sağlanır. $G$ birebirdir: $G(u, w)$ önce $u$'yu verir, sonra $b w + \varphi(u, w)$ değerini verir; bu değer, $\lvert \partial_w \varphi \rvert < \lvert b \rvert$ olduğundan $w$'ya göre kesin monotondur. $Q' = [-R', R']^2$ olsun ve $\Lambda_G$, yörüngeleri $Q'$ içinde kalan noktaların kümesi olsun. @thm:hors-henon ispatını şu $T_s$ ile tekrarlayın:
$$ T_s(u)_k = \epsilon_k \sqrt{a - u_{k+1} + b u_{k-1} + \varphi(u_k, u_{k-1})} . $$
Kökün içindeki sayı $[m'^2, R'^2]$ aralığındadır ve $\varphi$'nin türevleri üzerindeki sınır, değişimine en çok $\varepsilon \lVert u - u' \rVert$ ekler. Böylece $T_s$, $\theta'$ sabitiyle bir büzülme dönüşümüdür.
:::

İspat, yeni noktaların nerede olduğunu da söyler. $u$ ve $u'$ iki $T_s$ dönüşümünün sabit noktalarıysa $\lVert u - u' \rVert \le \lVert T'_s(u) - T_s(u) \rVert / (1 - \theta')$ olur ve bu, $\varepsilon$ ile birlikte küçüktür. Dolayısıyla eşleniklik her noktayı küçük bir miktar kaydırır.

## $a = 1.4$ için çekici

Hénon, $b = 0.3$ için $4.0020$ olan @eq:hors-threshold eşiğinin çok altında kalan $a = 1.4$ ve $b = 0.3$ değerlerini seçti [@henon1976]. Lorenz sisteminin (@eq:dep-lorenz) Poincaré dönüşümü için basit bir model istiyordu. @fig:hors-henon-attractor onun bulduğunu gösterir. $H$'nin kendi içine gönderdiği bir $Q$ dörtgeni verdi; böylece $H^n(Q)$ iç içe geçmiş kompakt kümelerin bir dizisidir. $H$ alanları $0.3$ ile çarptığından $A = \bigcap_n H^n(Q)$ kümesinin alanı $0$'dır ve $Q$'da başlayan her yörünge $A$'ya yaklaşır. Büyütüldüğünde $A$, eğrilerden oluşan bir Cantor kümesine benzer; bu, at nalında görülen katlanmanın izidir.

::: figure fig:hors-henon-attractor {fig=n10-hors-henon-attractor panels=2 width=1.0}
$a = 1.4$ ve $b = 0.3$ için Hénon dönüşümü. (a) Kesikli çizgiyle Hénon'un $Q$ dörtgeni, gölgeli olarak $H(Q)$ görüntüsü ve bir yörüngenin $300000$ noktasından çizilmiş çekici; yörüngenin daha sık uğradığı yerler daha koyudur. (b) Dört milyon noktadan büyütülmüş $[0.60, 0.66] \times [0.17, 0.195]$ kutusu: eğriler birli, ikili ve üçlü gruplar hâlinde gelir ve @ex:hgr-henon içindeki $p = (0.6314, 0.1894)$ eyer sabit noktası bunlardan birinin üzerindedir.
:::

Resimler $A$'nın kaotik olduğunu ispatlamaz. Bu değerlerde yörüngelerin, bir bilgisayarın göremeyeceği kadar uzun periyotlu bir periyodik yörüngeye oturmadığını gösteren bir ispat bilinmiyor. Bölüm 10 bu çekiciye Lyapunov üsleriyle geri döner.

::: check chk:hors-henon
1. $a = 2$ ve $b = \frac12$ için $L \circ H = F \circ L$ eşitliğini $(x, y) = (1, 1)$ noktasında kontrol edin.
2. $b = 0.3$ için $\beta$ değerini, @eq:hors-threshold eşiğini ve $a = 6$ iken $R$ ile $m$ değerlerini hesaplayın.
3. @thm:hors-henon ispatı $a = 4$ ve $b = 0.3$ için neden işlemez?
:::
