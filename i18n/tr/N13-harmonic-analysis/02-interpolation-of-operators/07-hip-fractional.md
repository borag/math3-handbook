---
title: "Kesirli integrasyon"
source: content/N13-harmonic-analysis/02-interpolation-of-operators/07-hip-fractional.md
source_hash: "704d4391"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$0 < a < n$ olsun. Şu operatörü inceleriz:
$$ T_a f(x) = \int_{\mathbb{R}^n} \frac{f(y)}{|x - y|^{n - a}} \, dy . $$ {#eq:hip-fractional}
$n = 3$ ve $a = 2$ için bu, bir sabit farkıyla, $f$ yük yoğunluğunun elektrik potansiyelidir. $|x|^{a - n}$ çekirdeği zayıf $L^{n/(n-a)}$'dadır ve hiçbir $L^r$'de değildir, dolayısıyla Young eşitsizliği uygulanmaz. $T_a$, hangi $p$ ve $q$ için $L^p$'den $L^q$'ya sınırlıdır? Ölçekleme tek bir aday bırakır.

::: example ex:hip-scaling (Yeniden ölçeklenmiş tümsek)
$f \ge 0$ bir tümsek, yani kompakt destekli, sürekli ve $0$ olmayan bir fonksiyon olsun ve $\lambda > 0$ için $f_\lambda(x) = f(\lambda x)$ olsun. $y \mapsto y / \lambda$ değişken değiştirmesi $T_a f_\lambda(x) = \lambda^{-a} (T_a f)(\lambda x)$ verir. Demek ki
$$ \frac{\lVert T_a f_\lambda \rVert_q}{\lVert f_\lambda \rVert_p} = \lambda^{-a - \frac nq + \frac np} \, \frac{\lVert T_a f \rVert_q}{\lVert f \rVert_p} . $$
$\lambda$'nın üssü $0$ değilse oran sınırsızdır. Demek ki bir sınır yalnızca $\frac1q = \frac1p - \frac an$ ise geçerli olabilir.
:::

Hedberg'in bu sınır için ispatı, $T_a f$'yi her noktada maksimal fonksiyonla karşılaştırır.

::: lemma lem:hip-hedberg (Hedberg eşitsizliği) {lean="none: Mathlib has the maximal function but no fractional integrals"}
$0 < a < n$, $1 \le p < \frac na$ ve $f \in L^p(\mathbb{R}^n)$ olsun. O zaman her $x \in \mathbb{R}^n$ için
$$ \int_{\mathbb{R}^n} \frac{|f(y)|}{|x - y|^{n - a}} \, dy \le C \, \lVert f \rVert_p^{\frac{ap}{n}} \, Mf(x)^{1 - \frac{ap}{n}} , \qquad C = \frac{n \omega_n}{a} + B , $$ {#eq:hip-hedberg}
burada $p > 1$ için $B = \big( \frac{n \omega_n}{(n - a) p' - n} \big)^{1/p'}$ ve $p = 1$ için $B = 1$'dir.
:::

::: proof
İntegrali bir $r$ yarıçapında keseriz. Maksimal fonksiyon yakın parçayı, $f$'nin normu uzak parçayı sınırlar (@fig:hip-hedberg).

*Yakın parça.* $y \ne 0$ için $|y|^{a-n} = (n - a) \int_{|y|}^\infty s^{a - n - 1} \, ds$'dir. Tonelli teoremi gereğince
$$ \int_{B_r(0)} |f(x - y)| \, |y|^{a - n} \, dy = (n - a) \int_0^\infty s^{a - n - 1} \int_{\{|y| < \min(r, s)\}} |f(x - y)| \, dy \, ds . $$
İçteki integral en çok $\omega_n \min(r, s)^n \, Mf(x)$'tir. Demek ki yakın parça en çok şudur:
$$ (n - a) \, \omega_n \, Mf(x) \Big( \int_0^r s^{a-1} \, ds + r^n \int_r^\infty s^{a-n-1} \, ds \Big) = \frac{n \omega_n}{a} \, r^a \, Mf(x) . $$

*Uzak parça.* $p = 1$ için en çok $r^{a-n} \lVert f \rVert_1$'dir. $p > 1$ için Hölder eşitsizliğini ve kutupsal koordinatları kullanırız. $p < \frac na$ koşulu $(n - a) p' > n$ olduğunu söyler, dolayısıyla
$$ \int_{\{|y| \ge r\}} |f(x - y)| \, |y|^{a-n} \, dy \le \lVert f \rVert_p \Big( n \omega_n \int_r^\infty s^{(a - n) p' + n - 1} \, ds \Big)^{1/p'} = B \, r^{a - \frac np} \lVert f \rVert_p . $$

*Yarıçap.* $Mf(x) = 0$ ise hemen her yerde $f = 0$'dır ve $Mf(x) = \infty$ ise ispatlanacak bir şey yoktur. Değilse $r^{n/p} = \lVert f \rVert_p / Mf(x)$ olan $r$'yi seçin. O zaman $r^a Mf(x)$ ve $r^{a - n/p} \lVert f \rVert_p$'nin ikisi de $\lVert f \rVert_p^{ap/n} Mf(x)^{1 - ap/n}$'ye eşittir.
:::

::: figure fig:hip-hedberg {fig=n13-hip-hedberg width=0.75}
$n = 1$, $a = \frac12$, $p = \frac43$, $f = 1_{[-1, 1]}$ ve $x = 0$ için ispatın iki sınırı. Yakın parça en çok $4 r^{1/2}$, uzak parça en çok $2 r^{-1/4}$'tür. Toplam $r = 4^{-4/3} = 0.157$'de en küçüktür. Orada $4.762$'dir. İntegral $4$'tür.
:::

::: theorem thm:hip-hls (Hardy-Littlewood-Sobolev eşitsizliği) {lean="none: Mathlib has the Gagliardo-Nirenberg-Sobolev inequality but no fractional integrals"}
$0 < a < n$, $1 \le p < \frac na$ ve $\frac1q = \frac1p - \frac an$ olsun. $f \in L^p(\mathbb{R}^n)$ için @eq:hip-fractional içindeki integral hemen her $x$ için mutlak yakınsar. Sıradaki sınırlar, yalnızca $n$, $a$ ve $p$'ye bağlı olan bir $C$ sabitiyle geçerlidir.

1. $p > 1$ ise $\lVert T_a f \rVert_q \le C \lVert f \rVert_p$'dir.
2. $p = 1$ ise $q = \frac{n}{n - a}$ ve $\lVert T_a f \rVert_{q,\infty} \le C \lVert f \rVert_1$'dir.
:::

::: proof
$Mf$ maksimal fonksiyonu hemen her yerde sonludur, dolayısıyla integral orada @lem:hip-hedberg gereğince yakınsar. $C_1$ lemmanın sabiti olsun. $p$ ile $q$ arasındaki bağıntı $1 - \frac{ap}{n} = \frac pq$ olduğunu söyler.

1. @eq:hip-hedberg eşitsizliğinin $q$'uncu kuvvetini alır ve integralleriz:
$$ \lVert T_a f \rVert_q \le C_1 \lVert f \rVert_p^{\frac{ap}{n}} \lVert Mf \rVert_p^{\frac pq} \le C_1 C_p^{\frac pq} \, \lVert f \rVert_p , $$
burada $C_p$, @prop:ldiff-maximal-lp önermesinin sabitidir.

2. $\alpha > 0$ ve $\lVert f \rVert_1 > 0$ olsun. $|T_a f(x)| > \alpha$ ise $Mf(x)^{1/q} > \alpha / (C_1 \lVert f \rVert_1^{a/n})$'dir. @thm:ldiff-maximal-inequality gereğince
$$ |\{ |T_a f| > \alpha \}| \le 3^n \lVert f \rVert_1 \Big( \frac{C_1 \lVert f \rVert_1^{a/n}}{\alpha} \Big)^q = 3^n \Big( \frac{C_1 \lVert f \rVert_1}{\alpha} \Big)^q , $$
çünkü $1 + \frac{aq}{n} = q$'dur.
:::

1\. madde **Hardy-Littlewood-Sobolev eşitsizliği**dir (Hardy-Littlewood-Sobolev inequality). @fig:hip-hls üslerini tip diyagramında gösterir. $p = 1$'de güçlü bir sınır yoktur ve $p = \frac na$'da $T_a f$ fonksiyonu sınırlı olmayabilir (@exr:hip-hls-ends).

::: figure fig:hip-hls {fig=n13-hip-hls width=0.62}
@thm:hip-hls teoreminin $n = 3$ ve $a = 2$ için üsleri: $(1, \frac13)$'ten $(\frac23, 0)$'a giden açık doğru parçası. $(1, \frac13)$'te yalnızca zayıf sınır geçerlidir. Nokta, $L^{6/5} \to L^6$'dır.
:::

::: check chk:hip-fractional
1. $n = 1$ ve $a = \frac12$ olsun. Teorem hangi $p$'ler için güçlü bir sınır verir ve $p = \frac32$ için $q$ nedir?
2. İspat $p < \frac na$'yı nerede kullanır?
3. Bir $p$ için $\lVert T_a f \rVert_p \le C \lVert f \rVert_p$ sınırı var mıdır?
:::
