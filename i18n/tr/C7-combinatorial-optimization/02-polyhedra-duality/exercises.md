---
title: Alıştırmalar
source: content/C7-combinatorial-optimization/02-polyhedra-duality/exercises.md
source_hash: "352da57c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:pldy-path {level=1}
Üç köşeli yol çizgesinin ayrıtları 12 ve 23'tür. Bağımsız kümelerini listeleyin. Sonra bu kümelerin politopu için bir eşitsizlik sistemi verin ve bunu bütün köşeleri hesaplayarak kontrol edin.
:::

::: exercise exr:pldy-route-dual {level=1}
Kısım 1.1'in haritasında şu yollar vardır: AB 5, AC 6, AH 5, BC 5, BE 4, BH 4, CD 5, CF 5, DE 4, DG 4, EH 4, FG 6. A'dan G'ye en kısa rotanın dualinde her kasaba için serbest bir $\pi_v$ sayısı vardır. Dual, uzunluğu $\ell_{uv}$ olan her $uv$ yolu için $\lvert \pi_u - \pi_v \rvert \le \ell_{uv}$ kısıtıyla $\pi_G - \pi_A$'yı maksimize etmektir. Bu çift için zayıf dualiteyi doğrudan ispatlayın. Sonra birbirinin optimal olduğunu ispatlayan $\pi$ sayıları ve bir rota bulun.
:::

::: exercise exr:pldy-prism {level=1}
$\{x \in \mathbb{R}^3 : x_1 \ge 0, \ x_2 \ge 0, \ x_1 + x_2 \le 1, \ 0 \le x_3 \le 1\}$ prizmasının bütün yüzlerini bulun ve onları boyutlarına göre sayın.
:::

::: exercise exr:pldy-triangle-facet {level=1}
$P = \{x \in \mathbb{R}^3 : x \ge 0, \ x_1 + x_2 + x_3 \le 1\}$ olsun. $x_1 + x_2 + x_3 \le 1$, $x_1 + x_2 \le 1$, $x_1 \le 1$, $-x_3 \le 0$ ve $x_1 + 2x_2 \le 3$ geçerli eşitsizliklerinin her biri için, tanımladığı yüzü ve bu yüzün boyutunu bulun. Hangileri fasettir?
:::

::: exercise exr:pldy-intersection {level=2}
Bir $P$ çokyüzlüsünün iki yüzünün kesişiminin $P$'nin bir yüzü olduğunu ispatlayın. Onu tanımlayan bir eşitsizlik verin.
:::

::: exercise exr:pldy-integral-faces {level=2}
Tam sayılı bir çokyüzlünün her yüzünün tam sayılı bir çokyüzlü olduğunu ispatlayın. Tam sayılı olmayan bir çokyüzlünün her faseti de tam sayılı olmayan bir çokyüzlü müdür?
:::

::: exercise exr:pldy-no-corner {level=2}
1. $P$, $x_1 - x_2 \le 1$, $x_2 - x_3 \le 1$ ve $x_3 - x_1 \le 1$ olan $x \in \mathbb{R}^3$'lerin kümesi olsun. $P$'nin köşesi olmadığını gösterin ve minimal yüzlerini bulun. $P$ tam sayılı mıdır?
2. Boş olmayan bir çokyüzlünün ancak ve ancak bir doğru içeriyorsa köşesi olmadığını ispatlayın.
:::

::: exercise exr:pldy-sum {level=2}
$P$ ve $Q$, $\mathbb{R}^n$'de boş olmayan politoplar ve $P + Q = \{p + q : p \in P, \ q \in Q\}$ olsun.

1. $P + Q$'nun bir politop olduğunu ve $P + Q$'nun her köşesinin yalnızca bir yolla, $p$ ve $q$ köşeleriyle, $p + q$ olarak yazılabildiğini ispatlayın.
2. $P = [0, 1]^2$ karesi ve köşeleri $(0, 0)$, $(1, 0)$, $(0, 1)$ olan $Q$ üçgeni için $P + Q$'nun köşelerini bulun.
:::

::: exercise exr:pldy-tdi-equation {level=2}
$Ax \le b$ tümüyle dual tam sayılı olsun. İlk satırı $a_1 x \le b_1$'in yerine $a_1 x = b_1$ denklemi konursa sistemin tümüyle dual tam sayılı kaldığını ispatlayın. İpucu: verilen bir $c$ için, büyük bir $N$ tam sayısıyla $c + N a_1$'e bakın.
:::

::: exercise exr:pldy-not-tdi {level=2}
$-x_1 \le 0$, $-x_2 \le 0$, $x_1 + 3x_2 \le 3$ sisteminin tam sayılı bir çokyüzlü betimlediğini ve tümüyle dual tam sayılı olmadığını gösterin. Çokyüzlü aynı kalacak ve sistem tümüyle dual tam sayılı olacak biçimde bir satır ekleyin.
:::

::: exercise exr:pldy-hilbert {level=2}
$d_1, \dots, d_k$, $\mathbb{R}^n$'de tam sayı vektörleri ve $H$, $\{\sum_i \lambda_i d_i : 0 \le \lambda_i \le 1\}$'in tam sayı noktalarının kümesi olsun.

1. $H$'nin sonlu olduğunu ve $\operatorname{cone}\{d_1, \dots, d_k\}$'nin her tam sayı noktasının, $H$'nin elemanlarının negatif olmayan tam sayı çarpanlarla bir toplamı olduğunu ispatlayın.
2. $(1, 0)$ ve $(1, 3)$ için $H$'yi bulun. $H$'nin hangi elemanları gereklidir?
:::

::: exercise exr:pldy-ellipsoid-volume {level=2}
$0 \le t < 1/2$ için $E_t$; merkezi $t e_1$, $e_1$ yönündeki yarı ekseni $1 - t$ ve $\mathbb{R}^n$'nin ($n \ge 2$) öbür yönlerindeki yarı eksenleri $s = (1 - t)/\sqrt{1 - 2t}$ olan elipsoit olsun. $E_t$'nin $|u| \le 1$, $u_1 \ge 0$ yarım yuvarını içerdiğini gösterin. Hacmi hangi $t$ için en küçüktür?
:::

::: exercise exr:pldy-hermite {level=3}
$A$, $m$ bağımsız satırlı ve $n$ sütunlu tam sayılı bir matris olsun. $AU = (B \mid 0)$ olacak biçimde, tersi de tam sayılı olan tam sayılı bir $U$ matrisi bulunduğunu ispatlayın; burada $B$, $B_{ii} > 0$ ve $j < i$ için $0 \le B_{ij} < B_{ii}$ olan bir $m \times m$ alt üçgensel matristir. Bir algoritma verin. Onu, satırları $(4, 6, 10)$ ve $(3, 5, 9)$ olan matrise uygulayın ve $4x_1 + 6x_2 + 10x_3 = 2$, $3x_1 + 5x_2 + 9x_3 = 4$'ün bütün tam sayılı çözümlerini bulun.
:::

::: exercise exr:pldy-tdi-system {level=3}
Her rasyonel $P$ çokyüzlüsünün, $A$ tam sayılı bir matris olmak üzere, tümüyle dual tam sayılı bir $Ax \le \beta$ sisteminin çözüm kümesi olduğunu ispatlayın. Boş olmayan bir $P$ için $\beta$'nızın ancak ve ancak $P$ tam sayılıysa tam sayılı olduğunu gösterin. @exr:pldy-hilbert ve @prop:pldy-tdi-cones sonuçlarını kullanın.
:::

::: exercise exr:pldy-feasibility {level=3}
Bir algoritma, rasyonel doğrusal eşitsizliklerden oluşan her sistem için bir çözümü olup olmadığını söylüyor, başka hiçbir şey söylemiyor. Onu, rasyonel veriler için $\max \{cx : Ax \le b\}$'nin bir optimal çözümünü bulmakta ya da programın olurlu noktası olmadığını ya da sınırsız olduğunu söylemekte kullanın. $m$ satır ve $n$ bilinmeyen için kaç çağrı gerekir?
:::

::: exercise exr:pldy-polar {level=4 source=grotschellovaszschrijver1988}
$P \subseteq \mathbb{R}^n$, $B(0, r) \subseteq P \subseteq B(0, R)$ olan bir politop olsun; burada $B(0, r)$, merkezi 0 ve yarıçapı $r > 0$ olan yuvardır. Bir yordamın her $c$ satırı için $P$'nin $cx$ değeri en büyük olan bir noktasını bulduğunu varsayın. Kesin aritmetikle, $P$ için yaklaşık bir ayırma yordamı kuruyoruz.

1. $P^\circ$, bütün $x \in P$ için $cx \le 1$ olan $c$ satırlarının kümesi olsun. Dışbükey olduğunu ve $B(0, 1/R) \subseteq P^\circ \subseteq B(0, 1/r)$ olduğunu gösterin.
2. $P^\circ$ için bir çağrı yapan bir ayırma yordamı verin.
3. $0 < |y| \le R$, $0 < \varepsilon < 1$ ve $(1 - \varepsilon) y \notin P$ olsun. $K = \{c \in P^\circ : cy \ge 1\}$'in yarıçapı $\varepsilon/(2R)$ olan bir yuvar içerdiğini gösterin.
4. Elipsoit yöntemini $K$'ye uygulayın. En çok $2n(n+1) \ln \frac{2R}{r\varepsilon}$ adımdan sonra, bütün $x \in P$ için $cx \le 1 \le cy$ olan bir $c$ satırı elde ettiğimizi ya da $(1 - \varepsilon) y \in P$ olduğunu bildiğimizi gösterin.
:::

::: exercise exr:pldy-c5 {level=2 compute=true}
$P$, 5 köşeli döngünün bağımsız kümelerinin politopu olsun. $P$'nin köşelerini ve fasetlerini bulmak için Go paketini kullanın. Hangi faset bir ayrıttan ya da $x \ge 0$'dan gelmez? O olmadan $x_1 + \dots + x_5$'in en büyük değeri nedir?
:::

::: exercise exr:pldy-lean-hull-min {level=2 lean=true}
$S$, gerçek bir vektör uzayında noktalardan oluşan, boş olmayan sonlu bir küme ve $f$ doğrusal bir fonksiyon olsun. Lean ile ifade edin ve ispatlayın: $S$'nin dışbükey örtüsündeki her $x$ için $f(s) \le f(x)$ olan bir $s \in S$ noktası vardır.
:::

## Konuşalım

- *Anlatın.* Bir arkadaşınıza, Kısım 2.1'in üçgeniyle, köşelerin yalnızca bütün olarak seçilebildiği bir soruya bir doğrusal programın neden $3/2$ cevabını verebildiğini açıklayın. Sonra $x_1 + x_2 + x_3 \le 1$ eşitsizliğinin neyi değiştirdiğini açıklayın.
- İki kişi aynı politopu farklı sistemlerle betimliyor. İkisi birden nasıl haklı olabilir? Sistemlerinde hangi satırlar ortak olmak zorundadır?
- Bir politopun bir milyon faseti var ve bir program en iyi köşeyi bir saniyede buluyor. Bunun nasıl olabildiğini bir arkadaşınıza açıklayın.
- Proje: En çok 5 evet-hayır kararı olan, size ait küçük bir problem alın. Olurlu kümeleri listeleyin, politoplarının fasetlerini Go paketiyle hesaplayın ve fasetlerin ikisini sözcüklerle açıklayın.
