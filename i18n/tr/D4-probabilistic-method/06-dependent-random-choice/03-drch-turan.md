---
title: "İki parçalı çizgelerin Turán sayıları"
source: content/D4-probabilistic-method/06-dependent-random-choice/03-drch-turan.md
source_hash: "4f09642b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\operatorname{ex}(n, H)$ [[extremal-number|ekstremal sayısı]], $n$ köşeli ve $H$ ile izomorf hiçbir [[subgraph|alt çizgesi]] olmayan bir çizgenin en büyük ayrıt sayısıdır (@def:tur-extremal-number). İki parçalı bir $H$ için bu $o(n^2)$'dir. Kővári, Sós ve Turán'ın sınırı (@thm:tur-kst)
$$ \operatorname{ex}(n, K_{s,t}) \le \frac{1}{2} (t - 1)^{1/s} \, n^{2 - 1/s} + \frac{(s - 1) \, n}{2} , $$
verir ve 4-döngü için $\operatorname{ex}(n, C_4) = (\frac{1}{2} + o(1)) \, n^{3/2}$'dir (@thm:tur-c4). Bağımlı rastgele seçim, bir parçasının köşelerinin derecesi en çok $r$ olan her iki parçalı çizge için $2 - 1/r$ üssünü verir.

::: theorem thm:drch-turan-bipartite (Bir tarafta sınırlı dereceli iki parçalı çizgeler) {lean="none: rests on lem:drch-embedding and subgraph containment; the proof is long"}
$H$, $A$ ve $B$ parçalı iki parçalı bir çizge olsun; burada $a = \lvert A \rvert \ge 1$ ve $b = \lvert B \rvert$'dir. $h = a + b$ olsun. $r \ge 1$ olsun ve $B$'nin her köşesinin en çok $r$ komşusu olduğunu varsayalım. O zaman $n$ köşeli ve en az $h \, n^{2 - 1/r}$ ayrıtlı her çizge $H$'yi içerir. Demek ki
$$ \operatorname{ex}(n, H) < h \, n^{2 - 1/r} . $$
:::

İspat @lem:drch-embedding lemmasını kullanır: $\lvert U \rvert \ge \max(a, r)$ olan bir $U$ kümesinin herhangi $r$ köşesinin en az $a + b$ ortak komşusu varsa $G$, $H$'yi içerir. Lemmanın @sec:drch-embedding kısmındaki açgözlü ispatı bu teoremi kullanmaz.

::: proof
Önce $r > a$ olduğunu varsayalım. $B$'nin her köşesinin en çok $a$ komşusu vardır ve $h \, n^{2 - 1/r} \ge h \, n^{2 - 1/a}$'dır. Demek ki $r$'nin yerine $a$ konan durum iddiayı verir. Bundan sonra $r \le a$ olsun.

$G$, $n$ köşeli ve en az $h \, n^{2 - 1/r}$ ayrıtlı olsun. Ortalama derecesi $d \ge 2h \, n^{1 - 1/r}$'dir. @thm:drch-lemma teoremini $t = r$ ve $m = h$ ile uygulayın. O zaman $d^r / n^{r - 1} \ge (2h)^r$ olur ve $\binom{n}{r} \le n^r / r!$ şunu verir:
$$ \frac{d^r}{n^{r-1}} - \binom{n}{r} \left( \frac{h}{n} \right)^r \ge (2h)^r - \frac{h^r}{r!} = h^r \left( 2^r - \frac{1}{r!} \right) \ge h^r \ge h . $$
Demek ki $G$'nin, $\lvert U \rvert \ge h \ge a \ge r$ olan ve herhangi $r$ köşesinin en az $h = a + b$ ortak komşusu olan bir $U$ kümesi vardır. @lem:drch-embedding gereğince $G$, $H$'yi içerir.
:::

Teorem, Füredi'nin daha önceki bir sonucundan da çıkar [@furedi1991]. Yukarıdaki, bağımlı rastgele seçimle yapılan ispat Alon, Krivelevich ve Sudakov'a aittir [@alonkrivelevichsudakov2003]. Üs her $r$ için olabilecek en iyi üstür. $H = K_{r, r! + 1}$ için $B$'nin her köşesinin derecesi $r$'dir ve Kollár, Rónyai ve Szabó'nun norm çizgeleri $\operatorname{ex}(n, H)$'nin $n^{2 - 1/r}$ mertebesinde olduğunu gösterir [@foxsudakov2011, Kısım 3.1].

::: example ex:drch-turan-small (Üç küçük çizge)
4-döngü, $a = b = 2$ ve $r = 2$ ile $K_{2,2}$'dir. Teorem $\operatorname{ex}(n, C_4) < 4 n^{3/2}$ verir; bu, gerçek değerin 8 katıdır. $Q_3$ küpünün 4'er köşeli, her köşesinin derecesi 3 olan parçaları vardır, dolayısıyla $\operatorname{ex}(n, Q_3) < 8 n^{5/3}$ olur. 6-döngünün 3'er köşeli, her köşesinin derecesi 2 olan parçaları vardır, dolayısıyla $\operatorname{ex}(n, C_6) < 6 n^{3/2}$ olur.
:::

@fig:drch-turan, teoremin Kővári, Sós ve Turán'ın sınırından ne kadar uzak olduğunu gösterir. Üs aynıdır ve çarpan bir sabite yakınsar.

::: figure fig:drch-turan {fig=d4-drch-turan width=1}
@thm:drch-turan-bipartite teoreminin sınırının @thm:tur-kst teoreminin sınırına oranı, $\log_{10} n$'ye göre. $K_{2,2}$ için oran $4 n^{3/2} / (\frac{1}{2} n^{3/2} + \frac{1}{2} n)$'dir ve $n = 10$'da $6.08$'den 8'e doğru yükselir. $K_{3,3}$ için oran $6 n^{5/3} / (\frac{1}{2} 2^{1/3} n^{5/3} + n)$'dir ve $7.10$'dan $9.52$'ye doğru yükselir.
:::

## Kővári, Sós ve Turán'ın sınırı, bir kez daha

$K_{s,t}$ için lemma, sınırı doğrudan, gömme adımı olmadan ve @thm:tur-kst teoremindekine yakın bir sabitle verir.

::: proposition prop:drch-kst-again (Bağımlı rastgele seçimle tam iki parçalı çizgeler) {lean="none: rests on thm:drch-lemma with real estimates; the proof is long"}
$1 \le s \le t$ olsun. $n$ köşeli ve ayrıt sayısı en az
$$ \frac{1}{2} \left( \frac{t^s}{s!} + s \right)^{1/s} n^{2 - 1/s} $$
olan her çizge $K_{s,t}$'yi içerir.
:::

::: proof
$c = (t^s / s! + s)^{1/s}$ olsun. Ortalama derece $d \ge c \, n^{1 - 1/s}$'dir, dolayısıyla $d^s / n^{s - 1} \ge c^s = t^s / s! + s$ olur. @thm:drch-lemma teoremini $s$ rastgele köşe, $r = s$, $m = t$ ve $a = s$ ile uygulayın. $\binom{n}{s} (t/n)^s \le t^s / s!$ olduğundan @eq:drch-condition koşulu sağlanır. Demek ki $G$'nin, en az $s$ köşeli ve herhangi $s$ köşesinin en az $t$ ortak komşusu olan bir $U$ kümesi vardır. $U$'nun $s$ köşesini ve bunların ortak komşularından $t$ tanesini alın. Hiçbir köşe kendisiyle komşu değildir, bu yüzden ortak komşular bu $s$ köşenin dışındadır. $s + t$ köşe ve iki grubun arasındaki ayrıtlar bir $K_{s,t}$ oluşturur.
:::

$s = t = 2$ için sabit $1$'dir, @thm:tur-kst teoreminde ise $\frac{1}{2}$'dir; $s = t = 3$ için $0.979$'dur, orada ise $0.630$'dur. Demek ki önerme yaklaşık 2 çarpanı kaybeder; @thm:drch-turan-bipartite teoreminde ise sabitin yerinde $s + t$ vardır.

::: check chk:drch-turan
1. @thm:drch-turan-bipartite teoreminin ispatı neden $m = a$ değil de $m = a + b$ alır?
2. @prop:drch-kst-again önermesinin ispatı, $a = 1$ değil $a = s$ olmasını nerede kullanır?
3. @thm:drch-turan-bipartite teoremini, ortadaki köşesi $A$'da olan 3 köşeli yola uygulayın. Hangi sınırı verir ve gerçek değer nedir?
:::
