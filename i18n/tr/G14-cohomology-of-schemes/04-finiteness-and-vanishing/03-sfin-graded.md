---
title: "Dereceli modüller"
source: content/G14-cohomology-of-schemes/04-finiteness-and-vanishing/03-sfin-graded.md
source_hash: "e0a4b3c8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir modül ve demeti

$k$ cismi üzerinde $M = k[x, y]/(x^2, xy)$ olsun. $1, x, y, y^2, y^3, \dots$ tek terimlileri bir taban oluşturur. Demek ki $m = 0, 1, 2, 3, 4, \dots$ için $\dim_k M_m$ sırasıyla $1, 2, 1, 1, 1, \dots$'dir.

$\mathbb{P}^1_k$'nin $x \neq 0$ parçası üzerinde $\widetilde{M}$ demeti $0$'dır, çünkü $x^2$, $M$'yi sıfırlar. $y \neq 0$ parçası üzerinde $xy = 0$ bağıntısı $x/y$'yi sıfır yapar. Demek ki $\widetilde{M}$, $(0 : 1)$ noktasındaki $k$ gökdelen demetidir ve bütün $m \in \mathbb{Z}$ için $h^0(\widetilde{M}(m)) = 1$'dir (@fig:sfin-graded). Modül ile demetinin kesitleri bütün $m \geq 2$ derecelerinde uyuşur. $m = 1$ için $x$ elemanı kaybolur, $m < 0$ için ise kesitler $M$'den gelmez.

::: figure fig:sfin-graded {fig=g14-sfin-graded width=0.95}
Noktalar: $M = k[x, y]/(x^2, xy)$ için $M_m$'nin boyutu. Halkalar: $h^0(\widetilde{M}(m))$. $m = 0$'da ve bütün $m \geq 2$ için uyuşurlar.
:::

## Karşılaştırma

$A$ bir Noether halkası, $S = A[x_0, \dots, x_n]$ ve $P = \mathbb{P}^n_A$ olsun. $M$ bir dereceli $S$-modülü olsun. @prop:qcoh-twist gereğince $\widetilde{M}(m) \cong \widetilde{M(m)}$'dir. Bir $u \in M_m$ elemanı her $U_i$ üzerinde $M(m)_{(x_i)}$'nin $u/1$ elemanını verir. Bu kesitler ortak kısımlarda uyuşur. Demek ki şu dönüşümü elde ederiz:
$$ M_m \to H^0(P, \widetilde{M}(m)) . $$ {#eq:sfin-graded-map}
Bütün $m$'ler için birlikte bu, $\Gamma_\ast$, @eq:qcoh-gamma-star içindeki gibi olmak üzere, dereceli $S$-modüllerinin bir $M \to \Gamma_\ast(\widetilde{M})$ dönüşümüdür. $e \in \mathbb{Z}$ için $M_{\geq e} = \bigoplus_{m \geq e} M_m$ ve $\Gamma_{\geq e}(\mathcal{F}) = \bigoplus_{m \geq e} H^0(P, \mathcal{F}(m))$ yazarız.

::: theorem thm:sfin-gamma-star (Dereceli modüller ve koherent demetler) {lean="none: the statement uses the sheaf of a graded module on projective space, which this library has not stated yet"}
$A$ bir Noether halkası, $n \geq 0$, $S = A[x_0, \dots, x_n]$ ve $P = \mathbb{P}^n_A$ olsun.

1. Sonlu üreteçli bir $M$ dereceli $S$-modülü için @eq:sfin-graded-map dönüşümü bütün büyük $m$'ler için bir izomorfizmadır.
2. $P$ üzerindeki bir $\mathcal{F}$ koherent demeti ve $e \in \mathbb{Z}$ için $\Gamma_{\geq e}(\mathcal{F})$ dereceli $S$-modülü sonlu üreteçlidir ve demeti $\mathcal{F}$'dir.
3. Sonlu üreteçli iki $M$ ve $N$ dereceli $S$-modülü için, ancak ve ancak bir $e$ için dereceli $S$-modülleri olarak $M_{\geq e} \cong N_{\geq e}$ ise $\widetilde{M} \cong \widetilde{N}$'dir.
:::

::: proof

1. $M$ modülü sonlu üreteçlidir ve $S$ bir Noether halkasıdır. Demek ki, sonlu toplamlarla, dereceli modüllerin şu tam dizisi vardır:
$$ \bigoplus_j S(-b_j) \to \bigoplus_i S(-a_i) \to M \to 0 $$
Her $U_i$ üzerinde bir dereceli modülün demeti bir yerelleştirmenin bir parçasıdır, dolayısıyla demetlerin dizisi de tamdır. $m$ ile burgularız. Büyük $m$ için global kesitler, bu üç demetin ve ardından gelen $0$'ın dizisine uygulanan @eq:sfin-exact-sections gereğince tam kalır. Demek ki, aralarında @eq:sfin-graded-map dönüşümleri olan iki tam satır elde ederiz:
$$ \begin{aligned} \bigoplus_j S_{m - b_j} &\to \bigoplus_i S_{m - a_i} \to M_m \to 0 , \\ \bigoplus_j H^0(P, \mathcal{O}(m - b_j)) &\to \bigoplus_i H^0(P, \mathcal{O}(m - a_i)) \to H^0(P, \widetilde{M}(m)) \to 0 . \end{aligned} $$
$n \geq 1$ için ilk iki düşey dönüşüm @thm:qcoh-sections gereğince izomorfizmalardır. $n = 0$ için $P$ uzayı $\operatorname{Spec} A$'dır, $d \geq 0$ ise hem $S_d$ hem de $H^0(P, \mathcal{O}(d))$, $x_0^dA$'dır ve $m$'yi bütün $a_i$ ve $b_j$'lerden küçük olmayacak biçimde almak yeter. @thm:chcx-five gereğince üçüncü düşey dönüşüm bir izomorfizmadır.

2. @thm:qcoh-serre teoreminin 3. maddesi gereğince, sonlu üreteçli bir dereceli $M$ için $\mathcal{F} \cong \widetilde{M}$'dir. $m_1 \geq e$, 1. madde $m \geq m_1$ için geçerli olacak biçimde olsun. O zaman $\Gamma_{\geq m_1}(\mathcal{F}) \cong M_{\geq m_1}$'dir ve bu, bir Noether halkası üzerindeki sonlu bir modülün bir alt modülüdür. Sonlu sayıda üreteci vardır. $e \leq m < m_1$ için $H^0(P, \mathcal{F}(m))$ $A$-modülleri @thm:sfin-serre gereğince sonludur. Bunların üreteçleri ile $\Gamma_{\geq m_1}(\mathcal{F})$'nin üreteçleri $\Gamma_{\geq e}(\mathcal{F})$'yi üretir. Demeti, @exr:qcoh-large-degrees alıştırmasının 1. maddesi gereğince $\Gamma_\ast(\mathcal{F})$'nin demetidir ve bu, @thm:qcoh-gamma-star gereğince $\mathcal{F}$'dir.

3. $M_{\geq e} \cong N_{\geq e}$ ise demetler @exr:qcoh-large-degrees gereğince izomorftur. Tersine, $\widetilde{M} \cong \widetilde{N}$ olsun. Büyük $e$ için 1. madde, dereceli $S$-modüllerinin $M_{\geq e} \cong \Gamma_{\geq e}(\widetilde{M}) \cong \Gamma_{\geq e}(\widetilde{N}) \cong N_{\geq e}$ izomorfizmalarını verir.
:::

Demek ki $P$ üzerindeki bir koherent demet, sonlu sayıda derece farkıyla, bir sonlu dereceli modüldür. Özel olarak, ancak ve ancak bütün büyük $m$'ler için $M_m = 0$ ise $\widetilde{M} = 0$'dır. Bir $A = k$ cismi üzerinde her $M_m$ sonlu boyutludur ve sonlu üreteçli bir dereceli $M$'nin, $0$'ın çok altındaki derecelerde elemanı yoktur. Demek ki $k$ üzerinde demeti $0$ olan modüller, $k[x, y]/(x^2, xy, y^5)$ gibi, sonlu uzunluklu olanlardır.

Bütün dereceler üzerinden $\Gamma_\ast(\mathcal{F})$ modülü sonlu üreteçli olmak zorunda değildir. Yukarıdaki gökdelen demeti için bu modül her $m < 0$ derecesinde sıfırdan farklıdır. Sonlu üreteçli bir dereceli $S$-modülü ise, üreteçlerinin en küçük derecesinin altındaki bütün derecelerde $0$'dır.

## Projektif olarak normal alt şemalar

Şimdi $k$ bir cisim ve $X$, $n \geq 1$ ile $\mathbb{P}^n_k$'nin boş olmayan bir kapalı alt şeması olsun. $I \subseteq S = k[x_0, \dots, x_n]$ onun doygun ideali olsun (@thm:prj-saturation). Bir $F \in S_m$ formu için şunlar aynıdır: $F$, $I$'dadır; her $i$ için bir $x_i^NF$, $I$'dadır; $F$'nin $\mathcal{O}_X(m)$'ye kısıtlaması $X$'in her parçasında $0$'dır. Demek ki $T = S/I$ homojen koordinat halkası, $\bigoplus_{m \geq 0}H^0(X, \mathcal{O}_X(m))$'nin bir alt halkasıdır. $T$ halkası $X$ üzerindeki koniye aittir ve gömmeye bağlıdır.

::: definition def:sfin-projectively-normal (Projektif olarak normal) {lean="none: the definition uses the saturated ideal of a closed subscheme of projective space, which this library has not stated yet"}
$\mathbb{P}^n_k$'nin, doygun ideali $I$ olan, boş olmayan bir $X$ kapalı alt şeması, $S/I$ tam kapalı bir tamlık bölgesi ise **projektif olarak normal**dir (projectively normal).
:::

Kısım 4.1'in $C$ kuartiği için $T$ halkası $k[s^4, s^3t, st^3, t^4]$'tür. $s^2t^2 = (s^3t)^2/s^4$ elemanı onun kesirler cismindedir ve karesi $s^4 \cdot t^4 \in T$'dir. Ama $s^2t^2 \notin T$'dir. Demek ki $C \cong \mathbb{P}^1_k$ normal olduğu hâlde $C$ projektif olarak normal değildir. Eksik eleman $H^1(\mathcal{I}(1))$'in üretecidir. Bu bir rastlantı değildir.

::: proposition prop:sfin-projectively-normal (Projektif olarak normal, boşluk yok demektir) {lean="none: the statement uses the cohomology of an ideal sheaf on projective space, which this library has not stated yet"}
$X \subseteq \mathbb{P}^n_k$, $n \geq 1$, boyutu en az $1$ olan, normal bir tamlık şeması olan bir kapalı alt şema olsun. Aşağıdakiler denktir.

1. $X$ projektif olarak normaldir.
2. $S_m \to H^0(X, \mathcal{O}_X(m))$ dönüşümü bütün $m \geq 0$ için örtendir.
3. Bütün $m \in \mathbb{Z}$ için $H^1(\mathbb{P}^n_k, \mathcal{I}_X(m)) = 0$'dır.
:::

::: proof
$K$, $X$'in fonksiyon cismi olsun ve $U_i$ şimdi $X$'in $x_i \neq 0$ parçası olsun. $X$ üzerinde sıfır olan koordinatları atarız, dolayısıyla her $U_i$ boş olmayan bir afin kümedir. $B_i = \mathcal{O}_X(U_i)$ halkası, kesirler cismi $K$ olan bir Noether tamlık bölgesidir. @prop:mph-normal-affine gereğince tam kapalıdır. $X$ bir tamlık şeması olduğundan, $\mathcal{O}_X(m)$'nin bir $U_i$ üzerinde $0$ olan bir kesiti $0$'dır.

*Negatif dereceler.* $m > 0$ ve $0 \neq s \in H^0(X, \mathcal{O}_X(-m))$ olsun. $H^0(X, \mathcal{O}_X)$ halkası, @thm:sfin-serre gereğince, $k$ üzerinde sonlu boyutlu bir tamlık bölgesidir, dolayısıyla bir cisimdir. $x_i^ms \neq 0$'ı içerir. Demek ki $x_i^m$'nin $X$ üzerinde sıfırı yoktur ve $X = U_i$, halkası bir cisim olan bir afin şemadır. O zaman, varsayımın aksine, $\dim X = 0$'dır. Demek ki bütün $m < 0$ için $H^0(X, \mathcal{O}_X(m)) = 0$'dır.

*$R = \bigoplus_{m \geq 0} H^0(X, \mathcal{O}_X(m))$ halkası tam kapalıdır.* Kalanlar arasından bir $x_0$ koordinatını sabitleyin ve $s \in H^0(X, \mathcal{O}_X(m))$'yi $(s/x_0^m)t^m \in K[t, t^{-1}]$'e gönderin. Bu, birebir bir halka dönüşümüdür. $U_i$ üzerindeki bir kesit, $b \in B_i$ ile $bx_i^m$'dir. Bu yüzden $t_i = (x_i/x_0)t$ ile görüntü, $B_i[t_i, t_i^{-1}]$ halkalarının kesişimidir, çünkü $m < 0$ dereceleri hiçbir şey vermez. Bu halkaların hepsinin kesirler cismi $K(t)$'dir. Demek ki her $B = B_i$ için $B[t, t^{-1}]$'in tam kapalı olması yeter.

$f \in K(t)$, $B[t, t^{-1}]$ üzerinde tam olsun. $K[t, t^{-1}]$ halkası $K[t]$'nin bir yerelleştirmesidir, dolayısıyla tam kapalıdır (@prop:intx-ufd-normal, @prop:intx-normal-local) ve $f$'yi içerir. $B[t, t^{-1}, f]$ halkası, $B[t, t^{-1}]$ üzerinde bir sonlu modüldür. Demek ki $B$'deki bir $c \neq 0$, bütün $r \geq 0$ için $cf^r \in B[t, t^{-1}]$ verir. $a \in K$, $f$'nin baş katsayısı olsun. O zaman bütün $r$'ler için $ca^r \in B$'dir, dolayısıyla $B[a] \subseteq c^{-1}B$'dir. $B$ bir Noether halkası olduğundan $B[a]$ bir sonlu $B$-modülüdür. Demek ki $a$, $B$ üzerinde tamdır ve $B$'dedir. Baş terimi çıkarır ve bunu yineleriz. $f$'nin bütün katsayıları $B$'dedir.

*$R$, $T$'nin kesirler cismindeki tam kapanışıdır.* @thm:sfin-gamma-star gereğince $R$ bir sonlu $S$-modülüdür, dolayısıyla $T$ üzerinde tamdır. $u \in R_m$ olsun. Aynı teorem, $T$ modülü için, büyük $m'$'ler için $T_{m'} = R_{m'}$ olduğunu gösterir. Demek ki büyük bir $N$ için $x_0^Nu \in T$'dir ve $u$, $T$'nin elemanlarının bir kesridir.

Bu yüzden $T$, ancak ve ancak $T = R$ ise tam kapalıdır. Bu, 1 ile 2'nin denkliğidir. $n \geq 2$ için $H^1(\mathbb{P}^n_k, \mathcal{O}(m))$ grubu bütün $m$'ler için $0$'dır. O zaman, @eq:sfin-gap dizisindeki gibi, $H^1(\mathcal{I}_X(m))$ grubu $S_m \to H^0(X, \mathcal{O}_X(m))$'nin koçekirdeğidir. $m < 0$ için birinci adım gereğince $0$'dır, dolayısıyla 2 ile 3 denktir. $n = 1$ için tek olanaklı $X$, $\mathbb{P}^1_k$'dir. Orada $\mathcal{I}_X = 0$ ve $T = S$'dir ve üç ifade de geçerlidir.
:::

$m$'nin üç bölgesi üç farklı olguyu kullanır: $m < 0$ boyutu kullanır, $m = 0$, $H^0(X, \mathcal{O}_X) = k$ olduğunu söyler, $m > 0$ ise formların kısıtlamaları hakkındaki sorudur. Sınırlarda şunlar olur.

- $X$, $n \geq 2$ ile $\mathbb{P}^n_k$'nin bir rasyonel noktası olsun. O zaman $T \cong k[x_0]$ tam kapalıdır. Ama bütün $m < 0$ için $h^1(\mathcal{I}_X(m)) = 1$'dir. Demek ki boyut koşulu gereklidir.
- $k = \mathbb{R}$ üzerinde $\mathbb{P}^1_{\mathbb{C}}$ eğrisi, boyutu $1$ olan normal bir tamlık şemasıdır ve $H^0(\mathcal{O}) = \mathbb{C}$'dir. $S_0 = \mathbb{R} \to \mathbb{C}$ dönüşümü örten değildir. Demek ki $\mathbb{R}$ üzerindeki hiçbir gömmesi projektif olarak normal değildir.
- Boyutu en az $1$ olan, normal bir tamlık şeması olan bir tam kesişim, 2. ifade ve @thm:cpsp-intersection teoreminin 1. maddesi gereğince projektif olarak normaldir.

$H^0(X, \mathcal{O}_X) = k$ ise boşluklar yeni bir gömmeyle giderilebilir. $d \geq 1$ için $x_0, \dots, x_n$'ye göre derecesi $d$ olan tek terimliler, $\mathbb{P}^n_k$'nin bir $\mathbb{P}^N_k$ projektif uzayına bir $v_d$ kapalı daldırmasını tanımlar (@prop:prj-veronese ve @prop:prj-maps önermesinin 2. maddesi). Ayrıca @exr:lbd-segre gereğince $v_d^\ast\mathcal{O}(1) \cong \mathcal{O}(d)$'dir.

::: corollary cor:sfin-veronese (Yüksek Veronese gömmeleri) {lean="none: the statement uses projectively normal subschemes, which this library has not stated yet"}
$X \subseteq \mathbb{P}^n_k$, $n \geq 1$, boyutu en az $1$ olan, normal bir tamlık şeması olan ve $H^0(X, \mathcal{O}_X) = k$ olan bir kapalı alt şema olsun. O zaman bütün büyük $d$'ler için $v_d(X)$ projektif olarak normaldir.
:::

::: proof
@thm:sfin-gamma-star gereğince, bütün $m \geq d_0$ için $S_m \to H^0(X, \mathcal{O}_X(m))$'nin örten olduğu bir $d_0 \geq 1$ vardır. $d \geq d_0$ ve $S'$, $\mathbb{P}^N_k$'nin polinom halkası olsun. $\mathbb{P}^N_k$'nin $\mathcal{O}(m)$ demetinin $X \cong v_d(X)$'e kısıtlaması $\mathcal{O}_X(dm)$'dir. Derecesi $dm$ olan bir tek terimli, derecesi $d$ olan $m$ tek terimlinin çarpımıdır. Demek ki $S'_m \to S_{dm}$ örtendir ve $m \geq 1$ için $S'_m \to H^0(X, \mathcal{O}_X(dm))$ örtendir. $m = 0$ için varsayım gereğince örtendir. Şimdi @prop:sfin-projectively-normal önermesini kullanın.
:::

$C$ kuartiği için bütün boşluklar $1$ derecesindedir. Demek ki $d = 2$ yeter: $v_2(C)$, $\mathbb{P}^9_k$'de derecesi $8$ olan, projektif olarak normal bir eğridir.

::: check chk:sfin-graded

1. $M = k[x, y]/(x^2, xy, y^5)$ olsun. Bütün $m$'ler için $\dim_k M_m$'yi ve $\widetilde{M}$ demetini bulun.
2. $X$, $\mathbb{P}^2_k$'nin iki rasyonel noktasının ayrık birleşimi olsun. Hangi $m$'ler için $S_m \to H^0(X, \mathcal{O}_X(m))$ örtendir? $X$ projektif olarak normal midir?
3. Burulmuş kübik neden projektif olarak normaldir?
:::
