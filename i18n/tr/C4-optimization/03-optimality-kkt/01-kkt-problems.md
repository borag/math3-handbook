---
title: Optimizasyon problemleri
source: content/C4-optimization/03-optimality-kkt/01-kkt-problems.md
source_hash: "c9159574"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kitabın problemlerinde minimize edilecek bir fonksiyon ve bir kısıt listesi vardır. $f$'yi maksimize etmek $-f$'yi minimize etmekle aynıdır, bu yüzden yalnızca minimumlar için bir teoriye gerek vardır. Bu kısım terimleri sabitler ve her koşuldan önce gelen iki olguyu verir: bir minimum noktasının ne zaman var olduğu ve bir yerel minimum noktasının ne zaman global olduğu.

## Standart biçim

::: definition def:kkt-problem (Optimizasyon problemi)
$f, g_1, \dots, g_m, h_1, \dots, h_p$, $\mathbb{R}^n$'den $\mathbb{R}$'ye fonksiyonlar olsun. Şu problemin
$$ \text{minimize edin: } f(x) \quad \text{kısıtlar:} \quad g_i(x) \le 0 \ (i = 1, \dots, m) , \quad h_j(x) = 0 \ (j = 1, \dots, p) $$ {#eq:kkt-problem}
**amaç fonksiyonu** (objective function) $f$, eşitsizlik kısıtları $g_i(x) \le 0$, eşitlik kısıtları da $h_j(x) = 0$ kısıtlarıdır. Bütün kısıtları sağlayan noktaların $S$ kümesine **olurlu küme** (feasible set), elemanlarına da **olurlu noktalar** denir. **Optimal değer** (optimal value) şudur:
$$ p^* = \inf \{ f(x) : x \in S \} , $$
burada $S$ boşsa $p^* = +\infty$, $f$ fonksiyonu $S$ üzerinde alttan sınırlı değilse $p^* = -\infty$ alınır. Bir $x^* \in S$ noktası, her $x \in S$ için $f(x^*) \le f(x)$ ise bir *global minimum noktası*, $\lVert x - x^* \rVert < r$ koşulunu sağlayan her $x \in S$ için $f(x^*) \le f(x)$ olacak biçimde bir $r > 0$ varsa bir *yerel minimum noktası*dır. $x \ne x^*$ için eşitsizlik kesinse bu nokta *kesin* minimum noktasıdır.
:::

::: lean def:kkt-problem
:::

Bir $u(x) \ge v(x)$ kısıtı $v(x) - u(x) \le 0$ biçiminde yazılır ve bir $l \le x \le u$ kutusu $2n$ kısıttır. Açılış probleminde $n = 2$, $m = 2$ ve $p = 0$'dır; $g_1(x, y) = x^2 + y^2 - 5$ ve $g_2(x, y) = y - 1$'dir. Minimum noktası $(2, 1)$ ve $p^* = -4$'tür. Bir minimum noktasına çoğu zaman çözüm denir. $p^*$ değeri her durumda vardır, ama bir minimum noktası olmayabilir. $\mathbb{R}$ üzerinde $f(x) = e^x$ için $p^* = 0$'dır ve hiçbir noktada bu değere ulaşılmaz.

::: proposition prop:kkt-existence (Minimum noktasının varlığı)
$f$, $g_i$ ve $h_j$ sürekli olsun ve $S$ olurlu kümesi boş olmasın. O zaman $S$ kapalıdır ve şu iki durumun her birinde $f$ fonksiyonunun $S$ üzerinde bir global minimum noktası vardır.

1. $S$ sınırlıdır.
2. $f$ koersiftir: $\lVert x \rVert \to \infty$ iken $f(x) \to \infty$.
:::

::: proof
$\{ g_i \le 0 \}$ ve $\{ h_j = 0 \}$ kümelerinin her biri, kapalı bir kümenin sürekli bir fonksiyon altındaki ters görüntüsü olduğu için kapalıdır, dolayısıyla bunların kesişimi olan $S$ kapalıdır. Birinci durumda $S$ kompakttır ve @thm:extreme-value-rn gereğince bir minimum noktası vardır. İkinci durumda bir $x_0 \in S$ alın. $\lVert x \rVert > R$ için $f(x) > f(x_0)$ olacak biçimde bir $R$ vardır. $K = \{ x \in S : \lVert x \rVert \le R \}$ kümesi kompakttır ve $x_0$'ı içerir, bu yüzden $f$'nin $K$ üzerinde bir $x^*$ minimum noktası vardır. $x \in S \setminus K$ için $f(x) > f(x_0) \ge f(x^*)$ olur. Demek ki $x^*$, $f$'yi bütün $S$ üzerinde minimize eder.
:::

::: lean prop:kkt-existence
:::

İkinci durum, N2'deki @prop:ext-coercive-min önermesinin kısıtlı biçimidir. Açılış probleminde $S$ sınırlıdır, bu yüzden birinci durum geçerlidir.

## Dışbükey problemler

::: definition def:kkt-convex-problem (Dışbükey optimizasyon problemi)
$f$ ve $g_1, \dots, g_m$ dışbükey, $h_1, \dots, h_p$ afin ise @eq:kkt-problem problemine **dışbükey optimizasyon problemi** (convex optimization problem) ya da **dışbükey program** denir.
:::

::: lean def:kkt-convex-problem
:::

Bir dışbükey programın olurlu kümesi dışbükeydir. $\{ g_i \le 0 \}$ kümelerinin her biri dışbükey bir fonksiyonun bir alt düzey kümesidir, $\{ h_j = 0 \}$ kümelerinin her biri bir hiperdüzlem, bütün $\mathbb{R}^n$ ya da boş kümedir ve dışbükey kümelerin kesişimi dışbükeydir. Eşitlik kısıtları afin olmalıdır: $x^2 + y^2 - 1$ dışbükey bir fonksiyon olduğu hâlde $\{ x^2 + y^2 - 1 = 0 \}$ bir çemberdir ve dışbükey değildir. Açılış problemi dışbükeydir, çünkü $f$ doğrusaldır ve iki $g_i$ de dışbükeydir.

::: proposition prop:kkt-local-global (Dışbükey problemlerin yerel minimum noktaları globaldir)
Bir dışbükey optimizasyon probleminde her yerel minimum noktası bir global minimum noktasıdır ve minimum noktalarının kümesi dışbükeydir. $f$ kesin dışbükeyse en çok bir minimum noktası vardır.
:::

::: proof
$x^*$, yarıçapı $r$ olan bir yerel minimum noktası olsun ve bir $y \in S$ için $f(y) < f(x^*)$ olduğunu varsayın. Küçük $t > 0$ için $x_t = (1 - t) x^* + t y$ noktası, $S$ dışbükey olduğundan $S$ içindedir ve $\lVert x_t - x^* \rVert < r$ olur. Dışbükeylikten $f(x_t) \le (1 - t) f(x^*) + t f(y) < f(x^*)$ çıkar; bu bir çelişkidir. Minimum noktaları $\{ x \in S : f(x) \le p^* \}$ kümesini oluşturur; bu küme $S$ ile $f$'nin bir alt düzey kümesinin kesişimidir, dolayısıyla dışbükeydir. $x \ne y$ iki minimum noktası ve $f$ kesin dışbükey ise olurlu bir noktada $f(\frac12 (x + y)) < p^*$ olur ki bu imkânsızdır.
:::

::: lean prop:kkt-local-global
:::

Bu, Bölüm 2'deki @prop:cvxf-minimizers önermesinin $f$ yerine $f + \iota_S$ alınmış biçimidir. Dışbükeylik olmadan önerme geçersizdir: $f(x) = x^4 - 2x^2 + \frac{x}{2}$ fonksiyonunun $\mathbb{R}$ üzerinde $x = -1.06$ ve $x = 0.93$ yakınında iki yerel minimum noktası vardır ve yalnızca ilki globaldir.

## Portföy problemi

Bir yatırımcı bütçesini $n$ varlık arasında paylaştırır. $w_i$ ağırlığı bütçenin $i$ varlığına ayrılan payıdır, bu yüzden $w_1 + \dots + w_n = 1$'dir. $i$ varlığının getirisi, ortalaması $\mu_i$ olan rastgele bir sayıdır; getirilerin [[sample-covariance|kovaryans matrisi]] $\Sigma$ olsun, bu matris A1, Bölüm 14'teki gibi verilerden kestirilir. $w$ portföyünün ortalama getirisi $\mu^{\mathsf T} w$, varyansı $w^{\mathsf T} \Sigma w$'dir. H. Markowitz, verilen bir $r$ ortalama getirisi için varyansı, yani riski olabildiğince küçük yapacak biçimde $w$'yi seçmeyi önerdi [@markowitz1952]:
$$ \text{minimize edin: } w^{\mathsf T} \Sigma w \quad \text{kısıtlar:} \quad \mu^{\mathsf T} w = r , \quad w_1 + \dots + w_n = 1 , \quad w \ge 0 . $$ {#eq:kkt-markowitz}
$w \ge 0$ kısıtları açığa satışı yasaklar; bazı sürümler bu kısıtları kaldırır. Bir kovaryans matrisi pozitif yarı tanımlıdır, bu yüzden amaç fonksiyonu dışbükeydir ve @eq:kkt-markowitz bir dışbükey programdır. Olurlu küme bir politoptur, bu yüzden boş değilse @prop:kkt-existence gereğince bir minimum noktası vardır. @sec:kkt-worked kısmında problem üç varlık için çözülür.

::: check chk:kkt-problems
“$x + y \le 4$, $x \ge 0$ ve $y \ge 0$ kısıtlarıyla $xy$'yi maksimize edin” problemini @eq:kkt-problem biçiminde yazın. Bir minimum noktası var mıdır? Problem bir dışbükey program mıdır? “$x + y \le 4$ kısıtıyla $\log x + \log y$'yi maksimize edin” problemi, minimuma çevrildikten sonra bir dışbükey program mıdır?
:::
