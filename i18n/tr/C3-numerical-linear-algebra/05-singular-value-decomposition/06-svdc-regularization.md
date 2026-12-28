---
title: Kötü konulmuş problemler ve düzenlileştirme
source: content/C3-numerical-linear-algebra/05-singular-value-decomposition/06-svdc-regularization.md
source_hash: "4b2846ae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:svdc-opening kısmındaki bulanık sinyale dönün. `Problem` fonksiyonu, $(0.2, 0.45)$ aralığında bir kutu ve 0.7'de pürüzsüz bir tümsek içeren $x$ sinyalini alır. @eq:svdc-blur bulanıklaştırma matrisi ve normu $10^{-3} \lVert A x \rVert = 3.98 \cdot 10^{-3}$ olan $e$ gürültüsüyle $b = A x + e$ vektörünü oluşturur.

## Saf çözüm neden işe yaramaz

Matris tekil değildir, bu yüzden $A^{-1} b$ vardır. $A = U \Sigma V^{\mathsf T}$ tekil değer ayrışımında bu çözüm şöyle yazılır:
$$ A^{-1} b = \sum_{i = 1}^{n} \frac{u_i^{\mathsf T} b}{\sigma_i} v_i = x + \sum_{i = 1}^{n} \frac{u_i^{\mathsf T} e}{\sigma_i} v_i . $$ {#eq:svdc-naive}
Gürültünün tercih ettiği bir yön yoktur, bu yüzden $u_i^{\mathsf T} e$ katsayılarının hepsi yaklaşık $\lVert e \rVert / \sqrt{64} = 5.0 \cdot 10^{-4}$ büyüklüğündedir. Bu katsayılar, $10^{-16}$'nın altına düşen $\sigma_i$ değerlerine bölününce $x$'i bastırır. $\lvert u_i^{\mathsf T} b \rvert$ değerlerinin $\sigma_i$ değerlerine karşı çizilmiş grafiği, verinin neyi destekleyebildiğini gösterir (@fig:svdc-picard).

::: figure fig:svdc-picard {fig=c3-svdc-picard width=0.9}
Bulanıklaştırma probleminin Picard grafiği: $\sigma_i$ (siyah çizgi), $\lvert u_i^{\mathsf T} b \rvert$ (renkli noktalar) ve oranları (daireler), logaritmik ölçekte. Kesikli çizgi $\lVert e \rVert / 8 = 5.0 \cdot 10^{-4}$ gürültü düzeyidir. Katsayılar bu düzeye kadar $\sigma_i$'yi izler, sonra bu düzeyin yakınında kalır ve oranlar $10^{12}$'nin ötesine büyür.
:::

Küçük $i$ için $u_i^{\mathsf T} b$ katsayıları $\sigma_i$'den hızlı azalır ve oranlar düşer; en küçük değer $i = 17$'dedir. $\sigma_i$ değerleri gürültü düzeyini $i = 29$'da geçer. Bundan sonra $u_i^{\mathsf T} b$ çoğunlukla gürültüdür; $i > 30$ için ortancası $4.0 \cdot 10^{-4}$'tür ve oranlar $1/\sigma_i$ gibi büyür. Hansen, kesin verinin, ilk kısmın işe yaramasını sağlayan özelliğine bir ad verdi [@hansen1990].

::: definition def:svdc-picard (Ayrık Picard koşulu) {lean="none: an informal definition, since a decay on average above the noise level is not a mathematical condition"}
$A = U \Sigma V^{\mathsf T}$ olsun ve $b_{\mathrm{ex}} = A x_{\mathrm{ex}}$ kesin sağ taraf olsun. $\sigma_i$ gürültü düzeyinin üstünde kaldığı sürece $\lvert u_i^{\mathsf T} b_{\mathrm{ex}} \rvert$ katsayıları ortalamada tekil değerler $\sigma_i$'den hızlı azalıyorsa, veri **ayrık Picard koşulu**nu (discrete Picard condition) sağlar.
:::

Bu koşul altında @eq:svdc-naive toplamının ilk terimleri sinyali, son terimleri gürültüyü taşır. İyi bir yöntem ilk terimleri tutar ve gerisini bastırır.

## Filtreler

Filtrelenmiş bir çözüm şu biçimdedir:
$$ x_\varphi = \sum_{i = 1}^{n} \varphi_i \, \frac{u_i^{\mathsf T} b}{\sigma_i} \, v_i $$ {#eq:svdc-filtered}
Burada $0 \le \varphi_i \le 1$ filtre çarpanlarıdır. $k$ ranklı kesik tekil değer ayrışımında $i \le k$ için $\varphi_i = 1$, ötesinde $\varphi_i = 0$ alınır. Böylece $x_k$, $A$ yerine $A_k$ olan problemin $A_k^{+} b$ çözümüdür. Bulanık sinyal için en iyi rank $k = 23$'tür ve bağıl hata $\lVert x_k - x \rVert / \lVert x \rVert = 0.157$'dir. İkinci filtre pürüzsüzdür.

::: definition def:svdc-tikhonov (Tikhonov düzenlileştirmesi)
$A$ gerçek bir $m \times n$ matris, $b \in \mathbb R^{m}$ ve $\lambda > 0$ olsun. **Tikhonov düzenlileştirmesi**nde (Tikhonov regularization) $x_\lambda$ çözümü şu ifadeyi en küçük yapar:
$$ \lVert A x - b \rVert_2^{2} + \lambda^{2} \lVert x \rVert_2^{2} . $$ {#eq:svdc-tikhonov}
$\lambda$ sayısına düzenlileştirme parametresi denir.
:::

::: lean def:svdc-tikhonov
:::

Tikhonov yöntemi 1963'te integral denklemleri için önermiştir [@tikhonov1963]. İstatistikte aynı yöntem sırt regresyonudur [@hoerl1970].

::: proposition prop:svdc-tikhonov-stacked (En küçük kareler olarak Tikhonov)
$\lambda > 0$ için $x_\lambda$, şu problemin tek en küçük kareler çözümüdür:
$$ \min_x \, \Bigl\lVert \begin{pmatrix} A \\ \lambda I \end{pmatrix} x - \begin{pmatrix} b \\ 0 \end{pmatrix} \Bigr\rVert_2 , $$ {#eq:svdc-stacked}
ve $(A^{\mathsf T} A + \lambda^{2} I) x = A^{\mathsf T} b$ denklemini sağlar.
:::

::: proof
@eq:svdc-stacked içindeki normun karesi $\lVert A x - b \rVert^{2} + \lVert \lambda x \rVert^{2}$'dir ve bu @eq:svdc-tikhonov ifadesidir. Üst üste konmuş matris, $\lambda I$'nın bağımsız sütunlarını içerir. Bu yüzden en küçük kareler çözümü tektir ve normal denklemleri sağlar (@thm:normal-equations). Bu matrisin Gram matrisi $A^{\mathsf T} A + \lambda^{2} I$'dır ve $(b, 0)$ ile çarpımı $A^{\mathsf T} b$'dir.
:::

::: lean prop:svdc-tikhonov-stacked
:::

Dolayısıyla $(m + n) \times n$ boyutlu üst üste konmuş matrisin Householder QR ayrışımı, $A^{\mathsf T} A$'yı oluşturmadan $x_\lambda$'yı hesaplar (@exr:svdc-stacked).

::: theorem thm:svdc-filter (Tikhonov bir filtredir) {lean="none: the statement is written in the coefficients of a full SVD with its singular vectors, and Mathlib has no SVD of a rectangular matrix"}
$A = U \Sigma V^{\mathsf T}$, tekil değerleri $\sigma_1, \dots, \sigma_n$ olan bir tekil değer ayrışımı olsun; $m \ge n$ ve $\lambda > 0$ olsun. O zaman $x_\lambda$, filtre çarpanları şunlar olan @eq:svdc-filtered filtrelenmiş çözümüdür:
$$ \varphi_i = \frac{\sigma_i^{2}}{\sigma_i^{2} + \lambda^{2}} , $$ {#eq:svdc-tik-filter}
Burada $\sigma_i = 0$ olduğunda terim 0'dır. $c_i = u_i^{\mathsf T} b$ olsun ve $b_\perp$, $b$'nin $u_1, \dots, u_n$ vektörlerinin germesi dışında kalan kısmı olsun. O zaman
$$ \lVert x_\lambda \rVert_2^{2} = \sum_{\sigma_i > 0} \Bigl( \frac{\varphi_i c_i}{\sigma_i} \Bigr)^{2} , \qquad \lVert A x_\lambda - b \rVert_2^{2} = \sum_{i = 1}^{n} \bigl( (1 - \varphi_i) c_i \bigr)^{2} + \lVert b_\perp \rVert_2^{2} . $$ {#eq:svdc-lnorms}
:::

::: proof
$x = V y$ yazın. $V$ ortogonal olduğundan $\lVert x \rVert = \lVert y \rVert$ olur ve $U^{\mathsf T}(A x - b)$ vektörünün $i \le n$ için elemanları $\sigma_i y_i - c_i$, ötesinde ise $-U^{\mathsf T} b_\perp$ vektörünün elemanlarıdır. Böylece @eq:svdc-tikhonov ifadesi şuna eşittir:
$$ \sum_{i = 1}^{n} \bigl( (\sigma_i y_i - c_i)^{2} + \lambda^{2} y_i^{2} \bigr) + \lVert b_\perp \rVert^{2} . $$
Her terim yalnızca bir $y_i$'ye bağlıdır ve türevi $2 \sigma_i (\sigma_i y_i - c_i) + 2 \lambda^{2} y_i$, $y_i = \sigma_i c_i / (\sigma_i^{2} + \lambda^{2}) = \varphi_i c_i / \sigma_i$ noktasında sıfır olur. Terim kesin dışbükey bir ikinci dereceden ifadedir, bu yüzden burası onun minimumudur. O zaman $\sigma_i y_i - c_i = -(1 - \varphi_i) c_i$ olur ve bu @eq:svdc-lnorms ifadesini verir.
:::

@fig:svdc-filter içindeki resim iki filtreyi karşılaştırır. Tikhonov, $\sigma_i \gg \lambda$ olan bileşenleri tutar ve $\sigma_i \ll \lambda$ olanları yaklaşık $\sigma_i^{2} / \lambda^{2}$ ile çarpar. O zaman $\varphi_i (u_i^{\mathsf T} e) / \sigma_i$ gürültü terimi yaklaşık $\sigma_i (u_i^{\mathsf T} e) / \lambda^{2}$ olur ve bu küçüktür.

::: figure fig:svdc-filter {fig=c3-svdc-filter width=0.8}
$\lambda = 10^{-3}$ için $\sigma$'nın fonksiyonu olarak filtre çarpanları. $\sigma_i > \lambda$ değerlerini tutan kesik tekil değer ayrışımı basamak biçimindedir (siyah). Tikhonov düzenlileştirmesi pürüzsüz eğridir (vurgulu); $\sigma = \lambda$'da $\tfrac12$'ye eşittir, $\sigma \ge 10 \lambda$ için 0.99'un üstünde, $\sigma \le \lambda / 10$ için 0.01'in altındadır.
:::

## L-eğrisi

$\lambda$ çok küçükse gürültü baskın gelir ve $\lambda = 10^{-6}$'da $\lVert x_\lambda - x \rVert / \lVert x \rVert$ hatası 98'in üstündedir. $\lambda$ çok büyükse sinyal düzleşip kaybolur. $\lambda$ büyüdükçe artık normu büyür ve çözüm normu küçülür (@exr:svdc-lcurve). Logaritmik ölçeklerde birbirine karşı çizilen bu iki norm, biçiminden dolayı **L-eğrisi** (L-curve) adı verilen eğriyi çizer. Hansen, köşeyi, yani eğriliğin en büyük olduğu noktayı parametre olarak önermiştir [@hansen1992].

::: algorithm alg:svdc-tikhonov (L-eğrisiyle Tikhonov düzenlileştirmesi)
1. $A = U \Sigma V^{\mathsf T}$ tekil değer ayrışımını ve $c = U^{\mathsf T} b$ vektörünü hesaplayın
2. $\log \lambda$ ölçeğinde eşit aralıklı $\lambda_1 < \dots < \lambda_N$ ızgarasındaki $\lambda$ değerleri için:
3. | $\varphi_i \leftarrow \sigma_i^{2} / (\sigma_i^{2} + \lambda^{2})$ olsun ve $\rho_j$, $\eta_j$ değerlerini @eq:svdc-lnorms içindeki iki norm olarak hesaplayın
4. $p = \log \rho$ ve $q = \log \eta$ fonksiyonlarının $\log \lambda$'ya göre türevlerini farklarla bulun
5. $j^{*}$, $(p' q'' - p'' q') / (p'^{2} + q'^{2})^{3/2}$ eğriliğinin en büyük olduğu indis olsun
6. $\lambda_{j^{*}}$ ve $x_{\lambda_{j^{*}}} = \sum_i \varphi_i (c_i / \sigma_i) v_i$ değerlerini döndürün
:::

Tekil değer ayrışımından sonra her $\lambda$ için maliyet $O(n)$ floptur, bu yüzden ince bir ızgara ucuzdur. `LCurve` ve `Corner` fonksiyonları 2. satırdan 5. satıra kadar olan adımları yürütür.

@fig:svdc-lcurve içindeki resimde köşe 0.205 bağıl hatasını verir. Izgaradaki en iyi $\lambda$, yani $5.37 \cdot 10^{-3}$, 0.162 verir ve en iyi kesik tekil değer ayrışımı 0.157 verir. Bu ikisi kesin $x$'e ihtiyaç duyar; gerçek bir problemde ise kesin $x$ yoktur. Köşe bir sezgisel yöntemdir ve eğrinin belirgin bir köşesi yoksa başarısız olur.

::: figure fig:svdc-lcurve {fig=c3-svdc-lcurve width=0.85}
$\lambda = 10^{-6 + j/100}$ biçimindeki 601 değer için bulanıklaştırma probleminin L-eğrisi: logaritmik ölçeklerde $\lVert A x_\lambda - b \rVert$ değerine karşı $\lVert x_\lambda \rVert$. Köşe (vurgulu) $\lambda = 9.77 \cdot 10^{-4}$'tedir; artık $3.05 \cdot 10^{-3}$, $\lVert x_\lambda \rVert = 4.46$ ve bağıl hata 0.205'tir. İçi boş daire, hatası en küçük olan $\lambda$'yı işaretler.
:::

::: check chk:svdc-regularization
1. @fig:svdc-picard içindeki $\lvert u_i^{\mathsf T} b \rvert$ katsayıları neden $5 \cdot 10^{-4}$ yakınında düşmeyi bırakır?
2. $\sigma = 3 \lambda$ için Tikhonov çarpanı nedir?
3. Çok sayıda $\lambda$ değeri için hangisi daha ucuzdur: tek bir tekil değer ayrışımı mı, yoksa her $\lambda$ için @eq:svdc-stacked matrisinin QR ayrışımı mı?
:::
