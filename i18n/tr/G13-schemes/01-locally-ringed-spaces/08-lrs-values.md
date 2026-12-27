---
title: "Bir fonksiyonun değerleri"
source: content/G13-schemes/01-locally-ringed-spaces/08-lrs-values.md
source_hash: "e9aa2dc5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir fonksiyonun tersinir olduğu yer

Bu kısımda $f$ ve $g$, bir $X$ yerel halkalı uzayı üzerinde fonksiyonlar, $\varphi$ ise uzayların bir morfizmasıdır. $\kappa(x)$ cisimleri noktadan noktaya farklı olabilir, dolayısıyla $f$, tek bir cisme giden bir dönüşüm değildir. Ama $f(x) = 0$ olup olmadığı sorusu her noktada anlamlıdır.

::: proposition prop:lrs-invertible (Bir fonksiyonun tersinir olduğu küme)
$X$ bir yerel halkalı uzay ve $f \in \Gamma(X, \mathcal{O}_X)$ olsun. $X_f = \{ x \in X : f(x) \ne 0 \}$ koyun.

1. $x \in X_f$ olması, ancak ve ancak $f_x$ filizi $\mathcal{O}_{X,x}$'in bir tersinir elemanı ise doğrudur.
2. $X_f$ açıktır ve $f|_{X_f}$, $\mathcal{O}_X(X_f)$'nin bir tersinir elemanıdır. Bir $U$ açık kümesi, ancak ve ancak $f|_U$, $\mathcal{O}_X(U)$'nun bir tersinir elemanı ise $X_f$'nin içindedir.
3. $f, g \in \Gamma(X, \mathcal{O}_X)$ için $X_{fg} = X_f \cap X_g$'dir.
4. Yerel halkalı uzayların bir $\varphi : Y \to X$ morfizması için $\varphi^{-1}(X_f) = Y_{\varphi^\flat(f)}$'dir.
:::

::: proof
1. Bir yerel halkada maksimal idealin dışındaki elemanlar tersinir elemanlardır.
2. $x \in X_f$ olsun. $x$ çevresinde bir $W$ açık kümesi ve $f_x g_x = 1$ olan bir $g \in \mathcal{O}_X(W)$ vardır ve $W$'yi küçülttükten sonra $W$ üzerinde $f|_W \, g = 1$'dir. O zaman bütün $y \in W$'ler için $f_y$ tersinirdir, dolayısıyla $W \subseteq X_f$'dir ve $X_f$ açıktır. $f$'nin bir açık küme üzerindeki bir tersi biriciktir. Demek ki bu $W$ kümeleri üzerindeki tersler, $f$'nin $X_f$ üzerindeki bir tersine yapışır. $U \subseteq X_f$ ise $U$'ya kısıtlama tersinirdir. $f|_U$ tersinir ise bütün filizleri tersinirdir ve $U \subseteq X_f$'dir.
3. $\kappa(x)$'te bir çarpım, ancak ve ancak iki çarpan da sıfırdan farklı ise sıfırdan farklıdır.
4. @prop:lrs-vanish gereğince $f(\varphi(y)) \ne 0$ olması, ancak ve ancak $\varphi^\flat(f)(y) \ne 0$ ise doğrudur.
:::

::: lean prop:lrs-invertible
:::

Demek ki sıfırı olmayan bir fonksiyon tersinirdir.

$f(x) \ne 0$ ise $f_x \ne 0$'dır, dolayısıyla $X_f \subseteq \operatorname{supp} f$'dir. İki küme farklı olabilir. $\mathbb{R}$ üzerindeki $\max(0, x)$ fonksiyonu için $X_f$ kümesi $x > 0$ açık yarı doğrusu, destek ise $x \ge 0$ kapalı yarı doğrusudur. @fig:lrs-value içindeki iki fonksiyonu karşılaştırın.

::: figure fig:lrs-value {fig=g13-lrs-value width=0.95}
Solda: bir doğru üzerinde üç sıfırı olan sürekli bir $f$ fonksiyonu, iki noktadaki değeri ve üzerinde $1/f$'nin var olduğu $X_f$ açık kümesi. İçi boş noktalar $X_f$'de değildir. Sağda: çift katlı nokta üzerindeki $\varepsilon$ fonksiyonu. Değeri $0$'dır, dolayısıyla $X_\varepsilon$ boştur, ama desteği noktadır. Ok, değerin görmediği türevi gösterir.
:::

::: example ex:lrs-values (Farklı cisimlerde değerler)
1. *Farklı cisimleri olan iki nokta.* $R = \mathbb{Z}_{(3)}$ ve $K = \mathbb{Q}$ ile $X = \{s, \eta\}$ alın. $5/2$ fonksiyonunun $\eta$'daki değeri $5/2 \in \mathbb{Q}$, $s$'deki değeri ise $1 \in \mathbb{F}_3$'tür, çünkü $\mathbb{F}_3$'te $5 = 2$'dir. $f = 6$ fonksiyonunun $\eta$'daki değeri $6 \ne 0$, $s$'deki değeri $0$'dır. Demek ki $X_f = \{\eta\}$'dır ve $1/6$ tersi, $\{\eta\}$ üzerinde bir fonksiyondur.
2. *Nilpotent fonksiyonlar.* Bir $n$ için $f^n = 0$ ise her $\kappa(x)$ cisminde $f(x)^n = 0$'dır, dolayısıyla $f$'nin bütün değerleri $0$'dır ve $X_f = \varnothing$'dir.
3. *Bütün değerleri $0$ olan ve nilpotent olmayan bir fonksiyon.* Yalnız bir noktası olan ve $\mathbb{Z}_{(3)}$ halkasını taşıyan uzay üzerinde $3$ fonksiyonunun değeri $0$'dır ve hiçbir kuvveti $0$ değildir. Bölüm 2, afin şemalar için, bütün değerleri $0$ olan fonksiyonların nilpotent olanlar olduğunu gösterir.
:::

## İdempotentler ve bağlantılı uzaylar

İki noktalı sonlu kümenin $k \times k$ halkası ve bu halkanın, $e^2 = e$ eşitliğini sağlayan $e = (1, 0)$ [[idempotent-element|idempotenti]] vardır. Bu eleman bir açık parça üzerinde $1$, öteki üzerinde $0$'dır. Yerel halkalı bir uzay üzerinde her idempotent bu biçimdedir.

::: proposition prop:lrs-idempotents (İdempotentler hem açık hem kapalı kümelerdir) {lean="none: the proof is long and is left to a later pass"}
$X$ bir yerel halkalı uzay olsun. $e \mapsto X_e$ dönüşümü, $\Gamma(X, \mathcal{O}_X)$'in idempotentlerinden $X$'in hem açık hem kapalı olan alt kümelerine bir birebir eşlemedir. Ters dönüşüm $U$'yu, $U$ üzerinde $1$ ve $X \setminus U$ üzerinde $0$ olan fonksiyona gönderir.

Demek ki $X$, ancak ve ancak $\Gamma(X, \mathcal{O}_X)$'in tam olarak iki idempotenti, $0 \ne 1$ olmak üzere $0$ ve $1$ varsa bağlantılıdır ve boş değildir.
:::

::: proof
*Bir yerel halkanın idempotentleri.* $A$ bir yerel halka ve $e \in A$, $e^2 = e$ olsun. O zaman $e(1 - e) = 0$'dır. $e + (1 - e) = 1$ toplamı tersinirdir, dolayısıyla $e$ ile $1 - e$'den en az biri $\mathfrak{m}_A$'nın dışındadır. $e$ tersinir ise $1 - e = 0$'dır. $1 - e$ tersinir ise $e = 0$'dır. Demek ki $A$'nın idempotentleri yalnızca $0$ ve $1$'dir ve bunlar farklıdır.

*$e$'den hem açık hem kapalı bir kümeye.* $e \in \Gamma(X, \mathcal{O}_X)$ idempotent olsun. Her $e_x$ filizi bir yerel halkanın bir idempotentidir, dolayısıyla $0$ ya da $1$'dir. Bu yüzden $X_e = \{ x : e_x = 1 \}$ ve $X_{1 - e} = \{ x : e_x = 0 \}$'dır. Bu kümeler ayrıktır, birleşimleri $X$'tir ve @prop:lrs-invertible gereğince ikisi de açıktır. Demek ki $X_e$ hem açık hem kapalıdır. $e$'nin $X_e$ üzerindeki bütün filizleri $1$'dir, dolayısıyla orada $e = 1$'dir ve aynı yolla tümleyen üzerinde $e = 0$'dır. Demek ki $X_e$, $e$'yi belirler.

*Hem açık hem kapalı bir kümeden $e$'ye.* $U$ hem açık hem kapalı ise $U$ ve $X \setminus U$, $X$'in, kesişimi boş olan bir açık örtüsüdür. Demek ki $U$ üzerinde $1$ ve $X \setminus U$ üzerinde $0$ olan yalnız bir $e$ fonksiyonu vardır. Bu fonksiyon idempotenttir ve her sapta $1 \ne 0$ olduğundan $X_e = U$'dur.

*Bağlantılı uzaylar.* $0$ ve $1$ idempotentleri $\varnothing$ ve $X$'e karşılık gelir. Bir uzay, ancak ve ancak hem açık hem kapalı olan alt kümeleri yalnızca bunlar ise bağlantılıdır (@prop:tcon-clopen) ve bunlar, ancak ve ancak $X$ boş değilse farklıdır.
:::

::: example ex:lrs-idempotents (Yeniden parabol)
@ex:lrs-parabola örneğinin halkalarına bakıyoruz.

1. $1 + 1 \ne 0$ olan $k[x]/(x^2 - 1)$'de $(1 + x)/2$'nin sınıfı bir idempotenttir, çünkü karesi $(1 + 2x + x^2)/4 = (2 + 2x)/4$'tür. $x = 1$'deki değeri $1$, $x = -1$'deki değeri $0$'dır.
2. $k[\varepsilon]$ halkası yereldir, dolayısıyla yalnızca $0$ ve $1$ idempotentleri vardır.
3. $\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$ halkası bir cisimdir, dolayısıyla $\kappa(x) = \mathbb{C}$ olan tek bir noktanın halkasıdır. Bir cismin $0$ ve $1$ olmak üzere iki idempotenti vardır.
:::

@prop:lrs-idempotents önermesinde yerel halkalar gereklidir: yalnız bir noktası olan ve $k \times k$ halkasını taşıyan halkalı uzay bağlantılıdır ve halkasının dört idempotenti vardır.

::: check chk:lrs-values
1. $R = \mathbb{Z}_{(5)}$ ve $K = \mathbb{Q}$ ile $X = \{s, \eta\}$ üzerinde $f = 7/4$ ve $g = 10$'un iki noktadaki değerlerini ve $X_f$ ile $X_g$ kümelerini bulun.
2. $X$, yalnız bir noktası olan bir yerel halkalı uzay olsun. Hangi $X_f$ alt kümeleri ortaya çıkabilir ve hangi $f$'ler için?
3. $X = \mathbb{R} \setminus \{0, 1\}$ için $\Gamma(X, \mathcal{C}_X)$'in kaç idempotenti vardır?
4. Bir $e$ idempotenti için neden $\operatorname{supp} e = X_e$'dir?
:::
