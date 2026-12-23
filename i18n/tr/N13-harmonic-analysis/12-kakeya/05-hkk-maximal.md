---
title: "Kakeya maksimal fonksiyonu"
source: content/N13-harmonic-analysis/12-kakeya/05-hkk-maximal.md
source_hash: "92581e92"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tek bir biçimde tüpler

Tek bir $\delta > 0$ soruyu nicel kılar. $e \in S^{n-1}$, $a \in \mathbb{R}^n$ ve $0 < \delta < 1$ için şöyle olsun:
$$ T_\delta^e(a) = \big\{ a + te + v : |t| \le \tfrac12 , \ v \perp e , \ |v| \le \tfrac\delta2 \big\} . $$ {#eq:hkk-tube}
Bu, merkezi $a$, yönü $e$, uzunluğu $1$ ve genişliği $\delta$ olan tüptür. Düzlemde, alanı $\delta$ olan bir dikdörtgendir. $\mathbb{R}^n$'de ölçüsü $c_n \delta^{n-1}$'dir. $e$ ve $-e$ için tüpler aynıdır.

::: definition def:hkk-maximal (Kakeya maksimal fonksiyonu) {lean="none: Mathlib has no maximal function over tubes"}
$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ için **Kakeya maksimal fonksiyonu** (Kakeya maximal function), küre üzerindeki şu fonksiyondur:
$$ K_\delta f(e) = \sup_{a \in \mathbb{R}^n} \frac{1}{|T_\delta^e(a)|} \int_{T_\delta^e(a)} |f(x)| \, dx \qquad (e \in S^{n-1}) . $$ {#eq:hkk-maximal}
:::

Sabit tutulan $a$ için ortalama, $e$'nin sürekli bir fonksiyonudur. Demek ki her $\beta$ için $\{K_\delta f > \beta\}$ açıktır ve $K_\delta f$ bir Borel fonksiyonudur. $E$ her yönde bir birim doğru parçası içeriyorsa ve $E_\delta$ onun kapalı $\frac\delta2$ komşuluğuysa her yerde $K_\delta 1_{E_\delta} = 1$'dir. Demek ki $K_\delta$ için bir sınır, $|E_\delta|$ için bir alt sınır verir.

@exr:hkk-kakeya-l1 iki kolay sınırı içerir: $K_\delta$, $L^\infty$ üzerinde $1$ normuyla sınırlıdır, $L^1$ üzerinde ise yalnızca bir $C\delta^{-(n-1)}$ sabitiyle sınırlıdır.

::: example ex:hkk-disc (Küçük bir disk)
$n = 2$ ve $f$, $0$ çevresindeki $\frac\delta2$ yarıçaplı diskin gösterge fonksiyonu olsun. Her $e$ için $T_\delta^e(0)$ tüpü diski içerir, dolayısıyla $K_\delta f(e) = \frac\pi4 \delta$'dır. $\lVert f \rVert_p = (\frac\pi4 \delta^2)^{1/p}$ olduğundan $\lVert K_\delta f \rVert_{L^p(S^1)} / \lVert f \rVert_p$ oranının mertebesi $\delta^{1 - 2/p}$'dir. $p < 2$ için bu, $\frac1\delta$'nın bir kuvvetidir. $p = 2$ için bir sabittir.
:::

Demek ki $p = 2$, düzlemde bir kuvvetten daha iyi bir sınır umabileceğimiz ilk üstür. Orada sınır, bir logaritmanın bir kuvvetidir.

::: theorem thm:hkk-cordoba (Córdoba) {lean="none: new; Mathlib has no maximal function over tubes"}
Öyle bir $C$ sabiti vardır ki
$$ \lVert K_\delta f \rVert_{L^2(S^1)} \le C \Big( \log \frac1\delta \Big)^{1/2} \lVert f \rVert_{L^2(\mathbb{R}^2)} \qquad \big( f \in L^2(\mathbb{R}^2) , \ 0 < \delta \le \tfrac12 \big) . $$ {#eq:hkk-cordoba}
:::

İspat sınırı tersine çevirir. $f$'nin tüpler üzerindeki ortalamalarının bir toplamı, $f$ ile tüplerin gösterge fonksiyonlarının bir toplamının çarpımının integralidir. Bu toplamın $L^2$ normu yalnızca $|T_j \cap T_k|$ alanlarına bağlıdır ve büyük bir açıyla kesişen iki tüpün ortak yanı azdır (@fig:hkk-tubes).

::: figure fig:hkk-tubes {fig=n13-hkk-tubes width=0.85}
Genişliği $\delta = \frac16$ olan ve $\theta = 40^\circ$ açısıyla kesişen iki tüp. Kesişim, alanı $\delta^2 / \sin\theta = 0.0432$ olan bir paralelkenardır. Sağda, aynı noktadan geçen birçok tüp: orada örtüşme büyüktür, ama yalnızca bu noktanın yakınında.
:::

::: proof
*Sonlu sayıda yön.* $e_1, \dots, e_N$, $S^1$'de $j \ne k$ için $|e_j - e_k| \ge \delta$ olan maksimal bir yön kümesi olsun. O zaman $N \le \frac C\delta$'dır ve her $e \in S^1$'in bir $e_k$'ye uzaklığı $\delta$'dan küçüktür. Böyle bir $e$ ve her $a$ için, $T_\delta^e(a)$'nın $a + te + v$ noktaları $|(te + v) \cdot e_k| \le \frac12 + \frac\delta2 \le 1$'i sağlar. $a + \mathbb{R} e_k$ doğrusuna uzaklıkları en çok $\frac12 \delta + \frac\delta2 = \delta$'dır. Demek ki $T_\delta^e(a)$, $e_k$ yönünde dört tüple örtülür ve $K_\delta f(e) \le 4 K_\delta f(e_k)$'dir. $e$ üzerinden integral alırız:
$$ \int_{S^1} (K_\delta f)^2 \, d\sigma \le C \delta \sum_{k=1}^N K_\delta f(e_k)^2 . $$ {#eq:hkk-discrete}

*Dualite.* Cauchy-Schwarz eşitsizliği gereğince $K_\delta f(e_k) \le \delta^{-1/2} \lVert f \rVert_2 < \infty$'dur. Her $k$ için $e_k$ yönünde, $|f|$'nin $T_k$ üzerindeki $m_k$ ortalaması en az $\frac12 K_\delta f(e_k)$ olacak biçimde bir $T_k$ tüpü seçin. O zaman
$$ \sum_k m_k^2 = \sum_k \frac{m_k}{\delta} \int_{T_k} |f| \, dx \le \frac1\delta \, \lVert f \rVert_2 \, \Big\lVert \sum_k m_k 1_{T_k} \Big\rVert_2 . $$ {#eq:hkk-duality}

*Örtüşmeler.* $\theta_{jk} \in [0, \frac\pi2]$, $e_j$ ve $e_k$ yönlerindeki doğruların arasındaki açı olsun. $T_j \cap T_k$ kümesi, genişliği $\delta$ olan iki şeridin kesişiminin içindedir. Demek ki $|T_j \cap T_k| \le \min(\delta, \delta^2 / \sin\theta_{jk})$'dir ve $\sin\theta \ge \frac{2\theta}{\pi}$'dir. Sabit tutulan $j$ ve her $m \ge 0$ tam sayısı için $\theta_{jk}$'lerin en çok $C$ tanesi $[m\delta, (m+1)\delta)$'dadır. Dolayısıyla
$$ \sum_k |T_j \cap T_k| \le C\delta + C \sum_{1 \le m \le \pi/(2\delta)} \frac{\delta^2}{m\delta} \le C \delta \log \frac1\delta . $$ {#eq:hkk-overlap}
$2 m_j m_k \le m_j^2 + m_k^2$ ile bu şunu verir:
$$ \Big\lVert \sum_k m_k 1_{T_k} \Big\rVert_2^2 = \sum_{j,k} m_j m_k |T_j \cap T_k| \le \sum_j m_j^2 \sum_k |T_j \cap T_k| \le C \delta \log \frac1\delta \sum_j m_j^2 . $$
Bunu @eq:hkk-duality içinde yerine koyun ve $(\sum m_k^2)^{1/2}$ ile bölün. Sonuç $\sum_k m_k^2 \le \frac C\delta \log \frac1\delta \, \lVert f \rVert_2^2$'dir. @eq:hkk-discrete ile teorem elde edilir.
:::

$(\log \frac1\delta)^{1/2}$ mertebesi doğru mertebedir. Disk bunu göstermez, ama bütün küçük ölçeklerde büyük olan bir fonksiyon gösterir (@exr:hkk-lower). Bu mertebe büyümek zorundadır, çünkü Besicovitch kümeleri vardır: sınır sabit olsaydı $|E_\delta|$ alanları $0$'a yakınsayamazdı.

Tüpler için teorem, onların fazla iyi paketlenemeyeceğini söyler. $N \ge \frac{c}{\delta}$ tüpün yönlerinin uzaklıkları en az $\delta$ ise birleşimlerinin alanı en az $c / \log \frac1\delta$'dır (@exr:hkk-tubes). Bir ağacın ince üçgenleri, $\delta$'sı $2^{-k}$ büyüklüğünde olan böyle tüpler içerir. Demek ki üçgenleri nasıl kaydırırsak kaydıralım, bir ağacın alanı en az $\frac ck |T|$'dir ve @exr:hkk-best-ratio alıştırmasının $\frac{2}{k+2}$ sınırının mertebesi en iyisidir.

::: check chk:hkk-maximal
1. Neden $K_\delta f(e) \le \lVert f \rVert_\infty$'dur?
2. Genişliği $\delta$ olan ve dik açıyla kesişen iki tüpün ortak alanı nedir?
3. $E \subset \mathbb{R}^2$ her yönde bir birim doğru parçası içersin. @thm:hkk-cordoba teoreminden $|E_\delta| \ge c / \log \frac1\delta$ sonucunu çıkarın.
4. İspat $n = 2$'yi nerede kullanır?
:::
