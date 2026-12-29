---
title: Çözümler
source: content/F8-model-theory/07-types-saturation/solutions.md
source_hash: "72e44a21"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mtyp-opening
1. $q < \pi$ olan rasyonel $q$'lar için $q < x$ ve $r > \pi$ olan rasyonel $r$'ler için $x < r$ formüllerini alın. Sonlu bir parçanın bir en büyük alt sınırı ve bir en küçük üst sınırı vardır ve aralarında bir rasyonel sayı bulunur. $\pi$ rasyonel olmadığından, her rasyonel $s$ için $s < x$ ve $x < s$ formüllerinden biri kümenin içindedir ve $s$ onu sağlamaz.
2. Örneğin $\{\underline{1} < x, \underline{2} < x, \underline{3} < x\}$, çözümü $4$'tür. $\Pi$'nin tamamının bir çözümü, her doğal sayıdan büyük bir gerçek sayı olurdu; oysa gerçek sayılar Arşimetçidir.
3. Hayır. $\{0 < x, x < 1\}$ sonlu parçasının $\mathbb{Z}$ içinde çözümü yoktur.
:::

::: answer chk:mtyp-types
1. @ex:mtyp-sets-spaces gereğince üç tip vardır: $\operatorname{tp}(a/A)$, $\operatorname{tp}(b/A)$ ve $a$ ile $b$'den farklı bir elemanın $p_A$ tipi.
2. @prop:mtyp-cuts gereğince beş tip vardır: $\operatorname{tp}(0/A)$, $\operatorname{tp}(1/A)$ ve $(\emptyset, \{0, 1\})$, $(\{0\}, \{1\})$ ve $(\{0, 1\}, \emptyset)$ kesimlerinin tipleri. Üç kesimi $-1$, $\frac{1}{2}$ ve $2$ sayıları gerçekler.
3. $(x^3 - 2)$ ideali. $x^3 - 2$ polinomunun rasyonel kökü yoktur, çünkü bir rasyonel kök $\pm 1, \pm 2$'den biri olurdu. Derecesi $3$ olan ve kökü olmayan bir polinom indirgenemezdir, dolayısıyla $x^3 - 2$, $f(\sqrt[3]{2}) = 0$ olan bütün $f$'lerin idealini üretir. $\omega = \frac{1}{2}(-1 + \sqrt{-3})$ olmak üzere öbür kökler $\sqrt[3]{2} \, \omega$ ve $\sqrt[3]{2} \, \omega^2$'nin ideali aynıdır, dolayısıyla @prop:mtyp-prime-ideals gereğince tipleri de aynıdır.
:::

::: answer chk:mtyp-space
1. @thm:mtyp-space teoreminin 1. maddesi gereğince $[\varphi] \subseteq [\psi]$, $[\varphi \wedge \neg \psi] = \emptyset$ demektir. $b$, $\varphi \wedge \neg \psi$'yi sağlıyorsa $\operatorname{tp}(b/A)$ bu kümenin içindedir. Bir $p$ tipi bu kümenin içindeyse $\varphi \wedge \neg \psi \in p$'nin bir çözümü vardır, çünkü $p$ bir kısmi tiptir. Demek ki küme, ancak ve ancak $\mathfrak{M}_A \models \forall x \, (\varphi \to \psi)$ ise boştur.
2. Evet. $\Sigma = \{x \neq a : a \in K\}$ olsun. Her $\operatorname{tp}(a/K)$, $x = a$'yı içerir, dolayısıyla $\Sigma$'yı içeren tek tip $p_{\mathrm{gen}}$'dir. @thm:mtyp-space teoreminin 4. maddesi gereğince $[\Sigma] = \{p_{\mathrm{gen}}\}$ kümesi kapalıdır.
3. @ex:mtyp-sets-spaces gereğince noktalar, $a \in A$ için $\operatorname{tp}(a/A)$ tipleri ve $p_A$'dır. $x = a$ formülü $\operatorname{tp}(a/A)$'yı yalıtır. $a \in A$ için $x \neq a$ formüllerinin tümel evetlemesi, $A = \emptyset$ ise $x = x$, $p_A$'yı yalıtır, çünkü öbür tiplerin her biri bir $x = a$ içerir.
:::

::: answer chk:mtyp-separation
1. Evet. O zaman $p \cap \Delta = p$ olur, dolayısıyla varsayım, $p = q$'nun $p = q$'yu gerektirdiğini söyler. Teorem, her formülün $\Delta$'nın bir üyesine, örneğin kendisine denk olduğunu söyler. Yeni bir şey söylemez.
2. İspatın sonunda, $k = 0$ olduğunda. Bir $\varphi$ formülü, ancak ve ancak $T$'nin hiçbir modelinde $\varphi$'nin çözümü yoksa $T$ modülünde $\bot_\Delta$'ya denktir.
3. $x = 1 + 1$ formülü. Bu formül niceleyicisizdir, dolayısıyla iki niceleyicisiz tip de farklıdır.
:::

::: answer chk:mtyp-saturated
1. Hayır. $A = \mathbb{N}$ kümesi sayılabilirdir ve yeni bir elemanın $p_{\mathbb{N}}$ tipi $\mathbb{N}$ içinde gerçeklenmez.
2. Yeni yapının büyüklüğünün sınırında: $\lvert M'' \rvert \leq \lvert M' \rvert + \lvert \mathcal{L} \rvert + \lvert I \rvert$ ve $\lvert \mathcal{L} \rvert \leq \kappa < 2^\kappa$. Ayrıca büyüklüğü en çok $\kappa$ olan bir $A$ kümesi üzerindeki formülleri saymak için kullanılır: bunların sayısı en çok $\kappa$'dır.
3. Sonlu bir kümenin eleman sayısı $\aleph_0$'dan küçüktür. $\kappa = \aleph_0$ ve $n = 2$ ile @lem:mtyp-one-variable lemmasının 2. maddesini uygulayın.
:::

::: answer chk:mtyp-homogeneous
1. $\mathfrak{M}$ sonsuz bir küme olsun. @thm:qelm-examples gereğince $T_\infty$ teorisinde niceleyici eleme vardır. Demek ki $M$'nin alt kümeleri arasındaki bir dönüşüm, ancak ve ancak $x = y$ formüllerini koruyorsa, yani ancak ve ancak birebirse kısmi elemanterdir. $f \colon A \to M$ birebir, $\lvert A \rvert < \lvert M \rvert$ ve $b \in M$ olsun. $b \in A$ ise $c = f(b)$ olsun. Aksi hâlde $c \notin f(A)$ seçin; $\lvert f(A) \rvert < \lvert M \rvert$ olduğundan böyle bir $c$ vardır. O zaman $f \cup \{(b, c)\}$ birebirdir.
2. Evrensellik yalnızca büyüklüğü en çok $\lvert M \rvert$ olan yapılar için elemanter gömme verir. Daha büyük bir $\mathfrak{N}$'nin $M$ içine hiçbir birebir dönüşümü yoktur.
3. Evet. Uç noktasız yoğun sıralamaların teorisinde niceleyici eleme vardır (@thm:dfn-dlo-qe), dolayısıyla sıralamayı koruyan dönüşümler kısmi elemanterdir. $f$ dönüşümü sıralamayı korur. $\frac{1}{2}$'yi $6$'ya, $3$'ü $8$'e gönderin; iki genişletme de sıralamayı korur.
:::

::: answer chk:mtyp-big-model
1. $U$ kümesi küçük değildir. Özellik 1 onun için geçerli değildir: $\mathbb{U}$, yeni bir elemanın $U$ üzerindeki tipini atlar.
2. @thm:mtyp-automorphisms teoreminin 1. maddesi gereğince $U \setminus A$ kümesi, yani $p_A$'yı gerçekleyen elemanların kümesidir.
3. Bir adım dönüşümü, tanım kümesi $M_\beta$'yı içerecek biçimde ileri, sonraki adım ise görüntüsü $M_{\beta + 1}$'i içerecek biçimde geri genişletir. İkinci adım $\mathfrak{M}_{\beta + 2}$ hedef yapısını gerektirir.
:::

::: answer chk:mtyp-examples
1. $\mathbb{F}_p(t)$'nin cebirsel kapanışının aşkınlık tabanı $\{t\}$'dir; bu sonludur, dolayısıyla @prop:mtyp-acf-saturated gereğince doygun değildir. $\mathbb{F}_p(t_1, t_2, \dots)$'nin cebirsel kapanışının sonsuz bir $\{t_1, t_2, \dots\}$ tabanı vardır, dolayısıyla doygundur.
2. $\mathbb{N}$ üzerinde $\{n < x : n \in \mathbb{N}\}$ kümesi. Her sonlu parçanın bir çözümü vardır ve hiçbir gerçek sayı bütün doğal sayılardan büyük değildir.
3. $\varepsilon^2$ sayısı. $x < 1$ formülü $0^+$ içindedir, dolayısıyla $0 < \varepsilon < 1$ ve $\varepsilon^2 - \varepsilon^3 = \varepsilon^2 (1 - \varepsilon) > 0$ olur.
:::

::: answer chk:mtyp-back-and-forth
1. $x = (0, 3)$ ve $y = (0, 5)$ olsun. O zaman $S^k(x) = S^l(y)$ ancak ve ancak $k = l + 2$ ise, $S^k(x) < S^l(y)$ de ancak ve ancak $k < l + 2$ ise doğrudur; örneğin $y = S^2(x)$ tipin içindedir. $(0, 3)$ ve $(1, 2)$ için tip, bütün $k, l$ için $S^k(x) < S^l(y)$ der. İkinci kopyanın her elemanının, örneğin $d = (1, 7)$'nin, $(0, 3)$ üzerindeki niceleyicisiz tipi aynıdır.
2. $\mathbb{Z} + \mathbb{Z}$ değildir, çünkü $\{0, 1\}$'in uç noktaları vardır (@thm:mtyp-discrete-orders teoreminin 3. maddesi). $\mathbb{R} \times \mathbb{Z}$ öyledir, çünkü $\mathbb{R}$ yoğun ve uç noktasızdır.
3. $\exists z \, (x < z \wedge z < y)$ formülü niceleyicisiz bir formüle denk değildir. $\{<\}$ dilinde $x, y$ değişkenlerinde niceleyicisiz bir formül $x < y$, $y < x$ ve $x = y$'nin bir Boole bileşimidir. $(0, 1)$ ve $(0, 2)$ ikilileri böyle formüllerin aynılarını sağlar, ama yalnızca ikincisi bu formülü sağlar.
:::

## Alıştırmalar

::: solution exr:mtyp-empty-types
*Sonsuz bir küme.* $A = \emptyset$ ile @ex:mtyp-sets-spaces gereğince $S_1(\emptyset)$ kümesi bir tek $p_\emptyset$ tipinden oluşur. Demek ki bütün elemanların tipi aynıdır.

*Rasyonel doğru.* $A = \emptyset$ ile @prop:mtyp-cuts gereğince $\emptyset$ üzerindeki tipler, $\emptyset$'nin kesimlerinin $p_{L, U}$ tipleridir. Tek kesim $(\emptyset, \emptyset)$'dir, dolayısıyla tam olarak bir tip vardır.
:::

::: solution exr:mtyp-naturals
Sonlu bir parça sonlu sayıda $n$'den söz eder ve onu $n_0 + 1$ sağlar; burada $n_0$ bunların en büyüğüdür, hiç yoksa $0$'dır. Demek ki küme $\mathbb{N}$ üzerinde bir kısmi tiptir. Bir $m \in \mathbb{N}$ elemanı $m < x$ formülünü sağlamaz, dolayısıyla $\mathbb{N}$ tipi atlar.
:::

::: solution exr:mtyp-successor
$k \geq 0$ için $\operatorname{tp}(k/\{0\})$ tipi $x = S^k(0)$'ı, $k < 0$ için ise $S^{-k}(x) = 0$'ı içerir. Bu tiplerin hepsi farklıdır, çünkü $k \neq l$ için $\mathbb{Z} \models S^k(0) \neq S^l(0)$ olur. Tam olarak bir tip daha olduğunu gösteririz.

$\Sigma(x)$, $k \geq 0$ için $x \neq S^k(0)$ ve $S^k(x) \neq 0$ formüllerinin kümesi olsun. Sonlu bir parçanın bir çözümü vardır: büyük bir pozitif tam sayı. Dolayısıyla $\Sigma$, $\{0\}$ üzerinde bir tam tipin içindedir. Hiçbir $x = S^k(0)$ formülünü ve hiçbir $S^k(x) = 0$ formülünü içermeyen bir tip, tam olduğundan, $\Sigma$'yı içerir. Demek ki geriye $p, q \supseteq \Sigma$ olan iki tipin eşit olduğunu göstermek kalır.

@prop:mtyp-realize önermesinin 2. maddesi gereğince bir $\mathfrak{N} \succcurlyeq (\mathbb{Z}, S)$, $p$'yi $b$ ile ve $q$'yu $c$ ile gerçekler. $\forall y \, \exists x \, S(x) = y$, $\forall x \, \forall y \, (S(x) = S(y) \to x = y)$ ve $m \geq 1$ için $\forall x \, S^m(x) \neq x$ cümleleri $\mathbb{Z}$ içinde, dolayısıyla $\mathfrak{N}$ içinde de doğrudur. Demek ki $S$, $N$'den $N$'ye birebir ve örten bir dönüşümdür ve $N$, her birinde $k \neq l$ için $S^k(e) \neq S^l(e)$ olan $\{S^k(e) : k \in \mathbb{Z}\}$ zincirlerinin ayrık birleşimidir. $b, c$, $\Sigma$'yı sağladığından $0$'ın zincirinde değildir.

$\sigma \colon N \to N$'yi şöyle tanımlayın. Bir $m \in \mathbb{Z}$ için $c = S^m(b)$ ise $b$'nin zinciri üzerinde $\sigma(S^k(b)) = S^{k + m}(b)$ olsun. Aksi hâlde iki zincir üzerinde $\sigma(S^k(b)) = S^k(c)$ ve $\sigma(S^k(c)) = S^k(b)$ olsun. $\sigma$ başka her yerde birim dönüşüm olsun. O zaman $\sigma$, $\sigma(S(y)) = S(\sigma(y))$ olan birebir ve örten bir dönüşümdür, dolayısıyla $\mathfrak{N}$'nin bir otomorfizmasıdır. $0$'ı sabit bırakır ve $b$'yi $c$'ye götürür. Bir otomorfizma, sabit bıraktığı noktalar üzerindeki formülleri korur, dolayısıyla $p = \operatorname{tp}(b/\{0\}) = \operatorname{tp}(c/\{0\}) = q$ olur.
:::

::: solution exr:mtyp-finite
$M = \{m_1, \dots, m_r\}$, $A \subseteq M$ ve $p \in S_1(A)$ olsun. Hiçbir $m_i$'nin $p$'yi gerçeklemediğini varsayalım. $\mathfrak{M} \models \neg \varphi_i(m_i)$ olan $\varphi_i \in p$ seçin. O zaman $\varphi_1 \wedge \dots \wedge \varphi_r$, $p$'nin sonlu bir parçasının tümel evetlemesidir ve $M$ içinde çözümü yoktur. Bu, kısmi tip tanımıyla çelişir. Demek ki her $A \subseteq M$ üzerindeki her tip gerçeklenir ve @def:mtyp-saturated tanımının iki koşulu da sağlanır.
:::

::: solution exr:mtyp-finite-parameters
$A = \{a_1 < \dots < a_k\}$ ve $p \in S_1(A)$ olsun. @prop:mtyp-cuts gereğince ya bir $i$ için $p = \operatorname{tp}(a_i/A)$ ya da $A$'nın bir $(L, U)$ kesimi için $p = p_{L, U}$ olur. Birinci durumda $a_i$, $p$'yi gerçekler. İkinci durumda $\Sigma_{L, U}$'yu sağlayan bir $c \in \mathbb{Q}$ buluruz. $L$ ve $U$ boş değilse, yoğunluk gereğince, $\max L$ ile $\min U$ arasında bir $c$ alın. $L = \emptyset \neq U$ ise $c < a_1$, $U = \emptyset \neq L$ ise $c > a_k$ alın; uç nokta olmadığından bunlar vardır. $A = \emptyset$ ise herhangi bir $c$ alın. O zaman $\operatorname{tp}(c/A)$, $\Sigma_{L, U}$'yu içeren bir tam tiptir, dolayısıyla @prop:mtyp-cuts gereğince $p_{L, U}$'dur.
:::

::: solution exr:mtyp-count-cuts
@prop:mtyp-cuts gereğince $S_1(\mathbb{Q})$'nun elemanları, $\aleph_0$ tane $\operatorname{tp}(q/\mathbb{Q})$ tipi ve her $(L, U)$ kesimi için bir tiptir ve bunların hepsi farklıdır. Bir kesimi $L \subseteq \mathbb{Q}$ belirler, dolayısıyla en çok $2^{\aleph_0}$ kesim vardır. Demek ki $\lvert S_1(\mathbb{Q}) \rvert \leq \aleph_0 + 2^{\aleph_0} = 2^{\aleph_0}$ olur (@prop:crd-max).

Her $r$ gerçek sayısı için $L_r = \{q \in \mathbb{Q} : q < r\}$ ve $U_r = \mathbb{Q} \setminus L_r$ olsun. Bu bir kesimdir. $r < s$ ise aralarında bir rasyonel sayı vardır, bu sayı $L_s$ içindedir ve $L_r$ içinde değildir. Demek ki $r \mapsto (L_r, U_r)$ birebirdir ve en az $\lvert \mathbb{R} \rvert = 2^{\aleph_0}$ kesim vardır (@prop:crd-continuum). Demek ki $\lvert S_1(\mathbb{Q}) \rvert = 2^{\aleph_0}$ olur.
:::

::: solution exr:mtyp-closed-set
@prop:mtyp-cuts gereğince $0^+$, $\Sigma_0$'ı içeren tek tiptir. Demek ki $\{0^+\} = [\Sigma_0]$ olur ve bu küme @thm:mtyp-space teoreminin 4. maddesi gereğince kapalıdır. Açık değildir: @ex:mtyp-space-examples, $\varphi \in 0^+$ olan her $[\varphi]$'nin, bir rasyonel sayının $\mathbb{Q}$ üzerindeki, $0^+$'dan farklı olan tipini içerdiğini gösterir.

Gerçeklenen her $\operatorname{tp}(q/\mathbb{Q})$ tipini $x = q$ yalıtır. Demek ki gerçeklenen tiplerin $D$ kümesi açık kümelerin bir birleşimidir ve açıktır. $O \neq \emptyset$ açık olsun. Boş olmayan bir $[\varphi]$ temel kümesini içerir. Bir $p \in [\varphi]$ tipi bir kısmi tiptir, dolayısıyla $\varphi$'nin bir $q \in \mathbb{Q}$ çözümü vardır. O zaman $\operatorname{tp}(q/\mathbb{Q}) \in [\varphi] \subseteq O$ olur. Demek ki $O$, $D$ ile kesişir ve $D$ yoğundur.
:::

::: solution exr:mtyp-one-point
@chk:mtyp-space içindeki birinci sorunun cevabını kullanırız: $[\varphi] \subseteq [\psi]$, ancak ve ancak $\mathfrak{M}_A \models \forall x \, (\varphi \to \psi)$ ise geçerlidir.

$[\varphi] = \{p\}$ ve $\psi$ bir formül olsun. $\psi \in p$ ise $[\varphi] \subseteq [\psi]$ olur, dolayısıyla $\forall x \, (\varphi \to \psi)$ doğrudur. $\psi \notin p$ ise $\neg \psi \in p$ olur ve aynı biçimde $\forall x \, (\varphi \to \neg \psi)$ doğrudur.

Tersine, $p, q \in [\varphi]$ ve $\psi$ bir formül olsun. $\forall x \, (\varphi \to \psi)$ doğruysa $[\varphi] \subseteq [\psi]$, dolayısıyla $\psi \in p$ ve $\psi \in q$ olur. Aksi hâlde $\forall x \, (\varphi \to \neg \psi)$ doğrudur ve $\neg \psi$ ikisinin de içindedir. Demek ki $p$ ile $q$ aynı formülleri içerir ve $p = q$ olur. $[\varphi] \neq \emptyset$ ile birlikte bu, $[\varphi]$ kümesinin tam olarak bir noktası olduğunu verir.
:::

::: solution exr:mtyp-constants
$A \subseteq M$, $\lvert A \rvert < \kappa$ ve $p$, $\mathfrak{M}_B$ içinde $A$ üzerinde bir tam tip olsun. Formülleri, parametreleri $A$'dan olan $\mathcal{L}(B)$-formülleri, yani parametreleri $A \cup B$'den olan $\mathcal{L}$-formülleridir. Her sonlu parçanın $M$ içinde bir çözümü vardır ve $p$, $A \cup B$ üzerinde tamdır. Demek ki $\mathfrak{M}$ içinde $p \in S_1(A \cup B)$ olur. $\kappa$ sonsuz olduğundan @prop:crd-max gereğince $\lvert A \cup B \rvert < \kappa$ olur. Demek ki $\mathfrak{M}$, $p$'yi gerçekler.

$(\mathbb{Q}, <)_{\mathbb{Q}}$ yapısının $\aleph_0$ elemanı vardır. $A = \emptyset$ üzerinde, her $q$ sabiti için $q < x$ diyen, @ex:mtyp-dlo-types örneğindeki $+\infty$ tipi vardır. Hiçbir rasyonel sayı onu gerçeklemez, dolayısıyla yapı doygun değildir.
:::

::: solution exr:mtyp-vector-space
@ex:mtyp-sets-spaces gereğince $A$ üzerindeki tipler, gerçeklenen, $\langle A \rangle$'nın elemanlarının tipleri ve ancak ve ancak $\langle A \rangle \neq V$ ise gerçeklenen $q_A$ tipidir. Demek ki $V$, ancak ve ancak $\lvert A \rvert < \lvert V \rvert$ olan her $A \subseteq V$ için $\langle A \rangle \neq V$ ise doygundur.

$\dim V = \lvert V \rvert$ ve $\lvert A \rvert < \lvert V \rvert$ olsun. $\langle A \rangle$ gereninin $A$ içinde bir tabanı vardır, dolayısıyla $\dim \langle A \rangle \leq \lvert A \rvert < \dim V$ ve $\langle A \rangle \neq V$ olur. Demek ki $V$ doygundur. $\dim V < \lvert V \rvert$ olsun. $V$'nin bir $A$ tabanı için $\lvert A \rvert < \lvert V \rvert$ ve $\langle A \rangle = V$ olur, dolayısıyla $V$, $q_A$'yı atlar ve doygun değildir.

$K$ sonlu ve $V$ sonsuzsa $\dim V$ sonsuzdur, çünkü sonlu $d$ boyutlu bir uzayın $\lvert K \rvert^d$ elemanı vardır. Demek ki $\lvert V \rvert = \max(\lvert K \rvert, \dim V) = \dim V$ olur ve $V$ doygundur.
:::

::: solution exr:mtyp-ordered-field
$\Sigma(x) = \{0 < x\} \cup \{\underline{n} \cdot x < 1 : n \geq 1\}$ olsun; bu, parametresiz bir formül kümesidir. Sonlu bir parça yalnızca $n \leq N$'lerden söz eder. $c = 1/(2N)$ elemanı onu sağlar, çünkü $0 < c$ ve $n c \leq \frac{1}{2} < 1$ olur. Demek ki $\Sigma$, $\emptyset$ üzerinde bir kısmi tiptir ve @lem:mtyp-one-variable lemmasının 2. maddesi gereğince bir $\varepsilon$ onu gerçekler. O zaman $n \varepsilon < 1$, dolayısıyla her $n \geq 1$ için $\varepsilon < 1/n$ olur.
:::

::: solution exr:mtyp-restriction
*$\pi$ tanımlıdır.* $\pi(p)$'nin her sonlu parçası $p$'nin sonlu bir parçasıdır, dolayısıyla bir çözümü vardır ve bir çözümün ilk $n$ koordinatı onu çözer. Bir $\varphi(x_1, \dots, x_n)$ formülü için $\varphi, \neg \varphi$'den biri $p$ içinde, dolayısıyla $\pi(p)$ içindedir. Demek ki $\pi(p) \in S_n(A)$ olur.

*Sürekli.* Bir $\varphi(x_1, \dots, x_n)$ formülü için $\pi^{-1}([\varphi]) = \{p : \varphi \in p\}$ olur; bu, $\varphi$'nin $S_{n+1}(A)$ içindeki temel kümesidir.

*Bir temel kümenin görüntüsü.* $\varphi(x_1, \dots, x_{n+1})$ bir formül olsun. $\varphi \in p$ ise $\exists x_{n+1} \, \varphi \in p$ olur, çünkü $\varphi \wedge \neg \exists x_{n+1} \, \varphi$'nin çözümü yoktur. Demek ki $\pi(p) \in [\exists x_{n+1} \, \varphi]$ olur. Tersine, $r \in S_n(A)$, $\exists x_{n+1} \, \varphi$'yi içersin. $r \cup \{\varphi\}$ kümesi $n + 1$ değişkenli bir kısmi tiptir. Sonlu bir parça, $\psi \in r$ olan bir $\{\psi, \varphi\}$'den çıkar. $\psi \wedge \exists x_{n+1} \, \varphi$ formülü $r$ içindedir, dolayısıyla bir $b$ çözümü vardır ve bir $c$, $\varphi(b, c)$'yi verir. O zaman $(b, c)$ sonlu parçayı çözer. @prop:mtyp-realize önermesinden sonra gösterildiği gibi bir $q \supseteq r \cup \{\varphi\}$ tam tipi vardır. O zaman $\pi(q) \supseteq r$ olur ve $\pi(q) \supseteq r$ olan iki tam tip eşittir: $\pi(q) \setminus r$ içindeki bir formülün değillemesi $r \subseteq \pi(q)$ içinde olurdu. Demek ki $q \in [\varphi]$ ile $r = \pi(q)$ olur.

*Örten ve açık.* $\varphi$, $x_{n+1} = x_{n+1}$ formülü olmak üzere $S_{n+1}(A)$'nın görüntüsü $[\exists x_{n+1} \, \varphi] = S_n(A)$'dır. Her açık küme temel kümelerin bir birleşimidir ve $\pi$ onu, temel kümeler olan görüntülerinin birleşimine götürür.
:::

::: solution exr:mtyp-algebraic-numbers
*Homojen.* $\overline{\mathbb{Q}}$ cismi sayılabilirdir (Kısım 7.8), dolayısıyla tanım kümesi sonlu bir $A = \{a_1, \dots, a_m\}$ olan $f$ kısmi elemanter dönüşümlerini genişletmemiz gerekir. $g \in \mathbb{Q}[y_1, \dots, y_m]$ için $g(a) = 0$ formülü, ortak bir paydayla çarptıktan sonra, parametresiz bir formüle dönüşür, dolayısıyla $g(a) = 0$, ancak ve ancak $g(f(a)) = 0$ ise geçerlidir. Demek ki $g(a) \mapsto g(f(a))$, $\mathbb{Q}[a]$'dan $\mathbb{Q}[f(a)]$ üzerine iyi tanımlı bir halka izomorfizmasıdır. Kesirler cisimlerine, $\mathbb{Q}(a) \to \mathbb{Q}(f(a))$ olarak genişler (@thm:idom-fraction-field). $L = C = \overline{\mathbb{Q}}$ ile @thm:aclo-uniqueness gereğince bir $\tau \colon \overline{\mathbb{Q}} \to \overline{\mathbb{Q}}$ homomorfizmasına genişler ve $\overline{\mathbb{Q}}$, $\mathbb{Q}(f(a))$ üzerinde cebirsel olduğundan $\tau$ bir izomorfizmadır. $b \in \overline{\mathbb{Q}}$ için $c = \tau(b)$ olsun. $f \cup \{(b, c)\}$ dönüşümü $\tau$ otomorfizmasının bir kısıtlamasıdır, dolayısıyla kısmi elemanterdir.

*Doygun değil.* Bu, @prop:mtyp-acf-saturated önermesinin $B = \emptyset$ durumudur. Doğrudan: $\{g(x) \neq 0 : g \in \mathbb{Z}[x], g \neq 0\}$ kümesi $\emptyset$ üzerinde bir kısmi tiptir, çünkü sıfırdan farklı sonlu sayıda polinomun sonlu sayıda kökü vardır. $\overline{\mathbb{Q}}$'nun her elemanı cebirseldir, dolayısıyla hiçbiri onu gerçeklemez.
:::

::: solution exr:mtyp-dense-aleph-one
$A \subseteq M$ sayılabilir olsun. $\{a < x : a \in A\}$ kümesi $A$ üzerinde bir kısmi tiptir: $M$'nin son elemanı olmadığından sonlu bir parçanın, en büyük parametresinin üstünde bir çözümü vardır. $\kappa = \aleph_1$ ile @lem:mtyp-one-variable lemmasının 2. maddesi gereğince bir eleman onu gerçekler ve bu eleman $A$'nın bir üst sınırıdır.

$A, B$ sayılabilir ve bütün $a \in A$ ve $b \in B$ için $a < b$ olsun. $B = \emptyset$ ise birinci kısmı kullanın. $A = \emptyset$ ise birinci kısmı ters çevrilmiş sıralama için kullanın. Aksi hâlde $\Sigma = \{a < x : a \in A\} \cup \{x < b : b \in B\}$ olsun. Sonlu bir parçanın bir en büyük $a_0$ alt sınırı ve bir en küçük $b_0$ üst sınırı vardır ve $a_0 < b_0$ olur. Yoğunluk aralarında bir eleman verir ve bu eleman sonlu parçayı çözer; sınır türlerinden biri eksikse uç nokta olmadığını kullanın. Demek ki $\Sigma$, sayılabilir $A \cup B$ kümesi üzerinde bir kısmi tiptir ve bir eleman onu gerçekler.
:::

::: solution exr:mtyp-definable-size
$\lambda = \lvert M \rvert$ olsun. @prop:crd-max gereğince $\lvert X \rvert \leq \lvert M^n \rvert = \lambda$ olur. $\lvert X \rvert < \lambda$ olduğunu varsayalım ve $X$, $M$ içindeki bir $e$ sıralısıyla $\varphi(x, e)$ tarafından tanımlansın. Şöyle olsun:
$$ \Sigma(x) = \{\varphi(x, e)\} \cup \{x \neq a : a \in X\} , $$
burada $x \neq a$, $x_1 \neq a_1 \vee \dots \vee x_n \neq a_n$ yerine yazılmıştır. Sonlu bir parça, sonsuz $X$ kümesinin sonlu sayıda noktasını dışlar, dolayısıyla bir çözümü vardır. Parametreler $e$ ve $X$'in üyelerinin koordinatlarıdır. $X$ sonsuz olduğundan bunlar büyüklüğü en çok $\lvert X \rvert < \lambda$ olan bir küme oluşturur. Model doygundur, dolayısıyla $\lambda$-doygundur ve @lem:mtyp-one-variable lemmasının 2. maddesi $\Sigma$'yı gerçekleyen bir $c$ verir. O zaman $c \in X$ ve her $a \in X$ için $c \neq a$ olur; bu bir çelişkidir.
:::

::: solution exr:mtyp-prime-cones
$p \in S_n(R)$ için $P_p = \{f \in R[x] : (f(x) \geq 0) \in p\}$ olsun.

*$P_p$ bir asal konidir.* $b$, $R$'nin bir $S$ elemanter genişlemesinde $p$'yi gerçeklesin. O zaman $P_p = \{f : f(b) \geq 0\}$ olur. $S$'nin sıralaması $P_p + P_p \subseteq P_p$, $P_p P_p \subseteq P_p$, $P_p \cup (-P_p) = R[x]$, $f^2 \in P_p$ ve $-1 \notin P_p$'yi verir. $P_p \cap (-P_p) = \{f : f(b) = 0\}$ kümesi, $S$ cismi içine $f \mapsto f(b)$ homomorfizmasının çekirdeğidir, dolayısıyla bir asal idealdir. $c \in R$ için $c \geq 0$ cümlesi, ancak ve ancak $R$ içinde doğruysa $p$ içindedir, dolayısıyla $P_p \cap R = R_{\geq 0}$ olur.

*Birebir.* $R$ üzerinde $x$ değişkenlerindeki bir atomik formül, bütün terimleri bir yana geçirdikten sonra, bir $f \in R[x]$ için $f(x) = 0$ ya da $f(x) > 0$ der. Burada $f(x) = 0$, ancak ve ancak $f \in P_p \cap (-P_p)$ ise $p$ içindedir; $f(x) > 0$ da ancak ve ancak $f \notin -P_p$ ise $p$ içindedir. @thm:rcfm-tarski gereğince $R$ üzerindeki her formül $R$ içinde, $R$ üzerinde niceleyicisiz bir formüle denktir. Demek ki $P_p$, $p$'nin her formülüne karar verir ve $P_p = P_q$ ise $p = q$ olur.

*Örten.* $P$, $P \cap R = R_{\geq 0}$ olan bir asal koni ve $\mathfrak{p} = P \cap (-P)$ olsun. $D = R[x]/\mathfrak{p}$ tamlık bölgesinde $\bar{f} \geq 0$, $f \in P$ anlamına gelsin. Bu, $f$'ye bağlı değildir: $f \in P$ ve $g - f \in \mathfrak{p} \subseteq P$ ise $g \in P + P \subseteq P$ olur. $f \in P$ olan pozitif $\bar{f} \neq 0$ elemanları $\cdot$ altında kapalıdır, çünkü $\mathfrak{p}$ asaldır. $+$ altında da kapalıdır: $f, g \in P$ ve $f + g \in \mathfrak{p}$ ise $-f = g - (f + g) \in P$, dolayısıyla $f \in \mathfrak{p}$ olur. Her $\bar{f}$ pozitif, $0$ ya da negatiftir ve bunlardan tam olarak biri geçerlidir. Demek ki $D$ bir sıralı tamlık bölgesidir. $F$ kesirler cismi üzerinde (@thm:idom-fraction-field) $u / v > 0$, $u v > 0$ anlamına gelsin. @ex:rcfm-infinite örneğindeki gibi bu, $u$ ve $v$'ye bağlı değildir ve $F$'yi sıralar. $c \in R$ için $c \in \mathfrak{p}$ olması $c \geq 0$ ve $-c \geq 0$, dolayısıyla $c = 0$ verir. Demek ki $R$, $F$ içindedir ve $P \cap R = R_{\geq 0}$ olduğundan $R$'nin sıralaması $F$'nin sıralamasının kısıtlamasıdır.

$S$, $F$'nin bir gerçek kapanışı olsun (@thm:rcfm-real-closure). O zaman $R \subseteq S$ gerçek kapalıdır, dolayısıyla @cor:rcfm-decidable sonucunun 2. maddesi gereğince $R \preccurlyeq S$ olur. $b = (\bar{x}_1, \dots, \bar{x}_n) \in S^n$ ve $p = \operatorname{tp}(b/R)$ olsun; bu, @rem:mtyp-extension-types gereğince $S_n(R)$ içinde bir tiptir. O zaman $f(b) = \bar{f}$ olur, dolayısıyla $f(b) \geq 0$, ancak ve ancak $f \in P$ ise geçerlidir. Demek ki $P_p = P$ olur.
:::

::: solution exr:mtyp-svenonius
1. Teoremin geçerli olmadığını varsayalım. $\Phi$, $x = (x_1, \dots, x_k)$ değişkenlerindeki bütün $\mathcal{L}$-formüllerinin kümesi ve $\Gamma = T' \cup \{\neg \forall x \, (R(x) \leftrightarrow \varphi(x)) : \varphi \in \Phi\}$ olsun. $\Gamma$'nın sonlu bir parçasında sonlu sayıda $\varphi_1, \dots, \varphi_m$ geçer. Teorem bunlar için geçerli olmadığından, $T'$'nün en az bir modelinde hiçbir $\varphi_i$, $R$'yi tanımlamaz ve bu model sonlu parçanın bir modelidir. Kompaktlık gereğince $\Gamma$'nın bir $\mathfrak{M}'$ modeli vardır. Onun $T''$ teorisi tamdır ve $T'$'nü içerir, dolayısıyla $T''$'nün her modeli varsayımdaki özelliği taşır. $T''$'nün hiçbir modelinde bir $\mathcal{L}$-formülü $R$'yi tanımlamaz.

2. $\mathfrak{N}'$ $\kappa$-doygun bir $\mathcal{L}'$-yapısı, $A \subseteq N$, $\lvert A \rvert < \kappa$ ve $p$, $\mathfrak{N}$ indirgemesinde $A$ üzerinde bir tam tip olsun. $p$'nin formülleri $\mathcal{L}'(A)$-formülleridir ve her sonlu parçanın bir çözümü vardır. Demek ki $p$, $\mathfrak{N}'$ içinde bir kısmi tiptir ve @lem:mtyp-one-variable lemmasının 2. maddesi gereğince bir eleman onu gerçekler. Demek ki $\mathfrak{N}$ $\kappa$-doygundur.

3. $\kappa \geq \lvert \mathcal{L}' \rvert$ olsun. @thm:mtyp-big-model ispatındaki gibi, $\mathfrak{U}' \succcurlyeq \mathfrak{M}'$'nü, $\mathfrak{M}'_{\alpha + 1}$'in $\lvert M_\alpha \rvert^+$-doygun olduğu bir $(\mathfrak{M}'_\alpha)_{\alpha < \kappa^+}$ zincirinin birleşimi olarak kurun. $\mathcal{L}$-indirgemeleri, her $\mathcal{L}$-formülü bir $\mathcal{L}'$-formülü olduğundan, birleşimi $\mathfrak{U}'|_{\mathcal{L}}$ olan bir elemanter zincir oluşturur. Adım 2 gereğince $\mathfrak{M}'_{\alpha + 1}$'in indirgemesi $\lvert M_\alpha \rvert^+$-doygundur. Özellik 2'nin ispatı yalnızca bu olguları kullanır, dolayısıyla indirgemelere uygulanır. $\mathfrak{U}'|_{\mathcal{L}}$'nin, tanım kümesinin büyüklüğü en çok $\kappa$ olan her kısmi elemanter dönüşümü $\mathfrak{U}'|_{\mathcal{L}}$'nin bir otomorfizmasına genişler.

4. $\emptyset$ üzerindeki $\mathcal{L}$-tipi aynı olan ve $R(a)$ ile $\neg R(b)$'yi sağlayan hiçbir $a, b \in U^k$ olmadığını varsayalım. $R(a)$ olan her $a$ için $\operatorname{tp}_{\mathcal{L}}(a) \cup \{\neg R(x)\}$ kümesi $\mathfrak{U}'$ içinde gerçeklenmez. Bu $\mathfrak{U}'$ $\kappa^+$-doygundur, dolayısıyla @lem:mtyp-one-variable lemmasının 2. maddesi gereğince küme bir kısmi tip değildir. Demek ki bir $\theta_a \in \operatorname{tp}_{\mathcal{L}}(a)$ için $\mathfrak{U}' \models \forall x \, (\theta_a \to R(x))$ olur. $\{R(x)\} \cup \{\neg \theta_a : \mathfrak{U}' \models R(a)\}$ kümesi de gerçeklenmez: onu gerçekleyen bir $c$ için $R(c)$ ve $\neg \theta_c(c)$ olurdu. Demek ki bir kısmi tip değildir ve bazı $a_1, \dots, a_m$ için $\mathfrak{U}' \models \forall x \, (R(x) \to \theta_{a_1} \vee \dots \vee \theta_{a_m})$ olur. O zaman $\theta_{a_1} \vee \dots \vee \theta_{a_m}$, $\mathfrak{U}' \models T''$ içinde $R$'yi tanımlar; bu, adım 1 ile çelişir.

Demek ki böyle $a$ ve $b$ vardır. $a \mapsto b$ dönüşümü $\mathfrak{U}'|_{\mathcal{L}}$ içinde, tanım kümesi sonlu olan bir kısmi elemanter dönüşümdür ve adım 3 gereğince $\mathfrak{U}'|_{\mathcal{L}}$'nin bir $\sigma$ otomorfizmasına genişler. Varsayım gereğince $\sigma$, $R$'yi kendisi üzerine götürür, dolayısıyla $R(a)$, $R(b)$'yi verir; bu bir çelişkidir.
:::

::: solution exr:mtyp-lean
Kompaktlık gereğince `p`'nin bir `N` modeli vardır. `N`'nin, sabitler eklenmiş dildeki tam teorisi, `p`'yi içeren bir tam tiptir ve Mathlib, `T`'nin onu gerçekleyen bir modelini verir. İspat, test makinemizde Lean ve Mathlib ile kontrol edildi.

```lean
import Mathlib.ModelTheory.Types

open FirstOrder FirstOrder.Language

universe u v w

theorem F8.mtyp_realize {L : Language.{u, v}} (T : L.Theory) {α : Type w}
    (p : L[[α]].Theory) (hT : (L.lhomWithConstants α).onTheory T ⊆ p)
    (hp : p.IsFinitelySatisfiable) :
    ∃ q : T.CompleteType α, p ⊆ (q : L[[α]].Theory) ∧
      ∃ M : Theory.ModelType.{u, v, max u v w} T, q ∈ T.realizedTypes M α := by
  have hs : p.IsSatisfiable := Theory.isSatisfiable_iff_isFinitelySatisfiable.2 hp
  let N := hs.some
  let q : T.CompleteType α :=
    ⟨L[[α]].completeTheory N,
      fun φ hφ => Theory.realize_sentence_of_mem p (hT hφ),
      completeTheory.isMaximal _ N⟩
  exact ⟨q, fun φ hφ => Theory.realize_sentence_of_mem p hφ,
    Theory.exists_modelType_is_realized_in T q⟩
```
:::
