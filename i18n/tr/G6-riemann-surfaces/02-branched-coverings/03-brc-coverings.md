---
title: "Dallanmış örtüler ve monodromi"
source: content/G6-riemann-surfaces/02-branched-coverings/03-brc-coverings.md
source_hash: "6f27ee82"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kompakt yüzeylerin sabit olmayan bir holomorf dönüşümü, dal noktalarının dışında, G5 anlamında bir örtü dönüşümüdür. Demek ki dal noktalarından kaçınan bir ilmek, bir lifin noktalarını permüte eder. Bu kısım, yaprakların her dal noktasının üzerinde nasıl buluştuğunu bu permütasyonların belirlediğini gösterir.

## Dal noktalarının dışında örtüler

::: definition def:brc-branched-covering (Dallanmış örtü)
$X$ ve $Y$ kompakt Riemann yüzeyleri olsun. Sabit olmayan bir $f \colon X \to Y$ holomorf dönüşümüne $Y$'nin bir **dallanmış örtü**sü (branched covering) denir. Yaprak sayısı $\deg f$'dir ve dal kümesi, dal noktalarının sonlu $B \subset Y$ kümesidir.
:::

::: lean def:brc-branched-covering
:::

$B$ sonlu olduğundan ve $X$ ile $Y$ bağlantılı yüzeyler olduğundan, $Y \setminus B$ ve $X \setminus f^{-1}(B)$ kümeleri bağlantılı ve açıktır.

::: proposition prop:brc-covering-off-branch (Dal noktalarının dışında bir örtü) {lean="none: the proof uses the degree of a holomorphic map between compact surfaces, which Mathlib does not have"}
$f \colon X \to Y$, derecesi $n$ ve dal kümesi $B$ olan dallanmış bir örtü olsun. O zaman $f$'nin kısıtlaması, @def:covr-covering anlamında, $n$ yapraklı bir $X \setminus f^{-1}(B) \to Y \setminus B$ örtü dönüşümüdür.
:::

::: proof
Lifi $\{ p_1, \dots, p_r \}$ olan bir $q \in Y \setminus B$ alın. Her $e_{p_i}$, $1$'dir, dolayısıyla $r = n$'dir. @thm:brc-degree ispatındaki $U_i$ ve $V$ kümelerini, $V$, $w$ haritasında $B$'nin hiçbir noktasını içermeyen açık bir disk olmak üzere alın. Her $k_i$, $1$'dir, bu yüzden $f$, $U_i \cap f^{-1}(V)$'yi homeomorfizmayla $V$ üzerine gönderir. Bu $n$ küme ayrıktır ve birleşimleri $f^{-1}(V)$'dir. Demek ki $V$ düzgün örtülür.
:::

Bir dal noktasının çevresindeki küçük bir diskin üzerinde resim, @fig:brc-opening içindeki resmin yinelenmesidir. $b \in B$ olsun, $b$'de $w(b) = 0$ olan bir $w$ haritası alın ve $D$, $B$'nin başka noktasını içermeyen $|w| < \delta$ diski olsun. $\delta$ küçükse @thm:brc-degree ispatı
$$ f^{-1}(D) = U_1 \sqcup \dots \sqcup U_r , $$ {#eq:brc-over-disc}
verir; burada $U_i$, $b$'nin üzerindeki $p_i$ noktasının çevresinde, $z_i$ haritalı bir disktir ve $U_i$ üzerinde $f$, $k_i = e_{p_i}$ olmak üzere $z_i \mapsto z_i^{k_i}$'dir.

## Monodromi

Bir $y_0 \in Y \setminus B$ taban noktası sabitleyin ve $F = f^{-1}(y_0)$ lifinin noktalarını $1, \dots, n$ diye numaralayın. $Y \setminus B$ içinde $y_0$'daki bir $\gamma$ ilmeği ve bir $x \in F$ noktası için $x \cdot [\gamma]$, $\gamma$'nın $x$'te başlayan yükseltmesinin sonu olsun (@cor:covr-path-lifting). @eq:covr-fiber-action gereğince bu, $\pi_1(Y \setminus B, y_0)$'ın $F$ üzerinde sağdan bir etkisidir. Permütasyonları da sağdan etki ettirir ve $x$'in $\sigma$ altındaki görüntüsü için $x^\sigma$ yazarız. $\sigma \tau$ çarpımı önce $\sigma$, sonra $\tau$ demektir.

::: definition def:brc-monodromy (Monodromi)
$f$'nin **monodromi temsili** (monodromy representation) şu homomorfizmadır:
$$ \rho \colon \pi_1(Y \setminus B, y_0) \to S_n , \qquad x^{\rho [\gamma]} = x \cdot [\gamma] . $$ {#eq:brc-monodromy}
Bunun görüntüsüne $f$'nin **monodromi grubu** (monodromy group) denir.
:::

::: lean def:brc-monodromy
:::

İlmeklerin bir çarpımı yükseltmelerin çarpımına yükseldiğinden $\rho([\gamma][\delta]) = \rho[\gamma] \, \rho[\delta]$ olur. $F$'nin başka bir numaralanması $\rho$'yu tek bir permütasyonla eşler. Başka bir taban noktasına giden bir yol da, yükseltme yoluyla, aynısını yapar. Monodromi grubu geçişlidir, çünkü @prop:covr-sheets ispatındaki gibi $X \setminus f^{-1}(B)$ yol bağlantılıdır.

Şimdi $Y = \mathbb{P}^1$ ve $B = \{ b_1, \dots, b_m \}$ olsun. $b_i$'lerin çevresinde ayrık kapalı $D_i$ diskleri ve $y_0$'dan $\partial D_i$ çemberinin bir noktasına giden $c_i$ yayları seçin. Yaylar yalnızca $y_0$'da kesişir, $y_0$'dan saatin tersi yönünde $c_1, \dots, c_m$ sırasıyla çıkar ve disklerle yalnızca uçlarında kesişir. $\gamma_i$, $c_i$ boyunca giden, $\partial D_i$'nin çevresinde saatin tersi yönünde bir kez dönen ve $c_i$ boyunca geri gelen ilmek olsun. Bunlar $B$ için standart ilmeklerdir (@fig:brc-monodromy). $b_i$'deki yerel monodromi $\sigma_i = \rho[\gamma_i]$'dir.

::: proposition prop:brc-monodromy-product (Yerel monodromi) {lean="none: Mathlib does not make the Riemann sphere a complex manifold and has no generators of the fundamental group of a punctured sphere"}
$f \colon X \to \mathbb{P}^1$, derecesi $n$ olan ve dal kümesi $B = \{ b_1, \dots, b_m \}$ içinde olan dallanmış bir örtü, $\sigma_1, \dots, \sigma_m$ de yerel monodromileri olsun.

1. $\sigma_i$ permütasyonunun, $b_i$'nin üzerindeki her $p$ noktası için uzunluğu $e_p$ olan yalnız bir devri vardır.
2. $\sigma_1 \sigma_2 \cdots \sigma_m = 1$ olur.
3. $\sigma_1, \dots, \sigma_m$ permütasyonları monodromi grubunu üretir, dolayısıyla $S_n$'nin geçişli bir alt grubunu üretir.
:::

::: proof
1. $D_i$'yi @eq:brc-over-disc içindeki gibi bir $D$ diskinin içinde alın ve $y_1$, $w(y_1) = c \ne 0$ olmak üzere $c_i$'nin ucu olsun. $U_j$ içinde $y_1$'in üzerindeki noktalar $z_j^{k_j} = c$'nin $k_j$ köküdür. $w$, $|w| = |c|$ çemberi boyunca dönerken, $a$ kökünden başlayan yükseltme $a e^{2 \pi i / k_j}$'ye gider. Demek ki $\partial D_i$'nin çevresindeki ilmek, $y_1$'in üzerindeki lifi, her $j$ için uzunluğu $k_j$ olan tek bir devirle permüte eder. $c_i$'yi yükseltmek $y_0$'ın üzerindeki lifi $y_1$'in üzerindeki life taşır, bu yüzden $\sigma_i$ bu permütasyona eşleniktir ve devir uzunlukları aynıdır.

2. $E$, $\mathbb{P}^1$ içinde $D_i$'leri ve yayları içeren, $y_0$ sınır çemberinin üzerinde olan kapalı bir disk olsun. $\gamma_1 \cdots \gamma_m$ ilmeği $E \setminus B$ içinde, $y_0$'dan başlayarak bir kez dolaşılan $E$'nin sınırına homotoptur: ilmeği, $E$'nin ardışık yaylar arasındaki bölgeleri boyunca dışarıya itin. $E$'nin sınırı aynı zamanda, $B$'nin hiçbir noktasını içermeyen $\mathbb{P}^1 \setminus \operatorname{int} E$ kapalı diskinin sınırıdır. Demek ki $\mathbb{P}^1 \setminus B$ içinde sıfıra homotoptur ve $\sigma_1 \cdots \sigma_m = \rho(1) = 1$ olur.

3. $\mathbb{P}^1 \setminus B$ kümesi, $b_m$'yi $\infty$'a gönderen bir Möbius dönüşümüyle, düzlemden $m - 1$ noktanın çıkarılmasıyla elde edilen kümeye homeomorftur. @ex:svk-figure-eight örneğindeki gibi, düzlemden $m - 1$ noktanın çıkarılmasıyla elde edilen kümenin temel grubu serbesttir ve noktaların teker teker çevresinde dönen ilmeklerle üretilir (@prop:svk-wedge). Homotopi farkıyla bu ilmekler $\gamma_1, \dots, \gamma_{m-1}$'dir, bu yüzden $\sigma_i$'ler $\rho$'nun görüntüsünü üretir.
:::

İspat daha fazlasını gösterir: $\pi_1(\mathbb{P}^1 \setminus B, y_0)$, $\gamma_1, \dots, \gamma_{m-1}$ üzerinde serbesttir ve $\gamma_m = (\gamma_1 \cdots \gamma_{m-1})^{-1}$ olur. Madde 1 her $Y$ için geçerlidir: $b$'deki yerel monodrominin devir tipi, $b$'nin üzerindeki katlılıkları listeler.

::: figure fig:brc-monodromy {fig=g6-brc-monodromy width=0.62}
$y^2 = x^5 - 1$'in yüzeyi üzerindeki $x$'in, $x$'in düzleminde görülen altı dal noktası: beşinci dereceden birim kökler ve çizimin dışındaki $\infty$. $y_0 = 0$'dan çıkan $\gamma_1, \dots, \gamma_5$ standart ilmekleri köklerin çevresinde, $\gamma_6$ ise $\infty$'un çevresinde döner. Her biri $y$'nin iki değerinin yerini değiştirir.
:::

::: example ex:brc-monodromy-examples (Dört dönüşümün monodromisi)
$B = \{ 0, \infty \}$ ile $z \mapsto z^n$ için, $1$'in üzerindeki lif $\zeta^j \mapsto j + 1$ ile numaralandığında, $0$'ın çevresindeki ilmek, Kısım 2.1'deki gibi, bir $n$-devir verir: $\sigma_0 = (1 \, 2 \, \cdots \, n)$. Madde 2, $\sigma_\infty = \sigma_0^{-1}$ verir.

$y^2 = x^5 - 1$'in yüzeyi üzerindeki $x$ için $y_0 = 0$'ın üzerindeki lif $\{ (0, i), (0, -i) \}$'dir. Altı dal noktasının her birinin üzerinde $e = 2$ olan yalnız bir nokta vardır, bu yüzden her $\sigma_i$, $(1 \, 2)$ transpozisyonudur ve gerçekten de $(1 \, 2)^6 = 1$ olur. $\wp$ fonksiyonu için de, dört dal noktasında, $\sigma_i = (1 \, 2)$'dir.

$C_d$ Fermat eğrisi için $x = 0$'ın üzerindeki lif, $\omega = e^{2 \pi i / d}$ olmak üzere $\{ (0 : \omega^j : 1) \}$'dir. $\zeta^d = 1$ olan $x = \zeta$ yakınında $1 - x^d$ fonksiyonunun basit bir sıfırı vardır. Demek ki $\zeta^k$'nin çevresindeki $\gamma_k$ boyunca $y = (1 - x^d)^{1/d}$ değeri $\omega$ ile çarpılır. Her $\sigma_k$, $d$ modülünde $j \mapsto j + 1$ kaydırmasıdır; bu bir $d$-devirdir ve $d$ kaydırmanın çarpımı $1$'dir.
:::

Go paketi `monodromy`, bu permütasyonları, $F(x, y) = 0$'ın $y$ köklerini $\gamma_i$ ilmekleri boyunca @alg:rsurf-continue algoritmasının devamıyla izleyerek hesaplar.

::: algorithm alg:brc-monodromy (Devamla monodromi) {lean="none: the proof that the method is correct needs bounds on the distance between the roots along the path, which Mathlib does not have"}
Girdi: $y$'ye göre derecesi $n$ olan bir $F(x, y)$ polinomu, bir $x_0$ taban noktası ve $x_0$'da, dal değerlerinden kaçınan çokgensel bir $\gamma$ ilmeği.

1. $F(x_0, y) = 0$'ın $n$ kökünü, $y_1, \dots, y_n$'yi hesaplayın ve $Y_j = y_j$ alın.
2. $\gamma$ boyunca $x$'ten $x'$'ye, köklerin aralarındaki en küçük uzaklığın yarısından az hareket edeceği kadar kısa adımlarla yürüyün. Her adımda her $Y_j$'nin yerine, $F(x', y) = 0$'ın ona en yakın olan, Newton yöntemiyle iyileştirilmiş kökünü koyun.
3. Sonunda $Y_j$, $F(x_0, y) = 0$'ın bir $y_{\sigma(j)}$ köküdür. $j \mapsto \sigma(j)$ permütasyonunu çıktı olarak verin.
:::

```go file=examples/G6/monodromy/monodromy.go region=loop
// Monodromy follows the roots of F(x, y) = 0 along the closed polygon
// loop[0], loop[1], ..., loop[0] and returns the permutation sigma with
// sigma[j] = k when the root roots[j] at loop[0] ends at roots[k].
func Monodromy(F Curve, loop []complex128) (sigma []int, roots []complex128, err error) {
    roots, err = Roots(F(loop[0]))
    if err != nil {
        return nil, nil, err
    }
    Y := append([]complex128(nil), roots...)
    for s := range loop {
        p, q := loop[s], loop[(s+1)%len(loop)]
        for t, h := 0.0, 1.0/16; t < 1; {
            h = math.Min(h, 1-t)
            a := F(p + complex(t+h, 0)*(q-p))
            Z, ok := make([]complex128, len(Y)), true
            for j := range Y {
                Z[j], ok = newton(a, Y[j])
                if !ok || cmplx.Abs(Z[j]-Y[j]) >= minDist(Y)/2 {
                    ok = false
                    break
                }
            }
            if !ok {
                if h /= 2; h < 1e-12 {
                    x := p + complex(t, 0)*(q-p)
                    return nil, nil, fmt.Errorf("monodromy: the loop meets a branch value near %v", x)
                }
                continue
            }
            Y, t, h = Z, t+h, 2*h
        }
    }
    return match(Y, roots)
}
```

::: check chk:brc-coverings
1. @chk:brc-degree içindeki $z \mapsto z^2 + 1/z^2$ hangi noktaların üzerinde bir örtü dönüşümüdür? Yerel monodromilerinin devir tipleri nelerdir?
2. $\mathbb{P}^1$'in derecesi $3$ olan dallanmış bir örtüsünün yerel monodromileri $(1 \, 2)$, $(2 \, 3)$ ve $\sigma_3$'tür. $\sigma_3$'ü ve üçüncü dal noktasının üzerindeki katlılıkları bulun.
3. Derecesi $n$ olan ve $m = 2$ dal noktası olan dallanmış bir örtünün monodromi grubu neden devirlidir?
:::
