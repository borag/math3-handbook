---
title: N değişkenin en büyüğü
source: content/P8-high-dimensional-probability/01-sub-gaussian/08-sgv-maxima.md
source_hash: "b8747a55"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

1000 tedarikçinin her birinin, standart Gauss değişkeni olan bir skoru var. 3'lük bir skor başarı gibi görünür, ama bu türden 1000 bağımsız tedarikçinin en iyisinin skoru ortalama $3.24$'tür. $N$ değişkenin maksimumu ortalama ne kadar büyüktür? Bu soruyu moment üreten fonksiyon yanıtlar ve bağımsızlık gerekmez.

## Maksimumlar ve moment üreten fonksiyon

::: proposition prop:sgv-maximum (Bir maksimumun beklenen değeri) {lean="none: not in Mathlib"}
$X_1, \ldots, X_N$ integrallenebilir değişkenler olsun ve bir $\sigma > 0$ için $\mathbb{E}[e^{\lambda X_i}] \le e^{\sigma^2\lambda^2/2}$ eşitsizliği bütün $\lambda > 0$ ve bütün $i$ değerlerinde sağlansın. O hâlde şu eşitsizlik geçerlidir:
$$ \mathbb{E}\Big[\max_{i \le N} X_i\Big] \le \sigma\sqrt{2\log N} . $$
Varsayım bütün $\lambda \in \mathbb{R}$ için sağlanıyorsa, ayrıca $\mathbb{E}[\max_{i \le N}|X_i|] \le \sigma\sqrt{2\log(2N)}$ olur.
:::

İspat, en büyük üstel ifadeyi hepsinin toplamıyla üstten sınırlar ve logaritma alındıktan sonra kayıp yalnızca $\log N$ kadardır.

::: proof
$Z = \max_i X_i$ ve $\lambda > 0$ olsun. Jensen eşitsizliği ve $e^{\lambda Z} \le \sum_i e^{\lambda X_i}$ şunu verir:
$$ e^{\lambda\,\mathbb{E}[Z]} \le \mathbb{E}[e^{\lambda Z}] \le \sum_{i=1}^N \mathbb{E}[e^{\lambda X_i}] \le N e^{\sigma^2\lambda^2/2} , \qquad \text{dolayısıyla} \qquad \mathbb{E}[Z] \le \frac{\log N}{\lambda} + \frac{\sigma^2\lambda}{2} . $$
$N \ge 2$ için $\lambda = \sqrt{2\log N}/\sigma$ alın. $N = 1$ için $\lambda \to 0$ limitini alın. İkinci iddia, birinci iddianın $2N$ tane $X_1, -X_1, \ldots, X_N, -X_N$ değişkenine uygulanmış hâlidir.
:::

Varsayım, beklenen değeri 0 ve varyansları en çok $\sigma^2$ olan Gauss değişkenleri için sağlanır (@prop:mgf-normal). @thm:sgv-equivalence gereğince, beklenen değeri 0 olan ve $\lVert X_i \rVert_{\psi_2} \le K$ koşulunu sağlayan değişkenler için $\sigma^2 = 2K^2$ ile sağlanır. Birleşim sınırı kuyruğu aynı yolla denetler: $t \ge 0$ için şu geçerlidir:
$$ \mathbb{P}\Big(\max_{i \le N} X_i \ge \sigma\sqrt{2\log N} + t\Big) \le N\exp\Big(-\frac{(\sigma\sqrt{2\log N} + t)^2}{2\sigma^2}\Big) \le e^{-t^2/(2\sigma^2)} . $$ {#eq:sgv-maximum-tail}

Bağımsız Gauss değişkenleri için sabit doğrudur.

::: proposition prop:sgv-gaussian-maximum (Bağımsız Gauss değişkenleri) {lean="none: not in Mathlib"}
$g_1, g_2, \ldots$ bağımsız standart Gauss değişkenleri olsun. O hâlde $\mathbb{E}[\max_{i \le N} g_i]/\sqrt{2\log N}$ oranı, $N \to \infty$ iken 1'e yakınsar.
:::

Üst sınır @prop:sgv-maximum ile verilir. Alt sınır için $0 < \eta < 1$ ve $u = (1 - \eta)\sqrt{2\log N}$ olsun. $g_i$ değişkenlerinden $u$'nun üstünde olanların sayısının beklenen değeri $N\,\mathbb{P}(g \ge u)$ olur. Bu değer, daha küçük çarpanlar farkıyla $N^{1 - (1 - \eta)^2}$ mertebesindedir ve sonsuza ıraksar. Bu durumda bağımsızlık gereğince, hiçbir $g_i$'nin $u$'nun üstünde olmaması olasılığı 0'a yakınsar. Ayrıntılar @exr:sgv-gaussian-max alıştırmasında istenir.

Limite yaklaşma yavaştır. Go fonksiyonu `GaussianMaximum` maksimumun kuyruğunun integralini alır ve @fig:sgv-maxima sonucu çizer.

| $N$ | $10$ | $100$ | $1000$ | $10^4$ | $10^6$ |
| --- | --- | --- | --- | --- | --- |
| $\mathbb{E}[\max_{i \le N} g_i]$ | $1.54$ | $2.51$ | $3.24$ | $3.85$ | $4.86$ |
| $\sqrt{2\log N}$ | $2.15$ | $3.03$ | $3.72$ | $4.29$ | $5.26$ |

::: figure fig:sgv-maxima {fig=p8-sgv-maxima width=0.8}
$N$ bağımsız standart Gauss değişkeninin en büyüğünün beklenen değeri (noktalar) ve $\sqrt{2\log N}$ sınırı (düz çizgi); $N$, logaritmik ölçekte 1 ile $10^6$ arasındadır. Düşey çubuklar, maksimumun dağılımının ortadaki $\%90$'lık kısmını içerir. $N$ büyüdükçe çubuklar kısalır.
:::

## Başka kuyruklar

Bir tanım, her türden kuyruğu birlikte ele alır.

::: definition def:sgv-orlicz (Orlicz normu) {lean="none: Mathlib has no Orlicz norm"}
$\psi : [0, \infty) \to [0, \infty)$ dışbükey ve kesin artan olsun ve $\psi(0) = 0$ olsun. Bir $X$ rastgele değişkeninin **Orlicz normu** (Orlicz norm) şudur:
$$ \lVert X \rVert_\psi = \inf\Big\{ s > 0 : \mathbb{E}\,\psi\Big(\frac{|X|}{s}\Big) \le 1 \Big\} , $$
böyle bir $s$ yoksa değeri $\infty$ olarak alınır.
:::

$p \ge 1$ olmak üzere $\psi(x) = x^p$ için bu, $\lVert X \rVert_{L^p}$ normudur. $\psi_2(x) = e^{x^2} - 1$ ve $\psi_1(x) = e^x - 1$ için sırasıyla alt Gauss normu ve alt üstel normdur. $\psi$ fonksiyonu süreklidir ve sonsuza ıraksar, bu yüzden $[0, \infty)$ üzerinde bir $\psi^{-1}$ tersi vardır.

::: proposition prop:sgv-orlicz-maximum (Maksimumlar ve Orlicz normları) {lean="none: Mathlib has no Orlicz norm"}
$\lVert X \rVert_\psi < \infty$ olan değişkenler bir vektör uzayı oluşturur ve hemen hemen kesin eşit olan değişkenler özdeş sayılırsa $\lVert \cdot \rVert_\psi$ bu uzayda bir normdur. $\lVert X_i \rVert_\psi \le K$ eşitsizliği $i = 1, \ldots, N$ için sağlanıyorsa $\mathbb{E}[\max_{i \le N}|X_i|] \le K\,\psi^{-1}(N)$ olur.
:::

::: proof
@prop:sgv-norm için verilen ispatın 1. maddeye ait kısmı, her dışbükey artan fonksiyon için geçerlidir. $x < 0$ için $\psi(x) = 0$ koyalım. O zaman $\psi$, $\mathbb{R}$ üzerinde dışbükeydir, çünkü artandır ve $\psi(0) = 0$ olur. Dışbükeylik ayrıca $x \ge 1$ için $\psi(x) \ge x\,\psi(1)$ verir. Bu yüzden normu sonlu olan bir değişken integrallenebilirdir ve Jensen eşitsizliği (@prop:lsp-jensen) uygulanabilir. Normu 0 olan yalnızca $X = 0$ değişkenidir: bütün $s > 0$ için $\psi(\mathbb{E}|X|/s) \le 1$ olması, bütün $s > 0$ için $\mathbb{E}|X| \le s\,\psi^{-1}(1)$ verir. Maksimum için $K > 0$ ve $Z = \max_i|X_i|$ olsun. @eq:sgv-attained eşitsizliğindeki gibi $\mathbb{E}\,\psi(|X_i|/K) \le 1$ olur. $\psi$ artan olduğundan $\psi(Z/K) \le \sum_i \psi(|X_i|/K)$ olur ve Jensen eşitsizliği $\psi(\mathbb{E}[Z]/K) \le \mathbb{E}\,\psi(Z/K) \le N$ verir.
:::

Demek ki maksimumun beklenen değeri, sınırlı $p$'inci momentler için en çok $KN^{1/p}$, üstel kuyruklar için en çok $K\log(N + 1)$, alt Gauss kuyruklar için en çok $K\sqrt{\log(N + 1)}$ olur.

::: example ex:sgv-disjoint (Sınıra ulaşılır)
Olasılık uzayını, her birinin olasılığı $\frac{1}{N}$ olan $N$ tane $A_1, \ldots, A_N$ olayına bölün ve $X_i = \psi^{-1}(N)\,\mathbf{1}_{A_i}$ olsun. O zaman $\mathbb{E}\,\psi(X_i) = \frac{1}{N} \cdot N = 1$ olur, dolayısıyla $\lVert X_i \rVert_\psi = 1$ bulunur. Değişkenlerin yalnız bir tanesi 0'dan farklıdır, bu yüzden maksimum her zaman $\psi^{-1}(N)$ olur.
:::

::: check chk:sgv-maxima
1. Beklenen değeri 0 ve varyansı 4 olan 500 Gauss değişkeninin en büyüğünün beklenen değeri için bir üst sınır verin. Kovaryanslarını bilmeniz gerekir mi?
2. $X_1, \ldots, X_N$ değişkenleri $\mathbb{E}[X_i^4] \le 1$ koşulunu sağlasın. $\mathbb{E}[\max_i|X_i|]$ için bir üst sınır verin ve bu sınırı $N = 10^4$ için hesaplayın.
:::
