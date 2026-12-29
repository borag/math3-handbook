---
title: "Birinci grubun bir elemanı nedir"
source: content/G14-cohomology-of-schemes/01-sheaf-cohomology/06-shfc-torsors.md
source_hash: "55d0f424"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$H^1(X, \mathcal{F})$'deki bir sınıf, bir kaldırma probleminin önündeki engeldi. Şimdi bunu tersine çeviriyoruz. Her sınıf bir problemin engelidir ve problemin kendisini $X$ üzerinde bir nesne olarak görebilirsiniz. Bu, her noktanın yakınında çözümleri olan ve herhangi iki çözümünün farkı $\mathcal{F}$'nin biricik bir kesiti olan bir demettir.

## Torsorlar

::: definition def:shfc-torsor (Torsor) {lean="none: the definition is left to a later pass, with the results that use it"}
$\mathcal{F}$, bir $X$ uzayı üzerinde, toplamsal yazılan bir grup demeti olsun. $\mathcal{F}$ için **bir grup demetinin torsoru** (torsor under a sheaf of groups), kısaca bir $\mathcal{F}$-*torsoru*, $X$ üzerinde, $(t, f) \mapsto t + f$ biçiminde bir $\mathcal{T} \times \mathcal{F} \to \mathcal{T}$ etkisi olan ve şunları sağlayan bir $\mathcal{T}$ kümeler demetidir:

1. her $V$ açık kümesi ve bütün $t, t' \in \mathcal{T}(V)$ için $t' = t + f$ olan tam olarak bir $f \in \mathcal{F}(V)$ vardır ve $f = t' - t$ yazarız;
2. $X$'in, $\mathcal{T}(U_i) \neq \varnothing$ olan $U_i$ kümelerinden oluşan bir açık örtüsü vardır.

$\mathcal{F}$-torsorlarının bir morfizması, $\varphi(t + f) = \varphi(t) + f$ olan bir $\varphi$ demet morfizmasıdır. Toplamayla birlikte $\mathcal{T} = \mathcal{F}$ torsoruna *aşikâr torsor* denir.
:::

Torsorların her $\varphi : \mathcal{T} \to \mathcal{T}'$ morfizması bir izomorfizmadır. Çünkü bir $t$ kesiti olan bir $V$ açık kümesi üzerinde bu, $t + f \mapsto \varphi(t) + f$ birebir örten dönüşümüdür ve böyle kümeler $X$'i örter. Bir $t \in \mathcal{T}(X)$ kesiti bir $\mathcal{F} \to \mathcal{T}$, $f \mapsto t + f$ izomorfizması verir. Demek ki bir torsor, ancak ve ancak bir global kesiti varsa aşikârdır. Bundan sonra $\mathcal{F}$ bir değişmeli grup demetidir.

*Kaldırmalar bir torsor oluşturur.* $0 \to \mathcal{F} \to \mathcal{G} \xrightarrow{p} \mathcal{H} \to 0$ tam ve $s \in \mathcal{H}(X)$ olsun. $s$'nin kaldırmalarının demeti şudur:
$$ \mathcal{T}_s(V) = \{ g \in \mathcal{G}(V) : p(g) = s|_V \} . $$ {#eq:shfc-lifts}
Her noktanın yakınında kaldırmalar vardır ve $V$ üzerindeki iki kaldırmanın farkı $\mathcal{F}$'nin biricik bir kesitidir. Demek ki $\mathcal{T}_s$ bir $\mathcal{F}$-torsorudur ve ancak ve ancak $s$, $\mathcal{G}(X)$'e kaldırılabiliyorsa aşikârdır.

*Torsorlar ve koçevrimler.* $\mathcal{T}$, bir $\mathcal{U} = (U_i)$ açık örtüsü için $t_i \in \mathcal{T}(U_i)$ kesitleri olan bir torsor olsun.
$$ c_{ij} = t_j - t_i \in \mathcal{F}(U_i \cap U_j) , \qquad c_{ij} + c_{jk} = c_{ik} , $$ {#eq:shfc-torsor-cocycle}
farkları, $\mathcal{U}$'nun [[cech-complex-cover|Čech kompleksinin]] bir koçevrimini oluşturur (A10, Bölüm 10). Bunlar @fig:shfc-torsor içinde çizilmiştir. Başka $t_i + b_i$ kesitleri $c_{ij} + b_j - b_i$ koçevrimini verir. Demek ki $(c_{ij})$'nin $\check{H}^1(\mathcal{U}, \mathcal{F})$'deki sınıfı yalnızca $\mathcal{T}$'ye bağlıdır.

::: figure fig:shfc-torsor {fig=g14-shfc-torsor width=0.95}
Solda: bir halkayı örten üç açık küme ve her biri üzerinde bir $t_i$ çözümü. Her kesişim üzerinde iki çözümün farkı $\mathcal{F}$'nin bir $c_{ij}$ kesitidir. Sağda: iki ortak noktası olan iki eğrinin $\mathbb{Z}/2$ grubu için torsoru. Her eğrinin üzerinde iki kopya vardır. Bunlar $P$'de aynı sırada, $Q$'da çapraz yapıştırılmıştır. Yalnızca noktalarla işaretli yerler ortak noktalardır: öteki kesişmeler çizimden gelir.
:::

::: theorem thm:shfc-torsors (Torsorlar ve birinci kohomoloji grubu) {lean="none: the statement uses torsors under a sheaf of groups, which this library has not stated yet"}
$\mathcal{F}$, bir $X$ uzayı üzerinde bir değişmeli grup demeti olsun.

1. $\mathcal{F}$-torsorlarının izomorfizma sınıflarından $H^1(X, \mathcal{F})$'ye, şu özelliği taşıyan tam olarak bir $\mathcal{T} \mapsto c(\mathcal{T})$ birebir örten dönüşümü vardır: her $0 \to \mathcal{F} \to \mathcal{G} \to \mathcal{H} \to 0$ kısa tam dizisi ve her $s \in \mathcal{H}(X)$ için $c(\mathcal{T}_s) = \delta(s)$'dir. Aşikâr torsorun sınıfı $0$'dır.
2. $\mathcal{U} = (U_i)$ bir açık örtü olsun. $\mathcal{T}$'yi @eq:shfc-torsor-cocycle koçevriminin sınıfına gönderen dönüşüm, her $i$ için $\mathcal{T}(U_i) \neq \varnothing$ olan torsorların izomorfizma sınıflarından $\check{H}^1(\mathcal{U}, \mathcal{F})$'ye birebir örten bir dönüşümdür. $\mathcal{T}$, $\mathcal{T}'$ ve $\mathcal{T}''$'nün koçevrimleri $c$, $c'$ ve $c + c'$ ise $c(\mathcal{T}'') = c(\mathcal{T}) + c(\mathcal{T}')$'dür.
:::

::: proof

1. $\mathcal{I} = \mathcal{C}^0(\mathcal{F})$, @prop:shfc-godement önermesinin gevşek demeti ve $p : \mathcal{I} \to \mathcal{Q} = \mathcal{I}/\mathcal{F}$ olsun. $H^1(X, \mathcal{I}) = 0$ olduğundan $\delta_{\mathcal{I}}$ bağlantı dönüşümü $\mathcal{Q}(X)/p(\mathcal{I}(X))$'ten $H^1(X, \mathcal{F})$'ye bir izomorfizma verir.

   *Her torsor bir $\mathcal{T}_q$'dur.* $\mathcal{T}$ bir torsor olsun. 2\. koşul gereğince her $\mathcal{T}_x$ sapı boş değildir ve içinde bir $\tau_x$ elemanı seçeriz. $t \in \mathcal{T}(V)$ için $\varphi(t) = (t_x - \tau_x)_{x \in V} \in \mathcal{I}(V)$ olsun. O zaman $\varphi(t + f) = \varphi(t) + f$'dir. Demek ki $p(\varphi(t))$, $t$ kesitine bağlı değildir. $U_i$ kümeleri üzerindeki bu elemanlar kesişimler üzerinde uyuşur ve bir $q \in \mathcal{Q}(X)$ kesitine yapışır. Şimdi $\varphi$, torsorların bir $\mathcal{T} \to \mathcal{T}_q$ morfizmasıdır, dolayısıyla bir izomorfizmadır.

   *$\mathcal{T}_q \cong \mathcal{T}_{q'}$ ne zaman geçerlidir.* $a \in \mathcal{I}(X)$ olmak üzere $q' = q + p(a)$ ise $g \mapsto g + a$ bir izomorfizmadır. Tersine $\psi : \mathcal{T}_q \to \mathcal{T}_{q'}$ bir izomorfizma olsun. $\mathcal{I}$'nin $\psi(g) - g$ kesiti $g$'ye bağlı değildir, dolayısıyla bu kesitler $p(a) = q' - q$ olan bir $a \in \mathcal{I}(X)$'e yapışır.

   Demek ki $c(\mathcal{T}_q) = \delta_{\mathcal{I}}(q)$ birebir örten bir dönüşüm tanımlar ve $\mathcal{I}$'nin dizisi için bu özelliği taşıyan başka dönüşüm yoktur.

   *Başka diziler.* $\mathcal{T} = \mathcal{T}_s$, $\mathcal{G}$ ve $\mathcal{H}$'li bir dizi için olsun; $\varphi : \mathcal{T}_s \to \mathcal{I}$ ve $q$ yukarıdaki gibi olsun. $\mathcal{F}$'yi $f \mapsto (f, f)$ ile $\mathcal{I} \oplus \mathcal{G}$'ye gömün; bölüm demeti $\mathcal{E}$ olsun. $g \in \mathcal{T}_s(V)$ için $(\varphi(g), g)$ yerel kesitlerinin $\mathcal{E}$'deki görüntüsü aynıdır, dolayısıyla bir $e \in \mathcal{E}(X)$ kesiti verirler. $\mathcal{I} \oplus \mathcal{G}$'nin iki izdüşümü $\mathcal{F}$ üzerinde birim dönüşümdür ve $e$'yi $q$'ya ve $s$'ye gönderir. Bağlantı dönüşümleri doğaldır, dolayısıyla $\delta(s) = \delta(e) = \delta_{\mathcal{I}}(q) = c(\mathcal{T}_s)$'dir.
2. $\mathcal{T}$ ve $\mathcal{T}'$'nün $U_i$'ler üzerinde $t_i$ ve $t'_i$ kesitleri olsun. Sınıfları eşitse $t'_i$'leri koçevrimler eşit olacak biçimde değiştirebiliriz. O zaman $U_i$'ler üzerindeki $t_i + f \mapsto t'_i + f$ izomorfizmaları kesişimler üzerinde uyuşur ve $\mathcal{T} \cong \mathcal{T}'$'dür. Şimdi $(c_{ij})$ bir koçevrim olsun. Şunu tanımlayın:
$$ \mathcal{T}(V) = \Bigl\{ (f_i) \in \prod_i \mathcal{F}(U_i \cap V) : f_i - f_j = c_{ij} \ \text{ şu küme üzerinde: } U_i \cap U_j \cap V \Bigr\} , $$ {#eq:shfc-glued-torsor}
   burada $f \in \mathcal{F}(V)$, bütün $f_i$'lere eklenerek etki eder. Bu, 1. koşulu sağlayan bir demettir. $c_{ik} - c_{jk} = c_{ij}$ olduğundan $U_k$ üzerinde $t_k = (c_{ik})_i$ kesiti vardır. $t_k - t_l$ farkı her $i$ yerinde $c_{ik} - c_{il} = c_{lk}$'dir, dolayısıyla $\mathcal{T}$'nin koçevrimi $(c_{ij})$'dir.

   Toplam için $\mathcal{T} \cong \mathcal{T}_q$ ve $\mathcal{T}' \cong \mathcal{T}_{q'}$ yazın. Kesitler, $q$ ve $q'$'nün $g_i$ ve $g'_i$ kaldırmalarıdır. O zaman $g_i + g'_i$'ler $q + q'$'nün kaldırmalarıdır ve $\mathcal{T}_{q + q'}$'nun koçevrimi $c + c'$'dür. Demek ki $c(\mathcal{T}'') = \delta_{\mathcal{I}}(q + q')$'dür ve bu, iki sınıfın toplamıdır.
:::

$\delta$, A10'un bağlantı dönüşümü (@thm:drvf-long-exact) olmak üzere, $c(\mathcal{T}_s) = \delta(s)$'de işaret yoktur. Bununla birlikte kullanılan uzlaşım $c_{ij} = t_j - t_i$'dir. Kısım 1.1'de kaldırmalar $f_0 = 1$ ve $f_1 = 0$'dı ve $f_1 - f_0$'ı aldık.

::: example ex:shfc-two-curves (İki ortak noktası olan iki eğri)
$X = C_1 \cup C_2$ olsun; burada $C_1$ ve $C_2$, tam olarak iki $P$ ve $Q$ kapalı noktasında kesişen indirgenemez kapalı eğrilerdir. Düzlemde bir doğru ve bir konik buna örnektir. $A = \mathbb{Z}/2$ olsun. İndirgenemez uzaylar üzerinde $A$ sabit demeti gevşektir. Demek ki @prop:drvf-mayer-vietoris-closed önermesinin dizisi şudur:
$$ 0 \to H^0(X, A) \to A \oplus A \xrightarrow{\ (a, b) \mapsto (a - b,\ a - b)\ } A \oplus A \to H^1(X, A) \to 0 . $$ {#eq:shfc-two-curves}
Buradan $H^1(X, \mathbb{Z}/2) = \mathbb{Z}/2$ çıkar ve aşikâr olmayan tam olarak bir torsor vardır. $U_1 = X \setminus \{Q\}$ ve $U_2 = X \setminus \{P\}$'den oluşan açık örtüyü alın. $X \setminus \{P, Q\}$ kesişimi, $C_1$'in bir açık parçası ile $C_2$'nin bir açık parçasının ayrık birleşimidir. $c_{12}$ birinci parça üzerinde $0$, ikinci parça üzerinde $1$ olsun. $U_1$ ve $U_2$ kümeleri bağlantılıdır, dolayısıyla bir $b_2 - b_1$ kosınırı kesişim üzerinde sabittir ve $c_{12}$ bir kosınır değildir. Torsor, dört eğriden oluşan, $X$ üzerindeki bir halkanın kesitlerinin demetidir; bu halka @fig:shfc-torsor içinde çizilmiştir. $C_1$ boyunca $P$'den $Q$'ya ve $C_2$ boyunca geriye bir yürüyüş, bir kopyadan ötekine götürür.
:::

::: example ex:shfc-no-torsor (Gereğinden az yerel çözüm)
$X$, karakteristiği $2$'den farklı bir cisim üzerinde, fonksiyon cismi $K$ olan, normal bir tamlık şeması olan bir eğri olsun. $f$, $\operatorname{Spec} k[t, t^{-1}]$ üzerindeki $f = t$ gibi, $X$ üzerinde, $K$'de kare olmayan bir tersinir eleman olsun. $\mathcal{S}(V)$, $s^2 = f$ olan $s \in \mathcal{O}_X(V)$'lerin kümesi olsun. $\{1, -1\}$ grubu $\mathcal{S}$ üzerinde etki eder ve bir torsorun 1. koşulu geçerlidir. Ama $V \neq \varnothing$ için $\mathcal{O}_X(V) \subseteq K$'dir, dolayısıyla $\mathcal{S}(V) = \varnothing$'dir. 2\. koşul sağlanmaz ve $\mathcal{S}$ bir torsor değildir. Bu, indirgenemez $X$ uzayı üzerinde $H^1(X, \mathbb{Z}/2) = 0$ olmasıyla uyumludur. Zariski topolojisinin açık kümeleri karekökler için fazla büyüktür.
:::

## Genişlemeler

$\mathcal{O}_X$-modülleri için aynı grubun ikinci bir resmi vardır.

::: proposition prop:shfc-ext-one (Yapı demetinin genişlemeleri) {lean="none: the statement is left to a later pass, with the results that use it"}
$(X, \mathcal{O}_X)$ bir halkalı uzay ve $\mathcal{F}$ bir $\mathcal{O}_X$-modülü olsun.

1. Her $i \geq 0$ için $\operatorname{Ext}^i_{\mathcal{O}_X}(\mathcal{O}_X, \mathcal{F}) \cong H^i(X, \mathcal{F})$ doğal izomorfizmaları vardır.
2. Bir $\xi : 0 \to \mathcal{F} \to \mathcal{E} \to \mathcal{O}_X \to 0$ genişlemesini $\delta_\xi(1) \in H^1(X, \mathcal{F})$'ye gönderen dönüşüm, genişlemelerin denklik sınıflarından $H^1(X, \mathcal{F})$'ye birebir örten bir dönüşümdür. Parçalanan genişlemeler $0$'a gider.
:::

::: proof

1. İki yan da $\mathsf{Mod}(\mathcal{O}_X)$ üzerindeki $\operatorname{Hom}_{\mathcal{O}_X}(\mathcal{O}_X, -) = \Gamma(X, -)$'nin sağ türetilmiş funktörleridir (@def:exto-ext, @thm:shfc-compare).
2. $\mathcal{F}$'yi, bölüm dönüşümü $p : \mathcal{I} \to \mathcal{Q}$ olan bir $\mathcal{I}$ injektif $\mathcal{O}_X$-modülüne gömün. $H^1(X, \mathcal{F})$'deki her sınıf, bir $q \in \mathcal{Q}(X)$ için $\delta_{\mathcal{I}}(q)$'dur. Böyle bir $q$ için şunu alın:
$$ \mathcal{E}_q = \{ (y, a) \in \mathcal{I} \oplus \mathcal{O}_X : p(y) = aq \} . $$ {#eq:shfc-pullback}
   $f \mapsto (f, 0)$ ve $(y, a) \mapsto a$ ile bu, $\mathcal{O}_X$'in $\mathcal{F}$ ile bir genişlemesidir ve $\mathcal{I}$'nin dizisine bir dönüşümü vardır. Demek ki sınıfı $\delta_{\mathcal{I}}(q)$'dur ve dönüşüm örtendir. Tersine $\xi$ bir genişleme olsun. $\mathcal{I}$ injektif olduğundan $\mathcal{F} \to \mathcal{I}$, bir $u : \mathcal{E} \to \mathcal{I}$'ye genişler. Bu, bir $\mathcal{O}_X \to \mathcal{Q}$, $1 \mapsto q$ indükler ve $\delta_\xi(1) = \delta_{\mathcal{I}}(q)$'dur. $\bar{e}$, $e$'nin $\mathcal{O}_X$'teki görüntüsü olmak üzere $e \mapsto (u(e), \bar{e})$ dönüşümü, $\mathcal{E}$ ile $\mathcal{E}_q$ arasında bir denkliktir. $\xi'$'nün sınıfı aynı olsun ve ona $u'$ ve $q'$ ait olsun. O zaman bir $b \in \mathcal{I}(X)$ için $q' = q + p(b)$'dir. $u$ yerine $u + \bar{e}\,b$ koyun. Şimdi $q$, $q'$'ye dönüşür ve iki genişleme de $\mathcal{E}_{q'}$'ya denktir. Sınıf, ancak ve ancak genişleme $\mathcal{E}_0 = \mathcal{F} \oplus \mathcal{O}_X$'e denk ise $0$'dır.
:::

$\mathcal{E}$'nin, $\mathcal{O}_X$'teki görüntüsü $1$ olan kesitleri aynı sınıfın torsorunu oluşturur. Demek ki bir modülün torsoru, bir genişlemenin “$1$'in üzerindeki kısmıdır”.

## Doğru demetleri

$\mathcal{O}_X^\times$, çarpma işlemiyle birlikte $\mathcal{O}_X$'in tersinir elemanlarının demeti olsun. Bir $\mathcal{L}$ tersinir demeti, $V$ üzerindeki kesitleri $\mathcal{L}|_V$'nin tabanları olan $\mathcal{B}_{\mathcal{L}}$ $\mathcal{O}_X^\times$-torsorunu verir. Bir taban ile bir tersinir elemanın çarpımı bir tabandır, iki taban biricik bir tersinir eleman kadar farklıdır ve tabanlar yerel olarak vardır.

::: corollary cor:shfc-picard (Sınıflar olarak doğru demetleri) {lean="none: the statement uses torsors under a sheaf of groups, which this library has not stated yet"}
$X$ bir şema olsun. $\mathcal{L} \mapsto c(\mathcal{B}_{\mathcal{L}})$ dönüşümü bir $\operatorname{Pic} X \cong H^1(X, \mathcal{O}_X^\times)$ grup izomorfizmasıdır.
:::

::: proof
$\mathcal{L}$'nin bir $(U_i)$ açık örtüsü üzerindeki $e_i$ tabanları $c_{ij} = e_j/e_i$ koçevrimini verir. Bunlar, $e_j = g_{ij}e_i$ ile, @eq:lbd-cocycle içindeki $g_{ij}$ geçiş fonksiyonlarıdır. @prop:lbd-transition gereğince tersinir elemanların her koçevrimi bir tersinir demetten gelir, iki tersinir demet ancak ve ancak koçevrimleri bir kosınır kadar farklı ise izomorftur ve tensör çarpımları koçevrimlerin çarpımlarını verir. İki torsor ya da iki tersinir demet, ortak bir açık örtü üzerinde aşikârdır. Demek ki iddia @thm:shfc-torsors teoreminden çıkar.
:::

Bu sonuç, bir şemanın ve bir kalınlaştırmanın [[picard-group-of-scheme|Picard gruplarını]] bir uzun tam diziyle karşılaştırmamızı sağlar.

::: proposition prop:shfc-thickening-picard (Bir kalınlaştırma üzerinde doğru demetleri) {lean="none: the statement uses the cohomology of the sheaf of units, which this library has not stated yet"}
$X$ bir şema, $\mathcal{I}$, $\mathcal{I}^2 = 0$ olan bir kuazi koherent ideal demeti ve $X_0$, $\mathcal{I}$'nin kapalı alt şeması olsun. Şu tam dizi vardır:
$$ \Gamma(X, \mathcal{O}_X)^\times \to \Gamma(X_0, \mathcal{O}_{X_0})^\times \xrightarrow{\ \delta\ } H^1(X, \mathcal{I}) \to \operatorname{Pic} X \to \operatorname{Pic} X_0 \xrightarrow{\ \delta\ } H^2(X, \mathcal{I}) , $$ {#eq:shfc-thickening-picard}
burada $\operatorname{Pic} X \to \operatorname{Pic} X_0$, $\mathcal{L} \mapsto \mathcal{L}|_{X_0}$'dır. Demek ki $H^1(X, \mathcal{I}) \to \operatorname{Pic} X$'in çekirdeği, $X_0$ üzerindeki tersinir elemanlar grubunun, $X$'e kaldırılabilenlere göre bölüm grubudur.
:::

::: proof
$X$ ve $X_0$'ın uzayları eşittir. Değişmeli grup demetlerinin
$$ 0 \to \mathcal{I} \xrightarrow{\ a \mapsto 1 + a\ } \mathcal{O}_X^\times \to \mathcal{O}_{X_0}^\times \to 1 $$ {#eq:shfc-units}
dizisinin tam olduğunu gösteriyoruz. $a, b \in \mathcal{I}(V)$ için $ab = 0$'dır. Demek ki $(1 + a)(1 + b) = 1 + a + b$'dir ve $1 + a$, tersi $1 - a$ olan bir tersinir elemandır. Birinci dönüşüm birebir bir homomorfizmadır ve görüntüsü ikincinin çekirdeğidir. $V = \operatorname{Spec} A$, $\mathcal{I} = \widetilde{I}$ ile afin olsun ve $\bar{u}$, $A/I$'nın, tersi $\bar{v}$ olan bir tersinir elemanı olsun. $u, v \in A$ kaldırmaları, $a \in I$ olmak üzere $uv = 1 + a$'yı sağlar. Bu bir tersinir elemandır, dolayısıyla $u$ bir tersinir elemandır ve ikinci dönüşüm örtendir.

Şimdi uzun tam diziyi alın ve $X$ ile $X_0$ için @cor:shfc-picard sonucunu kullanın. $\mathcal{L}$'nin tabanları $\mathcal{L}|_{X_0}$'ın tabanlarına kısıtlanır, dolayısıyla $H^1$ gruplarının dönüşümü doğru demetlerinin kısıtlamasıdır.
:::

Örneğin $X$, Kısım 1.3'ün $\mathcal{O} \oplus \mathcal{O}(-2)\varepsilon$ halka demetiyle birlikte $\mathbb{P}^1_k$ olsun; demek ki $\mathcal{I} = \mathcal{O}(-2)\varepsilon$'dur. $X_0 = \mathbb{P}^1_k$ üzerindeki tersinir elemanlar $k^\times$ sabitleridir ve kaldırılabilirler. $H^2(X, \mathcal{I})$ grubu @thm:shfc-vanishing gereğince $0$'dır. @cor:lbd-pic-pn ile şunu elde ederiz:
$$ 0 \to H^1(\mathbb{P}^1_k, \mathcal{O}(-2)) \to \operatorname{Pic} X \to \mathbb{Z} \to 0 . $$ {#eq:shfc-picard-ribbon}
Soldaki grup $0$ değildir. Demek ki $X$'in, aşikâr olmayan ve $\mathbb{P}^1_k$ üzerinde aşikâr hâle gelen doğru demetleri vardır.

::: check chk:shfc-torsors

1. $\mathcal{T}$'nin koçevrimi $(c_{ij})$ olsun. Koçevrimi $(-c_{ij})$ olan torsor hangisidir?
2. $X$ indirgenemez ve $A$ bir değişmeli grup olsun. $\underline{A}$ sabit demetinin her torsorunun aşikâr olduğunu tanımdan gösterin.
3. @eq:shfc-thickening-picard dizisinde $X$ afin olsun. Tersinir elemanlar üzerindeki dönüşüm neden örtendir? $H^1(X, \mathcal{I}) \to \operatorname{Pic} X$ dönüşümü için bundan ne çıkar?
4. $\mathbb{P}^1_k$ üzerinde $\mathcal{O}$'nun $\mathcal{O}(-2)$ ile, sınıfı, @eq:shfc-two-points dizisi ve $\mathcal{O}_Z$'nin $(1, 0)$ kesiti için $\delta(1)$ olan genişlemesini verin. Kesitlerini bir $V$ açık kümesi üzerinde fonksiyon ikilileri olarak betimleyin.
:::
