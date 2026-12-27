---
title: "Düz ve pürüzsüz"
source: content/G13-schemes/11-flat-morphisms/05-flm-smooth.md
source_hash: "4074535b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 10'da bir morfizma, yerel olarak, tersinir bir $r \times r$ minörü olan $r$ denklemle veriliyorsa pürüzsüzdü. Böyle bir morfizmanın lifleri pürüzsüzdür, ama pürüzsüz lifler yetmiyordu: orijinin doğruya kapsamasının lifleri pürüzsüzdür. Şimdi eksik koşulun düzlük olduğunu gösteriyoruz.

## Bir fonksiyona bölmek

Bir ailenin düz olduğunu ve bir fonksiyonun liflerden birinin üzerinde sıfır bölen olmadığını varsayalım. O zaman sıfırları bu lifin yakınında yine düz bir ailedir.

::: lemma lem:flm-slicing (Düz bir aileyi dilimlemek) {lean="none: the proof is long and is left to a later pass"}
$(A, \mathfrak{m}) \to (B, \mathfrak{n})$ yerel Noether halkalarının bir yerel homomorfizması ve $M$, $A$ üzerinde düz olan sonlu üreteçli bir $B$-modülü olsun. $b \in B$, $b$ ile çarpma $M/\mathfrak{m}M$ üzerinde birebir olacak biçimde olsun. O zaman $b$ ile çarpma $M$ üzerinde birebirdir ve $M/bM$, $A$ üzerinde düzdür.
:::

::: proof
*$M$ üzerinde birebir.* $M$ düz olduğundan $\mathfrak{m}^n \to A$ kapsaması $\mathfrak{m}^n \otimes_A M \cong \mathfrak{m}^nM$'yi ve böylece şunu verir:
$$ \mathfrak{m}^nM/\mathfrak{m}^{n + 1}M \cong \mathfrak{m}^n/\mathfrak{m}^{n + 1} \otimes_{A/\mathfrak{m}} M/\mathfrak{m}M . $$
Bu, $M/\mathfrak{m}M$'nin kopyalarının bir direkt toplamıdır, dolayısıyla $b$ onun üzerinde birebirdir. $u \in M$, $bu = 0$ olacak biçimde olsun. $u \in \mathfrak{m}^nM$ ise $u \in \mathfrak{m}^{n + 1}M$'dir. Demek ki $u \in \bigcap_n \mathfrak{m}^nM \subseteq \bigcap_n \mathfrak{n}^nM$'dir. Bu kesişim @thm:acmp-krull-intersection gereğince $0$'dır.

*Bir ideal modülünde aynısı.* $I \subseteq \mathfrak{m}$ bir ideal olsun. O zaman $M/IM$, $A/I$ üzerinde düzdür (@prop:flt-base-change), $B/IB$ üzerinde sonlu üreteçlidir ve aynı $M/\mathfrak{m}M$ bölüm modülüne sahiptir. Birinci adım gereğince $b$, $M/IM$ üzerinde birebirdir.

*Düz.* İdeal ölçütünü kullanıyoruz (@thm:flt-ideal-criterion). $I \subseteq \mathfrak{m}$ bir ideal ve $z \in I \otimes_A M/bM$, $M/bM$'deki görüntüsü $0$ olan bir eleman olsun. $z$'yi $w \in I \otimes_A M$'ye kaldırın. $w$'nin $M$'deki görüntüsü $IM$'dedir ve bir $u \in M$ için $bu$'dur. İkinci adım gereğince $u \in IM$'dir. Demek ki $u$, bir $w' \in I \otimes_A M$'nin görüntüsüdür. $w$ ve $bw'$ elemanlarının $M$'deki görüntüsü aynıdır: $bu$. $M$ düz olduğundan $I \otimes_A M \to M$ birebirdir ve $w = bw'$'dür. Demek ki $z = 0$'dır.
:::

Varsayım lif üzerinedir, $M$ üzerine değildir. $A = k[t]_{(t)}$, $B = M = k[t, x]_{(t, x)}$ ve $b = tx$ için $b$ ile çarpma $M$ üzerinde birebirdir. Ama lif üzerinde $b = 0$'dır ve $M/bM$'nin burulması vardır.

## Pürüzsüz morfizmalar düzdür

::: theorem thm:flm-smooth (Pürüzsüz olmak, düz olmak ve liflerin pürüzsüz olması demektir)
$S$ bir yerel Noether şeması ve $f : X \to S$ yerel olarak sonlu tipli bir morfizma olsun. $x \in X$ ve $s = f(x)$ olsun. O zaman $f$, ancak ve ancak $f$, $x$'te düz ve $X_s$ lifi $x$'te $\kappa(s)$ cismi üzerinde pürüzsüz ise $x$'te pürüzsüzdür. Bu durumda $f$'nin ve $X_s$'nin $x$'teki göreli boyutları aynıdır.
:::

::: proof
$A$ Noether olmak üzere $S = \operatorname{Spec} A$ ve $P = A[x_1, \dots, x_n]$ ile $X = \operatorname{Spec} P/J$ olduğunu varsayabiliriz. $\mathfrak{q} \supseteq J$, $x$'in $P$'deki asalı ve $\mathfrak{p}$, $s$'nin $A$'daki asalı olsun. $P$, $A$ üzerinde serbest olduğundan $R = P_{\mathfrak{q}}$ halkası $A_{\mathfrak{p}}$ üzerinde düzdür. $\bar{R} = R/\mathfrak{p}R$ halkası $\mathbb{A}^n_{\kappa(s)}$'nin $x$'teki yerel halkasıdır ve düzenlidir (@prop:rlr-polynomial). $g \in R$'nin görüntüsü için $\bar{g} \in \bar{R}$ yazıyoruz.

*Bir denklemler dizisi.* $f_1, \dots, f_r \in \mathfrak{q}$, $(\partial f_i/\partial x_j)$'nin bir $r \times r$ minörü $\kappa(x)$'te $0$ olmayacak biçimde olsun. $R/(f_1, \dots, f_r)R$'nin $A_{\mathfrak{p}}$ üzerinde düz olduğunu öne sürüyoruz. @thm:smo-regular teoreminin ispatındaki gibi, $x$'teki türevlerin vektörleri yalnızca $\bar{f}_i$'lerin $\bar{\mathfrak{m}}/\bar{\mathfrak{m}}^2$'deki sınıflarına bağlıdır; burada $\bar{\mathfrak{m}}$, $\bar{R}$'nin maksimal idealidir. Demek ki bu sınıflar doğrusal bağımsızdır. @prop:rlr-quotient gereğince her $\bar{R}/(\bar{f}_1, \dots, \bar{f}_i)$ halkası düzenlidir, dolayısıyla bir tamlık bölgesidir (@thm:rlr-domain) ve $\bar{f}_{i + 1}$ onda $0$ değildir. @lem:flm-slicing lemmasını $r$ kez uyguluyoruz. $i + 1$ numaralı adımda $R$ halkasını, $R/(f_1, \dots, f_i)R$ modülünü ve $f_{i + 1}$ elemanını alıyoruz.

*Pürüzsüzlük düzlüğü gerektirir.* $f$, $x$'te pürüzsüz olsun. $X$ ve $S$'yi küçülttükten sonra bir standart biçim elde ederiz: $x$'te $0$ olmayan bir $r \times r$ minörle $J = (f_1, \dots, f_r)$. İddia gereğince $\mathcal{O}_{X,x} = R/JR$, $A_{\mathfrak{p}}$ üzerinde düzdür. Lif, @prop:smo-permanence gereğince, aynı $n - r$ göreli boyutuyla pürüzsüzdür.

*Karşıtı.* $f$, $x$'te düz ve $X_s$, $x$'te pürüzsüz olsun. @thm:smo-regular teoreminin life uygulanan ispatı gereğince öyle $f_1, \dots, f_r \in J$ vardır ki türevlerin bir $r \times r$ minörü $x$'te $0$ değildir ve
$$ J\bar{R} = (\bar{f}_1, \dots, \bar{f}_r) . $$ {#eq:flm-fibre-equations}
Burada $n - r$, $X_s$'nin $x$'teki göreli boyutudur. $JR = (f_1, \dots, f_r)R$ olduğunu gösteriyoruz. $R' = R/(f_1, \dots, f_r)R$ ve $J' = JR/(f_1, \dots, f_r)R$ olsun. Demek ki $R'/J' = \mathcal{O}_{X,x}$, $A_{\mathfrak{p}}$ üzerinde düzdür. @eq:flm-fibre-equations gereğince $J' \subseteq \mathfrak{p}R'$'dür.

$J' = \mathfrak{p}J'$ olduğunu öne sürüyoruz. $p_i \in \mathfrak{p}A_{\mathfrak{p}}$ ve $u_i \in R'$ olmak üzere $g = \sum_i p_iu_i \in J'$ olsun. O zaman $R'/J'$'de $\sum_i p_iu_i = 0$'dır. Bu bağıntı aşikârdır (@thm:flt-equational): öyle $a_{ij} \in A_{\mathfrak{p}}$ ve $v_j \in R'$ vardır ki bütün $j$'ler için $\sum_i p_ia_{ij} = 0$ ve $u_i - \sum_j a_{ij}v_j \in J'$'dür. Demek ki
$$ g = \sum_i p_i\Bigl( u_i - \sum_j a_{ij}v_j \Bigr) \in \mathfrak{p}J' . $$

$J'$ ideali $R'$ yerel halkası üzerinde sonlu üreteçlidir ve $\mathfrak{p}R'$ maksimal idealin içindedir. Demek ki Nakayama lemması gereğince $J' = 0$'dır. $J$ sonlu üreteçli olduğundan, tek bir $h \in P \setminus \mathfrak{q}$ elemanını tersinir yaptıktan sonra $J$ ve $(f_1, \dots, f_r)$ aynıdır. Demek ki $x$'in yakınında $X$ şeması $\operatorname{Spec} P/(f_1, \dots, f_r)$'nin bir açık alt şemasıdır ve $f$, @lem:smo-minor gereğince, $n - r$ göreli boyutuyla $x$'te pürüzsüzdür.
:::

::: lean thm:flm-smooth
:::

Noether olmayan bir taban için teorem, yerel olarak sonlu sunumlu morfizmalar için geçerlidir [@grothendieck1967, Théorème 17.5.1].

Göreli boyut $0$ için teorem, birçok kitaptaki étale morfizma tanımını verir: $S$ ve $f$ yukarıdaki gibi olmak üzere, $f$, $x$'te ancak ve ancak düz ve dallanmamış ise étale'dir. Gerçekten, $\Omega_{X/S} \otimes \kappa(x)$ yalnızca life bağlıdır ve bir cisim üzerinde dallanmamış ile étale aynı şeydir (@prop:smo-unramified).

::: example ex:flm-smooth (İki koşul da gereklidir)
1. $xy = t$ ailesi $t$-doğrusu üzerinde düzdür. $0$ üzerindeki lif dışında bütün lifler pürüzsüzdür; bu lif orijinde pürüzsüz değildir. Demek ki $(x, y) \mapsto xy$ tam olarak orijinin dışında pürüzsüzdür (@exr:smo-product-map ile karşılaştırın).
2. Orijinin $\mathbb{A}^1_k$'ye kapsamasının lifleri pürüzsüzdür. Kapsama düz değildir, çünkü $k = k[t]/(t)$ burulma modülüdür.
:::

## Sonuçlar

::: corollary cor:flm-smooth-locus (Liflerin pürüzsüz olduğu yer) {lean="none: this library has not stated the parts on the smooth locus yet"}
$S$ yerel Noether ve $f : X \to S$ yerel olarak sonlu tipli olsun.

1. $f$ pürüzsüz ise $f$ düzdür ve açıktır.
2. $f$ düz ise $X_{f(x)}$, $x$'te pürüzsüz olacak biçimdeki bütün $x \in X$'lerin kümesi $X$'te açıktır.
3. $S$, jenerik noktası $\eta$ olan bir Noether tamlık şeması, $f$ sonlu tipli ve $X_\eta$, $\kappa(\eta)$ üzerinde pürüzsüz olsun. O zaman, $X_V \to V$ pürüzsüz olacak biçimde, boş olmayan bir $V \subseteq S$ açık kümesi vardır.
:::

::: proof
1. Bu, teorem ile @thm:flm-open teoremidir.
2. Teorem gereğince bu, $f$'nin pürüzsüz olduğu noktaların kümesidir ve bu küme tanım gereğince açıktır.
3. $S$'nin $\eta$'daki yerel halkası bir cisimdir. Demek ki $f$, $X_\eta$'nın her noktasında düzdür ve teorem gereğince orada pürüzsüzdür. $f$'nin pürüzsüz olmadığı noktaların $Z$ kümesi kapalıdır ve $X_\eta$ ile kesişmez. @cor:mph-generic-image sonucunun 2. maddesini $Z \to S$'ye uygularız ve $Z \cap f^{-1}(V) = \varnothing$ olan $V$'yi elde ederiz.
:::

Madde 3, @prop:mph-spreading önermesindeki gibi, yaymanın bir örneğidir: jenerik lifin bir özelliği bir açık küme üzerinde geçerlidir. $\mathbb{Q}$ üzerinde, tam sayı katsayılı denklemleri olan pürüzsüz bir eğri için, sonlu sayıda asal dışında bütün $p$ asalları için $p$ üzerindeki lifin pürüzsüz olduğunu söyler. Bölüm 10 bu asalları düzlem eğrileri için hesapladı (@alg:smo-bad-primes).

::: check chk:flm-smooth
1. $A = k[t]_{(t)}$ ve $B = k[t, x]_{(t, x)}$ olsun. @lem:flm-slicing, $b = x$, $b = x - t$, $b = t$'den hangileri için $M = B$'ye uygulanır?
2. $\operatorname{Spec}\mathbb{Z}[i] \to \operatorname{Spec}\mathbb{Z}$ düz müdür? Hangi noktalarda pürüzsüzdür?
3. Karşıtın ispatı $f$'nin $x$'te düz olduğunu nerede kullanır? Doğrudaki orijin için ne ters gider?
4. $f$, $\mathbb{A}^1_k$ üzerinde düz ve sonlu tipli olsun ve $0$ üzerindeki lif pürüzsüz olsun. $0$'ın yakınındaki lifler pürüzsüz olmak zorunda mıdır? $\operatorname{Spec} k[t, x]/(x(tx - 1)^2)$'yi deneyin.
:::
