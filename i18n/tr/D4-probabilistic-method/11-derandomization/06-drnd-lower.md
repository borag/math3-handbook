---
title: "Örnek uzaylar için bir alt sınır"
source: content/D4-probabilistic-method/11-derandomization/06-drnd-lower.md
source_hash: "34f94e85"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Polinom uzayının $p^k$ noktası vardır; bu, $n$ değişken için yaklaşık $n^k$'dir. $k$'li bağımsız bir uzay çok daha küçük olabilir mi? Doğrusal cebir, Alon, Babai ve Itai'nin bulduğu bir sınır verir [@alonbabaiitai1986].

## Sınır

::: theorem thm:drnd-sample-lower (k'li bağımsız bir uzayın büyüklüğü) {lean="none: a linear algebra rank argument; the proof is long"}
$k, n \ge 1$ olsun ve $X_1, \dots, X_n$, sonlu bir olasılık uzayı üzerinde $k$'li bağımsız rastgele değişkenler olsun. Hiçbir $X_j$'nin, olasılığı pozitif olan noktaların $\Omega'$ kümesi üzerinde sabit olmadığını varsayın. O zaman
$$ \lvert \Omega' \rvert \ge \sum_{i=0}^{\lfloor k/2 \rfloor} \binom{n}{i} . $$ {#eq:drnd-sample-lower}
:::

::: proof
$V$, $\langle f, g \rangle = \mathbb{E}[fg] = \sum_{\omega \in \Omega'} \mathbb{P}(\{\omega\}) f(\omega) g(\omega)$ iç çarpımıyla birlikte, $\Omega'$ üzerindeki gerçek fonksiyonların vektör uzayı olsun. Her $\mathbb{P}(\{\omega\})$ ağırlığı pozitiftir, dolayısıyla $f \ne 0$ için $\langle f, f \rangle > 0$'dır ve bu bir iç çarpımdır (@def:inner-product). Bir noktada 1, öteki noktalarda 0 olan $\lvert \Omega' \rvert$ fonksiyon $V$'yi gerer. @thm:exchange gereğince $V$ içindeki doğrusal bağımsız bir ailenin en çok $\lvert \Omega' \rvert$ üyesi vardır.

Her $j$ için $X_j$, $\Omega'$ üzerinde, ikisinin de olasılığı pozitif olan iki farklı değer alır. Dolayısıyla $\sigma_j^2$ varyansı pozitiftir. $\mu_j = \mathbb{E} X_j$ ve $W_j = (X_j - \mu_j)/\sigma_j$ olsun. O zaman $\mathbb{E} W_j = 0$ ve $\mathbb{E} W_j^2 = 1$'dir. $\lvert S \rvert \le \lfloor k/2 \rfloor$ olan $S \subseteq [n]$ için, $W_\emptyset = 1$ olmak üzere $W_S = \prod_{j \in S} W_j$ olsun.

Böyle iki $S$ ve $T$ kümesi alın. O zaman
$$ W_S W_T = \prod_{j \in S \triangle T} W_j \prod_{j \in S \cap T} W_j^2 , $$
olur; burada $S \triangle T$, $S$ ve $T$'nin tam olarak birinde olan indislerin kümesidir. $j \in S \cup T$ olan $X_j$ değişkenleri en çok $k$ tanedir, dolayısıyla bağımsızdır. Her çarpan bunlardan farklı birinin fonksiyonudur, dolayısıyla çarpanlar bağımsızdır (@prop:jd-functions-independent). Her çarpan için bir kez kullanılan @thm:expectation-product-independent gereğince çarpımın beklenen değeri, beklenen değerlerin çarpımıdır. Her $W_j$'nin beklenen değeri 0, her $W_j^2$'nin beklenen değeri 1'dir. Demek ki $S = T$ ise $\langle W_S, W_T \rangle = 1$, değilse 0'dır.

Böylece $W_S$ fonksiyonları ortonormal bir aile oluşturur. @thm:orthogonal-independent gereğince doğrusal bağımsızdırlar. En çok $\lfloor k/2 \rfloor$ indisten oluşan her küme için bir tane vardır ve bu kümelerin sayısı @eq:drnd-sample-lower eşitsizliğinin sağ tarafıdır.
:::

Sabit $k$ için sınır yaklaşık $n^{\lfloor k/2 \rfloor} / \lfloor k/2 \rfloor !$'dir; dolayısıyla bir arama, üssü $k$ ile büyüyen bir $n$ kuvveti gibi büyüyen bir süre alır. Küçük örnek uzaylar yalnızca küçük $k$ için kullanışlıdır. $k = n$ için sınır en az $2^{n-1}$'dir.

## İnşalar ne kadar yakın?

$k = 2$ için sınır $n + 1$'dir ve @prop:drnd-pairwise-bits önermesinin uzayı $n = 2^b - 1$ için bu sınıra ulaşır. Daha büyük $k$ için $p^k$ noktalı polinom uzayı sınırdan uzaktır. Alon, Babai ve Itai, $n^{\lfloor k/2 \rfloor}$ mertebesinde noktası olan bir küme üzerinde $k$'li bağımsız, düzgün dağılımlı bitleri, iki elemanlı cisim üzerindeki kodlarla kurdu [@alonbabaiitai1986]. Demek ki $\lfloor k/2 \rfloor$ üssü doğrudur. @fig:drnd-lower iki büyüklüğü $k = 4$ için karşılaştırıyor.

::: figure fig:drnd-lower {fig=d4-drnd-lower width=1}
$5 \le n \le 100$ olmak üzere $n$ değişken için 4'lü bağımsız örnek uzayların büyüklükleri, logaritmik ölçekte. @thm:drnd-sample-lower teoreminin $1 + n + \binom{n}{2}$ alt sınırı ve onun karşısında, $p \ge n$ olan en küçük $p$ asalıyla polinom uzayının $p^4$ büyüklüğü. $n = 100$'de sınır $5051$'dir ve uzayın $101^4 = 104\,060\,401$ noktası vardır.
:::

@fig:drnd-lower içinde, $k = 4$ için, sınır $n^2$ gibi, polinom uzayı $n^4$ gibi büyür. Teorem yalnızca bitler için değil, sabit olmayan bütün rastgele değişkenler için geçerlidir.

::: check chk:drnd-lower
1. @thm:drnd-sample-lower, $n = 7$ ve $k = 3$ için ne verir? @prop:drnd-pairwise-bits önermesinin $b = 3$ için uzayının kaç noktası vardır?
2. İspat, $X_j$'lerin sabit olmadığını nerede kullanır?
3. İspat neden $k$ değil de en çok $k/2$ indisten oluşan kümeler üzerinden çarpımlar kullanır?
:::
