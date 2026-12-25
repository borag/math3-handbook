---
title: Çözümler
source: content/N16-ergodic-theory/12-amenable-groups/solutions.md
source_hash: "fcecb7de"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:flr-opening
1. $S$ adımı $nk$ noktanın $2k$ tanesini değiştirir; bu, $\frac2n$ oranıdır. $T$ adımı $\frac2k$ oranını değiştirir.
2. $B_1 = \{1, a, a^{-1}, b, b^{-1}\}$ ve $aB_1 = \{a, a^2, 1, ab, ab^{-1}\}$'dir. $1$ ve $a$ kelimeleri ikisinde de vardır. Demek ki altı kelime iki kümenin tam olarak birindedir ve oran $\frac65$'tir.
:::

::: answer chk:flr-actions
1. Bir küme, ancak ve ancak $T^{-1}A = A$ ise değişmezdir, dolayısıyla etki ancak ve ancak $T$ ergodikse ergodiktir. Karıştırıcı değildir: $T_{(i,i)}$, sonsuz sayıda $(i, i)$ için birim dönüşümdür ve bunlar için $\mu(A \cap A) - \mu(A)^2 > 0$'dır.
2. $(S_g(S_hx))_k = (S_hx)_{gk} = x_{hgk}$'dir, dolayısıyla $S_gS_h = S_{hg}$'dir. $(S_gx)_h = x_{g^{-1}h}$ formülü bir etki verir.
:::

::: answer chk:flr-means
1. Her bir noktanın büyüklüğü aynı $p$ sayısıdır ve her $k$ için $kp \le m(\mathbb{Z}) = 1$'dir. Demek ki $p = 0$ ve $m(\{0, 5\}) = 0$'dır. $A$, $A + 1$, $A + 2$ kümelerinin büyüklükleri aynı ve birleşimleri $\mathbb{Z}$'dir, dolayısıyla $m(A) = \frac13$'tür.
2. @thm:flr-folner ispatındaki kuruluş, $[0, n)$ aralıkları için $1$ değerini, $[-n, 0)$ aralıkları için $0$ değerini verir.
:::

::: answer chk:flr-groups
1. Evet. Bu grup, yalnızca $n$'den küçük sayıları yerinden oynatan permütasyonların sonlu gruplarının birleşimidir. @prop:flr-closure içindeki madde 4'ü kullanın.
2. $2$ numaralı yere gidin, $2$ lambasının durumunu değiştirin, $-1$ numaralı yere gidin ve $-1$ lambasının durumunu değiştirin. Sonuç $(\{-1, 2\}, -1)$'dir.
:::

::: answer chk:flr-invariant
1. Amenabldır: tam sayı kadar ötelemeler değişmeli bir normal alt gruptur ve bölüm grubunun iki elemanı vardır. Değişmez bir olasılık ölçüsü yoktur, çünkü bütün $[k, k + 1)$ aralıklarının ölçüsü aynı olurdu. Doğru kompakt değildir.
2. Bir alt dizinin her limiti $h$'nin bir değişmez olasılık ölçüsüdür, dolayısıyla $\delta_0$'dır.
:::

::: answer chk:flr-mean-ergodic
1. Bütün $g \in \Gamma$ üzerinden ortalama zaten $\mathbb{E}[f \mid \mathcal{I}_\Gamma]$'ya eşittir. Bu, $f$'nin yörünge üzerindeki ortalamasıdır.
2. $u \circ T_h \circ T_g^{-1}$'in $g \in F_n$ üzerinden ortalaması, $F_nh^{-1}$ kümesi üzerinden bir toplamdır. Demek ki ispat küçük $F_nh \triangle F_n$ gerektirir ve bu, @eq:flr-folner koşulundan çıkmaz. Değişmeli gruplar için fark yoktur.
:::

::: answer chk:flr-pointwise
1. $v + [0, n)$ aralığı $0$'ı içermelidir ve $1 > \lambda n$, yani küçük $\varepsilon$ için $n \le k$ gerekir. Demek ki $E = \{-k + 1, \dots, 0\}$'ın $k$ noktası vardır. Sağ taraf $\frac2\lambda$'dır, $2k$'den biraz büyüktür.
2. $n$ noktalık bir aralık üzerinde $x_u - \frac12$'nin toplamının dördüncü momenti $\frac{n}{16} + \frac{3n(n-1)}{16} \le \frac{3n^2}{16}$'dır. Markov eşitsizliği gereğince $\lvert A_{F_n}f - \frac12 \rvert > \varepsilon$'un olasılığı en çok $\frac{3}{16 n^2 \varepsilon^4}$'tür. $n$ üzerinden toplam sonludur, dolayısıyla Borel ve Cantelli'nin birinci lemması gereğince hemen hemen her $x$'te bu yalnızca sonlu kez olur. Dizi ılımlı değildir: @eq:flr-tempered içindeki birleşim $1$'den $c_n = \frac{n(n-1)}{2}$'ye kadar bütün tam sayıları içerir. Demek ki ılımlı olmak teorem için yeterlidir, ama tek bir fonksiyon için gerekli değildir.
:::

::: answer chk:flr-beyond
1. $2$ modülünde $x_{i,1} = x_{i,0} + x_{i+1,0}$ ve $x_{i,2} = x_{i,1} + x_{i+1,1} = x_{i,0} + x_{i+2,0}$'dır. $i = 0$ için bu, $x_{0,0}$, $x_{2,0}$ ve $x_{0,2}$'nin üçgenidir.
2. Hayır. $1 + a^3 + (1 + a)^3 = a + a^2 \ne 0$'dır ve üç değerden birinin ya da ikisinin toplamları da $0$ değildir. Demek ki üç bit bağımsızdır ve ölçü $\frac18$'dir.
:::

::: answer chk:flr-computing
1. Birim elemanın uzunluğu $0$'dır. $n = 0$ için büyüklük $1$'dir ve $t, t^{-1}, a$ $1$ uzunluğunu alır. $n = 1$ için büyüklük $4$'tür. $t, t^{-1}, a$'nın bu üç elemanla çarpımları birim eleman (üç kez) ve altı yeni eleman olan $t^2$, $t^{-2}$, $at$, $at^{-1}$, $ta$, $t^{-1}a$'dır. Demek ki sonraki büyüklük $10$'dur.
2. Tersler olmazsa yalnızca listedeki elemanların çarpımlarını sayar. $\mathbb{Z}$ ve tek elemanı $1$ olan liste için $\{0, \dots, n\}$ kümelerini verirdi ve negatif tam sayılara hiç ulaşmazdı.
:::

## Alıştırmalar

::: solution exr:flr-intervals
$1$ adımı bir aralıktan bir noktayı çıkarır ve içeri bir nokta getirir. Demek ki oranlar $\frac2n$ ve $\frac{2}{n+1}$'dir ve $0$'a yakınsar. $1$ sayısı $\mathbb{Z}$'yi üretir, dolayısıyla @lem:flr-generators iddiayı verir. Aralığın başlangıcının bir rolü yoktur.
:::

::: solution exr:flr-finite
$m$ bir değişmez ortalama olsun ve $\delta_g$, $\{g\}$'nin gösterge fonksiyonu olsun. Değişmezlik gereğince $m(\delta_g)$ bütün $g$'ler için aynı sayıdır ve $g$ üzerinden toplam $m(1) = 1$'dir. Demek ki $m(\delta_g) = \frac{1}{\lvert \Gamma \rvert}$'dır ve $m(\varphi) = \sum_g \varphi(g) \, m(\delta_g)$ bildiğimiz ortalamadır. Bu ortalama değişmezdir, dolayısıyla tam olarak bir değişmez ortalama vardır.
:::

::: solution exr:flr-sphere
İlk harf için $4$ seçenek vardır. Sonraki her harf, kendinden öncekinin tersi dışında herhangi bir harf olabilir, dolayısıyla $3$ seçenek vardır. Demek ki $n \ge 1$ için $4 \cdot 3^{n-1}$ kelime vardır. Boş kelimeyle birlikte
$$ \lvert B_n \rvert = 1 + 4 \sum_{k=1}^{n} 3^{k-1} = 1 + 4 \cdot \frac{3^n - 1}{2} = 2 \cdot 3^n - 1 . $$
:::

::: solution exr:flr-diagonal
$(i, j)$ noktası, ancak ve ancak $i \le n - 2$ ve $j \le n - 2$ ise karede kalır. Demek ki $n^2 - (n - 1)^2 = 2n - 1$ nokta dışarı çıkar ve aynı sayıda nokta içeri girer. Oran $\frac{2(2n-1)}{n^2}$'dir; bu, bir eksen boyunca bir adımın $\frac2n$ oranının iki katından biraz küçüktür.
:::

::: solution exr:flr-not-tempered
$k < n$ için, $u \in F_n$ ve $v \in F_k$ olan $u - v$ farkları $n^2 - k^2 - k$'den $n^2 + n - k^2$'ye kadar olan aralığı doldurur. $k$ için olan aralık $n^2 - k(k+1)$'de başlar ve $k + 1$ için olanı $n^2 + n - (k+1)^2 = n^2 - k(k+1) + (n - k - 1)$'de biter. Demek ki $k + 1 < n$ için iki aralık kesişir ya da birbirine değer. $k = 1, \dots, n - 1$ için birleşim, $n^2 - (n-1)n = n$'den $n^2 + n - 1$'e kadar olan, $n^2$ elemanlı aralıktır. Ama $\lvert F_n \rvert = n + 1$'dir ve $\frac{n^2}{n+1}$ sınırlı değildir.
:::

::: solution exr:flr-tempered-subsequence
$n_1 = 1$ ve sonra $n_2 < n_3 < \cdots$'yi birbiri ardına seçeriz. $n_1, \dots, n_j$'nin seçildiğini varsayalım. $U = \bigcup_{i \le j} F_{n_i}^{-1}$ kümesi sonludur. Her $n$ için
$$ \Big\lvert \bigcup_{g \in U} gF_n \Big\rvert \le \lvert F_n \rvert + \sum_{g \in U} \lvert gF_n \setminus F_n \rvert . $$
Toplamın sonlu sayıda terimi vardır ve her birinin $\lvert F_n \rvert$'ye bölümü $0$'a yakınsar. Demek ki bir $n_{j+1} > n_j$ için toplam en çok $\varepsilon\lvert F_{n_{j+1}} \rvert$'dir. Böylece alt dizi, önceden sabitlediğimiz herhangi bir $\varepsilon > 0$ için, $C = 1 + \varepsilon$ ile ılımlıdır. $C < 1$ olan bir sayıya ulaşamayız, çünkü her $gF_n$ kümesinin $\lvert F_n \rvert$ elemanı vardır.
:::

::: solution exr:flr-subexponential
$\liminf_n \lvert B_{n+1} \rvert / \lvert B_n \rvert = 1$ olduğunu iddia ediyoruz. Değilse, öyle $c > 1$ ve $n_0$ vardır ki bütün $n \ge n_0$ için $\lvert B_{n+1} \rvert \ge c \lvert B_n \rvert$'dir. O zaman $n \ge n_0$ için $\lvert B_n \rvert \ge c^{n - n_0}$'dır. Varsayım gereğince bütün büyük $n$'ler için $\lvert B_n \rvert \le c^{n/2}$'dir ve bu bir çelişkidir.

Demek ki bir alt dizi boyunca $\lvert B_{n+1} \rvert / \lvert B_n \rvert \to 1$'dir. $s \in S$ için $sB_n \subseteq B_{n+1}$'dir ve $sB_n$ ile $B_n$ aynı büyüklüktedir. Demek ki
$$ \frac{\lvert sB_n \triangle B_n \rvert}{\lvert B_n \rvert} = \frac{2 \lvert sB_n \setminus B_n \rvert}{\lvert B_n \rvert} \le 2 \, \frac{\lvert B_{n+1} \rvert - \lvert B_n \rvert}{\lvert B_n \rvert} , $$
ve bu, alt dizi boyunca $0$'a yakınsar. @lem:flr-generators gereğince bu bir Følner dizisidir.
:::

::: solution exr:flr-translates
$x \mapsto xg_n$ dönüşümü $\Gamma$'nın birebir örten bir dönüşümüdür ve $x \mapsto gx$ ile değişmelidir. $F_n$'yi $F_ng_n$'ye, $gF_n$'yi $gF_ng_n$'ye götürür. Demek ki $\lvert gF_ng_n \triangle F_ng_n \rvert = \lvert gF_n \triangle F_n \rvert$ ve $\lvert F_ng_n \rvert = \lvert F_n \rvert$'dir.
:::

::: solution exr:flr-two-rotations
$\alpha$ irrasyonel olsun. Etkinin değişmez bir kümesi $\alpha$ kadar dönme altında değişmezdir ve bu dönme @thm:mps-rotation gereğince ergodiktir. Demek ki kümenin ölçüsü $0$ ya da $1$'dir. İrrasyonel $\beta$ için ispat aynıdır.

Şimdi $\alpha$ ve $\beta$, ortak paydası $q$ olan rasyonel sayılar olsun. $1$ modülünde $qx$'in $[0, \frac12)$'de olduğu $x$'lerin kümesi, $\frac1q$'nun bir katını eklediğimizde değişmez. Ölçüsü $\frac12$'dir, dolayısıyla etki ergodik değildir.
:::

::: solution exr:flr-lamplighter
*Üstel büyüme.* $e_0, \dots, e_{n-1}$ bitleri için $a^{e_0}ta^{e_1}t \cdots a^{e_{n-1}}t$ kelimesine bakın. En çok $2n$ harflidir. Değeri $(\{ k : e_k = 1 \}, n)$'dir. Demek ki farklı bitler farklı elemanlar verir ve $\lvert B_{2n} \rvert \ge 2^n$'dir.

*Følner dizisi değil.* $S = \{t, t^{-1}, a\}$ olsun. $B_{n+1} = B_n \cup \bigcup_{s \in S} sB_n$'dir. Demek ki
$$ \frac{\lvert B_{n+1} \rvert}{\lvert B_n \rvert} \le 1 + \sum_{s \in S} \frac{\lvert sB_n \setminus B_n \rvert}{\lvert B_n \rvert} . $$
Yuvarlar bir Følner dizisi olsaydı sağ taraf $1$'e yakınsardı. O zaman her $c > 1$ için, bütün büyük $n$'lerde $\lvert B_{n+1} \rvert \le c\lvert B_n \rvert$ ve dolayısıyla bir $K$ ile $\lvert B_n \rvert \le K c^n$ olurdu. $c < \sqrt2$ için bu, $\lvert B_{2n} \rvert \ge 2^n$ ile çelişir.

Amenabl bir grubun bir Følner dizisi vardır. Bu dizinin yuvarlardan oluşması gerekmez, dolayısıyla @ex:flr-lamplighter ile bir çelişki yoktur.
:::

::: solution exr:flr-sl2
$V$, $\lvert x \rvert < \lvert y \rvert$ olan $(x, y) \in \mathbb{Z}^2$'lerin kümesi, $W$ de $\lvert x \rvert > \lvert y \rvert$ olanların kümesi olsun. İkisi de boş değildir ve ayrıktırlar. $k \ne 0$ için $A^k(x, y) = (x + 2ky, y)$'dir. $(x, y) \in V$ ise $\lvert x + 2ky \rvert \ge 2\lvert y \rvert - \lvert x \rvert > \lvert y \rvert$'dir. Demek ki $A^kV \subseteq W$'dir ve aynı biçimde $B^kW \subseteq V$'dir.

$w$, $A$ ve $B$'nin boş olmayan indirgenmiş bir kelimesi olsun. Matrisinin birim matris olmadığını gösteriyoruz.

*Durum 1.* Kelime $A$'nın bir kuvvetiyle başlar ve $A$'nın bir kuvvetiyle biter: sıfırdan farklı üslerle $w = A^{k_1}B^{l_1}A^{k_2} \cdots A^{k_m}$. O zaman kapsamalar $wV \subseteq W$ verir, dolayısıyla $w$ birim matris değildir.

*Durum 2.* Öbür bütün kelimeler. $A^jwA^{-j}$'nin indirgenmiş biçimi $A$'nın bir kuvvetiyle başlayıp $A$'nın bir kuvvetiyle bitecek biçimde bir $j \ne 0$ seçeriz. $w$, $A^k$ ile başlıyorsa $j \ne -k$ gerekir. $w$, $A^k$ ile bitiyorsa $j \ne k$ gerekir. Böyle bir $j$ vardır. Durum 1 gereğince $A^jwA^{-j}$ birim matris değildir, dolayısıyla $w$ de değildir.

Demek ki $a \mapsto A$, $b \mapsto B$, serbest gruptan $\mathrm{SL}_2(\mathbb{Z})$'ye birebir bir homomorfizmadır. @thm:flr-free gereğince grup amenabl değildir.
:::

::: solution exr:flr-heisenberg
Matrislerin çarpımı $(x, y, z)(x', y', z') = (x + x', \, y + y', \, z + z' + xy')$'dür. $(x, y, z) = b^ya^xc^z$ olduğundan $a = (1, 0, 0)$, $b = (0, 1, 0)$ ve $c = (0, 0, 1)$ elemanları grubu üretir. $h_n = n^2$ alırız, dolayısıyla $\lvert F_n \rvert = n^4$'tür.

*$c$ adımı.* $c(x, y, z) = (x, y, z + 1)$. Yalnızca $z = n^2 - 1$ olan noktalar dışarı çıkar ve bunlar $n^2$ noktadır. Oran $\frac{2}{n^2}$'dir.

*$b$ adımı.* $b(x, y, z) = (x, y + 1, z)$. $y = n - 1$ olan noktalar dışarı çıkar ve bunlar $n^3$ noktadır. Oran $\frac2n$'dir.

*$a$ adımı.* $a(x, y, z) = (x + 1, y, z + y)$. $x = n - 1$ olan $n^3$ nokta dışarı çıkar. $x < n - 1$ olan bir nokta, $z + y \ge n^2$ ise dışarı çıkar ve her $x$ ve $y$ için böyle $y$ tane $z$ değeri vardır. Demek ki toplamda, $n \ge 2$ için, $n^3 + n \cdot \frac{n(n-1)}{2} < \frac32 n^3$'ten az nokta dışarı çıkar. Oran $\frac3n$'den küçüktür.

Üç oran da $0$'a yakınsar. Yükseklik $n$'den hızlı büyümelidir: $h_n = n$ için $a$ adımı, $0$'a yakınsamayan bir oranı değiştirirdi.
:::

::: solution exr:flr-ledrappier-patterns
Kural gereğince karenin her satırı, altındaki satırdan ve kendi son bitinden çıkar (@alg:flr-ledrappier). Demek ki en alt satırın ve sağ sütunun $2n - 1$ biti örüntüyü belirler ve en çok $2^{2n-1}$ örüntü vardır. $0 \le i < n$ olan $(i, 0)$ ve $1 \le j < n$ olan $(n - 1, j)$ yerlerinin değerleri $a^i$ ve $a^{n-1}(1 + a)^j$'dir. Bunların $0, 1, \dots, 2n - 2$ dereceleri farklıdır, dolayısıyla bunlardan bazılarının hiçbir toplamı $0$ değildir. @prop:flr-ledrappier ispatı gereğince bu $2n - 1$ bit bağımsız ve hilesizdir. Demek ki her seçim, $2^{-(2n-1)}$ olasılıkla ortaya çıkar.

*Entropi.* $Q_n = [0, n)^2$ olsun. $m \ge 0$ için $\xi_m$, $[-m, m]^2$ üzerindeki bitlere göre bölüntü olsun. O zaman $\xi_m^{Q_n}$, kenarı $n + 2m$ olan bir kare üzerindeki örüntülere göre bölüntüdür. Her kaydırma $\mu$'yü koruduğundan bunun entropisi $(2n + 4m - 1)\log 2$'dir. @thm:kse-entropy-rules içindeki 2, 3, 4 ve 6. maddeler gereğince
$$ H(\zeta^{Q_n}) \le H(\xi_m^{Q_n}) + \sum_{u \in Q_n} H(T_u^{-1}\zeta \mid T_u^{-1}\xi_m) = (2n + 4m - 1)\log 2 + n^2 H(\zeta \mid \xi_m) . $$
$n^2$'ye böler ve $n \to \infty$ alırız. Demek ki $\frac{1}{n^2}H(\zeta^{Q_n})$'nin üst limiti her $m$ için en çok $H(\zeta \mid \xi_m)$'dir. $\xi_m$ bölüntüleri $X$'in σ-cebirini üretir, dolayısıyla aynı teoremin 5 ve 7. maddeleri gereğince $H(\zeta \mid \xi_m) \to 0$'dır.
:::

::: solution exr:flr-uniform
Bir $f \in C(X)$ için yakınsamanın düzgün olmadığını varsayalım. O zaman $\varepsilon > 0$, $n_1 < n_2 < \cdots$ ve $x_k \in X$ noktaları vardır ve
$$ \Big\lvert A_{F_{n_k}}f(x_k) - \int f \, d\mu \Big\rvert \ge \varepsilon \qquad \text{şu değerlerin her biri için: } k . $$
@thm:flr-invariant-measure ispatındaki gibi, bir $\nu$ olasılık ölçüsü ve öyle bir alt dizi vardır ki bu alt dizi boyunca her $u \in C(X)$ için $A_{F_{n_k}}u(x_k)$'nin limiti $\int u \, d\nu$'dür. @eq:flr-almost-invariant sınırı her noktada geçerlidir, dolayısıyla $\nu$ değişmezdir. Böylece $\nu = \mu$'dür. Ama $u = f$ için limitin $\int f \, d\mu$'den farkı en az $\varepsilon$'dur. Bu bir çelişkidir.
:::

::: solution exr:flr-lindenstrauss
*1. Grup üzerinde.* $a : \Gamma \to [0, \infty)$ sonlu bir kümenin dışında $0$ olsun, $\lambda > 0$ ve $R \ge 1$ olsun. $E$, bir $n \le R$ için $\sum_{u \in F_nv} a(u) > \lambda \lvert F_n \rvert$ olan $v \in \Gamma$'ların kümesi olsun. Her $v \in E$ için böyle bir $n = n(v)$ seçelim. $F_{n(v)}v$ kümesi, $a \ne 0$ olan sonlu kümeyle kesişir, dolayısıyla $E$ sonludur. $F_{n(v)}v$ kümelerini birbiri ardına seçeriz; her seferinde, daha önce seçilen kümelerle kesişmeyenler arasından $n(v)$'si en büyük olan birini alırız. Bu, ayrık $F_{n_1}v_1, \dots, F_{n_k}v_k$ kümelerini verir.

$v \in E$ için $F_{n(v)}v$ kümesi, $n_i \ge n(v)$ olan bir $F_{n_i}v_i$ ile kesişir. Demek ki $g \in F_{n(v)} \subseteq F_{n_i}$ ve $g' \in F_{n_i}$ ile $gv = g'v_i$'dir ve $v \in F_{n_i}^{-1}F_{n_i}v_i$'dir. Böylece
$$ \lvert E \rvert \le \sum_{i=1}^{k} \lvert F_{n_i}^{-1}F_{n_i} \rvert \le C \sum_{i=1}^{k} \lvert F_{n_i} \rvert \le \frac C\lambda \sum_{i=1}^{k} \; \sum_{u \in F_{n_i}v_i} a(u) \le \frac C\lambda \sum_{u} a(u) . $$

*Gruptan sisteme.* $f \ge 0$ olsun ve $E_R$, bir $n \le R$ için $A_{F_n}f(x) > \lambda$ olan $x$'lerin kümesi olsun. $N \ge 1$ için $D_N = F_N \cup F_RF_N$ olsun. $x$'i sabit tutalım; $u \in D_N$ için $a(u) = f(T_ux)$ ve öbür bütün $u$'lar için $a(u) = 0$ olsun. $T_vx \in E_R$ olan bir $v \in F_N$ alalım. O zaman bir $n \le R$ için $f(T_{gv}x)$'in $g \in F_n$ üzerinden toplamı $\lambda \lvert F_n \rvert$'den büyüktür. Bu, $a$'nın $F_nv \subseteq F_RF_N$ üzerindeki toplamıdır, dolayısıyla $v \in E$'dir. $\lvert E \rvert$ için olan sınırın $x$ üzerinden integralini alır ve şunu elde ederiz:
$$ \lvert F_N \rvert \, \mu(E_R) \le \frac C\lambda \lvert D_N \rvert \, \lVert f \rVert_1 . $$
Şimdi $\lvert D_N \rvert \le \lvert F_N \rvert + \sum_{g \in F_R} \lvert gF_N \setminus F_N \rvert$'dir, dolayısıyla $N \to \infty$ için $\lvert D_N \rvert / \lvert F_N \rvert \to 1$'dir. Sonra $R \to \infty$ alın.

*2.* $P$, $\mathcal{I}_\Gamma$'ya göre koşullu beklenen değer olsun ve $D$, $L^2$'nin değişmez fonksiyonlarının ve sınırlı $u$ ile $V_hu - u$ fonksiyonlarının germesi olsun. @thm:flr-pointwise ispatındaki gibi $D$, $L^1$'de yoğundur. $f = V_hu - u$ için, her noktada $\lvert A_{F_n}f \rvert \le \sup \lvert u \rvert \cdot \lvert hF_n \triangle F_n \rvert / \lvert F_n \rvert \to 0$ ve $Pf = 0$'dır. Demek ki $g \in D$ için hemen her yerde $A_{F_n}g \to Pg$'dir. $f \in L^1$ ve $\varepsilon > 0$ için $\lVert f - g \rVert_1 < \varepsilon$ olan bir $g \in D$ alalım. Hemen her yerde
$$ \limsup_{n \to \infty} \lvert A_{F_n}f - Pf \rvert \le \sup_n A_{F_n}\lvert f - g \rvert + \lvert P(f - g) \rvert . $$
Zayıf sınır gereğince sağ taraf, ölçüsü en çok $(C + 1)\varepsilon / \lambda$ olan bir kümede $2\lambda$'dan büyüktür. Burada $\varepsilon$ herhangi bir pozitif sayıdır, dolayısıyla sol taraf hemen her yerde $0$'dır.
:::

::: solution exr:flr-intermediate
*1.* Kelimelerin uzunluğu üzerinden tümevarım kullanırız. Boş kelime için ispatlanacak bir şey yoktur. $b^2(0w) = 0a^2(w)$ ve $b^2(1w) = 1c^2(w)$'dir; $c$ ve $d$ için de aynı biçimdedir. Demek ki dört kare birim dönüşümdür. Sonra, daha kısa kelimeler için varsayım gereğince $bc(0w) = 0a^2(w) = 0w = d(0w)$ ve $bc(1w) = 1cd(w) = 1b(w) = d(1w)$'dir. Ayrıca $cd(0w) = 0a(w) = b(0w)$, $cd(1w) = 1db(w) = 1c(w) = b(1w)$ ve $db(0w) = 0a(w) = c(0w)$, $db(1w) = 1bc(w) = 1d(w) = c(1w)$'dir. Tersler $cb = d$, $dc = b$, $bd = c$ verir.

Bir eleman, ancak ve ancak kelimelerindeki $a$ harflerinin sayısı çift ise $H$'dedir. Demek ki $H$, $b, c, d$ ve $aba, aca, ada$ tarafından üretilir. Şunları buluruz:
$$ b \mapsto (a, c) , \quad c \mapsto (a, d) , \quad d \mapsto (1, b) , \quad aba \mapsto (c, a) , \quad aca \mapsto (d, a) , \quad ada \mapsto (b, 1) . $$
Demek ki $g_0$ ve $g_1$, $G$'dedir. $gh(0w) = 0g_0(h_0(w))$ olduğundan dönüşüm bir homomorfizmadır. $g_0$ ve $g_1$ $g$'yi belirlediğinden dönüşüm birebirdir.

*2.* $a$'nın ağırlığı için $\lvert a \rvert$ yazalım; öbürleri için de böyle. $\eta^3 + \eta^2 + \eta = 2$'den şunu elde ederiz:
$$ \eta(\lvert a \rvert + \lvert b \rvert) = \lvert a \rvert + \lvert c \rvert , \qquad \eta(\lvert a \rvert + \lvert c \rvert) = \lvert a \rvert + \lvert d \rvert , \qquad \eta(\lvert a \rvert + \lvert d \rvert) = \lvert b \rvert . $$
Örneğin $\lvert a \rvert + \lvert c \rvert = 2 - \eta^3 - \eta^2 = \eta$'dır. Bütün ağırlıklar pozitiftir ve $\lvert b \rvert = \lvert c \rvert + \lvert d \rvert$ sayısı, $\lvert b \rvert, \lvert c \rvert, \lvert d \rvert$ sayılarının en büyüğüdür. Demek ki üçünden her biri en çok öbür ikisinin toplamıdır.

$g$ için en küçük ağırlıklı bir kelime, bu kelimeler arasından da harf sayısı en az olan birini alalım. İki komşu hiçbir zaman eşit değildir, çünkü öyle olsa onları sadeleştirebilirdik. Bunlar hiçbir zaman $b, c, d$'nin iki farklı harfi değildir, çünkü üçüncü harfin ağırlığı ikisinin toplam ağırlığından büyük değildir. Demek ki $a$ harfleri, $b, c, d$'den gelen $x_1, \dots, x_m$ harfleriyle almaşık olarak sıralanır ve en az $m - 1$ tane $a$ harfi vardır. $g \in H$ olsun. Madde 1'deki çiftler ve ağırlıklar için üç denklem gereğince, her $x_i$, $g_0$ ve $g_1$'e birlikte $\eta(\lvert a \rvert + \lvert x_i \rvert)$ ağırlığında harf verir. Demek ki
$$ \lVert g_0 \rVert + \lVert g_1 \rVert \le \eta \sum_{i=1}^{m} (\lvert a \rvert + \lvert x_i \rvert) \le \eta(\lVert g \rVert + \lvert a \rvert) . $$

$V(n)$, $\lVert g \rVert \le n$ olan $g \in G$'lerin sayısı olsun. Bütün ağırlıklar en çok $1$'dir, dolayısıyla $\lvert B_n \rvert \le V(n)$'dir. Her $g \in G$ için $g$ ve $ag$'den biri $H$'dedir. $\lVert g \rVert \le n$ ise bu elemanın ağırlığı en çok $n + \lvert a \rvert$'dır, dolayısıyla çifti $\lVert g_0 \rVert + \lVert g_1 \rVert \le \eta(n + 2\lvert a \rvert) \le \eta n + 1$'i sağlar. Son adım için $0.8 < \eta < 0.82$, dolayısıyla $2\eta\lvert a \rvert < 2 \cdot 0.82 \cdot 0.49 < 1$ olduğuna dikkat edin. Çift, elemanı belirler. Çiftleri $\lVert g_0 \rVert$'ın $i$ tam kısmına göre sıralar ve şunu elde ederiz:
$$ V(n) \le 2 \sum_{0 \le i \le \eta n + 1} V(i + 1) \, V(\eta n + 1 - i) . $$
$\lambda = \limsup_n V(n)^{1/n}$ olsun. Her harfin ağırlığı pozitif olduğundan bu sonludur ve $\lambda \ge 1$'dir. $c > \lambda$ için öyle bir $K$ vardır ki bütün gerçek $r \ge 0$ sayıları için $V(r) \le K c^r$'dir. Demek ki $V(n) \le 2(\eta n + 2) K^2 c^{\eta n + 2}$ ve bu nedenle $\lambda \le c^\eta$'dır. Bu her $c > \lambda$ için doğrudur, dolayısıyla $\lambda \le \lambda^\eta$'dır. $\eta < 1$ ve $\lambda \ge 1$ olduğundan $\lambda = 1$ elde ederiz. Demek ki $\lvert B_n \rvert$ her üstel fonksiyondan daha yavaş büyür.

*3. Grup sonsuzdur.* $a$ elemanı $H$'de değildir, dolayısıyla $H$ has bir alt gruptur. Madde 1'deki çiftler gereğince $g = b, c, d, aba$ için $g_1$ değerleri $c, d, b, a$'dır. Demek ki $g \mapsto g_1$, $H$'yi $G$'nin üzerine gönderir. Bu, sonlu bir $G$ için olanaksızdır.

*$N$ alt grubu.* $G / N$'de $b = 1$ ve dolayısıyla $c = d$'dir. Bölüm grubu, $a^2 = d^2 = 1$ olan $a$ ve $d$ tarafından üretilir. $(ad)^2 = (ada)d$ elemanının çifti $(b, b)$'dir, dolayısıyla $(ad)^4 = 1$'dir. Böyle iki üreteci olan bir grubun en çok $8$ elemanı vardır.

$d$ elemanının çifti $(1, b)$'dir. $g \in G$ için $h_1 = g$ olan bir $h \in H$ alalım. O zaman $hdh^{-1}$'in çifti $(1, gbg^{-1})$'dir. $gbg^{-1}$ elemanları $N$'yi üretir, dolayısıyla $H$'nin görüntüsü $\{1\} \times N$'yi içerir. İki koordinatın yerlerini değiştiren $a$ ile eşlenik alırız. Demek ki görüntü $N \times \{1\}$'i ve böylece $N \times N$'yi içerir.

*Büyüme.* $\gamma(n) = \lvert B_n \rvert$ ve $\beta(n) = \lvert B_n \cap N \rvert$ olsun. $N$'nin her yan kümesinin, uzunluğu en çok bir $q$ olan bir elemanı vardır, dolayısıyla $\gamma(n) \le 8\beta(n + q)$'dur. $M = N \times N$ alt grubunun $G \times G$'deki indeksi sonludur. $r_1, \dots, r_k$, $Mg$ kümelerinin her birinden birer tane alınmış elemanlar olsun; $M$ için $1$ alınsın. $M$'nin bir elemanını, $G \times G$'nin $(s, 1)$ ve $(1, s)$ üreteçlerinin bir $s_1 \cdots s_l$ çarpımı olarak yazalım. $\rho_i$, $Ms_1 \cdots s_i$'deki seçilmiş eleman olsun. O zaman çarpım, $\rho_0 = \rho_l = 1$ ile $\prod_i \rho_{i-1}s_i\rho_i^{-1}$'dir ve her çarpan $M$'nin sonlu bir alt kümesine aittir. Bu alt kümenin her elemanı, $H$'nin uzunluğu en çok bir $Q \ge 1$ olan bir elemanının çiftidir.

$M$'de, iki parçasının da uzunluğu en çok $n$ olan bir çift, $l \le 2n$ ile böyle bir çarpımdır. Demek ki bu, $H$'nin uzunluğu en çok $2nQ$ olan bir elemanının çiftidir ve $\gamma(2nQ) \ge \beta(n)^2$'dir. $n = 2m$ ve $m \ge q$ ile bu şunu verir:
$$ \gamma(4Qm) \ge \beta(2m)^2 \ge \frac{\gamma(2m - q)^2}{64} \ge \frac{\gamma(m)^2}{64} . $$
$G$ sonsuz olduğundan $\gamma(m_0) \ge 128$ olan bir $m_0 \ge q$ vardır. Tümevarımla, bütün $k \ge 0$ için $\gamma\big( (4Q)^k m_0 \big) \ge 64 \cdot 2^{2^k}$'dir. $(4Q)^k m_0$ yarıçapı yalnızca $2^k$'nin bir kuvveti gibi büyür. Demek ki bir $c > 0$ ve $\alpha = \log 2 / \log(4Q)$ ile, bütün büyük $n$'ler için $\gamma(n) \ge 2^{c n^\alpha}$'dır. Bu, $n$'nin her kuvvetinden büyüktür.
:::

::: solution exr:flr-shares
@alg:flr-ball-growth için yazılan program şu sayıları verir. Her yuvarda $t$, $t^{-1}$ ve $a$ elemanlarının üçü de aynı oranı verir.

| $n$ | $\lvert B_n \rvert$ | oran | | $n$ | $\lvert B_n \rvert$ | oran | |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $0$ | $1$ | $2$ | | $7$ | $278$ | $\frac{78}{139}$ | $0.5612$ |
| $1$ | $4$ | $1$ | | $8$ | $490$ | $\frac{134}{245}$ | $0.5469$ |
| $2$ | $10$ | $\frac45$ | $0.8000$ | $9$ | $850$ | $\frac{226}{425}$ | $0.5318$ |
| $3$ | $22$ | $\frac{8}{11}$ | $0.7273$ | $10$ | $1457$ | $\frac{762}{1457}$ | $0.5230$ |
| $4$ | $44$ | $\frac{7}{11}$ | $0.6364$ | $11$ | $2474$ | $\frac{636}{1237}$ | $0.5141$ |
| $5$ | $84$ | $\frac{13}{21}$ | $0.6190$ | $12$ | $4167$ | $\frac{2114}{4167}$ | $0.5073$ |
| $6$ | $155$ | $\frac{18}{31}$ | $0.5806$ | | | | |

Oran yavaşça iner. @exr:flr-lamplighter gereğince üç oranın hepsi birden $0$'a yakınsayamaz ve burada oranlar aynı olduğundan pozitif bir limit bekleriz. Tablo bunu ispatlamaz.
:::

::: solution exr:flr-lean
```lean
import Mathlib.Data.Int.Interval
import Mathlib.Data.Finset.SymmDiff
import Mathlib.Algebra.Order.Ring.Rat
import Mathlib.Tactic

open scoped symmDiff

theorem share_interval (n : ℕ) (hn : 1 ≤ n) :
    ((((Finset.Ico (0 : ℤ) n).image (· + 1)) ∆ Finset.Ico (0 : ℤ) n).card : ℚ)
      / (Finset.Ico (0 : ℤ) n).card = 2 / n := by
  have h : ((Finset.Ico (0 : ℤ) n).image (· + 1)) ∆ Finset.Ico (0 : ℤ) n
      = {0, (n : ℤ)} := by
    ext x
    simp only [Finset.mem_symmDiff, Finset.mem_image, Finset.mem_Ico,
      Finset.mem_insert, Finset.mem_singleton]
    constructor
    · rintro (⟨⟨y, hy, rfl⟩, h⟩ | ⟨h, h'⟩)
      · omega
      · by_contra hx
        exact h' ⟨x - 1, by omega, by omega⟩
    · rintro (rfl | rfl)
      · exact Or.inr ⟨by omega, by rintro ⟨y, hy, h⟩; omega⟩
      · exact Or.inl ⟨⟨n - 1, by omega, by omega⟩, by omega⟩
  have h0 : (0 : ℤ) ≠ n := by omega
  rw [h, Finset.card_pair h0, Int.card_Ico]
  simp
```
$(F + 1) \triangle F$ kümesi $\{0, n\}$'dir: $0$ noktası dışarı çıkar ve $n$ noktası içeri girer. Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
