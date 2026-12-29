---
title: "Çözümler"
source: content/G14-cohomology-of-schemes/04-finiteness-and-vanishing/solutions.md
source_hash: "b755842c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sfin-opening

1. $m = 1$ için $2$ ve $3$ üsleri, $m = 2$ için $3$ ve $7$ üsleri eksiktir, $m = 3$ için eksik üs yoktur. Formül $m(3 - m) = 2, 2, 0$ verir.
2. $x_0, x_1, x_2, x_3$ ile çarpımlar $C$ üzerinde $s^6t^2 = x_1^2$, $s^5t^3 = x_0x_2$, $s^3t^5 = x_1x_3$ ve $s^2t^6 = x_2^2$'dir. Demek ki her koordinat, $s^2t^2$'nin $\bigoplus_m H^1(\mathcal{I}(m))$'deki sınıfını sıfırlar.
3. $d = 3$ için iki blok arasındaki aralıkta, pozitifse, $d - 2 - m = 1 - m$ tam sayı vardır. $m \geq 1$ için aralık yoktur. $m = 0$ için yalnızca bir blok, $\{0\}$ vardır. Demek ki $0$'dan $3m$'ye bütün üsler geçer.
:::

::: answer chk:sfin-serre

1. $\mathcal{O}(3) \oplus \mathcal{O}(-5)$ için $m_0 = 3$'tür: $H^2(\mathcal{O}(m - 5))$ grubu ancak ve ancak $m - 5 \geq -2$ ise $0$'dır ve $i > 0$ olan öteki gruplar $m \geq 3$ için $0$'dır. $\kappa(x)$ için, $i > 0$ olan bütün gruplar her $m$ için $0$'dır. Demek ki her $m_0$ yeter ve en küçüğü yoktur.
2. $\mathcal{O}(-q)^r$'den $\mathcal{G}$'ye dönüşümün $\mathcal{K}$ çekirdeği koherenttir. Ve bir sonlu modülün bir alt modülü sonludur.
3. Her toplam terimi sonlu boyutludur ve $m \geq 0$ olan toplam terimlerinin yalnızca sonlu sayıda olanı $0$ değildir. Bütün $m \in \mathbb{Z}$ için yanlıştır: bütün $m \leq -n - 1$ için $H^n(\mathbb{P}^n_k, \mathcal{O}(m)) \neq 0$'dır.
:::

::: answer chk:sfin-graded

1. Boyutlar $m = 0, \dots, 4$ için $1, 2, 1, 1, 1$, öteki bütün $m$'ler için $0$'dır. $M$ bütün büyük derecelerde $0$ olduğundan demet $0$'dır.
2. Varış uzayının boyutu her $m$ için $2$'dir. $m \geq 1$ için dönüşüm örtendir, çünkü noktaların her biri için, orada $0$ olan ve öteki noktada $0$ olmayan, derecesi $m$ olan bir form vardır. $m \leq 0$ için $S_m$'nin boyutu en çok $1$'dir, dolayısıyla dönüşüm örten değildir. $X$ projektif olarak normal değildir: iki doğrusal formun bir çarpımı, çarpanları idealde olmadan idealde olabilir, dolayısıyla halka bir tamlık bölgesi değildir.
3. $\mathbb{P}^1$'dir, dolayısıyla normal bir tamlık şemasıdır. @chk:sfin-opening sorularının üçüncüsü gereğince $S_m \to H^0(\mathcal{O}(m))$ dönüşümü bütün $m \geq 0$ için örtendir. Demek ki @prop:sfin-projectively-normal önermesinin 2. maddesi geçerlidir.
:::

::: answer chk:sfin-ample

1. $\mathcal{I}' = \mathcal{I}_Y \cap \mathcal{I}_P$ için ve her $P$ kapalı noktası için ayrı ayrı bir $m \geq 1$ için kullanılır.
2. Hepsi. Böyle bir şema $k$ üzerinde sonludur ve bu yüzden afindir. Demek ki her kuazi koherent demet için $i > 0$ iken $H^i = 0$'dır ve sıfırlanma koşulu her $\mathcal{L}$ için geçerlidir.
3. İki demet $\mathcal{O}(ma, mb - 2)$ ve $\mathcal{O}(ma - 2, mb)$'dir. $a \geq 0$ ve $b \leq 0$ olsun. O zaman birincisi için bütün $m \geq 1$'lerde $h^1 = (ma + 1)(1 - mb) > 0$'dır. Aynı yolla $a \leq 0$ ve $b \geq 0$, ikincisi nedeniyle olanaksızdır. $a, b < 0$ ise bütün $m \geq 2$ için ikisinin de $h^2$'si pozitiftir. Demek ki $a, b > 0$'dır.
:::

::: answer chk:sfin-proper

1. $\mathcal{G} = \mathcal{O}_Z$, (b)'yi sağlar: desteği $Z$'dir ve $\eta$'daki sapı $\kappa(\eta)$'dır. Demek ki lemma uygulanır.
2. Bir kısa tam dizide $h^0 - h^1$ sayıları, uzun tam dizi gereğince ve $H^2 = 0$ olduğundan, toplamsaldır. Demek ki bunların ikisi $0$ ise üçüncüsü de $0$'dır. $Z = \mathbb{P}^1_k$ için $\mathcal{O}(-1)$ demeti (b)'yi sağlar. Bir $Z$ kapalı noktası için (b) koşulu bozulur: $\mathcal{G}$'nin desteği $Z$ olurdu, dolayısıyla $h^0(\mathcal{G}) > 0$ ve $h^1(\mathcal{G}) = 0$ olurdu.
3. Chow lemması. $Z = X = \mathbb{A}^1_k$ için, $k$ üzerinde yalnızca kuazi projektif olan bir $Z'$ şeması verir. O zaman @thm:sfin-serre, $H^i(Z', \mathcal{L}^m)$ hakkında hiçbir şey söylemez. Örneğin $Z' = \mathbb{A}^1_k$'nin $H^0$'ı sonsuz boyutludur.
:::

::: answer chk:sfin-euler

1. $\chi(\mathcal{I}(m)) = \binom{m+3}{3} - (4m + 1)$'dir. $m = 2$ için $10 - 9 = 1$'dir. Burada $h^0(\mathcal{I}(2)) = 1$'dir ve öteki üç sayı $0$'dır.
2. @prop:sfin-euler önermesinin 3. maddesi gereğince $\chi(\mathcal{O}) = (1 - g_1)(1 - g_2)$'dir. Çarpımın boyutu $2$'dir, dolayısıyla $p_a = (1 - g_1)(1 - g_2) - 1 = g_1g_2 - g_1 - g_2$'dir.
3. $p_d = \frac{(d-1)(d-2)}{2}$ olsun. Kesişmiyorlarsa $V_+(FG)$ onların ayrık birleşimidir ve $p_a = p_d + p_e - 1$'dir. Ama bu, derecesi $d + e$ olan bir düzlem eğrisidir, dolayısıyla $p_a = p_{d+e} = p_d + p_e + de - 1$'dir. $de \geq 1$ olduğundan bu daha büyüktür.
:::

::: answer chk:sfin-regularity

1. $3$'tür. Toplam, ancak ve ancak iki toplam terimi de $m$-düzenli ise $m$-düzenlidir ve $\mathcal{O}(a)$'nın düzenliliği $-a$'dır.
2. $H^1(\mathcal{F}(-1))$, $H^2(\mathcal{F}(-2))$ ve $H^3(\mathcal{F}(-3))$. Teoremin 1. maddesi gereğince bütün $r \geq -1$ için $H^1(\mathcal{F}(r)) = 0$'dır.
3. $m = 3$ köşegeninin öteki iki yeri olan $H^2(\mathcal{I}(1)) = 0$ ve $H^3(\mathcal{I}(0)) = 0$'ı kullanır.
:::

## Alıştırmalar

::: solution exr:sfin-not-finite
$H^0(\mathbb{A}^1_k, \mathcal{O}) = k[x]$ sonsuz boyutludur. $U$ şeması $D(x)$ ve $D(y)$'nin birleşimidir. @thm:cech-compare gereğince $H^1(U, \mathcal{O}_U)$, $k[x, y, x^{-1}]$ ile $k[x, y, y^{-1}]$'in toplamı modülünde $k[x, y, x^{-1}, y^{-1}]$'dir. $a, b \geq 1$ olan $x^{-a}y^{-b}$ tek terimlileri bir taban oluşturur, dolayısıyla boyut sonsuzdur.

$H^1(U, \mathcal{O}_U)$'nun sonlu sayıda elemanı yalnızca sonlu sayıda tek terimli içerir. Demek ki $x$'in bir $x^N$ kuvveti hepsini sıfırlar ve o zaman ürettikleri modülü de sıfırlar. Ama $x^N \cdot x^{-N-1}y^{-1} = x^{-1}y^{-1} \neq 0$'dır. Demek ki modül sonlu değildir. $\mathbb{A}^1_k$ ve $U$ şemaları $k$ üzerinde kuazi projektiftir, ama hiçbir $\mathbb{P}^n_k$'nin kapalı alt şeması değildirler.
:::

::: solution exr:sfin-skyscraper
*Madde 1.* Yüksek gruplar $0$'dır ve $H^0 = \kappa(P)$'dir. Demek ki $\chi = [\kappa(P) : k]$'dir.

*Madde 2.* $0 \to \mathcal{O}(-d) \to \mathcal{O} \to \mathcal{O}_Z \to 0$ dizisi $\chi(\mathcal{O}_Z) = 1 - (1 - d) = d$ verir. $d = 2$ için her zaman $2$ elde ederiz. $x_0^2$ formu halkası $k[u]/(u^2)$ olan bir nokta, $x_0x_1$ ise iki rasyonel nokta verir. $\mathbb{R}$ üzerinde $x_0^2 + x_1^2$ formu, kalan sınıfı cismi $\mathbb{C}$ olan bir nokta verir.
:::

::: solution exr:sfin-plane-curve
$0 \to \mathcal{O}(m - d) \to \mathcal{O}(m) \to \mathcal{O}_C(m) \to 0$ dizisinden ve $H^1(\mathcal{O}(m)) = 0$'dan şu tam diziyi elde ederiz:
$$ 0 \to H^1(\mathcal{O}_C(m)) \to H^2(\mathcal{O}(m - d)) \to H^2(\mathcal{O}(m)) \to 0 . $$
$m \geq -2$ için son grup $0$'dır. Demek ki ancak ve ancak $m - d \geq -2$ ise $H^1(\mathcal{O}_C(m)) = 0$'dır. $m \leq -3$ için $\binom{d-m-1}{2}$ ve $\binom{-m-1}{2}$ boyutları farklıdır, dolayısıyla $H^1(\mathcal{O}_C(m)) \neq 0$'dır. $d - 2 \geq -1$ olduğundan, iki durumda da koşul $m \geq d - 2$'dir.

$H^2(\mathcal{O}_C(m))$ grupları $0$'dır. Demek ki $\mathcal{O}_C$, ancak ve ancak $H^1(\mathcal{O}_C(m - 1)) = 0$ ise $m$-düzenlidir ve bu, $m \geq d - 1$ demektir.
:::

::: solution exr:sfin-disjoint-lines
$\chi(\mathcal{O}_X) = r\chi(\mathcal{O}_{\mathbb{P}^1}) = r$'dir ve $X$'in boyutu $1$'dir. Demek ki $p_a(X) = 1 - r$'dir. Derecesi $r$ olan bir düzlem eğrisi için $p_a = \frac{(r-1)(r-2)}{2}$'dir. İkisi, $(r - 1)(r - 2) + 2(r - 1) = r(r - 1) = 0$ ise eşittir. Demek ki yalnızca $r = 1$ olanaklıdır.
:::

::: solution exr:sfin-regularity-basic
$0 < i < n$ için bütün $H^i(\mathcal{O}(a + m - i))$'ler $0$'dır. Ancak ve ancak $a + m - n \geq -n$ ise $H^n(\mathcal{O}(a + m - n)) = 0$'dır. Demek ki $\operatorname{reg}\mathcal{O}(a) = -a$'dır. $\kappa(P)$ için bütün yüksek gruplar $0$'dır, dolayısıyla düzenlilik $-\infty$'dur. $\mathcal{O}_L$ için yalnızca $H^1(L, \mathcal{O}(m - 1))$ önemlidir ve bu, ancak ve ancak $m \geq 0$ ise $0$'dır. Demek ki düzenlilik $0$'dır. $\mathcal{F}(a)$ demeti, ancak ve ancak $\mathcal{F}$ $(m + a)$-düzenli ise $m$-düzenlidir. Demek ki düzenliliği $r - a$'dır.
:::

::: solution exr:sfin-regularity-intersection
$X = V_+(F, G)$ olsun. $F, G$ bir düzenli dizi olduğundan şu tam dizi vardır:
$$ 0 \to \mathcal{O}(-a - b) \to \mathcal{O}(-a) \oplus \mathcal{O}(-b) \to \mathcal{I}_X \to 0 . $$
Bütün $\mathcal{O}(t)$'lerin $H^1$ ve $H^2$ grupları $0$'dır. Demek ki bütün $t$'ler için $H^1(\mathcal{I}_X(t)) = 0$'dır ve $H^2(\mathcal{I}_X(t))$ şu dönüşümün çekirdeğidir:
$$ H^3(\mathcal{O}(t - a - b)) \to H^3(\mathcal{O}(t - a)) \oplus H^3(\mathcal{O}(t - b)) , $$
$H^3(\mathcal{I}_X(t))$ ise onun koçekirdeğidir. $m = a + b - 1$ olsun. $t = m - 2$ için birinci grup $H^3(\mathcal{O}(-3)) = 0$'dır. $t = m - 3$ için varış grubu, $a, b \geq 1$ olduğundan, $H^3(\mathcal{O}(b - 4)) \oplus H^3(\mathcal{O}(a - 4)) = 0$'dır. Demek ki $\mathcal{I}_X$, $m$-düzenlidir. $t = a + b - 4$ için birinci grup $H^3(\mathcal{O}(-4)) \cong k$, varış grubu ise $0$'dır. Demek ki $H^2(\mathcal{I}_X(a + b - 4)) \neq 0$'dır ve $\mathcal{I}_X$, $(a + b - 2)$-düzenli değildir.

$a = 1$ için $X$ şeması bir düzlemde derecesi $b$ olan bir eğridir ve düzenlilik $b$'dir. $X$'in $(F, G)$ ideali @thm:cpsp-intersection teoreminin 1. maddesi gereğince doygundur ve üreteçlerinin dereceleri $a$ ve $b$'dir. $a, b \geq 2$ için düzenlilik iki dereceden de büyüktür.
:::

::: solution exr:sfin-punctured-cone
*Madde 1.* $U$ ayrılmıştır ve onu $D(x_0), \dots, D(x_n)$ afin kümeleri örter. Bir $D(x_J)$ kesişiminin halkası $T_{x_J}$ dereceli halkasıdır. Derecesi $m$ olan parçası, $\mathcal{O}_X(m)$'nin, $j \in J$ olan bütün $x_j$'lerin $0$ olmadığı küme üzerindeki kesitlerinin uzayıdır. Kısıtlama dönüşümleri dereceyi korur. Demek ki $\mathcal{O}_U$'nun Čech kompleksi, $\mathcal{O}_X(m)$ demetlerinin Čech komplekslerinin direkt toplamıdır. Şimdi @thm:cech-compare teoremini $U$ için ve $X$ için kullanın.

*Madde 2.* $m < 0$ için $H^0(\mathcal{O}_C(m)) = 0$'dır. $m \geq 0$ için $H^0(U, \mathcal{O}_U)/T$'nin derecesi $m$ olan parçası, $S_m \to H^0(\mathcal{O}_C(m))$'nin koçekirdeğidir. Kısım 4.1 gereğince bu, $m \neq 1$ için $0$'dır ve $m = 1$ için tabanı $s^2t^2$'dir. Demek ki boyut $1$'dir ve $s^2t^2$ modülü üretir.

*Madde 3.* Hayır. Uygun koordinatlarla $T = k[x_0]$ ve $H^0(U, \mathcal{O}_U) = k[x_0, x_0^{-1}]$'dir. Sonlu sayıda elemanın negatif üsleri için ortak bir sınır vardır.
:::

::: solution exr:sfin-five-points
*Madde 1.* $Q_1, \dots, Q_4$ öteki noktalar ve $\ell_{ij}$, $Q_i$ ile $Q_j$'den geçen doğrunun bir doğrusal formu olsun. $\ell_{12}\ell_{34}$, $\ell_{13}\ell_{24}$ ve $\ell_{14}\ell_{23}$ çarpımları bütün $Q_i$'lerde $0$'dır. İlk ikisinin $P$'de $0$ olduğunu varsayın. O zaman $P$, indis çifti $\{12, 34\}$'ten olan bir doğru üzerinde ve indis çifti $\{13, 24\}$'ten olan bir doğru üzerindedir. İki çiftin ortak bir indisi vardır, buna $j$ diyelim. İki doğru da $P$ ve $Q_j$'yi içerir, dolayısıyla eşittir. Bu doğru $P$'yi ve $Q_i$ noktalarından üçünü içerir ve bu dışlanmıştır. Demek ki ilk iki çarpımdan biri yeter.

*Madde 2.* Kısım 4.1'deki gibi, $\rho_m$, $S_m \to H^0(\mathcal{O}_\Gamma(m)) \cong k^5$ değerlendirme dönüşümünün rankı olmak üzere, $h^1(\mathcal{I}(m)) = 5 - \rho_m$'dir. $m = 2$ için rank 1. madde gereğince $5$'tir. $m \geq 2$ için de $5$'tir: $P$ için olan çarpımı, $P$'de $0$ olmayan bir koordinatın bir kuvvetiyle çarpın. Noktalar bir doğru üzerinde olmadığından $m = 1$ için rank $3$'tür. Demek ki değerler şunlardır:
$$ h^1(\mathcal{I}(m)) = 5 \ (m < 0) , \quad 4 \ (m = 0) , \quad 2 \ (m = 1) , \quad 0 \ (m \geq 2) . $$
$\Gamma$'nın boyutu $0$ olduğundan $H^2(\mathcal{I}(m)) \cong H^2(\mathcal{O}(m))$'dir. Bu, $m \geq -2$ için $0$'dır. Demek ki $\operatorname{reg}\mathcal{I} = 3$'tür.

*Madde 3.* Noktaların dördü arasında ilk üç noktanın ikisi vardır. İlk üç noktanın ikisinden geçen doğrular $x_2 = 0$, $x_1 = 0$ ve $x_0 = 0$'dır. $x_2 = 0$ doğrusu bir nokta daha, $(1 : 1 : 0)$'ı içerir. Öteki ikisi başka nokta içermez. Demek ki hiçbir doğru bunların dördünü içermez.

*Madde 4.* Derecesi $2$ olan formların bir doğruya kısıtlamaları, boyutu $3$ olan bir uzay oluşturur. Demek ki doğrunun dört noktasındaki değerlendirmenin rankı en çok $3$, beş noktanın hepsindekinin rankı en çok $4$'tür.
:::

::: solution exr:sfin-projections
*Madde 1.* $E = \{0, \dots, d\} \setminus \{a\}$ ve $u = t/s$ olsun. $E$ kümesi $0, 1, d - 1, d$'yi içerir. Üssü $0$ olan koordinatın $0$ olmadığı haritada, $k[u]$'ya giden halka dönüşümünün görüntüsünde, $1$ üssü sayesinde, $u$ vardır. $d$ üssünün haritasında, $d - 1$ sayesinde, görüntüde $u^{-1}$ vardır. $0 < e < d$ olan $e \in E$ için haritanın ters görüntüsünün halkası $k[u, u^{-1}]$'dir. Halka dönüşümünün görüntüsünü, $j$, $e' \in E$ olan $e' - e$ sayılarının bütün toplamlarının kümesinde olmak üzere, $u^j$'ler gerer. Bu küme pozitif ve negatif sayılar içerir, dolayısıyla $\mathbb{Z}$'nin bir alt grubudur. $-e$ ve $1 - e$'yi içerir, dolayısıyla $\mathbb{Z}$'dir. Demek ki dönüşüm bir kapalı daldırmadır.

*Madde 2.* $\mathcal{O}_C(m) \cong \mathcal{O}_{\mathbb{P}^1}(dm)$'dir. $m < 0$ için sıfırdan farklı kesiti yoktur, $m = 0$ için ise yalnızca sabitler vardır, dolayısıyla $h^1(\mathcal{I}_C(m)) = 0$'dır. $m = 1$ için $s^{d-a}t^a$ tek terimlisi eksiktir, başka hiçbir şey eksik değildir. $m = 2$ ve $0 \leq e \leq 2d$ olsun. $e \mapsto 2d - e$ simetrisi nedeniyle $e \leq d$ olduğunu varsayabiliriz. $0 = 0 + 0$ ve $1 = 0 + 1$'dir. $2 \leq e \leq d$ için $\{0, \dots, d\}$'de, toplamı $e$ olan en az iki sırasız çift vardır ve bunların yalnızca biri $a$'yı içerebilir. Demek ki bütün $e$'ler geçer. $E$'nin $m$ sayısı $dm$'ye kadar bütün toplamları veriyorsa, bir $0$ ya da $d$ sayısı daha eklemek $d(m + 1)$'e kadar bütün toplamları verir. Demek ki bütün $m \geq 2$ için $h^1(\mathcal{I}_C(m)) = 0$'dır. @prop:sfin-projectively-normal gereğince $C$ projektif olarak normal değildir.

*Madde 3.* $h^1(\mathcal{I}_C(1)) \neq 0$ olduğundan $\mathcal{I}_C$ demeti $2$-düzenli değildir. $3$-düzenlidir: $H^1(\mathcal{I}_C(2)) = 0$ ve $H^2(\mathcal{I}_C(1)) \cong H^1(\mathbb{P}^1, \mathcal{O}(d)) = 0$'dır. $i \geq 3$ için, $3 - i \geq 3 - (d - 1) > -d$ olduğundan, $H^i(\mathcal{I}_C(3 - i)) \cong H^i(\mathcal{O}(3 - i))$ grubu $0$'dır. Demek ki bütün $d$'ler için $\operatorname{reg}\mathcal{I}_C = 3$'tür. $C_d$ eğrisinin derecesi aynıdır, ama o $\mathbb{P}^3$'e bir izdüşümdür ve $d - 1$ düzenliliği $d$ ile büyür.
:::

::: solution exr:sfin-euler-tensor
*Madde 1.* Destek, kapalı noktaların sonlu bir kümesidir. Demek ki $\mathcal{F}$, bu noktalardaki saplarının, gökdelen demetleri olarak, direkt toplamıdır. Noktaların her birinin yakınında $\mathcal{E} \cong \mathcal{O}^r$'dir. Demek ki $\mathcal{F} \otimes \mathcal{E} \cong \mathcal{F}^r$'dir. $\mathcal{F}$'nin yüksek grupları $0$'dır ve $\chi(\mathcal{F}^r) = r \cdot h^0(\mathcal{F})$'dir.

*Madde 2.* Yerel koordinatlarda morfizma, bir fonksiyonla çarpmadır. Morfizma $0$ olmadığından ve $X$ bir tamlık şeması olduğundan, jenerik noktada fonksiyon $0$ değildir. Demek ki hiçbir yerel halkada $0$ değildir ve bu halkalar tamlık bölgeleridir. Bu yüzden morfizma birebirdir ve $\mathcal{T}$ koçekirdeği jenerik noktada $0$'dır. Demek ki $\mathcal{T}$'nin desteği sonludur. $0 \to \mathcal{L} \otimes \mathcal{E} \to \mathcal{M} \otimes \mathcal{E} \to \mathcal{T} \otimes \mathcal{E} \to 0$ dizisi tamdır. Demek ki fark $\chi(\mathcal{T} \otimes \mathcal{E}) = r\chi(\mathcal{T}) = r(\chi(\mathcal{M}) - \chi(\mathcal{L}))$'dir.

*Madde 3.* Hayır. $P$ bir rasyonel nokta, $\mathcal{F} = \kappa(P)$ ve $\mathcal{E} = \mathcal{O}^r \oplus \kappa(P)$ olsun. O zaman $\mathcal{F} \otimes \mathcal{E} = \kappa(P)^{r+1}$ için $\chi = r + 1$'dir.
:::

::: solution exr:sfin-global-functions
*Madde 1.* @cor:sfin-functions gereğince $B$, $k$ üzerinde sonlu boyutludur ve $B \neq 0$'dır. Demek ki $B$, sonlu sayıda yerel halkanın bir çarpımıdır. Bir yerel halkanın idempotentleri yalnızca $0$ ve $1$'dir; sıfırdan farklı iki ya da daha çok halkanın çarpımının ise başka idempotentleri de vardır. $B$'nin idempotentleri $X$'in hem açık hem kapalı alt kümelerine karşılık gelir: bir $W$ kümesi, $W$ üzerinde $1$, dışında $0$ olan fonksiyonu verir. Demek ki $B$, ancak ve ancak $X$ bağlantılı ise yereldir.

*Madde 2.* $r = [B : k]$ olsun. @thm:cech-flat-base-change gereğince $H^0(X_{\bar{k}}, \mathcal{O}) \cong B \otimes_k \bar{k}$'dir. $B$, $k$ üzerinde ayrılabilir olduğundan bu $\bar{k}^r$'dir. $Y_1, \dots, Y_q$, $X_{\bar{k}}$'nin bağlantılı bileşenleri olsun. O zaman $\bar{k}^r$, $q$ tane $H^0(Y_j, \mathcal{O})$ halkasının çarpımıdır. Bunların her biri 1. madde gereğince yereldir. $r$ cismin bir çarpımı, yalnızca $q = r$ için $q$ yerel halkanın bir çarpımıdır.

*Madde 3.* $\mathbb{P}^1_{\mathbb{C}}$ için $B = \mathbb{C}$ elde ederiz. $\mathbb{C}$ üzerinde, $\mathbb{P}^1_{\mathbb{C}}$'nin iki kopyasının ayrık birleşimine dönüşür. $X$ eğrisi bir düzlem eğrisidir, dolayısıyla @prop:cpsp-hypersurface gereğince $B = \mathbb{R}$'dir. $x_0^2 + x_1^2$, $\mathbb{R}$ üzerinde indirgenemez olduğundan $X$ bir tamlık şemasıdır. $\mathbb{C}$ üzerinde iki $x_0 = \pm ix_1$ doğrusunun birleşimidir. Bunlar $(0 : 0 : 1)$'de kesişir, dolayısıyla $X_{\mathbb{C}}$ bağlantılıdır ama indirgenemez değildir. $X$ üzerindeki $x_0/x_1$ fonksiyonunun karesi $-1$'dir, ama bu fonksiyon o noktada tanımlı değildir.
:::

::: solution exr:sfin-monomial-curves
*Madde 1.* $N_0$, $\{a, b, d\}$'den sayıların bütün toplamlarının kümesi, $N_1$ de $\{d - b, d - a, d\}$ için aynısı olsun; ikisinde de $0$ vardır. $x_0 \neq 0$ ve $x_3 \neq 0$ haritaları $C$'yi örter. $a, b, d$'nin ortak böleni olmadığından, kesişimleri üzerindeki halkayı $e \in \mathbb{Z}$ olan bütün $u^e$'ler gerer. $\mathcal{O}_C(m)$'yi birinci haritada $x_0^m$, ikincisinde $x_3^m$ üretir. Demek ki $s^{md-e}t^e$, ancak ve ancak $e \in N_0$ ise birinci haritada, ancak ve ancak $md - e \in N_1$ ise ikinci haritada bir kesittir. Čech kompleksi gereğince $h^0(\mathcal{O}_C(m))$, iki koşulu da sağlayan $e$'lerin sayısı, $h^1(\mathcal{O}_C(m))$ ise iki koşulun hiçbirini sağlamayan $e$'lerin sayısıdır.

*Madde 2.* $S_m \to H^0(\mathcal{O}_C(m))$'nin rankı, $\{0, a, b, d\}$'den $m$ sayının toplamlarının sayısıdır. Demek ki $h^1(\mathcal{I}_C(m))$, iki sayımın farkıdır. $m = 0$ için iki koşulu da yalnızca $e = 0$ sağlar, dolayısıyla $p_a = h^1(\mathcal{O}_C)$'dir. Bu, $N_0$'da olmayan pozitif tam sayıların sayısı artı $N_1$'de olmayanların sayısıdır. $s$ ile $t$'nin yer değiştirmesi, $(a, b)$'nin yerine $(d - b, d - a)$'yı koyar. `examples/G14/regularity` programı, böyle her çiftten bir eğriyle, şu tabloyu verir. $m \leq 0$ ve $m \geq 4$ için bütün $h^1(\mathcal{I}_C(m))$'ler $0$'dır.

| üsler | $p_a$ | $m = 1, 2, 3$ için $h^1(\mathcal{I}_C(m))$ | $h^1(\mathcal{O}_C(1))$ | $\operatorname{reg}\mathcal{I}_C$ |
| --- | --- | --- | --- | --- |
| $0, 1, 2, 5$ | $2$ | $0, 0, 0$ | $0$ | $3$ |
| $0, 1, 3, 5$ | $2$ | $0, 0, 0$ | $0$ | $3$ |
| $0, 1, 4, 5$ | $0$ | $2, 2, 0$ | $0$ | $4$ |
| $0, 2, 3, 5$ | $2$ | $0, 0, 0$ | $0$ | $3$ |
| $0, 1, 2, 6$ | $4$ | $0, 0, 0$ | $1$ | $4$ |
| $0, 1, 3, 6$ | $4$ | $0, 0, 0$ | $1$ | $4$ |
| $0, 1, 4, 6$ | $2$ | $1, 1, 0$ | $0$ | $4$ |
| $0, 1, 5, 6$ | $0$ | $3, 4, 3$ | $0$ | $5$ |
| $0, 2, 3, 6$ | $4$ | $0, 0, 0$ | $1$ | $4$ |

Bir satırı elle kontrol edelim. $0, 1, 4, 6$ için bütün $e \geq 0$'lar $N_0$'dadır ve $N_1 = \{0, 2, 4, 5, 6, \dots\}$'dir. $m = 2$ için kesitler, $12 - e \in N_1$ olan $e \leq 12$'lerdir ve bunlar $11$ sayıdır. İki üssün toplamları $0, 1, 2, 4, 5, 6, 7, 8, 10, 12$'dir. Demek ki bir sınıf eksiktir, $e = 3$ olan.

*Madde 3.* Tabloda $p_a = 2$ ve $d = 5$ ya da $p_a = 4$ ve $d = 6$ olan altı eğrinin boşluğu yoktur. Onlar için $H^2(\mathcal{I}_C(m - 2)) \cong H^1(\mathcal{O}_C(m - 2))$ karar verir. Bu, $d = 5$ ve $m = 2$ için $0$ değildir, $d = 6$ ve $m = 3$ için de $0$ değildir. Öteki üç eğri için $H^1(\mathcal{I}_C(m))$'deki son boşluk karar verir. $m$, boşluğu olan son derece ise düzenlilik $m + 2$'dir.
:::

::: solution exr:sfin-ample-descends
*Madde 1.* $\mathcal{L}$'nin bol olmadığını varsayın. @cor:sfin-ample-reduced gereğince $\mathcal{L}|_{X_{\mathrm{red}}}$ bol değildir. Demek ki $X$'in, $W$ üzerindeki indirgenmiş yapıyla, $\mathcal{L}|_W$'nun bol olmadığı $W$ kapalı alt kümeleri arasında minimal bir tane vardır. $X$'in yerine $W$'yu, $X'$'nün yerine $X' \times_X W$'yu koyarız. Bu, $X'$'nün bir kapalı alt şemasıdır, dolayısıyla $\mathcal{L}$'nin ona geri çekmesi boldur (@lem:lbd-ample-rules) ve $W$ üzerinde sonlu ve örtendir. Şimdi $Z$, $X$'in, altta yatan kümesi daha küçük olan bir kapalı alt şeması olsun. O zaman $\mathcal{L}|_{Z_{\mathrm{red}}}$ boldur ve @cor:sfin-ample-reduced gereğince $\mathcal{L}|_Z$ boldur. Aynı sonuç gereğince $X$'in yalnızca bir bileşeni vardır, dolayısıyla bir tamlık şemasıdır.

$\eta$, $X$'in jenerik noktası ve $x' \in X'$, $\eta$ üzerinde bir nokta olsun. $X''$, indirgenmiş yapısıyla $x'$'nün kapanışı olsun. $X''$'nün $X$'teki görüntüsü kapalıdır ve $\eta$'yı içerir, dolayısıyla $X$'tir. $X'$'nün yerine $X''$ tamlık şemasını koyarız.

*Madde 2.* $\mathcal{M} = f_\ast\mathcal{O}_{X'}$ olsun. Koherenttir ve @exr:cech-chevalley alıştırmasındaki gibi $\mathcal{M}_\eta = K(X')$'dür. Demek ki $\mathcal{M}_\eta$ ve $\mathcal{I}^{\oplus r}_\eta = K(X)^r$, $K(X)$ üzerinde izomorf vektör uzaylarıdır. Aralarındaki bir izomorfizma, bir $V \ni \eta$ açık kümesi üzerindeki bir $\varphi_V : \mathcal{M}|_V \to \mathcal{I}^{\oplus r}|_V$ izomorfizmasının sapıdır. Bunun grafiği $(\mathcal{M} \oplus \mathcal{I}^{\oplus r})|_V$'nin bir koherent alt modülüdür. @prop:qcoh-extend-coherent gereğince bir $\mathcal{H} \subseteq \mathcal{M} \oplus \mathcal{I}^{\oplus r}$ koherent demetine genişler.

$\mathcal{H} \to \mathcal{M}$ izdüşümünün çekirdeği $\mathcal{I}^{\oplus r} \subseteq \mathcal{O}_X^r$'nin bir alt modülüdür ve $\eta$'daki sapı $0$'dır. $X$ bir tamlık şeması olduğundan çekirdek $0$'dır. Demek ki $\mathcal{H}$, $\mathcal{M}_1|_V = \mathcal{M}|_V$ olan bir $\mathcal{M}_1 \subseteq \mathcal{M}$ koherent demetine izomorftur ve öteki izdüşüm, $\psi|_V = \varphi_V$ olan bir $\psi : \mathcal{M}_1 \to \mathcal{I}^{\oplus r}$ morfizması verir. $\mathcal{J}$, $X \setminus V$'nin ideal demeti olsun. $\mathcal{M}/\mathcal{M}_1$'in desteği $X \setminus V$'nin içindedir, dolayısıyla bir $N$ için $\mathcal{J}^N$ bu bölümü sıfırlar. Demek ki $\mathcal{J}^N\mathcal{M} \subseteq \mathcal{M}_1$'dir. $\mathcal{J}^N\mathcal{M}$, $f_\ast\mathcal{O}_{X'}$ halka demetinin bir idealidir. Demek ki $X'$ üzerindeki $\mathcal{G} = \mathcal{J}^N\mathcal{O}_{X'}$ ideal demeti için $f_\ast\mathcal{G}$'dir. $\varphi$, $\psi$'nin $f_\ast\mathcal{G}$'ye kısıtlaması olsun. $\mathcal{J}_\eta = \mathcal{O}_{X, \eta}$ olduğundan, $\eta$'da $\varphi_V$'dir.

*Madde 3.* $\mathcal{K}$, $\mathcal{B}$ ve $\mathcal{Q}$, $\varphi$'nin çekirdeği, görüntüsü ve koçekirdeği olsun. $\mathcal{K}$ ve $\mathcal{Q}$ koherent demetleri $\eta$'da $0$'dır. Demek ki bunların her biri, altta yatan kümesi $X$ olmayan bir $Z$ kapalı alt şeması üzerindeki bir koherent demetin direkt görüntüsüdür. 1\. madde gereğince $\mathcal{L}|_Z$ boldur. @cor:sfin-ample-reduced sonucunun ispatındaki gibi, $i > 0$ ve bütün büyük $m$'ler için $H^i(X, \mathcal{K} \otimes \mathcal{L}^m) = H^i(X, \mathcal{Q} \otimes \mathcal{L}^m) = 0$ elde ederiz. @prop:cech-projection ve @cor:cech-affine-morphism gereğince
$$ H^i(X, f_\ast\mathcal{G} \otimes \mathcal{L}^m) \cong H^i(X', \mathcal{G} \otimes f^\ast\mathcal{L}^m) , $$
ve bu, @thm:sfin-ample gereğince $i > 0$ ve büyük $m$ için $0$'dır. $0 \to \mathcal{K} \to f_\ast\mathcal{G} \to \mathcal{B} \to 0$ dizisi $H^1(X, \mathcal{B} \otimes \mathcal{L}^m) = 0$ olduğunu gösterir, çünkü bu grup, ikinci demetin $H^1$'i ile birincinin $H^2$'sinin arasında durur. O zaman $0 \to \mathcal{B} \to \mathcal{I}^{\oplus r} \to \mathcal{Q} \to 0$ dizisi $H^1(X, \mathcal{I}^{\oplus r} \otimes \mathcal{L}^m) = 0$ olduğunu gösterir. $r \geq 1$ olduğundan bütün büyük $m$'ler için $H^1(X, \mathcal{I} \otimes \mathcal{L}^m) = 0$'dır. $\mathcal{I} = 0$ için bu açıktır. Demek ki @thm:sfin-ample teoreminin 3. maddesi gereğince $\mathcal{L}$ boldur. Bu, $X$'in seçimiyle çelişir ve baştaki $\mathcal{L}$ boldur.
:::

::: solution exr:sfin-quasi-coherent
*Madde 1.* Bir afin açık küme üzerinde $\mathcal{F}$, modüllerin bir direkt toplamıyla verilir, dolayısıyla kuazi koherenttir. $\mathcal{F}(m)$'nin standart örtü için Čech kompleksi, $\mathcal{O}(m - a)$'ların komplekslerinin direkt toplamıdır. Demek ki $H^n(\mathcal{F}(m)) = \bigoplus_{a \geq 0}H^n(\mathcal{O}(m - a))$'dır. $a \geq m + n + 1$ olan toplam terimleri $0$ değildir. @thm:sfin-serre teoreminin ispatı, sonlu bir $\mathcal{O}(-q)^r$ toplamından demete örten bir dönüşüm kullanır. Burada böyle bir dönüşüm yoktur. Olsaydı, $\mathcal{F}$'nin $\mathbb{P}^n_k$'nin jenerik noktasındaki sapı, $\mathbb{P}^n_k$'nin fonksiyon cismi üzerinde sonlu boyutlu olurdu. Ama her $\mathcal{O}(-a)$ toplam teriminin orada boyutu $1$ olan bir sapı vardır, dolayısıyla $\mathcal{F}$'nin sapı sonsuz boyutludur.

*Madde 2.* $\eta$ jenerik nokta ve $V$ boş olmayan bir afin açık küme olsun. $\mathcal{F}_\eta$'yı geren sonlu sayıda $s_1, \dots, s_r \in \mathcal{F}(V)$ kesiti vardır. @prop:qcoh-extend-coherent gereğince, $\mathcal{E}|_V$'si $s_1, \dots, s_r$'nin ürettiği alt modül olan bir $\mathcal{E} \subseteq \mathcal{F}$ koherent demeti vardır. $\mathcal{T} = \mathcal{F}/\mathcal{E}$ olsun; demek ki $\mathcal{T}_\eta = 0$'dır. @thm:sfin-serre gereğince bütün büyük $m$'ler için $H^1(\mathcal{E}(m)) = 0$'dır. Bütün $m$'ler için $H^1(\mathcal{T}(m)) = 0$ olduğunu göstermek yeter.

$H^1(\mathcal{T}(m))$'deki bir sınıf, $\mathcal{T}(m)$'nin $U_0 \cap U_1$ üzerindeki bir $c$ kesitiyle verilir. @prop:qcoh-extend-coherent gereğince, $U_0 \cap U_1$'e kısıtlaması $c$'nin ürettiği alt modül olan bir $\mathcal{T}' \subseteq \mathcal{T}(m)$ koherent demeti vardır. $\mathcal{T}'$'nün $\eta$'daki sapı $0$'dır, dolayısıyla $\mathcal{T}'$'nün desteği sonludur ve $H^1(\mathcal{T}') = 0$'dır. Demek ki $c$, $\mathcal{T}'$'nün $U_1$ ve $U_0$ üzerindeki kesitlerinin bir farkıdır ve sınıfı $0$'dır.

*Madde 3.* $L \subset \mathbb{P}^2_k$ bir doğru ve $\mathcal{F} = \bigoplus_{a \geq 0}\mathcal{O}_L(-a)$ olsun. $\mathbb{P}^2_k$'nin jenerik noktasındaki sap $0$'dır. $L \cong \mathbb{P}^1_k$ için 1. madde gereğince bütün $m$'ler için $H^1(\mathcal{F}(m)) \neq 0$'dır.
:::

::: solution exr:sfin-general-line
*Madde 1.* Her $t$ için $0 \to \mathcal{F}(t - 1) \to \mathcal{F}(t) \to \mathcal{F}|_H(t) \to 0$ dizisi tamdır. $i > 0$ için $H^i(\mathcal{F}|_H(m - i))$ grubu $H^i(\mathcal{F}(m - i))$ ile $H^{i+1}(\mathcal{F}(m - (i + 1)))$'in arasında durur. İkisi de $0$'dır. Demek ki $\mathcal{F}|_H$, $m$-düzenlidir.

Her $x_j \neq 0$ parçası üzerinde $\mathcal{F}$ demeti, bir Noether halkası üzerindeki bir sonlu modülle verilir. Bu modülün sonlu sayıda ilişkili asalı vardır (@prop:pdec-ass-finite) ve bunların hepsinin dışındaki bir eleman, modül üzerinde bir sıfır bölen değildir. Demek ki $\mathbb{P}^n_k$'nin öyle sonlu sayıda noktası vardır ki bu noktalarda $0$ olmayan her $h$ yeter. Verilen bir noktada $0$ olan doğrusal formlar $S_1$'in bir öz alt uzayını oluşturur. Sonsuz bir cisim üzerinde $S_1$, sonlu sayıda öz alt uzayın birleşimi değildir.

*Madde 2.* $H^1(\mathcal{I}(-1))$, $0 = S_{-1} \to H^0(\mathcal{O}_\Gamma(-1))$'in koçekirdeğidir, dolayısıyla boyutu $r \geq 1$'dir. Demek ki $\mathcal{I}$, $0$-düzenli değildir. $P \in \Gamma$ için, $\Gamma$'nın öteki noktalarının her biri için, orada $0$ olan ve $P$'de $0$ olmayan bir doğrusal form seçin. Bu $r - 1$ formun çarpımı, $S_{r-1} \to H^0(\mathcal{O}_\Gamma(r - 1))$'in örten olduğunu gösterir. Demek ki $H^1(\mathcal{I}(r - 1)) = 0$'dır. Ayrıca $H^2(\mathcal{I}(r - 2)) \cong H^2(\mathcal{O}(r - 2)) = 0$'dır. Demek ki $\mathcal{I}$, $r$-düzenlidir. $L$, $\Gamma$ ile kesişmiyorsa $L$'nin yakınında $\mathcal{I} = \mathcal{O}$ ve $\mathcal{I}|_L = \mathcal{O}_L$'dir. Bunun düzenliliği @exr:sfin-regularity-basic gereğince $0$'dır.

*Madde 3.* $\mathbb{P}^2_k$'nin yerel halkaları tamlık bölgeleridir ve $\mathcal{I} \subseteq \mathcal{O}$'dur. Demek ki sıfırdan farklı bir formla çarpma $\mathcal{I}$ üzerinde birebirdir ve 1. madde her doğruya uygulanır. $m = \operatorname{reg}\mathcal{I}$ olsun. $\mathcal{I}|_L$ demeti $m$-düzenlidir. $\mathcal{O}_L$'deki görüntüsü, $\Gamma \cap L$'nin $c$ noktasının ideal demetidir ve bu $\mathcal{O}_L(-c)$'dir. $L$ üzerinde bütün $H^2$ grupları $0$'dır, dolayısıyla $H^1(\mathcal{I}|_L(m - 1)) \to H^1(\mathcal{O}_L(m - 1 - c))$ örtendir. Demek ki son grup $0$'dır ve $m \geq c$'dir. Bütün noktalar bir doğru üzerindeyse $c = r$'dir ve 2. madde gereğince $\operatorname{reg}\mathcal{I} = r$'dir.
:::

::: solution exr:sfin-class-group
*Madde 1.* $G'$, $[\mathcal{O}_Z]$ sınıflarının ürettiği alt grup, $\mathcal{C}$ de $[\mathcal{F}] \in G'$ olan bütün $\mathcal{F}$'lerin sınıfı olsun. Üç sıfır demetinin dizisi $[0] = 0$ verir. $[\mathcal{F}] = [\mathcal{F}'] + [\mathcal{F}'']$'deki sınıfların ikisi $G'$'de ise üçüncüsü de öyledir. Demek ki $\mathcal{C}$, @lem:sfin-devissage lemmasının (a) koşulunu sağlar ve (b), $\mathcal{G} = \mathcal{O}_Z$ ile geçerlidir. Demek ki $\mathcal{C}$ bütün koherent demetleri içerir.

*Madde 2.* $\eta$ jenerik noktasındaki sap bir tam funktördür ve vektör uzaylarının boyutları toplamsaldır. Demek ki $\dim\mathcal{F}_\eta$ bir homomorfizma tanımlar ve $[\mathcal{O}_X]$, $1$'e gider. $Z \neq X$ için $\mathcal{O}_Z$'nin $\eta$'daki sapı $0$'dır. 1\. madde gereğince her eleman, toplamda $Z \neq X$ olmak üzere, $a[\mathcal{O}_X] + \sum a_Z[\mathcal{O}_Z]$'dir. Görüntüsü $a$'dır. Demek ki ancak ve ancak $a = 0$ ise çekirdektedir.

*Madde 3.* $\operatorname{Spec}\mathbb{Z}$'den başka, tamlık şeması olan kapalı alt şemalar $\operatorname{Spec}\mathbb{F}_p$'lerdir. $0 \to \mathbb{Z} \xrightarrow{p} \mathbb{Z} \to \mathbb{F}_p \to 0$ dizisi $[\mathbb{F}_p] = [\mathbb{Z}] - [\mathbb{Z}] = 0$ verir. Demek ki rankın çekirdeği $0$'dır.

*Madde 4.* $Q$'nun ideal demeti $\mathcal{O}(-1)$'dir ve $\kappa(Q) \otimes \mathcal{O}(j) \cong \kappa(Q)$'dur. Demek ki bütün $j \in \mathbb{Z}$ için $[\mathcal{O}(j)] - [\mathcal{O}(j - 1)] = [\kappa(Q)]$ ve $[\mathcal{O}(m)] = [\mathcal{O}] + m[\kappa(Q)]$'dur. Bir $P$ kapalı noktası, derecesi bir $e$ olan bir $F$ formu için $V_+(F)$'dir. Demek ki $[\kappa(P)] = [\mathcal{O}] - [\mathcal{O}(-e)] = e[\kappa(Q)]$'dur. 1\. madde gereğince $[\mathcal{O}]$ ve $[\kappa(Q)]$ sınıfları grubu üretir. (rank, $\chi$) homomorfizması onları $\mathbb{Z}^2$'nin bir tabanı olan $(1, 1)$ ve $(0, 1)$'e gönderir. Demek ki bir izomorfizmadır.
:::

::: solution exr:sfin-low-degree
Bu alıştırma bize aittir. $h$, $H$'nin bir doğrusal formu ve $\mathcal{I}_\Gamma$, $H \cong \mathbb{P}^2_k$'de $\Gamma$'nın ideal demeti olsun. $C$ bir tamlık şeması olduğundan ve $H$'nin içinde olmadığından, $h$ formu $\mathcal{O}_C$ üzerinde bir sıfır bölen değildir. Demek ki şu dizi
$$ 0 \to \mathcal{I}(m - 1) \xrightarrow{h} \mathcal{I}(m) \to \mathcal{I}_\Gamma(m) \to 0 $$
bütün $m$'ler için tamdır.

*Noktalar.* Noktalar bir doğru üzerinde olmadığından $h^1(\mathcal{I}_\Gamma(0)) = d - 1$ ve $h^1(\mathcal{I}_\Gamma(1)) = d - 3$'tür. $m \geq 2$ için $h^1(\mathcal{I}_\Gamma(m)) = 0$'dır. $d = 5$ için bu, @exr:sfin-five-points alıştırmasıdır. $d = 4$ ve $P \in \Gamma$ için, öteki noktaların ikisinden geçen bir doğru ile üçüncüsünden geçen ve $P$'den geçmeyen bir doğru, $P$'yi içermeyen bir konik verir. $d = 3$ için öteki iki noktadan geçen doğruyu ve $P$'yi içermeyen herhangi bir doğruyu alın. Ayrıca $m \geq -2$ için $H^2(\mathcal{I}_\Gamma(m)) \cong H^2(\mathcal{O}_H(m)) = 0$'dır. Demek ki $\mathcal{I}_\Gamma$, $3$-düzenlidir.

*Madde 1.* $i = 3$ için $H^3(\mathcal{I}(d - 4)) \cong H^3(\mathcal{O}(d - 4))$ grubu $0$'dır. $i = 2$ için, $H^1(\mathcal{I}_\Gamma(t + 1)) = 0$ ise $H^2(\mathcal{I}(t)) \to H^2(\mathcal{I}(t + 1))$ dönüşümü birebirdir. Bu, bütün $t \geq 1$ için, $d = 3$ ise $t = 0$ için de geçerlidir. Demek ki bütün $t \geq d - 3$ için geçerlidir. Büyük $t$ için gruplar $0$'dır, dolayısıyla $H^2(\mathcal{I}(d - 3)) = 0$'dır. Geriye yalnızca $i = 1$ için olan grup kalır ve boyutu $a_{d-2}$'dir.

@cor:sfin-functions gereğince $H^0(\mathcal{O}_C) = k$'dir, dolayısıyla $a_0 = 0$'dır. Dizi $a_1 \leq a_0 + h^1(\mathcal{I}_\Gamma(1)) = d - 3$ verir. $m \geq 2$ için $H^1(\mathcal{I}(m - 1)) \to H^1(\mathcal{I}(m))$'nin örten olduğunu gösterir. Demek ki $a_{m-1} \geq a_m$'dir. Bunlar eşitse bu dönüşüm birebirdir de ve $H^0(\mathcal{I}(m)) \to H^0(\mathcal{I}_\Gamma(m))$ örtendir.

*Madde 2.* $d = 3$ için $a_1 = 0$'dır. $d = 4$ olsun. O zaman $a_1 \leq 1$'dir. $a_2 = 1$ olduğunu varsayın; demek ki $a_1 = 1$'dir ve $H^0(\mathcal{I}(2)) \to H^0(\mathcal{I}_\Gamma(2))$ örtendir. $\ell_{ij}$, $\Gamma$'nın iki noktasından geçen doğruların doğrusal formları ve $q_1 = \ell_{12}\ell_{34}$, $q_2 = \ell_{13}\ell_{24}$ olsun. Noktaların herhangi üçü bir doğru üzerinde değildir, dolayısıyla bu dört doğru farklıdır ve $q_1, q_2$'nin ortak çarpanı yoktur. $V_+(q_1, q_2)$ şemasının uzunluğu $4$'tür ve $\Gamma$'yı içerir, dolayısıyla $\Gamma$'dır. Bu, $0 \to \mathcal{O}_H(-4) \to \mathcal{O}_H(-2)^2 \to \mathcal{I}_\Gamma \to 0$ tam dizisini verir. $H^1(\mathcal{O}_H(m - 4))$ grupları $0$'dır. Demek ki her $m \geq 2$ için $H^0(\mathcal{I}_\Gamma(m))$ uzayını, $q_1$ ve $q_2$'nin derecesi $m - 2$ olan formlarla çarpımları gerer. Bütün bu çarpımlar $H^0(\mathcal{I}(m))$'ye kaldırılır. Demek ki $m \geq 2$ olan bütün $H^1(\mathcal{I}(m - 1)) \to H^1(\mathcal{I}(m))$ dönüşümleri izomorfizmalardır ve bütün $m \geq 1$ için $a_m = 1$'dir. Bu, @thm:sfin-serre ile çelişir. Demek ki $a_2 = 0$'dır.

*Madde 3, tam kesişim.* $d = 5$ olsun; demek ki $a_1 \leq 2$'dir. $m \geq 3$ ve $a_{m-1} = a_m$ olsun. O zaman $H^0(\mathcal{I}(m)) \to H^0(\mathcal{I}_\Gamma(m))$ örtendir. $\mathcal{I}_\Gamma$, $3$-düzenli olduğundan, @thm:sfin-mumford teoreminin 2. maddesi, $q \geq m$ için $\mathcal{I}_\Gamma(q)$'nun kesitlerinin, $\mathcal{I}_\Gamma(m)$'nin kesitlerinin formlarla çarpımlarının toplamları olduğunu gösterir. Daha önceki gibi, $m - 1$ derecesinden başlayarak bütün dönüşümler izomorfizmalardır ve $a_{m-1} = 0$'dır. Demek ki $m \geq 3$ için ya $a_{m-1} = 0$'dır ya da $a_m < a_{m-1}$'dir. Şimdi $a_3 \neq 0$ olsun. O zaman $a_1 = a_2 = 2$ ve $a_3 = 1$'dir.

$a_1 = a_2$ olduğundan $H^0(\mathcal{I}(2)) \to H^0(\mathcal{I}_\Gamma(2))$ dönüşümü örtendir. $C$ bir düzlemin içinde olmadığından $H^0(\mathcal{I}(1))$ çekirdeği $0$'dır. Varış uzayının boyutu $6 - 5 = 1$'dir. Demek ki $C$'yi içeren, bir çarpan farkıyla, bir $Q$ kuadriği vardır. $D = Q|_H$ kısıtlaması $0$ değildir; aksi hâlde $Q$ doğrusal formların bir çarpımı olurdu ve $C$ bir düzlemin içinde olurdu. $D$ iki doğrusal formun çarpımı ise beş noktanın üçü bir doğru üzerindedir. Demek ki $D$ indirgenemezdir ve $Q$ da indirgenemezdir. $m = 3$ için olan dizide $h^1(\mathcal{I}_\Gamma(3)) = 0$ ve $h^0(\mathcal{I}_\Gamma(3)) = 10 - 5 = 5$'tir. Demek ki
$$ h^0(\mathcal{I}(3)) = h^0(\mathcal{I}(2)) + h^0(\mathcal{I}_\Gamma(3)) - a_2 + a_3 = 1 + 5 - 2 + 1 = 5 . $$
$Q$'nun doğrusal formlarla çarpımlarının uzayının boyutu $4$'tür. Demek ki $Q$'nun bir katı olmayan bir $F \supset C$ kübiği vardır ve $X = V_+(Q, F)$, $C$'yi içeren, tipi $(2, 3)$ olan bir tam kesişimdir.

*$X \cap H$ şeması sonludur ve uzunluğu $6$'dır.* $H$'de $V_+(D, F|_H)$'dir ve $D$ indirgenemezdir. Demek ki $F|_H$'nin $D$'nin bir katı olmaması gerekir. $F|_H = D\ell$ olduğunu varsayın. $\ell$'yi $\mathbb{P}^3$ üzerinde bir doğrusal forma kaldırın. O zaman bir $q$ kuadriği için $F - Q\ell = hq$'dur. $C$ eğrisi bir tamlık şemasıdır ve $H$'nin içinde değildir, dolayısıyla $q$, $C$ üzerinde $0$'dır ve $q$, $Q$'nun bir katıdır. O zaman $F$, $Q$'nun bir katıdır ve bu bir çelişkidir. Uzunluk $2 \cdot 3 = 6$'dır.

*$X$'te $C$'nin ideal demeti.* $\mathcal{J}$, $\mathcal{O}_X \to \mathcal{O}_C$'nin çekirdeği olsun. @thm:cpsp-intersection gereğince $m < 0$ için $H^0(\mathcal{O}_X(m)) = 0$'dır. Desteği sonlu olan, sıfırdan farklı bir demet için her burgudan sonra $H^0 \neq 0$'dır. Demek ki $\mathcal{O}_X$'in, desteği sonlu olan, sıfırdan farklı bir alt demeti yoktur, $\mathcal{J}$'nin de yoktur. $h : \mathcal{O}_X(-1) \to \mathcal{O}_X$'in çekirdeğinin desteği sonlu $X \cap H$ kümesindedir, dolayısıyla çekirdek $0$'dır. Demek ki $h$, $\mathcal{O}_X$, $\mathcal{J}$ ve $\mathcal{O}_C$ üzerinde birebirdir ve $\mathcal{J}/h\mathcal{J}$, $\mathcal{O}_{X \cap H} \to \mathcal{O}_\Gamma$'nın çekirdeğidir. Uzunluğu $6 - 5 = 1$'dir.

*Destek bir doğrudur.* Demek ki $\mathcal{J} \neq 0$'dır ve desteği, tamlık şeması olan bir $Z$ eğrisi içerir. $\mathcal{J}_Z$, $\mathcal{J}|_Z$'nin, burulma kesitlerinden oluşan alt demetine bölümü olsun. $0$ değildir ve $X \cap H$ sonlu olduğundan $h$ onun üzerinde birebirdir. $Z$ eğrisi $H$ ile kesişir. Nakayama lemması gereğince $\mathcal{J}_Z/h\mathcal{J}_Z \neq 0$'dır. Bu, $\mathcal{J}/h\mathcal{J}$'nin bir bölümüdür, dolayısıyla eşittirler. $\mathcal{N}$, $\mathcal{J} \to \mathcal{J}_Z$'nin çekirdeği olsun. $h$, $\mathcal{J}_Z$ üzerinde birebir olduğundan, $h$ ile alınan bölümlerin dizisi tamdır ve $\mathcal{N}/h\mathcal{N} = 0$'dır. Demek ki $\mathcal{N}$'nin desteği $H$ ile kesişmez. O zaman sonludur ve $\mathcal{N} = 0$'dır. Demek ki $\mathcal{J} = \mathcal{J}_Z$, burulmasız bir $\mathcal{O}_Z$-modülüdür ve $Z \cap H$'nin her noktasındaki sapı $0$ değildir. Bu yüzden $Z \cap H$ tek bir $P$ noktasıdır. Nakayama lemması gereğince $\mathcal{J}_P$'yi bir eleman üretir, dolayısıyla $\mathcal{J}_P \cong \mathcal{O}_{Z,P}$'dir ve $\mathcal{O}_{Z,P}/h$'nin uzunluğu $1$'dir. Demek ki $Z \cap H$'nin uzunluğu $1$'dir.

$Z$'yi içermeyen her $\Pi$ düzlemi için $Z \cap \Pi$'nin uzunluğu $\chi(\mathcal{O}_Z(m)) - \chi(\mathcal{O}_Z(m - 1))$'dir. Demek ki hepsi için aynı sayıdır ve bu sayı $1$'dir. $Z$'nin iki kapalı noktasını alın. İkisinden de geçen her düzlem $Z$'yi içerir. Demek ki $Z$, bu iki noktadan geçen $L$ doğrusudur. $L \cong \mathbb{P}^1_k$ üzerinde burulmasız $\mathcal{J}$ demeti, rankı $1$ olan bir yerel serbest demettir. Demek ki @thm:cpsp-splitting gereğince bir $c$ için $\mathcal{J} \cong \mathcal{O}_L(-c)$'dir.

*$c$ sayısı.* @exr:sfin-regularity-intersection gereğince $\mathbb{P}^3$'te $X$'in $\mathcal{I}_X$ ideal demeti $4$-düzenlidir. Demek ki $H^1(\mathcal{I}_X(3)) = 0$'dır ve @thm:sfin-mumford teoreminin 1. maddesi $H^2(\mathcal{I}_X(3)) = 0$ verir. O zaman $0 \to \mathcal{I}_X \to \mathcal{I} \to \mathcal{J} \to 0$ dizisi şunu verir:
$$ a_3 = h^1(\mathcal{J}(3)) = h^1(\mathbb{P}^1, \mathcal{O}(3 - c)) . $$
$a_3 = 1$'den $3 - c = -2$ ve $c = 5$ elde ederiz. $L$ doğrusu $X$'in içindedir. Demek ki $\mathcal{J} \to \mathcal{O}_L$'nin görüntüsü, $L$'de $C \cap L$'nin ideal demetidir. $C$ bir doğru olmadığından $0$ değildir. Demek ki $\mathcal{J}$ ona izomorftur ve $C \cap L$'nin uzunluğu $c = 5$'tir.

*Çelişki.* $\Pi$, $L$'yi içeren bir düzlem olsun. $Z$'de olduğu gibi, $C \cap \Pi$'nin uzunluğu $C \cap H$'nin uzunluğudur ve bu $5$'tir. Uzunluğu yine $5$ olan $C \cap L$'yi içerir. Demek ki $C \cap \Pi = C \cap L$'dir. $C$'nin her kapalı noktası, $L$'yi içeren bir düzlemin içindedir. Demek ki bunların her biri $L$ üzerindedir ve $C = L$ bir düzlemin içindedir. Bu bir çelişkidir ve $a_3 = 0$'dır.

*Madde 4.* @ex:sfin-regularities gereğince $C_d$ eğrisi için $\operatorname{reg}\mathcal{I}_d = d - 1$'dir. $C_d$ bir tamlık şemasıdır ve bir düzlemin içinde değildir. Gruson, Lazarsfeld ve Peskine'in bir teoremi, $\mathbb{P}^3$'te $d - 1$ sınırını bütün $d$'ler için ve $H$ üzerine hiçbir varsayım olmadan verir. Onu burada ispatlamıyoruz. [@giaimo2006] makalesinin girişi, onu $\mathbb{P}^n$'de tamlık şeması olan ve bir hiperdüzlemin içinde olmayan eğriler için, $d + 2 - n$ sınırıyla ifade eder.
:::

::: solution exr:sfin-lean
İspat $n$ üzerinden tümevarımladır. $n = 0$ için $d_0$ dönüşümü birebirdir, dolayısıyla görüntüsünün boyutu $V_0$'ın boyutudur. Tümevarım adımında $V_{n+1}$'in boyutu, $d_{n+1}$'in görüntüsünün ve çekirdeğinin boyutlarının toplamıdır. Çekirdek $d_n$'nin görüntüsüdür ve önceki toplamla sadeleşir.

```lean
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas
import Mathlib.Algebra.Exact.Basic
import Mathlib.Algebra.BigOperators.Intervals

open Module

variable {K : Type*} [Field K] (V : ℕ → Type*) [∀ i, AddCommGroup (V i)]
  [∀ i, Module K (V i)] [∀ i, FiniteDimensional K (V i)]

theorem alternating_partial_sum (d : ∀ i, V i →ₗ[K] V (i + 1))
    (h0 : Function.Injective (d 0)) (hd : ∀ i, Function.Exact (d i) (d (i + 1))) (n : ℕ) :
    ∑ i ∈ Finset.range (n + 1), (-1 : ℤ) ^ i * finrank K (V i) =
      (-1) ^ n * finrank K (LinearMap.range (d n)) := by
  induction n with
  | zero => simp [LinearMap.finrank_range_of_inj h0]
  | succ n ih =>
    have hker : LinearMap.ker (d (n + 1)) = LinearMap.range (d n) :=
      LinearMap.exact_iff.mp (hd n)
    have hdim := LinearMap.finrank_range_add_finrank_ker (d (n + 1))
    rw [hker] at hdim
    rw [Finset.sum_range_succ, ih, ← hdim]
    push_cast
    ring

theorem alternating_sum_eq_zero (d : ∀ i, V i →ₗ[K] V (i + 1))
    (h0 : Function.Injective (d 0)) (hd : ∀ i, Function.Exact (d i) (d (i + 1))) (n : ℕ)
    (hn : Subsingleton (V (n + 1))) :
    ∑ i ∈ Finset.range (n + 1), (-1 : ℤ) ^ i * finrank K (V i) = 0 := by
  rw [alternating_partial_sum V d h0 hd n, finrank_zero_of_subsingleton]
  simp
```

Demetlerin bir tam dizisinin kohomolojisi için bu, $\chi$'nin toplamsallığıdır.
:::
