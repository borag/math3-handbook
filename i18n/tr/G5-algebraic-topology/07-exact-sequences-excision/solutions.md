---
title: "Çözümler"
source: content/G5-algebraic-topology/07-exact-sequences-excision/solutions.md
source_hash: "59e5b0ef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:exc-examples
1. $B$'de tamlık, $B$'nin $f$'nin koçekirdeği olduğunu söyler, dolayısıyla $B \cong \mathbb{Z} / m \mathbb{Z}$'dir.
2. $\mathbb{Z}$ grubu serbesttir, dolayısıyla dizi parçalanır ve $\mathbb{Z}^3 \cong A \oplus \mathbb{Z}$ olur. Demek ki $A$, $\mathbb{Z}^3$'ün bir alt grubudur, sonlu üreteçlidir ve burulması yoktur; sonlu üreteçli değişmeli grupların yapı teoremi gereğince serbesttir. Bir direkt toplamda ranklar toplanır, dolayısıyla $A$'nın rankı $3 - 1 = 2$'dir.
3. $\partial \partial = 0$ olduğundan her sınır bir çevrimdir. $\partial u$ zinciri $U$'dadır ve $V$'de olan $-\partial v$'ye eşittir. Demek ki $U \cap V$ kuşağının bir çevrimidir.
:::

::: answer chk:exc-long-exact
1. $H_n(A_\bullet) \to H_n(B_\bullet) \to H_n(C_\bullet) \to H_{n-1}(A_\bullet)$ dizisi @thm:exc-long-exact gereğince tamdır ve dıştaki grupları $0$'dır. Demek ki $j_*$ birebir ve örtendir.
2. Boş kümenin tekil simpleksi yoktur, dolayısıyla $C_\bullet(\varnothing) = 0$ ve $C_\bullet(X, \varnothing) = C_\bullet(X)$'tir. Demek ki $H_n(X, \varnothing) = H_n(X)$'tir.
3. Çiftin dizisinin sonu $H_0(A) \to H_0(X) \to H_0(X, A) \to 0$'dır. $H_0(X)$ grubu, herhangi bir noktanın sınıfının ürettiği $\mathbb{Z}$'dir (@thm:shom-h0). $A$'nın bir noktası, $H_0(A)$'nın bu üretece giden bir sınıfını verir. Demek ki $i_*$ örtendir ve tamlık gereğince $H_0(X, A) = 0$'dır.
:::

::: answer chk:exc-excision
1. Evet. $A$'nın $S^1$'deki içi açık üst yarım çemberdir ve $Z$ kapalı kümesini içerir. Eksizyondan sonraki çift, kuzey kutbu çıkarılmış $S^1$, yani bir açık yay, ve uçlarında iki ayrık yay olan $A \setminus Z$ alt uzayıdır. İkisi de bir doğrunun parçalarıdır ve çiftin dizisi $H_1(S^1, A) \cong \tilde{H}_0(A \setminus Z) \cong \mathbb{Z}$ ve $n \ne 1$ için $H_n(S^1, A) = 0$ verir.
2. Yüzlerin bir $\sigma_0 \subset \sigma_1 \subset \sigma_2 \subset \sigma_3$ zinciri $4$ köşenin bir sırasıdır, dolayısıyla $3$ boyutlu $4! = 24$ simpleks vardır.
3. Hayır. Bir $(X, A)$ iyi çiftinde $A$'nın $X$'te kapalı olması gerekir ve $\mathbb{Q}$, $\mathbb{R}$'de kapalı değildir.
:::

::: answer chk:exc-spheres
1. $S^1 \times \mathbb{R}^5$ uzayının $S^1 \times \{ 0 \}$ üzerine bir deformasyon retraksiyonu vardır, dolayısıyla $S^1$'in homolojisine sahiptir (@thm:shom-homotopy-invariance). Demek ki $H_0 \cong H_1 \cong \mathbb{Z}$ ve $k \ge 2$ için $H_k = 0$'dır.
2. @prop:exc-suspension gereğince her $k \ge 0$ için $\tilde{H}_{k+1}(S X) \cong \tilde{H}_k(X) = 0$'dır. Süspansiyon yol bağlantılıdır, dolayısıyla $\tilde{H}_0(S X) = 0$ da olur. $S X$'in bütün indirgenmiş grupları $0$'dır.
3. Hayır. $f(x) = \frac{1}{2} (x + e_1)$ dönüşümü, $|f(x)| < \frac{1}{2} (1 + 1) = 1$ olduğundan, açık diski kendi içine gönderir. Bir sabit nokta $x = e_1$'i sağlardı ve bu nokta açık diskte değildir. Brouwer'in teoremi kapalı diski gerektirir.
:::

::: answer chk:exc-mayer-vietoris
1. $U$ ve $V$ yayları büzülebilirdir ve $U \cap V$ iki ayrık yaydır, dolayısıyla $\tilde{H}_0(U \cap V) \cong \mathbb{Z}$'dir. $U$ ve $V$'nin grupları $0$ olduğundan indirgenmiş dizi $0 \to \tilde{H}_1(S^1) \xrightarrow{\partial} \tilde{H}_0(U \cap V) \to 0$'ı içerir. Demek ki $H_1(S^1) \cong \mathbb{Z}$'dir ve öteki indirgenmiş gruplar $0$'dır.
2. Burada $X$, $H_1(X) \cong \mathbb{Z}$ ve $H_2(X) = 0$ olan bir çemberdir ve $[\varphi] = 2$'dir. Demek ki @eq:exc-two-cell dizisi $0 \to H_2(\mathbb{R}P^2) \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to H_1(\mathbb{R}P^2) \to 0$'dır. $2$ ile çarpma birebirdir ve koçekirdeği $\mathbb{Z}/2$'dir. Demek ki $H_2(\mathbb{R}P^2) = 0$ ve $H_1(\mathbb{R}P^2) \cong \mathbb{Z}/2$'dir.
3. Bir kürenin bir noktasının, kapalı bir disk olan bir komşuluğu vardır, dolayısıyla @eq:exc-wedge uygulanır. $\tilde{H}_n(S^1 \vee S^2) \cong \tilde{H}_n(S^1) \oplus \tilde{H}_n(S^2)$ verir. Demek ki $H_0 \cong H_1 \cong H_2 \cong \mathbb{Z}$ ve $n \ge 3$ için $H_n = 0$'dır.
:::

::: answer chk:exc-invariance
1. $\mathbb{R}$'nin her noktasının $\mathbb{R}$ komşuluğu vardır, dolayısıyla @prop:exc-manifold-local önermesinin 1. maddesi gereğince grup $1$ derecesinde $\mathbb{Z}$, öteki derecelerde $0$'dır. Yarım doğru $\mathbb{H}^1$'dir ve $0$ onun sınırındadır, dolayısıyla $0$'daki bütün yerel grupları madde 2 gereğince $0$'dır. Doğrudan: $[0, \infty)$ ve $(0, \infty)$ büzülebilirdir.
2. @prop:exc-complements önermesinin $n = 4$ ve $k = 1$ ile 2. maddesi gereğince sıfırdan farklı tek indirgenmiş grup $\tilde{H}_2 \cong \mathbb{Z}$'dir. Demek ki $H_0 \cong H_2 \cong \mathbb{Z}$'dir ve öteki gruplar $0$'dır.
3. Hayır. @thm:exc-invariance-domain gereğince görüntü $\mathbb{R}^2$'de açık olurdu. $\mathbb{H}^2$'nin $0$ noktasının yakınında, $\mathbb{H}^2$'nin dışında, $t > 0$ olan $(0, -t)$ noktaları vardır, dolayısıyla $\mathbb{H}^2$ açık değildir.
:::

## Alıştırmalar

::: solution exr:exc-disc-pair
$n \ge 1$ için $S^{n-1}$ uzayı boş değildir, dolayısıyla çiftin indirgenmiş dizisi uygulanır:
$$ \tilde{H}_k(D^n) \to H_k(D^n, S^{n-1}) \xrightarrow{\partial} \tilde{H}_{k-1}(S^{n-1}) \to \tilde{H}_{k-1}(D^n) . $$
Disk büzülebilirdir, dolayısıyla dıştaki gruplar $0$'dır ve $\partial$ bir izomorfizmadır. @thm:exc-spheres gereğince $H_k(D^n, S^{n-1})$, $k = n$ için $\mathbb{Z}$, $k \ne n$ için $0$'dır.

$(D^n, S^{n-1})$ çifti bir iyi çifttir ve $D^n / S^{n-1} \cong S^n$'dir. Demek ki @prop:exc-good-pair-quotient $H_k(D^n, S^{n-1}) \cong \tilde{H}_k(S^n)$ verir; bu aynı cevaptır.
:::

::: solution exr:exc-wedge-mv
İkinci çemberin açık yayını $x_0$'a büzün. Bu, $U$'nun birinci çember üzerine bir deformasyon retraksiyonunu verir, dolayısıyla $U$, $S^1$'in homotopi tipine sahiptir ve $V$ de öyledir. $U \cap V$ örtüşmesi iki açık yayın birleşimi, yani merkezi $x_0$ olan bir haçtır. $x_0$ üzerine bir deformasyon retraksiyonu vardır, dolayısıyla büzülebilirdir.

$U$ ve $V$'nin içleri $X$'i örter ve $U \cap V$ boş değildir. İndirgenmiş dizide $U \cap V$'nin grupları $0$'dır, dolayısıyla
$$ \Psi \colon \tilde{H}_n(U) \oplus \tilde{H}_n(V) \to \tilde{H}_n(X) $$
bir izomorfizmadır. Demek ki $H_1(X) \cong \mathbb{Z}^2$, $H_0(X) \cong \mathbb{Z}$ ve $n \ge 2$ için $H_n(X) = 0$'dır. Bu, @eq:exc-wedge ile uyuşur ve $\Psi$, oradaki iki içerme dönüşümünün indüklediği dönüşümdür.
:::

::: solution exr:exc-euler-sphere
$n \ge 1$ için $b_0(S^n) = b_n(S^n) = 1$'dir ve öteki Betti sayıları $0$'dır. Demek ki $\chi(S^n) = 1 + (-1)^n$'dir. $n = 0$ için toplam $b_0 = 2$'dir ve bu aynı formüldür.

$(n + 1)$-simpleksin sınırının $n + 2$ köşesi vardır ve $0 \le k \le n$ için bunların $k + 1$ elemanlı her kümesi bir $k$-simpleks gerer. Demek ki sayıların alterne toplamı şudur:
$$ \sum_{k=0}^{n} (-1)^k \binom{n + 2}{k + 1} = - \sum_{j=1}^{n+1} (-1)^j \binom{n + 2}{j} = 1 + (-1)^{n+2} = 1 + (-1)^n , $$
çünkü $0$'dan $n + 2$'ye kadar bütün $j$'ler üzerinden toplam $(1 - 1)^{n+2} = 0$'dır.
:::

::: solution exr:exc-pair-point
Çiftin dizisi şudur:
$$ 0 \to H_1(S^1) \to H_1(S^1, A) \xrightarrow{\partial} H_0(A) \xrightarrow{i_*} H_0(S^1) \to H_0(S^1, A) \to 0 , $$
çünkü $H_1(A) = 0$'dır. Burada $H_0(A) \cong \mathbb{Z}^2$'nin her nokta için bir üreteci vardır ve $i_*(a, b) = a + b$'dir. Bu dönüşüm örtendir, dolayısıyla $H_0(S^1, A) = 0$'dır. Çekirdeğini $(1, -1)$ üretir. Demek ki $0 \to \mathbb{Z} \to H_1(S^1, A) \to \mathbb{Z} \to 0$ tamdır. $\mathbb{Z}$ serbest olduğundan parçalanır ve $H_1(S^1, A) \cong \mathbb{Z}^2$ olur. $n \ge 2$ için $H_n(S^1)$ ve $H_{n-1}(A)$ grupları $0$'dır, dolayısıyla $H_n(S^1, A) = 0$'dır.

Çift iyidir: $A$, noktalarının çevresindeki iki küçük kapalı yayın bir deformasyon retraktıdır. $S^1 / A$ bölüm uzayı, iki noktası tek nokta yapılmış bir çemberdir ve bu $S^1 \vee S^1$ kama toplamıdır. @prop:exc-good-pair-quotient ve @eq:exc-wedge gereğince, önceki gibi, $H_1(S^1, A) \cong \tilde{H}_1(S^1 \vee S^1) \cong \mathbb{Z}^2$'dir.
:::

::: solution exr:exc-lean-exact
Tanımı açın. Her `y` için iki yönü de ispatlarız. `y`'nin indirgenmişi, ancak ve ancak `2`, `y`'yi bölüyorsa `0`'dır ve o zaman `y = 2 * k`'dir.

```lean
import Mathlib.Algebra.Exact.Basic
import Mathlib.Data.ZMod.Basic

example : Function.Exact (fun n : ℤ => 2 * n) (fun n : ℤ => (n : ZMod 2)) := by
  intro y
  constructor
  · intro h
    obtain ⟨k, hk⟩ := (ZMod.intCast_zmod_eq_zero_iff_dvd y 2).mp h
    exact ⟨k, hk.symm⟩
  · rintro ⟨k, rfl⟩
    exact (ZMod.intCast_zmod_eq_zero_iff_dvd _ 2).mpr ⟨k, rfl⟩
```

Birinci dönüşüm birebir, ikincisi örtendir. Demek ki $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ dizisi kısa tamdır ve $\mathbb{Z}$'nin mertebesi $2$ olan bir elemanı olmadığından parçalanmaz.
:::

::: solution exr:exc-punctured-space
$k$ üzerinden tümevarım. $k = 1$ için $X$, $S^{n-1}$'in homotopi tipine sahiptir (@prop:htpy-punctured-space) ve @thm:exc-spheres grupları verir.

$k \ge 2$ olsun. Uzayı, $p_1, \dots, p_k$ noktalarının birinci koordinatları farklı ve en büyüğü $p_k$'ninki olacak biçimde döndürün. $c$ ve $\delta > 0$'ı öyle seçin ki $c - \delta < x_1 < c + \delta$ levhasında hiçbir $p_i$ noktası bulunmasın ve yalnızca $p_k$ için $x_1 > c$ olsun. Şöyle alın:
$$ A = \{ x_1 > c - \delta \} \setminus \{ p_k \} , \qquad B = \{ x_1 < c + \delta \} \setminus \{ p_1, \dots, p_{k-1} \} . $$
Bunlar $X$'i örten açık kümelerdir. Bir açık yarı uzay $\mathbb{R}^n$'ye homeomorftur, dolayısıyla $A$, bir noktası çıkarılmış $\mathbb{R}^n$ ve $B$, $k - 1$ noktası çıkarılmış $\mathbb{R}^n$'dir. Örtüşme, dışbükey olan ve boş olmayan açık levhadır. İndirgenmiş grupları $0$'dır, dolayısıyla indirgenmiş dizi $\tilde{H}_i(X) \cong \tilde{H}_i(A) \oplus \tilde{H}_i(B)$ verir. Tümevarımla bu, $i = n - 1$ için $\mathbb{Z} \oplus \mathbb{Z}^{k-1}$, öteki durumlarda $0$'dır.

$n = 1$ için aynı argüman işler ve sonuç geçerlidir: $\tilde{H}_0(X) \cong \mathbb{Z}^k$. Ama şimdi grup $0$ derecesindedir, dolayısıyla yol bileşenlerini sayar. $k$ noktası çıkarılmış doğru, $k + 1$ açık aralıktır.
:::

::: solution exr:exc-knot-complement
@prop:exc-complements önermesinin $n = 3$ ve $k = 1$ ile 2. maddesi gereğince $H_0(S^3 \setminus C) \cong H_1(S^3 \setminus C) \cong \mathbb{Z}$'dir ve öteki gruplar $0$'dır. Bu her gömülü çember için geçerlidir.

$S^3 = \{ (z, w) \in \mathbb{C}^2 : |z|^2 + |w|^2 = 1 \}$ ve $\{ w = 0 \}$ aşikâr düğümünü alın. Tümleyeni $w \ne 0$ kümesidir. $((z, w), t) \mapsto ((1 - t) z, w) / |((1 - t) z, w)|$ homotopisi bu kümede kalır ve onun $z = 0$ çemberi üzerine bir deformasyon retraksiyonunu verir. Demek ki aşikâr düğümün grubu $\mathbb{Z}$'dir.

@prop:svk-trefoil gereğince yonca düğümünün grubu $G = \langle x, y \mid x^2 = y^3 \rangle$'tür. $x$ ve $y$ üreteçlere gitmek üzere, $\mathbb{Z}/2 \ast \mathbb{Z}/3$ üzerine bir homomorfizması vardır. Bu serbest çarpımda $x y$ ve $y x$ farklı indirgenmiş kelimelerdir, dolayısıyla $G$ değişmeli değildir ve $\mathbb{Z}$'ye izomorf değildir. $G$'nin değişmelileştirmesi $\mathbb{Z}^2 / \langle (2, -3) \rangle$'dir. Determinant $1$ olduğundan $(2, -3)$ vektörü $\mathbb{Z}^2$'nin $(2, -3), (1, -1)$ tabanının bir parçasıdır. Demek ki bölüm grubu, @thm:shom-hurewicz teoreminin gerektirdiği gibi, $\mathbb{Z}$'dir.
:::

::: solution exr:exc-four-lemma
1. Bu, @prop:exc-five-lemma ispatının ikinci yarısıdır. $z \in B_3$ olsun. $f_4$ örten olduğundan $\beta_3 z = f_4(y)$'dir. O zaman $f_5(\alpha_4 y) = \beta_4 \beta_3 z = 0$ olur, dolayısıyla $f_5$ birebir olduğundan $\alpha_4 y = 0$'dır ve $y = \alpha_3 x$'tir. Şimdi $\beta_3 (z - f_3 x) = 0$'dır, dolayısıyla $f_2$ örten olduğundan $z - f_3 x = \beta_2 f_2(v)$'dir. Demek ki $z = f_3(x + \alpha_2 v)$ olur.
2. Bu, ilk yarısıdır. $f_3(x) = 0$ olsun. O zaman $f_4(\alpha_3 x) = 0$ olur, dolayısıyla $f_4$ birebir olduğundan $\alpha_3 x = 0$'dır ve $x = \alpha_2 y$'dir. Şimdi $\beta_2 f_2(y) = 0$'dır, dolayısıyla $f_1$ örten olduğundan $f_2(y) = \beta_1 f_1(w)$'dir. O zaman $f_2(y - \alpha_1 w) = 0$ olur, dolayısıyla $f_2$ birebir olduğundan $y = \alpha_1 w$'dir ve $x = \alpha_2 \alpha_1 w = 0$'dır.
3. Beş lemması, orta terimler arasında, bütün kareleri değişmeli yapan bir $f_3$ homomorfizması gerektirir. Uç terimlerin soyut bir izomorfizması böyle bir dönüşüm vermez. Aslında burada böyle bir $f_3$ yoktur: her satırın iki ucunda da $0$ olduğundan lemma gereğince bir izomorfizma olurdu, ama $\mathbb{Z}$, $\mathbb{Z} \oplus \mathbb{Z}/2$'ye izomorf değildir.
:::

::: solution exr:exc-disc-local
$|x| < 1$ olsun. $\{ |y| < 1 \}$ açık yuvarı $x$'in $\mathbb{R}^n$'ye homeomorf bir komşuluğudur. Demek ki @prop:exc-manifold-local önermesinin 1. maddesi gereğince $H_k(D^n, D^n - x)$, $k = n$ için $\mathbb{Z}$, öteki durumlarda $0$'dır.

$|x| = 1$ olsun. Disk büzülebilirdir. $D^n - x$ kümesi $0$'a göre yıldız biçimlidir: $D^n$'deki $y \ne x$ ve $0 \le t < 1$ için $|t y| < 1$'dir, dolayısıyla $y$'den $0$'a giden doğru parçası $x$'ten geçmez. Demek ki $D^n - x$ de büzülebilirdir ve $(D^n, D^n - x)$'in indirgenmiş dizisi bütün $k$ için $H_k(D^n, D^n - x) = 0$ verir.

$D^n$'nin bir $h$ homeomorfizması yerel homolojiyi korur. Demek ki $S^{n-1}$'in noktalarını $S^{n-1}$'in içine gönderir ve $h^{-1}$ de aynısını yapar, dolayısıyla $h(S^{n-1}) = S^{n-1}$'dir. $\mathbb{R}^n$'nin her noktasının $n$ derecesindeki grubu $\mathbb{Z}$'dir, $D^n$'deki $S^{n-1}$'in noktalarınınki ise değildir. Demek ki $D^n$, $\mathbb{R}^n$'ye homeomorf değildir. (Bunu kompaktlık da gösterir.)
:::

::: solution exr:exc-rp2-mv
$U$ Möbius şeridi ve $U \cap V$ dairesel halkası, orta çemberlerinin homotopi tiplerine sahiptir. Dairesel halkanın orta çemberi şeridin sınır çemberine paraleldir, dolayısıyla $U$'nun orta çemberinin çevresinde iki kez dolanır (@ex:exc-mv-klein). $V$ diski büzülebilirdir. İndirgenmiş dizi şudur:
$$ 0 \to H_2(\mathbb{R}P^2) \to H_1(U \cap V) \xrightarrow{\Phi} H_1(U) \oplus H_1(V) \xrightarrow{\Psi} H_1(\mathbb{R}P^2) \to \tilde{H}_0(U \cap V) = 0 , $$
burada $H_2(U) = H_2(V) = 0$'dır. Orta çemberlerin tabanlarında $\mathbb{Z} \oplus 0$'da $\Phi(1) = (2, 0)$'dır. Bu dönüşüm birebirdir ve koçekirdeği $\mathbb{Z}/2$'dir. Demek ki $H_2(\mathbb{R}P^2) = 0$ ve $H_1(\mathbb{R}P^2) \cong \mathbb{Z}/2$'dir. $n \ge 3$ için dizideki bütün gruplar $0$'dır. Bu, @eq:exc-two-cell dizisinin $[\varphi] = 2$ ile verdiği sonuçtur.
:::

::: solution exr:exc-subdivide-compute
Bir kompleksin `k` maksimal yüzleriyle, `k = Subdivide(k)` döngüsü ve ardından `c := New(k)`, `c.Counts()`, `Betti(c)` ve `c.Euler()` tabloyu verir. Simidin üçgenleri $7$ modülünde $\{ i, i + 1, i + 3 \}$ ve $\{ i, i + 2, i + 3 \}$'tür. Projektif düzlem, yarı yirmiyüzlünün $10$ üçgenine sahiptir.

| kompleks | düzey 0 | düzey 1 | düzey 2 | Betti sayıları | $\chi$ |
| --- | --- | --- | --- | --- | --- |
| bir dörtyüzlünün sınırı | $4, 6, 4$ | $14, 36, 24$ | $74, 216, 144$ | $1, 0, 1$ | $2$ |
| simit | $7, 21, 14$ | $42, 126, 84$ | $252, 756, 504$ | $1, 2, 1$ | $0$ |
| projektif düzlem | $6, 15, 10$ | $31, 90, 60$ | $181, 540, 360$ | $1, 0, 0$ | $1$ |

Her düzey bir öncekinden, @alg:exc-subdivide için verilen $f_0 + f_1 + f_2$, $2 f_1 + 6 f_2$ ve $6 f_2$ sayılarıyla çıkar. Betti sayıları her düzeyde aynıdır. Altbölüntünün uzayı aynıdır ve simpleksel homoloji tekil homolojidir (@thm:shom-simplicial-singular). Euler karakteristiği değişmez: $\chi(\operatorname{Sd} \mathcal{K}) = (f_0 + f_1 + f_2) - (2 f_1 + 6 f_2) + 6 f_2 = f_0 - f_1 + f_2$.
:::

::: solution exr:exc-mv-compute
Köşe $0$ olsun. $A$ yıldızı, $0$'ın çevresindeki $5$ üçgendir, yani bir disktir. Öteki $5$ üçgen $B$'yi, yani bir Möbius şeridini oluşturur ve $A \cap B$, $0$'ın linkidir, yani $5$ ayrıtlı bir çevrimdir. `Sequence` aşağıdaki satırları döndürür.

| $n$ | $b_n(A \cap B)$ | $b_n(A)$ | $b_n(B)$ | $\varphi_n$ | @eq:exc-mv-ranks ile $b_n(X)$ |
| --- | --- | --- | --- | --- | --- |
| $0$ | $1$ | $1$ | $1$ | $1$ | $1 + 1 - 1 = 1$ |
| $1$ | $1$ | $0$ | $1$ | $1$ | $0 + 1 - 1 + 1 - 1 = 0$ |
| $2$ | $0$ | $0$ | $0$ | $0$ | $0 + 0 - 0 + 1 - 1 = 0$ |

Öngörüler $X$'in $1, 0, 0$ Betti sayılarıyla uyuşur. Link, şeridin orta çemberinin çevresinde iki kez dolanır, dolayısıyla $\varphi_1 = 1$'dir: $\mathbb{Q}$ üzerinde $1 \mapsto 2$ dönüşümü bir izomorfizmadır. $\mathbb{Z}$ üzerinde koçekirdeği $\mathbb{Z}/2$'dir ve bu $H_1(\mathbb{R}P^2)$'dir. $\mathbb{Q}$ üzerinde koçekirdek $\mathbb{Q} / 2 \mathbb{Q} = 0$'dır. Bir Betti sayısı bir grubun yalnızca serbest kısmını sayar ve burulma $\mathbb{Q}$ üzerinde yok olur.
:::

::: solution exr:exc-natural
Bir $f$ zincir dönüşümü için $f_* [z] = [f z]$'dir. Demek ki $(g f)_* = g_* f_*$ olur ve $\beta i = i' \alpha$, $\beta_* i_* = i'_* \alpha_*$ verir. Aynı biçimde $\gamma j = j' \beta$, $\gamma_* j_* = j'_* \beta_*$ verir.

$c$, $C_n$'nin bir çevrimi olsun ve $b$ ile $a$'yı @eq:exc-connecting eşitliğindeki gibi, $j(b) = c$, $i(a) = \partial b$ ve $\partial [c] = [a]$ olacak biçimde seçin. O zaman $\gamma(c)$, $C'_n$'nin bir çevrimidir. $\beta(b)$ elemanı $j' \beta(b) = \gamma j(b) = \gamma(c)$ eşitliğini sağlar. Ayrıca şu olur:
$$ \partial \beta(b) = \beta(\partial b) = \beta i(a) = i' \alpha(a) . $$
Demek ki $\beta(b)$ ve $\alpha(a)$, ikinci satırdaki @eq:exc-connecting inşasının $\gamma(c)$'ye uygulanması için bir seçim takımıdır. Kısım 7.2 sınıfın seçimlere bağlı olmadığını gösterdi. Demek ki $\partial' [\gamma(c)] = [\alpha(a)]$, yani $\partial' \gamma_* [c] = \alpha_* \partial [c]$ olur.
:::

::: solution exr:exc-mv-from-excision
Çiftlerin iki dizisini, içerme dönüşümlerinin indüklediği dönüşümlerle, satırlar olarak yazın:
$$ \begin{array}{ccccccc} H_n(A \cap B) & \xrightarrow{a} & H_n(B) & \xrightarrow{b} & H_n(B, A \cap B) & \xrightarrow{c} & H_{n-1}(A \cap B) \\ \downarrow f & & \downarrow g & & \downarrow h & & \downarrow f \\ H_n(A) & \xrightarrow{a'} & H_n(X) & \xrightarrow{b'} & H_n(X, A) & \xrightarrow{c'} & H_{n-1}(A) \end{array} $$
Kareler @prop:exc-pair-sequence önermesinin 4. maddesi gereğince değişmelidir. $h$ dönüşümü @thm:exc-excision gereğince bir izomorfizmadır. Burada $f = i_*$, $a = j_*$, $a' = k_*$ ve $g = l_*$'dır. Şöyle tanımlayın:
$$ \Phi(x) = (f x, -a x) , \qquad \Psi(y, z) = a' y + g z , \qquad \Delta = c h^{-1} b' \colon H_n(X) \to H_{n-1}(A \cap B) . $$
Burada $\Phi$ ve $\Psi$, @thm:exc-mayer-vietoris teoremindeki dönüşümlerdir ve $\Delta = -\partial$'dır. İşaret tamlığı etkilemez. Tamlığı üç yerde kontrol ederiz. Her adım bir kareyi ve tam satırları kullanır.

$H_n(A) \oplus H_n(B)$'de: $\Psi \Phi(x) = a' f x - g a x = 0$'dır. Tersine, $a' y + g z = 0$ olsun. O zaman $h b z = b' g z = -b' a' y = 0$ olur, dolayısıyla $b z = 0$'dır ve bir $x_0$ için $z = a x_0$'dır. Şimdi $a'(y + f x_0) = a' y + g a x_0 = 0$'dır, dolayısıyla bir $e'$ için $y + f x_0 = c' e'$ olur. $e' = h e$ yazın. O zaman $c' h e = f c e$ olur, dolayısıyla $y = f(c e - x_0)$'dır. $x = c e - x_0$ ile, $a c = 0$ olduğundan $\Phi(x) = (y, a x_0) = (y, z)$ elde ederiz.

$H_n(X)$'te: $\Delta(a' y) = c h^{-1} b' a' y = 0$ ve $\Delta(g z) = c h^{-1} h b z = c b z = 0$'dır. Tersine, $\Delta w = 0$ olsun. O zaman bir $z$ için $h^{-1} b' w = b z$ olur, dolayısıyla $b'(w - g z) = b' w - h b z = 0$'dır. Demek ki bir $y$ için $w - g z = a' y$ ve $w = \Psi(y, z)$ olur.

$H_{n-1}(A \cap B)$'de: $e = h^{-1} b' w$ olsun. O zaman $a \Delta w = a c e = 0$ ve $f \Delta w = f c e = c' h e = c' b' w = 0$ olur, dolayısıyla $\Phi \Delta = 0$'dır. Tersine, $\Phi(x) = 0$, yani $f x = 0$ ve $a x = 0$ olsun. O zaman bir $e$ için $x = c e$'dir. $c' h e = f c e = 0$ olduğundan bir $w$ için $h e = b' w$'dir ve $\Delta w = c e = x$ olur.
:::

::: solution exr:exc-brouwer-variant
1. $D$, $Y$'yi içeren kapalı bir yuvar olsun ve $r \colon D \to Y$, $x$'i $Y$'nin $x$'e en yakın noktasına göndersin. Bu nokta $Y$ kompakt olduğundan vardır ve $Y$ dışbükey olduğundan tektir. Bu nokta, bütün $q \in Y$ için $(x - r(x)) \cdot (q - r(x)) \le 0$ olan $r(x) \in Y$ noktasıdır. Bu eşitsizlikte $q = r(y)$, $y$ için olan eşitsizlikte $q = r(x)$ koyun ve ikisini toplayın. Bu, $|r(x) - r(y)|^2 \le (x - y) \cdot (r(x) - r(y))$ verir, dolayısıyla $|r(x) - r(y)| \le |x - y|$ olur ve $r$ süreklidir. Bir $f \colon Y \to Y$ dönüşümü için, $D$, $D^n$'ye homeomorf olduğundan $f r \colon D \to D$ dönüşümünün @cor:exc-brouwer gereğince bir $x$ sabit noktası vardır. O zaman $x = f(r(x))$, $Y$'dedir, dolayısıyla $r(x) = x$ ve $f(x) = x$ olur. İç nokta gerekli değildir.
2. Bütün $x$ için $g(x) \ne 0$ olduğunu varsayın. O zaman $x \mapsto g(x) / |g(x)|$ bir $D^n \to S^{n-1}$ dönüşümüdür ve $S^{n-1}$'in her noktasını sabit tutar. Bu, @cor:exc-brouwer sonucunun 1. maddesinin olanaksız kıldığı bir retraksiyondur.
3. Yine $g$'nin sıfırı olmadığını varsayın. $x \in S^{n-1}$ ve $t \in [0, 1]$ için $H(x, t) = (1 - t) x + t g(x)$ olsun. O zaman $H(x, t) \cdot x = (1 - t) + t \, g(x) \cdot x > 0$ olur, dolayısıyla $H(x, t) \ne 0$'dır. $F \colon D^n \to \mathbb{R}^n \setminus \{ 0 \}$'ı $|y| \le \frac{1}{2}$ için $F(y) = g(2 y)$ ile, $\frac{1}{2} \le |y| \le 1$ için $F(y) = H(y / |y|, 2 - 2 |y|)$ ile tanımlayın. $|y| = \frac{1}{2}$ için iki formül aynı değeri verir, dolayısıyla $F$ yapıştırma lemması gereğince süreklidir. $|y| = 1$ için $F(y) = y$'dir. Demek ki $F / |F|$, $D^n$'den $S^{n-1}$ üzerine bir retraksiyondur ve bu olanaksızdır.
:::

::: solution exr:exc-boundary-maps
1. $x$, haritası $h \colon U \to h(U) \subseteq \mathbb{H}^n$ ve $h(x)_n > 0$ olan bir iç nokta olsun. $h^{-1}(\{ y_n > 0 \})$ açık kümesinin noktaları iç noktalardır, dolayısıyla iç noktaların kümesi açıktır. @cor:exc-boundary gereğince $\partial M$ onun tümleyenidir, dolayısıyla $\partial M$ kapalıdır. Şimdi $x \in \partial M$ olsun ve $h$, $h(x)$ hiperdüzlemin üzerinde olan bir harita olsun. Yine @cor:exc-boundary gereğince $U$'nun bir noktası, ancak ve ancak $h$ onu hiperdüzleme gönderiyorsa bir sınır noktasıdır. Demek ki $h$, $U \cap \partial M$'den $\mathbb{R}^{n-1}$ hiperdüzleminin bir açık alt kümesi üzerine bir homeomorfizmaya kısıtlanır. $M$'nin Hausdorff özelliğiyle bu, $\partial M$'nin bir $(n - 1)$-manifold olduğunu gösterir. Her noktasının, $\mathbb{R}^{n-1}$'in bir açık alt kümesine, dolayısıyla $\mathbb{R}^{n-1}$'e homeomorf bir komşuluğu vardır. @prop:exc-manifold-local gereğince sınır noktası yoktur.
2. @cor:exc-boundary gereğince $f(\partial M) \subseteq \partial N$ ve $f^{-1}(\partial N) \subseteq \partial M$'dir. Demek ki $f$, $\partial M$'yi $\partial N$ üzerine gönderir. Bir homeomorfizmanın bir alt uzaya kısıtlaması, görüntüsü üzerine bir homeomorfizmadır.
3. Dairesel halkada, ikinci koordinatı $0$ ya da $1$ olan noktaların, onları sınır doğrusuna gönderen yarı düzlem haritaları vardır; öteki noktaların çevresinde diskler vardır. Demek ki sınırı $S^1 \times \{ 0, 1 \}$'dir, yani iki çemberdir ve bağlantılı değildir. Möbius şeridini, $(0, y)$ ile $(1, -y)$ birbirine yapıştırılmış $[0, 1] \times [-1, 1]$ olarak yazın. Aynı biçimde sınırı $y = 1$ ve $y = -1$ kenarlarının görüntüsüdür. Yapıştırma, birinci kenarın $(1, 1)$ bitişini ikincinin $(0, -1)$ başlangıcıyla, $(1, -1)$'i de $(0, 1)$ ile birleştirir. Demek ki sınır, bağlantılı olan tek bir çemberdir. Bir homeomorfizma madde 2 gereğince bir sınırı öteki üzerine gönderirdi, dolayısıyla iki uzay homeomorf değildir.
:::

::: solution exr:exc-brouwer-domain
1. $V \subseteq M$ açık ve $x \in V$ olsun. $N$'nin $f(x)$ çevresinde bir $\psi$ haritasını, yani bir $W$ açık kümesinden $\mathbb{R}^n$'nin bir açık alt kümesi üzerine bir homeomorfizmayı seçin. Sonra $M$'nin $x$ çevresinde, $U$ tanım kümesi $V \cap f^{-1}(W)$'nin içinde olan bir $\phi$ haritasını seçin. $\psi f \phi^{-1} \colon \phi(U) \to \mathbb{R}^n$ dönüşümü sürekli ve birebirdir, dolayısıyla görüntüsü @thm:exc-invariance-domain gereğince açıktır. Demek ki $f(U) = \psi^{-1}(\psi f \phi^{-1}(\phi(U)))$, $W$'de, dolayısıyla $N$'de açıktır. $f(x)$'i içerir ve $f(V)$'nin içindedir. Demek ki $f(V)$ açıktır ve $f$ açıktır. Açık, sürekli ve birebir bir dönüşüm, görüntüsü üzerine bir homeomorfizmadır.
2. $f(M)$ görüntüsü kompakttır ve dolayısıyla $N$ Hausdorff uzayında kapalıdır. Madde 1 gereğince açıktır ve boş değildir. $N$ bağlantılı olduğundan $f(M) = N$'dir.
3. $f \colon S^n \to \mathbb{R}^n$'nin sürekli ve birebir olduğunu varsayın. Küre kompakt bir $n$-manifolddur ve $\mathbb{R}^n$ bağlantılıdır, dolayısıyla $f$ madde 2 gereğince örtendir. Ama $\mathbb{R}^n$ kompakt değildir ve kompakt bir uzayın görüntüsü kompakttır. Şimdi, $M$ boş olmayan bir $n$-manifold ve $N$, $m < n$ olan bir $m$-manifold olmak üzere $f \colon M \to N$ sürekli ve birebir olsun. $N \times \mathbb{R}^{n-m}$ $n$-manifolduna giden $x \mapsto (f(x), 0)$ dönüşümü sürekli ve birebirdir. Görüntüsü madde 1 gereğince açıktır, ama boş olmayan hiçbir açık küme içermeyen $N \times \{ 0 \}$'ın içindedir.
:::

::: solution exr:exc-eilenberg-steenrod
$h_n(X) \to h_n(\text{nokta})$ dönüşümünün çekirdeği için $\tilde{h}_n(X)$ yazın. $X$ büzülebilirse homotopi aksiyomu $h_n(X) \to h_n(\text{nokta})$'nın bir izomorfizma olduğunu gösterir.

1. *İki nokta.* $X = \{ p, q \}$ ve $A = \{ p \}$ olsun. Hem açık hem kapalı olan $\{ p \}$'nin eksizyonu $h_n(X, A) \cong h_n(\{ q \})$ verir. $X \to A$ sabit dönüşümü içerme dönüşümünün bir sol tersidir, dolayısıyla $h_n(A) \to h_n(X)$ her $n$ için birebirdir ve parçalanır. O zaman her $\partial$ $0$'dır ve $h_n(X) \cong h_n(A) \oplus h_n(X, A)$ olur. Demek ki $h_0(S^0) \cong G^2$, $\tilde{h}_0(S^0) \cong G$ ve $n \ne 0$ için $h_n(S^0) = 0$'dır.

*Disk.* $k \ge 1$ ve $p \in S^{k-1}$ olsun. $\{ p \} \to S^{k-1} \to D^k$ bileşkesi izomorfizmalar indükler, dolayısıyla $h_n(S^{k-1}) \to h_n(D^k)$ örtendir ve parçalanır; çekirdeği $\tilde{h}_n(S^{k-1})$'dir. Her $h_n(D^k) \to h_n(D^k, S^{k-1})$ dönüşümü $0$'dır ve çiftin dizisi $h_n(D^k, S^{k-1}) \cong \tilde{h}_{n-1}(S^{k-1})$ verir.

*Küre.* $N$, $S^k$'nin kuzey kutbu, $A = S^k \setminus N$ ve $Z = \{ x_{k+1} < 0 \}$ olsun. $Z$'nin kapanışı $A$ açık kümesinin içindedir. Eksizyon, $D_+$ kapalı üst yarım küre olmak üzere, $h_n(D_+, D_+ \setminus N) \cong h_n(S^k, A)$ verir. $A$ kümesi büzülebilirdir, dolayısıyla disk için olduğu gibi $h_n(S^k, A) \cong \tilde{h}_n(S^k)$'dir. $(D_+, S^{k-1}) \to (D_+, D_+ \setminus N)$ içerme dönüşümü $D_+$ üzerinde birim dönüşümdür ve bir $S^{k-1} \to D_+ \setminus N$ homotopi denkliğidir. Çiftlerin iki dizisi üzerinde beş lemması $h_n(D_+, S^{k-1}) \cong h_n(D_+, D_+ \setminus N)$ verir. Demek ki $\tilde{h}_n(S^k) \cong h_n(D^k, S^{k-1}) \cong \tilde{h}_{n-1}(S^{k-1})$'dir.

Tümevarımla $n = k$ için $h_n(D^k, S^{k-1}) \cong G$'dir, öteki durumlarda bu grup $0$'dır. $k \ge 1$ için, $n = 0$ ve $n = k$ olduğunda $h_n(S^k) \cong G$, öteki durumlarda $h_n(S^k) = 0$'dır. Bu, zincirlerin yerine aksiyomlarla Kısım 7.4'ün ispatıdır.

2. @exr:exc-mv-from-excision alıştırmasının çözümü yalnızca üç olguyu kullanır: $(B, A \cap B)$ ve $(X, A)$ çiftlerinin dizileri tamdır, içerme dönüşümü değişmeli bir merdiven verir ve eksizyon dönüşümü bir izomorfizmadır. Aksiyomlar üçünü de verir. $S^k$'nin iki açık $U$ ve $V$ kalotuyla bu, bir $\cdots \to h_n(U \cap V) \to h_n(U) \oplus h_n(V) \to h_n(S^k) \to h_{n-1}(U \cap V) \to \cdots$ tam dizisi verir.

3. *Ayrık birleşimler.* $P$ ve $Q$ açık olmak üzere $X = P \sqcup Q$ için, $U \cap V = \varnothing$ ile madde 2 $h_n(P \sqcup Q) \cong h_n(P) \oplus h_n(Q)$ verir. Burada $(\varnothing, \varnothing)$ çiftinin dizisinden $h_n(\varnothing) = 0$'dır. Çiftlerin dizileri üzerinde beş lemması bunu $(P \sqcup Q, A \sqcup B)$ çiftlerine genişletir.

*Hücreler.* $V$, $k$-simplekslerin ağırlık merkezlerinin çevresindeki küçük $B_x$ açık yuvarları çıkarılmış $X^k$ olsun ve $B'_x$, yarıçapı bunun iki katı olan açık yuvarlar olsun. Radyal izdüşüm $X^{k-1}$'i $V$'nin bir deformasyon retraktı yapar. Demek ki beş lemması gereğince $h_n(X^k, X^{k-1}) \cong h_n(X^k, V)$'dir. Kapalı olan ve $V$'nin içinin içinde bulunan $Z = X^k \setminus \bigcup_x B'_x$ kümesini eksizyonla çıkarın. Geriye $\bigsqcup_x (B'_x, B'_x \setminus B_x)$ çifti kalır. $\sigma_x$ karakteristik dönüşümü ağırlık merkezinin yakınında bir homeomorfizmadır, dolayısıyla $(\Delta^k, \partial \Delta^k)$'de aynı adımlar $h_n(\Delta^k, \partial \Delta^k) \cong h_n(B'_x, B'_x \setminus B_x)$ verir. Ayrık birleşimlerle, $h_n(X^k, X^{k-1})$, $k$-simpleksler üzerinden $h_n(\Delta^k, \partial \Delta^k) \cong h_n(D^k, S^{k-1})$'in kopyalarının direkt toplamıdır. Her adım homotopi aksiyomunu, tamlığı, eksizyonu ya da beş lemmasını kullandı, zincirleri kullanmadı.
:::
