---
title: Aynı görünen iki küre
source: content/G9-differential-topology/10-exotic-spheres/01-exot-opening.md
source_hash: "f300f206"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tam olarak iki kritik noktası olan bir Morse fonksiyonuna sahip kapalı bir manifold bir küreye homeomorftur (@thm:mrse-reeb). İspat, iki diski sınırları boyunca yapıştırır. Yapıştırma dönüşümü $S^{n-1}$'in bir $\varphi$ difeomorfizmasıdır. Sonuçtan $S^n$'ye giden bir homeomorfizma, @eq:hcob-cone eşitliğindeki gibi, ikinci diskin her ışınını bir ışına gönderir. Genel olarak bu dönüşüm diskin merkezinde pürüzsüz değildir.

Demek ki ispat bir soruyu açık bırakır. Belki başka bir dönüşüm pürüzsüzdür, belki de hiçbir dönüşüm pürüzsüz değildir. 1956'da Milnor, böyle bir fonksiyonu olan ve $S^7$'ye difeomorf olmayan $7$ boyutlu manifoldlar buldu [@milnor1956].

::: definition def:exot-exotic-sphere (Egzotik küre) {lean="none: Mathlib has no example of two smooth structures on one manifold that are proved to be different"}
$S^n$'ye homeomorf olan ve alışılmış pürüzsüz yapısıyla $S^n$'ye difeomorf olmayan pürüzsüz bir manifolda $n$ boyutlu bir **egzotik küre** (exotic sphere) denir.
:::

## Farklı olan nedir?

@fig:exot-opening, durumu düşük boyutlu bir resmin gösterebileceği kadar iyi gösterir. Bir topolojik küreyi iki ızgarayla alırız. Izgaraların her biri kendi başına iyidir, ama biri için pürüzsüz olan bir fonksiyon öbürü için pürüzsüz değildir. Egzotik küre, böyle ikinci bir atlası olan bir topolojik küredir. Haritalar birbirine pürüzsüz biçimde uyar. Ama alışılmış kürenin haritalarına uymazlar ve küreden kendisine giden hiçbir homeomorfizma bunu onarmaz.

Resim yalnızca ilk yarıyı gösterebilir. $1$, $2$ ve $3$ boyutlarında $S^n$'ye homeomorf olan her manifold ona difeomorftur da. Bu, $n = 1$ için @prop:pou-one-manifolds gereğince, $n = 2$ için @thm:hndl-surfaces gereğince doğrudur. $n = 3$ için Moise, homeomorf iki 3-manifoldun parçalı doğrusal manifoldlar olarak da izomorf olduğunu ispatladı [@moise1977]. Ardından Munkres'in ve Whitehead'in teoremleri difeomorfizmayı verir. Demek ki ilk örnekler, onları çizemeyeceğimiz boyutlardadır.

Sözcükler biraz özen ister. $\psi \colon \mathbb{R} \to \mathbb{R}$ dönüşümü $\psi(x) = x^3$ ise $\{\psi\}$, $\mathbb{R}$'nin alışılmış atlasa uymayan bir atlasıdır. Ama $\psi$, bu yeni doğrudan alışılmış doğruya bir difeomorfizmadır. Demek ki iki atlas farklıdır ve iki manifold difeomorftur. Egzotik bir küre için daha fazlasını isteriz: hiçbir difeomorfizma var olmamalıdır.

## Bunu nasıl ispatlayabiliriz?

İki manifoldun difeomorf olduğunu göstermek için bir dönüşüm yazarız. Difeomorf olmadıklarını göstermek için ise bütün dönüşümleri aynı anda dışlamamız gerekir. Bunun için yalnızca pürüzsüz manifolda bağlı olan ve iki farklı değer alan bir sayıya ihtiyacımız vardır.

Homoloji grupları yardımcı olamaz. Homeomorf uzaylar için bunlar aynıdır; temel grup ve kup çarpımı da öyledir. Sayı türevleri görmelidir. Bu sayı üç adımdan gelir.

1. $7$ boyutlu $M$ manifoldumuz, iyi bildiğimiz $8$ boyutlu kompakt bir $W$ manifoldunun sınırıdır.
2. $M$'nin $S^7$'ye difeomorf olduğunu varsayalım. O zaman $W$'yi bir $D^8$ diskiyle kapatabilir ve kapalı, *pürüzsüz* bir $N$ manifoldu elde edebiliriz. $M$, $S^7$'ye yalnızca homeomorf ise yalnızca topolojik bir manifold elde ederiz.
3. $8$ boyutlu kapalı pürüzsüz bir manifold, tam sayılar arasındaki bir eşitliği, @eq:cobd-l-genus ile verilen imza teoremini sağlar. $N$ bunu sağlamıyorsa $M$, $S^7$'ye difeomorf değildir.

Bu yüzden yalnızca topolojik bir manifold olarak var olabilecek bir 8-manifold ararız. @sec:exot-bundles ve @sec:exot-reeb kısımları $M$ için adaylar kurar ve bunların topolojik küreler olduğunu gösterir. @sec:exot-invariant kısmı 2 ve 3 numaralı adımları kesinleştirir ve $7$ modülüne göre bir sayı bulur. @sec:exot-plumbing kısmındaki ikinci bir kuruluş $E_8$ matrisinden başlar. Bundan sonra bir boyuttaki bütün egzotik kürelere bakarız. Bunlar standart küreyle birlikte bir grup oluşturur (@sec:exot-group) ve birçok boyutta bu grubun mertebesi bilinir (@sec:exot-table).

::: check chk:exot-opening
1. $M$, bir $g$ dönüşümüyle $S^7$'ye homeomorf olsun. $S^7$'nin, $g$'yi bir difeomorfizma yapan bir atlası olduğunu gösterin. Bu atlas neden birbirinin pürüzsüz fonksiyonları olan haritalardan oluşur?
2. $\chi(M)$, $\sigma(M)$ sayılarından ve $H_3(M)$'nin rankından hangileri egzotik bir küreyi $S^n$'den ayırt edebilir?
3. Adım 2'de, $\partial W$ $S^7$'ye yalnızca homeomorf ise $W \cup D^8$ neden yine de topolojik bir manifolddur?
:::
