---
title: "Simetrik çiftler"
source: content/G8-riemannian-geometry/11-symmetric-spaces/04-rsym-pairs.md
source_hash: "8439868f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$M$ simetrik ve $o \in M$ ise $s_o$ simetrisi izometriler üzerinde $\varphi \mapsto s_o \varphi s_o$ ile etki eder. Bu, grubun bir involüsyonudur. Şimdi öbür yönde, involüsyonu olan bir gruptan uzaya gidiyoruz.

::: definition def:rsym-pair (Simetrik çift)
$G$ bağlantılı bir Lie grubu, $\sigma \colon G \to G$, $\sigma \circ \sigma = \mathrm{id}$ ve $\sigma \ne \mathrm{id}$ olan pürüzsüz bir homomorfizma olsun; $G^\sigma = \{g \in G : \sigma(g) = g\}$ olsun ve $(G^\sigma)_0$, $e$'nin bunun içindeki bileşeni olsun. $K \subseteq G$, gömülü bir altmanifold olan kompakt bir alt grup olsun ve şu geçerli olsun:
$$ (G^\sigma)_0 \subseteq K \subseteq G^\sigma . $$
O zaman $(G, K)$'ye $\sigma$ ile birlikte bir **simetrik çift** (symmetric pair) denir.
:::

$\mathfrak{g}$, $G$'nin Lie cebiri ve $\theta = d\sigma_e$ olsun. O zaman $\theta^2 = 1$'dir ve $\theta$ parantezi korur (@thm:lgp-homomorphism). Şunları tanımlayalım:
$$ \mathfrak{k} = \{X \in \mathfrak{g} : \theta X = X\} , \qquad \mathfrak{p} = \{X \in \mathfrak{g} : \theta X = -X\} , \qquad \mathfrak{g} = \mathfrak{k} \oplus \mathfrak{p} . $$
$X \in \mathfrak{k}$ için $\sigma(\exp tX) = \exp(t\theta X) = \exp tX$'tir, dolayısıyla $\exp tX \in (G^\sigma)_0 \subseteq K$'dir. $K$ üzerinde $\sigma = \mathrm{id}$'dir, dolayısıyla $\mathfrak{k}$, $K$'nin Lie cebirinin tamamıdır. $\theta$'nın işaretleri @fig:rsym-pairs içindeki tabloyu verir:
$$ [\mathfrak{k}, \mathfrak{k}] \subseteq \mathfrak{k} , \qquad [\mathfrak{k}, \mathfrak{p}] \subseteq \mathfrak{p} , \qquad [\mathfrak{p}, \mathfrak{p}] \subseteq \mathfrak{k} . $$ {#eq:rsym-brackets}
$\mathrm{Ad}(g) = d(x \mapsto gxg^{-1})_e$ olsun. $k \in K$ için $\sigma(kgk^{-1}) = k\sigma(g)k^{-1}$'dir, dolayısıyla $\mathrm{Ad}(k)$, $\theta$ ile değişmelidir ve $\mathfrak{p}$'yi kendisine götürür.

::: figure fig:rsym-pairs {fig=g8-rsym-pairs width=0.95}
(a) @eq:rsym-brackets parantezlerinin tablosu. (b) $(\mathrm{SL}(3, \mathbb{R}), \mathrm{SO}(3))$ çifti için $\mathfrak{p}$'nin ve $\mathfrak{k}$'nin elemanları olarak, simetrik bir $3 \times 3$ matris ve çarpık simetrik bir $3 \times 3$ matris. İki simetrik matrisin parantezi çarpık simetriktir.
:::

## Bir manifold olarak bölüm uzayı

G4'te bir grup verilmiş bir manifold üzerinde etki eder. Burada manifoldun kurulması gerekir.

::: lemma lem:rsym-quotient (Kompakt alt gruplara göre bölüm uzayları)
$K$, bir $G$ Lie grubunun kompakt bir alt grubu ve gömülü bir altmanifoldu olsun ve bir $\mathfrak{p}$ alt uzayı için $\mathfrak{g} = \mathfrak{k} \oplus \mathfrak{p}$ olsun. $\pi \colon G \to G/K$ izdüşüm ve $o = \pi(e)$ olsun. $G/K$ üzerinde $\pi$'nin bir batırma olduğu tam olarak bir pürüzsüz manifold yapısı vardır. Bu yapıyla $G$, $G/K$ üzerinde pürüzsüz olarak etki eder ve $Y \mapsto \pi(\exp Y)$, $\mathfrak{p}$'de $0$'ın bir komşuluğundan $o$'nun bir komşuluğu üzerine bir difeomorfizmadır.
:::

::: proof
*Bir dilim.* $F \colon \mathfrak{p} \times K \to G$, $F(Y, k) = \exp(Y)k$ olsun. $(0, e)$'deki türevi $(Y, X) \mapsto Y + X$'tir; bu birebir örtendir. $F(Y, kk') = F(Y, k)k'$ olduğundan, $Y$ küçükse $(Y, k)$'deki türev bütün $k \in K$ için birebir örtendir. Ayrıca küçük bir açık $V \ni 0$ için $F$, $V \times K$ üzerinde birebirdir. Değilse $\mathfrak{p}$'de $Y_i, Y_i' \to 0$ ve $\exp(Y_i) h_i = \exp(Y_i')$ ve $(Y_i, h_i) \ne (Y_i', e)$ olan $h_i \in K$'ler vardır. O zaman $h_i \to e$ ve $F(Y_i, h_i) = F(Y_i', e)$'dir. $F$, $(0, e)$'nin yakınında birebir olduğundan bu, büyük $i$'ler için olanaksızdır. Demek ki $F$, $V \times K$'den $G$'nin açık bir kümesi üzerine bir difeomorfizmadır.

*Topoloji.* $G/K$'ye bölüm topolojisini verin. $\pi$ dönüşümü açıktır, çünkü açık $U$ için $\pi^{-1}(\pi(U)) = UK$ açıktır. Demek ki $G/K$'nin sayılabilir bir tabanı vardır. $\{(a, b) : a^{-1}b \notin K\}$ kümesi $G \times G$'de açıktır, çünkü $K$ kapalıdır. Açık $\pi \times \pi$ dönüşümü altındaki görüntüsü köşegenin tümleyenidir. Demek ki $G/K$ bir Hausdorff uzayıdır.

*Haritalar.* $g \in G$ için $\psi_g \colon V \to G/K$, $\psi_g(Y) = g\exp(Y)K$ olsun. Birebir, sürekli ve açıktır. $g\exp(Y)K = h\exp(Y')K$ ise $Y'$, $F^{-1}(h^{-1}g\exp(Y))$'nin birinci bileşenidir; bu, $Y$'nin pürüzsüz bir fonksiyonudur. Demek ki $\psi_g$'lerin tersleri bir atlas oluşturur. $gF(V \times K)$ üzerinde $\pi$ dönüşümü haritada $gF(Y, k) \mapsto Y$'dir; bu bir batırmadır.

*Etki ve teklik.* $(a, g) \mapsto \pi(ag)$ dönüşümü pürüzsüzdür ve $\mathrm{id} \times \pi$ batırması üzerinden çarpanlara ayrılır. Demek ki @cor:sie-characteristic gereğince etki pürüzsüzdür. İki yapı için aynı sonuç, $G/K$'nin birim dönüşümünün bir difeomorfizma olduğunu gösterir.
:::

## Bir çiftin simetrik uzayı

::: theorem thm:rsym-pair (Çiftler simetrik uzaylar verir)
$(G, K)$ bir simetrik çift ve $M = G/K$ olsun ve $\mathfrak{p}$'yi $d\pi_e$ ile $T_oM$'ye özdeşleyin.

1. $M$'nin, $G$'nin izometrilerle etki ettiği metrikleri, $\mathfrak{p}$'nin, $\mathrm{Ad}(K)$ tarafından korunan iç çarpımlarına karşılık gelir. En az bir tane vardır.
2. Bu metriklerin her biriyle $M$ bir simetrik uzaydır ve $s_o(gK) = \sigma(g)K$'dir.
:::

::: proof
*Madde 1.* $k \in K$ ve $Y \in \mathfrak{p}$ için $k\exp(tY)K = \exp(t \, \mathrm{Ad}(k)Y)K$'dir. Demek ki $x \mapsto kx$'in $o$'daki türevi, $\mathfrak{p}$ üzerinde $\mathrm{Ad}(k)$'dir. $G$ izometrilerle etki ediyorsa $\mathrm{Ad}(K)$, $o$'daki iç çarpımı korur. Tersine, $\mathrm{Ad}(K)$, $\mathfrak{p} = T_oM$'nin bir iç çarpımını korusun. Onu $g$ ile $gK$'ye taşıyın. $gk$ elemanları aynı iç çarpımı verir, dolayısıyla iyi tanımlıdır ve $G$ onu korur. $o$'nun yakınında, $\pi(\exp Y)$'de $g = \exp Y$ alabiliriz. @lem:rsym-quotient gereğince bu, noktaya pürüzsüz olarak bağlıdır, dolayısıyla metrik pürüzsüzdür.

$\mathrm{Ad}(K)$'nin koruduğu bir iç çarpım vardır. $\mathfrak{p}$'nin herhangi bir $\langle \, , \rangle'$ iç çarpımını ve @prop:rmet-biinvariant önermesinin ispatındaki gibi, $K$ kompakt grubunun değişmez hacmiyle, $\langle \mathrm{Ad}(k)X, \mathrm{Ad}(k)Y \rangle'$'nün $k \in K$ üzerinden ortalamasını alın.

*Madde 2.* $G$ bağlantılı olduğundan $M$ manifoldu bağlantılıdır. $\sigma$, $K$ üzerinde birim dönüşüm olduğundan $s(gK) = \sigma(g)K$ dönüşümü iyi tanımlıdır ve @cor:sie-characteristic gereğince pürüzsüzdür. $s \circ s = \mathrm{id}$'dir ve $Y \in \mathfrak{p}$ için $s(\exp(Y)K) = \exp(-Y)K$'dir, dolayısıyla $ds_o = -1$'dir. $a \in G$ için $s(ax) = \sigma(a)s(x)$'tir. Demek ki $s$'nin $ao$'daki türevi, $a^{-1}$'in, $s$'nin $o$'daki ve $\sigma(a)$'nın türevlerinin çarpımıdır ve bunlar izometriktir. Dolayısıyla $s$ bir izometridir ve $o$'daki simetridir. $ao$'daki simetri $a \circ s \circ a^{-1}$'dir.
:::

::: example ex:rsym-sphere-pair (Küreler ve projektif uzaylar)
$n \ge 2$ ile $G = \mathrm{SO}(n + 1)$, $D = \operatorname{diag}(1, -1, \dots, -1)$ ve $\sigma(g) = DgD$ olsun. $\sigma(g) = g$ olan matrislerin iki bloğu vardır: bir $\pm 1$ sayısı ve $\mathrm{O}(n)$'nin aynı determinantlı bir elemanı. $K = (G^\sigma)_0 \cong \mathrm{SO}(n)$ için $G/K = S^n$, $K = G^\sigma$ için $\mathbb{R}P^n$ elde ederiz. Demek ki tek bir $\sigma$ iki uzay verebilir. Burada $\mathfrak{p}$, yalnızca birinci satırında ve birinci sütununda elemanları olan çarpık simetrik matrislerden oluşur.
:::

::: example ex:rsym-group-pair (Bölüm uzayı olarak bir grup)
$U = \mathrm{SU}(2)$, $G = U \times U$ ve $\sigma(a, b) = (b, a)$ olsun. O zaman $K = G^\sigma$ köşegendir ve $(a, b)K \mapsto ab^{-1}$, $G/K$'den $U$ üzerine birebir örten bir dönüşümdür. $(a, b)$'nin etkisini $x \mapsto axb^{-1}$'e çevirir. Demek ki $G/K$'nin metrikleri $U$'nun iki yanlı değişmez metrikleridir. $\mathfrak{p} = \{(X, -X)\}$'tir ve $(\exp X, \exp(-X))$, $\exp(2X)$'e gider. Aynısı her kompakt bağlantılı $U$ Lie grubu için geçerlidir. $\mathrm{SU}(2) = S^3$ için $1$'deki simetri $q \mapsto q^{-1} = \bar{q}$'dur.
:::

## Her simetrik uzay bir çiftten gelir

::: proposition prop:rsym-converse (Uzaydan çifte)
$M$, $\dim M \ge 1$ olan bir simetrik uzay ve $o \in M$ olsun. $G$, $\mathrm{id}$'nin $\operatorname{Iso}(M)$ içindeki bileşeni, $K = \{g \in G : go = o\}$ ve $\sigma(g) = s_o g s_o$ olsun. O zaman $(G, K)$ bir simetrik çifttir ve $gK \mapsto go$, $M$'nin $G/K$'ye taşınan metriği için, $G/K$'den $M$ üzerine bir izometridir.
:::

İspat, bu kitabın Kısım 6.8'de ispatsız ifade ettiği bir olguyu kullanır: $\operatorname{Iso}(M)$, $M$ üzerinde pürüzsüz olarak etki eden bir Lie grubudur [@myerssteenrod1939]. Bu, kompakt-açık topoloji için geçerlidir.

::: proof
$\tau_t$ transveksiyonları $G$'nin içindedir, çünkü $t \mapsto \tau_t$, $\mathrm{id}$'den çıkan sürekli bir yoldur. @thm:rsym-homogeneous gereğince her nokta bir transveksiyon için $\tau_t(o)$'dur, dolayısıyla $G$ geçişlidir. @thm:lgp-homogeneous gereğince $K$ kapalıdır ve bir Lie alt grubudur ve $g \mapsto go$, lifleri $gK$'ler olan bir batırmadır. Demek ki iki yönde @cor:sie-characteristic gereğince $G/K \to M$ bir difeomorfizmadır.

*$K$ kompakttır.* $k_i \in K$ olsun. $T_oM$'nin $d(k_i)_o$ doğrusal izometrilerinin bir alt dizisi bir $I$'ya yakınsar. O zaman $k_i(\exp_o v) = \exp_o(d(k_i)_o v) \to \exp_o(Iv)$'dir ve bu, sınırlı $v$'ler için düzgündür. Demek ki $k_i$, sınırlı kümeler üzerinde düzgün olarak, uzaklıkları koruyan bir $k$ dönüşümüne yakınsar. Aynısı tersler için de geçerlidir, dolayısıyla $k$ birebir örtendir ve @thm:hori-myers-steenrod gereğince bir izometridir. Kapalı $K$ grubunun içindedir.

*Sabit grup.* $k \in K$ için @eq:rsym-conjugate, $k s_o k^{-1} = s_o$ verir, dolayısıyla $K \subseteq G^\sigma$'dır. $g \in G^\sigma$ ise $s_o(go) = go$'dur. $o$ noktası $s_o$'nun sabit noktaları arasında yalıtılmıştır. Demek ki $\{g \in (G^\sigma)_0 : go = o\}$, $(G^\sigma)_0$ içinde hem açık hem kapalıdır ve $e$'yi içerir. Dolayısıyla $(G^\sigma)_0 \subseteq K$'dir. Son olarak $\sigma \ne \mathrm{id}$'dir, çünkü $o$'dan geçen bir jeodezik boyunca transveksiyonlar için $\sigma(\tau_t) = \tau_{-t}$'dir.
:::

::: check chk:rsym-pairs
1. Genel bir $K$ alt grubu ve bir $\mathfrak{p}$ tümleyeni için @eq:rsym-brackets bağıntılarının hangisi bozulur?
2. @lem:rsym-quotient lemmasının ispatı $K$'nin kompakt ya da kapalı olduğunu nerede kullanır?
3. @ex:rsym-group-pair örneğinde $K$'nin $T_1U$ üzerindeki etkisi nedir?
:::
