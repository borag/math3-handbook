---
title: "Temsilci teoremi"
source: content/C5-data-analysis/11-kernel-methods/04-krn-representer.md
source_hash: "f2d5c003"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gauss çekirdeğinin RKHS'sinin boyutu sonsuzdur. Yine de onun içindeki bir uyum, $n$ veri noktası için yalnızca $n$ sayı gerektirir, çünkü bir fonksiyonun veriye ortogonal olan parçası yardımcı olamaz. Buna **temsilci teoremi** (representer theorem) denir.

## Teorem

$k$, $\mathcal{X}$ üzerinde, RKHS'si $\mathcal{H} = \mathcal{H}_k$ olan pozitif tanımlı bir çekirdek ve $x_1, \dots, x_n \in \mathcal{X}$ veri noktaları olsun. Bir uyum, şu ifadeyi minimize eden $f \in \mathcal{H}$'yi seçer:
$$ J(f) = L\big(f(x_1), \dots, f(x_n)\big) + \Omega\big(\lVert f \rVert_{\mathcal{H}}\big) , $$ {#eq:krn-penalized}
burada $L \colon \mathbb{R}^n \to \mathbb{R}$ kaybı, etiketler ya da yanıtlar içerebilen veriye uyumu ölçer; $\Omega$ ise $[0, \infty)$ üzerinde azalmayan bir fonksiyondur.

::: theorem thm:krn-representer (Temsilci teoremi)
$S$, $\mathcal{H}$ içinde $k(\cdot, x_1), \dots, k(\cdot, x_n)$'nin gerdiği uzay olsun.

1. Her $f \in \mathcal{H}$ için, öyle bir $f_S \in S$ vardır ki her $i$ için $f_S(x_i) = f(x_i)$ ve $J(f_S) \le J(f)$ olur. Dolayısıyla $J$'nin bir minimum noktası varsa $f = \sum_{i = 1}^n \alpha_i k(\cdot, x_i)$ biçiminde bir minimum noktası da vardır.
2. $\Omega$ kesin artansa $J$'nin her minimum noktası $S$ içindedir.

İki madde de, kayıp $L(f(x_1) + \beta, \dots, f(x_n) + \beta)$ olduğunda ve minimum $f$ ile bir $\beta \in \mathbb{R}$ sabit terimi üzerinden alındığında da geçerlidir.
:::

::: proof
$S$ alt uzayının boyutu sonludur, dolayısıyla bir ortonormal tabanı vardır ve her $f \in \mathcal{H}$'nin $S$ üzerine bir $f_S$ ortogonal izdüşümü vardır (@def:orthogonal-projection, @prop:orth-projection-formula). $f - f_S$ farkı her $k(\cdot, x_i)$'ye ortogonaldir, dolayısıyla yeniden üretme özelliği gereğince $f(x_i) - f_S(x_i) = \langle f - f_S, k(\cdot, x_i) \rangle_{\mathcal{H}} = 0$ olur. Kayıp terimi $f$ ve $f_S$ için aynıdır. Pisagor teoremi (@prop:orth-pythagoras) gereğince $\lVert f \rVert^2 = \lVert f_S \rVert^2 + \lVert f - f_S \rVert^2 \ge \lVert f_S \rVert^2$ olur, dolayısıyla $\Omega(\lVert f_S \rVert) \le \Omega(\lVert f \rVert)$'dir. Bu, madde 1'i ispatlar. $f \notin S$ ise $\lVert f - f_S \rVert > 0$ ve $\lVert f_S \rVert < \lVert f \rVert$'dir. Kesin artan bir $\Omega$ için bu, $J(f_S) < J(f)$ verir, dolayısıyla $f$ bir minimum noktası değildir. $\beta$ sabit terimi yalnızca kayba girer ve akıl yürütme her sabit $\beta$ için geçerlidir.
:::

::: lean thm:krn-representer
:::

$S$ üzerinde problemin $n$ bilinmeyeni vardır. $f = \sum_i \alpha_i k(\cdot, x_i)$ için yeniden üretme özelliği, verinin $K$ Gram matrisiyle, şunu verir:
$$ f(x_j) = \sum_i \alpha_i k(x_j, x_i) = (K \alpha)_j , \qquad \lVert f \rVert_{\mathcal{H}}^2 = \sum_{i, l} \alpha_i \alpha_l \, k(x_i, x_l) = \alpha^{\mathsf T} K \alpha , $$ {#eq:krn-finite}
Uyum $K$'yi gerektirir, başka hiçbir şeyi gerektirmez.

## Çekirdek ridge regresyonu

Veri, $y_i \in \mathbb{R}$ olan $(x_i, y_i)$ ikilileri olsun. $\lambda > 0$ cezasıyla **çekirdek ridge regresyonu** (kernel ridge regression), $f \in \mathcal{H}$ üzerinde şu ifadeyi minimize eder:
$$ J(f) = \sum_{i = 1}^n \big(y_i - f(x_i)\big)^2 + \lambda \lVert f \rVert_{\mathcal{H}}^2 $$ {#eq:krn-ridge}
Burada $\Omega(t) = \lambda t^2$ kesin artandır.

::: proposition prop:krn-ridge (Kapalı biçimde çekirdek ridge regresyonu)
@eq:krn-ridge probleminin tek bir minimum noktası vardır: $\alpha = (K + \lambda I)^{-1} y$ olmak üzere $\hat f = \sum_{i = 1}^n \alpha_i k(\cdot, x_i)$. Uyum değerleri $K (K + \lambda I)^{-1} y$'dir.
:::

::: proof
$K$ pozitif yarı tanımlı olduğundan $K + \lambda I$ matrisi pozitif tanımlıdır, dolayısıyla tersinirdir. @thm:krn-representer teoreminin 2. maddesi gereğince her minimum noktası $S$ içindedir ve @eq:krn-finite gereğince amaç fonksiyonu $S$ üzerinde $J(\alpha) = \lVert y - K \alpha \rVert^2 + \lambda \alpha^{\mathsf T} K \alpha$'dır. $\alpha^* = (K + \lambda I)^{-1} y$ ve $r \in \mathbb{R}^n$ olsun. Açarak ve $K (y - K \alpha^*) = \lambda K \alpha^*$ eşitliğini kullanarak şunu elde ederiz:
$$ J(\alpha^* + r) = J(\alpha^*) - 2 r^{\mathsf T} K \big(y - (K + \lambda I) \alpha^*\big) + r^{\mathsf T} (K^2 + \lambda K) r = J(\alpha^*) + r^{\mathsf T} (K^2 + \lambda K) r \ge J(\alpha^*) . $$
Demek ki $\hat f$ bir minimum noktasıdır. $r^{\mathsf T} (K^2 + \lambda K) r = 0$ ise $\lVert K r \rVert^2 = 0$ ve $r^{\mathsf T} K r = 0$'dır, dolayısıyla @eq:krn-finite gereğince $\sum_i r_i k(\cdot, x_i)$'nin normu 0'dır ve fonksiyon değişmez. Demek ki $\mathcal{H}$ içindeki minimum noktası tektir. Uyum değerleri $K \alpha^*$'dır.
:::

::: lean prop:krn-ridge
:::

$\mathbb{R}^p$ üzerindeki doğrusal çekirdekle $K = X X^{\mathsf T}$ ve $\hat f(x) = x^{\mathsf T} X^{\mathsf T} (X X^{\mathsf T} + \lambda I)^{-1} y$ olur. @exr:krn-ridge-linear alıştırmasının bir özdeşliği gereğince bu, $x^{\mathsf T} (X^{\mathsf T} X + \lambda I)^{-1} X^{\mathsf T} y$'ye, yani C3'ün Tikhonov düzenlileştirmesi dediği [[ridge-regression|ridge regresyonu]] uyumuna eşittir. Birinci biçim $n$ boyutlu bir sistemi, ikincisi $p$ boyutlu bir sistemi çözer.

Uygulamada modeli $y_i - \bar y$ sapmalarına uydurur ve $\bar y$'yi geri ekleriz; böylece verinin uzağında Gauss uyumu 0'a değil, ortalamaya yakınsar.

::: algorithm alg:krn-ridge (Çekirdek ridge regresyonu)
Girdi: $K$ Gram matrisi, $y$ yanıtları, $\lambda > 0$ cezası.
1. $m \leftarrow \bar y$
2. $L \leftarrow$ $K + \lambda I$'nın Cholesky çarpanı; $K + \lambda I = L L^{\mathsf T}$
3. önce $L z = y - m \mathbf{1}$, sonra $L^{\mathsf T} \alpha = z$ sistemini çözün
4. $\alpha$ ve $m$'yi döndürün; $x$'teki uyum $m + \sum_i \alpha_i k(x, x_i)$'dir
:::

`kernel` paketinin `Ridge` fonksiyonu algoritmayı izler. Çarpan yaklaşık $n^3 / 3$ işleme, matris ise $n^2$ sayıya mal olur. Kesin çekirdek yöntemlerinin başlıca maliyeti budur ve @sec:krn-random-features onu azaltır.

## Beygir gücüne karşı yakıt ekonomisi

Bölüm 2, Auto MPG'nin beygir gücü bilinen 392 otomobilinin galon başına mil değerlerine modeller uydurdu [@quinlan1993]. Artık kareler toplamı bir doğruyla 9385.9, 75, 93 ve 125 beygir gücünde düğümleri olan kübik bir regresyon spline'ıyla 7096.9 oldu (@fig:linm-spline-fit). @fig:krn-ridge içindeki resim, aynı veriye @alg:krn-ridge algoritmasıyla, Gauss çekirdeği, $\lambda = 1$ cezası ve beygir gücü biriminde üç genişlikle yapılan uyumları gösterir. Ortalama $\bar y = 23.446$'dır.

::: figure fig:krn-ridge {fig=c5-krn-ridge width=0.95}
392 otomobil için galon başına milin beygir gücüne karşı Gauss çekirdeğiyle ridge uyumları, $\lambda = 1$ ile. Genişlik 2: eğri otomobilleri yakından izler ve kıvrılır. Genişlik 20 (kesikli çizgi): eğri 46 beygir gücündeki 33.2'den 206 yakınındaki 12.5'e düşer ve 230'da 15.9'a yükselir. Genişlik 100: 35.3'ten 187 yakınındaki 12.9'a inen ve 14.4'te biten yumuşak bir kıvrım.
:::

| genişlik $\sigma$ | artık kareler toplamı | test ortalama karesel hatası |
| --- | --- | --- |
| 2 | 6013.3 | 23.82 |
| 20 | 7057.8 | 20.67 |
| 100 | 7568.3 | 22.23 |

Genişlik küçüldükçe artık kareler toplamı düşer. Genişlikleri adil biçimde değerlendirmek için otomobilleri rastgele (tohum 20261101) uydurma için 294 ve test için 98 otomobile ayırır ve 294 otomobil üzerinde yeniden uydururuz. Test hatası, uyumu Bölüm 2'nin spline'ına benzeyen 20 genişliği için en küçüktür. Bu cildin Bölüm 6'sı böyle parametreleri çapraz doğrulamayla seçer.

Spline'ın kendisi de bir çekirdek yöntemidir. Kimeldorf ve Wahba, $[a, b]$ üzerinde $\sum_i (y_i - f(x_i))^2 + \lambda \int_a^b f''(t)^2 \, dt$ ifadesini minimize eden $f$ fonksiyonunun, düğümleri veride olan bir doğal kübik spline olduğunu gösterdi [@kimeldorf1971]. Ceza, cezalandırılmayan bir doğru farkıyla, bir RKHS'nin normunun karesidir. Böyle bir uyuma düzleştirme spline'ı denir.

::: check chk:krn-representer
1. $n = 1$, $k(x_1, x_1) = 1$ ve $y_1 = 3$ olsun. $\lambda = 1$ ve $\lambda = 2$ için $\hat f(x_1)$ çekirdek ridge uyumunu bulun.
2. $\Omega$ sabit olduğunda @thm:krn-representer neden tek bir minimum noktası vermez?
3. Gauss çekirdeği için $x$ bütün veri noktalarından uzaklaştıkça $m + \sum_i \alpha_i k(x, x_i)$ uyumu neye yakınsar?
:::
