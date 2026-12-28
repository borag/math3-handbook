---
title: Transpozisyonlar ve işaret
source: content/A3-groups/06-symmetric-alternating/03-alt-sign.md
source_hash: "73a9544b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birim permütasyondan sonraki en basit permütasyonlar iki noktayı değiş tokuş eder. Her permütasyon, birçok farklı biçimde, bu tür değişimlerin çarpımıdır. Değişim sayısı sabit değildir ama A1, bu sayının eşliğinin sabit olduğunu bulmuştu (@lem:sign-exchange). Bu kısım, işaretin bir homomorfizma olduğunu determinantlar olmadan yeniden ispatlar ve işareti devir tipinden okur.

## Transpozisyonlar üretir

::: definition def:alt-transposition (Transpozisyon)
$(a\ b)$ biçimindeki bir 2-devre, yani $a \neq b$ olan iki noktayı değiş tokuş eden ve diğer bütün noktaları sabit bırakan permütasyona **transpozisyon** (transposition) denir.
:::

::: lean def:alt-transposition
:::

Bir transpozisyonun tersi kendisidir. Bir devir, hepsi devrin ilk noktasını içeren transpozisyonların çarpımıdır:
$$ (a_1\ a_2\ \dots\ a_k) = (a_1\ a_k)(a_1\ a_{k-1}) \cdots (a_1\ a_3)(a_1\ a_2) . $$ {#eq:alt-cycle-transpositions}
Bunu kontrol etmek için bir noktayı sağdan sola doğru izleyin. $a_1$ noktası ilk çarpanda $a_2$'ye gider ve sonraki çarpanlar $a_2$'yi sabit bırakır. $1 < i < k$ olan bir $a_i$ noktası, $(a_1\ a_i)$ çarpanı onu $a_1$'e gönderene kadar sabit kalır, sonraki $(a_1\ a_{i+1})$ çarpanı da onu $a_{i+1}$'e gönderir. $a_k$ noktası son çarpanda $a_1$'e gider. Örneğin $(1\ 2\ 3) = (1\ 3)(1\ 2)$ ve $(1\ 5\ 9\ 4) = (1\ 4)(1\ 9)(1\ 5)$.

::: proposition prop:alt-transpositions-generate (Transpozisyonlar üretir)
$n \geq 2$ olsun.

1. $S_n$ içindeki her permütasyon transpozisyonların çarpımıdır.
2. $S_n$ içindeki her permütasyon, çarpanları $(1\ 2), (2\ 3), \dots, (n-1\ n)$ biçimindeki $n - 1$ komşu transpozisyon arasından alınan bir çarpımdır.
:::

::: proof
1. Birim permütasyon $(1\ 2)(1\ 2)$'dir. Diğer her permütasyon @thm:alt-cycle-decomposition gereğince devirlerin çarpımıdır ve her devir @eq:alt-cycle-transpositions gereğince transpozisyonların çarpımıdır.
2. 1\. madde gereğince, $i < j$ olan her $(i\ j)$ transpozisyonunu komşu transpozisyonların çarpımı olarak yazmak yeterlidir. $j - i$ üzerinden tümevarım kullanırız. $j = i + 1$ için yapılacak bir şey yoktur. $j > i + 1$ için yeniden adlandırma kuralı @eq:alt-relabel şunu verir:
$$ (i\ j) = (i\ i{+}1)\,(i{+}1\ j)\,(i\ i{+}1) , $$
çünkü $(i\ i{+}1)$'in tersi kendisidir ve $i$ ile $i + 1$ etiketlerini değiş tokuş eder. Ortadaki çarpanın uzaklığı daha küçük olan $j - i - 1$'dir, bu yüzden tümevarım gereğince komşu transpozisyonların çarpımıdır.
:::

::: lean prop:alt-transpositions-generate
:::

Komşu transpozisyonların çarpımları, @fig:alt-adjacent-swaps içindeki bağlantı diyagramlarıdır. Her kesişme, iki komşu yerdeki telleri değiş tokuş eder. Bu, A1'deki iplerin (@fig:permutation-sign) her seferinde bir kesişme çizilmiş hâlidir.

::: figure fig:alt-adjacent-swaps {fig=a3-alt-adjacent-swaps width=0.7}
Komşuların üç değişimi $1\ 2\ 3\ 4$ listesini $3\ 1\ 4\ 2$ listesine götürür: önce 2 ve 3. yerlerde, sonra 3 ve 4. yerlerde, sonra 1 ve 2. yerlerde. $3\ 1\ 4\ 2$ listesinin $3 > 1$, $3 > 2$ ve $4 > 2$ olmak üzere üç inversiyonu vardır ve değişimlerle yapılan her sıralama tek sayıda değişim kullanır.
:::

## İşaret bir homomorfizmadır

A1, $\operatorname{sgn} \sigma = (-1)^{N(\sigma)}$ işaretini tanımladı; burada $N(\sigma)$, $\sigma(1), \dots, \sigma(n)$ listesinin inversiyon sayısıdır (@def:permutation-sign). Bölüm 3, $\operatorname{sgn}$'nin bir homomorfizma olduğunu determinantlar için çarpım kuralıyla ispatlamıştı. İşte yalnızca transpozisyonlarla yapılan bir ispat.

::: proposition prop:alt-sign-hom (Bir çarpımın işareti)
Her $\sigma, \tau \in S_n$ için
$$ \operatorname{sgn}(\sigma\tau) = \operatorname{sgn} \sigma \operatorname{sgn} \tau . $$
Bir transpozisyonun işareti $-1$'dir ve $m$ transpozisyonun çarpımının işareti $(-1)^m$'dir. Bir $k$-devrin işareti $(-1)^{k-1}$'dir.
:::

::: proof
$i < j$ olmak üzere $t = (i\ j)$ olsun. $\sigma t$ listesi $\sigma(t(1)), \dots, \sigma(t(n))$'dir. Bu, $\sigma$ listesinde $i$ ve $j$ yerlerindeki elemanların değiş tokuş edilmiş hâlidir. Dolayısıyla @lem:sign-exchange gereğince $\operatorname{sgn}(\sigma t) = -\operatorname{sgn} \sigma$ olur. $\sigma = e$ için bu, $\operatorname{sgn} t = -1$ verir.

Şimdi $\tau = t_1 t_2 \cdots t_m$ diye transpozisyonların çarpımı olarak yazın (@prop:alt-transpositions-generate). İlk adımı $m$ kez uygulamak $\operatorname{sgn}(\sigma t_1 \cdots t_m) = (-1)^m \operatorname{sgn} \sigma$ verir. $\sigma = e$ için bu $\operatorname{sgn} \tau = (-1)^m$ olur ve böylece $\operatorname{sgn}(\sigma\tau) = \operatorname{sgn} \sigma \operatorname{sgn} \tau$ elde edilir. Bir $k$-devir, @eq:alt-cycle-transpositions gereğince $k - 1$ transpozisyonun çarpımıdır, bu yüzden işareti $(-1)^{k-1}$'dir.
:::

::: lean prop:alt-sign-hom
:::

Demek ki bir permütasyon hem çift sayıda hem de tek sayıda transpozisyonun çarpımı olamaz. Bir permütasyonun işareti artık devir tipinden okunabilir: uzunluğu çift sayı olan bir devir tek permütasyondur, uzunluğu tek sayı olan bir devir çift permütasyondur. Tipi $4 + 3 + 2$ olan @fig:alt-cycle-arrows içindeki permütasyonun işareti $(-1)^3 (-1)^2 (-1)^1 = 1$'dir. Genel olarak $\sigma \in S_n$ permütasyonunun sabit noktalar dâhil $c$ devri varsa $\operatorname{sgn} \sigma = (-1)^{n - c}$ olur, çünkü $k$ uzunluklu bir devir üsse $k - 1$ katar.

## Alterne grup

::: definition def:alt-alternating-group (Alterne grup)
$\operatorname{sgn} \sigma = 1$ ise $\sigma$ permütasyonuna **çift permütasyon** (even permutation), $\operatorname{sgn} \sigma = -1$ ise **tek permütasyon** (odd permutation) denir. $S_n$ içindeki çift permütasyonların oluşturduğu şu gruba **alterne grup** (alternating group) denir:
$$ A_n = \ker(\operatorname{sgn} : S_n \to \{1, -1\}) . $$
:::

::: lean def:alt-alternating-group
:::

Bir çekirdek olarak $A_n$, $S_n$'nin bir normal alt grubudur. $n \geq 2$ için işaret örtendir, çünkü $\operatorname{sgn}(1\ 2) = -1$'dir. Böylece birinci izomorfizma teoremi (@thm:hom-first-isomorphism) gereğince $S_n / A_n$'nin mertebesi 2'dir ve $|A_n| = n!/2$ olur. Tek permütasyonlar diğer yan kümeyi, $(1\ 2) A_n$'i oluşturur.

Küçük durumlar $A_2 = \{e\}$ ve $A_3 = \{e, (1\ 2\ 3), (1\ 3\ 2)\}$'tür; $A_3$ mertebesi 3 olan devirli bir gruptur. $A_4$ grubunun 12 elemanı vardır: birim eleman, iki ayrık transpozisyonun üç çarpımı ve sekiz 3-devir. $S_5$ içinde çift sınıflar, @fig:alt-classes-s5 içindeki gölgeli dört kutudur; tipleri $1+1+1+1+1$, $2+2+1$, $3+1+1$ ve $5$'tir ve $1 + 15 + 20 + 24 = 60$ olur.

$\sigma \mapsto M_\sigma$ ile permütasyon matrislerine giden dönüşümde $\operatorname{sgn} \sigma = \det M_\sigma$ olur. Dolayısıyla $A_n$, matrisi $\mathrm{SL}_n$ içinde olan permütasyonların kümesidir. @sec:act-orbit-stabilizer kısmındaki gibi, küpün dönme grubu dört köşegen üzerinde etki etsin. Köşegenlerin çift permütasyonlarını veren dönmeler şunlardır: birim eleman, köşe eksenleri etrafındaki üçte birlik 8 dönüş ve yüz eksenleri etrafındaki 3 yarım dönüştür.

::: check chk:alt-sign
1. $(1\ 2\ 3\ 4)$, $(1\ 2)(3\ 4\ 5)$ ve $(1\ 2\ 3)(4\ 5\ 6\ 7\ 8)$ permütasyonlarının işaretlerini bulun.
2. $(1\ 4)$ transpozisyonunu komşu transpozisyonların çarpımı olarak yazın.
3. Alt satırı $2\ 1\ 4\ 3\ 6\ 5\ 8\ 7$ olan, $\{1, \dots, 8\}$ üzerindeki permütasyon çift midir, tek midir?
:::
