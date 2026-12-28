---
title: Küreler, simitler ve Betti sayıları
source: content/G4-manifolds/10-de-rham/04-drc-spheres-tori.md
source_hash: "4df620bf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 9, $S^2$'nin alan formunun kapalı olduğunu ve tam olmadığını gösterdi, çünkü integrali $4\pi$'dir. Demek ki $H^2(S^2) \ne 0$. Mayer-Vietoris dizisi şimdi, boyut üzerinden tümevarımla, her küre için cevabın tamamını verir.

## Küreler

::: theorem thm:drc-spheres (Kürelerin kohomolojisi) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
$n \ge 1$ olsun. O zaman $k = 0$ ve $k = n$ için $H^k(S^n) \cong \mathbb{R}$ ve diğer bütün $k$ değerleri için $H^k(S^n) = 0$ olur. $S^n$'nin hacim formunun sınıfı $H^n(S^n)$ grubunu gerer.
:::

::: proof
$n = 1$ durumu @prop:drc-circle önermesidir. $n \ge 2$ olsun ve sonucun $S^{n-1}$ için doğru olduğunu kabul edelim. $U = S^n \setminus \{N\}$ ve $V = S^n \setminus \{S\}$ olsun; yani küreden kuzey kutbu ve güney kutbu çıkarılmıştır. Stereografik izdüşümler $U$ ve $V$'yi $\mathbb{R}^n$ üzerine taşıyan difeomorfizmalardır ve $U \cap V$'yi $\mathbb{R}^n \setminus \{0\}$ üzerine taşırlar. Bu yüzden $U$ ve $V$'nin kohomolojisi $0$ derecesinde $\mathbb{R}$, daha yüksek derecelerde $0$'dır (@thm:drc-poincare-lemma) ve @eq:drc-punctured gereğince $H^k(U \cap V) \cong H^k(S^{n-1})$ olur.

1. $k \ge 1$ için, @eq:drc-mayer-vietoris dizisinin $H^k(U) \oplus H^k(V) \to H^k(U \cap V) \to H^{k+1}(S^n) \to H^{k+1}(U) \oplus H^{k+1}(V)$ kısmının iki ucunda $0$ vardır. Böylece $\delta \colon H^k(S^{n-1}) \cong H^{k+1}(S^n)$ olur. Tümevarım varsayımı gereğince bu, $H^n(S^n) \cong \mathbb{R}$ ve $1 \le k \le n - 2$ için $H^{k+1}(S^n) = 0$ sonucunu verir.
2. $0$ derecesinde dizi $0 \to H^0(S^n) \to \mathbb{R}^2 \to H^0(U \cap V) \to H^1(S^n) \to 0$ biçimindedir. Burada $U \cap V$ bağlantılıdır ve $H^0(U \cap V) \cong \mathbb{R}$ olur. $\beta^*(a, b) = b - a$ dönüşümü örtendir, bu yüzden $H^1(S^n) = 0$ ve $H^0(S^n) \cong \mathbb{R}$ olur.
3. $n$ derecesinin üstünde bütün gruplar $0$'dır. Hacim formunun integrali pozitiftir, bu yüzden tam değildir (@prop:stk-exact-zero) ve sınıfı $H^n(S^n)$ doğrusunu gerer.
:::

@fig:drc-staircase, $n = 2$ durumunu çizer. Hemen iki sonuç çıkar. Birincisi, @eq:drc-punctured gereğince $n \ge 2$ için $H^{n-1}(\mathbb{R}^n \setminus \{0\}) \cong \mathbb{R}$ olur. İkincisi, $m \ne n$ ise $S^m$ ve $S^n$ küreleri homotopi denk değildir, çünkü de Rham grupları farklıdır. @eq:drc-punctured gereğince aynısı $\mathbb{R}^m \setminus \{0\}$ ve $\mathbb{R}^n \setminus \{0\}$ için de geçerlidir. Bir difeomorfizmanın türevi, $\mathbb{R}^m$ ve $\mathbb{R}^n$'nin difeomorf olmadığını zaten gösterir, ama homotopi denkliği daha zayıf bir bağıntıdır.

## Simit

$T^2 = S^1 \times S^1$ simidinin, $2\pi$'nin katları farkıyla tanımlı $\theta$ ve $\varphi$ açı koordinatları vardır. $d\theta$ ve $d\varphi$ formları $T^2$ üzerinde kapalı $1$-formlardır ve $d\theta \wedge d\varphi$ bir $2$-formdur. $t \in [0, 2\pi]$ için $a$, $t \mapsto (t, 0)$ döngüsü ve $b$, $t \mapsto (0, t)$ döngüsü olsun; bunlar @fig:drc-opening içindeki iki döngüdür.

::: proposition prop:drc-torus (Simit) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
$H^0(T^2) \cong \mathbb{R}$. $H^1(T^2) \cong \mathbb{R}^2$ olur, $[d\theta], [d\varphi]$ sınıfları bir tabandır ve kapalı bir $1$-form $\omega$'nın sınıfı $\frac{1}{2\pi} \big( \int_a \omega \big) [d\theta] + \frac{1}{2\pi} \big( \int_b \omega \big) [d\varphi]$ olur. $H^2(T^2) \cong \mathbb{R}$ olur ve bu grup $[d\theta \wedge d\varphi]$ tarafından gerilir.
:::

::: proof
1. Simit bağlantılıdır. $\omega$ kapalı bir $1$-form olsun ve $\omega' = \omega - \frac{1}{2\pi} (\int_a \omega) d\theta - \frac{1}{2\pi} (\int_b \omega) d\varphi$ olsun. O zaman $\omega'$ kapalıdır ve $\int_a \omega' = \int_b \omega' = 0$ olur. $P \colon \mathbb{R}^2 \to T^2$, açılarda $P(s, t) = (s, t)$ ile verilen örtü dönüşümü olsun. @thm:drc-poincare-lemma gereğince, $\mathbb{R}^2$ üzerinde bir $f$ fonksiyonu için $P^*\omega' = df$ olur ve @eq:drc-ray-primitive gereğince $f(s, t) = \int_\gamma \omega'$ olur; burada $\gamma$, $(0, 0)$'dan $(s, t)$'ye giden bir yoldur.
2. $g(s, t) = f(s + 2\pi, t) - f(s, t)$ fonksiyonunda $dg = 0$ olur, yani $g$ sabittir. $(0, 0)$'daki değeri $\int_a \omega' = 0$'dır. Aynı biçimde $f(s, t + 2\pi) = f(s, t)$ olur. Böylece $f$, $T^2$ üzerindeki bir $\bar{f}$ fonksiyonunun geri çekmesidir ve $P^*(d\bar{f}) = P^*\omega'$ olur. $P$ bir yerel difeomorfizma olduğundan $d\bar{f} = \omega'$ olur. Bu, $[\omega]$ için formülü ispatlar; yani $[d\theta]$ ve $[d\varphi]$, $H^1(T^2)$'yi gerer.
3. Bunlar bağımsızdır, çünkü $\int_a d\theta = 2\pi$, $\int_b d\theta = 0$, $\int_a d\varphi = 0$, $\int_b d\varphi = 2\pi$ ve kapalı bir formun bir döngü üzerindeki integrali yalnızca sınıfına bağlıdır.
4. $H^2$ için simidi $\theta = 0$ ve $\theta = \pi$ çemberleri boyunca kesin. $U$ ve $V$, simitten sırasıyla birinci ve ikinci çemberin çıkarılmasıyla elde edilen kümeler olsun. Her biri bir silindirdir, $(\text{aralık}) \times S^1$, ve $S^1$'e homotopi denktir; $U \cap V$ ise böyle iki silindirdir. @eq:drc-mayer-vietoris dizisinin sonu $H^1(U) \oplus H^1(V) \to H^1(U \cap V) \to H^2(T^2) \to 0$ biçimindedir, yani $\mathbb{R}^2 \to \mathbb{R}^2 \to H^2(T^2) \to 0$. Her $H^1$, $d\varphi$ sınıfı tarafından gerilir ve birinci dönüşüm $(a, b) \mapsto (b - a, b - a)$ olup rankı $1$'dir. Böylece $H^2(T^2) \cong \mathbb{R}$ olur. $d\theta \wedge d\varphi$ formunun integrali $4\pi^2 \ne 0$'dır, bu yüzden sınıfı $H^2(T^2)$ grubunu gerer.
:::

@eq:drc-wedge halka yapısı burada görülür: $[d\theta] \wedge [d\varphi]$, $H^2(T^2)$'yi gerer, $[d\theta] \wedge [d\theta] = 0$ olur. @exr:drc-torus-mv alıştırması $H^1(T^2)$ grubunu aynı örtüden hesaplar.

Aynı örüntü genel olarak çarpımlar için de geçerlidir. $M$ ve $N$'nin sonlu iyi örtüleri varsa (@def:drc-good-cover, @sec:drc-de-rham-theorem kısmında tanımlanmıştır), şu Künneth formülü geçerlidir:
$$ H^k(M \times N) \cong \bigoplus_{i + j = k} H^i(M) \otimes H^j(N) $$ {#eq:drc-kunneth}
İzomorfizma $[\omega] \otimes [\eta] \mapsto [\pi_M^*\omega \wedge \pi_N^*\eta]$ ile verilir. Bunu burada ispatlamıyoruz [@bott1982, Kısım 5]. $T^n = (S^1)^n$ simidi için formül $\dim H^k(T^n) = \binom{n}{k}$ verir; taban, $i_1 < \dots < i_k$ için $[d\theta^{i_1} \wedge \dots \wedge d\theta^{i_k}]$ sınıflarıdır.

## Betti sayıları

::: definition def:drc-betti-number (Betti sayısı) {lean="none: the definition uses de Rham cohomology, which Mathlib does not have"}
$M$ bir manifold olsun. $H^k(M)$'nin boyutu sonluysa $b_k(M) = \dim H^k(M)$ sayısına **Betti sayısı** (Betti number) denir. Bütün Betti sayıları sonluysa, $n$ boyutlu bir $M$ manifoldu için şu sayıya **manifoldun Euler karakteristiği** (Euler characteristic of a manifold) denir:
$$ \chi(M) = \sum_{k=0}^n (-1)^k b_k(M) . $$ {#eq:drc-euler-characteristic}
:::

Şimdiye kadar: $b_0$ bileşenleri sayar, $\chi(S^n) = 1 + (-1)^n$ ve $\chi(T^2) = 1 - 2 + 1 = 0$ olur. $g$ cinsli kapalı $\Sigma_g$ yüzeyi bağlantılı ve yönlendirilebilirdir; Betti sayılarını @ex:drc-genus örneği hesaplar.

::: example ex:drc-genus ($g$ cinsli yüzey)
$S$, $H^2(S) \cong \mathbb{R}$ olan kompakt, bağlantılı, yönlendirilmiş bir yüzey olsun. $D$, $S$ içinde açık bir disk olsun ve $S^\circ$, $S$'den $D$ içindeki daha küçük bir kapalı diskin çıkarılmasıyla elde edilen küme olsun. O zaman $S = S^\circ \cup D$ olur ve $A = S^\circ \cap D$ bir dairesel halkadır; $H^1(A)$, $\sigma = d\theta / 2\pi$ olmak üzere $[\sigma]$ tarafından gerilir.

1. Üç küme de bağlantılıdır, bu yüzden @eq:drc-mayer-vietoris dizisinde ilk $\delta$ sıfırdır. $H^1(D) = H^2(D) = H^2(A) = 0$ olduğundan dizi $0 \to H^1(S) \to H^1(S^\circ) \to H^1(A) \xrightarrow{\delta} H^2(S) \to H^2(S^\circ) \to 0$ biçiminde sürer.
2. @eq:drc-connecting gereğince $\delta[\sigma]$, $d\rho \wedge \sigma$ formunun sınıfıdır; burada $\rho$, yarıçapın $A$ boyunca $0$'dan $1$'e yükselen bir fonksiyonudur. İntegrali $\pm 1$'dir, bu yüzden $\delta \ne 0$ olur (@prop:stk-exact-zero).
3. Böylece $\delta$, $H^2(S)$ üzerine bir izomorfizmadır. Demek ki $H^1(S^\circ) \to H^1(A)$ dönüşümü $0$'dır, $H^1(S^\circ) \cong H^1(S)$ ve $H^2(S^\circ) = 0$ olur.

Şimdi $g \ge 1$ olsun. $U = \Sigma_{g-1}^\circ$ ve $V = (T^2)^\circ$ kümelerini dairesel halkaları boyunca yapıştırın; böylece $\Sigma_g = U \cup V$ ve $U \cap V = A$ olur. Yine ilk $\delta$ sıfırdır ve dizi şöyledir:
$$ 0 \to H^1(\Sigma_g) \to H^1(U) \oplus H^1(V) \to H^1(A) \xrightarrow{\delta} H^2(\Sigma_g) \to H^2(U) \oplus H^2(V) . $$
Madde 3'ü, tümevarımla $H^2 \cong \mathbb{R}$ olan $\Sigma_{g-1}$'e ve $T^2$'ye (@prop:drc-torus) uygulayın. O zaman üçüncü dönüşüm ve son grup $0$'dır. Böylece $b_1(\Sigma_g) = b_1(\Sigma_{g-1}) + 2$ ve $H^2(\Sigma_g) \cong \mathbb{R}$ olur. $\Sigma_0 = S^2$'den (@thm:drc-spheres) başlayan tümevarım $b_1(\Sigma_g) = 2g$, $b_2(\Sigma_g) = 1$ ve $\chi(\Sigma_g) = 2 - 2g$ sonucunu verir.
:::

Bu, G3'teki değerdir (@def:ggb-euler-characteristic). İki tanımın neden aynı sonucu verdiğini @sec:drc-link-g3 açıklar. @fig:drc-betti-table, bu bölümün hesapladığı Betti sayılarını listeler. Kompakt bir manifoldda bütün Betti sayıları sonludur (@sec:drc-de-rham-theorem).

::: figure fig:drc-betti-table {fig=g4-drc-betti-table width=1.0}
Altı kompakt manifoldun $b_0, b_1, b_2, b_3$ Betti sayıları sütunlarla çizilmiş ve her birinin altında Euler karakteristiği verilmiştir: $S^1$, $S^2$, $T^2$ simidi, $2$ cinsli $\Sigma_2$ yüzeyi, $\mathbb{R}P^2$ projektif düzlemi ve $SO(3)$. $SO(3)$ grubu $\mathbb{R}P^3$'e homeomorftur. Yönlendirilebilir olanlarda sütun sırası, Poincaré dualitesinin söylediği gibi ortaya göre simetriktir. $\mathbb{R}P^2$ yönlendirilebilir değildir ve sütun sırası simetrik değildir.
:::

::: check chk:drc-spheres-tori
1. @thm:drc-spheres teoremini kullanarak orijini çıkarılmış $\mathbb{R}^3$'ün ve merkezi çıkarılmış kapalı yuvarın de Rham gruplarını bulun.
2. @eq:drc-kunneth formülünden $\chi(T^3)$ ve $\chi(S^2 \times S^2)$ değerlerini bulun.
3. $T^2$ üzerinde $\omega = \cos\theta \, d\theta + 3 \, d\varphi$ formunun kapalı olduğunu gösterin ve sınıfını $[d\theta], [d\varphi]$ tabanında yazın.
:::
