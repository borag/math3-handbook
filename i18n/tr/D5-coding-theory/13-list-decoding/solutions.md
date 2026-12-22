---
title: "Çözümler"
source: content/D5-coding-theory/13-list-decoding/solutions.md
source_hash: "0ebd7b35"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ldec-opening
1. Çözme yarıçapı yoktur. $e = 0$ için $y = c$'nin yanıtı $c$'yi içermelidir ve boş küme onu içermez. Demek ki hiçbir $e$, @def:ldec-radius tanımındaki özelliği taşımaz.
2. $e \le \lfloor (d - 1)/2 \rfloor$ için. $2e \ge d$ ise, aralarındaki uzaklık $d$ olan iki kod kelimesinin her ikisine de uzaklığı en çok $e$ olan bir $y$ kelimesi vardır.
3. Örneğin iletideki bir sağlama toplamıyla ya da $y$'ye en küçük uzaklıkla. Alıcının her harften ne kadar emin olduğu da kullanılabilir.
:::

::: answer chk:ldec-johnson
1. $J_2(3/8) = \frac12(1 - \sqrt{1/4}) = 1/4$. Burada $d = 6 \le 8 = \theta n$ ve $e < 4$'tür. $e = 3$ için sınır $6/(6 - 6 + 9/8) = 16/3$'tür, dolayısıyla en çok 5 kod kelimesi vardır.
2. $S \cdot S$'nin kestiriminde. $i \ne j$ olan çarpımlar en çok $\theta n - d$'dir, çünkü $c_i \ne c_j$'dir.
3. $64 - \sqrt{192} \approx 50.14$'tür, dolayısıyla $0 \le e \le 50$ olanlar.
:::

::: answer chk:ldec-capacity
1. $L = \lceil 33.3 \rceil = 34$. $(\log_2 L)/n$ 0'a yakınsadığı için oran yaklaşık $1 - 0.469 - 0.03 = 0.501$'dir.
2. Rastgele kelimelerin ikisi eşit olabilir. Bağımsızlık, indisleriyle birlikte $X_i$'lerin bir özelliğidir.
3. Hayır. @eq:ldec-large-q gereğince $1 - h_q(0.5) \le 0.5$'tir. $\varepsilon = 0.1$ ile $0.6$ oranı en az $1 - h_q(0.5) + \varepsilon$'dur. Demek ki büyük $n$ için en az bir yuvar en az $q^{0.05n}$ kod kelimesi içerir.
:::

::: answer chk:ldec-sudan
1. $N_3(4) = 5 + 3 + 1 = 9$. Demek ki $D = 4$, $n \le 8$ için yeter.
2. $Q = xy - x^2$'nin ağırlıklı derecesi 2'dir ve $Q$, $y = x$ olan bütün noktalarda 0'dır. $y - f(x)$ biçimindeki çarpanı yalnızca $y - x$'tir. Algoritma, 5 yerde uyuşan $f = x$'i döndürür.
3. $g(\alpha_i) = 0$ eşitlikleri, yalnızca $\alpha_i$'ler birbirinden farklıysa $g$'nin $D$'den çok farklı kökünü verir.
:::

::: answer chk:ldec-multiplicity
1. $(0, 0)$'da 2'dir. $(1, 1)$'de $Q(x + 1, y + 1)$'in doğrusal parçası $2y - 3x$'tir ve sabit terimi yoktur, dolayısıyla katlılık 1'dir. $(1, 2)$'de 0'dır, çünkü $Q(1, 2) = 3$'tür.
2. $g^{[1]} = 3x^2 = 0$, $g^{[2]} = 3x = 0$ ve $g^{[3]} = 1$. Bildiğimiz türevlerin hepsi 0'dır.
3. $32 \cdot 6 = 192$, yani $r = 3$ satırı.
:::

::: answer chk:ldec-gs
1. 15 denklem vardır. $N_2(4) = 15$ yetmez, $N_2(5) = 21$ yeter. Demek ki $D = 5$, $t = 3$ ve yarıçap 2'dir.
2. $e = 50$; tek türlü çözmede ise $\lfloor 60/2 \rfloor = 30$.
3. Her elemanın $y$'de kaç kez geçtiğini sayın ve en az $t$ kez geçen elemanları döndürün.
:::

::: answer chk:ldec-roots
1. $s = 0$ için bir ve $s = 1$ için bir çağrı vardır, çünkü $Q(0, y) = y^2$'nin yalnızca 0 kökü vardır. Sonra $Q(x, xy) = x^2(y^2 - 1)$, 1 ve 4 köklerini verir, dolayısıyla $s = 2$ için iki çağrı vardır. Liste $x$ ve $-x$'tir.
2. $x$ ile bölündükten sonra polinom $y - 1$'dir ve 1'den başka yanıt yoktur. 4\. adım olmadan $Q(0, y) = 0$'dır ve 5. adım $q$ elemanın hepsini dener. Daha büyük $k$ için bu $q^k$ gibi büyüyebilir.
3. En çok $\lfloor 32/3 \rfloor = 10$.
:::

::: answer chk:ldec-limits
1. $63/128 \approx 0.49$, sonra $1 - 1/8 = 0.875$ ve $1 - (1/32)^{2/3} \approx 0.90$.
2. 0, 1, 2 ve 3'teki hatalar yalnızca birinci harfi yanlış yapar. 0, 4, 8 ve 12'deki hatalar dört harfin hepsini yanlış yapar.
3. $\sqrt{64 \cdot 3} \approx 13.86$'dan çok noktadan, yani en az 14 noktadan.
:::

## Alıştırmalar

::: solution exr:ldec-weight
Derece $3 + 3 \cdot 2 = 9$'dur. $x^3$ ve $y$ tek terimlilerinin ağırlıklı derecesi 3'tür.
:::

::: solution exr:ldec-count-six
$j = 0, 1, 2, 3$ için $i$, sırasıyla $7, 5, 3, 1$ tane değer alır. Toplam 16'dır. Kestirim $49/4 = 12.25$'tir.
:::

::: solution exr:ldec-johnson-sixteen
$16 - \sqrt{16} = 12$'dir ve $e$ bundan küçük olmalıdır, dolayısıyla $e \le 11$'dir. $q = 16$ için $\theta = 15/16$ ve $J_{16}(15/16) = \theta = 15/16$'dır. Demek ki @thm:ldec-johnson $e < 15$'e, yani $e \le 14$'e izin verir. $e = 14$ için sınırı $15/(15 - 28 + 196/15) = 225$'tir. Birinci yarıçap daha küçüktür, çünkü bütün $q$'lar için geçerlidir.
:::

::: solution exr:ldec-count-lower
$a = k - 1$ ve $\ell = \lfloor D/a \rfloor$ olsun. Sağ taraf $\sum_{j=0}^{m} (D + 1 - aj)$'dir ve $N_k(D)$, $m = \ell$ için bu toplamdır. $m < \ell$ için $m < j \le \ell$ olan terimler eksiktir ve bunlar pozitiftir. $j > \ell$ için $aj \ge D + 1$'dir, dolayısıyla fazladan terimler en çok 0'dır. Eşitlik $m = \ell$ için geçerlidir. $a(\ell + 1) = D + 1$ ise $m = \ell + 1$ için de geçerlidir.
:::

::: solution exr:ldec-welch
$Q = N - yE$ ve $D = t + k - 1$ olsun. $E$ monik olduğu için $Q \ne 0$'dır. $N$'nin ağırlıklı derecesi en çok $t + k - 1$, $yE$'ninki $t + k - 1$'dir. Ayrıca her $i$ için $Q(\alpha_i, y_i) = 0$'dır. $f$ polinomu $y$ ile en az $n - t \ge t + k > D$ yerde uyuşur. @prop:ldec-divides gereğince $y - f$, $Q$'yu böler. $y = f(x)$ koyun. O zaman $N - fE = 0$'dır.
:::

::: solution exr:ldec-product
$P(x + a, y + b) = P_r + P'$ yazın; burada $P_r \ne 0$, toplam derecesi $r$ olan terimlerin toplamıdır ve $P'$'nün yalnızca derecesi daha yüksek terimleri vardır. Aynı biçimde $Q(x + a, y + b) = Q_s + Q'$ yazın. Çarpım, $P_r Q_s$ ile toplam derecesi $r + s$'den büyük olan terimlerin toplamıdır. $F[x, y]$ halkası bir tamlık bölgesidir, dolayısıyla $P_r Q_s \ne 0$'dır ve bütün terimlerinin toplam derecesi $r + s$'dir.
:::

::: solution exr:ldec-range-better
$s = \delta/\theta \in [0, 1]$ ve $w = 1 - s/2 - s^2/8$ olsun. O zaman $w > 0$ ve $w^2 = 1 - s + s^3/8 + s^4/64 \ge 1 - s$'dir. Demek ki $\sqrt{1 - s} \le w$ ve $J_q(\delta) = \theta(1 - \sqrt{1 - s}) \ge \theta(s/2 + s^2/8) = \delta/2 + \delta^2/(8\theta)$'dır.
:::

::: solution exr:ldec-tree
$Q(0, y) = (y - 1)^2(y - 3)$'ün kökleri 1 ve 3'tür, dolayısıyla $s = 1$ için iki çağrı vardır.

$\gamma = 1$ için $Q(x, xy + 1) = x^2(y - 1)(y - 2)(xy - 2)$ elde ederiz. $x^2$ ile bölündükten sonra $x = 0$'daki değer $-2(y - 1)(y - 2)$'dir ve kökleri 1 ve 2'dir. $\gamma = 3$ için $(xy + 2 - x)(xy + 2 - 2x) \, xy$ elde ederiz. $x$ ile bölündükten sonra $x = 0$'daki değer $4y$'dir ve kökü 0'dır.

Demek ki $s = 2$ için üç çağrı vardır. Hepsi testi geçer ve liste $1 + x$, $1 + 2x$ ve $3$'tür.
:::

::: solution exr:ldec-unfold
Sütunları birbiri ardına yazın. Bu, noktaları $1, \gamma, \dots, \gamma^{n-1}$ olan $\operatorname{RS}_q[n, k]$ kodunun alınan bir kelimesini verir. Yanlış bir sütunda en çok $m$ yanlış değer vardır. Demek ki en çok $em$ hata vardır ve $em < n(1 - \sqrt{(k - 1)/n}) = n - \sqrt{n(k - 1)}$'dir. @thm:ldec-guruswami-sudan gereğince algoritma, uygun bir $r$ için $f$'yi bulur. Demek ki katlama yarıçapı hiçbir zaman küçültmez. Kazanç, sütunları kullanan çözücülerden gelir.
:::

::: solution exr:ldec-lean
```lean
import Mathlib.Algebra.Polynomial.RingDivision

open Polynomial

theorem pow_dvd_of_multiplicity {F : Type*} [Field F] {p : F[X]} (hp : p ≠ 0)
    {a : F} {r : ℕ} (h : r ≤ p.rootMultiplicity a) : (X - C a) ^ r ∣ p :=
  (le_rootMultiplicity_iff hp).mp h
```

$p = 0$ için $x - a$'nın her kuvveti $p$'yi böler, ama kök katlılığı 0'dır. Demek ki bölmeden $r \le 0$'a giden yön $r \ge 1$ için yanlıştır.
:::

::: solution exr:ldec-mean
@thm:ldec-johnson teoreminin ispatında $y$'ye uzaklıklar yalnızca $S \cdot \varphi(y) = \sum_i (\theta n - d(c_i, y))$ içinde geçer. $e$ ortalama ise bu $M(\theta n - e)$'dir. İspatın geri kalanı yalnızca $e < n J_q(d/n)$ koşulunu kullanır, dolayısıyla @eq:ldec-johnson-count ve birinci eşitsizlik geçerlidir.

$qdn$ sınırı, $q(\theta n d - 2\theta n e + e^2)$'nin bir pozitif tam sayı olmasını gerektirir. $e$ bir tam sayı değilse bu sayı 0'a yakın olabilir.
:::

::: solution exr:ldec-random-linear
Bir $B(y, \lfloor \rho n \rfloor)$ yuvarının $mG$'yi en az $q^s$ tane $m$ iletisi için içerdiğini varsayalım. Bu iletiler, boyutu en az $s$ olan bir uzay gerer, çünkü boyutu $s - 1$ olan bir uzayın yalnızca $q^{s-1}$ elemanı vardır. Demek ki bunların $s$ tanesi doğrusal bağımsızdır.

$y$'yi ve bağımsız $m_1, \dots, m_s$ iletilerini sabitleyin. O zaman $m_1 G, \dots, m_s G$, $\mathbb{F}_q^n$'de bağımsız ve düzgün dağılımlıdır. Bunu görmek için $m_i$'leri bir tabana genişletin; $G$'den, tabanla çarpımlara giden dönüşüm birebir örtendir. $s$ çarpımın hepsi en çok $q^{(h_q(\rho) - 1)ns}$ olasılıkla yuvardadır (@thm:chan-ball-entropy). $q^n$ merkez ve iletiler için en çok $q^{ks}$ seçim vardır. Demek ki kötü bir yuvarın olasılığı en çok şudur:
$$ q^{n + ks + (h_q(\rho) - 1)ns} \le q^{n - \varepsilon n s} \le q^{-\varepsilon n} , $$
çünkü $\varepsilon s \ge 1 + \varepsilon$'dur. Listelerin $q^s$'den az elemanı vardır. Bu bir sabittir, ama $1/\varepsilon$'a göre üsteldir, oysa @thm:ldec-capacity $\lceil 1/\varepsilon \rceil$ verir.
:::

::: solution exr:ldec-list-count
Böyle $2n/t$'den çok polinom olduğunu varsayalım. Bunların $M = \lfloor 2n/t \rfloor + 1$ tanesini alın ve $A_i$, $f_i$'nin $y$ ile uyuştuğu yerlerin kümesi olsun. $l \in A_i \cap A_j$ ise $f_i(\alpha_l) = f_j(\alpha_l)$'dir. Demek ki $i \ne j$ için $|A_i \cap A_j| \le k - 1$'dir. Kümelerin $m \ge 1$ tanesinde bulunan bir yer için $m - \binom{m}{2} \le 1$'dir. Demek ki
$$ n \ge \Bigl| \bigcup_i A_i \Bigr| \ge \sum_i |A_i| - \sum_{i<j} |A_i \cap A_j| \ge tM - \frac{(k - 1)M(M - 1)}{2} . $$
Şimdi $M - 1 \le 2n/t$, $(k - 1)(M - 1) \le 2n(k - 1)/t < t$ verir. Demek ki sağ taraf $tM/2 > n$'den büyüktür ve bu bir çelişkidir.
:::

::: solution exr:ldec-soft
1. $g(x) = Q(x, f(x))$ olsun. @prop:ldec-composition gereğince $(x - \alpha_i)^{m_{i, f(\alpha_i)}}$ her $i$ için $g$'yi böler; 0 üssü için bu aşikârdır. $\alpha_i$'ler birbirinden farklıdır, dolayısıyla bu kuvvetlerin çarpımı $g$'yi böler. Çarpımın derecesi $D$'den büyüktür ve $\deg g \le D$ ya da $g = 0$'dır. Demek ki $g = 0$'dır ve $y - f$, $Q$'yu böler.
2. $\sum_{i, \beta} m_{i\beta}(m_{i\beta} + 1)/2$ koşul vardır. @thm:ldec-multiplicity için $m_{i, y_i} = r$ ve ötekilerin hepsini 0 alın.
:::

::: solution exr:ldec-compute
$r$: $e$ yazılışı, $r$'nin, yarıçapı $e$ olan en küçük katlılık olduğu anlamına gelir.

| $(n, k)$ | en küçük $r$: yarıçap | $n - \sqrt{n(k - 1)}$ |
| --- | --- | --- |
| $(16, 2)$ | 1: 10, 2: 11 | 12 |
| $(32, 4)$ | 1: 19, 2: 20, 3: 21, 17: 22 | 22.20 |
| $(64, 4)$ | 1: 45, 2: 47, 3: 48, 5: 49, 38: 50 | 50.14 |
| $(255, 32)$ | 1: 144, 2: 153, 3: 157, 4: 159, 5: 160, 6: 161, 7: 162, 10: 163, 14: 164, 27: 165, 322: 166 | 166.09 |

Dört durumun hepsinde son yarıçap, sınırın altındaki en büyük tam sayıdır, dolayısıyla daha büyük bir $r$ gerekmez. $(16, 2)$ için 12 sayısının kendisine izin yoktur. 1 tohumuyla, 11 hata için listenin tek bir elemanı vardır; bu, gönderilen $3 + 6x$ polinomudur ve burada 3 ve 6, elemanların `gf` paketindeki numaralarıdır. Bunu `TestEleven` fonksiyonu yapar.
:::

::: solution exr:ldec-paper
1. $a = k - 1$, $r = \lceil Na/(t^2 - Na) \rceil$ ve $D = rt - 1$ olsun. $n$ yerine $N$ ile, @prop:ldec-parameters önermesindeki gibi, $1 \le r \le Na$ ve $N_k(D) > (rt)^2/(2a) \ge Nr(r + 1)/2$'dir. Sağ taraf doğrusal koşulların sayısıdır, dolayısıyla $Q$ vardır. Bir $f$ polinomu her düşey doğruyla tek bir noktada kesişir. Demek ki $T$'nin $y = f(x)$ üzerindeki noktalarının birinci koordinatları birbirinden farklıdır ve bu noktaların sayısı en az $t$'dir. @thm:ldec-multiplicity teoremindeki gibi $Q(x, f(x))$, derecesi en az $rt > D$ olan bir çarpımla bölünür. Demek ki 0'dır.
2. $f$'lerin sayısı en çok $\deg_y Q \le D/a < rt/a \le Nt$'dir.
3. Makale, algoritmasının 0. adımında (yazarların Mayıs 1999 tarihli sürümünde), $u = t^2 - Na$ ile şunu alır:
$$ r = 1 + \left\lfloor \frac{Na + \sqrt{N^2a^2 + 4u}}{2u} \right\rfloor , \qquad D = rt - 1 . $$
Makaledeki $k$ harfi bizim $a$'mız, $n$'si bizim $N$'miz, $l$'si bizim $D$'mizdir. Kesir, $ux^2 - Nax - 1$'in büyük köküdür ve $Na/u$'dan büyüktür. Demek ki makalenin $r$'si en az 1\. maddedeki $r$ kadardır. Makale biraz daha zayıf olan $N_k(D) \ge D(D + 2)/(2a)$ kestirimini kullanır ve $-1$ terimi bundan gelir.
:::
