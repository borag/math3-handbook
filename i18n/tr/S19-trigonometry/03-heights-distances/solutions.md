---
title: Çözümler
source: content/S19-trigonometry/03-heights-distances/solutions.md
source_hash: "d81f76c2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hgt-elevation
1. Bayrak direğinin yüksekliği $40 \tan 27^\circ + 1.5 \approx 20.38 + 1.5 = 21.88$ m'dir.
2. Uçağın havalimanından görülen yükselme açısı da $8^\circ$'dir (@prop:hgt-equal). Bu yüzden uzaklık $\frac{1200}{\tan 8^\circ} \approx 8538$ m'dir.
3. Gölgenin uzunluğu $\frac{3}{\tan 45^\circ} = 3$ m'dir, yani direk kadar uzundur.
:::

::: answer chk:hgt-two-angles
1. @eq:hgt-two-angles ile $h = \frac{50 \tan 20^\circ \tan 35^\circ}{\tan 35^\circ - \tan 20^\circ} \approx 37.90$ m bulunur.
2. $AFP$ üçgeninde $AF = \frac{h}{\tan \alpha}$'dır. @eq:hgt-two-angles ile birlikte bu, $AF = \frac{d \tan \beta}{\tan \beta - \tan \alpha}$ olur.
3. Uzaklığa $x$, sütunun yüksekliğine $c$ deyin. O zaman $c = x \tan 45^\circ = x$ ve $c + 3 = x \tan 50^\circ$ olur. Çıkarın: $3 = x(\tan 50^\circ - \tan 45^\circ)$, yani $x = \frac{3}{\tan 50^\circ - 1} \approx 15.65$ m.
:::

::: answer chk:hgt-bearings
1. Kuzeydoğu $045^\circ$, güneydoğu $135^\circ$ ve güneybatı $225^\circ$'dir.
2. @prop:hgt-back ile $215^\circ - 180^\circ = 035^\circ$ bulunur.
3. Güney doğrusuyla yaptığı dar açı $250^\circ - 180^\circ = 70^\circ$'dir. Uçak, başlangıç noktasının $300 \sin 70^\circ \approx 281.9$ km batısında ve $300 \cos 70^\circ \approx 102.6$ km güneyindedir.
:::

::: answer chk:hgt-space
1. $AFB$ üçgeninde dik açı $F$'dedir, bu yüzden $AB$'nin orta noktası $N$, $A$, $B$ ve $F$'ye aynı uzaklıktadır. Yani $FN = \frac{AB}{2} \approx 47.21$ m'dir. $\gamma$ yükselme açısı için $\tan \gamma = \frac{39.06}{47.21}$ olur, yani $\gamma \approx 39.61^\circ$.
2. Köşegen, tabanın bir köşesinden üst yüzün karşı köşesine gider. Tabandaki ayağı, tabanın karşı köşesidir ve uzaklık $\sqrt2$'dir. Bu yüzden $\tan \theta = \frac{1}{\sqrt2}$ ve $\theta \approx 35.26^\circ$.
3. $h = 0.1$ km için uzaklık yaklaşık $\sqrt{2 \cdot 6371 \cdot 0.1} \approx 35.70$ km'dir.
:::

## Alıştırmalar

::: solution exr:hgt-lighthouse
Tepenin gemiden görülen yükselme açısı $7^\circ$'dir (@prop:hgt-equal). Uzaklık $\frac{45}{\tan 7^\circ} \approx 366.5$ m'dir.
:::

::: solution exr:hgt-shadow
$\tan \alpha = \frac{4}{6.5}$, yani $\alpha \approx 31.61^\circ$.
:::

::: solution exr:hgt-building
Göz hizasının yukarısındaki kısım $60 \tan 35^\circ \approx 42.01$ m'dir. Binanın yüksekliği yaklaşık $42.01 + 1.5 = 43.51$ m'dir.
:::

::: solution exr:hgt-exact
Yükseklik $30 \tan 60^\circ = 30\sqrt3 \approx 51.96$ m'dir. Yükselme açısı $30^\circ$ olduğunda uzaklık $\frac{30\sqrt3}{\tan 30^\circ} = \frac{30\sqrt3}{\sqrt3 / 3} = 90$ m'dir.
:::

::: solution exr:hgt-bearing-names
(a) Batı $270^\circ$, kuzeybatı $315^\circ$'dir.

(b) $047^\circ + 180^\circ = 227^\circ$.

(c) $312^\circ - 180^\circ = 132^\circ$.
:::

::: solution exr:hgt-components
Güney doğrusuyla yaptığı dar açı $180^\circ - 125^\circ = 55^\circ$'dir. Tekne, başlangıç noktasının $20 \sin 55^\circ \approx 16.38$ km doğusunda ve $20 \cos 55^\circ \approx 11.47$ km güneyindedir.
:::

::: solution exr:hgt-two-buildings
Yüksek binanın dibinin alçalma açısı $35^\circ$'dir ve birinci binanın tepesi yerden 40 m yüksektedir. Bu yüzden uzaklık $d = \frac{40}{\tan 35^\circ} \approx 57.13$ m'dir. Yüksek binanın tepesi, birinci tepenin $d \tan 25^\circ \approx 26.64$ m yukarısındadır. Yani yüksekliği yaklaşık $40 + 26.64 = 66.64$ m'dir.
:::

::: solution exr:hgt-approach
$d = 400$, $\alpha = 12^\circ$ ve $\beta = 18^\circ$ için @eq:hgt-two-angles ile şunu buluruz:
$$ h = \frac{400 \tan 12^\circ \tan 18^\circ}{\tan 18^\circ - \tan 12^\circ} \approx 245.9 \text{ m} . $$
:::

::: solution exr:hgt-balloon
Yüksekliğe $h$, balonun altındaki $AB$ üzerindeki noktaya $F$ deyin. O zaman $AF = \frac{h}{\tan 40^\circ}$ ve $FB = \frac{h}{\tan 55^\circ}$ olur. Toplamları 1000 m'dir, yani şunu buluruz:
$$ h = \frac{1000}{\frac{1}{\tan 40^\circ} + \frac{1}{\tan 55^\circ}} \approx 528.6 \text{ m} . $$
:::

::: solution exr:hgt-ship-two
Uçurumun eteğinden ilk uzaklık $\frac{60}{\tan 10^\circ} \approx 340.28$ m, ikinci uzaklık $\frac{60}{\tan 20^\circ} \approx 164.85$ m'dir. Tekne yaklaşık $340.28 - 164.85 = 175.4$ m yol almıştır.
:::

::: solution exr:hgt-return
Yön açıları $90^\circ$ farklıdır, yani rota dik açıyla döner. Uzaklık $\sqrt{250^2 + 180^2} \approx 308.1$ km'dir. Başlangıçta, ilk rota ile bitiş noktasına giden doğru arasındaki açı için $\tan \varphi = \frac{180}{250}$ olur, yani $\varphi \approx 35.75^\circ$. Bitiş noktasının başlangıçtan yön açısı yaklaşık $040^\circ + 35.75^\circ = 075.75^\circ$'dir. Geri dönmek için uçak $255.75^\circ$, yani yaklaşık $256^\circ$ yön açısıyla uçar.
:::

::: solution exr:hgt-walk
İlk kısım $5 \sin 70^\circ \approx 4.698$ km doğuya ve $5 \cos 70^\circ \approx 1.710$ km kuzeye gider. İkinci kısmın güney doğrusuyla yaptığı dar açı $20^\circ$'dir. Bu kısım $3 \sin 20^\circ \approx 1.026$ km batıya ve $3 \cos 20^\circ \approx 2.819$ km güneye gider. Toplamda yürüyüşçü, başlangıç noktasının $4.698 - 1.026 = 3.672$ km doğusunda ve $2.819 - 1.710 = 1.109$ km güneyindedir. Uzaklık $\sqrt{3.672^2 + 1.109^2} \approx 3.84$ km'dir. Güney doğrusuyla yaptığı açı için $\tan \varphi = \frac{3.672}{1.109}$ olur, yani $\varphi \approx 73.20^\circ$ ve yön açısı $180^\circ - 73.20^\circ \approx 106.8^\circ$'dir.
:::

::: solution exr:hgt-room
Zeminin köşegeni $\sqrt{5^2 + 4^2} = \sqrt{41} \approx 6.403$ m'dir. İp, bu köşegen ve odanın bir düşey ayrıtı bir dik üçgen oluşturur. Bu yüzden ipin uzunluğu $\sqrt{41 + 9} = \sqrt{50} \approx 7.07$ m'dir. Zeminle yaptığı $\theta$ açısı için $\tan \theta = \frac{3}{\sqrt{41}}$ olur, yani $\theta \approx 25.10^\circ$.
:::

::: solution exr:hgt-window
Pencereden kuleye olan uzaklığa $d$ deyin. Kulenin dibi pencerenin $a$ aşağısındadır, yani $\tan \beta = \frac{a}{d}$ ve $d = \frac{a}{\tan \beta}$. Tepe, pencerenin $d \tan \alpha$ yukarısındadır. Bu yüzden yükseklik şudur:
$$ a + d \tan \alpha = a + \frac{a \tan \alpha}{\tan \beta} = a \, \frac{\tan \beta + \tan \alpha}{\tan \beta} . $$
:::

::: hint exr:hgt-slope
Ağacın dibinin kişiden yatay olarak ne kadar uzakta ve kişinin ne kadar yukarısında olduğunu bulun. Sonra yatay uzaklığı ve $35^\circ$'lik açıyı kullanın.
:::

::: solution exr:hgt-slope
Ağacın dibi kişiden yatay olarak $30 \cos 10^\circ \approx 29.54$ m uzaktadır ve $30 \sin 10^\circ \approx 5.21$ m daha yüksektedir. Ağacın tepesi kişinin $29.54 \tan 35^\circ \approx 20.69$ m yukarısındadır. Yani ağacın boyu yaklaşık $20.69 - 5.21 = 15.48$ m'dir.
:::

::: hint exr:hgt-south-west
Kulenin ayağına $F$ deyin. $FA$ ve $FB$'yi $h$ ile bulun ve güney ile batı arasındaki $F$'deki dik açıyı kullanın.
:::

::: solution exr:hgt-south-west
(a) @ex:hgt-tower-space içindeki gibi $FA = \frac{h}{\tan \alpha}$ ve $FB = \frac{h}{\tan \beta}$'dır. Güney ve batı, $F$'de bir dik açı oluşturur, bu yüzden şu eşitlik geçerlidir:
$$ d^2 = FA^2 + FB^2 = h^2 \left( \frac{1}{\tan^2 \alpha} + \frac{1}{\tan^2 \beta} \right) . $$
Parantezin değerine bölün ve karekökünü alın.

(b) $\frac{1}{\tan^2 30^\circ} = 3$ ve $\frac{1}{\tan^2 45^\circ} = 1$. Bu yüzden $h = \frac{100}{\sqrt4} = 50$ m.
:::

::: hint exr:hgt-pass
$STL$ üçgeninin açılarını bulun; burada $L$ deniz feneridir. $T$'deki dış açıyı kullanın.
:::

::: solution exr:hgt-pass
$L$ deniz feneri olsun. $TSL$ açısı $30^\circ$'dir. $STL$ üçgeninin $T$'deki dış açısı $60^\circ$'dir, bu yüzden @cor:pll-exterior-angle ile $\angle SLT = 60^\circ - 30^\circ = 30^\circ$ olur. Yani üçgen ikizkenardır ve $TL = TS = 10$ km'dir. Gemi fenere en yakın olduğunda, fenere giden doğru rotaya diktir. Bu uzaklık $TL \sin 60^\circ = 10 \cdot \frac{\sqrt3}{2} = 5\sqrt3 \approx 8.66$ km'dir.
:::

::: hint exr:hgt-two-lights
Doğru, iki deniz fenerinin arasındaki bir $H$ noktasında yeryüzüne değer. Doğrunun her parçası, bir tepeden ufka olan uzaklıktır.
:::

::: solution exr:hgt-two-lights
Tepeden tepeye giden doğru yeryüzüne $H$ noktasında değer. Birinci tepeden $H$ ufuktur ve uzaklık $\sqrt{2 \cdot 6371 \cdot 0.04} \approx 22.58$ km'dir. İkinci tepeden uzaklık $\sqrt{2 \cdot 6371 \cdot 0.06} \approx 27.65$ km'dir. Bu yüzden ışık yaklaşık $22.58 + 27.65 = 50.23$ km öteye ulaşır. Yeryüzündeki yaylar bu uzunluklara hemen hemen eşittir, bu yüzden bu aynı zamanda deniz fenerleri arasındaki uzaklıktır.
:::

::: hint exr:hgt-best-angle
Her değişimi, kendi grubunun orta değeriyle karşılaştırın.
:::

::: solution exr:hgt-best-angle
(a) $9^\circ$, $10^\circ$ ve $11^\circ$ için: 7.92 m, 8.82 m ve 9.72 m. $44^\circ$, $45^\circ$ ve $46^\circ$ için: 48.28 m, 50.00 m ve 51.78 m. $79^\circ$, $80^\circ$ ve $81^\circ$ için: 257.2 m, 283.6 m ve 315.7 m.

(b) $10^\circ$ civarında yükseklik her derecede yaklaşık $\%10$ değişir. $45^\circ$ civarında yaklaşık $\%3.5$ değişir. $80^\circ$ civarında yine yaklaşık $\%10$ değişir ve yukarı doğru değişim aşağı doğru değişimden büyüktür. Bu yüzden en iyi yer, yükselme açısının $45^\circ$ civarında olduğu yerdir; yani uzaklığın yaklaşık yüksekliğe eşit olduğu yerdir.
:::

::: hint exr:hgt-statue
Heykelin tepesi $T$ ve ayağı $B$ noktalarından geçen çember yere $X_0$ noktasında değsin. @prop:cir-tangent-secant ile $FX_0$'ı bulun; burada $F$ sütunun ayağıdır. Yerdeki başka bir $X$ noktası için $\angle BXT$'yi bir çevre açıyla karşılaştırın.
:::

::: solution exr:hgt-statue
$F$ sütunun ayağı, $B$ heykelin ayağı ve $T$ heykelin tepesi olsun; yani $FB = 6$ ve $FT = 9$. $B$ ve $T$'den geçen bir çember, kişinin tarafında yere $X_0$ noktasında değsin. @prop:cir-tangent-secant ile $FX_0^2 = FB \cdot FT = 54$ olur. Yani $FX_0 = \sqrt{54} = 3\sqrt6 \approx 7.35$ m.

Yerin bu tarafındaki başka bir $X \ne X_0$ noktası alın. Yer çembere yalnızca $X_0$'da değer, bu yüzden $X$ çemberin dışındadır. $XT$ doğru parçası çemberin içinden geçer, bu yüzden çemberi $X$ ile $T$ arasındaki bir $Y$ noktasında yeniden keser. @cor:cir-same-arc ile $\angle BYT = \angle BX_0T$ olur. $BYT$ açısı, $BXY$ üçgeninin bir dış açısıdır, bu yüzden $\angle BXY = \angle BXT$'den büyüktür (@thm:pll-exterior-inequality). Yani $\angle BXT < \angle BX_0T$ ve heykel en büyük $3\sqrt6 \approx 7.35$ m uzaklıktan görünür. Orada $T$ ve $B$'nin yükselme açılarının tanjantları $\frac{9}{\sqrt{54}}$ ve $\frac{6}{\sqrt{54}}$'dır. Açılar yaklaşık $50.77^\circ$ ve $39.23^\circ$'dir, bu yüzden heykel $11.54^\circ$'lik bir açıyı doldurur.
:::
