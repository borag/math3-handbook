---
title: "Dört fonksiyon teoremi"
source: content/D4-probabilistic-method/08-correlation-inequalities/03-corr-four-functions.md
source_hash: "2c37be5f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Harris eşitsizliği $\mathcal{A} \cap \mathcal{B}$'yi $\mathcal{A}$ ve $\mathcal{B}$ ile karşılaştırır. Monoton olmayan aileler için onun yerini başka aileler alır. $[n]$'nin alt kümelerinden oluşan iki $\mathcal{A}, \mathcal{B}$ ailesi için
$$ \mathcal{A} \vee \mathcal{B} = \{ S \cup T : S \in \mathcal{A}, \ T \in \mathcal{B} \} , \qquad \mathcal{A} \wedge \mathcal{B} = \{ S \cap T : S \in \mathcal{A}, \ T \in \mathcal{B} \} , $$
olsun: *birleşimlerin* (join) ailesi ve *kesişimlerin* (meet) ailesi. Bir $\varphi \colon \mathcal{P}([n]) \to [0, \infty)$ fonksiyonu ve bir $\mathcal{A}$ ailesi için, ölçülerde olduğu gibi, $\varphi(\mathcal{A}) = \sum_{S \in \mathcal{A}} \varphi(S)$ yazın.

## Teorem

Aşağıdaki teoremin ispatı, her fonksiyonun iki değeri olduğu tek noktalı duruma dayanır.

::: lemma lem:corr-four-one (Tek noktalı durum)
$j = 0, 1$ için $\alpha_j, \beta_j, \gamma_j, \delta_j \ge 0$ olsun ve şunlar sağlansın:
$$ \alpha_0 \beta_0 \le \gamma_0 \delta_0 , \quad \alpha_0 \beta_1 \le \gamma_1 \delta_0 , \quad \alpha_1 \beta_0 \le \gamma_1 \delta_0 , \quad \alpha_1 \beta_1 \le \gamma_1 \delta_1 . $$
O zaman $(\alpha_0 + \alpha_1)(\beta_0 + \beta_1) \le (\gamma_0 + \gamma_1)(\delta_0 + \delta_1)$.
:::

::: proof
$a = \alpha_0 \beta_0$, $b = \alpha_1 \beta_1$, $c = \alpha_0 \beta_1$ ve $d = \alpha_1 \beta_0$ olsun; o zaman $ab = cd$'dir ve sol taraf $a + b + c + d$'dir. $x = \gamma_1 \delta_0$ olsun. $x = 0$ ise $c = d = 0$'dır ve sol taraf $a + b \le \gamma_0 \delta_0 + \gamma_1 \delta_1$'dir; bu da en çok sağ taraf kadardır.

$x > 0$ olsun. O zaman $\gamma_1 > 0$ ve $\delta_0 > 0$'dır ve $\gamma_0 \delta_1 = (\gamma_0 \delta_0)(\gamma_1 \delta_1)/x \ge ab/x$ olur. Demek ki sağ taraf için
$$ \gamma_0 \delta_0 + \gamma_1 \delta_1 + \gamma_1 \delta_0 + \gamma_0 \delta_1 \ge a + b + x + \frac{ab}{x} = a + b + x + \frac{cd}{x} . $$
$c \le x$ ve $d \le x$ olduğundan $x + cd/x - c - d = (x - c)(x - d)/x \ge 0$'dır. Demek ki sağ taraf en az $a + b + c + d$'dir.
:::

::: lean lem:corr-four-one
:::

Ahlswede ve Daykin'in, Ahlswede-Daykin eşitsizliği de denen **dört fonksiyon teoremi** (four functions theorem), her küme çiftindeki bir eşitsizliği her aile çifti için bir eşitsizliğe dönüştürür.

::: theorem thm:corr-four-functions (Dört fonksiyon teoremi)
$n \ge 0$ olsun ve $\alpha, \beta, \gamma, \delta \colon \mathcal{P}([n]) \to [0, \infty)$ şunu sağlasın:
$$ \alpha(S) \, \beta(T) \le \gamma(S \cup T) \, \delta(S \cap T) \qquad \text{şu kümelerin hepsi için: } S, T \subseteq [n] . $$ {#eq:corr-four-hyp}
O zaman $[n]$'nin alt kümelerinden oluşan bütün $\mathcal{A}, \mathcal{B}$ aileleri için
$$ \alpha(\mathcal{A}) \, \beta(\mathcal{B}) \le \gamma(\mathcal{A} \vee \mathcal{B}) \, \delta(\mathcal{A} \wedge \mathcal{B}) . $$ {#eq:corr-four}
:::

::: proof
Plan: $\mathcal{A} = \mathcal{B} = \mathcal{P}([n])$ durumuna indirgemek, sonra $n$ üzerinde @lem:corr-four-one ile tümevarım kullanmak.

Önce indirgeme. $\alpha' = \alpha \, \mathbf{1}_{\mathcal{A}}$, $\beta' = \beta \, \mathbf{1}_{\mathcal{B}}$, $\gamma' = \gamma \, \mathbf{1}_{\mathcal{A} \vee \mathcal{B}}$ ve $\delta' = \delta \, \mathbf{1}_{\mathcal{A} \wedge \mathcal{B}}$ olsun. Bunlar @eq:corr-four-hyp eşitsizliğini sağlar. $S \notin \mathcal{A}$ ya da $T \notin \mathcal{B}$ ise sol taraf $0$'dır. Değilse $S \cup T \in \mathcal{A} \vee \mathcal{B}$ ve $S \cap T \in \mathcal{A} \wedge \mathcal{B}$'dir, dolayısıyla iki taraf da değerini korur. Şimdi $\alpha, \beta, \gamma, \delta, \mathcal{A}, \mathcal{B}$ için @eq:corr-four, $\alpha', \beta', \gamma', \delta'$ için $\mathcal{A} = \mathcal{B} = \mathcal{P}([n])$ durumudur.

Demek ki $\alpha(\mathcal{P}([n])) \, \beta(\mathcal{P}([n])) \le \gamma(\mathcal{P}([n])) \, \delta(\mathcal{P}([n]))$ eşitsizliğini $n$ üzerinde tümevarımla ispatlarız. $n = 0$ için bu, $S = T = \emptyset$ için @eq:corr-four-hyp eşitsizliğidir. $n \ge 1$ olsun. Her $\varphi \in \{\alpha, \beta, \gamma, \delta\}$ ve $S \subseteq [n - 1]$ için $\varphi^*(S) = \varphi(S) + \varphi(S \cup \{n\})$ olsun. O zaman $\varphi^*(\mathcal{P}([n - 1])) = \varphi(\mathcal{P}([n]))$'dir ve tümevarım varsayımı gereğince, $\mathcal{P}([n - 1])$ üzerinde $\alpha^*, \beta^*, \gamma^*, \delta^*$ için @eq:corr-four-hyp eşitsizliğini göstermek yeter.

$S, T \subseteq [n - 1]$ sabitleyin ve $S \cup \{n\}$ yerine $S + n$ yazın. @lem:corr-four-one lemmasını, $\alpha_0, \alpha_1$, $\alpha$'nın $S$ ve $S + n$'deki değerleri, $\beta_0, \beta_1$ de $\beta$'nın $T$ ve $T + n$'deki değerleri olmak üzere uygulayın. $\gamma_0, \gamma_1$ olarak $\gamma$'nın $S \cup T$ ve $S \cup T + n$'deki, $\delta_0, \delta_1$ olarak $\delta$'nın $S \cap T$ ve $S \cap T + n$'deki değerlerini alın. Lemmanın dört varsayımı, $(S, T)$, $(S, T + n)$, $(S + n, T)$ ve $(S + n, T + n)$ çiftleri için @eq:corr-four-hyp eşitsizliğidir. Örneğin $n \notin S$ olduğundan $S \cup (T + n) = S \cup T + n$ ve $S \cap (T + n) = S \cap T$'dir. Lemma $\alpha^*(S) \, \beta^*(T) \le \gamma^*(S \cup T) \, \delta^*(S \cap T)$ verir.
:::

::: lean thm:corr-four-functions
:::

@fig:corr-four-functions varsayımı elle kontrol ediyor. Burada $f$ ve $g$ artan olduğundan $\alpha(S) \beta(T) = f(S) g(T) \le f(S \cup T) \, g(S \cup T)$'dir. $16$'ya bölününce sonuç, düzgün ölçü altında $\mathbb{E}[f] \, \mathbb{E}[g] = 4 \le 4.5 = \mathbb{E}[fg]$ biçimini alır. @sec:corr-fkg kısmı bu örneği bir ispata dönüştürür.

::: figure fig:corr-four-functions {fig=d4-corr-four-functions width=1}
$\mathcal{P}([2])$ üzerindeki $\alpha = f$, $\beta = g$, $\gamma = fg$ ve $\delta = 1$ fonksiyonları; artan $f = (1, 2, 2, 3)$ ve $g = (1, 1, 3, 3)$ fonksiyonlarının değerleri $\emptyset, \{1\}, \{2\}, [2]$ üzerindedir. (a) Her kümedeki $(\alpha, \beta, \gamma, \delta)$ değerleri. (b) $16$ tane $(S, T)$ çiftinin her birinde @eq:corr-four-hyp varsayımı; $6$ eşitlik vurgu rengindedir. $\mathcal{A} = \mathcal{B} = \mathcal{P}([2])$ için sonuç $8 \cdot 8 = 64 \le 72 = 18 \cdot 4$'tür.
:::

## Log-süpermodüler fonksiyonlar

$\alpha = \beta = \gamma = \delta$ durumunun bir adı vardır.

::: definition def:corr-log-supermodular (Log-süpermodüler fonksiyon)
$n \ge 0$ olsun. Aşağıdaki eşitsizliği sağlayan bir $\varphi \colon \mathcal{P}([n]) \to [0, \infty)$ fonksiyonuna **log-süpermodüler fonksiyon** (log-supermodular function) denir:
$$ \varphi(S) \, \varphi(T) \le \varphi(S \cup T) \, \varphi(S \cap T) \qquad \text{şu kümelerin hepsi için: } S, T \subseteq [n] . $$ {#eq:corr-lsm}
$\mathcal{P}([n])$ üzerindeki bir ölçü, log-süpermodüler bir fonksiyon olduğunda log-süpermodülerdir.
:::

::: lean def:corr-log-supermodular
:::

$\varphi > 0$ olduğunda koşul, $\log \varphi(S \cup T) + \log \varphi(S \cap T) \ge \log \varphi(S) + \log \varphi(T)$ olduğunu, yani $\log \varphi$'nin *süpermodüler* olduğunu söyler. $S \subseteq T$ ise @eq:corr-lsm bir eşitliktir, dolayısıyla koşul yalnızca karşılaştırılamayan kümeler için bir şey söyler.

Her çarpım ölçüsü, @eq:corr-lsm eşitsizliğinde eşitlikle, log-süpermodülerdir. $\varphi = \mu_p$ için bir $i$ noktası @eq:corr-lsm eşitsizliğinin iki tarafına aynı çarpanı verir. Çarpan, $i \in S \cap T$ ise $p_i^2$, $i$ noktası $S, T$'nin tam olarak birindeyse $p_i (1 - p_i)$, $i$ hiçbirinde değilse $(1 - p_i)^2$'dir. Pozitif ölçüler için karşıtı da doğrudur (@exr:corr-product-lsm). $\varphi(\{1\}) \, \varphi(\{2\}) > \varphi([2]) \, \varphi(\emptyset)$ olan bir fonksiyon log-süpermodüler değildir; büyüklüğü $1$ olan kümelerin ailesinin göstergesi böyledir.

Log-süpermodüler bir $\varphi$ için, $\varphi$'nin dört kopyasıyla @thm:corr-four-functions, bütün aileler için $\varphi(\mathcal{A}) \, \varphi(\mathcal{B}) \le \varphi(\mathcal{A} \vee \mathcal{B}) \, \varphi(\mathcal{A} \wedge \mathcal{B})$ verir. $\varphi = 1$ ile bu, ailelerin büyüklükleri hakkında bir ifadedir.

::: corollary cor:corr-daykin (Daykin eşitsizliği)
$n \ge 0$ olsun. $[n]$'nin alt kümelerinden oluşan bütün $\mathcal{A}, \mathcal{B}$ aileleri için
$$ |\mathcal{A}| \, |\mathcal{B}| \le |\mathcal{A} \vee \mathcal{B}| \, |\mathcal{A} \wedge \mathcal{B}| . $$ {#eq:corr-daykin}
:::

::: proof
$\varphi = 1$ fonksiyonu, $\alpha = \beta = \gamma = \delta = \varphi$ ile @eq:corr-four-hyp eşitsizliğini sağlar ve $\varphi(\mathcal{A}) = |\mathcal{A}|$'dır. @thm:corr-four-functions teoremini uygulayın.
:::

::: lean cor:corr-daykin
:::

@fig:corr-daykin bir örnek gösteriyor. İki aşağı küme için @cor:corr-daykin, @exr:corr-daykin-downsets alıştırmasının gösterdiği gibi, Kleitman'ın @eq:corr-kleitman biçimini yeniden verir.

::: figure fig:corr-daykin {fig=d4-corr-daykin width=1}
(a) $\mathcal{P}([3])$ küpü üzerinde $\mathcal{A} = \{1, 12, 13\}$ ve $\mathcal{B} = \{2, 12, 23\}$ aileleri. (b) $\mathcal{A} \vee \mathcal{B} = \{12, 123\}$ birleşimleri ve $\mathcal{A} \wedge \mathcal{B} = \{\emptyset, 1, 2, 3, 12\}$ kesişimleri. O zaman $|\mathcal{A}| \, |\mathcal{B}| = 9 \le 2 \cdot 5$ olur.
:::

## Teoremi bir programla kontrol etmek

Paket, varsayımı $4^n$ küme çiftinin hepsinde kontrol eder ve sonra @eq:corr-four eşitsizliğinin iki tarafını karşılaştırır. Bağıl bir tolerans, çarpımların yuvarlanmasını karşılar.

::: algorithm alg:corr-check-four (Dört fonksiyon teoreminin kontrolü)
1. $[n]$'nin alt kümelerinden oluşan her $(S, T)$ çifti için $\alpha(S) \beta(T)$'yi $\gamma(S \cup T) \delta(S \cap T)$ ile karşılaştırın ve sol taraf daha büyükse bir başarısızlık kaydedin
2. $\mathcal{A} \vee \mathcal{B}$ ve $\mathcal{A} \wedge \mathcal{B}$ ailelerini oluşturun
3. varsayımın sağlanıp sağlanmadığını ve @eq:corr-four eşitsizliğinin iki tarafını döndürün
:::

```go file=examples/D4/correlation/correlation.go region=check-four
hyp = true
for s := range alpha {
    for t := range beta {
        if alpha[s]*beta[t] > gamma[s|t]*delta[s&t]*(1+tol) {
            hyp = false // a pair (S, T) breaks the hypothesis
        }
    }
}
lhs = sumOn(alpha, a) * sumOn(beta, b)
rhs = sumOn(gamma, Join(a, b)) * sumOn(delta, Meet(a, b))
return hyp, lhs, rhs
```

Test $\alpha$, $\beta$ ve $\delta$'yı rastgele çeker ve her $\gamma(C)$'yi, $S \cup T = C$ olan en büyük $\alpha(S) \beta(T)/\delta(S \cap T)$'den küçük olmayacak biçimde alır. Sonuç, rastgele ailelerle böyle $1000$ durumda geçerlidir. $\mathcal{P}([1])$ üzerindeki $\alpha = (1, 2)$ ve $\beta = \gamma = \delta = (1, 1)$ verileri varsayımı bozar ve program bunu saptar.

::: check chk:corr-four-functions
1. $\mathcal{A} = \{\emptyset\}$ ve herhangi bir $\mathcal{B}$ ailesi için $\mathcal{A} \vee \mathcal{B}$ ve $\mathcal{A} \wedge \mathcal{B}$'yi bulun. O zaman @eq:corr-daykin ne söyler?
2. $\alpha_0 = \alpha_1 = \beta_0 = \beta_1 = 1$, $\gamma = (1, 1)$ ve $\delta = (2, 0)$ için @lem:corr-four-one lemmasının dört varsayımından hangisi bozulur? Sonuç geçerli midir?
3. $\mathcal{P}([n])$ üzerindeki $\varphi(S) = 2^{|S|^2}$ fonksiyonu log-süpermodüler midir?
:::
