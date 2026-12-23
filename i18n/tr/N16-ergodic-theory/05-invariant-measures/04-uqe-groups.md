---
title: "Kompakt grupların dönmeleri"
source: content/N16-ergodic-theory/05-invariant-measures/04-uqe-groups.md
source_hash: "88b1c3f8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kompakt metrik grup, topolojisi kompakt olan ve bir metrikle verilen bir [[topological-group|topolojik grup]]tur. Onu çarpımsal olarak, birim elemanı $e$ olacak biçimde yazarız. Simit, çarpım olarak toplamayla, bir örnektir.

::: definition def:uqe-group-rotation (Grup dönmesi)
$G$ kompakt bir metrik grup ve $a \in G$ olsun. $G$'nin $R_a(x) = ax$ dönüşümüne $a$ ile **grup dönmesi** (group rotation) denir.
:::

Bu, tersi $R_{a^{-1}}$ olan bir homeomorfizmadır.

::: lemma lem:uqe-closure (Pozitif kuvvetler yeter)
$G$ kompakt bir metrik grup ve $a \in G$ olsun. $\{ a^n : n \ge 1 \}$ kümesinin $H$ kapanışı $G$'nin değişmeli bir alt grubudur.
:::

::: proof
Çarpımların limitleri limitlerin çarpımlarıdır, dolayısıyla $H$ çarpma altında kapalıdır ve $H$'nin herhangi iki elemanı değişmelidir. Kompaktlık gereğince öyle $n_1 < n_2 < \dots$ vardır ki $a^{n_j}$ bir $h$'ye yakınsar. $n_{j+1} - n_j \ge 2$ alabiliriz. O zaman $a^{n_{j+1} - n_j} \to h h^{-1} = e$ ve $a^{n_{j+1} - n_j - 1} \to a^{-1}$ olur. Bütün bu üsler pozitiftir, dolayısıyla $H$, $e$'yi ve $a^{-1}$'i, böylece $n \in \mathbb{Z}$ olan her $a^n$ kuvvetini içerir. $h' = \lim a^{m_j}$, $H$'nin herhangi bir elemanıysa $h'^{-1} = \lim a^{-m_j}$ de $H$'dedir.
:::

N6, her kompakt grubun bir [[haar-measure|Haar ölçüsü]] olduğunu ispatsız söyler (@thm:rmk-haar). Bir sonraki teoremde bu ölçü dönmeden gelir.

::: theorem thm:uqe-group-rotation (Kompakt bir grubun dönmeleri)
$G$ kompakt bir metrik grup ve $a \in G$ olsun. Aşağıdakiler denktir.

1. $n \ge 1$ olan $a^n$ kuvvetleri $G$'de yoğundur.
2. $R_a$ dönmesi tek türlü ergodiktir.
3. $G$ üzerinde, her $x \mapsto gx$ sol ötelemesinin koruduğu ve $R_a$'nın kendisi için ergodik olduğu bir Borel olasılık ölçüsü vardır.

Bu durumda $G$ değişmelidir ve $M(G, R_a)$'nın yalnız bir elemanı vardır: $G$'nin $m(G) = 1$ olan $m$ Haar ölçüsü.
:::

::: proof
*1'den ötekilere.* @lem:uqe-closure gereğince $G$ değişmelidir. $\mu \in M(G, R_a)$ olsun; bu, @prop:uqe-set gereğince vardır. $g \in G$ ve $f \in C(G)$ olsun. 1 gereğince $a^{n_j} \to g$ olan $n_j \ge 1$ sayıları vardır. $f(a^{n_j} x)$'in integrali $\int f \, d\mu$'dür ve her $x$ için $f(a^{n_j} x) \to f(gx)$ olur. Baskın yakınsaklık gereğince $f(gx)$'in integrali de aynıdır ve @prop:mps-integral gereğince $g$ ile öteleme $\mu$'yü korur. Demek ki $\mu$, @def:rmk-haar tanımındaki anlamda $G$'nin bir Haar ölçüsüdür.

Şimdi $\mu, \nu \in M(G, R_a)$ olsun. $f(xy) = f(yx)$ fonksiyonunu $x$'e göre $\mu$ ile, $y$'ye göre $\nu$ ile, her iki sırada integralleriz (@thm:fub-fubini). Ötelemeler her iki ölçüyü de koruduğundan bir sıra $\int f \, d\nu$'yü, öbürü $\int f \, d\mu$'yü verir. Demek ki $\mu = \nu$'dür. Bu, 2'yi ve son iddiayı ispatlar. @thm:uqe-extreme gereğince $M(G, R_a)$'nın biricik elemanı ergodiktir ve 3 geçerlidir.

*2'den 1'e.* Kuvvetlerin $H$ kapanışının $G$ olmadığını varsayalım ve $g \in G \setminus H$ olsun. $H$ bir alt grup olduğundan $H$ ile $Hg$ ayrıktır. İkisi de kompakttır ve $R_a$ her birini kendi içine gönderir. Demek ki @prop:uqe-set gereğince $R_a$'nın iki değişmez ölçüsü vardır.

*3'ten 1'e.* $m$, 3'teki gibi olsun. Boş olmayan açık bir $U$ kümesi için $m(U) > 0$'dır, çünkü $G$, ölçüleri aynı olan sonlu sayıda $gU$ ötelemesinin birleşimidir. @thm:uqe-generic gereğince bir $x \in G$ noktası $m$ için jeneriktir. O zaman $n \ge 0$ olan $a^n x$ noktaları böyle her $U$ ile kesişir: kesişmeseydi, $U$ dışında $0$ olan ve özdeş olarak $0$ olmayan sürekli bir $f \ge 0$ fonksiyonunun ortalamaları $0$, $\int f \, dm$ ise $> 0$ olurdu. Demek ki $a^n x$ noktaları yoğundur, $a^n = (a^n x) x^{-1}$ kuvvetleri de öyledir. Bunlar $H$'dedir, dolayısıyla $H = G$ olur.
:::

Madde 1'deki durumda $R_a$'nın her yörüngesi yoğundur. Demek ki kompakt grupların dönmeleri için [[minimal-set|minimal]], Haar ölçüsü için ergodik ve tek türlü ergodik sözleri aynı anlama gelir.

::: example ex:uqe-torus (Simidin dönmeleri)
$\mathbb{T}^d$ üzerinde $R_\alpha x = x + \alpha$ olsun. $f \in L^2(m)$ fonksiyonunun Fourier katsayıları $c_k$ ise $f \circ R_\alpha$'nınkiler $e^{2\pi i k \cdot \alpha} c_k$'dir. Demek ki $R_\alpha$, ancak ve ancak $k \ne 0$ olan hiçbir $k \in \mathbb{Z}^d$ için $k \cdot \alpha$ tam sayı değilse $m$ için ergodiktir. @thm:uqe-group-rotation gereğince bu, tek türlü ergodikliğin de koşuludur. $\alpha = (\sqrt2, \sqrt3)$ için bu koşul sağlanır: $k_1 \sqrt2 + k_2 \sqrt3$ bir tam sayıysa, karesi $2 k_1 k_2 \sqrt6$'nın bir tam sayı olduğunu gösterir, dolayısıyla $k_1$ ya da $k_2$ $0$'dır ve o zaman ikisi de $0$'dır.
:::

## Eldeli sayma

$k$ tabanındaki bir sayacın sonsuz çoklukta basamağı olmasına izin veririz ve birler basamağını en başa yazarız. Böylece $x = x_0x_1x_2\ldots \in \Sigma_k$, $x_0 + x_1 k + x_2 k^2 + \dots$ yerine geçer. $\mathbb{Z} / k^n\mathbb{Z}$ içinde $r_n(x) = x_0 + x_1 k + \dots + x_{n-1} k^{n-1}$ olsun. Elde ettiğimiz $(r_n)$ dizileri, her $n \ge 1$ için $r_{n+1} \equiv r_n \bmod k^n$ olan dizilerdir. Bunlar, bu sonlu grupların çarpımının kapalı bir alt grubunu oluşturur; bu çarpım kompakt bir metrik gruptur. $x \mapsto (r_n(x))_n$ dönüşümü kompakt $\Sigma_k$ uzayı üzerinde birebir ve süreklidir, dolayısıyla bu alt grubun üzerine bir homeomorfizmadır. Bu dönüşüm, $\Sigma_k$'yi, eldeleri sağa aktarılan toplamayla, kompakt ve değişmeli bir grup yapar.

::: definition def:uqe-odometer (Odometre)
$k \ge 2$ olsun. $\Sigma_k$ grubunun $\tau(x) = x + 1$ dönmesine $k$ tabanında **odometre** (odometer) denir; burada $1$, $1000\ldots$ dizisinin yerine geçer.
:::

Basamaklarla söylersek, $\tau$, $x_j \ne k - 1$ olan ilk basamağın yerine $x_j + 1$, ondan önceki her basamağın yerine $0$ koyar (@fig:uqe-odometer). Bütün basamaklar $k - 1$ ise $\tau(x) = 000\ldots$ olur.

::: figure fig:uqe-odometer {fig=n16-uqe-odometer width=0.95}
İlk üç basamak üzerinde $2$ tabanındaki odometre. Sol: sekiz silindir, ilk basamağı kökte olan bir ağacın yaprakları olarak. Oklar $\tau$'yu gösterir; elde varsa ok siyahtır. Sağ: $x$ noktası $\sum x_i 2^{-i-1}$ yerine çizildiğinde, $[0, 1)$ aralığının bir dönüşümü olarak $\tau$. Bu dönüşüm aralıkların yerlerini değiştirir.
:::

::: proposition prop:uqe-odometer (Odometre tek türlü ergodiktir)
$k$ tabanındaki odometre minimaldir ve tek türlü ergodiktir. $m$ ölçüsü, uzunluğu $l$ olan her $w$ kelimesi için $m([w]) = k^{-l}$ koşulunu sağlar.
:::

::: proof
$1, 2, \dots, k^l$ sayıları $k^l$ modülündeki bütün kalanları verir, dolayısıyla $1$'in katları uzunluğu $l$ olan her silindirle kesişir. Demek ki bunlar yoğundur ve @thm:uqe-group-rotation teoremini kullanırız. $r_l(\tau(x)) = r_l(x) + 1$ olduğundan $\tau$ dönüşümü, uzunluğu $l$ olan $k^l$ silindiri tek bir döngü hâlinde permüte eder. Demek ki hepsinin ölçüsü aynıdır.
:::

::: example ex:uqe-trailing-zeros (Sondaki sıfırlar)
$2$ tabanında $n$'nin sonundaki sıfırların sayısı, $n \cdot 1 \in \Sigma_2$'nin başındaki sıfırların $v(n)$ sayısıdır. Tam $j$ sıfırla başlayan $x$'ler, uzunluğu $j + 1$ olan bir silindir oluşturur ve bunun gösterge fonksiyonu süreklidir. Demek ki $v(n) = j$ olan $n \le N$ sayılarının oranı $2^{-j-1}$'e yakınsar.

$v$ fonksiyonu sınırsızdır ve @thm:erg-unique-uniform onun ortalamasını vermez. Ama $2^j$'nin $N$'yi aşmayan $\lfloor N / 2^j \rfloor$ tane katı vardır, dolayısıyla $\sum_{n \le N} v(n) = \sum_{j \ge 1} \lfloor N / 2^j \rfloor$ olur. Bu, $N - \log_2 N - 1$ ile $N$ arasındadır. Demek ki $v$'nin ortalaması $1$'e yakınsar. $N = 1000$ için ortalama $0.994$'tür.
:::

::: check chk:uqe-groups
1. $G$, üç nesnenin altı permütasyonunun grubu olsun. $G$'nin hiçbir dönmesi, her noktadaki kütlesi $\frac16$ olan ölçü için neden ergodik değildir?
2. $3$ tabanında $x = 2201\ldots$ için $\tau(x)$'i hesaplayın. Hangi nokta $000\ldots$'a gönderilir?
3. $\mathbb{T}^2$'nin $(\sqrt2, \sqrt2 + \frac12)$ kadar dönmesi tek türlü ergodik midir?
:::
