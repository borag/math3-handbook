---
title: Üçgensiz beşgenler
source: content/D7-extremal-combinatorics/10-flag-algebras/06-flga-pentagons.md
source_hash: "1f3c55d6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Erdős'ün sorusu

İki parçalı bir çizgede üçgen de beşgen de yoktur. Bu yüzden üçgen içermeyen bir çizgedeki beşgenlerin sayısı, çizgenin iki parçalı bir çizgeden ne kadar uzak olduğunu ölçer. Bu sayı ne kadar büyük olabilir? Beşgenin $C_5(t)$ şişirmesinin $n = 5t$ köşesi vardır ve üçgeni yoktur (@prop:tur-blowup). Her parçada bir köşe seçersek bir beşgen elde ederiz ve bu $t^5 = (n/5)^5$ beşgen verir. 1984'te Erdős, üçgen içermeyen hiçbir çizgede bundan fazla beşgen olmadığı sanısını ortaya attı.

::: theorem thm:flga-pentagons (Grzesik; Hatami, Hladký, Král, Norine ve Razborov)
$n \ge 1$ olsun. $n$ köşeli ve üçgen içermeyen her çizgede en çok $(n/5)^5$ beşgen vardır. $n$ sayısı 5'e bölünüyorsa bu sayıya $C_5(n/5)$ şişirmesi ulaşır.
:::

2012 ve 2013 tarihli iki ispat birbirinden bağımsızdır [@grzesik2012; @hatami2013]. Her ikisi de $m = 5$ ile bayraklar kullanır. Aşağıdaki sertifika farklı bir sertifikadır ve bu kitap için @sec:flga-semidefinite kısmındaki planla hazırlanmıştır.

Üçgen içermeyen bir çizgede $C_5$'e izomorf olan bir alt çizge her zaman üretilmiş bir alt çizgedir, çünkü bir beşgenin bir kirişi bir üçgen oluşturur. Bu yüzden $G$'deki beşgenlerin sayısı $p(C_5; G) \binom n5$ olur. @eq:flga-pentagon-density gereğince şişirmelerin limit yoğunluğu $\frac{24}{625}$'tür ve ilk amacımız bütün limitler için bu üst sınırdır.

## Liste ve bayraklar

Bundan sonra $\mathcal{G}$, üçgen içermeyen çizgelerin sınıfıdır. Bu sınıfta beş köşeli 14 çizge vardır. Onları @fig:flga-pentagon içindeki gibi $L_1, \dots, L_{14}$ diye numaralandırırız. Bunların onu beşgenin bir şişirmesinin üretilmiş alt çizgesidir, dördü değildir (@exr:flga-ten-of-fourteen).

::: figure fig:flga-pentagon {fig=d7-flga-pentagon width=1}
(a) Beşgenin, parçalarının büyüklüğü 3 olan şişirmesi. Bir bantla birleştirilen iki parçanın arasında 9 ayrıtın hepsi vardır. (b) Beş köşeli ve üçgen içermeyen 14 çizge, numaralarıyla birlikte. İçi dolu olan on tanesi beşgenin şişirmelerinde bulunur. Boş daireli dört tanesi, yani $L_4$, $L_6$, $L_7$ ve $L_{11}$, bulunmaz.
:::

Üç tip kullanırız.

- Bir $r$ kökü olan $1$ tipi ve büyüklüğü 3 olan bayraklar. Üçgenler olmayınca bunlar @ex:flga-one-root içindeki $\alpha_0, \dots, \alpha_4$ bayraklarıdır.
- Üç kökü olan ve ayrıtı olmayan $E$ tipi ve büyüklüğü 4 olan bayraklar. $N \subseteq \{1, 2, 3\}$ için $E_N$, yeni köşenin $N$'deki köklere komşu olduğu bayrak olsun. Böyle 8 bayrak vardır.
- Üç kökü ve $12$ ayrıtı olan $A$ tipi ve büyüklüğü 4 olan bayraklar. $A_N$ bayrağı aynı biçimde tanımlanır. Yeni köşe hem 1'e hem 2'ye komşu olamaz, bu yüzden $N$ şunlardan biridir: $\emptyset, 1, 2, 3, 13, 23$. ($\{1, 3\}$ yerine $13$ yazarız.)

Üç durumun hepsinde $2 \ell - k = 5$ olur. Yedi bileşim şunlardır:

$$ \begin{aligned} f_1 &= 5 \alpha_4 - 7 \alpha_1 - 20 \alpha_2 + 4 \alpha_0 , \\ f_2 &= \alpha_4 - 3 \alpha_1 + 2 \alpha_2 , \\ f_3 &= \alpha_1 - 2 \alpha_2 , \\ g &= E_1 + E_2 + E_3 - E_{12} - E_{13} - E_{23} , \\ h_1 &= A_1 - A_2 + 3 A_{13} - 3 A_{23} , \\ h_2 &= A_{13} - A_{23} , \\ h_3 &= A_{13} + A_{23} - 2 A_\emptyset + 4 A_3 . \end{aligned} $$ {#eq:flga-seven}

Bu bileşimler @prop:flga-sharp içindeki denklemlerden gelir. $C_5$'in bir şişirmesinde, limitte, bir kök alın. Rastgele iki köşe rastgele iki parçaya düşer ve 25 parça ikilisinin sayımı $\alpha_0, \dots, \alpha_4$ için $\frac{7}{25}, \frac{4}{25}, \frac{2}{25}, \frac{4}{25}, \frac{8}{25}$ değerlerini verir. $f_1$'in değeri $\frac{1}{25}(40 - 28 - 40 + 28) = 0$ olur. Aynı biçimde $f_2$ için $8 - 12 + 4 = 0$ ve $f_3$ için $4 - 4 = 0$ elde edilir. İspatın buna ihtiyacı yoktur. İspat yalnızca bir sonraki lemmaya ihtiyaç duyar.

::: lemma lem:flga-pentagon-certificate (Sertifika)
Üçgen içermeyen çizgelerin $\mathcal{A}^\emptyset$ bayrak cebirinde şu eşitlik geçerlidir:
$$ 625\, C_5 + \tfrac32 [\![ f_1^2 ]\!]_1 + \tfrac{45}{2} [\![ f_2^2 ]\!]_1 + 27 [\![ f_3^2 ]\!]_1 + 196 [\![ g^2 ]\!]_E + 444 [\![ h_1^2 ]\!]_A + 474 [\![ h_2^2 ]\!]_A + 138 [\![ h_3^2 ]\!]_A + s = 24 , $$ {#eq:flga-pentagon-identity}
burada $s = \frac{82}{5} L_4 + \frac{22}{5} L_6 + 48 L_7 + \frac{123}{5} L_{11}$.
:::

::: proof
Bütün terimleri 14 çizgeyle yazarız ve katsayıları karşılaştırırız. Sağ taraf @eq:flga-unit-sum gereğince $24\, (L_1 + \dots + L_{14})$ olur. Yedi karenin ortalamaları tablodadır. Kesirlerden kaçınmak için tablodaki her sayı, katsayının 30 katıdır. Köşeler $0, \dots, 4$'tür ve ikinci sütun ayrıtları verir.

| | Ayrıtlar | $f_1^2$ | $f_2^2$ | $f_3^2$ | $g^2$ | $h_1^2$ | $h_2^2$ | $h_3^2$ | $s$ |
|---|---|---|---|---|---|---|---|---|---|
| $L_1$ | yok | 480 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| $L_2$ | 01 | $-624$ | 0 | 0 | 0 | 0 | 0 | 12 | 0 |
| $L_3$ | 01, 02 | $-524$ | 36 | 4 | 3 | 0 | 0 | 0 | 0 |
| $L_4$ | 01, 23 | 1536 | $-40$ | $-8$ | 12 | 0 | 0 | $-24$ | 492 |
| $L_5$ | 01, 02, 03 | $-408$ | 0 | 0 | 0 | 3 | 0 | 0 | 0 |
| $L_6$ | 01, 02, 13 | 1256 | 8 | 4 | $-3$ | $-1$ | 0 | $-4$ | 132 |
| $L_7$ | 01, 02, 34 | 580 | $-4$ | $-12$ | $-6$ | 0 | 0 | 0 | 1440 |
| $L_8$ | 01, 02, 03, 04 | 480 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| $L_9$ | 01, 02, 03, 14 | 28 | $-28$ | $-8$ | $-3$ | 6 | 0 | $-4$ | 0 |
| $L_{10}$ | 01, 02, 13, 23 | 1072 | $-32$ | 16 | 6 | $-4$ | 0 | 0 | 0 |
| $L_{11}$ | 01, 02, 13, 24 | 252 | 28 | $-2$ | 3 | $-6$ | 0 | 8 | 738 |
| $L_{12}$ | 01, 02, 03, 14, 24 | $-636$ | $-12$ | 0 | 0 | 3 | 1 | 1 | 0 |
| $L_{13}$ | 01, 02, 13, 24, 34 | 740 | 100 | 10 | 0 | $-45$ | $-5$ | 5 | 0 |
| $L_{14}$ | 01, 02, 03, 14, 24, 34 | 300 | 12 | 0 | 0 | 0 | 0 | 0 | 0 |

@eq:flga-pentagon-identity eşitliğini 60 ile çarpın. Bir satırdaki sayılar bu sırayla $a_1, a_2, a_3, b, c_1, c_2, c_3, S$ olsun. Bu satır için iddia şudur:
$$ 3 a_1 + 45 a_2 + 54 a_3 + 392\, b + 888\, c_1 + 948\, c_2 + 276\, c_3 + 2 S = 1440 , $$ {#eq:flga-row}
ve $L_{13} = C_5$ için sol tarafa $60 \cdot 625 = 37\,500$ terimi eklenir. $L_9$ satırı için $84 - 1260 - 432 - 1176 + 5328 - 1104 = 1440$ buluruz. $L_{13}$ satırı için $37\,500 + 2220 + 4500 + 540 - 39\,960 - 4740 + 1380 = 1440$ buluruz. Diğer on iki satır aynı türden on iki toplamdır.

Geriye tablodaki sayıların nasıl bulunduğunu söylemek kalır. $L$'nin köşeleri $0, \dots, 4$ olsun ve $f = \sum_F a_F F$ bileşimlerden biri olsun. @def:flga-average ve @eq:flga-product gereğince $L$'nin $[\![ f^2 ]\!]$ içindeki katsayısı şu ortalamadır. Rastgele kökler seçin ve diğer köşeleri rastgele, eşit büyüklükte iki $S_1, S_2$ kümesine ayırın. Kökler tipi germiyorsa değer 0'dır. Geriyorsa $S_1$ ve $S_2$ iki bayrak, $F$ ve $F'$ bayraklarını verir ve değer $a_F a_{F'}$ olur.

$1$ tipi için kökün 5 seçimi ve diğer dört köşenin iki ikiliye 3 ayrılışı vardır, çünkü ikililerin sırası değeri değiştirmez. Bu yüzden tablodaki sayı, 15 değerin toplamının 2 katıdır. $E$ ve $A$ için köklerin 60 sıralı seçimi ve iki tek köşeye bir ayrılış vardır. Tablodaki sayı, 60 değerin toplamının $\frac12$ katıdır. Bir sonraki örnek bunu beşgen için yapar ve @sec:flga-computing kısmı bütün satırlar için bir program verir.
:::

::: example ex:flga-row-pentagon (Beşgenin satırı)
$L = L_{13}$ beşgen olsun ve kök $r$ olsun. Köşeler devirli sırayla $r, u, x, y, w$'dir, yani $u$ ve $w$, $r$'nin komşularıdır. Üç ayrılış şunlardır.

- $\{u, w\}$ ve $\{x, y\}$: bayraklar $\alpha_3$ ve $\alpha_2$'dir.
- $\{u, x\}$ ve $\{w, y\}$: her iki bayrak $\alpha_4$'tür.
- $\{u, y\}$ ve $\{w, x\}$: her iki bayrak $\alpha_1$'dir.

$f_1$ için $\alpha_1, \alpha_2, \alpha_3, \alpha_4$ bayraklarının katsayıları $-7, -20, 0, 5$'tir. Bu yüzden değerler $0, 25, 49$ olur. Beş kökün hepsi aynı görünür ve tablodaki sayı $2 \cdot 5 \cdot 74 = 740$ olur. $f_2$ için değerler $0, 1, 9$, $f_3$ için $0, 0, 1$'dir. Tablodaki sayılar 100 ve 10'dur.

Bir beşgenin, aralarında ayrıt olmayan üç köşesi yoktur, bu yüzden $g$ için tablodaki sayı 0'dır. $A$ tipi için 1 ve 2 kökleri bir ayrıtın uçlarıdır ve 3 kökü bu ayrıtın karşısındaki köşedir. 60 seçim arasında $5 \cdot 2 = 10$ iyi seçim vardır. Diğer iki köşe, her ucun birer komşusudur ve her ikisi de 3 köküne komşudur. Bu yüzden bayraklar $A_{13}$ ve $A_{23}$'tür. $h_1, h_2, h_3$ için değerler $3 \cdot (-3) = -9$, $-1$ ve $1$'dir ve tablodaki sayılar bu sayıların $\frac12 \cdot 10$ katıdır: $-45, -5, 5$.
:::

## Her $n$ için ispat

::: proof {of=thm:flga-pentagons}
Plan: lemma bütün limitler için $\frac{24}{625}$ sınırını verir. Bir çizgede $(n/5)^5$'ten fazla beşgen olsaydı, o çizgenin şişirmeleri limitte gereğinden fazla beşgen bulundururdu.

*Adım 1: limitler.* $\varphi$, üçgen içermeyen çizgelerden oluşan bir dizinin limiti olsun. @thm:flga-cauchy-schwarz gereğince @eq:flga-pentagon-identity eşitliğindeki yedi karenin ortalamalarının değerleri en az 0'dır. Ayrıca $\varphi(s) \ge 0$ olur, çünkü $s$'nin bütün katsayıları pozitiftir. Bu yüzden $625\, \varphi(C_5) \le 24$.

*Adım 2: şişirmeler.* $G$, $n \ge 1$ köşeli, $c$ beşgenli ve üçgen içermeyen bir çizge olsun. $t \ge 1$ için $G(t)$ şişirmesinin $nt$ köşesi vardır. Üçgeni yoktur, çünkü herhangi ikisi komşu olan üç köşe, herhangi ikisi komşu olan üç parçada bulunurdu. $G$'nin her beşgeni, beş parçanın her birinden bir köşe alınarak $G(t)$'nin $t^5$ beşgenini verir. $G$'nin farklı beşgenleri farklı beşgenler verir. Bu yüzden
$$ p(C_5; G(t)) \ge \frac{c\, t^5}{\binom{nt}{5}} \ge \frac{120\, c\, t^5}{(nt)^5} = \frac{120\, c}{n^5} \qquad \text{şu durumda: } nt \ge 5 . $$
@prop:flga-limit-homomorphism gereğince $G(1), G(2), \dots$ dizisinin bir alt dizisinin bir $\varphi$ limiti vardır. Adım 1, $\frac{120 c}{n^5} \le \varphi(C_5) \le \frac{24}{625}$ verir. Bu yüzden
$$ c \le \frac{24}{625} \cdot \frac{n^5}{120} = \frac{n^5}{5^5} . $$

*Eşitlik.* $n = 5t$ için $C_5(t)$ çizgesi @prop:tur-blowup gereğince üçgen içermez ve her parçada bir köşenin her seçimi için bir tane olmak üzere en az $t^5 = (n/5)^5$ beşgeni vardır. Sınır gereğince başka beşgeni yoktur.
:::

Sertifika 7 köşeli bir çizge hakkında hiçbir şey söylemez, çünkü @eq:flga-certificate-bound içindeki hata orada 1'den çok daha büyüktür. Şişirme, küçük bir çizgeyi büyük çizgelerden oluşan bir diziye dönüştürür ve hata yok olur. Daha fazlası için @exr:flga-blowup-trick alıştırmasına bakın.

$n$ sayısı 5'e bölünmüyorsa sınır bir doğal sayı değildir, bu yüzden ona ulaşılmaz. $n = 7$ için sınır $5.37\dots$, $n = 8$ için $10.48\dots$ olur. Doğal aday, beşgenin parçaları olabildiğince eşit olan bir şişirmesidir. $n = 7$ için bunun $2 \cdot 2 = 4$ beşgeni, $n = 8$ için $2^3 = 8$ beşgeni vardır. Uzunluğu 8 olan döngünün en uzun dört köşegeniyle birlikte oluşturduğu çizgenin de 8 beşgeni vardır ve üçgeni yoktur; bu çizge beşgenin bir şişirmesi değildir. 8 köşeli ve üçgen içermeyen bütün çizgeler üzerinde yapılan bir arama, hiçbirinde 8'den fazla beşgen olmadığını gösterir. 5'e bölünen $n$ için sınıra yalnızca $C_5(n/5)$ ulaşır [@hatami2013]. Her $n \ge 9$ için beşgen sayısı en büyük olan çizgeler yalnızca beşgenin parçaları olabildiğince eşit olan şişirmeleridir [@lidickypfender2018]. Her iki sonucu ispatsız veriyoruz.

::: check chk:flga-pentagons
1. Tablonun $L_{12}$ satırını @eq:flga-row ile kontrol edin.
2. 14 çizgenin yalnızca dördü $s$'de bulunur. Sınırı $\frac{24}{625}$ olan bir sertifikada diğer on çizgenin katsayıları neden 0 olmalıdır?
3. Adım 2'nin ispatı neden $nt \ge 5$ koşuluna ihtiyaç duyar?
:::
