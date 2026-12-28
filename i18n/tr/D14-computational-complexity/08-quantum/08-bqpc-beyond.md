---
title: Hiyerarşinin ötesinde mi?
source: content/D14-computational-complexity/08-quantum/08-bqpc-beyond.md
source_hash: "7898b3d6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Çarpanlara ayırma

$\mathrm{FACTOR}$ kümesini hatırlayın: bu, sayıları ikili yazılışla verilen ve $N$'nin $1 < e \leq d$ olan bir $e$ böleninin bulunduğu $\langle N, d \rangle$ ikililerinin kümesidir. Bu küme $\mathrm{NP} \cap \mathrm{coNP}$ içindedir (@prop:npcr-factoring).

::: theorem thm:bqpc-shor (Shor, yalnızca ifade) {lean="none: Mathlib has no quantum circuits; stated without a proof"}
$\mathrm{FACTOR} \in \mathrm{BQP}$.
:::

P. W. Shor'un makalesi [@shor1997], $n$ ikili basamaklı bir sayının çarpanlarını $n$'ye göre polinom zamanda bulan, hatası küçük bir kuantum algoritması verir. Simon algoritması gibi o da, eşit uzaklıklarda eşit değerler alan bir fonksiyondan gizli bir periyot bulur. İspat C38 Kuantum Hesaplama cildine aittir. 25 Eylül 2026 tarihli, hakem denetiminden geçmemiş bir ön baskıda OpenAI, bütün çarpanları $1$ olasılıkla bulan, sabit ve sonlu bir kapı kümesi üzerinde polinom büyüklükte devreler iddia ediyor [@openai2026au]. Bu kitaptaki hiçbir ispat bu teoremi ya da bu iddiayı kullanmaz.

## İki fonksiyonun forrelation değeri

Simon probleminde bir $\mathrm{NP}$ makinesi aynı değeri alan iki kelimeyi tahmin edebilir. Tahminlerin de yardımcı olmadığı bir problem istiyoruz. $f, g : \{0, 1\}^n \to \{1, -1\}$ iki fonksiyon olsun. Onların **forrelation** değeri şu sayıdır:
$$ \Phi(f, g) = 2^{-3n/2} \sum_{x, y \in \{0, 1\}^n} f(x) \, (-1)^{x \cdot y} \, g(y) . $$ {#eq:bqpc-forrelation}
$g$'yi, $f$'den bütün kübitler üzerindeki Hadamard kapılarıyla elde ettiğimiz fonksiyonla karşılaştırır. Toplamın $4^n$ terimi vardır.

::: proposition prop:bqpc-forrelation (İki soruyla forrelation) {lean="none: Mathlib has no quantum circuits"}
$n \geq 1$ olsun.

1. Bütün $f$ ve $g$ için $-1 \leq \Phi(f, g) \leq 1$ olur.
2. $n + 1$ kübit üzerinde, $f$'ye bir ve $g$'ye bir kontrollü işaret sorusu soran bir devre vardır. Öbür kapıları $n + 2$ Hadamard kapısı ve $n$ kontrollü Hadamard kapısıdır. $\lvert 0^{n+1} \rangle$ ile başlar ve kontrol kübitinin ölçümü $\frac12 (1 + \Phi(f, g))$ olasılıkla $0$ verir.
:::

Burada $f$'ye bir işaret sorusu $\lvert x \rangle$'i $f(x)$ ile çarpar ve bir kübitin $c$ harfiyle kontrol edilen bir kapı yalnızca bu $c$ değerini taşıyan kelimeler üzerinde etki eder. Kontrollü Hadamard kapısı bir başka ortogonal kapıdır ve Hadamard ile Toffoli kapıları ona yalnızca yaklaşır (@thm:bqpc-shi).

::: proof
$\lvert F \rangle = 2^{-n/2} \sum_x f(x) \lvert x \rangle$ ve $\lvert G \rangle = 2^{-n/2} \sum_y g(y) \lvert y \rangle$ olsun. Bunlar durumdur. $\lvert \widehat F \rangle$, $\lvert F \rangle$'den $n$ kübitin her biri üzerinde $H$ ile elde ettiğimiz durum olsun. @eq:bqpc-hadamard-all gereğince
$$ \lvert \widehat F \rangle \cdot \lvert G \rangle = 2^{-n/2} \cdot 2^{-n/2} \cdot 2^{-n/2} \sum_{x, y} f(x) (-1)^{x \cdot y} g(y) = \Phi(f, g) . $$
Şimdi Madde 1, Cauchy-Schwarz eşitsizliğidir (@thm:orth-cauchy-schwarz).

Madde 2 için birinci kübit kontrol kübiti olsun. $n + 1$ kübitin hepsi üzerinde $H$'den sonra vektörün iki yarısı da düzgündür. Kontrol harfi $0$ için devre $f$'ye sorar ve öbür $n$ kübitin her birine $H$ uygular. Kontrol harfi $1$ için $g$'ye sorar. Şimdi durum şudur:
$$ \tfrac{1}{\sqrt2} \bigl( \lvert 0 \rangle \lvert \widehat F \rangle + \lvert 1 \rangle \lvert G \rangle \bigr) . $$
Kontrol kübiti üzerinde son bir Hadamard kapısından sonra kontrol harfi $0$ olan parça $\lvert 0 \rangle \, \frac12 ( \lvert \widehat F \rangle + \lvert G \rangle )$'dir. Uzunluğunun karesi $\frac14 (1 + 1 + 2 \Phi(f, g))$'dir.
:::

::: example ex:bqpc-forrelation (İki bit)
$n = 2$ ve $f(x) = (-1)^{x_1 x_2}$ olsun; böylece $f$'nin değerleri $1, 1, 1, -1$'dir. $\Phi(f, f)$ için toplamın $16$ terimi $8$ eder, dolayısıyla $\Phi(f, f) = 1$ olur ve sonuç $1$ olasılıkla $0$'dır. Sabit $g = 1$ fonksiyonu için toplam $4$'tür ve $\Phi(f, g) = \frac12$'dir. Sonuç $\frac34$ olasılıkla $0$'dır.
:::

Demek ki sabit bir $k$ ile $k$ tur, $\Phi(f, g) \geq \frac35$ olan ikilileri $|\Phi(f, g)| \leq \frac{1}{100}$ olan ikililerden ayırır. $0$ sonucunun olasılığı birinci durumda en az $0.8$, ikinci durumda en çok $0.505$'tir. S. Aaronson ve A. Ambainis, bunun için rastgele bir algoritmanın, $N = 2^n$ ve bir $c > 0$ sabitiyle, en az $c \, \frac{\sqrt N}{\log N}$ soru gerektirdiğini ispatladı [@aaronsonambainis2018, Teorem 1].

## Hiyerarşinin dışında bir kâhin

::: theorem thm:bqpc-raz-tal (Raz ve Tal, yalnızca ifade) {lean="none: Mathlib has no polynomial hierarchy and no quantum circuits; stated without a proof"}
$\mathrm{BQP}^A \not\subseteq \mathrm{PH}^A$ olan bir $A$ kümesi vardır.
:::

Burada $\mathrm{PH}^A$, $A$ kâhinli düzeylerin birleşimidir. R. Raz ve A. Tal [@raztal2022], bir kuantum algoritmasının tek bir soruyla ve $\frac{1}{\log N}$ mertebesinde bir avantajla düzgün dağılımlı girdilerden ayırt ettiği, girdilerin bir rastgele seçimini verir. Sabit derinlikli ve yarı polinom büyüklükteki Boole devreleri bunu yapamaz. S. Aaronson 2010'da böyle bir kâhinin, sabit derinlikli devreler hakkındaki bir sanıdan çıktığını göstermişti [@aaronson2010]. Teorem, kâhin olmadan $\mathrm{BQP} \not\subseteq \mathrm{PH}$ olduğunu söylemez.

## Ne ispatladık

@fig:bqpc-classes, bu kitabın ispatladığı kapsamaları gösterir.

::: figure fig:bqpc-classes {fig=d14-bqpc-classes width=0.75}
Bu kitabın sınıfları arasında $\mathrm{BQP}$ sınıfı. Bir çizgi, bir sınıftan yukarıdaki daha büyük bir sınıfa gider. Her kapsamanın Bölüm 1-8'de bir ispatı vardır.
:::

$\mathrm{P} \subseteq \mathrm{BPP} \subseteq \mathrm{BQP} \subseteq \mathrm{PP} \subseteq \mathrm{PSPACE}$ olduğundan, $\mathrm{BPP} \neq \mathrm{BQP}$ olduğunun bir ispatı $\mathrm{P} \neq \mathrm{PSPACE}$ olduğunu da ispatlardı. Bir önerme, her $A$ için bütün sınıfları aynı $A$ kâhinini aldığında doğru kalıyorsa, *her kâhinle geçerlidir*.

1. $\mathrm{BQP} \subseteq \mathrm{BPP}$ önermesinin her kâhinle geçerli olduğu doğru değildir (@cor:bqpc-simon-oracle).
2. $\mathrm{NP} \subseteq \mathrm{BQP}$ önermesinin her kâhinle geçerli olduğu doğru değildir (@cor:bqpc-np-oracle).
3. Yalnızca ifade edilen @thm:bqpc-raz-tal gereğince, $\mathrm{BQP} \subseteq \mathrm{PH}$ önermesinin her kâhinle geçerli olduğu doğru değildir.
4. Karşı yöndeki $\mathrm{BQP} \not\subseteq \mathrm{BPP}$ ve $\mathrm{NP} \not\subseteq \mathrm{BQP}$ önermelerinin de her kâhinle geçerli olduğu doğru değildir. $A = \mathrm{TQBF}$ alın. @thm:phie-baker-gill-solovay gereğince $\mathrm{P}^A = \mathrm{NP}^A = \mathrm{PSPACE}$ olur. Polinom alanda bir makine, bir $\mathrm{PP}$ makinesinin bütün rastgele seçimlerini dolaşabilir ve $\mathrm{TQBF}$'ye sorduğu sorulara karar verebilir. Demek ki $\mathrm{BQP}^A \subseteq \mathrm{PP}^A \subseteq \mathrm{PSPACE} = \mathrm{P}^A$ olur ve bütün bu sınıflar eşittir.

::: check chk:bqpc-beyond
1. $n = 1$ olsun ve $0$ ile $1$'deki değerleriyle $f = (1, 1)$ ve $g = (1, -1)$ olsun. $\Phi(f, g)$'yi ve $0$ sonucunun olasılığını hesaplayın.
2. $f$ için bir kâhini olan bir $\mathrm{NP}$ makinesi, Simon problemindeki gizli kelimenin $0^n$ olmadığını nasıl gösterir?
3. Önerme 4'te, $A = \mathrm{TQBF}$ için neden $\mathrm{P}^A \subseteq \mathrm{BQP}^A$ olur?
:::
