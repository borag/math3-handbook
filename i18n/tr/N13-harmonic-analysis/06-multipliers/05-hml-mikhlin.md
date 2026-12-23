---
title: "Mikhlin ve Hörmander teoremi"
source: content/N13-harmonic-analysis/06-multipliers/05-hml-mikhlin.md
source_hash: "5ddff546"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$'de bir $2^j \le |\xi| < 2^{j+1}$ oktavı bir kabuktur ve değişimin bir benzeri $m$'nin türevlerini gerektirir. Kaç tanesini? $m$'yi, her oktav için bir tane olmak üzere, parçalara keseriz. Parçaların çekirdekleri, bütün oktavlar için ortak bir sınırla, integrallenebilir olmalıdır. Cauchy-Schwarz eşitsizliği gereğince, $k > \frac n2$ ile $|x|^k K \in L^2$ ise $\mathbb{R}^n$ üzerindeki bir $K$ fonksiyonu sonsuzda integrallenebilirdir. Plancherel teoremi gereğince bu, $m$'nin $L^2$'de $k$ türevini ister. $\frac n2$'den büyük en küçük tam sayı $[\frac n2] + 1$'dir.

::: theorem thm:hml-mikhlin (Mikhlin ve Hörmander) {lean="none: new; Mathlib has no singular integrals"}
$k = [\frac n2] + 1$ olsun, $m$'nin $\mathbb{R}^n \setminus \{0\}$ üzerinde, mertebesi en çok $k$ olan sürekli türevleri olsun ve $A \ge 0$ olsun. $|m| \le A$ olduğunu ve şunu varsayalım:
$$ \sup_{R > 0} \, R^{2|\beta| - n} \int_{R < |\xi| < 2R} |\partial^\beta m(\xi)|^2 \, d\xi \le A^2 \qquad (1 \le |\beta| \le k) . $$ {#eq:hml-octave-condition}
O zaman $1 < p < \infty$ için, $\lVert m \rVert_{\mathcal{M}_p} \le C_n \max(p, p') A$ ile $m \in \mathcal{M}_p(\mathbb{R}^n)$'dir. $f \in L^1 \cap L^2$ ve $\alpha > 0$ için $|\{|T_m f| > \alpha\}| \le \frac{C_n A}{\alpha} \lVert f \rVert_1$'dir. $C_n$ sabiti yalnızca $n$'ye bağlıdır. Özel olarak bu sınırlar, başka bir $C_n$ ile, şu durumda da geçerlidir:
$$ |\partial^\beta m(\xi)| \le A \, |\xi|^{-|\beta|} \qquad (\xi \ne 0, \; |\beta| \le k) . $$ {#eq:hml-mikhlin}
:::

Bu teoreme **Mikhlin çarpan teoremi** (Mikhlin multiplier theorem) denir. Mikhlin, koşulu bu biçimde olan bir teoremi 1956'da ispatladı [@mikhlin1956]. Hörmander'in 1960'taki biçiminde mertebe $[\frac n2] + 1$'dir ve supremumun yerini her oktav üzerindeki kareler ortalaması alır [@hormander1960]. $R < |\xi| < 2R$ kabuğunun ölçüsü $R^n$ büyüklüğündedir, dolayısıyla @eq:hml-mikhlin, $A$ yerine $C_n A$ konmak üzere, @eq:hml-octave-condition koşulunu gerektirir. $m(\xi)$ yerine $m(t\xi)$ konursa iki koşul da değişmez.

İspatın fikri, $T_m$'nin çekirdeğinin @eq:hcz-hormander Hörmander koşulunu sağladığını göstermektir. $m$'nin kendi çekirdeği yalnızca bir distribüsyondur. Bu yüzden $m$'yi, her oktav için bir tane olmak üzere, pürüzsüz $m_j$ parçalarına keser ve her $K_j$ çekirdeğini $L^1$'de kestiririz.

::: proof
$\hat\psi$, @eq:hlp-cutoff ile verilen fonksiyon olsun. Pürüzsüzdür, $\frac12 \le |\xi| \le 2$'nin dışında $0$'dır, değerleri $[0, 1]$'dedir ve @eq:hlp-telescope gereğince $\xi \ne 0$ için $\sum_{j \in \mathbb{Z}} \hat\psi(2^{-j} \xi) = 1$'dir. $m_j(\xi) = m(\xi) \, \hat\psi(2^{-j} \xi)$ olsun ve $K_j$, $m_j$'nin ters dönüşümü olsun.

*Adım 1: $L^2$'de türevler.* Çarpım kuralı gereğince $\partial^\beta m_j$, $\gamma \le \beta$ olmak üzere, sabitler ile $\partial^\gamma m(\xi) \; 2^{-j|\beta - \gamma|} (\partial^{\beta - \gamma} \hat\psi)(2^{-j}\xi)$'nin çarpımlarının bir toplamıdır. $m_j$'nin desteği, @eq:hml-octave-condition içindeki kabuklardan $R = 2^{j-1}$ ve $R = 2^j$ olan ikisinin kapanışlarıyla örtülür. $\gamma \ne 0$ için $\partial^\gamma m$'nin bunlar üzerindeki $L^2$ normu en çok $C A \, 2^{j(n/2 - |\gamma|)}$'dır. $\gamma = 0$ için bu, $|m| \le A$'dan çıkar. Buradan
$$ \lVert \partial^\beta m_j \rVert_2 \le C A \, 2^{j(n/2 - |\beta|)} \qquad (|\beta| \le k) . $$ {#eq:hml-pieces}
Burada $m$'nin bütün türevleri oktavlar üzerindeki integraller yoluyla işe karışır.

*Adım 2: $L^1$'de çekirdekler.* $m_j$ fonksiyonunun kompakt desteği ve $k$ mertebesine kadar, $k$ de içinde, sürekli türevleri vardır. Demek ki $\partial^\beta m_j$, $(-2\pi i x)^\beta K_j$'nin dönüşümüdür. $|x|^{2k} \le C \sum_{|\beta| = k} |x^\beta|^2$ olduğundan, Plancherel teoremi ve $|\beta| = k$ ile $\beta = 0$ için @eq:hml-pieces şunu verir:
$$ \int |x|^{2k} |K_j|^2 \, dx \le C A^2 \, 2^{j(n - 2k)} , \qquad \int |K_j|^2 \, dx \le C A^2 \, 2^{jn} . $$ {#eq:hml-kernel-l2}
$2k > n$'dir, dolayısıyla $\int_{|x| > r} |x|^{-2k} dx = C r^{n - 2k}$'dır (@prop:cvar-power-integrable). Cauchy-Schwarz eşitsizliği gereğince
$$ \int_{|x| > r} |K_j| \, dx \le C r^{\frac n2 - k} \cdot A \, 2^{j(\frac n2 - k)} = C A \, (2^j r)^{\frac n2 - k} \qquad (r > 0) . $$ {#eq:hml-kernel-tail}
$|x| \le 2^{-j}$ üzerindeki integral en çok $C 2^{-jn/2} \lVert K_j \rVert_2 \le CA$'dır. $r = 2^{-j}$ ile $\lVert K_j \rVert_1 \le CA$ elde ederiz.

$\partial_l K_j$'nin dönüşümü $2\pi i \xi_l m_j$'dir. $m_j$'nin desteği üzerinde $|\xi_l| \le 2^{j+1}$'dir, dolayısıyla aynı adımlar bir $2^j$ çarpanı daha verir. Buradan $\lVert \nabla K_j \rVert_1 \le C A \, 2^j$'dir.

*Adım 3: Hörmander koşulu.* $J \ge 1$, $m^J = \sum_{|j| \le J} m_j$ ve $K^J = \sum_{|j| \le J} K_j$ olsun. O zaman $|m^J| \le |m| \le A$'dır. $y \ne 0$ için, $C$, $J$'den ve $y$'den bağımsız olmak üzere, şunu ileri sürüyoruz:
$$ \int_{|x| > 2|y|} |K^J(x - y) - K^J(x)| \, dx \le C A , $$ {#eq:hml-hormander}
Tek bir $j$ için iki sınır vardır. $|x| > 2|y|$ ise $|x - y| > |y|$'dir, dolayısıyla @eq:hml-kernel-tail gereğince $|K_j(x - y) - K_j(x)|$'in integrali en çok $CA (2^j |y|)^{\frac n2 - k}$'dir. $K_j(x - y) - K_j(x) = -\int_0^1 y \cdot \nabla K_j(x - sy) \, ds$ olduğundan integral aynı zamanda en çok $|y| \, \lVert \nabla K_j \rVert_1 \le CA \, 2^j |y|$'dir. İkinci sınırı $2^j |y| \le 1$ için, birinciyi $2^j |y| > 1$ için kullanırız. $\frac n2 - k \le -\frac12$ olduğundan $j$ üzerinden iki toplam da geometrik serilerle sınırlanır ve @eq:hml-hormander çıkar.

*Adım 4: sınırlar.* $K^J \in L^1 \cap L^2$ olduğundan $f \in L^2$ için, $K^J(x - y)$ çekirdeğiyle ve $L^2$ üzerinde $A$ sınırıyla, $T_{m^J} f = f * K^J$'dir. Bir ötelemeden sonra @eq:hml-hormander, @eq:hcz-hormander koşuludur. Devrik $K^J(y - x)$ çekirdeği, aynı varsayımları sağlayan $m^J(-\xi)$ sembolüne aittir. Demek ki @thm:hcz-weak, $J$'den bağımsız sabitlerle, $m^J$ için iki iddiayı da verir. Son olarak $\xi \ne 0$ için $m^J \to m$'dir. Kural 5 $\lVert m \rVert_{\mathcal{M}_p} \le C_n \max(p, p') A$ verir. Zayıf sınır için $f \in L^1 \cap L^2$ olsun. O zaman $L^2$'de, bir alt dizi için de hemen her yerde, $T_{m^J} f \to T_m f$'dir. Demek ki $\{|T_m f| > \alpha\}$'nın gösterge fonksiyonu en çok $\{|T_{m^J} f| > \alpha\}$ kümelerinin gösterge fonksiyonlarının alt limitidir ve Fatou lemması sınırı verir.
:::

$|\beta| \le k$ mertebeleri yalnızca @eq:hml-pieces yoluyla işe karışır, $2k > n$ ise iki kez: $|x|^{-2k}$'nin integralinde ve $2^j |y| > 1$ olan oktavlar üzerinden toplamda. $n = 1$ için $k = 1$'dir. @exr:hml-sharp alıştırmasının gösterdiği gibi, türev sayısı $\frac n2$'den küçük olamaz. $n = 1$ için @eq:hml-line-condition koşulu @eq:hml-mikhlin koşuludur.

::: example ex:hml-mikhlin (Homojen semboller ve sanal kuvvetler)
1. $m$, $\mathbb{R}^n \setminus \{0\}$ üzerinde pürüzsüz olsun ve $t > 0$ için $m(t\xi) = m(\xi)$ olsun. O zaman $\partial^\beta m(t\xi) = t^{-|\beta|} \partial^\beta m(\xi)$'dir. Demek ki @eq:hml-mikhlin sağlanır; burada $A$, $|\partial^\beta m|$'lerin birim küre üzerindeki en büyük değeridir. Riesz dönüşümlerinin $-i \xi_j / |\xi|$ sembolleri ve $\xi_i \xi_j / |\xi|^2$ buna örnektir. Çekirdek için hiçbir formül gerekli değildir.
2. $s \in \mathbb{R}$ ile $m(\xi) = |\xi|^{is}$ olsun. Tümevarımla $\partial^\beta m = |\xi|^{is - 2|\beta|} P_\beta(s, \xi)$'dir; burada $P_\beta$, $\xi$'ye göre $|\beta|$ dereceden homojen bir polinomdur ve katsayıları $s$'nin derecesi en çok $|\beta|$ olan polinomlarıdır. Demek ki @eq:hml-mikhlin, $A = C (1 + |s|)^k$ ile sağlanır ve
$$ \lVert \, |\xi|^{is} \rVert_{\mathcal{M}_p} \le C_n \max(p, p') (1 + |s|)^{[n/2] + 1} . $$ {#eq:hml-imaginary}
Bu operatör, modülü $1$ olan $(2\pi)^{is}$ çarpanı farkıyla, $(-\Delta)^{is/2}$ diye yazılır. $L^2$ üzerindeki normu bütün $s$'ler için $1$'dir. İspat ve $2$'ye yakın $p$'ler için $1 + |s|$'nin daha küçük bir kuvveti @exr:hml-imaginary içindedir.
:::

::: pitfall
Koşul, $0$'ın yakınında ve sonsuzun yakınında tek bir ortak sabitle sağlanmalıdır. $\frac{\xi_1}{1 + |\xi|^2}$ sembolü pürüzsüzdür ve onu sağlar. Pürüzsüz $e^{i\xi_1}$ sembolü sağlamaz: türevi $|\xi| \to \infty$ iken azalmaz. Bu, bütün $p$'ler için normu $1$ olan bir çarpandır, çünkü $T_m$ bir ötelemedir, ama teorem bunu görmez.
:::

::: check chk:hml-mikhlin
1. @thm:hml-mikhlin, $1$, $2$, $3$ ve $4$ boyutlarında kaç türev gerektirir?
2. $m(\xi) = \frac{|\xi|^2}{1 + |\xi|^2}$ ve $|\beta| = 1$ için @eq:hml-mikhlin koşulunu kontrol edin.
3. $n$ çift sayıyken $k = \frac n2$ ile ispat nerede bozulurdu?
:::
