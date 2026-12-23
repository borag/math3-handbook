---
title: Sürekli dönüşüm teoremi
source: content/P3-probability-theory/05-weak-convergence/03-wconv-mapping.md
source_hash: "0a4cbe97"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$X_n \Rightarrow X$ ve $h$ sürekli ise $h(X_n) \Rightarrow h(X)$ olur: $f \in C_b$ için $f \circ h$ fonksiyonu sınırlı ve süreklidir, dolayısıyla $\mathbb{E}[f(h(X_n))] \to \mathbb{E}[f(h(X))]$. Bu çoğu zaman fazla zayıftır. Kümelerin gösterge fonksiyonları ve $x \mapsto 1/x$ gibi fonksiyonlar her yerde sürekli değildir. Bu kısmın teoremi, limit dağılımın kütle vermediği noktalarda süreksizliğe izin verir.

## Standartlaştırılmış bir sayının karesi

::: example ex:wconv-square (Standartlaştırılmış bir sayının karesi)
$X_n$, $p = 0.3$ için standartlaştırılmış binom sayısı ve $Z$ standart normal olsun. O zaman $X_n^2 \Rightarrow Z^2$ olur ve $Z^2$'nin dağılımı bir serbestlik dereceli ki-kare dağılımıdır. Go programı kesin olasılıkları hesaplar:

| $n$ | $10$ | $100$ | $1000$ | limit |
| --- | --- | --- | --- | --- |
| $\mathbb{P}(X_n^2 \le 1)$ | $0.7004$ | $0.6740$ | $0.6830$ | $0.6827$ |
| $\mathbb{P}(X_n^2 \le 3.8415)$ | $0.9244$ | $0.9372$ | $0.9509$ | $0.9500$ |

$3.8415 \approx 1.96^2$ sayısı, ki-kare dağılımının üst kuyruk olasılığının $0.05$ olduğu noktadır. $X_n^2 > 3.8415$ olduğunda reddeden bir testin düzeyi büyük $n$ için $0.05$'e yakındır, $n = 10$ için ise $0.0756$'dır.
:::

@fig:wconv-mapping, $n = 10$ ve $n = 100$ için $X_n^2$'nin dağılım fonksiyonunu ki-kare dağılımının dağılım fonksiyonuyla karşılaştırır.

::: figure fig:wconv-mapping {fig=p3-wconv-mapping width=1.0 panels=2}
$p = 0.3$ için standartlaştırılmış binom sayısının $X_n^2$ karesinin dağılım fonksiyonu (basamaklar), bir serbestlik dereceli ki-kare dağılımının dağılım fonksiyonuna (kesikli) karşı. (a) $n = 10$. (b) $n = 100$. Panel başlıkları en büyük dikey farkı verir.
:::

## Teorem

Metrik uzaylar arasındaki bir $h : S \to S'$ fonksiyonu için $D_h$, $S$'nin $h$'nin sürekli olmadığı noktalarının kümesi olsun. @exr:wconv-discontinuity-set alıştırmasında gösterildiği gibi $D_h$ bir Borel kümesidir. Limit dağılım bu noktalara $0$ kütlesini verdiği sürece $h$'nin süreksizlik noktaları olmasına izin veren sonuca **sürekli dönüşüm teoremi** (continuous mapping theorem) denir.

::: theorem thm:wconv-mapping (Sürekli dönüşüm teoremi)
$S$ ve $S'$ metrik uzaylar olsun ve $h : S \to S'$ Borel ölçülebilir olsun. $S$ üzerinde $\mu_n \Rightarrow \mu$ ve $\mu(D_h) = 0$ ise $S'$ üzerinde $\mu_n \circ h^{-1} \Rightarrow \mu \circ h^{-1}$ olur. Rastgele elemanlar diliyle: $X_n \Rightarrow X$ ve $\mathbb{P}(X \in D_h) = 0$ ise $h(X_n) \Rightarrow h(X)$ olur.
:::

::: proof
@thm:wconv-portmanteau teoreminin kapalı küme biçimini kullanırız. $F \subseteq S'$ kapalı olsun. Önce şunu gösteririz:
$$ \overline{h^{-1}(F)} \subseteq h^{-1}(F) \cup D_h . $$
$x$, $h^{-1}(F)$ kümesinin kapanışında olsun ve $h$'nin $x$ noktasında sürekli olduğunu varsayalım. $h(x_k) \in F$ olan $x_k \to x$ noktaları vardır. O zaman $h(x_k) \to h(x)$ olur ve $F$ kapalı olduğu için $h(x) \in F$'dir. Yani $x \in h^{-1}(F)$.

Şimdi portmanteau teoremini $\overline{h^{-1}(F)}$ kapalı kümesine uygulayalım:
$$ \limsup_n \mu_n\big(h^{-1}(F)\big) \le \limsup_n \mu_n\big(\overline{h^{-1}(F)}\big) \le \mu\big(\overline{h^{-1}(F)}\big) \le \mu\big(h^{-1}(F)\big) + \mu(D_h) = \mu\big(h^{-1}(F)\big) . $$
Bu, $\mu_n \circ h^{-1}$ ve $\mu \circ h^{-1}$ dağılımları için kapalı küme biçimidir.
:::

Skorokhod temsiline dayanan ikinci bir ispat @sec:wconv-skorokhod kısmında gelecek. $\mu_n$ dağılımları $D_h$ kümesine kütle verebilir. Yalnızca $\mu$ limitinin ona $0$ kütlesini vermesi gerekir.

::: example ex:wconv-sign (Standartlaştırılmış bir sayının işareti)
$x > 0$ için $h(x) = 1$ ve $x \le 0$ için $h(x) = 0$ olsun. O zaman $D_h = \{0\}$ olur ve normal dağılım ona $0$ kütlesini verir. Dolayısıyla $h(X_n) \Rightarrow h(Z)$ olur, yani $\mathbb{P}(X_n > 0) \to \frac12$. $p = 0.3$ için Go programı $n = 20$, $100$ ve $1000$ için $\mathbb{P}(X_n \le 0) = 0.6080$, $0.5491$ ve $0.5156$ verir. Bu $n$ değerleri için $np$ bir tam sayıdır, dolayısıyla $X_n$'nin $D_h$'nin bir noktası olan $0$'da bir atomu vardır. Atomun kütlesi $1/\sqrt{n}$ mertebesindedir ve zarar vermez.

$\mu(D_h) = 0$ koşulu atlanamaz. $X_n = 1/n$ ve $X = 0$ olsun. O zaman $X_n \Rightarrow X$ olur, ama $h(X_n) = 1$ ve $h(X) = 0$'dır.
:::

::: example ex:wconv-quotient (İki koordinatın fonksiyonları)
$\mathbb{R}^2$ içinde $(X_n, Y_n) \Rightarrow (X, Y)$ olsun. Toplam ve çarpım $\mathbb{R}^2$ üzerinde sürekli olduğu için $X_n + Y_n \Rightarrow X + Y$ ve $X_n Y_n \Rightarrow XY$ olur. $\mathbb{P}(Y = 0) = 0$ ise $x/0$ için hangi değer seçilirse seçilsin $X_n / Y_n \Rightarrow X / Y$ de olur: oran, kütlesi $0$ olan $\{y = 0\}$ doğrusunun dışında süreklidir. İkililerin birlikte yakınsamasının gerektiğine dikkat edin. $Y_n$ bir sabite yakınsadığında bunu @sec:wconv-slutsky kısmı sağlar.
:::

::: pitfall pit:wconv-marginals (Koordinatların yakınsaması birlikte yakınsama değildir)
Tek bir standart normal $Z$ için $X_n = Z$ ve $Y_n = (-1)^n Z$ olsun. O zaman $-Z$'nin dağılımı $Z$'ninkiyle aynı olduğundan $X_n \Rightarrow Z$ ve $Y_n \Rightarrow Z$ olur. Ama $X_n + Y_n$, çift $n$ için $2Z$, tek $n$ için $0$'dır, dolayısıyla dağılımda bir limiti yoktur. Sürekli dönüşüm teoremi, $(X_n, Y_n)$ ikilisinin $\mathbb{R}^2$'nin bir rastgele elemanı olarak yakınsamasını ister.
:::

::: check chk:wconv-mapping
1. $Z$ standart normal olmak üzere $X_n \Rightarrow Z$ olsun. $1/X_n$ dağılımda yakınsar mı? Neye?
2. $X$, $\{0, 1\}$ üzerinde düzgün olmak üzere $X_n \Rightarrow X$ olsun. @thm:wconv-mapping teoreminden $\lfloor X_n \rfloor \Rightarrow \lfloor X \rfloor$ sonucu çıkar mı?
3. $X_n \Rightarrow Z$ olsun. $\max(X_n, 0) \Rightarrow \max(Z, 0)$ olduğunu gösterin.
:::
