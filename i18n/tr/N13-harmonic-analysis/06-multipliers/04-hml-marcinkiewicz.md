---
title: "Marcinkiewicz'in çarpan teoremi"
source: content/N13-harmonic-analysis/06-multipliers/04-hml-marcinkiewicz.md
source_hash: "2522c5b7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Değişimi sonsuz olan bir sembol, değişim oktavlara yayılmışsa yine de bir çarpan olabilir. Her oktavda geçen kısmın akıl yürütmesini kullanırız, Littlewood ve Paley'nin keskin parçaları da oktavları birleştirir. Parçalar birbirinden neredeyse bağımsızdır, dolayısıyla oktavların sabitleri toplanmaz.

::: theorem thm:hml-marcinkiewicz (Marcinkiewicz) {lean="none: new; Mathlib has no Littlewood-Paley theory"}
$1 < p < \infty$ olsun. $m$, $\mathbb{R}$ üzerinde bir fonksiyon ve $A \ge 0$ olsun; $|m| \le A$ olsun ve $m$'nin $[2^j, 2^{j+1}]$ ve $[-2^{j+1}, -2^j]$, $j \in \mathbb{Z}$, aralıklarının her biri üzerindeki değişimi en çok $A$ olsun. O zaman $m \in \mathcal{M}_p(\mathbb{R})$'dir ve şu geçerlidir:
$$ \lVert m \rVert_{\mathcal{M}_p} \le C_p A , $$ {#eq:hml-marcinkiewicz}
burada $C_p$ yalnızca $p$'ye bağlıdır.
:::

Bu teoreme **Marcinkiewicz çarpan teoremi** (Marcinkiewicz multiplier theorem) denir. @fig:hml-variation, $[0, 1]$ üzerindeki değişimi sonsuz olduğu hâlde teoremin koşulunu sağlayan bir sembolü gösteriyor. İspatta $m$'yi tek bir oktav üzerinde, $t_i$ noktalarındaki kesimlerin $\delta_i$ katsayılı bir toplamı olarak yazarız. $|\delta_i|$'lerin toplamı en çok $A$'dır, ama sayıları sınırlı değildir. Cauchy-Schwarz eşitsizliğini $|\delta_i|$ ağırlıklarıyla kullanırız, böylece yalnızca toplam işe karışır.

::: figure fig:hml-variation {fig=n13-hml-variation width=0.9}
$2^j \le \xi < 2^{j+1}$, $j \in \mathbb{Z}$, için $m(\xi) = 2 - 2^{-j} \xi$ sembolü. Her oktavda $1$'den $0$'a iner, sonra $1$'e sıçrar. Demek ki $[2^j, 2^{j+1}]$ üzerindeki değişimi $2$, $[2^{-k}, 1]$ üzerindeki değişimi $2k$'dir.
:::

::: proof
*Hazırlık.* $m$ fonksiyonu hemen her yerde $m 1_{(0, \infty)}$ ile $m 1_{(-\infty, 0)}$'ın toplamıdır ve kural 4 gereğince $\xi \mapsto -\xi$ yansıması normları korur. Demek ki $\xi \le 0$ için $m(\xi) = 0$ olduğunu varsayabiliriz. Bir $I$ aralığı için $S_I$, sembolü $1_I$ olan operatör olsun. $I_j = [2^j, 2^{j+1})$ olsun.

*Basit semboller.* $k \ge 1$ olsun. $|j| \le k$ için $I_j$'yi $t_{j,i} = 2^j (1 + i 2^{-k})$, $0 \le i \le 2^k$, noktalarıyla $2^k$ eşit parçaya bölün. $t_{j,i} \le \xi < t_{j,i+1}$ için $m_k(\xi) = m(t_{j,i})$ ve bu $I_j$'lerin dışında $m_k = 0$ olsun. @prop:hml-bounded-variation önermesinin ispatındaki gibi, hemen her yerde $m_k \to m$'dir. Kural 5 gereğince $\lVert m_k \rVert_{\mathcal{M}_p}$'yi, $C_p$, $k$'den bağımsız olmak üzere, $C_p A$ ile sınırlamak yeter.

*Tek bir oktav.* $\delta_{j,0} = m(2^j)$ ve $J_{j,0} = I_j$ olsun. $1 \le i < 2^k$ için $\delta_{j,i} = m(t_{j,i}) - m(t_{j,i-1})$ ve $J_{j,i} = [t_{j,i}, 2^{j+1})$ olsun. $I_j$ üzerinde
$$ m_k = \sum_i \delta_{j,i} \, 1_{J_{j,i}} , \qquad \sum_i |\delta_{j,i}| \le |m(2^j)| + A \le 2A . $$ {#eq:hml-steps}
$f \in L^2 \cap L^p$, $f_j = S_{I_j} f$ ve $g_j = S_{I_j} T_{m_k} f$ olsun. $J_{j,i} \subset I_j$ olduğundan $g_j = \sum_i \delta_{j,i} S_{J_{j,i}} f_j$'dir. Cauchy-Schwarz eşitsizliği gereğince
$$ |g_j|^2 \le \Big( \sum_i |\delta_{j,i}| \Big) \sum_i |\delta_{j,i}| \, |S_{J_{j,i}} f_j|^2 \le 2A \sum_i \big| S_{J_{j,i}} \big( |\delta_{j,i}|^{1/2} f_j \big) \big|^2 . $$ {#eq:hml-weights}

*Bütün oktavlar.* $(j, i)$ çiftleri sonlu bir liste oluşturur. $J_{j,i}$ aralıkları ve $|\delta_{j,i}|^{1/2} f_j$ fonksiyonları için @lem:hlp-intervals şunu verir:
$$ \Big\lVert \Big( \sum_j |g_j|^2 \Big)^{1/2} \Big\rVert_p \le (2A)^{1/2} C \Big\lVert \Big( \sum_j \sum_i |\delta_{j,i}| \, |f_j|^2 \Big)^{1/2} \Big\rVert_p \le 2AC \Big\lVert \Big( \sum_j |f_j|^2 \Big)^{1/2} \Big\rVert_p , $$
burada $C$ yalnızca $p$'ye bağlıdır. $m_k$ sembolü kesimlerin sonlu bir toplamıdır, dolayısıyla @prop:hml-polygon gereğince $T_{m_k} f \in L^2 \cap L^p$'dir. $F = S_{(0, \infty)} f$ olsun. @thm:hlp-sharp teoreminin $D_j$ operatörleriyle $|j| \le k$ için $D_j F = f_j$ ve $D_j T_{m_k} f = g_j$, $|j| > k$ için $D_j T_{m_k} f = 0$'dır. Bu teoremin $F$ için üst sınırı, $T_{m_k} f$ için alt sınırı ve $F$ için @prop:hml-polygon şunu verir:
$$ \lVert T_{m_k} f \rVert_p \le C \Big\lVert \Big( \sum_j |g_j|^2 \Big)^{1/2} \Big\rVert_p \le CA \Big\lVert \Big( \sum_j |f_j|^2 \Big)^{1/2} \Big\rVert_p \le CA \lVert F \rVert_p \le CA \lVert f \rVert_p . $$
Sabitlerin hiçbiri $k$'ye bağlı değildir.
:::

$\xi \ne 0$ için $m$'nin sürekli bir türevi varsa $[2^j, 2^{j+1}]$ üzerindeki değişimi $\int_{2^j}^{2^{j+1}} |m'| \, d\xi$'dir. Demek ki
$$ |m(\xi)| \le A , \qquad |\xi \, m'(\xi)| \le A \qquad (\xi \ne 0) , $$ {#eq:hml-line-condition}
ise koşul sağlanır, çünkü o zaman integral en çok $A \log 2$'dir.

::: example ex:hml-marcinkiewicz (Doğru üzerinde dört sembol)
1. *İşaretler.* Herhangi $\varepsilon_j \in \{1, -1\}$ sayılarıyla, $2^j \le |\xi| < 2^{j+1}$ için $m = \varepsilon_j$ olsun. Kapalı bir oktav üzerindeki değişim, ucundaki sıçrama nedeniyle, en çok $2$'dir. Demek ki bütün bu sembollerin normları ortak bir $C_p$ sabitinin altındadır.
2. *Sanal kuvvetler.* $s \in \mathbb{R}$ ile $m(\xi) = |\xi|^{is}$ olsun. O zaman $|m| = 1$ ve $|\xi m'(\xi)| = |s|$'dir. Demek ki norm en çok $C_p (1 + |s|)$'dir.
3. *Pürüzsüz kesimler.* $m(\xi) = \frac{1}{1 + \xi^2}$ olsun. $\mathbb{R}$ üzerindeki değişim $2$'dir, dolayısıyla @prop:hml-bounded-variation yeter.
4. *Bir cıvıltı fonksiyonu.* $m(\xi) = e^{i\xi^2}$ olsun. O zaman $|\xi m'(\xi)| = 2\xi^2$'dir ve bunun bir sınırı yoktur. Teorem hiçbir şey söylemez ve @prop:hml-chirp gereğince sembol $p \ne 2$ için bir çarpan değildir.
:::

Koşul gerekli değildir: @ex:hml-wave örneğinin $e^{i|\xi|}$ sembolü onu sağlamaz. Ama koşul, norm gibi, genleşmeler altında değişmez. $|m|$ ve $|m'|$ üzerinde bir sınır ise değişmez değildir ve yeterli de değildir. Yeterli olsaydı kural 4 gereğince, $|m| \le 1$ olan ve $m'$'nün sınırlı olduğu bütün pürüzsüz $m$'ler için, dolayısıyla $0 \le \chi \le 1$, $\chi(0) = 1$ olan pürüzsüz bir $\chi$ kesimiyle $\chi(\xi / R) e^{i\xi^2}$ için de aynı sınırı verirdi. $p \ne 2$ için, $R \to \infty$ ile kural 5, @prop:hml-chirp ile çelişir.

::: check chk:hml-marcinkiewicz
1. $m(\xi) = \sin(\log |\xi|)$ teoremin koşulunu sağlar mı? $m(\xi) = \sin \xi$ sağlar mı?
2. İspat, $t_{j,i}$ noktalarının sayısının işe karışmadığını nerede kullanır?
3. $|\xi| \le 1$ için $m(\xi) = |\xi|^a$, $|\xi| > 1$ için $m(\xi) = 1$ fonksiyonu hangi $a \in \mathbb{R}$ için koşulu sağlar?
:::
