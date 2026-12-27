---
title: "Cebirsel kapanış tam değildir"
source: content/T5-local-fields/05-extensions/09-lext-complex.md
source_hash: "bf975e31"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Q}_p$'nin mutlak değeri $\bar{\mathbb{Q}}_p$'ye tek bir biçimde genişler. $\bar{\mathbb{Q}}_p$'deki her sonlu genişleme tamdır. Birleşimleri ise tam değildir.

::: proposition prop:lext-not-complete (Limiti olmayan bir seri) {lean="none: the proof needs the roots of unity of order prime to p in finite extensions of the p-adic numbers, which this library has not stated yet"}
$n \geq 1$ için $a_n \in \bar{\mathbb{Q}}_p$, mertebesi $p^{n!} - 1$ olan bir birim kök olsun. $\sum_{n \geq 1} a_np^n$ serisinin $\bar{\mathbb{Q}}_p$'de limiti yoktur. Demek ki $\bar{\mathbb{Q}}_p$ tam değildir.
:::

::: proof
Terimler $0$'a yakınsar, dolayısıyla kısmi toplamlar bir Cauchy dizisidir. Bir $\alpha \in \bar{\mathbb{Q}}_p$ limitleri olduğunu varsayın. $E = \mathbb{Q}_p(\alpha)$ ve $d = [E : \mathbb{Q}_p]$ olsun.

**Bütün $a_n$'ler $E$'dedir.** $\sigma$, $\bar{\mathbb{Q}}_p$'nin $E$ üzerindeki bir otomorfizması olsun. Mutlak değeri korur, dolayısıyla süreklidir ve şu geçerlidir:
$$ 0 = \sigma(\alpha) - \alpha = \sum_{n \geq 1} \bigl( \sigma(a_n) - a_n \bigr)p^n . $$
Bir $n$ için $\sigma(a_n) \neq a_n$ olduğunu varsayın ve $m$ bunların en küçüğü olsun. $\sigma(a_m)$ ve $a_m$ sayıları, $N = p^{m!} - 1$ ile $x^N - 1$'in farklı kökleridir ve bu polinom $p$ modülünde ayrılabilirdir. Demek ki kalan sınıfı cismindeki sınıfları farklıdır ve $\lvert \sigma(a_m) - a_m \rvert = 1$'dir. O zaman $n = m$ olan terimin büyüklüğü $p^{-m}$'dir ve öteki bütün terimler daha küçüktür. Demek ki toplam $0$ değildir, bu ise bir çelişkidir. Dolayısıyla her $\sigma$ bütün $a_n$'leri sabit bırakır. $\mathbb{Q}_p$'nin karakteristiği $0$ olduğundan $a_n \in E$ çıkar.

**Kalan sınıfı cismi fazla büyüktür.** $a_n$'nin $E$'nin kalan sınıfı cismindeki sınıfının mertebesi de $p^{n!} - 1$'dir. Demek ki kalan sınıfı cisminin en az $p^{n!}$ elemanı vardır ve bütün $n$ için $n! \leq f(E/\mathbb{Q}_p) \leq d$ olur. Bu olanaksızdır.
:::

İspat hızlı büyümeyi yalnızca son adımda kullanır. Mertebeleri $p$ ile aralarında asal ve sınırsız olan herhangi bir birim kök dizisi de aynı ölçüde işe yarar.

Demek ki bir kez daha tamlıyoruz. Tamlama cebirsel kapalı mıdır, yoksa yeniden mi başlamalıyız? Sıradaki teorem sürecin burada sona erdiğini söyler.

::: theorem thm:lext-complex (Cebirsel kapalı bir cismin tamlaması) {lean="none: this library has the statement only in characteristic zero"}
$M$, Arşimetçi olmayan bir mutlak değeri olan cebirsel kapalı bir cisim olsun. O zaman $\hat M$ tamlaması cebirsel kapalıdır.
:::

::: proof
$g \in \hat M[x]$, derecesi $n \geq 1$ olan monik ve indirgenemez bir polinom olsun. $\alpha$, $g(x)$'in, $\hat M$'nin sonlu dereceli bir genişlemesindeki, mutlak değeri @thm:lext-extension ile verilen bir kökü olsun. $M$, $\hat M$'de yoğun olduğundan $\lVert g - g_j \rVert \to 0$ olan $n$ dereceli monik $g_j \in M[x]$ polinomları vardır. Her $g_j(x)$, $M$ üzerinde doğrusal çarpanların bir çarpımıdır. @lem:lext-continuity gereğince onun şunu sağlayan bir $\beta_j \in M$ kökü vardır:
$$ \lvert \alpha - \beta_j \rvert \leq \bigl( \lVert g - g_j \rVert \cdot \max(1, \lvert \alpha \rvert)^{n - 1} \bigr)^{1/n} \to 0 . $$
Demek ki $\alpha$, $M$'deki bir dizinin limitidir. Tam $\hat M$ cismi $\hat M(\alpha)$'da kapalıdır, dolayısıyla $\alpha \in \hat M$ ve $n = 1$'dir.
:::

::: definition def:lext-complex ($\mathbb{C}_p$ cismi)
$\bar{\mathbb{Q}}_p$'nin mutlak değeri için tamlaması olan $\mathbb{C}_p$ cisminin elemanlarına **p-adik karmaşık sayılar** (p-adic complex numbers) denir.
:::

::: lean def:lext-complex
:::

Demek ki $\mathbb{C}_p$ tam ve cebirsel kapalıdır ve $\bar{\mathbb{Q}}_p$ onda yoğundur. Değer grubu ve kalan sınıfı cismi $\bar{\mathbb{Q}}_p$'ninkilerle aynıdır (@prop:lcmp-invariants). Değer grubu $p^{\mathbb{Q}}$ ve kalan sınıfı cismi $\bar{\mathbb{F}}_p$'dir. @fig:lext-complex, $\mathbb{Q}$'dan $\mathbb{C}_p$'ye üç adımı gösterir.

::: figure fig:lext-complex {fig=t5-lext-complex width=0.95}
$\mathbb{Q}$'dan $\mathbb{C}_p$'ye. Bir tamlama limitler ekler ve değer grubu ile kalan sınıfı cismini korur. Cebirsel kapanış kökler ekler ve ikisini de büyütür. İkinci tamlamadan sonra cisim tam ve cebirsel kapalıdır.
:::

Adımın, tablonun gösterdiği gibi, bir bedeli vardır. Tablo dört cismi $\mathbb{R}$ ve $\mathbb{C}$ ile karşılaştırır.

| Cisim | tam | cebirsel kapalı | değer grubu | kalan sınıfı cismi | yerel kompakt |
|---|---|---|---|---|---|
| $\mathbb{Q}$, $p$-adik | hayır | hayır | $p^{\mathbb{Z}}$ | $\mathbb{F}_p$ | hayır |
| $\mathbb{Q}_p$ | evet | hayır | $p^{\mathbb{Z}}$ | $\mathbb{F}_p$ | evet |
| $\bar{\mathbb{Q}}_p$ | hayır | evet | $p^{\mathbb{Q}}$ | $\bar{\mathbb{F}}_p$ | hayır |
| $\mathbb{C}_p$ | evet | evet | $p^{\mathbb{Q}}$ | $\bar{\mathbb{F}}_p$ | hayır |
| $\mathbb{R}$ | evet | hayır | | | evet |
| $\mathbb{C}$ | evet | evet | | | evet |

$\mathbb{C}$ cisminin $\mathbb{R}$ üzerindeki derecesi $2$'dir. Ama $\mathbb{C}_p$'nin $\mathbb{Q}_p$ üzerindeki derecesi sonsuzdur ve $\mathbb{C}_p$ bir yerel cisim değildir. Kalan sınıfı cismi sonsuzdur, dolayısıyla birim yuvar kompakt değildir (@thm:lcmp-locally-compact). $\mathbb{C}_p$'de kuvvet serileriyle analiz yapılabilir ve Bölüm 4 buna logaritma ile başladı. Bu cildin geri kalanı çoğunlukla $\mathbb{Q}_p$'nin sonlu genişlemelerini kullanır ve bunların her biri tamdır.

::: check chk:lext-complex
1. @prop:lext-not-complete önermesinde $s_m = \sum_{n = 1}^{m} a_np^n$ olsun. $\mathbb{Q}_p(s_m)$ hangi cisimdir ve derecesi nedir?
2. @thm:lext-complex teoreminin ispatı $g(x)$'in ayrılabilir olduğunu kullanmaz. Bu hangi karakteristikte önemlidir?
3. $\mathbb{C}_p$, $\mathbb{Q}_p$'nin sayılabilir çoklukta sonlu genişlemesinin tamlamalarının birleşimi midir?
:::
