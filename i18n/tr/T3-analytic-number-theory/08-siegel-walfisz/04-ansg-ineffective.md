---
title: "Hiç kimsenin hesaplayamadığı bir sabit"
source: content/T3-analytic-number-theory/08-siegel-walfisz/04-ansg-ineffective.md
source_hash: "e2d24000"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İspatın bildiği

Siegel teoremi bir $C(\varepsilon)$ sayısının var olduğunu söyler. $\varepsilon > \frac12$ için bir tane yazabiliriz, çünkü $L(1, \chi) \ge \frac{c}{\sqrt q \log q}$ bilinen bir $c$ ile geçerlidir. $\varepsilon < \frac12$ için, diyelim $\varepsilon = \frac14$ için, bugün hiç kimse $C(\varepsilon)$'un bir değerini bilmiyor. İspat onu nerede kaybetti?

Durum 1'de sabit açıkça verilmiştir (@fig:ansg-two-cases). Durum 2'de $q_1$'i ve $\beta_1$'i içerir ve ispat bunları bulmak için hiçbir yol vermez. Üstelik ispat hangi durumun doğru olduğunu söylemez.

::: figure fig:ansg-two-cases {fig=t3-ansg-two-cases width=0.95}
Siegel teoreminin ispatının planı. Sol dal, hesaplanabilen bir sabitle biter. Sağ dal, bilinmeyen $q_1$ ve $\beta_1$ sayılarını içeren bir sabitle biter.
:::

::: definition def:ansg-ineffective (Etkin ve etkin olmayan sabitler)
Bir teoremin şunu söylediğini varsayın: belirli bir özelliği taşıyan bir $C$ sabiti vardır. Onun bir ispatı, böyle bir $C$'yi sonlu sayıda adımda hesaplayan bir yöntem de veriyorsa *etkin*dir. İspat yalnızca $C$'nin var olduğunu gösteriyor ve böyle bir yöntem vermiyorsa $C$'ye **etkin olmayan sabit** (ineffective constant) deriz.
:::

Demek ki sözcük sayı üzerine değil, bir ispat üzerinedir. Biri bir gün daha iyi bir ispat bulabilir.

## Küçük bir model

::: example ex:ansg-odd-perfect (Bir evet ya da hayırdan bir sabit)
Bir sayı, $6 = 1 + 2 + 3$ gibi, has bölenlerinin toplamıysa mükemmeldir. Tek sayı olan bir mükemmel sayının var olup olmadığı bilinmiyor.

*İddia.* Şu özelliği taşıyan bir $C$ sabiti vardır: tek sayı olan bir mükemmel sayı varsa, en çok $C$ olan bir tane vardır.

*İspat.* Tek sayı olan bir mükemmel sayı yoksa $C = 1$ olsun. Varsa $C$ bunların en küçüğü olsun.

İspat doğrudur ve hiçbir sayı vermez. Bir önermenin doğru ya da yanlış olmasını kullanır ve hangisi olduğunu hiç kimse söyleyemez.
:::

Siegel'in ispatı bu biçimdedir ve @exr:ansg-lean onun mantıksal kısmını Lean'de yazar. Sabiti ne etkin kılardı?

- *Sıfır olmadığının bir ispatı.* Hiçbir L-fonksiyonunun $[1 - \delta, 1)$'de sıfırı olmadığı gösterilebilseydi durum 1'de olurduk. Genelleştirilmiş Riemann hipotezi altında $L(1, \chi) \ge \frac{c}{\log q}$ bile bilinen bir $c$ ile geçerlidir (@exr:ansg-grh-class-number).
- *Var olan bir sıfır.* $[1 - \delta, 1)$'de bir $\beta_1$ sıfırı olan tek bir $\chi_1$ karakteri bulunabilseydi durum 2, öteki bütün karakterler için açıkça verilmiş sınırlar verirdi.

Kötü durum, var olabilecek ve hiç kimsenin göremediği bir sıfırdır.

## En çok bir istisna

Bilinmeyen ne kadar kötü olabilir? İki karakter, sabiti iyi olan bir sınırı çiğneseydi, birincisi kendini ikincisine gösterirdi. Tatuzawa'nın bu fikri, bir istisna pahasına sabiti açıkça yazılabilir hâle getirir.

::: theorem thm:ansg-tatuzawa (Tatuzawa)
$0 < \varepsilon \le 1$ olsun. O zaman modülü $q > 1$ olan bütün gerçek ilkel $\chi$ karakterleri için, en çok bir istisnayla, şu geçerlidir:
$$ L(1, \chi) \ge \frac{\varepsilon^3}{7776} \, q^{-\varepsilon} . $$ {#eq:ansg-tatuzawa}
:::

İspat @exr:ansg-tatuzawa alıştırmasıdır. $q_1 \le q_2$ olmak üzere $\chi_1$ ve $\chi_2$'nin ikisinin de sınırı çiğnediğini varsayın. Durum 1 gereğince her birinin $1$ yakınında bir sıfırı vardır. Şimdi sabit tutulan karakterin rolünde $\chi_1$ vardır ve $L(1, \chi_1)$'e bölmemiz ve $1 - \beta_1$ ile çarpmamız gerekir. Ortalama değer teoremi gereğince $L(1, \chi_1)$ en çok, $1 - \beta_1$ çarpı $\log q_1$'in bir kuvvetidir. Demek ki bilinmeyen $\beta_1$ götürülür ve $q_1 \le q_2$, $q_1$'i ortadan kaldırır.

Tatuzawa'nın kendi sınırı daha iyidir. Bütün $\varepsilon > 0$ için, olası tek bir istisnayla, $L(1, \chi) > \frac{\varepsilon}{10} q^{-\varepsilon}$ olduğunu ispatlar [@tatuzawa1951, Teorem 1]. İstisnai karakter $\varepsilon$'a bağlı olabilir ve onu hiç kimse adlandıramaz.

::: check chk:ansg-ineffective
1. Bir ispat şunu gösteriyor: “öyle bir $n_0$ vardır ki her $n \ge n_0$ bu özelliği taşır”. Böyle bir $n_0$'ın etkin olduğu bir örnek verin ve nasıl elde edildiğini söyleyin.
2. Birinin, $\delta = \frac{1}{96}$ için $[1 - \delta, 1)$'de bir $L(s, \chi_1)$'in bir sıfırını bulduğunu varsayın. Siegel'in sabiti hangi $\varepsilon$'lar için etkin olur?
3. @thm:ansg-tatuzawa, $\chi_{-163}$ karakteri için etkin bir sınır verir mi?
:::
