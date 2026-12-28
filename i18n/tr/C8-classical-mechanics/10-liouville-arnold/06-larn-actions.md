---
title: "Etki değişkenleri"
source: content/C8-classical-mechanics/10-liouville-arnold/06-larn-actions.md
source_hash: "5ec8cbbc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Açılar bir tor üzerinde yaşar. Şimdi torlara enine iyi koordinatlar arıyoruz. $f_1, \dots, f_n$ değerleri mümkündür, ama keyfîdirler: $F_1$ kadar $F_1^3$ de iş görürdü. Alanlar daha iyi bir seçim verir.

## Bir tor üzerindeki form

::: proposition prop:larn-lagrangian (Simplektik form torlar üzerinde sıfırdır) {lean="none: math3-lean proves this for a phase space that is an open set of a vector space, not yet for every symplectic manifold"}
$\mathcal{T}$, $M_f$'nin bir regüler bileşeni olsun. O zaman bütün $x \in \mathcal{T}$ ve $u, w \in T_x\mathcal{T}$ için $\omega_x(u, w) = 0$'dır. Bütün $w \in T_x\mathcal{T}$'ler için $\omega_x(u, w) = 0$ olan bir $u \in T_xN$ vektörünün kendisi $T_x\mathcal{T}$'dedir. Regüler bir noktada, bütün $i$'ler için $\{G, F_i\} = 0$ olan pürüzsüz bir $G$ fonksiyonunun $dG$ diferansiyeli, $dF_1, \dots, dF_n$'nin bir doğrusal bileşimidir.
:::

Bunu @exr:larn-lagrangian alıştırmasında ispatlarsınız. Demek ki involüsyonda $n + 1$ bağımsız fonksiyon olamaz. Üzerinde $\omega$'nın sıfır olduğu $n$ boyutlu bir altmanifold, simplektik geometrinin dilinde bir Lagranjiyen altmanifolddur.

Şimdi $N$ üzerinde $\omega = -d\lambda$ olduğunu varsayın. $T^*Q$ üzerinde bu, $\lambda = \sum_ip_i\,dq^i$ ile geçerlidir (@def:dfm-tautological-form). O zaman $\lambda|_{\mathcal{T}}$ kısıtlaması kapalı bir $1$-formdur ve kapalı eğriler üzerindeki integralleri yalnızca eğrilerin torun etrafını kaç kez dolandığına bağlıdır.

::: definition def:larn-action (Etkiler) {lean="none: math3-lean has this definition for a phase space that is an open set of a vector space, not yet for every symplectic manifold"}
$\mathcal{T}$, açıları @thm:larn-liouville-arnold teoremindeki gibi $\varphi$ olan kompakt bir regüler bileşen olsun. $\gamma_j$, üzerinde $\varphi_j$'nin $0$'dan $2\pi$'ye gittiği ve öteki açıların sabit olduğu kapalı bir eğri olsun. $\mathcal{T}$'nin etkileri şu sayılardır:
$$ I_j = \frac1{2\pi}\oint_{\gamma_j}\lambda = \frac1{2\pi}\oint_{\gamma_j}\sum_ip_i\,dq^i , \qquad j = 1, \dots, n . $$ {#eq:larn-action-integral}
:::

@fig:larn-cycles, $n = 2$ için $\gamma_1$ ve $\gamma_2$ eğrilerini gösteriyor. $n = 1$ için tor, düzlemde ya da bir silindir üzerinde kapalı bir eğridir. Eğri düzlemin bir bölgesini sınırlıyorsa Stokes teoremi (@thm:stk-stokes) gereğince $2\pi\lvert I\rvert$ bu bölgenin alanıdır.

::: figure fig:larn-cycles {fig=c8-larn-cycles width=0.95}
Bir tor üzerindeki iki temel eğri ve etkileri. (a) Tor üzerindeki $\gamma_1$ ve $\gamma_2$ eğrileri. (b) $\nu_1 = 1$ ve $\nu_2 = 2$ olan iki osilatör: $(q^i, p_i)$ düzlemlerindeki $\gamma_i$ eğrileri. Boyalı alanlar, $I_1 = 0.5$ ve $I_2 = 0.25$ ile $2\pi I_1$ ve $2\pi I_2$'dir.
:::

::: proposition prop:larn-action-well-defined (Etkiler iyi tanımlıdır) {lean="none: math3-lean proves this for a phase space that is an open set of a vector space, not yet for every symplectic manifold"}
1. $I_j$ sayısı, öteki açıların $\gamma_j$'deki sabit değerlerine bağlı değildir. Daha genel olarak, $\mathcal{T}$ üzerinde, her $\varphi_j$'nin $m_j \in \mathbb{Z}$ olmak üzere $2\pi m_j$ kadar büyüdüğü kapalı bir eğri için $\oint\lambda = 2\pi\sum_jm_jI_j$'dir.
2. Açılar $A \in \mathrm{GL}_n(\mathbb{Z})$ ile $\varphi' = A\varphi + c$'ye değiştirilirse etkiler $I' = (A^{-1})^{\mathsf T}I$ olur.
:::

::: proof
$\Psi \colon T^n \to \mathcal{T}$ açıların difeomorfizması ve $\Psi^*\lambda = \sum_jb_j(\varphi)\,d\varphi_j$ olsun. $b_j$ fonksiyonlarının her değişkende periyodu $2\pi$'dir. @prop:larn-lagrangian gereğince bu form kapalıdır, dolayısıyla $\partial b_j/\partial\varphi_i = \partial b_i/\partial\varphi_j$'dir.

*Madde 1.* $I_j = \frac1{2\pi}\int_0^{2\pi}b_j\,d\varphi_j$ etkisi, ilk bakışta $i \ne j$ olan $\varphi_i$'lere bağlıdır. Ama
$$ \frac{\partial I_j}{\partial\varphi_i} = \frac1{2\pi}\int_0^{2\pi}\frac{\partial b_j}{\partial\varphi_i}\,d\varphi_j = \frac1{2\pi}\int_0^{2\pi}\frac{\partial b_i}{\partial\varphi_j}\,d\varphi_j = 0 , $$
çünkü $b_i$ periyodiktir. Bu, böyle iki eğri arasındaki silindir üzerinde Stokes teoremidir. Demek ki $I_j$'ler sabittir. $\mathbb{R}^n$ üzerinde $\Psi^*\lambda - \sum_jI_j\,d\varphi_j$ kapalı formu, @thm:drc-poincare-lemma gereğince, bir $w$ fonksiyonu için $dw$'dir. $w(\varphi + 2\pi e_j) - w(\varphi)$ farkı, $b_j - I_j$'nin bir periyot üzerinden integralidir ve $0$'dır. Demek ki $w$ tor üzerinde bir fonksiyondur ve
$$ \lambda|_{\mathcal{T}} = \sum_{j = 1}^nI_j\,d\varphi_j + dw . $$ {#eq:larn-form-on-torus}
$dw$'nin kapalı bir eğri üzerindeki integrali $0$'dır ve iddia çıkar.

*Madde 2.* $\gamma'_j$ eğrisi üzerinde $\varphi'$ açıları $2\pi e_j$ kadar büyür. Demek ki $\varphi = A^{-1}(\varphi' - c)$, $2\pi A^{-1}e_j$ kadar büyür. 1\. madde gereğince $I'_j = \sum_i(A^{-1})_{ij}I_i$'dir.
:::

## Komşu torlar

Etkiler, tor hareket ettiğinde yararlı olur. Bunun için $\mathcal{T}$'nin yakınındaki torların pürüzsüz biçimde bir araya gelmesi gerekir.

::: lemma lem:larn-neighbor-tori (Torlar aileler hâlinde gelir) {lean="none: Mathlib has no smooth families of invariant tori over the values of the integrals"}
$\mathcal{T}$, $M_{f^0}$'ın kompakt bir regüler bileşeni olsun. $f^0$ etrafında bir $B$ açık yuvarı, $N$'de bir $W \supseteq \mathcal{T}$ açık kümesi ve şu özellikleri taşıyan $v_1, \dots, v_n \colon B \to \mathbb{R}^n$ ve $\sigma \colon B \to W$ pürüzsüz dönüşümleri vardır. Her $f \in B$ için $v_1(f), \dots, v_n(f)$ vektörleri $\mathbb{R}^n$'nin bir tabanıdır ve
$$ \Psi(\varphi, f) = g^{\tau}(\sigma(f)) , \quad \tau = \sum_j\frac{\varphi_j}{2\pi}v_j(f) , \qquad F(\Psi(\varphi, f)) = f , $$ {#eq:larn-family}
bir $\Psi \colon T^n \times B \to W$ difeomorfizması tanımlar. Demek ki $f \in B$ olan her $W \cap M_f$, $M_f$'nin bir regüler bileşenidir ve bir tordur.
:::

::: proof
*Akışları tam olan bir küme.* @lem:larn-regular-component gereğince $\mathcal{T}$, $M_{f^0}$'da açıktır. Kompakttır, dolayısıyla $\bar V$ kapanışı kompakt olan ve $\bar V \cap M_{f^0} = \mathcal{T}$ koşulunu sağlayan bir $V$ açık komşuluğu vardır. $V$ kümesi, bütün noktaları regüler olacak kadar küçük olabilir. $\lvert F - f^0\rvert$ sürekli fonksiyonunun $\partial V = \bar V \setminus V$ kompakt kümesi üzerinde sıfırı yoktur. Demek ki orada bir $\delta > 0$ sayısından küçük değildir. $B$, $f^0$ etrafındaki $\delta$ yarıçaplı açık yuvar ve $W_0 = V \cap F^{-1}(B)$ olsun. $f \in B$ için $M_f \cap V = M_f \cap \bar V$ kümesi kompakttır. $X_{F_i}$'nin $M_f \cap V$'de başlayan bir integral eğrisi $f$ değerini korur. Demek ki $\partial V$'ye ulaşamaz ve kompakt bir kümede kalır. @prop:vff-escape gereğince bütün zamanlar için vardır. Demek ki $X_{F_i}$ alanları $W_0$ manifoldu üzerinde tamdır. Değişmelidirler ve @prop:larn-action önermesindeki gibi, $\mathbb{R}^n$'nin $W_0$ üzerinde $F$'yi koruyan bir $g^\tau$ etkisini verirler.

*Bir kesit.* $F$, $x_0 \in \mathcal{T}$'de bir batırmadır. @thm:sie-submersion-sections gereğince, daha küçük bir $B$ yuvarı için, $F(\sigma(f)) = f$ ve $\sigma(f^0) = x_0$ olan pürüzsüz bir $\sigma \colon B \to W_0$ vardır. Şu alınsın:
$$ G \colon \mathbb{R}^n \times B \to W_0 , \qquad G(\tau, f) = g^\tau(\sigma(f)) . $$
O zaman $dG(\partial_{\tau_i}) = X_{F_i}$'dir. Bu $n$ vektör bağımsızdır ve $dF$'nin çekirdeğindedir; $dF(dG(\partial_{f_i})) = e_i$'dir. Demek ki $dG$ tersinirdir ve $G$ bir yerel difeomorfizmadır. $W$ onun açık görüntüsü olsun. $\sigma(f)$'nin $W \cap M_f$ yörüngesi, @lem:larn-open-orbit lemmasının ispatı gereğince, $M_f \cap V$'de açıktır. $M_f \cap V$'deki tümleyeni yörüngelerin bir birleşimidir, dolayısıyla o da açıktır. Dolayısıyla $W \cap M_f$ kompakt ve bağlantılıdır ve $M_f$'nin bir bileşenidir. @thm:larn-tori gereğince bir tordur ve $\Gamma(f) = \{\tau \mid G(\tau, f) = \sigma(f)\}$ bir kafestir.

*Pürüzsüz bir taban.* $v_1, \dots, v_n$, $\Gamma(f^0)$'ın bir tabanı olsun. $(v_j, f^0)$'ın yakınında $G$ dönüşümünün pürüzsüz bir tersi vardır. Bu tersin $\sigma(f)$'deki değeri $(v_j(f), f)$ biçimindedir ve $v_j(f)$, $v_j(f^0) = v_j$ ve $v_j(f) \in \Gamma(f)$ ile pürüzsüzdür. Daha küçük bir $B$ için $v_j(f)$ vektörleri bağımsızdır.

$B$ yeterince küçükse $\Gamma(f)$'yi üretirler. Aksi hâlde $f^k \to f^0$ ve $v_j(f^k)$'lerin tam sayı katsayılı bileşimleri olmayan $\tau^k \in \Gamma(f^k)$ vardır. $\lvert c_j^k\rvert \le \frac12$ ile $\tau^k = \sum_jc_j^kv_j(f^k)$ olana kadar tam sayı katsayılı bileşimler çıkarın. Yine $\tau^k \ne 0$'dır. Bir alt dizi, $\lvert c_j\rvert \le \frac12$ olan bir $\tau = \sum_jc_jv_j$'ye yakınsar. Süreklilik gereğince $\tau \in \Gamma(f^0)$'dır, dolayısıyla $c_j$'ler tam sayıdır ve $\tau = 0$'dır. Ama $G$, $(0, f^0)$'ın yakınında birebirdir ve $\tau^k \to 0$ ile $G(\tau^k, f^k) = \sigma(f^k) = G(0, f^k)$'dir. Demek ki büyük $k$'ler için $\tau^k = 0$'dır; bu bir çelişkidir.

*Dönüşüm.* $\Psi$ iyi tanımlıdır ve, @thm:larn-tori teoreminin ispatındaki gibi, bir yerel difeomorfizmadır. Örtendir. $f = F(\Psi(\varphi, f))$ olduğundan ve $v_j(f)$, $\Gamma(f)$'nin bir tabanı olduğundan birebirdir.
:::

Üzerinde yalnızca $\varphi_j$'nin değiştiği $\gamma_j(f)$ eğrileri şimdi $f$ ile pürüzsüz biçimde hareket eder. Demek ki etkiler $B$ üzerinde $I_j(f)$ pürüzsüz fonksiyonlarıdır.

::: lemma lem:larn-actions-independent (Etkiler koordinatlardır) {lean="none: the proof needs a smooth family of invariant tori, which Mathlib does not have"}
@lem:larn-neighbor-tori lemmasındaki durumda, $W$ üzerinde $\omega = -d\lambda$ olsun. O zaman
$$ \frac{\partial I_j}{\partial f_i}(f) = \frac1{2\pi}v_j^i(f) , $$ {#eq:larn-action-derivative}
burada $v_j^i$, $v_j$'nin $i$'inci bileşenidir. Özel olarak $\det(\partial I_j/\partial f_i) \ne 0$'dır ve $W$ üzerinde $I_j \circ F$'nin Hamilton alanının akışı $\varphi_j \mapsto \varphi_j + s$'dir. Periyodu $2\pi$'dir.
:::

::: proof
$\Psi^*\lambda = \sum_jb_j\,d\varphi_j + \sum_ic_i\,df_i$ yazın. @eq:larn-family gereğince $\Psi$, $\partial_{\varphi_j}$'yi $\frac1{2\pi}\sum_iv_j^iX_{F_i}$'ye götürür. Her $w$ vektörü için $\omega(X_{F_l}, w) = dF_l(w)$'dir ve $dF_l(d\Psi(\partial_{f_i}))$, $l = i$ için $1$, aksi hâlde $0$'dır. Demek ki
$$ \frac1{2\pi}v_j^i = (\Psi^*\omega)(\partial_{\varphi_j}, \partial_{f_i}) = -d(\Psi^*\lambda)(\partial_{\varphi_j}, \partial_{f_i}) = \frac{\partial b_j}{\partial f_i} - \frac{\partial c_i}{\partial\varphi_j} . $$ {#eq:larn-action-computation}
$\varphi_j$ üzerinden $0$'dan $2\pi$'ye ortalama alın. $c_i$ periyodik olduğundan son terim $0$ verir ve $b_j$'nin ortalaması $I_j$'dir. Bu, @eq:larn-action-derivative eşitliğini ispatlar. $v_j$ vektörleri bağımsızdır, dolayısıyla determinant $0$ değildir. Son olarak, $I_j \circ F$'nin Hamilton alanı $\sum_i\frac{\partial I_j}{\partial f_i}X_{F_i} = \frac1{2\pi}\sum_iv_j^iX_{F_i}$'dir; bu da $\partial_{\varphi_j}$'dir.
:::

İntegrallerin bütün fonksiyonları arasında, açıların bütün seçimleri için etkiler, sabitler farkıyla, tam olarak akışlarının her yörünge üzerindeki en küçük periyodu $2\pi$ olanlardır. Bu, tanımdaki $\frac1{2\pi}$ çarpanını açıklar.

::: pitfall pit:larn-primitive (İlkel önemlidir)
$\lambda$ yerine, kapalı bir $\beta$ formuyla $\lambda + \beta$ konursa $I_j$, $\frac1{2\pi}\oint_{\gamma_j}\beta$ kadar değişir. $\gamma_j(f)$ eğrileri homotop olduğundan (@thm:drc-homotopy-invariance) bu, $B$ üzerinde bir sabittir. $0$'dan farklı olabilir: $T^*S^1$ silindiri ve $\beta = d\varphi$ için $1$'dir. Demek ki etkiler, sabitler ve $\mathrm{GL}_n(\mathbb{Z})$ farkıyla belirlenir. $\omega$'nın yalnızca kapalı olduğu genel bir $N$ üzerinde, sonraki kısım $\mathcal{T}$'nin yakınında bir ilkel bulur.
:::

::: check chk:larn-actions
1. $T^*S^1$ üzerinde $H = M^2/(2mr_0^2)$ için, $\lambda = M\,d\theta$ ile, $M = \text{sabit}$ düzeyinin etkisini bulun.
2. İki osilatörün $F_i = f_i$ toru için $\nu_1 = \nu_2 = 1$'dir. $H = F_1 + F_2$'nin bir yörüngesi üzerinden $\oint\lambda$ nedir?
3. $\gamma_1$'in yönü ters çevrilirse etkilere ne olur?
:::
