---
title: Koşullu bağımsızlık
source: content/P3-probability-theory/09-conditional-expectations/05-cexp-conditional-independence.md
source_hash: "65923e69"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir makine madenî paralar üretiyor ve her paranın $(0, 1)$ üzerinde düzgün dağılan kendi yanlılığı $U$ var. Bir para alın ve onu tekrar tekrar atın. Go fonksiyonu `BiasRuns`, $1$ tohumuyla $10^6$ parayı simüle eder ve her parayı altı kez atar. Her atış $\frac12$ olasılıkla turadır. İlk iki atışın ikisi de tura olan çalıştırmaların oranı $\frac14$ değil, $0.33278$'dir. İlk beş atışı tura olan çalıştırmalar arasında altıncı atış $0.85673$ oranında turadır. Demek ki atışlar bağımsız değildir: turalar bir sonraki turayı daha olası kılar. Yanlılık verildiğinde ise atışlar bağımsızdır. Bu kısım “bilgi verildiğinde bağımsız” ifadesini kesin hâle getirir.

::: definition def:cexp-conditional-independence (Koşullu bağımsızlık)
$\mathcal{A}$, $\mathcal{B}$ ve $\mathcal{G}$, $\mathcal{F}$ içinde σ-cebirler olsun. Şu koşul sağlanıyorsa $\mathcal{A}$ ve $\mathcal{B}$, $\mathcal{G}$ verildiğinde **koşullu bağımsız**dır (conditionally independent):
$$ \mathbb{P}(A \cap B \mid \mathcal{G}) = \mathbb{P}(A \mid \mathcal{G}) \, \mathbb{P}(B \mid \mathcal{G}) \qquad \text{şu olayların hepsi için: } A \in \mathcal{A}, \ B \in \mathcal{B} . $$
Rastgele elemanların σ-cebirleri $\mathcal{G}$ verildiğinde koşullu bağımsızsa, bu rastgele elemanlara da $\mathcal{G}$ verildiğinde koşullu bağımsız denir. İkiden çok σ-cebir için, çarpım kuralı her sonlu alt aile için istenir.
:::

$\mathcal{G} = \{\emptyset, \Omega\}$ için bu, bağımsızlıktır. İkinci bir biçim şunu söyler: $\mathcal{G}$ bilindiğinde $\mathcal{B}$, $\mathcal{A}$ hakkında hiçbir şey eklemez.

::: proposition prop:cexp-ci-forms (Koşullu bağımsızlığın ikinci bir biçimi)
$\mathcal{A}$ ve $\mathcal{B}$, ancak ve ancak şu koşul sağlanıyorsa $\mathcal{G}$ verildiğinde koşullu bağımsızdır:
$$ \mathbb{P}\big(A \bigm| \sigma(\mathcal{G}, \mathcal{B})\big) = \mathbb{P}(A \mid \mathcal{G}) \qquad \text{şu olayların hepsi için: } A \in \mathcal{A} . $$
:::

::: proof
Formülün geçerli olduğunu varsayın. $A \in \mathcal{A}$ ve $B \in \mathcal{B}$ için kule kuralı ve bilinenin dışarı alınması şunu verir:
$$ \mathbb{P}(A \cap B \mid \mathcal{G}) = \mathbb{E}\big[\mathbf{1}_B \, \mathbb{P}(A \mid \sigma(\mathcal{G}, \mathcal{B})) \bigm| \mathcal{G}\big] = \mathbb{E}\big[\mathbf{1}_B \, \mathbb{P}(A \mid \mathcal{G}) \bigm| \mathcal{G}\big] = \mathbb{P}(A \mid \mathcal{G}) \, \mathbb{P}(B \mid \mathcal{G}) . $$
Tersine, çarpım kuralının geçerli olduğunu varsayın ve $A \in \mathcal{A}$ seçin. $Y = \mathbb{P}(A \mid \mathcal{G})$ değişkeni $\sigma(\mathcal{G}, \mathcal{B})$-ölçülebilirdir. $G \in \mathcal{G}$ ve $B \in \mathcal{B}$ için
$$ \mathbb{E}[Y \mathbf{1}_{G \cap B}] = \mathbb{E}\big[Y \mathbf{1}_G \, \mathbb{P}(B \mid \mathcal{G})\big] = \mathbb{E}\big[\mathbf{1}_G \, \mathbb{P}(A \cap B \mid \mathcal{G})\big] = \mathbb{P}(A \cap B \cap G) . $$
İlk adım beklenen değerin içinde $\mathcal{G}$ üzerine koşullar, ikinci adım çarpım kuralıdır. $G \cap B$ kümeleri $\Omega$'yı içeren ve $\sigma(\mathcal{G}, \mathcal{B})$'yi üreten bir π-sistemi oluşturur. @prop:cexp-independent ispatındaki gibi, @thm:pspace-law-unique, $\mathbb{P}(A) > 0$ olduğunda $\mathbb{E}[Y \mathbf{1}_C] = \mathbb{P}(A \cap C)$ eşitliğini bütün $C \in \sigma(\mathcal{G}, \mathcal{B})$ için genişletir. $\mathbb{P}(A) = 0$ ise formülün iki tarafı da $0$'dır.
:::

## Rastgele yanlılığa sahip para

$U$, $(0, 1)$ üzerinde düzgün olsun ve $X_1, X_2, \ldots$ değişkenleri $0$ ve $1$ değerlerini alsın; her $n$ ve her $x \in \{0, 1\}^n$ için
$$ \mathbb{P}(X_1 = x_1, \ldots, X_n = x_n \mid U) = U^{k} (1 - U)^{n - k} , \qquad k = x_1 + \cdots + x_n , $$ {#eq:cexp-bias-model}
olsun. Böyle bir dizi vardır. Bağımsız düzgün $U, V_1, V_2, \ldots$ alın ve $X_i = \mathbf{1}\{V_i < U\}$ koyun. Bir Borel kümesi $B$ için $(U, V_1, \ldots, V_n)$'nin çarpım dağılımı (@prop:indep-product-law) ve Tonelli teoremi (N6, @thm:fub-tonelli) $\mathbb{P}(X_1 = x_1, \ldots, X_n = x_n, U \in B) = \int_B u^k (1 - u)^{n - k} \, du$ verir; bu da @eq:cexp-bias-model eşitliğidir. @eq:cexp-bias-model gereğince $X_i$'ler $\sigma(U)$ verildiğinde koşullu bağımsızdır ve her biri $U$ olasılığıyla turadır.

::: proposition prop:cexp-random-bias (Rastgele yanlılığa sahip para)
$S_n = X_1 + \cdots + X_n$ olsun.

1. $k = x_1 + \cdots + x_n$ olmak üzere $\mathbb{P}(X_1 = x_1, \ldots, X_n = x_n) = \dfrac{k! \, (n - k)!}{(n + 1)!}$. Yani $(X_1, \ldots, X_n)$'nin dağılımı yalnızca $k$'ye bağlıdır ve $k = 0, \ldots, n$ için $\mathbb{P}(S_n = k) = \frac{1}{n + 1}$.
2. $\mathbb{P}(X_1 = X_2 = 1) = \frac13$, dolayısıyla $X_1$ ve $X_2$ bağımsız değildir.
3. $\mathbb{P}(X_{n+1} = 1 \mid X_1, \ldots, X_n) = \dfrac{S_n + 1}{n + 2}$.
4. $X_1, \ldots, X_n$ verildiğinde $U$'nun dağılımının $(0, 1)$ üzerindeki yoğunluğu $\dfrac{(n + 1)!}{S_n! \, (n - S_n)!} \, u^{S_n} (1 - u)^{n - S_n}$'dir: parametreleri $S_n + 1$ ve $n - S_n + 1$ olan beta dağılımı.
:::

::: proof
1. @eq:cexp-bias-model eşitliğinde beklenen değer alın ve $\int_0^1 u^k (1 - u)^{n - k} \, du = \frac{k! \, (n - k)!}{(n + 1)!}$ beta integralini kullanın. $k$ tane 1 içeren $\binom{n}{k}$ dizi vardır ve $\binom{n}{k} \frac{k! (n - k)!}{(n + 1)!} = \frac{1}{n + 1}$.

2. Bu, 1. maddenin $n = k = 2$ için hâlidir. $\mathbb{P}(X_1 = 1) = \frac12$ olduğundan çarpım kuralı $\frac14$ verirdi.

3. $(X_1, \ldots, X_n)$ değişkeni kesiklidir. 1. madde gereğince, $k$ tane 1 içeren $\{X_1 = x_1, \ldots, X_n = x_n\}$ olayında koşullu olasılık şudur:
$$ \frac{(k + 1)! \, (n - k)!/(n + 2)!}{k! \, (n - k)!/(n + 1)!} = \frac{k + 1}{n + 2} . $$

4. $t \in (0, 1)$ için, $G = \{U \le t\}$ ile @eq:cexp-defining ve @eq:cexp-bias-model eşitlikleri $\mathbb{P}(U \le t, X_1 = x_1, \ldots, X_n = x_n) = \int_0^t u^k (1 - u)^{n - k} \, du$ verir. 1. maddeye bölün.
:::

Simülasyon bununla uyuşur: $\frac13$'e karşı $0.33278$ ve $\frac{6}{7} = 0.85714$'e karşı $0.85673$. 3. madde, Laplace'ın ardışıklık kuralıdır; Laplace bunu güneşin yarın doğma olasılığını hesaplamak için kullanmıştır [@laplace1814]. 1. madde gereğince $(X_1, \ldots, X_n)$'nin dağılımı atışlar permüte edildiğinde değişmez. @exr:cexp-exchangeable bunu ele alır.

@fig:cexp-random-bias hikâyenin iki yüzünü gösteriyor. Bir çalıştırmadaki tura oranı paranın yanlılığına oturur ve bu yanlılık çalıştırmadan çalıştırmaya değişir. Atışlar verildiğinde ise yanlılığın dağılımı bu oranın yakınında toplanır.

::: figure fig:cexp-random-bias {fig=p3-cexp-random-bias width=1.0 panels=2}
Düzgün rastgele yanlılığa sahip paralar. (a) Beş para için $n$'ye karşı tura oranı $S_n/n$; her paranın yanlılığı kesikli çizgiyle gösterilmiştir. Limitler farklıdır, bu yüzden atışlar bağımsız değildir. (b) Bir paranın atışları verildiğinde $U$'nun koşullu dağılımının yoğunluğu; $0$, $5$ ve $50$ atıştan sonra (@prop:cexp-random-bias içindeki 4. madde). Kesikli çizgi paranın yanlılığıdır.
:::

## Markov özelliği

Koşullu bağımsızlık, Markov özelliğinin dilidir. $(X_n)$, $S$ sayılabilir kümesi üzerinde $P$ geçiş matrisli bir Markov zinciri (P1, @def:markov-chain) olsun ve $\mathcal{F}_n = \sigma(X_0, \ldots, X_n)$ alın. $\Omega$'nın $(X_0, \ldots, X_n)$ değerlerine göre bölüntüsü $\mathcal{F}_n$'yi üretir ve olasılığı pozitif her hücrede @eq:markov-property eşitliği $\mathbb{P}(X_{n+1} = j \mid \mathcal{F}_n) = P(X_n, j)$ verir. Sağ taraf $\sigma(X_n)$-ölçülebilirdir, bu yüzden kule kuralı gereğince aynı zamanda $\mathbb{P}(X_{n+1} = j \mid X_n)$'ye eşittir. Şimdi $n \ge 1$ için, $\mathcal{G} = \sigma(X_n)$ ve $\mathcal{B} = \mathcal{F}_{n-1}$ ile @prop:cexp-ci-forms şunu söyler: bir sonraki durum, şimdiki durum verildiğinde geçmişten koşullu bağımsızdır. Bölüm 12 bunu bütün geleceğe genişletir.

::: check chk:cexp-conditional-independence
1. Herhangi $\mathcal{A}$ ve $\mathcal{B}$'nin $\mathcal{G} = \mathcal{F}$ verildiğinde koşullu bağımsız olduğunu gösterin.
2. Rastgele yanlılığa sahip para için $\mathbb{P}(S_3 = 3)$ ve $\mathbb{P}(X_4 = 1 \mid S_3 = 3)$ değerlerini bulun.
3. @prop:cexp-random-bias içindeki 3. maddede, hepsi tura gelen $n$ atıştan sonra tura gelme olasılığı $n \to \infty$ iken nedir?
:::
