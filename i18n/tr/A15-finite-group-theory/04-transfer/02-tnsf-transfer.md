---
title: Transfer
source: content/A15-finite-group-theory/04-transfer/02-tnsf-transfer.md
source_hash: "fc5b385f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$H$, $G$'nin bir alt grubu olsun. $G$'nin her elemanının yerine yan kümesinin bir temsilcisini koyarsak $H$'de bir hata yaparız. Transfer bu hataların çarpımıdır. Tek bir yan küme, $H$'nin bir seçime bağlı olan bir elemanını verir, ama bütün yan kümeler üzerinden seçimler birbirini götürür. Bunun için hataların birbiriyle değişmeli olması gerekir, bu yüzden değişmeli $H/H'$ grubunda hesap yaparız.

Bu kısımda $G$ sonsuz olabilir. Yalnızca $H$'nin indeksi sonlu olmak zorundadır.

## Tanım

$H$, $G$'nin sonlu $n$ indeksli bir alt grubu ve $t_1, \dots, t_n$, sol yan kümelerin temsilcileri olsun; böylece $G$, $t_1H, \dots, t_nH$ kümelerinin ayrık birleşimidir. $g \in G$ için $g$ ile soldan çarpma yan kümeleri permüte eder. Demek ki $\{1, \dots, n\}$'nin bir $\sigma_g$ permütasyonu ve şunu sağlayan $h_i(g) \in H$ elemanları vardır:
$$
gt_i = t_{\sigma_g(i)}\,h_i(g) , \qquad 1 \le i \le n .
$$ {#eq:tnsf-correction}
@fig:tnsf-definition bu eşitlikteki elemanları gösterir.

::: figure fig:tnsf-definition {fig=a15-tnsf-definition width=0.95}
$H$'nin üç yan kümesi ve onları bir devirle hareket ettiren bir $g$ elemanı. Sağdaki kesikli kutu yine birinci yan kümedir. Dolu nokta bir $t_i$ temsilcisi, içi boş nokta $gt_i$'dir. İçi boş nokta doğru yan kümededir, ama temsilcinin üzerinde değildir. Düşey ok, $h_i(g)$ düzeltmesiyle sağdan çarpmadır.
:::

::: definition def:tnsf-transfer (Transfer) {lean="none: MonoidHom.transfer in Mathlib is the transfer followed by a homomorphism from the subgroup to a commutative group"}
$H$, $G$'nin sonlu $n$ indeksli bir alt grubu olsun. $G$'den $H/H'$'ye **transfer homomorfizması** (transfer homomorphism) şu dönüşümdür:
$$
V_{G \to H} : G \to H/H', \qquad V_{G \to H}(g) = \prod_{i=1}^n h_i(g)\,H' ,
$$ {#eq:tnsf-transfer}
burada $h_i(g)$, @eq:tnsf-correction eşitliğindeki elemanlardır.
:::

$V$ harfi Almanca Verlagerung sözcüğünden gelir. $H/H'$ değişmeli olduğundan çarpanların sırası önemli değildir. $H$ değişmeliyse $V_{G \to H}(g)$'yi $H$'nin bir elemanı olarak yazarız. Tanımdaki ad zaten iki iddia içerir ve şimdi bunları ispatlıyoruz.

::: theorem thm:tnsf-homomorphism (Transfer bir homomorfizmadır) {lean="none: MonoidHom.transfer in Mathlib is defined as a homomorphism and contains the statement"}
$H$, $G$'nin sonlu indeksli bir alt grubu olsun. $V_{G \to H}$ dönüşümü $t_1, \dots, t_n$ temsilcilerine bağlı değildir ve bir homomorfizmadır.
:::

::: proof
*Homomorfizma.* Temsilcileri sabitleyin ve $g, g' \in G$ olsun. $i' = \sigma_{g'}(i)$ alın. O zaman
$$
gg't_i = g\,t_{i'}\,h_i(g') = t_{\sigma_g(i')}\,h_{i'}(g)\,h_i(g') .
$$
Demek ki $gg'$'nin $i$'deki düzeltmesi $h_i(gg') = h_{\sigma_{g'}(i)}(g)\,h_i(g')$'dir. $H/H'$'de bütün $i$'ler üzerinden çarpımı alın. $i$, $1, \dots, n$ değerlerini dolaşırken $\sigma_{g'}(i)$ de dolaşır. Demek ki birinci çarpanlar $V_{G \to H}(g)$'yi, ikinci çarpanlar $V_{G \to H}(g')$'yi verir.

*Bağımsızlık.* Aynı yan kümelerin başka temsilcileri, $k_i \in H$ olmak üzere $t_i' = t_ik_i$'dir. $\sigma = \sigma_g$ permütasyonu iki seçim için de aynıdır, çünkü yalnızca yan kümelere bağlıdır. Şunu hesaplarız:
$$
gt_i' = gt_ik_i = t_{\sigma(i)}\,h_i(g)\,k_i = t_{\sigma(i)}' \, k_{\sigma(i)}^{-1}h_i(g)k_i .
$$
Yeni düzeltmeler $k_{\sigma(i)}^{-1}h_i(g)k_i$'dir. Değişmeli $H/H'$ grubunda bunların çarpımı, $h_i(g)$'lerin çarpımının bütün $k_i$'lerle çarpılıp bütün $k_{\sigma(i)}$'lere bölünmüşüdür. Son iki çarpım eşittir, çünkü $\sigma$ bir permütasyondur.
:::

$G$'den değişmeli bir gruba bir homomorfizma $G'$ üzerinde aşikârdır (@prop:hom-abelianization). Demek ki transfer yalnızca değişmeli $G/G'$ grubu hakkında bilgi verir. $G = G'$ ise her zaman aşikârdır. Bunu öbür yönde kullanacağız: transfer aşikâr değilse $G' \ne G$ olur.

## Devirlerle formül

Tanım $n$ düzeltme gerektirir. Sık sık, temsilcilerin daha iyi bir seçimi bunların neredeyse hepsini 1'e eşit yapar.

::: lemma lem:tnsf-evaluation (Transferin hesaplanması) {lean="none: Mathlib has the formula as MonoidHom.transfer_eq_prod_quotient_orbitRel_zpowers_quot, in terms of orbits"}
$H$, $G$'nin sonlu $n$ indeksli bir alt grubu ve $g \in G$ olsun. $r_1, \dots, r_k$, $g$'nin $H$'nin yan kümeleri üzerindeki devirlerinin uzunlukları olsun ve $j$ numaralı devirde bir $s_jH$ yan kümesi seçin. O zaman $r_1 + \dots + r_k = n$ olur, her $s_j^{-1}g^{r_j}s_j$ elemanı $H$'dedir ve
$$
V_{G \to H}(g) = \prod_{j=1}^k s_j^{-1}g^{r_j}s_j\,H' .
$$ {#eq:tnsf-evaluation}
:::

::: proof
$j$ numaralı devir, birbirinden farklı $s_jH, gs_jH, \dots, g^{r_j - 1}s_jH$ yan kümelerinden oluşur ve $g^{r_j}s_jH = s_jH$'dir. Son eşitlik $s_j^{-1}g^{r_j}s_j \in H$ olduğunu söyler. Devirler her yan kümeyi bir kez içerir, dolayısıyla $r_j$'lerin toplamı $n$'dir.

@thm:tnsf-homomorphism gereğince temsilciler olarak $0 \le e < r_j$ olan $g^es_j$ elemanlarını alabiliriz. $e < r_j - 1$ için $g \cdot g^es_j$ çarpımı yine bir temsilcidir ve düzeltme 1'dir. $e = r_j - 1$ için
$$
g \cdot g^{r_j - 1}s_j = g^{r_j}s_j = s_j \cdot s_j^{-1}g^{r_j}s_j ,
$$
olur ve düzeltme $s_j^{-1}g^{r_j}s_j$'dir, bkz. @fig:tnsf-cycles.
:::

::: figure fig:tnsf-cycles {fig=a15-tnsf-cycles width=0.8}
$g$'nin $H$'nin yan kümeleri üzerindeki, uzunluğu 5 olan bir devri. Temsilciler $s, gs, \dots, g^4s$'dir. Dört adım düzeltme gerektirmez. Son adım $sH$ yan kümesinde, $g^5s = s \cdot s^{-1}g^5s$ elemanında biter.
:::

::: example ex:tnsf-s3 ($S_3$'ten mertebesi 2 olan bir alt gruba)
$G = S_3$ ve $H = \langle (1\ 2) \rangle$ olsun. Önce $g = (1\ 2\ 3)$ için tanımı kullanıyoruz. $t_1 = 1$, $t_2 = (1\ 3)$ ve $t_3 = (2\ 3)$ alın. Çarpımlar şunlardır:
$$
gt_1 = t_2\,(1\ 2), \qquad gt_2 = t_3, \qquad gt_3 = t_1\,(1\ 2) .
$$
Demek ki düzeltmeler $(1\ 2)$, $1$ ve $(1\ 2)$'dir ve $V_{G \to H}(g) = 1$ olur.

@lem:tnsf-evaluation ile yapılacak iş daha azdır. $H$, 3'ün sabitleyeni olduğundan $tH$ yan kümesi $t(3)$ noktasına karşılık gelir. Demek ki $g$'nin yan kümeler üzerindeki devirleri, $\{1, 2, 3\}$ üzerindeki devirleridir.

| $g$ | noktalar üzerindeki devirler | $s_j^{-1}g^{r_j}s_j$ çarpanları | $V_{G \to H}(g)$ |
| --- | --- | --- | --- |
| $1$ | uzunluğu 1 olan üç devir | $1,\ 1,\ 1$ | $1$ |
| $(1\ 2\ 3)$, $(1\ 3\ 2)$ | uzunluğu 3 olan bir devir | $g^3 = 1$ | $1$ |
| $(1\ 2)$ | $\{3\}$, $\{1, 2\}$ | $(1\ 2)$, $g^2 = 1$ | $(1\ 2)$ |
| $(1\ 3)$ | $\{2\}$, $\{1, 3\}$ | $(2\ 3)(1\ 3)(2\ 3) = (1\ 2)$, $g^2 = 1$ | $(1\ 2)$ |
| $(2\ 3)$ | $\{1\}$, $\{2, 3\}$ | $(1\ 3)(2\ 3)(1\ 3) = (1\ 2)$, $g^2 = 1$ | $(1\ 2)$ |

Çekirdek $A_3$'tür. Öbür alt gruba transfer, yani $V_{S_3 \to A_3}$, aşikârdır. Bunun nedeni, $S_3/S_3'$'ün mertebesinin 2, $A_3$'ün mertebesinin 3 olmasıdır.
:::

::: example ex:tnsf-s4 ($S_4$'ten bir Sylow 2-alt grubuna)
$G = S_4$ olsun ve $P$, $(1\ 2\ 3\ 4)$ ile $(1\ 3)$'ün ürettiği, mertebesi 8 olan grup olsun. Komütatör alt grubu $P' = \{1, (1\ 3)(2\ 4)\}$'tür. $P$'nin üç yan kümesi, $\{1, 2, 3, 4\}$'ü iki çifte bölmenin üç yoluna karşılık gelir ve $P$, $\{1, 3\}, \{2, 4\}$ bölüntüsünün sabitleyenidir.

$g = (1\ 2\ 3\ 4)$ olsun. Bu eleman bu bölüntüyü sabit bırakır ve öbür ikisinin yerlerini değiştirir. Demek ki uzunluğu 1 olan, $s_1 = 1$'li bir devir ve uzunluğu 2 olan bir devir vardır. İkincisi için $P$'nin bölüntüsünü $\{1, 2\}, \{3, 4\}$'e gönderen bir $s_2$ alın. O zaman $s_2^{-1}g^2s_2 = s_2^{-1}(1\ 3)(2\ 4)s_2$, $V_4$'tedir ve $(1\ 3)(2\ 4)$ değildir. $P'$ modülünde $(1\ 2)(3\ 4)$'tür. Böylece
$$
V_{G \to P}(g) = (1\ 2\ 3\ 4)\,(1\ 2)(3\ 4)\,P' = (1\ 3)\,P' .
$$
Bu, aşikâr yan küme değildir. $G/G'$ grubunun mertebesi 2'dir, dolayısıyla transferin görüntüsü $\{P', (1\ 3)P'\}$, çekirdeği $A_4$'tür. Mertebesi 4 olan $P/P'$ bölüm grubunda transfer yalnızca bir yarıya ulaşır. Kısım 4.6 değişmeli bir $P$ için böyle kayıpları açıklar.
:::

::: check chk:tnsf-transfer
1. $V_{S_3 \to A_3}((1\ 2))$'yi doğrudan tanımdan hesaplayın.
2. $H = G$ için ve $G$ sonluyken $H = 1$ için $V_{G \to H}$ nedir?
3. $g \in G$, $H$'nin hiçbir yan kümesini sabit bırakmasın ve mertebesi bir $p$ asalı olsun. $V_{G \to H}(g)$'yi bulun.
:::
