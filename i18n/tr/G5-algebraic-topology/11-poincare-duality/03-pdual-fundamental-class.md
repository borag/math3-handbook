---
title: "Temel sınıf"
source: content/G5-algebraic-topology/11-poincare-duality/03-pdual-fundamental-class.md
source_hash: "871d5c21"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir yönlendirme, her noktada bir tane olmak üzere, yerel sınıfların bir ailesidir. Kapalı bir manifold üzerinde bu kısım onları tek bir $[M] \in H_n(M)$ sınıfına yapıştırır. Araç, kompakt kümeler hakkında, Mayer-Vietoris ve tümevarımla ispatlanan bir lemmadır.

## Tutarlı aileler

$A \subseteq M$ olsun ve $s$, her $x \in A$'ya bir $s(x) \in H_n(M \mid x; R)$ elemanı atasın. Her $x \in A$'nın, bütün $y \in A \cap B$ için $(s_B)_y = s(y)$ olan bir $B$ yuvarı ve bir $s_B \in H_n(M \mid B; R)$ sınıfı varsa $s$'ye $A$ üzerinde tutarlı diyoruz. Bir $R$-yönlendirmesi, $M$ üzerinde, değerleri üreteç olan tutarlı bir ailedir.

$A$ üzerindeki iki $s$ ve $t$ tutarlı ailesi, $A$'da açık ve kapalı olan bir küme üzerinde aynıdır. Gerçekten, $x$'in yakınında ikisi de aynı $B$ yuvarının $s_B$ ve $t_B$ sınıflarından gelir. @lem:pdual-convex gereğince $s_B - t_B$ sınıfı ancak ve ancak $x$'teki görüntüsü $0$ ise $0$'dır. Demek ki $A \cap B$'nin ya tamamında $s = t$'dir ya da hiçbir noktasında değildir. Bağlantılı bir $A$ kümesi üzerinde, bir noktada aynı olan iki tutarlı aile her yerde aynıdır.

Her $\alpha \in H_n(M \mid A; R)$ sınıfı $A$ üzerinde $x \mapsto \alpha_x$ ailesini verir ve bu aile tutarlıdır. Bunu görmek için bir $z$ zinciri $\alpha$'yı temsil etsin. $\partial z$ sınırı $M \setminus A$'da bir zincirdir. Simplekslerinin görüntülerinin $|\partial z|$ birleşimi kompakttır ve $A$ ile kesişmez. $x \in A$ için $x$'i içeren ve $|\partial z|$ ile kesişmeyen bir $B$ yuvarı alın. O zaman $z$, $(M, M \setminus B)$'nin bir bağıl çevrimidir ve $\beta$ sınıfı için $y \in A \cap B$ iken $\beta_y = \alpha_y$'dir, çünkü ikisi de $z$'nin $H_n(M \mid y; R)$'deki sınıfıdır.

## İki kapalı kümenin Mayer-Vietoris dizisi

Tümevarım kapalı kümelerin birleşimleri üzerinde ilerler. $H_k(M \mid A)$ grupları için bir Mayer-Vietoris dizisi gerektirir.

::: lemma lem:pdual-relative-mv (Çiftler için Mayer-Vietoris) {lean="none: the statement uses relative homology, which Mathlib does not have"}
$A$ ve $B$, bir $X$ uzayının kapalı alt kümeleri olsun. Şu uzun tam dizi vardır:
$$ \begin{gathered} \cdots \to H_{k+1}(X \mid A \cap B) \to H_k(X \mid A \cup B) \xrightarrow{\Phi} H_k(X \mid A) \oplus H_k(X \mid B) \\ \xrightarrow{\Psi} H_k(X \mid A \cap B) \to H_{k-1}(X \mid A \cup B) \to \cdots \end{gathered} $$ {#eq:pdual-relative-mv}
Burada $\Phi(\alpha) = (\alpha|_A, \alpha|_B)$ ve $\Psi(\beta, \gamma) = \beta|_{A \cap B} - \gamma|_{A \cap B}$'dir; bu dönüşümler kısıtlamalardır. Aynısı $R$ katsayılarıyla da geçerlidir. Kohomolojide şu uzun tam dizi vardır:
$$ \begin{gathered} \cdots \to H^k(X \mid A \cap B; R) \to H^k(X \mid A; R) \oplus H^k(X \mid B; R) \to H^k(X \mid A \cup B; R) \\ \xrightarrow{\delta} H^{k+1}(X \mid A \cap B; R) \to \cdots \end{gathered} $$
Dönüşümleri, kozincirler üzerinde $\varphi \mapsto (\varphi, \varphi)$ ve $(\varphi, \psi) \mapsto \varphi - \psi$'dir; burada $H^k(X \mid A; R) = H^k(X, X \setminus A; R)$'dir.
:::

::: proof
$U = X \setminus A$ ve $V = X \setminus B$ olsun. Bunlar açıktır, $U \cup V = X \setminus (A \cap B)$ ve $U \cap V = X \setminus (A \cup B)$'dir. Dönüşümleri $x \mapsto (x, x)$ ve $(y, z) \mapsto y - z$ olan
$$ 0 \to C_\bullet(X) / C_\bullet(U \cap V) \to C_\bullet(X) / C_\bullet(U) \oplus C_\bullet(X) / C_\bullet(V) \to C_\bullet(X) / (C_\bullet(U) + C_\bullet(V)) \to 0 , $$
dizisi tamdır. $U$'da ve $V$'de olan bir zincir $U \cap V$'dedir, çünkü $U$'da ve $V$'de olan bir simpleks $U \cap V$'dedir. $u$, $U$'da ve $v$, $V$'de olmak üzere $y - z = u + v$ ise $(y, z)$, iki bileşeni eşit olan $(y - u, z + v)$'nin sınıfıdır. @prop:exc-small-chains ve beş lemması gereğince sağdaki kompleksin homolojisi $(X, U \cup V)$'ninkidir. @thm:exc-long-exact teoreminin uzun tam dizisi @eq:pdual-relative-mv dizisini verir.

Üç bölüm grubunun hepsi serbesttir; tabanları sırasıyla $U \cap V$'de olmayan, $U$'da olmayan ya da $V$'de olmayan ve ikisinin de içinde olmayan simplekslerdir. Demek ki dizi $\otimes R$'den sonra ve, @lem:coh-dual lemmasının 2. maddesi gereğince, $\operatorname{Hom}(\cdot, R)$'den sonra tam kalır. @cor:coh-quasi-iso gereğince sağdaki kompleksin katsayılı homolojisi ve kohomolojisi $C_\bullet(X, U \cup V)$'ninkiyle aynıdır. Bu, öteki iki diziyi verir.
:::

## Kompakt kümeler

::: lemma lem:pdual-compact (Kompakt kümeler üzerindeki sınıflar) {lean="none: the statement uses relative homology, which Mathlib does not have"}
$A$, $M$ $n$-manifoldunun kompakt bir alt kümesi olsun.

1. $k > n$ için $H_k(M \mid A; R) = 0$'dır.
2. Bütün $x \in A$ için $\alpha_x = 0$ olan bir $\alpha \in H_n(M \mid A; R)$ sınıfı $0$'dır.
3. $M$ üzerindeki her $s$ tutarlı ailesi için, öyle bir $\alpha \in H_n(M \mid A; R)$ sınıfı vardır ki bütün $x \in A$ için $\alpha_x = s(x)$ olur. Madde 2 gereğince bu sınıf tektir.
:::

::: proof
İspatın dört adımı vardır.

1. *Birleşimler.* $A$ ve $B$ kompakt olsun ve lemmanın $A$, $B$ ve $A \cap B$ için geçerli olduğunu varsayın. @eq:pdual-relative-mv içinde $A$, $B$ ve $A \cap B$'nin grupları $n$'nin üzerindeki derecelerde $0$'dır, $A \cup B$'ninkiler de öyledir. $n$ derecesinde $H_{n+1}(M \mid A \cap B; R) = 0$'dır, dolayısıyla $\Phi$ birebirdir. Bütün $x \in A \cup B$ için $\alpha_x = 0$ ise madde 2 gereğince $\alpha|_A = 0$ ve $\alpha|_B = 0$'dır, dolayısıyla $\alpha = 0$'dır. Madde 3 için $s$'nin $\alpha_A$ ve $\alpha_B$ sınıflarını alın. $\Psi(\alpha_A, \alpha_B)$'nin $A \cap B$'nin noktalarındaki bütün görüntüleri $s(x) - s(x) = 0$'dır, dolayısıyla $\Psi(\alpha_A, \alpha_B) = 0$'dır. Tamlık, $\Phi(\alpha) = (\alpha_A, \alpha_B)$ olan bir $\alpha$ verir ve o zaman $A \cup B$ üzerinde $\alpha_x = s(x)$'tir.
2. *Dışbükey kümeler.* $M = W$, $\mathbb{R}^n$'nin bir açık alt kümesi, $A = K$ ise kompakt ve dışbükey olsun. Eksizyon gereğince $H_k(W \mid K) \cong H_k(\mathbb{R}^n \mid K)$'dir ve @lem:pdual-convex 1. ve 2. maddeleri verir. Madde 3 için bir $y \in K$ seçin ve $\alpha_y = s(y)$ olan $\alpha$'yı alın. $x \mapsto \alpha_x$ ve $s$ aileleri $y$'de aynıdır ve $K$ bağlantılıdır, dolayısıyla $K$ üzerinde aynıdır. Adım 1 ve $m$ üzerinde tümevarımla lemma, bütün $K_i$'ler kompakt ve dışbükey olmak üzere, $K_1 \cup \cdots \cup K_m$ için geçerlidir. $K_1 \cup \cdots \cup K_{m-1}$ ile $K_m$'nin kesişimi, $m - 1$ kompakt ve dışbükey $K_i \cap K_m$ kümesinin birleşimidir.
3. *R^n'nin bir W açık kümesinin kompakt kümeleri.* $k > n$ olmak üzere, ya da $k = n$ ve bütün $\alpha_x = 0$ olmak üzere, $\alpha \in H_k(W \mid A; R)$ olsun. $\alpha$'yı bir $z$ zinciriyle temsil edin. $A$'yı, $W$'de, merkezleri $a_i \in A$ olan ve $|\partial z|$ ile kesişmeyen sonlu sayıda $D_1, \ldots, D_m$ kapalı yuvarıyla örtün ve $K = D_1 \cup \cdots \cup D_m$ olsun. O zaman $z$, $\alpha_K|_A = \alpha$ olan bir $\alpha_K \in H_k(W \mid K; R)$ tanımlar. $k > n$ ise adım 2 gereğince $\alpha_K = 0$'dır. $k = n$ ise $\alpha_K$'nin $H_n(W \mid D_i; R)$'deki görüntüsü $\alpha_{a_i} = 0$'a gider, dolayısıyla @lem:pdual-convex gereğince $0$'dır. Demek ki bütün $y \in K$ için $(\alpha_K)_y = 0$'dır ve adım 2 gereğince $\alpha_K = 0$'dır. İki durumda da $\alpha = 0$'dır. Madde 3 için $A$'yı böyle bir $K$ ile örtün, $K$ için adım 2'nin sınıfını alın ve onu $A$'ya kısıtlayın.
4. *Genel durum.* Her $x \in A$'nın bir $h \colon U \to \mathbb{R}^n$ haritası ve $h(U)$'da $h(x)$ merkezli bir kapalı yuvarı vardır. Bu kapalı yuvarların sonlu sayıda tanesinin içleri $A$'yı örter. Demek ki, her $A_i$ kompakt ve bir haritanın $U_i$ tanım kümesinin içinde olmak üzere, $A = A_1 \cup \cdots \cup A_m$'dir. Kompakt bir $C \subseteq U_i$ için eksizyon, noktalara kısıtlamalarla uyumlu olarak, $H_k(U_i \mid C) \cong H_k(M \mid C)$ verir. Demek ki adım 3, $C$ için geçerlidir. $(A_1 \cup \cdots \cup A_{i-1}) \cap A_i$ kümesi $U_i$'nin kompakt bir alt kümesidir ve $i$ üzerinde tümevarımla adım 1 ispatı tamamlar.
:::

## En üst homoloji grubu

::: theorem thm:pdual-top-homology (Kapalı bir manifoldun en üst homolojisi) {lean="none: the statement uses local homology, which Mathlib does not have"}
$M$ kapalı ve bağlantılı bir $n$-manifold olsun.

1. $M$ yönlendirilebilir ise $H_n(M) \to H_n(M \mid x)$ dönüşümü her $x$ için bir izomorfizmadır ve $H_n(M) \cong \mathbb{Z}$'dir.
2. $M$ yönlendirilebilir değilse $H_n(M) = 0$'dır.
3. $H_n(M; \mathbb{Z}/2) \cong \mathbb{Z}/2$'dir ve bütün $k > n$ için $H_k(M; R) = 0$'dır.
:::

::: proof
@lem:pdual-compact lemmasında $A = M$ alın; o zaman $H_k(M \mid M; R) = H_k(M; R)$'dir. Madde 2 ve 3 gereğince $\alpha \mapsto (x \mapsto \alpha_x)$, $H_n(M; R)$'den $M$ üzerindeki tutarlı ailelerin grubuna bir izomorfizmadır. Madde 1, $n$'nin üzerinde grupların $0$ olduğunu verir.

$s$, $R = \mathbb{Z}$ ile tutarlı bir aile olsun. Her noktanın yakınında, $\mu_x$ bir üreteç ve $c \ge 0$ olmak üzere $s(x) = c \, \mu_x$'tir ve $c$ yerel sabittir, dolayısıyla $M$ üzerinde sabittir. $c > 0$ ise $s / c$ bir yönlendirmedir. Demek ki $M$ yönlendirilebilir değilse $s = 0$'dır. $\mu$ bir yönlendirme ise @prop:pdual-orientation-cover önermesinin 3. maddesi gereğince $s / c$, $\mu$ ya da $- \mu$'dür. Demek ki aileler $\mu$'nün katlarıdır ve $x$'teki değer onları belirler. $R = \mathbb{Z}/2$ ile tutarlı bir aile yerel sabittir, dolayısıyla $0$ ya da @prop:pdual-z2-orientable önermesindeki ailedir.
:::

@prop:shom-rp2 ve @prop:cell-surfaces önermesinin 3. maddesi gereğince $\mathbb{R}P^2$, Klein şişesi ve her $N_h$ yüzeyi için $H_2 = 0$'dır. Demek ki bu yüzeyler yönlendirilebilir değildir. $M_g$ yüzeyleri için $H_2 \cong \mathbb{Z}$'dir, dolayısıyla bunlar yönlendirilebilirdir.

## Temel sınıf

::: definition def:pdual-fundamental-class (Temel sınıf) {lean="none: the definition uses local homology, which Mathlib does not have"}
$M$, bir $\mu$ $R$-yönlendirmesi olan kapalı bir manifold olsun. $M$'nin **temel sınıf**ı (fundamental class), bütün $x \in M$ için $[M]_x = \mu_x$ olan tek $[M] \in H_n(M; R)$ sınıfıdır.
:::

Bu sınıf, $A = M$ ile @lem:pdual-compact gereğince vardır ve tektir. Daha genel olarak, yönlendirilmiş herhangi bir manifoldda kompakt bir $A \subseteq M$ için, $H_n(M \mid A; R)$'de $A$ üzerinde $(\mu_A)_x = \mu_x$ olan tek sınıf için $\mu_A$ yazıyoruz. $A \subseteq B$ için $\mu_B$ sınıfının kısıtlaması $\mu_A$'dır.

::: theorem thm:pdual-fundamental-class (Temel sınıflar) {lean="none: the statement uses the fundamental class, which this library has not defined yet"}
$M$ kapalı bir manifold olsun.

1. $M$ bağlantılı ve yönlendirilebilir ise her yönlendirmenin temel sınıfı $H_n(M) \cong \mathbb{Z}$'yi üretir ve bu, iki yönlendirmeden iki üretece birebir örten bir dönüşüm verir.
2. Her kapalı manifoldun bir $[M] \in H_n(M; \mathbb{Z}/2)$ temel sınıfı vardır. $M$ bağlantılı ise bu, $H_n(M; \mathbb{Z}/2) \cong \mathbb{Z}/2$'nin sıfırdan farklı elemanıdır.
3. $M$ yönlendirilmiş ve bileşenleri $M_1, \ldots, M_r$ ise, sınıflar $H_n(M)$'ye itilmiş olarak, $[M] = [M_1] + \cdots + [M_r]$'dir.
:::

::: proof
1. $[M]$, @thm:pdual-top-homology teoremindeki $H_n(M) \to H_n(M \mid x)$ izomorfizması altında $\mu_x$ üretecine gider. Tersine, bir $g$ üreteci, değerleri üreteç olan $x \mapsto g_x$ ailesini verir, dolayısıyla bu, $[M] = g$ olan bir yönlendirmedir.
2. Bu, @thm:pdual-top-homology teoreminin 3. maddesiyle birlikte @prop:pdual-z2-orientable önermesidir.
3. Toplamın her $x$ noktasındaki görüntüsü $\mu_x$'tir, çünkü öteki bileşenlerin sınıfları $M \setminus x$'tedir. Teklik eşitliği verir.
:::

## Yüzeyler

$\mathcal{K}$, Kısım 11.1'deki gibi, kapalı ve bağlantılı bir $M$ yüzeyini üçgenlesin. Üçgenlerin, $\Sigma = \sum_t t$ bir çevrim olacak biçimde yönlendirildiğini varsayın. $x$, bir $t$ üçgeninin bir iç noktası olsun. Öteki üçgenler $M \setminus x$'tedir, dolayısıyla $\Sigma$'nın $H_2(M \mid x)$'teki görüntüsü $t$'nin sınıfıdır. @lem:exc-simplex-pair ve eksizyon gereğince bu sınıf bir üreteçtir. Demek ki $[\Sigma] \ne 0$'dır ve @thm:pdual-top-homology teoreminin 2. maddesi gereğince $M$ yönlendirilebilirdir. $M$ bağlantılı olduğundan o teoremin ispatı, bir $\mu$ yönlendirmesi ve bir $c \ge 0$ tam sayısı için $[\Sigma] = c \, \mu$ yazar. $[\Sigma]$'nın $x$'teki değeri bir üreteçtir, dolayısıyla $c = 1$'dir. Demek ki $[\Sigma]$, $H_2(M)$'yi üretir ve tanımladığı yönlendirme için $[\Sigma] = [M]$'dir.

Tersine, $M$ yönlendirilmiş olsun. @thm:shom-simplicial-singular gereğince $[M]$, simpleksel bir $\sum_t c_t \, t$ çevriminin sınıfıdır. $t$'nin bir iç noktasında görüntüsü bir üretecin $c_t$ katıdır, dolayısıyla $c_t = \pm 1$'dir. Demek ki $\mathcal{K}$'nin üçgenleri @prop:pdual-dual-surface önermesinin 3. maddesindeki gibi ancak ve ancak $M$ yönlendirilebilir ise yönlendirilebilir. Bir Delta kompleksi olarak simit için bu, @prop:cup-torus önermesindeki gibi $[T] = [\sigma - \tau]$'yu, $M_g$ için ise @prop:cell-surfaces önermesindeki $[X_w]$ sınıfını verir. Bir yönlendirme olmasa da her ayrıt iki üçgendedir, dolayısıyla $\sum_t t$, $2$ modülünde bir çevrimdir. Bu, $H_2(M; \mathbb{Z}/2)$'deki temel sınıftır.

::: algorithm alg:pdual-orient (Bir yüzeyin üçgenlerini yönlendirme)
1. girdi: bağlantılı, kapalı ve üçgenlenmiş bir yüzeyin üçgenleri
2. birinci üçgene, köşeleri artan sırada olmak üzere $+1$ işaretini verin ve onu bir kuyruğa koyun
3. kuyruktan bir $t$ üçgeni alın; $t$'nin her $e$ ayrıtı ve $e$'deki öteki $u$ üçgeni için, $u$'nun işareti $[\partial u : e] = - [\partial t : e]$ olmasını sağlamalıdır
4. $u$'nun henüz işareti yoksa ona bu işareti verin ve onu kuyruğa koyun; öteki işareti taşıyorsa "yönlendirilebilir değil" döndürün
5. kuyruk boşalınca $\varepsilon_t$ işaretlerini ve $\sum_t \varepsilon_t \, t$ çevrimini döndürün
:::

Birinci üçgenin işareti bütün ötekileri zorunlu kılar, dolayısıyla 4. adımdaki bir çelişki hiçbir yönlendirme olmadığı anlamına gelir. `duality` paketinin `FundamentalClass` fonksiyonu bu algoritmayı çalıştırır ve sonucun bir çevrim olduğunu kontrol eder. $7$ köşeli simit üzerinde her işaretten $7$ üçgen verir. $6$ köşeli $\mathbb{R}P^2$ üzerinde bir çelişkiyle karşılaşır.

::: check chk:pdual-fundamental-class
1. Yönlendirilebilir bir manifoldun her açık alt kümesi neden yönlendirilebilirdir, oysa $H_n(M) = 0$ olan kapalı bir manifold neden yönlendirilebilir değildir?
2. $[0, 1, 2, 3]$ dörtyüzlüsünün sınırı için $[S^2]$'yi, dört üçgeninin işaretli bir toplamı olarak bulun.
3. $\mathbb{R}P^3$ yönlendirilebilir midir? @prop:cell-rpn önermesini kullanın.
:::
