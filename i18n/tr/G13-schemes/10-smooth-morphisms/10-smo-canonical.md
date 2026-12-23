---
title: "Kanonik demet"
source: content/G13-schemes/10-smooth-morphisms/10-smo-canonical.md
source_hash: "679e12b2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Determinantlar

Pürüzsüz bir eğri üzerinde diferansiyeller demetinin rankı $1$'dir. Daha yüksek boyutta, en yüksek dış kuvvetten rankı $1$ olan bir demet elde ederiz. $M$, tabanı $m_1, \dots, m_r$ olan bir serbest $B$-modülü ise $\Lambda^rM$, $m_1 \wedge \dots \wedge m_r$ tabanıyla serbesttir. Tabanın değiştirilmesi bu elemanı determinantla çarpar (A6, @prop:talg-det-top).

$\mathcal{E}$, bir $X$ şeması üzerinde rankı $r$ olan bir yerel serbest demet olsun. $\det\mathcal{E} = \Lambda^r\mathcal{E}$ *determinantı*, üzerinde $\mathcal{E}$'nin serbest olduğu $U$ afin açık kümelerinde $\Lambda^r\mathcal{E}(U)$ ile verilen demettir. Daha küçük bir $U'$ için bir taban bir tabana gider, dolayısıyla bu demetler kesişimler üzerinde uyuşur ve yapışır. $\det\mathcal{E}$ demeti rankı $1$ olan bir yerel serbest demettir. Bölüm 9 ona tersinir demet der (@def:lbd-invertible). Duali $\mathcal{L}^\vee = \mathcal{H}om(\mathcal{L}, \mathcal{O}_X)$'tir.

::: lemma lem:smo-det (Bir tam dizide determinantlar) {lean="none: the proof is long and is left to a later pass"}
$0 \to \mathcal{E}' \to \mathcal{E} \to \mathcal{E}'' \to 0$, rankları $a$, $a + b$ ve $b$ olan yerel serbest demetlerin bir tam dizisi olsun. O zaman $\det\mathcal{E}' \otimes \det\mathcal{E}'' \cong \det\mathcal{E}$'dir.
:::

::: proof
$U$, üzerinde $\mathcal{E}'$ ve $\mathcal{E}''$'nün $e_1, \dots, e_a$ ve $\bar{e}_{a + 1}, \dots, \bar{e}_{a + b}$ tabanlarıyla serbest olduğu bir afin açık küme olsun. $U$ üzerinde kesitlerin dizisi tamdır (@cor:qcoh-sections-exact). $\bar{e}_j$'leri $e_j \in \mathcal{E}(U)$'lara kaldırın. O zaman $e_1, \dots, e_{a + b}$, $\mathcal{E}(U)$'nun bir tabanıdır. Şu göndermeyi yapın:
$$ (e_1 \wedge \dots \wedge e_a) \otimes (\bar{e}_{a + 1} \wedge \dots \wedge \bar{e}_{a + b}) \mapsto e_1 \wedge \dots \wedge e_{a + b} . $$
Başka kaldırmalar $\mathcal{E}'(U)$'nun elemanlarıyla ayrılır ve $e' \in \mathcal{E}'(U)$ için $e_1 \wedge \dots \wedge e_a \wedge e' = 0$'dır. Demek ki kaldırmaların önemi yoktur. Başka tabanlar iki tarafı da aynı iki determinantla çarpar. Demek ki bütün $U$'lar için dönüşümler kesişimler üzerinde uyuşur ve bir izomorfizmaya yapışır.
:::

::: definition def:smo-canonical (Kanonik demet) {lean="none: the definition uses the sheaf of differentials of a morphism of schemes, which Mathlib does not have"}
$X \to S$ göreli boyutu $d$ olan pürüzsüz bir morfizma olsun. $X$'in $S$ üzerindeki **kanonik demet**i (canonical sheaf) $\omega_{X/S} = \det\Omega_{X/S} = \Lambda^d\Omega_{X/S}$'dir. $X$ bir $k$ cismi üzerinde pürüzsüz ise $\omega_{X/\operatorname{Spec} k}$ için $\omega_X$ yazarız.
:::

@thm:smo-euler ve lemma gereğince $\omega_{\mathbb{P}^n_A/A} \otimes \mathcal{O} \cong \det(\mathcal{O}(-1)^{n + 1}) = \mathcal{O}(-1)^{\otimes(n + 1)}$'dir. Demek ki
$$ \omega_{\mathbb{P}^n_A/A} \cong \mathcal{O}(-n - 1) . $$ {#eq:smo-canonical-projective}
$t_i = x_i/x_0$ koordinatlarıyla $U_0$ üzerinde $dt_1 \wedge \dots \wedge dt_n$ formu $\pm x_0^{-n - 1}$'e karşılık gelir. Sabit katsayılı bir formun, $x_0 = 0$ hiperdüzlemi boyunca mertebesi $n + 1$ olan bir kutbu vardır.

$X$ bir tamlık şeması ise bir $K_X$ Cartier böleni için $\omega_X \cong \mathcal{O}_X(K_X)$'tir (@thm:lbd-cartier-pic). Ona bir *kanonik bölen* denir. Karakteristiği $0$ olan cebirsel kapalı bir cisim üzerindeki pürüzsüz bir projektif eğri için bu, G7'nin kanonik bölenidir (@prop:cdiv-canonical). G7, bunun $p$ karakteristiğinde de doğru kaldığını belirtir.

## Adjunksiyon formülü

$Y$, pürüzsüz bir $X$ yüzeyi üzerinde pürüzsüz bir eğri olsun. $Y$'nin bir noktasında $X$'in diferansiyellerinin iki yönü vardır: biri $Y$ boyunca, biri $Y$'ye enine (@fig:smo-adjunction). İkincisi $Y$'nin denklemine aittir.

::: figure fig:smo-adjunction {fig=g13-smo-adjunction width=0.75}
Pürüzsüz bir $X$ yüzeyi üzerinde pürüzsüz bir $Y$ eğrisi, bir noktada bir teğet vektör ve bir normal vektörle. $Y$'nin $f$ yerel denklemi teğet vektör boyunca birinci mertebede değişmez, normal vektör boyunca ise değişir.
:::

::: theorem thm:smo-adjunction (Adjunksiyon formülü) {lean="none: the statement uses the canonical sheaf, which this library has not stated yet"}
$X$, bir $k$ cismi üzerinde göreli boyutu $d \ge 1$ olan pürüzsüz bir şema olsun. $i : Y \to X$, $\mathcal{I}$ ideali yerel olarak sıfır bölen olmayan tek bir elemanla üretilen bir kapalı alt şema olsun. $Y$, $k$ üzerinde pürüzsüz olsun. O zaman $Y$'nin göreli boyutu $d - 1$'dir,
$$ 0 \to \mathcal{I}/\mathcal{I}^2 \to i^\ast\Omega_{X/k} \to \Omega_{Y/k} \to 0 $$ {#eq:smo-conormal-exact}
dizisi tamdır ve
$$ \omega_Y \cong i^\ast(\omega_X \otimes \mathcal{I}^\vee) . $$ {#eq:smo-adjunction}
:::

::: proof
$y \in Y$ olsun ve $f$, $y$'nin yakınında $\mathcal{I}$'yı üretsin. @thm:smo-regular ve @thm:rlr-domain gereğince $\mathcal{O}_{X,y}$ halkası bir tamlık bölgesidir. Demek ki $\dim\mathcal{O}_{Y,y} = \dim\mathcal{O}_{X,y} - 1$'dir (A7, @prop:hsam-hypersurface). $X$ ve $Y$ için @thm:smo-regular gereğince $Y$'nin $y$'deki göreli boyutu $d - 1$'dir.

@prop:smo-sheaf-rules gereğince dizi, belki solda olmak dışında, tamdır. $\mathcal{I}/\mathcal{I}^2 = i^\ast\mathcal{I}$ demeti $y$'nin yakınında, $f$ tabanıyla, rankı $1$ olan bir serbest demettir. $y$'deki liflerde boyutlar $1$, $d$ ve $d - 1$'dir. Demek ki $df$, $i^\ast\Omega_{X/k}$'nin lifinde $0$ değildir. $g_2, \dots, g_d \in \mathcal{O}_{X,y}$'yi, $dg_2, \dots, dg_d$, $\Omega_{Y/k} \otimes \kappa(y)$'nin bir tabanı olacak biçimde seçin. O zaman Nakayama lemması gereğince $df, dg_2, \dots, dg_d$, rankı $d$ olan $(i^\ast\Omega_{X/k})_y$ serbest modülünü üretir. Demek ki bir tabandırlar (A6, @prop:talg-surjective-injective). Bu yüzden $f \mapsto df$, $\mathcal{O}_{Y,y} \cdot f$ üzerinde birebirdir.

@lem:smo-det gereğince $i^\ast\omega_X \cong i^\ast\mathcal{I} \otimes \omega_Y$'dir. $i^\ast\mathcal{I}$'nın dualiyle tensör çarpımı @eq:smo-adjunction izomorfizmasını verir.
:::

@eq:smo-adjunction izomorfizması **şemalar için adjunksiyon formülü**dür (adjunction formula for schemes). $Y$'nin pürüzsüz olduğu varsayımı gereklidir. $Y$, $k$ üzerinde pürüzsüz değilse $df$ bir noktada lifte $0$'dır ve $\Omega_{Y/k}$ rankı $d - 1$ olan bir yerel serbest demet değildir. $X$ bir tamlık şeması ise Bölüm 9'un gösterimiyle (@def:lbd-cartier) $\mathcal{I}^\vee = \mathcal{O}_X(Y)$'dir ve formül, bölen sınıfları için, $K_Y = (K_X + Y)|_Y$ olarak okunur.

::: corollary cor:smo-hypersurface (Hiperyüzeyler) {lean="none: the statement uses the canonical sheaf, which this library has not stated yet"}
$n \ge 2$, $k$ bir cisim ve $F \in k[x_0, \dots, x_n]$, derecesi $d \ge 1$ olan sıfırdan farklı bir form olsun. $Y = V_+(F) \subset \mathbb{P}^n_k$'nin $k$ üzerinde pürüzsüz olduğunu varsayın. O zaman $\omega_Y \cong \mathcal{O}(d - n - 1)|_Y$'dir.
:::

::: proof
$F$ ile çarpma, $\mathcal{O}(-d)$'den $Y$'nin $\mathcal{I}$ ideali üzerine bir izomorfizmadır. Demek ki $\mathcal{I}^\vee \cong \mathcal{O}(d)$'dir. Şimdi @eq:smo-canonical-projective ve @thm:smo-adjunction ifadelerini kullanın.
:::

$Y$ ne zaman $k$ üzerinde pürüzsüzdür? $U_i$ üzerinde denklemi, $x_j/x_i$'lerin bir polinomu olan $f = F/x_i^d$'dir. @thm:smo-regular gereğince $Y$, ancak ve ancak $j \neq i$ olan $\partial F/\partial x_j$'lerden biri $y$'de $0$ değilse $y \in U_i$'de pürüzsüzdür. $\sum x_j\,\partial F/\partial x_j = d \cdot F$ Euler formülü gereğince bu şununla aynıdır: $y$'de $n + 1$ türevin en az biri sıfır değildir.

::: example ex:smo-hypersurfaces (Eğriler ve yüzeyler)
1. *Düzlem eğrileri.* Pürüzsüz bir kübik için $\omega_Y \cong \mathcal{O}_Y$'dir. @ex:smo-cubic-coordinates örneğinin kübiği için bunu afin parça üzerinde gördük: $dx/2y$, $\Omega$'nın bir tabanıdır. Derecesi $d$ olan pürüzsüz bir eğri için $\mathcal{O}(d - 3)|_Y$'yi elde ederiz. Bu, G7, @thm:cdiv-plane-genus teoremidir.
2. *Bir kuartik yüzey.* $k$'nin karakteristiği $2$'den farklı ve $F = x_0^4 + x_1^4 + x_2^4 + x_3^4$ olsun. $4x_i^3$ türevlerinin $\mathbb{P}^3_k$'de ortak sıfırı yoktur, dolayısıyla $Y$ pürüzsüzdür. Burada $d - n - 1 = 0$ ve $\omega_Y \cong \mathcal{O}_Y$'dir. Demek ki $Y$'nin sıfırı olmayan bir $2$-formu vardır. Karakteristik $2$'de aynı $F$, $(x_0 + x_1 + x_2 + x_3)^4$'tür ve $Y$ indirgenmiş değildir.
3. *Bir kuadrik yüzey* için $\omega_Y \cong \mathcal{O}(-2)|_Y$'dir. $x_0x_3 = x_1x_2$ için bu, @exr:smo-products alıştırmasının $\Omega$'yı $\mathcal{O}(-2)$'nin iki geri çekmesinin toplamı olarak verdiği $\mathbb{P}^1 \times \mathbb{P}^1$ ile uyuşur.
:::

::: check chk:smo-canonical
1. $\mathcal{E}$ rankı $2$, $\mathcal{L}$ rankı $1$ olan yerel serbest demetler olsun. $\det(\mathcal{E} \otimes \mathcal{L}) \cong \det\mathcal{E} \otimes \mathcal{L}^{\otimes 2}$ olduğunu gösterin.
2. $\mathbb{P}^4_k$'de derecesi $d$ olan pürüzsüz bir hiperyüzeyin kanonik demeti hangi $d$'ler için aşikârdır?
3. $\mathbb{P}^2_k$'deki bir $Y$ doğrusu için $\omega_Y$'yi sonuçla hesaplayın ve $\mathbb{P}^1_k$ ile karşılaştırın.
4. $x_0^3 + x_1^3 + x_2^3 = 0$; $\mathbb{F}_2$, $\mathbb{F}_3$ ve $\mathbb{F}_5$ üzerinde pürüzsüz müdür?
:::
