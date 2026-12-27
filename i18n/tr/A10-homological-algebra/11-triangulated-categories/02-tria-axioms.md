---
title: "Aksiyomlar"
source: content/A10-homological-algebra/11-triangulated-categories/02-tria-axioms.md
source_hash: "7605da6f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Üçgenler

$\mathcal{T}$, toplamsal bir $X \mapsto X[1]$ otomorfizması olan toplamsal bir kategori olsun; bu otomorfizmaya *kaydırma* denir. Kuvvetleri $n \in \mathbb{Z}$ için $X \mapsto X[n]$'dir. Bir $(u, v, w)$ *üçgeni* şu dizidir:
$$ X \xrightarrow{\ u\ } Y \xrightarrow{\ v\ } Z \xrightarrow{\ w\ } X[1] . $$ {#eq:tria-triangle}
$Z$'ye onun *üçüncü nesnesi* deriz. İkinci bir $(u', v', w')$ üçgenine bir morfizma, $X \to X'$, $Y \to Y'$ ve $Z \to Z'$ morfizmalarından oluşan ve $bu = u'a$, $cv = v'b$ ve $a[1]w = w'c$ eşitliklerini sağlayan bir $(a, b, c)$ üçlüsüdür.

::: definition def:tria-triangulated (Üçgenlenmiş kategori)
Bir **üçgenlenmiş kategori** (triangulated category), bir kaydırması ve **seçkin üçgen**ler (distinguished triangles) denen bir üçgenler sınıfı olan ve dört aksiyomu sağlayan toplamsal bir $\mathcal{T}$ kategorisidir.

- **TR1.** Seçkin bir üçgene izomorf olan bir üçgen seçkindir. $X \xrightarrow{1} X \to 0 \to X[1]$ üçgeni seçkindir. Her $u\colon X \to Y$ morfizması bir seçkin üçgenin birinci morfizmasıdır.
- **TR2.** Bir $(u, v, w)$ üçgeni ancak ve ancak $(v, w, -u[1])$ seçkin ise seçkindir.
- **TR3.** $(u, v, w)$ ve $(u', v', w')$ seçkin olsun, $a$ ve $b$ de $bu = u'a$ eşitliğini sağlasın. O zaman $(a, b, c)$'nin bir üçgen morfizması olduğu bir $c$ vardır.
- **TR4.** $u\colon X \to Y$ ve $v\colon Y \to Z$'nin şu seçkin üçgenleri olsun:
$$ X \xrightarrow{u} Y \xrightarrow{i} P \xrightarrow{p} X[1], \qquad Y \xrightarrow{v} Z \xrightarrow{j} Q \xrightarrow{q} Y[1], \qquad X \xrightarrow{vu} Z \xrightarrow{k} R \xrightarrow{r} X[1] . $$ {#eq:tria-three}
O zaman
$$ fi = kv, \qquad rf = p, \qquad gk = j, \qquad qg = u[1]\,r , $$ {#eq:tria-octahedron}
eşitliklerini sağlayan $f\colon P \to R$ ve $g\colon R \to Q$ vardır; öyle ki $P \xrightarrow{f} R \xrightarrow{g} Q \xrightarrow{i[1]q} P[1]$ üçgeni seçkindir.
:::

::: lean def:tria-triangulated
:::

TR4'e **sekizyüzlü aksiyomu** (octahedral axiom) denir. @fig:tria-triangle TR2 ile dönen bir üçgeni, @fig:tria-fill ise TR3'ü gösterir.

::: figure fig:tria-triangle {fig=a10-tria-triangle width=0.95}
Bir seçkin üçgen ve döndürülmüş biçimleri. Solda: üçgen; işaretli $w$ oku $X[1]$'e gider. Sağda: aynı nesneler bir sarmal üzerinde. Üç adım çevreyi bir kez dolanır ve kaydırmaya $1$ ekler. Ardışık üç ok, TR2'nin işaretleri farkıyla, bir seçkin üçgendir.
:::

::: figure fig:tria-fill {fig=a10-tria-fill width=0.85}
TR3 aksiyomu. Sol kare değişmelidir ve aksiyom, öteki iki kareyi değişmeli yapan bir $c$ oku verir. $c$'nin biricik olduğunu söylemez.
:::

TR4 ne söyler? $X \subseteq Y \subseteq Z$ vektör uzayları ise $P = Y/X$, $Q = Z/Y$ ve $R = Z/X$'tir. Dördüncü üçgen $(Z/X)/(Y/X) \cong Z/Y$ olduğunu söyler; bu, üçüncü izomorfizma teoremidir (@fig:tria-quotients). $\mathcal{T}$'de bir üçgenin üçüncü nesnesi bölüm uzayının yerini alır. Altı nesne bir sekizyüzlünün köşeleridir (@fig:tria-octahedron).

::: figure fig:tria-octahedron {fig=a10-tria-octahedron width=0.9}
$u$ ve $v$'nin sekizyüzlüsü. İşaretli oklar $1$ kadar kaydırılmış nesneye gider. Sekiz yüzden dördü seçkin üçgendir ve bunlar renklidir. Öteki dördü değişmelidir: $u$ ve $v$'nin yüzü, $rf = p$ ve $gk = j$'nin yüzleri ve $Q \to P[1]$'i tanımlayan yüz. Öteki iki eşitlik $Y$'den $R$'ye giden iki yolu ve $R$'den $Y[1]$'e giden iki yolu karşılaştırır.
:::

::: figure fig:tria-quotients {fig=a10-tria-quotients width=0.85}
Boyutları $2$, $3$ ve $5$ olan, iç içe üç alt uzay. Her satır tek bir alt bölümü işaretler. $R = Z/X$'in tabanı, $P = Y/X$'in tabanı ve ardından $Q = Z/Y$'nin tabanıdır.
:::

## İlk sonuçlar

::: proposition prop:tria-composites (Bileşkeler sıfırdır)
Bir seçkin üçgende $vu = 0$, $wv = 0$ ve $u[1]w = 0$ olur.
:::

::: lean prop:tria-composites
:::

İspat @exr:tria-composites alıştırmasıdır.

::: proposition prop:tria-long-exact (Uzun tam diziler)
$(u, v, w)$ bir seçkin üçgen, $W$ de $\mathcal{T}$'nin bir nesnesi olsun. Değişmeli grupların şu iki dizisi
$$ \cdots \to \operatorname{Hom}(W, X[n]) \to \operatorname{Hom}(W, Y[n]) \to \operatorname{Hom}(W, Z[n]) \to \operatorname{Hom}(W, X[n+1]) \to \cdots $$ {#eq:tria-hom-out}
$$ \cdots \to \operatorname{Hom}(X[n+1], W) \to \operatorname{Hom}(Z[n], W) \to \operatorname{Hom}(Y[n], W) \to \operatorname{Hom}(X[n], W) \to \cdots $$ {#eq:tria-hom-into}
tamdır.
:::

::: proof
TR2 gereğince bir dizinin her yeri, başka bir seçkin üçgenin orta yeridir. İşaretler ne çekirdekleri ne görüntüleri değiştirir. Dolayısıyla yalnızca $\operatorname{Hom}(W, Y)$'de ve $\operatorname{Hom}(Y, W)$'de tamlık gerekir. Bileşkeler @prop:tria-composites gereğince $0$'dır.

$b\colon W \to Y$, $vb = 0$ eşitliğini sağlasın. TR1 ve TR2 gereğince $W \to 0 \to W[1] \xrightarrow{-1} W[1]$ üçgeni seçkindir, $(v, w, -u[1])$ de öyledir. $vb = 0$ olduğundan TR3, birinciden ikinciye, $b$ ve $0\colon 0 \to Z$ ile başlayan bir morfizma verir. Bunun üçüncü parçası $c\colon W[1] \to X[1]$, $-u[1]c = -b[1]$ eşitliğini sağlar. Dolayısıyla $b = u\,c[-1]$ olur.

$b\colon Y \to W$, $bu = 0$ eşitliğini sağlasın. TR1 ve TR2 gereğince $0 \to W \xrightarrow{1} W \to 0$ üçgeni seçkindir. TR3, $X \to 0$ ve $b$ ile, $cv = b$ olan bir $c\colon Z \to W$ verir.
:::

::: lean prop:tria-long-exact
:::

::: proposition prop:tria-five (Üçüncü nesne)
1. $(a, b, c)$ seçkin üçgenlerin bir morfizması olsun. $a$ ve $b$ izomorfizma ise $c$ de izomorfizmadır.
2. $u$ üzerindeki bir seçkin üçgenin üçüncü nesnesi izomorfizma farkıyla biriciktir.
3. Bir seçkin üçgende $u$ ancak ve ancak $Z = 0$ ise bir izomorfizmadır.
:::

::: proof
1. $\operatorname{Hom}(W, -)$ uygulayın. @prop:tria-long-exact ve beş lemması (@thm:chcx-five) gereğince $\operatorname{Hom}(W, c)$ her $W$ için birebir örtendir. Dolayısıyla $c$, @thm:yon-embedding gereğince bir izomorfizmadır.
2. TR3, $a = 1$ ve $b = 1$ ile, böyle iki üçgen arasında bir morfizma verir ve madde 1 uygulanır.
3. $Z = 0$ ise $\operatorname{Hom}(W, u)$, @eq:tria-hom-out gereğince her $W$ için birebir örtendir. $u$ bir izomorfizma ise $(1, u)$, $1_X$'in üçgeninden $(u, v, w)$'ye bir morfizmaya genişler ve madde 1 gereğince $0 \cong Z$ olur.
:::

::: lean prop:tria-five
:::

Madde 2'deki izomorfizma biricik değildir, çünkü TR3'teki $c$ biricik değildir. @sec:tria-limits kısmı bunun gerçek bir kayıp olduğunu gösterir.

::: proposition prop:tria-mono-splits (Her mono parçalanır) {lean="none: this library has not stated the retraction and the section yet"}
Bir $(u, v, w)$ seçkin üçgeni için şunlar denktir: $u$ monodur; $w = 0$'dır; $ru = 1$ olan bir $r\colon Y \to X$ vardır; $vs = 1$ olan bir $s\colon Z \to Y$ vardır.
:::

İspat @exr:tria-mono-splits alıştırmasıdır. O zaman @exr:tria-split gereğince $Y \cong X \oplus Z$ olur. Demek ki hem Abel kategorisi hem üçgenlenmiş kategori olan bir kategori yarı basittir (@exr:tria-semisimple).

::: check chk:tria-axioms
1. $X \to 0 \to X[1] \xrightarrow{1} X[1]$'i bir adım geri döndürdüğünüzde hangi üçgeni elde edersiniz?
2. TR4'te $v$ bir izomorfizma olsun. $Q$, $f$ ve $g$ nedir?
3. Her $n$ için $\operatorname{Hom}(W, X[n]) = 0$ olsun. @prop:tria-long-exact, $Y$ ve $Z$ hakkında ne söyler?
:::
