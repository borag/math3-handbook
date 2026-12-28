---
title: Garfield'in yamuğu
source: content/S16-euclidean-geometry/07-pythagoras-three-ways/03-pyt-garfield.md
source_hash: "41e2a02d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1876'da, o sırada Amerika Birleşik Devletleri Kongresi üyesi olan James A. Garfield, Pisagor bağıntısının kısa bir ispatını buldu ve bunu *New England Journal of Education* dergisinde yayımladı [@loomis1940]. Beş yıl sonra Amerika Birleşik Devletleri başkanı oldu. İspatında dik üçgenin iki kopyasını yan yana koyar ve bir üçgen daha ekler. Üç üçgen bir yamuk oluşturur ve ispat yamuğun alanını iki yolla hesaplar.

İspat, @sec:pyt-euclid içindeki alan bilgilerini ve S7, Bölüm 7'den bir bilgiyi daha kullanır: paralel kenarları $x$ ve $y$, yüksekliği $h$ olan bir yamuğun alanı $\tfrac12 (x + y) h$'dir. Bölüm 10 bu formülü de ispatlar.

::: theorem thm:pyt-garfield (Garfield'in ispatı)
$a$ ve $b$ bir dik üçgenin dik kenarları, $c$ de hipotenüsü olsun. @fig:pyt-garfield (a) içindeki yamuğu, üçgenin iki kopyasından ve dik kenarları $c$ olan bir ikizkenar dik üçgenden kurun. Yamuğun alanı hem $\tfrac12 (a + b)^2$ hem de $ab + \tfrac12 c^2$'dir. Bu yüzden $a^2 + b^2 = c^2$.
:::

::: figure fig:pyt-garfield {fig=s16-pyt-garfield width=0.95}
(a) Garfield'in yamuğu $PQVU$. $UPZ$ ve $ZQV$ üçgenleri, dik kenarları $a$ ve $b$ olan dik üçgenin kopyalarıdır; $UZV$ üçgeninin $Z$'de bir dik açısı vardır. (b) Kenarı $a + b$ olan bir karenin içinde üçgenin dört kopyası. (a) içindeki yamuk, bu karenin yarısıdır.
:::

::: proof
Bir doğru üzerinde $P$, $Z$ ve $Q$ noktalarını bu sırayla, $PZ = b$ ve $ZQ = a$ olacak şekilde seçin; böylece $PQ = a + b$ olur. Doğrunun bir tarafında $P$ ve $Q$ noktalarında dikmeler çizin ve bunların üzerinde $PU = a$ ve $QV = b$ olacak şekilde $U$ ve $V$ noktalarını seçin (Aksiyom 2 ve 4).

$UPZ$ üçgeninin dik kenarları $PU = a$ ve $PZ = b$'dir ve aralarındaki açı diktir. KAK eşlik kuralına göre (@def:cgr-axiom-sas) bu üçgen bizim dik üçgenimize eştir, yani $UZ = c$ olur. Aynı biçimde, dik kenarları $ZQ = a$ ve $QV = b$ olan $ZQV$ üçgeninde $ZV = c$ olur. $P \to Q$, $U \to Z$, $Z \to V$ eşlemesiyle bu iki üçgen eştir, bu yüzden $\angle QZV = \angle PUZ$.

$PQ$ doğrusunun bir tarafında $Z$ noktasındaki açılar toplamı doğru açıdır:
$$ \angle PZU + \angle UZV + \angle VZQ = 180^\circ . $$
$UPZ$ dik üçgeninde $\angle PZU + \angle PUZ = 90^\circ$ olur (@cor:pll-angle-facts). $\angle PUZ$ yerine ona eşit olan $\angle VZQ$ açısını koyarsak $\angle PZU + \angle VZQ = 90^\circ$ buluruz, yani $\angle UZV = 90^\circ$.

$PU$ ve $QV$ doğrularının ikisi de $PQ$'ya diktir, bu yüzden paraleldir. Böylece $PQVU$, paralel kenarları $PU = a$ ve $QV = b$, yüksekliği $PQ = a + b$ olan bir yamuktur. Alanı şudur:
$$ \tfrac12 (a + b)(a + b) = \tfrac12 (a^2 + 2ab + b^2) . $$
$ZU$ ve $ZV$ doğru parçaları yamuğu üç üçgene ayırır. İkisinin alanı $\tfrac12 ab$'dir. Üçüncünün dik kenarları $c$ ve $c$'dir ve aralarındaki açı diktir, bu yüzden alanı $\tfrac12 c^2$'dir. Toplam $ab + \tfrac12 c^2$ eder. Alan için bulunan iki ifade eşittir:
$$ \tfrac12 a^2 + ab + \tfrac12 b^2 = ab + \tfrac12 c^2 . $$
$ab$'yi çıkarın ve 2 ile çarpın: $a^2 + b^2 = c^2$.
:::

İspatta $Z$ noktasındaki açı, iç açıların toplamını gerektirir. Bu yüzden bu ispat da paralellik aksiyomunu kullanır. @rem:pyt-parallel her ispatın bunu kullanması gerektiğini söylemişti. Yamuğun alan formülü de paralelkenarın özellikleri yoluyla bu aksiyomu gerektirir.

## Bir karede dört üçgen

Garfield'in şekli, daha eski bir şeklin yarısıdır. @fig:pyt-garfield (b) içindeki gibi, dik üçgenin dört kopyasını kenarı $a + b$ olan bir karenin içine koyun. Büyük karenin her kenarı $a$ ve $b$ parçalarına ayrılır. Yukarıdaki ispatta $Z$ noktası için yapılanı iç şeklin her köşesi için tekrarlarsak dört açısının da dik olduğunu görürüz. Dört kenarı da hipotenüstür, yani şekil kenarı $c$ olan bir karedir. Şimdi alanı iki yolla hesaplayalım:
$$ (a + b)^2 = 4 \cdot \tfrac12 ab + c^2, \quad\text{yani}\quad a^2 + 2ab + b^2 = 2ab + c^2 . $$
Bu, Garfield'in denkleminin 2 ile çarpılmış hâlidir. (b) içindeki kareyi iç karenin bir köşegeni boyunca keserseniz Garfield'in yamuğunun iki kopyasını elde edersiniz.

::: example ex:pyt-rearrange (Dört üçgeni kaydırmak)
Birçok kitap aynı düşünceyi cebir kullanmadan gösterir. Kenarı $a + b$ olan karede önce dört üçgeni @fig:pyt-garfield (b) içindeki gibi yerleştirin: örtülmeyen kısım $c^2$ karesidir. Sonra üçgenleri büyük karenin iki köşesinde $a \times b$ boyutunda iki dikdörtgen oluşturacak şekilde kaydırın: örtülmeyen kısım artık bir $a^2$ karesi ve bir $b^2$ karesidir. Dört üçgen iki konumda da aynı alanı örter, bu yüzden örtülmeyen kısımların alanları eşittir: $c^2 = a^2 + b^2$. @exr:pyt-rearrange ikinci konumu çizmenizi ister.
:::

::: pitfall pit:pyt-picture-proof (Bir resim henüz bir ispat değildir)
@fig:pyt-garfield (b) gibi bir şekil, iç şeklin bir kare olduğunu düşündürür. Bunu ispatlamak için dört açısının dik açı olduğunu göstermeliyiz. @thm:pyt-garfield ispatında bu, $\angle UZV$ ile yapılan adımdı ve iç açıların toplamını kullandı. Yalnızca resmi gösteren bir ispat, düzlemin geometrisini gerektiren tek adımı atlamış olur.
:::

::: check chk:pyt-garfield
1. Dik kenarları 3 ve 4 olan üçgen için Garfield'in yamuğunun alanını iki yolla bulun.
2. @thm:pyt-garfield ispatında $PQVU$ neden bir yamuktur?
3. İspat, Öklid'in ispatının kullanmadığı hangi alan bilgisini kullanır?
:::
