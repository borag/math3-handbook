---
title: "Çözümler"
source: content/F6-category-theory/09-abelian-categories/solutions.md
source_hash: "52d28f08"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:abc-zero
1. Değeri $d$ olan sabit fonksiyon: $a$ ile $b$'yi $d$ taban noktasına gönderir.
2. Hayır. Cisimlerin bir homomorfizması karakteristiği korur, bu yüzden hiçbir cisimden hem $\mathbb{F}_2$'ye hem $\mathbb{Q}$'ya homomorfizma yoktur. Demek ki başlangıç nesnesi ve sıfır nesnesi yoktur.
3. $\operatorname{Hom}(0, 0)$ kümesinin tek bir elemanı vardır ve bu hem $1_0$ hem $0_{0, 0}$'dır. $1_X = 0_{X, X}$ ise her $f \colon X \to Y$, $f = f \circ 1_X = f \circ 0 = 0$ eşitliğini sağlar, dolayısıyla $\operatorname{Hom}(X, Y)$'nin tek bir elemanı vardır ve $X$ başlangıç nesnesidir. Dual olarak $X$ son nesnedir, dolayısıyla bir sıfır nesnesidir.
:::

::: answer chk:abc-additive
1. $i_1(x) = (x, 0)$, $i_2(y) = (0, y)$, $p_1(x, y) = x$ ve $p_2(x, y) = y$. O zaman $p_1 i_1 = 1$, $p_2 i_2 = 1$, $p_2 i_1 = 0$, $p_1 i_2 = 0$ ve $(i_1 p_1 + i_2 p_2)(x, y) = (x, 0) + (0, y) = (x, y)$ olur.
2. $\left(\begin{smallmatrix} 1 & -h \\ 0 & 1 \end{smallmatrix}\right)$ matrisi. @prop:abc-matrices gereğince iki sıradaki çarpımların da elemanları $1$, $h - h = 0$, $0$ ve $1$'dir.
3. Hayır. Tek nesnesi $\ast$'da $1 \ne 0$'dır, dolayısıyla bir sıfır nesnesi değildir. Bir $\ast \oplus \ast = \ast$ biçarpımı için $p_1 i_1 = 1$, dolayısıyla $i_1 = \pm 1$, ve $p_2 i_1 = 0$, dolayısıyla $p_2 = 0$ olan tam sayılar gerekirdi. Bu, $p_2 i_2 = 1$ ile çelişir.
:::

::: answer chk:abc-kernels
1. Çekirdek $\{0, 3, 6, 9\} \cong \mathbb{Z}/4$'tür. Görüntü $\{0, 4, 8\}$'dir, dolayısıyla koçekirdek $(\mathbb{Z}/12)/\{0, 4, 8\} \cong \mathbb{Z}/4$'tür.
2. $A_3$ alt grubu normaldir, dolayısıyla koçekirdek $S_3 \to S_3 / A_3 \cong \mathbb{Z}/2$ işaret dönüşümüdür.
3. Çekirdek $(-2, 1)$ tarafından gerilir, çünkü $2 \cdot (-2) + 4 \cdot 1 = 0$'dır ve elemanların en büyük ortak böleni $1$'dir. Görüntü $2 \mathbb{Z}$'dir, dolayısıyla koçekirdek $\mathbb{Z}/2$'dir.
:::

::: answer chk:abc-abelian
1. Çekirdek $\{0, 4, 8\}$'dir ve $\bar f(x + \{0, 4, 8\}) = 2x$ olur. $0$, $1$, $2$ ve $3$'ün yan kümelerini $0$, $2$, $4$ ve $6$'ya gönderir.
2. Hayır: $\mathbb{Q}/\mathbb{Z}$ koçekirdeği $0$ değildir. Çekirdek $0$'dır, dolayısıyla koimge $\mathbb{Z}$'dir. Görüntü, $\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$'nin çekirdeğidir, bu da $\mathbb{Z}$'dir ve $\bar f = 1$ olur.
3. Görüntü $\{(2a, 4a)\}$'dır ve @prop:abc-free-not-abelian ispatındaki $S$ kümesi $\mathbb{Z} (1, 2)$'dir. Demek ki koçekirdek $\mathbb{Z}^2 \to \mathbb{Z}$, $(x, y) \mapsto y - 2x$'tir. $\mathsf{Ab}$'de koçekirdek $\mathbb{Z} \oplus \mathbb{Z}/2$'dir.
:::

::: answer chk:abc-exact
1. Evet. $4 \cdot 3 = 12$ olduğundan $x \mapsto 4x$ dönüşümü iyi tanımlıdır ve görüntüsü $\{0, 4, 8\}$ olan birebir bir dönüşümdür. Bu görüntü, örten olan $4$ modülünde indirgemenin çekirdeğidir.
2. $\operatorname{Hom}(\mathbb{Z}/3, A)$, $3a = 0$ olan $a$ elemanlarının kümesidir. Bu $0 \to \mathbb{Z}/3 \to \{0, 4, 8\} \to 0 \to 0$ verir ve birinci dönüşüm $x \mapsto 4x$ bir izomorfizmadır. Demek ki sonuç tamdır, sağda da tamdır. $\mathbb{Z}/12 \cong \mathbb{Z}/3 \oplus \mathbb{Z}/4$ olduğundan dizi parçalanır.
3. Evet. $f \oplus f$'nin çekirdekleri ve görüntüleri $f$'ninkilerin toplamlarıdır, dolayısıyla bir dizi ancak ve ancak iki katı tam ise tamdır.
:::

::: answer chk:abc-chase
1. Madde 1, $a_5$'i kullanmaz.
2. Altı grup $\ker a = \ker b = \mathbb{Z}$, $\ker c = \mathbb{Z}/2$, $\operatorname{coker} a = \operatorname{coker} b = \mathbb{Z}$ ve $\operatorname{coker} c = \mathbb{Z}/2$'dir. $\delta(1)$'i hesaplamak için $1$'i $y = 1$'e kaldırın. O zaman $b(y) = 0 = i'(0)$ olur, dolayısıyla $\delta = 0$'dır. $\mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \xrightarrow{0} \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2$ dizisi tamdır.
3. Burada $A = B = \mathbb{Z}$, $C = 0$, $a = b = 3$ ve $c = 0$'dır. Bütün çekirdekler $0$, $\operatorname{coker} a = \operatorname{coker} b = \mathbb{Z}/3$ ve $\operatorname{coker} c = 0$'dır. Dizi $0 \to 0 \to 0 \to \mathbb{Z}/3 \xrightarrow{1} \mathbb{Z}/3 \to 0$'dır.
:::

::: answer chk:abc-embedding
1. $F(X) = 0$ ise $F(1_X) = 1_{F(X)} = 0 = F(0_{X, X})$ olur. $F$ sadık olduğundan $1_X = 0$'dır ve $X$ bir sıfır nesnesidir.
2. Hayır. Bir $\mathbb{Z} \oplus \mathbb{Z} \to \mathbb{Z} \oplus \mathbb{Z}$ dönüşümü $2 \times 2$ bir tam sayı matrisidir ve funktörün görüntüsü $\left(\begin{smallmatrix} n & 0 \\ 0 & n \end{smallmatrix}\right)$ matrislerinden oluşur. İki bileşenin yerlerini değiştiren $\left(\begin{smallmatrix} 0 & 1 \\ 1 & 0 \end{smallmatrix}\right)$ görüntüde değildir.
3. Takip, $\delta$'yı modüllerin bir $F(\ker c) \to F(\operatorname{coker} a)$ homomorfizması olarak verir. $F$'nin tam (full) olması, $\mathcal{A}_0$'ın, $F$ altında bu homomorfizmaya giden bir morfizmasını verir.
:::

## Alıştırmalar

::: solution exr:abc-module-zero
Sıfır modülünden her modüle ve her modülden sıfır modülüne tek bir homomorfizma vardır, dolayısıyla sıfır modülü bir sıfır nesnesidir. $M \to 0 \to N$ sıfır morfizması $m$'yi $0$'a ve sonra $0$'a gönderir, dolayısıyla $\operatorname{Hom}(M, N)$'nin sıfırıdır. Birimli değişmeli halkalar kategorisinde $\mathbb{Z}$ başlangıç nesnesi, sıfır halkası son nesnedir. Bir sıfır nesnesi ikisine de izomorf olurdu. Ama sıfır halkasından $\mathbb{Z}$'ye homomorfizma yoktur, çünkü $1 = 0$'ı $1 \ne 0$'a gönderirdi. Demek ki sıfır nesnesi yoktur.
:::

::: solution exr:abc-kernel-equalizer
$f$ ile $0$'ın bir eşitleyicisi, $f e = 0 e = 0$ olan bir $e$ morfizmasıdır; öyle ki $f g = 0 g = 0$ olan her $g$, $e$ üzerinden tek bir biçimde çarpanlara ayrılır. Bu, bir çekirdeğin tanımıdır. Burada $(f - g)(x, y) = -2x + 2y$'dir ve çekirdeği $\{(t, t)\}$'dir. Demek ki eşitleyici $\mathbb{Z} \to \mathbb{Z}^2$, $t \mapsto (t, t)$'dir ve gerçekten $f(t, t) = 2t = g(t, t)$ olur.
:::

::: solution exr:abc-biproduct-z2
@thm:abc-biproduct gereğince $B$, $i_1$ ve $i_2$ içermeleriyle bir koçarpımdır. Koçarpımın evrensel özelliğindeki teklik gereğince $p_1 i_1 = 1$ ve $p_1 i_2 = 0$ eşitlikleri $p_1$'i belirler; $p_2$ de aynı biçimde belirlenir. Burada $p_1(x, 0) = x$ ve $p_1(x, x) = 0$, $p_1(0, 1) = 0 - 1 = 1$ verir, dolayısıyla $p_1(a, b) = a + b$'dir. $p_2(x, 0) = 0$ ve $p_2(x, x) = x$ de $p_2(a, b) = b$ verir. Kontrol: $(i_1 p_1 + i_2 p_2)(a, b) = (a + b, 0) + (b, b) = (a + 2b, b) = (a, b)$.
:::

::: solution exr:abc-three-groups
1. Her yerde tamdır. $x \mapsto 3x$ dönüşümü birebirdir ve görüntüsü $\{0, 3\}$'tür; bu, $3$ modülünde indirgemenin çekirdeğidir ve indirgeme örtendir.
2. $\mathbb{Z}/2$'de ve birinci $\mathbb{Z}/4$'te tamdır: birinci dönüşümün görüntüsü $\{0, 2\}$'dir ve bu, ikincinin çekirdeğidir. Son $\mathbb{Z}/4$'te tam değildir, çünkü ikinci dönüşümün $\{0, 2\}$ görüntüsü $\mathbb{Z}/4$'ün tamamı değildir.
3. İçteki iki yerde tamdır, çünkü $\mathbb{Z}/4$ üzerindeki $x \mapsto 2x$'in görüntüsü ve çekirdeğinin ikisi de $\{0, 2\}$'dir.
:::

::: solution exr:abc-epi-cancel
$f$ epi ve $h f = 0 = 0 f$ ise $h = 0$'dır. Tersine, $h f = h' f$ ise $(h - h') f = 0$ olur, dolayısıyla $h = h'$'dür. Bir $h$ morfizması ancak ve ancak $h = 0$ ise $Y \to 0$ üzerinden çarpanlara ayrılır, dolayısıyla $Y \to 0$ ancak ve ancak $h f = 0$ olan her $h$, $0$ ise $f$'nin bir koçekirdeğidir. $S_3$'te $(1\,2)$'nin eşlenikleri üç transpozisyondur ve bunlar $S_3$'ü üretir. Demek ki $\{e, (1\,2)\}$'nin normal kapanışı $S_3$'tür ve koçekirdek $S_3 \to 0$'dır. İçerme örten değildir, dolayısıyla @thm:cat-epi-grp gereğince bir epimorfizma değildir.
:::

::: solution exr:abc-finite-abelian
Sonlu değişmeli grupların alt grupları, bölümleri ve sonlu direkt toplamları sonludur. Demek ki tam alt kategori $0$'ı, biçarpımları ve $\mathsf{Ab}$'nin çekirdekleri ile koçekirdeklerini içerir. $\mathsf{Ab}$'deki bir çekirdek alt kategorinin içindeyse orada da bir çekirdektir ve aynısı koçekirdekler için geçerlidir. Demek ki koimgeler, görüntüler ve $\bar f$ dönüşümleri $\mathsf{Ab}$'dekilerdir ve $\bar f$ dönüşümleri izomorfizmadır. @thm:abc-coimage-image gereğince alt kategori bir Abel kategorisidir ve içerme çekirdekleri ve koçekirdekleri korur, dolayısıyla iki yandan tamdır. Mertebesi $p$'nin bir kuvveti olan gruplar aynı biçimde kapalıdır, dolayısıyla onlar da bir Abel kategorisi oluşturur. Sonlu devirli gruplar oluşturmaz. $\mathbb{Z}/2$ ile $\mathbb{Z}/2$'nin alt kategorideki bir biçarpımı beş eşitliği $\mathsf{Ab}$'de sağlar, dolayısıyla devirli olmayan $\mathbb{Z}/2 \oplus \mathbb{Z}/2$'ye izomorftur. Demek ki alt kategori toplamsal değildir.
:::

::: solution exr:abc-grp-not-additive
$\mathsf{Grp}$'nin ön toplamsal bir yapısı olduğunu varsayalım. $\mathbb{Z}/2 \times \mathbb{Z}/2$ çarpımı vardır, dolayısıyla @thm:abc-biproduct gereğince $\mathbb{Z}/2$ ile $\mathbb{Z}/2$'nin bir koçarpımı da olurdu. Koçarpımlar izomorfizma farkıyla tektir ve $\mathsf{Grp}$'deki koçarpım $\mathbb{Z}/2 \ast \mathbb{Z}/2$ serbest çarpımıdır. Bu grup sonsuzdur, çünkü $abab \cdots ab$ kelimeleri indirgenmiş ve birbirinden farklıdır. Mertebesi $4$ olan bir grup ona izomorf değildir. İkinci kısım için, birim fonksiyonun kendisiyle noktasal çarpımı $x \mapsto x^2$'dir. O zaman $(1\,2)^2 (2\,3)^2 = e$ olur, ama $((1\,2)(2\,3))^2$ bir $3$-devirin karesidir ve $e$ değildir. Demek ki $x \mapsto x^2$, $S_3$'ün bir homomorfizması değildir.
:::

::: solution exr:abc-hom-not-right-exact
Bir $\mathbb{Z}/2 \to A$ dönüşümü, $2a = 0$ olan bir $a$ elemanıdır. Demek ki $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}) = 0$ ve $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}/2) = \mathbb{Z}/2$'dir ve sonuç $0 \to 0 \to 0 \to \mathbb{Z}/2 \to 0$'dır. İlk üç yerde tamdır, ama $\mathbb{Z}/2$'de tam değildir, çünkü $0 \to \mathbb{Z}/2$ örten değildir. $\operatorname{Hom}(-, \mathbb{Z})$ funktörü $0 \to \operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}) \to \operatorname{Hom}(\mathbb{Z}, \mathbb{Z}) \to \operatorname{Hom}(\mathbb{Z}, \mathbb{Z}) \to 0$ verir; $h \mapsto h \circ 2$ iki katını aldığından bu, $0 \to 0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to 0$'dır. $2$ ile çarpma örten değildir, dolayısıyla dizi sağ uçta tam değildir.
:::

::: solution exr:abc-split-additive
$F$ funktörü toplamları, bileşkeleri, sıfırları ve birim morfizmaları korur. Demek ki $F(i_1)$, $F(i_2)$, $F(p_1)$ ve $F(p_2)$ beş eşitliği sağlar ve $F(A \oplus C)$, $F(A)$ ile $F(C)$'nin bir biçarpımıdır. Her biçarpımda $0 \to A \xrightarrow{i_1} A \oplus C \xrightarrow{p_2} C \to 0$ dizisi tamdır. Gerçekten $p_1 i_1 = 1$ olduğundan $i_1$ monodur, $p_2 i_2 = 1$ olduğundan $p_2$ epidir ve $p_2 i_1 = 0$'dır. $p_2 h = 0$ ise $h = (i_1 p_1 + i_2 p_2) h = i_1 (p_1 h)$ olur, dolayısıyla $i_1$, $p_2$'nin bir çekirdeğidir. Bir parçalanan tam dizi böyle bir diziye izomorftur ve $F$ dizilerin izomorfizmalarını korur. Son kısım için $- \otimes \mathbb{Z}/2$, $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ dizisini $\mathbb{Z}/2 \xrightarrow{0} \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$ dizisine gönderir ve birinci dönüşüm birebir değildir. Bu dizi parçalanmaz.
:::

::: solution exr:abc-prove-biproduct
$g_1 \colon A \to Y$ ve $g_2 \colon B \to Y$ olsun ve $u = g_1 p_1 + g_2 p_2$ alın. O zaman $u i_1 = g_1 p_1 i_1 + g_2 p_2 i_1 = g_1$ ve aynı biçimde $u i_2 = g_2$ olur. $v i_1 = g_1$ ve $v i_2 = g_2$ ise $v = v (i_1 p_1 + i_2 p_2) = g_1 p_1 + g_2 p_2 = u$ olur. Demek ki $A \oplus B$ bir koçarpımdır. $n$ nesne için, $f_j \colon X \to A_j$ verildiğinde $u = \sum_j i_j f_j$ alın. O zaman $p_k u = f_k$ olur ve bütün $k$'ler için $p_k v = f_k$ olan her $v$, $v = \sum_j i_j p_j v = u$ eşitliğini sağlar. Koçarpım, $u = \sum_j g_j p_j$ ile aynı argümandır.
:::

::: solution exr:abc-prove-five
$u \in B_3$ olsun. $a_4$ epi olduğundan bir $x_4 \in A_4$ için $g_3(u) = a_4(x_4)$ olur. O zaman $a_5(f_4(x_4)) = g_4(a_4(x_4)) = g_4(g_3(u)) = 0$ olur, dolayısıyla $a_5$ mono olduğundan $f_4(x_4) = 0$'dır. $A_4$'teki tamlık gereğince bir $x_3 \in A_3$ için $x_4 = f_3(x_3)$ olur. O zaman $g_3(a_3(x_3)) = a_4(f_3(x_3)) = g_3(u)$, dolayısıyla $g_3(u - a_3(x_3)) = 0$ olur. $B_3$'teki tamlık gereğince bir $w \in B_2$ için $u - a_3(x_3) = g_2(w)$ olur. $a_2$ epi olduğundan bir $x_2 \in A_2$ için $w = a_2(x_2)$ olur. O zaman $a_3(f_2(x_2)) = g_2(a_2(x_2)) = u - a_3(x_3)$, dolayısıyla $u = a_3(x_3 + f_2(x_2))$ olur. Demek ki $a_3$ epidir.
:::

::: solution exr:abc-prove-snake
$\ker b$'de: $\ker a \to \ker b \to \ker c$ bileşkesi $p i = 0$'dır. $y \in \ker b$, $p(y) = 0$ eşitliğini sağlasın. O zaman bir $x \in A$ için $y = i(x)$ olur ve $i'(a(x)) = b(i(x)) = 0$'dır, dolayısıyla $i'$ mono olduğundan $a(x) = 0$ olur. Demek ki $y$, $\ker a$'dan gelir.

$\operatorname{coker} b$'de: bileşkeyi $p' i' = 0$ doğurur. $v \in B'$, $p'(v) \in \operatorname{im} c$ koşulunu sağlasın, diyelim $p'(v) = c(z)$ olsun. $p$ epi olduğundan bir $y \in B$ için $z = p(y)$ ve $p'(v) = c(p(y)) = p'(b(y))$ olur. Demek ki bir $x \in A'$ için $v - b(y) = i'(x)$ olur ve $v$'nin $\operatorname{coker} b$'deki sınıfı $x + \operatorname{im} a$'nın görüntüsüdür.

$i$ mono ise $\ker a \to \ker b$ kısıtlaması monodur. $p'$ epi ise her $w \in C'$ bir $v$ için $p'(v)$'dir, dolayısıyla $w$'nin $\operatorname{coker} c$'deki sınıfı $v$'nin sınıfının görüntüsüdür.
:::

::: solution exr:abc-prove-adjoint
@thm:adj-preserves-limits teoreminin duali gereğince bir sol eşlenik bütün kolimitleri korur. $f$'nin bir koçekirdeği $f$ ile $0$'ın bir koeşitleyicisidir ve $F$ toplamsal olduğundan $F(0) = 0$'dır. Demek ki $F$, $f$'nin bir koçekirdeğini $F(f)$'nin bir koçekirdeğine gönderir. $A \to B \to C \to 0$ tam ise $B \to C$, $A \to B$'nin bir koçekirdeğidir. Demek ki $F(B) \to F(C)$, $F(A) \to F(B)$'nin bir koçekirdeğidir ve $F(A) \to F(B) \to F(C) \to 0$ tamdır.
:::

::: solution exr:abc-prove-coimage
$f$'nin çekirdeği $k \colon \ker f \to M$ içermesidir. @def:abc-kernel ardındaki birinci örnek gereğince bunun koçekirdeği $q \colon M \to M / \ker f$ bölüm dönüşümüdür. Demek ki $\operatorname{coim} f = M / \ker f$. $f$'nin koçekirdeği $N \to N / f(M)$'dir ve bunun çekirdeği $f(M)$'nin $i$ içermesidir. Demek ki $\operatorname{im} f = f(M)$. $\bar f$ dönüşümü, $i \bar f q = f$ olan tek dönüşümdür, dolayısıyla $\bar f(m + \ker f) = f(m)$ olur. Bu, @thm:modh-isomorphism-theorems teoremindeki izomorfizmadır. $\mathsf{Mod}_R$ kategorisi toplamsaldır, çekirdekleri ve koçekirdekleri vardır ve her $\bar f$ bir izomorfizmadır, dolayısıyla @thm:abc-coimage-image gereğince bir Abel kategorisidir.
:::

::: solution exr:abc-grothendieck
1. $\bigoplus_i A_i$ direkt toplamı bir koçarpımdır, dolayısıyla AB3 geçerlidir. Yönlendirilmiş bir $I$ kümesi üzerindeki bir kolimit, $x \in A_i$ olan $(i, x)$ çiftlerinin kümesidir; burada iki çift, $k$ iki indeksin de üstünde olmak üzere görüntüleri bir $A_k$'de uyuşuyorsa eşittir. Kolimitler koçekirdeklerle yer değiştirir, dolayısıyla dizilerin kolimiti ortada ve sağ uçta tamdır. Sol uç için $x \in A_i$, $B_j$'lerin kolimitinde $0$'a gitsin. O zaman bir $B_k$'deki görüntüsü $0$'dır, dolayısıyla $A_k \to B_k$ birebir olduğundan $A_k$'deki görüntüsü $0$'dır. Demek ki $x$, kolimitte $0$'dır. Bu AB5'tir. Bir direkt toplam, sonlu kısmi toplamlarının yönlendirilmiş kolimitidir ve monomorfizmaların sonlu bir toplamı monodur, dolayısıyla AB4 geçerlidir.
2. Değişmeli grupların tam dizilerinin bir çarpımı tamdır, çünkü çarpımların çekirdekleri ve görüntüleri koordinat koordinat hesaplanır. Bu AB4\*'dır. AB5\* için $n$ üzerinden limiti $p^{n + 1} \mathbb{Z} \to p^n \mathbb{Z}$ içermeleriyle, $\mathbb{Z}$'nin birim dönüşümüyle ve $\mathbb{Z}/p^{n + 1} \to \mathbb{Z}/p^n$ indirgemeleriyle alın. Limitler $\bigcap_n p^n \mathbb{Z} = 0$, sonra $\mathbb{Z}$ ve $p$-adik tam sayıların $\mathbb{Z}_p$ grubudur. $\mathbb{Z}_p$ grubu sayılamaz, $\mathbb{Z}$ ise sayılabilirdir, dolayısıyla $\mathbb{Z} \to \mathbb{Z}_p$ örten değildir. $0 \to 0 \to \mathbb{Z} \to \mathbb{Z}_p \to 0$ limit dizisi tam değildir.
3. Sonlu bir $C$ grubunun, $\mathbb{Z}/2$'nin sayılabilir sonsuz sayıda kopyasının bir koçarpımı olduğunu varsayalım. O zaman $\operatorname{Hom}(C, \mathbb{Z}/2)$, $\mathbb{Z}/2$'nin elemanlarından oluşan dizilerin sonsuz kümesiyle birebir eşleşirdi. Ama $C$ sonludur, dolayısıyla $\operatorname{Hom}(C, \mathbb{Z}/2)$ sonludur.
:::

::: solution exr:abc-mitchell
$\mathcal{B}_0$, $S$ ve bir sıfır nesnesi üzerindeki tam alt kategori olsun. $\mathcal{B}_n$ verildiğinde, $\mathcal{B}_n$'nin her morfizmasının bir çekirdeğini ve bir koçekirdeğini, nesnelerinin her çiftinin de bir biçarpımını seçin. $\mathcal{B}_{n + 1}$, bu nesneler ve $\mathcal{B}_n$'ninkiler üzerindeki tam alt kategori olsun. $\mathcal{A}$'nın hom-kümeleri küme olduğundan her adım nesnelerden oluşan bir küme ekler. $\mathcal{A}_0$, bütün $\mathcal{B}_n$'lerin nesnelerinin birleşimi üzerindeki tam alt kategori olsun. Bu kategori küçüktür. $\mathcal{A}_0$'ın her morfizması ya da nesne çifti bir $\mathcal{B}_n$'nin içindedir, dolayısıyla seçilen çekirdeği, koçekirdeği ve biçarpımı $\mathcal{B}_{n + 1}$'in içindedir. Bunlar $\mathcal{A}_0$ tam alt kategorisinde evrensel özelliklerini korur. Demek ki $\mathcal{A}_0$, çekirdekleri ve koçekirdekleri olan bir toplamsal kategoridir ve koimgeleri, görüntüleri ve $\bar f$ dönüşümleri $\mathcal{A}$'dakilerdir. $\mathcal{A}_0$ tam alt kategori olduğundan her $\bar f$'nin tersi $\mathcal{A}_0$'ın içindedir. @thm:abc-coimage-image gereğince $\mathcal{A}_0$ bir Abel kategorisidir ve içerme iki yandan tamdır.

Beş lemması için $S$, diyagramın on nesnesi olsun ve $F \colon \mathcal{A}_0 \to \mathsf{Mod}_R$, @thm:abc-freyd-mitchell içindeki gibi olsun. İki yandan tam bir funktör tam satırları, monomorfizmaları, epimorfizmaları ve izomorfizmaları korur, dolayısıyla diyagramın görüntüsü $\mathsf{Mod}_R$'de @thm:abc-five teoreminin varsayımlarını sağlar. Demek ki $F(a_3)$ bir izomorfizmadır. Sadık, iki yandan tam bir funktör monomorfizmaları ve epimorfizmaları yansıtır, dolayısıyla $a_3$, $\mathcal{A}_0$'da mono ve epidir; demek ki orada ve $\mathcal{A}$'da bir izomorfizmadır.
:::

::: solution exr:abc-compute
$k = 1, 2, 4, 5, 7, 8$ için $k$ sayısı hem $9$ hem $3$ modülünde tersinirdir. Demek ki üç dikey dönüşüm izomorfizmadır ve `Sequence` $1, 1, 1, 1, 1, 1$ mertebelerini döndürür. $k = 3$ ve $k = 6$ için, $3 \mid k$ olduğundan $a$ ve $c$ dönüşümleri $0$'dır. $b$ dönüşümünün çekirdeği ve görüntüsü $\{0, 3, 6\}$'dır. Demek ki `Sequence` $3, 3, 3, 3, 3, 3$ mertebelerini döndürür. $k = 3$ için $z \in \{0, 1, 2\}$'yi $\mathbb{Z}/9$'da $y = z$'ye kaldırın. O zaman $b(y) = 3z = i'(z)$ olur, dolayısıyla $\delta(z) = z$'dir ve `Delta`, $z$'nin $\operatorname{coker} a = \mathbb{Z}/3$'teki indeksini döndürür. Demek ki $\delta$, $\mathbb{Z}/3$'ün birim dönüşümüdür. $k = 6$ için aynı adımlar $\delta(z) = 2z$ verir. $k = 3$ için olan dizide $\ker a \to \ker b$ dönüşümü $x \mapsto 3x$ izomorfizmasıdır, $\ker b \to \ker c$ dönüşümü $0$'dır, $\delta$ bir izomorfizmadır, $\operatorname{coker} a \to \operatorname{coker} b$ $0$'dır ve $\operatorname{coker} b \to \operatorname{coker} c$ bir izomorfizmadır. Bu, tamlıkla uyuşur.
:::

::: solution exr:abc-lean
`a ≫ f = b ≫ f` olan $a$ ve $b$ morfizmaları, `Preadditive.sub_comp` ile `(a - b) ≫ f = 0` verir. Varsayım `a - b = 0` verir ve `sub_eq_zero` bunu `a = b`'ye çevirir:

```lean
import Mathlib.CategoryTheory.Preadditive.Basic
open CategoryTheory

example {C : Type*} [Category C] [Preadditive C] {X Y : C} (f : X ⟶ Y)
    (h : ∀ {Z : C} (g : Z ⟶ X), g ≫ f = 0 → g = 0) : Mono f := by
  constructor
  intro Z a b w
  have hz : (a - b) ≫ f = 0 := by rw [Preadditive.sub_comp, w, sub_self]
  exact sub_eq_zero.mp (h _ hz)
```

Mathlib'de bu sonuç `Preadditive.mono_of_cancel_zero`, denklik de `Preadditive.mono_iff_cancel_zero` olarak vardır.
:::
