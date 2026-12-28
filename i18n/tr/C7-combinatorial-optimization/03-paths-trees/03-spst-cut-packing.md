---
title: Kesimleri paketlemek
source: content/C7-combinatorial-optimization/03-paths-trees/03-spst-cut-packing.md
source_hash: "9c627743"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir grup polis memuru A'nın çevresindeki yolları kapatıyor. Önümüzdeki 15 akşamın her birinde, A'yı içeride ve G'yi dışarıda bırakan kapalı bir eğri çiziyor ve eğriyi geçen bütün arabaları denetliyorlar. A'dan G'ye giden her rota her eğriyi geçer. AC yolu 15 eğrinin en çok 6'sının, AB yolu en çok 5'inin üzerindeyse ve bu böyle sürerse, uzunluğu $\ell$ olan bir rota en çok $\ell$ eğriyle karşılaşır. Demek ki her rota en az 15 km'dir. Böyle 15 eğri bulabilir miyiz?

## Eşit uzaklık katmanları

A'dan uzaklıkları yeniden alın ve $i = 1, \dots, 15$ için, uzaklığı $i$'den küçük olan kasabaların $U_i$ kümesini çizin.

| $i$ | 1-5 | 6 | 7-9 | 10, 11 | 12-15 |
| --- | --- | --- | --- | --- | --- |
| $U_i$ | A | A, B, H | A, B, C, H | A, B, C, E, H | G dışında hepsi |
| kez | 5 | 1 | 3 | 2 | 4 |

AC yolu $U_1, \dots, U_6$ kümelerinden çıkar ve başka hiçbir kümeden çıkmaz. Bu altı kezdir ve AC 6 km'dir. FG yolu yalnızca son dört kümeden çıkar ve 6 km'dir. Hiçbir yol, uzunluğunun izin verdiğinden daha sık kullanılmaz. Demek ki uzunluklara 15 kesim sığar ve bu, hiçbir rotanın 15 km'den kısa olmadığını yeniden ispatlar. @fig:spst-cuts beş farklı kümeyi gösterir.

::: figure fig:spst-cuts {fig=c7-spst-cuts width=0.7}
Tablodaki kesimler haritada. Her kapalı eğrinin içinde A, dışında G vardır ve üzerindeki sayı eğrinin kaç kez kullanıldığını söyler. Kalın A, C, D, G rotası her eğriyi tam olarak bir kez geçer: AC yolu 5 ve 1 yazılı eğrileri, CD yolu 3 ve 2 yazılı olanları, DG yolu ise 4 yazılı olanı geçer.
:::

Bir yönlü çizgenin köşelerinden oluşan bir $U$ kümesi için $\delta^+(U)$, $U$'dan çıkan yayların kümesi olsun; yani $\delta^+(U) = \{(v, w) \in A : v \in U, \ w \notin U\}$. $\delta^-(U) = \delta^+(V \setminus U)$ de $U$'ya giren yayların kümesi olsun. $s \in U$ ve $t \notin U$ ise $\delta^+(U)$ kümesi bir *$s$-$t$ kesimidir*. Tekrarlara izin vererek alınan $k$ kesim için, her $a$ yayı bunların en çok $c(a)$ tanesinde bulunuyorsa, kesimler $c$ maliyetlerine *sığar* deriz.

::: theorem thm:spst-cut-packing (Yollar ve paketlenmiş kesimler) {lean="none: Mathlib has no cuts of digraphs with costs; checked by the Go tests"}
$D$'nin maliyetleri negatif olmayan tam sayılar olsun ve $t \ne s$ köşesine $s$'den ulaşılabilsin. O zaman $s$'den $t$'ye giden bir yolun en küçük maliyeti, $c$'ye sığan $s$-$t$ kesimlerinin en büyük sayısına eşittir. Şu kümelerle verilen $\delta^+(U_i)$ kesimleri
$$ U_i = \{ v \in V : \delta(s, v) < i \}, \quad i = 1, \dots, \delta(s, t) , $$ {#eq:spst-layers}
maksimuma ulaşır.
:::

::: proof
$k$ kesim $c$'ye sığsın ve $P$, $s$'den $t$'ye giden bir yol olsun. Kesimlerin her biri için $P$, $U$'nun içinde başlar ve dışında biter. Demek ki $P$'nin bu kesimde bir yayı vardır. Bir kesim ile $P$'nin o kesimdeki bir yayından oluşan ikilileri sayarız. En az $k$, en çok $\sum_{a \in P} c(a) = c(P)$ ikili vardır. Demek ki $k \le c(P)$.

Şimdi $k = \delta(s, t)$ olsun ve @eq:spst-layers kümelerini alın. $1 \le i \le k$ için $\delta(s, s) = 0 < i$ olduğundan $s \in U_i$ olur; ayrıca $t \notin U_i$ olur. Bir $a = (v, w)$ yayı ancak ve ancak $\delta(s, v) < i \le \delta(s, w)$ ise $U_i$'den çıkar. Bu $i$'lerden $i \le k$ olanların sayısı şudur:
$$ \max \bigl( 0, \ \min(\delta(s, w), k) - \min(\delta(s, v), k) \bigr) . $$
$\delta(s, v) \ge k$ ise bu 0'dır. Değilse $v$'ye ulaşılabilir ve $\delta(s, w) \le \delta(s, v) + c(a)$ olur, dolayısıyla sayı en çok $c(a)$'dır. Demek ki $k$ kesim $c$'ye sığar.
:::

Kümeler iç içedir: $U_1 \subseteq U_2 \subseteq \dots \subseteq U_k$. Demek ki en çok $n - 1$ farklı küme vardır. Maliyeti 0 olan bir yay, bir paketlemenin hiçbir kesiminde bulunmaz. Ve bir $U_i$ kümesine *giren* bir yay sayılmaz, dolayısıyla $t$'den $s$'ye geri giden tek yönlü bir yolun, ne kadar kısa olursa olsun, hiçbir etkisi yoktur.

Teorem, rolleri değiştirilmiş hâliyle Menger teoreminin biçimindedir. @thm:flw-menger-arcs teoreminde kesim küçüktür ve yollar paketlenir. Burada yol kısadır ve kesimler paketlenir.

## Üçüncü doğrusal program

Kesimler, çok sayıda kısıtı olan bir programın dual çözümleridir:
$$ \min cx \quad \text{kısıtlar:} \quad x \ge 0, \quad x(\delta^+(U)) \ge 1 \ \text{ şu koşullardaki her } U \text{ için: } s \in U, \ t \notin U . $$ {#eq:spst-cut-program}
@prop:pldy-duality gereğince bir dual çözüm, her kümeye bir $y_U \ge 0$ ağırlığı verir; öyle ki her $a$ yayından geçen kesimlerin ağırlıklarının toplamı en çok $c(a)$ olur. Amaç fonksiyonu $\sum_U y_U$'dur. Demek ki @thm:spst-cut-packing, negatif olmayan tam sayı maliyetler için iki programın da tam sayılı optimal çözümleri olduğunu ve bir yolun bunlardan biri olduğunu söyler. Negatif olmayan gerçek maliyetler için $\min(\delta(s, v), \delta(s, t))$ sayıları arasındaki farklı $0 = d_0 < d_1 < \dots < d_r = \delta(s, t)$ değerlerini alırız. $\{v : \delta(s, v) < d_j\}$ kümesi $d_j - d_{j-1}$ ağırlığını alır ve ispattaki sayım, uzunlukların bir toplamına dönüşür. $t$'ye ulaşılamıyorsa ulaşılabilen bütün köşelerin kümesinin kesimi boştur. Boş kesim istenen sayıda sığar ve @eq:spst-cut-program programının olurlu çözümü yoktur.

Bunu @def:spst-potential içindeki potansiyellerle karşılaştırın. Olurlu $\pi$ potansiyelinin değerleri tam sayıysa ve $\pi(s) = 0$ ise, $i = 1, \dots, \pi(t)$ için $\{v : \pi(v) < i\}$ kümeleri böyle kesimlerdir. Demek ki bir potansiyel, sıkıştırılmış biçimde bir paketlemedir: $\delta(s, t)$'ye varan sayıda küme yerine $n$ sayı. Negatif olabilen maliyetler için geriye yalnızca potansiyel kalır.

::: check chk:spst-cut-packing
1. Haritada A ile E arasında, uzunluklara sığan 9 kesim bulun.
2. Bütün uzunluklar yarıya indiriliyor. Şimdi A ile G arasında kaç kesim sığar? Gerçek ağırlıkların en büyük toplamı nedir?
3. A'dan H'ye kadar değerleri $0, 3, 6, 11, 7, 9, 15, 3$ olan potansiyelden hangi kesimleri elde edersiniz? Her biri kaç kez görünür?
:::
