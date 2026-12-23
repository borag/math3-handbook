---
title: "Rank ve maksimal düz altmanifoldlar"
source: content/G8-riemannian-geometry/11-symmetric-spaces/08-rsym-rank.md
source_hash: "f501b7d9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathcal{P}_n$'de köşegen matrisler $\mathbb{R}^n$ gibi davranır: $\operatorname{diag}(e^{x_1}, \dots, e^{x_n})$ ile $\operatorname{diag}(e^{y_1}, \dots, e^{y_n})$ arasındaki uzaklık $|x - y|$'dir. Böyle düz bir parça ne kadar büyük olabilir?

::: definition def:rsym-rank (Düz altmanifoldlar ve rank)
$M$ bir simetrik uzay olsun. Doğruları jeodeziklere götüren bir $f \colon \mathbb{R}^k \to M$ izometrik daldırmasına, boyutu $k$ olan bir *düz altmanifold* denir. Görüntüsüne de düz altmanifold deriz. $m > k$ ve $f = f'|_{\mathbb{R}^k}$ olan hiçbir $f' \colon \mathbb{R}^m \to M$ düz altmanifoldu yoksa $f$'ye **maksimal düz altmanifold** (maximal flat) denir. Düz altmanifoldların boyutlarının en büyüğüne **simetrik uzayın rankı** (rank of a symmetric space) denir.
:::

Her jeodezik bir düz altmanifolddur, dolayısıyla $\dim M \ge 1$ ise rank en az $1$'dir. Efektif bir simetrik çiftle $M = G/K$ yazıyoruz; @prop:rsym-converse gereğince bu her zaman olanaklıdır. Bir $\mathfrak{a} \subseteq \mathfrak{p}$ alt uzayına, üzerinde $[X, Y] = 0$ ise *değişmeli* denir.

::: lemma lem:rsym-flats (Düz altmanifoldlar değişmeli alt uzaylardır)
Her değişmeli $\mathfrak{a} \subseteq \mathfrak{p}$ için $\mathfrak{a} \to M$, $X \mapsto \exp(X)o$ dönüşümü bir düz altmanifolddur. $f(0) = o$ olan her $f$ düz altmanifoldu, $\mathfrak{a} = df_0(\mathbb{R}^k)$ ile bu biçimdedir.
:::

::: proof
$\mathfrak{a}$ değişmeli ve $X, Y \in \mathfrak{a}$ olsun. O zaman $\exp(X + tY)o = \exp(X)\exp(tY)o$'dur. Bu, $t = 0$'daki hızı $d(\exp X)Y$ olan bir jeodeziktir. Demek ki doğrular jeodeziklere gider ve dönüşümün $X$'teki türevi, $\mathfrak{a}$ üzerinde izometrik $d(\exp X)$ dönüşümüdür.

Tersine, $f$, $f(0) = o$ olan bir düz altmanifold ve $\mathfrak{a} = df_0(\mathbb{R}^k)$ olsun. $0$'dan geçen doğrular $X \in \mathfrak{a}$ ile $\exp(tX)o$ jeodeziklerine gider, dolayısıyla $f$, $df_0$ özdeşlemesinden sonra $X \mapsto \exp(X)o$'dur. $0$'ın yakınında görüntü, eğriliği $0$ olan tamamen jeodezik bir altmanifolddur. @thm:rcur-gauss-codazzi gereğince $X, Y, Z \in \mathfrak{a}$ için $R(X, Y)Z = 0$'dır. $U = [X, Y]$ olsun. O zaman $[Y, U] = -[U, Y] = R(X, Y)Y = 0$ ve $B(U, U) = B(X, [Y, U]) = 0$'dır. Demek ki @lem:rsym-killing gereğince $U = 0$'dır.
:::

Demek ki rank, $\mathfrak{p}$'nin değişmeli alt uzaylarının boyutlarının en büyüğüdür ve $o$'dan geçen maksimal düz altmanifoldlar maksimal değişmeli alt uzaylara karşılık gelir.

::: pitfall pit:rsym-zero-curvature (Eğriliği sıfır olan tek bir düzlem)
$S^2 \times \mathbb{H}^2$'de $X = X_1 + X_2$ ve $Y = Y_1 + Y_2$ olsun; burada $X_1, Y_1$ ve $X_2, Y_2$ çarpanlarda ortonormaldir. $1$ ve $-1$ eğrilikleri birbirini götürür ve $K(X, Y) = 0$'dır. Ama $[X, Y] \ne 0$'dır ve hiçbir düz altmanifoldun bu teğet düzlemi yoktur. Kompakt tip ve kompakt olmayan tip için $K(X, Y) = 0$ yeter (@thm:rsym-types).
:::

## Bütün maksimal düz altmanifoldlar birbirine benzer

::: lemma lem:rsym-regular (Düzenli elemanlar)
$\mathfrak{a}$, $\mathfrak{p}$'nin maksimal değişmeli bir alt uzayı olsun. Öyle bir $H \in \mathfrak{a}$ vardır ki $[H, X] = 0$ olan her $X \in \mathfrak{p}$, $\mathfrak{a}$'nın içindedir.
:::

::: proof
$A \in \mathfrak{a}$ için $\mathfrak{p}$ üzerindeki $(\operatorname{ad} A)^2 X = -R(X, A)A$ dönüşümü, $R$'nin simetrileri gereğince simetriktir. $\mathfrak{a}$ değişmeli olduğundan bu dönüşümler birbiriyle değişmelidir. Demek ki $\mathfrak{p}$'nin, bütün $A \in \mathfrak{a}$ için $(\operatorname{ad} A)^2 e_j = q_j(A)e_j$ olan bir $e_1, \dots, e_m$ tabanı vardır; burada $q_j$, $\mathfrak{a}$ üzerinde bir kuadratik formdur.

$q_j = 0$ ise $e_j \in \mathfrak{a}$'dır. Gerçekten, $A \in \mathfrak{a}$ ve $U = [e_j, A] \in \mathfrak{k}$ olsun. O zaman $[A, U] = -(\operatorname{ad} A)^2 e_j = 0$ ve $B(U, U) = B(e_j, [A, U]) = 0$'dır, dolayısıyla $U = 0$'dır. Demek ki $\mathfrak{a} + \mathbb{R}e_j$ değişmelidir ve maksimallik gereğince $\mathfrak{a}$'dır.

Öbür $q_j$ formlarının sıfırları $\mathfrak{a}$'yı örtmez. $q_j \ne 0$ olan her durumda $q_j(H) \ne 0$ olacak biçimde $H$ seçin. $X = \sum x_j e_j$ ve $[H, X] = 0$ ise bütün $j$'ler için $q_j(H)x_j = 0$'dır. Demek ki $X$, $q_j = 0$ olan $e_j$'lerin bir doğrusal bileşimidir.
:::

::: theorem thm:rsym-maximal-flats (Maksimal düz altmanifoldlar)
Efektif bir simetrik çiftle $M = G/K$ olsun ve $K_0$, $e$'nin $K$ içindeki bileşeni olsun.

1. $\mathfrak{a}$ ve $\mathfrak{a}'$, $\mathfrak{p}$'nin maksimal değişmeli alt uzaylarıysa $\mathrm{Ad}(k)\mathfrak{a} = \mathfrak{a}'$ olan bir $k \in K_0$ vardır.
2. $M$'nin her jeodeziği bir maksimal düz altmanifoldun içindedir ve her maksimal düz altmanifoldun boyutu ranka eşittir. İki maksimal düz altmanifold ve her birinin üzerinde bir nokta için, $G$'nin, bir düz altmanifoldu ve noktasını öbürüne götüren bir elemanı vardır.
:::

*Plan:* Hunt'ı [@hunt1956b] izliyor ve $\mathfrak{a}$'yı, düzenli bir elemanı $\mathfrak{a}'$'nün düzenli bir elemanına olabildiğince yaklaşana dek döndürüyoruz.

::: proof
*Madde 1.* $H \in \mathfrak{a}$ ve $H' \in \mathfrak{a}'$, @lem:rsym-regular içindeki gibi düzenli olsun. Kompakt $K_0$ grubu üzerindeki $\varphi(k) = B(\mathrm{Ad}(k)H, H')$ fonksiyonunun bir $k$'de maksimumu vardır. $X = \mathrm{Ad}(k)H$ olsun. $U \in \mathfrak{k}$ için $t \mapsto \varphi(\exp(tU)k)$'nin $0$'daki türevi sıfırdır: $0 = B([U, X], H') = B(U, [X, H'])$. Burada $[X, H'] \in \mathfrak{k}$'dir ve $B$, $\mathfrak{k}$ üzerinde negatif tanımlıdır. Demek ki $[X, H'] = 0$'dır ve $H'$ düzenli olduğundan $X \in \mathfrak{a}'$'dür. Şimdi $\mathfrak{a}'$ değişmelidir, dolayısıyla bütün elemanları $X = \mathrm{Ad}(k)H$ ile değişmelidir. $\mathfrak{p}$'nin, $\mathrm{Ad}(k)H$ ile değişmeli olan elemanları $\mathrm{Ad}(k)\mathfrak{a}$'nın içindedir. Demek ki $\mathfrak{a}' \subseteq \mathrm{Ad}(k)\mathfrak{a}$'dır ve ikisi de maksimaldir. Dolayısıyla eşittirler.

*Madde 2.* Bir jeodezik, bir $g \in G$ ve bir $X \in \mathfrak{p}$ için $g\exp(tX)o$'dur. $X$'i içeren bir maksimal değişmeli alt uzay düz altmanifoldu verir. Madde 1 gereğince bütün maksimal değişmeli alt uzayların boyutu aynıdır. İki noktayı $G$'nin elemanlarıyla $o$'ya, sonra düz altmanifoldları $K_0$'ın bir elemanıyla birbirine taşıyın.
:::

Demek ki sabit tutulan bir $\mathfrak{a}$ için her $X \in \mathfrak{p}$ bir $\mathrm{Ad}(k)\mathfrak{a}$'nın içindedir.

::: example ex:rsym-spectral (Matrisler üzerine iki teorem)
$\mathcal{P}_n^1$ için $\mathfrak{a}$, izi $0$ olan köşegen matrisler olsun. Köşegeninde $n$ farklı eleman bulunan bir köşegen matrisle değişmeli olan bir matris köşegendir. Demek ki $\mathfrak{a}$ maksimal değişmelidir ve rank $n - 1$'dir. Teorem, her simetrik matrisin $k \in \mathrm{SO}(n)$ ve köşegen bir $D$ ile $kDk^{\mathsf{T}}$ olduğunu söyler: spektral teorem. @fig:rsym-flats, $n = 3$ için düz altmanifoldların ikisini gösterir.

$p \le q$ ile yönlendirilmiş $p$-düzlemlerin Grassmann manifoldu için $\mathfrak{p}$ uzayı, $C$ bir $q \times p$ matris olmak üzere $\begin{pmatrix} 0 & -C^{\mathsf{T}} \\ C & 0 \end{pmatrix}$ matrislerinden oluşur. $i \ne j$ için $C_{ij} = 0$ olanlar, boyutu $p$ olan değişmeli bir $\mathfrak{a}$ alt uzayı oluşturur. $C \in \mathfrak{a}$'nın elemanları $c_1 > \dots > c_p > 0$ olsun ve $D$, onunla değişmeli olan bir elemana ait olsun. Bu, $C^{\mathsf{T}}D$ ve $CD^{\mathsf{T}}$'nin simetrik olduğu anlamına gelir. Demek ki $i, j \le p$ için $c_iD_{ij} = c_jD_{ji}$ ve $c_iD_{ji} = c_jD_{ij}$'dir ve $i > p$ için $D_{ij} = 0$'dır. $i \ne j$ ise $(c_i^2 - c_j^2)D_{ij} = 0$'dır, dolayısıyla $D_{ij} = 0$'dır. Demek ki $D \in \mathfrak{a}$'dır ve rank $\min(p, q)$'dur. Teorem, her $C$'nin, $l$, $m$ dönmeleri ve köşegen bir $D$ ile $lDm^{\mathsf{T}}$ olduğunu söyler: tekil değer ayrışımı.
:::

::: figure fig:rsym-flats {fig=g8-rsym-flats width=0.85}
$V = \log A$ matrislerinin uzayında, $\mathcal{P}_3^1$'in $1$'den geçen iki maksimal düz altmanifoldu. Eksenler $\operatorname{diag}(1, -1, 0)/\sqrt{2}$, $\operatorname{diag}(1, 1, -2)/\sqrt{6}$ ve $(1, 2)$ ile $(2, 1)$ konumlarındaki elemanları $\frac{1}{\sqrt{2}}$ olan $S$'dir. Düzlemlerden biri $\mathfrak{a}$, yani köşegen matrislerdir. Öbürü, ilk iki koordinatta $30°$'lik $k$ dönmesi için $\mathrm{Ad}(k)\mathfrak{a}$'dır. Bir doğruda, $60°$'lik açıyla kesişirler. Kalın doğrular üzerinde iki özdeğer eşittir ve bu doğrular her düzlemi altı dilime böler.
:::

Lemmanın $H$ elemanı kalın doğruların dışındadır.

## Kompakt gruplar

$U$, iki yanlı değişmez bir metriği olan kompakt bağlantılı bir matris grubu ve @ex:rsym-group-pair örneğindeki gibi $M = (U \times U)/U$ olsun. $\mathfrak{p} = \{(X, -X)\}$'in değişmeli alt uzayları, $\mathfrak{u}$ Lie cebirinin değişmeli $\mathfrak{t}$ alt uzaylarına karşılık gelir. $\mathfrak{t}$ maksimal ise $T$, $\exp \mathfrak{t}$'nin kapanışı olsun. Kompakt bağlantılı değişmeli bir gruptur ve @thm:lgp-closed-subgroup gereğince bir Lie grubudur. Lie cebiri değişmelidir ve $\mathfrak{t}$'yi içerir, dolayısıyla $\mathfrak{t}$'dir ve $T = \exp\mathfrak{t}$ bir simittir. $U$'nun daha büyük hiçbir simidi onu içermez. Demek ki $U$ simetrik uzayının rankı, bir maksimal simidin boyutudur ve $1$'den geçen maksimal düz altmanifoldlar maksimal simitlerdir. Hepsi eşleniktir. Çift efektif ise bu, @thm:rsym-maximal-flats teoremidir. Genel durumda @exr:rsym-tori ispatı, $B$ yerine metrikle, yineler. $\mathrm{SU}(n)$ için köşegen matrisler $n - 1$ rankını verir. @fig:rsym-table bunu başka uzaylarla karşılaştırır.

::: figure fig:rsym-table {fig=g8-rsym-table width=0.95}
Kısım 11.7'deki tablonun simetrik uzaylarının, $24$ boyutuna kadar, rankı ve boyutu. Rankı aynı olan noktalar düşey yönde birbirinden biraz ayrılmıştır. Dual uzayın rankı ve boyutu aynıdır.
:::

::: check chk:rsym-rank
1. $S^2 \times \mathbb{H}^2$'nin ve $T^2$ düz simidinin rankı nedir?
2. $\mathcal{P}_3^1$ için köşegen $\mathfrak{a}$'daki hangi $H$'ler düzenli değildir?
3. $\mathcal{P}_n$'nin rankı $n$'dir. @prop:rsym-spd-one önermesinin hangi çarpanı $\mathcal{P}_n^1$'den farkı yaratır?
:::
