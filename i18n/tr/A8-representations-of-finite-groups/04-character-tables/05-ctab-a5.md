---
title: "A5'in tablosu"
source: content/A8-representations-of-finite-groups/04-character-tables/05-ctab-a5.md
source_hash: "98e69e54"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sınıflar

$A_5$ grubunun $60$ elemanı vardır: birim eleman, iki transpozisyonun $15$ çarpımı, $20$ tane $3$-devir ve $24$ tane $5$-devir. İlk üç küme $A_5$'in sınıflarıdır, çünkü elemanlarının $S_5$'teki merkezleyenleri çift olmayan bir permütasyon içerir. Örneğin $(1\ 2)$, $(1\ 2)(3\ 4)$ ile; $(4\ 5)$ ise $(1\ 2\ 3)$ ile değişmelidir. $g = (1\ 2\ 3\ 4\ 5)$'in $S_5$'teki merkezleyeninin $120/24 = 5$ elemanı vardır, dolayısıyla merkezleyen $\langle g \rangle \subseteq A_5$'tir. @prop:alt-class-split gereğince $5$-devirler $12$ elemanlı iki sınıfa ayrılır. $K$, $g$'nin sınıfı, $K'$ ise $g^2 = (1\ 3\ 5\ 2\ 4)$'ün sınıfı olsun. Bu, A3'ün @eq:alt-a5-classes sınıf denklemidir.

Demek ki $g$ ile $g^2$, $A_5$'te eşlenik değildir (A3, @ex:alt-classes-a5). $(1\ 2)$ ile eşleme $A_5$'i kendisine, $K$'yi $K'$ sınıfına götürür. Gerçekten de $K$'yi $K$'ye götürseydi $S_5 = A_5 \cup (1\ 2)A_5$'in her elemanı $K$'yi $K$'ye götürürdü ve $K$, $g$'nin $S_5$'teki sınıfının tamamı olurdu. Beş sınıf, $\sum \chi(1)^2 = 60$ olan beş indirgenemez karakter verir.

## Geometriden üç satır

A3, @exr:alt-icosahedron-a5 gereğince düzgün yirmiyüzlünün dönme grubu $A_5$'e izomorftur. $\mathbb{R}^3$ üzerindeki etkisi, derecesi $3$ olan bir temsildir. $\theta$ açılı bir dönmenin özdeğerleri $1, e^{i\theta}, e^{-i\theta}$'dır, dolayısıyla izi $1 + 2\cos\theta$'dır. @fig:ctab-icosahedron, $1$ dışındaki $59$ dönmeyi, @fig:alt-icosahedron-classes içindeki gibi, eksenlerine göre sıralar.

::: figure fig:ctab-icosahedron {fig=a8-ctab-icosahedron width=0.95}
Solda: her türden bir ekseniyle yirmiyüzlü; eksenler karşılıklı iki köşeden, karşılıklı iki yüzün merkezlerinden ve karşılıklı iki ayrıtın orta noktalarından geçer. Sağda: türlerine göre dönmeler, sayıları ve izleriyle. $\pm 2\pi/5$ açılı dönmelerin izi $\varphi$, $\pm 4\pi/5$ açılı dönmelerin izi $1 - \varphi$'dir.
:::

Değerler Kısım 4.4'ten gelir: $1 + 2\cos(2\pi/5) = \varphi$ ve $1 + 2\cos(4\pi/5) = 1 - \varphi$. $2\pi/3$ açılı bir dönmenin izi $0$, bir yarım dönüşün izi $-1$'dir. Mertebesi $5$ olan, $2\pi/5$ açılı bir dönme bir $5$-devre gider. Bu devir $K'$ içindeyse izomorfizmanın $(1\ 2)$ ile eşlemeyle bileşkesini alın. O zaman $K$ içinde olur ve karesi, yani $4\pi/5$ açılı bir dönme, $K'$ içinde olur. Eşlenik matrislerin izleri eşittir, bu yüzden bu temsilin $\chi_3$ karakteri şu değerleri alır:
$$ \chi_3 = 3, -1, 0, \varphi, 1 - \varphi $$
burada sınıflar $1$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$, $K$ ve $K'$ sınıflarıdır. $\varphi^2 + (1 - \varphi)^2 = 2\varphi^2 - 2\varphi + 1 = 3$ ile şunu buluruz:
$$ \langle \chi_3, \chi_3 \rangle = \frac{1}{60}\left(9 + 15 + 0 + 12 \cdot 3\right) = 1 . $$
Demek ki $\chi_3$ indirgenemezdir.

$c$, $(1\ 2)$ ile eşleme olsun. Bu, $A_5$'in bir otomorfizmasıdır; dolayısıyla $\chi_3' = \chi_3 \circ c$, derecesi $3$ olan indirgenemez bir temsilin karakteridir. $K$ ve $K'$ üzerindeki değerlerin yerlerini değiştirir:
$$ \chi_3' = 3, -1, 0, 1 - \varphi, \varphi . $$
$\varphi \ne 1 - \varphi$ olduğundan bu yeni bir karakterdir. İki satır $\sqrt{5}$'in işaretiyle birbirinden ayrılır.

$A_5$'in $\{1, \dots, 5\}$ üzerindeki $\pi$ permütasyon karakteri $5, 1, 2, 0, 0$ değerlerini alır. O zaman $\chi_4 = \pi - 1 = 4, 0, 1, -1, -1$'in normu $\frac{1}{60}(16 + 0 + 20 + 12 + 12) = 1$'dir, dolayısıyla indirgenemezdir.

## Son satır

Buraya kadarki dereceler $1 + 9 + 9 + 16 = 35$ verir, dolayısıyla son derece $5$'tir. Kısım 4.2'ye göre son satır, $g \ne 1$ için $\chi_5(g) = -\frac{1}{5}(1 + 3\chi_3(g) + 3\chi_3'(g) + 4\chi_4(g))$'dir. Bu, $(1\ 2)(3\ 4)$'te $-\frac{1}{5}(1 - 3 - 3) = 1$, $(1\ 2\ 3)$'te $-\frac{1}{5}(1 + 4) = -1$'dir. $K$ ve $K'$ üzerinde $\chi_3 + \chi_3' = 1$ olduğundan $-\frac{1}{5}(1 + 3 - 4) = 0$'dır. Demek ki $\chi_5 = 5, 1, -1, 0, 0$'dır.

Simetrik kare, $\chi_5$'e ikinci bir bakış verir. @prop:chor-sym-alt gereğince $\chi_3$'ün $\operatorname{Sym}^2$'sinin değerleri $\frac{1}{2}(\chi_3(h)^2 + \chi_3(h^2))$'dir. $g^2 \in K'$ ve $(g^2)^2 = g^4 \in K$ olduğundan bu $6, 2, 0, 1, 1$ verir. $1$ ile iç çarpımı $\frac{1}{60}(6 + 30 + 12 + 12) = 1$'dir ve $\operatorname{Sym}^2\chi_3 - 1 = \chi_5$ olur. Demek ki $\chi_5$, $\mathbb{R}^3$ üzerinde izi $0$ olan kuadratik formlar üzerindeki temsilin karakteridir.

::: theorem thm:ctab-a5 (A5'in tablosu) {lean="none: the statement is a computation with a concrete character table, which is left to a later pass"}
$A_5$'in karakter tablosu, $\varphi = (1 + \sqrt{5})/2$ olmak üzere şudur.

| | $1$ | $(1\ 2)(3\ 4)$ | $(1\ 2\ 3)$ | $(1\ 2\ 3\ 4\ 5)$ | $(1\ 3\ 5\ 2\ 4)$ |
|---|---|---|---|---|---|
| büyüklük | $1$ | $15$ | $20$ | $12$ | $12$ |
| $1$ | $1$ | $1$ | $1$ | $1$ | $1$ |
| $\chi_3$ | $3$ | $-1$ | $0$ | $\varphi$ | $1 - \varphi$ |
| $\chi_3'$ | $3$ | $-1$ | $0$ | $1 - \varphi$ | $\varphi$ |
| $\chi_4$ | $4$ | $0$ | $1$ | $-1$ | $-1$ |
| $\chi_5$ | $5$ | $1$ | $-1$ | $0$ | $0$ |
:::

::: proof
Yukarıdaki hesaplara göre $1, \chi_3, \chi_3', \chi_4$ satırları normu $1$ olan indirgenemez karakterlerdir ve ikişer ikişer farklıdır. $\operatorname{Sym}^2\chi_3$, $1$'i bir kez içerdiğinden $\chi_5 = \operatorname{Sym}^2\chi_3 - 1$ satırı bir karakterdir. Normu $\frac{1}{60}(25 + 15 + 20) = 1$'dir, dolayısıyla indirgenemezdir ve derecesi ötekilerinkinden farklıdır. Bunlar beş indirgenemez karakterdir ve $A_5$'in beş sınıfı vardır, bu yüzden @thm:chor-basis gereğince tablo tamdır.
:::

@fig:ctab-a5 tabloyu iki simetrisiyle gösterir. $(1\ 2)$ ile eşleme son iki sütunun yerlerini değiştirir, derecesi $3$ olan iki satırın da yerlerini değiştirir.

::: figure fig:ctab-a5 {fig=a8-ctab-a5 width=0.95}
$A_5$'in tablosu. $\varphi$ ve $1 - \varphi$ olan dört eleman boyalıdır. Üstte, $(1\ 2)$ ile eşleme $5$-devirlerin iki sınıfının yerlerini değiştirir. Solda, aynı yer değiştirme derecesi $3$ olan iki satırın yerlerini değiştirir.
:::

## Tablodan basitlik

Tablo, $A_5$'in basit olduğunu yeniden gösterir (@thm:alt-a5-simple). @cor:ctab-simple gereğince, $1$ dışındaki her satırın kendi derecesini yalnızca $1$'de alması yeter. $\chi_3$ satırı $1$ dışında $-1, 0, \varphi, 1 - \varphi$ değerlerini alır ve bunların hiçbiri $3$ değildir. Aynısı $\chi_3'$ için de geçerlidir. $\chi_4$ satırında $0, 1, -1, -1$, $\chi_5$ satırında $1, -1, 0, 0$ vardır. Demek ki $1$ dışındaki her karakter sadıktır. A3'teki ispat $1, 15, 20, 12, 12$ sınıf büyüklüklerini kullanmıştı; tablo bunları da verir.

Tablo ayrıca, her sütun gerçek olduğundan, $A_5$'in her elemanının tersiyle eşlenik olduğunu gösterir. Bir $5$-devir için bu açık değildir, çünkü $g$ ile $g^2$ eşlenik değildir.

::: check chk:ctab-a5
1. $\langle \chi_3, \chi_3' \rangle = 0$ olduğunu kontrol edin.
2. $(1\ 2\ 3\ 4\ 5)$'in sütununu kullanarak $A_5$'teki merkezleyeninin mertebesini bulun.
3. $\chi_3$'ün $A_4$ alt grubuna kısıtlamasının, Kısım 4.4'ün $\psi$ karakteri olduğunu gösterin.
:::
