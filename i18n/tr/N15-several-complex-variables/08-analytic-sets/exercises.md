---
title: "Alıştırmalar"
source: content/N15-several-complex-variables/08-analytic-sets/exercises.md
source_hash: "513ed511"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:aset-regular-points {level=1}
Şu kümelerin tekil noktalarını bulun.

1. $z^2 + w^2 = 1$, $\mathbb{C}^2$'de
2. $zw(z - w) = 0$, $\mathbb{C}^2$'de
3. $z^2 = w^5$, $\mathbb{C}^2$'de
4. $xyz = 0$, $\mathbb{C}^3$'te
5. $xy = z^3$, $\mathbb{C}^3$'te
:::

::: exercise exr:aset-dimension-point {level=1}
$A \subseteq \mathbb{C}^4$, $(z, w, v, u)$ koordinatlarıyla, $zw = zv = 0$ ile verilsin. İndirgenemez bileşenleri, her $x \in A$ için $\dim_x A$ boyutunu ve tekil noktaları bulun. Boyutları @cor:aset-cut sonucunun 2. maddesiyle karşılaştırın.
:::

::: exercise exr:aset-three-lines {level=1}
$A = \{z^2w = w^3\} \subseteq \mathbb{C}^2$ olsun. $A$'nın indirgenemez bileşenlerini, $A$'nın $(0, 0)$'daki ve $(1, 1)$'deki filizlerininkileri ve $\mathbb{C}^2 \setminus \{0\}$'da $A \setminus \{0\}$'ınkileri bulun.
:::

::: exercise exr:aset-conjugate {level=1}
$\{(z, w) : w = \bar z\}$, $\mathbb{C}^2$'de bir analitik küme midir? $0$ yakınında onun üzerinde sıfır olan bütün $f \in \mathcal{O}_2$'leri bulun.
:::

::: exercise exr:aset-axis-ideal {level=1}
$Z \subseteq \mathbb{C}^3$, $(z, w, v)$ koordinatlarıyla, $z$-ekseni olsun. $\mathcal{I}(Z_0)$'ı bulun. $(w + zv, v)$, $(w, zv)$ ve $(w^2, v)$ ideallerinden hangileri için $\mathcal{V}(I) = Z_0$'dır? Bunlardan hangileri $\mathcal{I}(Z_0)$'a eşittir?
:::

::: exercise exr:aset-intersection {level=2}
$j \in J$ için $A_j$, açık bir $\Omega \subseteq \mathbb{C}^n$ kümesinde analitik kümeler olsun.

1. Bunlardan sonlu sayıdasının birleşiminin analitik olduğunu gösterin. Kapalı olan ve analitik olmayan sonsuz bir birleşim verin.
2. $\bigcap_{j \in J} A_j$'nin, sonsuz $J$ için de, analitik olduğunu gösterin. $A_j$'nin bir $a$ noktasının yakınındaki denklemleri yalnızca $j$'ye bağlı bir komşulukta geçerli olabilir.
:::

::: exercise exr:aset-nonseparation {level=2}
$\Omega$, $\mathbb{C}^n$'de bir bölge ve $A \ne \Omega$, $\Omega$'da bir analitik küme olsun. $\Omega \setminus A$'nın bağlantılı ve $\Omega$'da yoğun olduğunu gösterin. Bundan tersinir matrislerin $GL_m(\mathbb{C})$ grubunun bağlantılı olduğu sonucunu çıkarın.
:::

::: exercise exr:aset-two-generators {level=2}
$\mathfrak{p}$, @ex:aset-space-curve içindeki gibi, $t \mapsto (t^3, t^4, t^5)$ eğrisinin $0$'daki ideali olsun.

1. Hiçbir iki elemanın $\mathfrak{p}$'yi üretmediğini gösterin. *İpucu:* ikinci dereceden terimlere bakın.
2. $h = z_3^3 - 2z_1^2z_2z_3 + z_1^5$ olsun. Eğrinin $z_2^2 - z_1z_3$ ve $h$ fonksiyonlarının sıfır kümesi olduğunu gösterin. *İpucu:* $z_2^2 = z_1z_3$ olan noktaları $(a^2, ab, b^2)$ olarak yazın.
:::

::: exercise exr:aset-polynomial-map {level=2}
1. $F : \mathbb{C}^2 \to \mathbb{C}^2$ birebir ve bileşenleri polinom olsun. $\det F'$'nin sabit ve $0$'dan farklı olduğunu gösterin.
2. Determinantı sabit olmayan, birebir holomorf bir $\mathbb{C}^2 \to \mathbb{C}^2$ dönüşümü verin.
3. Determinantının sıfırı olmadığı hâlde birebir olmayan holomorf bir $\mathbb{C}^2 \to \mathbb{C}^2$ dönüşümü verin.
:::

::: exercise exr:aset-plane-curves {level=2}
$V \subseteq \mathbb{P}^n$ için bir noktadaki boyut, $\mathbb{C}^n$'nin kopyalarından birinde alınır.

1. $V, W \subseteq \mathbb{P}^2$, her birinin, boyutun en az 1 olduğu bir noktası olan analitik kümeler olsun. $V \cap W \ne \emptyset$ olduğunu gösterin.
2. $V, W \subseteq \mathbb{P}^n$, $\dim V + \dim W \ge n$ olan analitik kümeler olsun. $V \cap W \ne \emptyset$ olduğunu gösterin. Bu, $\mathbb{C}^n$'de doğru mudur?
:::

::: exercise exr:aset-balls {level=2}
$F : B_n \to B_m$, birim yuvarlar arasında has holomorf bir dönüşüm olsun. $n \le m$ olduğunu ve $n = m$ ise $F$'nin örten olduğunu gösterin. $m = n + 1$ için örten olmayan bir örnek, $n = m = 1$ için birebir olmayan bir örnek verin.
:::

::: exercise exr:aset-milnor {level=2}
$f(0) = 0$ olan bir $f \in \mathcal{O}_n$ alın ve $J = (\partial_1f, \dots, \partial_nf)$ olsun. $0$, bütün $\partial_jf$'lerin bir sıfırıysa ve $f, \partial_1f, \dots, \partial_nf$ fonksiyonlarının $0$ yakınında başka ortak sıfırı yoksa $f$'nin $0$'da bir *yalıtılmış tekil noktası* olduğunu söyleriz.

1. $f$'nin $0$'da bir yalıtılmış tekil noktası olsun. $\dim_{\mathbb{C}} \mathcal{O}_n/J$'nin sonlu olduğunu gösterin.
2. Bu boyutu $z^2 + w^3$ ve $z^3 + w^4$ için hesaplayın ve $x^2 - y^2z$ şemsiyesi için sonsuz olduğunu gösterin.
:::

::: exercise exr:aset-weakly-holomorphic {level=2}
$A$, $w^2 = z^3$ sivri noktalı eğrisi ve $F(t) = (t^2, t^3)$ olsun. $g : A \to \mathbb{C}$, $A$ üzerinde sürekli ve $A \setminus \{0\}$ altmanifoldu üzerinde holomorf olsun.

1. $h = g \circ F$'nin bir tam fonksiyon olduğunu ve her $h$ tam fonksiyonunun tam olarak bir $g$'den geldiğini gösterin.
2. $g$'nin $0$ yakınında, ancak ve ancak $h'(0) = 0$ ise $(z, w)$'nin holomorf bir fonksiyonunun kısıtlaması olduğunu gösterin.
3. $z$'ye göre filizlerin halkası $\mathcal{O}_1$ üzerinde, $g = w/z$, $g(0) = 0$ fonksiyonunu sıfır olarak kabul eden monik bir polinom bulun.
:::

::: exercise exr:aset-sheets-program {level=2 compute=true}
$f \in \mathbb{Q}[z, w]$ için $f(0) = 0$ olsun ve $f$'nin $\mathcal{O}_2$'de katlı çarpanı olmasın. $f = 0$ eğrisinin $0$ yakınında, $(u, v)$ yönündeki doğrular boyunca izdüşümünü alırız.

1. Yaprak sayısının, $s \mapsto f(su, sv)$ fonksiyonu $0$ değilse, bu fonksiyonun $s = 0$'daki mertebesi olduğunu gösterin.
2. Bu sayı için bir program yazın. Onu $w^2 = z^3$ ve $w^2 = z^2 + z^3$ ile $(0, 1)$, $(1, 0)$ ve $(1, 1)$ yönleri için test edin.
3. Sayı hangi yönler için $f$'nin $0$'daki mertebesinden büyüktür?
:::

::: exercise exr:aset-meromorphic {level=3}
$\mathbb{P}^n$ üzerinde bir *meromorf fonksiyon*, açık bir $(U_i)$ örtüsü ve $U_i \cap U_j$ üzerinde $p_iq_j = p_jq_i$ olan $p_i, q_i \in \mathcal{O}(U_i)$ fonksiyonlarıyla verilir; burada $q_i$ boş olmayan hiçbir açık küme üzerinde özdeş olarak $0$ değildir. Bunun rasyonel olduğunu gösterin: aynı dereceden öyle homojen $p$ ve $q$ polinomları vardır ki $q \ne 0$'dır ve $q_i \ne 0$ ile $q \ne 0$ olan yerde $p_i/q_i = p/q$'dur. Şu adımları kullanın.

1. $P$, üzerinde fonksiyonun holomorf olduğu bir komşuluğu bulunmayan noktaların kümesi olsun. $p_i$ ve $q_i$'yi bir $a$ noktasının yakınında ortak çarpansız alın ve $P$'nin orada $q_i$'nin sıfır kümesi olduğunu gösterin.
2. $Q \ne 0$, $P$ üzerinde sıfır olan homojen bir polinom olsun. Bir $N$ için $Q^N$ ile fonksiyonun çarpımının $\mathbb{C}^{n + 1} \setminus \{0\}$ üzerinde holomorf olduğunu gösterin.
:::

::: exercise exr:aset-rank {level=3}
$0 \le r < \min(p, q)$ olmak üzere $M_r$, rankı en çok $r$ olan karmaşık $p \times q$ matrislerinin kümesi olsun.

1. $M_r$'nin $\mathbb{C}^{pq}$'da analitik olduğunu ve $M_r \setminus M_{r - 1}$'in $r(p + q - r)$ boyutlu bağlantılı bir altmanifold olduğunu gösterin. Burada $M_{-1} = \emptyset$'dir.
2. $M_r$'nin indirgenemez olduğunu ve saf boyutunun $r(p + q - r)$ olduğunu gösterin.
3. $r \ge 1$ için $M_r$'nin tekil noktalarının $M_{r - 1}$'in noktaları olduğunu gösterin. *İpucu:* bir $B \in M_{r - 1}$'de $M_r$'ye hangi vektörler teğettir?
:::

::: exercise exr:aset-growth {level=4 source=demailly2012}
$1 \le d < n$ olsun ve $z' \in \mathbb{C}^d$ ile $z = (z', z'')$ yazın. $A \ne \emptyset$, $\mathbb{C}^n$'de saf boyutu $d$ olan ve $C$ ile $N$ sabitleriyle
$$ |z''| \le C(1 + |z'|)^N \text{, bütün şunlar için: } z \in A $$
eşitsizliğini sağlayan bir analitik küme olsun. $A$'nın sonlu sayıda polinomun ortak sıfırlarının kümesi olduğunu gösterin. Şu adımları kullanın.

1. $A \to \mathbb{C}^d$ izdüşümü sonlu bir dönüşümdür ve örtendir.
2. $z''$'ye göre her $\ell$ doğrusal formu için, $A$ üzerinde $H_\ell(z', \ell(z'')) = 0$ olan ve $z'$ üzerindeki sıfırları $\ell$'nin, $A$'nın $z'$ üzerindeki noktalarında aldığı değerler olan monik bir $H_\ell \in \mathcal{O}(\mathbb{C}^d)[t]$ polinomu vardır.
3. $H_\ell$'nin katsayıları polinomdur.
4. $H_\ell(z', \ell(z''))$ fonksiyonlarının başka ortak sıfırı yoktur.

Bir $g : \mathbb{C} \to \mathbb{C}$ tam fonksiyonunun hangi $\{(z, g(z))\}$ grafikleri polinomların sıfır kümesidir?
:::

::: exercise exr:aset-lean {level=2 lean=true}
$K \subseteq \mathbb{C}^n$ kompakt ve bağlantılı olsun. Her koordinatın $K$ üzerinde maksimum ilkesini sağladığını varsayalım: $|z_j|$, $K$ üzerindeki maksimumunu $x \in K$'de alıyorsa $z_j$, $x$ yakınında $K$ üzerinde sabittir. $K$'nin en çok bir noktası olduğunu Lean'de ispatlayın. Bu, @prop:aset-compact ispatının hangi adımlarının yerini alabilir?
:::

## Konuşalım

- **Öğretin.** Bir arkadaşınıza, gerçek resminde bir “sap” olduğu hâlde karmaşık $x^2 = y^2z$ şemsiyesinin neden “sapı” olmadığını anlatın. @fig:aset-three ve @fig:aset-sheets resimlerini kullanın.
- **Tartışın.** Uzaydaki bir eğri iki fonksiyonun sıfır kümesi olabilir, oysa ideali üç üreteç gerektirir. Çalışmanızda ne zaman küme, ne zaman ideal önemlidir?
- **Proje.** Bu bölümün programını, $t$'ye göre bir resültantla, herhangi polinomlarla verilen $t \mapsto (p_1(t), p_2(t), p_3(t))$ eğrilerine genişletin. Sonra $(t^2, t^3 + t, t^4)$ eğrisi için denklemler bulun.
