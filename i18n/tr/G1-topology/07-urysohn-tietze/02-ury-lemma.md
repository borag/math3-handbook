---
title: Urysohn lemması
source: content/G1-topology/07-urysohn-tietze/02-ury-lemma.md
source_hash: "fd235318"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Normal bir uzay bize her seferinde bir açık küme verir: @prop:sax-regular-nbhd önermesinin 2. maddesi gereğince bir $W$ açık kümesinin içindeki bir $F$ kapalı kümesi için $F \subseteq V \subseteq \overline{V} \subseteq W$ olacak biçimde bir $V$ açık kümesi vardır. Bu adımı her dyadik rasyonel sayı için sırayla kullanırız.

::: theorem thm:ury-urysohn (Urysohn lemması)
$X$ normal bir uzay, $A$ ve $B$ de onun ayrık kapalı kümeleri olsun. O zaman $A$ üzerinde $f = 0$ ve $B$ üzerinde $f = 1$ olan sürekli bir $f \colon X \to [0, 1]$ vardır.
:::

::: proof
$D_n$, $0 \le k \le 2^n$ olmak üzere $k/2^n$ sayılarının kümesi, $D$ de $D_n$ kümelerinin birleşimi olsun. Önce $r \in D_0$ için, sonra $r \in D_1$ için ve böyle devam ederek $U_r$ açık kümelerini şu koşullarla seçeriz:
$$ A \subseteq U_0, \qquad U_1 = X \setminus B, \qquad \overline{U_r} \subseteq U_s \quad \text{eğer } r < s . $$
$D_0 = \{ 0, 1 \}$ için $U_1 = X \setminus B$ alın. Bu küme açıktır ve $A$ kapalı kümesini içerir, bu yüzden yukarıdaki adım $A \subseteq U_0 \subseteq \overline{U_0} \subseteq U_1$ olacak biçimde bir $U_0$ açık kümesi verir.

$D_{n-1}$ için kümelerin seçildiğini varsayın. $D_n$ içindeki yeni bir nokta $r = (2k + 1)/2^n$ biçimindedir ve $D_{n-1}$ içindeki iki komşusu $r^- = k/2^{n-1}$ ile $r^+ = (k + 1)/2^{n-1}$ arasında yer alır. $\overline{U_{r^-}}$ kapalı kümesi $U_{r^+}$ açık kümesinin içindedir, bu yüzden adım şu koşulu sağlayan bir $U_r$ açık kümesi verir:
$$ \overline{U_{r^-}} \subseteq U_r \subseteq \overline{U_r} \subseteq U_{r^+} . $$
Şimdi $D_n$ içindeki herhangi iki komşu $r < s$ için $\overline{U_r} \subseteq U_s$ doğrudur. $D_n$ içinde herhangi bir $r < s$ için, $r'$ sayısı $r$'nin sağındaki komşusu olsun. O zaman $\overline{U_r} \subseteq U_{r'}$ olur ve kümeler $D_n$ boyunca büyüdüğü için $U_{r'} \subseteq U_s$ olur. Böylece koşul $D_n$ içindeki bütün ikililer için sağlanır.

$(U_r)_{r \in D}$ kümeleri @lem:ury-family lemmasının koşullarını sağlar, bu yüzden lemmadaki $f$ fonksiyonu süreklidir. $A \subseteq U_0$ üzerinde $f \le 0$ olur, yani $f = 0$ olur. $B$'nin bir noktası $U_1$ içinde değildir, bu yüzden orada $f \ge 1$ olur ve $f = 1$ olur.
:::

::: lean thm:ury-urysohn
:::

İspat her adımda bir seçim yapar, toplamda sayılabilir sayıda seçim. @fig:ury-dyadic, düzlemdeki iki disk için kümeleri birinci adımdan sonra ve üçüncü adımdan sonra gösteriyor.

::: figure fig:ury-dyadic {fig=g1-ury-dyadic width=0.95}
İspattaki $U_r$ açık kümeleri, $A$ ve $B$ diskleri için. (a) Birinci adımdan sonra: $A$'yı saran $U_0$, soldaki yarı düzlem olan $U_{1/2}$ ve $U_1 = X \setminus B$. (b) Üçüncü adımdan sonra: payda $8$ için dokuz küme, son adımın kümeleri kesikli çizilmiş. Her eğri, içindeki kümenin kapanışını içeren bir kümeyi sınırlar. Resim için kümeler, @sec:ury-metric kısmındaki metrik fonksiyonun seviye kümeleridir.
:::

Urysohn lemmasının verdiği bir fonksiyona $A$ ve $B$ için bir *Urysohn fonksiyonu* denir. Bu fonksiyon hiç de tek değildir. $X$ bir metrik uzay olduğunda @prop:mcont-urysohn önermesindeki fonksiyon bunlardan biridir ve @fig:ury-surface onun düzlem üzerindeki grafiğini gösterir. Her zaman $f^{-1}(0) = A$ olmasını isteyemeyiz: bu doğruysa $A$, $f^{-1}([0, 1/n))$ açık kümelerinin kesişimidir ve bir kapalı küme sayılabilir sayıda açık kümenin kesişimi olmak zorunda değildir.

::: figure fig:ury-surface {fig=g1-ury-surface width=0.9}
@fig:ury-dyadic içindeki resimdeki iki disk için $d(x, A)/(d(x, A) + d(x, B))$ Urysohn fonksiyonunun grafiği, düzlemin üzerinde bir yüzey olarak. Fonksiyon $A$ üzerinde $0$ yüksekliğinde, $B$ üzerinde $1$ yüksekliğinde düzdür. Üzerindeki üç eğri, @fig:ury-dyadic içindeki resimdeki $U_{1/4}$, $U_{1/2}$ ve $U_{3/4}$ kümelerinin kenarlarının üzerinde durur.
:::

Lemmanın bir karşıtı vardır, bu yüzden Urysohn fonksiyonlarının varlığı normalliğin başka bir biçimidir.

::: proposition prop:ury-converse (Fonksiyonlar normallik verir)
$X$ bir $T_1$ uzayı olsun ve herhangi iki ayrık kapalı $A$ ve $B$ kümesi için $A$ üzerinde $f = 0$ ve $B$ üzerinde $f = 1$ olan sürekli bir $f \colon X \to [0, 1]$ bulunsun. O zaman $X$ normaldir.
:::

::: lean prop:ury-converse
:::

İspat kısadır; @exr:ury-converse-proof alıştırması onu istiyor.

## Bir ızgara üzerinde kurulum

Uzay bir piksel ızgarasıysa ispat bilgisayarda çalıştırılabilir. İki piksel, her koordinatta en çok $1$ farklıysa komşudur. Bir kümenin kapanışı, piksellerinin komşularını ekler ve $P$'nin kapanışı $Q$ içindeyse $P$, $Q$'nun tam içindedir. Bu, $\overline{U_r} \subseteq U_s$ koşulunun ızgaradaki biçimidir. Normallik adımı için program, $P$'ye $Q$'nun tümleyenine olduğundan daha yakın olan pikselleri alır. Bu, bir ızgara üzerinde @cor:mcont-closed-sets sonucundaki $\{ g < \tfrac12 \}$ kümesidir.

::: algorithm alg:ury-dyadic (Izgara üzerinde dyadik kurulum)
1. girdi: $A$ ve $B$ piksel kümeleri ve bir $n$ derinliği
2. $U_0 \gets$ $A$'nın kapanışı; $U_{2^n} \gets$ $B$'nin tümleyeni
3. $s = 2^{n-k}$ olmak üzere $k = 1$'den $n$'ye kadar her $k$ için
4. | $s$'nin $2^n$'den küçük, tek sayılı her $i$ katı için
5. | | $U_i \gets$ $U_{i-s}$ kümesine, $U_{i+s}$ kümesinin tümleyenine olduğundan daha yakın olan pikseller
6. | | $U_{i-s}$, $U_i$'nin tam içinde değilse ya da $U_i$, $U_{i+s}$'nin tam içinde değilse: başarısızlık döndürün
7. $x \in U_i$ olan en küçük $i$ için $f(x) = i/2^n$, böyle bir $i$ yoksa $f(x) = 1$ döndürün
:::

Burada $U_i$, $i/2^n$ dyadik rasyonel sayısının kümesini gösterir. Go paketinin döngüsü şudur:

```go file=examples/G1/urysohn/urysohn.go region=dyadic
for k := 1; k <= n; k++ {
    step := m >> k // the new sets have odd multiples of step
    for i := step; i < m; i += 2 * step {
        u[i], ok = g.Between(u[i-step], u[i+step])
        if !ok {
            return nil, nil, fmt.Errorf("depth %d is too fine for the grid", k)
        }
    }
}
```

Çıktıda sürekliliğin ızgaradaki bir biçimi vardır. $x \in U_i$ ve $y$, $x$'in komşusuysa $y \in \overline{U_i} \subseteq U_{i+1}$ olur. Yani iki komşu en çok bir $1/2^n$ adımı kadar farklıdır ve paketin testleri bunu kontrol eder. @fig:ury-opening içindeki resim sonucu $3$ derinliğinde gösteriyor. Bu ızgarada yapı $4$ derinliğine kadar çalışır ve $5$ derinliğinde başarısız olur, çünkü iki küme arasındaki aralık aralarına bir küme sığdırmak için fazla dar olur. Normal bir uzayda bu hiç olmaz, çünkü normallik her adımda yeni bir küme için yer verir.

::: check chk:ury-lemma
1. İspatta ikinci adımda, yani $D_2$ için, hangi kümeler seçilir?
2. $X = [0, 3]$, $A = [0, 1]$ ve $B = [2, 3]$ olsun. İspatın koşullarını sağlayan $U_r$, $r \in D$, açık kümelerini ve onların tanımladığı fonksiyonu verin.
3. Sonlu bir ızgarada, $n$ büyükken @alg:ury-dyadic neden başarısız olmak zorundadır?
:::
