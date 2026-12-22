---
title: "Çözümler"
source: content/G5-algebraic-topology/03-van-kampen/solutions.md
source_hash: "3fb20645"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:svk-examples
1. $(r_a)_*$ dönüşümü $[a]$'yı $1$'e ve $[b]$'yi $0$'a gönderir, dolayısıyla $a \cdot b \cdot a^{-1} \cdot a \cdot a$'nın sınıfı $1 + 0 - 1 + 1 + 1 = 2$'ye gider.
2. $a b b^{-1} a^{-1} b$, $b$'ye indirgenir ve $a^{-1} b a b^{-1} b a^{-1}$ önce $a^{-1} b a a^{-1}$'e, sonra $a^{-1} b$'ye indirgenir.
3. $\varphi \colon G \to A$ bir homomorfizma ve $A$ değişmeli ise, çarpanlar birbiriyle değişmeli olduğundan $\varphi(g h g^{-1} h^{-1}) = \varphi(g) \varphi(h) \varphi(g)^{-1} \varphi(h)^{-1} = 1$ olur.
:::

::: answer chk:svk-free-product
1. Birleştirilmiş kelime $x y y x x y y = x y^2 x^2 y^2$'dir. $x^2 = 1$ olduğundan bu $x y^4 = x y$ olur. Demek ki normal biçim $x y$'dir.
2. $\varphi(s t s) = \sigma \tau \sigma$, $x$'i $\sigma(\tau(-x)) = \sigma(1 + x) = -1 - x$'e gönderir; bu, $-\frac12$'ye göre yansımadır. Ayrıca $(s t s)^2 = s t s s t s = s t t s = s s = 1$ olur.
3. $G_1 \ast_H G_2$'den çıkan bir homomorfizma, $\varphi_1 i_1 = \varphi_2 i_2$ olan bir $\varphi_1$, $\varphi_2$ çiftidir ve o zaman $\varphi_1 = \varphi_2 i_2 i_1^{-1}$, $\varphi_2$ tarafından belirlenir. Demek ki $G_2$, $i_2 i_1^{-1} \colon G_1 \to G_2$ ve $\mathrm{id} \colon G_2 \to G_2$ dönüşümleriyle, ileri itmenin evrensel özelliğine sahiptir. Evrensel özellikteki teklik gereğince aynı dönüşümlerin iki ileri itmesi izomorftur.
:::

::: answer chk:svk-theorem
1. $U$ ve $V$, @prop:tmap-stereographic önermesindeki gibi stereografik izdüşümle $\mathbb{R}^2$'ye homeomorftur, dolayısıyla basit bağlantılıdır ve $U \cap V$ yol bağlantılıdır. Teorem $\pi_1(S^2) \cong 1 \ast_{\pi_1(U \cap V)} 1 = 1$ verir.
2. Hayır. @prop:svk-wedge gereğince grup $F_3$'tür ve $a b a^{-1} b^{-1} c$, boş kelimeden farklı indirgenmiş bir kelimedir, dolayısıyla $1$ değildir (@thm:pres-reduced-unique).
3. $g_i$ yolu, $U_i$'de olması gereken $h_i$ ilmeğini bitirir ve $U_{i+1}$'de olması gereken $h_{i+1}$ ilmeğini başlatır. Demek ki $g_i$ iki kümede de olmalıdır.
:::

::: answer chk:svk-graphs
1. $9 - 6 + 1 = 4$, dolayısıyla grup $F_4$'tür.
2. Hayır. Bağlantılı sonlu bir çizgenin her maksimal ağacının $V - 1$ ayrıtı vardır, dolayısıyla hangi ağacı alırsak alalım $E - V + 1 = 7 - 5 + 1 = 3$ ayrıt onun dışındadır.
3. $4 \cdot 3^2 = 36$. Yürüyüş $a b b^{-1} a$ kelimesini yazar ve bu $a^2$'ye indirgenir.
:::

::: answer chk:svk-cells
1. $\langle a, b \mid a^2 b^3 \rangle$. Üs matrisi, elemanlarının en büyük ortak böleni $1$ olan $(2, 3)$'tür. Demek ki Smith biçimi $(1, 0)$'dır ve değişmelileştirme $\mathbb{Z}$'dir.
2. Bir noktanın grubu aşikârdır ve teorem, aşikâr grubun, aşikâr olan sabit ilmek sınıfına göre bölümünü verir; bu da aşikârdır. Bu, @prop:fgrp-sphere ile uyumludur.
3. @prop:svk-higher-cells gereğince $\pi_1(Y) \cong \pi_1(S^1) \cong \mathbb{Z}$ olur.
:::

::: answer chk:svk-surfaces
1. Hayır. Köşeleri $v_0, \dots, v_6 = v_0$ diye numaralayın. $a$ kenarları $v_0$'ı $v_4$'e ve $v_1$'i $v_3$'e, $b$ kenarları $v_1$'i $v_5$'e ve $v_2$'yi $v_4$'e, $c$ kenarları $v_2$'yi $v_0$'a ve $v_3$'ü $v_5$'e yapıştırır. Demek ki iki sınıf vardır: $\{ v_0, v_2, v_4 \}$ ve $\{ v_1, v_3, v_5 \}$. Uyarıdaki gibi, yapıştırılmış sınır bir teta çizgesidir. Maksimal ağaç olarak $a$ ayrıtını alın. O zaman $b$ ve $c$, rankı $2$ olan serbest grubun bir tabanını verir ve kelime $b c b^{-1} c^{-1}$ olur. Demek ki grup $\langle b, c \mid b c b^{-1} c^{-1} \rangle \cong \mathbb{Z}^2$'dir ve değişmelileştirme $\mathbb{Z}^2$'dir. Altıgen, simit için başka bir kelimedir.
2. $h - 1 = 3$ olduğundan $N_4$.
3. Retraksiyonun bir doğru parçasının noktalarında $z$ ve $w$'nin açıları aynıdır, dolayısıyla hepsinin izdüşümü aynıdır. $W$ kümesi, izdüşümü $K$ üzerinde olmayan noktalardan oluşur.
:::

## Alıştırmalar

::: solution exr:svk-reduce-words
$a b b^{-1} a^{-1} b a \to a a^{-1} b a \to b a$. Sonra $a b a^{-1} a b^{-1} b a^{-1} \to a b b^{-1} b a^{-1} \to a b a^{-1}$. Son olarak $b^{-1} a a^{-1} b a b a^{-1} b^{-1} \to b^{-1} b a b a^{-1} b^{-1} \to a b a^{-1} b^{-1}$. $\mathbb{Z}^2$'deki görüntüleri $(1, 1)$, $(0, 1)$ ve $(0, 0)$'dır. Demek ki yalnızca üçüncü kelime $0$'a gider. Üçünden hiçbiri $F_2$'de $1$ değildir, çünkü her indirgenmiş biçim boş kelimeden farklı bir kelimedir ve her elemanın tek bir indirgenmiş biçimi vardır (@thm:pres-reduced-unique). Üçüncü kelime bir komütatördür: $\mathbb{Z}^2$'ye giden dönüşümün çekirdeğindedir, ama $1$ değildir.
:::

::: solution exr:svk-theta
Taban noktası olarak $p$'yi alın. $T$'de $q$'dan $p$'ye geri dönen yol $\bar{e}_1$ olduğundan $\gamma_{e_2} = e_2 \cdot \bar{e}_1$ ve $\gamma_{e_3} = e_3 \cdot \bar{e}_1$ olur. @thm:svk-graph-free gereğince $\pi_1(\Theta, p)$, $[\gamma_{e_2}]$ ve $[\gamma_{e_3}]$ üzerinde serbesttir, dolayısıyla $F_2$'dir. $e_2 \cdot \bar{e}_3$ ilmeği $e_2 \cdot \bar{e}_1 \cdot e_1 \cdot \bar{e}_3 = \gamma_{e_2} \cdot \bar{\gamma}_{e_3}$'e homotoptur, dolayısıyla sınıfı $[\gamma_{e_2}][\gamma_{e_3}]^{-1}$'dir.
:::

::: solution exr:svk-cube-rank
Köşeleri $000, \dots, 111$ dizileriyle adlandırın; tek bir yerde farklı olan iki dizi arasında bir ayrıt vardır. Şu yedi ayrıtı alın: $000$'dan $100$, $010$ ve $001$'e, $100$'den $110$ ve $101$'e, $010$'dan $011$'e ve $110$'dan $111$'e gidenler. Bunlar $8$ köşenin hepsini içeren bir ağaç oluşturur, dolayısıyla bu bir maksimal ağaçtır. Onun dışındaki beş ayrıt $010$'u $110$'a, $001$'i $101$'e, $001$'i $011$'e, $101$'i $111$'e ve $011$'i $111$'e bağlar. Demek ki $\pi_1(X) \cong F_5$ olur ve $E - V + 1 = 12 - 8 + 1 = 5$'tir.
:::

::: solution exr:svk-lean-commutator
Mathlib'de `FreeGroup α` üzerinde, indirgenmiş kelimeleri karşılaştıran bir `DecidableEq` örneği vardır ve `decide` onu çalıştırır.

```lean
import Mathlib.GroupTheory.FreeGroup.Reduce

open FreeGroup

example : (of 0 * of 1 * (of 0)⁻¹ * (of 1)⁻¹ : FreeGroup (Fin 2)) ≠ 1 := by
  decide
```
:::

::: solution exr:svk-pseudo-projective
$S^1$ üzerinde $\varphi(z) = z^n$ ve $Y = S^1 \cup_\varphi D^2$ olsun. $S^1$'in iki noktasının $\varphi$ altındaki görüntüsü ancak ve ancak $z^n = w^n$ ise, yani bir $k$ için $w = e^{2 \pi i k / n} z$ ise aynıdır. Bunlar, $z \sim e^{2 \pi i / n} z$'nin ürettiği bağıntının sınıflarıdır. Şimdi @lem:svk-polygon ispatındaki gibi, birbirinin tersi iki dönüşümle ilerleyin. $\varphi$ örtendir ve $S^1$ kompakt ve Hausdorff olduğundan kapalıdır, dolayısıyla bir bölüm dönüşümüdür (@prop:spq-closed-surjection). $D^2 \to X_n$ bölüm dönüşümü, sınır çemberi üzerinde, $\varphi$'nin lifleri üzerinde sabittir. Bu yüzden sürekli bir $S^1 \to X_n$ dönüşümü (@thm:spq-quotient-universal) ve $D^2$ üzerindeki bölüm dönüşümüyle birlikte sürekli bir $Y \to X_n$ dönüşümü verir. Öteki yönde, $D^2 \to Y$ dönüşümü $X_n$'nin sınıfları üzerinde sabittir, dolayısıyla sürekli bir $X_n \to Y$ dönüşümü verir. İki dönüşüm birbirinin tersidir, dolayısıyla $X_n$, $Y$'ye homeomorftur ve @ex:svk-cyclic gereğince grubu $\mathbb{Z}/n$'dir. Mertebeleri farklı olan gruplar izomorf değildir, dolayısıyla $X_n$ uzaylarının homotopi tipleri farklıdır (@thm:fgrp-homotopy-invariance). $X_2$ uzayı $z$'yi $-z$'ye yapıştırır, dolayısıyla projektif düzlemdir.
:::

::: solution exr:svk-sphere-wedge-circle
$S^2 \vee S^1$ için $S^2$'nin taban noktasını, komşuluğu açık bir takke olmak üzere kuzey kutbunda alın ve $S^1$'in taban noktası çevresinde küçük açık bir yay alın. İkisinin de taban noktası üzerine bir deformasyon retraksiyonu vardır. Demek ki @prop:svk-wedge $\pi_1(S^2) \ast \pi_1(S^1) = 1 \ast \mathbb{Z} \cong \mathbb{Z}$ verir. $S^1 \vee S^2 \vee \mathbb{R}P^2$ için $\mathbb{R}P^2$'nin taban noktasını diskin merkezinin görüntüsünde alın; komşuluk, merkezin çevresindeki küçük açık bir diskin görüntüsüdür ve merkez üzerine radyal bir deformasyon retraksiyonu vardır. Grup $\mathbb{Z} \ast 1 \ast \mathbb{Z}/2 \cong \mathbb{Z} \ast \mathbb{Z}/2$'dir. Değişmeli değildir: $\mathbb{Z}$'nin $a$ üreteci ve $\mathbb{Z}/2$'nin $t$ üreteciyle, $a t$ ve $t a$ indirgenmiş kelimeleri farklıdır.
:::

::: solution exr:svk-two-lines
Orijinden geçen her doğru, $0$'dan çıkan ışınların bir birleşimidir, dolayısıyla $X$, $0$'dan çıkan açık ışınların bir birleşimidir. $\mathbb{R}^3 \setminus \{ 0 \}$'ın $S^2$ üzerine $(x, t) \mapsto (1 - t) x + t x / |x|$ deformasyon retraksiyonu (@prop:htpy-punctured-space) her noktayı kendi ışını boyunca hareket ettirir. Bu yüzden, $X$'in, doğruların $S^2$ ile kesiştiği dört $\pm u$, $\pm v$ noktası çıkarılmış $S^2$ üzerine bir deformasyon retraksiyonuna kısıtlanır. $u$ ve $v$ ekvatorda olacak biçimde döndürün. $u$'dan stereografik izdüşüm, @prop:tmap-stereographic önermesindeki gibi, $S^2 \setminus \{ u \}$'yu $0$'dan geçen ve $u$'ya dik olan düzlem üzerine homeomorf olarak gönderir. $u$'su çıkarılmış ekvatoru bir doğru üzerine gönderir, dolayısıyla $-u$, $v$, $-v$ noktaları bir doğru üzerindeki üç noktaya gider. $h$ parçalı doğrusal ve artan olmak üzere, düzlemin bir $(x, y) \mapsto (h(x), y)$ homeomorfizması bunları $(-1, 0)$, $(0, 0)$ ve $(1, 0)$'a taşır. $U$, ilk iki noktası çıkarılmış $\{ x < \frac12 \}$ ve $V$, üçüncüsü çıkarılmış $\{ x > \frac14 \}$ olsun. $k$, $(-\infty, \frac12)$'den $\mathbb{R}$ üzerine, $-1$'i $-1$'e ve $0$'ı $1$'e gönderen artan bir homeomorfizma olmak üzere, bir $(x, y) \mapsto (k(x), y)$ dönüşümü $U$'yu $(\pm 1, 0)$ noktaları çıkarılmış düzlem üzerine gönderir. Demek ki @ex:svk-figure-eight gereğince $\pi_1(U) \cong F_2$ olur. $V$ kümesi, bir noktası çıkarılmış dışbükey bir kümedir, dolayısıyla $\pi_1(V) \cong \mathbb{Z}$'dir ve $U \cap V$ dışbükey bir şerittir. Demek ki $\pi_1(X) \cong F_2 \ast \mathbb{Z} \cong F_3$ olur. İki doğru paralelse $X$, iki noktası çıkarılmış düzlem ile $\mathbb{R}$'nin çarpımıdır. @prop:fgrp-product gereğince grubu $F_2 \times 1 \cong F_2$'dir.
:::

::: solution exr:svk-dihedral-index-two
$s^2$ ve $t^2$, $0$'a gittiğinden, @thm:pres-dyck gereğince $\varepsilon(s) = \varepsilon(t) = 1$ olan bir $\varepsilon \colon G \to \mathbb{Z}/2$ homomorfizması vardır. İndirgenmiş bir kelimeyi, $2$ modülünde uzunluğuna gönderir. Demek ki uzunluğu çift olan kelimeler onun çekirdeğini oluşturur; $\varepsilon$ örten olduğundan bu, indeksi $2$ olan bir alt gruptur. @ex:svk-infinite-dihedral gereğince her eleman, $c = t s$ ile $c^k$ ya da $c^k t$'dir. Şimdi $\varepsilon(c^k) = 0$ ve $\varepsilon(c^k t) = 1$'dir, dolayısıyla çekirdek $\{ c^k \}$'dir, yani $c$'nin ya da $c^{-1} = s t$'nin ürettiği alt gruptur. $\varphi$ dönüşümü $c^k$'yi $k$ kadar ötelemeye gönderir, bu yüzden $c$'nin kuvvetlerinin hepsi farklıdır ve çekirdek $\mathbb{Z}$'ye izomorftur.
:::

::: solution exr:svk-rp2-wedge
Her $\mathbb{R}P^2$'nin taban noktasını diskin merkezinin görüntüsünde alın. Merkezin çevresindeki küçük açık bir diskin görüntüsü açıktır ve merkez üzerine radyal bir deformasyon retraksiyonu vardır, dolayısıyla @prop:svk-wedge uygulanır. Grup $\mathbb{Z}/2 \ast \mathbb{Z}/2$'dir, yani @ex:svk-infinite-dihedral örneğindeki sonsuz dihedral gruptur. $s$ ve $t$ üreteçler ise $t s$'nin mertebesi sonsuzdur, çünkü $\varphi(t s)$, $x \mapsto x + 1$ ötelemesidir.
:::

::: solution exr:svk-abelianize-compute
`Reduce`; `ba`, `abA` ve `abAB` döndürür. `Abelianize` şu sonuçları verir. $\langle a, b \mid a^3 b^{-2} \rangle$ için matris, en büyük ortak böleni $1$ olan $(3, -2)$'dir, dolayısıyla grup $\mathbb{Z}$'dir. $\langle a, b \mid a^2 b^2 \rangle$ için birinci sütunu ikinciden çıkardığımızda $(2, 2)$ matrisi $(2, 0)$ olur, dolayısıyla grup $\mathbb{Z} \oplus \mathbb{Z}/2$'dir. $\langle a, b, c \mid a^2 b^4 c^6 \rangle$ için satırın en büyük ortak böleni $2$'dir, dolayısıyla grup $\mathbb{Z}^2 \oplus \mathbb{Z}/2$'dir. $\langle a, b \mid a b a^{-1} b^{-2} \rangle$ için satır $(0, -1)$'dir, dolayısıyla grup $\mathbb{Z}$'dir. Son grup için satırlar $(0, 0, 0)$ ve $(2, 0, -3)$'tür ve Smith biçiminin köşegeni $(1)$'dir, dolayısıyla grup $\mathbb{Z}^2$'dir.
:::

::: solution exr:svk-klein-mobius
$F \colon F(a, b) \to F(x, y)$, $a \mapsto x y$ ve $b \mapsto y^{-1}$ ile verilsin. O zaman $F(a b a b^{-1}) = x y y^{-1} x y y = x^2 y^2$ olur. $G \colon F(x, y) \to F(a, b)$, $x \mapsto a b$ ve $y \mapsto b^{-1}$ ile verilsin. O zaman $G(x^2 y^2) = a b a b b^{-1} b^{-1} = a b a b^{-1}$ olur. Demek ki @thm:pres-dyck gereğince iki dönüşüm de sunumlarla verilen gruplara geçer. Ayrıca $G F(a) = a b b^{-1} = a$, $G F(b) = b$, $F G(x) = x y y^{-1} = x$ ve $F G(y) = y$ olur. Bir homomorfizmayı üreteçler üzerindeki değerleri belirlediğinden, indüklenen dönüşümler birbirinin tersi olan izomorfizmalardır.
:::

::: solution exr:svk-arcs-circle
Hem $U$ hem $V$ açık bir aralığa homeomorftur, dolayısıyla büzülebilirler ve $\pi_1(U) \ast \pi_1(V)$ aşikârdır. Ama $\pi_1(S^1) \cong \mathbb{Z}$'dir (@thm:fgrp-circle), dolayısıyla $\Phi$ örten değildir. $U \cap V$ kesişimi, $i$'yi içeren üst açık yarım çember ile alt açık yarım çemberin birleşimidir. 1. maddenin ispatında, çemberin çevresinde dolanan bir ilmeğin alt yarım çemberde $f(s_i)$ bölme noktaları vardır ve $U \cap V$'de $i$'den böyle bir noktaya giden bir $g_i$ yolu yoktur. $U$'da ya da $V$'de $i$'deki her ilmek orada sıfıra homotoptur. Bu yüzden böyle ilmeklerin her çarpımı $S^1$'de sıfıra homotoptur, bir kez dolanan ilmek ise değildir.
:::

::: solution exr:svk-universal-proof
$\varphi$'yi bütün kelimeler üzerinde $\varphi(g_1, \dots, g_m) = \varphi_{\alpha_1}(g_1) \cdots \varphi_{\alpha_m}(g_m)$ ile tanımlayın. Temel bir indirgeme bu değeri değiştirmez: bir birim elemanı silmek $\varphi_\alpha(1) = 1$ çarpanını siler ve $G_\alpha$'nın $g$ ve $h$ elemanlarını birleştirmek $\varphi_\alpha(g) \varphi_\alpha(h) = \varphi_\alpha(g h)$ eşitliğini kullanır. Demek ki her $w$ kelimesi için $\varphi(w) = \varphi(\operatorname{red}(w))$ olur. İndirgenmiş $u$ ve $v$ için bu, $\varphi(u \cdot v) = \varphi(\operatorname{red}(u v)) = \varphi(u v) = \varphi(u) \varphi(v)$ verir. Demek ki $\varphi$, serbest çarpım üzerinde bir homomorfizmadır ve $\varphi(\iota_\alpha(g)) = \varphi_\alpha(g)$'dir. $\psi \iota_\alpha = \varphi_\alpha$ olan ikinci bir $\psi$ homomorfizması, her $G_\alpha$ üzerinde $\varphi$ ile aynıdır. $(g_1, \dots, g_m) = g_1 \cdots g_m$ olduğundan bu alt gruplar serbest çarpımı üretir, dolayısıyla $\psi = \varphi$ olur.
:::

::: solution exr:svk-tree-contractible
Bir ağacın bir köşeden kendisine giden ayrıtı yoktur, çünkü o ayrıt farklı ayrıtlardan geçen kapalı bir yürüyüş olurdu. Bir ayrıtın uçlarındaki $d$ değerleri en çok $1$ farklıdır. Önce, $m > 0$ olan ve hiç geri dönmeyen kapalı bir $u_0, u_1, \dots, u_m = u_0$ yürüyüşü, farklı ayrıtlardan geçen kapalı bir yürüyüş içerir. $u_i = u_j$ olan $i < j$'yi, $j - i$ olabildiğince küçük olacak biçimde alın. O zaman $u_i, \dots, u_{j-1}$ farklıdır. $j - i \ge 3$ ise, $u_i$'den $u_j$'ye giden kısmın iki ayrıtının uç çiftleri farklıdır, dolayısıyla ayrıtlar farklıdır. $j - i = 2$ ise, yürüyüş $u_{i+1}$'de geri dönmediğinden iki ayrıt farklıdır. $j - i = 1$ ise ayrıt bir ilmektir. $x_0$'dan çıkan en kısa bir yürüyüş hiç geri dönmez. $e$, $d(v) = d(w) = n$ olan $v$ ve $w$'yi birleştirsin. $x_0$'dan $v$'ye en kısa bir yürüyüşü, sonra $e$'yi, sonra $w$'den $x_0$'a geri dönen en kısa bir yürüyüşü izleyin. Birinci yürüyüşün son ayrıtının öteki ucu $n - 1$ uzaklığındadır, $e$'ninki ise $n$ uzaklığındadır, dolayısıyla yürüyüş ne $v$'de ne de $w$'de geri döner. Bu, ilk adımla çelişir, dolayısıyla her ayrıt için $d(w) = d(v) \pm 1$ olur. Aynı biçimde, $d(v) = n + 1$ olan $v$'nin, $d = n$ olan $w$ ve $w'$ köşelerine giden iki $e \neq e'$ ayrıtı olsun. O zaman $w$'ye giden yürüyüş, sonra $e$, sonra $w'$'ye geri dönen $e'$, sonra $x_0$'a dönüş, hiç geri dönmez ve bu olamaz. $v$'ye giden en kısa bir yürüyüşün son ayrıtı böyle bir ayrıttır, dolayısıyla $e_v$ vardır ve tektir. Her ayrıt, $x_0$'dan daha uzak olan $v$ ucu için $e_v$'dir.

$e_v$'yi $s \in I$ ile, alt ucu $u$'da $s = 0$ ve $v$'de $s = 1$ olacak biçimde parametrize edin. $H(x_0, t) = x_0$ tanımlayın ve $d(v) = n + 1$ olan $e_v$'nin bir $s$ noktası için şunu alın:
$$ H(s, t) = \begin{cases} s & t \le 2^{-n-1}, \\ \bigl( 2 - 2^{n+1} t \bigr) s & 2^{-n-1} \le t \le 2^{-n}, \\ H(u, t) & t \ge 2^{-n} , \end{cases} $$
burada ortadaki satır $e_v$'nin bir noktasıdır. Bu, $H$'yi $n$ üzerinden tümevarımla tanımlar. $e_v \times I$ üzerinde yalnızca $x_0$'a kadar inen $e_v, e_u, \dots$ ayrıtlarını kullanır, dolayısıyla üç kapalı parça için yapıştırma lemması gereğince orada süreklidir. $u$ bu andan önce hareket etmediğinden durumlar $t = 2^{-n}$'de uyuşur. Bir $v$ köşesinde $e_v$'nin $s = 1$'deki formülü ve $v$'nin üstündeki ayrıtların $s = 0$'daki formülleri, $v$ $2^{-n-1}$'den önce hareket etmediğinden, hepsi $H(v, t)$ verir. Demek ki $H$ yapıştırmaya uyar. $T \times I$ uzayı, $I_e \times I$ kümelerinin ve $T^0 \times I$'nın ayrık birleşiminin bir bölüm uzayıdır (@lem:htpy-quotient-product), dolayısıyla $H$ onun üzerinde süreklidir (@thm:spq-quotient-universal). Şimdi $H_0$ birim dönüşüm, $H_1$ ise $x_0$ sabit dönüşümüdür. $t = 1$'de, $d(v) = 1$ olan bir $e_v$ ayrıtının her noktası $x_0$'dadır ve tümevarımla öteki her nokta bir köşeyi $x_0$'a kadar izler. Demek ki $T$ büzülebilirdir.
:::

::: solution exr:svk-genus-onto-free
Dönüşüm $[a_1, b_1][a_2, b_2] \cdots [a_g, b_g]$ bağıntı sözcüğünü $[a, 1][b, 1] \cdot 1 \cdots 1 = 1$'e gönderir, dolayısıyla @thm:pres-dyck gereğince iyi tanımlıdır. Görüntüsü $a$ ve $b$'yi içerir, dolayısıyla örtendir. Değişmeli bir grubun görüntüsü değişmelidir ve $F_2$ değişmeli değildir, dolayısıyla $M_g$'nin grubu değişmeli değildir. Dönüşüm için $r$, $2g$ çemberin buketinin $a_1$ çemberini, birim dönüşümle $S^1 \vee S^1$'in $a$ çemberi üzerine göndersin. $a_2$ çemberini $b$ üzerine, öteki çemberleri noktaya göndersin. O zaman $r \circ \varphi_w$, sabit duraklamalarla $a a^{-1} b b^{-1}$ kelimesinin ilmeğidir ve sıfıra homotoptur. Bu yüzden diske genişler (@prop:htpy-nullhomotopic-extends) ve $r$ ile genişleme, yapıştırılmış sınır üzerinde uyuşur. Dolayısıyla @lem:svk-polygon ve @thm:spq-quotient-universal gereğince bir $M_g \to S^1 \vee S^1$ dönüşümü verirler. Bu dönüşüm $a_1$ ve $a_2$ ilmeklerini $a$ ve $b$'ye, ötekileri sabit ilmeklere gönderir, dolayısıyla yukarıdaki homomorfizmayı indükler.
:::

::: solution exr:svk-torus-knot
$p$ ve $q$ aralarında asal olduğundan $p s - q r = 1$ olan $r$ ve $s$ tam sayıları vardır. $\left(\begin{smallmatrix} p & r \\ q & s \end{smallmatrix}\right)$ matrisli doğrusal dönüşüm, $T$ simidinin $v = 0$ doğrusunu $k_{p, q}$'ya gönderen bir homeomorfizmasını verir. Demek ki $T \setminus k_{p, q}$ açık bir dairesel halkadır ve $k'$ orta çemberi $v = \pi$ doğrusunun görüntüsüdür, yani açıları $(p \theta + \pi r, q \theta + \pi s)$ olan eğridir. $U$, $V$ ve $W$ kümeleri, $k$ yerine $k_{p, q}$ konarak, @prop:svk-trefoil ispatındaki gibi tanımlanır ve aynı biçimde $C_1$, $C_2$ ve $T \setminus k_{p, q}$ üzerine deformasyon retraksiyonları vardır. $U$'nun retraksiyonu $k'$'yü, $C_1$'in çevresinde $q$ kez dolanan $\theta \mapsto (0, e^{i (q \theta + \pi s)})$ ilmeğine, $V$'nin retraksiyonu ise $C_2$'nin çevresinde $p$ kez dolanan bir ilmeğe gönderir. Demek ki grup $\langle x, y \mid x^q = y^p \rangle$'dir; adlar yer değiştirince bu $\langle x, y \mid x^p = y^q \rangle$ olur. $p = 1$ için $\langle x, y \mid x = y^q \rangle$'dan $\mathbb{Z}$'ye $x \mapsto q$, $y \mapsto 1$ dönüşümleri ve geriye $1 \mapsto y$, @thm:pres-dyck gereğince birbirinin tersi olan izomorfizmalardır. $p, q \ge 2$ için gruptan, $x$ ve $y$ üreteçlere gitmek üzere, $\mathbb{Z}/p \ast \mathbb{Z}/q$ üzerine bir homomorfizma vardır. $x y$ ve $y x$ farklı indirgenmiş kelimeler olduğundan bu grup değişmeli değildir.
:::

::: solution exr:svk-seifert
Sonuca $Y$, dolu simitlere $T_1$ ve $T_2$, ortak simide $\partial T_1$ deyin ve $\kappa$, $T_2$'nin orta çemberi olsun. $U = Y \setminus \kappa$ ve $V$, $T_2$'nin içi olsun. $T_2 \setminus \kappa$'nın noktalarını radyal olarak $\partial T_2$'ye kadar dışarı itmek, $U$'nun $T_1$ üzerine bir deformasyon retraksiyonudur ve $T_1$'in kendi orta çemberi üzerine bir deformasyon retraksiyonu vardır. Demek ki $\pi_1(U) \cong \mathbb{Z}$'dir ve bu grubu $\ell = S^1 \times \{ 1 \}$ çemberi üretir; $\partial T_1$'in $m = \{ 1 \} \times S^1$ çemberi, bir diski sınırladığından $U$'da aşikârdır. $V$ kümesinin $\kappa$ üzerine bir deformasyon retraksiyonu vardır, dolayısıyla $\pi_1(V) \cong \mathbb{Z}$'dir ve onu $\kappa$ üretir. $U \cap V$ kümesi, sınırı çıkarılmış $T_2 \setminus \kappa$'dır. Bu kümenin bir simit üzerine bir deformasyon retraksiyonu vardır; grubu, $T_2$'nin $m_2 = \{ 1 \} \times S^1$ ve $\ell_2 = S^1 \times \{ 1 \}$ çemberleri üzerindeki $\mathbb{Z}^2$'dir. $V$'de $m_2$, $1$'dir ve $\ell_2$, $\kappa$'dır. $U$'da $m_2$, $h(m_2) = \ell^p m^q = \ell^p$'dir ve $\pi_1(U)$ devirli olduğundan $\ell_2$ bir $\ell^k$ kuvvetidir. @thm:svk-van-kampen ve @prop:svk-amalgam-presentation gereğince $\pi_1(Y) \cong \langle \ell, \kappa \mid \ell^p, \ell^k \kappa^{-1} \rangle \cong \langle \ell \mid \ell^p \rangle \cong \mathbb{Z}/p$ olur. @prop:svk-trefoil içindeki gibi $S^3 = T_1 \cup T_2$ alın. $T_2$'nin, $T_2$'de bir diski sınırlayan çemberi $z$'nin açısını korur ve $w$'nin açısını döndürür, dolayısıyla $C_1$ boyunca bir kez dolanır. Bu $p = 1$ durumudur ve grup aşikârdır. $p = 0$, $q = \pm 1$ için grup $\mathbb{Z}$'dir.
:::

::: solution exr:svk-van-kampen
$U$'da $a$'dan $b$'ye bir $\delta_U$ yolu ve $V$'de $b$'den $a$'ya bir $\delta_V$ yolu sabitleyin; öyle ki $\gamma = \delta_U \cdot \delta_V$ olsun. $f$, $a$'da bir ilmek olsun. @thm:svk-van-kampen ispatındaki gibi $f$'yi, her biri $U$'da ya da $V$'de olan $f_i$ parçalarına bölün ve aynı kümedeki komşu parçaları birleştirin. O zaman her $f(s_i)$ bölme noktası $U \cap V$'dedir, dolayısıyla $A$'da ya da $B$'dedir. Onu $A$'daki bir yolla $a$'ya ya da $B$'deki bir yolla $b$'ye bağlayın ve bu yolu ve ters yolunu araya koyun. Artık $f$, her biri bir kümede olan ve uçları $\{ a, b \}$'de bulunan $k_i$ yollarının bir çarpımıdır. $U$'da $x$'ten $y$'ye giden bir $k$ yolu için $c_a$, $a$'daki sabit yol olsun ve $c_b = \delta_U$ olsun. $k \simeq \bar{c}_x \cdot (c_x \cdot k \cdot \bar{c}_y) \cdot c_y$ yazın; burada ortadaki, $U$'da $a$'daki bir ilmektir. $V$'deki yollar için $c_b = \bar{\delta}_V$ kullanın. $U$'daki bir parçanın $V$'deki bir parçayla $b$'de buluştuğu yerde, kalan yollar $\delta_U \cdot \delta_V = \gamma$ ya da $\bar{\delta}_V \cdot \bar{\delta}_U = \bar{\gamma}$ verir. Demek ki $[f]$; $\pi_1(U, a)$'dan, $\pi_1(V, a)$'dan gelen sınıfların ve $[\gamma]^{\pm 1}$'in bir çarpımıdır. $S^1 \times S^1$ simidi için, $S^1$'i örten ve iki yayda kesişen açık $J_1$, $J_2$ yayları için $U = S^1 \times J_1$ ve $V = S^1 \times J_2$ alın. $\pi_1(U)$ ve $\pi_1(V)$'nin görüntülerinin ikisini de $a$'dan geçen $S^1 \times \{ \ast \}$ çemberi üretir ve $\gamma$, $\{ \ast \} \times S^1$ olarak alınabilir. Demek ki iki çember $\pi_1(T^2)$'yi üretir; bu $\mathbb{Z}^2$ ile uyumludur. $U$ ve $V$ basit bağlantılıysa $[\gamma]$ tek başına üretir, dolayısıyla grup devirlidir. İki yayla örtülen çember bir örnektir ve orada grup $\mathbb{Z}$'dir.
:::
