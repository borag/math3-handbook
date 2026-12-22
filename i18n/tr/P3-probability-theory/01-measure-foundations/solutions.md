---
title: Çözümler
source: content/P3-probability-theory/01-measure-foundations/solutions.md
source_hash: "f6a3a7b7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pspace-three-models
1. İlk basamakları $1, 0, 1$ olan noktalar $[0.101_2, 0.110_2) = [5/8, 3/4)$ aralığının noktalarıdır. Uzunluk $1/8$'dir.
2. Silindir kümeleri olarak: $C(0, 1) \cup C(1, 1)$. Aralıklar olarak: $[1/4, 1/2) \cup [3/4, 1)$.
3. İlk tura $3m$-inci sırada $2^{-3m}$ olasılıkla gelir. $m \ge 1$ üzerinden toplam $(1/8)/(1 - 1/8) = 1/7$'dir.
:::

::: answer chk:pspace-recall
1. $[a, b)$ ile $[c, d)$ aralıklarının kesişimi $[\max(a, c), \min(b, d))$ aralığıdır. $\max(a, c) \ge \min(b, d)$ ise kesişim boştur ve boş küme ailede $[a, a)$ olarak bulunur.
2. $\{ X \ne Z \}$ kümesi, iki sıfır olasılıklı olayın birleşimi olan $\{ X \ne Y \} \cup \{ Y \ne Z \}$ kümesinin içindedir. Yani bir sıfır olasılıklı olayın içindedir ve h.h.k. $X = Z$ olur.
3. $Q = (1/2, 0, 1/2, 0)$ alın. O zaman düzgün dağılımda olduğu gibi $Q(\{1, 2\}) = 1/2$ ve $Q(\{2, 3\}) = 1/2$ olur. Eklenecek küme $\{1, 2\} \cap \{2, 3\} = \{2\}$ kümesidir. Düzgün dağılım buna $1/4$, $Q$ ise $0$ verir.
:::

::: answer chk:pspace-laws
1. $c \ge 0$ için $\{ X^2 \le c \} = \{ -\sqrt{c} \le X \le \sqrt{c} \}$ olur, $c < 0$ için küme boştur. İkisi de olaydır ve $(-\infty, c]$ yarı doğruları Borel kümelerini üretir. Bu yüzden @prop:pspace-measurable-generator ile $X^2$ bir rastgele değişkendir. $|X|$ için aynı yolla $\{ |X| \le c \} = \{ -c \le X \le c \}$ kullanın.
2. Ancak ve ancak $U < 1/4$ ise $T(U) \ge 3$ olur. Bu yüzden $\mathbb{P}(T(U) \ge 3) = 1/4$.
3. Hayır. $X$, $[0, 1)$ üzerinde düzgün olsun ve $Y = 1 - X$ olsun. İkisinin dağılımı aynıdır ama $X = Y$ yalnızca $X = 1/2$ iken olur ve bu olayın olasılığı $0$'dır.
:::

::: answer chk:pspace-generated
1. Hücreler $k = 0, 1, 2, 3$ için $\{ X = k \}$ kümeleridir. Yani $\sigma(X)$ içinde $4$ hücre ve $2^4 = 16$ olay vardır.
2. $\{ d_2 = 1 \} = [1/4, 1/2) \cup [3/4, 1)$, yani $(d_1, d_2) = (0, 1)$ ve $(1, 1)$ hücrelerinin birleşimidir.
3. $X$, $X^2$'nin bir fonksiyonu değildir: $X = 1/2$ ve $X = -1/2$ değerleri aynı $X^2$ değerini verir, bu yüzden $\{ X > 0 \}$ olayı $\sigma(X^2)$ içinde değildir. $X^2$ ise $g(x) = x^2$ ile $X$'in bir fonksiyonudur.
:::

::: answer chk:pspace-line
1. $\mathbb{P}(X < 1) = F(1-) = 0.2$ ve $\mathbb{P}(X \le 1) = F(1) = 0.5$. $F$, $2$ noktasında sürekli olduğu için $\mathbb{P}(2 \le X \le 2.25) = F(2.25) - F(2) = 0.8 - 0.7 = 0.1$.
2. $2, 0, 2, 0, \ldots$ basamakları $1/2 + 1/8 + 1/32 + \cdots = (1/2)/(1 - 1/4) = 2/3$ toplamını verir. Yani Cantor fonksiyonu $3/4$ noktasında $2/3$'tür.
3. İkisi de tekil süreklidir. $C/2$'nin dağılımının atomu yoktur ve uzunluğu $0$ olan $K/2$ üzerinde yaşar. $1 - C$'nin dağılımı $1 - K = K$ üzerinde yaşar ve yine Cantor dağılımıdır, çünkü $1 - C = \sum_j 2 (1 - b_j) 3^{-j}$.
:::

::: answer chk:pspace-quantile
1. Birikimli toplamlar $1/8, 1/2, 7/8, 1$'dir. $u = 0.5$ için $u$'ya ulaşan ilk toplam $1/2$'dir, bu yüzden değer $1$'dir. $u = 0.51$ için $7/8$'dir, bu yüzden değer $2$'dir.
2. $F^{-1}(u) = \sqrt{u}$, bu yüzden $\sqrt{U}$'nun dağılım fonksiyonu $F$'dir.
3. $W$, çift sıradaki $d_2, d_4, \ldots$ basamaklarını alır. $U = 0.375 = 0.011_2$ için $V = 0.d_1 d_3 = 0.01_2 = 1/4$ ve $W = 0.d_2 = 0.1_2 = 1/2$.
:::

::: answer chk:pspace-plan
1. Hayır. P1'deki zayıf yasa $\mathbb{E}[X_1^2] < \infty$ ister, burada ise $\mathbb{E}[X_1^2] = \infty$.
2. Bölüm 7, Lindeberg koşulu altında.
3. Eşit değildirler: $X(\omega) = Y(\omega)$ yalnızca $\omega = 1/2$ için geçerlidir. Dağılımca eşittirler, çünkü $0 \le y \le 1$ için $\mathbb{P}(Y \le y) = \mathbb{P}(\omega \ge 1 - y) = y$ olur ve ikisi de düzgündür.
:::

## Alıştırmalar

::: solution exr:pspace-two-tosses
Çarpım modelinde $\{ d_1 = a, d_2 = b \}$ olayı $C(a, b)$ silindir kümesidir ve olasılığı $1/4$'tür. İkili basamaklar modelinde bu olay $[a/2 + b/4, \, a/2 + b/4 + 1/4)$ aralığıdır: dört aralık $[0, 1/4)$, $[1/4, 1/2)$, $[1/2, 3/4)$ ve $[3/4, 1)$'tür ve her birinin uzunluğu $1/4$'tür. Simülasyonda dört sıklık, güçlü yasa gereğince $1/4$'e yakınsar. Yani üç modelin hepsinde bu ikili, $\{0, 1\}^2$ üzerinde düzgündür. $d_1 + d_2$ toplamı $0, 1, 2$ değerlerini $1/4, 1/2, 1/4$ olasılıklarıyla alır.
:::

::: solution exr:pspace-sigma-heads
Hücreler $\{TT\}$, $\{HT, TH\}$ ve $\{HH\}$ kümeleridir. $8$ olay şunlardır: $\emptyset$, üç hücre, iki hücrenin üç birleşimi ve $\Omega$. “İlk atış tura” olayı $\{HH, HT\}$ kümesidir. $\{HT, TH\}$ hücresini böler, bu yüzden $\sigma(X)$ içinde değildir. $\mathbf{1}\{X = 1\}$ değişkeni $g = \mathbf{1}_{\{1\}}$ ile $g(X)$'tir, yani $X$'in bir fonksiyonudur.
:::

::: solution exr:pspace-mixture-cdf
1. $F$ azalmayandır, sağdan süreklidir ve $0$'a ve $1$'e yakınsar, çünkü her $F_i$ böyledir ve ağırlıkların toplamı $1$'dir. $\mu_i$, $F_i$'nin dağılımı olmak üzere $\mu = \sum_i p_i \mu_i$ ölçüsünün dağılım fonksiyonu $F$'dir. Bu yüzden @thm:pspace-law-unique gereğince $\mu$, $X$'in dağılımıdır. $g = \mathbf{1}_B$ için formül $\mu$'nün tanımıdır. Formül, doğrusallıkla basit $g$'ye, monoton limitlerle $g \ge 0$'a ve $g = g^+ - g^-$ ile sınırlı $g$'ye genişler.
2. $F(1.5) = 0.3 + 0.4 \cdot 0.75 = 0.6$ ve $F(2.5) = 0.7 + 0.3 \, G(1/2) = 0.7 + 0.15 = 0.85$. Ortalama $0.3 \cdot 1 + 0.4 \cdot 1 + 0.3 \cdot 2.5 = 1.45$'tir. İkinci moment için, $[0, 2]$ üzerinde düzgün $U$ ile $\mathbb{E}[U^2] = 4/3$ ve $\mathbb{E}[(2 + C)^2] = 4 + 4 \cdot \tfrac12 + \tfrac38 = 6.375$. Böylece $\mathbb{E}[X^2] = 0.3 + 0.4 \cdot \tfrac43 + 0.3 \cdot 6.375 = 2.74583\ldots$ ve $\operatorname{Var}(X) = 2.74583\ldots - 1.45^2 = 0.64333\ldots$.
:::

::: solution exr:pspace-function-measurable
1. $\{ g(X) \in B \} = \{ X \in g^{-1}(B) \}$ ve $g^{-1}(B)$ Borel kümesidir, bu yüzden olay $\sigma(X)$ içindedir.
2. $R$, $g$'nin görüntü kümesi ve $h \colon R \to \mathbb{R}$ tersi olsun, $h$ $R$ üzerinde Borel olsun. O zaman $X = h(g(X))$. Borel $B$ için bir Borel $B'$ ile $h^{-1}(B) = R \cap B'$ olur ve $g(X)$ her zaman $R$ içinde olduğundan $\{ X \in B \} = \{ g(X) \in B' \}$ olur. Yani $\sigma(X) \subseteq \sigma(g(X))$.
3. $g(x) = x^2$ alın ve $X$, $[0, 1]$ üzerinde düzgün olsun. O zaman $X = \sqrt{X^2}$ olur, bu yüzden $g$, $\mathbb{R}$ üzerinde birebir olmasa da $\sigma(X) = \sigma(X^2)$ olur.
:::

::: solution exr:pspace-intervals
Boş kümeyle birlikte $(a, b]$ aralıkları bir π-sistemi oluşturur, çünkü $(a, b] \cap (c, d] = (\max(a, c), \min(b, d)]$ ya da $\emptyset$ olur. Her açık küme bunların sayılabilir birleşimi olduğundan Borel kümelerini üretirler. Bu yüzden @thm:pspace-law-unique gereğince $\mu = \nu$. Aynısı rasyonel $a$ ve $b$ için de geçerlidir: bu aralıklar da kesişim altında kapalıdır ve her açık kümeyi sayılabilir birleşim olarak verirler.

$(a, a + 1]$ aralıkları da yeter. $H = F_\mu - F_\nu$ olsun. Varsayım her $a$ için $H(a + 1) = H(a)$ olduğunu söyler, yani $H$'nin periyodu $1$'dir. $x \to -\infty$ iken $H(x) \to 0$ olduğundan $n \to \infty$ için $H(x) = H(x - n) \to 0$ olur, yani $H = 0$. İki dağılım fonksiyonu aynıdır ve $\mu = \nu$.
:::

::: solution exr:pspace-exp-quantile
1. $F(x) = u$ eşitliği $F^{-1}(u) = -\lambda^{-1} \log(1 - u)$ verir. $1 - U$ da $(0, 1)$ üzerinde düzgündür, bu yüzden $-\lambda^{-1} \log U$, $F^{-1}(U)$ ile aynı dağılıma sahiptir, yani $F$ dağılımına.
2. $E$ üstel olsun ve $N = \lceil E \rceil$ olsun. $k = 0, 1, 2, \ldots$ için $\mathbb{P}(N > k) = \mathbb{P}(E > k) = e^{-\lambda k}$. Böylece $k \ge 1$ için $\mathbb{P}(N = k) = e^{-\lambda (k - 1)} (1 - e^{-\lambda})$ olur. Bu, $p = 1 - e^{-\lambda}$ parametreli geometrik dağılımdır.
3. $U$, $[0, 1)$ içindeyse $1 - U$, $(0, 1]$ içindedir ve $-\log(1 - U)$ sonludur, $U = 0$ iken $0$'dır. $-\log U$ formülü $U = 0$ iken $+\infty$ verir. Bu yüzden güvenli olan $-\log(1 - U)$'dur.
:::

::: solution exr:pspace-cantor-no-density
1. $k$-ıncı aşamada Cantor kümesi, uzunluğu $3^{-k}$ olan $2^k$ aralıkta yer alır ve toplam uzunluk $(2/3)^k$'dir. Bu değer büyük $k$ için $\varepsilon$'dan küçüktür. Birleşimleri $I_k$ için $\mathbb{P}(C \in I_k) = 1$. $k$ üzerinden kesişimleri $K$'yi içerir, uzunluğu $0$ ama olasılığı $1$'dir. Mutlak sürekli bir dağılım, uzunluğu $0$ olan bir kümeye $0$ olasılık verir, bu yüzden Cantor dağılımı mutlak sürekli değildir.
2. $3$ tabanında $3^{-k}$ sayısının basamakları $k - 1$ sıfır ve ardından $1$'dir. @alg:pspace-cantor ağırlığı $k - 1$ kez yarıya böler ve $1$ basamağında $2^{-k}$ çıktısıyla durur. Böylece $(G(3^{-k}) - G(0))/3^{-k} = (3/2)^k \to \infty$ olur ve hiçbir $L$ işe yaramaz. $f \le L$ olan bir yoğunluk, $G(y) - G(x) = \int_x^y f \, d\lambda \le L (y - x)$ verirdi.
3. Olasılığın sürekliliğiyle (P1, @thm:continuity-of-probability) $\mathbb{P}(C = x) = G(x) - G(x-)$ olur ve $G$ sürekli olduğundan bu $0$'dır.
:::

::: solution exr:pspace-limits-measurable
1. Her $c$ için $\{ \sup_n X_n \le c \} = \bigcap_n \{ X_n \le c \}$ bir olaydır ve $[-\infty, c]$ kümeleri $[-\infty, \infty]$'un Borel kümelerini üretir. Bu yüzden @prop:pspace-measurable-generator gereğince $\sup_n X_n$ bir rastgele değişkendir. $\inf_n X_n = -\sup_n (-X_n)$ de öyledir. Sonra $\limsup_n X_n = \inf_m \sup_{n \ge m} X_n$.
2. $\{ T = n \} = \{ X_1 \le 0, \ldots, X_{n-1} \le 0, X_n > 0 \}$ ve $\{ T = \infty \} = \bigcap_n \{ X_n \le 0 \}$ olaylardır. Bütün alt kümelerin olay olduğu sayılabilir bir kümede bu yeter.
3. $\{ X_T \in B \} = \bigcup_n \big( \{ T = n \} \cap \{ X_n \in B \} \big) \cup \big( \{ T = \infty \} \cap \{ 0 \in B \} \big)$, olayların sayılabilir birleşimidir. Son küme $\{ T = \infty \}$ ya da $\emptyset$'dir.
:::

::: solution exr:pspace-cantor-self-similar
1. @prop:pspace-cantor-law ispatındaki gibi $C = (2 b_1 + C')/3$ olur; $C'$, $b_1$'den bağımsızdır ve $C$ ile aynı dağılıma sahiptir. Toplam olasılık kuralıyla $\mathbb{P}(C \in B) = \tfrac12 \mathbb{P}(C'/3 \in B) + \tfrac12 \mathbb{P}((2 + C')/3 \in B)$.
2. $m = \mathbb{E}[C]$ ve $s = \mathbb{E}[C^2]$ olsun. Madde 1, $m = \tfrac12 \cdot \tfrac{m}{3} + \tfrac12 \cdot \tfrac{2 + m}{3} = \tfrac{m + 1}{3}$ verir, yani $m = 1/2$. Ayrıca $s = \tfrac{s}{18} + \tfrac{4 + 4m + s}{18} = \tfrac{s}{9} + \tfrac13$ verir, yani $s = 3/8$ ve $\operatorname{Var}(C) = 3/8 - 1/4 = 1/8$.
3. $t = \mathbb{E}[C^3]$ olsun. O zaman $t = \tfrac{t}{54} + \tfrac{8 + 12 m + 6 s + t}{54} = \tfrac{t}{27} + \tfrac{65}{216}$, yani $t = 5/16$. $1 - C \stackrel{d}{=} C$ simetrisi bunu doğrular: $\mathbb{E}[(1 - C)^3] = 1 - 3m + 3s - t = 5/8 - t$ değeri $t$'ye eşit olmalıdır.
:::

::: solution exr:pspace-completion
$N$, dışında $X = Y$ olan bir sıfır olasılıklı olay olsun. O zaman $\{ Y \in B \} = (\{ X \in B \} \setminus N) \cup (\{ Y \in B \} \cap N)$. İlk küme bir olaydır. İkincisi sıfır olasılıklı $N$ olayının bir alt kümesidir, uzay tam olduğu için o da bir olaydır. Örnekte $\{2, 3\}$ sıfır olasılıklı bir olaydır. $Y = \mathbf{1}_{\{2\}}$ dönüşümü bunun dışında $X = 0$'a eşittir ama $\{ Y = 1 \} = \{2\}$ kümesi $\mathcal{F}$ içinde değildir.
:::

::: solution exr:pspace-doob-dynkin-vector
Her $Y_i$ koordinatı $\sigma(X)$-ölçülebilir bir rastgele değişkendir, bu yüzden @thm:pspace-doob-dynkin gereğince ölçülebilir bir $g_i \colon E \to \mathbb{R}$ ile $Y_i = g_i(X)$ olur. $g = (g_1, \ldots, g_n)$ koyun. Bir kutu için $g^{-1}(B_1 \times \cdots \times B_n) = \bigcap_i g_i^{-1}(B_i)$ kümesi $\mathcal{E}$ içindedir. Kutular $\mathbb{R}^n$'nin Borel kümelerini üretir, bu yüzden @prop:pspace-measurable-generator gereğince $g$ ölçülebilirdir ve $Y = g(X)$.

$\sigma(Y) = \sigma(X)$ ise lemma, Borel $g$ ve $h$ ile $Y = g(X)$ ve $X = h(Y)$ verir. $g$, $X$'in görüntü kümesi üzerinde birebirdir: $g(X(\omega)) = g(X(\omega'))$ ise $Y(\omega) = Y(\omega')$ olur ve $h$, $X(\omega) = X(\omega')$ verir. Görüntü kümesinin dışında birebir olmak zorunda değildir. $X$, $[0, 1]$ üzerinde düzgün ve $Y = X$ ise $g(x) = |x|$ fonksiyonu işe yarar.
:::

::: solution exr:pspace-decomposition-unique
1. $\mu_{ac}$ ve $\mu_{sc}$ parçalarının atomu yoktur, çünkü $\lambda(\{x\}) = 0$. Bu yüzden her $x$ için $\mu_d(\{x\}) = \mu(\{x\}) = \mu_d'(\{x\})$. Kesikli bir ölçü atomlarının toplamıdır: atomlarının sayılabilir kümesi $A$ için $\mu_d(B) = \sum_{x \in A \cap B} \mu_d(\{x\})$. Yani $\mu_d = \mu_d'$. Bütün ölçüler sonlu olduğundan çıkarabiliriz: $\nu = \mu_{ac} + \mu_{sc} = \mu_{ac}' + \mu_{sc}'$.
2. $M = N \cup N'$ olsun; bu, sıfır ölçülü bir kümedir. Borel $B$ için $\mu_{ac}$ ve $\mu_{ac}'$ parçaları $B \cap M$ üzerinde sıfırdır, $\mu_{sc}$ ve $\mu_{sc}'$ ise $B \setminus M$ üzerinde sıfırdır. Böylece $\mu_{sc}(B) = \mu_{sc}(B \cap M) = \nu(B \cap M) = \mu_{sc}'(B)$ ve $\mu_{ac}(B) = \nu(B \setminus M) = \mu_{ac}'(B)$.
:::

::: solution exr:pspace-cylinder-sigma
1. $n \le m$ ise $C(a_1, \ldots, a_n)$ ve $C(b_1, \ldots, b_m)$ silindir kümeleri, $i \le n$ için $a_i = b_i$ olduğunda $C(b_1, \ldots, b_m)$ içinde, aksi hâlde $\emptyset$ içinde kesişir.
2. Boş kümeyle birlikte silindir kümeleri, $\mathcal{C}$'yi üreten bir π-sistemi oluşturur, bu yüzden @thm:pspace-law-unique gereğince $\mathbb{P} = \mathbb{Q}$.
3. $\mathcal{D}$, $D^{-1}(A)$ Borel olan $A$'ların ailesi olsun. Bu bir σ-cebirdir ve ters görüntüleri dyadik aralıklar olan silindir kümelerini içerir. Yani $\mathcal{C} \subseteq \mathcal{D}$. Karşıt yön için, $\Omega$'nın her tek noktası onu içeren silindir kümelerinin kesişimidir, yani $\mathcal{C}$ içindedir. Böylece sayılabilir $\Omega \setminus \Omega'$ kümesinin her alt kümesi $\mathcal{C}$ içindedir ve $\Omega'$ da öyledir. $\mathcal{G}$, $D(B) \in \mathcal{C}$ olan Borel $B \subseteq [0, 1)$ ailesi olsun. $D$, $\Omega'$ üzerine birebir örten bir dönüşüm olduğundan $D(B^c) = \Omega' \setminus D(B)$ ve $D(\bigcup B_n) = \bigcup D(B_n)$. Yani $\mathcal{G}$ bir σ-cebirdir. Dyadik aralıkları içerir ve bunların görüntüleri $\Omega'$ ile kesiştirilmiş silindir kümeleridir. Böylece $\mathcal{G}$ bütün Borel kümelerini içerir. Son olarak $A \in \mathcal{D}$ için $A = D(D^{-1}(A)) \cup (A \setminus \Omega')$ kümesi $\mathcal{C}$ içindedir.
:::

::: solution exr:pspace-flip-vitali
$\omega$ ve $\omega'$ sonlu sayıda yerde farklıysa, yani sonlu bir $J$ için $\omega' = \phi_J(\omega)$ ise bunlara denk diyelim. Sonlu $J$ kümeleri sayılabilirdir, bu yüzden her sınıf sayılabilirdir. Her sınıftan bir nokta seçin ve bu noktaların kümesi $V$ olsun. O zaman sonlu $J$ kümeleri için $\phi_J(V)$ kümeleri $\Omega$'yı örter. Ayrıktırlar: $\phi_J(v) = \phi_{J'}(v')$ ise $v$ ve $v'$ denktir, yani $v = v'$ ve $J = J'$. $\mathbb{P}$ değişmez olsaydı sayılabilir toplamsallık $1 = \sum_J \mathbb{P}(\phi_J(V)) = \sum_J \mathbb{P}(V)$ verirdi, bu da $0$ ya da $\infty$'dur. $\mathcal{C}$ üzerindeki çarpım olasılığı değişmezdir, bu yüzden $V$, $\mathcal{C}$ içinde değildir.
:::

::: solution exr:pspace-kolmogorov-grundbegriffe
Kolmogorov'un süreklilik aksiyomu şöyledir: $A_1 \supseteq A_2 \supseteq \cdots$ kesişimi boş olan olaylarsa $\mathbb{P}(A_n) \to 0$. Sonlu toplamsallığı varsayın. $\mathbb{P}$ sayılabilir toplamsal ise $A_1$'i $A_n \setminus A_{n+1}$ kümelerinin ayrık birleşimi olarak yazın. O zaman $\mathbb{P}(A_n)$ yakınsak bir serinin kuyruğudur, bu yüzden $0$'a yakınsar. Tersine, $A_k$ ayrık olsun ve birleşimleri $A$ cebirde olsun. $B_n = A \setminus (A_1 \cup \cdots \cup A_n)$ kümeleri $\emptyset$'e azalır. Yani $\mathbb{P}(A) - \sum_{k \le n} \mathbb{P}(A_k) = \mathbb{P}(B_n) \to 0$.

Sonsuz bir deneme dizisi için, yalnızca sonlu sayıda denemeye bağlı olaylardan oluşan cebir, sayılabilir sayıda işlem gerektiren “tura sıklığı $1/2$'ye yakınsar” olayını içermez. Kolmogorov'un genişleme teoremi, sayılabilir toplamsal bir olasılığı bir cebirden onun ürettiği σ-cebire, yani Kolmogorov'un “Borel cebirine” genişletir. Rastgele değişkenlerin limitleri yalnızca bu σ-cebir üzerinde yine rastgele değişkendir.
:::

::: solution exr:pspace-borel-block
$Y_j = d_j - \tfrac12$ olsun, bu $\pm \tfrac12$ değerini alır, ve $S_n = Y_1 + \cdots + Y_n$ olsun. Bağımsızlık ve $\mathbb{E}[Y_j] = 0$ eşitliği $\mathbb{E}[S_n^4] = n \, \mathbb{E}[Y_1^4] + 3 n (n - 1) \, \mathbb{E}[Y_1^2]^2 \le 3 n^2 / 16$ verir. Markov eşitsizliğiyle $\mathbb{P}(|S_n / n| > \varepsilon) \le 3 / (16 n^2 \varepsilon^4)$ olur, bu yakınsak bir seridir. Borel ve Cantelli'nin birinci lemmasıyla, hemen hemen kesin olarak $|S_n / n| > \varepsilon$ yalnızca sonlu sayıda kez olur. Her $m$ için $\varepsilon = 1/m$ alın: hemen hemen kesin olarak $S_n / n \to 0$, yani $1$ basamağının sıklığı $1/2$'ye yakınsar.

$11$ bloğu için $I_j = d_j d_{j+1}$ olsun, ortalaması $1/4$'tür. $I_2, I_4, I_6, \ldots$ değişkenleri $(2, 3), (4, 5), \ldots$ ayrık basamak çiftlerini kullanır, bu yüzden bağımsız ve sınırlıdırlar. Aynısı $I_1, I_3, \ldots$ için de geçerlidir. Yukarıdaki argüman her bağımsız ve aynı dağılımlı sınırlı değişken için işler, bu yüzden çift ve tek sıralar üzerindeki ortalamaların ikisi de hemen hemen kesin olarak $1/4$'e yakınsar. Bütün $j \le n$ üzerindeki ortalama, ağırlıkları $1/2$'ye yakın olan bu ikisinin ağırlıklı ortalamasıdır, bu yüzden iki sıfır olasılıklı olayın birleşiminin dışında $1/4$'e yakınsar.
:::

::: solution exr:pspace-cantor-compute
`examples/P3/laws` içindeki `TestCantorCoarse` testi, tohum $7$ ile $n = 100\,000$ değer çeker:

| $k$ | ortalama | varyans | $D_n$ | $2^{-k}$ |
| --- | --- | --- | --- | --- |
| $3$ | $0.4820$ | $0.1251$ | $0.1258$ | $0.1250$ |
| $5$ | $0.4984$ | $0.1248$ | $0.0322$ | $0.0312$ |
| $8$ | $0.5009$ | $0.1245$ | $0.0053$ | $0.0039$ |
| $30$ | $0.4970$ | $0.1250$ | $0.0056$ | $0.0000$ |

$k$ atışla örnekleyici, $k$-ıncı aşamadaki $2^k$ aralığın her birinin $a$ sol ucuna $2^{-k}$ kütle koyar. Dağılım fonksiyonu $a$ noktasında $G(a) + 2^{-k}$ olur, yani bu noktalarda $G$'den $2^{-k}$ kadar farklıdır. $n$ büyüdükçe $D_n$, $0$'a değil bu farka yakınsar. Kesin ortalama $(1 - 3^{-k})/2$'dir ve $k = 3$ için $0.4815$'tir. $D_n$'nin rastgele kısmı yaklaşık $1/\sqrt{n} \approx 0.0032$'dir. Bu yüzden $k$, $2^{-k}$ değerini $1/\sqrt{n}$'den çok küçük yapmalıdır, yani $k > \tfrac12 \log_2 n$ olmalı ve birkaç birim fazlası gerekir. $n = 10^5$ için bu yaklaşık $k \ge 12$ demektir. $k = 8$ iken iki hata aynı büyüklüktedir, $k = 30$ iken yalnızca rastgele kısım kalır.
:::

::: solution exr:pspace-lean
İlk yön, Mathlib'in Doob-Dynkin lemması olan `Measurable.exists_eq_measurable_comp` ile gelir ve hedefin, $\mathbb{R}$ gibi, standart bir Borel uzayı olmasını ister. İkinci yön, ölçülebilir bir $g$ ile $X$'in bileşkesini alır; $X$, `comap_measurable` gereğince $\sigma(X)$'e göre ölçülebilirdir.

```lean
open MeasureTheory

example {Ω : Type*} (X Y : Ω → ℝ)
    (hY : Measurable[MeasurableSpace.comap X inferInstance] Y) :
    ∃ g : ℝ → ℝ, Measurable g ∧ Y = g ∘ X := by
  exact hY.exists_eq_measurable_comp

example {Ω : Type*} (X : Ω → ℝ) {g : ℝ → ℝ} (hg : Measurable g) :
    Measurable[MeasurableSpace.comap X inferInstance] (g ∘ X) := by
  exact hg.comp (comap_measurable X)
```

Mathlib ilk yönü `StronglyMeasurable.exists_eq_measurable_comp` ile, @thm:pspace-doob-dynkin ispatının üç adımına yakın bir tümevarımla ispatlar: sabitler, bir küme üzerinde birleştirilmiş fonksiyonlar ve limitler.
:::

::: hint exr:pspace-intervals
$(a, a + 1]$ aralıkları için iki dağılım fonksiyonunun farkına bakın. Varsayım bu fark hakkında ne söylüyor?
:::

::: hint exr:pspace-cantor-self-similar
İlk $b_1$ atışına koşullayın. Kalan atışlar $C$'nin bir kopyasını oluşturur.
:::

::: hint exr:pspace-decomposition-unique
Önce iki tarafın atomlarını karşılaştırın. Sonra iki tarafı sıfır ölçülü $N \cup N'$ kümesi üzerinde ve tümleyeni üzerinde karşılaştırın.
:::
