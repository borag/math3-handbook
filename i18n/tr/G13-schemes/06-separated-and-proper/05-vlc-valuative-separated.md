---
title: "Ayrılmışlık ölçütü"
source: content/G13-schemes/06-separated-and-proper/05-vlc-valuative-separated.md
source_hash: "8334c2ab"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Diyagramlar ve kaldırmalar

Şimdi $k[t]_{(t)}$'nin yerine herhangi bir değerleme halkasını, $k$ cisminin yerine herhangi bir tabanı koyuyoruz. $f : X \to S$ bir morfizma olsun. $R$, kesirler cismi $K$ olan bir değerleme halkası ve $j : \operatorname{Spec} K \to \operatorname{Spec} R$ kanonik morfizma olsun. $f$ için bir *değerleme diyagramı*, $R$'den ve şu koşulları sağlayan $a$ ve $b$ morfizmalarından oluşur:
$$ a : \operatorname{Spec} K \to X , \qquad b : \operatorname{Spec} R \to S , \qquad f \circ a = b \circ j . $$ {#eq:vlc-square}
Bir *kaldırma*, $c \circ j = a$ ve $f \circ c = b$ olan bir $c : \operatorname{Spec} R \to X$ morfizmasıdır (@fig:vlc-square). Demek ki $a$, $X$'in bir hareketli noktasıdır, $b$ ise onun $S$'deki, zaten bir limiti olan gölgesidir. Bir kaldırma, $S$'deki limitin üzerinde, $X$'te bir limittir.

::: figure fig:vlc-square {fig=g13-vlc-square width=0.95}
Bir kare olarak bir değerleme diyagramı ve anlamı. Solda: $a$, $b$, $f$ ve $j$ morfizmaları ve kesikli bir ok olarak bir $c$ kaldırması. Sağda: $S$'deki $b$ yolunun üzerinde, $X$'teki $a$ hareketli noktası. $b$ yolunun bir uç noktası vardır. Kaldırma, $X$'te onun üzerine bir uç nokta ekler.
:::

$R = K$ ise $j$ birim dönüşümdür ve biricik kaldırma $c = a$'dır. Genelde kaldırmaları sayarız. Sıradaki lemma, tabanı değiştirdiğimizde sayının değişmediğini söyler.

::: lemma lem:vlc-lifts (Kaldırmalar ve taban değişimi) {lean="none: the proof is long and is left to a later pass"}
$f' : X' \to S'$, $f : X \to S$'nin $g : S' \to S$ boyunca taban değişimi ve $p : X' \to X$ izdüşüm olsun. $(a', b')$, $f'$ için bir değerleme diyagramı olsun. O zaman $(p \circ a', g \circ b')$, $f$ için bir değerleme diyagramıdır ve $c' \mapsto p \circ c'$, birinci diyagramın kaldırmalarından ikincinin kaldırmalarına birebir örten bir dönüşümdür.
:::

::: proof
$f \circ p \circ a' = g \circ f' \circ a' = g \circ b' \circ j$'dir, dolayısıyla ikinci ikili bir diyagramdır. $c'$ birincinin bir kaldırması ise $p \circ c'$ ikincinin bir kaldırmasıdır. Tersine $c$, ikinci diyagramın bir kaldırması olsun. Evrensel özellik gereğince $p \circ c' = c$ ve $f' \circ c' = b'$ olan yalnız bir $c' : \operatorname{Spec} R \to X'$ vardır. $c' \circ j$ ve $a'$ morfizmalarının $p$ ile ve $f'$ ile bileşkeleri aynıdır, dolayısıyla eşittirler. Demek ki $c'$ bir kaldırmadır ve $c$ üzerindeki biricik kaldırmadır.
:::

Demek ki “her diyagramın en çok bir kaldırması vardır” ve “her diyagramın en az bir kaldırması vardır” koşulları taban değişimi altında korunur. $S' = \operatorname{Spec} R$ ve $g = b$ için lemma gereğince, bir diyagramın kaldırmaları, $X_R = X \times_S \operatorname{Spec} R \to \operatorname{Spec} R$'nin, $\operatorname{Spec} K$ üzerinde verilen bir kesiti genişleten kesitleridir.

## Ölçüt

::: theorem thm:vlc-separated (Ayrılmışlık için değerleme ölçütü)
$f : X \to S$ kuazi ayrılmış bir morfizma olsun. $f$, ancak ve ancak $f$ için her değerleme diyagramının en çok bir kaldırması varsa ayrılmıştır.
:::

::: proof
*Ayrılmışlık en çok bir kaldırma verir.* $c$ ve $c'$, $(a, b)$'nin kaldırmaları olsun. İkisi de $\operatorname{Spec} R$'den çıkan $S$-morfizmalarıdır ve $j$ ile bileşkeden sonra uyuşurlar. $\operatorname{Spec} R$ şeması bir tamlık şemasıdır ve $\operatorname{Spec} K$, onun jenerik noktasındaki kalan sınıfı cisminin spektrumudur. @prop:vlc-agree önermesinin 2. maddesi gereğince $c = c'$'dür.

*En çok bir kaldırma ayrılmışlık verir.* @prop:vlc-diagonal önermesinin 3. maddesi gereğince $\Delta_X(X)$'in kapalı olduğunu göstermeliyiz. $f$ kuazi ayrılmış olduğundan $\Delta_X$ morfizması kuazi kompakttır (@prop:vlc-quasi-separated). @thm:vlc-closed-image gereğince $\Delta_X(X)$'in özelleşme altında kararlı olması yeter.

$x \in X$ ve $z \in X \times_S X$, $z_0 = \Delta_X(x)$'in bir özelleşmesi olsun. $K = \kappa(z_0)$ ile @prop:vlc-valuation gereğince $K$'nin bir $R$ değerleme halkası ve bir $h : \operatorname{Spec} R \to X \times_S X$ morfizması vardır. Kapalı noktayı $z$'ye gönderir ve $h \circ j$, $z_0$'ın $i_{z_0}$ kanonik morfizmasıdır. $c = p \circ h$ ve $c' = q \circ h$, $b$ ise $h$'nin $X \times_S X \to S$ ile bileşkesi olsun. $z_0$ noktası $x$'in görüntüsüdür ve $p \circ \Delta_X = \mathrm{id}_X$'tir. Demek ki $\kappa(z_0) \to \kappa(x)$ bir izomorfizmadır ve $i_{z_0}$, $\Delta_X$ üzerinden çarpanlanır. Bu yüzden $c \circ j = c' \circ j$'dir. Bu morfizmaya $a$ deyin. O zaman $c$ ve $c'$, $(a, b)$ diyagramının iki kaldırmasıdır. Varsayım gereğince $c = c'$'dür, dolayısıyla $h = \Delta_X \circ c$'dir. Özellikle, $x'$ kapalı noktanın $c$ altındaki görüntüsü olmak üzere, $z = \Delta_X(x')$'dür.
:::

::: lean thm:vlc-separated
:::

Bu teoreme **ayrılmışlık için değerleme ölçütü** (valuative criterion of separatedness) deriz. İspatın birinci yarısı $f$'nin kuazi ayrılmış olduğunu kullanmaz. İkinci yarıda bu koşula yalnızca $\Delta_X$'i kuazi kompakt yapmak için ihtiyaç vardır. Yerel Noether bir şemadan çıkan her morfizma kuazi ayrılmıştır, dolayısıyla orada koşulu unutabilirsiniz.

::: example ex:vlc-two-origins-again (Yine iki orijin)
$X$, $k$ üzerinde iki orijinli doğru ve $R = k[t]_{(t)}$ olsun. Koordinatı $t$ olan $a$ noktasının @ex:vlc-three-schemes içindeki iki kaldırması vardır. Demek ki $X$ ayrılmış değildir ve bir kapanış hesaplamadık. İspatta $x$, $X$'in jenerik noktası ve $z = (o_1, o_2)$'dir. $z_0$'ın kapanışı $t = u$ doğrusudur ve onun $z$'deki yerel halkası zaten $R$ değerleme halkasıdır.
:::

::: example ex:vlc-not-quasi-separated (Kuazi ayrılmışlık olmadan ölçüt geçersizdir)
$A$, bir yerden sonra sabit olan $\mathbb{N} \to k$ dizilerinin halkası olsun. Her $n \in \mathbb{N}$ için $a_n = 0$ olan diziler bir asal ideal oluşturur, son değeri $0$ olan diziler de öyle. Bu noktalara $n$ ve $\infty$ deriz.

*Bütün noktalar bunlardır ve her yerel halka $k$'dir.* $\mathfrak{p}$, bir $n$ noktası olmayan bir asal olsun. $n$'deki elemanı $1$, öteki yerlerdeki elemanı $0$ olan $e_n$ dizisi $e_n(1 - e_n) = 0$'ı sağlar. $1 - e_n \in \mathfrak{p}$ ise, $a_n = 0$ için $a = a(1 - e_n)$ olduğundan, $\mathfrak{p}$, $n$'nin maksimal idealini içerir. Demek ki bütün $n$'ler için $e_n \in \mathfrak{p}$'dir. Bu elemanlar $\infty$'un idealini üretir ve o maksimaldir. $a$'nın bir noktadaki değeri $0$ ise, $a$, oradaki değeri $1$ olan bir idempotent tarafından sıfırlanır. Demek ki $a$ yerel halkada $0$'dır ve yerel halka $k$'dir.

$\operatorname{Spec} A$'nın iki kopyasını $\infty$'un tümleyeni boyunca birim dönüşümle yapıştırın ve sonuca $X$ deyin. Yerel halkaları $k$'dir ve aşikâr olanlar dışında özelleşmesi yoktur. $c : \operatorname{Spec} R \to X$, $\operatorname{Spec} k$ üzerindeki bir diyagramın bir kaldırması ve $x$, kapalı noktanın görüntüsü olsun. O zaman jenerik noktanın görüntüsü de $x$'tir, dolayısıyla $x$, $a$ ile verilmiştir. @exr:schm-local-maps gereğince $c$, bir $\mathcal{O}_{X,x} = k \to R$ homomorfizmasından gelir ve bu, $b$ ile verilmiştir. Demek ki en çok bir kaldırma vardır. Ama iki afin parça sonsuz ayrık $\mathbb{N}$ kümesinde kesişir. Bu küme kuazi kompakt değildir, dolayısıyla afin değildir. @prop:vlc-affine-intersection gereğince $X$, $k$ üzerinde ayrılmış değildir.
:::

$k[t]_{(t)}$ gibi değerleme halkalarını ele almak, bütün değerleme halkalarını ele almaktan kolaydır. Yerel Noether bir taban için bunlar yeter. $S$ yerel Noether ve $f : X \to S$ yerel sonlu tipli olsun. *Ayrık* bir $R$ değerleme halkasıyla her değerleme diyagramının en çok bir kaldırması varsa $f$ ayrılmıştır. Bunu burada ispatlamıyoruz [@stacksproject2026, Etiket 0207]. İspat, @thm:dede-existence teoreminin Noether halkaları için daha keskin biçimiyle, aynıdır.

::: check chk:vlc-valuative-separated
1. Afin şemaların bir $X \to S$ morfizmasının her diyagram için neden en çok bir kaldırması vardır? Halkalarla akıl yürütün.
2. @thm:vlc-separated ispatında, $R$ için neden $z$'nin $z_0$'ın kapanışı üzerindeki yerel halkasını alamayız?
3. $f : X \to S$ için her değerleme diyagramının en çok bir kaldırması olsun ve $U$, $X$'in bir açık alt şeması olsun. $U \to S$ için diyagramların en çok bir kaldırması olduğunu gösterin.
4. @ex:vlc-not-quasi-separated örneğinde köşegenin, iki parçanın çarpımındaki kapanışını bulun.
:::
