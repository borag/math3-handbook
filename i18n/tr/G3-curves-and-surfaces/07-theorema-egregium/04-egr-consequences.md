---
title: Teoremin neyi yasakladığı ve neye izin verdiği
source: content/G3-curves-and-surfaces/07-theorema-egregium/04-egr-consequences.md
source_hash: "ec6051a6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yerel izometri $K$'yi korur. Bu yüzden karşılıklı noktalarında eğrilikleri farklı olan iki yüzey birbirine bükülemez ve düz bir tabaka yalnızca $K = 0$ olan biçimleri alabilir. Bu kısım bu sonuçları haritalar, kâğıt ve pizza için çıkarır. Ayrıca karşıtın geçerli olmadığını gösterir: eğriliklerin eşit olması iki yüzeyi izometrik yapmaz.

## Hiçbir harita uzunlukları korumaz

::: proposition prop:egr-no-map (Dünya'nın hiçbir haritası uzunlukları korumaz)
Bir kürenin hiçbir açık kümesi düzlemin bir açık kümesine yerel olarak izometrik değildir. Bu yüzden kürenin bir açık kümesinin düzleme giden her $\boldsymbol{\varphi}$ haritası için, $\boldsymbol{\varphi}$'nin bir teğet vektörün uzunluğunu değiştirdiği bir nokta vardır.
:::

::: proof
Yarıçapı $r$ olan kürenin her noktasında $K = 1/r^2$ olur ve düzlemde $K = 0$ olur. Yerel bir izometri, @thm:egr-theorema-egregium gereğince $K$'yi korurdu. $\boldsymbol{\varphi}$ her noktada her teğet vektörün uzunluğunu korusaydı, kutuplama özdeşliği gereğince yerel bir izometri olurdu.
:::

@prop:ffm-tissot önermesinin diliyle, kürenin bir haritasında, bir açık kümenin her noktasında $\sigma_1 = \sigma_2 = 1$ olamaz. $\sigma_1 = \sigma_2$ olabilir, o zaman harita konformdur. $\sigma_1\sigma_2 = 1$ de olabilir, o zaman alanları korur. Ayrıca bir eğri ailesi boyunca uzunlukları da koruyabilir. @fig:egr-maps içindeki resim, bir kutup kalotunun her türden birer olmak üzere üç haritasını gösterir. Bir yerküre yapımcısı, kâğıt oturmadan önce küreyi dilimlere kesmelidir; portakalı soyarken de böyle yaparız (@fig:egr-orange).

::: figure fig:egr-maps {fig=g3-egr-maps width=1.0}
Birim kürenin $15^\circ$ enleminin üstündeki, merkezi kuzey kutbu olan kalotun üç haritası. Her harita, küre üzerindeki eşit boyutlu küçük çemberleri (beş enlemde çizilmiş) gösterilen elipslere götürür. Solda: stereografik izdüşüm açıları korur ve çemberleri kenara doğru büyür. Ortada: Lambert izdüşümü alanları korur ve elipslerinin alanı aynıdır. Sağda: azimutal eşit uzaklıklı harita meridyenler boyunca uzunlukları korur ve elipsleri paraleller boyunca uzar.
:::

::: figure fig:egr-orange {fig=g3-egr-orange width=1.0}
Solda: sekiz meridyen boyunca kesilmiş ve ekvatorda buluşan dilimlere ayrılmış bir küre. Sağda: dilimler, her dilimin orta meridyeni boyunca ve her paralel boyunca uzunluklar korunacak biçimde düz serilmiş. Yalnızca ekvatorda birbirine değerler ve aralarındaki boşluklar kutuplara doğru büyür. Boşluksuz bir kabuk, uzunlukları koruyan düz bir harita olurdu.
:::

## Düz bir tabakayı bükmek

Düzleme yerel olarak izometrik bir yüzeyin her noktasında $K = 0$ olur. Yani her noktada asli eğriliklerden biri sıfırdır. Silindirler, koniler ve eğrilerin teğet yüzeyleri bu özelliğe sahiptir ve karşıtı da geçerlidir: Bölüm 8, $K = 0$ olan her yüzeyin düzleme yerel olarak izometrik olduğunu ispatlar.

::: example ex:egr-pizza (Bir dilim pizza tutmak)
Bir dilim pizza düzdür ve kaldırdığımızda neredeyse hiç gerilmez. Bu yüzden yalnızca $K = 0$ olan biçimleri alabilir. Kenarından tutulursa boyu boyunca aşağı doğru bükülür ve ucu sarkar. Şimdi kenarı biraz eğin, böylece dilim eni boyunca $k_1 \ne 0$ asli eğriliğiyle bükülsün. $k_1k_2 = K = 0$ olduğundan diğer asli eğrilik $k_2$ sıfırdır ve dilim boyu boyunca bükülemez. @fig:egr-pizza içindeki resim iki biçimi gösterir.
:::

::: figure fig:egr-pizza {fig=g3-egr-pizza width=1.0}
Düz bir dilimin, kenarından tutulan $40^\circ$ açılı bir daire diliminin, iki izometrik bükülmesi. Solda: dilim boyu boyunca bükülür ve ucu sarkar. Sağda: dilim eni boyunca bükülür ve $K = 0$ onu boyu boyunca düz kalmaya zorlar.
:::

## Ortalama eğrilik içsel değildir

Düzlem ile yarıçapı $r$ olan silindir yerel olarak izometriktir (@sec:ffm-isometries). Düzlemde $H = 0$ olur ve silindirde dış normalle $H = -1/(2r)$ olur. Yani $\lvert H \rvert$ yerel bir izometri altında değişir ve $H$, $E$, $F$, $G$ ile bunların türevlerinin bir fonksiyonu değildir. Aynısı $k_1$ ve $k_2$ için de geçerlidir. Şekil operatörünün iki değişmezinden yalnızca determinant içseldir.

## Aynı eğrilik, izometri yok

@thm:egr-theorema-egregium teoreminin karşıtı geçerli değildir. $K$'yi koruyan bir dönüşüm uzunlukları korumak zorunda değildir ve iki yüzey, izometrik olmadan karşılıklı noktalarında aynı eğriliğe sahip olabilir.

::: proposition prop:egr-same-k-not-isometric (Aynı eğrilik, izometri yok)
$S_1$, $\mathbf{x}(u, v) = (u\cos v, u\sin v, \log u)$ haritasıyla $z = \log r$ yüzeyi olsun ve $S_2$, $\mathbf{y}(u, v) = (u\cos v, u\sin v, v)$ haritasıyla helikoit olsun; ikisi de $u > 0$ için. O zaman $K(\mathbf{x}(u, v)) = K(\mathbf{y}(u, v)) = -1/(1 + u^2)^2$ olur. Ama $S_1$'in hiçbir açık kümesi $S_2$'nin bir açık kümesine yerel olarak izometrik değildir.
:::

::: proof
$\mathbf{x}$ için $\mathbf{x}_u = (\cos v, \sin v, 1/u)$ ve $\mathbf{x}_v = (-u\sin v, u\cos v, 0)$ olur, yani $E_1 = 1 + 1/u^2$, $F_1 = 0$, $G_1 = u^2$. $\mathbf{y}$ için $\mathbf{y}_u = (\cos v, \sin v, 0)$ ve $\mathbf{y}_v = (-u\sin v, u\cos v, 1)$ olur, yani $E_2 = 1$, $F_2 = 0$, $G_2 = 1 + u^2$. İki haritada da $\sqrt{EG} = \sqrt{1 + u^2}$, $G_u = 2u$ ve $E_v = 0$ olur. Bu yüzden @eq:egr-orthogonal iki durumda da şunu verir:
$$ K = -\frac{1}{2\sqrt{1 + u^2}} \left( \frac{2u}{\sqrt{1 + u^2}} \right)_u = -\frac{1}{2\sqrt{1 + u^2}} \cdot \frac{2}{(1 + u^2)^{3/2}} = -\frac{1}{(1 + u^2)^2} . $$
Şimdi $\boldsymbol{\varphi}$'nin, bir $V \subseteq S_1$ açık kümesinin $S_2$'ye giden yerel bir izometrisi olduğunu varsayalım. $V$'nin bir noktası yakınında $\boldsymbol{\varphi}(\mathbf{x}(u, v)) = \mathbf{y}(a(u, v), b(u, v))$ yazabiliriz; burada $a > 0$ ve $b$ pürüzsüz fonksiyonlardır. @eq:egr-keeps-k gereğince $(1 + a^2)^{-2} = (1 + u^2)^{-2}$ olur, yani $a(u, v) = u$. O zaman zincir kuralı $d\boldsymbol{\varphi}(\mathbf{x}_u) = \mathbf{y}_u + b_u\,\mathbf{y}_v$ ve $d\boldsymbol{\varphi}(\mathbf{x}_v) = b_v\,\mathbf{y}_v$ verir. $\boldsymbol{\varphi}$ iç çarpımları koruduğundan,
$$ 0 = F_1 = \langle \mathbf{y}_u + b_u\mathbf{y}_v, \ b_v\mathbf{y}_v \rangle = b_u b_v G_2 . $$
Burada $d\boldsymbol{\varphi}(\mathbf{x}_v) \ne \mathbf{0}$ olduğundan $b_v \ne 0$ olur, dolayısıyla $b_u = 0$. O zaman $\lvert d\boldsymbol{\varphi}(\mathbf{x}_u) \rvert^2 = E_2 = 1$ olur, ama $\lvert \mathbf{x}_u \rvert^2 = E_1 = 1 + 1/u^2$. Bu bir çelişkidir.
:::

İspat, $K$'nin seviye eğrilerini kullanır. İki yüzeyde de bunlar $u = c$ eğrileridir ve yerel bir izometri onları birbirine götürmelidir. Onlara dik olan eğriler, onlara dik eğrilere gitmelidir ve bunların uzunlukları iki yüzeyde farklıdır. @fig:egr-same-k içindeki resim iki yüzeyi gösterir.

::: figure fig:egr-same-k {fig=g3-egr-same-k width=1.0}
$0.3 \le u \le 2$ için $z = \log r$ yüzeyi (solda) ve helikoit (sağda), $K = -1/(1 + u^2)^2$ ile renklendirilmiş. Renkler $u = c$ çemberleri boyunca aynıdır. $v = 0$ eğrisinin $u = 0.3$ ile $u = 2$ arasındaki uzunluğu helikoitte $1.7$, soldaki yüzeyde yaklaşık $2.63$'tür.
:::

::: check chk:egr-consequences
1. Bir simit parçası, gerilmeden bir silindir parçasının üzerine bükülebilir mi? @eq:gcv-torus kullanın.
2. Bir yüzeyin bir noktasında $K = 0$ ve $H \ne 0$ ise, orada asli eğrilikleri nedir?
:::
