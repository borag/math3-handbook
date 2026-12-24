---
title: "Çözümler"
source: content/A10-homological-algebra/01-chain-complexes/solutions.md
source_hash: "37f35ad7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:chcx-opening
1. $\mathbb{F}_2$'de $n = 0$, $n$'nin çift sayı olması demektir. Demek ki $H^0$'ın tabanı $1, x^2, x^4, \dots$, $H^1$'in tabanı $x\,dx, x^3\,dx, x^5\,dx, \dots$'tir.
2. Çekirdek $\{0, 2, 4, 6\}$, görüntü $\{0, 4\}$'tür. Bölüm grubu $\mathbb{Z}/2$'dir.
:::

::: answer chk:chcx-complexes
1. $C_2$'nin derecesi $-2$, $C_1$'in derecesi $-1$, $C_0$'ın derecesi $0$'dır.
2. @prop:chcx-euler gereğince $2 - 5 + 2 = -\dim H^1$'dir. Demek ki $\dim H^1 = 1$'dir.
3. Birincisi, @eq:chcx-two-sequences dizilerinin ikincisiyle, tanımdır. İkincisi @eq:chcx-four-term dizisinin sol ucudur.
:::

::: answer chk:chcx-covers
1. Her $Y$ modülü için serbest bir modülden gelen örten bir $F \to Y$ dönüşümü vardır; örneğin $Y$'nin her elemanı için bir taban elemanı alınabilir. $p$ ve $y$'nin onunla bileşkesini alın. $F \to Y \to X$ bileşkesi yine örtendir.
2. $f'$'nün mono olması iki yerde kullanılır: $w$ biriciktir ve $f'wu = f'av$, $wu = av$ verir. $B$'deki tamlık, $gyu = 0$'dan, bir örtüden sonra $yu = fv$ verir.
3. $A_2 = A_3 = B_3 = \mathbb{Z}$, $B_1 = C_1 = C_2 = \mathbb{Z}$, $B_2 = \mathbb{Z}^2$ ve $A_1 = C_3 = 0$ olsun. $\alpha_2(a) = (a, 0)$, $\gamma_2(a, c) = c$, $v_1(c) = (0, c)$ ve $v_2(a, c) = a + c$ olsun ve $\mathbb{Z}$'nin kopyaları arasındaki öteki bütün dönüşümler birim dönüşüm olsun. Diyagram değişmelidir ve $v_2v_1 = 1$'dir.
:::

::: answer chk:chcx-homotopy
1. $v_1$ üzerinde $(1 - g)(v_1) = v_1 - v_0 = d(e_{01}) = ds(v_1)$ ve $sd(v_1) = 0$'dır. $f$ üzerinde $(1 - g)(f) = f$, $s(f) = 0$ ve $sd(f) = s(e_{12} - e_{02} + e_{01}) = f$'dir.
2. $n = 1$ için bir morfizma bir $(a, a)$ ikilisidir ve $s = a$, $0$'a bir homotopidir. Demek ki grup $0$'dır ve $C$ büzülebilirdir. $n = 0$ için bir morfizma herhangi bir $(a, b)$ ikilisidir ve her $s$ için $ds + sd = 0$'dır. Demek ki grup $\mathbb{Z}^2$'dir.
3. Evet. @prop:chcx-homotopy-cohomology gereğince $H^i(C)$'nin birim morfizması $0$'dır, dolayısıyla $H^i(C) = 0$'dır.
:::

::: answer chk:chcx-quasi-isomorphisms
1. $H^i(g)$ ve $H^i(g)H^i(f) = H^i(gf)$ izomorfizmalardır. Demek ki $H^i(f) = H^i(g)^{-1}H^i(gf)$ de bir izomorfizmadır.
2. Evet. Kompleks, $s = 1$ ile, büzülebilirdir.
3. Hayır. $\mathbb{Z}$'de mertebesi $2$ olan eleman bulunmadığından $\operatorname{Hom}(\mathbb{Z}/2, P)$, $0$'dır. Ama $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}/2) = \mathbb{Z}/2$'dir.
:::

::: answer chk:chcx-shift
1. $n$ zincir derecesi $-n$ derecesidir ve $C[1]^{-n} = C^{-n+1} = C_{n-1}$'dir.
2. $Z^0 = 0$'dır, dolayısıyla $\tau^{\le 0}$, $0$'dır. $B^0 = 0$'dır, dolayısıyla $\tau^{\ge 0}$ kompleksin tamamıdır.
3. $\cdots \to \mathbb{Z}/4 \xrightarrow{2} \mathbb{Z}/4 \xrightarrow{2} \{0, 2\} \to 0 \to \cdots$'dır. Son dönüşüm örtendir, dolayısıyla $n$ derecesindeki kohomoloji, kompleksin tamamı için olduğu gibi, $0$'dır.
:::

::: answer chk:chcx-hom-tensor
1. $df = 0$ olduğunda $f$ bir morfizmadır. Derecesi $-1$ olan bir $g$ için $f = dg$ olduğunda $0$'a homotoptur ve o zaman homotopi $g$'dir.
2. $C^1 \otimes C^0$ üzerinde $a \otimes b \mapsto -a \otimes 2b$'dir, yani $-2$ ile çarpmadır. $C^0 \otimes C^1$ üzerinde $a \otimes b \mapsto 2a \otimes b$'dir, yani $2$ ile çarpmadır.
3. $-1$ derecesindeki üreteç için $1$ yazın. O zaman $d(1 \otimes c) = (-1)^{-1}\, 1 \otimes dc = -(1 \otimes dc)$'dir. Diferansiyel, derecesi tek sayı olan bir elemanın öbür yanına geçer.
:::

::: answer chk:chcx-double
1. $C^{1,0}$'dan çıkan düşey dönüşüm, çünkü orada $p = 1$'dir. Bu dönüşüm $-3$ olur.
2. $C$, $q < 0$ için ve küçük $p$'ler için $0$'dır, dolayısıyla @thm:chcx-acyclic-rows uygulanır. Terimler $\operatorname{Tot}(C)^n = C^{n,0} \oplus C^{n-1,1}$'dir.
3. $H \to C$ içermesi çift komplekslerin bir morfizmasıdır. Her satırda bir kuazi izomorfizmadır, çünkü $C$'nin satırının yalnızca $p = 0$'da kohomolojisi vardır ve bu orada $H^{0,q}$'dur. Demek ki @cor:chcx-rows-qis gereğince $\operatorname{Tot}(H) \to \operatorname{Tot}(C)$ bir kuazi izomorfizmadır. $\operatorname{Tot}(H)$, $H^{0,\bullet}$ kompleksidir.
:::

## Alıştırmalar

::: solution exr:chcx-small
$d(d(n)) = d(2n, 0) = 3 \cdot 0 = 0$'dır. $d^0$ birebirdir, dolayısıyla $H^0 = 0$'dır. $Z^1 = \{(u, 0)\}$ ve $B^1 = \{(2n, 0)\}$'dır, dolayısıyla $H^1 \cong \mathbb{Z}/2$ olur. $d^1$'in görüntüsü $3\mathbb{Z}$'dir, dolayısıyla $H^2 = \mathbb{Z}/3$'tür.
:::

::: solution exr:chcx-euler
@prop:chcx-euler gereğince $1 - \dim H^1 = 2 - 5 + 4 - 1 = 0$'dır, dolayısıyla $\dim H^1 = 1$ olur. $d^0$'ın rankı $2 - 1 = 1$'dir. $H^3 = 0$, $d^2$'nin örten olduğunu söyler, dolayısıyla onun rankı $1$'dir. $H^2 = 0$, $d^1$ için $4 - 1 = 3$ rankını verir. Kontrol: $5 - 3 - 1 = 1$.
:::

::: solution exr:chcx-shift-write
Üçünün de terimleri bu sırayla $C^0, C^1, C^2$'dir. $C[1]$'de dereceleri $-1, 0, 1$, dönüşümler $-d^0, -d^1$'dir. $C[-1]$'de dereceleri $1, 2, 3$, dönüşümler $-d^0, -d^1$'dir. $C[2]$'de dereceleri $-2, -1, 0$, dönüşümler $d^0, d^1$'dir.
:::

::: solution exr:chcx-vector-square
$\operatorname{Tot}(C)$, $0, 1, 2$ derecelerinde $k \to k^2 \to k$'dir; burada $1 \mapsto (\alpha, \beta)$ ve $u$, $C^{1,0}$'a ait olmak üzere $(u, v) \mapsto -\beta u + \alpha v$'dir. $(\alpha, \beta) \neq (0, 0)$ ise birinci dönüşümün rankı $1$'dir ve ikincisi örtendir. İkincinin çekirdeğinin boyutu $1$'dir, dolayısıyla bu çekirdek birincinin görüntüsüdür ve kompleks asikliktir. $\alpha = \beta = 0$ ise bütün dönüşümler $0$, kohomoloji $k$, $k^2$, $k$'dir ve kompleks asiklik değildir.
:::

::: solution exr:chcx-homotopy-cohomology
$\iota\colon Z^i(A) \to A^i$ içerme olsun. O zaman $d\iota = 0$'dır, dolayısıyla $(f - g)\iota = ds\iota + sd\iota = d^{i-1}_B(s\iota)$ olur. Bu morfizma $B^i(B)$ üzerinden çarpanlara ayrılır. Demek ki $f - g$'nin indüklediği $Z^i(A) \to Z^i(B) \to H^i(B)$ morfizması $0$'dır. Bu, $Z^i(A) \to H^i(A)$ episinden sonra $H^i(f) - H^i(g)$'dir, dolayısıyla $H^i(f) = H^i(g)$ olur.
:::

::: solution exr:chcx-homotopy-equivalences
1. Homotopi denklikleri $\mathsf{K}(\mathcal{A})$'nın izomorfizmalarıdır. Herhangi bir kategoride $f$, $g$ ve $gf$'den ikisi izomorfizma ise üçüncüsü de öyledir. Örneğin $f = g^{-1}(gf)$'dir.
2. $A = C = 0$ ve $B$, $0$ derecesinde $\mathbb{Z}$ olsun. O zaman $gf = 1_0$'dır, ama $H^0(B) \neq 0$ olduğundan $B$, $\mathsf{K}(\mathsf{Ab})$'de $0$'a izomorf değildir.
:::

::: solution exr:chcx-vector-spaces
İpucundaki ayrışımı seçin. O zaman $d$, $B^i \oplus W^i$ üzerinde $0$'dır ve $L^i$'yi izomorf olarak $B^{i+1}$ üzerine gönderir. $W$, terimleri $W^i$ ve diferansiyelleri $0$ olan kompleks olsun. $j\colon W \to C$ içermesi ve $q\colon C \to W$ izdüşümü komplekslerin morfizmalarıdır ve $qj = 1$'dir. $s$, $B^{i+1}$ üzerinde $d\colon L^i \to B^{i+1}$'in tersi, $W$ ve $L$ üzerinde $0$ olsun. $L^i$ üzerinde $sd = 1$ ve $ds = 0$, $B^i$ üzerinde $ds = 1$ ve $sd = 0$, $W^i$ üzerinde ikisi de $0$'dır. Demek ki $1 - jq = ds + sd$'dir. Ayrıca $W^i \cong Z^i/B^i = H^i(C)$'dir.

$f\colon C \to C'$ bir kuazi izomorfizma olsun. Homotopi kategorisinde, bütün diferansiyelleri $0$ olan kompleksler arasındaki bir morfizmaya izomorftur. Böyle kompleksler üzerinde $H^i$, $i$ derecesindeki terimdir, dolayısıyla bu morfizma her derecede bir izomorfizmadır. Demek ki $f$, homotopi kategorisinde bir izomorfizmadır.
:::

::: solution exr:chcx-bounded-projective
$i > n$ için $Z^{i}(C) = 0$'dır ve $0$ projektiftir. $Z^{i+1}(C)$'nin projektif olduğunu varsayın. $C$ asiklik olduğundan $B^{i+1}(C) = Z^{i+1}(C)$'dir ve $0 \to Z^i(C) \to C^i \to Z^{i+1}(C) \to 0$ dizisi tamdır. Son terimi projektif olduğundan parçalanır (@thm:proj-equivalent). Demek ki $Z^i(C)$, $C^i$ projektif modülünün bir direkt toplam terimidir ve projektiftir (@prop:proj-direct-sum). Parçalanmalar her $i$ için $C^i \to Z^i(C)$ retraksiyonları verir, dolayısıyla @exr:chcx-split gereğince $C$ büzülebilirdir.
:::

::: solution exr:chcx-signs
Derecesi $n$ olan $f$ için $df$ elemanının derecesi $n + 1$'dir, dolayısıyla şu geçerlidir:
$$ d(df) = d_B(d_B f - (-1)^n f d_A) + (-1)^n (d_B f - (-1)^n f d_A) d_A = -(-1)^n d_B f d_A + (-1)^n d_B f d_A = 0 . $$
$a \in A^i$ için $da$ elemanının derecesi $i + 1$'dir, dolayısıyla şu geçerlidir:
$$ d(d(a \otimes b)) = (-1)^{i+1} da \otimes db + (-1)^i da \otimes db = 0 . $$
:::

::: solution exr:chcx-swap
Dönüşüm için $\sigma$ yazın. Her derecede bir izomorfizmadır. $a \in A^i$ ve $b \in B^j$ için şunlar geçerlidir:
$$ d\sigma(a \otimes b) = (-1)^{ij}\bigl(db \otimes a + (-1)^j b \otimes da\bigr), $$
$$ \sigma d(a \otimes b) = (-1)^{(i+1)j}\, b \otimes da + (-1)^{i + i(j+1)}\, db \otimes a . $$
$(i + 1)j = ij + j$ ve $i + i(j + 1) = ij + 2i$ olduğundan ikisi aynıdır. İşaretsiz dönüşüm genel olarak bir morfizma değildir. $R = \mathbb{Z}$ olsun ve $A = B$, $0$ ve $1$ derecelerinde $\mathbb{Z} \xrightarrow{1} \mathbb{Z}$ olsun. $A^1$'in $a$ üreteci ve $B^0$'ın $b$ üreteci için $d(b \otimes a) = db \otimes a$'dır, ama $d(a \otimes b) = -a \otimes db$'nin görüntüsü $-db \otimes a$'dır.
:::

::: solution exr:chcx-split
$\iota^i\colon Z^i(C) \to C^i$ içerme olsun. $1 = ds + sd$ olduğunu varsayın. O zaman $C$, @chk:chcx-homotopy sorularındaki gibi, asikliktir. $d(ds) = 0$ olduğundan bir $r^i\colon C^i \to Z^i(C)$ için $d^{i-1}s^i = \iota^i r^i$ olur. O zaman $\iota^i r^i \iota^i = ds\iota^i = \iota^i$'dir, dolayısıyla $r^i\iota^i = 1$ olur.

Tersine, $C$ asiklik olsun ve $r^i$ retraksiyonları bulunsun. $d^i = \iota^{i+1}e^i$ yazın. O zaman $e^i\colon C^i \to Z^{i+1}(C)$, çekirdeği $Z^i(C)$ olan bir epidir. $1 - \iota^i r^i$ morfizması $Z^i(C)$ üzerinde $0$'dır, dolayısıyla bir $t^{i+1}\colon Z^{i+1}(C) \to C^i$ için $t^{i+1}e^i$'dir. $e^i t^{i+1} e^i = e^i - e^i\iota^i r^i = e^i$'dir, dolayısıyla $e^i t^{i+1} = 1$ olur. $s^{i+1} = t^{i+1}r^{i+1}\colon C^{i+1} \to C^i$ alın. O zaman şu geçerlidir:
$$ s^{i+1}d^i + d^{i-1}s^i = t^{i+1}r^{i+1}\iota^{i+1}e^i + \iota^i e^{i-1} t^i r^i = t^{i+1}e^i + \iota^i r^i = 1 . $$
:::

::: solution exr:chcx-dual-snake
@eq:chcx-snake-rule kuralının duali şöyle okunur: $m\colon \operatorname{coker} a \to T$ mono ise ve $y'\colon B' \to T$ ile $w'\colon C \to T$, $y'f' = m\pi$ ve $w'g = y'b$ eşitliklerini sağlıyorsa $m\delta' = w'\kappa$'dır. @prop:chcx-covers önermesinin duali gereğince böyle $m$, $y'$ ve $w'$ vardır. $p$, $y$ ve $w$, $gy = \kappa p$ ve $f'w = by$ olmak üzere, $\delta$'nın kuruluşundaki gibi olsun. O zaman
$$ m\delta p = m\pi w = y'f'w = y'by = w'gy = w'\kappa p = m\delta' p . $$
olur. $m$ mono ve $p$ epi olduğundan $\delta = \delta'$ olur.
:::

::: solution exr:chcx-two-totals
1. Sıfırdan farklı terimler, $C^{0,1}$'den yukarıya ve sola giden bir merdiven oluşturur: $C^{-1,1}$, $C^{-1,2}$, $C^{-2,2}$ ve sonrakiler. $q$ satırı, $q \geq 1$ için $C^{-q,q} \to C^{-q+1,q}$'dur ve dönüşüm $k$'nin birim dönüşümüdür. Demek ki bütün satırlar tamdır.
2. Toplam komplekslerin yalnızca $0$ ve $1$ dereceleri vardır. $C^{-i,i}$'deki bileşen için $x_i$, $C^{-i,i+1}$'deki bileşen için $y_i$ yazın. O zaman $D$, $y_0 = x_1$ ve $i \geq 1$ için $y_i = x_{i+1} + (-1)^i x_i$'dir. Her $y$ dizisi için bu denklemler $x_1, x_2, \dots$'yi birbiri ardınca belirler. Demek ki $D$, çarpımlar üzerinde birebir ve örtendir.
3. Toplamlar üzerinde $D$, madde 2'deki dönüşümün bir kısıtlaması olarak, birebirdir. Bütün $i > N$ için $y_i = 0$ ise $i > N$ için $x_{i+1} = -(-1)^i x_i$'dir. Demek ki $y$'ye bağlı olmayan öyle $\varepsilon_i$ işaretleri vardır ki $\varepsilon_i x_i$, büyük bütün $i$'ler için aynı $\lambda(y)$ elemanıdır. $\lambda$ dönüşümü doğrusaldır ve $0$ değildir, çünkü $y = (1, 0, 0, \dots)$ bütün $i$'ler için $x_i = \pm 1$ verir. $x$ çözümü ancak ve ancak $\lambda(y) = 0$ ise sonludur. Demek ki $D$'nin görüntüsü $\ker \lambda$, $D$'nin koçekirdeği $k$'dir. @thm:chcx-acyclic-rows teoreminin ispatında, $C^{0,1}$'de başlayan merdiven hiç bitmez, çünkü bir $p_0$ yoktur.
:::

::: solution exr:chcx-keeps-qis
$0 \to M' \to M \to M'' \to 0$ tam olsun ve onu bir $C$ kompleksi olarak okuyun. Asikliktir, dolayısıyla $0 \to C$ bir kuazi izomorfizmadır. $F(0) = 0$ olduğundan $0 \to F(C)$ morfizması bir kuazi izomorfizmadır. Demek ki $F(C)$ asikliktir, yani $0 \to F(M') \to F(M) \to F(M'') \to 0$ tamdır.
:::

::: solution exr:chcx-total-rank
1. Bir tensör çarpımının rankı rankların çarpımıdır, dolayısıyla $2^d$'dir. $K_{(j)} = K_1 \otimes_R \cdots \otimes_R K_j$ ve $R_j = R/(x_1, \dots, x_j)$ olsun. $K_{(j)} \to R_j[-j]$ bölüm dönüşümünün bir kuazi izomorfizma olduğunu tümevarımla gösteriyoruz. $j = 0$ için bu $R = R$'dir. $K_{j+1}$'in terimleri $R$'dir, dolayısıyla $K_{(j)} \otimes_R K_{j+1} \to R_j[-j] \otimes_R K_{j+1}$ dönüşümü satırlarda bir kuazi izomorfizmadır. @cor:chcx-rows-qis gereğince bir kuazi izomorfizmadır. Hedef, $j$ ve $j + 1$ derecelerinde $R_j \xrightarrow{\pm x_{j+1}} R_j$'dir. $R_j$, $x_{j+1}, \dots, x_d$ değişkenli bir polinom halkası olduğundan bu dönüşüm birebirdir ve koçekirdeği $R_{j+1}$'dir. $j = d$ için kohomoloji $d$ derecesinde $R_d = k$'dir.
2. Sonlu boyutlu $H^i(C)$ uzayı üzerinde $x_1$ ile çarpma bir polinom denklemini sağlar, dolayısıyla $R$'nin sıfırdan farklı bir elemanı $H^i(C)$'yi sıfırlar. $Q$ kesirler cismi olsun. Yerelleştirme iki yandan tamdır (@prop:injf-localization-exact), dolayısıyla $H^i(C \otimes_R Q) = H^i(C) \otimes_R Q = 0$'dır (@prop:chcx-exact-functors). @prop:chcx-euler gereğince $C^i$'lerin ranklarının alterne toplamı $0$'dır, dolayısıyla toplamları çift sayıdır. $H(C) \neq 0$ olduğundan bu toplam $0$ değildir.
3. Projenin tek bir yanıtı yoktur. Boyutu $d$ olan bir yerel halka üzerinde, uzunluğu ve projektif boyutu sonlu olan, sıfırdan farklı bir modül alın. @walker2017 makalesinin özeti, onun Betti sayılarının toplamının çok sayıda durumda en az $2^d$ olduğunu söyler. @iyengarwalker2018 makalesinin özeti, toplam rankı ya da homolojisinin toplam uzunluğu, çeşitli sanıların öngördüğünden daha küçük olan sonlu serbest kompleksler bulunduğunu söyler. Raporunuz ikisinde de halkaları, karakteristikleri ve $d$'nin değerlerini vermelidir.
:::

::: solution exr:chcx-complexity
Bu, neyin beklendiğinin bir taslağıdır.

1. Kohomoloji, $1 \leq k < n$ için, $0$ derecesinde $\mathbb{Z}$ ve $-k$ derecesinde rankı $\binom{n}{k+1}$ olan serbest bir gruptur. Çıktıyı bununla karşılaştırın. Matrislerin $\binom{n+1}{j}$ satırı ve bir sütununda yalnızca $j + 1$ tane sıfırdan farklı elemanı vardır.
2. $p$ modülündeki rank en çok $\mathbb{Q}$ üzerindeki ranktır ve eşitlik ancak ve ancak $p$, Smith normal biçiminin sıfırdan farklı hiçbir köşegen elemanını bölmüyorsa geçerlidir. Demek ki bulduğunuz en büyük rank asıl rank için bir alt sınırdır. $\mathbb{Q}$ üzerindeki rank eksi $p$ modülündeki rank, $p$'nin böldüğü sıfırdan farklı köşegen elemanlarının sayısıdır. Bu, $p$'nin hangi kuvvetinin onları böldüğünü söylemez. Denemediğiniz asallar hakkında hiçbir şey söylemez.
3. Sıfırdan farklı elemanı az olan matrisler için yöntemleri ve makalenin ortaya çıkabilecek asalları nasıl bulduğunu karşılaştırın.
:::

::: solution exr:chcx-compute-derivative
Matrisin, $1 \leq n \leq N$ için $x^{n-1}\,dx$ ile $x^n$'nin yerindeki elemanı $n$, başka yerlerdeki elemanları $0$'dır. $p$ modülündeki rankı, $p$'nin bölmediği $n \leq N$ sayılarının sayısı, yani $N - \lfloor N/p \rfloor$'dur. Demek ki $\dim H^0 = N + 1 - (N - \lfloor N/p \rfloor) = \lfloor N/p \rfloor + 1$ ve $\dim H^1 = \lfloor N/p \rfloor$ olur. Paketin `Derivative` fonksiyonu matrisi kurar, `RankMod` ise rankı bulur. `TestDerivative` testi, $p = 2, 3, 5, 7$ ve $N \leq 20$ için ikisini karşılaştırır.
:::

::: solution exr:chcx-lean-homotopy
Mathlib'de bu önerme `Homotopy` hakkında bir lemma olarak vardır.

```lean
import Mathlib

open CategoryTheory

example {V : Type*} [Category V] [Abelian V] {A B : CochainComplex V ℤ}
    (f g : A ⟶ B) (h : Homotopy f g) (i : ℤ) :
    HomologicalComplex.homologyMap f i = HomologicalComplex.homologyMap g i :=
  h.homologyMap_eq i
```
:::
