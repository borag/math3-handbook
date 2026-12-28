---
title: Dışbükeylik
source: content/P5-information-theory/02-divergence-information/04-mutu-convexity.md
source_hash: "167caecf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki torbada farklı türden madenî paralar var. $\lambda$ olasılığıyla birinci torbadan, aksi hâlde ikinci torbadan bir para alıyoruz ve hangi torba olduğuna bakmıyoruz. Gerçek parayı, onun hakkındaki bir inanıştan ayırt etmek şimdi daha mı kolaydır, daha mı zordur? Karıştırmak bir şeyi gizler, bu yüzden daha zor olmalıdır.

$p_1, p_2$ dağılımları ve $\lambda \in [0, 1]$ için $\lambda p_1 + (1 - \lambda) p_2$ karışımı yine bir dağılımdır. Örneğin $(p_1, q_1)$, $0.5$ ve $0.9$ paraları olsun, $(p_2, q_2)$ de $0.9$ ve $0.5$ paraları olsun. Her iki ıraksama da pozitiftir: $0.737$ ve $0.531$. $\lambda = \frac12$ için her iki karışım da $0.7$ parasıdır ve ıraksama $0$'dır.

::: theorem thm:mutu-jointly-convex (Iraksama, ikiliye göre dışbükeydir) {lean="none: not in Mathlib in this form"}
$p_1, p_2, q_1, q_2$, $\mathcal{X}$ üzerinde dağılımlar ve $\lambda \in [0, 1]$ olsun. O zaman şu geçerlidir:
$$ D(\lambda p_1 + (1 - \lambda) p_2 \,\Vert\, \lambda q_1 + (1 - \lambda) q_2) \le \lambda D(p_1 \,\Vert\, q_1) + (1 - \lambda) D(p_2 \,\Vert\, q_2) , $$ {#eq:mutu-jointly-convex}
burada $0 \cdot \infty$, $0$'dır. Sağ taraf sonluysa sol taraf da sonludur.
:::

::: proof
$\lambda = 0$ ve $\lambda = 1$ için iki taraf eşittir. $0 < \lambda < 1$ olsun ve $x$'i sabit tutalım. $\lambda p_1(x)$, $(1 - \lambda) p_2(x)$ ve $\lambda q_1(x)$, $(1 - \lambda) q_2(x)$ sayıları için @lem:mutu-log-sum gereğince, sol tarafın $x$ için terimi en çok şu kadardır:
$$ \lambda p_1(x) \log \frac{\lambda p_1(x)}{\lambda q_1(x)} + (1 - \lambda) p_2(x) \log \frac{(1 - \lambda) p_2(x)}{(1 - \lambda) q_2(x)} . $$
Bölümlerdeki $\lambda$ ve $1 - \lambda$ çarpanları sadeleşir. Bütün $x$'ler üzerinden toplayın.
:::

$q_1 = q_2 = q$ alındığında teorem, $D(p \,\Vert\, q)$ ıraksamasının $p$'ye göre dışbükey olduğunu söyler. $m$ harf üzerindeki $u$ düzgün dağılımı için bu, $\log m - H(p)$ olur. Demek ki $H$ içbükeydir. Bu, Bölüm 1'deki bir olgunun ikinci bir ispatıdır.

## Dağılımın ve kanalın fonksiyonu olarak bilgi

Bir kanalın girdisi ile çıktısının karşılıklı bilgisi iki şeye bağlıdır. Gönderici, girdinin $p$ dağılımını seçer, doğa da $W$ kanalını verir. @prop:mutu-forms gereğince, girdi ile çıktı arasındaki bilgi için şunu yazabiliriz:
$$ I(p, W) = H(pW) - \sum_{x \in \mathcal{X}} p(x) H(W_x) $$ {#eq:mutu-ipw}

::: theorem thm:mutu-concave-convex (Dağılıma göre içbükey, kanala göre dışbükey) {lean="none: not in Mathlib"}
1. Sabit tutulan bir $W$ kanalı için $p \mapsto I(p, W)$ fonksiyonu, $\mathcal{X}$ üzerindeki dağılımlar üzerinde içbükeydir.
2. Sabit tutulan bir $p$ dağılımı için $W \mapsto I(p, W)$ fonksiyonu, $\mathcal{X}$'ten $\mathcal{Y}$'ye kanallar üzerinde dışbükeydir. $W$ ile $V$'nin karışımı, dağılımları $\lambda W_x + (1 - \lambda) V_x$ olan kanaldır.
:::

::: proof
1. $p \mapsto pW$ dönüşümü karışımları korur: $(\lambda p + (1 - \lambda) r)W = \lambda pW + (1 - \lambda) rW$. Yukarıda gördüğümüz gibi entropi içbükeydir, bu yüzden $p \mapsto H(pW)$ içbükeydir. @eq:mutu-ipw içindeki toplam $p$'ye göre doğrusaldır. İçbükey bir fonksiyon eksi doğrusal bir fonksiyon içbükeydir.

2. $M = \lambda W + (1 - \lambda) V$ olsun. $M$ için girdi ile çıktının ortak dağılımı $p(x) M_x(y)$'dir ve bu, $W$ ve $V$ için ortak dağılımların karışımıdır. Marjinallerin çarpımı $p(x) (pM)(y)$'dir. $pM = \lambda pW + (1 - \lambda) pV$ olduğundan, bu da iki çarpımın karışımıdır. Böylece @thm:mutu-jointly-convex, $I(p, M) \le \lambda I(p, W) + (1 - \lambda) I(p, V)$ verir.
:::

::: example ex:mutu-mixtures (İki karışım)
İkili simetrik kanalları ve @eq:mutu-noisy-bit eşitliğini alın.

Hilesiz bir girdi biti ile $0.1$ gürültüsü $0.531$ bit, $0.3$ gürültüsü ise $0.119$ bit verir. Ortalama $0.325$'tir. $\lambda = \frac12$ ile karışım, gürültüsü $0.2$ olan kanaldır ve $0.278$ bit verir. Fark, hangi kanalın kullanıldığını bilmenin değeridir.

Şimdi $0.1$ gürültüsünü sabit tutalım. Olasılıkları $0.1$ ve $0.9$ olan dağılımların her biri $0.211$ bit verir. Karışımları hilesiz bittir ve $0.531$ bit verir.
:::

İki maddenin kullanımları farklıdır. Bir gönderici $p$ üzerinden en büyük değeri arar ve içbükey bir fonksiyonun sahte tepeleri yoktur. Bölüm 7 bu maksimumu bulur. Verinin yalnızca kaba bir kopyasını saklayabilen biri ise $W$ üzerinden en küçük değeri arar ve orada dışbükeylik yardımcı olur. Bölüm 11 buna geri döner.

## Küçük değişiklikler bilgiyi az değiştirir

::: proposition prop:mutu-continuous (Karşılıklı bilgi süreklidir) {lean="none: not in Mathlib"}
$p_k \to p$, $\mathcal{X}$ üzerinde dağılımlar ve $W^{(k)} \to W$, $\mathcal{X}$'ten $\mathcal{Y}$'ye kanallar olsun; yakınsama her $x$ ve $y$ için olsun. O zaman $I(p_k, W^{(k)}) \to I(p, W)$ olur.
:::

::: proof
$\varphi(0) = 0$ olmak üzere $\varphi(t) = t \log \frac1t$ fonksiyonu $[0, 1]$ üzerinde süreklidir. Yalnızca $0$ noktası ispat gerektirir. $t > 0$ için $\ln \frac1{\sqrt t} \le \frac1{\sqrt t}$ olur, bu yüzden $0 \le \varphi(t) \le \frac{2 \sqrt t}{\ln 2}$ ve bu $0$'a yakınsar.

Demek ki $H(r) = \sum_y \varphi(r(y))$ entropisi, sonlu bir küme üzerindeki $r$ dağılımının sürekli bir fonksiyonudur. $(p_k W^{(k)})(y)$ sayıları çarpımların sonlu toplamlarıdır ve $(pW)(y)$'ye yakınsarlar. Dolayısıyla @eq:mutu-ipw içindeki her iki parça da yakınsar.
:::

Bu, sıfırları olan dağılımları da kapsar. Iraksama bu kadar iyi davranmaz. $k \ge 2$ için $q_k = (\frac1k, 1 - \frac1k)$ olsun ve $p = (\frac12, \frac12)$ olsun. O zaman bütün $D(p \,\Vert\, q_k)$ sayıları sonludur. Bu sayılar $\infty$'a ıraksar, çünkü $q_k$'nin limitinin bir sıfırı vardır. Ayrıca $p_k = (\frac1k, 1 - \frac1k)$ ve $q = (0, 1)$ için, limitler eşit olduğu hâlde, her $k$ için $D(p_k \,\Vert\, q) = \infty$ olur. Bilgi bundan kurtulur, çünkü bir ortak dağılım, ortak dağılımın pozitif olduğu yerde $0$ olan bir çarpımla hiçbir zaman karşılaştırılmaz.

::: check chk:mutu-convexity
1. $p_1, p_2$ dağılımlar, $\lambda \in (0, 1)$ ve $p = \lambda p_1 + (1 - \lambda) p_2$ olsun. @eq:mutu-mean-divergence ile $\lambda D(p_1 \,\Vert\, p) + (1 - \lambda) D(p_2 \,\Vert\, p) \le h(\lambda)$ olduğunu gösterin.
2. $W$ ve $V$ kanalları bir $x$ bitini sırasıyla $x$'e ve $1 - x$'e gönderir. Hilesiz bir girdi için $I(p, W)$, $I(p, V)$ ve $I(p, \frac12 W + \frac12 V)$ değerlerini bulun.
:::
