---
title: Dönen teğetler teoremi
source: content/G3-curves-and-surfaces/02-global-plane-curves/03-gpc-turning-tangents.md
source_hash: "297ccc3e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sekiz şekli kendini keser ve indeksi $0$'dır, limaçon da kendini keser ve indeksi $2$'dir. Kendini kesmeyen bir eğri tam bir kez döner. Bu olguya **dönen teğetler teoremi** (theorem of turning tangents) denir. Hopf onu 1935'te kesenler üzerine kısa bir akıl yürütmeyle ispatladı. Bu teorem, Bölüm 10'daki Gauss-Bonnet teoreminin düzlemdeki hâlidir ve Bölüm 9 köşeli eğriler için olan biçimini kullanır.

Uzunluğu $L$ olan ve $L$ periyoduyla uzatılan bir $\boldsymbol{\beta}$ kapalı eğrisi, $\boldsymbol{\beta}(s_1) = \boldsymbol{\beta}(s_2)$ eşitliği yalnızca $s_1 - s_2$, $L$'nin bir katı olduğunda sağlanıyorsa, N2'deki gibi bir [[simple-closed-curve|basit kapalı eğri]]dir. Jordan eğri teoremi (@thm:jordan-curve) gereğince izi bir bölgeyi, yani iç bölgesini sınırlar.

::: theorem thm:gpc-hopf (Dönen teğetler teoremi)
$C^1$ sınıfından basit kapalı regüler bir düzlem eğrisinin dönme indeksi $1$ ya da $-1$'dir.
:::

İspat, eğrinin bütün kesenlerine aynı anda bakar. $\boldsymbol{\beta}$ birim hızlı ve $L$ periyotlu olsun ve
$$ \Delta = \{ (s_1, s_2) : 0 \le s_1 \le s_2 \le L \} $$
kapalı üçgeni olsun. Bu üçgen üzerinde $\boldsymbol{\psi} : \Delta \to S^1$ [kesen dönüşümü]{.idx}nü şöyle tanımlayalım:
$$ \boldsymbol{\psi}(s_1, s_2) = \begin{cases} \mathbf{T}(s_1) & \text{eğer } s_1 = s_2 , \\ -\mathbf{T}(0) & \text{eğer } (s_1, s_2) = (0, L) , \\ \dfrac{\boldsymbol{\beta}(s_2) - \boldsymbol{\beta}(s_1)}{\lVert \boldsymbol{\beta}(s_2) - \boldsymbol{\beta}(s_1) \rVert} & \text{aksi hâlde.} \end{cases} $$ {#eq:gpc-secant}
Üçüncü durumda $0 < s_2 - s_1 < L$ olur. Eğri basit olduğu için payda $0$ değildir.

::: lemma lem:gpc-secant (Sekant dönüşümü süreklidir)
$C^1$ sınıfından basit kapalı regüler bir düzlem eğrisi için $\boldsymbol{\psi}$ dönüşümü $\Delta$ üzerinde süreklidir.
:::

::: proof
Her $s_1, s_2 \in \mathbb{R}$ için şunu tanımlayalım:
$$ \mathbf{m}(s_1, s_2) = \int_0^1 \mathbf{T}\big(s_1 + u(s_2 - s_1)\big)\,du . $$
İntegrand $(s_1, s_2, u)$ değişkenlerinde sürekli olduğundan $\mathbf{m}$ süreklidir. Analizin temel teoremi gereğince $\boldsymbol{\beta}(s_2) - \boldsymbol{\beta}(s_1) = (s_2 - s_1)\,\mathbf{m}(s_1, s_2)$ olur ve $\mathbf{m}(s, s) = \mathbf{T}(s)$'dir.

$\Delta$ kümesinden $(0, L)$ köşesi çıkarılınca, $\mathbf{m}$ vektörü $\mathbf{0}$ değildir: köşegenin dışında eğri basit olduğu için, köşegen üzerinde ise $\mathbf{T}$ birim vektör olduğu için. Orada $\boldsymbol{\psi} = \mathbf{m}/\lVert \mathbf{m} \rVert$ olur ve bu süreklidir. Köşenin yakınında periyodu kullanırız. $(0, L)$'ye yakın ama ona eşit olmayan $(s_1, s_2) \in \Delta$ için $0 < s_1 + L - s_2$ küçüktür ve şu eşitlik geçerlidir:
$$ \boldsymbol{\beta}(s_2) - \boldsymbol{\beta}(s_1) = -\big( \boldsymbol{\beta}(s_1 + L) - \boldsymbol{\beta}(s_2) \big) = -(s_1 + L - s_2)\,\mathbf{m}(s_2, s_1 + L) . $$
Böylece orada $\boldsymbol{\psi} = -\mathbf{m}(s_2, s_1 + L)/\lVert \mathbf{m}(s_2, s_1 + L) \rVert$ olur. $(s_1, s_2) \to (0, L)$ iken bu ifade $-\mathbf{m}(L, L)/1 = -\mathbf{T}(L) = -\mathbf{T}(0)$ değerine, yani köşedeki değere yakınsar.
:::

::: proof (@thm:gpc-hopf ispatı)
$\boldsymbol{\beta}$'nın ikinci koordinatı $y$, bir parametrede en küçük değerini alır (@thm:extreme-value). @thm:gpc-rotation-integer içindeki madde 3 gereğince eğriyi orada başlatabiliriz, böylece her $s$ için $y(s) \ge y(0)$ olur. O zaman $y'(0) = 0$ ve $\mathbf{T}(0) = \pm\mathbf{e}_1$ olur. $\mathbf{T}(0) = -\mathbf{e}_1$ ise eğriyi $y$ eksenine göre yansıtın. Bu, indeksin işaretini değiştirir (@exr:gpc-reflection-sign), eğriyi basit tutar ve en alçak noktayı korur. Böylece $\mathbf{T}(0) = \mathbf{e}_1$ olduğunu varsayabiliriz.

@lem:gpc-secant ve @thm:gpc-lifting gereğince $\boldsymbol{\psi}$ dönüşümünün $\Delta$ üzerinde $\Psi(0, 0) = 0$ olan bir $\Psi$ açı fonksiyonu vardır. Köşegen üzerinde $s \mapsto \Psi(s, s)$, $\mathbf{T}$'nin bir açı fonksiyonudur, dolayısıyla şu eşitlik geçerlidir:
$$ 2\pi n_{\boldsymbol{\beta}} = \Psi(L, L) - \Psi(0, 0) = \big( \Psi(0, L) - \Psi(0, 0) \big) + \big( \Psi(L, L) - \Psi(0, L) \big) . $$
@fig:gpc-secant ile gösterildiği gibi üçgenin diğer iki kenarını izleriz.

$s_1 = 0$ kenarında $\boldsymbol{\psi}(0, s_2)$ vektörü, en alçak nokta olan $\boldsymbol{\beta}(0)$'dan $\boldsymbol{\beta}(s_2)$'ye doğrudur, bu yüzden ikinci koordinatı en az $0$'dır. Yani her $s_2$ için $\sin\Psi(0, s_2) \ge 0$ olur. Sürekli $s_2 \mapsto \Psi(0, s_2)$ fonksiyonu $0$'dan başlar ve sinüsü negatif olan bir değerden geçemez. Bu yüzden ara değer teoremi gereğince $[0, \pi]$ aralığında kalır. $\boldsymbol{\psi}(0, L) = -\mathbf{e}_1$ vektörünün bir açısında biter ve bu açı $\pi$'dir. Böylece $\Psi(0, L) = \pi$ olur.

$s_2 = L$ kenarında $\boldsymbol{\psi}(s_1, L)$ vektörü, $\boldsymbol{\beta}(s_1)$'den $\boldsymbol{\beta}(L) = \boldsymbol{\beta}(0)$ en alçak noktasına doğrudur, bu yüzden ikinci koordinatı en çok $0$'dır. Böylece $s_1 \mapsto \Psi(s_1, L)$ fonksiyonu $\pi$'den başlar, $[\pi, 2\pi]$ aralığında kalır ve $\boldsymbol{\psi}(L, L) = \mathbf{e}_1$ vektörünün bir açısında biter. Bu açı $2\pi$'dir.

Hepsi birlikte $2\pi n_{\boldsymbol{\beta}} = \pi + \pi$ verir, yani $n_{\boldsymbol{\beta}} = 1$ olur. Yansıtmadan önce indeks $1$ ya da $-1$ idi.
:::

::: figure fig:gpc-secant {fig=g3-gpc-secant width=1.0}
Hopf'un ispatı. Solda: en alçak noktası $\boldsymbol{\beta}(0)$'dan başlayan basit bir kapalı eğri ve $\boldsymbol{\beta}(0)$'dan çıkan, hepsi üst yarı düzleme bakan kesenler. Sağda: $\Delta$ üçgeni. Köşegen üzerinde $\boldsymbol{\psi}$ teğettir, sol kenarda açısı $0$'dan $\pi$'ye, üst kenarda $\pi$'den $2\pi$'ye büyür.
:::

İndeksin işareti yönü söyler. Basit bir kapalı eğri, N2'deki pozitif yönlendirilmiş sınır gibi (@thm:green-general) saat yönünün tersine, yani iç bölgesi solunda kalarak dolaşıldığında indeksi $1$ olur. Bunu ispatlamıyoruz. Yalnızca basitlik ve $C^1$ sınıfı kullanıldı. Özellikle ispat Jordan eğri teoremini kullanmaz.

## Köşeli eğriler

Bir çokgenin ya da bir yüzey üzerindeki bir bölgenin sınırında çoğu zaman köşeler vardır. Her köşedeki dönüş hesaba katılırsa teorem bu eğrilere de genişler.

$\boldsymbol{\beta} : [0, L] \to \mathbb{R}^2$, bir $0 = s_0 < s_1 < \dots < s_k = L$ bölüntüsünün her $[s_{i-1}, s_i]$ parçasında regüler ve $C^1$ sınıfından olan basit bir kapalı eğri olsun. $\boldsymbol{\beta}(s_i)$ köşesine eğri, önceki parçanın birim teğeti olan $\mathbf{T}^-_i$ ile gelir ve sonraki parçanın birim teğeti olan $\mathbf{T}^+_i$ ile ayrılır. $s_k = L$ için sonraki parça ilk parçadır. $\mathbf{T}^+_i \ne -\mathbf{T}^-_i$ ise köşedeki [dış açı]{.idx}, $\mathbf{T}^-_i$'nin bir $\alpha$ açısı için $\mathbf{T}^+_i = \mathbf{e}(\alpha + \varepsilon_i)$ olacak biçimdeki $\varepsilon_i \in (-\pi, \pi)$ sayısıdır. Eğri köşede sola dönüyorsa dış açı pozitiftir. $\mathbf{T}^+_i = -\mathbf{T}^-_i$ olan köşe, eğrinin geri döndüğü bir sivri noktadır. @fig:gpc-piecewise üç köşeli bir eğriyi gösteriyor.

::: theorem thm:gpc-hopf-piecewise (Köşeli eğriler için dönen teğetler)
$\boldsymbol{\beta}$, her parçasında regüler ve $C^1$ sınıfından, sivri noktası olmayan basit bir kapalı eğri olsun. $\theta_i$, $\mathbf{T}$'nin $i$-inci parçadaki bir açı fonksiyonu ve $\varepsilon_i$ bu parçanın sonundaki dış açı olsun. O zaman
$$ \sum_{i=1}^{k} \big( \theta_i(s_i) - \theta_i(s_{i-1}) \big) + \sum_{i=1}^{k} \varepsilon_i = \pm 2\pi . $$ {#eq:gpc-hopf-piecewise}
Parçalar $C^2$ sınıfındansa birinci toplam $\int_0^L \kappa_s\,ds$ olur.
:::

Sol taraf, daha önceki nedenle $2\pi$'nin bir katıdır: teğeti $\mathbf{T}(0)$'dan başlayıp bütün parçalardan ve köşelerden geçerek yine $\mathbf{T}(0)$'a kadar izler. Hopf'un ispatı bir değişiklikle işler. $\Delta$'nın köşegeninde kesen dönüşümü her köşede sıçrar, bu yüzden her köşe noktası, $S^1$ üzerinde $\mathbf{T}^-_i$'den $\mathbf{T}^+_i$'ye giden ve açısı $\varepsilon_i$ olan yayla değiştirilir. Hopf köşeleri makalesinde bu biçimde ele alır [@hopf1935, Nr. 4]. Başka bir ispat her köşeyi küçük bir yayla yuvarlar ve @thm:gpc-hopf sonucunu yuvarlanmış eğriye uygular (@exr:gpc-rounded-triangle).

::: example ex:gpc-polygon-angles (Bir çokgenin açıları)
Saat yönünün tersine dolaşılan dışbükey bir çokgen için parçalar sabit $\theta_i$ değerli doğru parçalarıdır, bu yüzden @eq:gpc-hopf-piecewise içindeki birinci toplam $0$'dır ve dış açıların toplamı $2\pi$ olur. Bir köşedeki dış açı, $\pi$ eksi $\alpha_i$ iç açısına eşittir. Böylece $k\pi - \sum \alpha_i = 2\pi$ olur ve dışbükey bir $k$-genin iç açıları toplamı $(k - 2)\pi$'dir. Üçgen için bu $\pi$'dir.
:::

::: figure fig:gpc-piecewise {fig=g3-gpc-piecewise width=0.7}
İki çember yayı ve bir doğru parçasıyla sınırlanan, saat yönünün tersine dolaşılan eğrisel bir üçgen. Her köşede oklar $\mathbf{T}^-_i$ ve $\mathbf{T}^+_i$ vektörlerini verir, yay da $\varepsilon_i$ dış açısını gösterir. Teğetin yaylar boyunca dönüşü ve üç dış açı toplamda $2\pi$ eder.
:::

@eq:gpc-hopf-piecewise içindeki toplam, bir yüzey üzerindeki eğriler için Bölüm 9'da yine karşımıza çıkar. Orada teğetin dönüşü jeodezik eğrilikle ölçülür ve Gauss eğriliği içeren ek bir terim belirir.

::: check chk:gpc-turning-tangents
1. İndeksi $0$ olan sekiz şekli için Hopf'un ispatının hangi adımı bozulur?
2. $C^2$ sınıfından basit bir kapalı eğri için her yerde $\kappa_s > 0$ olsun. Dönme indeksinin $1$ olduğunu gösterin.
3. Saat yönünde dolaşılan bir karenin dış açılarını bulun ve @eq:gpc-hopf-piecewise bağıntısını kontrol edin.
:::
