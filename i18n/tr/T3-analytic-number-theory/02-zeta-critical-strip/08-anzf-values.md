---
title: "Özel değerler ve işaretler"
source: content/T3-analytic-number-theory/02-zeta-critical-strip/08-anzf-values.md
source_hash: "9e175de1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Geriye iki şey kaldı: $B$ sabitindeki $\zeta'(0)$ değeri ve gördüğümüz ilk sıfırın altında hiçbir sıfır bulunmadığının bir ispatı.

## Gerçek doğru üzerindeki değerler

::: proposition prop:anzf-zeta-prime-zero (0'daki değerler)
$\zeta(0) = -\frac12$ ve $\zeta'(0) = -\frac12 \log 2\pi$'dir.
:::

::: proof
Birinci değer @ex:anzf-zero-value içindedir. İkincisi için @eq:anzf-zeta-first formülünün $s = 0$'da türevini alın. Birinci terim $-1$ verir. Son terim, $\frac{s (s + 1)}{2}$ çarpı holomorf bir fonksiyondur ve çarpan $0$'da sıfır olur, oradaki türevi $\frac12$'dir. Demek ki $J = \int_1^\infty \frac{\{x\} - \{x\}^2}{x^2} \, dx$ ile $\zeta'(0) = -1 + \frac12 J$'dir. Aynı integral Stirling formülündedir. @eq:anzf-stirling formülünde $x \mapsto x - 1$ ötelemesi $R(1) = \frac12 J$ verir. $\log \Gamma(1) = 0$ olduğundan formül $z = 1$'de $0 = -1 + \frac12 \log 2\pi + \frac12 J$ der. Demek ki $\zeta'(0) = -1 + 1 - \frac12 \log 2\pi$'dir.
:::

$(0, 1)$ üzerinde zeta fonksiyonu negatiftir. $K = 0$ ve $N = 1$ için @eq:anzf-zeta-em formülündeki kalan $0$ ile $\frac\sigma{12}$ arasındadır, dolayısıyla
$$ \zeta(\sigma) \le \frac{1}{\sigma - 1} + \frac12 + \frac{\sigma}{12} < -1 + \frac12 + \frac1{12} < 0 \qquad (0 < \sigma < 1) . $$ {#eq:anzf-negative}
Örneğin $\zeta(\frac12) = -1.4603545\ldots$'tir. Demek ki aşikâr olmayan bir sıfır hiçbir zaman gerçek değildir.

Pozitif çift tam sayılarda @eq:gz-zeta-even gereğince $\zeta(2k)$, $\pi^{2k}$'nin rasyonel bir katıdır; negatif tam sayılarda değerler rasyoneldir (@prop:gz-zeta-bernoulli). $3, 5, 7, \dots$ tek tam sayılarında böyle bir formül bilinmemektedir. $N = 10$ ve $K = 5$ ile @eq:anzf-zeta-em formülü, $2 \cdot 10^{-14}$'ün altında bir hatayla $\zeta(3) = 1.2020569031596$ verir. Apéry $\zeta(3)$'ün irrasyonel olduğunu ispatladı [@apery1979]. Bunu ispatsız ifade ediyoruz. $\zeta(5)$'in irrasyonel olduğunun hakem değerlendirmesinden geçmiş bir ispatı Aralık 2026 itibarıyla bilinmemektedir. OpenAI'ın 9 Aralık 2026 tarihli bir ön baskısı, $\pi, \zeta(3), \zeta(5), \zeta(7), \dots$ sayılarının cebirsel bağımsız olduğunu öne sürüyor [@openai2026q] ve bu bölüm onu kullanmaz.

## 14 yüksekliğinin altında sıfır yoktur

Bir işaret değişimi bir sıfırı gösterir. Bir bölgede hiç sıfır olmadığı nasıl ispatlanır? Sıfırlar üzerinden toplam $0.0230957\ldots$'dir, bütün terimleri pozitiftir ve yüksekliği küçük olan bir sıfır büyük bir terim eklerdi. Demek ki bilinen birkaç sıfır, alçak bir sıfıra yer bırakmaz.

::: proposition prop:anzf-no-low-zero (Alçak sıfır yoktur)
$\zeta$'nın $|\gamma_\rho| \le 14$ olan aşikâr olmayan bir $\rho$ sıfırı yoktur.
:::

::: proof
$14$'ün üstünde on sıfır bulur ve terimlerini toplamdan çıkarırız. $14$'ün altındaki sıfırlar en az ikişer ikişer gelirdi ve iki tanesi fazladır.

*Adım 1: on sıfır.* @eq:gz-hardy-z içindeki $Z(t) = e^{i\vartheta(t)} \zeta(\frac12 + it)$ Hardy fonksiyonu gerçektir. Açısı $\vartheta(t) = \operatorname{Im} \log\Gamma(\frac14 + \frac{it}{2}) - \frac t2 \log \pi$'dir. Onu on bir noktada hesapladık.

| $t$ | $14$ | $14.2$ | $21.1$ | $25.1$ | $30.5$ | $33$ |
|---|---|---|---|---|---|---|
| $Z(t)$ | $-0.106$ | $0.052$ | $-0.088$ | $0.124$ | $-0.096$ | $0.091$ |

| $t$ | $37.6$ | $41$ | $43.4$ | $48.1$ | $49.8$ |
|---|---|---|---|---|---|
| $Z(t)$ | $-0.027$ | $0.120$ | $-0.137$ | $0.142$ | $-0.037$ |

$\zeta$'nın değerleri $N = 20$ ve $K = 6$ ile @eq:anzf-zeta-em formülünden gelir ve hatanın sınırı bütün noktalarda $2 \cdot 10^{-6}$'nın altındadır. Açı, $z = \frac14 + \frac{it}{2}$'de @eq:anzf-stirling formülünün ana teriminden gelir. $\delta = \frac\pi2$ ile @eq:anzf-stirling-bound gereğince hatası en çok $\frac{1}{6|z|} \le 0.024$'tür. Açıdaki bir hata, değeri en çok bu hata çarpı $|\zeta(\frac12 + it)|$ kadar değiştirir. Demek ki tablodaki her işaret ispatlanmıştır.

İşaretler sırayla değişir. Demek ki $Z$'nin herhangi iki komşu nokta arasında bir sıfırı vardır ve $\zeta$'nın kritik doğru üzerinde on farklı sıfırı vardır. $p$ aralığının sağ ucuysa bir $\frac12 + i\gamma_\rho$ sıfırı ile eşleniği, $\operatorname{Re} \frac1\rho$'ların toplamına $\frac{1}{1/4 + \gamma_\rho^2} \ge \frac{1}{1/4 + p^2}$ ekler. $14.2, 21.1, \dots, 49.8$ olan on sağ uç birlikte en az $0.01344$ verir. @eq:anzf-b-sum ve @eq:anzf-b-value gereğince bütün sıfırlar üzerinden toplam $0.02310$'dan küçüktür. Demek ki öteki bütün sıfırlar birlikte $0.00966$'dan az ekler.

*Adım 2: doğru üzerinde $14$'ün altındaki sıfırlar.* $s = \frac12 + it$'de $s (s - 1) = -(\frac14 + t^2)$'dir ve @eq:anzf-xi şunu verir:
$$ \xi\big( \tfrac12 + it \big) = -\tfrac12 \big( \tfrac14 + t^2 \big) \, \pi^{-1/4} \, \big| \Gamma\big( \tfrac14 + \tfrac{it}{2} \big) \big| \, Z(t) . $$ {#eq:anzf-xi-hardy}
$Z(14) < 0$ olduğundan $\xi(\frac12 + 14i) > 0$'dır. $\zeta(\frac12) < 0$ olduğundan $\xi(\frac12) > 0$'dır. Gerçek bir fonksiyon tam olarak, mertebesi tek sayı olan sıfırlarında işaret değiştirir. Demek ki $0 < t < 14$ olan sıfırların, mertebeleriyle sayılan sayısı çift sayıdır. Bu sayı $0$ değilse en az iki sıfır vardır ve eşlenikleriyle birlikte en az $\frac{2}{1/4 + 14^2} = 0.01019\ldots$ eklerler. Bu, $0.00966$'dan fazladır. Demek ki hiç yoktur.

*Adım 3: doğrunun dışındaki sıfırlar.* $\rho = \beta_\rho + i\gamma_\rho$, $|\gamma_\rho| \le 14$ olan böyle bir sıfır olsun. @eq:anzf-negative gereğince gerçek değildir. Demek ki @prop:anzf-zeros gereğince dört farklı sıfır vardır: $\beta_\rho \pm i\gamma_\rho$ ve $1 - \beta_\rho \pm i\gamma_\rho$. Bunlar şunu ekler:
$$ \frac{2\beta_\rho}{\beta_\rho^2 + \gamma_\rho^2} + \frac{2 (1 - \beta_\rho)}{(1 - \beta_\rho)^2 + \gamma_\rho^2} \ge \frac{2\beta_\rho + 2 (1 - \beta_\rho)}{1 + \gamma_\rho^2} \ge \frac{2}{197} = 0.01015\ldots $$
Bu, $0.00966$'dan fazladır, dolayısıyla böyle bir sıfır yoktur.
:::

İlk sıfır $14.1347\ldots$'dedir. İspat hiçbir sıfır tablosu kullanmadı, yalnızca $\zeta$'nın hataları ispatlanmış on bir değerini kullandı. Kısım 7.3, sıfırları argüman ilkesiyle herhangi bir yüksekliğe kadar sayar.

::: check chk:anzf-values
1. Yalnızca $\zeta$'nın $14.13$ yakınındaki sıfırının bulunduğunu bildiğimizi varsayın. 3. adım, doğrunun dışındaki sıfırlar için $|\gamma_\rho|$'ya hangi sınırı verirdi?
2. Bu ispat için $\operatorname{Re} \frac1\rho$ terimleri neden pozitif olmalıdır?
3. $\zeta(\sigma)$'nın $(1, \infty)$, $(0, 1)$ ve $(-2, 0)$ üzerindeki işaretleri nedir?
:::
