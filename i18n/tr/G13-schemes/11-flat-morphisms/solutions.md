---
title: "Çözümler"
source: content/G13-schemes/11-flat-morphisms/solutions.md
source_hash: "59d21f45"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:flm-opening
1. $x^3y^2 = (xy)^2x = t^2x$ ve $xy = t$'dir. Demek ki eleman $t \cdot 1 + t^2 \cdot x + 1 \cdot y^4$'tür.
2. Ancak ve ancak $c \neq 0$ için. O zaman $xy - c$ indirgenemezdir. $c = 0$ için $x \cdot y = 0$'dır. Düzlük farkı görmez: iki durumda da halkanın $k$ üzerinde aynı tabanı vardır.
3. Halka, $k[t]$'nin bir yerelleştirmesi olan $k[t, 1/t]$'dir, dolayısıyla düzdür. Yalnızca $t = 0$ üzerindeki lif boştur.
4. $tx - 1$'in sınıfı. $t$ onu sıfırlar ve $t^2x - t$, $tx - 1$'i bölmediğinden $0$ değildir.
:::

::: answer chk:flm-flat
1. $\mathbb{Z}/6$ modülünün burulması vardır, dolayısıyla $\mathbb{Z}$ üzerinde düz değildir. $A = \mathbb{Z} \times \mathbb{Z}$ için $A/I = \mathbb{Z} \times 0$ modülü $A$'nın bir direkt toplam terimidir, dolayısıyla düzdür. Görüntü hem açık hem kapalıdır.
2. Her $n$ için düzdür. $n \ge 1$ için halka $\mathbb{Z}[1/n]$, $n = 0$ için sıfır halkasıdır. Yalnızca $n = 1$ için sadık düzdür: $n \ge 2$ için $n$'yi bölen asallar eksiktir.
3. Bileşenler $t = 0$, $x = 0$ ve $y = 0$ düzlemleridir. Birincisi $t = 0$ noktasının üzerindedir. Demek ki şema, @prop:flm-curve önermesinin 3. maddesi gereğince, $t$-doğrusu üzerinde düz değildir.
4. Genelde değildir. $X_T \to X$ morfizması $T \to S$'nin taban değişimidir, $X \to S$'ninki değildir. $X = S = \mathbb{A}^1_k$ ve $T$ orijini için bu $T \to S$'dir ve düz değildir.
:::

::: answer chk:flm-dimension
1. $-2 = 3$ bir kare olmadığından $x^2 + 2$ polinomu $5$ modülünde indirgenemezdir. Demek ki $(5, x^2 + 2)$ bir kapalı noktadır ve sayılar $2 = 1 + 1$'dir. $(x)$ asalı $(0)$'ın üzerindedir. Yüksekliği $1$'dir ve $\mathbb{A}^1_{\mathbb{Q}}$ jenerik lifinde bir kapalı noktadır. Sayılar $1 = 0 + 1$'dir.
2. Kaynağın yerel halkası, boyutu $0$ olan $k$'dir. Tabanın boyutu $2$'dir ve lif, boyutu $0$ olan $\operatorname{Spec} k$'dir. Ama $0 \neq 2 + 0$'dır.
3. $(a, b)$ görüntü olsun. O zaman $a = 1 + xy$ ve $b = az + x$'tir. $a \neq 0$ için lif, $z = (b - x)/a$ ile $xy = a - 1$ eğrisidir. $a = 0$ ve $b \neq 0$ için $x = b$ ve $y = -1/b$ elde ederiz ve $z$ serbesttir. $a = b = 0$ için $x = 0$ ve $a = 1$ elde ederiz, dolayısıyla bu lif boştur. Ötekilerin hepsinin boyutu $1$'dir. @eq:flm-equal-dimension, $3 - 2 = 1$ verdiğinden, düz bir morfizmanın boyutu $2$ olan lifi yoktur. (Buradaki morfizma @exr:flm-miracle gereğince düzdür.)
4. Birinci formülde kullanılır. $\dim X$, $x$ noktasında hesaplanır ve bu, $x$'ten geçen bütün bileşenlerin boyutunun $X$'inkiyle aynı olmasını gerektirir. $S$ doğrusu için $\mathbb{A}^1_S$ ve $\mathbb{A}^2_S$'nin ayrık birleşimi bir örnektir. $S$'nin, uzayda bir düzlem ile bir doğrunun birleşimiyle çarpımı da bir başka örnektir.
:::

::: answer chk:flm-generic
1. $a = 6$ alın. $\mathbb{Z}[1/6]$ üzerinde modül $\mathbb{Z}[1/6][x]/(x^2 - x)$'tir ve $1, x$ tabanıyla serbesttir. Rank $2$'dir.
2. Hayır. $\mathbb{Q}_a = \mathbb{Q}$'dur. $\mathbb{Q}$'nun herhangi iki elemanı $\mathbb{Z}[1/a]$ üzerinde bağımlıdır ve $\mathbb{Q}$ tek bir elemanla üretilmez. $\mathbb{Q}$, $\mathbb{Z}$ üzerinde sonlu tipli bir cebir üzerinde sonlu üreteçli bir modül değildir.
3. Görüntü boş değildir, kapalıdır ve @thm:flm-open gereğince açıktır. $S$ bağlantılı olduğundan görüntü $S$'dir.
4. Evet. Halka $\mathbb{Z}$ üzerinde $1, x$ tabanıyla serbesttir, dolayısıyla morfizma düzdür ve sonlu tiplidir.
:::

::: answer chk:flm-smooth
1. Lif $M/tM = k[x]_{(x)}$'tir. $x$ ve $x - t$ elemanlarının ikisinin de görüntüsü $x$'tir ve $x$ ile çarpma birebirdir. Demek ki lemma uygulanır. $t$ elemanının görüntüsü $0$'dır ve lemma uygulanmaz.
2. $\mathbb{Z}[i]$ serbest olduğundan düzdür. $p$ üzerindeki lif $\operatorname{Spec}\mathbb{F}_p[x]/(x^2 + 1)$'dir. $p \neq 2$ için pürüzsüzdür, $p = 2$ için ise $\operatorname{Spec}\mathbb{F}_2[x]/(x + 1)^2$'dir. Demek ki morfizma $(1 + i)$ dışında bütün noktalarda pürüzsüzdür.
3. $\sum_i p_iu_i = 0$ bağıntısının aşikâr olduğu yerde kullanılır. Doğrudaki orijin için $P = A = k[t]$, $J = (t)$ ve $r = 0$ alın. O zaman $J' = tA_{(t)}$, $\mathfrak{p}R'$'nün içindedir, ama $\mathfrak{p}J' = t^2A_{(t)}$, $J'$'den küçüktür.
4. Hayır. $k[t, x]/(x(tx - 1)^2)$ halkası $k[t]$ üzerinde düzdür: $t$'nin sıfırdan farklı hiçbir polinomu sıfır bölen değildir, çünkü $x$ ile ve $tx - 1$ ile aralarında asaldır. $t = 0$ için lif, pürüzsüz olan $\operatorname{Spec} k[x]/(x)$'tir. $t = c \neq 0$ için $x = 1/c$ noktası çift katlı bir noktadır. $x = 1/t$ kötü noktaları $t \to 0$ için sonsuza gider. Kümeleri $X$'te kapalıdır, ama doğrudaki görüntüsü kapalı değildir.
:::

::: answer chk:flm-limits
1. $\mathbb{A}^1$'de $tx = 1$ kapalı alt şeması $t$-doğrusu üzerinde düzdür ve $0$ üzerindeki lifi boştur. Demek ki limit boştur. $(w : x)$ koordinatlarıyla $\mathbb{P}^1$'de denklem $tx = w$'dir. $t = 0$ için bu, $w = 0$'dır, dolayısıyla limit sonsuzdaki noktadır.
2. Paydasız denklem $ty = x$'tir. $k[t, x, y]/(ty - x) \cong k[t, y]$ halkası $k[t]$ üzerinde düzdür. $t = 0$ için $x = 0$, yani $y$-eksenini elde ederiz.
3. $\mathbb{P}^n_k \times C$'nin $Y \times C$ alt şeması $C$ üzerinde düzdür ($Y$, $k$ üzerinde düz olduğundan, @prop:flm-permanence) ve $Z^\ast$'ın bir genişlemesidir. @thm:flm-limit teoremindeki biriciklik gereğince düz kapanıştır. $o$ üzerindeki lifi, $Y$'nin $\kappa(o)$'ya taban değişimidir.
4. $z(xz - ayw) - x(z^2 - a^2w(x + w)) = -aw(yz - ax(x + w))$'dir. Demek ki $h = w(yz - ax(x + w))$, $(I : a^\infty)$'dadır. $a = 0$ için $I$ ideali $(z^2, xz)$ olur ve $h$, bunun içinde olmayan $wyz$ olur. Demek ki $h \notin I$'dır.
:::

::: answer chk:flm-hilbert
1. Bir konik bir düzlemin içindedir ve Hilbert polinomu $2m + 1$'dir. İki aykırı doğrununki $2m + 2$'dir, dolayısıyla bunlar mümkün değildir. $z = x^2 = 0$ çift katlı doğrusu, derecesi $2$ olan bir düzlem eğrisidir ve polinomu $2m + 1$'dir. Bu mümkündür: $z = x^2 - tyw = 0$ alın.
2. $r$ sabitidir. Bağlantılı bir taban üzerindeki düz bir projektif nokta ailesinde, $\dim_{\kappa(s)}\mathcal{O}_{Z_s,z}$ sayılarının $Z_s$'nin $z$ noktaları üzerinden toplamı sabittir.
3. $t \neq 0$ için üç noktanın determinantı $t \neq 0$'dır, dolayısıyla hiçbir doğrusal form onların üzerinde sıfır olmaz. Limit $(1 : 0 : 0)$, $(0 : 1 : 0)$, $(1 : 1 : 0)$ üç noktasından oluşur ve $z$ onların üzerinde sıfır olur. Çelişki yoktur. $J_0$ ideali doğrusal form içermez ve Hilbert fonksiyonu $1, 3, 3, \dots$'tür. Limiti tanımlar, ama limit üzerinde sıfır olan bütün formların idealinden küçüktür. İki ideal büyük derecelerde aynıdır.
4. Hayır. $t = c \neq 0$ için lif, polinomu $1$ olan $x = 0$ noktasıdır. $t = 0$ için, polinomu $m + 1$ olan $\mathbb{P}^1$'dir.
:::

::: answer chk:flm-descent
1. $M = K$'nin $K \to L$ için Amitsur kompleksinde $d(x) = 1 \otimes x - x \otimes 1 = 0$'dır. Demek ki @thm:flm-amitsur gereğince $x$, $K$'den gelir.
2. Çekirdek burulma elemanlarından oluşur. Demek ki dönüşüm, ancak ve ancak $M$'nin burulması varsa birebir değildir. İspatın genel durumu bozulur: $\otimes\,\mathbb{Q}$'dan sonra dizi tamdır, ama $\mathbb{Q}$, $\mathbb{Z}$ üzerinde sadık düz değildir, dolayısıyla bu, dizinin önceden tam olduğunu vermez.
3. Bir $B$-modülü, $A$-modüllerinin bir $(N_1, N_2)$ ikilisidir. $N \otimes B = \prod_{i,j} N_i$ ve $B \otimes N = \prod_{i,j} N_j$'dir, dolayısıyla $\varphi$, $i, j \in \{1, 2\}$ için, $A$-modüllerinin $\varphi_{ij} : N_i \to N_j$ izomorfizmalarının bir ailesidir. Koçevrim koşulu $\varphi_{il} = \varphi_{jl}\varphi_{ij}$'dir. $\varphi_{ii} = \operatorname{id}$ ve $\varphi_{21} = \varphi_{12}^{-1}$ verir. Demek ki bir iniş verisi tek bir $N_1 \to N_2$ izomorfizmasıdır.
4. @eq:flm-cocycle eşitliğini $B \otimes B \otimes B \to B$ çarpması altında geri çekeriz. Üç dönüşümün her biri $\psi$ olur, dolayısıyla $\psi = \psi \circ \psi$'dir. $\psi$ bir izomorfizma olduğundan $\psi = \operatorname{id}$'dir.
:::

::: answer chk:flm-galois
1. $\sigma(cz) = i\bar{c}\bar{z} = \bar{c}\sigma(z)$ ve $\sigma^2(z) = i\,\overline{i\bar{z}} = i(-i)z = z$'dir. $i(1 - i) = 1 + i$ olduğundan sabit kalan vektörler $1 + i$'nin gerçek katlarıdır.
2. $Y = \operatorname{Spec}\mathbb{C}$ alın. $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C} \cong \mathbb{C} \times \mathbb{C}$'dir, dolayısıyla $Y_{\mathbb{C}} \cong X_{\mathbb{C}}$ iki noktadır. $Y$ için eşlenik alma iki noktanın yerlerini değiştirir, $X$ için onları sabit bırakır.
3. $(u : v) \mapsto (u^2 - v^2 : 2uv : u^2 + v^2)$ ile $\mathbb{P}^1_{\mathbb{R}}$'ye izomorftur. Gerçek noktaları vardır, dolayısıyla $Q$'ya izomorf değildir.
4. Etki $L$ üzerinde doğrusaldır, yarı doğrusal değildir. $s \neq \operatorname{id}$ için $s(c) \neq c$ olan bir $c \in L$ vardır ve o zaman $v \neq 0$ için $s(cv) = cv \neq s(c)s(v)$'dir. Burada $V^G = V$'nin $K$ üzerindeki boyutu $n[L : K]$'dir.
:::

::: answer chk:flm-computing
1. $1 - ut$ modülünde $uF = ut(x_0 - tx_1) = x_0 - tx_1$'dir. Demek ki $x_0 - tx_1$, $(I : t^\infty)$'dadır ve bu ideali üretir. $t = 0$ için $x_0$'dır ve limit $(0 : 1)$ noktasıdır.
2. Afin doğruda $F_1 = tx - 1$, $t = 0$ için $-1$ olur ve limit boştur. Sonsuzdaki nokta için $w$ ile form $tx - w$'dir ve $-w$ olur. Demek ki homojen form limiti sonsuzda bulur, öteki ise onu kaybeder.
3. $\omega v^2 = v$ denkleminin çözümleri $0$ ve $\omega^{-1} = \omega^2$'dir. Demek ki $\omega^2$, $\mathbb{F}_2$ üzerinde bir tabandır. @eq:flm-norm koşulu $\omega \cdot \omega^2 = 1$'dir.
4. @prop:flm-limit-hilbert gereğince sayımlar bütün $F_i$ formları için eşittir. Demek ki programda bir hata vardır ya da girdi homojen değildi.
:::

## Alıştırmalar

::: solution exr:flm-integers
$\mathbb{Z}[x]/(2x)$'te $x$ elemanı $0$ değildir ve $2x = 0$'dır. Demek ki bu halkanın burulması vardır ve düz değildir. $\mathbb{Z}[x]/(2x - 1) = \mathbb{Z}[1/2]$ halkası bir yerelleştirmedir. Düzdür, ama $2$ üzerindeki lif boş olduğundan sadık düz değildir. $\mathbb{Z}[x]/(x^2 - 2)$ halkası $1, x$ tabanıyla serbesttir. Demek ki sadık düzdür.
:::

::: solution exr:flm-two-points
İki noktanın ideali $(x(x - t))$'dir. $k[t, x]/(x^2 - tx)$ halkası $k[t]$ üzerinde $1, x$ tabanıyla serbesttir, dolayısıyla düzdür. Limit $x^2 = 0$'dır, yani $0$'da bir çift katlı noktadır. Aynı biçimde $n$ noktanın ideali $\prod_{i = 0}^{n - 1}(x - it)$'dir ve bu, $x$'e göre $n$ dereceli monik bir polinomdur. Bölüm halkası, rankı $n$ olan serbest modüldür ve limit $x^n = 0$'dır.
:::

::: solution exr:flm-fibre-dimensions
$(a, b)$ hedefin bir noktası olsun.

$(x, y) \mapsto (x, xy)$ için: $a \neq 0$ ise lif, boyutu $0$ olan $(a, b/a)$ noktasıdır. $(0, 0)$ üzerinde, boyutu $1$ olan $x = 0$ doğrusudur. $b \neq 0$ olmak üzere $(0, b)$ üzerinde boştur.

$(x, y) \mapsto (x^2, xy)$ için: $a \neq 0$ ise $x^2 = a$ ve $y = b/x$'tir. Bunun boyutu $0$'dır. $(0, 0)$ üzerinde lif $x^2 = xy = 0$'dır, yani bir gömülü noktasıyla $x = 0$ doğrusudur ve boyutu $1$'dir. $b \neq 0$ olmak üzere $(0, b)$ üzerinde boştur.

@cor:flm-equal-dimension gereğince düz bir morfizmanın yalnızca boyutu $2 - 2 = 0$ olan lifleri olurdu. Demek ki ikisi de düz değildir.
:::

::: solution exr:flm-nodal-polynomial
$T = k[w, x, y, z]/I$ olsun. $F(1, 0, 0) = 0$ olduğundan $F \in (x, y)$'dir. $zT$ idealini $x$, $y$ ve $z$ sıfırlar, dolayısıyla bu ideal $m \ge 1$ derecesinde $w^{m - 1}z$ elemanlarıyla gerilir. Bunlar $0$ değildir: $I$'nın, $z$'nin bir polinomu olarak yazılan bir elemanında $z$'nin katsayısı $(x, y) \subseteq k[w, x, y]$'dedir ve $w^{m - 1}$ orada değildir. Demek ki $zT$'nin boyutu her $m \ge 1$ derecesinde $1$'dir.

$T/zT$ bölüm halkası $k[w, x, y]/(F)$'dir. $m \ge d$ için $m$ derecesindeki boyutu şudur:
$$ \binom{m + 2}{2} - \binom{m - d + 2}{2} = dm - \frac{d(d - 3)}{2} . $$
Demek ki $I$'nın Hilbert polinomu $dm - d(d - 3)/2 + 1$'dir. $d = 3$ için, burulmuş kübikteki gibi, $3m + 1$'dir ve @eq:flm-cubic-limit bu durumdur.
:::

::: hint exr:flm-closed-open
$I \to A$'yı $A/I$ ile tensörleyin. $I = I^2$ olan sonlu üreteçli bir ideal, $e^2 = e$ olan bir $e$ elemanıyla üretilir.
:::

::: solution exr:flm-closed-open
1. $\operatorname{Spec} A \subseteq X$ açık ve $I$, $Z$'nin oradaki ideali olsun. $A \to A/I$ için @prop:mph-presentation gereğince $I$ sonlu üreteçlidir. $A/I$, $A$ üzerinde düz olduğundan $I \to A$ kapsaması birebir bir $I \otimes_A A/I = I/I^2 \to A/I$ dönüşümü verir. Bu dönüşüm $0$'dır. Demek ki $I = I^2$'dir. Nakayama lemması gereğince $(1 - e)I = 0$ olan bir $e \in I$ vardır. O zaman $e^2 = e$ ve $I = (e)$'dir. Demek ki $V(I) = V(e) = D(1 - e)$ açıktır.
2. $A = \prod_{n \ge 1}\mathbb{F}_2$ ve $I$, yalnızca sonlu sayıda terimi $1$ olan dizilerin ideali olsun. @exr:flt-not-projective gereğince her $A$-modülü düzdür, dolayısıyla $V(I) \to \operatorname{Spec} A$ düz bir kapalı daldırmadır. $V(I)$'nın açık olduğunu varsayın. O zaman $D(I) = \operatorname{Spec} A \setminus V(I)$ kapalıdır, dolayısıyla kuazi kompakttır. $e_n$, ilk $n$ yerinde $1$ olan dizi olsun. O zaman $D(I) = \bigcup_n D(e_n)$'dir ve $D(e_n)$ kümeleri artar. Demek ki bir $n$ için $D(I) = D(e_n)$'dir. Ama $n + 1$ numaralı yerde $0$ olan dizilerin asalı $D(e_{n + 1})$'dedir ve $D(e_n)$'de değildir. Bu bir çelişkidir.
:::

::: solution exr:flm-node
$s^2(s^2 - 1)^2 = (s^2 - 1)^2 \cdot s^2$'dir, dolayısıyla $y^2 - x^2(x + 1)$, $0$'a gider. $x^i$ ve $x^iy$ elemanları $A$'nın $k$ üzerinde bir tabanını oluşturur. Görüntülerinin $s$'ye göre dereceleri $2i$ ve $2i + 3$'tür. Bu sayıların hepsi birbirinden farklıdır, dolayısıyla dönüşüm birebirdir. $s$, monik $X^2 - (x + 1)$ polinomunun bir sıfırı olduğundan dönüşüm sonludur.

$\mathfrak{m} = (x, y) \subseteq A$ düğümün ideali olsun. $y$, $s(s^2 - 1)$'e gittiğinden, $k[s]$'nin $x$ ve $y$ ile üretilen ideali $(s^2 - 1)$'dir. Demek ki $k[s]/\mathfrak{m}k[s]$'nin $A/\mathfrak{m} = k$ üzerindeki boyutu $2$'dir. $k[s]$, $A$ üzerinde düz olsaydı $k[s]_{\mathfrak{m}}$, $A_{\mathfrak{m}}$ üzerinde serbest (@thm:flt-local-free) ve rankı $2$ olurdu. Ama $s = y/x$, $A$'nın kesirler cismindedir. Demek ki bu cisim üzerindeki rank $1$'dir. Bu bir çelişkidir.
:::

::: solution exr:flm-three-points
1. $k[t, x, y]$'de $J = (x^2 - tx,\ xy,\ y^2 - ty)$ olsun. Bölüm halkası $k[t]$ üzerinde $1, x, y$ ile gerilir. $t \neq 0$ için üç nokta $J$'nin sıfırlarıdır ve $1, x, y$ onların üzerinde bağımsız fonksiyonlardır. Demek ki $1, x, y$, $k[t]$ üzerinde bir tabandır, bölüm halkası düzdür ve $t \neq 0$ üzerinde üç noktanın halkasıdır. Limit $(x^2, xy, y^2)$'dir.
2. Noktalar $y = x^2$ üzerindedir ve $x$-koordinatları $x^3 - t^2x$'in sıfırlarıdır. $2 \neq 0$ olduğundan bunlar $t \neq 0$ için birbirinden farklıdır. $k[t, x, y]/(y - x^2,\ x^3 - t^2x)$ halkası $k[t]$ üzerinde $1, x, x^2$ tabanıyla serbesttir. Limit $(y - x^2,\ x^3)$'tür.

İki limit de halkasının boyutu $3$ olan tek bir noktadır. İzomorf değildirler. Birinci halkada $(x, y)$ maksimal idealinin iki üretece ihtiyacı vardır, çünkü karesi $0$'dır. İkinci halka $k[x]/(x^3)$'tür ve maksimal ideali $x$ ile üretilir.
:::

::: solution exr:flm-generic-fibre
$x \in X$ ve $\operatorname{Spec} A$, $f(x)$'in bir afin açık komşuluğu olsun. $S$'nin $\eta$ jenerik noktasını içerir, çünkü $\eta$ boş olmayan her açık kümededir. $\operatorname{Spec} B$, $x$'in, $\operatorname{Spec} A$'nın içine giden bir afin açık komşuluğu olsun. $S$ indirgenemez olduğundan $\eta$'nın $\mathfrak{p}_0$ asalı $f(x)$'in $\mathfrak{p}$ asalının içindedir. Aşağı inme (@thm:flt-going-down) gereğince $B$'nin $\mathfrak{p}_0$ üzerinde bir asalı vardır. Demek ki $\eta \in f(X)$'tir.

“Sonlu tipli” varsayımını kullanmadık. Orijinin afin doğruya kapsaması sonlu tiplidir ve düz değildir ve jenerik lifle kesişmez.
:::

::: solution exr:flm-squares
1. Her $x^ay^b$ tek terimlisi, yalnız bir biçimde, $1, x, y, xy$'den birinin $x^2$ ve $y^2$'nin bir tek terimlisiyle çarpımıdır. Demek ki bu dört tek terimli $k[x, y]$'nin $k[x^2, y^2]$ üzerinde bir tabanıdır. Serbest bir modül düzdür.
2. Orijin üzerindeki lif $\operatorname{Spec} k[x, y]/(x^2, y^2)$'dir, yani halkasının boyutu $4$ olan tek bir noktadır. $A = k[a, b]$ ile $k[x, y] = A[x, y]/(x^2 - a, y^2 - b)$'dir. Türevlerin determinantı $4xy$'dir. $\operatorname{char} k \neq 2$ ise $f$, $xy \neq 0$ olan noktalarda pürüzsüzdür (@lem:smo-minor). Öteki noktalarda $2x\,dx$ ve $2y\,dy$ türevleri üretmez, dolayısıyla $\Omega \otimes \kappa$, $0$ değildir. Liflerin boyutu $0$'dır, dolayısıyla $f$ orada pürüzsüz değildir. $\operatorname{char} k = 2$ ise $\Omega$, rankı $2$ olan serbest modüldür ve $f$ hiçbir noktada pürüzsüz değildir.
:::

::: solution exr:flm-degree
1. $A$ Noether olmak üzere $\operatorname{Spec} A \subseteq S$ açık ve $f^{-1}(\operatorname{Spec} A) = \operatorname{Spec} B$ olsun. O zaman $B$, $A$-modülü olarak sonlu sunumlu ve düzdür, dolayısıyla yerel serbesttir (@prop:flt-projective). Her noktanın bir açık komşuluğu üzerinde bir tabanı vardır. Demek ki rankı $S$ üzerinde yerel sabit bir fonksiyondur. $S$ bağlantılı olduğundan sabittir. $s$'deki rank $\dim_{\kappa(s)}(B \otimes_A \kappa(s))$'dir ve $B \otimes_A \kappa(s)$, $X_s$ lifinin halkasıdır.
2. $X \neq \varnothing$ ise bir lif boş değildir, dolayısıyla $\deg f \ge 1$'dir. O zaman bütün liflerin halkası $0$'dan farklıdır ve $f$ örtendir. $\deg f = 1$ olsun. $A$'nın bir $\mathfrak{p}$ asalı için $B \otimes_A \kappa(\mathfrak{p})$ halkasının boyutu $1$'dir ve onu $1 \neq 0$ üretir. Nakayama lemması gereğince $B_{\mathfrak{p}} \cong A_{\mathfrak{p}}$'yi $1$ üretir. Demek ki $A_{\mathfrak{p}} \to B_{\mathfrak{p}}$, rankı $1$ olan serbest modüller arasında örten bir dönüşümdür ve birebir örtendir. Bu yüzden $A \to B$ bir izomorfizmadır.
:::

::: hint exr:flm-sequence
2\. madde için $u \in M$, $b_1u \in \mathfrak{m}M$ olacak biçimde olsun. $a_i \in \mathfrak{m}$ ile $b_1u = \sum_i a_iu_i$ yazın. Bu, $M/b_1M$'de bir bağıntıdır ve aşikârdır.
:::

::: solution exr:flm-sequence
1. $M_i = M/(b_1, \dots, b_i)M$ olsun. $i$ üzerine tümevarım kullanıyoruz. $M_i$, $A$ üzerinde düz olsun. $B$ üzerinde sonlu üreteçlidir. Varsayım gereğince $b_{i + 1}$, $M_i/\mathfrak{m}M_i = (M/\mathfrak{m}M)/(b_1, \dots, b_i)(M/\mathfrak{m}M)$ üzerinde birebirdir. @lem:flm-slicing gereğince $M_i$ üzerinde birebirdir ve $M_{i + 1} = M_i/b_{i + 1}M_i$, $A$ üzerinde düzdür.
2. $N = M_i$ ve $b = b_{i + 1}$ olsun. O zaman $N$ ve $N/bN$, $A$ üzerinde düzdür ve $b$, $N$ üzerinde birebirdir. $u \in N$, $bu \in \mathfrak{m}N$ olacak biçimde olsun; demek ki $a_j \in \mathfrak{m}$ ve $u_j \in N$ ile $bu = \sum_j a_ju_j$'dir. $N/bN$'de bu, $\sum_j a_j\bar{u}_j = 0$ verir. @thm:flt-equational gereğince öyle $c_{jl} \in A$ ve $v_l \in N$ vardır ki bütün $l$'ler için $\sum_j a_jc_{jl} = 0$ ve bir $w_j \in N$ için $u_j = \sum_l c_{jl}v_l + bw_j$'dir. Demek ki $bu = \sum_j a_ju_j = b\sum_j a_jw_j$'dir. $b$, $N$ üzerinde birebir olduğundan $u = \sum_j a_jw_j \in \mathfrak{m}N$ elde ederiz. Demek ki $b$, $N/\mathfrak{m}N$ üzerinde birebirdir.
:::

::: hint exr:flm-quotient
$x^2 = xy = y^2 = 0$ noktası üzerindeki lifin boyutunu, kesirler cisimlerinin genişlemesinin derecesiyle karşılaştırın.
:::

::: solution exr:flm-quotient
1. $d$ dereceli bir tek terimli $(-1)^d$ ile çarpılır. $k$'de $1 \neq -1$ olduğundan $R$ halkası, yalnızca derecesi çift sayı olan tek terimlileri bulunan polinomlardan oluşur. Böyle her tek terimli $x^2$, $xy$, $y^2$ tek terimlilerinin bir çarpımıdır. Demek ki $R = k[x^2, xy, y^2]$'dir. $k[x, y]$ halkası $R$ üzerinde, tam olan $x$ ve $y$ ile üretilir, dolayısıyla $R$ üzerinde sonludur.

   $\mathfrak{m} = (x^2, xy, y^2) \subseteq R$ olsun. $k[x, y]/(x^2, xy, y^2)$ halkasının $k$ üzerindeki boyutu $3$'tür. $k[x, y]$, $R$ üzerinde düz olsaydı $k[x, y]_{\mathfrak{m}}$, $R_{\mathfrak{m}}$ üzerinde rankı $3$ olan serbest modül olurdu (@thm:flt-local-free). Rank, $k(x, y)$'nin, $R$'nin $E$ kesirler cismi üzerindeki derecesidir. $y = x \cdot (xy)/x^2 \in E(x)$ ve $x^2 \in E$'dir. Demek ki bu derece en çok $2$'dir. Bu bir çelişkidir.
2. $D(x^2) \subseteq \operatorname{Spec} R$ üzerinde $k[x, y]$ halkası $k[x, y, 1/x^2]$ olur. Her eleman, derecesi çift sayı olan bir parça ile derecesi tek sayı olan bir parçanın toplamıdır ve yalnızca derecesi tek sayı olan terimleri bulunan bir $G$, $x \cdot (xG)/x^2$'dir. Demek ki bu halka $R[1/x^2]$ üzerinde $1, x$ tabanıyla serbesttir. Aynı biçimde $D(y^2)$ üzerinde serbesttir. $(xy)^2 = x^2y^2$ olduğundan $x^2$ ve $y^2$'yi içeren bir asal $\mathfrak{m}$'yi içerir. Demek ki morfizma $\mathfrak{m}$ noktasının dışında düzdür.
:::

::: hint exr:flm-isomorphism
1\. madde için $\mathfrak{p} \supseteq I$ olsun ve $\mathfrak{p}_0 \subseteq \mathfrak{p}$, $I$ üzerinde minimal olsun. $\mathfrak{p}_0 \in Z$ olduğunu gösterin ve $\mathfrak{p}_0 \subseteq \mathfrak{p}$'yi kaldırın. 2\. madde için önce $f$'nin bir homeomorfizma olduğunu gösterin.
:::

::: solution exr:flm-isomorphism
1. $I$, $A \to B/J$'nin çekirdeği olmak üzere, $Z = V(I)$ olduğunu gösteriyoruz. $\mathfrak{p} \in Z$ olsun. $q$ dönüşümü örtendir, dolayısıyla $\mathfrak{p}$, $V(J)$'nin bir asalının görüntüsüdür ve $I$'yı içerir. Tersine $\mathfrak{p} \supseteq I$ olsun. $I$ üzerinde minimal olan bir $\mathfrak{p}_0 \subseteq \mathfrak{p}$ asalı seçin. $A/I \to B/J$ dönüşümü birebirdir, dolayısıyla $(B/J)_{\mathfrak{p}_0} \neq 0$'dır. Bu halkanın bir asalı, $V(J)$'nin, $I$ ile $\mathfrak{p}_0$ arasındaki bir asal üzerinde bulunan bir asalını verir ve o asal $\mathfrak{p}_0$'dır. Demek ki $\mathfrak{p}_0 \in Z$'dir. $\mathfrak{q}$, $\mathfrak{p}$ üzerinde bir asal olsun. Aşağı inme gereğince $\mathfrak{p}_0$ üzerinde bir $\mathfrak{q}_0 \subseteq \mathfrak{q}$ asalı vardır. O zaman $\mathfrak{q}_0 \in q^{-1}(Z) = V(J)$'dir, dolayısıyla $\mathfrak{q} \in V(J)$ ve $\mathfrak{p} \in Z$'dir.
2. $q : Y_K \to Y$ izdüşümü, $\operatorname{Spec} K \to \operatorname{Spec} k$'nin taban değişimi olarak, sadık düzdür. Aynısı $X_K \to X$ için geçerlidir ve $X_K = X \times_Y Y_K$'dir.

   *Birebir örten.* $f_K$ ve $q$ örten olduğundan $f$ örtendir. $y \in Y$ olsun ve $E$, $Y_K$'nin $y$ üzerindeki bir noktasının kalan sınıfı cismi olsun. $f$'nin $\operatorname{Spec} E$'ye taban değişimi, $f_K$'nin bir taban değişimi olduğundan bir izomorfizmadır. Demek ki $X_y \times_{\operatorname{Spec} \kappa(y)} \operatorname{Spec} E$ tek bir noktadır. $X_y$'nin üzerine gider (@exr:fpr-surjective). Demek ki $X_y$ tek bir noktadır.

   *Homeomorfizma.* $F \subseteq X$ kapalı olsun. $X_K = X \times_Y Y_K$ olduğundan $q^{-1}(f(F))$ kümesi, $F$'nin $X_K$'deki ters görüntüsünün $f_K$ altındaki görüntüsüdür. Demek ki kapalıdır. $Y$'nin afin açık kümeleri üzerinde 1. madde gereğince $f(F)$ kümesi kapalıdır. Demek ki $f$ kapalı, sürekli ve birebir örten bir dönüşümdür.

   *İzomorfizma.* $x \in X$ olsun, $V = \operatorname{Spec} A$, $f(x)$'in bir afin açık komşuluğu ve $U \subseteq f^{-1}(V)$, $x$'in bir afin açık komşuluğu olsun. $f(U)$ kümesi açıktır, dolayısıyla $g \in A$ olmak üzere bir $D(g) \ni f(x)$'i içerir. O zaman $f^{-1}(D(g))$, $U$'nun, $g$'nin görüntüsüne ait temel açık kümesidir, dolayısıyla afindir. Demek ki $f$, $f(x)$'in yakınında bir $A_g \to R$ homomorfizmasıyla verilir. Bu, $\otimes_k K$'den sonra, yani $A_g \to A_g \otimes_k K$ sadık düz taban değişiminden sonra bir izomorfizma olur. @prop:flt-faithful-module gereğince bir izomorfizmadır.
:::

::: hint exr:flm-finite
$B \otimes_A A'$'nün her elemanı sonlu bir $\sum_i b_i \otimes a_i'$ toplamıdır.
:::

::: solution exr:flm-finite
1. $B \otimes_A A'$, $A'$ üzerinde sonlu sayıda elemanla üretilsin. Bunların her biri, $b_i \in B$ olmak üzere sonlu bir $\sum_i b_i \otimes a_i'$ toplamıdır. $N \subseteq B$, bütün bu $b_i$'lerin ürettiği $A$-alt modülü olsun. O zaman $N \otimes_A A' \to B \otimes_A A'$ örtendir. Demek ki $(B/N) \otimes_A A' = 0$'dır ve $A'$ sadık düz olduğundan $B/N = 0$'dır. Bu yüzden $B = N$, $A$ üzerinde sonludur.
2. $A = \mathbb{Z}[\sqrt{-5}]$, $w = 1 + \sqrt{-5}$ ve $M = (2, w)$ olsun. Bu ideal esas ideal değildir (@sec:lbd-opening). $w\bar{w} = 6$ olduğundan, $2 = w\bar{w}/3$ gereğince $M_3 = wA_3$'tür. Ayrıca $M_2 = A_2$'dir. $A' = A_2 \times A_3$ olsun. $2$ ve $3$ sayıları birim ideali üretir, dolayısıyla $A \to A'$ sadık düzdür. $M \otimes_A A' = M_2 \times M_3$ modülü $A'$ üzerinde rankı $1$ olan serbest modüldür.
:::

::: hint exr:flm-real-forms
$Y_{\mathbb{C}}$'nin eşlenik almasını $v \mapsto \bar{v}$ ile bileştirin ve @cor:lbd-automorphisms sonucunu kullanın. 3\. madde için $\mathbb{C}^2$'nin $e_1$, $M\bar{e}_1$ biçiminde bir tabanını seçin.
:::

::: solution exr:flm-real-forms
1. $c_Y$, $\mathbb{P}^1_{\mathbb{C}}$ şemasının bir otomorfizması olarak, $Y_{\mathbb{C}}$'nin eşlenik alması ve $c_0$, $v \mapsto \bar{v}$ olsun. O zaman $c_Y \circ c_0$, $\mathbb{C}$ üzerinde bir otomorfizmadır. @cor:lbd-automorphisms gereğince, $M \in \operatorname{GL}_2(\mathbb{C})$ ile $v \mapsto Mv$'dir. Demek ki $c_Y$, $v \mapsto M\bar{v}$'dir. $c_Y^2 = \operatorname{id}$'den, $\lambda \in \mathbb{C}^\times$ ile $M\overline{M} = \lambda \cdot 1$ elde ederiz. O zaman $\overline{M} = \lambda M^{-1}$'dir, dolayısıyla $\overline{M}M = \lambda \cdot 1$ de geçerlidir. Bu denklemin karmaşık eşleniği $M\overline{M} = \bar{\lambda} \cdot 1$'dir. Demek ki $\lambda = \bar{\lambda}$'dır. $c \in \mathbb{C}^\times$ için $cM$ matrisi $\mathbb{P}^1_{\mathbb{C}}$ üzerinde aynı dönüşümü verir ve $\lambda$'yı $\lvert c \rvert^2\lambda$ yapar. Demek ki $\lambda = \pm 1$ alabiliriz.
2. $\lambda = 1$ olsun. O zaman $\sigma(v) = M\bar{v}$, $\mathbb{C}^2$ üzerinde bir yarı doğrusal etkidir. @thm:flm-galois gereğince $\mathbb{C}^2$'nin sabit kalan vektörlerden oluşan bir tabanı vardır. $g$, sütunları bunlar olan matris olsun; demek ki $M\bar{g} = g$'dir. O zaman $c_Y(gv) = M\bar{g}\bar{v} = g\bar{v}$'dir. Demek ki $\mathbb{P}^1_{\mathbb{C}}$'nin $g$ otomorfizması $c_0$'ı $c_Y$'ye dönüştürür. @prop:flm-galois-morphisms gereğince bir $\mathbb{P}^1_{\mathbb{R}} \to Y$ izomorfizmasından gelir.
3. $\lambda = -1$ ve $J(v) = M\bar{v}$ olsun. Demek ki $J$ yarı doğrusaldır ve $J^2 = -\operatorname{id}$'dir. $e_1 \neq 0$ ve $e_2 = J(e_1)$ alın. $e_2 = ce_1$ ise $-e_1 = J(e_2) = \bar{c}e_2 = \lvert c \rvert^2e_1$ olur ve bu olanaksızdır. Demek ki $e_1, e_2$ bir tabandır. $g$, sütunları $e_1, e_2$ olan matris olsun. O zaman
   $$ J(ze_1 + we_2) = \bar{z}e_2 - \bar{w}e_1 , $$
   dolayısıyla @ex:flm-real-structure örneğinin $j(z, w) = (-\bar{w}, \bar{z})$ dönüşümüyle $J(gv) = g\,j(v)$'dir. @ex:flm-conic gereğince $j$, $Q$ koniğinin eşlenik almasıdır. 2\. maddedeki gibi $Q \cong Y$ elde ederiz.

   Demek ki her form $\mathbb{P}^1_{\mathbb{R}}$'ye ya da $Q$'ya izomorftur. Bu ikisi izomorf değildir, çünkü $Q$'nun gerçek noktası yoktur.
:::

::: hint exr:flm-miracle
2\. madde için $x_1$, bir düzenli parametre sisteminin ilk elemanı, $A_1 = A/x_1A$ ve $B_1 = B/x_1B$ olsun. $\mathfrak{m} \otimes_A B$'yi $\mathfrak{m}/x_1A \otimes_{A_1} B_1$ ile karşılaştırın.
:::

::: solution exr:flm-miracle
1. $e = \dim B/\mathfrak{m}B$ olsun ve $y_1, \dots, y_e \in \mathfrak{n}$, $B/\mathfrak{m}B$'nin bir parametre sistemine gitsin. O zaman $B/(x_1, \dots, x_d, y_1, \dots, y_e)$ sonlu uzunlukludur. Bu elemanların sayısı $d + e = \dim A + \dim B/\mathfrak{m}B = \dim B$'dir. Demek ki $B$'nin bir parametre sistemidirler.
2. $d$ üzerine tümevarım kullanıyoruz. $d = 0$ için $A$ halkası bir cisimdir. $d \ge 1$, $A_1 = A/x_1A$ ve $B_1 = B/x_1B$ olsun. $A_1$ halkası, boyutu $d - 1$ olan düzenli bir halkadır (@prop:rlr-quotient). 1\. madde ve kullanabileceğimiz olgu gereğince $x_1, \dots, x_d, y_1, \dots, y_e$, $B$ üzerinde bir düzenli dizidir. Demek ki $x_1$, $B$ üzerinde bir sıfır bölen değildir. $B_1$ halkasının boyutu $d + e - 1$'dir. $x_2, \dots, x_d, y_1, \dots, y_e$ elemanları onun bir parametre sistemi ve onun üzerinde bir düzenli dizidir. Demek ki $B_1$ Cohen-Macaulay'dir. Ayrıca $B_1/\mathfrak{m}B_1 = B/\mathfrak{m}B$'dir. Tümevarım gereğince $B_1$, $A_1$ üzerinde düzdür.

   @exr:flt-local-criterion gereğince $\mathfrak{m} \otimes_A B \to B$'nin birebir olması yeter. $z$ çekirdekte olsun. $z$'nin $(\mathfrak{m}/x_1A) \otimes_A B = (\mathfrak{m}/x_1A) \otimes_{A_1} B_1$'deki görüntüsü $B_1$'de $0$'a gider. $B_1$, $A_1$ üzerinde düz olduğundan bu dönüşüm birebirdir. Demek ki $z$'nin görüntüsü $0$'dır ve $z$, $x_1A \otimes_A B$'den gelir. Bu yüzden $b \in B$ olmak üzere $z = x_1 \otimes b$'dir. $z$'nin $B$'deki görüntüsü $x_1b = 0$'dır, dolayısıyla $b = 0$ ve $z = 0$'dır.
3. $x \in X$ ve $s = f(x)$ olsun. $\mathcal{O}_{S,s}$ ve $\mathcal{O}_{X,x}$ halkaları düzenlidir (@thm:smo-regular). Düzenli bir yerel halka Cohen-Macaulay'dir: bir düzenli parametre sistemi için @prop:rlr-quotient önermesindeki bütün bölüm halkaları tamlık bölgesidir (@thm:rlr-domain), dolayısıyla bu sistem bir düzenli dizidir. @prop:kpit-fibre-dimension gereğince $\dim\mathcal{O}_{X,x} \le \dim\mathcal{O}_{S,s} + \dim\mathcal{O}_{X_s,x}$'tir. Öteki eşitsizlik için @cor:flm-equal-dimension sonucunun ispatındaki üç formülü kullanıyoruz. Şunu verirler:
   $$ \dim\mathcal{O}_{X_s,x} = \dim_x X_s - \operatorname{trdeg}_{\kappa(s)}\kappa(x) \le \dim X - \dim S - \operatorname{trdeg}_{\kappa(s)}\kappa(x) = \dim\mathcal{O}_{X,x} - \dim\mathcal{O}_{S,s} . $$
   Demek ki eşitlik geçerlidir ve 2. madde $\mathcal{O}_{X,x}$'in $\mathcal{O}_{S,s}$ üzerinde düz olduğunu gösterir.
:::

::: solution exr:flm-random
1. Katsayıları $\{-2, \dots, 2\}$'de olan bir çalıştırma, iki doğrusal form için her zaman, iki doğrusal formu olan ve Hilbert fonksiyonu $m + 1$ olan bir limit verdi. Bir doğrusal ve bir kuadratik form için bu fonksiyon her zaman $2m + 1$ idi. Nedeni şudur. $t \neq 0$ için iki bağımsız doğrusal form, Hilbert fonksiyonu $m + 1$ olan bir doğru tanımlar ve @eq:flm-limit-hilbert uygulanır. $1$ derecesinde $J_0$ idealinin iki bağımsız doğrusal formu vardır ve bu iki form zaten $m + 1$ fonksiyonunu verir. Demek ki limit bir doğrudur. Aynı biçimde koniklerin limiti, tek bir doğrusal form ve tek bir kuadratik formla verilen bir koniktir.
2. $x - ty$ ve $x - tz$ alın. $t = 0$ için iki denklem de $x = 0$, yani bir düzlem olur. Ama $t(z - y)$ bunların farkıdır, dolayısıyla $z - y$ doygunlaştırmadadır. Program $J_0 = (x,\ y - z)$'yi, yani bir doğru verir. $x - ty = 0$, $x^2 - twz = 0$ koniği için $J_0 = (x,\ wz)$'yi, yani iki doğru verir.
:::

::: solution exr:flm-lean
Mathlib'de `Module.Flat.baseChange` teoremi vardır. Onu $A \to B$ için, sonra $B \to C$ için kullanıyoruz.

```lean
import Mathlib.RingTheory.Flat.Stability

open TensorProduct

example (A B C M : Type*) [CommRing A] [CommRing B] [CommRing C] [Algebra A B] [Algebra B C]
    [AddCommGroup M] [Module A M] [Module.Flat A M] : Module.Flat C (C ⊗[B] (B ⊗[A] M)) := by
  have h : Module.Flat B (B ⊗[A] M) := Module.Flat.baseChange A B M
  exact Module.Flat.baseChange B C (B ⊗[A] M)
```

Kâğıt üzerinde: bir $N$ $B$-modülü için $N \otimes_B (B \otimes_A M) = N \otimes_A M$'dir. $B$-modüllerinin birebir bir dönüşümü, $A$-modüllerinin birebir bir dönüşümüdür, dolayısıyla birebir kalır. Bu, @prop:flt-base-change önermesidir.
:::
