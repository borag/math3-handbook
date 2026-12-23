---
title: "Sıfırların arasında"
source: content/T3-analytic-number-theory/07-explicit-formula/04-anxf-local.md
source_hash: "9968708f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\frac{\zeta'}{\zeta}(s)$'nin, kritik şeridi geçen yatay doğru parçaları boyunca integralini almak istiyoruz. Böyle bir doğru parçası bir sıfıra çok yakın gelmemelidir. $1000$'e kadar olan 649 yükseklik arasında, uzunluğu $1$ olan hiçbir aralık ikiden çok yükseklik içermez. En büyük boşluk olan $6.89$ ilk ikisinin arasındadır ve sonraki boşluklar daha küçüktür. Genel olarak uzunluğu $1$ olan bir aralık az sayıda sıfır içerir.

::: lemma lem:anxf-unit-interval (Uzunluğu bir olan bir aralıktaki sıfırlar)
$T \ge 2$ için, $\zeta(s)$'nin aşikâr olmayan bütün sıfırları üzerinden bir toplamla, şu geçerlidir:
$$ \sum_\rho \frac{1}{1 + (T - \gamma_\rho)^2} = O(\log T) . $$ {#eq:anxf-unit-interval}
Demek ki $O(\log T)$ sıfırın yüksekliği $|\gamma_\rho - T| \le 1$'i sağlar ve özel olarak $N(T + 1) - N(T) = O(\log T)$'dir.
:::

::: proof
@eq:anzf-log-derivative formülünün $s = 2 + iT$'deki gerçek kısmını alın. $B$ terimi ile $\sum_\rho \operatorname{Re} \frac1\rho$, @eq:anzf-b-sum gereğince birbirini götürür. Sol taraf sınırlıdır, çünkü $|\frac{\zeta'}{\zeta}(s)| \le -\frac{\zeta'}{\zeta}(2)$'dir. $\Gamma$'lı terim @eq:anzf-digamma gereğince $-\frac12 \log T + O(1)$'dir. Buradan şu çıkar:
$$ \sum_\rho \operatorname{Re} \frac{1}{2 + iT - \rho} = \tfrac12 \log T + O(1) . $$
Her terim $\frac{2 - \beta_\rho}{(2 - \beta_\rho)^2 + (T - \gamma_\rho)^2} \ge \frac{1}{4 + (T - \gamma_\rho)^2} \ge \frac14 \cdot \frac{1}{1 + (T - \gamma_\rho)^2}$'dir. $|\gamma_\rho - T| \le 1$ olan bir sıfır, @eq:anxf-unit-interval toplamına en az $\frac12$ ekler.
:::

::: proposition prop:anxf-local-sum (Yerel toplam)
$-1 \le \sigma \le 2$ ve $|t| \ge 2$ olsun ve $s = \sigma + it$, $\zeta$'nın bir sıfırı olmasın. O zaman, mutlak bir sabitle, şu geçerlidir:
$$ \frac{\zeta'}{\zeta}(s) = \sum_{|t - \gamma_\rho| \le 1} \frac{1}{s - \rho} + O(\log|t|) . $$ {#eq:anxf-local-sum}
:::

::: proof
Eşlenik alarak $t > 0$ alabiliriz. $s_0 = 2 + it$ olsun ve @eq:anzf-log-derivative formülünün $s_0$'daki hâlini aynı formülün $s$'deki hâlinden çıkarın. $\frac{\zeta'}{\zeta}(s_0)$ değeri sınırlıdır. $\frac s2 + 1$ ve $\frac{s_0}{2} + 1$ sayılarının gerçek kısımları en az $\frac12$'dir, dolayısıyla $\Gamma$'lı iki terim $O(\log t)$'dir. Kutuplu terimler sınırlıdır. Geriye kalan şudur:
$$ \sum_\rho \Big( \frac{1}{s - \rho} - \frac{1}{s_0 - \rho} \Big) . $$
$|t - \gamma_\rho| > 1$ ise terim $\frac{s_0 - s}{(s - \rho)(s_0 - \rho)}$'dur. Büyüklüğü en çok $\frac{3}{(t - \gamma_\rho)^2} \le \frac{6}{1 + (t - \gamma_\rho)^2}$'dir. @lem:anxf-unit-interval gereğince bu terimlerin toplamı $O(\log t)$'dir. $|t - \gamma_\rho| \le 1$ olan $O(\log t)$ sıfır vardır ve bunlar için $|\frac{1}{s_0 - \rho}| \le 1$'dir. Demek ki bu kesirleri de dışarıda bırakabiliriz.
:::

::: lemma lem:anxf-good-heights (İyi yükseklikler)
1. $T \ge 2$ olan her $[T, T + 1]$ aralığı, şu koşulu sağlayan bir $T_1$ sayısı içerir:
$$ \frac{\zeta'}{\zeta}(\sigma + it) = O(\log^2 T) \qquad \text{şunlar için: } t = \pm T_1 \text{ ve } \sigma \ge -1 . $$ {#eq:anxf-good-heights}
2. $\sigma \le -1$ ve bütün $k \ge 1$ tam sayıları için $|s + 2k| \ge \frac12$ olsun. O zaman $\frac{\zeta'}{\zeta}(s) = O(\log 2|s|)$'dir.

Bütün sabitler mutlaktır.
:::

::: proof
*Madde 1.* @lem:anxf-unit-interval gereğince aralık, $m = O(\log T)$ olmak üzere, en çok $m$ yükseklik içerir. Onu $m + 1$ eşit parçaya bölün. Açık parçalardan biri hiçbir yükseklik içermez ve $T_1$ olarak onun merkezini alırız. O zaman her sıfır için $|T_1 - \gamma_\rho| \ge \frac{1}{2(m + 1)}$'dir. $-1 \le \sigma \le 2$ için @eq:anxf-local-sum içindeki toplamın, her biri en çok $2(m + 1)$ olan $O(\log T)$ terimi vardır. $\sigma \ge 2$ için fonksiyon sınırlıdır, $t = -T_1$ için ise eşlenik almayı kullanırız.

*Madde 2.* @eq:anzf-factor fonksiyonel denklemi şunu verir:
$$ \frac{\zeta'}{\zeta}(s) = \log 2\pi + \frac\pi2 \cot \frac{\pi s}{2} - \frac{\Gamma'}{\Gamma}(1 - s) - \frac{\zeta'}{\zeta}(1 - s) . $$ {#eq:anxf-left}
Burada $\operatorname{Re}(1 - s) \ge 2$'dir, dolayısıyla son terim sınırlıdır ve $\Gamma$'lı terim $O(\log 2|s|)$'dir. Kotanjant sınırlıdır, çünkü $s$'nin her çift tam sayıya uzaklığı en az $\frac12$'dir.
:::

Bir sonraki kısım, iyi bir $T_1$ yüksekliğinden $T$'ye geri dönmenin az şeye mal olduğunu gösterir. Karakterler için aynı sonuçlar, $q$'ya bağlı olmayan sabitlerle geçerlidir.

::: remark rem:anxf-local-l (Karakterler için aynısı)
$\chi$, $q > 1$ modülüne göre, paritesi $a$ olan ilkel bir karakter olsun ve $\mathcal{L} = \log(q(|t| + 2))$, @eq:anch-script-l içindeki gibi olsun. $L(s, \chi)$'nin aşikâr olmayan sıfırları ve her gerçek $t$ için şu geçerlidir:
$$ \sum_\rho \frac{1}{1 + (t - \gamma_\rho)^2} = O(\mathcal{L}) . $$ {#eq:anxf-unit-interval-l}
$-\frac12 \le \sigma \le 2$ ve her $t$ için, $s$ bir sıfır değilse ve $s \neq 0$ ise, şu geçerlidir:
$$ \frac{L'}{L}(s, \chi) = \frac{1 - a}{s} + \sum_{|t - \gamma_\rho| \le 1} \frac{1}{s - \rho} + O(\mathcal{L}) . $$ {#eq:anxf-local-sum-l}
İspatlar, @eq:anzf-log-derivative yerine @cor:anch-log-derivative ile, aynıdır. Şimdi $t$ küçük de olabilir, çünkü $1$'de kutup yoktur. Ama $a = 0$ için $\Gamma(\frac s2)$'li terimin $s = 0$'da bir kutbu vardır: $\frac{\Gamma'}{\Gamma}(\frac s2) = \frac{\Gamma'}{\Gamma}(\frac s2 + 1) - \frac2s$. Bu, $\frac{1 - a}{s}$ kesrini verir.
:::

::: check chk:anxf-local
1. @prop:anxf-s-bound önermesinden $N(T + 1) - N(T) = O(\log T)$ olduğunu çıkarın.
2. @prop:anxf-local-sum önermesinde toplamın, ikinci bir kesir olmadan bütün sıfırları dolaşması neden olanaklı değildir?
3. @lem:anxf-good-heights lemmasının 2. maddesinin ispatı $s = -4$'te nerede bozulur?
:::
