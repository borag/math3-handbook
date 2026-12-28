---
title: Çok sayıda hipotez
source: content/P7-mathematical-statistics/08-minimax-bounds/05-mnlb-fano.md
source_hash: "3d21d5e1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek bir tümsek bir yoğunluğu bir noktada değiştirir, ama bu değişimin karesinin integrali küçüktür. İntegralli hata için tümsekler her yerde olmalıdır ve onları seçmenin çok sayıda yolu vardır.

## Fano eşitsizliğinin sonlu bir biçimi

Sonraki lemma, Fano eşitsizliğinin bir biçimidir. $D(P \Vert Q)$ göreli entropi olsun.

::: lemma lem:mnlb-fano (M dağılım için Fano sınırı) {lean="none: planned with InformationTheory.klDiv"}
$M \ge 2$ olsun, $P_1, \ldots, P_M$ aynı uzay üzerinde dağılımlar olsun ve $\psi$, bu uzay üzerinde, değerleri $\{1, \ldots, M\}$'de olan ölçülebilir bir fonksiyon olsun. O zaman şu sağlanır:
$$ \frac1M \sum_{i=1}^M P_i(\psi \ne i) \ge 1 - \frac{\frac{1}{M^2} \sum_{i, j} D(P_i \Vert P_j) + \ln 2}{\ln M} . $$ {#eq:mnlb-fano}
:::

::: proof
$D(P_i \Vert P_j)$'lerden biri sonsuzsa sağ taraf $-\infty$'dur. O hâlde hepsi sonlu olsun. @thm:lsi-variational gereğince her sınırlı ölçülebilir $f$, $\int f \, dP_i \le D(P_i \Vert P_j) + \ln \int e^f \, dP_j$ eşitsizliğini sağlar. $\{\psi = i\}$ olayı üzerinde $f = \ln M$, başka yerde $f = 0$ alın:
$$ \ln M \cdot P_i(\psi = i) \le D(P_i \Vert P_j) + \ln \big( 1 + (M - 1) P_j(\psi = i) \big) . $$ {#eq:mnlb-fano-pair}
Bütün $(i, j)$ çiftleri üzerinden ortalamayı alın. Logaritma içbükeydir, dolayısıyla son terimlerin ortalaması en çok ortalamanın logaritmasıdır. Her $j$ için $\sum_i P_j(\psi = i) = 1$'dir, dolayısıyla bu ortalama şudur:
$$ 1 + (M - 1) \frac{1}{M^2} \sum_{j=1}^M \sum_{i=1}^M P_j(\psi = i) = 1 + \frac{M - 1}{M} \le 2 . $$
Demek ki $\ln M \cdot \frac1M \sum_i P_i(\psi = i) \le \frac{1}{M^2} \sum_{i, j} D(P_i \Vert P_j) + \ln 2$ olur. $\ln M$'ye bölün ve $\{\psi \ne i\}$ olaylarına geçin.
:::

Önceki gibi, kuraldaki bir rastgele sayı hiçbir şeyi değiştirmez. Çok sayıda hipotez, birbirinden daha uzak dağılımlara izin verir: $M = 2^m$ ile göreli entropi $m$ gibi büyüyebilir.

## Birbirinden uzak kelimeler

Çok sayıda hipotez kullanmak için aralarındaki uzaklıklar büyük olan çok sayıda nokta gerekir. $m$ tümsekli fonksiyonlarda her tümsek ya vardır ya yoktur. Demek ki bir fonksiyon, $m$ bitlik bir kelimedir (@fig:mnlb-packing) ve uzaklık, iki kelimenin farklı olduğu yerlerin sayısı, yani $d_H$ Hamming uzaklığıdır. Sonraki lemmaya **Varshamov-Gilbert lemması** (Varshamov-Gilbert lemma) denir.

::: lemma lem:mnlb-varshamov-gilbert (Uzaklıkları büyük olan çok sayıda kelime) {lean="none: planned with hammingDist"}
$m \ge 8$ olsun. $\{0, 1\}^m$'de, herhangi ikisi en az $\frac m8$ yerde farklı olan en az $2^{m/8}$ kelimelik bir küme vardır.
:::

::: proof
$N$, $N \ge 2^{m/8}$ olan en küçük tam sayı olsun. Her biri $\{0, 1\}^m$ üzerinde düzgün dağılımlı $N$ bağımsız kelime çekin. Bunların ikisi için farklı yerlerin $S$ sayısı, değerleri $0$ ve $1$ ve ortalamaları $\frac12$ olan $m$ bağımsız değişkenin toplamıdır. Demek ki Hoeffding eşitsizliği (@thm:hoeffding) gereğince şu sağlanır:
$$ \begin{aligned} P \Big( S < \frac m8 \Big) &\le P \Big( S - \frac m2 \le - \frac{3m}{8} \Big) \\ &\le \exp \Big( - \frac{2}{m} \cdot \frac{9 m^2}{64} \Big) = e^{-9m/32} . \end{aligned} $$ {#eq:mnlb-close-words}
Şimdi çiftleri sayarız. $N - 1 < 2^{m/8}$'dir ve $2^{m/8} \ge 2$ olduğundan $N < 2^{m/8} + 1 \le \frac32 \cdot 2^{m/8}$ de sağlanır. Demek ki $\frac12 N (N - 1) < \frac34 \cdot 2^{m/4}$ çift vardır. Bir çiftin $\frac m8$'den az farkı olmasının olasılığı şundan küçüktür:
$$ \tfrac34 \exp \Big( \frac{m \ln 2}{4} - \frac{9m}{32} \Big) \le \tfrac34 , $$
çünkü $\frac{\ln 2}{4} = 0.173$ ve $\frac{9}{32} = 0.281$'dir. Demek ki pozitif bir olasılıkla bütün çiftlerin en az $\frac m8$ farkı vardır. O zaman böyle bir küme vardır.
:::

::: example ex:mnlb-words (256 kelime)
$m = 64$ için, aralarındaki uzaklıklar en az $8$ olan $64$ bitlik $256$ kelime vardır. $M = 256$ ile @lem:mnlb-fano gereğince, ortalama göreli entropi en çok $\frac12 \ln 256 - \ln 2 = 3 \ln 2 = 2.079$ ise ortalama hata en az $\frac12$'dir.
:::

## İntegralli hata

::: figure fig:mnlb-packing {fig=p7-mnlb-packing width=0.9 panels=4}
$8$ bitlik dört kelime için regresyon fonksiyonları. Fonksiyonun $8$ hücrenin her birinde, bit $1$ ise bir tümseği ve eşit bir çukuru vardır, bit $0$ ise fonksiyon orada $0$'dır. Dört kelimenin herhangi ikisi dört yerde farklıdır. Kelimeler (a) $11110000$, (b) $11001100$, (c) $10101010$ ve (d) $10010110$'dır.
:::

::: theorem thm:mnlb-l2-lower (İntegralli hata için alt sınır) {lean="none: planned, after the lemmas of this section"}
$\beta > 0$ ve $L > 0$ olsun. Öyle bir $c > 0$ sayısı vardır ki bütün $n \ge 1$ için şu sağlanır:
$$ \inf_T \, \sup_{f \in \mathcal{P}(\beta, L)} E_f \int_0^1 (T - f)^2 \, dx \ge c \, n^{-2\beta/(2\beta + 1)} , $$ {#eq:mnlb-l2-lower}
ve $c$ yalnızca $\beta$'ya ve $L$'ye bağlıdır. Aynısı, hataları $N(0, \sigma^2)$'den gelen @eq:mnlb-regression regresyon modeli ve $[0, 1]$ üzerindeki bütün $g \in \Sigma(\beta, L)$ için de geçerlidir. Orada $c$ sayısı $\beta$, $L$ ve $\sigma$'ya bağlıdır.
:::

::: proof
*Fonksiyonlar.* $\eta$'yı @thm:mnlb-point-lower teoreminin ispatından alın ve $K(u) = \eta(4u - 1) - \eta(4u - 3)$ olsun. Bu fonksiyon sonsuz kez türevlenebilirdir ve $[0, 1]$ dışında $0$'dır; $\int K = 0$ ve $\lvert K \rvert \le 1$'dir. $\kappa = \int K^2 > 0$ ve $K \in \Sigma(\beta, H)$ olsun. $m \ge 1$ için $[0, 1]$ aralığının $m$ tane $\big[ \frac{k-1}{m}, \frac km \big]$ hücresi vardır. Bir $w \in \{0, 1\}^m$ kelimesi için şu olsun:
$$ G_w(x) = L_1 m^{-\beta} \sum_{k=1}^m w_k K(mx - k + 1) , \qquad f_w = f_0 + G_w . $$ {#eq:mnlb-many-bumps}
Burada $f_0 \in \mathcal{P}(\beta, \frac L2)$, $x_0 = \frac12$ ile @thm:mnlb-point-lower teoremindeki normal yoğunluktur. $b > 0$ onun $[0, 1]$ üzerindeki en küçük değeri ve $L_1 = \min \big( \frac{L}{4H}, \frac b2 \big)$ olsun.

*Sınıftadırlar.* $x < y$ olsun. İki nokta da tek bir hücredeyse $\lvert G_w^{(l)}(x) - G_w^{(l)}(y) \rvert \le L_1 H \lvert x - y \rvert^{\beta - l}$'dir. Değilse aralarında $z \le z'$ hücre uçları vardır: $x$'ten sonraki ilk uç ve $y$'den önceki son uç. $G_w^{(l)}$ fonksiyonu $z$'de ve $z'$'nde $0$'dır, dolayısıyla fark en çok $2 L_1 H \lvert x - y \rvert^{\beta - l}$'dir. Demek ki $G_w \in \Sigma(\beta, \frac L2)$ ve $f_w \in \Sigma(\beta, L)$'dir. Ayrıca $\int f_w = 1$'dir ve $[0, 1]$ üzerinde $f_w \ge \frac b2$'dir. Demek ki $f_w \in \mathcal{P}(\beta, L)$'dir.

*Uzaklıklar.* Hücreler örtüşmez, dolayısıyla şu sağlanır:
$$ \int_0^1 (f_w - f_{w'})^2 \, dx = L_1^2 \kappa \, m^{-2\beta - 1} \, d_H(w, w') . $$ {#eq:mnlb-hamming-loss}
$m \ge 8$ olsun ve yalnızca @lem:mnlb-varshamov-gilbert lemmasındaki kelimeleri alın. O zaman bu en az $(2s)^2 = \frac18 L_1^2 \kappa \, m^{-2\beta}$'dır. @eq:mnlb-chi-bound içindeki gibi, $n$ gözlemin göreli entropisi en çok şudur:
$$ n \int \frac{(f_w - f_{w'})^2}{f_{w'}} \, dx \le \frac{2n}{b} L_1^2 \kappa \, m^{-2\beta} = n C' m^{-2\beta} . $$

*Fano sınırı.* $\ln M \ge \frac m8 \ln 2$'dir. Demek ki ortalama hata en az $1 - \frac{8 n C'}{\ln 2} m^{-2\beta - 1} - \frac8m$'dir. $m$, $m \ge 32$ ve $m^{2\beta + 1} \ge \frac{32 C' n}{\ln 2}$ olan en küçük tam sayı olsun. O zaman ortalama hata en az $\frac12$'dir. $L^2[0, 1]$'de @lem:mnlb-reduction gereğince en kötü risk en az $\frac{s^2}{2} = \frac{1}{64} L_1^2 \kappa \, m^{-2\beta}$'dır. $\beta$'ya ve $L$'ye bağlı bir $C''$ sayısıyla bütün $n \ge 1$ için $m \le C'' n^{1/(2\beta + 1)}$'dir.

*Regresyon.* $g_w = G_w$ alın. Varyansları $\sigma^2$ olan iki normal dağılımın göreli entropisi, ortalamaların farkının karesinin $2 \sigma^2$'ye bölümüdür. Demek ki örneklem için $\frac{1}{2\sigma^2} \sum_i (g_w - g_{w'})(x_i)^2 \le \frac{n}{2\sigma^2} L_1^2 m^{-2\beta}$'dır. Bu, $n C' m^{-2\beta}$ biçimindedir ve ispatın gerisi değişmez.
:::

@thm:mnlb-kernel-upper ve @thm:mnlb-local-polynomial gereğince iyi bir yöntemin $[0, 1]$ üzerindeki integralli hatasının mertebesi büyük $n$ için, sınıf üzerinde düzgün olarak, $n^{-2\beta/(2\beta + 1)}$'dir. Demek ki minimaks hız burada da budur.

::: check chk:mnlb-fano
1. @lem:mnlb-fano $M = 2$ için ne der? Yararlı mıdır?
2. @thm:mnlb-l2-lower teoreminin ispatında, iki nokta yöntemi genişliği $\frac1m$ olan kaç tümsek kullanır ve integralli hata için hangi hız çıkardı?
3. Hipotez olarak neden $2^m$ kelimenin hepsini almıyoruz?
:::
