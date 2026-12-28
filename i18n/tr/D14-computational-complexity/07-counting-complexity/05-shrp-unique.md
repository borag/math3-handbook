---
title: Tek bir sağ kalan
source: content/D14-computational-complexity/07-counting-complexity/05-shrp-unique.md
source_hash: "b7eee1f3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

En çok bir çözüm varsa arama daha mı kolaydır? L. G. Valiant ve V. V. Vazirani, $\mathrm{SAT}$ için bunun yardımcı olmadığını gösterdi [@valiantvazirani1986]. Rastgele seçimlerle, sağlayan birçok ataması olan bir formül, sağlayan tam olarak bir ataması olan bir formüle dönüşür.

$2$ modülüne göre rastgele bir doğrusal denklem çözümlerin yaklaşık yarısını eler. Denklemlerin sayısı çözümlerin sayısına uyuyorsa, bir çözümün sağ kalma şansı iyidir. Bu sayıyı bilmeyiz, bu yüzden onu kısa bir listeden tahmin ederiz.

## Rastgele denklemler

$n \geq 1$ olsun. $a, y \in \{0, 1\}^n$ kelimeleri için, $2$ modülüne göre, $a \cdot y = a_1 y_1 + \dots + a_n y_n$ koyun. Bir *rastgele denklem*, $a \cdot y = b$ koşuludur; burada $a$ ve $b$'nin $n + 1$ biti bağımsız hilesiz paralardır. Program $a$ ve $b$'yi sayı olarak tutar. `fulfils` fonksiyonu bir kelime için bütün denklemleri denetler.

```go file=examples/D14/counting/unique.go region=equations
// Equations draws k random linear equations modulo 2 for n bits. Each one is a pair of a mask and
// a bit: the sum of the bits of y under the mask must be equal to the bit.
func Equations(n, k int, rng *rand.Rand) [][2]uint64 {
    eq := make([][2]uint64, k)
    for i := range eq {
        eq[i] = [2]uint64{rng.Uint64() & (1<<n - 1), rng.Uint64() & 1}
    }
    return eq
}

// Survivors returns the words of the set that fulfil all equations.
func Survivors(set []uint64, eq [][2]uint64) []uint64 {
    var left []uint64
    for _, y := range set {
        if fulfils(y, eq) {
            left = append(left, y)
        }
    }
    return left
}
```

::: lemma lem:shrp-survivor (Tek bir sağ kalan) {lean="none: a sum over pairs of words; Mathlib has no such statement"}
$k$ tane bağımsız rastgele denklem verilmiş olsun.

1. Bir $y$ kelimesi bunların hepsini $2^{-k}$ olasılıkla sağlar. İki farklı $y$ ve $z$ kelimesinin her ikisi de hepsini $2^{-2k}$ olasılıkla sağlar.
2. $S \subseteq \{0, 1\}^n$ ve $2^{k-2} \leq |S| \leq 2^{k-1}$ olsun. O zaman $S$'nin tam olarak bir kelimesinin bütün denklemleri sağlaması olasılığı en az $\frac{3}{16}$'dır.
:::

::: proof
*Madde 1.* Bir denklem alın. $a$'nın her değeri için $b$ biti $\frac12$ olasılıkla $a \cdot y$'ye eşittir. İki kelime de denklemi ancak ve ancak $a \cdot (y + z) = 0$ ve $b = a \cdot y$ ise sağlar; burada $y + z$, $2$ modülüne göre toplamdır. $y + z$'nin bir $i$ yerinde $1$ harfi olduğundan, $a_i$ parası $a \cdot (y+z)$'yi hilesiz bir bit yapar. $b$ biti $a$'dan bağımsızdır. Demek ki olasılık $\frac12 \cdot \frac12$'dir. $k$ denklem bağımsızdır.

*Madde 2.* $y \in S$ sabit olsun. $y$'nin bütün denklemleri sağlaması ve $S$'nin başka hiçbir kelimesinin sağlamaması olasılığı en az şudur:
$$ 2^{-k} - \sum_{z \in S, \, z \neq y} 2^{-2k} \geq 2^{-k} \left( 1 - |S| \, 2^{-k} \right) . $$
Farklı $y$'ler için bu olaylar birbirini dışlar. Demek ki tek bir sağ kalan olması olasılığı, $\alpha = |S| \, 2^{-k}$ ile, en az $\alpha (1 - \alpha)$'dır. Burada $\frac14 \leq \alpha \leq \frac12$'dir ve $\alpha(1 - \alpha)$ bu aralıkta artar. Demek ki en az $\frac14 \cdot \frac34$'tür.
:::

@fig:shrp-survivors, küçülen yedi kelimelik bir kümeyi gösterir.

::: figure fig:shrp-survivors {fig=d14-shrp-survivors width=1}
Uzunluğu $6$ olan $64$ kelime kareler olarak ve yedi kelimelik bir küme noktalar olarak. Boyalı karelerde sağlanan denklemlerin sayısı soldan sağa sırasıyla sıfır, bir, iki ve üçtür.
:::

## İndirgeme

::: theorem thm:shrp-valiant-vazirani (Valiant ve Vazirani) {lean="none: a statement about machines with coins and formulas"}
$n \geq 1$ değişkenli her $\varphi$ 3-CNF'sini bir $\psi$ 3-CNF'sine dönüştüren, polinom zamanlı olasılıksal bir makine vardır ve şunlar geçerlidir:

1. $\varphi$ sağlanabilir değilse $\psi$ hiçbir zaman sağlanabilir değildir;
2. $\varphi$ sağlanabilir ise $\psi$'nin, en az $\frac{1}{8n}$ olasılıkla, sağlayan tam olarak bir ataması vardır.
:::

Buna **Valiant-Vazirani teoremi** (Valiant-Vazirani theorem) denir.

::: proof
*Denklemlerin sayısı.* $S \subseteq \{0, 1\}^n$, $\varphi$'yi sağlayan atamaların kümesi olsun. $1 \leq |S| \leq 2^n$ ise $2^{k-2} \leq |S| \leq 2^{k-1}$ olan bir $k \in \{2, \dots, n + 1\}$ vardır: $|S| = 1$ için $k = 2$, $|S| = 2^n$ için $k = n + 1$ alın. Bunlar, $n = 1$ için de, $n$ olası sayıdır. Makine $L = \lceil \log n \rceil + 2$ rastgele seçimi bir sayı olarak okur ve $k - 2$'yi bu sayının $n$ modülüne göre kalanı olarak alır. O zaman her $k$'nin olasılığı en az $\frac1n - 2^{-L} \geq \frac1n - \frac{1}{4n} = \frac{3}{4n}$ olur.

*Tümce olarak denklemler.* Makine $k$ tane rastgele denklem seçer. $a \cdot y = b$ bunlardan biri olsun ve $x_{j_1}, \dots, x_{j_r}$, $a_j = 1$ olan değişkenler olsun. $r \geq 1$ ise yeni $u_1, \dots, u_r$ değişkenleri alın ve şunları isteyin:
$$ u_1 = x_{j_1} , \qquad u_i = u_{i-1} \oplus x_{j_i} \ (2 \leq i \leq r) , \qquad u_r = b . $$
$u = v \oplus x$ koşulu, dört tümcenin tümel evetlemesidir:
$$ (\neg u \vee v \vee x) \wedge (u \vee \neg v \vee x) \wedge (u \vee v \vee \neg x) \wedge (\neg u \vee \neg v \vee \neg x) . $$ {#eq:shrp-xor}
Birinci koşul iki literalli iki tümcedir, sonuncusu ise bir literalli bir tümcedir. $r = 0$ ise denklem $0 = b$'dir. $b = 0$ için tümce gerekmez. $b = 1$ için denklem yanlıştır ve yeni bir $u$ değişkeniyle $u$ ve $\neg u$ tümcelerini ekleriz.

Bütün bu tümceleri $\varphi$'ye ekleyin ve kısa tümceleri @rem:npcr-three-sat içindeki gibi tamamlayın. Sonuç $\psi$'dir. Uzunluğu polinomdur. $x_1, \dots, x_n$ değişkenlerinin değerleri bütün yeni değişkenleri belirler. Demek ki $\psi$'yi sağlayan atamalar, $k$ denklemin hepsini sağlayan $y \in S$ kelimelerine birebir karşılık gelir.

*Olasılık.* $S$ boş ise rastgele seçimlerin hiçbir sonucu sağlayan bir atama vermez. Aksi hâlde makine uygun bir $k$'yi en az $\frac{3}{4n}$ olasılıkla bulur ve o zaman @lem:shrp-survivor, en az $\frac{3}{16}$ olasılıkla, sağlayan tam olarak bir atama verir. Çarpım $\frac{9}{64n} > \frac{1}{8n}$'dir.
:::

::: example ex:shrp-survivor (Tek bir sağ kalan olması şansı)
$n = 6$ olsun ve $S$, altı bitlik kelimeler olarak yazılmış ilk $|S|$ sayıyı, yani $0, 1, 2, \dots$ sayılarını içersin. Tabloda dört ondalık basamağa yuvarlanmış kesin olasılıklar vardır. İkinci satır, denklemlerin en iyi $k$ sayısını alır. Üçüncü satırda $k$, $\{2, \dots, 7\}$ içinde düzgün dağılımlıdır. Teorem en az $\frac{1}{48} \approx 0.0208$ vadeder.

| $\lvert S \rvert$ | $1$ | $2$ | $5$ | $17$ | $40$ |
| --- | --- | --- | --- | --- | --- |
| en iyi $k$ | $0.2500$ | $0.3750$ | $0.3633$ | $0.3119$ | $0.3224$ |
| rastgele $k$ | $0.0820$ | $0.1363$ | $0.2022$ | $0.1648$ | $0.1462$ |
:::

Makine başarılı olup olmadığını bilmez. Karar problemi için bunun önemi yoktur.

::: corollary cor:shrp-unique (Tek çözümler yardımcı olmaz) {lean="none: a statement about machines in polynomial time"}
$M$, sağlayan tam olarak bir ataması olan her 3-CNF'yi kabul eden ve sağlayan ataması olmayan her 3-CNF'yi reddeden, polinom zamanlı deterministik bir makine olsun. Öbür bütün formüller için cevabı herhangi bir şey olabilir. Böyle bir makine varsa $\mathrm{NP} = \mathrm{RP}$ olur.
:::

::: proof
$M$'yi teoremin $\psi$ formülüne uygulayın. $\varphi$ sağlanabilir değilse $M$ her zaman reddeder. Sağlanabilir ise $M$ en az $\frac{1}{8n}$ olasılıkla kabul eder. $8n$ bağımsız çalışmadan sonra en az biri, en az $1 - (1 - \frac{1}{8n})^{8n} \geq 1 - e^{-1} > \frac12$ olasılıkla kabul eder. Demek ki $\mathrm{3SAT} \in \mathrm{RP}$ ve $\mathrm{NP} \subseteq \mathrm{RP}$ olur. Öbür kapsama bilinmektedir (@sec:bppr-classes).
:::

Varsayım, @def:bppr-promise anlamında bir vaattir.

::: check chk:shrp-unique
1. $k$ sayılarının listesi neden $1$ ile değil de $2$ ile başlar?
2. $S = \{000, 111\}$ olsun ve bir rastgele $a \cdot y = b$ denklemi verilsin. Tam olarak bir kelime hangi olasılıkla sağ kalır?
3. $b$ biti olmadan $a \cdot y = 0$ denklemlerini aldığımızı varsayalım. Hangi kelime her zaman sağ kalır? @lem:shrp-survivor içindeki Madde 1, $0$ olmayan iki farklı kelime için hâlâ doğru mudur?
:::
