---
title: "Hermite teoremi"
source: content/T2-algebraic-number-theory/05-geometry-of-numbers/08-geon-hermite.md
source_hash: "9a1921b6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Verilen bir diskriminantı kaç sayı cismi alır? @eq:nrmd-quadratic gereğince onu en çok bir kuadratik cisim alır. $\theta = \sqrt[3]2$ olmak üzere üç $\mathbb{Q}(\theta)$, $\mathbb{Q}(\zeta_3\theta)$ ve $\mathbb{Q}(\zeta_3^2\theta)$ kübik cismi, $\mathbb{C}$'nin farklı alt cisimleridir ve hepsinin diskriminantı $-108$'dir. Ama derece verilmediğinde bile sayı her zaman sonludur. Bu, **diskriminantlar üzerine Hermite teoremi**dir (Hermite's theorem on discriminants).

## Sonlu sayıda cisim

::: theorem thm:geon-hermite (Hermite teoremi)
$X > 0$ olsun. $\lvert d_K \rvert \leq X$ olan yalnızca sonlu sayıda $K \subset \mathbb{C}$ sayı cismi vardır.
:::

::: lean thm:geon-hermite
:::

Fikir, $K$'yi üreten ve eşlenikleri sınırlı olan bir $\alpha$ tam sayısı bulmaktır. Böyle yalnızca sonlu sayıda tam sayı vardır. Bir üreteç eşleniklerinden farklı olmak zorundadır ve bunu, bir yönde uzun ve bütün ötekilerde ince olan bir dışbükey cisimle zorluyoruz.

::: proof
@eq:geon-lower gereğince derecesi $n$ ve $\lvert d_K \rvert \leq X$ olan bir cisim için $\pi^n \leq 4X$'tir. Demek ki $n$'nin sonlu sayıda değeri vardır. $\mathbb{Q}$ cismi tek bir cisimdir, dolayısıyla $n \geq 2$ olsun ve $(r_1, r_2)$ imzasını sabit tutalım. $K = \mathbb{Q}(\alpha)$ olan ve bütün eşleniklerinin mutlak değeri en çok $R$ olan bir $\alpha \in \mathcal{O}_K$ kuruyoruz; burada $R$ yalnızca $r_1$, $r_2$ ve $X$'e bağlıdır.

*Birinci durum, $r_1 \geq 1$.* $i \geq 2$ için $c_i = \frac12$ ve $c_1 = 2^{n-1}(\frac2\pi)^{r_2}\sqrt X$ ile @prop:geon-box önermesini $\mathfrak{a} = \mathcal{O}_K$'ye uygulayın. Önermedeki çarpım $c_1 \cdot 2^{-(n-1)} = (\frac2\pi)^{r_2}\sqrt X$'tir, dolayısıyla koşul geçerlidir. $\mathcal{O}_K$'de, $\lvert\sigma_1(\alpha)\rvert \leq c_1$ ve her $\sigma \neq \sigma_1$ gömmesi için $\lvert\sigma(\alpha)\rvert \leq \frac12$ olan bir $\alpha \neq 0$ elde ederiz. Bütün $\lvert\sigma(\alpha)\rvert$'ların çarpımı $\lvert\operatorname{N}(\alpha)\rvert \geq 1$'dir. Demek ki $\lvert\sigma_1(\alpha)\rvert > 1$'dir ve $\sigma_1(\alpha)$ öteki bütün $\sigma(\alpha)$'lardan farklıdır.

*İkinci durum, $r_1 = 0$.* Şimdi $\sigma_1$ karmaşıktır ve her $\alpha$ için $\lvert\bar\sigma_1(\alpha)\rvert = \lvert\sigma_1(\alpha)\rvert$'dır. Demek ki mutlak değerler üzerindeki bir sınır ikisini ayıramaz. Bunun yerine birinci koordinatta ince bir dikdörtgen alıyoruz. $c > 0$ için $C$, şunları sağlayan $(z_1, \dots, z_{r_2})$ noktalarının kümesi olsun:
$$ \lvert\operatorname{Re}z_1\rvert \leq \tfrac12, \qquad \lvert\operatorname{Im}z_1\rvert \leq c, \qquad \lvert z_k \rvert \leq \tfrac12 \quad (k = 2, \dots, r_2) . $$
Kompakt, dışbükey ve simetriktir ve hacmi $2c(\frac\pi4)^{r_2-1}$'dir. $c$'yi, bu $2^{n-r_2}\sqrt X$ olacak biçimde seçin. Bu, @thm:geon-covolume gereğince en az $2^n\operatorname{covol}(j_K(\mathcal{O}_K))$'dir, dolayısıyla @cor:geon-compact gereğince $\mathcal{O}_K$'de $j_K(\alpha) \in C$ olan bir $\alpha \neq 0$ vardır. Önceki gibi norm, $\lvert\sigma_1(\alpha)\rvert \geq 1$ olduğunu gösterir. $\sigma \neq \sigma_1, \bar\sigma_1$ için $\lvert\sigma(\alpha)\rvert \leq \frac12$'dir, dolayısıyla $\sigma_1(\alpha)$ bu $\sigma(\alpha)$'lardan farklıdır. Gerçek kısmının mutlak değeri en çok $\frac12$'dir, dolayısıyla sanal kısmı $0$ değildir. Demek ki $\sigma_1(\alpha) \neq \bar\sigma_1(\alpha)$ da geçerlidir.

Her iki durumda da $\sigma_1(\alpha)$ sayısı, $\sigma(\alpha)$ sayıları arasında yalnızca bir kez ortaya çıkar. @eq:nfld-char-poly gereğince $\alpha$'nın her eşleniği bunların arasında $n/d$ kez ortaya çıkar; burada $d$, $\alpha$'nın derecesidir. Demek ki $d = n$ ve $K = \mathbb{Q}(\alpha)$'dır.

@thm:nfld-bounded gereğince derecesi en çok $n$ olan ve eşleniklerinin mutlak değeri en çok $R$ olan yalnızca sonlu sayıda cebirsel tam sayı vardır. Bunların her biri tek bir cisim üretir. Demek ki sonlu sayıdaki $n$ ve $(r_1, r_2)$'nin her biri için sonlu sayıda $K$ cismi vardır.
:::

İspat aynı zamanda bir yöntemdir. $\lvert d_K \rvert \leq X$ olan her cismin bir üretecini içeren sonlu sayıda polinomu listeler. Listeler uzundur ve sayı cisimlerinin tabloları daha iyi sınırlarla yapılır.

::: example ex:geon-hermite-quadratic (Hermite'in ispatında kuadratik cisimler)
$n = 2$ ve $X = 8$ olsun. Birinci durumda $c_1 = 2\sqrt8 = 5.65\ldots$'tir, dolayısıyla $\alpha$, bir kökü $[-\frac12, \frac12]$'de ve öteki $[-c_1, c_1]$'de olan bir $x^2 + bx + c$'nin köküdür. $d_K \leq 8$ olan gerçek kuadratik cisimler $\mathbb{Q}(\sqrt5)$ ve $\mathbb{Q}(\sqrt2)$'dir. $\sqrt2 - 1$ ve eşleniği $-\sqrt2 - 1$ için polinom $x^2 + 2x - 1$'dir. $\mathbb{Q}(\sqrt5)$ için, $x^2 + 4x - 1$ ile $\sqrt5 - 2$ tam sayısı bu sınırları sağlar.
:::

## En küçük diskriminantlar

@eq:geon-lower alt sınırı ne kadar iyidir? Sıradaki tablo onu $2$, $3$ ve $4$ dereceleri için gerçekle karşılaştırır. En küçük değerler ispatsız ifade edilmiştir. Bunlar, daha büyük dereceler için olan değerlerle birlikte [@odlyzko1990, Tablo 1] içindedir.

| $(r_1, r_2)$ | $\lvert d_K \rvert$ için alt sınır | en küçük $\lvert d_K \rvert$ | $d_K$ | bir polinom |
| --- | --- | --- | --- | --- |
| $(2, 0)$ | $4$ | $5$ | $5$ | $x^2 - x - 1$ |
| $(0, 1)$ | $2.47$ | $3$ | $-3$ | $x^2 + x + 1$ |
| $(3, 0)$ | $20.25$ | $49$ | $49$ | $x^3 + x^2 - 2x - 1$ |
| $(1, 1)$ | $12.49$ | $23$ | $-23$ | $x^3 - x - 1$ |
| $(4, 0)$ | $113.78$ | $725$ | $725$ | $x^4 - x^3 - 3x^2 + x + 1$ |
| $(2, 1)$ | $70.18$ | $275$ | $-275$ | $x^4 - x^3 + 2x - 1$ |
| $(0, 2)$ | $43.29$ | $117$ | $117$ | $x^4 - x^3 - x^2 + x + 1$ |

Son iki sütun sınırın kendisiyle kontrol edilebilir. $d_K$ sayısı, polinomun diskriminantının bir $m^2$ karesine bölünmüş hâlidir (@thm:nrmd-index). $(2, 1)$ satırındaki polinom indirgenemezdir ve diskriminantı $-275 = -5^2 \cdot 11$'dir. $m$, $5$ olsaydı $\lvert d_K \rvert$, $11$ olurdu ve bu, $70.18$'den küçüktür. Demek ki $m = 1$'dir. Öteki satırlar benzerdir.

Gerçek değerler bizim sınırımızdan çok daha hızlı büyür (@fig:geon-discriminants). $K$'nin, Bölüm 10'un tanıttığı zeta fonksiyonuyla yapılan analitik yöntemler büyük dereceler için daha iyi sınırlar verir [@odlyzko1990].

::: figure fig:geon-discriminants {fig=t2-geon-discriminants width=0.88}
Derecesi $2$, $3$ ve $4$ olan her imza için, logaritmik ölçekte, @eq:geon-lower alt sınırı (içi boş noktalar) ve en küçük $\lvert d_K \rvert$ (dolu noktalar). Gerçek gömmelerin sayısı her derecede soldan sağa büyür.
:::

::: check chk:geon-hermite
1. $\pi^n/4$ sınırı gereğince $\lvert d_K \rvert \leq 100$ olan bir cisim hangi $n$ dereceleri için var olabilir?
2. İspatın birinci durumunda $\alpha \notin \mathbb{Q}$ olduğunu bilmek neden yetmez?
3. Birinci durum $r_1 = 0$ için nerede başarısız olur? $\mathbb{Q}(\zeta_5)$'te, $\lvert\sigma_1(\alpha)\rvert > 1$ ve $\lvert\sigma_2(\alpha)\rvert < 1$ olan ve cismi üretmeyen bir $\alpha$ verin.
:::
