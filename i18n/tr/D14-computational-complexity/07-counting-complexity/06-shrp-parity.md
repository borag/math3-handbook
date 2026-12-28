---
title: Tek ve çift
source: content/D14-computational-complexity/07-counting-complexity/06-shrp-parity.md
source_hash: "5dbe2da8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir sayımın yalnızca son ikili basamağını alın. “Sertifikaların sayısı tek sayı mıdır?” sorusunun kuralları, “bir sertifika var mıdır?” sorusununkilerden daha iyidir.

::: definition def:shrp-parity (⊕P sınıfı) {lean="none: Mathlib has no class of counting functions"}
**⊕P sınıfı** (class ⊕P), ancak ve ancak $f(x)$ tek sayı ise $x \in A$ olacak şekilde bir $f \in \mathrm{\#P}$ bulunan bütün $A \subseteq \{0, 1\}^*$ kümelerinin kümesidir. Formüllerde $\mathrm{\oplus P}$ yazarız.
:::

Demek ki $\mathrm{P} \subseteq \mathrm{\oplus P}$ olur: $x \in A$ için $f(x) = 1$, aksi hâlde $f(x) = 0$ alın. @thm:shrp-sharp-sat gereğince $\mathrm{\oplus P}$ içindeki her küme, sağlayan atamalarının sayısı tek sayı olan 3-CNF'lerin kümesine indirgenebilir.

## Sayımların toplamları ve çarpımları

::: lemma lem:shrp-closure (#P için kurallar) {lean="none: Mathlib has no class of counting functions"}
$f, g \in \mathrm{\#P}$ olsun, $q$ bir polinom olsun ve $h \colon \{0, 1\}^* \to \{0, 1\}^*$ polinom zamanda hesaplanabilir olsun.

1. $f + g$, $f \cdot g$ ve $x \mapsto f(h(x))$ fonksiyonları $\mathrm{\#P}$ içindedir.
2. Şu fonksiyonlar
$$ x \mapsto \sum_{y \in \{0, 1\}^{q(|x|)}} f(\langle x, y \rangle) \qquad \text{ve} \qquad x \mapsto \prod_{i=1}^{q(|x|)} f(\langle x, 1^i \rangle) $$
$\mathrm{\#P}$ içindedir.
:::

::: proof
Bir sertifikanın uzunluğu, sabit bir polinoma kadar herhangi bir uzunluk olabilir, çünkü onu @sec:shrp-class kısmındaki gibi tamamlayabiliriz. İki fonksiyonun toplamı ve çarpımı @exr:shrp-sums alıştırmasıdır. $f(h(x))$ için bir sertifika, $f$'nin $h(x)$ kelimesi için bir sertifikasıdır. Madde 2'de toplam için bir sertifika, bir $y$ kelimesi ile $f$'nin $\langle x, y \rangle$ için bir sertifikasının ikilisidir. Çarpım için bir sertifika, her $\langle x, 1^i \rangle$ için $f$'nin bir sertifikasını içeren bir listedir. Listelerin uzunluğu polinomdur ve bir makine onları polinom zamanda denetler.
:::

Madde 2'deki toplamın $2^{q(|x|)}$ terimi vardır, ama çarpımın yalnızca polinom sayıda çarpanı olabilir.

::: proposition prop:shrp-parity-rules (⊕P için kurallar) {lean="none: Mathlib has no class of counting functions"}
$A \in \mathrm{\oplus P}$ olsun ve $q$ bir polinom olsun. O zaman şu kümeler $\mathrm{\oplus P}$ içindedir:

1. $A$'nın tümleyeni;
2. bütün $i \in \{1, \dots, q(|x|)\}$ için $\langle x, 1^i \rangle \in A$ olan bütün $x$'lerin kümesi;
3. en az bir $i \in \{1, \dots, q(|x|)\}$ için $\langle x, 1^i \rangle \in A$ olan bütün $x$'lerin kümesi.
:::

::: proof
$f$, $A$'ya ait olsun. $f(x) + 1$ sayısı ancak ve ancak $f(x)$ çift sayı ise tek sayıdır. Bu, Madde 1'dir. Bir çarpım ancak ve ancak bütün çarpanları tek sayı ise tek sayıdır. Demek ki $\prod_i f(\langle x, 1^i \rangle)$, Madde 2'deki kümeye aittir. Madde 3 için şunu alın:
$$ 1 + \prod_{i=1}^{q(|x|)} \left( 1 + f(\langle x, 1^i \rangle) \right) . $$ {#eq:shrp-or}
Bu sayı ancak ve ancak çarpanlardan en az biri çift sayı ise tek sayıdır ve bu, $f(\langle x, 1^i \rangle)$ sayılarından en az birinin tek sayı olduğu anlamına gelir. @lem:shrp-closure gereğince bütün bu fonksiyonlar $\mathrm{\#P}$ içindedir.
:::

::: example ex:shrp-parity (Üç sayım)
$2, 6, 4$ sayımları için @eq:shrp-or ifadesi $1 + 3 \cdot 7 \cdot 5 = 106$'dır ve bu bir çift sayıdır. $2, 3, 4$ sayımları için $1 + 3 \cdot 4 \cdot 5 = 61$'dir ve bu bir tek sayıdır, çünkü $3$ tek sayıdır.
:::

## Bir niceleyici

Bir kümenin iki elemanı varsa parite onları görmez. Ama rastgele denklemler çoğu zaman tek bir sağ kalan bırakır ve sayım tek sayı olur. Birçok denklem sistemi denersek, yüksek olasılıkla bunlardan biri bunu yapar ve @eq:shrp-or onu bulur.

::: lemma lem:shrp-quantifier (Bir niceleyici parite olur) {lean="none: a statement about a class of counting functions and random words"}
$C \in \mathrm{\oplus P}$ olsun ve $p, q, a$, $q \geq 1$ olmak üzere polinomlar olsun. Şu özellikte bir $D \in \mathrm{\oplus P}$ kümesi ve bir $r$ polinomu vardır. $x \in \{0, 1\}^n$ ve $v \in \{0, 1\}^{p(n)}$ olsun. O zaman şu iki önerme,
$$ \exists y \in \{0, 1\}^{q(n)} \; \langle \langle x, v \rangle, y \rangle \in C \qquad \text{ve} \qquad \langle \langle x, v \rangle, w \rangle \in D $$
en çok $2^{-a(n)}$ oranındaki bir kısmı dışında bütün $w \in \{0, 1\}^{r(n)}$ kelimeleri için ya ikisi birden doğru ya da ikisi birden yanlıştır.
:::

::: proof
$q = q(n)$ yazın ve $\ell = 8 q \cdot a(n)$ koyun. $a(n) = 0$ ise iddia boştur, çünkü oran $1$ olabilir. $w$ kelimesi, $\ell$ bağımsız denemenin rastgele seçimlerini içerir. Deneme $i$, @thm:shrp-valiant-vazirani ispatındaki gibi, bir $k \in \{2, \dots, q + 1\}$ sayısını ve $q$ bit için $k$ rastgele denklemi seçer. En çok $q + 2$ rastgele seçim $k$ sayısını verir ve denklemler için $(q + 1)^2$ rastgele seçim yeterlidir. Demek ki $w$'nin $r(n) = \ell \, (q + 2 + (q + 1)^2)$ harfi olsun. Bir deneme bütün rastgele seçimlerini kullanmak zorunda değildir.

$f \in \mathrm{\#P}$, $C$'ye ait olsun, $S$, $\langle \langle x, v \rangle, y \rangle \in C$ olan $q$ uzunluğundaki bütün $y$'lerin kümesi olsun ve aşağıdaki koşulu sağlayan bütün kelimeler üzerinden alınan şu toplamı tanımlayın:
$$ g_i = \sum_{y} f(\langle \langle x, v \rangle, y \rangle) \qquad \text{toplamdaki } y \in \{0, 1\}^q \text{ şu denemenin denklemlerini sağlar: } i . $$
Bir terim ancak ve ancak $y \in S$ ise tek sayıdır. Demek ki $g_i$'nin paritesi, $S$'nin deneme $i$'de sağ kalanlarının sayısının paritesiyle aynıdır. $D$, en az bir $g_i$'nin tek sayı olduğu bütün $\langle \langle x, v \rangle, w \rangle$ kelimelerinin kümesi olsun.

$S$ boş ise her $w$ için bütün $g_i$'ler çift sayıdır. $S$ boş değilse deneme $i$ en az $\frac{1}{8q}$ olasılıkla tam olarak bir sağ kalan bırakır ve o zaman $g_i$ tek sayıdır. Denemeler bağımsızdır, dolayısıyla bütün $g_i$'lerin çift sayı olması olasılığı en çok şudur:
$$ \left( 1 - \tfrac{1}{8q} \right)^{\ell} \leq \exp \left( - \frac{\ell}{8q} \right) = \exp(-a(n)) \leq 2^{-a(n)} . $$

Geriye $D \in \mathrm{\oplus P}$ olduğunu görmek kalır. $y$, $w$'nin deneme $i$'deki denklemlerini sağlıyorsa değeri $f(\langle \langle x, v \rangle, y \rangle)$, aksi hâlde $0$ olan fonksiyon $\mathrm{\#P}$ içindedir: bir makine denklemleri ve sertifikayı denetler. @lem:shrp-closure gereğince, $y$ üzerindeki $g_i$ toplamı, $x$, $v$, $w$ ve $1^i$'nin bir fonksiyonu olarak $\mathrm{\#P}$ içindedir. @prop:shrp-parity-rules içindeki Madde 3, $i$ üzerindeki tikel evetlemeyi verir. Bu kurallardaki değişim aralıkları, bütün kelimenin uzunluğunun polinomlarıdır. Bu yüzden $y$'yi daha uzun kelimeler üzerinde dolaştırırız ve yalnızca $q(n)$ uzunluğundaki bir kelimenin sıfırlarla tamamlanmış hâli olanları sayarız. $i > \ell$ için $g_i = 0$ koyarız.
:::

## Düzey düzey

::: theorem thm:shrp-ph-parity (Hiyerarşi ve parite) {lean="none: Mathlib has no polynomial hierarchy"}
$A \in \mathrm{PH}$ olsun ve $a$ bir polinom olsun. Öyle bir $B \in \mathrm{\oplus P}$ kümesi ve öyle bir $r$ polinomu vardır ki her $x$ için $x \in A \iff \langle x, w \rangle \in B$ denkliği, en çok $2^{-a(|x|)}$ oranındaki bir kısmı dışında bütün $w \in \{0, 1\}^{r(|x|)}$ kelimeleri için geçerlidir.

Demek ki $\mathrm{PH} \subseteq \mathrm{BPP}^{\mathrm{\oplus P}}$ olur ve kâhine sorulan bir soru yeterlidir.
:::

İspat niceleyicileri içeriden dışarıya doğru kaldırır. Her düzeyde rastgele seçimler, dıştaki değişkenlerin bütün değerleri için aynı anda iyi olmalıdır.

::: proof
İddiayı $\Sigma_k^p \cup \Pi_k^p$ içindeki bütün kümeler ve bütün $a$ polinomları için $k$ üzerinde tümevarımla gösteririz. $k = 0$ için $A$ kümesi $\mathrm{P}$ içindedir. $B$, $x \in A$ ve $|w| = 1$ olan bütün $\langle x, w \rangle$ ikililerinin kümesi olsun. Hata yoktur.

İddia $k$ için geçerli olsun. $A$ için geçerliyse, $B$'nin tümleyeniyle, $A$'nın tümleyeni için de geçerlidir (@prop:shrp-parity-rules). Demek ki $A \in \Sigma_{k+1}^p$ alabiliriz. Birinci niceleyiciyi ayırırız. @def:phie-hierarchy ve @prop:phie-rules içindeki Madde 1 gereğince öyle bir $q \geq 1$ polinomu ve öyle bir $A' \in \Pi_k^p$ kümesi vardır ki uzunluğu $n$ olan bütün $x$'ler için şu geçerlidir:
$$ x \in A \iff \exists y \in \{0, 1\}^{q(n)} \; \langle x, y \rangle \in A' . $$

*İç düzey.* $a'$, $a + q + 1$ polinomunun bütün katsayılarının mutlak değerleri alınarak elde edilen polinom olsun. O zaman bütün $m \geq n$ için $a'(m) \geq a(n) + q(n) + 1$ olur. $A'$ ve $a'$ için varsayım bir $B' \in \mathrm{\oplus P}$ kümesi verir. Bütün $z = \langle x, y \rangle$ kelimelerinin uzunluğu $2n + 2 + q(n) \geq n$'dir. Demek ki onlara ait $v$ kelimelerinin uzunluğu aynıdır: $p(n)$. Her $y$ için $z \in A'$ ve $\langle z, v \rangle \in B'$ önermeleri, bütün $v$'lerin en çok $2^{-a(n) - q(n) - 1}$ oranındaki bir kısmı için uyuşmaz. $2^{q(n)}$ tane $y$ kelimesi vardır. Birleşim sınırı gereğince $v$'lerin en çok $2^{-a(n) - 1}$ oranındaki bir kısmı en az bir $y$ için yanlıştır. Öbür her $v$ için $x \in A$ ancak ve ancak $\langle \langle x, y \rangle, v \rangle \in B'$ olan bir $y \in \{0, 1\}^{q(n)}$ varsa geçerlidir.

*Dış niceleyici.* $C$, $\langle \langle x, y \rangle, v \rangle \in B'$ olan bütün $\langle \langle x, v \rangle, y \rangle$ kelimelerinin kümesi olsun. @lem:shrp-closure gereğince $\mathrm{\oplus P}$ içindedir. $C$ ve $a + 1$ polinomuyla @lem:shrp-quantifier, bir $D \in \mathrm{\oplus P}$ kümesi ve bir $r(n)$ uzunluğundaki $w$ kelimelerini verir. $B$, $|v| = p(|x|)$, $|w| = r(|x|)$ ve $\langle \langle x, v \rangle, w \rangle \in D$ olan bütün $\langle x, vw \rangle$ ikililerinin kümesi olsun. Rastgele bir $vw$ kelimesinin birinci parçası en çok $2^{-a(n)-1}$ olasılıkla yanlıştır ve her iyi $v$ için ikinci parça en çok $2^{-a(n)-1}$ olasılıkla yanlıştır. Toplam en çok $2^{-a(n)}$'dir.

*Sınıf.* $a = 2$ için hata en çok $\frac14$'tür. Bir makine $w$'yi rastgele seçimleriyle seçer ve $\langle x, w \rangle \in B$ olup olmadığını sorar.
:::

::: pitfall pit:shrp-parity-permanent (2 modülüne göre permanent kolaydır)
$2$ modülüne göre $1$ ile $-1$ arasında fark yoktur. Demek ki $2$ modülüne göre permanent, $2$ modülüne göre determinanttır ve yok etme onu polinom zamanda bulur (@exr:shrp-mod-two). Bu, $\mathrm{\oplus P}$'yi $\mathrm{P}$ içine koymaz: @thm:shrp-valiant içindeki $4^{3m} s$ sayısı her zaman çift sayıdır ve $s$'nin paritesi kaybolur.
:::

::: check chk:shrp-parity
1. Bir formülü sağlayan $6$ atama vardır. Rastgele bir denklemden sonra $3$ tanesi kalır. Parite önce ve sonra ne söyler?
2. $2^n$ tane $f_i$ çarpanının çarpımı ancak ve ancak bütün çarpanlar tek sayı ise tek sayıdır. Yine de @prop:shrp-parity-rules içindeki Madde 2 neden yalnızca polinom sayıda çarpana izin verir?
3. @thm:shrp-ph-parity ispatında neden bütün $y$'ler için iyi olan bir $v$'ye ihtiyacımız vardır? Her $y$ için $\frac13$ hatayla ispat nerede başarısız olurdu?
:::
