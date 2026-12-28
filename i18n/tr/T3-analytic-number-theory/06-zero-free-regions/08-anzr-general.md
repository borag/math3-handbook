---
title: "Büyümeden daha büyük bölgelere"
source: content/T3-analytic-number-theory/06-zero-free-regions/08-anzr-general.md
source_hash: "9676cf87"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:anzr-zeta teoreminin ispatı, yarıçapı $\frac12$ olan bir diskte yalnızca $|\zeta(s)| \le 2.4 |t|^{7/16}$ sınırını kullandı. Doğruya daha yakın yerde daha iyi bir sınır daha büyük bir bölge verir. Ama o zaman disk daha küçük olmalıdır ve $\frac{16M}{R}$ hatasının paydasında $R$ vardır.

## Genel teorem

::: theorem thm:anzr-general-region (Bir sınırdan bir bölge)
$t_0 \ge 2$ olsun ve $\varphi$ ile $\theta$, $[t_0, \infty)$ üzerinde şu özellikleri olan fonksiyonlar olsun: $\varphi$ azalmayandır ve $\varphi \ge 1$'dir, $\theta$ artmayandır ve $0 < \theta \le \frac12$'dir, $\log \frac1\theta \le \varphi$'dir. Şunu varsayalım:
$$ |\zeta(\sigma + it)| \le e^{\varphi(t)} \qquad \big( t \ge t_0 , \ \sigma \ge 1 - \theta(t) \big) . $$ {#eq:anzr-growth}
O zaman $t \ge \max(t_0 + 1, 14)$ için, şu koşul sağlandığında $\zeta(\sigma + it) \neq 0$'dır:
$$ \sigma \ge 1 - \frac{1}{5600} \cdot \frac{\theta(2t + 1)}{\varphi(2t + 1)} . $$ {#eq:anzr-general-region}
:::

::: proof
$\beta + i\gamma$, $\gamma \ge \max(t_0 + 1, 14)$ olan bir sıfır olsun ve $\theta = \theta(2\gamma + 1)$, $\varphi = \varphi(2\gamma + 1)$ yazın. $1 - \beta \le \frac\theta8$ olduğunu varsayabiliriz. @thm:anzr-zeta teoreminin ispatını daha küçük disklerle izliyoruz: $R = \theta$ ve merkezler $1 + \frac\theta8 + i\gamma$ ile $1 + \frac\theta8 + 2i\gamma$.

*Diskler.* Noktalarının yükseklikleri $\gamma - \frac12 \ge t_0$ ile $2\gamma + \frac12$ arasındadır ve gerçek kısımları en az $1 - \frac78 \theta$'dır. $\theta(t)$ azaldığından ve $\varphi(t)$ büyüdüğünden, @eq:anzr-growth her iki diskte $|\zeta| \le e^\varphi$ verir. Bir merkezde $\frac{1}{|\zeta(s_0)|} \le \zeta(1 + \frac\theta8) \le 1 + \frac8\theta \le \frac9\theta$'dır. Demek ki $M = \varphi + \log\frac9\theta \le 2\varphi + \log 9 \le 5\varphi$ alabiliriz ve $\frac{16M}{R} \le \frac{80 \varphi}{\theta}$'dır.

*Eşitsizlik.* Sıfırın birinci merkeze uzaklığı en çok $\frac\theta4$'tür. Demek ki $0 < \delta \le \frac{3\theta}{8}$ için yerel formül ve @eq:anzr-three-four-one, önceki gibi, şunu verir:
$$ \frac{4}{\delta + 1 - \beta} < \frac3\delta + 5 \cdot \frac{80 \varphi}{\theta} = \frac3\delta + \frac{400 \varphi}{\theta} . $$
$u = \sqrt{12} - 3$ ile $\delta = \frac{u \theta}{400 \varphi}$ koyun. @eq:anzr-choice içindeki gibi $1 - \beta > \frac{0.0717 \, \theta}{400 \varphi} > \frac{\theta}{5600 \varphi}$'dir.
:::

Demek ki genişlik bir sabit çarpı $\frac\theta\varphi$'dir.

| $\zeta$ için sınır | $\theta(t)$ | $\varphi(t)$ | genişlik |
|---|---|---|---|
| $t$'nin bir kuvveti (@cor:anzf-polynomial-growth) | $\frac12$ | $C \log t$ | $\frac{c}{\log t}$ |
| $\log t$'nin bir kuvveti (Littlewood) | $\frac{(\log\log t)^2}{\log t}$ | $C \log\log t$ | $\frac{c \log\log t}{\log t}$ |
| @eq:anzr-richert (Vinogradov, Korobov) | $\big( \frac{\log\log t}{\log t} \big)^{2/3}$ | $C \log\log t$ | $\frac{c}{(\log t)^{2/3} (\log\log t)^{1/3}}$ |

Her satırda varsayımlar, uygun bir $t_0$ ile $t \ge t_0$ için geçerlidir: büyük $t$ için $\theta$ fonksiyonu en çok $\frac12$'dir ve büyümez, $\log \frac1\theta \le \varphi$'dir. İkinci satırda, $\sigma \ge 1 - \theta(t)$ için $\zeta(s)$'nin en çok $\log t$'nin bir kuvveti olduğunu varsayıyoruz. Bölüm 9 bunu üstel toplamlarla ispatlar. Sınırdan bölgeye geçiş adımı @exr:anzr-littlewood alıştırmasıdır.

## Bilinen en büyük bölge

Vinogradov ve Korobov 1958'de, üstel toplamlar için şuna götüren bir yöntem buldu:
$$ |\zeta(\sigma + it)| \le A \, t^{B (1 - \sigma)^{3/2}} (\log t)^{2/3} \qquad \big( \tfrac12 \le \sigma \le 1 , \ t \ge 3 \big) . $$ {#eq:anzr-richert}
Ford bunu $A = 76.2$ ve $B = 4.45$ ile ispatladı [@ford2002]. Bunu ispatsız ifade ediyoruz. $\sigma \ge 1$ için @prop:anzf-near-one önermesini kullanın. $0 \le 1 - \sigma \le \theta(t)$ için $t$'nin kuvveti en çok $e^{B \log\log t}$'dir. Demek ki $\varphi(t) = (B + 1) \log\log t + C$ işler ve @thm:anzr-general-region tablonun son satırını verir. Burada da Ford'un bir sayısı vardır:
$$ \sigma \ge 1 - \frac{1}{57.54 \, (\log|t|)^{2/3} (\log\log|t|)^{1/3}} , \qquad |t| \ge 3 $$ {#eq:anzr-vinogradov-korobov}
için $\zeta(s) \neq 0$'dır [@ford2002b]. Aralık 2026 itibarıyla daha iyi hiçbir biçimin hakem değerlendirmesinden geçmiş bir ispatı yoktur. OpenAI'ın 30 Eylül 2026 tarihli bir ön baskısı, $\zeta(s)$'nin ve her Dirichlet L-fonksiyonunun $\sigma > \frac78$ olan hiçbir sıfırı olmadığını öne sürüyor [@openai2026m]. Ön baskı Riemann hipotezini öne sürmez. OpenAI'ın 11 Aralık 2026 tarihli daha sonraki bir ön baskısı, $\zeta(s)$ için ve her Dirichlet L-fonksiyonu için Riemann hipotezini öne sürüyor [@openai2026da]. Bu satırlar yazılırken iki ön baskı da hakem değerlendirmesinden geçmemiştir ve bu cilt onları kullanmaz. Üç genişlik @fig:anzr-regions içinde karşılaştırılır.

::: figure fig:anzr-regions {fig=t3-anzr-regions width=0.8}
Logaritmik ölçeklerde, $\log t$'ye karşı $\frac{1}{\log t}$ (düz çizgi), $\frac{\log\log t}{\log t}$ (kesikli) ve $\frac{1}{(\log t)^{2/3} (\log\log t)^{1/3}}$ (noktalı) genişlikleri. Bütün sabitler $1$'dir. Kesikli eğri, $\log t = 5504$'teki noktaya kadar en yüksek olandır. Oradan sonra noktalı olan kazanır.
:::

Verilen bir yükseklikte kimin kazandığına sabitler karar verir. @eq:anzr-vinogradov-korobov bölgesi, Kadiri'nin bölgesinden ancak $\big( \frac{\log t}{\log\log t} \big)^{1/3} > \frac{57.54}{5.69693}$ ise büyüktür. Bu, $\log t > 9429$ demektir.

::: check chk:anzr-general
1. $\theta > 0$ sabiti ile $\sigma \ge 1 - \theta$ için $|\zeta(s)| \le C \log t$ ise teorem ne verir? (Böyle bir sınır bilinmiyor.)
2. $\theta$ ve $\varphi$ neden $t$'de değil de $2t + 1$'de alınmalıdır?
:::
