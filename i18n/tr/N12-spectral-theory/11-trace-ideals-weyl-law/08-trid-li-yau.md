---
title: "Berezin, Li ve Yau eşitsizliği"
source: content/N12-spectral-theory/11-trace-ideals-weyl-law/08-trid-li-yau.md
source_hash: "b35d0e10"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Weyl yasası $\lambda_k$'yi büyük $k$ için betimler. Her $k$ için bir sınır, özfonksiyonların Fourier dönüşümlerinden gelir. $U \subset \mathbb{R}^n$, $|U| < \infty$ olan bir açık küme olsun ve $\varphi_1, \varphi_2, \ldots$, $-\Delta_U$'nun, $-\Delta_U \varphi_k = \lambda_k \varphi_k$ olan gerçek özfonksiyonlarından oluşan bir ortonormal taban olsun. $0$ ile genişletildiğinde $\varphi_k \in H^1(\mathbb{R}^n)$ ve $\lVert \nabla \varphi_k \rVert^2 = \lambda_k$ olur. $N \ge 1$ için $F(\xi) = \sum_{k \le N} |\hat\varphi_k(\xi)|^2$ olsun. $U$ üzerinde $e_\xi(x) = e^{2\pi i x \cdot \xi}$ olmak üzere $\hat\varphi_k(\xi) = \langle e_\xi, \varphi_k \rangle$ olduğundan Bessel eşitsizliği (@prop:hilb-bessel) $0 \le F(\xi) \le \lVert e_\xi \rVert_{L^2(U)}^2 = |U|$ verir. Plancherel teoremi gereğince şu geçerlidir:
$$ \int F \, d\xi = N , \qquad \int 4\pi^2 |\xi|^2 F(\xi) \, d\xi = \sum_{k \le N} \lambda_k . $$ {#eq:trid-ly-moments}
$0 \le F \le |U|$ ve $\int F = N$ iken $\int |\xi|^2 F$ ne kadar küçük olabilir? Cevap, kütleyi, suyun bir küveti doldurması gibi, $|\xi|^2$'nin en küçük olduğu yere koyar.

::: lemma lem:trid-bathtub (Küvet lemması)
$m > 0$, $\mathbb{R}^n$ üzerinde $0 \le F \le m$ ve $\int F = N$ olsun ve $R$, $m \omega_n R^n = N$ ile verilsin. O zaman $\int |\xi|^2 F(\xi) \, d\xi \ge m \int_{|\xi| \le R} |\xi|^2 \, d\xi = \frac{n \omega_n m R^{n+2}}{n + 2}$'dir.
:::

::: proof
$G = m \mathbf{1}_{|\xi| \le R}$ olsun, dolayısıyla $\int G = N$'dir. $|\xi| < R$ için $F - G \le 0$ ve $|\xi|^2 - R^2 < 0$'dır; $|\xi| > R$ için ikisi de en az $0$'dır. Demek ki her yerde $(|\xi|^2 - R^2)(F - G) \ge 0$'dır ve integral almak $\int |\xi|^2 (F - G) \ge R^2 \int (F - G) = 0$ verir. İntegralin değeri, birim kürenin $n\omega_n$ alanıyla, kutupsal koordinatlardan çıkar.
:::

::: theorem thm:trid-li-yau (Berezin, Li ve Yau eşitsizliği)
$|U| < \infty$ olan her $U \subset \mathbb{R}^n$ açık kümesi ve her $N \ge 1$ için şu geçerlidir:
$$ \sum_{k \le N} \lambda_k \ge \frac{n}{n + 2} \, 4\pi^2 \, \omega_n^{-2/n} \, |U|^{-2/n} \, N^{1 + 2/n} . $$ {#eq:trid-li-yau}
:::

::: proof
@lem:trid-bathtub lemmasını $m = |U|$ ile $F$'ye uygulayın, dolayısıyla $\omega_n |U| R^n = N$'dir. @eq:trid-ly-moments gereğince $\sum_{k \le N} \lambda_k \ge 4\pi^2 \frac{n}{n + 2} N R^2$'dir ve bu, @eq:trid-li-yau eşitsizliğidir.
:::

Buna **Berezin-Li-Yau eşitsizliği** (Berezin-Li-Yau inequality) denir [@liyau1983]; Berezin buna denk bir dual biçimi 1972'de ispatlamıştı [@berezin1972] (@exr:trid-liyau1983). Sabit keskindir: Weyl yasası gereğince $\lambda_k \sim 4\pi^2 (k / (\omega_n |U|))^{2/n}$'dir ve toplamak, $\ge$ yerine $\sim$ ile @eq:trid-li-yau verir (@fig:trid-li-yau).

::: figure fig:trid-li-yau {fig=n12-trid-li-yau width=0.95}
$\sum_{k \le N} \lambda_k$ (düz çizgi) ve @eq:trid-li-yau (kesikli): (a) kenarı $\pi$ olan kare için $2N^2/\pi$, (b) birim disk için $2N^2$.
:::

$\lambda_N$ en az $\lambda_1, \ldots, \lambda_N$'nin ortalaması olduğundan @eq:trid-li-yau, $\lambda_N$'yi alttan, Weyl yasasından gelen asimptotik değerinin $\frac{n}{n + 2}$ katıyla sınırlar. Pólya, bu çarpanın atılabileceği sanısını ortaya attı:
$$ \lambda_k \ge 4\pi^2 \Big( \frac{k}{\omega_n |U|} \Big)^{2/n} \qquad \text{şu değerlerin her biri için: } k \ge 1 . $$ {#eq:trid-polya}
Bunu, düzlemi döşeyen bölgeler için ispatladı [@polya1961]. Yuvarlar için 2023'te ispatlandı [@filonovlevitinpolterovichsher2023]. Aralık 2026 itibarıyla genel durumda hakem denetiminden geçmiş bir ispat bilinmemektedir. Q. Tang ve Z. Wang'ın 9 Ekim 2026 tarihli bir ön baskısı, bunu düzlemdeki bütün sınırlı basit bağlantılı bölgeler için ileri sürer [@tangwang2026]. Bu satırlar yazıldığında ön baskı hakem denetiminden geçmemiştir ve bu bölüm onu kullanmaz. Birim disk için eşitsizlik $\lambda_k \ge 4k$ olur (@fig:trid-polya).

::: figure fig:trid-polya {fig=n12-trid-polya width=0.95}
(a) Birim diskin $\lambda_k$ özdeğerleri (noktalar), Pólya'nın $4k$ sınırı (düz çizgi) ve @eq:trid-li-yau eşitsizliğinden gelen $2k$ sınırı (kesikli). (b) $\lambda_k / (4k)$ oranı $1$'in üstünde kalır.
:::

::: check chk:trid-li-yau
1. @thm:trid-li-yau teoreminin ispatı, $U$'nun sonlu ölçülü olmasını nerede kullanır?
2. Kenarı $\pi$ olan kare için $\lambda_1 = 2$'yi, $N = 1$ için @eq:trid-li-yau sınırıyla karşılaştırın.
:::
