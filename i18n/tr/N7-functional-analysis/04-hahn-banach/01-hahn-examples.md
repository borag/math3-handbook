---
title: "Genişletme problemi"
source: content/N7-functional-analysis/04-hahn-banach/01-hahn-examples.md
source_hash: "7924cace"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X$ bir normlu uzay, $M$, $X$'in bir alt uzayı ve $f$, $M$ üzerinde sınırlı bir doğrusal fonksiyonel olsun. $f$'nin bir genişlemesi, $X$ üzerinde, her $m \in M$ için $F(m) = f(m)$ olan bir $F$ fonksiyonelidir. $\lVert F \rVert = \lVert f \rVert$ olan bir $F \in X^*$ genişlemesi istiyoruz.

Doğrusal cebir hemen bir genişleme verir. $M$'nin bir tabanını alın, Zorn lemmasıyla onu $X$'in bir tabanına genişletin ve $F$, yeni taban vektörlerinde $0$ olsun. Ama bu $F$ sınırlı olmak zorunda değildir ve normu $f$'nin normundan büyük olabilir. $\lVert F \rVert$'yi veren supremum daha büyük bir küme üzerinden alındığı için, her genişlemede $\lVert F \rVert \ge \lVert f \rVert$ olur. Demek ki soru, normun aynı kalıp kalamayacağıdır.

## Düzlemde üç norm

::: example ex:hahn-plane (Düzlemdeki genişlemeler)
$M$, $\mathbb{R}^2$'nin birinci ekseni ve $f(t, 0) = t$ olsun; o zaman üç normun her biri için $\lVert f \rVert = 1$'dir. Her genişleme, gerçek bir $c$ sayısı için $F(x, y) = x + c y$ biçimindedir. A1'deki ve Bölüm 3'teki dualite gereğince $F$'nin normu $\lVert \cdot \rVert_1$ için $\max(1, |c|)$, $\lVert \cdot \rVert_2$ için $\sqrt{1 + c^2}$ ve $\lVert \cdot \rVert_\infty$ için $1 + |c|$'dir. Demek ki normu $1$ olan genişlemeler, $\lVert \cdot \rVert_1$ için $|c| \le 1$ olan $F$'ler, öteki iki norm için ise yalnızca $F(x, y) = x$'tir.
:::

@ex:hahn-plane örneğindeki üç yanıt, olabilecek iki şeyi gösterir. Ya genişleme tektir ya da genişlemelerden oluşan bütün bir aralık vardır. Kısım 4.2, genel ispatın her adımının böyle bir aralıkla karşılaştığını ve aralığın hiçbir zaman boş olmadığını gösterir.

## Yoğun alt uzaylar ve Hilbert uzayları

İki durum zaten çözülmüştür. $M$, $X$ içinde yoğun ise $f$, $M$ üzerinde düzgün süreklidir ve $\mathbb{R}$ tamdır. Demek ki N3'ün genişletme teoremi (@thm:cmpl-extension) gereğince $f$'nin $X$'e tek bir sürekli $F$ genişlemesi vardır. $M$ üzerindeki doğrusal bağıntıların limitlerini alarak bu $F$'nin doğrusal olduğu görülür. $M$ üzerindeki aynı sınırın limitlerini alarak $|F(x)| \le \lVert f \rVert \lVert x \rVert$ elde edilir. Demek ki $\lVert F \rVert = \lVert f \rVert$ olur ve başka bir sınırlı genişleme yoktur. Bölüm 3 bunu $c_0$, $\ell^1$ ve $\ell^p$ içindeki $c_{00}$ için kullandı.

$X$ bir Hilbert uzayı ve $M$ kapalı ise yanıtı Bölüm 2 verir (@prop:hilb-extension). $P_M$, $M$ üzerine ortogonal izdüşüm olmak üzere, aynı normlu tek genişleme $F = f \circ P_M$ fonksiyonelidir. Bu, @ex:hahn-plane örneğinde $\lVert \cdot \rVert_2$ için verilen yanıttır: $P_M(x, y) = (x, 0)$ ve $F(x, y) = x$.

Genel bir normlu uzayda ortogonal izdüşüm yoktur ve bir $M$ alt uzayı yoğun olmak zorunda değildir. Sıradaki örnekte bu iki aracın hiçbiri işe yaramaz.

::: example ex:hahn-limit ($c$ üzerinde limit)
$X = \ell^\infty$ ve $M = c$, yani yakınsak dizilerin uzayı olsun. $f(x) = \lim_k x_k$ fonksiyoneli için $|f(x)| \le \lVert x \rVert_\infty$ ve $f(\mathbf{1}) = 1$, dolayısıyla $\lVert f \rVert = 1$ olur. $c$ alt uzayı $\ell^\infty$ içinde kapalıdır ve yoğun değildir, çünkü $y = (1, -1, 1, -1, \ldots)$ için her $x \in c$ dizisinde $\lVert x - y \rVert_\infty \ge 1$ olur.
:::

@ex:hahn-limit örneğindeki limitin $\ell^\infty$'a normu $1$ olan bir genişlemesi var mıdır? Ortada hiçbir formül görünmüyor. $b \in \ell^1$ olan bir $F(x) = \sum_k b_k x_k$ toplamı işe yaramaz. Bu toplam $f$'yi genişletiyorsa her $k$ için $b_k = F(e_k) = f(e_k) = 0$, dolayısıyla $F = 0$ olur, oysa $f(\mathbf{1}) = 1$'dir. Kısım 4.7 bir genişleme bulur ve böyle her genişlemenin, $\ell^\infty$'un dualinin yeni bir elemanı olduğunu gösterir.

::: check chk:hahn-examples
1. $\lVert \cdot \rVert_\infty$ normlu $\mathbb{R}^2$ içinde $M$, $(1, 1)$ noktasından geçen doğru ve $f(t, t) = t$ olsun. $\lVert f \rVert$ değerini ve $f$'nin aynı normlu bütün genişlemelerini bulun.
2. $\lVert \cdot \rVert_1$ normlu $\mathbb{R}^2$ içinde $M$, $(1, 1)$ noktasından geçen doğru ve $f(t, t) = t$ olsun. $\lVert f \rVert$ değerini ve $f$'nin aynı normlu bütün genişlemelerini bulun.
3. @ex:hahn-limit örneğinde, her $x \in c$ için $\lVert x - y \rVert_\infty \ge 1$ olduğunu gösterin.
:::
