---
title: "Alt çizgelerin eşikleri"
source: content/D4-probabilistic-method/04-random-graphs/03-gnp-subgraphs.md
source_hash: "8b83c767"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G(n, p)$ içindeki üçgenlerin beklenen sayısı yaklaşık $n^3 p^3 / 6$'dır; Bölüm 3 de $K_4$'ün $n^{-2/3}$ eşiğini varyansla buldu. Genel bir $H$ çizgesi için beklenen değer yanıltabilir; doğru nicelik, $H$'nin en yoğun parçasının yoğunluğudur.

## Yoğunluk ve dengeli çizgeler

Bir $H$ çizgesinin $v_H$ köşesi ve $e_H$ ayrıtı vardır.

::: definition def:gnp-max-density (En büyük yoğunluk)
$H$, $v_H \ge 1$ olan bir çizge olsun. $H$'nin *yoğunluğu* $d(H) = e_H / v_H$, *en büyük yoğunluğu* ise şudur:
$$ m(H) = \max \Big\{ \frac{e_{H'}}{v_{H'}} : H' \subseteq H, \ v_{H'} \ge 1 \Big\} . $$ {#eq:gnp-max-density}
:::

::: lean def:gnp-max-density
:::

Demek ki $m(H) \ge d(H)$'dir ve $m(H)$, $e_H(S)$ $S$'nin içindeki ayrıtların sayısı olmak üzere, boş olmayan $S$ köşe kümeleri üzerinden $e_H(S)/\lvert S \rvert$'nin en büyük değeridir.

::: definition def:gnp-balanced (Dengeli ve kesin dengeli çizgeler)
$H$, en az bir ayrıtı olan bir çizge olsun.

1. $m(H) = d(H)$ ise, yani hiçbir alt çizge $H$'den daha yoğun değilse, $H$'ye **dengeli çizge** (balanced graph) denir.
2. $v_{H'} \ge 1$ olan her $H' \ne H$ alt çizgesi için $d(H') < d(H)$ ise $H$'ye **kesin dengeli çizge** (strictly balanced graph) denir.
:::

::: lean def:gnp-balanced
:::

::: example ex:gnp-balanced-families (Ağaçlar, döngüler ve tam çizgeler)
Bu üç aile kesin dengelidir.

1. $k \ge 2$ köşeli bir $T$ ağacı için $d(T) = (k - 1)/k$'dir. $j < k$ köşeli bir öz alt çizgenin en çok $j - 1$ ayrıtı vardır ve $(j - 1)/j < (k - 1)/k$'dir; $j = k$ ise daha az ayrıtı vardır.
2. Bir $C_k$ döngüsü için $d(C_k) = 1$'dir. $j$ köşeli bir öz alt çizge bir ormandır ve yoğunluğu en çok $(j - 1)/j < 1$'dir.
3. $k \ge 2$ olan $K_k$ için $d(K_k) = (k - 1)/2$'dir. $j < k$ köşeli bir alt çizgenin yoğunluğu en çok $(j - 1)/2 < (k - 1)/2$'dir; $j = k$ ise bir öz alt çizgenin daha az ayrıtı vardır.
:::

## Bir alt çizgenin eşiği

$H$'nin bir kopyası, $H$'ye izomorf bir alt çizgedir. $H$'nin $a_H$ otomorfizması varsa $K_n$ içindeki her kopya $a_H$ birebir $V(H) \to [n]$ fonksiyonundan elde edilir, dolayısıyla $K_n$
$$ N_H = \frac{n^{\underline{v_H}}}{a_H} $$
kopya içerir; burada $n^{\underline{v}} = n (n - 1) \cdots (n - v + 1)$'dir. $n \ge 2 v_H$ için her çarpan en az $n/2$'dir ve $a_H \le v_H!$'dir, dolayısıyla
$$ \frac{n^{v_H}}{2^{v_H} \, v_H!} \le N_H \le n^{v_H} . $$ {#eq:gnp-copies-count}
$X_H$, $H$'nin $G(n, p)$ içindeki kopyalarının sayısı olsun. O zaman $\mathbb{E} X_H = N_H \, p^{e_H}$ olur.

::: theorem thm:gnp-subgraph-threshold (Bir alt çizgenin eşiği) {lean="none: first and second moments of subgraph counts in `G(n, p)`; the proof is long"}
$H$, en az bir ayrıtı olan bir çizge ve $m = m(H)$ olsun. O zaman $n^{-1/m}$, $G(n, p)$'nin bir $H$ kopyası içermesi özelliği için bir eşik fonksiyonudur:

1. $p \, n^{1/m} \to 0$ ise $\mathbb{P}(X_H > 0) \to 0$ olur;
2. $p \, n^{1/m} \to \infty$ ise $\mathbb{P}(X_H > 0) \to 1$ olur.
:::

::: proof
Burada $p \, n^{1/m} \to 0$ ya da $\infty$ olması, sırasıyla $n p^m$'nin aynı limite gitmesine denktir.

Madde 1, birinci moment. $H' \subseteq H$, $e_{H'} = m \, v_{H'}$ olan bir alt çizge olsun. $H$'nin bir kopyası $H'$'nün bir kopyasını içerir, dolayısıyla @thm:markov-inequality ve @eq:gnp-copies-count gereğince
$$ \mathbb{P}(X_H > 0) \le \mathbb{P}(X_{H'} > 0) \le \mathbb{E} X_{H'} \le n^{v_{H'}} p^{e_{H'}} = (n p^m)^{v_{H'}} \to 0 . $$

Madde 2, ikinci moment. $H$'nin $K_n$ içindeki $A$ kopyaları üzerinden $X_H = \sum_A I_A$ yazın. $A$ ile $B$'nin ortak ayrıtı yoksa $I_A$ ile $I_B$ bağımsızdır. Öteki durumda kovaryans en çok $\mathbb{E}[I_A I_B]$'dir. $K$, ortak ayrıtların çizgesi olmak üzere
$$ \operatorname{Var} X_H \le \sum_{A, B \text{ ortak ayrıtlı}} \mathbb{E}[I_A I_B] = \sum_{A, B \text{ ortak ayrıtlı}} p^{2 e_H - e_K} . $$
$s \ge 2$, ortak köşelerin sayısı olsun. $K$, $H$'nin en çok $s$ köşeli bir alt çizgesidir, dolayısıyla $e_K \le m s$ ve $p^{-e_K} \le p^{-ms}$ olur.

$v = v_H$ ile, $A$ için $N_H$ seçim, sonra $B$ için en çok $\binom{v}{s} n^{v - s}$ köşe kümesi vardır ve her birinde en çok $v!$ kopya bulunur. @thm:chebyshev-inequality gereğince
$$ \mathbb{P}(X_H = 0) \le \frac{\operatorname{Var} X_H}{(\mathbb{E} X_H)^2} \le \sum_{s = 2}^{v} \frac{N_H \binom{v}{s} n^{v - s} v! \, p^{2 e_H - ms}}{N_H^2 \, p^{2 e_H}} = \sum_{s = 2}^{v} \binom{v}{s} \frac{v! \, n^{v - s}}{N_H \, p^{ms}} . $$
$n \ge 2v$ için @eq:gnp-copies-count, $N_H \ge n^v / (2^v v!)$ verir ve toplam en çok şudur:
$$ \sum_{s = 2}^{v} \binom{v}{s} \, 2^v (v!)^2 \, (n p^m)^{-s} \to 0 , $$
çünkü $v$ sabittir ve $n p^m \to \infty$ olur.
:::

Dengeli bir çizge için $n^{-v_H / e_H}$ eşiği, $\mathbb{E} X_H$'nin 0'dan sonsuza geçtiği yerdir. Demek ki bir döngü $1/n$'de, $k$ köşeli bir ağaç $n^{-k/(k - 1)}$'de, $K_k$ ise $n^{-2/(k - 1)}$'de ortaya çıkar.

::: example ex:gnp-unbalanced (Dengeli olmayan bir çizge)
$H$, @fig:gnp-density içindeki çizge olsun. O zaman $d(H) = 4/3$ ve $m(H) = 3/2$'dir, dolayısıyla eşik $n^{-2/3}$'tür, yani $K_4$'ünün eşiğidir. $p = n^{-0.7}$'de $H$ kopyalarının beklenen sayısı $n^6 p^8 = n^{0.4} \to \infty$ mertebesindedir. Ama $K_4$'lerin beklenen sayısı $n^4 p^6 = n^{-0.2} \to 0$ mertebesindedir, dolayısıyla yüksek olasılıkla hiç $H$ kopyası yoktur. Seyrek bir $K_4$ yaklaşık $(np)^2 = n^{0.6}$ sarkan yol taşır.
:::

::: figure fig:gnp-density {fig=d4-gnp-density width=1}
(a) $H$, iki ayrıtlı bir yol eklenmiş $K_4$'tür. (b) $S$ köşe kümeleri için $(\lvert S \rvert, e_H(S))$ noktaları ve eğimleri $d(H) = 4/3$ ile $m(H) = 3/2$ olan doğrular; hiçbir nokta ikinci doğrunun yukarısında değildir.
:::

::: pitfall pit:gnp-mean-count (Büyük bir beklenen değer bir kopya vermez)
$\mathbb{E} X \to \infty$, $\mathbb{P}(X > 0) \to 1$ olmasını gerektirmez: küçük bir olay devasa bir sayımı taşıyabilir. Bir eşiğin yerini beklenen değerle bulmadan önce hiçbir alt çizgenin bütün çizgeden daha yoğun olmadığını kontrol edin.
:::

## Eşikte

::: remark rem:gnp-poisson-copies (Eşikte Poisson limiti)
$H$, $v = v_H$ ve $e = e_H$ ile kesin dengeli olsun ve bir $c > 0$ sabitiyle $p = c \, n^{-v/e}$ olsun. O zaman $\mathbb{E} X_H \to \lambda = c^e / a_H$ olur ve $X_H$ dağılımda, beklenen değeri $\lambda$ olan Poisson dağılımına yakınsar. İspat, @prop:gnp-cycles-poisson önermesinin döngüler için yaptığı gibi, @prop:gnp-factorial-moments önermesini kullanır; onu burada vermiyoruz. $H$ kesin dengeli değilse limit Poisson olmayabilir.
:::

Kesin dengeli bir $H$ için örtüşen kopyalar seyrektir, dolayısıyla kopyalar bağımsız seyrek olaylar gibi davranır.

::: check chk:gnp-subgraphs
1. 4 köşeli ve 3 ayrıtlı $P_4$ yolu için $m(H)$'yi ve eşiği bulun.
2. $K_{2,3}$ kesin dengeli midir? Ortaya çıkışının eşiğini bulun.
3. $p = n^{-1/2}$'de $G(n, p)$ yüksek olasılıkla bir $K_4$ içerir mi? Bir $K_5$ içerir mi?
:::
