---
title: "Çözümler"
source: content/G5-algebraic-topology/09-cohomology/solutions.md
source_hash: "e00b1c65"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:coh-examples
1. Değerler $\delta g([0,1]) = 2$, $\delta g([1,2]) = -1$, $\delta g([0,2]) = 1$, $\delta g([3,4]) = 2$, $\delta g([4,5]) = -3$ ve $\delta g([3,5]) = -1$'dir. İçteki üçgenin çevresindeki toplam, her kosınır için olduğu gibi, $2 - 3 + 1 = 0$'dır.
2. Hiçbir şey söylemez. Çizgenin üçgeni yoktur, dolayısıyla $2$-kozincir yoktur ve $\delta f = 0$ ayrıtlar üzerindeki her $f$ fonksiyonu için geçerlidir.
3. Köşeler $0, 1, 2, 3$ olsun ve $f$ bir $1$-koçevrim olsun. $g(0) = 0$ ve $i = 1, 2, 3$ için $g(i) = f([0, i])$ alın. $0 < i < j$ için $[0, i, j]$ üçgeni üzerindeki koçevrim koşulu $f([i, j]) - f([0, j]) + f([0, i]) = 0$ olarak okunur, dolayısıyla $f([i, j]) = g(j) - g(i)$'dir. Ayrıca $f([0, i]) = g(i) - g(0)$'dır. Demek ki $f = \delta g$'dir.
:::

::: answer chk:coh-coefficients
1. @lem:coh-tensor-rules gereğince $\mathbb{Z}/4 \otimes \mathbb{Z}/6 \cong \mathbb{Z}/\gcd(4, 6) = \mathbb{Z}/2$ ve $(\mathbb{Z} \oplus \mathbb{Z}/3) \otimes \mathbb{Z}/6 \cong \mathbb{Z}/6 \oplus \mathbb{Z}/3$'tür.
2. $k \otimes b \mapsto k b$ olan $\mathbb{Z} \otimes \mathbb{Z}/2 \cong \mathbb{Z}/2$ altında $2 \otimes 1$ elemanı $0$'a gider, dolayısıyla $0$'dır. $2 \mathbb{Z}$ grubu $2 k \mapsto k$ ile $\mathbb{Z}$'ye izomorftur ve bu, $2 \otimes 1$'i $0$ olmayan $1 \otimes 1$'e gönderir. Demek ki $2 \mathbb{Z} \to \mathbb{Z}$ içerme dönüşümü birebirdir, ama $\mathbb{Z}/2$ ile tensör çarpımı $0$'dır.
3. Katsayıları $\mathbb{Z}/2$'de olan zincirler $0$ ve $1$ derecelerinde $\mathbb{Z}/2$'dir. Ayrıtın sınırı $v - v = 0$'dır. Demek ki $H_0(S^1; \mathbb{Z}/2) \cong H_1(S^1; \mathbb{Z}/2) \cong \mathbb{Z}/2$'dir ve öteki gruplar $0$'dır.
:::

::: answer chk:coh-ext
1. @prop:coh-ext-cyclic ve @prop:coh-tor-cyclic gereğince $\operatorname{Ext}(\mathbb{Z}/6 \oplus \mathbb{Z}, \mathbb{Z}/4) \cong \mathbb{Z}/\gcd(6, 4) \oplus 0 = \mathbb{Z}/2$ ve $\operatorname{Tor}(\mathbb{Z}/6 \oplus \mathbb{Z}, \mathbb{Z}/4) \cong \mathbb{Z}/2$'dir.
2. Her rasyonel sayı bir başkasının $n$ katı olduğundan $\operatorname{Ext}(\mathbb{Z}/n, \mathbb{Q}) \cong \mathbb{Q}/n \mathbb{Q} = 0$'dır. $\operatorname{Tor}(\mathbb{Z}/n, \mathbb{Q})$, $n x = 0$ olan $x \in \mathbb{Q}$'ların kümesidir, dolayısıyla $0$'dır.
3. $(1, 1)$'in mertebesi $6$ olduğundan $1 \mapsto (1, 1)$ olan $\mathbb{Z} \to \mathbb{Z}/2 \oplus \mathbb{Z}/3$ dönüşümü örtendir. Çekirdeği $6 \mathbb{Z}$'dir. Demek ki $0 \to \mathbb{Z} \xrightarrow{6} \mathbb{Z} \to \mathbb{Z}/2 \oplus \mathbb{Z}/3 \to 0$ bir serbest çözülümdür.
:::

::: answer chk:coh-cohomology
1. Kozincirler $0$ ve $1$ derecelerinde $\mathbb{Z}$'dir ve $\delta v^*$'ın $e$ ayrıtı üzerindeki değeri $v^*(\partial e) = v^*(v - v) = 0$'dır. Demek ki $H^0(S^1) \cong H^1(S^1) \cong \mathbb{Z}$'dir ve öteki gruplar $0$'dır.
2. Bir $0$-koçevrim, her yol bileşeni üzerinde sabit olan bir fonksiyondur (@exr:coh-h0). Demek ki $H^0(X; \mathbb{Z}/3) \cong (\mathbb{Z}/3)^2$'dir.
3. @eq:coh-rp2-delta gereğince $\delta (a^* + c^*) = (- \sigma^* + \tau^*) + (\sigma^* + \tau^*) = 2 \tau^*$'dır. Bu, tam sayı katsayılarıyla $0$ değildir, dolayısıyla $a^* + c^*$ bir koçevrim değildir. Katsayılar $\mathbb{Z}/2$'de iken $0$'dır, dolayısıyla $a^* + c^*$ bir koçevrimdir.
:::

::: answer chk:coh-uct
1. @eq:coh-uct-space gereğince $H^0 \cong \mathbb{Z}$, $H^1 \cong \operatorname{Hom}(\mathbb{Z}^2 \oplus \mathbb{Z}/3, \mathbb{Z}) \cong \mathbb{Z}^2$, $H^2 \cong \operatorname{Hom}(\mathbb{Z}/4, \mathbb{Z}) \oplus \operatorname{Ext}(\mathbb{Z}^2 \oplus \mathbb{Z}/3, \mathbb{Z}) \cong \mathbb{Z}/3$ ve $H^3 \cong \operatorname{Ext}(\mathbb{Z}/4, \mathbb{Z}) \cong \mathbb{Z}/4$'tür. $n \ge 4$ için $H^n$ grupları $0$'dır.
2. $G = \mathbb{Z}/2$ ile kohomoloji, $0$'dan $3$'e kadar olan derecelerde $\mathbb{Z}/2$, $(\mathbb{Z}/2)^2$, $\mathbb{Z}/2 \oplus 0$ ve $\operatorname{Ext}(\mathbb{Z}/4, \mathbb{Z}/2) \cong \mathbb{Z}/2$'dir. @thm:coh-uct-homology gereğince homoloji, $0$'dan $3$'e kadar olan derecelerde $\mathbb{Z}/2$, $(\mathbb{Z}/2)^2$, $\mathbb{Z}/4 \otimes \mathbb{Z}/2 \cong \mathbb{Z}/2$ ve $\operatorname{Tor}(\mathbb{Z}/4, \mathbb{Z}/2) \cong \mathbb{Z}/2$'dir. $\mathbb{Z}/3$ ikisinde de kaybolur.
3. Adım 1, @eq:coh-uct-split dizisinin parçalanması ve dualinin tam olması için $B_{n-1}$'in serbest olmasını gerektirir. Serbest gruplar olmadan teorem geçerli değildir. $0$ derecesinde $\mathbb{Z}/2$, öteki derecelerde $0$ olan kompleks için $H_0 = \mathbb{Z}/2$'dir, ama değerleri $\mathbb{Z}$'de olan kozincirlerinin hepsi $0$'dır. Demek ki $H^1 = 0$'dır, oysa formül $\operatorname{Ext}(\mathbb{Z}/2, \mathbb{Z}) \cong \mathbb{Z}/2$ verir.
:::

::: answer chk:coh-computations
1. @eq:coh-rpn gereğince $H^k(\mathbb{R}P^5)$, $k = 0, \dots, 5$ için $\mathbb{Z}, 0, \mathbb{Z}/2, 0, \mathbb{Z}/2, \mathbb{Z}$ ve $H^k(\mathbb{R}P^6)$, $k = 0, \dots, 6$ için $\mathbb{Z}, 0, \mathbb{Z}/2, 0, \mathbb{Z}/2, 0, \mathbb{Z}/2$'dir. Daha yüksek derecelerdeki bütün gruplar $0$'dır.
2. $d = \gcd(6, 4) = 2$ ile @exr:coh-lens gereğince gruplar $0$'dan $3$'e kadar olan derecelerde $\mathbb{Z}/4, \mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/4$, daha yukarıda $0$'dır.
3. @eq:coh-uct-z gereğince $H^1(N_3) \cong \mathbb{Z}^2$ ve $H^2(N_3) \cong \mathbb{Z}/2$'dir.
:::

::: answer chk:coh-circle-maps
1. $S^2$ küresi basit bağlantılıdır, dolayısıyla @prop:coh-h1-hom gereğince $H^1(S^2) \cong \operatorname{Hom}(\pi_1(S^2), \mathbb{Z}) = 0$'dır. @thm:coh-circle-maps gereğince $[S^2, S^1]$ kümesinin tek bir elemanı vardır.
2. Dönüşüm @eq:coh-torus-map ile verilen $f_{3, -1}$'dir. $a$ boyunca dolanımı $3$, $b$ boyunca dolanımı $-1$'dir, dolayısıyla $\Theta[f]$, $a$ üzerinde $3$, $b$ üzerinde $-1$ değerini alan sınıftır.
3. $H^1(S^1 \vee S^1) \cong \mathbb{Z}^2$'dir, dolayısıyla her tam sayı ikilisi için bir tane olmak üzere sayılabilir sonsuzlukta sınıf vardır. Bir sınıf, dönüşümün iki çember üzerindeki dereceleriyle verilir.
:::

## Alıştırmalar

::: solution exr:coh-tensor-zero
Her tensör çarpımında $a \otimes 0 = a \otimes (0 + 0) = 2 (a \otimes 0)$'dır, dolayısıyla $a \otimes 0 = 0$'dır ve aynı biçimde $0 \otimes b = 0$'dır. $\mathbb{Z}/2 \otimes \mathbb{Z}/3$'te şu geçerlidir:
$$ a \otimes b = 3 (a \otimes b) - 2 (a \otimes b) = a \otimes 3 b - 2 a \otimes b = a \otimes 0 - 0 \otimes b = 0 . $$
$a \otimes b$ elemanları grubu üretir, dolayısıyla grup $0$'dır. $\gcd(m, n) = 1$ için $s m + t n = 1$ olan $s$, $t$ tam sayılarını seçin. O zaman $a \in \mathbb{Z}/m$ ve $b \in \mathbb{Z}/n$ için $a \otimes b = s (m a \otimes b) + t (a \otimes n b) = 0$'dır.
:::

::: solution exr:coh-h0
$(-1)$-kozincir yoktur, dolayısıyla $H^0(X; G)$, $0$-koçevrimlerin grubudur. Bir $0$-kozincir, $X$'in noktalarından $G$'ye giden bir $\varphi$ fonksiyonudur. Bir $\sigma$ tekil $1$-simpleksi, yani bir yol için $(\delta \varphi)(\sigma) = \varphi(\sigma(1)) - \varphi(\sigma(0))$'dır. Demek ki $\varphi$, ancak ve ancak her yolun iki ucunda aynı değeri alıyorsa, yani her yol bileşeni üzerinde sabit ise bir koçevrimdir.

$X = \{ 0 \} \cup \{ 1/k : k \ge 1 \}$ uzayı sayılabilirdir ve görüntüsü bağlantılı olduğundan ondaki bir yol sabittir. Demek ki her nokta bir yol bileşenidir. O zaman $H_0(X)$, sayılabilir $X$ kümesi üzerinde serbesttir, dolayısıyla sayılabilirdir. Ama $H^0(X; \mathbb{Z})$ bütün $X \to \mathbb{Z}$ fonksiyonlarının grubudur ve yalnızca değerleri $\{ 0, 1 \}$'de olan fonksiyonlar bile sayılamaz bir küme oluşturur.
:::

::: solution exr:coh-delta-squared
$g_i = g(i)$ yazın. O zaman $\delta g$, $[0, 1]$ üzerinde $g_1 - g_0$, $[1, 2]$ üzerinde $g_2 - g_1$ ve $[0, 2]$ üzerinde $g_2 - g_0$ değerlerini alır. Üçgen üzerinde şu olur:
$$ \delta \delta g ([0, 1, 2]) = (g_2 - g_1) - (g_2 - g_0) + (g_1 - g_0) = 0 . $$
Genel olarak her $\varphi$ kozinciri için $\delta \delta \varphi = \varphi \circ \partial \circ \partial = \varphi \circ 0 = 0$'dır.
:::

::: solution exr:coh-lean-hom
$1 \in \mathbb{Z}/2$ elemanı $1 + 1 = 0$'ı sağlar. Demek ki her $x$ için $\mathbb{Z}$'de $2 f(x) = f(x + x) = f(0) = 0$ ve $f(x) = 0$'dır.

```lean
import Mathlib.Data.ZMod.Basic
import Mathlib.Tactic

example (f : ZMod 2 →+ ℤ) : f = 0 := by
  apply AddMonoidHom.ext
  intro x
  have hx : x + x = 0 := by
    revert x
    decide
  have h : f x + f x = 0 := by
    rw [← map_add, hx, map_zero]
  rw [AddMonoidHom.zero_apply]
  omega
```
:::

::: solution exr:coh-sphere-wedge
$S^2 \vee S^4$ uzayının $0$, $2$ ve $4$ boyutlarının her birinde bir hücresi olan bir CW yapısı vardır. Hiçbir iki hücre komşu boyutlarda değildir, dolayısıyla bütün hücresel sınırlar $0$'dır. @thm:cell-cellular-singular gereğince $H_n(S^2 \vee S^4)$, $n = 0, 2, 4$ için $\mathbb{Z}$, öteki durumlarda $0$'dır. @prop:coh-free-case gereğince $H^n(S^2 \vee S^4)$, $n = 0, 2, 4$ için $\mathbb{Z}$, öteki durumlarda $0$'dır. Simit için $n = 0, 1, 2$ iken $H_n = \mathbb{Z}, \mathbb{Z}^2, \mathbb{Z}$'dir (@prop:cell-surfaces), dolayısıyla $H^n(S^1 \times S^1)$, $\mathbb{Z}, \mathbb{Z}^2, \mathbb{Z}$'dir.

@prop:cell-cpn gereğince $\mathbb{C}P^2$'nin de $0$, $2$, $4$ boyutlarının her birinde bir hücresi ve aynı grupları vardır. Demek ki kohomoloji grupları iki uzayı birbirinden ayırmaz. Uzaylar homotopi denk değildir, ama ispat sıradaki bölümün kohomoloji üzerindeki çarpımını gerektirir.
:::

::: solution exr:coh-ext-tor-cyclic
$0 \to \mathbb{Z} \xrightarrow{m} \mathbb{Z} \to \mathbb{Z}/m \to 0$ çözülümünü kullanın. @prop:coh-ext-cyclic ispatı gereğince $\operatorname{Ext}(\mathbb{Z}/m, \mathbb{Z}/n) \cong (\mathbb{Z}/n) / m (\mathbb{Z}/n)$'dir. $m (\mathbb{Z}/n)$ alt grubunu $d$ üretir, dolayısıyla bölüm grubu, mertebesi $d$ olan bir devirli gruptur. Onu, $1 \mapsto 1$ olan $F_1 = \mathbb{Z} \to \mathbb{Z}/n$ homomorfizmasının sınıfı üretir. @prop:coh-tor-cyclic gereğince $\operatorname{Tor}(\mathbb{Z}/m, \mathbb{Z}/n)$, $m x = 0$ olan $x \in \mathbb{Z}/n$'lerin kümesidir. Bunlar $n/d$'nin katlarıdır, yani $n/d$'nin ürettiği, mertebesi $d$ olan bir devirli gruptur.

İkinci iddia için $A \cong \mathbb{Z}^b \oplus \mathbb{Z}/t_1 \oplus \cdots \oplus \mathbb{Z}/t_s$ yazın (@thm:fab-structure). @prop:coh-tor-cyclic gereğince $\operatorname{Tor}(\mathbb{Z}, \mathbb{Q}/\mathbb{Z}) = 0$'dır ve $\operatorname{Tor}(\mathbb{Z}/t, \mathbb{Q}/\mathbb{Z})$, $t x = 0$ olan $x \in \mathbb{Q}/\mathbb{Z}$'lerin kümesidir. Bu kümeyi $1/t$'nin sınıfı üretir ve küme, mertebesi $t$ olan bir devirli gruptur. Demek ki $\operatorname{Tor}(A, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/t_1 \oplus \cdots \oplus \mathbb{Z}/t_s$'dir ve bu, $A$'nın burulma alt grubudur.
:::

::: solution exr:coh-klein
Katsayılar $\mathbb{Z}/2$'de iken işaretler kaybolur. $\delta a^*$, $\delta b^*$ ve $\delta c^*$'ın her biri $\sigma^* + \tau^*$'dır ve $\delta v^* = 0$'dır. Demek ki $H^0(K; \mathbb{Z}/2) \cong \mathbb{Z}/2$'dir. $x a^* + y b^* + z c^*$ kozinciri, $\mathbb{Z}/2$'de $x + y + z = 0$ olduğunda bir koçevrimdir. Bu koçevrimler mertebesi $4$ olan bir grup oluşturur ve $1$ derecesinde $0$'dan başka kosınır yoktur. Demek ki $a^* + c^*$, $a^* + b^*$ tabanıyla $H^1(K; \mathbb{Z}/2) \cong (\mathbb{Z}/2)^2$'dir. $2$ derecesinde kosınırlar $0$ ve $\sigma^* + \tau^*$'dır, dolayısıyla $H^2(K; \mathbb{Z}/2) \cong \mathbb{Z}/2$'dir ve onu $\sigma^*$'ın sınıfı üretir.

$H_0(K) = \mathbb{Z}$, $H_1(K) = \mathbb{Z} \oplus \mathbb{Z}/2$ ve $H_2(K) = 0$ ile @thm:coh-uct şunu verir:
$$ H^1(K; \mathbb{Z}/2) \cong \operatorname{Hom}(\mathbb{Z} \oplus \mathbb{Z}/2, \mathbb{Z}/2) \cong (\mathbb{Z}/2)^2 , \qquad H^2(K; \mathbb{Z}/2) \cong \operatorname{Ext}(\mathbb{Z} \oplus \mathbb{Z}/2, \mathbb{Z}/2) \cong \mathbb{Z}/2 . $$
İki yol aynı sonucu verir.
:::

::: solution exr:coh-lens
Kısım 9.6'nın hücresel kozincir kompleksi, katsayılar $\mathbb{Z}/k$'de iken, şudur:
$$ \mathbb{Z}/k \xrightarrow{0} \mathbb{Z}/k \xrightarrow{m} \mathbb{Z}/k \xrightarrow{0} \mathbb{Z}/k . $$
Demek ki $H^0$ ve $H^3$, $\mathbb{Z}/k$'dir. $H^1$, $\mathbb{Z}/k$ üzerinde $m$ ile çarpmanın çekirdeği, yani $k/d$'nin katlarıdır ve mertebesi $d$ olan bir gruptur. $H^2$, $(\mathbb{Z}/k) / m (\mathbb{Z}/k)$'dir ve $m (\mathbb{Z}/k)$'yi $d$ üretir, dolayısıyla $H^2 \cong \mathbb{Z}/d$'dir. @prop:coh-cellular gereğince bunlar tekil gruplardır.

@thm:coh-uct ve $H_* = \mathbb{Z}, \mathbb{Z}/m, 0, \mathbb{Z}$ ile: $H^1 \cong \operatorname{Hom}(\mathbb{Z}/m, \mathbb{Z}/k) \cong \mathbb{Z}/d$ (@prop:modh-hom-cyclic), $H^2 \cong \operatorname{Ext}(\mathbb{Z}/m, \mathbb{Z}/k) \cong \mathbb{Z}/d$ ve $H^3 \cong \operatorname{Hom}(\mathbb{Z}, \mathbb{Z}/k) \cong \mathbb{Z}/k$'dir.
:::

::: solution exr:coh-hom-z2-z
Bir $f \colon \mathbb{Z}/2 \to \mathbb{Z}$ homomorfizması $2 f(1) = f(0) = 0$'ı sağlar, dolayısıyla $f(1) = 0$ ve $f = 0$'dır. Bir $\mathbb{Z}/2 \to \mathbb{Q}/\mathbb{Z}$ homomorfizması $1$'i, $2 x = 0$ olan bir $x$ elemanına, yani $0$'a ya da $1/2$'nin sınıfına gönderir. İki seçim de homomorfizma verir, dolayısıyla $\operatorname{Hom}(\mathbb{Z}/2, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/2$'dir.

Burada $H_0(\mathbb{R}P^2) = \mathbb{Z}$, $H_1(\mathbb{R}P^2) = \mathbb{Z}/2$ ve $H_2(\mathbb{R}P^2) = 0$'dır (@prop:shom-rp2). $1$ derecesinde @thm:coh-uct, $0 \to \operatorname{Ext}(\mathbb{Z}, \mathbb{Z}) \to H^1(\mathbb{R}P^2) \xrightarrow{\operatorname{ev}} \operatorname{Hom}(\mathbb{Z}/2, \mathbb{Z}) \to 0$ tam dizisini verir. Dıştaki iki grup da $0$'dır; birincisi $\mathbb{Z}$ serbest olduğu için $0$'dır. Demek ki $H^1(\mathbb{R}P^2) = 0$'dır. $2$ derecesinde $\operatorname{ev}$ dönüşümü $\operatorname{Hom}(H_2(\mathbb{R}P^2), \mathbb{Z}) = 0$'a gider, dolayısıyla @prop:coh-ext-cyclic gereğince $H^2(\mathbb{R}P^2) \cong \operatorname{Ext}(\mathbb{Z}/2, \mathbb{Z}) \cong \mathbb{Z}/2$'dir. $G = \mathbb{Q}/\mathbb{Z}$ ile @thm:coh-uct $H^0 \cong \mathbb{Q}/\mathbb{Z}$ ve şunları verir:
$$ H^1(\mathbb{R}P^2; \mathbb{Q}/\mathbb{Z}) \cong \operatorname{Hom}(\mathbb{Z}/2, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/2 , \qquad H^2(\mathbb{R}P^2; \mathbb{Q}/\mathbb{Z}) \cong \operatorname{Ext}(\mathbb{Z}/2, \mathbb{Q}/\mathbb{Z}) . $$
$\mathbb{Q}/\mathbb{Z}$'nin her elemanı bir başkasının iki katı olduğundan son grup $(\mathbb{Q}/\mathbb{Z}) / 2 (\mathbb{Q}/\mathbb{Z}) = 0$'dır. Demek ki bu katsayılarla burulma $1$ derecesinde görünür ve orada onu $\operatorname{ev}$ saptar.
:::

::: solution exr:coh-mv-torus
$A$ ve $B$'nin her biri bir dairesel halkadır, dolayısıyla $S^1$'e homotopi denktir ve $H^0 \cong H^1 \cong \mathbb{Z}$'dir. Kesişim iki dairesel halkadır ve $H^0 \cong H^1 \cong \mathbb{Z}^2$'dir. Bu uzayların bütün $H^2$ grupları $0$'dır. @thm:coh-cohomology-axioms teoremindeki dizi şöyle okunur:
$$ 0 \to H^0(T) \to \mathbb{Z}^2 \xrightarrow{\alpha} \mathbb{Z}^2 \to H^1(T) \to \mathbb{Z}^2 \xrightarrow{\beta} \mathbb{Z}^2 \to H^2(T) \to 0 . $$
$\alpha$ dönüşümü iki kısıtlamanın farkıdır: $(x, y) \mapsto (x - y, x - y)$. $A \cap B$'nin her bileşeninin orta çemberi $A$'da $A$'nın orta çemberine, $B$'de $B$'nin orta çemberine homotoptur. Bu orta çemberler aynı yönde yönlendirildiğinde $\beta$ da $(x, y) \mapsto (x - y, x - y)$'dir. Demek ki $\ker \alpha \cong \mathbb{Z}$, $\operatorname{coker} \alpha \cong \mathbb{Z}$, $\ker \beta \cong \mathbb{Z}$ ve $\operatorname{coker} \beta \cong \mathbb{Z}$'dir. Bu, $H^0(T) \cong \mathbb{Z}$ ve $H^2(T) \cong \mathbb{Z}$'yi ve kısa bir $0 \to \mathbb{Z} \to H^1(T) \to \mathbb{Z} \to 0$ tam dizisini verir. Sağdaki grup serbest olduğundan dizi parçalanır, dolayısıyla $H^1(T) \cong \mathbb{Z}^2$'dir. Bu, @prop:coh-free-case ve $H_*(T) = \mathbb{Z}, \mathbb{Z}^2, \mathbb{Z}$ ile uyumludur.
:::

::: solution exr:coh-ext-compute
`examples/G5/cohomology` paketinde, Smith normal biçimini $P$'ye ve $P^T$'ye uygulayan `Coker` ve `ExtZ` fonksiyonları vardır. Paketin `Ext` ve `Tor` fonksiyonları, @prop:coh-ext-cyclic ve @prop:coh-tor-cyclic önermelerinin en büyük ortak bölen kurallarını her devirli toplam terimine uygular.

Satırları $(2, 4)$ ve $(6, 8)$ olan $P$ için elemanların en büyük ortak böleni $2$, determinant $-8$'dir, dolayısıyla Smith biçimi $\operatorname{diag}(2, 4)$'tür. O zaman $A \cong \mathbb{Z}/2 \oplus \mathbb{Z}/4$ ve $\operatorname{Ext}(A, \mathbb{Z}) \cong \operatorname{Ext}(A, \mathbb{Z}/4) \cong \operatorname{Tor}(A, \mathbb{Z}/4) \cong \mathbb{Z}/2 \oplus \mathbb{Z}/4$'tür.

Satırları $(2, 0)$, $(0, 3)$ ve $(0, 0)$ olan $P$ için $A \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3 \oplus \mathbb{Z}$ ve $\operatorname{Ext}(A, \mathbb{Z}) \cong \mathbb{Z}^2 / P^T \mathbb{Z}^3 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3$'tür. $q = 4$ ile, $\gcd(3, 4) = 1$ olduğundan ve serbest parça hiçbir katkı vermediğinden, $\operatorname{Ext}(A, \mathbb{Z}/4) \cong \operatorname{Tor}(A, \mathbb{Z}/4) \cong \mathbb{Z}/2$'dir.
:::

::: solution exr:coh-cohomology-compute
`examples/G5/cohomology` paketinin `Cohomology` metodu @alg:coh-coboundary algoritmasını izler ve `CohomologyModP` aynısını $\mathbb{Z}/p$ üzerindeki ranklarla yapar. `UCT` fonksiyonu @alg:coh-uct algoritmasını izler. `TestTwoMethods` testi ikisini de simit, $\mathbb{R}P^2$, Klein şişesi ve $S^1 \vee S^1$ üzerinde $\mathbb{Z}$, $\mathbb{Z}/2$, $\mathbb{Z}/3$ ve $\mathbb{Z}/5$ katsayılarıyla çalıştırır. Sonuçlar Kısım 9.5'in tablosudur. $\mathbb{Z}/3$ ve $\mathbb{Z}/5$ katsayıları için yönlendirilemeyen iki yüzey burulmasını yitirir: $\mathbb{R}P^2$, $\mathbb{Z}/p, 0, 0$ verir, Klein şişesi ise $\mathbb{Z}/p, \mathbb{Z}/p, 0$ verir. Aynı test iki yöntemi $\mathbb{R}P^5$, $\mathbb{R}P^6$ ve $L(4, r)$ ile $L(5, r)$'nin hücresel kompleksleri üzerinde karşılaştırır ve `TestProjective` testi @eq:coh-rpn eşitliğini bütün $n \le 6$ değerleri için kozincirlerden kontrol eder.
:::

::: solution exr:coh-uct-proof
$Z_n$ ve $B_n$'yi @thm:coh-uct ispatındaki gibi yazın. @eq:coh-uct-split dizisi parçalanır, dolayısıyla $C_{n+1} = Z_{n+1} \oplus D_{n+1}$'dir ve $\partial$, $D_{n+1}$'i $B_n$ üzerine izomorfik olarak gönderir. Smith normal biçimi (@thm:snf-smith), sonlu ranklı serbest grupların $B_n \subseteq Z_n$ içerme dönüşümüne uygulandığında, $Z_n$'nin bir $z_1, \dots, z_k$ tabanını ve $d_1 z_1, \dots, d_r z_r$, $B_n$'nin bir tabanı olacak biçimde $d_1, \dots, d_r \ge 1$ tam sayılarını verir. $c_i \in D_{n+1}$, $\partial c_i = d_i z_i$ olan eleman olsun. O zaman $c_i$'ler $D_{n+1}$'in bir tabanını oluşturur. Bunu her derecede yapmak $C$'yi, $i > r$ için $n$ derecesinde $\mathbb{Z}$ olan $\mathbb{Z} z_i$ komplekslerinin ve $i \le r$ için $\mathbb{Z} c_i \xrightarrow{d_i} \mathbb{Z} z_i$ komplekslerinin direkt toplamı olarak yazar.

$n$ derecesinde $\mathbb{Z}$ için homoloji $n$ derecesinde $\mathbb{Z}$, kohomoloji $n$ derecesinde $G = \operatorname{Hom}(\mathbb{Z}, G)$'dir. Teorem geçerlidir. $n + 1$ ve $n$ derecelerindeki $\mathbb{Z} \xrightarrow{d} \mathbb{Z}$ için homoloji $n$ derecesinde $\mathbb{Z}/d$'dir. Kozincirler $n$ ve $n + 1$ derecelerinde $G \xrightarrow{d} G$'dir. Demek ki $H^n = \{ g : d g = 0 \} \cong \operatorname{Hom}(\mathbb{Z}/d, G)$ ve @prop:coh-ext-cyclic gereğince $H^{n+1} = G / d G \cong \operatorname{Ext}(\mathbb{Z}/d, G)$'dir. Teorem yine geçerlidir.

Homoloji, kohomoloji, $\operatorname{Hom}(\cdot, G)$ ve $\operatorname{Ext}(\cdot, G)$ sonlu direkt toplamları direkt toplamlara gönderir ($\operatorname{Ext}$ için @prop:coh-ext-cyclic). Demek ki @eq:coh-uct, $C$ için geçerlidir.
:::

::: solution exr:coh-hom-ext-sequence
$F_0$ ve $F_1$ serbest olduğundan $F_i$'den giden bir homomorfizma, bir taban üzerindeki değerlerin serbest bir seçimidir. Demek ki $\operatorname{Hom}(F_i, \cdot)$, kısa $0 \to G' \to G \to G'' \to 0$ tam dizisini kısa bir tam diziye gönderir. $\operatorname{Hom}(F_0, G) \xrightarrow{r^*} \operatorname{Hom}(F_1, G)$'yi $0$ ve $1$ derecelerinde bir kozincir kompleksi olarak görün. O zaman kozincir komplekslerinin şu kısa tam dizisi elde edilir:
$$ 0 \to \operatorname{Hom}(F, G') \to \operatorname{Hom}(F, G) \to \operatorname{Hom}(F, G'') \to 0 . $$
@def:coh-ext gereğince bunun $1$ derecesindeki kohomolojisi $\operatorname{Ext}(A, \cdot)$'dir. $0$ derecesinde $\ker r^*$'dır. $r(F_1) = \ker q$ üzerinde $0$ olan bir $F_0 \to G$ dönüşümü $q$ üzerinden tek bir biçimde çarpanlara ayrılır. Demek ki $\ker r^* \cong \operatorname{Hom}(A, G)$'dir. @eq:coh-long-exact uzun tam dizisi altı terimli dizidir ve kompleksler $2$ derecesinde $0$ olduğundan $0$ ile biter.

İkinci bir çözülüm için $\alpha = 1$ ile @thm:coh-ext-well-defined $f_0$, $f_1$ dönüşümlerini verir. Bunlar her katsayı grubu için iki kompleks arasında bir kozincir dönüşümü indükler ve bu dönüşümler katsayıların dönüşümleriyle değişmelidir. @eq:coh-long-exact dizisinin doğallığı gereğince altı terimli iki dizi birbiriyle eşleşir. Teorem gereğince $\operatorname{Ext}$ üzerindeki dönüşümler, seçimlere bağlı olmayan izomorfizmalardır, dolayısıyla dizinin dönüşümleri çözülüme bağlı değildir.

$0 \to \mathbb{Z} \xrightarrow{n} \mathbb{Z} \to \mathbb{Z}/n \to 0$ için dizi şöyle okunur:
$$ 0 \to \operatorname{Hom}(A, \mathbb{Z}) \xrightarrow{n} \operatorname{Hom}(A, \mathbb{Z}) \to \operatorname{Hom}(A, \mathbb{Z}/n) \to \operatorname{Ext}(A, \mathbb{Z}) \xrightarrow{n} \operatorname{Ext}(A, \mathbb{Z}) \to \operatorname{Ext}(A, \mathbb{Z}/n) \to 0 . $$
$A = \mathbb{Z}/m$ ve $d = \gcd(m, n)$ için bu, $0 \to 0 \to 0 \to \mathbb{Z}/d \to \mathbb{Z}/m \xrightarrow{n} \mathbb{Z}/m \to \mathbb{Z}/d \to 0$'dır.
:::

::: solution exr:coh-h1-direct
$\varphi$ bir $1$-koçevrim olsun. Tekil simpleksler hakkında üç olgu iddiaları verir.

1. Sabit bir $\kappa_1$ $1$-simpleksi, sabit $\kappa_2$ $2$-simpleksinin sınırıdır, çünkü $\partial \kappa_2 = \kappa_1 - \kappa_1 + \kappa_1$'dir. Demek ki $\varphi(\kappa_1) = (\delta \varphi)(\kappa_2) = 0$'dır.
2. Yolların uçları sabit olan, $\lambda$'dan $\lambda'$'ye bir homotopisi, bir karenin bir dönüşümüdür. Kareyi iki üçgene kesmek, sınırı $\lambda - \lambda'$ artı sabit $1$-simpleksler olan bir $2$-zincir verir. Demek ki $\varphi(\lambda) = \varphi(\lambda')$'dür.
3. $\lambda(1) = \mu(0)$ olan $\lambda$ ve $\mu$ yolları için yüzleri $\mu$, $\lambda \cdot \mu$ ve $\lambda$ olan bir $\tau$ tekil $2$-simpleksi vardır, dolayısıyla $\partial \tau = \mu - \lambda \cdot \mu + \lambda$'dır. O zaman $\varphi(\lambda \cdot \mu) = \varphi(\lambda) + \varphi(\mu)$'dür. Madde 1 ve 2 ile, ters yol için $\varphi(\bar{\lambda}) = - \varphi(\lambda)$'dır.

Madde 2 ve 3 gereğince $[\gamma] \mapsto \varphi(\gamma)$ iyi tanımlı bir $\pi_1(X, x_0) \to \mathbb{Z}$ homomorfizmasıdır. $\varphi = \delta g$ ise her ilmek için $\varphi(\gamma) = g(x_0) - g(x_0) = 0$'dır, dolayısıyla homomorfizma yalnızca $\varphi$'nin sınıfına bağlıdır.

Her $x \in X$ için, $\alpha_{x_0}$ sabit olmak üzere, $x_0$'dan $x$'e giden bir $\alpha_x$ yolu seçin. Bütün ilmekler için $\varphi(\gamma) = 0$ olduğunu varsayın. $x$'ten $y$'ye giden bir $\sigma$ yolu için $\alpha_x \cdot \sigma \cdot \bar{\alpha}_y$ ilmeği $\varphi(\sigma) = \varphi(\alpha_y) - \varphi(\alpha_x)$ verir. Demek ki $g(x) = \varphi(\alpha_x)$ ile $\varphi = \delta g$'dir ve dönüşüm birebirdir. Örtenlik için $\psi \colon \pi_1(X, x_0) \to \mathbb{Z}$ bir homomorfizma olsun ve $\varphi(\sigma) = \psi[\alpha_{\sigma(0)} \cdot \sigma \cdot \bar{\alpha}_{\sigma(1)}]$ alın. Bir $\tau$ tekil $2$-simpleksi için yüzlerinin üç ilmeğinin bileşkesi, $\tau$ aracılığıyla sıfıra homotop olan bir ilmektir, dolayısıyla $(\delta \varphi)(\tau) = 0$'dır. $x_0$'daki bir $\gamma$ ilmeği için $\varphi(\gamma) = \psi[\gamma]$'dır.
:::

::: solution exr:coh-circle-graphs
$w(f) = (\deg (f \circ \gamma_e))_e$ yazın. Dönüşümlerin bir homotopisi $f \circ \gamma_e$ ilmeklerinin bir homotopisini verir, dolayısıyla $w$ sınıflar üzerinde tanımlıdır (@prop:fgrp-circle-classes). @eq:coh-degree-product gereğince bir homomorfizmadır.

*Örten.* $n_e$ tam sayıları verildiğinde $T$ üzerinde $f = 1$ olsun ve $e$ ayrıtı üzerinde $f$, @thm:coh-circle-maps ispatının 1. adımındaki gibi, $n_e$ kez dolansın. O zaman $w(f) = (n_e)$'dir.

*Birebir.* $w(f) = 0$ olsun. @thm:svk-graph-free gereğince $x_0$'daki her ilmek, $\gamma_e$ ilmeklerinin ve terslerinin bir çarpımına homotoptur. Demek ki her $\gamma$ ilmeği için $f \circ \gamma$'nın derecesi $0$'dır ve $f \circ \gamma$ sıfıra homotoptur. Bir çizge yol bağlantılı ve yerel yol bağlantılıdır, dolayısıyla @thm:covr-lifting-criterion gereğince $f$ bir $\tilde{f} \colon X \to \mathbb{R}$ dönüşümüne yükselir. O zaman $F_s = \exp \circ ((1 - s) \tilde{f})$, $f$'den $1$ sabit dönüşümüne bir homotopidir.

Çizgenin kozincirleri $\mathbb{Z}^V$ ve $\mathbb{Z}^E$'dir. $X$ bağlantılı olduğundan $\ker \delta^0$ sabitlerdir, dolayısıyla $\delta^0$'ın rankı $V - 1$'dir. @thm:coh-uct gereğince $H^1(X) \cong \operatorname{Hom}(H_1(X), \mathbb{Z})$ serbesttir ve rankı $E - (V - 1)$'dir. Demek ki @thm:coh-circle-maps teoreminin iki tarafı da $\mathbb{Z}^{E - V + 1}$'dir.
:::

::: solution exr:coh-alexander
$\varphi$ ve $\varphi'$, $\mathcal{U}$ ve $\mathcal{U}'$ örtülerinin küçük sıralıları üzerinde $0$ ise $\varphi + \varphi'$, $U \cap U'$ kümelerinden oluşan örtünün küçük sıralıları üzerinde $0$'dır. $\mathcal{U}$-küçük bir sıralının her yüzü $\mathcal{U}$-küçüktür, dolayısıyla $\delta \varphi$ de yerel olarak sıfırdır. Demek ki yerel olarak sıfır olan fonksiyonlar bir alt kompleks oluşturur.

Her nokta örtünün bir kümesinde olduğundan, yerel olarak sıfır olan bir $0$-kozincir her noktada $0$'dır. Demek ki $0$ derecesindeki bölüm grubu $\bar{C}^0$'dır ve $H^0_{AS}$, $\delta \varphi$ yerel olarak sıfır olan $\varphi \colon X \to G$'lerin grubudur. Bu, $x_0$ ve $x_1$, $\mathcal{U}$'nun aynı kümesinde olduğunda $\varphi(x_1) = \varphi(x_0)$ olan bir $\mathcal{U}$ açık örtüsü bulunduğu anlamına gelir. Bu, ancak ve ancak $\varphi$ yerel sabit ise geçerlidir.

$X = \{ 0 \} \cup \{ 1/k \}$ üzerinde yerel sabit bir fonksiyon $0$ yakınında sabittir, dolayısıyla yeterince büyük bütün $k$'ler için $1/k$'de $\varphi(0)$ değerini alır. Böyle bir fonksiyon sonlu sayıda değerle verilir, dolayısıyla $H^0_{AS}(X; \mathbb{Z})$ sayılabilirdir. @exr:coh-h0 gereğince $H^0(X; \mathbb{Z})$ sayılamazdır. Alexander'ın teorisi $0$ limit noktasını görür, tekil kohomoloji ise görmez.
:::

::: solution exr:coh-group-extensions
Genişlemeyi $0 \to G \xrightarrow{i} E \xrightarrow{p} A \to 0$, çözülümü $0 \to F_1 \xrightarrow{r} F_0 \xrightarrow{q} A \to 0$ olarak yazın.

*Sınıf.* $F_0$ serbest olduğundan $q$, $p f_0 = q$ olan bir $f_0 \colon F_0 \to E$'ye yükselir (@thm:modh-free-universal). O zaman $p f_0 r = q r = 0$'dır, dolayısıyla tek bir $f_1 \colon F_1 \to G$ için $f_0 r = i f_1$'dir. Başka bir yükseltme, $g \colon F_0 \to G$ olmak üzere $f_0 + i g$'dir ve $f_1$'i $f_1 + g r = f_1 + r^* g$'ye değiştirir. Demek ki $f_1$'in $\operatorname{Ext}(A, G)$'deki sınıfı iyi tanımlıdır. Genişlemelerin bir denkliği yükseltmeleri yükseltmelere taşır, dolayısıyla denk genişlemeler aynı sınıfı verir. Parçalanan $E = G \oplus A$ genişlemesi için $f_0 = (0, q)$ yükseltmesi $f_1 = 0$ verir.

*Örten.* Bir $\phi \colon F_1 \to G$ verildiğinde $E_\phi$, $G \oplus F_0$'ın $(\phi(x), - r(x))$ elemanlarına göre bölüm grubu olsun. $i(g)$, $(g, 0)$'ın sınıfı olsun ve $p$, $(g, y)$'nin sınıfını $q(y)$'ye göndersin. $p$ dönüşümü iyi tanımlıdır ve örtendir. $q(y) = 0$ ise $y = r(x)$'tir ve $(g, r(x))$'in sınıfı $(g + \phi(x), 0)$'ınkidir, dolayısıyla $\ker p = i(G)$'dir. $(g, 0) = (\phi(x), - r(x))$ ise $r(x) = 0$'dır, dolayısıyla $x = 0$ ve $g = 0$'dır ve $i$ birebirdir. $y$'yi $(0, y)$'nin sınıfına gönderen $f_0$ yükseltmesi $f_0 r = i \phi$ verir. Demek ki $E_\phi$'nin sınıfı $\phi$'nin sınıfıdır.

*Birebir.* $f_0$ yükseltmesi ve $f_1$ dönüşümüyle bir $E$ genişlemesi verildiğinde, $(g, y)$'nin sınıfını $i(g) + f_0(y)$'ye gönderen $E_{f_1} \to E$ dönüşümü, $i f_1 (x) - f_0 r(x) = 0$ olduğundan iyi tanımlıdır. $G$ ve $A$ üzerinde birim dönüşümdür, dolayısıyla @prop:exc-five-lemma gereğince bir izomorfizmadır. İki genişlemenin sınıfı aynı ise yükseltmelerini aynı $f_1$ ile seçebiliriz, dolayısıyla ikisi de $E_{f_1}$'e denktir.

$A = G = \mathbb{Z}/p$ ve $\mathbb{Z} \xrightarrow{p} \mathbb{Z}$ çözülümü için $\phi(1) = k$ alın. $k = 0$ için genişleme parçalanır. $k \ne 0$ için $(0, 1)$'in $y$ sınıfı için $p y$, $(0, p)$'nin sınıfına, yani $i(k) \ne 0$'a eşittir, dolayısıyla $E_\phi \cong \mathbb{Z}/p^2$'dir. $p$ tane genişleme, parçalanan genişleme ve $j = 1, \dots, p - 1$ için, birinci dönüşümü $1 \mapsto j p$ ve ikinci dönüşümü indirgeme olan $0 \to \mathbb{Z}/p \to \mathbb{Z}/p^2 \to \mathbb{Z}/p \to 0$ dizileridir. Ortadaki grupları izomorf olsa da birbirine denk değildirler.
:::
