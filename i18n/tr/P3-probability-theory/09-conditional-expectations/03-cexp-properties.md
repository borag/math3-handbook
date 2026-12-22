---
title: Hesaplama kuralları
source: content/P3-probability-theory/09-conditional-expectations/03-cexp-properties.md
source_hash: "be121dba"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Koşullu beklenen değerler nadiren tanımdan hesaplanır. Kurallar kullanılır ve her kural @eq:cexp-defining ile teklikten gelir. Bölüntüsü $\{1, 3, 5\}, \{2, 4, 6\}$ olan zarda $\mathbb{E}[X \mid \mathcal{G}]$ tek sonuçlarda $3$, çift sonuçlarda $4$ değerini alır. Her kuralı bu örnekte elle kontrol edebilirsiniz.

## Temel kurallar

Bu kısımda $X$ ve $X'$ integrallenebilirdir, $a, b \in \mathbb{R}$ ve $\mathcal{H} \subseteq \mathcal{G} \subseteq \mathcal{F}$ birer σ-cebirdir.

::: theorem thm:cexp-properties (Koşullu beklenen değerin özellikleri)
1. Doğrusallık: $\mathbb{E}[aX + bX' \mid \mathcal{G}] = a \, \mathbb{E}[X \mid \mathcal{G}] + b \, \mathbb{E}[X' \mid \mathcal{G}]$.
2. Monotonluk: $X \le X'$ ise $\mathbb{E}[X \mid \mathcal{G}] \le \mathbb{E}[X' \mid \mathcal{G}]$ olur ve $\lvert \mathbb{E}[X \mid \mathcal{G}] \rvert \le \mathbb{E}[\lvert X \rvert \mid \mathcal{G}]$ sağlanır.
3. Ortalama: $\mathbb{E}\big[\mathbb{E}[X \mid \mathcal{G}]\big] = \mathbb{E}[X]$.
4. Bilinenin dışarı alınması: $Z$, $\mathcal{G}$-ölçülebilir ve $ZX$ integrallenebilir ise $\mathbb{E}[ZX \mid \mathcal{G}] = Z \, \mathbb{E}[X \mid \mathcal{G}]$ olur.
5. Kule kuralı: $\mathbb{E}\big[\mathbb{E}[X \mid \mathcal{G}] \bigm| \mathcal{H}\big] = \mathbb{E}[X \mid \mathcal{H}] = \mathbb{E}\big[\mathbb{E}[X \mid \mathcal{H}] \bigm| \mathcal{G}\big]$.

Bütün eşitlikler ve eşitsizlikler hemen hemen kesin olarak geçerlidir.
:::

::: proof
1. Sağ taraf $\mathcal{G}$-ölçülebilir ve integrallenebilirdir. $\mathbb{E}$ doğrusal olduğu için @eq:cexp-defining koşulunu da sağlar. Teklik gereğince sol tarafın bir sürümüdür.

2. 1\. madde gereğince $\mathbb{E}[X' \mid \mathcal{G}] - \mathbb{E}[X \mid \mathcal{G}] = \mathbb{E}[X' - X \mid \mathcal{G}]$ olur ve bu, @thm:cexp-existence-l1 gereğince $\ge 0$ değerindedir. $\pm X \le \lvert X \rvert$ olduğundan ikinci iddia da çıkar.

3. @eq:cexp-defining içinde $G = \Omega$ alın.

4. $Y = \mathbb{E}[X \mid \mathcal{G}]$ olsun. $G_0 \in \mathcal{G}$ için $Z = \mathbf{1}_{G_0}$ ise, $G \in \mathcal{G}$ için
$$ \mathbb{E}[ZX \mathbf{1}_G] = \mathbb{E}[X \mathbf{1}_{G_0 \cap G}] = \mathbb{E}[Y \mathbf{1}_{G_0 \cap G}] = \mathbb{E}[ZY \mathbf{1}_G] , $$
olur, çünkü $G_0 \cap G \in \mathcal{G}$. Doğrusallık gereğince aynı eşitlik basit $\mathcal{G}$-ölçülebilir $Z$ için de geçerlidir. Şimdi $X \ge 0$ ve $Z \ge 0$ olsun. $Z$'ye artarak yaklaşan basit $\mathcal{G}$-ölçülebilir $Z_n \ge 0$ alın (N6, @thm:mfn-simple-approx). O zaman $Y \ge 0$ olur ve iki yanda monoton yakınsaklık teoremi $\mathbb{E}[ZX \mathbf{1}_G] = \mathbb{E}[ZY \mathbf{1}_G]$ eşitliğini verir. $G = \Omega$ ile bu, $ZY$'nin integrallenebilir olduğunu gösterir. Böylece $ZY$, $\mathbb{E}[ZX \mid \mathcal{G}]$'nin bir sürümüdür. Genel durumda $Z = Z^+ - Z^-$ ve $X = X^+ - X^-$ yazın ve dört çarpımı toplayın. $\lvert Z^\pm X^\pm \rvert \le \lvert ZX \rvert$ olduğundan her biri integrallenebilirdir.

5. İlk eşitlik N6, @prop:radn-tower sonucudur. İkincisi için $\mathbb{E}[X \mid \mathcal{H}]$, $\mathcal{H}$-ölçülebilirdir, dolayısıyla $\mathcal{G}$-ölçülebilirdir. 4. maddeyi $Z = \mathbb{E}[X \mid \mathcal{H}]$ ile $1$ değişkenine uygularsak iddia çıkar.
:::

Zarda 4. madde $\mathbb{E}[X \mathbf{1}_{\text{çift}} \mid \mathcal{G}] = \mathbf{1}_{\text{çift}} \, \mathbb{E}[X \mid \mathcal{G}]$ der. Bu değer çift sonuçlarda $4$, tek sonuçlarda $0$'dır. 3. madde $\frac12 \cdot 3 + \frac12 \cdot 4 = 3.5$ der. Tahmin diliyle kule kuralı şunu söyler: daha az bilgiye dayanan bir tahmini, daha çok bilgiye dayanan bir tahminden yaparsanız, ortaya daha az bilgiye dayanan tahmin çıkar. Her zaman küçük σ-cebir kazanır.

## Bağımsızlık

Bilgi $X$ ile ilgisizse tahmini değiştirmez. $\mathcal{A}$ ve $\mathcal{B}$ σ-cebirleri, her $A \in \mathcal{A}$ ve $B \in \mathcal{B}$ için $\mathbb{P}(A \cap B) = \mathbb{P}(A)\mathbb{P}(B)$ olduğunda bağımsızdır (@def:indep-sigma-algebras).

::: proposition prop:cexp-independent (Bağımsız bilgi)
1. $\sigma(X)$ ve $\mathcal{G}$ bağımsız ise $\mathbb{E}[X \mid \mathcal{G}] = \mathbb{E}[X]$ olur.
2. $\mathcal{K}$, $\sigma\big(\sigma(X), \mathcal{G}\big)$'den bağımsız ise $\mathbb{E}[X \mid \sigma(\mathcal{G}, \mathcal{K})] = \mathbb{E}[X \mid \mathcal{G}]$ olur.
:::

::: proof
1. Sabit bir sayı $\mathcal{G}$-ölçülebilirdir. $G \in \mathcal{G}$ için $X$ ve $\mathbf{1}_G$ bağımsızdır, dolayısıyla @prop:indep-mean-product gereğince $\mathbb{E}[X \mathbf{1}_G] = \mathbb{E}[X] \mathbb{P}(G)$ olur.

2. $Y = \mathbb{E}[X \mid \mathcal{G}]$ olsun. Bu değişken $\sigma(\mathcal{G}, \mathcal{K})$-ölçülebilirdir. Önce $X \ge 0$ ve $\mathbb{E}[X] > 0$ olsun. $G \in \mathcal{G}$ ve $K \in \mathcal{K}$ için $\mathbf{1}_K$, $X \mathbf{1}_G$ ve $Y \mathbf{1}_G$'den bağımsızdır, dolayısıyla
$$ \mathbb{E}[X \mathbf{1}_{G \cap K}] = \mathbb{E}[X \mathbf{1}_G] \, \mathbb{P}(K) = \mathbb{E}[Y \mathbf{1}_G] \, \mathbb{P}(K) = \mathbb{E}[Y \mathbf{1}_{G \cap K}] . $$
olur. $G \cap K$ biçimindeki kümeler, $\sigma(\mathcal{G}, \mathcal{K})$'yi üreten ve $\Omega$'yı içeren bir π-sistemi oluşturur. $A \mapsto \mathbb{E}[X \mathbf{1}_A]/\mathbb{E}[X]$ ve $A \mapsto \mathbb{E}[Y \mathbf{1}_A]/\mathbb{E}[X]$ fonksiyonları olasılıktır ve bu sistemde eşittir. Bu yüzden @thm:pspace-law-unique gereğince $\sigma(\mathcal{G}, \mathcal{K})$ üzerinde de eşittir. Bu, $\sigma(\mathcal{G}, \mathcal{K})$ için @eq:cexp-defining koşuludur. $\mathbb{E}[X] = 0$ ise $X = 0$ hemen hemen kesin olarak geçerlidir ve gösterilecek bir şey kalmaz. Genel $X$ için $X = X^+ - X^-$ diye ayırın.
:::

2\. madde Markov zincirlerinde ve martingallerde kullanılır: geçmişten ve $X$'ten bağımsız olan gürültü bilgiye eklenebilir.

## Jensen eşitsizliği ve yakınsaklık

@fig:cexp-jensen, koşullu Jensen eşitsizliğini iki hücre üzerinde $\varphi(x) = x^2$ için gösteriyor. Her hücrede $(\mathbb{E}[X \mid \mathcal{G}], \mathbb{E}[\varphi(X) \mid \mathcal{G}])$ noktası, $\varphi$ grafiği üzerindeki noktaların kütle merkezidir. $\varphi$ dışbükey olduğu için bu merkez grafiğin üstünde kalır.

::: figure fig:cexp-jensen {fig=p3-cexp-jensen width=1.0 panels=2}
Açılıştaki $X$ fonksiyonu ve $[0, \frac12)$, $[\frac12, 1)$ hücreleri için, $\varphi(x) = x^2$ olduğunda koşullu Jensen eşitsizliği. (a) $\varphi(X)$ (ince eğri), hücreler üzerindeki ortalamaları $\mathbb{E}[\varphi(X) \mid \mathcal{G}]$ (düz basamaklar) ve altta kalan $\varphi(\mathbb{E}[X \mid \mathcal{G}])$ (kesikli basamaklar). (b) Her hücredeki $\omega$ için parabol üzerindeki $(X(\omega), X(\omega)^2)$ noktaları ve bunların, parabolün üstünde kalan kütle merkezleri (büyük noktalar).
:::

::: theorem thm:cexp-conditional-jensen (Koşullu Jensen eşitsizliği)
$\varphi \colon \mathbb{R} \to \mathbb{R}$ dışbükey olsun, $X$ ve $\varphi(X)$ integrallenebilir olsun. O zaman
$$ \varphi\big(\mathbb{E}[X \mid \mathcal{G}]\big) \le \mathbb{E}[\varphi(X) \mid \mathcal{G}] \qquad \text{hemen hemen kesin olarak.} $$
:::

::: proof
Her rasyonel $q$ için $\ell_q(x) = \varphi(q) + \varphi'_+(q)(x - q)$ olsun. Burada $\varphi'_+$ sağ türevdir. Dışbükeylik gereğince $\ell_q \le \varphi$ olur. Ayrıca her $x$ için $\varphi(x) = \sup_q \ell_q(x)$ geçerlidir: sınırlı bir aralıkta $x$'e yakınsayan rasyonel $q_n$ alın. $\varphi'_+$ azalmayan olduğundan eğimler $\varphi'_+(q_n)$ orada sınırlıdır ve $\varphi$ sürekli olduğundan $\ell_{q_n}(x) \to \varphi(x)$ olur.

@thm:cexp-properties içindeki 1. ve 2. maddeler gereğince sıfır ölçülü bir $N_q$ kümesinin dışında $\ell_q(\mathbb{E}[X \mid \mathcal{G}]) = \mathbb{E}[\ell_q(X) \mid \mathcal{G}] \le \mathbb{E}[\varphi(X) \mid \mathcal{G}]$ olur. Sıfır ölçülü $\bigcup_q N_q$ kümesinin dışında bu eşitsizlik bütün rasyonel $q$ için aynı anda geçerlidir ve $q$ üzerinden supremum alınca iddia çıkar.
:::

İspatın püf noktası doğruların sayılabilir bir aile olmasıdır. Koşullu beklenen değerler arasındaki her eşitsizlik yalnızca kendine ait sıfır ölçülü kümenin dışında geçerlidir ve sayılamaz çoklukta sıfır ölçülü kümenin birleşiminin ölçüsü sıfır olmak zorunda değildir.

::: proposition prop:cexp-contraction ($L^p$ içinde büzülme)
$1 \le p < \infty$ ve $X \in L^p$ olsun. O zaman $\mathbb{E}\big[\lvert \mathbb{E}[X \mid \mathcal{G}] \rvert^p\big] \le \mathbb{E}\big[\lvert X \rvert^p\big]$ olur. Dolayısıyla $X_n \to X$ ($L^p$ içinde) ise $\mathbb{E}[X_n \mid \mathcal{G}] \to \mathbb{E}[X \mid \mathcal{G}]$ ($L^p$ içinde) olur.
:::

::: proof
@thm:cexp-conditional-jensen eşitsizliğini $\lvert x \rvert^p$ dışbükey fonksiyonuyla uygulayın ve @thm:cexp-properties içindeki 3. maddeyle beklenen değer alın. İkinci iddia için, doğrusallığı kullanarak birinciyi $X_n - X$'e uygulayın.
:::

::: proposition prop:cexp-convergence (Koşullu yakınsaklık teoremleri)
$X_n$ ve $X$ integrallenebilir olsun.

1. Monoton yakınsaklık: $0 \le X_n \uparrow X$ ise $\mathbb{E}[X_n \mid \mathcal{G}] \uparrow \mathbb{E}[X \mid \mathcal{G}]$ olur.
2. Fatou: $X_n \ge 0$ ve $\liminf_n X_n$ integrallenebilir ise $\mathbb{E}[\liminf_n X_n \mid \mathcal{G}] \le \liminf_n \mathbb{E}[X_n \mid \mathcal{G}]$ olur.
3. Baskın yakınsaklık: $X_n \to X$ ve $W$ integrallenebilir olmak üzere $\lvert X_n \rvert \le W$ ise $\mathbb{E}[X_n \mid \mathcal{G}] \to \mathbb{E}[X \mid \mathcal{G}]$ olur.

Bütün ifadeler hemen hemen kesin olarak geçerlidir.
:::

::: proof
1. Monotonluk gereğince $Y_n = \mathbb{E}[X_n \mid \mathcal{G}]$ hemen hemen kesin olarak artar ve $Y_n \le Y = \mathbb{E}[X \mid \mathcal{G}]$ olur. Limitleri $Y_\infty \le Y$, $\mathcal{G}$-ölçülebilirdir ve monoton yakınsaklık gereğince $\mathbb{E}[Y_\infty \mathbf{1}_G] = \lim_n \mathbb{E}[X_n \mathbf{1}_G] = \mathbb{E}[X \mathbf{1}_G] = \mathbb{E}[Y \mathbf{1}_G]$ olur. Böylece $Y - Y_\infty \ge 0$ için $\mathbb{E}[Y - Y_\infty] = 0$ olur ve $Y_\infty = Y$ hemen hemen kesin olarak geçerlidir.

2. $V_n = \inf_{m \ge n} X_m$ koyun. O zaman $0 \le V_n \uparrow \liminf_m X_m$ olur ve $m \ge n$ için $V_n \le X_m$ sağlanır. 1. madde ve monotonluk gereğince $\mathbb{E}[\liminf_m X_m \mid \mathcal{G}] = \lim_n \mathbb{E}[V_n \mid \mathcal{G}] \le \liminf_m \mathbb{E}[X_m \mid \mathcal{G}]$ olur.

3. 2\. maddeyi $W + X_n \ge 0$ ve $W - X_n \ge 0$ değişkenlerine uygulayın. Bu, $\mathbb{E}[W \mid \mathcal{G}] \pm \mathbb{E}[X \mid \mathcal{G}] \le \mathbb{E}[W \mid \mathcal{G}] + \liminf_n \big(\pm \mathbb{E}[X_n \mid \mathcal{G}]\big)$ eşitsizliğini verir. Sonlu değer $\mathbb{E}[W \mid \mathcal{G}]$'yi çıkarın.
:::

::: check chk:cexp-properties
1. $X$ ve $Z$ bağımsız ve integrallenebilir olsun. $\mathbb{E}[X + Z \mid Z]$ ve $\mathbb{E}[XZ \mid Z]$ değerlerini bulun.
2. @thm:cexp-conditional-jensen eşitsizliğini $\varphi(x) = x^2$ ile kullanarak $X \in L^2$ için $\operatorname{Var}(X \mid \mathcal{G}) = \mathbb{E}[X^2 \mid \mathcal{G}] - \mathbb{E}[X \mid \mathcal{G}]^2 \ge 0$ olduğunu gösterin.
3. $\mathcal{G} = \{\emptyset, \Omega\}$ olduğunda ve $\mathcal{G} = \mathcal{F}$ olduğunda $\mathbb{E}[X \mid \mathcal{G}]$ değerini bulun.
:::
