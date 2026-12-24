---
title: İlmekler ve bağıntılar
source: content/G17-geometric-group-theory/01-cayley-graphs/04-wmet-loops.md
source_hash: "57fcd6ff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir grubun bağıntıları, Cayley çizgesinin ilmekleridir. Bir sunum bu ilmeklerden bazılarını seçer ve bunların bütün diğerlerini verdiğini söyler. Seçtiği her ilmeğin içine bir disk yapıştırırız ve sonucun deliği olmadığını gösteririz.

## Kapanan kelimeler

$\langle S \mid R \rangle$, $G$'nin bir sunumu olsun (@def:pres-presentation). Yani $R$, $F(S)$ içindeki indirgenmiş kelimelerin bir kümesidir ve $G \cong F(S)/\langle\langle R \rangle\rangle$ olur. Boş kelimeyi $R$'nin dışında bırakırız. Bundan sonra $S$, $G$'ye bir dönüşümü olan bir harfler kümesidir. İki harf aynı elemanı adlandırabilir ve bir harf $1$'i adlandırabilir.

$g$'den başlayıp bir $w$ kelimesini okuyan yol $gw$'de biter. Bu yol ancak ve ancak $G$ içinde $w = 1$ ise, yani $w \in \langle\langle R \rangle\rangle$ ise kapanır. Bu, $g$'ye bağlı değildir. Böylece her $r \in R$ bağıntı sözcüğü, her $g$ köşesinde bir ilmek verir.

@thm:svk-every-group içindeki uzaya *sunum kompleksi* $K$ deriz. Bir $x_0$ köşesi, her $s \in S$ harfi için bir çemberi ve her $r \in R$ için bir diski vardır. Bu disk, $r$'yi okuyan $\varphi_r$ ilmeği boyunca yapıştırılır. Temel grubu $F(S)/\langle\langle R \rangle\rangle \cong G$ olur.

::: definition def:wmet-cayley-complex (Cayley kompleksi)
$\langle S \mid R \rangle$ sunumunun **Cayley kompleksi** (Cayley complex) $X$, $G$ ile $S$'nin Cayley çizgesinden, $g \in G$ ve $r \in R$ olan her $(g, r)$ ikilisi için bir $D_{g,r}$ diski yapıştırılarak yapılır. $D_{g,r}$'nin sınır çemberi $\ell(r)$ eşit yaya bölünür ve $g$'den başlayıp $r$'yi okuyan yol boyunca, her harf için bir yay olacak şekilde ilerler.
:::

::: example ex:wmet-plane-complex (Bir Cayley kompleksi olarak düzlem)
$\mathbb{Z}^2$ grubunun $\langle x, y \mid [x, y] \rangle$ sunumu vardır (@prop:pres-z2). Cayley çizgesi, düzlemdeki kare ızgaradır. $g$'den başlayıp $xyx^{-1}y^{-1}$ kelimesini okuyan yol, sol alt köşesi $g$ olan karenin çevresini dolanır. Böylece $D_{g,r}$ bu kareyi doldurur ve Cayley kompleksi düzlemdir (@fig:wmet-complex). Sunum kompleksi simittir ve düzlem onun evrensel örtüsüdür.
:::

::: figure fig:wmet-complex {fig=g17-wmet-complex width=0.9}
(a) $\langle x, y \mid xyx^{-1}y^{-1} \rangle$ sunumunun sunum kompleksi: bir köşe, iki çember ve karşı kenarları yapıştırılmış bir kare olarak çizilen bir disk. (b) Cayley kompleksinin bir parçası; ayrıtlar $g$'den $gx$'e sağa doğru ve $g$'den $gy$'ye yukarı doğru gider. $g$'de $xyx^{-1}y^{-1}$ kelimesini okuyan ilmek, boyalı $D_{g,r}$ diskini sınırlar. Her köşe, tek bir karenin $g$ köşesidir.
:::

Her $(g, r)$ *ikilisi* için bir disk vardır ve farklı ikililerin sınır çemberi, farklı başlangıç noktalarıyla, aynı olabilir. Bu, $r$ bir öz kuvvet ise olur.

::: example ex:wmet-cyclic-complex (Sonlu devirli gruplar)
$\mathbb{Z}/2 = \langle a \mid a^2 \rangle$ alalım. Cayley çizgesinin köşeleri $1$ ve $a$'dır, iki ayrıtı $e_{1,a}$ ve $e_{a,a}$'dır ve bu ayrıtlar bir çember oluşturur. $D_{1,a^2}$ ve $D_{a,a^2}$ disklerinin her ikisi de bu çemberi doldurur, bu yüzden $X$ bir küredir. Sunum kompleksi projektif düzlemdir ve $X$ onun iki katlı örtüsüdür. $\mathbb{Z}/3 = \langle a \mid a^3 \rangle$ için üç disk bir üçgeni doldurur. Yalnız bir disk olsaydı $\mathbb{Z}/3$ onun merkezini sabit bırakırdı.
:::

## Evrensel örtü

::: theorem thm:wmet-cayley-complex (Cayley kompleksi evrensel örtüdür)
$G$'nin bir $\langle S \mid R \rangle$ sunumunun sunum kompleksi $K$, Cayley kompleksi $X$ olsun.

1. $X$ basit bağlantılıdır.
2. $p \colon X \to K$, her $e_{g,s}$ ayrıtını $s$ çemberinin üzerine ve her $D_{g,r}$ diskini özdeşlikle $r$ diskinin üzerine göndersin. O zaman $p$ bir örtü dönüşümüdür. Böylece $X$, $K$'nin evrensel örtüsüdür.
3. $G$, $X$ üzerinde $k \cdot e_{g,s} = e_{kg,s}$ ve $k \cdot D_{g,r} = D_{kg,r}$ ile etki eder. Bu bir örtü uzayı etkisidir ve yörüngeleri $p$'nin lifleridir.
:::

::: proof
$D_{g,r}$'nin sınırı $r$'yi okuduğu için $p$ dönüşümü yapıştırmaya uyar. Bu yüzden süreklidir. Bir örtü dönüşümü olduğunu gösterelim. $r$ diskinin içindeki noktalar, açık $D_{g,r}$ diskleriyle düzgün örtülür. Diğer noktalar için $W$, $K$'nin çizgesinde $x_0$ merkezli $\frac12$ yarıçaplı açık yuvar ya da açık ayrıtlardan biri olsun. $U \subseteq K$ açık kümesi, $W$'den ve disklerdeki, $\rho > \frac12$ olan ve $e^{i\theta}$ sınır noktası $W$'ye giden bütün $\rho e^{i\theta}$ noktalarından oluşsun.

$W$, $x_0$ merkezli yuvar ise $X$'in çizgesindeki ters görüntüsü, $h$ köşeleri merkezli $\frac12$ yarıçaplı açık $W_h$ yuvarlarının ayrık birleşimidir. Her $W_h$, her $s$ için $e_{h,s}$'nin ilk yarısını ve $e_{hs^{-1},s}$'nin ikinci yarısını içerir, bu yüzden $p$ onu $W$ üzerine birebir örten olarak gönderir. $r = r_ir_i'$ olsun; burada $r_i$, $r$'nin ilk $i$ harfinden oluşur. $D_{g,r}$'nin $i$ harften sonraki köşesi $gr_i$'dedir. Böylece her $r$ ve her $i < \ell(r)$ için $D_{g,r}$ disklerinden tek bir tanesinin $i$ numaralı köşesi $h$'dedir; bu disk $g = hr_i^{-1}$ olandır. $U_h$, $W_h$ ile disklerin bu köşelerdeki parçalarının birleşimi olsun. O zaman $p^{-1}(U)$, $U_h$ kümelerinin ayrık birleşimidir ve $p$ her $U_h$'yi $U$ üzerine birebir örten olarak gönderir. $U_h$ ya da $U$ içindeki bir küme, ancak ve ancak ayrıtlardaki ve disklerdeki ters görüntüleri açıksa açıktır, bu yüzden bu birebir örten dönüşümler homeomorfizmadır. $W$ bir açık ayrıt ise aynı akıl yürütme, her $e_{h,s}$ ayrıtı için bir kümeyle işler.

Madde 1 için $\gamma$, $X$ içinde $1$ köşesinde bir ilmek olsun. @thm:svk-attach-cell bütün disklere aynı anda uygulanırsa, çizgenin $\pi_1$ grubu $\pi_1(X, 1)$ üzerine örten olarak gider. Bu yüzden $\gamma$'nın bir ayrıt yolu olduğunu varsayabiliriz (@thm:svk-graph-free). Bu yol kapanır, bu yüzden okuduğu $w$ kelimesi $G$ içinde $1$'dir. O zaman $w \in \langle\langle R \rangle\rangle$ olur ve $K$ içinde $w$'yi okuyan $p \circ \gamma$ ilmeği sıfıra homotoptur. $p$ bir örtü dönüşümü olduğu için $p_*$ birebirdir (@prop:covr-injective), bu yüzden $\gamma$, $X$ içinde sıfıra homotoptur.

Madde 3'te $k$ elemanı $U_h$'yi $U_{kh}$'ye gönderir ve diğer yaprakları da aynı biçimde permüte eder. $k \ne 1$ için hiçbir yaprak kendisine gitmez, bu yüzden bu bir örtü uzayı etkisidir (@def:covr-action). $e_{g,s}$'nin yörüngesi, etiketi $s$ olan bütün ayrıtlardan oluşur ve aynısı köşeler ve diskler için de geçerlidir, bu yüzden yörüngeler $p$'nin lifleridir.
:::

Hiç bağıntı sözcüğü yoksa $X$, bir serbest grubun Cayley çizgesidir ve teorem bu çizgenin bir ağaç olduğunu söyler. Genel olarak teorem, bağıntı sözcüklerinin disklerinin Cayley çizgesindeki *her* ilmeği doldurduğunu söyler. @sec:wmet-dehn kaç diske ihtiyacınız olduğunu sayar.

## Sonlu sunumlu gruplar

::: definition def:wmet-finitely-presented (Sonlu sunumlu grup)
Bir grubun, $S$ ve $R$'nin sonlu olduğu bir $\langle S \mid R \rangle$ sunumu varsa bu gruba **sonlu sunumlu grup** (finitely presented group) denir.
:::

Sonlu gruplar, sonlu ranklı serbest gruplar ve $\mathbb{Z}^2$ sonlu sunumludur. Sonraki önerme, hiçbir sonlu üreteç kümesinin kötü bir seçim olmadığını gösterir.

::: proposition prop:wmet-fp-generators (Sonlu sayıda bağıntı sözcüğü yeter)
$G$ sonlu sunumlu olsun ve $\langle T \mid Q' \rangle$, $G$'nin $T$'nin sonlu olduğu bir sunumu olsun. O zaman $G = \langle T \mid Q'' \rangle$ olacak şekilde sonlu bir $Q'' \subseteq Q'$ alt kümesi vardır. Özel olarak, $G$'nin her sonlu üreteç kümesi bir sonlu sunumun parçasıdır.
:::

::: proof
$\langle S \mid R \rangle$, $G$'nin sonlu bir sunumu olsun. Her $s \in S$ harfi için $G$'nin aynı elemanını adlandıran bir $\alpha(s) \in F(T)$ kelimesi seçelim. Her $t \in T$ için aynı biçimde bir $\beta(t) \in F(S)$ kelimesi seçelim. Bu seçimler $\alpha \colon F(S) \to F(T)$ ve $\beta \colon F(T) \to F(S)$ homomorfizmalarına genişler (@thm:pres-universal) ve her ikisi de $G$'nin adlandırılan elemanını korur. $Q$ kümesi şu olsun:
$$ Q = \{ \alpha(r) : r \in R \} \cup \{ t^{-1}\alpha(\beta(t)) : t \in T \} , $$ {#eq:wmet-new-relators}
ve $N$, $Q$'nun $F(T)$ içindeki normal kapanışı olsun. $M$, $F(T) \to G$ homomorfizmasının çekirdeği olsun. $Q$'nun her elemanı $1$'i adlandırır, bu yüzden $N \subseteq M$ olur.

Diğer kapsama için $w \in M$ olsun. $N$ modülünde her $t$ harfi $\alpha(\beta(t))$'ye eşittir, bu yüzden $w$, $\alpha(\beta(w))$'ye eşittir. $\beta(w)$ kelimesi $G$ içinde $1$'i adlandırır, bu yüzden $r \in R$ olmak üzere $r^{\pm 1}$ elemanlarının eşleniklerinin bir çarpımıdır. O zaman $\alpha(\beta(w))$, $N$ içinde bulunan $\alpha(r)^{\pm 1}$ elemanlarının eşleniklerinin bir çarpımıdır. Böylece $w \in N$ ve $M = N$ olur.

$Q'$'nün normal kapanışı da $M$'dir. Bu yüzden sonlu sayıdaki $q \in Q$ elemanlarının her biri, $Q'$'nün elemanlarının ve bunların terslerinin sonlu sayıda eşleniğinin bir çarpımıdır. $Q''$, $Q'$'nün bu çarpımlarda geçen elemanlarının sonlu kümesi olsun. O zaman $Q$, $Q''$ kümesinin normal kapanışının içindedir ve bu normal kapanış $M$'nin içindedir. Bu yüzden bu normal kapanış $M$'dir. Son cümle için $Q' = M \setminus \{ 1 \}$ alalım.
:::

Sonlu üreteçli bir grubun sonlu sunumlu olması gerekmez. @sec:wmet-gallery iki üreteci olan lambacı grubunu tanıtır ve Bölüm 6 bu grubun hiçbir sonlu sunumu olmadığını ispatlar.

::: check chk:wmet-loops
1. $\langle x, y \mid [x, y] \rangle$ sunumunun Cayley kompleksinde verilen bir ayrıtı sınırında içeren kaç disk vardır?
2. $\langle a \mid a^5 \rangle$ sunumunun Cayley kompleksinin kaç köşesi, kaç ayrıtı ve kaç diski vardır?
3. $g$'den başlayıp bir $r$ bağıntı sözcüğünün ilk $i$ harfini, yani $r_i$'yi okuyan yol nerede biter ve $r$'nin geri kalanı oradan nereye götürür?
4. @eq:wmet-new-relators ile verilen bağıntı sözcüklerini kullanarak $\mathbb{Z} = \langle a \mid \varnothing \rangle$ sunumundan, $u = a^2$, $v = a^3$, $a = u^{-1}v$ olmak üzere $T = \{ u, v \}$ üreteçlerine geçin.
:::
