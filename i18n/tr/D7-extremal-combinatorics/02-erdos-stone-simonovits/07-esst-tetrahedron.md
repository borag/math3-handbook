---
title: Dört köşe, üçer üçer
source: content/D7-extremal-combinatorics/02-erdos-stone-simonovits/07-esst-tetrahedron.md
source_hash: "88be782c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$s \ge k$ köşe üzerinde $\binom{s}{k}$ ayrıtın hepsini içeren $k$-düzgün hiperçizge için $K_s^{(k)}$ yazalım. $k = 2$ için Turán teoremi her $s$ için $\pi(K_s)$ değerini verir. $k \ge 3$ için, $s > k$ olan hiçbir $\pi(K_s^{(k)})$ değeri bilinmemektedir [@keevash2011]. En küçük durum, dörtyüzlü de denen $K_4^{(3)}$ hiperçizgesidir: 4 köşe ve 4 üçlünün hepsi. Turán, $\operatorname{ex}(n, K_4^{(3)})$ sayısını 1941'de, çizgeler için teoremini içeren makalede sordu [@turan1941].

## Turán'ın inşası

$n$ köşeyi üç sınıfa, $V_0, V_1, V_2$ sınıflarına ayıralım ve indisleri modulo 3 okuyalım. Şu iki tipteki bütün üçlüleri alalım:

- her sınıfta bir köşe;
- $i = 0, 1, 2$ olmak üzere, $V_i$'de iki köşe ve $V_{i+1}$'de bir köşe.

@fig:esst-turan-construction her tipten bir üçlü gösteriyor.

::: figure fig:esst-turan-construction {fig=d7-esst-turan-construction width=1}
Turán'ın inşası. (a) Birinci tipteki bir ayrıtın her sınıfta bir köşesi vardır. (b) İkinci tipteki bir ayrıtın bir sınıfta iki köşesi, okların yönündeki sonraki sınıfta da bir köşesi vardır. İki köşesi $V_1$'de, bir köşesi $V_0$'da olan, yani oka ters yöndeki bir üçlü ayrıt değildir.
:::

::: proposition prop:esst-turan-construction (Turán'ın inşası)
Sınıfların bütün $a_0, a_1, a_2 \ge 0$ büyüklükleri için bu inşa $K_4^{(3)}$ içermez. Ayrıt sayısı şudur:
$$ a_0 a_1 a_2 + \binom{a_0}{2} a_1 + \binom{a_1}{2} a_2 + \binom{a_2}{2} a_0 $$
$n = 3a$ ve $a_0 = a_1 = a_2 = a$ için bu sayı $\frac{1}{2}(5a^3 - 3a^2)$ olur. Dolayısıyla $\pi(K_4^{(3)}) \ge \frac{5}{9}$.
:::

::: proof
$Q$ dört köşeli bir küme olsun. $Q$'da ayrıt olmayan bir üçlü bulalım.

- $Q$'nun üç köşesi aynı sınıftaysa, bu üç köşe bir ayrıt değildir.
- İki köşe $V_i$'de, iki köşe $V_{i+1}$'de ise, $V_i$'deki bir köşe ile $V_{i+1}$'deki iki köşe bir ayrıt değildir.
- $x, y$ gibi iki köşe $V_i$'de bulunuyor ve öteki sınıfların her birinde bir köşe varsa, $x$, $y$ ve $V_{i-1}$'deki köşe bir ayrıt değildir.

Üç sınıftaki dört köşe bu biçimlerden birindedir. Ayrıt sayısı iki tip üzerinden toplamdır. Eşit sınıflarla bu sayı $a^3 + 3 \cdot \frac{a^2(a-1)}{2}$ olur. Bunun $\binom{3a}{3}$ sayısına oranı $\frac{5/2}{27/6} = \frac{5}{9}$ değerine yakınsar ve $\pi(K_4^{(3)})$ limiti @prop:esst-density-exists gereğince vardır.
:::

$n = 4, \dots, 9$ ve büyüklükleri olabildiğince eşit sınıflar için sayılar $3, 7, 14, 23, 36, 54$ olur. Turán, bu inşanın her $n$ için en iyi olduğu, dolayısıyla $\pi(K_4^{(3)}) = \frac{5}{9}$ olduğu sanısını ortaya attı. Bu hâlâ çözülmemiştir. Sanı doğruysa birçok ekstremal hiperçizge vardır: @exr:esst-second-construction aynı ayrıt sayısına sahip başkalarını verir.

## De Caen sınırı

$\operatorname{ex}(4, K_4^{(3)}) = 3$ eşitliğinden ve @prop:esst-density-exists önermesinden $\pi(K_4^{(3)}) \le \frac{3}{4}$ elde ederiz. Üçlü ikililerini iki yoldan saymak daha fazlasını verir.

::: theorem thm:esst-decaen (De Caen)
Her $n \ge 3$ için
$$ \operatorname{ex}(n, K_4^{(3)}) \le \left( 1 - \frac{n - 3}{3(n - 2)} \right) \binom{n}{3} . $$
Dolayısıyla $\pi(K_4^{(3)}) \le \frac{2}{3}$.
:::

::: proof
$\mathcal{G}$, $n$ köşe üzerinde $e$ ayrıtlı ve $K_4^{(3)}$ içermeyen bir hiperçizge olsun. $e > 0$ olduğunu varsayabiliriz. $A$ bir ayrıt, $B$ ayrıt olmayan bir üçlü ve $\lvert A \cap B \rvert = 2$ olacak şekildeki $(A, B)$ ikililerinin kümesine $P$ diyelim ve bu kümeyi sayalım.

*Alttan.* $A$ bir ayrıt, $v$ de öteki $n - 3$ köşeden biri olsun. $A \cup \{v\}$ kümesindeki dört köşe bir $K_4^{(3)}$ oluşturmaz ve $A$ bir ayrıttır. O hâlde $A \cup \{v\}$ içindeki öteki üç üçlüden biri ayrıt değildir. Bu üçlü $v$'yi ve $A$'nın iki köşesini içerir. Farklı $v$ köşeleri farklı $B$ üçlüleri verir, dolayısıyla $\lvert P \rvert \ge (n - 3) \, e$.

*Kesin olarak.* Bir $S$ köşe ikilisi için $d(S)$, $S$'yi içeren ayrıtların sayısı olsun. $S$'yi içeren $n - 2$ üçlü vardır, dolayısıyla $P$'de $A \cap B = S$ olan $d(S) (n - 2 - d(S))$ ikili vardır. $\sum_S d(S) = 3e$ eşitliğini ve Cauchy ile Schwarz'ın $\sum_S d(S)^2 \ge (\sum_S d(S))^2 / \binom{n}{2}$ eşitsizliğini (@thm:cauchy-schwarz-expectation) kullanırız:
$$ \lvert P \rvert = \sum_S d(S) (n - 2 - d(S)) = 3 (n - 2) e - \sum_S d(S)^2 \le 3 (n - 2) e - \frac{9 e^2}{\binom{n}{2}} . $$
İki sınırı karşılaştıralım ve $e$'ye bölelim:
$$ \frac{9 e}{\binom{n}{2}} \le 3 (n - 2) - (n - 3) . $$
$\binom{n}{3} = \frac{n - 2}{3} \binom{n}{2}$ olduğundan bu eşitsizlik şudur:
$$ e \le \frac{3(n - 2) - (n - 3)}{9} \binom{n}{2} = \left( 1 - \frac{n - 3}{3 (n - 2)} \right) \binom{n}{3} . $$
Çarpan $1 - \frac{1}{3} = \frac{2}{3}$ değerine yakınsar.
:::

::: example ex:esst-decaen-small (Küçük $n$ için de Caen sınırı)
Sınır $\frac{2n - 3}{3(n - 2)} \binom{n}{3}$ sayısıdır. Aşağı yuvarlandıktan sonra üçüncü satırı verir.

| $n$ | 4 | 5 | 6 | 7 | 8 | 9 |
| --- | --- | --- | --- | --- | --- | --- |
| Turán'ın inşası | 3 | 7 | 14 | 23 | 36 | 54 |
| de Caen sınırı | 3 | 7 | 15 | 25 | 40 | 60 |

$n = 4$ ve $n = 5$ için iki satır aynıdır, dolayısıyla $\operatorname{ex}(4, K_4^{(3)}) = 3$ ve $\operatorname{ex}(5, K_4^{(3)}) = 7$. @sec:esst-computing kısmının gösterdiği gibi, inşa bütün $n \le 9$ için en iyidir.
:::

De Caen'in ispatı her $K_s^{(k)}$ için işler [@decaen1983]. Bu ispat $\pi(K_s^{(k)}) \le 1 - 1/\binom{s-1}{k-1}$ sınırını verir ve @exr:esst-decaen-five $K_5^{(3)}$ durumunu sorar.

## Bilinenler

Razborov, bayrak cebirleri yöntemiyle $\pi(K_4^{(3)}) \le 0.561666$ olduğunu ispatladı [@razborov2010]. Bölüm 10 bu yöntemi sunar. Baber'in 2012 tarihli bir ön baskısı $0.5615$ sınırını iddia eder [@baber2012]. 2026'da iki ön baskı daha, daha küçük üst sınırlar iddia etti. Bu üçünün hakemli bir sürümünü bilmiyoruz ve onları hiçbir yerde kullanmıyoruz.

- Jeong, Park, Im, Lee ve Yang, kesin bir sertifika ve Lean'de biçimsel bir ispatla $\pi(K_4^{(3)}) < 0.557789$ olduğunu iddia eder (arXiv 2609.27495, 23 Eylül 2026 tarihli sürüm 1 ve 2 Ekim 2026 tarihli sürüm 2) [@jeong2026].
- Lidický ve Volec, sayısal bir hesaplamadan elde edilen $0.55753$ sınırını bildirir (arXiv 2610.33850, 24 Ekim 2026) [@lidickyvolec2026].

Her iki sayı da $\frac{5}{9} = 0.5555\dots$ değerinin üstündedir, dolayısıyla Turán'ın sanısı çözülmemiş olarak kalır.

Daha büyük tam hiperçizgeler için sanılan değer $\pi(K_s^{(3)}) = 1 - \frac{4}{(s-1)^2}$ değeridir ve bu, $s = 4$ için $\frac59$ olur. J. Ma ve Z. Zhao'nun 17 Aralık 2026 tarihli bir ön baskısı, $\pi(K_s^{(3)})$ yoğunluğunun her $s \ge 5$ için bu değerden büyük olduğunu iddia eder [@mazhao2026]. Bu ön baskı hakemli değildir ve önermesi $K_4^{(3)}$ durumunu kapsamaz.

Başka bazı Turán yoğunlukları bilinmektedir. Fano düzlemi, @fig:fmm-fano içindeki 7 doğrunun oluşturduğu 3-düzgün hiperçizgedir. Köşeleri iki yarıya ayıralım ve her iki yarıyla da kesişen bütün üçlüleri alalım. Bu hiperçizgenin yoğunluğu $1 - 2 \cdot \frac{1}{8} = \frac{3}{4}$ değerine yakınsar. Bu hiperçizge Fano düzlemini içermez, çünkü 7 noktanın iki renkle her boyamasında tek renkli bir doğru vardır (@prop:fmm-m3). De Caen ve Füredi bunun en iyi olduğunu ispatladı: Fano düzleminin Turán yoğunluğu $\frac{3}{4}$ değeridir [@decaenfuredi2000]. Bunu ispatsız ifade ediyoruz.

::: check chk:esst-tetrahedron
1. $x, y \in V_2$ ve $z, w \in V_0$ olmak üzere, $\{x, y\} \cup \{z, w\}$ içindeki hangi üçlüler Turán'ın inşasının ayrıtlarıdır?
2. @thm:esst-decaen teoreminin ispatında hangi durumda $\lvert P \rvert = (n - 3) e$ olur?
3. İnşanın $(a_0, a_1, a_2) = (3, 3, 1)$ için ayrıt sayısını hesaplayın ve $(3, 2, 2)$ için olanla karşılaştırın.
:::
