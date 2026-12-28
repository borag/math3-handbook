---
title: "Weyl grubu"
source: content/G12-lie-groups/08-maximal-tori/03-mtor-weyl-group.md
source_hash: "0ece155e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G$'nin bir $g$ elemanıyla eşleme, bir $T$ simidini $gTg^{-1}$ simidine götürür. Bazı $g$'ler için bu yine $T$'dir. Bu $g$'ler $N(T) = \{ g \in G : gTg^{-1} = T \}$ [[normalizer|normalleyenini]] oluşturur. $T$'nin elemanları $N(T)$'dedir ve onlarla eşleme $T$ üzerinde hiçbir şey yapmaz. Geriye kalan sonlu bir gruptur ve $T$'nin, $G$'nin görebildiği simetrilerini taşır.

::: definition def:mtor-weyl-group (Weyl grubu)
$T$, kompakt bir $G$ Lie grubunun bir maksimal simidi olsun. $W = N(T)/T$ bölüm grubuna **maksimal simidin Weyl grubu** (Weyl group of a maximal torus) denir; buradaki maksimal simit $T$'dir.
:::

::: lean def:mtor-weyl-group
:::

$w = nT \in W$ olsun. $T$ değişmeli olduğundan $ntn^{-1}$ yalnızca $w$'ye bağlıdır, $n$'nin seçimine bağlı değildir. Demek ki $W$, $T$'ye $wt = ntn^{-1}$ ile, $\mathfrak{t}$ ve $i\mathfrak{t}$'ye $wH = \operatorname{Ad}(n)H$ ile, ağırlıklara da $(w\lambda)(H) = \lambda(w^{-1}H)$ ile etki eder. Bu etkiler birbiriyle uyumludur:
$$ w\exp H = \exp(wH) , \qquad wX_*(T) = X_*(T) , \qquad wX^*(T) = X^*(T) , \qquad e^{w\lambda}(wt) = e^\lambda(t) . $$ {#eq:mtor-weyl-action}

::: proposition prop:mtor-weyl-finite (Weyl grubu sonludur) {lean="none: the proof needs the closed subgroup theorem, which this library has not stated yet"}
$T$, kompakt bir $G$ Lie grubunun bir maksimal simidi olsun. O zaman $N(T)$'nin Lie cebiri $\mathfrak{t}$'dir ve $W$ sonlu bir gruptur.
:::

::: proof
@cor:gsub-centralizer gereğince $N(T)$ grubu kapalıdır ve Lie cebiri, $[X, \mathfrak{t}] \subseteq \mathfrak{t}$ olan $X \in \mathfrak{g}$'lerden oluşur. $X$ böyle bir eleman olsun. @thm:lhaa-averaging gereğince $\mathfrak{g}$ üzerinde $\operatorname{Ad}(G)$'nin koruduğu bir iç çarpım vardır ve bu iç çarpım @eq:lhaa-invariant eşitliğini sağlar. $H, H' \in \mathfrak{t}$ için
$$ \langle [X, H], H' \rangle = -\langle [H, X], H' \rangle = \langle X, [H, H'] \rangle = 0 . $$
$\mathfrak{t}$'de olan $H' = [X, H]$'yi alabiliriz. Demek ki bütün $H \in \mathfrak{t}$ için $[X, H] = 0$'dır ve $\mathfrak{t} + \mathbb{R}X$ değişmeli bir alt cebirdir. @prop:mtor-maximal gereğince $\mathfrak{t}$ maksimal değişmelidir, dolayısıyla $X \in \mathfrak{t}$'dir.

Buradan $T$, $N(T)$'nin aynı boyutlu bağlantılı bir alt grubudur, dolayısıyla $T$, $N(T)$'de açıktır. Yan kümeleri açık ve ayrıktır ve kompakt $N(T)$ grubunu örter. Demek ki sonlu sayıdadırlar.
:::

İkinci bir neden daha vardır. @eq:mtor-weyl-action gereğince her $w$, $X_*(T)$ kafesini korur. Kafesin bir tabanında $w$, elemanları tam sayı olan bir matristir ve böyle bir matris azıcık değişemez. Demek ki bağlantılı bir grup, bir simidin elemanlarını otomorfizmalarla yerinden oynatamaz.

::: example ex:mtor-weyl-unitary (Permütasyonlar)
$G = U(n)$ ve $T$ köşegen simit olsun. $n$ elemanı birbirinden farklı olan bir $t \in T$ alın. $\mathbb{C}\mathbf{e}_j$ doğruları $t$'nin özuzaylarıdır. $n_0 \in N(T)$ için $n_0tn_0^{-1}$'in özuzayları $n_0\mathbb{C}\mathbf{e}_j$ doğrularıdır. Bu matris köşegendir ve elemanları birbirinden farklıdır, dolayısıyla özuzayları, bir sırayla, aynı $n$ doğrudur. Demek ki $n_0$, $\mathbb{C}\mathbf{e}_j$ doğrularını permüte eder. Tersine böyle her üniter matris $N(T)$'dedir. Her satırında ve her sütununda, mutlak değeri $1$ olan tek bir eleman vardır. Demek ki $W$, $S_n$ simetrik grubuna izomorftur. $T$'nin elemanlarının köşegen elemanlarını permüte eder. $SU(n)$ için sonuç aynıdır: bir permütasyon matrisinin determinantı $-1$ ise bir sütunun işaretini değiştirin.
:::

::: example ex:mtor-weyl-su2 ($SU(2)$'deki ve $SO(3)$'teki çember)
$T$, $SU(2)$'deki $d(t) = \operatorname{diag}(e^{it}, e^{-it})$'lerin grubu olsun ve şu $J$ matrisini alın:
$$ J = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} , \qquad J\,d(t)\,J^{-1} = d(-t) , \qquad J^2 = -I . $$ {#eq:mtor-j}
Son örnekteki akıl yürütmeyle $N(T) = T \cup TJ$'dir. Demek ki $W$'nin iki elemanı vardır ve aşikâr olmayanı $T$ üzerinde $t \mapsto t^{-1}$'dir.

$SO(3)$'te $T$, $z$ ekseni çevresindeki dönmelerin grubu olsun. $N(T)$'deki bir dönme $T$'nin eksenini kendisine götürür. $(0, 0, 1)$ vektörünü koruyorsa $T$'dedir. Bu vektörün işaretini değiştiriyorsa $z = 0$ düzlemine $-1$ determinantıyla etki eder, dolayısıyla orada bir yansımadır. O zaman yatay bir eksen çevresinde $180^\circ$'lik dönmedir. Demek ki $N(T)$, $T$'den ve bir çemberden daha oluşur (@fig:mtor-normalizer). $z = 0$ düzlemi üzerindeki etki aracılığıyla $O(2)$'ye izomorftur.
:::

::: figure fig:mtor-normalizer {fig=g12-mtor-normalizer width=0.7}
$z$ ekseni çevresindeki dönmelerin $T$ simidinin normalleyeni, $SO(3)$'ün dönme vektörlerinin yuvarında. Bir çember $T$'dir, yani uçları yapıştırılmış düşey çaptır. Öteki, yatay eksenler çevresinde $180^\circ$'lik dönmelerin kümesidir. Bu, karşılıklı noktaların aynı dönme olduğu ekvatordur. Çemberler kesişmez. Noktalar, üç koordinat ekseni çevresinde $180^\circ$'lik dönmelerdir ve yuvarın merkezi $e$'dir.
:::

::: pitfall pit:mtor-weyl-subgroup (Weyl grubu bir bölüm grubudur)
$W$ genel olarak $G$'nin bir alt grubu değildir. $SU(2)$'de $TJ$'nin her elemanının karesi $d(t)Jd(t)J = d(t)d(-t)J^2 = -I$'dır. Demek ki $N(T)$'nin $T$ dışındaki hiçbir elemanının mertebesi $2$ değildir ve $W$'nin $N(T)$'de bir kopyası yoktur. $SO(3)$'te ve $U(n)$'de böyle kopyalar vardır: $180^\circ$'lik dönmeler ve permütasyon matrisleri. Demek ki “$G$'nin $w$ elemanı” yanlış bir sözdür. $w = nT$ olan bir $n \in N(T)$ seçin.
:::

::: check chk:mtor-weyl-group
1. $G$ bir simit ise $W$ nedir?
2. $O(2)$'nin bir maksimal simidini ve onun Weyl grubunu bulun.
3. $N(T) \subset SU(3)$'te, $T$'nin elemanlarının ilk iki elemanının yerlerini değiştiren bir matris verin.
:::
