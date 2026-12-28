---
title: BQP sınıfı
source: content/D14-computational-complexity/08-quantum/04-bqpc-class.md
source_hash: "c458a824"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tanım

::: definition def:bqpc-bqp (BQP sınıfı) {lean="none: Mathlib has no classes defined by time and no quantum circuits"}
Her $n \geq 0$ için $1^n$ girdisinden aşağıdakileri yazan, polinom zamanlı deterministik bir makine varsa, bir $A \subseteq \{0, 1\}^*$ kümesi $\mathrm{BQP}$ içindedir:

1. *çalışma kübitlerinin* $w \geq 0$ sayısını veren bir $1^w$ kelimesi,
2. $m = n + w + 2$ kübit üzerinde, Hadamard kapıları ve Toffoli kapılarından oluşan bir $Q_n$ devresi,
3. bir kübitin, yani *çıktı kübitinin* numarası;

ayrıca şu özellik istenir. Her $x \in \{0, 1\}^n$ için $\lvert x \rangle \lvert 0^w \rangle \lvert 11 \rangle$ durumuyla başlayın, $Q_n$'yi uygulayın ve çıktı kübitini ölçün. $x \in A$ ise sonuç en az $\frac23$ olasılıkla $1$'dir. $x \notin A$ ise sonuç en çok $\frac13$ olasılıkla $1$'dir.
:::

Buna **BQP sınıfı** (class BQP) denir. Harfler sınırlı hata (bounded error), kuantum ve polinom zaman anlamına gelir. Sonuç $1$ ise devrenin $x$'i *kabul ettiğini* söyleriz ve bunun olasılığı $\Pr[Q_n(x) = 1]$'dir. Üç açıklama:

- Makine yalnızca $1^n$'yi görür. Demek ki uzunluğu $n$ olan bütün kelimeler tek bir devreyi paylaşır ve $x$ bir taban durumu olarak girer. Makine polinom zamanda yazar, dolayısıyla $w$ ve $Q_n$'nin büyüklüğü en çok $n$'nin bir polinomu kadardır.
- Tek bir ölçüm vardır ve o da en sondadır. Ortadaki bir ölçümün yerine, kontrollü bir NOT, kübiti sonraki hiçbir kapının dokunmadığı yeni bir kübite kopyalar. Son olasılıklar aynıdır.
- Genlikler gerçektir ve bütün kapılar iki kapılık bir kümeden gelir. @thm:bqpc-shi gereğince bu iki kapı her ortogonal kapıya yaklaşır.

## Paralar

::: theorem thm:bqpc-bpp (Paralar kuantum kapılarıdır) {lean="none: Mathlib has no classes defined by time and no quantum circuits"}
$\mathrm{BPP} \subseteq \mathrm{BQP}$.
:::

::: proof
$M$, $A \in \mathrm{BPP}$ için $p = p(n)$ rastgele seçim kullanan bir makine olsun ve $D = \{ \langle x, r \rangle : |r| = p(|x|) , \; M(x, r) \text{ kabul eder} \}$ olsun. O zaman $D \in \mathrm{P}$ olur. @thm:bqpc-classical içindeki $Q$ devresini alın ve ondan önce $r$'nin $p$ kübitinin her birine bir Hadamard kapısı koyun. $r = 0^p$ ve $b = 0$ ile başlayın. Hadamard kapılarından sonra durum şudur:
$$ 2^{-p/2} \sum_{r \in \{0, 1\}^p} \lvert x \rangle \lvert r \rangle \lvert 0 \rangle \lvert 0^w \rangle \lvert 11 \rangle . $$
Sonra $Q$, $\langle x, r \rangle$'nin $d$ bitini $b$ kübitinin üzerine yazar. Çıktı kübiti $b$'dir. $1$ sonucunun olasılığı, $\langle x, r \rangle \in D$ olan $r$'lerin sayısının $2^{-p}$ katıdır. Bu, $\Pr[M(x) \text{ kabul eder}]$ olasılığıdır.
:::

$p = 0$ ile ispat, bir Toffoli kapıları devresiyle ve hatasız olarak, $\mathrm{P} \subseteq \mathrm{BQP}$ olduğunu gösterir. $r$'nin kübitleri farklı yollar için farklı kalır, dolayısıyla hiçbir şey birbirini götürmez.

## Küçük hatalar

Şimdi kapıların küçük hataları olduğunu varsayalım. Bir $M$ matrisi için $\lVert M \rVert$, uzunluğu $1$ olan $v$ vektörleri için $M v$'nin en büyük uzunluğu olsun. Ortogonal matrisler için $\lVert M \rVert = 1$'dir.

::: lemma lem:bqpc-errors (Hatalar toplanır) {lean="none: a sum of norms along a product; Mathlib has no such statement on gates"}
$U_1, \dots, U_s$ ve $V_1, \dots, V_s$, $2^m$ satırlı ve $\lVert U_i - V_i \rVert \leq \varepsilon_i$ koşulunu sağlayan ortogonal matrisler olsun.

1. $\lVert U_s \cdots U_1 - V_s \cdots V_1 \rVert \leq \varepsilon_1 + \dots + \varepsilon_s$ olur.
2. $\lvert \psi \rangle$ ve $\lvert \varphi \rangle$, farkının uzunluğu en çok $\varepsilon$ olan durumlar olsun. Her ölçüm ve her $S$ sonuç kümesi için, sonucun $S$ içinde olması olasılıkları birbirinden en çok $2 \varepsilon$ kadar farklıdır.
:::

::: proof
*Madde 1.* Matrisleri birbiri ardına değiştirin. Fark şudur:
$$ \sum_{i=1}^{s} U_s \cdots U_{i+1} \, (U_i - V_i) \, V_{i-1} \cdots V_1 . $$
$U_i - V_i$ dışındaki bütün çarpanlar ortogonaldir ve uzunlukları korur. Demek ki $i$ numaralı terimin normu en çok $\varepsilon_i$'dir.

*Madde 2.* $P$, sonucu $S$ içinde olan kelimelerin genliklerini koruyan ve öbürlerinin yerine $0$ koyan dönüşüm olsun. İki olasılık $\bigl| P \lvert \psi \rangle \bigr|^2$ ve $\bigl| P \lvert \varphi \rangle \bigr|^2$'dir. Bu iki vektörün $a$ ve $b$ uzunlukları için $a, b \leq 1$ ve üçgen eşitsizliği gereğince $|a - b| \leq \varepsilon$ olur. Demek ki $|a^2 - b^2| = |a - b| (a + b) \leq 2 \varepsilon$ olur.
:::

Demek ki $s$ kapılı bir devre her kapıda $\frac{1}{100 s}$ hatayı kaldırır: kabul olasılığı en çok $\frac{1}{50}$ değişir.

Bu ikisinden hangi kapıları kurabiliriz? Aşağıdaki teorem Y. Shi'nin makalesindendir [@shi2003, Teorem 1.1]. Onu ispatsız ifade ediyoruz ve bu kitaptaki hiçbir ispat onu kullanmaz.

::: theorem thm:bqpc-shi (Shi, yalnızca ifade) {lean="none: Mathlib has no quantum circuits; stated without a proof"}
$U$, $2^k$ satırlı bir ortogonal matris olsun ve $\varepsilon > 0$ olsun. Öyle bir $r \geq 0$, $r$ kübitin öyle bir $\lvert e \rangle$ durumu ve $k + r$ kübit üzerinde Hadamard kapıları ve Toffoli kapılarından oluşan öyle bir $Q$ devresi vardır ki şu özellik sağlanır. $k$ kübitin bütün $\lvert \psi \rangle$ durumları için $Q \lvert \psi \rangle \lvert e \rangle$ ile $(U \lvert \psi \rangle) \lvert e \rangle$'nin farkının uzunluğu en çok $\varepsilon$'dur. Aynı iki kapının bir devresi $\lvert e \rangle$'yi bir taban durumundan yapar.
:::

Başka bir sonlu kapı kümesinin aynı sınıfı vermesi için ayrıca $Q$'nun büyüklüğü için bir sınır ve $Q$'yu yazan bir makine gerekir. Bunu ispatlamıyoruz.

## Hata azaltma

::: proposition prop:bqpc-amplify (Hata azaltma) {lean="none: Mathlib has no classes defined by time and no quantum circuits"}
$A \in \mathrm{BQP}$ olsun ve $q$, değerleri $\{1, 2, \dots\}$ içinde olan bir polinom olsun. O zaman, @def:bqpc-bqp içindeki gibi, bütün $n$'ler için hatası $\frac13$ yerine en çok $2^{-q(n)}$ olan devreler vardır.
:::

::: proof
$k = 18 q(n)$ olsun. Yeni devre, değeri $1$ olan $2k$ yeni kübit yapar ve kontrollü NOT'larla yeni kübitler üzerinde $x$ kelimesinin $k$ kopyasını yapar. Sonra $Q_n$'yi, $k$ ayrı kübit grubunun her birine uygular. Her grubun $x$'in bir kopyası, kendi $w$ sıfırı ve iki biri vardır. Durum artık, taban durumlarındaki bazı kübitlerle birlikte, @eq:bqpc-product içindeki gibi $k$ durumun bir çarpımıdır.

$r$'nin birlerinin sıfırlarından çok olduğu $\langle x, r \rangle$ ikililerinin kümesi $\mathrm{P}$ içindedir. Demek ki @thm:bqpc-classical gereğince bir Toffoli kapıları devresi, $k$ çıktı kübitinin $\frac{k}{2}$'den çoğunun $1$ olup olmadığını bulur ve cevabı yeni bir kübite yazar. Bu, yeni çıktı kübitidir. Toffoli kapıları kelimeleri permüte eder. Demek ki $1$ cevabının olasılığı, bu adımdan önceki, birleri çoğunlukta olan $z$ kelimeleri üzerinde $a_z^2$'lerin toplamıdır. Bu, $k$ bağımsız ölçümün $\frac{k}{2}$'den çoğunun $1$ vermesi olasılığıdır.

Her ölçüm en çok $\frac13$ olasılıkla yanlıştır. Çoğunluk yanlışsa en az $\frac{k}{2}$ ölçüm yanlıştır. Bu, ortalamadan en az $\frac{k}{6}$ fazladır. Hoeffding eşitsizliği (@thm:hoeffding) gereğince olasılık en çok şudur:
$$ \exp \Bigl( - \frac{2 (k/6)^2}{k} \Bigr) = e^{-k/18} = e^{-q(n)} < 2^{-q(n)} . $$
:::

::: check chk:bqpc-class
1. $n = 0$ için tek bir $x$ kelimesi, yani boş kelime vardır. Bu kelime $A$ içindeyse $Q_0$ devresi ne yapmalıdır?
2. $1000$ kapılı bir devrede her kapının normda hatası en çok $10^{-6}$'dır. Kabul olasılığı ne kadar değişebilir?
3. $1$ ile başlayan kelimelerin kümesi için hiç kapısı olmayan devreler verin. $n = 0$ için ne yaparsınız?
:::
