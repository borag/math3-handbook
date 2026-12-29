---
title: "Birinci tür denklemler"
source: content/N24-integral-equations/03-hilbert-schmidt-kernels/07-hske-picard.md
source_hash: "187de3f4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:hske-opening kısmının ikinci sorusuna, yani $g = K f$'den $f$'yi bulmaya geliyoruz. Bilinmeyen $f$'nin yalnızca integralin altında bulunduğu
$$ \int_I k(x, y) \, f(y) \, dy = g(x) \qquad (x \in J) , $$ {#eq:hske-first-kind}
denklemine **birinci tür integral denklemi** (integral equation of the first kind) denir. İkinci tür bir denklemde integralin dışındaki $u$ terimi çözümü yerinde tutar. Burada bu terim yoktur ve bu her şeyi değiştirir. $K$ operatörü fonksiyonları daha pürüzsüz yapar ve $e_n$ yönünü $s_n$ çarpanıyla bastırır. $f$'yi bulmak için bunu geri almamız gerekir.

Tekil değer açılımı bunun ne zaman mümkün olduğunu kesin olarak söyler. Önceki gibi $k \in L^2(J \times I)$'dır ve $s_n$, $e_n$, $\tilde e_n$, @eq:hske-schmidt-operator ifadesindeki gibidir. Bir operatörün çekirdeği (sıfır uzayı) $N(\cdot)$ ile gösterilir.

::: theorem thm:hske-picard (Picard ölçütü) {lean="none: the library has no Schmidt expansion and no criterion of Picard"}
$g \in L^2(J)$ olsun.

1. $\tilde e_n$ fonksiyonları $N(K^*)^\perp$'in bir tam ortonormal sistemidir ve $N(K^*)^\perp$, $K$'nin görüntü kümesinin kapanışıdır. $e_n$ fonksiyonları $N(K)^\perp$'in bir tam ortonormal sistemidir.
2. $K f = g$ denkleminin bir $f \in L^2(I)$ çözümü ancak ve ancak şu koşul sağlanıyorsa vardır:
$$ g \perp N(K^*) \qquad \text{ve} \qquad \sum_n \frac{|\langle \tilde e_n, g \rangle|^2}{s_n^2} < \infty . $$ {#eq:hske-picard}
3. @eq:hske-picard sağlanıyorsa
$$ f^\dagger = \sum_n \frac{\langle \tilde e_n, g \rangle}{s_n} \, e_n $$ {#eq:hske-picard-series}
bir çözümdür. Bütün çözümlerin kümesi $f^\dagger + N(K)$'dir. $f^\dagger$, $N(K)^\perp$ içindeki tek çözümdür ve normu en küçük olan tek çözümdür.
4. $K$'nin sonsuz sayıda tekil değeri olduğunu varsayın. O zaman $K f = g$'nin çözümünün olmadığı $g \perp N(K^*)$'lar vardır. Ayrıca bütün $f \in N(K)^\perp$ için $\lVert f \rVert \le C \lVert K f \rVert$ olan hiçbir $C$ sabiti yoktur.
:::

::: proof
*Madde 1.* @eq:hske-schmidt-operator gereğince $\lVert K f \rVert^2 = \sum s_n^2 |\langle e_n, f \rangle|^2$'dir. Demek ki ancak ve ancak $f$ bütün $e_n$'lere ortogonal ise $K f = 0$'dır. Bu, $N(K)$'nin, $e_n$'lerin kapalı germesinin ortogonal tümleyeni olduğunu söyler. @prop:hilb-perp-perp gereğince bu kapalı germe $N(K)^\perp$'dir. Aynı biçimde $K^* g = \sum s_n \langle \tilde e_n, g \rangle e_n$, $\tilde e_n$'lerin kapalı germesinin $N(K^*)^\perp$ olduğunu gösterir. Her $\tilde e_n = K e_n / s_n$, $K$'nin görüntü kümesindedir ve her $K f$, $\tilde e_n$'lerin kapalı germesindedir. Demek ki bu germe görüntü kümesinin kapanışıdır.

*Madde 2 ve 3.* $K f = g$ olsun. O zaman $g$ görüntü kümesindedir, dolayısıyla $g \perp N(K^*)$'dır. Ayrıca $\langle \tilde e_n, g \rangle = \langle K^* \tilde e_n, f \rangle = s_n \langle e_n, f \rangle$'dir. Demek ki $\sum |\langle \tilde e_n, g \rangle|^2 / s_n^2 = \sum |\langle e_n, f \rangle|^2 \le \lVert f \rVert^2$ sonludur.

Şimdi @eq:hske-picard sağlansın. $f^\dagger$'nin serisi @lem:hilb-series gereğince $L^2(I)$ içinde yakınsar. $g \in N(K^*)^\perp$ olduğundan ve $\tilde e_n$'ler orada tam olduğundan $K f^\dagger = \sum \langle \tilde e_n, g \rangle \tilde e_n = g$'dir. Başka her çözüm, $z \in N(K)$ ile $f = f^\dagger + z$'dir. $f^\dagger \in N(K)^\perp$ olduğundan $\lVert f \rVert^2 = \lVert f^\dagger \rVert^2 + \lVert z \rVert^2$'dir. Demek ki $f^\dagger$, normu en küçük olan tek çözümdür ve $f \in N(K)^\perp$ yalnızca $z = 0$ için doğrudur.

*Madde 4.* $s_n \to 0$ olduğundan $s_{n_j} \le 2^{-j}$ olan $n_1 < n_2 < \cdots$ indisleri vardır. $g = \sum_j s_{n_j} \tilde e_{n_j}$ fonksiyonu $N(K^*)^\perp$'dedir ve @eq:hske-picard ifadesindeki toplamın 1'e eşit sonsuz sayıda terimi vardır. Demek ki çözüm yoktur. $e_n \in N(K)^\perp$ fonksiyonlarının normu 1'dir ve $\lVert K e_n \rVert = s_n \to 0$'dır. Demek ki böyle bir $C$ yoktur.
:::

@eq:hske-picard ifadesindeki iki koşula ya da kısaca ikincisine **Picard ölçütü** (Picard's criterion) denir. Ölçüt, oranların karesi toplanabilir olacak kadar, $g$'nin katsayılarının tekil değerlerden hızlı azalmasını ister. Madde 4, çözümün, var olduğu yerde, veriye sürekli olarak bağlı olmadığını söyler: $g$'nin $\delta \tilde e_n$ hatası varsa çözümün hatası şudur:
$$ \frac{\delta}{s_n} \, e_n . $$ {#eq:hske-amplify}
Bu özelliği taşıyan bir probleme *kötü konulmuş* problem denir. $s_n$ ne kadar küçükse durum o kadar kötüdür. Demek ki bölümün ilk parçasında en iyi olan çekirdekler şimdi en kötüleridir.

::: example ex:hske-differentiation (Türev alma)
$V f = g$ denklemi, yani $[0, 1]$ üzerinde $\int_0^x f(y) \, dy = g(x)$, $g(0) = 0$ ve $f = g'$ der. Demek ki onu çözmek türev almaktır. Burada $\omega_n = (n - \frac12) \pi$ ile $s_n = \frac{1}{\omega_n}$ ve $\tilde e_n = \sqrt2 \sin \omega_n x$'tir. $g$'deki $\delta \sqrt2 \sin \omega_n x$ hatası, $f$'de $\delta \omega_n \sqrt2 \cos \omega_n x$ olur. $\delta = 0.001$ ve $n = 100$ için bunun normu $0.001 \cdot 99.5 \pi = 0.3126$'dır.

@exr:hske-picard-volterra, $V$ için Picard ölçütünün ancak ve ancak $g$, $g(0) = 0$ ve $g' \in L^2[0, 1]$ olan mutlak sürekli bir fonksiyon ise sağlandığını gösterir. $V$'nin tekil değerleri yalnızca $\frac1n$ gibi azalır. Bu denklem yalnızca hafif kötü konulmuştur.
:::

Gauss çekirdeği için aynı etki çok daha güçlüdür.

::: example ex:hske-gaussian-data ($5 \cdot 10^{-7}$ hatayla Gauss çekirdeği)
$G$, $[0, 1]$ üzerinde çekirdeği $e^{-(x - y)^2}$ olan operatör, $f(y) = y$ ve $g = G f$ olsun. $g$'yi 30 düğümlü bir Gauss kuralıyla hesaplar ve her düğümde $-10^{-6}$ ile $10^{-6}$ arasında rastgele bir hata ekleriz. Bu hatanın normu $\delta = 4.8 \cdot 10^{-7}$'dir. Sonra @eq:hske-picard-series serisinin ilk $m$ terimini bir kez kesin veri, bir kez de hatalı veri için alırız. $g_m = \langle \tilde e_m, g \rangle$ sayıları katsayılardır.

| $m$ | $s_m$ | $\lvert g_m \rvert$, kesin veri | $\lvert g_m \rvert$, hatalı veri | $m$ terimden sonra $f$'nin hatası, kesin veri | $m$ terimden sonra $f$'nin hatası, hatalı veri |
| --- | --- | --- | --- | --- | --- |
| 1 | $0.865$ | $0.432$ | $0.432$ | $0.290$ | $0.290$ |
| 2 | $0.126$ | $0.0364$ | $0.0364$ | $0.0356$ | $0.0356$ |
| 3 | $8.56 \cdot 10^{-3}$ | $2.66 \cdot 10^{-4}$ | $2.66 \cdot 10^{-4}$ | $0.0173$ | $0.0173$ |
| 4 | $3.69 \cdot 10^{-4}$ | $6.37 \cdot 10^{-6}$ | $6.36 \cdot 10^{-6}$ | $0.00115$ | $0.00115$ |
| 5 | $1.17 \cdot 10^{-5}$ | $1.2 \cdot 10^{-8}$ | $1.19 \cdot 10^{-7}$ | $0.00054$ | $0.0092$ |
| 6 | $2.97 \cdot 10^{-7}$ | $1.6 \cdot 10^{-10}$ | $1.39 \cdot 10^{-7}$ | $0.000024$ | $0.47$ |
| 7 | $6.23 \cdot 10^{-9}$ | $1.3 \cdot 10^{-13}$ | $6.5 \cdot 10^{-8}$ | $0.000011$ | $10.5$ |
| 8 | $1.12 \cdot 10^{-10}$ | $1.3 \cdot 10^{-15}$ | $7.2 \cdot 10^{-9}$ | $0.0000004$ | $65.3$ |

Kesin katsayılar, ölçütün söylediği gibi, $s_m$'den hızlı azalır. Hataların katsayıları $s_m$ ile birlikte azalmaz: @fig:hske-picard içindeki gibi, çoğu $10^{-7}$'ye yakındır. $m = 5$'ten başlayarak veride çoğunlukla hata vardır. Dört terimle sonuç iyidir, beş terimle hâlâ kullanışlıdır, altıncı terimden başlayarak ise değersizdir.
:::

::: figure fig:hske-picard {fig=n24-hske-picard width=0.8}
$e^{-(x-y)^2}$ çekirdeğinin $s_n$ tekil değerleri (çizgi) ve @ex:hske-gaussian-data içindeki kesin veri ile hatalı veri için $|\langle \tilde e_n, g \rangle|$ katsayıları. Ölçek logaritmiktir. Hatalı verinin katsayılarının azalması $10^{-7}$ yakınında durur ve katsayılar $s_n$'lerin çizgisinin üstüne çıkar.
:::

::: pitfall pit:hske-residual (Küçük bir artık hiçbir şey ispatlamaz)
@ex:hske-gaussian-data örneğinde $f_8$, hatalı veri için ilk 8 terimin toplamı olsun. Bu veriye göre $\lVert G f_8 - g \rVert$ artığı $3.9 \cdot 10^{-7}$'dir, yani hataların büyüklüğünden küçüktür. Ama $\lVert f_8 - f \rVert = 65.3$'tür. Birinci tür bir denklemde bir fonksiyon veriye iyi uyup çözümden uzak olabilir. Bir programı test etmek için, bilinen bir $f$'den gelen veriyi kullanın ve sonucu $f$ ile karşılaştırın.
:::

::: check chk:hske-picard
1. $K$'nin çekirdeği $[0, 1]^2$ üzerinde $xy$ olsun. $K f = g$'nin hangi $g$'ler için çözümü vardır ve $f^\dagger$ nedir?
2. Bir operatör için $s_n = 2^{-n}$'dir. Verinin, normu $10^{-3}$ olan bir hatası var. @eq:hske-picard-series serisinin ilk 5 teriminin hatası bu yüzden ne kadar büyük olabilir?
3. $K$'nin yalnızca sonlu sayıda tekil değeri olduğunu varsayın. O zaman @thm:hske-picard teoreminin 4. maddesindeki hangi ifade yanlıştır?
:::
