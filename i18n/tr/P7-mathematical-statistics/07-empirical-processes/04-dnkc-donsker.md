---
title: Sınıflar için Donsker teoremi
source: content/P7-mathematical-statistics/07-empirical-processes/04-dnkc-donsker.md
source_hash: "f3c979ac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $G_n$'nin bir $\mathcal{F}$ sınıfı üzerindeki limitini ve örtme sayıları üzerinde bir koşul veriyoruz.

## Bir dağılımın köprüsü

$\mathcal{F}$'nin, $P F^2 < \infty$ olan bir $F$ zarfı olsun. Vektörler için merkezî limit teoremi (@thm:lind-multivariate) gereğince $f_1, \ldots, f_k$'deki limitler ortak normaldir ve kovaryansları $P f_i f_j - P f_i \, P f_j$'dir. Ortalaması $0$ ve kovaryans fonksiyonu aşağıdaki gibi olan bir $(G_P f)_{f \in \mathcal{F}}$ [[gaussian-process|Gauss sürecine]] **P-köprüsü** (P-bridge) denir:
$$ \operatorname{Cov}(G_P f, G_P g) = P f g - P f \, P g . $$ {#eq:dnkc-bridge}

::: definition def:dnkc-donsker (Donsker sınıfı) {lean="none: no such weak convergence"}
$\mathcal{F}$, $P F^2 < \infty$ olan bir $F$ zarfıyla supremumlar için kurala uysun. $\rho$, $\mathcal{F}$'nin tümüyle sınırlı olduğu bir uzaklık olmak üzere, bütün yolları $UC_\rho(\mathcal{F})$'de olan bir $G_P$ $P$-köprüsü için $\ell^\infty(\mathcal{F})$'de $G_n \Rightarrow G_P$ ise $\mathcal{F}$'ye $P$ için bir **Donsker sınıfı** (Donsker class) denir.
:::

$P$, $[0, 1]$ üzerinde düzgünse ve $\mathcal{F}$, $\mathbf{1}_{(-\infty, t]}$ yarı doğrularından oluşuyorsa $P$-köprüsü $[0, 1]$ üzerindeki $B$ Brown köprüsüdür (@exr:dnkc-bridge-covariance).

$H(\varepsilon) = \sup_Q \ln N(\mathcal{F}, L_2(Q), \varepsilon \lVert F \rVert_{Q,2})$ olsun; burada $Q$, desteği sonlu ve $\lVert F \rVert_{Q,2} > 0$ olan dağılımları dolaşır (böyle bir $Q$ yoksa $H = 0$ olsun). $J(a) = \int_0^a \sqrt{H(\varepsilon)} \, d\varepsilon$ olsun. Sınıf, aşağıdaki sağlanıyorsa, **düzgün entropi koşulu**nu (uniform entropy condition) sağlar:
$$ J(1) = \int_0^1 \sqrt{H(\varepsilon)} \, d\varepsilon < \infty . $$ {#eq:dnkc-entropy}
$H$ artmayan olduğundan o zaman her $\varepsilon > 0$ için sonludur. İki eleman en çok $2F$ kadar farklıdır, dolayısıyla $\varepsilon > 2$ için $H(\varepsilon) = 0$'dır. Demek ki bütün $a$ için $J(a) \le J(1) + \sqrt{H(1)} \le 2 J(1)$ olur: sonsuza kadar olan integral de sonludur.

## Değişimlerin büyüklüğü

::: lemma lem:dnkc-maximal (Bir çiftler kümesi üzerindeki değişimler) {lean="none: it rests on chaining"}
$P F^2 < \infty$ olsun ve @eq:dnkc-entropy sağlansın. $\mathcal{A} \subseteq \mathcal{F} \times \mathcal{F}$, $f - g$ farkları supremumlar için kurala uyan çiftlerin boş olmayan bir kümesi olsun ve $\theta_n = \sup_{\mathcal{A}} \lVert f - g \rVert_{P_n, 2}$ olsun. O zaman şu sağlanır:
$$ E \sup_{(f, g) \in \mathcal{A}} \lvert G_n (f - g) \rvert \le 52 \, E \Big[ \lVert F \rVert_{P_n, 2} \, J \Big( \frac{\theta_n}{\lVert F \rVert_{P_n, 2}} \Big) \Big] , $$ {#eq:dnkc-maximal}
burada $\lVert F \rVert_{P_n, 2} = 0$ ise köşeli parantez $0$'dır. $\mathcal{A}$'daki bütün çiftler için $\lvert f - g \rvert \le a F$ ise sağ taraf en çok $52 \, J(a) \lVert F \rVert_{P,2}$'dir.
:::

::: proof
@thm:vcu-symmetrization gereğince sol taraf, $\varepsilon_i$ rastgele işaretleriyle ve $Z_f = n^{-1/2} \sum_i \varepsilon_i f(X_i)$ ile, en çok $2 \, E \sup_{\mathcal{A}} \lvert Z_f - Z_g \rvert$'dir. Örneklemi sabit tutun. @ex:chn-processes gereğince $Z$ süreci, $\lVert f - g \rVert_{P_n, 2}$ uzaklığı için @eq:chn-exponential koşulunu sağlar ve yolları bu uzaklık için süreklidir. Her $\delta > \theta_n$ için $\mathcal{A}$'nın bütün çiftlerinin uzaklığı $\delta$'dan küçüktür. $P_n$ dağılımının desteği sonludur, dolayısıyla @thm:chn-continuity işaretler üzerinden ortalama için şunu verir:
$$ E_\varepsilon \sup_{\mathcal{A}} \lvert Z_f - Z_g \rvert \le 26 \int_0^\delta \sqrt{\ln N(\mathcal{F}, L_2(P_n), \varepsilon)} \, d\varepsilon \le 26 \, \lVert F \rVert_{P_n, 2} \, J \Big( \frac{\delta}{\lVert F \rVert_{P_n, 2}} \Big) . $$
Son adımda $\varepsilon = u \lVert F \rVert_{P_n, 2}$ konur. $\delta \to \theta_n$ alın ve örneklem üzerinden ortalamayı alın. $\lvert f - g \rvert \le a F$ ise $\theta_n \le a \lVert F \rVert_{P_n, 2}$'dir ve Cauchy-Schwarz eşitsizliği gereğince $E \lVert F \rVert_{P_n, 2} \le \lVert F \rVert_{P, 2}$ olur.
:::

$\mathcal{F}$'ye $0$ fonksiyonunu eklersek $H$ en çok $\ln 2$ kadar büyür. $(f, 0)$ çiftleri için $\lvert f - 0 \rvert \le F$'dir, dolayısıyla her $n$ için şu sağlanır:
$$ E \lVert G_n \rVert_{\mathcal{F}} \le 52 \, \big( J(1) + 1 \big) \lVert F \rVert_{P, 2} . $$ {#eq:dnkc-size}

## Teorem

::: theorem thm:dnkc-donsker (Sınıflar için Donsker teoremi) {lean="none: it rests on chaining"}
$\mathcal{F}$, $P F^2 < \infty$ olan bir $F$ zarfıyla supremumlar için kurala uysun ve @eq:dnkc-entropy ile verilen düzgün entropi koşulunu sağlasın. O zaman $\mathcal{F}$, $P$ için bir Donsker sınıfıdır ve $G_P$'nin yolları $\rho(f, g) = \lVert f - g \rVert_{P, 2}$ uzaklığı için düzgün süreklidir.
:::

İspat planının dört adımı vardır:

1. Bir örneklem, desteği sonlu olan bir dağılım olduğundan sınıf $\rho$ için tümüyle sınırlıdır.
2. Lemma gereğince, örneklemdeki uzaklıklar küçükse $G_n$'nin değişimleri küçüktür.
3. $(f - g)^2$ kareleri bir Glivenko-Cantelli sınıfı oluşturduğundan bu uzaklıklar gerçek uzaklıklara yakındır.
4. Demek ki $G_n$ asimptotik eş süreklidir ve ölçüt limiti verir.

::: proof
$P F^2 = 0$ ise hemen hemen kesin olarak $G_n = 0$'dır. O hâlde $P F^2 > 0$ olsun.

*Adım 1.* $f_1, \ldots, f_m \in \mathcal{F}$'nin uzaklıkları, $i \ne j$ için, $\rho(f_i, f_j) \ge 3 \varepsilon \lVert F \rVert_{P,2}$ olsun. Sonlu sayıdaki $(f_i - f_j)^2$ fonksiyonları ve $F^2$ için güçlü yasa gereğince, bütün $i \ne j$ için $\lVert f_i - f_j \rVert_{P_n, 2} \ge 2 \varepsilon \lVert F \rVert_{P_n, 2} > 0$ olan bir $n$ ve bir örneklem vardır. @prop:rmn-packing gereğince $m \le N(\mathcal{F}, L_2(P_n), \varepsilon \lVert F \rVert_{P_n, 2}) \le e^{H(\varepsilon)}$ olur. $\rho$ için aynı önerme şunu verir:
$$ N \big( \mathcal{F}, L_2(P), 3 \varepsilon \lVert F \rVert_{P,2} \big) \le e^{H(\varepsilon)} < \infty . $$ {#eq:dnkc-total}

*Adım 2.* $\delta > 0$ için $\mathcal{A}_\delta$, $\rho(f, g) < \delta$ olan çiftlerden oluşsun. Kısım 7.2'de gösterildiği gibi bunların farkları supremumlar için kurala uyar. $a_n = \theta_n / \lVert F \rVert_{P_n, 2}$ olsun, $\lVert F \rVert_{P_n, 2} = 0$ ise $a_n = 0$ olsun; o zaman supremum $0$'dır. @lem:dnkc-maximal ve Cauchy-Schwarz eşitsizliği şunu verir:
$$ E \sup_{\mathcal{A}_\delta} \lvert G_n (f - g) \rvert \le 52 \, \lVert F \rVert_{P, 2} \, \big( E J(a_n)^2 \big)^{1/2} . $$

*Adım 3.* $\mathcal{H}$, $f, g \in \mathcal{F}$ olan bütün $(f - g)^2$'lerin sınıfı olsun. Zarfı olan $4 F^2$'nin ortalaması sonludur. $f, g, f', g' \in \mathcal{F}$ için şu sağlanır:
$$ \lvert (f - g)^2 - (f' - g')^2 \rvert \le 4 F \, \big( \lvert f - f' \rvert + \lvert g - g' \rvert \big) . $$
$Q$'nun desteği sonlu ve $Q F^2 > 0$ olsun ve $R$, $Q$'ya göre yoğunluğu $F^2 / Q F^2$ olan dağılım olsun. O zaman her $h$ için $\lVert F h \rVert_{Q,2} = (Q F^2)^{1/2} \lVert h \rVert_{R,2}$'dir. $f'$ ve $g'$, $\mathcal{F}$'nin $L_2(R)$'de yarıçapı $\varepsilon \lVert F \rVert_{R,2}$ olan bir ağında $f$'ye ve $g$'ye en yakın merkezler olsun. O zaman şu sağlanır:
$$ \lVert (f - g)^2 - (f' - g')^2 \rVert_{Q,2} \le 4 \cdot 2 \varepsilon \, (Q F^2)^{1/2} \lVert F \rVert_{R,2} = 2 \varepsilon \, \lVert 4 F^2 \rVert_{Q,2} . $$
Demek ki her $Q$ için $N(\mathcal{H}, L_2(Q), 2 \varepsilon \lVert 4F^2 \rVert_{Q,2}) \le e^{2 H(\varepsilon)}$ olur. @thm:dnkc-gc-vc gereğince $\mathcal{H}$ bir Glivenko-Cantelli sınıfıdır. $P F^2 < \infty$ koşulunu burada kullanırız. Demek ki hemen hemen kesin olarak $\limsup_n \theta_n^2 \le \delta^2$'dir. Ayrıca $\lVert F \rVert_{P_n, 2} \to \lVert F \rVert_{P, 2}$ olur. $J$ fonksiyonu sürekli, sınırlı ve azalmayandır, dolayısıyla baskın yakınsaklık gereğince şu sağlanır:
$$ \limsup_n E \sup_{\mathcal{A}_\delta} \lvert G_n (f - g) \rvert \le 52 \, \lVert F \rVert_{P, 2} \, J \Big( \frac{\delta}{\lVert F \rVert_{P,2}} \Big) . $$ {#eq:dnkc-modulus}

*Adım 4.* Sağ taraf $\delta$ ile birlikte $0$'a gider. Demek ki Markov eşitsizliği gereğince $G_n$, $\rho$ için asimptotik eş süreklidir. @thm:lind-multivariate gereğince bütün vektörler bir $P$-köprüsünün vektörlerine yakınsar. Adım 1 ile birlikte sınıf, @thm:dnkc-criterion teoreminin iki varsayımını da sağlar.
:::

Köprünün, kendi uzaklığı olan $\sigma(f, g) = (\operatorname{Var} (G_P f - G_P g))^{1/2} \le \rho(f, g)$ için bile sürekli olan bir versiyonu vardır. @eq:dnkc-total gereğince $\sigma$ için entropi integrali en çok $6 \lVert F \rVert_{P,2} J(1)$'dir ve @thm:chn-continuity uygulanır.

::: corollary cor:dnkc-vc-donsker (Boyutu sonlu olan sınıflar) {lean="none: it rests on chaining"}
$\mathcal{F}$ supremumlar için kurala uysun, alt grafiklerinin VC boyutu sonlu olsun ve $P F^2 < \infty$ olsun. O zaman $\mathcal{F}$, $P$ için bir Donsker sınıfıdır.
:::

::: proof
$d \ge 1$ boyutu ve $\varepsilon < 1$ için @prop:dnkc-vc-subgraph, $H(\varepsilon) \le 7 d \ln(4/\varepsilon)$ verir. Bunun karekökü $(0, 1)$ üzerinde integrallenebilirdir. Boyutun $0$ olması, tek bir fonksiyon olması demektir.
:::

::: example ex:dnkc-empirical-df (Ampirik dağılım fonksiyonu)
Yarı doğruların VC boyutu $1$ ve zarfı $1$'dir. $[0, 1]$ üzerinde düzgün dağılımlı ve ampirik dağılım fonksiyonu $U_n$ olan veri için sonuç, $\ell^\infty([0, 1])$'de $\sqrt n \, (U_n(t) - t) \Rightarrow B$ verir. Burada $\rho(s, t) = \sqrt{\lvert s - t \rvert}$ olduğundan $B$'nin yolları süreklidir. Şimdi $F$ herhangi bir dağılım fonksiyonu olsun. Sonuç onun $P$ dağılımı için de geçerlidir, dolayısıyla $\ell^\infty(\mathbb{R})$'de $\sqrt n \, (F_n - F) \Rightarrow G_P$ olur. $G_P$'nin kovaryansı $F(\min(s, t)) - F(s) F(t)$'dir ve bu, $B \circ F$'nin de kovaryansıdır. İkisinin de yolları $\rho(s, t) = \lvert F(s) - F(t) \rvert^{1/2}$ uzaklığı için düzgün süreklidir, dolayısıyla dağılımları aynıdır. Demek ki şu sağlanır:
$$ \sqrt n \, (F_n - F) \Rightarrow B \circ F \quad \text{şu uzayda: } \ell^\infty(\mathbb{R}) \text{, şunların her biri için: } F . $$ {#eq:dnkc-donsker-line}
@fig:dnkc-process yolları gösteriyor.
:::

::: figure fig:dnkc-process {fig=p7-dnkc-process width=1.0 panels=4}
Düzgün dağılımlı veri için $\sqrt n \, (U_n(t) - t)$'nin yolları, hepsi aynı düşey ölçekle. (a) $n = 10$. (b) $n = 100$. (c) $n = 1000$. (d) $B$ Brown köprüsünün $1000$ noktada hesaplanmış bir yolu.
:::

Parantezler bu türden ikinci bir teorem verir; bu teorem yalnızca tek bir $P$ dağılımı içindir.

::: theorem thm:dnkc-ossiander (Parantezlerle Donsker teoremi, yalnızca ifade) {lean="none: no such weak convergence"}
$\mathcal{F}$, $P F^2 < \infty$ olan bir $F$ zarfıyla supremumlar için kurala uysun. Eğer
$$ \int_0^1 \sqrt{\ln N_{[\,]}(\mathcal{F}, L_2(P), \varepsilon)} \, d\varepsilon < \infty , $$ {#eq:dnkc-ossiander}
ise $\mathcal{F}$, $P$ için bir Donsker sınıfıdır.
:::

Bu, Ossiander'in bir teoremidir [@ossiander1987]. Buradaki hiçbir ispat onu kullanmaz.

::: check chk:dnkc-donsker
1. Bir $c$ sabiti için $G_P$'nin ve $\{f + c : f \in \mathcal{F}\}$ sınıfı üzerindeki $G_P$'nin kovaryansının aynı olduğunu gösterin.
2. İspat hangi adımda, $P$ ve $P_n$'den başka bir dağılım için örtme sayılarını kullanır?
3. Düzlemin, kenarları eksenlere paralel olan bütün dikdörtgenlerinin sınıfı her $P$ için bir Donsker sınıfı mıdır?
:::
