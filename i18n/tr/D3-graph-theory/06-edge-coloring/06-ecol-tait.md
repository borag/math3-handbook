---
title: Tait boyamaları ve dört renk teoremi
source: content/D3-graph-theory/06-edge-coloring/06-ecol-tait.md
source_hash: "a5f5efca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1880 yılında P. G. Tait, dört renk problemini ayrıt boyamaları üzerine bir probleme dönüştürdü [@tait1880]. Fikri, renklerin bit ikilileri olarak yazılmasıyla işler.

::: definition def:ecol-tait-coloring (Tait boyaması)
Bir kübik çizgenin üç renkle yapılan bir ayrıt boyamasına **Tait boyaması** (Tait coloring) denir.
:::

::: lean def:ecol-tait-coloring
:::

Bir kübik çizgenin ancak ve ancak birinci sınıf ise Tait boyaması vardır. Dolayısıyla @sec:ecol-classes içindeki snarklar, köprüsü olmayan ve Tait boyaması bulunmayan kübik çizgelerdir.

## Bit ikilileri olarak renkler

Renk olarak $00, 01, 10, 11$ ikililerini kullanırız ve bunları bit bit mod 2 toplarız. Örneğin $01 + 11 = 10$. Bu toplamla dört ikili [Klein dörtlü grubu]{.idx}nu oluşturur. İhtiyacımız olan yalnızca üç olgudur.

1. Her $a$ ikilisi için $a + a = 00$ olur, dolayısıyla $a + b = 00$ yalnızca $a = b$ iken olur.
2. $00$ dışındaki üç ikilinin toplamı $01 + 10 + 11 = 00$ olur.
3. $a$, $b$ ve $c$ birbirinden farklı üç ikili ise $a + b$, $b + c$ ve $c + a$ da $00$ dışında üç farklı ikilidir. Gerçekten, $a + b = b + c$ olsaydı $a = c$ çıkardı.

Böylece $00$ dışındaki üç ikili bir Tait boyamasının üç rengi, dört ikili ise bir haritanın dört rengi olarak kullanılabilir.

## Tait teoremi

Bölüm 12'deki düzlem çizgeleri hakkında bazı olguları kullanırız. Bir düzlem çizgesinde, bir döngü üzerindeki ayrıtın iki yanında Jordan eğri teoremine (@thm:col-jordan) göre farklı yüzler bulunur. Bir köprünün iki yanında ise aynı yüz bulunur. Köşe sayısı en az üç olan her basit düzlem çizgesi, bir düzlem üçgenlemesinin, yani her yüzü bir üçgenle sınırlanan basit bir düzlem çizgesinin kapsayan alt çizgesidir. Bir düzlem çizgesinin dualinin her yüzde bir köşesi ve her ayrıtı kesen bir ayrıtı vardır ve bu bir düzlem çoklu çizgesidir. Köşe sayısı en az dört olan bir üçgenlemenin duali kübiktir ve köprüsü yoktur.

::: theorem thm:ecol-tait (Tait teoremi) {lean="none: needs plane graphs and the four color theorem, which Mathlib does not have"}
Dört renk teoremi ancak ve ancak köprüsü olmayan her kübik düzlem çizgesinin bir Tait boyaması varsa geçerlidir.
:::

::: proof
Dört renk teoremi geçerli olsun ve $G$, köprüsü olmayan bir kübik düzlem çizgesi olsun. $G$'nin iki yüzü bir ayrıt paylaşıyorsa bu yüzler *komşudur*. $G$'nin duali, köşeleri $G$'nin yüzleri olan bir düzlem çoklu çizgesidir ve iki yüz, dualde aralarında bir ayrıt olduğunda komşudur. Dualin ilmeği yoktur, çünkü köprü olmayan bir ayrıtın iki yanında farklı yüzler vardır. Dört renk teoremine göre $G$'nin yüzleri $\{00, 01, 10, 11\}$ kümesinden renklerle boyanır ve komşu yüzler farklı renk alır. Her ayrıta, iki yanındaki yüzlerin renklerinin toplamını verin. Olgu 1'e göre bu toplam $00$ değildir. Bir $x$ köşesinde üç ayrıt buluşur ve $x$'in çevresinde $A$, $B$ ve $C$ üç yüzü bulunur. Bunlardan herhangi ikisi üç ayrıttan birini paylaşır, bu yüzden $a$, $b$ ve $c$ renkleri birbirinden farklıdır. Üç ayrıt $a + b$, $b + c$ ve $c + a$ renklerini alır ve bunlar olgu 3'e göre farklıdır. Demek ki bu bir Tait boyamasıdır.

Tersine, köprüsü olmayan her kübik düzlem çizgesinin bir Tait boyaması olsun ve $H$ düzlemsel bir çizge olsun. $H$'nin basit, düzlem ve en az dört köşeli olduğunu varsayabiliriz. $H$ bir $T$ üçgenlemesi olana kadar ayrıt ekleyin. $T$'nin bir boyaması $H$'nin de bir boyamasıdır. $T$'nin duali $G$ kübiktir ve köprüsü yoktur, bu yüzden $01$, $10$ ve $11$ renkleriyle bir Tait boyaması vardır. $T$'nin köşeleri $G$'nin yüzleridir ve $T$'nin iki köşesi ancak ve ancak yüzleri $G$'nin bir ayrıtını paylaşıyorsa komşudur.

$G$'nin renginin ilk biti 1 olan ayrıtları, yani $10$ ve $11$ renkli ayrıtlar, her köşesinin derecesi 2 olan bir $G_1$ alt çizgesi oluşturur. Dolayısıyla $G_1$ ayrık döngülerin birleşimidir ve her döngü düzlemde kapalı bir eğridir. Aynı biçimde ikinci biti 1 olan $01$ ve $11$ renkleri, ayrık döngülerin bir $G_2$ birleşimini verir. $G$'nin bir $f$ yüzü için $b_1(f)$, $G_1$'in içinde $f$ bulunan döngülerinin sayısının mod 2'deki değeri olsun ve $b_2(f)$ de $G_2$'den aynı biçimde tanımlansın. $f$ yüzüne $b_1(f) b_2(f)$ rengini verin.

$f$ ve $f'$ bir $e$ ayrıtını paylaşsın. $f$'nin bir noktasından $f'$'nün bir noktasına, $e$'yi bir kez kesen ve $G$'nin başka hiçbir yerine değmeyen kısa bir eğri çizin. $e$'yi içermeyen bir döngü eğriye değmez, bu yüzden $f$ ve $f'$ onun aynı yanında kalır. $e$'yi içeren bir döngü eğriyle bir kez kesişir, bu yüzden $f$ ve $f'$ onun farklı yanlarında kalır. $e$ ayrıtı, renginin ilk biti 1 ise $G_1$'in bir döngüsü üzerindedir, değilse hiçbirinin üzerinde değildir. $G_2$ için de aynısı geçerlidir. $e$'nin rengi $00$ olmadığından $b_1$ ve $b_2$'den en az biri değişir ve $f$ ile $f'$ farklı renk alır. Bu, $T$'nin dört renkle bir boyamasıdır.
:::

@fig:ecol-tait ispatın ilk yarısını prizma üzerinde gösteriyor.

::: figure fig:ecol-tait {fig=d3-ecol-tait width=0.45}
Prizma, köprüsü olmayan bir kübik düzlem çizgesidir. Yüzleri bit ikilileri taşır ve bir ayrıt paylaşan yüzlerde ikililer farklıdır. Her ayrıt, iki yanındaki ikililerin toplamını alır: $01$ düz, $10$ kesikli, $11$ noktalı. Üç renk her köşede buluşur.
:::

İspat her çizge için ayrı ayrı işler. Köprüsü olmayan bir kübik düzlem çizgesinin Tait boyaması varsa yüzleri dört renkle boyanabilir ve tersi de doğrudur. K. Appel ve W. Haken'in 1976'da bilgisayarla ispatladığı [@appel1977] dört renk teoremi bu yüzden hiçbir snarkın düzlemsel olmadığını söyler. N. Robertson, D. Sanders, P. Seymour ve R. Thomas'ın daha kısa ispatı [@robertson1997] dâhil, bilinen bütün ispatlar dört renk teoreminin bu biçimdeki ya da buna yakın bir biçimdeki ispatlarıdır. Hiçbiri, köprüsü olmayan kübik düzlem çizgelerinin Tait boyamaları olduğunun doğrudan bir ispatı değildir.

Tait, teoreminin kısa bir ispat vereceğini sanıyordu. Her 3-bağlantılı kübik düzlemsel çizgenin bir Hamilton döngüsü olduğunu sanı olarak ortaya attı ve bir Hamilton döngüsü hemen bir Tait boyaması verir (@exr:ecol-hamiltonian-tait). W. T. Tutte, Bölüm 4'te anlatıldığı gibi, 1946'da 46 köşeli bir karşı örnek buldu [@tutte1946].

::: check chk:ecol-tait
1. $10 + 11$ toplamını hesaplayın ve $00$ dışındaki üç ikiliyi toplayarak olgu 2'yi kontrol edin.
2. $K_4$ için ve $Q_3$ küpü için bir Tait boyaması bulun.
3. İspatın ikinci yarısında $G_1$'in her köşesinin derecesi neden 2'dir?
:::
