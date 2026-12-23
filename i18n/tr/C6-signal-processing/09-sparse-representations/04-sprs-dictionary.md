---
title: "Sözlükler, spark ve eşevrelilik"
source: content/C6-signal-processing/09-sparse-representations/04-sprs-dictionary.md
source_hash: "beaea817"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kayıt birkaç tıkı ve birkaç tonu birlikte içerebilir. Ne örnekler ne de Fourier tabanı onun kısa bir betimini verir. İki tabanın $2m$ vektörü birlikte bunu verir.

::: definition def:sprs-dictionary (Sözlük)
$\mathbb{K}^m$'nin bir sözlüğü, sütunlarının normu $1$ olan ve sütunları $\mathbb{K}^m$'yi geren bir $A = (a_1 \ \dots \ a_N)$ matrisidir. $N > m$ ise ona **artıklıklı sözlük** (redundant dictionary) denir. $y \in \mathbb{K}^m$'nin bir gösterimi, $Ax = y$ olan bir $x \in \mathbb{K}^N$ vektörüdür. En seyrek gösterimler şu problemin çözümleridir:
$$ \text{minimize edin: } \lVert x \rVert_0 \quad \text{kısıtlar:} \quad Ax = y . $$ {#eq:sprs-l0}
:::

::: lean def:sprs-dictionary
:::

Bir sözlüğün sütunlarına onun *atomları* da denir. $N > m$ için $A$'nın sıfır uzayının boyutu $N - m > 0$'dır, dolayısıyla her $y$'nin sonsuz çoklukta gösterimi vardır. Örneğin $(1, 0)$, $(0, 1)$ ve $\frac{1}{\sqrt2}(1, 1)$ sütunlarıyla $(2, 2)$ vektörünün, başkalarının yanında, $(2, 2, 0)$ ve $(0, 0, 2\sqrt2)$ gösterimleri vardır. İkincisi en seyrek olandır.

@sec:tfrq-frames kısmının diliyle bir sözlük bir çatıdır. Kanonik dual çatısı, Öklid normu en küçük olan gösterimi verir; bu gösterim nadiren seyrektir.

## Seyrek bir gösterim ne zaman biriciktir?

Aynı $y$'nin iki $x$ ve $z$ gösterimi, sıfır uzayının bir vektörü kadar farklıdır. Demek ki soru, sıfır uzayının sıfırdan farklı bir vektörünün ne kadar seyrek olabileceğidir.

::: definition def:sprs-spark (Spark)
$A$, $N > m$ olan bir $m \times N$ matris olsun. $A$'nın doğrusal bağımlı sütunlarının en küçük sayısına bir **matrisin spark sayısı** (spark of a matrix) denir. Başka bir deyişle, $Av = 0$ olan bir $v \ne 0$ vektörünün en küçük $\lVert v \rVert_0$'ıdır. Onun için $\operatorname{spark}(A)$ yazarız.
:::

::: lean def:sprs-spark
:::

Herhangi $m + 1$ sütun bağımlıdır, dolayısıyla $\operatorname{spark}(A) \le m + 1$'dir. Hiçbir sütun $0$ değilse $\operatorname{spark}(A) \ge 2$'dir ve değer, ancak ve ancak iki sütun paralelse $2$'dir. Onu tanımdan bulmak için bütün sütun kümelerini test ederdik ve bunların sayısı çok fazladır. Sıradaki sayı yalnızca çiftlerin çarpımlarını gerektirir.

::: definition def:sprs-coherence (Karşılıklı eşevrelilik)
Bir $A$ sözlüğünün **karşılıklı eşevrelilik**i (mutual coherence) şudur:
$$ \mu(A) = \max_{i \ne j} |\langle a_i, a_j \rangle| . $$ {#eq:sprs-coherence}
:::

::: lean def:sprs-coherence
:::

Sözlük belli olduğunda $\mu$ yazarız. Cauchy-Schwarz eşitsizliği (@thm:cip-cauchy-schwarz) gereğince $0 \le \mu \le 1$'dir. $N > m$ için $\mu > 0$'dır, çünkü $\mathbb{K}^m$ en çok $m$ ortonormal vektör içerir. Bütün çiftlerin çarpımları $A^* A$'nın elemanlarıdır, dolayısıyla $\mu$ yaklaşık $mN^2$ işleme mal olur. Üç sütunlu örnekte $\operatorname{spark}(A) = 3$ ve $\mu = \frac{1}{\sqrt2}$'dir.

::: lemma lem:sprs-null-vector (Sıfır uzayının vektörleri yayılmıştır)
$A$, eşevreliliği $\mu$ olan bir sözlük ve $Av = 0$ olsun. O zaman her $i$ için şu geçerlidir:
$$ |v_i| \le \frac{\mu}{1 + \mu} \, \lVert v \rVert_1 . $$ {#eq:sprs-null-vector}
:::

::: proof
$\langle a_i, a_i \rangle = 1$ olduğundan şu geçerlidir:
$$ 0 = \langle a_i, Av \rangle = v_i + \sum_{j \ne i} \langle a_i, a_j \rangle v_j . $$
Demek ki $|v_i| \le \mu \sum_{j \ne i} |v_j| = \mu (\lVert v \rVert_1 - |v_i|)$'dir. Bunu $|v_i|$ için çözün.
:::

::: lean lem:sprs-null-vector
:::

::: theorem thm:sprs-uniqueness (Biricik seyrek gösterimler)
$A$, eşevreliliği $\mu$ olan artıklıklı bir sözlük olsun.

1. $\lVert x \rVert_0 < \frac12 \operatorname{spark}(A)$ ve $y = Ax$ ise $y$'nin başka her $z$ gösterimi için $\lVert z \rVert_0 > \lVert x \rVert_0$'dır.
2. $2k \ge \operatorname{spark}(A)$ ise $A$ altındaki görüntüleri aynı olan iki farklı $k$-seyrek vektör vardır.
3. $\operatorname{spark}(A) \ge 1 + \frac1\mu$.

Demek ki sıfırdan farklı elemanlarının sayısı $\frac12 \big( 1 + \frac1\mu \big)$'den az olan bir gösterim, biricik en seyrek gösterimdir.
:::

::: proof
Madde 1. $Az = Ax$ ve $z \ne x$ olsun. O zaman $z - x$, sıfır uzayının sıfırdan farklı bir vektörüdür, dolayısıyla şu geçerlidir:
$$ \operatorname{spark}(A) \le \lVert z - x \rVert_0 \le \lVert z \rVert_0 + \lVert x \rVert_0 < \lVert z \rVert_0 + \tfrac12 \operatorname{spark}(A) . $$
Buradan $\lVert z \rVert_0 > \frac12 \operatorname{spark}(A) > \lVert x \rVert_0$ çıkar.

Madde 2. $v \ne 0$ ve $\lVert v \rVert_0 = \operatorname{spark}(A) \le 2k$ olmak üzere $Av = 0$ olsun. $v$'nin desteğini, her birinin en çok $k$ elemanı olan iki ayrık kümeye ayırın ve $x$ ile $z$'nin destekleri bu iki kümede olmak üzere $v = x - z$ olsun. O zaman $x \ne z$ ve $Ax = Az$'dir.

Madde 3. $Av = 0$ olmak üzere $v \ne 0$ ve $s = \lVert v \rVert_0 = \operatorname{spark}(A)$ olsun. @eq:sprs-null-vector eşitsizliğini desteğin $s$ indisi üzerinden toplayın: $\lVert v \rVert_1 \le \frac{s \mu}{1 + \mu} \lVert v \rVert_1$. Demek ki $s \ge \frac{1 + \mu}{\mu}$'dür. Son iddia madde 1 ve 3'ten çıkar.
:::

::: lean thm:sprs-uniqueness
:::

$N = m$ için bir sözlüğün sütunları bir tabandır. O zaman her gösterim biriciktir, dolayısıyla son iddia $\mu > 0$ için de geçerlidir.

Eşevrelilik ne kadar küçük olabilir? Çok sayıda birim vektör, ikişer ikişer neredeyse ortogonal olamaz.

::: proposition prop:sprs-welch (Welch sınırı) {lean="none: the Welch bound needs the trace and the Frobenius norm of the Gram matrix of a dictionary with a Cauchy-Schwarz bound for its eigenvalues, which has no short proof from Mathlib"}
$\mathbb{K}^m$'de $N \ge 2$ sütunu olan bir sözlük **Welch sınırı**nı (Welch bound) sağlar:
$$ \mu(A) \ge \sqrt{\frac{N - m}{m (N - 1)}} . $$ {#eq:sprs-welch}
:::

Fikir, $G = A^*A$ matrisi için $G^2$'nin izini iki yoldan hesaplamaktır. Elemanları en çok $N + N(N - 1)\mu^2$ verir. Matrisin, toplamları $N$ olan en çok $m$ tane sıfırdan farklı özdeğeri vardır; bu, en az $\frac{N^2}{m}$ verir. @exr:sprs-welch ayrıntıları ister.

Sınıra ulaşılabilir (@exr:sprs-three-vectors). $m = 64$ ve $N = 128$ için sınır $\sqrt{\frac{1}{127}} = 0.0887$'dir.

::: example ex:sprs-spikes-cosines (Darbeler ve kosinüsler)
Sütunlar $\mathbb{R}^m$'nin $e_0, \dots, e_{m-1}$ birim vektörleri ve şu vektörler olsun:
$$ c_k(n) = \sqrt{\tfrac2m} \cos\!\Big( \frac{\pi k (n + \frac12)}{m} \Big) \quad (1 \le k < m) , \qquad c_0(n) = \tfrac{1}{\sqrt m} . $$ {#eq:sprs-cosines}
$c_k$ vektörleri $\mathbb{R}^m$'nin bir ortonormal tabanını oluşturur; bu, @sec:imgp-jpeg kısmının resimler için kullandığı kosinüs tabanıdır. $m$, $2$'nin bir kuvveti olsun. O zaman en büyük çarpım, başka yerlerin yanında $n = 0$ ve $k = 1$'de, $\mu = \sqrt{\frac2m} \cos \frac{\pi}{2m}$'dir. @fig:sprs-coherence, $\mu = 0.35185$ olan $m = 16$ durumunu gösterir.

$m = 64$ için $\mu = 0.17672$ ve $\frac12 (1 + \frac1\mu) = 3.33$'tür. Demek ki sıfırdan farklı en çok $3$ elemanı olan bir gösterim, biricik en seyrek gösterimdir.
:::

::: figure fig:sprs-coherence {fig=c6-sprs-coherence width=0.62}
$\mathbb{R}^{16}$'daki darbeler ve kosinüsler için $|\langle e_n, c_k \rangle|$ büyüklükleri. Koyu bir hücre büyük bir çarpımdır. Hiçbir çarpım $0.352$'yi aşmaz.
:::

::: check chk:sprs-dictionary
1. Bir sözlük $a$ ve $-a$'yı içerir. Eşevreliliği ve sparkı nedir?
2. Spark $m + 1$ olduğu hâlde @eq:sprs-l0 probleminin neden biricik olmayan bir çözümü bulunabilir?
3. Bir sözlük için $\mu = 0.1$'dir. @thm:sprs-uniqueness hangi $k$'ye kadar biricikliği garanti eder?
4. $\mathbb{R}^{10}$'un $100$ sütunu ve $\mu = 0.2$ olan bir sözlüğü olabilir mi?
:::
