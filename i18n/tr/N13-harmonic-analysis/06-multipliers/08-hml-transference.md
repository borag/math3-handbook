---
title: "Gerçek sayı doğrusundan çembere"
source: content/N13-harmonic-analysis/06-multipliers/08-hml-transference.md
source_hash: "e559114f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Simit üzerinde bir çarpan, sınırlı bir $m(k)$, $k \in \mathbb{Z}^n$, sayı ailesidir. Bir $P = \sum_k c_k e_k$ trigonometrik polinomu için şöyle olsun:
$$ \tilde T_m P = \sum_{k \in \mathbb{Z}^n} m(k) \, c_k \, e_k . $$ {#eq:hml-torus}
$m(k)$ sayıları $\mathbb{R}^n$ üzerindeki bir sembolün değerleriyse $\mathbb{R}^n$ için olan sınır simit üzerinde de geçerlidir. Fourier serileri için yeni bir ispat gerekmez.

::: theorem thm:hml-transference (Aktarma) {lean="none: new; Mathlib has no multipliers on Lp"}
$1 \le p \le \infty$ ve $m \in \mathcal{M}_p(\mathbb{R}^n)$ olsun. $m$ fonksiyonu sınırlı ve her $k \in \mathbb{Z}^n$ noktasında sürekli olsun. O zaman bütün $P$ trigonometrik polinomları için
$$ \lVert \tilde T_m P \rVert_{L^p(\mathbb{T}^n)} \le \lVert m \rVert_{\mathcal{M}_p(\mathbb{R}^n)} \lVert P \rVert_{L^p(\mathbb{T}^n)} . $$ {#eq:hml-transference}
Demek ki $p < \infty$ için $\tilde T_m$ operatörü aynı sınırla $L^p(\mathbb{T}^n)$'ye genişler.
:::

Buna **çarpanların aktarılması** (transference of multipliers) denir. Simit üzerindeki bir $P$ polinomu $\mathbb{R}^n$ üzerinde periyodik bir fonksiyondur, ama $L^p(\mathbb{R}^n)$'de değildir. Bu yüzden onu geniş bir Gauss fonksiyonuyla çarparız. O zaman dönüşümü $c_k \ne 0$ olan $k$ tam sayı noktalarının yakınında yoğunlaşır ve orada $m$, $m(k)$'ye yakındır. Sürekliliğin kullanıldığı tek yer burasıdır. İspattaki iki Gauss fonksiyonu, genişlikleri Hölder eşitsizliğine kayıpsız uyacak biçimde seçilmiştir.

::: proof
*$1 < p < \infty$ durumu.* $\varepsilon > 0$ için $g_\varepsilon(x) = e^{-\pi \varepsilon |x|^2}$ olsun. Bütün $P$ ve $Q$ trigonometrik polinomları için şunu gösteririz:
$$ \lim_{\varepsilon \to 0} \varepsilon^{n/2} \int_{\mathbb{R}^n} T_m (P g_{\varepsilon / p}) \; \overline{Q g_{\varepsilon / p'}} \, dx = \int_{\mathbb{T}^n} \tilde T_m P \; \overline Q \, dx . $$ {#eq:hml-transfer-limit}
İki taraf da $P$'ye ve $\overline Q$'ya göre doğrusaldır, dolayısıyla $P = e_k$ ve $Q = e_l$ olsun. @thm:ftr-gaussian gereğince $e_k g_{\varepsilon/p}$'nin dönüşümü $(p/\varepsilon)^{n/2} e^{-\pi p |\xi - k|^2 / \varepsilon}$'dur. $p p' = p + p'$'dür. Demek ki Plancherel teoremi gereğince @eq:hml-transfer-limit eşitliğinin sol tarafı, limitten önce, şudur:
$$ \Big( \frac{p + p'}{\varepsilon} \Big)^{n/2} \int_{\mathbb{R}^n} m(\xi) \, e^{-\pi (p |\xi - k|^2 + p' |\xi - l|^2) / \varepsilon} \, d\xi . $$ {#eq:hml-transfer-integral}
$k = l$ için bu, $m$'nin, $k$ çevresinde toplam kütlesi $1$ olan ve genişliği $0$'a yakınsayan bir Gauss fonksiyonuyla ortalamasıdır. $m$ sınırlı ve $k$'de sürekli olduğundan limit $m(k) = \int_{\mathbb{T}^n} m(k) e_k \overline{e_k} \, dx$'tir. $k \ne l$ olsun. $p, p' > 1$ ve $|\xi - k|^2 + |\xi - l|^2 \ge \frac12 |k - l|^2$ olduğundan üssün yarısı en çok $-\frac{\pi}{4\varepsilon} |k - l|^2$'dir. Öteki yarısı, büyüklüğü $C \varepsilon^{n/2}$ olan bir integral verir. Demek ki @eq:hml-transfer-integral ifadesi $0$'a yakınsar ve @eq:hml-transfer-limit eşitliğinin sağ tarafı da $0$'dır.

Sonra, $\mathbb{T}^n$ üzerindeki her sürekli $h$ fonksiyonu için, $\mathbb{R}^n$ üzerinde periyodik bir fonksiyon olarak,
$$ \lim_{\varepsilon \to 0} \varepsilon^{n/2} \int_{\mathbb{R}^n} h(x) \, e^{-\pi \varepsilon |x|^2} \, dx = \int_{\mathbb{T}^n} h \, dx . $$ {#eq:hml-gauss-mean}
$h = e_k$ için sol taraf $\lim e^{-\pi |k|^2 / \varepsilon}$'dur ve bu, $k = 0$ için $1$, başka durumda $0$'dır. Trigonometrik polinomlar $\mathbb{T}^n$ üzerindeki sürekli fonksiyonlar içinde yoğundur (@thm:sw-complex) ve iki taraf da $\sup |h|$ ile sınırlıdır. Demek ki @eq:hml-gauss-mean bütün $h$'ler için geçerlidir.

Hölder eşitsizliği ve $T_m$ için olan sınır gereğince
$$ \Big| \varepsilon^{\frac n2} \int T_m (P g_{\varepsilon / p}) \; \overline{Q g_{\varepsilon / p'}} \, dx \Big| \le \lVert m \rVert_{\mathcal{M}_p} \Big( \varepsilon^{\frac n2} \int |P|^p g_\varepsilon \, dx \Big)^{\frac1p} \Big( \varepsilon^{\frac n2} \int |Q|^{p'} g_\varepsilon \, dx \Big)^{\frac{1}{p'}} . $$
$\varepsilon \to 0$ alın. @eq:hml-transfer-limit ve @eq:hml-gauss-mean gereğince $\tilde T_m P \, \overline Q$'nun $\mathbb{T}^n$ üzerindeki integralinin mutlak değeri en çok $\lVert m \rVert_{\mathcal{M}_p} \lVert P \rVert_p \lVert Q \rVert_{p'}$'dür. $Q$ polinomları $L^{p'}(\mathbb{T}^n)$'de yoğundur. Bu, @eq:hml-transference eşitsizliğini verir.

*$p = 1$ ve $p = \infty$ durumları.* @prop:hml-rules önermesinin 2. ve 3. kuralları gereğince $1 < q < \infty$ için $\lVert m \rVert_{\mathcal{M}_q} \le \lVert m \rVert_{\mathcal{M}_p}$'dir. Demek ki @eq:hml-transference, sağda $\lVert m \rVert_{\mathcal{M}_p}$ ile, $q$ için geçerlidir. $q \to p$ iken sınırlı $P$ ve $\tilde T_m P$ fonksiyonlarının $L^q(\mathbb{T}^n)$'deki normları $L^p(\mathbb{T}^n)$'deki normlarına yakınsar.
:::

::: example ex:hml-partial-sums (Çember üzerinde kısmi toplamlar)
$S_N f = \sum_{|k| \le N} \hat f(k) e_k$ kısmi toplamı, $|k| \le N$ için $m(k) = 1$, başka durumda $m(k) = 0$ sayılarına aittir. $(-N - \frac12, N + \frac12)$'nin gösterge fonksiyonu tam sayılarda bu değerleri alır ve sıçramaları tam sayılarda değildir. @prop:hml-polygon ve @thm:hml-transference gereğince
$$ \lVert S_N f \rVert_{L^p(\mathbb{T})} \le N_p \, \lVert f \rVert_{L^p(\mathbb{T})} \qquad (N \ge 0, \; 1 < p < \infty) . $$ {#eq:hml-partial-sums}
Sabit $N$'ye bağlı değildir. $p = 4$ için $\cot \frac\pi8 = 1 + \sqrt2 = 2.4142$'dir, oysa @thm:hht-partial-sums teoreminin ispatı $B_4 + 1 = 2 \cot \frac\pi8 + 1 = 5.8284$ verir.
:::

::: corollary cor:hml-square-sums (Kareler üzerinde toplamlar) {lean="none: new; Mathlib has convergence of Fourier series in L2 only"}
$1 < p < \infty$ olsun ve $f \in L^p(\mathbb{T}^n)$ için $S_N f$, $\hat f(k) e_k$'nin $i = 1, \dots, n$ için $|k_i| \le N$ olan bütün $k \in \mathbb{Z}^n$'ler üzerinden toplamı olsun. O zaman $\lVert S_N f \rVert_p \le N_p^n \lVert f \rVert_p$'dir ve $N \to \infty$ iken $L^p(\mathbb{T}^n)$'de $S_N f \to f$'dir.
:::

::: proof
@prop:hml-polygon önermesinin 2. maddesi gereğince $(-N - \frac12, N + \frac12)^n$ küpünün gösterge fonksiyonunun normu en çok $N_p^n$'dir. Bu fonksiyon tam sayı noktalarında süreklidir, dolayısıyla @thm:hml-transference polinomlar için sınırı verir. İki taraf da $L^p(\mathbb{T}^n)$ üzerinde süreklidir, dolayısıyla sınır bütün $f$'ler için geçerlidir. $P$ bir polinomsa büyük $N$ için $S_N P = P$'dir. Buradan $\limsup \lVert S_N f - f \rVert_p \le (N_p^n + 1) \lVert f - P \rVert_p$'dir ve $P$, $f$'ye yakın seçilebilir.
:::

İspat, bir çokgenin genleştirilmişleri gibi, kesimlerinin normları sınırlı olan bütün biçimler için işler (@exr:hml-boxes). $|k| \le N$ diskleri için ise bir diskin gösterge fonksiyonunun $\mathcal{M}_p(\mathbb{R}^2)$'deki normunu gerektirirdi. @fig:hml-square-disc, $N = 8$ için iki frekans kümesini gösteriyor.

::: figure fig:hml-square-disc {fig=n13-hml-square-disc width=0.8}
$N = 8$ için $\mathbb{Z}^2$'de bir kare ve bir disk üzerindeki kısmi toplamların frekansları. Karede $289$, diskte $197$ nokta vardır.
:::

::: check chk:hml-transference
1. Tam sayılarda $1$, başka yerde $0$ olan bir $m$ fonksiyonu için teorem neden geçersizdir?
2. $\varepsilon_k$ işaretleri için $k \in \mathbb{Z}$ iken $m(k) = \varepsilon_k$ olsun. $\tilde T_m$'nin $L^p(\mathbb{T})$, $p \ne 2$, üzerindeki normları işaretlerin bütün seçimleri için ortak bir sınırın altında mıdır?
3. $m$ fonksiyonunu $0$'ın yakınında uygun biçimde tanımlarsak teorem $m(k) = \operatorname{sgn} k$ sayıları için hangi sınırı verir?
:::
