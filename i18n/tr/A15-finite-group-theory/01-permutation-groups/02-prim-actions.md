---
title: Geçişli etkiler ve düzenli etkiler
source: content/A15-finite-group-theory/01-permutation-groups/02-prim-actions.md
source_hash: "0e9aec54"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Geçişli bir etki bir alt grubu, bir noktanın sabitleyenini gizler. Bu kısım, bu alt grubun etkiyi belirlediğini gösterir. Sonra $X$'in hangi permütasyonlarının $G$'nin her elemanıyla değişmeli olduğunu sorar.

## Bir etki bir alt gruptur

$S_3$ grubu $1, 2, 3$ noktaları üzerinde etki eder. Üç transpozisyonu üzerinde de eşlemeyle etki eder. $k$ noktasını, $k$'yi sabit bırakan transpozisyona gönderin. Bu dönüşüm birebir örtendir ve birinci etkiyi ikinci etkiye çevirir: $g$, $k$'yi $l$'ye götürüyorsa, $g$ ile eşleme de $k$'yi sabit bırakan transpozisyonu $l$'yi sabit bırakana götürür. Demek ki iki etki yalnızca noktaların adlarında farklıdır.

::: definition def:prim-equivalent (Denk etkiler) {lean="none: Mathlib has equivariant bijections, and no separate word for equivalent actions"}
Bir $G$ grubunun $X$ ve $Y$ kümeleri üzerindeki iki etkisi için, bütün $g \in G$ ve bütün $x \in X$ için $f(gx) = g f(x)$ olan birebir örten bir $f \colon X \to Y$ fonksiyonu varsa bu etkilere *denk* denir.
:::

Bir denklik, etkinin sahip olduğu her sayıyı korur: yörüngelerin uzunluklarını, her elemanın sabit noktalarının sayısını, her sabitleyenin mertebesini. Gerçekten $G_x = G_{f(x)}$ olur, çünkü $gx = x$ ile $gf(x) = f(x)$ aynı şeyi söyler.

::: proposition prop:prim-cosets (Geçişli etkiler ve alt gruplar) {lean="none: Mathlib has the map of part 1 as an equivalence from the quotient to the orbit"}
$G$ bir grup olsun.

1. $G$, $X$ üzerinde geçişli olarak etki ediyorsa ve $x \in X$ ise, $gG_x \mapsto gx$ dönüşümü, $G/G_x$ yan kümeleri üzerindeki etkiden $X$ üzerindeki etkiye bir denkliktir.
2. $G$'nin $H$ ve $K$ alt grupları için $G/H$ ve $G/K$ üzerindeki etkiler ancak ve ancak $H$ ile $K$, $G$ içinde eşlenik ise denktir.
:::

::: proof
Madde 1 için: ancak ve ancak $h^{-1}g \in G_x$ ise $gx = hx$ olur ve bu $gG_x = hG_x$ demektir. Demek ki dönüşüm iyi tanımlı ve birebirdir. Etki geçişli olduğundan örtendir. $a$ elemanı $gG_x$'i $agG_x$'e gönderir ve bunun görüntüsü $agx = a(gx)$'tir.

Madde 2 için: $f \colon G/H \to G/K$ bir denklik ve $f(H) = aK$ olsun. $H$ yan kümesinin sabitleyeni $H$'dir. $aK$'nin sabitleyeni, @lem:prim-transitive gereğince $aKa^{-1}$'dir. Bir denklik sabitleyenleri korur, bu yüzden $H = aKa^{-1}$ olur. Tersine, $H = aKa^{-1}$ olsun ve $f(gH) = gaK$ tanımlayın. $h \in H$ ise $k \in K$ olmak üzere $h = aka^{-1}$'dir ve $gha K = gakK = gaK$ olur. Demek ki $f$ iyi tanımlıdır. $gK \mapsto ga^{-1}H$ dönüşümü de aynı nedenle iyi tanımlıdır ve $f$'nin tersidir. Son olarak $f(b \cdot gH) = bgaK = b f(gH)$ olur.
:::

Demek ki $G$'nin geçişli etkileri, denklik farkıyla, $G$'nin alt gruplarının eşlenik sınıflarına karşılık gelir. $S_3$ grubunun, mertebeleri 1, 2, 3 ve 6 olan dört alt grup sınıfı vardır. 6, 3, 2 ve 1 nokta üzerinde olmak üzere dört geçişli etkisi vardır.

::: pitfall pit:prim-same-size (Aynı büyüklükte kümeler üzerinde iki etki)
Bir grubun aynı büyüklükteki kümeler üzerindeki geçişli etkileri denk olmayabilir. $V = \{1, a, b, c\}$ Klein dörtlü grubu olsun. Bu grup $\langle a \rangle$'nın yan kümeleri üzerinde ve $\langle b \rangle$'nin yan kümeleri üzerinde, her seferinde iki nokta üzerinde etki eder. Birinci etkide $a$ iki noktayı da sabit bırakır, ikincisinde ise yerinden oynatır. $\langle a \rangle$ ve $\langle b \rangle$ alt grupları farklıdır ve değişmeli bir grupta farklı alt gruplar hiçbir zaman eşlenik değildir.
:::

## Sabit noktasız etkiler

Düzgün bir altıgenin altı dönmesi altıgenin köşeleri üzerinde etki eder ve her sıralı köşe ikilisi için birinci köşeyi ikinciye götüren tam olarak bir dönme vardır.

::: definition def:prim-regular (Yarı düzenli etki ve düzenli etki) {lean="none: Mathlib has free actions, for which it uses another name"}
$G$'nin $X$ üzerindeki bir etkisinde her $x \in X$ için $G_x = 1$ ise etkiye **yarı düzenli etki** (semiregular action) denir. Hem yarı düzenli hem geçişli olan bir etkiye **düzenli etki** (regular action) denir.
:::

Sözle: 1'den farklı hiçbir elemanın sabit noktası yoksa etki yarı düzenlidir. Yörünge-sabitleyen teoremi gereğince yarı düzenli bir etkinin her yörüngesinde $|G|$ nokta vardır, bu yüzden $|G|$, $|X|$'i böler. Etki düzenliyse $|G| = |X|$ olur. Tersine, $|G| = |X|$ ise geçişli bir etki düzenlidir, yarı düzenli bir etki de düzenlidir. $D_6$'nın bir altıgenin köşeleri üzerindeki etkisi yarı düzenli değildir, çünkü iki köşeden geçen bir yansıma ikisini de sabit bırakır.

@prop:prim-cosets gereğince $G$'nin her düzenli etkisi bir modele, aşikâr alt grubun yan kümeleri üzerindeki etkiye denktir. Bu, $G$'nin kendi üzerindeki etkisidir. Bunu yazmanın iki doğal yolu vardır. $a, b \in G$ için şunlar olsun:

$$
\lambda_a(x) = ax, \qquad \rho_b(x) = xb^{-1} \qquad (x \in G) .
$$ {#eq:prim-translations}

$\lambda_a$ *sol ötelemeleri* $\lambda(G)$ permütasyon grubunu, $\rho_b$ *sağ ötelemeleri* de $\rho(G)$ grubunu oluşturur. $\rho_b$'deki ters, $\rho_b \rho_c = \rho_{bc}$ olması için gereklidir. İki grup da $G$ üzerinde düzenlidir. Birbirleriyle değişmelidirler, çünkü $a(xb^{-1}) = (ax)b^{-1}$ olur. @fig:prim-regular bunları $S_3$ için gösterir.

::: figure fig:prim-regular {fig=a15-prim-regular width=0.95}
Bir Cayley çizgesi olarak $S_3$ grubu: $a = (1\ 2\ 3)$ için $x$'ten $xa$'ya düz oklar, $b = (1\ 2)$ için $x$'ten $xb$'ye kesikli çizgiler. Solda: kalın oklar $x \mapsto bx$ sol ötelemesini gösterir. Bu öteleme bütün çizgeyi kendi üzerine götürür ve iki üçgenin yerlerini değiştirir. Sağda: kalın oklar $x \mapsto xb$ sağ ötelemesini gösterir. Bu öteleme her noktayı kendi kesikli çizgisi boyunca götürür ve bir üçgenin düz oklarını ters çevirir.
:::

Bir $\lambda_g$ sol ötelemesi Cayley çizgesinin (@def:cos-cayley-graph) oklarını korur, çünkü $x$'ten $xs$'ye giden oku $gx$'ten $gxs$'ye giden oka gönderir. Oklar, kâğıda çizilmiş sağ ötelemelerdir. Sıradaki teorem, verilen geçişli bir grupla değişmeli olan bütün permütasyonları bulur.

## Geçişli bir grupla değişmeli olan permütasyonlar

::: theorem thm:prim-centralizer (Geçişli bir grubun merkezleyeni) {lean="none: not in Mathlib in this form"}
$G$, $\operatorname{Sym}(X)$'in geçişli bir alt grubu, $C$, $G$'nin $\operatorname{Sym}(X)$ içindeki merkezleyeni ve $x \in X$ olsun. O zaman $C$ yarı düzenlidir ve $C \cong N_G(G_x)/G_x$ olur.
:::

::: proof
$c \in C$ bir $y$ noktasını sabit bıraksın. Her $g \in G$ için $c(gy) = g(cy) = gy$ elde ederiz. $G$ geçişli olduğundan $c$ her noktayı sabit bırakır ve $c = 1$ olur. Demek ki $C$ yarı düzenlidir.

Şimdi $N = N_G(G_x)$'ten $C$'nin üzerine bir homomorfizma kuralım. Bir $c \in C$ elemanını $x$'in görüntüsü belirler ve bu görüntü bir $n \in G$ için $n^{-1}x$ olmalıdır. $n \in N$ için şunu deneriz:
$$
c_n(gx) = g n^{-1} x \qquad (g \in G) .
$$ {#eq:prim-centralizer-map}
Bu iyi tanımlı mıdır? $gx = hx$ ise $k \in G_x$ olmak üzere $h = gk$'dir. O zaman $hn^{-1}x = g n^{-1} (nkn^{-1}) x = gn^{-1}x$ olur, çünkü $nkn^{-1} \in G_x$'tir. $n$'nin $G_x$'i normallemesi gereken yer burasıdır. $c_n(agx) = agn^{-1}x = a \, c_n(gx)$ olduğundan $c_n$ dönüşümü $G$ ile değişmelidir. Sonra $c_n(c_m(gx)) = c_n(gm^{-1}x) = gm^{-1}n^{-1}x = c_{nm}(gx)$ olur. Dolayısıyla $c_n c_{n^{-1}} = c_1 = 1$'dir, bu yüzden her $c_n$ bir permütasyondur ve $n \mapsto c_n$ bir $N \to C$ homomorfizmasıdır. Çekirdeği $n^{-1}x = x$ olan $n \in N$ elemanlarından oluşur ve bu $G_x$'tir.

Geriye her $c \in C$'nin bir $c_n$ olduğunu göstermek kalır. $cx = n^{-1}x$ olan bir $n \in G$ seçin. $k \in G_x$ için $kn^{-1}x = kcx = ckx = cx = n^{-1}x$ olur. Demek ki $nkn^{-1}$, $x$'i sabit bırakır. Bu, $nG_xn^{-1} \subseteq G_x$ olduğunu gösterir ve iki tarafın mertebesi aynıdır, bu yüzden $n \in N$'dir. Son olarak her $g$ için $c(gx) = gcx = gn^{-1}x = c_n(gx)$ olur. Birinci izomorfizma teoremi $N/G_x \cong C$ verir.
:::

$x$'in $C$ altındaki görüntüsü hangi noktalar olabilir? İspat bunu söyler: $n \in N_G(G_x)$ olan $n^{-1}x$ noktaları. Bunlar tam olarak $G_x$'in sabit bıraktığı noktalardır, çünkü $G_x \le G_{gx} = gG_xg^{-1}$, $g$'nin $G_x$'i normallediği anlamına gelir. $C$ yarı düzenli olduğundan mertebesi, $G_x$'in sabit bıraktığı noktaların sayısıdır.

::: example ex:prim-hexagon-centralizer (Altıgen)
$D_6$ bir altıgenin $0, 1, \dots, 5$ köşeleri üzerinde etki etsin. 0 köşesinin sabitleyeninin mertebesi 2'dir ve bu sabitleyen $t \mapsto -t$ yansımasını içerir. Yansıma 0 ve 3'ü sabit bırakır. Demek ki $D_6$'nın $S_6$ içindeki merkezleyeninin iki elemanı vardır: birim eleman ve 0 ile 3'ün yerlerini değiştiren bir eleman. Bu, $t \mapsto t + 3$ dönmesidir. $n \ge 3$ olan $S_n$ için bir noktanın sabitleyeni başka hiçbir noktayı sabit bırakmaz ve $S_n$'nin tamamıyla yalnızca birim eleman değişmelidir. Kısım 1.1'deki karıştırma grubu için de aynı akıl yürütme aşikâr merkezleyeni verir.
:::

$G$ düzenliyse $G_x = 1$ ve $N_G(G_x) = G$ olur. Demek ki $\lambda(G)$'nin $\operatorname{Sym}(G)$ içindeki merkezleyeninin mertebesi $|G|$'dir. Bu merkezleyen, mertebesi aynı olan $\rho(G)$'yi içerir. Dolayısıyla bütün sol ötelemelerle değişmeli olan permütasyonlar sağ ötelemelerdir, başkası yoktur.

## Holomorf

Bir adım daha ileri gidip $G$'nin $\lambda(G)$'yi normalleyen permütasyonlarını soralım. $\operatorname{Aut}(G)$'nin elemanları bunların arasındadır, çünkü $\alpha \in \operatorname{Aut}(G)$ için

$$
\alpha \lambda_a \alpha^{-1}(x) = \alpha(a \, \alpha^{-1}(x)) = \alpha(a) x = \lambda_{\alpha(a)}(x) .
$$ {#eq:prim-aut-normalizes}

::: definition def:prim-holomorph (Holomorf) {lean="none: Mathlib has the semidirect product and no name for this one"}
$G$ bir grup olsun ve $\alpha \in \operatorname{Aut}(G)$, $G$ üzerinde $g \mapsto \alpha(g)$ ile etki etsin. $\operatorname{Hol}(G) = G \rtimes \operatorname{Aut}(G)$ yarı direkt çarpımına bu **grubun holomorfu** (holomorph) denir.
:::

::: theorem thm:prim-holomorph (Bir normalleyen olarak holomorf) {lean="none: not in Mathlib"}
$M$, $\lambda(G)$'nin $\operatorname{Sym}(G)$ içindeki normalleyeni olsun. O zaman $M = \{\lambda_a \alpha : a \in G, \ \alpha \in \operatorname{Aut}(G)\}$ olur. $1$ noktasının $M$ içindeki sabitleyeni $\operatorname{Aut}(G)$'dir ve $M \cong \operatorname{Hol}(G)$ olur. $M$ grubu $\rho(G)$'yi içerir.
:::

::: proof
@eq:prim-aut-normalizes gereğince her $\lambda_a \alpha$ çarpımı $\lambda(G)$'yi normaller. Tersine, $f \in M$ ve $a = f(1)$ olsun. O zaman $h = \lambda_a^{-1} f$, $M$'nin elemanıdır ve 1'i sabit bırakır. $h$'nin $G$'nin bir otomorfizması olduğunu gösterelim. $b \in G$ için $h \lambda_b h^{-1}$ permütasyonu bir sol ötelemedir, buna $\lambda_{\beta(b)}$ diyelim. $h$ ile eşleme $\lambda(G)$'nin bir otomorfizmasıdır, bu yüzden $\beta \in \operatorname{Aut}(G)$ olur. $h\lambda_b = \lambda_{\beta(b)}h$ eşitliğini 1 noktasına uygulayın. $h(1) = 1$ olduğundan bu, $h(b) = \beta(b)$ verir. Demek ki $h = \beta$ bir otomorfizmadır ve $f = \lambda_a h$ istenen biçimdedir.

Bir $\lambda_a \alpha$ elemanı 1'i $a$'ya gönderir. Demek ki 1'in $M$ içindeki sabitleyeni $\operatorname{Aut}(G)$'dir ve $\lambda(G) \cap \operatorname{Aut}(G) = 1$ olur. Dolayısıyla $\operatorname{Aut}(G)$, $\lambda(G)$ normal alt grubunun $M$ içindeki bir tümleyenidir. @eq:prim-aut-normalizes ve @thm:sdp-internal-semidirect ile $M \cong G \rtimes \operatorname{Aut}(G)$ elde ederiz.

$c_b(x) = bxb^{-1}$ olsun. O zaman $\lambda_{b^{-1}} c_b (x) = xb^{-1} = \rho_b(x)$ olur, dolayısıyla $\rho(G) \le M$'dir.
:::

::: example ex:prim-holomorph-cyclic (Afin dönüşümler)
$G = \mathbb{Z}/n$ için otomorfizmalar, @prop:hom-aut-cyclic gereğince, $u \in U(n)$ olan $x \mapsto ux$ dönüşümleridir. Demek ki holomorf $x \mapsto ux + b$ dönüşümlerinden oluşur ve $n\varphi(n)$ elemanı vardır. $n = 7$ için bunlar 42 dönüşümdür. $n = 6$ için yalnızca 12 dönüşüm, $x \mapsto \pm x + b$, elde ederiz ve bu, altıgenin köşeleri üzerindeki $D_6$'dır.
:::

::: check chk:prim-actions
1. Mertebesi 12 olan devirli grubun, denklik farkıyla, kaç geçişli etkisi vardır? Bunların hangileri sadıktır?
2. $D_5$ dihedral grubu bir beşgenin köşeleri üzerinde etki eder. $S_5$ içindeki merkezleyenini bulun.
3. $\mathbb{Z}/5$'in bir $f$ permütasyonu her $x$ için $f(x + 1) = f(x) + 2$ eşitliğini sağlıyor. $f$ nedir ve neden holomorfun içindedir?
:::
