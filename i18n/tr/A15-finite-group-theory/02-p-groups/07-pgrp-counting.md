---
title: p-gruplarını saymak
source: content/A15-finite-group-theory/02-p-groups/07-pgrp-counting.md
source_hash: "ee064750"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Neden mertebesi 1024 olan 49 487 367 289 grup vardır? Çoğu aynı yalın yolla, bir üreteçler vektör uzayından ve merkezî bir vektör uzayından kurulur. Komütatörler ve $p$. kuvvetler neredeyse serbestçe seçilebilir. Bu kısım fikri kesinleştirir ve mertebesi $p^n$ olan grupların sayısı için bir alt sınır elde eder.

## Bir üst sınır

Mertebesi $p^n$ olan her grup, mertebesi $p$ olan $n$ merkezî katmandan kurulur. Yapıştırmayı $p$ modülünde sonlu sayıda sayı betimler, bu yüzden çok fazla grup yoktur.

::: proposition prop:pgrp-upper-bound (İlk üst sınır) {lean="none: not in Mathlib"}
İzomorfizma farkıyla, mertebesi $p^n$ olan en çok $p^{(n^3 - n)/6}$ grup vardır.
:::

::: proof
$|P| = p^n$ olsun. @lem:pgrp-basic gereğince $P$'nin, $|P_i : P_{i+1}| = p$ ve $[P, P_i] \le P_{i+1}$ olan $P = P_1 > P_2 > \dots > P_{n+1} = 1$ normal alt grupları vardır. $P_{i+1}$'in dışında $g_i \in P_i$ seçin. O zaman $P_i$'nin her elemanı, tam olarak bir biçimde, $0 \le e_k < p$ olan bir $g_i^{e_i} g_{i+1}^{e_{i+1}} \cdots g_n^{e_n}$ çarpımıdır. Şunlar geçerlidir:
$$
g_i^p \in P_{i+1}, \qquad g_jg_i = g_ig_jt_{ji} \ \text{ burada } t_{ji} = [g_j^{-1}, g_i^{-1}] \in P_{j+1} \quad (i < j) .
$$
Demek ki $g_i^p$ ve $t_{ji}$ kuyruğu da böyle çarpımlardır. Bu denklemler $P$'yi belirler: @sec:pgrp-symmetric kısmının ayrıntılı gösterdiği gibi, $g_i$'lerdeki her kelime bunlarla, indisleri artan bir çarpım biçimine getirilebilir. Demek ki bu bağıntıları olan grubun en çok $p^n$ elemanı vardır ve @thm:pres-dyck gereğince bu grup $P$'dir.

$g_i^p$ kuvveti $n - i$ üsle, $t_{ji}$ kuyruğu $n - j$ üsle verilir. Her $j$ için $i < j$ olan $j - 1$ tane $i$ değeri vardır. Demek ki üslerin sayısı
$$
\sum_{i=1}^n (n - i) + \sum_{j=1}^n (j - 1)(n - j) = \binom n2 + \binom n3 = \frac{n^3 - n}{6} .
$$
Her üssün olanaklı $p$ değeri vardır.
:::

## Frattini alt grubu merkezî olan en büyük grup

Bir alt sınır için birbirinden ayırabileceğimiz çok sayıda gruba ihtiyacımız vardır. Bunları büyük bir grubun bölüm grupları olarak elde ederiz.

::: lemma lem:pgrp-free-frattini (r serbest üreteçli grup) {lean="none: not in Mathlib"}
$F$, $x_1, \dots, x_r$ üzerindeki serbest grup olsun, $K = F'F^p$ ve $G_r = F/[F, K]K^p$ olsun. O zaman $W = K/[F, K]K^p$, $G_r$'nin, $m = r(r+1)/2$ olmak üzere mertebesi $p^m$ olan merkezî ve elemanter değişmeli bir alt grubudur. $W = \Phi(G_r)$'dir ve $|G_r| = p^{r + m}$'dir.
:::

::: proof
$F/K$ grubu, mertebesi $p^r$ olan elemanter değişmeli bir gruptur. $[F, K]$ ve $K^p$, $G_r$'de aşikâr olduğundan $W$ grubu merkezî ve elemanter değişmelidir. Demek ki $G_r$'nin sınıfı en çok 2'dir. @prop:pgrp-class-two gereğince $G_r$'deki bütün komütatörler, $i < j$ olan $[x_j, x_i]$'lerin ve terslerinin çarpımlarıdır; bütün $p$. kuvvetler de $x_i^p$'lerin ve komütatörlerin çarpımlarıdır. Demek ki $W$, $x_i^p$ ve $i < j$ olan $[x_j, x_i]$ biçimindeki $m$ eleman tarafından üretilir. Özellikle $G_r$ sonlu bir $p$-grubudur ve $\Phi(G_r) = G_r'G_r^p = W$'dir.

Geriye $m$ elemanın $W$'nin bir tabanı olduğunu göstermek kalır. Şunu varsayalım:
$$
w = \prod_i x_i^{pa_i} \prod_{i < j} [x_j, x_i]^{b_{ij}} = 1 \quad \text{şu grupta: } G_r .
$$
$f : F \to Q$, bir $Q$ grubuna giden bir homomorfizma olsun; $f(K)$, $Q$'da merkezî ve üssü $p$ olsun. O zaman $f$, $[F, K]K^p$ üzerinde aşikârdır, dolayısıyla $G_r$ üzerinde tanımlıdır ve $f(w) = 1$'dir. $i$'yi sabitleyin. $f$, $x_i$'yi $\mathbb{Z}/p^2$ içindeki 1'e, öbür üreteçleri 0'a göndersin. $f(K) = p\mathbb{Z}/p^2$ olduğundan buna izin vardır. $pa_i = 0$ elde ederiz, dolayısıyla $p$, $a_i$'yi böler. Şimdi $i < j$ sabitleyin. $Q$, mertebesi $p^3$ olan ve değişmeli olmayan bir grup olsun; $f$, $x_i$ ve $x_j$'yi $Q$'nun birbiriyle değişmeli olmayan iki $u, v$ elemanına göndersin. Öbür üreteçleri 1'e göndersin. Burada $f(K) \le \Phi(Q) = Z(Q)$'dur. Bütün $a_i$'ler $p$'nin katları olduğundan $[v, u]^{b_{ij}} = 1$ elde ederiz. Demek ki $p$, $b_{ij}$'yi böler.
:::

## Higman'ın alt sınırı

::: theorem thm:pgrp-higman (Higman'ın alt sınırı) {lean="none: not in Mathlib"}
Her $p$ asalı ve her $n \ge 1$ için, izomorfizma farkıyla, mertebesi $p^n$ olan en az
$$
p^{\frac{2}{27}n^3 - 2n^2}
$$
grup vardır.
:::

::: proof
Planın üç adımı vardır. $G_r$'nin $U \le W$ alt gruplarına göre bölüm gruplarını oluştururuz. Aynı grubu veren $U$ alt gruplarının sayısını sınırlarız. Sonra $r$'yi olabildiğince iyi seçeriz.

*Adım 1.* $1 \le r \le n$ olsun ve $s = n - r$ alın. $s \le m = r(r+1)/2$ olduğunu varsayalım. $W$ merkezî olduğundan, $W$'nin koboyutu $s$ olan her $U$ alt uzayı $G_r$'nin normal bir alt grubudur. $G_r/U$ bölüm grubunun mertebesi $p^{r+s} = p^n$'dir. Bu alt uzayların sayısı en az $p^{s(m-s)}$'dir. Bunu görmek için $W$'nin dual uzayının bir tabanını seçin. $s$ satırlı ve $m - s$ sütunlu her $B$ matrisi için $(I_s \mid B)$'nin satırları $W$ üzerinde doğrusal bağımsız $s$ doğrusal formdur. Farklı $B$ matrisleri farklı form uzayları verir, bu yüzden bunların ortak sıfır uzayları $U$ da farklıdır.

*Adım 2.* $\alpha : G_r/U_1 \to G_r/U_2$ bir izomorfizma olsun. $\alpha(x_iU_1) = y_iU_2$ olacak biçimde $y_i \in G_r$ seçin. @thm:pres-universal gereğince $x_i \mapsto y_i$ olan bir $F \to G_r$ homomorfizması vardır. $K$'yi $\Phi(G_r) = W$'nin içine gönderir, bu yüzden $[F, K]K^p$ üzerinde aşikârdır ve bir $\hat\alpha : G_r \to G_r$ homomorfizması verir. $y_i$'ler $G_r$'yi $U_2 \le \Phi(G_r)$ modülünde üretir, dolayısıyla @thm:pgrp-nongenerators gereğince $G_r$'yi üretir. Demek ki $\hat\alpha$ bir otomorfizmadır ve bütün $x$'ler için $\hat\alpha(x)U_2 = \alpha(xU_1)$ olduğundan $\hat\alpha(U_1) = U_2$'dir.

Demek ki aynı grubu veren $U$ alt uzayları $\operatorname{Aut}(G_r)$'nin bir yörüngesindedir. Bir otomorfizma $W$ üzerinde nasıl etki eder? $W$ uzayı $x^p$'ler ve $[x, y]$'ler tarafından üretilir ve bu elemanlar yalnızca $x$ ve $y$'nin $G_r/W$ içindeki sınıflarına bağlıdır. Demek ki $W$ üzerindeki etkiyi $G_r/W = \mathbb{F}_p^r$ üzerindeki etki belirler. Dolayısıyla bir yörüngenin en çok $|\mathrm{GL}_r(p)| \le p^{r^2}$ elemanı vardır. En az $p^{E}$ grup elde ederiz; burada
$$
E = s(m - s) - r^2 .
$$ {#eq:pgrp-higman-exponent}

*Adım 3.* $sm = \frac12 sr^2 + \frac12 sr$ ve $r^2 + s^2 \le (r + s)^2 = n^2$ olduğundan $E \ge \frac12sr^2 - n^2$'dir. $sr^2 = (n - r)r^2$'yi büyük yapmalıyız. Gerçek sayı olan $r$ için maksimum $r = \frac23n$'dedir. Öyleyse, $0 \le \delta < 1$ olmak üzere $r = \lceil \frac23n \rceil = \frac23n + \delta$ olsun. O zaman, gerektiği gibi, $s \le \frac13n \le \frac12r \le m$ olur. Doğrudan bir hesap şunu verir:
$$
(n - r)r^2 = \frac{4}{27}n^3 - n\delta^2 - \delta^3 .
$$
Demek ki $E \ge \frac{2}{27}n^3 - \frac12(n + 1) - n^2 \ge \frac{2}{27}n^3 - 2n^2$'dir.
:::

@fig:pgrp-counting, $n = 30$ için üssün $r$'ye nasıl bağlı olduğunu gösterir.

::: figure fig:pgrp-counting {fig=a15-pgrp-counting width=0.85}
$n = 30$ için, $m = r(r+1)/2$ ve $s = n - r$ olmak üzere, $s(m - s)$ üssü, üreteç sayısı $r$'nin bir fonksiyonu olarak. Noktalar $r = 7$'de başlar, çünkü $r \le 6$ için $W$ uzayının koboyutu $s$ olan hiçbir alt uzayı yoktur. 30'a yakın $r$ için $s$ koboyutu küçüktür, bu yüzden az sayıda alt uzay vardır. Maksimum olan 2000, $r = 20 = \frac23 \cdot 30$'dadır. Bu, $\frac{2}{27} \cdot 30^3$'e eşittir.
:::

$2/27$ sayısı doğru sayıdır. Higman 1960'ta bu biçimde bir alt sınırı, üssünde $2/15$ çarpanı bulunan bir üst sınırla birlikte ispatladı [@higman1960]. Sims 1965'te, mertebesi $p^n$ olan en çok $p^{\frac{2}{27}n^3 + O(n^{8/3})}$ grup olduğunu ispatladı [@sims1965]. İki üst sınırı ispatsız ifade ediyoruz. Teoremle birlikte Sims'in sınırı, $\frac{2}{27}n^3$'ün üssün gerçek baş terimi olduğunu gösterir.

Küçük $n$ için teoremdeki sınır işe yaramaz, çünkü $n \le 27$ için $\frac{2}{27}n^3 - 2n^2 \le 0$'dır. Alt uzaylar kesin olarak sayılırsa ispat daha fazlasını verir. $p = 2$, $r = 6$ ve $s = 4$ alın. $W$ uzayının boyutu $m = 21$'dir ve koboyutu 4 olan 959 458 073 589 354 016 755 alt uzayı vardır. $\mathrm{GL}_6(2)$ grubunun 20 158 709 760 elemanı vardır. Oran $47\,595\,212\,442.3$'tür. Demek ki mertebesi 1024 olan en az 47 595 212 443 grup $G_6/U$ biçimindedir. Bu, mertebesi 1024 olan bütün grupların $\%96$'sından fazladır. @exr:pgrp-higman-numbers alıştırmasında böyle sayıları bütün $n \le 12$ için hesaplarsınız.

Demek ki mertebesi 1024 olan grupların çoğu, mertebesi $2^{27}$ olan tek bir grubun merkezî alt gruplara göre bölüm gruplarıdır. Eski bir soru, neredeyse bütün sonlu grupların 2-grubu olup olmadığını sorar. Ekim 2026 tarihli iki ön baskı bunun bir ispatını duyurur: biri Su ile Xia'nın, öbürü Li ile Qiao'nundur [@suxia2026; @liqiao2026]. Birincisi daha fazlasını söyler: neredeyse bütün sonlu gruplar, sınıfı iki olan 2-gruplarıdır. 27 Aralık 2026 itibarıyla ikisi de arXiv'de ön baskıdır ve ispatları kontrol etmedik.

::: check chk:pgrp-counting
1. @prop:pgrp-upper-bound mertebesi $p^3$ olan kaç gruba izin verir ve gerçekte kaç tane vardır?
2. $G_1$ nedir? $p = 2$ için $G_2$'nin mertebesi kaçtır?
3. $r \ne r'$ olan $G_r/U$ ve $G_{r'}/U'$ grupları neden hiçbir zaman çakışmaz?
:::
