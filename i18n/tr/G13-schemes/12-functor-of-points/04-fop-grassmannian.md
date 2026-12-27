---
title: "Projektif uzaylar ve Grassmann şemaları"
source: content/G13-schemes/12-functor-of-points/04-fop-grassmannian.md
source_hash: "f092489f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir doğruyu görmenin iki yolu

Bir $T \to \mathbb{P}^n$ morfizması, izomorfizma farkıyla, $T$ üzerindeki bir $\mathcal{L}$ tersinir demeti ile onu üreten $n + 1$ kesittir (@thm:lbd-maps). Kesitler örten bir $q : \mathcal{O}_T^{n + 1} \to \mathcal{L}$ dönüşümüdür. Demek ki
$$ \mathbb{P}^n(T) = \{ \text{bölüm demetleri: } \mathcal{O}_T^{n + 1} \to \mathcal{L} \text{, burada } \mathcal{L} \text{ tersinir} \} , $$ {#eq:fop-projective-space}
ve çekirdekleri aynı olan iki bölüm demeti eşit sayılır.

Bir $K$ cismi üzerinde $(a_0 : \dots : a_n)$ noktası, $K$'ye giden $q(v) = \sum_i a_iv_i$ dönüşümünü verir. Ama bu noktayı $K^{n + 1}$'de bir doğru, $(a_0, \dots, a_n)$'den geçen doğru, olarak düşünürüz. İki bakış birbirinin dualidir. $\mathcal{L}^\vee \to \mathcal{O}_T^{n + 1}$ dual dönüşümü, $\mathcal{L}^\vee$'nin bir yerel üretecini, $s_i$ kesitlerinin $\mathcal{L}$'nin dual tabanındaki vektörüne gönderir. Demek ki $\mathcal{L}^\vee$ yerel olarak bir unimodüler vektörün gerdiği doğrudur. Bu bakışı kullanıyoruz, çünkü o zaman noktalar alt uzaylardır.

::: definition def:fop-grassmannian (Grassmann funktörü)
$0 \le r \le n$ olsun. $T$'nin, üzerlerinde $\mathcal{W}|_V$ rankı $r$ olan serbest bir demet ve serbest bir $\mathcal{W}'$ alt modülü ile $\mathcal{O}_V^n = \mathcal{W}|_V \oplus \mathcal{W}'$ olan $V$ kümelerinden oluşan bir açık örtüsü varsa, bir $\mathcal{W} \subseteq \mathcal{O}_T^n$ alt modülü *yerel olarak, rankı* $r$ *olan bir direkt toplam terimidir*. $\operatorname{Gr}(r, n)(T)$ bu alt modüllerin kümesi olsun. Bir $g : T' \to T$ morfizması $\mathcal{W}$'yi $g^\ast\mathcal{W}$'ye gönderir. Bu funktörü temsil eden $\operatorname{Gr}(r, n)$ şemasına **Grassmann şeması** (Grassmannian scheme) denir. Bu şema @thm:fop-grassmannian gereğince vardır.
:::

::: lean def:fop-grassmannian
:::

Geri çekme direkt toplam sayesinde tanımlıdır: $g^\ast\mathcal{O}_T^n = \mathcal{O}_{T'}^n$ geri çekmelerin direkt toplamıdır, dolayısıyla $g^\ast\mathcal{W}$ yine bir alt modüldür. $\mathcal{O}_T^n/\mathcal{W}$'nin rankı $n - r$ olan yerel serbest bir demet olmasını istemek yeter. O zaman bölüm dönüşümü yerel olarak parçalanır ve $\mathcal{W}$ yerel olarak bir direkt toplam terimidir, dolayısıyla o da yerel serbesttir (@prop:flt-projective). Bir $K$ cismi için $K$ değerli noktalar, G7'deki gibi (@def:grsm-variety), $K^n$'nin $r$ boyutlu alt uzaylarıdır.

::: pitfall pit:fop-submodule (Serbest bir alt modül bir nokta olmak zorunda değildir)
$W = 2\mathbb{Z} \subseteq \mathbb{Z}$ olsun. Bu, rankı $1$ olan serbest bir modüldür, ama $W/2W \to \mathbb{Z}/2$ dönüşümü $0$'dır. Demek ki alt modül $\mathbb{F}_2$ üzerinde kaybolur. Aynı biçimde $\mathbb{Z}(2, 4)$, $\operatorname{Gr}(1, 2)(\mathbb{Z})$'nin bir noktası değildir, ama $\mathbb{Z}(1, 2)$ bir noktasıdır.
:::

Yukarıdaki dualite gereğince bu anlaşmayla $\mathbb{P}^n = \operatorname{Gr}(1, n + 1)$'dir. Birçok kitap ve Mathlib, Grassmann şemasının noktaları olarak rankı $r$ olan yerel serbest bölüm demetlerini alır. Sözlük, $r$'yi $n - r$'ye çeviren $\mathcal{W} \mapsto \mathcal{O}_T^n/\mathcal{W}$'dir.

## Bütün düzlemlerin şeması

$r$ elemanlı bir $I \subseteq \{ 1, \dots, n \}$ kümesi için $\pi_I : \mathcal{O}_T^n \to \mathcal{O}_T^I$, $I$'daki koordinatlara izdüşüm olsun. $w_1, \dots, w_r$, $\mathcal{W}$'nin, $n \times r$ bir matrisin sütunları olarak yazılan bir yerel tabanı ise, $p_I(\mathcal{W})$, $I$'daki $r$ satırın determinantını gösterir. Bunlar *Plücker koordinatlarıdır*. Başka bir taban bunların hepsini aynı tersinir elemanla çarpar.

::: theorem thm:fop-grassmannian (Grassmann şeması bir şemadır) {lean="none: Mathlib has no Grassmannian as a scheme"}
$0 \le r \le n$ olsun.

1. $\operatorname{Gr}(r, n)$ funktörü $\mathbb{Z}$ üzerindeki bir şemayla temsil edilir. Bu şemanın, her $I$ için bir tane olmak üzere, $\binom{n}{r}$ tane $U_I \cong \mathbb{A}^{r(n - r)}_{\mathbb{Z}}$ kümesinden oluşan bir açık örtüsü vardır.
2. $\operatorname{Gr}(r, n)$ şeması $\operatorname{Spec}\mathbb{Z}$ üzerinde göreli boyutu $r(n - r)$ olan pürüzsüz bir şemadır ve $\operatorname{Spec}\mathbb{Z}$ üzerinde hastır.
3. $\mathcal{W} \mapsto \Lambda^r\mathcal{W}$ kuralı, $N = \binom{n}{r} - 1$ ile bir $\operatorname{Gr}(r, n) \to \mathbb{P}^N_{\mathbb{Z}}$ kapalı daldırmasıdır: *Plücker gömmesi*.
:::

::: proof
1. *Demet.* $\mathcal{O}_{T_i}^n$'nin, ortak kısımlarda uyuşan $\mathcal{W}_i$ alt modülleri, $\mathcal{O}_T^n$'nin yalnız bir alt modülünün kısıtlamalarıdır ve yerel olarak bir direkt toplam terimi olmak yerel bir koşuldur.

   *Haritalar.* $\operatorname{Gr}_I(T)$, $\pi_I|_{\mathcal{W}} : \mathcal{W} \to \mathcal{O}_T^I$ bir izomorfizma olan $\mathcal{W}$'lerin kümesi olsun. Bir yerel tabanda bu dönüşümün, determinantı $p_I(\mathcal{W})$ olan bir matrisi vardır. Demek ki tam olarak, $p_I(\mathcal{W})$'nin tersinir olduğu $T_I$ açık kümesi üzerinde bir izomorfizmadır. $g : T' \to T$ için $p_I(g^\ast\mathcal{W})$ fonksiyonu $p_I(\mathcal{W})$'nin geri çekmesidir ve ancak ve ancak $g(T') \subseteq T_I$ ise tersinirdir. Demek ki $\operatorname{Gr}_I$ bir açık alt funktördür.

   $\mathcal{W} \in \operatorname{Gr}_I(T)$ ve $I'$, $I$'nın tümleyeni olsun. $\pi_I|_{\mathcal{W}}$'nin tersi bir $u \in \mathcal{O}_T^I$'yı, $\Gamma(T, \mathcal{O}_T)$ üzerinde $(n - r) \times r$ büyüklüğünde bir $X$ matrisi için, $I$'daki koordinatları $u$ ve $I'$'deki koordinatları $Xu$ olan bir vektöre gönderir. Demek ki $\mathcal{W}$, $X$'in grafiğidir. Tersine, böyle her matrisin grafiği rankı $r$ olan serbest bir modüldür ve $\mathcal{O}_T^{I'}$ onun bir tümleyenidir. Dolayısıyla $\operatorname{Gr}_I(T) = \Gamma(T, \mathcal{O}_T)^{r(n - r)}$'dir ve $\mathbb{A}^{r(n - r)}_{\mathbb{Z}}$, $\operatorname{Gr}_I$'yı temsil eder.

   *Örtü.* $K^n$'nin $r$ boyutlu bir alt uzayının, rankı $r$ olan bir matrisi vardır, dolayısıyla $p_I$'lardan en az biri $0$ değildir. @lem:fop-field-test gereğince $\operatorname{Gr}_I$'lar örter ve @thm:fop-representable şemayı verir.
2. Haritalar afin uzaylardır, dolayısıyla şema, göreli boyutu $r(n - r)$ olan pürüzsüz bir şemadır (@def:smo-smooth). Haslık için @thm:vlc-proper teoremini kullanıyoruz. Sonlu tipli sonlu sayıda harita vardır ve $U_I \cap U_J$, $U_I$ afin şemasındaki $D(p_J)$ kümesidir, dolayısıyla kuazi kompakttır. Demek ki $\operatorname{Gr}(r, n)$ sonlu tipli ve kuazi ayrılmıştır. $R$, kesirler cismi $K$ ve değerlemesi $v$ olan bir [[valuation-ring|değerleme halkası]] ve $W_K \subseteq K^n$, $r$ boyutlu bir alt uzay olsun. $K$ üzerinde $W_K$'yi geren yalnız bir $W \in \operatorname{Gr}(r, n)(R)$ olduğunu göstermeliyiz.

   *Varlık.* $M$, sütunları $W_K$'nin bir tabanı olan, minörleri $p_J$ olan bir $n \times r$ matris olsun. $v(p_I)$, bütün $v(p_J)$'lerin en küçüğü olacak biçimde bir $I$ seçin. O zaman $p_I \ne 0$'dır. Tabanı değiştiriyor ve $I$'daki satırların birim matrisi oluşturduğunu varsayıyoruz. Bu, $p_J$'nin yerine $p_J/p_I \in R$'yi koyar. $M$'nin $l \notin I$ satırındaki ve $j$ sütunundaki elemanı $\pm p_J/p_I$'dır; burada $J$, $I$'nın $j$'inci elemanının yerine $l$ konarak elde edilen kümedir. Demek ki $M$'nin elemanları $R$'dedir ve sütunları $R$ üzerindeki bir matrisin grafiğini gerer. $W$ budur.

   *Biriciklik.* $W = W_K \cap R^n$ olduğunu gösteriyoruz. $W$ modülü sağ tarafın içindedir. $x \in W_K \cap R^n$ ise, sıfırdan farklı bir $a \in R$ için $ax \in W$'dir. $R^n/W$ modülü $R^n$'nin bir alt modülüne izomorftur, dolayısıyla burulmasızdır. Demek ki $x \in W$'dir.
3. $\mathcal{O}_V^n = \mathcal{W} \oplus \mathcal{W}'$ ise $\Lambda^r\mathcal{W}$, $\Lambda^r\mathcal{O}_V^n = \mathcal{O}_V^{N + 1}$'in bir direkt toplam terimidir. Rankı $1$ olan serbest bir modüldür ve onu $p_J(\mathcal{W})$'lerin vektörü gerer. Bu, $T$'de doğaldır, dolayısıyla $\operatorname{Gr}(1, N + 1) = \mathbb{P}^N_{\mathbb{Z}}$'ye giden bir morfizma elde ederiz. Kapalı daldırma olmak $\mathbb{P}^N_{\mathbb{Z}}$ üzerinde yerel bir koşuldur. $D_+(p_I)$ standart açık kümesinin ters görüntüsü $U_I$'dır ve bu afindir. Demek ki @thm:fpr-closed-affine gereğince, $U_I$ haritasının halkasına giden $\mathbb{Z}[p_J/p_I] \to \mathbb{Z}[x_{lj}]$ homomorfizmasının örten olması yeter. Her $x_{lj}$ elemanı, 2. maddedeki $J$ kümesi için $\pm p_J/p_I$'dır, dolayısıyla görüntüdedir.
:::

Demek ki $\operatorname{Gr}(r, n)$, $\mathbb{Z}$ üzerinde projektiftir (@def:prj-projective) ve @thm:prj-projective-proper has olduğunun ikinci bir ispatıdır. $\mathbb{Q}$ üzerindeki bir düzlemin her asal sayı modülünde bir indirgemesi vardır: ispattaki gibi $\mathbb{Z}_{(p)}$ üzerinde bir taban seçin. Cebirsel kapalı bir cisim üzerinde noktalar ve gömme, ilk indisin $0$ olduğu G7'dekilerdir (@thm:grsm-embedding).

::: example ex:fop-gr24 (4 boyutlu bir uzaydaki düzlemler)
$\operatorname{Gr}(2, 4)$ şemasının, boyutu $4$ olan altı haritası vardır (@fig:fop-grassmannian). $U_{12}$ haritasında bir düzlemi şu matrisin sütunları gerer:
$$ \begin{pmatrix} 1 & 0 \\ 0 & 1 \\ a & b \\ c & d \end{pmatrix} , \qquad p_{12} = 1, \quad p_{13} = b, \quad p_{14} = d, \quad p_{23} = -a, \quad p_{24} = -c, \quad p_{34} = ad - bc . $$ {#eq:fop-chart}
Demek ki $U_{12} \cap U_{13}$, $b$ elemanının tersinir olduğu kümedir ve $U_{12} \cap U_{34}$, $a, b, c, d$'nin matrisinin tersinir olduğu kümedir. Koordinatlar $p_{12}p_{34} - p_{13}p_{24} + p_{14}p_{23} = 0$ eşitliğini sağlar.

$\mathbb{F}_2$ üzerinde her haritanın $16$ noktası vardır. $\mathbb{F}_2^4$'teki bir düzlemin $6$ tabanı vardır ve $15 \cdot 14$ tane bağımsız vektör ikilisi vardır. Demek ki $15 \cdot 14/6 = 35$ düzlem vardır. $\mathbb{F}_3$ üzerinde $80 \cdot 78/48 = 130$ düzlem vardır.
:::

::: figure fig:fop-grassmannian {fig=g13-fop-grassmannian width=0.95}
$\operatorname{Gr}(2, 4)$'ün altı haritası. $\mathbb{F}_2$ üzerinde her birinin $16$ noktası vardır. İndis kümelerinin tek bir ortak sayısı olan iki haritanın $8$ ortak noktası vardır. İndis kümeleri ayrık olan iki haritanın ise $6$ ortak noktası vardır: $2$ büyüklüğündeki tersinir matrisler.
:::

## Projektif lif demetleri

$S$ üzerindeki bir vektör uzayları ailesi, bir $\mathcal{E}$ yerel serbest demetidir. Her lifin projektif uzayını, hepsini birden, oluşturabiliriz.

::: definition def:fop-projective-bundle (Projektif lif demeti) {lean="none: Mathlib has no projective bundles"}
$\mathcal{E}$, $S$ üzerinde sonlu ranklı bir yerel serbest demet olsun. $\mathbb{P}(\mathcal{E})$ **projektif lif demeti** (projective bundle), şu funktörü temsil eden $S$-şemasıdır:
$$ (t : T \to S) \mapsto \{ \text{bölüm demetleri: } t^\ast\mathcal{E} \to \mathcal{L} \text{, burada } \mathcal{L} \text{ tersinir} \} . $$ {#eq:fop-projective-bundle}
:::

Bu şema vardır. Funktör bir Zariski demetidir, çünkü bir bölüm demeti çekirdeğiyle verilir. $\mathcal{E}$, bir $S_i$ açık kümesi üzerinde rankı $n + 1$ olan serbest bir demet ise, $S_i$ üzerinde funktör @eq:fop-projective-space ile verilendir ve onu $\mathbb{P}^n_{S_i}$ temsil eder. Şimdi @cor:fop-local-base uygulanır. $\mathbb{P}(\mathcal{E})$'nin birim dönüşümü bir evrensel bölüm demetidir ve bunun doğru demetine $\mathcal{O}(1)$ denir. Éléments aynı şemayı, $\mathcal{E}$'nin simetrik cebirinin bağıl $\operatorname{Proj}$'u olarak kurar.

::: pitfall pit:fop-bundle (Doğrular mı, hiperdüzlemler mi)
$s \in S$, $\kappa(s) = k$ olan bir nokta ve $E$, $\mathcal{E}$'nin $s$'deki lifi olsun. $\mathbb{P}(\mathcal{E})$'nin $s$ üzerindeki $k$-noktaları, çarpan farkıyla, $E \to k$ bölüm dönüşümleridir. Bunlar $E$'deki hiperdüzlemlerdir, $E$'nin dual uzayında ise doğrulardır. Başka kitaplar $\mathcal{E}$'deki doğruların lif demeti için $\mathbb{P}(\mathcal{E})$ yazar; bu, bizim $\mathbb{P}(\mathcal{E}^\vee)$'mizdir. $\mathcal{E} = \mathcal{O}_S^{n + 1}$ için standart taban bu farkı gizler.
:::

::: check chk:fop-grassmannian
1. $\operatorname{Gr}(2, 5)$'in kaç haritası vardır ve göreli boyutu nedir? $K^5$'in alt uzaylarının başka hangi Grassmann şeması için bu sayılar aynıdır?
2. $\mathbb{Z}(2, 3)$, $\operatorname{Gr}(1, 2)(\mathbb{Z})$'nin bir noktası mıdır? $\mathbb{Z}(4, 6)$ bir noktası mıdır?
3. $W_K \subseteq \mathbb{Q}^2$'yi $(4, 6)$ gersin. Bunun $\mathbb{F}_2^2$'de indirgendiği doğruyu bulun.
4. $\mathcal{W}$ bir direkt toplam terimi değil, yalnızca bir alt modül ise, $\operatorname{Gr}_I$'nın açık olduğunun ispatı nerede bozulur?
:::
