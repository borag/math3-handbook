---
title: "Serbest çarpımlar"
source: content/G5-algebraic-topology/03-van-kampen/02-svk-free-product.md
source_hash: "ee4af083"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$F(S)$ serbest grubu, $S$'nin her harfi için $\mathbb{Z}$'nin bir kopyasından, kopyalar arasında hiçbir bağıntı olmadan kurulur. Serbest çarpım, $\mathbb{Z}$'nin kopyaları yerine keyfî gruplarla aynısını yapar. Bu kısım onu, A3'ün $F(S)$'yi kurduğu gibi indirgenmiş kelimelerle kurar, evrensel özelliğini ispatlar ve sonra birleştirilmiş çarpımı elde etmek için bağıntılar ekler.

## İndirgenmiş kelimeler

$(G_\alpha)_{\alpha \in A}$ bir gruplar ailesi olsun. Bir *kelime*, $m \ge 0$ olmak üzere sonlu bir $(g_1, \dots, g_m)$ dizisidir; burada her $g_i$ harfi gruplardan birindedir; $g_i \in G_{\alpha_i}$ diyelim. $m = 0$ olan boş kelime $()$ ile yazılır. Bir kelimenin *temel indirgemesi* iki şeyden birini yapar. Ya kendi grubunun birim elemanı olan bir harfi siler ya da aynı grubun komşu iki $g_i, g_{i+1}$ harfinin yerine tek $g_i g_{i+1}$ harfini koyar. Hiçbir temel indirgeme uygulanamıyorsa kelime *indirgenmiştir*. Demek ki $(g_1, \dots, g_m)$ ancak ve ancak hiçbir $g_i$ birim eleman değilse ve komşu harfler farklı gruplardaysa indirgenmiştir.

::: definition def:svk-free-product (Serbest çarpım)
$(G_\alpha)_{\alpha \in A}$, $G_\alpha$ grupları ayrık alınmış bir gruplar ailesi olsun. İndirgenmiş kelimelerin $\mathop{\ast}_{\alpha} G_\alpha$ kümesine, $u \cdot v = \operatorname{red}(u v)$ çarpımıyla, yani birleştirilmiş $u v$ kelimesinin indirgenmiş biçimiyle, **serbest çarpım** (free product) denir. İki grup için $G \ast H$ yazarız.
:::

::: lean def:svk-free-product
:::

Tanım iki olguya ihtiyaç duyar: $\operatorname{red}$'in anlamlı olması için her kelimenin yalnızca bir indirgenmiş biçimi olmalıdır ve çarpım grup kurallarına uymalıdır. İspat, A3'ün $F(S)$ için verdiği ispattır (@thm:pres-reduced-unique); $s^{\pm 1}$ harflerinin yerini $g \in G_\alpha$ harfleri alır.

::: proposition prop:svk-reduced-words (Serbest çarpım bir gruptur)
Her kelimenin tek bir indirgenmiş biçimi vardır. $\mathop{\ast}_{\alpha} G_\alpha$ serbest çarpımı, birim elemanı $()$ olan ve $(g_1, \dots, g_m)^{-1} = (g_m^{-1}, \dots, g_1^{-1})$ koşulunu sağlayan bir gruptur. Her $\alpha$ için, $g \neq 1$ olduğunda $\iota_\alpha(g) = (g)$ ve $\iota_\alpha(1) = ()$ olan $\iota_\alpha \colon G_\alpha \to \mathop{\ast}_{\beta} G_\beta$ dönüşümü birebir bir homomorfizmadır.
:::

::: proof
$W$ indirgenmiş kelimelerin kümesi olsun. $\alpha$'yı sabitleyin. Her $w \in W$, $(x, w')$ olarak yazılabilir; burada $w$'nin ilk harfi $G_\alpha$'daysa $x$ bu harftir, değilse $x = 1 \in G_\alpha$'dır ve $w'$, $w$'nin geri kalanıdır. O zaman $w'$, $G_\alpha$'nın bir harfiyle başlamaz. $g \in G_\alpha$ için $L_g \colon W \to W$ dönüşümünü $L_g(x, w') = (g x, w')$ ile tanımlayın; $g x = 1$ ise $g x$ harfi atılır. $w'$ indirgenmiş olduğundan ve $G_\alpha$'da başlamadığından sonuç indirgenmiştir. $g, h \in G_\alpha$ için
$$ L_g L_h (x, w') = L_g (h x, w') = (g h x, w') = L_{g h}(x, w') , $$
ve $L_1 = \mathrm{id}$'dir. Demek ki her $L_g$, tersi $L_{g^{-1}}$ olan birebir örten bir dönüşümdür.

Bir $w = (g_1, \dots, g_m)$ kelimesi için $L_w = L_{g_1} \circ \dots \circ L_{g_m}$ alın. $L_1 = \mathrm{id}$ ve $L_g L_h = L_{g h}$ olduğundan, $w$'nin temel bir indirgemesi $L_w$'yi değiştirmez. Demek ki $w$'nin her $r$ indirgenmiş biçimi için $L_w = L_r$ olur. İndirgenmiş bir $r = (g_1, \dots, g_m)$ kelimesi için $L_r(()) = r$ olur. Gerçekten, $L_{g_m}(()) = (g_m)$'dir ve $L_{g_{k+1}} \circ \dots \circ L_{g_m}(()) = (g_{k+1}, \dots, g_m)$ ise bu kelime $g_k$'nin grubundan başka bir grupta başlar, bu yüzden $L_{g_k}$, $g_k$'yi başa koyar. Böylece $w$'nin her $r$ indirgenmiş biçimi $L_w(())$'ye eşittir ve yalnızca bir tane vardır.

İndirgenmiş $u, v, w$ için $(u \cdot v) \cdot w$ ve $u \cdot (v \cdot w)$ kelimelerinin ikisi de $u v w$ kelimesinin indirgenmiş biçimidir, dolayısıyla eşittirler. Boş kelime birim elemandır. $(g_1, \dots, g_m, g_m^{-1}, \dots, g_1^{-1})$ kelimesi ortadan dışarıya doğru $()$'ye indirgenir. Son olarak $\iota_\alpha(g) \cdot \iota_\alpha(h) = \operatorname{red}((g, h)) = \iota_\alpha(g h)$'dir ve $\iota_\alpha(g) = ()$ yalnızca $g = 1$ için geçerlidir.
:::

::: lean prop:svk-reduced-words
:::

$G_\alpha$'yı $\iota_\alpha$ altındaki görüntüsüyle özdeşleştiririz. O zaman indirgenmiş $(g_1, \dots, g_m)$ kelimesi $g_1 g_2 \cdots g_m$ çarpımıdır. Demek ki serbest çarpım, $G_\alpha$'ların birleşimi tarafından üretilir. $1$'den farklı her eleman, her $g_i \neq 1$ olmak ve komşu çarpanlar farklı gruplardan gelmek üzere, tek bir biçimde $g_1 \cdots g_m$ çarpımıdır. Bu, elemanın *normal biçimidir*.

Devirli grupların bir serbest çarpımı için normal biçim, A3'ün serbest gruplar için yaptığı gibi (@alg:pres-reduce), kelimenin üzerinden bir kez geçerek bulunur. $s_j$, mertebesi $n_j$ olan devirli bir grubu üretsin; grup sonsuzsa $n_j = 0$ olsun. Bir *hece*, $s_j^e \neq 1$ olan bir $s_j^e$ kuvvetidir ve $n_j > 0$ olduğunda $0 < e < n_j$ alırız.

::: algorithm alg:svk-reduce (Devirli grupların bir serbest çarpımında normal biçim)
1. girdi: $s_j$ ve $s_j^{-1}$ harflerinde bir kelime ve $n_j$ mertebeleri
2. boş bir hece yığınıyla başlayın
3. her $s_j^{\pm 1}$ harfi için: en üstteki hece bir $s_j^e$ kuvvetiyse, $e$'nin yerine $e \pm 1$ koyun, $n_j > 0$ olduğunda bunu $n_j$ modülünde indirgeyin ve yeni üs ($n_j$ modülünde) $0$ ise heceyi çıkarın
4. değilse, $n_j > 0$ olduğunda $0 < e < n_j$ ile yazılmış $s_j^{\pm 1}$ hecesini yığına koyun ve $n_j = 1$ ise harfi atlayın
5. yığını, alttan üste okunmuş olarak döndürün
:::

Her adım, yığının ve ardından okunmamış harflerin belirttiği elemanı korur ve yığını indirgenmiş bir kelime olarak tutar. Sonunda yığın, girdinin elemanı için indirgenmiş bir kelimedir, dolayısıyla @prop:svk-reduced-words gereğince normal biçimdir. Bütün $n_j$'ler $0$ olduğunda bu, serbest grubun indirgenmiş kelimesidir. `examples/G5/freegroup/freegroup.go` dosyasındaki `NormalForm` fonksiyonu bu algoritmayı izler ve `Reduce`, serbest grup durumudur. Testler @chk:svk-free-product sorularının birincisini ve $\mathbb{Z}/2 \ast \mathbb{Z}/2$'de $(s t s)^2 = 1$ bağıntısını kontrol eder.

::: theorem thm:svk-free-product-universal (Evrensel özellik)
$H$ bir grup olsun ve her $\alpha$ için $\varphi_\alpha \colon G_\alpha \to H$ bir homomorfizma olsun. Öyle tek bir $\varphi \colon \mathop{\ast}_{\alpha} G_\alpha \to H$ homomorfizması vardır ki her $\alpha$ için $\varphi \circ \iota_\alpha = \varphi_\alpha$ olur.
:::

::: lean thm:svk-free-product-universal
:::

$G_\alpha$'lar ürettiğinden homomorfizma $\varphi(g_1 \cdots g_m) = \varphi_{\alpha_1}(g_1) \cdots \varphi_{\alpha_m}(g_m)$ olmak zorundadır. Bu formülün bir homomorfizma verdiğinin ispatı @exr:svk-universal-proof alıştırmasıdır. Demek ki serbest çarpım, F6'nın bir sunumla bulduğu gibi, gruplar kategorisinde $G_\alpha$'ların koçarpımıdır.

Bir serbest çarpımın bir sunumu, çarpanların sunumlarından gelir. Ayrık $S_\alpha$ kümeleriyle $G_\alpha = \langle S_\alpha \mid R_\alpha \rangle$ olsun. O zaman şu geçerlidir:
$$ \mathop{\ast}_{\alpha} G_\alpha \cong \Bigl\langle \bigsqcup_\alpha S_\alpha \Bigm| \bigsqcup_\alpha R_\alpha \Bigr\rangle . $$
İki grubun evrensel özelliği aynıdır. Von Dyck teoremi (@thm:pres-dyck) gereğince sağ taraftan $H$'ye bir homomorfizma, genişlemeleri $R_\alpha$'yı birim elemana gönderen bir $S_\alpha \to H$ dönüşümleri ailesidir, yani bir $G_\alpha \to H$ homomorfizmaları ailesidir. İki özelliğin iki grup arasında verdiği homomorfizmalar üreteçleri sabit tutar, dolayısıyla bileşkeleri birim dönüşümlerdir.

## Örnekler

::: example ex:svk-free-group (Serbest çarpım olarak serbest gruplar)
Yukarıdaki sunum $\mathbb{Z} \ast \mathbb{Z} = \langle a \mid \varnothing \rangle \ast \langle b \mid \varnothing \rangle \cong \langle a, b \mid \varnothing \rangle = F_2$ verir. Aynı biçimde, $\mathbb{Z}$'nin bir $J$ kümesiyle indekslenmiş kopyalarının serbest çarpımı $F(J)$ serbest grubudur. $F_2$'nin normal biçiminde her $g_i$ çarpanı, $k \neq 0$ olan bir $a^k$ ya da $b^k$ kuvvetidir ve çarpanlar dönüşümlü gelir. Demek ki $a^2 b^{-1} a^5$ üç çarpanlı bir normal biçimdir.
:::

::: example ex:svk-infinite-dihedral (Mertebesi 2 olan iki grup)
$G = \mathbb{Z}/2 \ast \mathbb{Z}/2 = \langle s, t \mid s^2, t^2 \rangle$ olsun. İndirgenmiş kelimelerde $s$ ve $t$ dönüşümlü gelir: $1, s, t, s t, t s, s t s, t s t, \dots$. Demek ki $G$, mertebesi $2$ olan iki eleman tarafından üretilmesine karşın sonsuzdur. $c = t s$ alın. O zaman $c^{-1} = s t$ ve $s = c^{-1} t$ olur, dolayısıyla her eleman bir $k \in \mathbb{Z}$ için $c^k$ ya da $c^k t$'dir.

$\sigma$ ve $\tau$, $\mathbb{R}$ doğrusunun $\sigma(x) = -x$ ve $\tau(x) = 1 - x$ yansımaları olsun. İkisinin de mertebesi $2$'dir. Bu yüzden evrensel özellik, $G$'den $\mathbb{R}$'nin izometriler grubuna giden, $\varphi(s) = \sigma$ ve $\varphi(t) = \tau$ olan bir $\varphi$ homomorfizması verir. O zaman $\varphi(c) = \tau \sigma$, $x \mapsto x + 1$ ötelemesidir. Demek ki $\varphi(c^k)$, $x \mapsto x + k$'dir ve $\varphi(c^k t)$, $x \mapsto k + 1 - x$'tir. Bu dönüşümlerin hepsi farklıdır, dolayısıyla $\varphi$ birebirdir. Görüntüsü, $k \in \mathbb{Z}$ olmak üzere $x \mapsto \pm x + k$ dönüşümlerinin grubudur; bunlar doğru üzerindeki tam sayı noktalarının simetrileridir. Bu, $D_\infty$ *sonsuz dihedral grubudur*. @exr:svk-dihedral-index-two onda indeksi $2$ olan bir alt grup bulur.
:::

::: example ex:svk-modular (Modüler grup, ispatsız)
$\mathrm{PSL}(2, \mathbb{Z})$, determinantı $1$ olan tam sayı elemanlı $2 \times 2$ matrislerin, her $M$ matrisi $-M$ ile özdeşleştirilerek elde edilen grubu olsun. Şu matrislerin sınıflarının
$$ S = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}, \qquad U = \begin{pmatrix} 0 & -1 \\ 1 & 1 \end{pmatrix} $$
mertebeleri $2$ ve $3$'tür, çünkü $S^2 = -I$ ve $U^3 = -I$'dır. Üreteçleri $S$ ve $U$'nun sınıflarına gönderen $\mathbb{Z}/2 \ast \mathbb{Z}/3 \to \mathrm{PSL}(2, \mathbb{Z})$ homomorfizmasının bir izomorfizma olduğunu ispatsız ifade ederiz [@serre1980, Bölüm I, Kısım 4].
:::

## Birleştirilmiş çarpımlar

Serbest çarpım, çarpanlar arasına hiçbir bağıntı koymaz. $G_1$ ve $G_2$ gruplarının ikisine de aynı $H$ grubundan bir homomorfizma gidiyorsa, $H$'nin her elemanının iki görüntüsünün eşit olmasını isteyebiliriz.

::: definition def:svk-amalgam (Birleştirilmiş çarpım)
$i_1 \colon H \to G_1$ ve $i_2 \colon H \to G_2$ homomorfizmalar olsun. $N$, $h \in H$ için $i_1(h)\, i_2(h)^{-1}$ elemanlarının $G_1 \ast G_2$'deki normal kapanışı olsun. $G_1$ ile $G_2$'nin $H$ üzerindeki **birleştirilmiş serbest çarpım**ı (amalgamated free product) şudur:
$$ G_1 \ast_H G_2 = (G_1 \ast G_2) / N . $$
:::

::: lean def:svk-amalgam
:::

Gösterim $i_1$ ve $i_2$ dönüşümlerini gizler, ama grup onlara bağlıdır. $H = 1$ için $N$ grubu aşikârdır ve $G_1 \ast_H G_2 = G_1 \ast G_2$ olur. Grubun kendi evrensel özelliği vardır. $\varphi_1 \colon G_1 \to G$ ve $\varphi_2 \colon G_2 \to G$, $\varphi_1 i_1 = \varphi_2 i_2$ olan homomorfizmalar olsun. @thm:svk-free-product-universal gereğince bunlar bir $G_1 \ast G_2 \to G$ homomorfizması verir. Bu homomorfizma her $i_1(h) i_2(h)^{-1}$'i, dolayısıyla $N$'yi birim elemana gönderir. @prop:hom-universal gereğince bölüm grubuna tek bir biçimde geçer. Demek ki $G_1 \ast_H G_2$, F6 anlamında, gruplar kategorisinde $i_1$ ve $i_2$'nin ileri itmesidir.

::: proposition prop:svk-amalgam-presentation (Birleştirilmiş çarpımın bir sunumu) {lean="none: this library has not stated it yet"}
$S_1 \cap S_2 = \varnothing$ olmak üzere $G_1 = \langle S_1 \mid R_1 \rangle$ ve $G_2 = \langle S_2 \mid R_2 \rangle$ olsun ve $H$, bir $T$ kümesi tarafından üretilsin. Her $t \in T$ için $u_t$, $S_1$'de $i_1(t)$'yi temsil eden bir kelime ve $v_t$, $S_2$'de $i_2(t)$'yi temsil eden bir kelime olsun. O zaman şu geçerlidir:
$$ G_1 \ast_H G_2 \cong \langle S_1 \sqcup S_2 \mid R_1 \sqcup R_2 \sqcup \{ u_t v_t^{-1} : t \in T \} \rangle . $$
:::

::: proof
$d(h) = i_1(h)\, i_2(h)^{-1}$ yazın. $h, k \in H$ için şunlar geçerlidir:
$$ d(h k) = i_1(h)\, d(k)\, i_1(h)^{-1} \cdot d(h), \qquad d(h^{-1}) = i_1(h)^{-1}\, d(h)^{-1}\, i_1(h) . $$
Demek ki $t \in T$ için $d(t)$'leri içeren her normal alt grup, her $h \in H$ için $d(h)$'yi içerir ve $N$, $t \in T$ olmak üzere $d(t)$ elemanlarının normal kapanışıdır. $G_1 \ast G_2$'nin yukarıdaki sunumunda $d(t)$, $u_t v_t^{-1}$ kelimesinin sınıfıdır. $\langle S \mid R \rangle$'nin, bir $Q$ kelimeler kümesinin sınıflarının normal kapanışına göre bölümü, $F(S)$'ye uygulanan üçüncü izomorfizma teoremi gereğince $\langle S \mid R \cup Q \rangle$'dir.
:::

::: example ex:svk-amalgam-23 ($\langle x, y \mid x^2 = y^3 \rangle$ grubu)
$H = G_1 = G_2 = \mathbb{Z}$ olsun ve $i_1(n) = 2n$, $i_2(n) = 3n$ olsun. $G_1 = \langle x \mid \varnothing \rangle$ ve $G_2 = \langle y \mid \varnothing \rangle$ yazın. O zaman @prop:svk-amalgam-presentation şunu verir:
$$ \mathbb{Z} \ast_{\mathbb{Z}} \mathbb{Z} \cong \langle x, y \mid x^2 y^{-3} \rangle . $$
Bu grupta $x^2 = y^3$ elemanı hem $x$ ile hem $y$ ile değişmelidir, dolayısıyla grubun merkezindedir. $x^2$ bağıntı sözcüğünü ekleyin. Bölüm grubu $\langle x, y \mid x^2 y^{-3}, x^2 \rangle = \langle x, y \mid x^2, y^3 \rangle = \mathbb{Z}/2 \ast \mathbb{Z}/3$ olur. Demek ki gruptan $\mathbb{Z}/2 \ast \mathbb{Z}/3$ üzerine, sonra da $x \mapsto (1\,2)$ ve $y \mapsto (1\,2\,3)$ ile $S_3$ simetrik grubu üzerine homomorfizmalar vardır. Özellikle grup değişmeli değildir. Kısım 3.6 bu grupla yonca düğümünün grubu olarak karşılaşır.
:::

Aynı biçimde $\mathrm{SL}(2, \mathbb{Z}) \cong \mathbb{Z}/4 \ast_{\mathbb{Z}/2} \mathbb{Z}/6$ olur; burada $\mathbb{Z}/2$, $S$'nin ve $U$'nun ürettiği, $\mathrm{SL}(2, \mathbb{Z})$'de mertebeleri $4$ ve $6$ olan devirli grupların $\{ \pm I \}$ alt gruplarına gider. Bunu ispatsız ifade ederiz [@serre1980, Bölüm I, Kısım 4].

::: check chk:svk-free-product
1. $\mathbb{Z}/2 \ast \mathbb{Z}/3 = \langle x \rangle \ast \langle y \rangle$'de $(x y)(y x)(x y^2)$ çarpımının normal biçimini yazın.
2. @ex:svk-infinite-dihedral örneğindeki $D_\infty$'da $\varphi(s t s)$ izometrisini bulun ve $(s t s)^2 = 1$ olduğunu kontrol edin.
3. $i_1 \colon H \to G_1$ bir izomorfizma olsun. $G_1 \ast_H G_2 \cong G_2$ olduğunu gösterin.
:::
