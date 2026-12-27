---
title: Başka kullanımlar
source: content/D7-extremal-combinatorics/12-hypergraph-containers/08-hcon-applications.md
source_hash: "aa15543b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Toplamsız kümeler

Pozitif doğal sayılardan oluşan bir $A$ kümesinde $x + y = z$ olacak şekilde $x, y, z \in A$ yoksa bu kümeye [[sum-free-set|toplamsız]] denir (@def:sum-free). Burada $x = y$ olmasına izin verilir. Buna göre $\{1, 2\}$ toplamsız değildir. Schur teoremi (@thm:schur), $n$ büyükse $[n]$ kümesini az sayıda toplamsız kümeyle örtemeyeceğimizi söyler. $[n]$ kümesinin kaç toplamsız alt kümesi vardır?

::: example ex:hcon-sum-free-three ($[3]$ kümesinin alt kümeleri)
$[3]$ kümesinin 8 alt kümesi vardır. $\{1, 2\}$ ve $\{1, 2, 3\}$ kümeleri $1 + 1 = 2$ yüzünden toplamsız değildir. $\{1, 3\}$ kümesi toplamsızdır, çünkü $1 + 1 = 2$, $1 + 3 = 4$ ve $3 + 3 = 6$ bu kümenin elemanı değildir. Aynı şekilde $\{2, 3\}$ toplamsızdır; boş küme ve tek elemanlı üç küme de öyledir. Demek ki 6 toplamsız alt küme vardır.
:::

Tek sayılardan oluşan bir küme toplamsızdır, çünkü iki tek sayının toplamı çifttir. $\lceil n/2 \rceil$ tane tek sayı $[n]$ içindedir. Demek ki en az $2^{\lceil n/2 \rceil}$ toplamsız alt küme vardır. En büyük elemanı $z$ olan toplamsız bir $A \subseteq [n]$ kümesi, her $x < z$ için $x$ ve $z - x$ sayılarından en çok birini içerir ve $z/2$ sayısını içermez. Demek ki en çok $\lceil n/2 \rceil$ elemanı vardır. Bunun, az sayıda toplam içeren kümeler için bir biçimine ihtiyacımız var.

::: lemma lem:hcon-many-sums (Birçok toplam)
$0 < \varepsilon \le \frac12$ ve $n \ge 4/\varepsilon$ olsun. $A \subseteq [n]$ kümesinin en az $\big( \frac12 + \varepsilon \big) n$ elemanı olsun. O zaman $A$ kümesinin elemanlarından oluşan, $x < y$ ve $x + y = z$ koşullarını sağlayan en az $\frac18 \varepsilon^2 n^2$ tane $x, y, z$ üçlüsü vardır.
:::

::: proof
$z$, $A$ kümesinin en büyük $\lceil \varepsilon n / 2 \rceil$ elemanından biri olsun ve $B$, $A$ kümesinin $z$'den küçük elemanlarının kümesi olsun. O zaman şu sağlanır:
$$ \lvert B \rvert \ge \lvert A \rvert - \lceil \tfrac{\varepsilon n}{2} \rceil \ge \Big( \frac12 + \frac \varepsilon 2 \Big) n - 1 . $$
$B$ ve $\{z - x : x \in B\}$ kümeleri $[z-1]$ kümesinin alt kümeleridir ve büyüklükleri aynıdır. Demek ki en az $2 \lvert B \rvert - (z - 1) \ge (1 + \varepsilon) n - 2 - (n - 1) = \varepsilon n - 1$ ortak $x$ elemanı vardır. Böyle bir $x$ için hem $x$ hem de $z - x$, $A$ kümesindedir. $x = z/2$ değerini dışarıda bırakırız ve geriye en az $\varepsilon n - 2 \ge \frac12 \varepsilon n$ tane $x$ değeri kalır. Bunlar en az $\frac14 \varepsilon n$ tane $\{x, z - x\}$ ikilisi oluşturur. $z$ için en az $\frac12 \varepsilon n$ seçim vardır ve bu, iddiayı verir.
:::

::: theorem thm:hcon-sum-free (Toplamsız kümelerin sayısı)
$[n]$ kümesinin toplamsız alt kümelerinin sayısı, $n \to \infty$ iken $2^{n/2 + o(n)}$ olur.
:::

::: proof
Tek sayılar $2^{n/2}$ alt sınırını verir. Üst sınır için $0 < \varepsilon \le \frac12$ ve $c = \frac18 \varepsilon^2$ olsun. $\mathcal{H}$, köşe kümesi $[n]$ olan ve ayrıtları $x < y$ ve $x + y \le n$ koşullarını sağlayan $\{x, y, x+y\}$ kümeleri olan 3-düzgün hiperçizge olsun. $[n]$ kümesinin her toplamsız alt kümesi $\mathcal{H}$ hiperçizgesinin bir bağımsız kümesidir.

Derecelere ihtiyacımız var. Bir $v$ sayısı en çok $\frac n2$ ayrıtta toplam olarak, en çok $n$ ayrıtta da iki terimden biri olarak bulunur. Demek ki $\Delta_1(\mathcal{H}) \le 2n$ olur. Bir ayrıt $u < v$ sayılarını içeriyorsa üçüncü elemanı $v - u$ ya da $u + v$ sayısıdır. Demek ki $\Delta_2(\mathcal{H}) \le 2$ ve $\Delta_3(\mathcal{H}) \le 1$ olur.

@cor:hcon-iterate sonucunu $k = 3$, $N = n$ ve
$$ E = c n^2 , \qquad r = \Big\lfloor \frac{c n}{2} \Big\rfloor , \qquad b = \lceil \sqrt n\, \rceil , $$
değerleriyle, $n \ge 2/c$ için kullanırız. O zaman $\frac Er \ge 2n$ olur. @eq:hcon-iterate-condition içindeki üç koşul sağlanır, çünkü şunlar geçerlidir:
$$ 2n \le \frac Er , \qquad 2 \le \frac bn \cdot 2n \qquad \text{ve} \qquad 1 \le \Big( \frac bn \Big)^2 \cdot 2n . $$
Demek ki her toplamsız $I \subseteq [n]$ kümesinin, $I \subseteq f(S)$ olan ve $f(S)$ kümesinin $c n^2$ sayısından az ayrıt içerdiği bir $S$ alt kümesi vardır. @lem:hcon-many-sums gereğince $\lvert f(S) \rvert < \big( \frac12 + \varepsilon \big) n$ olur, çünkü $n \ge \frac 2c = \frac{16}{\varepsilon^2} \ge \frac4\varepsilon$ sağlanır. $b \le 2 \sqrt n$ ve $r \ge \frac{cn}{4}$ eşitsizliklerinden şunu elde ederiz:
$$ \lvert S \rvert \le 2^{12} \cdot 2 \cdot \frac{bn}{r} \le \frac{2^{16}}{c} \sqrt n . $$
@eq:hcon-number-of-containers gereğince toplamsız alt kümelerin sayısı, bütün büyük $n$ değerleri için en çok şudur:
$$ (n+1)^{2^{16} \sqrt n / c} \cdot 2^{(1/2 + \varepsilon) n} \le 2^{(1/2 + 2 \varepsilon) n} $$
Bu, her $\varepsilon \in (0, \frac12]$ için geçerlidir.
:::

$n = 5$ için iki kapsayıcı görmeye bir soru yeter (@fig:hcon-sum-free).

::: figure fig:hcon-sum-free {fig=d7-hcon-sum-free width=1}
$[5]$ kümesinin 16 toplamsız alt kümesi iki kapsayıcının altında. Soru şudur: “1 bir eleman mı?” Cevap “evet” ise 2 dışarıda kalır, çünkü $1 + 1 = 2$ olur. Demek ki 1'i içeren 5 toplamsız küme $\{1, 3, 4, 5\}$ içindedir. Öbür 11 küme $\{2, 3, 4, 5\}$ içindedir. Her iki kapsayıcıda da $1 + 3 = 4$ ve $2 + 3 = 5$ gibi toplamlar vardır.
:::

Hatta bir $C$ sabiti için en çok $C\, 2^{n/2}$ tane toplamsız $[n]$ alt kümesi vardır. P. Cameron ve P. Erdős bunu sanı olarak ortaya attı, B. Green [@green2004] ve A. Sapozhenko da ispatladı. Green'in ispatı da kısa bir kapsayıcı listesiyle başlar; Green bu listeyi Fourier analiziyle buldu.

## Başka sonuçlar

Başka bazı sonuçları ispatsız olarak ifade ediyoruz. Derleme makalesi [@baloghmorris2018] bunların daha fazlasını kaynaklarıyla birlikte içerir.

*Maksimal çizgeler.* $n$, 4'ün bir katı olsun. @prop:hcon-many-maximal ispatındaki çizgeler gereğince en az $2^{n^2/8}$ tane, köşe kümesi $[n]$ olan maksimal üçgensiz çizge vardır. J. Balogh ve Š. Petříčková, bunlardan en çok $2^{n^2/8 + o(n^2)}$ tane olduğunu kapsayıcılarla ispatladı. Demek ki basit kuruluş neredeyse en iyisidir.

*Renk listeleri.* Bir hiperçizgenin her köşesinin izin verilen $q$ renkten oluşan bir listesi vardır ve her listeden, hiçbir ayrıt yalnız bir renk taşımayacak şekilde bir renk seçeriz. *Liste kromatik sayısı*, bunun $q$ renkli bütün listeler için mümkün olduğu en küçük $q$ sayısıdır. $k \ge 2$ olsun ve $\mathcal{H}$, ortalama derecesi $d$ olan ve $\Delta_2(\mathcal{H}) = 1$ koşulunu sağlayan $k$-düzgün bir hiperçizge olsun. D. Saxton ve A. Thomason, bunun liste kromatik sayısının en az şu kadar olduğunu ispatladı:
$$ \Big( \frac{1}{(k-1)^2} + o(1) \Big) \log_k d \qquad (d \to \infty) $$
[@saxtonthomason2015]. Sıradan boyamalar için böyle bir sınır doğru değildir: ortalama derecesi büyük olan iki parçalı bir çizgenin kromatik sayısı 2'dir. Yöntemin kendi biçimlerini bu soru için geliştirdiler. Birleşim sınırı, renk sınıflarının kapsayıcıları üzerinden alınır.

*Üçü bir doğru üzerinde olmayan noktalar.* Düzlemde, herhangi dördü bir doğru üzerinde olmayan $n$ nokta alın. P. Erdős, bunlardan herhangi üçü bir doğru üzerinde olmayacak şekilde her zaman kaç tane seçebileceğimizi sordu. J. Balogh ve J. Solymosi, bu sayının en çok $n^{5/6 + o(1)}$ olduğu $n$ noktalı kümeler buldu. Hiperçizgelerinin köşeleri $[m]^3$ ızgarasının noktalarıdır, ayrıtları da ortak bir doğru üzerindeki nokta üçlüleridir. Izgaranın rastgele bir alt kümesini alırlar, birkaç noktayı silerler ve geri kalanı düzleme izdüşürürler.

*Aritmetik diziler.* $r_k(n)$, $[n]$ kümesinin $k$ terimli bir aritmetik dizi içermeyen bir alt kümesinin en büyük büyüklüğü olsun. J. Balogh, H. Liu ve M. Sharifzadeh'in bir teoremine göre her $k \ge 3$ için öyle bir $C$ sabiti ve öyle sonsuz çoklukta $n$ vardır ki en çok $2^{C r_k(n)}$ tane $[n]$ alt kümesi böyle bir diziden yoksundur. $2^{r_k(n)}$ sayısı bütün $n$ değerleri için bir alt sınırdır. Şaşırtıcı olan, ispatın $r_k(n)$ için iyi bir sınır gerektirmemesidir.

*Rastgele kümelerde aritmetik diziler.* $k \ge 3$ ve $\delta > 0$ olsun. $p \ge C n^{-1/(k-1)}$ için, $[n]$ kümesinin yoğunluğu $p$ olan rastgele bir alt kümesi, 1'e yakınsayan bir olasılıkla şu özelliği taşır: en az $\delta p n$ elemanı olan her parçası $k$ terimli bir aritmetik dizi içerir. Bu sonuç Conlon ve Gowers [@conlongowers2016] ile Schacht'a [@schacht2016] aittir. Szemerédi teoreminin seyrek rastgele kümeler için bir biçimidir. $k = 3$ için @exr:hcon-random-progressions bunu @cor:rmvl-roth sonucundan ispatlar.

::: check chk:hcon-applications
1. @fig:hcon-sum-free içindeki hangi kapsayıcı $\{2, 3\}$ kümesini içerir? Bu kapsayıcının iki elemanının, yine kapsayıcının içinde olan bütün toplamlarını bulun.
2. $\{\lfloor n/2 \rfloor + 1, \dots, n\}$ kümesinin toplamsız olduğunu gösterin. Kaç elemanı vardır?
3. @thm:hcon-sum-free ispatındaki hiperçizge $x + x = z$ toplamlarını neden dışarıda bırakır?
:::
