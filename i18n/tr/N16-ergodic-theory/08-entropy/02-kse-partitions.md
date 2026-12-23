---
title: "Bir bölüntünün bilgisi"
source: content/N16-ergodic-theory/08-entropy/02-kse-partitions.md
source_hash: "bc85f3ce"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$(X, \mathcal{B}, \mu)$ bir olasılık uzayı olsun. Bu bölümde bölüntü, ikişer ikişer ayrık, ölçülebilir ve birleşimi $X$ olan kümelerin sonlu ya da sayılabilir bir $\xi$ ailesidir. Kümeleri $\xi$'nin hücreleridir ve $\xi(x)$, $x$ noktasını içeren hücredir. Sıfır ölçülü kümeleri göz ardı ederiz: hücreleri sıfır ölçülü kümeler farkıyla aynı olan iki bölüntü eşittir ve bir küme, bir σ-cebirin kümelerinden birinden sıfır ölçülü bir küme kadar farklıysa o σ-cebire aittir. $\xi$'nin her hücresi $\eta$'nın hücrelerinin bir birleşimiyse $\eta$ bölüntüsü $\xi$'yi inceltir. $\xi$ ve $\eta$ için **bölüntülerin ortak incelmesi** (join of partitions), hücreleri $A \in \xi$ ve $B \in \eta$ için $A \cap B$ kümeleri olan $\xi \vee \eta$ bölüntüsüdür. Bu, ikisini de incelten en kaba bölüntüdür. @fig:kse-join içindeki resim bir örnek gösteriyor.

::: figure fig:kse-join {fig=n16-kse-join width=0.9 panels=3}
Birim karenin iki bölüntüsü $\xi$ ve $\eta$ ile bunların $\xi \vee \eta$ ortak incelmesi. Sayılar, hücrelerin $\frac1{16}$ birimi cinsinden ölçüleridir.
:::

Rastgele bir noktanın $\xi$'nin hangi hücresinde bulunduğunu duyarsak ne kadar şey öğreniriz? Bilgi daha küçük bir hücre için daha büyük olmalı ve bağımsız iki bölüntü için bilgiler toplanmalıdır. $-\log \mu(\xi(x))$ fonksiyonu ikisini de yapar.

::: definition def:kse-partition-entropy (Bölüntünün entropisi)
$\mathcal{A} \subseteq \mathcal{B}$ bir σ-cebir olsun ve $\mu(A \mid \mathcal{A}) = \mathbb{E}[1_A \mid \mathcal{A}]$ yazalım. $\mathcal{A}$ verildiğinde $\xi$'nin **bilgi fonksiyonu** (information function) şudur:
$$ I(\xi \mid \mathcal{A})(x) = -\log \mu(A \mid \mathcal{A})(x) \qquad \text{şunlar için: } x \in A \in \xi . $$
İntegraline, $\mathcal{A}$ verildiğinde $\xi$'nin $H(\xi \mid \mathcal{A})$ **koşullu entropi**si (conditional entropy) denir. $\mathcal{A} = \{\emptyset, X\}$ için $I(\xi)$ ve $H(\xi)$ yazarız; $H(\xi)$'ye $\xi$ için **bölüntünün entropisi** (entropy of a partition) denir. $\eta$'nın hücrelerinin birleşimlerinin σ-cebiri için $H(\xi \mid \eta)$ yazarız.
:::

$0 < t \le 1$ için $\phi(t) = -t \log t$ ve $\phi(0) = 0$ olsun. Bu fonksiyon $[0, 1]$ üzerinde sürekli, sınırlı ve kesin içbükeydir ve yalnızca $0$'da ve $1$'de $0$'dır. $\mu(A \mid \mathcal{A})(x) = 0$ olan $x \in A$'ların kümesi sıfır ölçülüdür, dolayısıyla bilgi fonksiyonu hemen her yerde sonludur. Bilinenin dışarı alınması kuralı (@thm:cexp-properties) ve monoton yakınsaklık gereğince
$$ H(\xi \mid \mathcal{A}) = \sum_{A \in \xi} \int \phi\big( \mu(A \mid \mathcal{A}) \big) \, d\mu , \qquad H(\xi) = -\sum_{A \in \xi} \mu(A) \log \mu(A) . $$ {#eq:kse-entropy-sum}
Sayılabilir bir bölüntü için $\infty$ değeri olabilir. İkinci bir $\eta$ bölüntüsü için bu şunu verir:
$$ H(\xi \mid \eta) = -\sum_{A, B} \mu(A \cap B) \log \frac{\mu(A \cap B)}{\mu(B)} . $$ {#eq:kse-conditional-sum}
Sonlu bir $p$ olasılık vektörü için $H(p) = \sum_i \phi(p_i)$ de yazarız.

::: example ex:kse-coin (Paralar)
Kısım 8.1'deki paralar için $H(\frac12, \frac12) = \log 2 = 0.6931$, $H(\frac13, \frac13, \frac13) = \log 3 = 1.0986$ ve $H(0.9, 0.1) = 0.3251$'dir. Bit cinsinden bunlar $1$, $1.5850$ ve $0.4690$'dır. @fig:kse-entropy-function içindeki resim $H(p, 1 - p)$'yi gösteriyor.
:::

::: figure fig:kse-entropy-function {fig=n16-kse-entropy-function width=0.7}
Bit cinsinden $H(p, 1 - p)$ entropisi ve $p = 0.2$'deki teğeti. Eğri içbükeydir, dolayısıyla teğetlerinin her birinin altındadır.
:::

## Kurallar

::: theorem thm:kse-entropy-rules (Entropi kuralları)
$\xi, \eta$ bölüntüler, $\mathcal{A} \subseteq \mathcal{C}$ de $\mathcal{B}$ içinde σ-cebirler olsun.

1. $\xi$'nin $k$ hücresi varsa $0 \le H(\xi) \le \log k$'dir; ancak ve ancak her hücrenin ölçüsü $\frac1k$ ise $H(\xi) = \log k$'dir.
2. Hemen her yerde $I(\xi \vee \eta \mid \mathcal{A}) = I(\xi \mid \mathcal{A}) + I(\eta \mid \sigma(\xi) \vee \mathcal{A})$'dır, dolayısıyla
$$ H(\xi \vee \eta \mid \mathcal{A}) = H(\xi \mid \mathcal{A}) + H(\eta \mid \sigma(\xi) \vee \mathcal{A}) . $$ {#eq:kse-chain}
3. $\eta$, $\xi$'yi inceltirse $H(\xi \mid \mathcal{A}) \le H(\eta \mid \mathcal{A})$'dır.
4. $H(\xi \mid \mathcal{C}) \le H(\xi \mid \mathcal{A})$'dır. $H(\xi \mid \mathcal{A}) < \infty$ ise eşitlik, ancak ve ancak her $A \in \xi$ için hemen her yerde $\mu(A \mid \mathcal{C}) = \mu(A \mid \mathcal{A})$ ise geçerlidir.
5. Ancak ve ancak $\xi$'nin her hücresi $\mathcal{A}$'ya aitse $H(\xi \mid \mathcal{A}) = 0$'dır.
6. $T$, $\mu$'yü koruyorsa $I(T^{-1}\xi \mid T^{-1}\mathcal{A}) = I(\xi \mid \mathcal{A}) \circ T$ ve $H(T^{-1}\xi \mid T^{-1}\mathcal{A}) = H(\xi \mid \mathcal{A})$'dır.
7. $H(\xi) < \infty$ ve $\mathcal{A}_1 \subseteq \mathcal{A}_2 \subseteq \dots$ olsun; $\mathcal{A}_\infty$ bunların ürettiği σ-cebir olsun. O zaman $H(\xi \mid \mathcal{A}_n)$ azalarak $H(\xi \mid \mathcal{A}_\infty)$'a yakınsar.
:::

Burada $\sigma(\xi)$, $\xi$'nin hücrelerinin birleşimlerinin σ-cebiridir ve $\sigma(\xi) \vee \mathcal{A}$, $\sigma(\xi)$ ile $\mathcal{A}$'nın ürettiği σ-cebirdir.

::: proof
*Madde 1.* $\phi$ içbükey olduğundan $\frac1k \sum_A \phi(\mu(A)) \le \phi(\frac1k) = \frac1k \log k$'dir. Kesin içbükey olduğundan eşitlik yalnızca bütün $\mu(A)$'lar eşitse geçerlidir.

*Madde 2.* $D_A \in \mathcal{A}$ olmak üzere $\bigcup_{A \in \xi} (A \cap D_A)$ kümeleri bir σ-cebir oluşturur ve bu, $\sigma(\xi) \vee \mathcal{A}$'dır. $B \in \eta$ için şunu ileri sürüyoruz:
$$ \mu(B \mid \sigma(\xi) \vee \mathcal{A}) = \frac{\mu(A \cap B \mid \mathcal{A})}{\mu(A \mid \mathcal{A})} \qquad \text{hemen her yerde, şunun üzerinde: } A \in \xi . $$ {#eq:kse-bayes}
$g$ sağ taraf olsun. $D \in \mathcal{A}$ için bilineni dışarı alırız: $\int_{A \cap D} g \, d\mu = \int_D g \, \mu(A \mid \mathcal{A}) \, d\mu = \int_D \mu(A \cap B \mid \mathcal{A}) \, d\mu = \mu(A \cap B \cap D)$. $g$'nin koşullu olasılık olduğunu görmek için $A$ üzerinden toplayın. @eq:kse-bayes eşitliğinin eksi logaritması birinci iddiadır, onun integrali de ikincisidir.

*Madde 3.* Burada $\xi \vee \eta = \eta$'dır ve 2. madde gereğince $\xi \vee \eta$'nın entropisi en az $\xi$'ninki kadardır.

*Madde 4.* $A \in \xi$'yi sabit tutun. $y = \mu(A \mid \mathcal{C})$ ve $z = \mu(A \mid \mathcal{A})$ olsun; o zaman $z = \mathbb{E}[y \mid \mathcal{A}]$'dır. $s \ge 0$ ve $t > 0$ için $d(s, t) = s \log \frac{s}{t} - s + t$ olsun. Analizle $d(s, t) \ge 0$'dır ve eşitlik yalnızca $s = t$ için geçerlidir. $D_m = \{ z > \frac1m \} \in \mathcal{A}$ olsun. $D_m$ üzerinde $\log z$ fonksiyonu sınırlı ve $\mathcal{A}$-ölçülebilirdir, dolayısıyla $\int_{D_m} y \log z \, d\mu = \int_{D_m} z \log z \, d\mu$'dür ve
$$ \int_{D_m} \phi(z) \, d\mu - \int_{D_m} \phi(y) \, d\mu = \int_{D_m} d(y, z) \, d\mu \ge 0 . $$
$m \to \infty$ alın. $z = 0$ olan yerde hemen her yerde $y = 0$'dır, dolayısıyla formül $X$ üzerinde geçerlidir. $A$ üzerinden toplam eşitsizliği verir. İki toplam da sonlu ve eşitse $d(y, z)$'nin her integrali $0$'dır, dolayısıyla hemen her yerde $y = z$'dir.

*Madde 5.* @eq:kse-entropy-sum gereğince entropi, ancak ve ancak her $\mu(A \mid \mathcal{A})$'nın değerleri yalnızca $0$ ve $1$ ise $0$'dır. $A \in \mathcal{A}$ ise bu geçerlidir. Tersine, $D = \{ \mu(A \mid \mathcal{A}) = 1 \} \in \mathcal{A}$ olsun. O zaman $\mu(A \cap D) = \int_D \mu(A \mid \mathcal{A}) \, d\mu = \mu(D)$ ve $\mu(A) = \int \mu(A \mid \mathcal{A}) \, d\mu = \mu(D)$'dir. Demek ki $A$ ile $D$'nin farkı sıfır ölçülü bir kümedir.

*Madde 6.* $T$, $\mu$'yü koruduğundan $\mu(A \mid \mathcal{A}) \circ T$ fonksiyonunda, $\mu(T^{-1}A \mid T^{-1}\mathcal{A})$'yı tanımlayan özellik vardır.

*Madde 7.* Sayılar 4. madde gereğince azalır ve en az $H(\xi \mid \mathcal{A}_\infty)$'dur. Her hücre için, Lévy teoremi (@thm:mconv-levy-upward) gereğince hemen her yerde $\mu(A \mid \mathcal{A}_n) \to \mu(A \mid \mathcal{A}_\infty)$'dur. $\phi$ sınırlı ve sürekli olduğundan her $A$ için $\int \phi(\mu(A \mid \mathcal{A}_n)) \, d\mu$, $\int \phi(\mu(A \mid \mathcal{A}_\infty)) \, d\mu$'ye yakınsar. 4\. maddenin ispatı gereğince bu integrallerin her biri en çok $\phi(\mu(A))$'dır ve $\sum_A \phi(\mu(A)) = H(\xi) < \infty$'dur. Demek ki seriler için baskın yakınsaklık (@thm:mct-dominated) gereğince limit ile toplam yer değiştirebilir.
:::

En küçük σ-cebirle 4. madde $H(\xi \mid \eta) \le H(\xi)$ verir, dolayısıyla
$$ H(\xi \vee \eta) \le H(\xi) + H(\eta) , $$ {#eq:kse-subadditive}
ve iki entropi de sonluyken eşitlik, ancak ve ancak $\xi$ ile $\eta$ bağımsızsa geçerlidir. Madde 2, 3 ve 4 ayrıca şunu verir:
$$ H(\xi \mid \mathcal{A}) \le H(\eta \mid \mathcal{A}) + H(\xi \mid \eta) . $$ {#eq:kse-triangle}

Bilgi için başka bir formül var mıdır? Shannon, sonlu bir olasılık vektörünün, sürekli olan ve $(\frac1k, \dots, \frac1k)$ vektörü için $k$ ile büyüyen bir fonksiyonunu aradı. Üçüncü koşul, iki adımda yapılan bir seçim için @eq:kse-chain kuralıdır. Üç koşulu yalnızca $H$'nin pozitif katlarının sağladığını ispatladı [@shannon1948].

::: check chk:kse-partitions
1. @fig:kse-join içindeki bölüntüler için $H(\xi)$, $H(\eta)$ ve $H(\xi \vee \eta)$'yı bit cinsinden hesaplayın. Bölüntüler bağımsız mıdır?
2. Ne zaman $H(\xi \mid \eta) = H(\xi \vee \eta)$'dır?
3. Entropisi sonsuz olan sayılabilir bir bölüntü verin. $\sum \frac{1}{n (\log n)^2}$'nin yakınsadığını ve $\sum \frac{1}{n \log n}$'nin ıraksadığını kullanabilirsiniz.
:::
