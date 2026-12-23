---
title: "Eğrilerin deliği yoktur"
source: content/G13-schemes/06-separated-and-proper/08-vlc-curves.md
source_hash: "47c349dc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir yerel halkadan bir komşuluğa

$C$, tek bir noktası çıkarılmış normal bir eğri ve $X$ has olsun. Eğriden $X$'e giden bir morfizma bir hareketli noktadır. Eksik noktanın yerel halkası bir ayrık değerleme halkasıdır. Demek ki ölçüt orada bir limit verir (@fig:vlc-extend).

::: figure fig:vlc-extend {fig=g13-vlc-extend width=0.95}
$c$ noktası çıkarılmış bir $C$ eğrisinden has bir $X$ şemasına giden bir $u$ morfizması. Değerleme ölçütü, $c$'nin görüntüsünü $\operatorname{Spec}\mathcal{O}_{C,c}$ üzerinde bir kaldırma olarak verir. @lem:vlc-spread gereğince kaldırma, $c$'nin bir $V$ komşuluğu üzerinde tanımlıdır. Resim gerçek eğriler gösterir. $u$ ile kaldırmanın uyuştuğu jenerik noktayı göstermez.
:::

Ölçüt yalnızca $\operatorname{Spec}\mathcal{O}_{C,c}$'den çıkan bir morfizma verir. Bu şema $c$'nin her komşuluğundan küçüktür. Ondan çıkmamıza izin veren koşul sonlu tipliliktir.

::: lemma lem:vlc-spread (Bir yerel halkadan yayma) {lean="none: the proof is long and is left to a later pass"}
$C$ ve $X$, $S$ üzerinde şemalar olsun; burada $C$ bir tamlık şeması, $X$ ise $S$ üzerinde yerel sonlu tiplidir. $c \in C$ ve $h : \operatorname{Spec}\mathcal{O}_{C,c} \to X$ bir $S$-morfizması olsun. O zaman $c$'nin bir $V$ açık komşuluğu ve $\operatorname{Spec}\mathcal{O}_{C,c} \to V$ ile bileşkeden sonra $h$'yi veren bir $v : V \to X$ $S$-morfizması vardır.
:::

::: proof
$x$, kapalı noktanın $h$ altındaki görüntüsü, $s$ ise $c$ ve $x$'in $S$'deki ortak görüntüsü olsun. $s$'nin $\operatorname{Spec} D$, $x$'in $\operatorname{Spec} B$ ve $c$'nin $\operatorname{Spec} A$ afin açık komşuluklarını, son ikisi $\operatorname{Spec} D$ üzerinde olacak biçimde seçin. $\operatorname{Spec}\mathcal{O}_{C,c}$'nin kapalı noktayı içeren bir açık alt kümesi uzayın tamamıdır. Demek ki $h$, $D$-cebirlerinin bir $\varphi : B \to \mathcal{O}_{C,c}$ homomorfizmasıyla verilir. @def:mph-finite-type gereğince $B = D[b_1, \dots, b_m]$ yazabiliriz. $A$ halkası bir tamlık bölgesidir ve $\mathcal{O}_{C,c}$, onun bir $\mathfrak{p}$ asalında yerelleştirmesidir. Demek ki $\varphi(b_i) = a_i/g$ olan $a_1, \dots, a_m \in A$ ve $g \in A \setminus \mathfrak{p}$ vardır. O zaman
$$ \varphi(B) \subseteq A_g \subseteq \mathcal{O}_{C,c} . $$ {#eq:vlc-spread}
$V = \operatorname{Spec} A_g$ ve $v$, $\varphi : B \to A_g$'nin morfizması olsun.
:::

## Eksik bir noktanın üzerine genişletme

Bir $k$ cismi üzerinde bir *normal eğri*, burada, $k$ üzerinde sonlu tipli, boyutu $1$ olan, normal ve ayrılmış bir tamlık şemasıdır.

::: theorem thm:vlc-extend (Normal eğrilerden çıkan morfizmalar genişler) {lean="none: the proof is long and is left to a later pass"}
$C$, bir $k$ cismi üzerinde bir normal eğri, $U$, $C$'nin boş olmayan bir açık alt şeması ve $X$, $k$ üzerinde has olsun. O zaman her $u : U \to X$ $k$-morfizması yalnız bir $C \to X$ $k$-morfizmasına genişler.
:::

::: proof
*Biriciklik.* $U$ açık kümesi $C$'de yoğundur, $C$ şeması indirgenmiştir ve $X$ ayrılmıştır. Demek ki @prop:vlc-agree önermesinin 1. maddesi uygulanır.

*Her eksik noktada bir kaldırma.* $K$, $C$'nin fonksiyon cismi ve $c \in C \setminus U$ olsun. O zaman $c$ jenerik nokta değildir. $O = \mathcal{O}_{C,c}$ halkası, kesirler cismi $K$ olan, tam kapalı bir Noether tamlık bölgesidir ve bir cisim değildir. @prop:mph-dimension gereğince boyutu en çok $1$'dir, dolayısıyla $1$'dir. @thm:dede-dvr gereğince $O$ bir ayrık değerleme halkasıdır. $u$'nun jenerik noktaya kısıtlaması bir $a : \operatorname{Spec} K \to X$ morfizmasıdır. $\operatorname{Spec} O \to C \to \operatorname{Spec} k$ ile birlikte $X \to \operatorname{Spec} k$ için bir değerleme diyagramıdır. $h_c : \operatorname{Spec} O \to X$, onun @thm:vlc-proper ile verilen kaldırması olsun. @lem:vlc-spread gereğince bu, $c$'nin bir $V_c$ komşuluğu üzerinde bir $v_c : V_c \to X$ $k$-morfizmasına genişler.

*Yapıştırma.* $u$ ve $v_c$ morfizmalarının hepsi jenerik noktada $a$'yı verir. Her $U \cap V_c$ ya da $V_c \cap V_{c'}$ kesişimi, jenerik noktası aynı olan bir tamlık şemasıdır. @prop:vlc-agree önermesinin 2. maddesi gereğince morfizmalar orada uyuşur. Demek ki bir $C \to X$ morfizmasına yapışırlar.
:::

İspat, $C$'nin ayrılmış olduğunu kullanmaz. İki orijinli afin doğru için iki orijin de, onları içermeyen doğrunun eksik noktalarıdır ve ikisi de bir görüntü alır. Bu, aynı görüntüdür. Ölçütteki biriciklik gereğince, ayrılmış bir şemaya giden bir morfizma orijinleri birbirinden ayırt edemez.

Teorem @prop:cdiv-extend önermesini genişletir. Orada $k$ cebirsel kapalı, eğri pürüzsüz ve kuazi projektif, hedef projektiftir. Oradaki ispat bir yerel üretecin en küçük kuvvetine böler. @ex:vlc-projective-space örneğinde aynısını yaptık ve şimdi ölçüt koordinatların yerini alıyor.

::: example ex:vlc-extend-fails (Her varsayım gereklidir)
1. *Hedef has değil.* $\mathbb{A}^1_k \setminus \{0\}$'dan $\mathbb{A}^1_k$'ye giden $1/t$ morfizması $\mathbb{A}^1_k$'ye genişlemez. $\mathbb{P}^1_k$'ye giden bir morfizma olarak, $0$'daki değeri $\infty$ olmak üzere, genişler.
2. *Eğri normal değil.* $k$'de $2 \ne 0$ ve $C$, düğümü $o = (0, 0)$ olan $y^2 = x^2(x + 1)$ eğrisi olsun. $U = C \setminus \{o\}$ üzerinde, $\mathbb{P}^1_k$'ye giden bir morfizma olarak, $u = y/x$ alın. $n : \mathbb{A}^1_k \to C$, $s \mapsto (s^2 - 1, s(s^2 - 1))$ morfizması $s \ne \pm 1$ için $u(n(s)) = s$'yi sağlar. $u$, $w : C \to \mathbb{P}^1_k$'ye genişliyorsa, @prop:vlc-agree gereğince $w \circ n$, $\mathbb{A}^1_k$'nin kapsamasıdır. Ama $n(1) = n(-1) = o$'dur; bu bir çelişkidir. Düğümdeki iki dalın iki limiti vardır.
3. *Boyut $2$.* Orijini çıkarılmış düzlemden $\mathbb{P}^1_k$'ye giden $(x : y)$ morfizması genişlemez (@exr:vlc-plane). Orijindeki yerel halka normaldir, ama bir değerleme halkası değildir.
:::

## Tam sayı noktaları ve rasyonel noktalar

Teoremin ispatında $k$ cismini yalnızca ayrık değerleme halkalarını bulmak için kullandık. Bir Dedekind bölgesinin asalları da onları verir.

::: proposition prop:vlc-dedekind (Rasyonel noktalar tam sayı noktalarıdır) {lean="none: the proof is long and is left to a later pass"}
$A$, kesirler cismi $K$ olan bir [[dedekind-domain|Dedekind bölgesi]] ve $X$, $\operatorname{Spec} A$ üzerinde has olsun. O zaman $X$'in $\operatorname{Spec} A$ üzerinde, değerleri $K$'de olan her noktası, değerleri $A$'da olan yalnız bir noktaya genişler:
$$ X(A) = X(K) . $$ {#eq:vlc-dedekind}
:::

::: proof
$A = K$ ise ispatlanacak bir şey yoktur. $A \ne K$ ve $C = \operatorname{Spec} A$ olsun. $C$ şeması bir tamlık şemasıdır. @prop:dede-local gereğince sıfırdan farklı asallardaki yerel halkaları ayrık değerleme halkalarıdır. Demek ki her kapalı nokta için ölçüt bir kaldırma verir ve $S = \operatorname{Spec} A$ ile @lem:vlc-spread kaldırmayı bir komşuluğa genişletir. Bu komşuluklar $C$'yi örter. Morfizmalar jenerik noktada uyuşur, dolayısıyla yapışırlar ve sonuç biriciktir; bunların hepsi @prop:vlc-agree gereğincedir.
:::

$A = \mathbb{Z}$ için bu, $X(\mathbb{Z}) = X(\mathbb{Q})$ der. Demek ki $\mathbb{Z}$ üzerinde has bir şemanın her rasyonel noktasının, $X(\mathbb{Q}) = X(\mathbb{Z}) \to X(\mathbb{F}_p)$ ile, her $p$ asalı modülünde bir indirgemesi vardır. @fig:vlc-reduction, $\mathbb{P}^1$'in bir rasyonel noktasını lifler boyunca bir yol olarak gösterir. $\mathbb{A}^1_{\mathbb{Z}}$ için iki küme $\mathbb{Z}$ ve $\mathbb{Q}$'dur. Paydadaki bir asal, yolun afin doğrudan çıktığı bir deliktir.

::: figure fig:vlc-reduction {fig=g13-vlc-reduction width=0.95}
$\mathbb{P}^1(\mathbb{Q})$'nun $(2/3 : 4/5) = (5 : 6)$ noktası, $13$'e kadar olan asallar üzerinde. Her sütun, $(a : b)$'nin $u = b/a$ koordinatıyla ve en üstte $\infty$ ile, $\mathbb{P}^1(\mathbb{F}_p)$'nin $p + 1$ noktasını gösterir. İşaretli noktalar indirgemelerdir. Yol yalnızca $p = 5$ üzerinde $\infty$'dadır. $\operatorname{Spec}\mathbb{Z}$'nin asallar arasında noktası olmadığından, sütunlar arasındaki çizgi göze bir yardımdır.
:::

## Eksik noktaları eklemek

Has olmayan bir şema, eksik noktaları olan has bir şema olabilir. Afin doğru, $\infty$'u çıkarılmış $\mathbb{P}^1_k$'dir. $k$ üzerinde has bir şemanın bir açık alt şeması $k$ üzerinde ayrılmıştır ve sonlu tiplidir. Nagata başka hiçbir şeye ihtiyaç olmadığını ispatladı.

::: theorem thm:vlc-nagata (Kompaktlaştırma) {lean="none: the proof needs Nagata's compactification theorem, which Mathlib does not have"}
$S$ kuazi kompakt ve kuazi ayrılmış bir şema, $X \to S$ ise ayrılmış ve sonlu tipli olsun. O zaman $S$ üzerinde has olan bir $\overline{X}$ şeması ve $S$ üzerinde bir $X \to \overline{X}$ açık daldırması vardır.
:::

Bu, **Nagata kompaktlaştırma teoremi**dir (Nagata's compactification theorem). Onu ispatlamıyoruz. İfadesi [@stacksproject2026, Etiket 0F41] kaynağındadır. Nagata onu önce varyeteler için ispatladı [@nagata1962b]. $\overline{X}$ şeması biricik değildir: düzlem, hem $\mathbb{P}^2_k$'nin hem $\mathbb{P}^1_k \times_k \mathbb{P}^1_k$'nin bir açık alt şemasıdır. $k$ üzerindeki normal eğriler için, izomorfizma farkıyla, en çok bir normal seçim vardır (@exr:vlc-curves-isomorphic).

::: check chk:vlc-curves
1. $\mathbb{A}^1_k \setminus \{0\}$'dan $\mathbb{P}^2_k$'ye giden $t \mapsto (t^2 : t^3 : t)$ morfizmasını $0$'ın üzerine ve $\mathbb{P}^1_k$'deki $\infty$'un üzerine genişletin.
2. $C$, $k$ üzerinde bir normal eğri olsun. $C$'nin fonksiyon cisminin her elemanının bir $C \to \mathbb{P}^1_k$ morfizması verdiğini gösterin. Hangi morfizma bir fonksiyondan gelmez?
3. @lem:vlc-spread neden sonlu tipliliğe ihtiyaç duyar? $C = \mathbb{A}^1_k$ ve $X = \operatorname{Spec} k[t]_{(t)}$ ile $h = \mathrm{id}$'ye bakın.
4. $X = \operatorname{Spec}\mathbb{Z}[x]/(2x - 1)$ için $X(\mathbb{Z}) = X(\mathbb{Q})$ mudur? Hangi varsayım bozulur?
:::
