---
title: Aynı büyüklük
source: content/F1-proofs/10-cardinality/01-same-size.md
source_hash: "e07dff41"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir salonda sandalye sayısının kişi sayısına eşit olduğunu saymadan nasıl kontrol edersiniz? Herkesten oturmasını isteyin. Her kişinin bir sandalyesi varsa ve boş sandalye kalmıyorsa sayılar eşittir. İki kümeyi, elemanlarını eşleyerek karşılaştırırsınız ve hiçbir sayı kullanmazsınız. Bu eşleme, kişiler kümesinden sandalyeler kümesine bir birebir örten fonksiyondur. Bu fikir, saymanın mümkün olmadığı sonsuz kümeler için de işe yarar.

## Eşgüçlü kümeler

::: definition def:equinumerous (Eşgüçlü kümeler)
$A$ ve $B$ kümeleri için bir $f \colon A \to B$ birebir örten fonksiyonu varsa bu iki kümeye **eşgüçlü** (equinumerous) veya aynı büyüklükte denir. Bunu $A \approx B$ ile yazarız.
:::

::: lean def:equinumerous
:::

$A \approx B$ olduğunu ispatlamak için bir $f \colon A \to B$ fonksiyonu bulur ve onun birebir ve örten olduğunu ispatlarsınız. Çoğu zaman bir $g \colon B \to A$ fonksiyonu bulup $g \circ f = \operatorname{id}_A$ ve $f \circ g = \operatorname{id}_B$ olduğunu kontrol etmek daha kolaydır. O zaman @thm:bijective-iff-inverse gereğince $f$ birebir örtendir. $A \not\approx B$ olduğunu ispatlamak için $A$'dan $B$'ye hiçbir fonksiyonun birebir örten olmadığını göstermelisiniz. Birebir örten olmayan tek bir fonksiyon hiçbir şey ispatlamaz.

::: example ex:card-small-sets (Sonlu örnekler)
1. $\{a, b, c\} \approx \{1, 2, 3\}$, çünkü $a \mapsto 1$, $b \mapsto 2$, $c \mapsto 3$ birebir örten bir fonksiyondur. Bu iki küme arasında $3 \cdot 2 \cdot 1 = 6$ birebir örten fonksiyon vardır ve bir tanesi yeter.
2. $\{1, 2, 3\} \not\approx \{1, 2\}$. $\{1, 2, 3\}$'ten $\{1, 2\}$'ye giden bir fonksiyon, üç elemandan ikisine aynı değeri verir, bu yüzden birebir değildir. @sec:finite-sets bu türden önermeleri genel olarak ispatlar.
3. Boş fonksiyon sayesinde $\varnothing \approx \varnothing$ olur ve $\varnothing \not\approx \{1\}$ olur, çünkü $\{1\}$'den $\varnothing$'e giden hiçbir fonksiyon yoktur.
:::

::: example ex:card-hilbert-hotel (Sembollerle otel)
$P = \{1, 2, 3, \dots\}$ pozitif tam sayılar kümesi olsun. Hilbert'in otelindeki ilk hamle, $s \colon P \to P \setminus \{1\}$, $s(n) = n + 1$ fonksiyonudur. Bu fonksiyon birebirdir, çünkü $n + 1 = n' + 1$ eşitliğinden $n = n'$ çıkar. Örtendir, çünkü her $m \geq 2$ için $m = s(m - 1)$ ve $m - 1 \in P$ olur. Böylece $P \approx P \setminus \{1\}$ olur. $P$ kümesi, bir elemanı eksik olan kendi bir parçasıyla aynı büyüklüktedir.
:::

::: example ex:card-even-numbers (Çift sayılar)
$E = \{0, 2, 4, \dots\}$ çift doğal sayılar kümesi olsun. $d \colon \mathbb{N} \to E$, $d(n) = 2n$ fonksiyonu birebir örtendir: tersi, $E$'yi $\mathbb{N}$'ye gönderen $m \mapsto m / 2$ fonksiyonudur. Böylece $E$ hiçbir tek sayıyı içermese de $\mathbb{N} \approx E$ olur.
:::

::: example ex:card-integers (Tam sayılar)
Tam sayıları $0, 1, -1, 2, -2, 3, -3, \dots$ sırasıyla sıralayın. Her tam sayının listedeki yeri, $z \colon \mathbb{N} \to \mathbb{Z}$ fonksiyonunu verir:
$$ z(n) = \begin{cases} n/2 & \text{eğer } n \text{ çiftse}, \\ -(n + 1)/2 & \text{eğer } n \text{ tekse}. \end{cases} $$
Böylece $z(0) = 0$, $z(1) = -1$, $z(2) = 1$, $z(3) = -2$, $z(4) = 2$ olur. Çift sayılar $0$ ve pozitif tam sayılara, tek sayılar negatif tam sayılara gider. İki parçanın her birinde $z$, tersi olan doğrusal bir fonksiyondur: $k \geq 0$ için $k \mapsto 2k$ ve $k < 0$ için $k \mapsto -2k - 1$. Bunlar birlikte $z$'nin tersini verir, bu yüzden $z$ birebir örtendir ve $\mathbb{N} \approx \mathbb{Z}$ olur.
:::

Her örnekte sonsuz bir küme, kendi bir öz alt kümesiyle aynı büyüklüktedir. Bu durum sonlu bir küme için olamaz, bunu @sec:finite-sets ispatlar. Konunun ilk şaşırtıcı yanı da budur.

## Aralıklar ve doğru

Gerçek sayı kümeleri arasındaki birebir örten fonksiyonlar bir aralığın uzunluğunu değiştirebilir, hatta sınırlı bir aralığı bütün doğru boyunca uzatabilir.

::: example ex:card-intervals (İki aralık)
$a < b$ ve $c < d$ gerçek sayılar olsun. $f(x) = c + \frac{d - c}{b - a}(x - a)$ fonksiyonu, $f(a) = c$ ve $f(b) = d$ olan doğrusal fonksiyondur. Artandır, $(a, b)$ aralığını $(c, d)$ aralığının üzerine gönderir ve tersi $y \mapsto a + \frac{b - a}{d - c}(y - c)$ fonksiyonudur. Böylece herhangi iki açık aralık eşgüçlüdür. Örneğin $x \mapsto 2x - 1$ ile $(0, 1) \approx (-1, 1)$ olur ve $x \mapsto 100x$ ile $(0, 1) \approx (0, 100)$ olur.
:::

::: example ex:card-interval-line (Bir aralık ve doğru)
$k \colon \mathbb{R} \to (-1, 1)$, $k(t) = \frac{t}{1 + \lvert t \rvert}$ fonksiyonu birebir örtendir. Önce, $\lvert k(t) \rvert = \frac{\lvert t \rvert}{1 + \lvert t \rvert} < 1$ olduğundan $k(t)$, $(-1, 1)$ içinde yer alır. Sonra $h \colon (-1, 1) \to \mathbb{R}$, $h(s) = \frac{s}{1 - \lvert s \rvert}$ olsun. $\lvert s \rvert < 1$ olduğundan bu fonksiyon tanımlıdır. $1 - \lvert k(t) \rvert = \frac{1}{1 + \lvert t \rvert}$ olduğundan şunu buluruz:
$$ h(k(t)) = \frac{t}{1 + \lvert t \rvert} \cdot (1 + \lvert t \rvert) = t . $$
Aynı biçimde $1 + \lvert h(s) \rvert = \frac{1}{1 - \lvert s \rvert}$ olduğundan $k(h(s)) = s$ olur. Dolayısıyla $h$, $k$'nin tersidir ve $\mathbb{R} \approx (-1, 1)$ olur. @ex:card-intervals ile birlikte, $\mathbb{R}$ doğrusu her açık aralıkla aynı büyüklüktedir.
:::

@fig:interval-to-line, $(-1, 1)$ aralığından $\mathbb{R}$'nin üzerine giden farklı bir birebir örten fonksiyonun resmini veriyor. Aralığı yarım çember biçiminde bükün ve çemberin merkezinden doğrunun üzerine izdüşürün. Aralığın uçlarına yakın noktalar doğru boyunca çok uzağa gider.

::: figure fig:interval-to-line {fig=f1-interval-to-line width=0.8}
İzdüşümle $(-1, 1)$ aralığından $\mathbb{R}$'nin üzerine giden birebir örten bir fonksiyon. Aralığın $s$ noktası, merkezi $C = (0, 1)$ ve yarıçapı 1 olan alt yarım çemberin $P$ noktasına düşer. $C$'den çıkıp $P$'den geçen ışın doğruyu $s / \sqrt{1 - s^2}$ noktasında keser. Doğrunun her noktasına tam bir kez ulaşılır.
:::

## Aynı büyüklük bir denklik bağıntısıdır

::: proposition prop:card-equinumerous-equivalence (Eşgüçlülük bir denklik bağıntısıdır)
Her $A$, $B$ ve $C$ kümesi için:

1. $A \approx A$;
2. $A \approx B$ ise $B \approx A$;
3. $A \approx B$ ve $B \approx C$ ise $A \approx C$.
:::

::: proof
1. Birim fonksiyon $\operatorname{id}_A$, $A$'dan $A$'ya birebir örten bir fonksiyondur.
2. $f \colon A \to B$ birebir örten bir fonksiyon olsun. @thm:bijective-iff-inverse gereğince $f$'nin bir tersi $f^{-1} \colon B \to A$ vardır ve $f$ bu fonksiyonun tersi olduğundan $f^{-1}$ birebir örtendir.
3. $f \colon A \to B$ ve $g \colon B \to C$ birebir örten fonksiyonlar olsun. O zaman @cor:fun-comp-bijective gereğince $g \circ f \colon A \to C$ birebir örtendir.
:::

::: lean prop:card-equinumerous-equivalence
:::

Önerme, $\approx$ bağıntısının bir denklik bağıntısının üç özelliğini taşıdığını söyler (@def:equivalence-relation). Bir fark vardır: $\approx$ verilmiş tek bir küme üzerinde bir bağıntı değildir, çünkü bütün kümelerin kümesi yoktur (@thm:russell). Uygulamada önerme, birebir örten fonksiyonları adım adım kurmanızı sağlar. @ex:card-intervals ve @ex:card-interval-line örneklerinde $(0, 1) \approx (-1, 1)$ ve $(-1, 1) \approx \mathbb{R}$ bulduk, dolayısıyla $t \mapsto h(2t - 1)$ bileşkesiyle $(0, 1) \approx \mathbb{R}$ olur.

::: pitfall pit:card-one-map
$A \not\approx B$ olduğunu ispatlamak için, $A$'dan $B$'ye giden ve birebir örten olmayan tek bir fonksiyon bulmak yetmez. $\mathbb{N}$'den $\mathbb{N}$'ye giden $n \mapsto n + 1$ fonksiyonu birebirdir ve örten değildir, ama birim fonksiyon sayesinde $\mathbb{N} \approx \mathbb{N}$ olur. Hiçbir birebir örten fonksiyonun bulunmadığını ispatlamalısınız ve bu ispat, @thm:no-injection-succ ve @thm:cantor-diagonal içindeki gibi, bütün fonksiyonlar hakkında bir akıl yürütme ister.
:::

::: pitfall pit:card-proper-subset
Sonlu kümelerde bir öz alt kümenin elemanları daha azdır. Sonsuz kümelerde bu kural geçersizdir: @ex:card-even-numbers örneğinde $E \subsetneq \mathbb{N}$ ama $E \approx \mathbb{N}$ olur. Sonsuz kümeler hakkındaki bir ispat “parça bütünden küçüktür” ilkesini kullanmamalıdır.
:::

::: check chk:card-same-size
1. $\{1, 2, 3, \dots\}$ kümesinden $\mathbb{N}$'ye birebir örten bir fonksiyon verin.
2. $(0, 1)$ aralığından $(3, 7)$ aralığına birebir örten bir fonksiyon ve tersini verin.
3. @ex:card-interval-line içindeki fonksiyonlar için $k(3)$ ve $h(-\frac12)$ değerlerini hesaplayın.
:::
