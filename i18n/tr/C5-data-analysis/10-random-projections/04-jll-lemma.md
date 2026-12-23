---
title: "Johnson ve Lindenstrauss'un lemması"
source: content/C5-data-analysis/10-random-projections/04-jll-lemma.md
source_hash: "b16b4034"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:jll-one-vector sınırı sabit bir vektör için geçerlidir. $n$ noktalı bir kümenin $n(n - 1)/2$ farkı vardır ve kuyruk $k$'ye göre üstel olarak düştüğü için birleşim sınırı bunların hepsini korur.

## Lemma

::: theorem thm:jll-lemma (Johnson ve Lindenstrauss) {lean="none: the proof rests on the tail bound thm:jll-chi-squared, and Mathlib has no chi-squared law"}
$0 < \varepsilon < 1$ ve $n \ge 2$ olsun, $x_1, \dots, x_n \in \mathbb{R}^d$ olsun ve $k$ şu koşulu sağlayan bir tam sayı olsun:
$$ k \ge \frac{4 \ln n}{\varepsilon^2/2 - \varepsilon^3/3} . $$ {#eq:jll-bound}
$f$, $k$ satırlı Gauss türünde bir rastgele izdüşüm olsun. O zaman $f$ dönüşümü, en az $1/n$ olasılıkla, her $i$ ve $j$ için @eq:jll-keep koşulunu sağlar. Özel olarak, $\mathbb{R}^d$'den $\mathbb{R}^k$'ye giden ve $n$ noktanın bütün uzaklık karelerini $1 - \varepsilon$ ve $1 + \varepsilon$ çarpanları içinde koruyan en az bir doğrusal dönüşüm vardır.
:::

::: proof
Bir $i < j$ çifti alın. $x_i = x_j$ ise @eq:jll-keep koşulunun iki tarafı da 0'dır ve çift başarısız olamaz. Değilse $v = x_i - x_j \ne 0$ olsun. $f$ doğrusal olduğundan $f(x_i) - f(x_j) = f(v)$'dir. @eq:jll-one-vector ve @eq:jll-bound gereğince çiftin başarısız olma olasılığı en çok şudur:
$$ 2 e^{-k (\varepsilon^2/2 - \varepsilon^3/3)/2} \le 2 e^{-2 \ln n} = \frac{2}{n^2} . $$
$n(n - 1)/2$ çift vardır. Birleşim sınırı (@thm:union-bound) gereğince, en az bir çiftin başarısız olma olasılığı en çok şudur:
$$ \frac{n(n - 1)}{2} \cdot \frac{2}{n^2} = 1 - \frac{1}{n} . $$
Demek ki bütün çiftler en az $1/n$ olasılıkla koşulu sağlar. Bu olasılık pozitiftir, dolayısıyla $G$'nin en az bir değeri bu özelliği taşıyan bir dönüşüm verir.
:::

Buna **Johnson-Lindenstrauss lemması** (Johnson-Lindenstrauss lemma) denir. W. Johnson ve J. Lindenstrauss onu 1984'te rastgele bir alt uzay üzerine izdüşüm için ispatladı [@johnson1984]. S. Dasgupta ve A. Gupta böyle bir izdüşüm için @eq:jll-bound içindeki sabiti buldu [@dasgupta2003]; buradaki Gauss ispatı da aynı sabiti verir. $d$ boyutu @eq:jll-bound içinde görünmez.

## Satır sayısı

Bit eşlemler için $n = 1797$'dir. $\varepsilon = 0.5$ için @eq:jll-bound içindeki payda $\frac18 - \frac1{24} = \frac1{12}$, sağ taraf ise $48 \ln 1797 = 359.706$'dır, yani 360 satır yeter. $\varepsilon = 1$ için sağ taraf 179.853'tür, dolayısıyla $k \le 179$ için lemma hiçbir şey vermez. @eq:jll-bound eşitsizliğini $\varepsilon$ için çözmek @fig:jll-distortion içindeki kesikli eğriyi verir; $k = 360$ için $\varepsilon = 0.4997$, $k = 400$ için $0.4664$'tür.

Satır sayısı $\ln n$ gibi ve $\varepsilon^{-2}$ gibi büyür. $n = 10^6$ ve $\varepsilon = 0.1$ için @eq:jll-bound 11842 satır ister. Demek ki lemma, $d$ sayısı $\varepsilon^{-2} \ln n$'den çok daha büyük olduğunda işe yarar, Bölüm 1'in 64 sayımı için ise yaramaz.

## Başarı olasılığı

Lemma $1/n$ olasılığını vaat eder; bu, bit eşlemler için $1/1797$'dir. Onu yükseltmek için yeniden çekin ve her çekilişi izdüşürülmüş bütün uzaklıklarla kontrol edin: $T$ bağımsız çekilişin hepsinin başarısız olma olasılığı en çok $(1 - 1/n)^T \le e^{-T/n}$'dir. Daha çok satır da onu yükseltir (@exr:jll-beta). Uygulamada, @fig:jll-distortion içinde olduğu gibi, genellikle bir çekiliş başarılı olur.

## Hiçbir dönüşüm çok daha iyisini yapamaz

Noktalara bakan ve doğrusal olması gerekmeyen bir dönüşüm daha az satır kullanabilir miydi? K. Larsen ve J. Nelson, sabit bir çarpan farkıyla, kullanamayacağını ispatladı [@larsen2017].

::: proposition prop:jll-lower-bound (Larsen ve Nelson) {lean="none: the proof of Larsen and Nelson is an encoding argument over a large family of point sets, and Mathlib has no lower bounds of this kind for embeddings"}
Şu özelliği taşıyan bir $c > 0$ sabiti vardır. $n, d \ge 2$ tam sayılar olsun ve $\min\{n, d\}^{-0.4999} < \varepsilon < 1$ olsun. O zaman $\mathbb{R}^d$'de $n$ noktadan oluşan öyle bir küme vardır ki, bu kümeden $\mathbb{R}^m$'ye giden ve @eq:jll-keep koşulunu sağlayan her $f$ dönüşümü için $m \ge c \, \varepsilon^{-2} \ln n$ olur.
:::

## Daha hızlı dönüşümler

Bir Gauss dönüşümü her nokta için $kd$ çarpmaya, @prop:jll-signs önermesinin seyrek işaretleri ise bunun üçte birine mal olur. N. Ailon ve B. Chazelle'in hızlı dönüşümü $x$'i önce rastgele işaretlerle, sonra yaklaşık $d \log_2 d$ işlemde bir Hadamard matrisiyle, sonra da seyrek bir rastgele matrisle çarpar [@ailon2009]. İlk iki adım $x$'in kütlesini bütün koordinatlarına yayar ve bundan sonra seyrek bir matris yeter.

::: check chk:jll-lemma
1. $x_i = x_j$ olan çiftler birleşim sınırında neden sayılmaz? İspat, $f$'nin doğrusal olduğunu nerede kullanır?
2. $n$'nin karesi alınırsa @eq:jll-bound eşitsizliğinin sağ tarafı nasıl değişir? $\varepsilon$ 0.5'ten 0.25'e inerse nasıl değişir?
3. $\varepsilon = 0.5$ ile lemma hangi $n$ değerleri için $d = 1024$'ten az satır verir?
:::
