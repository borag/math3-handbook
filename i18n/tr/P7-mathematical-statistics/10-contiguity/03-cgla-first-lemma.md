---
title: Le Cam'ın birinci lemması
source: content/P7-mathematical-statistics/10-contiguity/03-cgla-first-lemma.md
source_hash: "a5fd88b2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki dizinin bitişik olduğunu, olabilirlik oranından ve yalnızca bir dağılım altında nasıl görebiliriz?

## Oranların limit dağılımları

İki rastgele değişkene bakarız: $P_n$ altında $dQ_n/dP_n$ oranı ve $Q_n$ altında $dP_n/dQ_n$ oranı. @eq:cgla-mean-ratio gereğince ikisinin de ortalaması en çok $1$'dir. Bu yüzden Markov eşitsizliği bütün $n$ ve $K > 0$ için şunu verir:
$$ P_n \Big( \frac{dQ_n}{dP_n} > K \Big) \le \frac1K , \qquad Q_n \Big( \frac{dP_n}{dQ_n} > K \Big) \le \frac1K . $$ {#eq:cgla-tight}
Demek ki $[0, \infty)$ üzerindeki iki dağılım dizisi sıkıdır. @thm:wconv-prokhorov gereğince her alt dizinin, boyunca oranların dağılımda yakınsadığı bir alt dizisi vardır. Oranların bir *limit dağılımı*, bir alt dizi boyunca dağılımda bir limittir.

$dQ_n/dP_n$'nin ortalaması her $n$ için $1$ olabilir ve bir limit dağılımının ortalaması yine de daha küçük olabilir. O zaman $Q_n$'nin bir parçası, oranın gittikçe büyüdüğü yerde bulunur.

::: example ex:cgla-lost-mass (Kütlenin yarısı kaçar)
$P_n = N(0, 1)$ ve $Q_n$, yoğunluğu $\frac12 \varphi_0(x - 1) + \frac12 \varphi_0(x - n)$ olan dağılım olsun. Oran şudur:
$$ \frac{dQ_n}{dP_n}(x) = \tfrac12 e^{x - 1/2} + \tfrac12 e^{n x - n^2/2} . $$
İkinci terim her $x$ için $0$'a gider. Demek ki $P_n$ altında oran, $X \sim N(0, 1)$ olmak üzere, dağılımda $V = \frac12 e^{X - 1/2}$'ye yakınsar ve $E V = \frac12$'dir. $Q_n$'nin kütlesinin öteki yarısı $x = n$ yakınındadır (@fig:cgla-first-lemma). $A_n = \{x > \frac n2\}$ kümeleri $Q_n$'nin $P_n$'ye bitişik olmadığını gösterir.
:::

::: figure fig:cgla-first-lemma {fig=p7-cgla-first-lemma width=0.98 panels=2}
@ex:cgla-lost-mass içindeki kaybolan kütle. (a) $P_n$'nin yoğunluğu (düz) ve $n = 5$ için $Q_n$'ninki (kesikli). (b) $dQ_n/dP_n$'nin en çok $K$ olmasının $Q_n$ altındaki olasılığı, $\ln K$'ye karşı, $n = 3$ (noktalı) ve $n = 5$ (kesikli) için. Düz eğri $n \to \infty$ için limittir. $V$ limit dağılımının ortalaması olan $\frac12$'nin altında kalır.
:::

## Lemma

Sıradaki teorem **Le Cam'ın birinci lemması**dır (Le Cam's first lemma).

::: theorem thm:cgla-first-lemma (Le Cam'ın birinci lemması) {lean="none: not in Mathlib; contiguity has no definition there"}
Aşağıdaki ifadeler denktir.

1. $Q_n$, $P_n$'ye bitişiktir.
2. $dP_n/dQ_n$'nin $Q_n$ altındaki her $U$ limit dağılımının $0$'da kütlesi yoktur: $P(U = 0) = 0$.
3. $dQ_n/dP_n$'nin $P_n$ altındaki her $V$ limit dağılımının ortalaması $E V = 1$'dir.
4. Her $m$ ve değerleri $\mathbb{R}^m$'de olan bütün $T_n$ istatistikleri için: $P_n$ altında olasılıkta $T_n \to 0$ ise, $Q_n$ altında da olasılıkta $T_n \to 0$ olur.
:::

::: proof
$p_n$ ve $q_n$, $P_n$ ve $Q_n$'nin $P_n + Q_n$'ye göre yoğunlukları olsun ve $L_n = dQ_n/dP_n$ ile $M_n = dP_n/dQ_n$ olsun.

$1 \Rightarrow 2$. Bir alt dizi boyunca $Q_n$ altında $M_n \Rightarrow U$ olsun. $j = 1, 2, \ldots$ için $[0, \frac1j)$ kümesi $[0, \infty)$ içinde açıktır. Bu yüzden @thm:wconv-portmanteau gereğince, alt dizideki bütün $n \ge n_j$'ler için $Q_n(M_n < \frac1j) \ge P(U = 0) - \frac1j$ olan $n_1 < n_2 < \cdots$ sayıları vardır. Alt dizideki $n_j \le n < n_{j + 1}$ olan $n$'ler için $A_n = \{ q_n > 0, \, p_n < \frac1j q_n \}$ olsun. Bütün öteki $n$'ler için $A_n = \emptyset$ olsun. O zaman $P_n(A_n) \le \frac1j Q_n(A_n) \le \frac1j$'dir, dolayısıyla $P_n(A_n) \to 0$ olur. Bitişiklik gereğince $Q_n(A_n) \to 0$'dır. Ama alt dizideki $n$'ler için $Q_n(A_n) \ge P(U = 0) - \frac1j$'dir. Demek ki $P(U = 0) = 0$'dır.

$2 \Rightarrow 3$. $Q_n$'nin büyük $L_n$'deki kütlesi, küçük $M_n$'deki kütledir. Bir alt dizi boyunca $P_n$ altında $L_n \Rightarrow V$ olsun. Bunun, boyunca $Q_n$ altında $M_n \Rightarrow U$ da olan bir alt dizisini alırız. @eq:cgla-split gereğince şu sağlanır:
$$ E_{P_n} \big[ L_n \, \mathbf{1} \{ L_n > K \} \big] = Q_n \big( 0 < M_n < \tfrac1K \big) \le Q_n \big( M_n \le \tfrac1K \big) . $$
$[0, \frac1K]$ kümesi kapalıdır. Demek ki sağ tarafın üst limiti en çok $P(U \le \frac1K)$'dir. $K \to \infty$ için bu, $P(U = 0) = 0$'a gider. Her bir $L_n$ integrallenebilirdir, dolayısıyla alt dizideki $L_n$'ler düzgün integrallenebilirdir. Aynı biçimde $E_{P_n} L_n = 1 - Q_n(M_n = 0) \to 1$ olur. @prop:wconv-ui-means gereğince $E V = \lim E_{P_n} L_n = 1$'dir.

$3 \Rightarrow 1$. $P_n(A_n) \to 0$ olduğunu, ama $Q_n(A_n)$'nin $0$'a gitmediğini varsayın. O zaman $Q_n(A_n) \ge \varepsilon$ olan bir $\varepsilon > 0$ ve bir alt dizi, onun da boyunca $P_n$ altında $L_n \Rightarrow V$ olan bir alt dizisi vardır. Her $K > 0$ için @eq:cgla-split şunu verir:
$$ \begin{aligned} Q_n(A_n) &= 1 - Q_n(A_n^c) \le 1 - E_{P_n} \big[ \mathbf{1}_{A_n^c} \min(L_n, K) \big] \\ &\le 1 - E_{P_n} \min(L_n, K) + K P_n(A_n) . \end{aligned} $$
$\min(x, K)$ fonksiyonu sınırlı ve süreklidir. Demek ki sağ taraf $1 - E \min(V, K)$'ye gider. $K \to \infty$ için bu sayı, monoton yakınsaklık gereğince $1 - E V = 0$'a gider. Bu, $Q_n(A_n) \ge \varepsilon$ ile çelişir.

$1 \Leftrightarrow 4$. $Q_n$, $P_n$'ye bitişikse ve $P_n(\lvert T_n \rvert > \varepsilon) \to 0$ ise $Q_n(\lvert T_n \rvert > \varepsilon) \to 0$ olur. Karşıtı için $P_n(A_n) \to 0$ ve $T_n = \mathbf{1}_{A_n}$ olsun. O zaman $P_n$ altında, dolayısıyla $Q_n$ altında da olasılıkta $T_n \to 0$ olur, yani $Q_n(A_n) \to 0$'dır.
:::

Tek bir limit dağılımı soruyu iki yönde de cevaplar. $P_n$ altında $dQ_n/dP_n \Rightarrow V$ ise, ifade 3 ve dizilerin rolleri değiştirilmiş olarak ifade 2 şunları söyler:

- $Q_n$ ancak ve ancak $E V = 1$ ise $P_n$'ye bitişiktir;
- $P_n$ ancak ve ancak $P(V > 0) = 1$ ise $Q_n$'ye bitişiktir.

@ex:cgla-lost-mass içinde $V > 0$'dır, ama $E V = \frac12$'dir. Demek ki $P_n$, $Q_n$'ye bitişiktir ve karşıtı yanlıştır. @ex:cgla-not-contiguous içindeki düzgün dağılımlar için oran, $P_n$ altında $(1 + \frac hn)^{-n}$ sabitidir, dolayısıyla $V = e^{-h}$'dir.

İfade 4, $P_n$ altında bir $o_P(1)$ hatasının $Q_n$ altında da bir $o_P(1)$ olduğunu söyler. Burada $o_P(1)$, olasılıkta $0$'a giden herhangi bir rastgele vektörün yerine geçer.

## Normal durum

Büyük örneklemler için oranın logaritması sık sık neredeyse normaldir. $\ln 0 = - \infty$ yazarız. $\ln (dQ_n/dP_n)$ dağılımda, değerleri sonlu bir rastgele değişkene yakınsıyorsa, $dQ_n/dP_n = 0$ olmasının $P_n$ altındaki olasılığı $0$'a gider.

::: corollary cor:cgla-log-normal (Normal logaritma) {lean="none: rests on thm:cgla-first-lemma"}
$\sigma \ge 0$ olmak üzere, $P_n$ altında $\ln \frac{dQ_n}{dP_n} \Rightarrow N(\mu, \sigma^2)$ olsun.

1. $P_n$, $Q_n$'ye bitişiktir ve $\mu \le - \frac12 \sigma^2$'dir.
2. $Q_n$ ancak ve ancak $\mu = - \frac12 \sigma^2$ ise $P_n$'ye bitişiktir. Bu durumda diziler karşılıklı bitişiktir.
:::

::: proof
Üstel fonksiyon süreklidir, dolayısıyla $W \sim N(\mu, \sigma^2)$ ile $dQ_n/dP_n \Rightarrow V = e^W$ olur. $V > 0$ olduğundan $P_n$, $Q_n$'ye bitişiktir. Ortalama, $\sigma = 0$ için de, $E V = e^{\mu + \sigma^2/2}$'dir. Her $K$ için $E \min(V, K) = \lim_n E_{P_n} \min(L_n, K) \le 1$'dir, dolayısıyla $E V \le 1$'dir. Bu, madde 1'deki eşitsizliktir. $E V = 1$ de ancak ve ancak $\mu = - \frac12 \sigma^2$ ise sağlanır.
:::

::: example ex:cgla-coin (Para için logaritma)
$P_n$, hilesiz bir paranın $n$ atışının, $Q_n$ de tura olasılığı $\frac12 + \frac{h}{\sqrt n}$ olan $n$ atışın dağılımı olsun. $S$ tura sayısı ve $\delta = 2h/\sqrt n$ ile oranın logaritması $S \ln (1 + \delta) + (n - S) \ln (1 - \delta)$'dır. $Z_n = (S - \frac n2)/(\frac12 \sqrt n)$ ile bu şudur:
$$ \ln \frac{dQ_n}{dP_n} = \frac n2 \ln \big( 1 - \delta^2 \big) + \frac{\sqrt n}{2} Z_n \ln \frac{1 + \delta}{1 - \delta} . $$
İlk terim $-2 h^2$'ye, $Z_n$'nin çarpanı $2h$'ye gider. Merkezî limit teoremi ve @thm:wconv-slutsky gereğince logaritma, $Z \sim N(0, 1)$ ile, dağılımda $2 h Z - 2 h^2$'ye yakınsar. Bunun dağılımı $N(-2h^2, 4h^2)$'dir. Demek ki diziler karşılıklı bitişiktir. $n = 100$ ve $h = 1$ için logaritmanın ortalaması $-2.041$, standart sapması $2.027$'dir; bunlar $-2$ ve $2$ limitlerine yakındır.
:::

::: check chk:cgla-first-lemma
1. $P_n$ altında $dQ_n/dP_n \Rightarrow V$ olsun; burada $V$, her biri $\frac12$ olasılıkla $0$ ya da $2$'dir. Diziler hangi yönlerde bitişiktir?
2. $P_n$ altında $\ln (dQ_n/dP_n) \Rightarrow N(-1, 1)$ olsun. Limitte ne kadar kütle kaybolur?
3. $2 \Rightarrow 3$ adımı ifade 2'yi nerede kullanır?
:::
