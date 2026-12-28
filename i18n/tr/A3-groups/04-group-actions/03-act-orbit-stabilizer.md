---
title: Yörünge-sabitleyen teoremi
source: content/A3-groups/04-group-actions/03-act-orbit-stabilizer.md
source_hash: "db73a795"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$D_4$ bir karenin köşeleri üzerinde etki etsin; $r = (1\ 2\ 3\ 4)$ ve $s = (2\ 4)$ olsun. 1 numaralı köşenin sabitleyeni $\{e, s\}$'dir. $s$ 1'i sabit tuttuğu için $r$ ve $rs$ elemanlarının ikisi de 1 numaralı köşeyi 2 numaralı köşeye gönderir. Aynı biçimde $\{e, s\}$ alt grubunun her sol yan kümesi 1 numaralı köşeyi tek bir köşeye gönderir ve farklı yan kümeler onu farklı köşelere gönderir (@fig:act-orbit-stabilizer). Demek ki köşe sayısı ile yan küme sayısı eşittir: $4 = 8/2$.

::: figure fig:act-orbit-stabilizer {fig=a3-act-orbit-stabilizer width=0.7}
$D_4$ bir karenin köşeleri üzerinde etki ediyor. 1 numaralı köşenin sabitleyeni $\{e, s\}$'dir. Her $g\{e, s\}$ sol yan kümesinin iki elemanı 1 numaralı köşeyi aynı $g(1)$ köşesine gönderir ve dört yan küme dört köşeyle eşleşir.
:::

## Teorem

::: theorem thm:act-orbit-stabilizer (Yörünge-sabitleyen teoremi)
Bir $G$ grubu bir $X$ kümesi üzerinde etki etsin ve $x \in X$ olsun. O zaman
$$ g G_x \mapsto g \cdot x $$
dönüşümü, $G_x$ sabitleyeninin sol yan kümelerinin kümesinden $G \cdot x$ yörüngesine giden, iyi tanımlı bir birebir örten fonksiyondur. Yani $|G \cdot x| = [G : G_x]$ olur ve $G$ sonluysa
$$ |G| = |G \cdot x| \cdot |G_x| . $$ {#eq:act-orbit-stabilizer}
:::

::: proof
$g, h \in G$ için
$$ g \cdot x = h \cdot x \iff (h^{-1}g) \cdot x = x \iff h^{-1}g \in G_x \iff gG_x = hG_x . $$
Sağdan sola okunduğunda bu, dönüşümün iyi tanımlı olduğunu söyler: aynı yan kümenin iki adı aynı noktayı verir. Soldan sağa okunduğunda ise dönüşümün birebir olduğunu söyler. Yörüngenin tanımı gereğince dönüşüm örtendir. Böylece yörüngenin nokta sayısı, $G_x$'in sol yan kümelerinin sayısına, yani $[G : G_x]$ indeksine eşittir (@def:cos-index). $G$ sonluysa Lagrange teoremi (@thm:cos-lagrange) $|G| = [G : G_x] \cdot |G_x|$ eşitliğini verir.
:::

::: lean thm:act-orbit-stabilizer
:::

::: corollary cor:act-orbit-divides (Yörünge büyüklükleri mertebeyi böler)
Sonlu bir $G$ grubu bir küme üzerinde etki ediyorsa her yörüngenin büyüklüğü $|G|$'yi böler.
:::

::: lean cor:act-orbit-divides
:::

Demek ki mertebesi 24 olan $S_4$'ün hiçbir küme üzerinde büyüklüğü 5 olan bir yörüngesi yoktur. Mertebesi 15 olan bir grup 7 noktalı bir küme üzerinde etki ediyorsa yörüngelerinin büyüklükleri yalnızca 1, 3 ve 5 olabilir. 7, 3'lerin ve 5'lerin toplamı olmadığı için etki en az bir noktayı sabit tutar.

## Simetrileri saymak

Teorem, bir simetri grubunu tek bir yörünge ve tek bir sabitleyenle sayar. İki olguyu kabul ediyoruz. Aşağıdaki her cismin dönmeleri herhangi bir yüzü herhangi bir başka yüze taşır. Bir yüzü yerinde tutan dönmeler de merkezinden geçen eksen etrafındaki dönmelerdir. G2 bu olguları ispatlar.

::: example ex:act-solids (Düzgün cisimlerin dönmeleri)
1. Düzgün dörtyüzlünün her biri üçgen olan 4 yüzü vardır. Bir yüzü sabit tutan dönmeler, o yüzün ekseni etrafında $2\pi/3$'ün katları kadar yapılan 3 dönmedir. Demek ki dörtyüzlünün $4 \cdot 3 = 12$ dönmesi vardır.
2. Küpün her biri kare olan 6 yüzü vardır ve 4 dönme bir yüzü sabit tutar: $6 \cdot 4 = 24$ dönme (@fig:act-opening).
3. Düzgün onikiyüzlünün her biri düzgün beşgen olan 12 yüzü vardır ve 5 dönme bir yüzü sabit tutar: $12 \cdot 5 = 60$ dönme.
:::

Başka yörüngeler de aynı sayıları verir, bu bir kontroldür. Küpün 8 köşesi vardır ve 3 dönme bir köşeyi sabit tutar. Bunlar, köşeden geçen uzun köşegen etrafındaki dönmelerdir: $8 \cdot 3 = 24$. Küpün 12 ayrıtı vardır ve 2 dönme bir ayrıtı sabit tutar. Bunlar birim dönme ile ayrıtın orta noktasından geçen eksen etrafındaki yarım dönüştür: $12 \cdot 2 = 24$. Onikiyüzlünün her birinde 3 dönme olan 20 köşesi ve her birinde 2 dönme olan 30 ayrıtı vardır: $20 \cdot 3 = 30 \cdot 2 = 60$.

Eksenler, 24 dönmeyi türlerine göre de ayırır (@fig:act-cube-axes). Bu liste grubu bulmamızı sağlar. Dönmeler küpün 4 uzun köşegenini permüte eder, bu yüzden dönme grubundan $S_4$'e giden bir homomorfizma vardır.

::: figure fig:act-cube-axes {fig=a3-act-cube-axes width=0.95}
Bir küpün dönme eksenleri. Karşılıklı yüzlerin merkezlerinden geçen 3 eksen var ve her birinin birim dönme dışında 3 dönmesi var. Karşılıklı köşelerden geçen 4 eksenin her birinin 2 dönmesi var. Karşılıklı ayrıtların orta noktalarından geçen 6 eksenin her birinin 1 dönmesi var. Birim dönmeyle birlikte $1 + 9 + 8 + 6 = 24$.
:::

::: example ex:act-cube-s4 (Bir küpün dönmeleri $S_4$'ü oluşturur)
Birim dönme dışında hiçbir dönmenin dört köşegenin hepsini sabit tutmadığını kontrol edelim. Bir yüz ekseni etrafındaki çeyrek dönüş, dört köşegeni uzunluğu 4 olan bir devir içinde hareket ettirir. Bir yüz ekseni etrafındaki yarım dönüş, iki çift hâlinde yerlerini değiştirir. Uzun bir köşegen etrafındaki dönme o köşegeni sabit tutar ve öbür üçünü uzunluğu 3 olan bir devir içinde hareket ettirir. Bir ayrıt ekseni etrafındaki yarım dönüş, eksenine dik olan iki köşegeni sabit tutar ve öbür ikisinin yerini değiştirir. Böylece köşegenler üzerindeki etki sadıktır ve dönme grubu, $S_4$'ün mertebesi 24 olan bir alt grubuna izomorftur. Bu alt grup $S_4$'ün tamamıdır.
:::

Dönme türleri, @sec:act-class-equation kısmındaki @fig:act-classes-s4 içindeki resmin sınıflarıyla örtüşür. 6 çeyrek dönüşe karşılık 6 tane 4-devir, 3 yüz yarım dönüşüne karşılık iki transpozisyonun 3 çarpımı, 8 köşe dönüşüne karşılık 8 tane 3-devir, 6 ayrıt yarım dönüşüne karşılık 6 transpozisyon vardır. `orbit` paketinin `TestCubeDiagonals` testi, 24 dönmeyi köşelerin permütasyonları olarak kurar ve bunların köşegenlerin 24 farklı permütasyonunu verdiğini kontrol eder.

::: check chk:act-orbit-stabilizer
1. Mertebesi 12 olan bir grup, 4 noktalı bir küme üzerinde geçişli olarak etki ediyor. Bir sabitleyenin mertebesi kaçtır?
2. Küpün dönmeleri, karşılıklı yüzlerin merkezlerinden geçen 3 eksen üzerinde etki ediyor. Düşey eksenin yörüngesini ve sabitleyenini bulun ve @eq:act-orbit-stabilizer eşitliğini kontrol edin.
3. Mertebesi 8 olan bir grup, 6 noktalı bir küme üzerinde geçişli olarak etki edebilir mi?
:::
