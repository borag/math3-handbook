---
title: "Bir CW kompleksinin temel grubu"
source: content/G5-algebraic-topology/05-cw-complexes-surfaces/04-cw-fundamental-group.md
source_hash: "17d47b16"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 3 bir çizgenin grubunu (@thm:svk-graph-free), diskler yapıştırmanın etkisini (@thm:svk-attach-cell) ve boyutu $3$ ya da daha büyük olan hücrelerin hiçbir şeyi değiştirmediğini (@prop:svk-higher-cells) buldu. Bir CW kompleksi için bu üç sonuç birbirine uyar. Grup yalnızca $2$-iskelete bağlıdır ve hücreler bir sunum verir: bir maksimal ağacın dışındaki her ayrıt için bir üreteç ve her $2$-hücre için bir bağıntı.

## Bağlantılı kompleksler

::: lemma lem:cw-connected (Bağlantılı kompleksler) {lean="none: this library has not stated it yet"}
Boş olmayan bir $X$ CW kompleksi için şunlar denktir.

1. $X$ bağlantılıdır.
2. $X$ yol bağlantılıdır.
3. $X^1$ $1$-iskeleti bağlantılı bir çizgedir.
:::

::: proof
Yol bağlantılı bir uzay bağlantılıdır, bu yüzden 2, 1'i gerektirir.

3'ü varsayın. $X$'in her $x$ noktasının bir $0$-hücreye bir yolla birleştiğini, $x$'i içeren açık hücrenin $n$ boyutu üzerinde tümevarımla gösteriyoruz. $n = 0$ için gösterilecek bir şey yoktur. $n \ge 1$ için $x = \Phi_\alpha(y)$ yazın. $D^n$'de bir doğru parçası $y$'yi $S^{n-1}$'in bir $z$ noktasına birleştirir, bu yüzden $\Phi_\alpha$ onu $x$'ten $\varphi_\alpha(z)$'ye giden bir yola gönderir. $\varphi_\alpha(z)$ noktası daha düşük boyutlu bir hücrenin içindedir. $X^1$ bağlantılı olduğundan iki $0$-hücre $X^1$'de bir yolla birleşir. Demek ki 3, 2'yi gerektirir.

1'i varsayın. $X^1$ çizgesi, açık ve kapalı alt çizgeler olan bileşenlerinin ayrık birleşimidir (@sec:svk-graphs). Her $c$ bileşeni için, farklı $c$'ler için ayrık olan, birleşimleri $X^n$ olan ve $X^n_c \cap X^{n-1} = X^{n-1}_c$ koşulunu sağlayan açık ve kapalı $X^n_c \subseteq X^n$ kümeleri kuruyoruz. $X^1_c = c$ olsun. $n \ge 2$ için $S^{n-1}$ küresi bağlantılıdır, bu yüzden her $\varphi_\alpha$ yapıştırma dönüşümünün görüntüsü, açık ve kapalı $X^{n-1}_c$ kümelerinden birinin içindedir. $X^n_c$, $X^{n-1}_c$ ile onun içine yapıştırılan açık $n$-hücrelerin birleşimi olsun. $X^{n-1}$ içindeki ters görüntüsü $X^{n-1}_c$'dir ve her $D^n_\alpha$ yuvarı içindeki ters görüntüsü ya yuvarın tamamıdır ya da boştur. Demek ki @lem:cw-attach lemmasının 3. maddesi gereğince $X^n_c$ kapalıdır; öteki $X^n_{c'}$ kümelerinin birleşimi olan tümleyeni de kapalıdır. $X_c$, $X^n_c$ kümelerinin birleşimi olsun. @def:cw-complex tanımının 3. koşulu gereğince $X_c$ ve tümleyeni $X$ içinde kapalıdır. $X$ bağlantılı olduğundan tek bir $c$ bileşeni vardır ve bu 3'tür.
:::

## 2-iskelet

::: theorem thm:cw-two-skeleton (Grup 2-iskelettedir) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
$X$ bağlantılı bir CW kompleksi ve $x_0$ bir $0$-hücre olsun. $X^2 \to X$ içerme dönüşümü bir $\pi_1(X^2, x_0) \to \pi_1(X, x_0)$ izomorfizması indükler.
:::

::: proof
$n \ge 2$ için $X^n$ iskeleti, $1$-iskeleti $X$'inkiyle aynı olan bir CW kompleksidir, bu yüzden @lem:cw-connected gereğince yol bağlantılıdır. $n \ge 3$ için $X^n$ uzayı, $X^{n-1}$'den $n$ boyutlu hücreler yapıştırarak elde edilir. Bir hücre ailesi için @prop:svk-higher-cells gereğince içerme dönüşümü bir $\pi_1(X^{n-1}, x_0) \to \pi_1(X^n, x_0)$ izomorfizması indükler. Tümevarımla, $X^2 \to X^n$ içerme dönüşümü her $n \ge 2$ için bir izomorfizma indükler.

@lem:cw-topology lemmasının 1. maddesi gereğince her $X^n$, $X$'in bir alt uzayıdır. Demek ki $X$'e giden ve görüntüsü $X^n$ içinde olan bir dönüşüm, $X^n$'ye giden sürekli bir dönüşümdür. $\gamma$, $X$'te $x_0$'da bir ilmek olsun. Görüntüsü kompakttır, bu yüzden @thm:cw-compact-finite gereğince bir $X^n$ içindedir. $\pi_1(X^n)$'deki sınıfı $\pi_1(X^2)$'den gelir, bu yüzden teoremdeki dönüşüm örtendir. $\gamma$, $X^2$'de bir ilmek ve $H \colon I \times I \to X$, $\gamma$'dan sabit ilmeğe uçları sabit bir homotopi olsun. $H$'nin görüntüsü kompakttır, bu yüzden bir $X^n$ içindedir. O zaman $\pi_1(X^n)$'de $[\gamma] = 1$ olur ve dolayısıyla $\pi_1(X^2)$'de $[\gamma] = 1$ olur. Böylece dönüşüm birebirdir.
:::

Asıl nokta, ilmeklerin ve homotopilerin kompaktlığıdır. Sonlu $N$ boyutlu bir kompleks için tümevarım $X^N = X$'te biter ve kompakt kümelerle yapılan akıl yürütmeye gerek kalmaz.

## Hücrelerden bir sunum

$X$ bağlantılı bir CW kompleksi ve $T$, $X^1$ çizgesinin bir maksimal ağacı olsun (@lem:svk-maximal-tree). Bir $x_0$ $0$-hücresini sabitleyin. Bir $v$ köşesi için $p_v$, $T$'de $x_0$'dan $v$'ye giden bir yol olsun. $v$'den $w$'ye giden bir $e$ ayrıtı için $\gamma_e = p_v \cdot e \cdot \bar{p}_w$ ilmeği, @thm:svk-graph-free teoremindeki ilmektir. Bir $\beta$ $2$-hücresi için $X^1$'de $x_0$'dan $\varphi_\beta(1)$'e giden bir $h_\beta$ yolu seçin. $h_\beta \cdot \varphi_\beta \cdot \bar{h}_\beta$'nın $\pi_1(X^1, x_0)$'daki sınıfı, $T$'nin dışındaki $e$ ayrıtları için $[\gamma_e]$ sınıflarında bir $r_\beta$ kelimesidir.

::: proposition prop:cw-presentation (Hücrelerden bir sunum) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
Bu gösterimle $\pi_1(X, x_0)$'ın, $T$'nin dışındaki her $e$ ayrıtı için bir üreteci ve her $\beta$ $2$-hücresi için bir $r_\beta$ bağıntısı olan sunumu vardır.
:::

::: proof
@thm:cw-two-skeleton gereğince $X$'in yerine $X^2$'yi koyabiliriz. $\pi_1(X^1, x_0)$ grubu $[\gamma_e]$ sınıfları üzerinde serbesttir (@thm:svk-graph-free). $X^2$ uzayı, $X^1$'den $2$-hücreleri yapıştırarak elde edilir. Birçok disk için @thm:svk-attach-cell gereğince $\pi_1(X^2, x_0)$, bu serbest grubun $r_\beta$ kelimelerinin normal kapanışına göre bölüm grubudur.
:::

Yapıştırma dönüşümü ayrıtlar boyunca gittiğinde $r_\beta$ kelimeleri doğrudan okunabilir. $\varphi_\beta$'nın $e_1^{\epsilon_1}, \ldots, e_k^{\epsilon_k}$ ayrıtları boyunca bu sırayla bir kez gittiğini varsayın; burada $\epsilon_i = \pm 1$ yönü verir. $v_0, v_1, \ldots, v_k = v_0$, geçtiği köşeler olsun, $v_0 = \varphi_\beta(1)$ olsun ve $h_\beta = p_{v_0}$ seçin. O zaman ilmek, $p_{v_{i-1}} \cdot e_i^{\epsilon_i} \cdot \bar{p}_{v_i}$ ilmeklerinin çarpımına homotoptur, çünkü ortadaki her $\bar{p}_{v_i} \cdot p_{v_i}$ sadeleşir. $T$'deki bir $e_i$ ayrıtı için çarpan, büzülebilir olan ağaçta bir ilmektir, bu yüzden çarpan $1$'dir. $T$'nin dışındaki bir ayrıt için çarpan $[\gamma_{e_i}]^{\epsilon_i}$'dir. Demek ki $r_\beta$ bağıntısı, $\beta$'nın sınırı boyunca giden ayrıtların kelimesinin, $T$'nin ayrıtları silinmiş hâlidir.

::: example ex:cw-presentations (Projektif uzaylar)
$n \ge 2$ için $\mathbb{R}P^n$ uzayının her boyutta bir hücresi vardır (@prop:cw-projective). $1$-iskeleti, bir köşeli ve bir $a$ ayrıtlı bir çemberdir ve ağaç bu köşedir. $2$-hücre $a a$ boyunca yapıştırılır. Demek ki, @ex:svk-cyclic örneğindeki gibi, $\pi_1(\mathbb{R}P^n) \cong \langle a \mid a^2 \rangle \cong \mathbb{Z}/2$ olur. Aynısı $\mathbb{R}P^\infty$ için de geçerlidir. $\mathbb{C}P^n$'nin $1$-iskeleti bir noktadır, bu yüzden $\mathbb{C}P^n$ basit bağlantılıdır. Bağlantılı sonlu bir CW kompleksinin grubunun sonlu bir sunumu vardır. @thm:svk-every-group gereğince her grup, boyutu en çok $2$ olan bir CW kompleksinin grubudur.
:::

Sunum yapıya bağlıdır, ama grup değildir. Simit bunu, @fig:cw-skeleta içindeki daha ince yapıyla gösterir.

::: example ex:cw-torus-presentation (Dört kareden simit)
@fig:cw-skeleta içindeki köşeleri, $2$ modülünde okunan $i, j \in \{ 0, 1 \}$ için $v_{ij}$ ile indeksleyin. $h_{ij}$, $v_{ij}$'den $v_{i+1, j}$'ye giden ayrıt, $u_{ij}$ ise $v_{ij}$'den $v_{i, j+1}$'e giden ayrıt olsun. Köşesi $v_{ij}$ olan $s_{ij}$ karesi $h_{ij} u_{i+1, j} h_{i, j+1}^{-1} u_{ij}^{-1}$ boyunca yapıştırılır. $h_{00}$, $u_{00}$ ve $u_{10}$ ayrıtlı $T$ ağacını alın. Beş üreteç $h_{10}$, $h_{01}$, $h_{11}$, $u_{01}$ ve $u_{11}$'dir. Dört kelimeden $T$'nin ayrıtlarını silin:
$$ s_{00} \colon h_{01}^{-1} , \qquad s_{10} \colon h_{10} h_{11}^{-1} , \qquad s_{01} \colon h_{01} u_{11} u_{01}^{-1} , \qquad s_{11} \colon h_{11} u_{01} h_{10}^{-1} u_{11}^{-1} . $$
İlk üç bağıntı $h_{01} = 1$, $h_{11} = h_{10}$ ve $u_{11} = u_{01}$ verir. $a = h_{10}$ ve $b = u_{01}$ ile son bağıntı $a b a^{-1} b^{-1}$ olur. Demek ki grup, @prop:svk-surfaces önermesindeki gibi, $\langle a, b \mid a b a^{-1} b^{-1} \rangle \cong \mathbb{Z}^2$'dir.
:::

## Buket olarak çizgeler

Boyutu en çok $1$ olan bir CW kompleksi bir çizgedir. @thm:cw-hep teoreminin homotopi genişleme özelliği artık sonsuz çizgeleri de kapsar. Sonraki önerme, Bölüm 3'ün çözülmüş @exr:svk-tree-contractible alıştırmasını da kullanır: her ağaç büzülebilirdir.

::: proposition prop:cw-graph-bouquet (Bir çizge homotopi farkıyla bir bukettir) {lean="none: Mathlib has no bouquet of circles"}
$X$, boyutu en çok $1$ olan bağlantılı bir CW kompleksi ve $T$ bir maksimal ağaç olsun. O zaman $X$, $T$'nin dışındaki ayrıtlarla indekslenmiş çember buketinin homotopi tipine sahiptir (@def:svk-bouquet).
:::

::: proof
$T$ ağacı bir alt çizgedir, bu yüzden bir alt komplekstir. @exr:svk-tree-contractible gereğince, sonlu olduğunda da @lem:htpy-tree gereğince, büzülebilirdir. @prop:cw-quotient-contractible gereğince $X \to X/T$ bölüm dönüşümü bir homotopi denkliğidir. Ağaç bütün köşeleri içerir, bu yüzden $X/T$'nin tek bir köşesi vardır ve $T$'nin dışındaki her ayrıt, bu köşeden geçen bir çember olur (@prop:spq-circle).
:::

Bu, @def:svk-bouquet tanımından sonraki açıklamadır; artık homotopi genişleme özelliği aynı anda bütün ayrıtlar için ispatlanmıştır. $V$ köşeli ve $E$ ayrıtlı sonlu bir çizge için buketin, @cor:svk-graph-rank sonucundaki gibi, $E - V + 1$ çemberi vardır. $F_2$'nin Cayley çizgesi bir ağaçtır, bu yüzden büzülebilirdir ve buket bir noktadır.

::: check chk:cw-fundamental-group
1. Bir $X$ CW kompleksinin bir $0$-hücresi, $a$, $b$, $c$ olan üç $1$-hücresi ve $a b c$ ve $a c b$ boyunca yapıştırılmış iki $2$-hücresi vardır. $\pi_1(X)$'in bir sunumunu yazın. Grup değişmeli midir?
2. @thm:cw-two-skeleton ve @ex:cw-sphere-one-cell içindeki yapı kullanılırsa, $n \ge 2$ için $S^n$ neden basit bağlantılıdır?
3. @ex:cw-torus-presentation içinde bunun yerine $h_{00}$, $h_{01}$ ve $u_{00}$ ayrıtlı ağacı alın. Şimdi üreteçler hangi ayrıtlardır?
:::
