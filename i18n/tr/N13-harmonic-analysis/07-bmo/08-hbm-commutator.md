---
title: "Komütatörler"
source: content/N13-harmonic-analysis/07-bmo/08-hbm-commutator.md
source_hash: "417eca93"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$b$ ile çarpıp $T$'yi uygularken sıra ne kadar önemlidir? $T = H$ için farkın çekirdeği $\frac1\pi \cdot \frac{b(x) - b(y)}{x - y}$'dir. Farkın sınırlı olmasının kesin koşulu $b \in \mathrm{BMO}$'dur.

$T$ bir Calderón-Zygmund operatörü ve $b \in \mathrm{BMO}(\mathbb{R}^n)$ olsun. $L^\infty_c$, sınırlı bir kümenin dışında $0$ olan sınırlı $f$ fonksiyonlarının uzayı olsun. Şu operatöre $b$ ile alınan **fonksiyonla komütatör** (commutator with the function) denir:
$$ [b, T] f = b \, Tf - T(b f) \qquad (f \in L^\infty_c) . $$ {#eq:hbm-commutator}
@cor:hbm-lp-norms gereğince, bütün $m < \infty$'lar için $b f \in L^m$'dir ve $b$, her küpün $L^m$'sindedir. Demek ki $T(bf)$ ve $Tf$, $L^2$'dedir ve $[b, T] f$ yerel integrallenebilirdir. Bir $c$ sabiti için $[b + c, T] = [b, T]$'dir.

::: example ex:hbm-commutator-x ($x$ ile çarpma)
$n = 1$, $b(x) = x$ ve $T = H$ olsun. $x Hf(x)$ ve $H(y f)(x)$'in @eq:hht-pointwise integrallerinin farkı şudur:
$$ [b, H] f(x) = \lim_{\varepsilon \to 0} \frac1\pi \int_{|x - y| > \varepsilon} \frac{x - y}{x - y} \, f(y) \, dy = \frac1\pi \int f \, dy . $$ {#eq:hbm-commutator-x}
Çekirdek $\frac1\pi$ sabitidir ve sonuç sabit bir fonksiyondur. Demek ki $x$ ile komütatör, $p < \infty$ olan hiçbir $L^p$ üzerinde sınırlı değildir. $x$ fonksiyonu BMO'da değildir.
:::

::: lemma lem:hbm-commutator-sharp (Noktasal sınır) {lean="none: new; Mathlib has no singular integrals and no sharp function"}
$T$, sabitleri $A$ ve $\delta$ olan bir Calderón-Zygmund operatörü, $b \in \mathrm{BMO}(\mathbb{R}^n)$ ve $1 < s < \infty$ olsun. $M_s g = (M |g|^s)^{1/s}$ olsun. Yalnızca $n$, $\delta$ ve $s$'ye bağlı öyle bir $C$ vardır ki bütün $f \in L^\infty_c$ ve bütün $x$'ler için
$$ ([b, T] f)^\#(x) \le C \, \lVert b \rVert_{\mathrm{BMO}} \, \big( M_s(Tf)(x) + A \, M_s f(x) \big) . $$ {#eq:hbm-commutator-sharp}
:::

::: proof
$Q$, $x \in Q$ olan, merkezi $z$ olan bir küp olsun. $Q^*$, Kısım 7.4'teki gibi $2 \sqrt n \, Q$ olsun ve $\beta = b_{Q^*}$ olsun. $[b, T] = [b - \beta, T]$ olduğundan, $g_1 = (b - \beta) \, Tf$, $g_2 = T((b - \beta) f 1_{Q^*})$ ve $g_3 = T((b - \beta) f 1_{\mathbb{R}^n \setminus Q^*})$ ile $[b, T] f = g_1 - g_2 - g_3$'tür. Bir $c$ sabiti için $|g_1|$, $|g_2|$ ve $|g_3 - c|$'nin $Q$ üzerindeki ortalamalarını sınırlarız. O zaman @eq:hbm-any-constant iddiayı verir. $|b - \beta|^m$'nin $Q$ ve $Q^*$ üzerindeki ortalamaları @cor:hbm-lp-norms gereğince en çok $C_m \lVert b \rVert_{\mathrm{BMO}}^m$'dir. $Q$ ve $2^k Q^*$ küpleri, $x$ çevresinde benzer büyüklükteki yuvarların içindedir. Demek ki $|g|^s$'nin bunların her biri üzerindeki ortalaması en çok $C \, M_s g(x)^s$'dir.

*$g_1$ terimi.* $s'$ ve $s$ ile Hölder eşitsizliği gereğince $|g_1|$'in $Q$ üzerindeki ortalaması en çok $C \lVert b \rVert_{\mathrm{BMO}} \, M_s(Tf)(x)$'tir.

*$g_2$ terimi.* $q = \frac{1 + s}{2}$ olsun, böylece $1 < q < s$'dir, ve $\frac1q = \frac1m + \frac1s$ olsun. $T$ operatörü @eq:hcz-weak-lp gereğince $L^q$ üzerinde bir $CA$ sabitiyle sınırlıdır. Demek ki $|g_2|$'nin $Q$ üzerindeki ortalaması en çok şudur:
$$ |Q|^{-1/q} \lVert g_2 \rVert_q \le C A \, |Q|^{-1/q} \Big( \int_{Q^*} |b - \beta|^q |f|^q \, dy \Big)^{1/q} \le C' A \, \lVert b \rVert_{\mathrm{BMO}} \, M_s f(x) , $$
burada $\frac mq$ ve $\frac sq$ üsleriyle Hölder eşitsizliğini kullandık.

*$g_3$ terimi.* $c = \int_{\mathbb{R}^n \setminus Q^*} K(z, y) (b(y) - \beta) f(y) \, dy$ olsun. Bu, $f \in L^\infty_c$ olduğundan yakınsar. @prop:hcz-kernel-formula ve @def:hcz-kernel tanımının 3. koşulu gereğince hemen her $w \in Q$ şunu sağlar:
$$ |g_3(w) - c| \le A \Big( \frac{\sqrt n \, \ell(Q)}{2} \Big)^\delta \int_{\mathbb{R}^n \setminus Q^*} \frac{|b(y) - \beta| \, |f(y)|}{|y - z|^{n+\delta}} \, dy . $$
$2^{k+1} Q^* \setminus 2^k Q^*$ üzerinde $|y - z| \ge 2^k \sqrt n \, \ell(Q)$'dur. Demek ki sağ taraf en çok şudur:
$$ C A \sum_{k=0}^\infty 2^{-k \delta} \, \frac{1}{|2^{k+1} Q^*|} \int_{2^{k+1} Q^*} |b - \beta| \, |f| \, dy . $$
@eq:hbm-drift gereğince $b_{2^{k+1} Q^*}$ ile $\beta$'nın farkı en çok $2^n (k + 1) \lVert b \rVert_{\mathrm{BMO}}$'dur. Hölder eşitsizliğiyle $k$'inci ortalama en çok $C (k + 2) \, \lVert b \rVert_{\mathrm{BMO}} \, M_s f(x)$'tir. $k$ üzerinden toplam yakınsar.
:::

::: theorem thm:hbm-commutator (BMO fonksiyonlarıyla komütatörler) {lean="none: new; Mathlib has no singular integrals and no BMO"}
$T$, sabitleri $A$ ve $\delta$ olan bir Calderón-Zygmund operatörü, $b \in \mathrm{BMO}(\mathbb{R}^n)$ ve $1 < p < \infty$ olsun. Yalnızca $n$, $\delta$ ve $p$'ye bağlı, şunu sağlayan bir $C$ vardır:
$$ \lVert [b, T] f \rVert_p \le C A \, \lVert b \rVert_{\mathrm{BMO}} \lVert f \rVert_p \qquad (f \in L^\infty_c) . $$ {#eq:hbm-commutator-bound}
Demek ki $[b, T]$'nin $L^p(\mathbb{R}^n)$'ye, aynı sınırla, yalnız bir sınırlı genişlemesi vardır.
:::

@thm:hbm-fefferman-stein teoremini kullanmak için önce $[b, T] f$'nin, $p_0 \le p$ olan bir $L^{p_0}$'da olduğunu bilmeliyiz. Bu yüzden sınırlı $b$ ile başlarız.

::: proof
*Sınırlı $b$.* $f \in L^\infty_c$ ve $s = \frac{1 + p}{2}$ olsun, böylece $1 < s < p$'dir. $f$ ve $bf$, $L^p$'de olduğundan @eq:hcz-weak-lp, $[b, T] f \in L^p$ olduğunu gösterir. Demek ki $p_0 = p$ ile @thm:hbm-fefferman-stein ve @lem:hbm-commutator-sharp şunu verir:
$$ \lVert [b, T] f \rVert_p \le C \lVert ([b, T] f)^\# \rVert_p \le C' \lVert b \rVert_{\mathrm{BMO}} \big( \lVert M_s(Tf) \rVert_p + A \lVert M_s f \rVert_p \big) . $$
$\frac ps > 1$ olduğundan maksimal teorem $\lVert M_s g \rVert_p = \lVert M |g|^s \rVert_{p/s}^{1/s} \le C'' \lVert g \rVert_p$ verir. $\lVert Tf \rVert_p \le CA \lVert f \rVert_p$ ile @eq:hbm-commutator-bound eşitsizliğini elde ederiz. Sabit $b$'ye yalnızca $\lVert b \rVert_{\mathrm{BMO}}$ yoluyla bağlıdır.

*Gerçek $b$.* $b_N = \max(-N, \min(b, N))$ olsun. @eq:hbm-lipschitz gereğince $\lVert b_N \rVert_{\mathrm{BMO}} \le 2 \lVert b \rVert_{\mathrm{BMO}}$'dur. $bf \in L^2$ olduğundan baskın yakınsaklık $L^2$'de $b_N f \to b f$ verir. Demek ki $L^2$'de, bir alt dizi için de hemen her yerde, $T(b_N f) \to T(b f)$'dir. Ayrıca her noktada $b_N \, Tf \to b \, Tf$'dir. Demek ki alt dizi için hemen her yerde $[b_N, T] f \to [b, T] f$'dir ve Fatou lemması, sabitin iki katıyla, @eq:hbm-commutator-bound eşitsizliğini verir.

*Karmaşık $b$.* $\operatorname{Re} b$ ve $\operatorname{Im} b$'nin yarı normları en çok $\lVert b \rVert_{\mathrm{BMO}}$'dur. İki sınırı toplayın. $L^\infty_c$ uzayı $L^p$'de yoğundur, dolayısıyla @thm:cmpl-extension genişlemeyi verir.
:::

$b \in \mathrm{BMO}$ koşulu aynı zamanda gereklidir. $H$ için bu, @eq:hbm-commutator-x eşitliğinden çıkar.

::: proposition prop:hbm-commutator-converse (Hilbert dönüşümü için karşıt) {lean="none: new; Mathlib has no Hilbert transform"}
$b \in L^1_{\mathrm{loc}}(\mathbb{R})$ ve $B_0 \ge 0$ olsun ve bütün $f \in L^\infty_c$'ler için $\lVert b \, Hf - H(bf) \rVert_2 \le B_0 \lVert f \rVert_2$ olsun. O zaman $b \in \mathrm{BMO}(\mathbb{R})$ ve $\lVert b \rVert_{\mathrm{BMO}} \le \frac{\pi}{\sqrt 3} B_0$'dır.
:::

Burada $bf \in L^1$'dir ve $H(bf)$, Bölüm 3'ün hemen her yerde tanımlı olan fonksiyonudur. İspat @exr:hbm-commutator-converse alıştırmasıdır. $\mathbb{R}^n$'de, $b$'nin bütün Riesz dönüşümleriyle komütatörleri $L^2$ üzerinde sınırlıysa aynısı doğrudur [@coifmanrochbergweiss1976].

## VMO ve kompakt komütatörler

$b \in C_c^\infty$ için komütatör kompakttır; bu fonksiyonların kapanışı için de öyledir.

::: definition def:hbm-vmo (Sıfıra giden ortalama salınım) {lean="none: Mathlib has no functions of bounded mean oscillation"}
**VMO** ya da $\mathrm{VMO}(\mathbb{R}^n)$ uzayı, $C_c^\infty(\mathbb{R}^n)$'nin $\mathrm{BMO}(\mathbb{R}^n)$'deki kapanışıdır. Elemanlarında **sıfıra giden ortalama salınım** (vanishing mean oscillation) vardır.
:::

$g$ kompakt destekli ve sürekli olsun ve $\varphi_\varepsilon$ bir yumuşatıcı olsun. O zaman $g * \varphi_\varepsilon \in C_c^\infty$'dur ve $g$ düzgün sürekli olduğundan düzgün olarak $g$'ye yakınsar. Demek ki $g \in \mathrm{VMO}$'dur. $b \in \mathrm{VMO}$ için $Q$ üzerindeki ortalama salınım üç durumda $0$'a yakınsar: $\ell(Q) \to 0$ iken, $\ell(Q) \to \infty$ iken ve büyüklüğü sabit tutulup sonsuza giden küpler için. Her limit $Q$'nun öteki verilerine göre düzgündür. $b \in C_c^\infty$ için ortalama salınım hem en çok $\sqrt n \, \ell(Q) \sup |\nabla b|$ hem de en çok $2 \lVert b \rVert_1 / |Q|$'dur ve desteğin dışındaki küpler için $0$'dır. BMO'da bir yaklaşım, iddiayı bütün $b \in \mathrm{VMO}$'lar için verir. Tersine, bu üç limiti sağlayan bir BMO fonksiyonu VMO'dadır [@uchiyama1978].

::: pitfall
Sarason'ın makalesinde ve başka kitaplarda VMO adı, yalnızca birinci limitin istendiği daha büyük uzay demektir [@sarason1975]. $\mathbb{R}^n$ üzerinde iki uzay farklıdır. $\sin x$ fonksiyonu sınırlı ve düzgün süreklidir, dolayısıyla küçük aralıklar üzerindeki ortalama salınımı küçüktür. Ama $g \in C_c^\infty(\mathbb{R})$ olsun ve $g = 0$ olan, $2\pi$ uzunluğunda bir aralık alın. Orada $\sin x - g$'nin ortalama salınımı $\frac{1}{2\pi} \int_0^{2\pi} |\sin x| \, dx = \frac2\pi$'dir. Demek ki $\sin x$'in $C_c^\infty$'a BMO'daki uzaklığı en az $\frac2\pi$'dir.
:::

::: example ex:hbm-vmo (Her boşlukta bir fonksiyon)
*Sınırlı ve VMO'da değil.* $f(x) = \sin(\log |x|)$ olsun. $r = e^{-2\pi k}$ için $f(rx) = f(x)$'tir. Demek ki $(0, r)$ üzerindeki ortalama salınım bütün $k$'ler için aynı sayıdır ve bu sayı $0$ değildir. $r \to 0$ olduğundan $f$ VMO'da değildir.

*VMO'da ve sınırlı değil.* $L(x) = \log \frac{1}{|x|}$ olsun ve $|x| < \frac1e$ için $f = \log L$, başka yerde $f = 0$ olsun. $N > 0$ için $f_N = \min(f, N)$ olsun. Bu, kompakt destekli ve süreklidir, dolayısıyla $f_N \in \mathrm{VMO}$'dur. $\Lambda = e^N$ ile $f - f_N = \kappa(L)$'dir; burada $s > 0$ için $\kappa(s) = \max(\log \frac s\Lambda, 0)$, $s \le 0$ için $\kappa(s) = 0$'dır. $\kappa$ fonksiyonunun eğimi $s > \Lambda$ için $\frac1s \le \frac1\Lambda$, $s < \Lambda$ için $0$'dır. Demek ki @eq:hbm-lipschitz eşitsizliği $\lVert f - f_N \rVert_{\mathrm{BMO}} \le \frac2\Lambda \lVert \log |x| \rVert_{\mathrm{BMO}} \to 0$ verir ve $f \in \mathrm{VMO}$'dur.
:::

@fig:hbm-spaces bu iki fonksiyonu ve iki tane daha gösteriyor.

::: figure fig:hbm-spaces {fig=n13-hbm-spaces width=0.95}
$(-1, 1)^n$ küpüne kısıtlamaların uzayları, her boşlukta bir fonksiyonla. $L^\infty$ ve VMO, BMO'nun içindedir ve ikisinden hiçbiri ötekini içermez. BMO her $p < \infty$ için küpün $L^p$'sinin içindedir. $\log \log \frac{1}{|x|}$ fonksiyonunun yerine, @ex:hbm-vmo içindeki gibi, $|x| \ge \frac1e$ için $0$ konmuştur.
:::

::: corollary cor:hbm-compact (Kompakt komütatörler) {lean="none: new; Mathlib has no singular integrals and no VMO"}
$T$ bir Calderón-Zygmund operatörü, $b \in \mathrm{VMO}(\mathbb{R}^n)$ ve $1 < p < \infty$ olsun. O zaman $[b, T]$, $L^p(\mathbb{R}^n)$ üzerinde kompakt bir operatördür.
:::

::: proof
*İndirgeme.* $b_i \in C_c^\infty$ olsun ve BMO'da $b_i \to b$ olsun. @thm:hbm-commutator gereğince $L^p$ üzerindeki operatör normunda $[b_i, T] \to [b, T]$'dir. @prop:fred-ideal gereğince kompakt operatörlerin bir limiti kompakttır. Demek ki $b \in C_c^\infty$ olsun ve $G = \sup |\nabla b|$ olsun.

*Çekirdek.* $f \in L^\infty_c$ ve hemen her $x$ için şunu gösteririz:
$$ [b, T] f(x) = \int k(x, y) f(y) \, dy , \qquad k(x, y) = (b(x) - b(y)) \, K(x, y) . $$ {#eq:hbm-commutator-kernel}
İntegral mutlak yakınsar, çünkü $|k(x, y)| \le G A \, |x - y|^{1 - n}$'dir. $Df$ iki tarafın farkı olsun. $\mathbb{R}^n$'yi kenarı $h$ olan $P$ küplerine bölün. @prop:hcz-kernel-formula önermesini $f 1_{\mathbb{R}^n \setminus 3P}$'ye ve $b f 1_{\mathbb{R}^n \setminus 3P}$'ye uygularız. Bu, $P$ üzerinde hemen her yerde $D(f 1_{\mathbb{R}^n \setminus 3P}) = 0$ verir. Demek ki orada $Df = D(f 1_{3P})$'dir. $b$'den $P$'nin merkezindeki değerini çıkarırsak @eq:hbm-commutator-kernel eşitliğinin hiçbir tarafı değişmez. Bundan sonra $3P$ üzerinde $|b| \le C G h$'dir. Demek ki $T$'nin $L^2$ üzerindeki sınırı ve $P \times 3P$ üzerindeki $k$ için @prop:hip-schur, $\lVert Df \rVert_{L^2(P)} \le C G A h \, \lVert f 1_{3P} \rVert_2$ verir. Kareleri bütün $P$'ler üzerinden toplayın. Her nokta, sıfır ölçülü kümeler farkıyla, $3P$ küplerinin en çok $3^n$ tanesinin içindedir, dolayısıyla $\lVert Df \rVert_2 \le C' G A h \, \lVert f \rVert_2$'dir. Bu, bütün $h > 0$ için geçerlidir, dolayısıyla $Df = 0$'dır.

*Çekirdeğin üç parçası.* $0 < \varepsilon < 1 < R$ olsun ve $|x - y| \le \varepsilon$, $|x - y| > R$ ve $\varepsilon < |x - y| \le R$ olan parçalar için $k = k_1 + k_2 + k_3$ yazın. $|k_1|$'in $x$ üzerinden ya da $y$ üzerinden integrali en çok $C G A \varepsilon$'dur. @prop:hip-schur gereğince $k_1$ çekirdekli operatörün $L^p$ üzerindeki normu en çok bu kadardır.

$k_2$ için $|k_2| \le A |x - y|^{-n} (|b(x)| + |b(y)|)$'yi kullanırız. $|w|^{-n}$'nin $L^m(|w| > R)$'deki normu $C_m R^{-n/m'}$'dür. Demek ki Hölder ve Minkowski eşitsizlikleri gereğince $k_2$ çekirdekli operatörün normu en çok $C A \, (R^{-n/p} \lVert b \rVert_p + R^{-n/p'} \lVert b \rVert_{p'})$'dür.

$k_3$ fonksiyonu sınırlıdır ve bir $E$ küpü için $E \times E$'nin dışında $0$'dır. $m = \max(p, p')$ olsun. Bir $a$ çekirdeği $E \times E$'nin dışında $0$ ise Hölder eşitsizliği, operatörünün $L^p$ üzerindeki normunu $C_E \lVert a \rVert_{L^m(E \times E)}$ ile sınırlar. @thm:lsp-dense gereğince $L^m(E \times E)$'de $a_i \to k_3$ olan basamak fonksiyonları vardır. Bir basamak fonksiyonu $u(x) v(y)$ çarpımlarının sonlu bir toplamıdır, dolayısıyla operatörü [[finite-rank-operator|sonlu ranklıdır]] ve kompakttır. Buradan $k_3$ çekirdekli operatör kompakttır.

Demek ki @eq:hbm-commutator-kernel, $L^p$ üzerinde sınırlı bir operatör tanımlar ve bu, $[b, T]$'nin genişlemesidir. $\varepsilon \to 0$ ve $R \to \infty$ iken $k_3$'lerin operatörleri ona normda yakınsar. Demek ki kompakttır.
:::

Daha büyük uzay için sonuç geçersizdir. Doğru üzerinde $b(x) = \sin x$ olsun. $b$'nin periyodu $2\pi$ olduğundan ve $H$ ötelemelerle değişmeli olduğundan $[b, H]$, $2 \pi$ kadar ötelemeyle değişmelidir. $\lVert b \rVert_{\mathrm{BMO}} > 0$ olduğundan @prop:hbm-commutator-converse gereğince $0$ değildir. $f \in L^\infty_c$, $g = [b, H] f \ne 0$ olan bir fonksiyon olsun ve $f_k(x) = f(x - 2 \pi k)$ olsun. $(f_k)$ dizisi $L^p$'de sınırlıdır ve $[b, H] f_k = g(\cdot - 2\pi k)$'dir. $|k - l| \to \infty$ iken $g(\cdot - 2 \pi k) - g(\cdot - 2 \pi l)$'nin $L^p$'deki normu $2^{1/p} \lVert g \rVert_p$'ye yakınsar. Demek ki hiçbir alt dizi yakınsamaz ve $[b, H]$ kompakt değildir.

VMO'nun kullandığımız tanımıyla @cor:hbm-compact sonucunun karşıtı doğrudur: $[b, H]$, $L^2(\mathbb{R})$ üzerinde kompaktsa $b \in \mathrm{VMO}(\mathbb{R})$'dir [@uchiyama1978]. @exr:hbm-compact-converse üç limiti ispatlar.

::: check chk:hbm-commutator
1. $T = I$ için $[b, T]$ nedir? Bu, @lem:hbm-commutator-sharp ile uyumlu mudur?
2. @thm:hbm-commutator teoreminin ispatı neden sınırlı $b$ ile başlar?
3. $\log |x|$'in $\mathrm{VMO}(\mathbb{R})$'de olmadığını gösterin.
:::
