---
title: Toda teoremi
source: content/D14-computational-complexity/07-counting-complexity/07-shrp-toda.md
source_hash: "04e671b9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:shrp-parity kısmında hiyerarşinin bir kümesi, rastgele seçimlerle parite hakkında bir soruya dönüştü. İyi rastgele seçim kelimelerini sayarsak rastgele seçimler ortadan kalkar. S. Toda bunu bir sayımla yapmanın bir yolunu buldu [@toda1991].

::: theorem thm:shrp-toda (Toda) {lean="none: Mathlib has no polynomial hierarchy and no class of counting functions"}
$\mathrm{PH} \subseteq \mathrm{P}^{\mathrm{\#P}}$. Her $A \in \mathrm{PH}$ için öyle bir $G \in \mathrm{\#P}$ fonksiyonu vardır ki polinom zamanlı deterministik bir makine, $x \in A$ olup olmadığına tek bir $G(x)$ sorusuyla karar verir.
:::

Buna **Toda teoremi** (Toda's theorem) denir. İspatın dört adımı vardır.

1. @thm:shrp-ph-parity gereğince öyle bir $f \in \mathrm{\#P}$ vardır ki $f(\langle x, w \rangle)$, $x \in A$ ise $w$ rastgele seçim kelimelerinin çoğu için, $x \notin A$ ise $w$'lerin azı için tek sayıdır.
2. Değeri tek sayı olan $w$ kelimelerinin $N$ sayısını bilmek istiyoruz. Bütün değerlerin toplamı bunu göstermez, çünkü her değeri yalnızca $2$ modülüne göre biliriz.
3. Bir polinom değerleri değiştirir. Tek sayı olan değerler, $2$'nin yüksek bir kuvveti modülüne göre $-1$ olur, çift sayı olan değerler ise aynı kuvvet modülüne göre $0$ olur.
4. Şimdi yeni değerlerin toplamı bu kuvvet modülüne göre $-N$'dir ve $N$'yi ondan okuyabiliriz.

## İki kalanı koruyan bir polinom

::: lemma lem:shrp-toda-polynomial (Toda'nın polinomu) {lean="none: two divisibility rules for one polynomial, with a proof of two lines"}
$g(t) = 4 t^3 + 3 t^4$ olsun ve $m \geq 1$ ile $t$ tam sayı olsun.

1. $t \equiv 0 \pmod m$ ise $g(t) \equiv 0 \pmod{m^2}$ olur.
2. $t \equiv -1 \pmod m$ ise $g(t) \equiv -1 \pmod{m^2}$ olur.
:::

::: proof
$t^2$, $g(t)$'yi böldüğü için Madde 1 geçerlidir. Madde 2 şundan çıkar:
$$ g(t) + 1 = 3 t^4 + 4 t^3 + 1 = (t + 1)^2 (3 t^2 - 2 t + 1) , $$
çünkü $m^2$, $(t+1)^2$'yi böler.
:::

Neden bu polinom? $0$'da çift katlı bir kökü vardır ve $g + 1$'in $-1$'de çift katlı bir kökü vardır. Katsayıları negatif değildir, dolayısıyla sertifikalar için bir kuraldır.

Her adım modülün karesini alır. $i$ kez uygulanan $g$ için $g^{(i)}$ yazarız; $g^{(0)}(t) = t$'dir. Tek sayı olan $t$ için $t \equiv -1 \pmod 2$ olur ve böylece şu geçerlidir:
$$ g^{(i)}(t) \equiv \begin{cases} -1 & \text{tek sayı olan } t , \\ 0 & \text{çift sayı olan } t , \end{cases} \pmod{2^{2^i}} . $$ {#eq:shrp-toda}

::: example ex:shrp-toda-residues (4'ten 16'ya ve 256'ya)
$3$ sayısı $4$ modülüne göre $-1$'dir ve $g(3) = 108 + 243 = 351 = 21 \cdot 16 + 15$, $16$ modülüne göre $-1$'dir. $15$ sayısı $16$ modülüne göre $-1$'dir ve $g(15) = 13\,500 + 151\,875 = 165\,375 = 645 \cdot 256 + 255$, $256$ modülüne göre $-1$'dir.
:::

::: lemma lem:shrp-iterate (Yinelenen fonksiyon bir sayımdır) {lean="none: Mathlib has no class of counting functions"}
$f \in \mathrm{\#P}$ olsun ve $i(x)$, bir makinenin $x$'ten polinom zamanda hesapladığı ve bir $p$ polinomu için $4^{i(x)} \leq p(|x|)$ koşulunu sağlayan bir sayı olsun. O zaman $x \mapsto g^{(i(x))}(f(x))$, $\mathrm{\#P}$ içindedir.
:::

::: proof
$g(t) = t^3 + t^3 + t^3 + t^3 + t^4 + t^4 + t^4$ yazın ve $t$, herhangi bir türden sertifikaların sayısı olsun. O zaman $g(t)$ ikilileri sayar. Bir ikilinin birinci parçası $1$'den $7$'ye kadar bir sayıdır ve bir terimi belirtir. İkinci parça, terimin gerektirdiğine göre, üç ya da dört sertifikalık bir listedir. $g^{(i)}(f(x))$ için bir ağaç elde ederiz. En çok $4^i$ yaprağı vardır ve her yaprak $f(x)$ için bir sertifikadır. Ağacın büyüklüğü polinomdur ve bir makine onun her parçasını denetler.
:::

$i$ sayısı küçük kalmalıdır, çünkü ağacın büyüklüğü $i$'ye göre üsteldir. $2^{2^i}$ modülü ise çok daha hızlı büyür.

## İspat

::: proof {of=thm:shrp-toda}
$A \in \mathrm{PH}$ olsun. Sabit $2$ polinomuyla @thm:shrp-ph-parity gereğince öyle bir $B \in \mathrm{\oplus P}$ ve öyle bir $r$ polinomu vardır ki $x \in A$ ile $\langle x, w \rangle \in B$, uzunluğu $r = r(|x|)$ olan $w$ kelimelerinin en çok dörtte biri için uyuşmaz. $f \in \mathrm{\#P}$, $B$'ye ait olsun ve $N$, $f(\langle x, w \rangle)$ değeri tek sayı olan $w \in \{0, 1\}^r$ kelimelerinin sayısı olsun. O zaman $x \in A$ ise $N \geq \frac34 \cdot 2^r$, $x \notin A$ ise $N \leq \frac14 \cdot 2^r$ olur.

$i = \lceil \log (r + 1) \rceil$ ve $K = 2^i$ olsun. Böylece $r + 1 \leq K < 2 (r + 1)$ olur. Şunu koyun:
$$ G(x) = \sum_{w \in \{0, 1\}^r} g^{(i)} \left( f(\langle x, w \rangle) \right) . $$
$4^i = K^2 < 4 (r+1)^2$ olduğundan @lem:shrp-iterate ve @lem:shrp-closure, $G \in \mathrm{\#P}$ verir. @eq:shrp-toda gereğince her terim $2^K$ modülüne göre $-1$ ya da $0$'dır ve tam olarak $N$ kelime için $-1$'dir. Demek ki
$$ G(x) \equiv -N \pmod{2^K} , \qquad 0 \leq N \leq 2^r < 2^K . $$ {#eq:shrp-toda-sum}

Makine $r$ ve $K$'yi hesaplar, $G(x)$'i sorar ve cevabın son $K$ ikili basamağını alır. Bunlar $-G(x)$'in $2^K$ modülüne göre kalanını verir ve bu $N$'dir. $N > 2^{r-1}$ ise kabul eder.
:::

@fig:shrp-toda, ispatı üç rastgele seçim için gösterir. Burada $i = 2$ ve $K = 4$'tür ve iki adım $2$ modülünden $4$'e ve $16 > 2^3$'e götürür.

::: figure fig:shrp-toda {fig=d14-shrp-toda width=1}
Sayımları $5, 3, 4, 7, 1, 9, 2, 3$ olan sekiz rastgele seçim kelimesi. Her adım $g$ polinomunu uygular ve modülün karesini alır. Tek sayı olan altı sayım $16$ modülüne göre $15 = -1$ olur. Son satırın toplamı $90 = 5 \cdot 16 + 10$'dur ve $10 = 16 - 6$, $N = 6$ olduğunu gösterir.
:::

## Teoremin söylediği

$\mathrm{PP}$ içindeki bir küme, bir sayımın yarıdan çok olup olmadığını bilir. Böyle bir küme, ikili aramayla sayımın tamamını bulur (@exr:shrp-pp-oracle) ve böylece $\mathrm{PH} \subseteq \mathrm{P}^{\mathrm{PP}}$ olur. @thm:shrp-zero-one gereğince, elemanları $0$ ve $1$ olan matrislerin permanentı için bir kâhini olan bir makine, $\mathrm{PH}$ içindeki her kümeye polinom zamanda karar verir.

::: corollary cor:shrp-above (Kesin sayma ve düzeyler) {lean="none: Mathlib has no polynomial hierarchy"}
$\mathrm{P}^{\mathrm{\#P}} \subseteq \mathrm{PH}$ ise bir $k$ için $\mathrm{PH} = \Sigma_k^p$ olur.
:::

::: proof
$D$, $\mathrm{\#SAT}(\varphi)$ sayısının $i$ numaralı ikili basamağı $1$ olan bütün $\langle \varphi, 1^i \rangle$ ikililerinin kümesi olsun. $\mathrm{P}^{\mathrm{\#P}}$ içindedir, dolayısıyla varsayım gereğince bir $\Sigma_j^p$ içindedir. $D$ kâhinli bir makine $\mathrm{\#SAT}(\varphi)$ sayısının bütün basamaklarını bulur. @thm:shrp-sharp-sat gereğince, $\mathrm{\#P}$ içindeki fonksiyonlara sorulan bütün soruları cevaplar. Bu yüzden $\mathrm{PH} \subseteq \mathrm{P}^{\mathrm{\#P}} \subseteq \mathrm{P}^D \subseteq \Delta_{j+1}^p \subseteq \Sigma_{j+1}^p$ olur. $k = j + 1$ alın.
:::

::: check chk:shrp-toda
1. İspatta bir $A$ kümesinin $r = 7$ rastgele seçimi vardır. İspat hangi $i$ ve $K$'yi alır ve modül nedir?
2. Dört rastgele seçim kelimesinden üçünün sayımı tek sayıdır. @fig:shrp-toda anlamında son satırın modülü $16$'dır. $G(x)$'in kalanı nedir?
3. İspat neden $g$ yerine $h(t) = t^2$ kullanmaz? $0$ ve $-1$ kalanlarına ne olur?
:::
