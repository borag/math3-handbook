---
title: Afin varyeteler
source: content/G9-differential-topology/06-morse-theory/08-mrse-affine.md
source_hash: "d48550e6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Karmaşık boyutu $n$ olan karmaşık bir afin varyetenin gerçek boyutu $2n$'dir. Homolojisi bunun yarısında durur. Bunun nedeni, uzaklığın karesinin indeksi hakkında bir satırlık doğrusal cebirdir.

## Polinomlarla verilen altmanifoldlar

$V \subseteq \mathbb{C}^N$, karmaşık katsayılı sonlu sayıda $g_1, \dots, g_r$ polinomunun ortak sıfır kümesi olsun. Her $z \in V$ şu özelliği taşıyorsa $V$'ye *$n$ boyutlu tekil olmayan afin varyete* deriz. Polinomların $N - n$ tanesinin $z$'deki türevleri $\mathbb{C}$ üzerinde doğrusal bağımsızdır ve $z$ yakınında $V$ kümesi bu polinomların sıfır kümesidir.

@thm:sie-regular-level-set gereğince $V$, $\mathbb{C}^N = \mathbb{R}^{2N}$ uzayının gerçek boyutu $2n$ olan bir altmanifoldudur ve kapalı bir alt kümedir. Bir polinomun $z$'deki türevi karmaşık doğrusal bir dönüşümdür. Bu yüzden her $T_zV$ teğet uzayı, yani böyle $N - n$ dönüşümün ortak çekirdeği, $\mathbb{C}^N$'nin karmaşık boyutu $n$ olan karmaşık bir alt uzayıdır. En basit durum, türevi $V$'nin hiçbir noktasında sıfır olmayan bir tane $g$ polinomudur. O zaman $n = N - 1$ olur ve $V$ bir *tekil olmayan afin hiperyüzey*dir.

$p \in \mathbb{C}^N$ için $L_p(z) = |z - p|^2$ olsun. @cor:mrse-proper gereğince $L_p$, hemen her $p$ için $V$ üzerinde has bir Morse fonksiyonudur.

## İndeks en çok boyutun yarısıdır

::: proposition prop:mrse-half-index (Uzaklığın karesinin indeksi) {lean="none: Mathlib has no Morse functions"}
$V$, $n$ boyutlu tekil olmayan bir afin varyete olsun. O zaman $L_p$'nin $V$ üzerindeki her yozlaşmamış kritik noktasının indeksi $\lambda \leq n$ eşitsizliğini sağlar.
:::

::: proof
Kritik nokta $z_0$ olsun. $\mathbb{C}^N$'nin bir ötelemesi ve bir üniter dönüşümü uzaklıkları korur, karmaşık alt uzayları da korur. Bu yüzden $z_0 = \mathbf{0}$ ve $T_{z_0}V = \mathbb{C}^n \times \{ \mathbf{0} \}$ olsun. Kapalı fonksiyon teoremi gereğince $V$, $\mathbf{0}$ yakınında, $\{ (w, g(w)) \}$ grafiğidir. Burada $g$, $\mathbf{0}$'ın $\mathbb{C}^n$ içindeki bir komşuluğundan $\mathbb{C}^{N-n}$'ye pürüzsüz bir dönüşümdür ve $g(\mathbf{0}) = \mathbf{0}$ ile $dg_{\mathbf{0}} = 0$ sağlanır.

$V$'nin teğet uzayları karmaşıktır, bu yüzden $dg_w$ her $w$ için karmaşık doğrusaldır. Dolayısıyla $B(v, v') = D^2g_{\mathbf{0}}(v, v')$ ikinci türevi $v'$ değişkenine göre karmaşık doğrusaldır. Bu türev simetriktir, bu yüzden $v$ değişkenine göre de karmaşık doğrusaldır ve şu sağlanır:
$$ B(iv, iv) = -B(v, v) . $$ {#eq:mrse-minus}
$L_p$'nin $\mathbf{0}$ noktasında $v \in \mathbb{C}^n$ yönündeki türevi $-2\operatorname{Re}\langle v, p \rangle$'dir ve bu $0$'dır. Bu yüzden $p = (\mathbf{0}, p'')$ olur ve grafik üzerinde şu sağlanır:
$$ L_p = |w|^2 + |p''|^2 - 2\operatorname{Re}\langle g(w), p'' \rangle + |g(w)|^2 . $$
Son terim dördüncü mertebeden sıfır olur. Bu yüzden $L_p$'nin $V$ üzerindeki Hessiyeni şudur:
$$ H(v, v) = 2|v|^2 - 2 \operatorname{Re}\langle B(v, v), p'' \rangle , \qquad H(v, v) + H(iv, iv) = 4|v|^2 . $$ {#eq:mrse-half}
$E \subseteq \mathbb{C}^n$, üzerinde $H$'nin negatif tanımlı olduğu gerçek bir alt uzay olsun. $v \in E$ ve $iv \in E$ ise @eq:mrse-half içindeki toplam en çok $0$'dır, bu yüzden $v = \mathbf{0}$ olur. Dolayısıyla $E \cap iE = \{ \mathbf{0} \}$. Buradan $2\dim_{\mathbb{R}} E \leq 2n$ elde edilir.
:::

Demek ki $V$'nin, uzaklığı küçültecek kadar güçlü biçimde $p$'ye doğru büküldüğü bir yönün bir eşi vardır ve $V$ bu eş yönde $p$'den uzağa bükülür. $n = 1$ için bu, yüzeylerden bilinir: $\mathbb{C}^2$ içindeki karmaşık bir eğri minimal bir yüzeydir ve her normal vektör için iki asli eğriliği birbirinin ters işaretlisidir. @fig:mrse-affine bir minimumu ve bir eyeri olan bir eğriyi gösteriyor.

::: figure fig:mrse-affine {fig=g9-mrse-affine width=0.95}
$\mathbb{C}^2$ içindeki $z_1z_2 = 1$ eğrisi. $z_1 = e^{s + i\theta}$ ile bu eğri, koordinatları $\theta$ ve $s$ olan bir silindirdir. (a) $p = (0.8, 0.3)$ için $L_p$'nin bir minimumu ve bir eyer noktası olan seviye eğrileri. $\theta = -\pi$ ve $\theta = \pi$ kenarları birbirine aittir. (b) $L_p$'nin $\theta = 0$ ve $\theta = \pi$ doğruları boyunca değerleri.
:::

## Sonlu sayıda kritik nokta

$n \geq 1$ için $V$ varyetesi kompakt değildir, bu yüzden üzerindeki bir Morse fonksiyonunun sonsuz sayıda kritik noktası olabilirdi. Burada bu olamaz, çünkü bütün denklemler polinomdur.

::: lemma lem:mrse-finite (Polinomların yozlaşmamış sıfırları) {lean="none: Mathlib has no bound for the number of nondegenerate zeros of a square system of polynomials"}
$F \colon \mathbb{R}^m \to \mathbb{R}^m$, bileşenleri polinom olan bir dönüşüm olsun. O zaman $F(x) = \mathbf{0}$ olan ve $dF_x$'in tersinir olduğu yalnızca sonlu sayıda $x$ noktası vardır.
:::

::: proof
*Her koordinat için bir bağıntı.* $i$'yi sabit tutalım ve $e \geq 1$, $F_1, \dots, F_m$ polinomlarının derecelerinden büyük olsun. $m + 1$ tane $s_1, \dots, s_m, T$ değişkeninde derecesi en çok $d$ olan tek terimlilerin sayısı $\binom{d+m+1}{m+1}$'dir. Bunlarda $s = F(x)$ ve $T = x_i$ koyarsak $x_1, \dots, x_m$ değişkenlerinde derecesi en çok $de$ olan polinomlar elde ederiz. Bunlar $\binom{de+m}{m}$ boyutlu bir uzay oluşturur. Büyük $d$ için birinci sayı daha büyüktür, çünkü birincisi $d^{m+1}$ gibi, ikincisi $d^m$ gibi büyür. Bu yüzden öyle bir $P_i(s, T) \neq 0$ polinomu vardır ki bütün $x$ için $P_i(F(x), x_i) = 0$ olur. $k_i$ bu polinomun $T$'ye göre derecesi, $a_i(s) \neq 0$ da $T^{k_i}$'nin katsayısı olsun.

*Sayım.* Bütün $i$ için $a_i(s) \neq 0$ olan $s \in \mathbb{R}^m$ için ve $F(x) = s$ denkleminin her $x$ çözümü için, $x_i$ koordinatı $P_i(s, T)$'nin en çok $k_i$ tane olan sıfırlarından biridir. Bu her $i$ için geçerlidir. Bu yüzden en çok $C = k_1 \cdots k_m$ çözüm vardır.

$F$'nin, türevi tersinir olan $C + 1$ sıfırı olduğunu varsayalım. Ters fonksiyon teoremi gereğince bunların, $F$'nin $\mathbf{0}$'ın komşulukları üzerine örten olarak götürdüğü ayrık komşulukları vardır. Bu yüzden $\mathbf{0}$ yakınındaki her $s$ için $F(x) = s$ denkleminin en az $C + 1$ çözümü vardır. Ama $\mathbf{0}$ yakınında $a_1(s) \cdots a_m(s) \neq 0$ olan bir $s$ vardır, çünkü sıfırdan farklı bir polinom bir açık küme üzerinde sıfır olmaz. Bu bir çelişkidir.
:::

::: proposition prop:mrse-finite (Sonlu sayıda kritik nokta) {lean="none: Mathlib has no Morse functions"}
$L_p$, tekil olmayan $V$ afin varyetesi üzerinde bir Morse fonksiyonu ise yalnızca sonlu sayıda kritik noktası vardır.
:::

::: proof
$V$'yi tanımlayan polinomlardan $N - n$ tanesini seçmenin sonlu sayıda yolu vardır. Bu yüzden iddiayı, sabit bir seçimin, diyelim $m = N - n$ olmak üzere $g_1, \dots, g_m$ polinomlarının, $V$'yi $z$ yakınında betimlediği $z$ kritik noktaları için göstermek yeterlidir. Bir $g$ polinomu için $\overline{\nabla g}$, $\overline{\partial g/\partial z_k}$ eşlenik türevlerinin vektörü olsun. Böylece $\langle v, u \rangle = \sum v_k \bar{u}_k$ iç çarpımıyla $dg_z(v) = \langle v, \overline{\nabla g}(z) \rangle$ olur. $z \in \mathbb{C}^N$ ve $\mu \in \mathbb{C}^m$ için şu denklemleri ele alalım:
$$ z - p - \sum_{j=1}^{m} \mu_j \overline{\nabla g_j}(z) = \mathbf{0} , \qquad g_1(z) = \dots = g_m(z) = 0 $$ {#eq:mrse-lagrange}
Gerçek ve sanal kısımlar, $2N + 2m$ gerçek değişkende $2N + 2m$ polinomdur.

$z \in V$ noktası ancak ve ancak $z - p$, $T_zV$'ye ortogonal ise kritiktir ve bu, $z - p$'nin $\overline{\nabla g_j}(z)$ vektörlerinin bir bileşimi olduğu anlamına gelir. Bu yüzden $z$, @eq:mrse-lagrange sisteminin tek bir $(z, \mu)$ çözümüne aittir. Sistemin türevinin orada tersinir olduğunu gösterelim. O zaman @lem:mrse-finite ispatı bitirir.

$(v, \nu)$ türevin çekirdeğinde olsun. Son denklemler $dg_j(v) = 0$ verir, bu yüzden $v \in T_zV$ olur. Bir $u \in T_zV$ vektörünün birinci denklemle iç çarpımının gerçek kısmını alalım. $\nu_j$ içeren terimler sıfır olur, çünkü $dg_j(u) = 0$'dır, ve şunu elde ederiz:
$$ \operatorname{Re}\Bigl( \langle u, v \rangle - \sum_j \bar{\mu}_j \, D^2g_j(u, v) \Bigr) = 0 \qquad \text{şu bütün vektörler için: } u \in T_zV . $$
Sol taraf, $L_p$'nin $V$ üzerindeki Hessiyeninin yarısıdır. Bunu görmek için $\gamma$, $V$ içinde $\gamma(0) = z$ ve $\gamma'(0) = v$ olan bir eğri olsun. O zaman $(L_p \circ \gamma)''(0) = 2|v|^2 + 2\operatorname{Re}\langle \gamma''(0), z - p \rangle$ olur. Burada $\langle \gamma''(0), z - p \rangle = \sum_j \bar\mu_j \, dg_j(\gamma''(0))$ ve $dg_j(\gamma''(0)) = -D^2g_j(v, v)$'dir, çünkü $g_j \circ \gamma = 0$'dır. Hessiyen dejenere değildir, bu yüzden $v = \mathbf{0}$ olur. O zaman $\sum \nu_j \overline{\nabla g_j}(z) = \mathbf{0}$ olur ve türevler bağımsız olduğundan $\nu = \mathbf{0}$ elde edilir.
:::

## Teorem

::: theorem thm:mrse-affine-varieties (Andreotti-Frankel teoremi) {lean="none: Mathlib has no Morse functions"}
$V \subseteq \mathbb{C}^N$, karmaşık boyutu $n$ olan tekil olmayan bir afin varyete olsun. O zaman $V$, boyutu en çok $n$ olan sonlu bir CW kompleksine homotopi denktir. Özel olarak $k > n$ için $H_k(V; \mathbb{Z}) = 0$'dır ve $H_n(V; \mathbb{Z})$ sonlu ranklı bir serbest Abel grubudur.
:::

Buna **Andreotti-Frankel teoremi** (Andreotti-Frankel theorem) denir.

::: proof
$p$'yi, $L_p$ fonksiyonu $V$ üzerinde has bir Morse fonksiyonu olacak şekilde seçelim. @prop:mrse-finite gereğince sonlu sayıda kritik noktası vardır ve @prop:mrse-half-index gereğince bunların indeksleri en çok $n$'dir. Bu yüzden @thm:mrse-cw $K$ kompleksini verir. Bunun hücresel zincir grupları $n$'nin üstünde sıfırdır ve $H_n(K)$, sonlu ranklı bir serbest Abel grubunda $\partial_n$'nin çekirdeğidir.
:::

$W$, $\mathbb{C}P^N$'nin homojen polinomlarla verilen, boş olmayan kapalı karmaşık bir altmanifoldu olsun ve karmaşık boyutu $n$ olsun. $W$ yönlendirilebilirdir, bu yüzden en üst derece olan $2n$'deki homolojisi $0$ değildir. Ama $W$'nin bir $P$ hiperdüzleminin dışında kalan parçası bir afin varyetedir. O zaman teorem $W$'yi $W \cap P$ ile karşılaştırır ve bu, Lefschetz'in hiperdüzlem kesiti teoremidir (@exr:mrse-lefschetz).

::: example ex:mrse-cubic (Bir kübik eğri)
$V$, $\mathbb{C}^2$ içindeki $w^2 = z^3 - z$ eğrisi olsun. $g = w^2 - z^3 + z$ polinomunun türevi $(1 - 3z^2, 2w)$'dir. Bu türev yalnızca $w = 0$ ve $z^2 = \frac13$ için sıfır olur ve bu noktalar $V$ üzerinde değildir. Bu yüzden $V$, $\mathbb{R}^4$ içinde bir yüzeydir ve $n = 1$'dir.

@thm:mrse-affine-varieties gereğince $V$ bir çizgeye homotopi denktir. Hangisine olduğunu görmek için $z$ koordinatını kullanın. Her $z$ üzerinde $V$'nin iki noktası vardır; yalnızca $0$ ve $\pm 1$ üzerinde bir nokta vardır. Düzlem $[-1, 1]$ doğru parçasına retrakte olur ve $V$'nin noktaları bu hareketi izleyebilir. $V$'nin doğru parçası üzerindeki kısmının $3$ köşesi ve $4$ ayrıtı vardır: $0$ üzerindeki noktada buluşan iki çember. Bu yüzden $\chi(V) = -1$, $b_0 = 1$ ve $b_1 = 2$ olur.

$L_p$'nin kritik noktalarının sayısı $p$'ye bağlıdır. @eq:mrse-lagrange için Newton yöntemi, $p = (0.2 + 0.1i, 0.3 + 0.4i)$ olduğunda indeksi $0$ olan bir nokta ve indeksi $1$ olan iki nokta bulur. $p = (0.3 + 0.2i, 0.4 + 0.1i)$ için indeksi $0$ olan iki nokta ve indeksi $1$ olan üç nokta bulur. Her iki durumda da, @eq:mrse-euler eşitliğinin gerektirdiği gibi, $c_0 - c_1 = -1$'dir. Birinci fonksiyon mükemmeldir, ikincisi değildir.
:::

::: pitfall pit:mrse-closed (Açık alt kümeler)
Teorem, $\mathbb{C}^N$'nin polinomlarla verilen kapalı bir alt kümesini gerektirir. $\mathbb{C}^2 \setminus \{ \mathbf{0} \}$ açık kümesi, $H_3 \cong \mathbb{Z}$ olan $2$ boyutlu karmaşık bir manifolddur. Bu yüzden tekil olmayan bir afin varyeteye izomorf değildir. Bir noktaya uzaklığın karesi bu küme üzerinde has değildir.
:::

::: check chk:mrse-affine
1. $V = \{ z_1^2 + z_2^2 + z_3^2 = 1 \} \subset \mathbb{C}^3$ hiperboloidi $S^2$'ye homotopi denktir. Bunu @thm:mrse-affine-varieties ile karşılaştırarak kontrol edin. $|z|^2$'nin $V$ üzerinde hangi kritik noktaları vardır?
2. Pozitif boyutlu hiçbir kapalı manifold neden tekil olmayan bir afin varyete değildir?
3. @prop:mrse-half-index için verilen ispat, $dg_w$'nin yalnızca $w = \mathbf{0}$ için değil, bütün $w$ için karmaşık doğrusal olduğunu nerede kullanır?
:::
