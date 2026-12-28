---
title: "Bir Hilbert uzayındaki değerler"
source: content/N13-harmonic-analysis/04-singular-integrals/08-hcz-vector.md
source_hash: "ca996d9d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 5 bir fonksiyonu sonsuz sayıda parçaya keser ve hepsi için birlikte geçerli tek bir sınıra ihtiyaç duyar. Bunun için fonksiyonların bir Hilbert uzayında değer almasına izin veririz. Burada bütün normlar önce değerlerden alınır: sonlu boyutlu bir $\mathcal{H}$ karmaşık Hilbert uzayı için $L^p(\mathbb{R}^n; \mathcal{H})$, $|f(x)|$'i $L^p$'de olan ölçülebilir $f : \mathbb{R}^n \to \mathcal{H}$'lerin bu normla alınan uzayıdır. Böyle iki uzay arasındaki bir $B$ doğrusal dönüşümü için $|B|$ operatör normudur. Bir çekirdeğin $K(x, y)$ değerleri artık $\mathcal{H}_1$'den $\mathcal{H}_2$'ye doğrusal dönüşümlerdir ve @eq:hcz-off-diagonal ile bütün koşullar biçimlerini korur.

::: theorem thm:hcz-vector (Bir Hilbert uzayındaki değerler) {lean="none: new; Mathlib has no singular integrals"}
$\mathcal{H}_1$ ve $\mathcal{H}_2$ sonlu boyutlu karmaşık Hilbert uzayları olsun. Aşağıdaki $C_n$ sabitleri yalnızca $n$'ye bağlıdır, iki boyuta bağlı değildir.

1. $T$, $L^2(\mathbb{R}^n; \mathcal{H}_1)$'den $L^2(\mathbb{R}^n; \mathcal{H}_2)$'ye, $\lVert Tf \rVert_2 \le A \lVert f \rVert_2$ olan ve köşegenin dışında, $K(x, y)$ ile $K(y, x)$ Hörmander koşulunu $A$ sabitiyle sağlayacak biçimde bir $K$ çekirdeği olan bir doğrusal dönüşüm olsun. O zaman $1 < p < \infty$ ve $\alpha > 0$ için
$$ \lVert Tf \rVert_p \le C_n A \max(p, p') \lVert f \rVert_p \quad (f \in L^2 \cap L^p) , \qquad |\{|Tf| > \alpha\}| \le \frac{C_n A}{\alpha} \lVert f \rVert_1 \quad (f \in L^1 \cap L^2) . $$ {#eq:hcz-vector}
2. $K$, $\mathbb{R}^n \setminus \{0\}$'ı $\mathcal{H}_1$'den $\mathcal{H}_2$'ye doğrusal dönüşümlere götürsün ve @eq:hcz-size, @eq:hcz-smooth ve @eq:hcz-cancel koşullarını sağlasın. O zaman bütün $T_{\varepsilon,R}$ kesilmeleri @eq:hcz-vector sınırlarını sağlar.
:::

@thm:hcz-weak teoremini $K$ matrisinin her elemanına uygularsak sabitler boyutlarla büyür. Bu yüzden ispatın üzerinden bir kez daha geçer ve yalnızca değerlerin normunu kullandığını kontrol ederiz.

::: proof
*Zayıf sınır.* $A = 1$ alabiliriz. @thm:hcz-decomposition teoreminde $Q_k$'ler $|f|$'nin durma küpleri, $m_k$ de $f$'nin $Q_k$ üzerindeki ortalaması olsun. $|m_k|$ en çok $|f|$'nin ortalaması olduğundan dört maddenin hepsi aynı ispatla geçerlidir. @thm:hcz-weak teoreminin 1. maddesinde $L^2$ üzerindeki sınırı, $|K(x, y) v - K(x, z) v| \le |K(x, y) - K(x, z)| \, |v|$ eşitsizliğini ve üçgen eşitsizliğini kullandık. Demek ki @eq:hcz-weak aynı $C_n$ ile geçerlidir. @lem:hcz-extension lemmasının ispatı da geçerlidir ve $T$, $L^1 + L^2$ üzerinde tanımlıdır.

*İnterpolasyon.* $L^2 \cap L^p$'de, $1 < p \le \frac32$ olmak üzere, bir $f$'yi sabit tutun ve $e(x) = f(x) / |f(x)|$, $f(x) = 0$ olan yerde ise $0$ olsun. Skaler $\varphi \in L^1 + L^2$ fonksiyonları için $S\varphi = |T(\varphi e)|$ olsun. O zaman $S$ alt doğrusaldır. $|\varphi e| \le |\varphi|$ olduğundan $S$, $C_n$ sabitiyle zayıf $(1, 1)$ tipli ve $1$ sabitiyle $(2, 2)$ tiplidir. Demek ki @thm:hip-marcinkiewicz, @eq:hcz-constant eşitliğindeki gibi, $\lVert S\varphi \rVert_p \le 6 C_n p' \lVert \varphi \rVert_p$ verir. $\varphi = |f|$ için $S\varphi = |Tf|$'dir.

*Dualite.* $T$'nin $L^2$ üzerindeki $T^{\mathsf a}$ eşlenik operatörünün köşegenin dışındaki çekirdeği, @thm:hcz-weak teoreminin 3. maddesindeki akıl yürütme gereğince, $K(y, x)^{\mathsf a}$'dır. Bir doğrusal dönüşümün normu eşleniğinin normudur, dolayısıyla yukarıdaki adımlar $T^{\mathsf a}$ için geçerlidir. $p \ge 3$ olsun ve $\varphi \ge 0$, ölçüsü sonlu bir kümenin dışında $0$ olan bir basit fonksiyon olsun. $e = Tf / |Tf|$, $Tf = 0$ olan yerde ise $0$ ile
$$ \int |Tf| \, \varphi \, dx = \int \langle Tf, \varphi e \rangle \, dx = \int \langle f, T^{\mathsf a}(\varphi e) \rangle \, dx \le 6 C_n \, p \, \lVert f \rVert_p \lVert \varphi \rVert_{p'} . $$
Karmaşık bir $h$ basit fonksiyonu için $\varphi = |h|$ alın. Demek ki @lem:hip-converse, $|Tf|$ için sınırı verir. $\frac32 < p < 3$ için, yine $S$ ile, $\frac43$ ile $4$ arasında interpolasyon yaparız.

*Madde 2.* @lem:hcz-truncated lemmasının ispatı ve @eq:hcz-l2 sınırı yalnızca üçgen eşitsizliğini kullanır, dolayısıyla operatör normu için geçerlidir. Ortonormal tabanlarda Plancherel teoremi her bileşen için geçerlidir ve bileşenler üzerinden toplam $\lVert T_{\varepsilon,R} f \rVert_2 \le C_n A \lVert f \rVert_2$ verir. Kesilmiş çekirdek ve yansıması Hörmander koşulunu $C_n A$ sabitiyle sağlar. Şimdi 1. maddeyi kullanın.
:::

::: example ex:hcz-many-functions (Birçok fonksiyon aynı anda)
$T$, @thm:hcz-weak teoremindeki gibi, Hörmander koşullarının ikisini de sağlayan bir operatör olsun. $\mathcal{H}_1 = \mathcal{H}_2 = \mathbb{C}^N$ olsun ve $T$, $(f_1, \dots, f_N)$'nin her bileşenine etki etsin. Çekirdek, $K(x, y)$ ile birim matrisin çarpımıdır ve normu $|K(x, y)|$'dir; $L^2$ üzerindeki norm da tek bir bileşen içinkiyle aynıdır. Demek ki bütün $N$ için, aynı sabitle,
$$ \Big\lVert \Big( \sum_{j=1}^N |T f_j|^2 \Big)^{1/2} \Big\rVert_p \le C_n A \max(p, p') \, \Big\lVert \Big( \sum_{j=1}^N |f_j|^2 \Big)^{1/2} \Big\rVert_p $$ {#eq:hcz-sequence}
Monoton yakınsaklık gereğince aynısı sonsuz diziler için geçerlidir.
:::

## Uç noktalar

$p = 1$ ve $p = \infty$'da $L^p$ üzerindeki sınırlar geçersizdir. $1_{[0,1]}$'in Hilbert dönüşümü $\frac1\pi \log \big| \frac{x}{x - 1} \big|$'dir (@exr:plch-hilbert-interval). $\infty$'da integrallenebilir değildir, $0$ ve $1$ yakınında da sınırlı değildir. Sınırlar ilk sorumuz için de geçersizdir.

::: example ex:hcz-endpoints ($p = 1$ ve $p = \infty$ için sınır yoktur)
Düzlemde $\chi$, kompakt destekli ve birim disk üzerinde $\chi = 1$ olan pürüzsüz bir fonksiyon olsun. $0 < \varepsilon < 1$ için şunlar tanımlansın:
$$ u_\varepsilon(x) = \chi(x) \log (\varepsilon^2 + |x|^2) , \qquad v_\varepsilon(x) = x_1 x_2 \, u_\varepsilon(x) . $$
Birim diskin dışında $u_\varepsilon$'un ve türevlerinin $\varepsilon$'a bağlı olmayan sınırları vardır. Disk üzerinde $\Delta u_\varepsilon = \frac{4 \varepsilon^2}{(|x|^2 + \varepsilon^2)^2}$'dir, integrali en çok $4\pi$'dir, ve $\partial_1 \partial_2 u_\varepsilon = -\frac{4 x_1 x_2}{(|x|^2 + \varepsilon^2)^2}$'dir. Bunun mutlak değerinin integrali $8 \int_0^1 \frac{r^3}{(r^2 + \varepsilon^2)^2} dr \ge 8 \log \frac1\varepsilon - C$'dir. Demek ki @eq:hcz-question, $p = 1$ için geçersizdir. Ayrıca
$$ \Delta v_\varepsilon = \frac{8 x_1 x_2}{|x|^2 + \varepsilon^2} + \frac{4 \varepsilon^2 x_1 x_2}{(|x|^2 + \varepsilon^2)^2} , \qquad \partial_1 \partial_2 v_\varepsilon(0) = 2 \log \varepsilon . $$ {#eq:hcz-endpoint}
Disk üzerinde $|\Delta v_\varepsilon| \le \frac92$'dir, çünkü $2 |x_1 x_2| \le |x|^2$'dir. Demek ki @eq:hcz-question, $p = \infty$ için de geçersizdir.
:::

@fig:hcz-type geçerli olanları topluyor. $p = 1$'de zayıf sınır kalır. Güçlü bir sınır için uçtaki uzayı küçültmek ya da büyütmek zorundayız. Bölüm 7, $T$'nin $L^\infty$'u sınırlı ortalama salınımlı fonksiyonların $\mathrm{BMO}$ uzayına götürdüğünü gösterir. Bölüm 8, $T$'nin, $L^1$'in bir alt uzayı olan $H^1$ Hardy uzayını $L^1$'e götürdüğünü gösterir.

::: figure fig:hcz-type {fig=n13-hcz-type width=0.72}
Bir Calderón-Zygmund operatörünün $q = p$ köşegeni üzerindeki tip diyagramı. $\frac1p = \frac12$'de (siyah nokta) sınır bir varsayımdır, $0 < \frac1p < 1$ için (kalın çizgi) bir teoremdir. İçi boş noktalarda Hilbert dönüşümü için geçersizdir ve etiketler orada neyin geçerli olduğunu gösterir.
:::

Bir evrişim için @eq:hcz-cancel, $L^2$ üzerindeki sınırı verir. Başka çekirdekler için bir ölçüt vardır.

::: remark rem:hcz-t1 (T1 teoremi)
$T$, $\mathcal{S}(\mathbb{R}^n)$'den $\mathcal{S}'(\mathbb{R}^n)$'ye sürekli bir doğrusal dönüşüm olsun. $K$, destekleri ayrık olan bütün $\varphi$, $\psi \in C_c^\infty(\mathbb{R}^n)$ için $\langle T\varphi, \psi \rangle = \iint K(x, y) \varphi(y) \psi(x) \, dy \, dx$ olan bir Calderón-Zygmund çekirdeği olsun. **T1 teoremi** (T1 theorem), $T$'nin $L^2(\mathbb{R}^n)$ üzerinde sınırlı bir operatöre ancak ve ancak şu üç şey geçerliyse genişlediğini söyler [@davidjourne1984]. Dikkatle tanımlanması gereken $T1$ ve $T'1$ fonksiyonları $\mathrm{BMO}$'dadır. Ayrıca, yarıçapı $r$ olan aynı yuvar üzerinde yüksekliği $1$ olan pürüzsüz tümsekler olan bütün $\varphi$ ve $\psi$ için, bütün yuvarlar için aynı olan bir $C$ ile $|\langle T\varphi, \psi \rangle| \le C r^n$'dir. Demek ki $T$'yi $1$ fonksiyonu üzerinde ve tümsekler üzerinde test etmek yeter. Bu teoremi kullanmıyoruz.
:::

::: check chk:hcz-vector
1. $\mathcal{H}_1 = \mathbb{C}$ ve $\mathcal{H}_2 = \mathbb{C}^n$ ve $T f = (R_1 f, \dots, R_n f)$ olsun. $T$'nin $L^2$ üzerindeki normu nedir? @thm:hcz-vector hangi sınırı verir?
2. Üçgen eşitsizliği $N$ fonksiyon için @eq:hcz-sequence içinde hangi sabiti verirdi?
3. $\partial_1 \partial_2 v_\varepsilon(0) = 2 \log \varepsilon$ olduğunu kontrol edin.
:::
