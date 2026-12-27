---
title: Birleşime kapalı aileler
source: content/D7-extremal-combinatorics/07-sunflowers/08-sunf-union-closed.md
source_hash: "356b6a5d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sanı

::: definition def:sunf-union-closed (Birleşime kapalı aile)
Bütün $A, B \in \mathcal{F}$ için $A \cup B \in \mathcal{F}$ ise $\mathcal{F}$ ailesine **birleşime kapalı aile** (union-closed family) denir. Bir $i$ noktasının sonlu ve boş olmayan bir $\mathcal{F}$ ailesindeki *sıklığı*, $\mathcal{F}$'nin üyeleri içinde $i$'yi içerenlerin payıdır.
:::

$\mathcal{P}([n])$ kuvvet kümesi birleşime kapalıdır ve her noktanın sıklığı $\frac 12$'dir. $\emptyset$, $\{1\}$, $\{1, 2\}$ ailesi de birleşime kapalıdır. Orada 1 noktasının sıklığı $\frac 23$, 2 noktasının sıklığı $\frac 13$'tür. Kümelerden oluşan her sonlu liste birleşime kapalı bir aile üretir: listedeki kümelerin bir ya da daha fazlasının bütün birleşimlerini alın. @fig:sunf-union-closed bir örnek gösteriyor.

::: figure fig:sunf-union-closed {fig=d7-sunf-union-closed width=1}
$\emptyset$ ile $12$, $23$ ve $34$ kümelerinin bütün birleşimlerinden oluşan aile. Yedi üyesi vardır. Bir kümeden yukarıya, bir sonraki daha büyük kümelere birer çizgi gider. Sağdaki sayılar sıklıklardır: 2 ve 3 noktaları yedi üyenin beşinde bulunur.
:::

::: remark rem:sunf-frankl (Frankl'ın sanısı)
Şu önermeye **birleşime kapalı kümeler sanısı** (union-closed sets conjecture) denir: boş olmayan en az bir üyesi olan her sonlu birleşime kapalı ailede bir noktanın sıklığı en az $\frac 12$'dir. P. Frankl bunu 1979'da sordu ve soru çözülmemiştir. Kuvvet kümeleri, $\frac 12$'nin mümkün olan en iyi değer olacağını gösterir. $\{\emptyset\}$ ailesi dışarıda bırakılmalıdır, çünkü hiç noktası yoktur.
:::

Sanının birçok özel aile için doğru olduğu bilinmektedir [@bruhnschaudt2015]. Bir üyenin bir ya da iki noktası varsa, bu noktalardan birinin sıklığı en az $\frac 12$'dir (@exr:sunf-small-member). Ama genel aileler için kırk yılı aşkın bir süre boyunca hiçbir sabit sınır bilinmiyordu. Kasım 2022'de J. Gilmer ilk sabit sınırı $0.01$ sabitiyle ispatladı [@gilmer2022]. Fikri kısadır. İki bağımsız rastgele üye $A$ ve $B$ alın. Her noktanın sıklığı küçükse, $A \cup B$ birleşiminin entropisi $A$'nınkinden fazladır. Ama $A \cup B$ aynı ailenin rastgele bir üyesidir ve mümkün olan en büyük entropi düzgün dağılımlı rastgele bir üyeninkidir.

Birkaç gün içinde birkaç yazar bu argümanın verdiği en iyi sabiti buldu [@chaselovett2022; @alweisshuang2024]. Bu sabit şudur:
$$ \psi = \frac{3 - \sqrt 5}{2} = 0.38196\ldots $$ {#eq:sunf-psi}

## Tek değişkenli bir eşitsizlik

$\varphi = \frac{1 + \sqrt 5}{2} = 1.618\ldots$ altın oran ve $\lambda = \frac 1\varphi = \varphi - 1 = 0.618\ldots$ olsun. $\varphi^2 = \varphi + 1$ eşitliğinden şunu elde ederiz:
$$ \psi = 2 - \varphi = 1 - \lambda = \lambda^2 . $$ {#eq:sunf-golden}

Bir nokta, diğer bütün noktalardan bağımsız olarak, $x$ olasılıkla $A$'da yoksa, $x^2$ olasılıkla $A \cup B$'de yoktur. Bu yüzden $h(x^2)$ ile $h(x)$'i karşılaştırırız.

::: lemma lem:sunf-entropy-inequality (Bir karenin entropisi)
$0 \le x \le 1$ için $h(x^2) \ge \varphi \, x \, h(x)$ olur. Eşitlik ancak ve ancak $x = 0$, $x = \lambda$ ya da $x = 1$ ise geçerlidir.
:::

@fig:sunf-inequality iki tarafın oranını gösteriyor. Bu oran $\varphi$ değerini yalnız bir noktada alır ve orada grafik doğruya teğet olarak dokunur. Bu yüzden kaba kestirimlerle yapılan bir ispat işe yaramaz. Türevlerin sıfırlarını sayarız.

::: figure fig:sunf-inequality {fig=d7-sunf-inequality width=0.68}
$0 < x < 1$ için $\frac{h(x^2)}{x \, h(x)}$ oranı. Her iki uçta 2'ye yaklaşır ve en küçük değeri, $x = \lambda = \frac 1\varphi$ noktasındaki $\varphi$'dir.
:::

::: proof
Plan: iki tarafın farkını $\ln 2$ ile çarpın ve sonuca $g$ deyin. $g$'nin $0$ ve $\lambda$ noktalarında çift katlı sıfırları, 1'de de bir sıfırı vardır. Bir sıfır daha olsaydı, Rolle teoremi gereğince $g'''$'nün üç sıfırı olması gerekirdi, ama $g'''$'nün yalnızca iki sıfırı vardır.

*Adım 1, türevler.* $[0, 1]$ üzerinde $g(x) = \ln 2 \cdot \big( h(x^2) - \varphi x \, h(x) \big)$ olsun. Bu fonksiyon süreklidir ve $g(0) = g(1) = 0$ olur. $0 < x < 1$ için $\ln(1 - x^2) = \ln(1-x) + \ln(1+x)$ yazarız ve $2 - \varphi = \psi$ ile $1 + x - \varphi x = 1 - \lambda x$ eşitliklerini kullanırız. O zaman şunu buluruz:
$$ g(x) = -\psi x^2 \ln x - (1-x)(1 - \lambda x) \ln(1-x) - (1 - x^2) \ln(1+x) . $$ {#eq:sunf-g}
Türevde logaritma içermeyen terimler $-\psi x + (1 - \lambda x) - (1 - x) = (1 - \psi - \lambda) x = 0$ eder. $1 + \lambda = \varphi$ olduğundan türev şudur:
$$ g'(x) = -2 \psi x \ln x + (\varphi - 2 \lambda x) \ln(1-x) + 2x \ln(1+x) . $$ {#eq:sunf-g-one}
İki kez daha türev almak, $\varphi - 2\lambda = \psi$ ile birlikte, şunu verir:
$$ g'''(x) = -\frac{2\psi}{x} + \frac{2\lambda}{1-x} - \frac{\psi}{(1-x)^2} + \frac{4 + 2x}{(1+x)^2} . $$
$(0, 1)$ üzerinde pozitif olan $x (1-x)^2 (1+x)^2$ ile çarpın ve @eq:sunf-golden eşitliğini kullanın. Sonuç şu polinomdur:
$$ N(x) = -2\psi + 3 \varphi x - 4x^2 - \varphi x^3 . $$
$(0, 1)$ üzerinde $N''(x) = -8 - 6 \varphi x < 0$ olur, bu yüzden $N$ kesin içbükeydir. Değerleri $N(0) = -2\psi < 0$, $N(\frac 12) = 0.46\ldots > 0$ ve $N(1) = 4\varphi - 8 < 0$ şeklindedir. Demek ki $N$'nin, onunla birlikte $g'''$'nün de, $(0, 1)$ içinde tam olarak iki sıfırı vardır.

*Adım 2, bilinen sıfırlar.* @eq:sunf-golden gereğince $h(\lambda^2) = h(1 - \lambda) = h(\lambda)$ olur ve $\varphi \lambda = 1$'dir. Bu yüzden $g(\lambda) = 0$ olur. $\ln(1 - \lambda) = 2 \ln \lambda$ ve $\ln(1 + \lambda) = \ln \varphi = -\ln \lambda$ değerlerini @eq:sunf-g-one eşitliğinde yerine koyarız. Bu şunu verir:
$$ g'(\lambda) = \big( -2 \psi \lambda + 2 \varphi - 4 \lambda^2 - 2 \lambda \big) \ln \lambda = 0 , $$
çünkü $\psi \lambda + \lambda = (3 - \varphi) \lambda = 3\lambda - 1 = 3\varphi - 4$ ve $\varphi - 2 \lambda^2 = \varphi - 2(2 - \varphi) = 3\varphi - 4$ olur. Ayrıca $x \to 0$ iken $g'(x) \to 0$ olur. Bu yüzden $g$'nin tek taraflı türevi $g'(0) = 0$ vardır ve $g'$ fonksiyonu $[0, 1)$ üzerinde süreklidir.

*Adım 3, uçların yakını.* $x \to 0$ iken @eq:sunf-g içindeki son iki terim $x + (\frac 12 - \varphi) x^2 + O(x^3)$ ve $-x + \frac 12 x^2 + O(x^3)$ olur. Bu yüzden $g(x) = x^2 \big( \psi \ln \frac 1x - \lambda + O(x) \big)$ olur ve bu, bütün küçük $x > 0$ değerleri için pozitiftir. $s \to 0$ olmak üzere $x = 1 - s$ için @eq:sunf-g içindeki birinci ve üçüncü terim $O(s)$, ikinci terim ise $s (\psi + \lambda s) \ln \frac 1s$ olur. Bu yüzden $g(1 - s) = s \big( \psi \ln \frac 1s + O(1) \big)$ bütün küçük $s > 0$ değerleri için pozitiftir.

*Adım 4, başka sıfır yoktur.* $(0, 1)$ içindeki bir $x_0 \ne \lambda$ için $g(x_0) \le 0$ olduğunu varsayalım. $x_0 < \lambda$ ise $g$'nin $(0, x_0]$ içinde bir sıfırı vardır, çünkü $g$ 0'ın yakınında pozitiftir. $x_0 > \lambda$ ise $[x_0, 1)$ içinde bir sıfırı vardır, çünkü $g$ 1'in yakınında pozitiftir. Bu yüzden $g$'nin $[0, 1]$ içinde en az dört sıfırı vardır: $0$, $\lambda$, 1 noktaları ve yeni bir nokta. Rolle teoremi gereğince $g'$ türevinin, bu noktaların komşu olan her ikisi arasında, uçlardan farklı bir sıfırı vardır; $g'$ ayrıca $0$'da ve $\lambda$'da da sıfır olur. Bu, $g'$ için $[0, 1)$ içinde beş sıfır eder. O zaman $g''$ türevinin $(0, 1)$ içinde en az dört, $g'''$ türevinin de en az üç sıfırı vardır. Bu, Adım 1 ile çelişir. Demek ki $\lambda$ dışında $(0, 1)$ üzerinde $g > 0$ olur.
:::

## İki değişken

::: lemma lem:sunf-two-variables (Bir çarpımın entropisi)
Bütün $x, y \in [0, 1]$ için şu eşitsizlik geçerlidir:
$$ h(xy) \ge \frac{\varphi}{2} \big( x \, h(y) + y \, h(x) \big) . $$ {#eq:sunf-two-variables}
:::

::: proof
$x = 0$ ya da $y = 0$ ise her iki taraf da 0'dır. $x, y > 0$ olsun. $t \ge 0$ için $f(t) = e^t \, h(e^{-t})$ olsun. $s, t \ge 0$ olmak üzere $x = e^{-s}$ ve $y = e^{-t}$ yazarız ve @eq:sunf-two-variables eşitsizliğini $xy$ ile böleriz. Eşitsizlik şu biçimi alır:
$$ f(s + t) \ge \frac{\varphi}{2} \big( f(s) + f(t) \big) . $$

Önce $f$'nin içbükey olduğunu gösterelim. $t > 0$ için $-\ln(1 - e^{-t}) = \sum_{j \ge 1} \frac 1j e^{-jt}$ serisi şunu verir:
$$ \ln 2 \cdot f(t) = t + (e^t - 1) \sum_{j \ge 1} \frac{e^{-jt}}{j} = t + 1 - \sum_{j \ge 1} \frac{e^{-jt}}{j(j+1)} , $$
çünkü $e^{-(j-1)t}$'nin ilk çarpımdaki katsayısı $\frac 1j$'dir ve $e^{-jt}$'nin toplam katsayısı $\frac{1}{j+1} - \frac 1j$'dir. $t = 0$ için sağ taraf $1 - 1 = 0 = f(0)$ olur. Her $-e^{-jt}$ fonksiyonu içbükeydir ve içbükey fonksiyonların yakınsak bir toplamı içbükeydir. Bu yüzden $f$, $[0, \infty)$ üzerinde içbükeydir.

Şimdi $u = \frac{s+t}{2}$ olsun. @lem:sunf-entropy-inequality, $e^{-u}$ için yazılıp $e^{-2u}$ ile bölününce $f(2u) \ge \varphi f(u)$ olduğunu söyler. İçbükeylik gereğince $f(u) \ge \frac 12 (f(s) + f(t))$ olur. İki adım birlikte iddiayı verir.
:::

## Bütün aileler için bir sabit

::: theorem thm:sunf-gilmer (ψ sabitiyle Gilmer'in yöntemi)
$\mathcal{F}$, sonlu kümelerden oluşan, boş olmayan en az bir üyesi olan, sonlu ve birleşime kapalı bir aile olsun. O zaman bir nokta $\mathcal{F}$'nin en az $\psi \, \lvert \mathcal{F} \rvert$ üyesinde bulunur; burada $\psi = \frac{3 - \sqrt 5}{2} = 0.38196\ldots$
:::

::: proof
Plan: bütün sıklıkların $\psi$'den küçük olduğunu varsayın. Rastgele bir birleşimi nokta nokta açığa çıkarın. Her adımda entropisi en az tek bir rastgele üyeninki kadardır, en az bir adımda ise daha fazladır. Bu, kural 1 ile çelişir.

Bütün üyelerin birleşiminin noktalarını $1, \dots, n$ diye adlandırırız; burada $n \ge 1$'dir. $\mathcal{F}$'nin yalnızca bir üyesi varsa bu üye boş değildir ve noktalarının sıklığı 1'dir. Bu yüzden $\lvert \mathcal{F} \rvert \ge 2$ olsun ve her $i$ noktasının sıklığının $p_i < \psi$ olduğunu varsayalım.

*Adım 1, rastgele kümeler.* $A$ ve $B$, $\mathcal{F}$'nin bağımsız ve düzgün dağılımlı rastgele üyeleri olsun ve $U = A \cup B$ olsun. $i \in A$ ise $A_i = 1$, değilse $A_i = 0$ olsun ve $A_{<i} = (A_1, \dots, A_{i-1})$ olsun. $B_i$, $B_{<i}$, $U_i$ ve $U_{<i}$ aynı biçimde tanımlansın. $U_{<i}$ listesi $(A_{<i}, B_{<i})$ ikilisinin bir fonksiyonudur. Zincir kuralı ve kural 4 gereğince şu geçerlidir:
$$ H(U) = \sum_{i=1}^n H(U_i \mid U_{<i}) \ge \sum_{i=1}^n H(U_i \mid A_{<i}, B_{<i}) . $$ {#eq:sunf-union-chain}

*Adım 2, bir nokta.* $i$'yi sabit tutalım. $A_{<i}$'nin pozitif olasılıklı her $\alpha$ değeri için $q(\alpha) = \mathbb{P}(A_i = 0 \mid A_{<i} = \alpha)$ olsun. $B$'nin dağılımı $A$'nınkiyle aynı olduğundan $\mathbb{P}(B_i = 0 \mid B_{<i} = \beta) = q(\beta)$ da olur. Ancak ve ancak $A_i = 0$ ve $B_i = 0$ ise $U_i = 0$ olur. $A$ ve $B$ kümeleri bağımsızdır, bu yüzden şu geçerlidir:
$$ \mathbb{P}(U_i = 0 \mid A_{<i} = \alpha, \, B_{<i} = \beta) = q(\alpha) \, q(\beta) . $$
$x = q(A_{<i})$ ve $y = q(B_{<i})$ olsun. Bunlar $[0, 1]$ içinde, aynı dağılıma sahip iki bağımsız rastgele sayıdır. Son formül ve @lem:sunf-two-variables şunu verir:
$$ H(U_i \mid A_{<i}, B_{<i}) = \mathbb{E}[h(xy)] \ge \frac{\varphi}{2} \, \mathbb{E}\big[ x \, h(y) + y \, h(x) \big] = \varphi \, \mathbb{E}[x] \, \mathbb{E}[h(x)] . $$
Son adım $x$ ile $y$'nin bağımsızlığını kullanır. Burada $\mathbb{E}[x] = \mathbb{P}(A_i = 0) = 1 - p_i$ olur ve koşullu entropinin tanımı gereğince $\mathbb{E}[h(x)] = H(A_i \mid A_{<i})$ olur. Böylece şunu buluruz:
$$ H(U_i \mid A_{<i}, B_{<i}) \ge \varphi (1 - p_i) \, H(A_i \mid A_{<i}) . $$ {#eq:sunf-one-point}

*Adım 3, toplam.* $p_i < \psi$ eşitsizliğinden $\varphi (1 - p_i) > \varphi (1 - \psi) = \varphi \lambda = 1$ elde ederiz. $H(A_i \mid A_{<i})$ sayıları en az 0'dır ve toplamları $H(A) = \log_2 \lvert \mathcal{F} \rvert > 0$ olur. Bu yüzden bunların en az biri pozitiftir ve @eq:sunf-union-chain ile @eq:sunf-one-point şunu verir:
$$ H(U) \ge \sum_{i=1}^n \varphi (1 - p_i) \, H(A_i \mid A_{<i}) > \sum_{i=1}^n H(A_i \mid A_{<i}) = \log_2 \lvert \mathcal{F} \rvert . $$
Ama $\mathcal{F}$ birleşime kapalıdır, bu yüzden $U$'nun bütün değerleri $\mathcal{F}$'nin üyeleridir. Kural 1 gereğince $H(U) \le \log_2 \lvert \mathcal{F} \rvert$ olur. Bu bir çelişkidir.
:::

$\psi$ sayısı irrasyoneldir, sıklık ise bir rasyonel sayıdır. Bu yüzden teoremdeki noktanın sıklığı $\psi$'den kesin olarak büyüktür.

::: example ex:sunf-hundred (Yüz küme)
100 üyeli birleşime kapalı bir ailede teorem, üyelerin en az $38.196\ldots$ tanesinde, yani en az 39'unda bulunan bir nokta verir. Sanı 50 der.
:::

::: pitfall pit:sunf-infinite (Aile sonlu olmalıdır)
Sonsuz ailelerde paylar yoktur ve bunun yerine sonsuz sayıda üyede bulunan bir nokta istenebilir. Bu doğru olmayabilir. $k \ge 1$ için $A_k$, sonsuz $\{k, k+1, k+2, \dots\}$ kümesi olsun. Bu kümelerden ikisinin birleşimi daha büyük olanıdır, bu yüzden aile birleşime kapalıdır. Ama her $i$ noktası kümelerin yalnızca $i$ tanesinde, yani $A_1, \dots, A_i$ kümelerinde bulunur.
:::

## Bunun ötesinde bilinenler

$\psi$ sabiti bu ispatın son sınırıdır, çünkü ispat yalnızca neredeyse birleşime kapalı olan aileler için de işler ve onlar için doğru değer $\psi$'dir. Z. Chase ve S. Lovett bunu kesin bir biçimde ifade etti [@chaselovett2022]. $[n]$'nin alt kümelerinden oluşan öyle aileler vardır ki hemen hemen bütün $A, B$ ikilileri için $A \cup B$ ailededir ve bütün sıklıklar $\psi$'ye yakındır (@exr:sunf-nearly-closed). Bu yüzden daha iyi bir sabit, bu aileler için işlemeyen bir argüman gerektirir.

$A$ ve $B$ üyeleri bağımsız olmak zorunda değildir. W. Sawin, uygun bir bağımlılığın $\psi$'den biraz daha büyük bir sabit verdiğini gösterdi ve L. Yu böyle bir sabiti, yaklaşık $0.38234$ olarak hesapladı [@yu2023]. S. Costa ve A. Sadhu'nun 1 Ekim 2026 tarihli bir ön baskısı $0.38288$ sabitini iddia ediyor [@costasadhu2026]. Bu ön baskı hakem denetiminden geçmemiştir ve bu bölüm onu kullanmaz. Oradan $\frac 12$'ye giden adım çözülmemiştir.

::: check chk:sunf-union-closed
1. $\mathcal{F}$ ailesinin üyeleri $\{1, 2\}$, $\{3, 4\}$ ve $\{1, 2, 3, 4\}$'tür. Bu aile birleşime kapalı mıdır? Bütün sıklıkları bulun.
2. @thm:sunf-gilmer için verilen ispat, $\mathcal{F}$'nin birleşime kapalı olmasını nerede kullanır?
3. Sonlu ve birleşime kapalı bir ailede bütün noktaların sıklığı aynı $p$ sayısı olsun. Teorem $p$ hakkında ne söyler?
:::
