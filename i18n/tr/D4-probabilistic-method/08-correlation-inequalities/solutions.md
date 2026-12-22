---
title: "Çözümler"
source: content/D4-probabilistic-method/08-correlation-inequalities/solutions.md
source_hash: "d5ab973a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:corr-opening
1. Evet. Daha büyük bir küme, $1, 2, 3$ noktalarından en az aynılarını içerir. $4$'ü içermeyen kümeler bir aşağı küme oluşturur, çünkü $4$'ü içermeyen bir kümenin bir alt kümesi de $4$'ü içermez.
2. $n = 2$, $\mathcal{U} = \{S : 1 \in S\}$ ve $\mathcal{D} = \{S : 2 \notin S\}$ olsun. O zaman $\mathcal{U} \cap \mathcal{D} = \{\{1\}\}$. Bu, $[2]$'yi içermediğinden yukarı küme değildir, $\emptyset$'yi içermediğinden aşağı küme de değildir.
3. $A$ artan, $B$ azalandır. $\mathbb{P}_p(A) = 1 - (1 - p)^3$, $\mathbb{P}_p(B) = 1 - p$ ve $\mathbb{P}_p(A \cap B) = (1 - p)\big(1 - (1 - p)^2\big)$'dir. Fark $(1 - p)\big((1 - p)^3 - (1 - p)^2\big) = -p (1 - p)^3 \le 0$'dır, dolayısıyla negatif korelasyonludurlar; $0 < p < 1$ için eşitsizlik kesindir.
:::

::: answer chk:corr-harris
1. $\mu_p(S) = (1 - q) \, \mu_{p'}(S)$ ve $\mu_p(S \cup \{n\}) = q \, \mu_{p'}(S)$ eşitliklerinde. Küpün iki yarısı da aynı $\mu_{p'}$ ölçüsünü taşır. Bu yüzden tümevarım varsayımı her yarıya uygulanır ve $a_0 \le a_1$ ile $b_0 \le b_1$, bir ölçü altındaki beklenen değerleri karşılaştırır.
2. $|\mathcal{A}| = |\mathcal{B}| = 2$ ve $\mathcal{A} \cap \mathcal{B} = \{[2]\}$'dir, dolayısıyla $4 \cdot 1 \ge 2 \cdot 2$. Bu bir eşitliktir: iki olay farklı noktalara bağlıdır ve düzgün ölçü altında bağımsızdır.
3. Bağlantılılık artan, “üçgen yoktur” azalandır, dolayısıyla @prop:corr-decreasing gereğince negatif korelasyonludurlar.
:::

::: answer chk:corr-four-functions
1. $\mathcal{A} \vee \mathcal{B} = \mathcal{B}$'dir ve $\mathcal{B}$ boş değilse $\mathcal{A} \wedge \mathcal{B} = \{\emptyset\}$'dir. O zaman @eq:corr-daykin $|\mathcal{B}| \le |\mathcal{B}|$ biçimini alır; bu bir eşitliktir.
2. Sonuncusu: $\alpha_1 \beta_1 = 1 > 0 = \gamma_1 \delta_1$. $\gamma_0 \delta_0 = \gamma_1 \delta_0 = 2$ olduğundan öteki üçü sağlanır. $(1 + 1)(1 + 1) \le (1 + 1)(2 + 0)$ sonucu eşitlikle geçerlidir, dolayısıyla lemma yalnızca yeterli bir koşul verir.
3. Evet. $a = |S \cap T|$, $s = |S|$ ve $t = |T|$ olsun, dolayısıyla $|S \cup T| = s + t - a$. O zaman $(s + t - a)^2 + a^2 - s^2 - t^2 = 2 (s - a)(t - a) \ge 0$'dır ve bu, $2$ tabanında logaritma alındıktan sonra @eq:corr-lsm eşitsizliğidir.
:::

::: answer chk:corr-fkg
1. $\mathcal{P}([2])$ üzerindeki düzgün ölçü, $p = (1/2, 1/2)$ ile $\mu_p$'dir, dolayısıyla log-süpermodülerdir. $\{1\}$ ve $\{2\}$ üzerindeki düzgün ölçü böyle değildir: $\mu(\{1\}) \, \mu(\{2\}) = 1/4$'tür, ama $\mu([2]) \, \mu(\emptyset) = 0$'dır.
2. $a \le b$ ve $c \le d$ eşitsizliklerinin çarpımı, $ac \le bd$'yi yalnızca $0$'dan küçük olmayan sayılar için verir. Örneğin $-2 \le 1$ iki kez alınırsa $4 \le 1$ verir, bu ise yanlıştır.
3. $2 \in S$ olayının ağırlığı $1 + 2 + 2 + 4 = 9$, $1 \notin S$ olayının ağırlığı $1 + 1 + 1 + 2 = 5$, ikisinin birlikte ağırlığı $1 + 2 = 3$'tür. Demek ki $\mu(\text{ikisi de}) = 3/13 = 39/169 < 45/169$ ve @thm:corr-fkg teoreminin $f$ ve $-g$ için dediği gibi negatif korelasyonludurlar.
:::

::: answer chk:corr-random-graphs
1. Negatif. Bağlantılılık artandır; düzlemsel bir çizgenin her alt çizgesi düzlemsel olduğundan düzlemsellik azalandır. @prop:corr-decreasing önermesini uygulayın.
2. $[4]$'te büyüklüğü en az $3$ olan iki kümenin en az $3 + 3 - 4 = 2$ ortak noktası vardır. Ailede $5$ küme, maksimal bir kesişen ailede ise $2^3 = 8$ küme vardır, dolayısıyla aile maksimal değildir. Örneğin $\{1, 2\}$, ailenin her kümesiyle kesişir.
3. Evet. $\mu(S) \, \mu(T) = 1/16$'dır, ama $\mu(S \cup T) \, \mu(S \cap T) = \mu([3]) \, \mu(\{1\}) = 0$'dır.
:::

::: answer chk:corr-bk
1. Her zaman $\mathcal{A} \square \mathcal{D} \subseteq \mathcal{A} \cap \mathcal{D}$'dir. $S \in \mathcal{A} \cap \mathcal{D}$, $K = S$ ve $L = [n] \setminus S$ olsun. $T \cap K = S \cap K$ olan bir $T$ kümesi $S$'yi içerir, dolayısıyla $T \in \mathcal{A}$. $T \cap L = S \cap L = \emptyset$ olan bir $T$ kümesi $S$'nin içindedir, dolayısıyla $T \in \mathcal{D}$.
2. $S$, ayrık $K \ni 1$ ve $L \ni 2$ kümelerini içermelidir, dolayısıyla $\mathcal{A} \square \mathcal{B} = \{S : 1, 2 \in S\} = \mathcal{A} \cap \mathcal{B}$. @eq:corr-bk eşitsizliğinin iki tarafı da $p_1 p_2$'dir.
3. Tam olarak iki yukarı küme için: $\mathcal{A} = \emptyset$ ve $\mathcal{A} = \mathcal{P}([n])$. İkincisi için $K = L = \emptyset$ alın. Öteki durumlarda $\emptyset \notin \mathcal{A} \ne \emptyset$'dir. $S$, $\mathcal{A}$'nın minimal bir kümesi olsun. $\mathcal{A}$'nın $S$ içindeki ayrık iki kümesinin ikisi de $S$'ye eşit olurdu; $S \ne \emptyset$ olduğundan $S \notin \mathcal{A} \square \mathcal{A}$'dır.
:::

::: answer chk:corr-limits
1. $ac$'yi içeren ağaçlar, $\{ac, x, y\}$ kümelerinin $6 - 2 = 4$'üdür, dolayısıyla $\mathbb{P}(ac \in T) = 1/2$. $ab$ ve $ac$ ile birlikte üçüncü ayrıt $cd$ ya da $da$'dır, dolayısıyla birlikte bulunma olasılığı $2/8 = 1/4 < 5/16$'dır.
2. Ayrık ayrıtlardan oluşan üç ikili, $\{12, 34\}$, $\{13, 24\}$ ve $\{14, 23\}$; bunlar için $1/3 > 1/9$'dur. Ortak köşesi olan iki ayrıtın birlikte bulunma olasılığı $0$'dır.
3. Birbirinden farklı iki $S, T$ ağacı $\mu(S) \, \mu(T) = 1/64$ verir. $S \cup T$ birleşiminin en az $4$ ayrıtı vardır, dolayısıyla bir ağaç değildir ve $\mu(S \cup T) = 0$'dır.
:::

## Çözümler ve ipuçları

::: solution exr:corr-list-upsets
Altı tane vardır: $\emptyset$, $\{[2]\}$, $\{\{1\}, [2]\}$, $\{\{2\}, [2]\}$, $\{\{1\}, \{2\}, [2]\}$ ve $\mathcal{P}([2])$. Bunlardan yalnızca $\emptyset$ ve $\mathcal{P}([2])$ aynı zamanda aşağı kümedir. Boş olmayan bir aşağı küme $\emptyset$'yi içerir ve $\emptyset$'yi içeren bir yukarı küme her kümeyi içerir.
:::

::: solution exr:corr-harris-g3
$\mathbb{P}_p(A) = 1 - (1 - p)^3$ ve $\mathbb{P}_p(B) = 3p^2 (1 - p) + p^3 = 3p^2 - 2p^3$. $B \subseteq A$ olduğundan $\mathbb{P}_p(A \cap B) = \mathbb{P}_p(B)$. Fark $\mathbb{P}_p(B) \big(1 - \mathbb{P}_p(A)\big) = (3p^2 - 2p^3)(1 - p)^3 \ge 0$'dır. Fark ancak ve ancak $p = 0$ ya da $p = 1$ ise $0$'dır.
:::

::: solution exr:corr-daykin-check
Birleşimler $\{1\}$ ve $[2]$, kesişimler $\{1\}$, $\emptyset$ ve $\{2\}$'dir. Demek ki $|\mathcal{A}| \, |\mathcal{B}| = 4 \le 2 \cdot 3 = 6$. $\mathcal{A} = \mathcal{B} = \{S\}$ için iki taraf da $1$'dir.
:::

::: solution exr:corr-tree-edges
Her ağaçta $6$ ayrıtın $3$'ü vardır ve $K_4$'ün simetrileri her ayrıtı öteki her ayrıta götürür. Demek ki $\mathbb{P}(e \in T) = 1/2$. $e = 12$ olsun. $f = 13$ ile, $23$ bir üçgen kapattığından üçüncü ayrıt $14$, $24$, $34$'ten biridir, dolayısıyla olasılık $3/16 < 1/4$'tür. $f = 34$ ile, öteki $4$ ayrıtın her biri bu ikisini birleştirir, dolayısıyla olasılık $4/16 = 1/4$'tür; bu, @eq:corr-spanning-tree eşitsizliğinde bir eşitliktir.
:::

::: solution exr:corr-conditioning
@prop:corr-decreasing gereğince $\mathbb{P}_p(Q \cap R) \le \mathbb{P}_p(Q) \, \mathbb{P}_p(R)$. $\mathbb{P}_p(R)$'ye bölün. Bağlantılılık artan, düzlemsellik azalandır. $p < 1$ için boş çizge $\mathbb{P}_p(\text{düzlemsel}) > 0$ verir. Demek ki $\mathbb{P}_p(\text{bağlantılı} \mid \text{düzlemsel}) \le \mathbb{P}_p(\text{bağlantılı})$.
:::

::: solution exr:corr-product-mixed
$n = 1$, $p_1 = 1/2$, $k = 2$, $\mathcal{U}_1 = \mathcal{U}_2 = \{\{1\}\}$ ve $l = 1$, $\mathcal{D}_1 = \mathcal{P}([1])$ olsun. Sol taraf $1/2$, çarpım $1/4$'tür. Yukarı kümelerin kesişimi bir yukarı küme, aşağı kümelerin kesişimi bir aşağı kümedir. Bu yüzden $\bigcap_i \mathcal{U}_i$ ve $\bigcap_j \mathcal{D}_j$ için @prop:corr-decreasing doğru sınırı verir.
:::

::: solution exr:corr-daykin-downsets
$S \in \mathcal{A}$ ve $T \in \mathcal{B}$ ise $S \cap T$, $S$'nin ve $T$'nin içindedir, dolayısıyla iki aşağı kümenin ikisindedir. Tersine, $S \in \mathcal{A} \cap \mathcal{B}$, $S \cap S$'dir. Demek ki $\mathcal{A} \wedge \mathcal{B} = \mathcal{A} \cap \mathcal{B}$. O zaman @eq:corr-daykin ve $|\mathcal{A} \vee \mathcal{B}| \le 2^n$ sınırı verir; bu, @eq:corr-kleitman eşitsizliğidir.
:::

::: solution exr:corr-product-lsm
$\psi = \mu / \mu(\emptyset)$ olsun. Ayrık $S$ ve $T$ için eşitlik $\psi(S) \, \psi(T) = \psi(S \cup T)$ biçimindedir. $|S|$ üzerinde tümevarımla, $r_i = \psi(\{i\}) > 0$ ile $\psi(S) = \prod_{i \in S} r_i$ olur. $p_i = r_i/(1 + r_i)$ koyun; bu $(0, 1)$'dedir. Toplam kütle $1 = \mu(\emptyset) \prod_i (1 + r_i)$'dir, dolayısıyla $\mu(\emptyset) = \prod_i (1 - p_i)$. O zaman $\mu(S) = \prod_{i \in S} p_i \prod_{i \notin S} (1 - p_i)$ olur.
:::

::: solution exr:corr-holley-monotone
@eq:corr-holley koşulunun iki tarafı da $i$ noktaları üzerinden çarpımlardır. $i$, $S$ ile $T$'nin ikisinde birdense ya da hiçbirinde değilse iki çarpan eşittir. $i \in T \setminus S$ ise iki çarpan da $(1 - p_i) \, q_i$'dir. $i \in S \setminus T$ ise sol çarpan $p_i (1 - q_i)$, sağ çarpan $(1 - p_i) \, q_i$'dir ve $p_i (1 - q_i) \le (1 - p_i) \, q_i$, $p_i \le q_i$ demektir. Bütün çarpanlar en az $0$'dır, dolayısıyla eşitsizliklerin çarpımı @eq:corr-holley koşuludur. Sonra @thm:corr-holley teoremini uygulayın.
:::

::: solution exr:corr-bk-example
İki aile de yukarı kümedir. Bir küme, $x \ne y$ olan bir $x \in \{1, 2\}$ ve bir $y \in \{2, 3\}$ içerdiğinde $\mathcal{A} \square \mathcal{B}$'dedir. Demek ki $\mathcal{A} \square \mathcal{B}$, en az $2$ elemanı olan kümelerin ailesidir ve $\mu_p = 3p^2 - 2p^3$'tür. Sonra $\mu_p(\mathcal{A}) \, \mu_p(\mathcal{B}) = (2p - p^2)^2$'dir ve $\mathcal{A} \cap \mathcal{B}$, $2$'yi ya da hem $1$'i hem $3$'ü içeren kümelerin ailesidir; onun için $\mu_p = p + (1 - p) \, p^2$'dir. Farklar $(2p - p^2)^2 - (3p^2 - 2p^3) = p^2 (1 - p)^2$ ve $p + (1 - p) \, p^2 - (2p - p^2)^2 = p (1 - p)^3$'tür. Demek ki @thm:corr-bk ve @thm:corr-harris teoremlerinin dediği gibi $\mu_p(\mathcal{A} \square \mathcal{B}) \le \mu_p(\mathcal{A}) \, \mu_p(\mathcal{B}) \le \mu_p(\mathcal{A} \cap \mathcal{B})$ olur.
:::

::: solution exr:corr-compute
`examples/D4/correlation/correlation_test.go` içindeki `TestComputeScan` testi bu hesabı `rand.NewPCG(13, 14)` üreteciyle yapar. Her rastgele fonksiyon, @alg:corr-random-upset algoritmasıyla elde edilen üç yukarı kümenin, ağırlıkları $[0, 1)$'de düzgün dağılımlı olan bir toplamıdır. Her $p_i$, $1/10$ olasılıkla $0$, $1/10$ olasılıkla $1$'dir ve öteki durumlarda $[0, 1)$'de düzgün dağılımlıdır. Test, her fonksiyonun artan olduğunu ve her farkın en az $-10^{-12}$ olduğunu kontrol eder. Çıktı aşağıdaki gibidir.

| $n$ | en küçük fark | en büyük fark | $0$'a uzaklığı en çok $10^{-12}$ olan farklar |
| --- | --- | --- | --- |
| 2 | $-2.2 \cdot 10^{-16}$ | 0.4603 | 36 |
| 4 | $-1.1 \cdot 10^{-16}$ | 0.3746 | 17 |
| 6 | $-3.3 \cdot 10^{-16}$ | 0.1712 | 24 |
| 8 | $-1.1 \cdot 10^{-16}$ | 0.2920 | 23 |
| 10 | $-2.2 \cdot 10^{-16}$ | 0.1825 | 29 |
| 12 | $-7.8 \cdot 10^{-16}$ | 0.0799 | 35 |

Tek sayı olan $n$'ler için sonuçlar benzerdir. Negatif değerler, $0$ olan farkların yuvarlama hatalarıdır. Sonra test, $1$'den $6$'ya kadar her $n$ için, log-süpermodüler olan $100$ rastgele ölçüyü `RandomIsing` ile ve iki rastgele aileyi çeker. @thm:corr-four-functions teoreminin $\alpha = \beta = \gamma = \delta = \mu$ ile varsayımını ve $\mu(\mathcal{A}) \, \mu(\mathcal{B}) \le \mu(\mathcal{A} \vee \mathcal{B}) \, \mu(\mathcal{A} \wedge \mathcal{B})$ sonucunu kontrol eder ve $600$ durumun hepsi testi geçer.
:::

::: solution exr:corr-lean
Mathlib, @thm:corr-harris teoreminin aşağı kümeler için sayma biçimini, $2^n$ yerine `2 ^ Fintype.card (Fin n)` ile, `IsLowerSet.le_card_inter_finset` olarak ifade eder. `simpa` taktiği `Fintype.card (Fin n)`'yi `n` olarak yeniden yazar.

```lean
import Mathlib.Combinatorics.SetFamily.HarrisKleitman

open Finset

example (n : ℕ) (𝒜 ℬ : Finset (Finset (Fin n)))
    (h𝒜 : IsLowerSet (𝒜 : Set (Finset (Fin n))))
    (hℬ : IsLowerSet (ℬ : Set (Finset (Fin n)))) :
    #𝒜 * #ℬ ≤ 2 ^ n * #(𝒜 ∩ ℬ) := by
  simpa using h𝒜.le_card_inter_finset hℬ
```

Kod Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::

::: hint exr:corr-harris-chains
$n = 1$ için, $X_1$'in dağılımı $\nu$ ile $\mathbb{E}[fg] - \mathbb{E}[f] \, \mathbb{E}[g] = \frac12 \sum_{x, y} \nu(x) \, \nu(y) \big(f(x) - f(y)\big)\big(g(x) - g(y)\big)$'dir ve her terim en az $0$'dır. Tümevarım adımı için $X_n = x$'i sabitleyin, tümevarım varsayımını $f(\cdot, x)$ ve $g(\cdot, x)$'e uygulayın ve $x$'e göre artan olan $F(x) = \mathbb{E}[f(X_1, \dots, X_{n-1}, x)]$ ve $G(x)$ beklenen değerleri için $n = 1$ durumunu kullanın.
:::

::: hint exr:corr-four-sublattice
Dört fonksiyonu $\mathcal{L}$'nin dışına $0$ ile genişletin. $S \notin \mathcal{L}$ ya da $T \notin \mathcal{L}$ ise @eq:corr-four-hyp eşitsizliğinin sol tarafı $0$'dır. Değilse $S \cup T$ ve $S \cap T$, $\mathcal{L}$'dedir. FKG için $\mu$'yü $0$ ile, artan bir $f$'yi ise $\tilde f(S) = \max\{f(T) : T \in \mathcal{L}, \, T \subseteq S\}$ ile, böyle bir $T$ yoksa $f$'nin en küçük değeriyle genişletin. O zaman $\tilde f$ artandır ve $\mathcal{L}$ üzerinde $f$ ile aynıdır.
:::

::: hint exr:corr-holley-to-fkg
@eq:corr-holley varsayımı, @eq:corr-lsm ve $0 \le g(T) \le g(S \cup T)$'den çıkar. $f$ için sonuç $\mathbb{E}[f] \le \mathbb{E}[fg] / \mathbb{E}[g]$ biçimindedir. Genel bir artan $g$ için bunu, büyük bir $c$ ile $g + c$'ye, azalan $f, g$ için de $-f$ ve $-g$'ye uygulayın.
:::

::: hint exr:corr-kleitman-sharp
Yanıt $2^n - 1$'dir. Hiçbir kesişen aile $\emptyset$'yi içermez. Biri $k - n$ kez yinelenmiş $n$ tane $\{S : i \in S\}$ ailesi, boş olmayan bütün kümeleri örter.
:::

::: hint exr:corr-fkg-paper
Birkhoff teoremi kafesi, birleşim altında indirgenemeyen elemanlarının (join-irreducible) kısmi sıralı kümesinin aşağı kümelerine götürür; kafesin birleşimi kümelerin birleşimine, kafesin kesişimi kümelerin kesişimine gider. Kafes üzerindeki log-süpermodüler bir ölçü ve artan fonksiyonlar, bu küme ailesi üzerinde de aynı özellikleri taşır.
:::

::: hint exr:corr-ahlswede-paper
$\mathcal{B} = \{[n] \setminus T : T \in \mathcal{A}\}$ olsun, dolayısıyla $|\mathcal{B}| = |\mathcal{A}|$. O zaman $S \cap ([n] \setminus T) = S \setminus T$'dir, dolayısıyla $\mathcal{A} \wedge \mathcal{B} = \mathcal{A} - \mathcal{A}$. $S \cup ([n] \setminus T)$'nin tümleyeni $T \setminus S$'dir, dolayısıyla $|\mathcal{A} \vee \mathcal{B}| = |\mathcal{A} - \mathcal{A}|$. @cor:corr-daykin sonucunu uygulayın.
:::
