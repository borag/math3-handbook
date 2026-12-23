---
title: "Türevi olmayan sürekli bir fonksiyon"
source: content/N8-fourier-analysis/04-series-at-work/07-fwrk-nowhere.md
source_hash: "423ee51e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N3, $0 < a < 1$ ve $b > 1$ olmak üzere $W(x) = \sum_{k \ge 0} a^k \cos(b^k \pi x)$ Weierstrass fonksiyonunu tanımladı (@def:baire-weierstrass-function). Weierstrass'ı izleyerek, $b$ tek sayı ve $ab > 1 + \frac{3\pi}{2}$ iken $W$'nin hiçbir noktada türevi olmadığını ispatladı (@prop:baire-weierstrass-function). N3 ayrıca Baire teoremiyle sürekli fonksiyonların çoğunun türevi olmadığını ispatladı (@thm:baire-nowhere-differentiable). Bu kısım, $W$'nin Fourier katsayılarını blok blok okuyarak, sonucu her $b \ge 2$ tam sayısı ve her $ab > 1$ için ispatlar.

## Gecikmeli ortalamalar

Fejér ortalamaları $\hat f(0)$ dışındaki her katsayıyı küçültür. Bir gecikmeli ortalama, düşük indisli katsayıları tam olarak korur.

::: definition def:fwrk-vallee-poussin (de la Vallée Poussin çekirdeği)
$N \ge 0$ için, $F_N$ Fejér çekirdeği olmak üzere, $T_N = 2 F_{2N+1} - F_N$'ye **de la Vallée Poussin çekirdeği** (de la Vallée Poussin kernel) denir.
:::

::: lean def:fwrk-vallee-poussin
:::

@prop:fejr-fejer-formula önermesinin 2. maddesi gereğince $T_N$'nin katsayıları şunlardır:
$$ \hat T_N(n) = \begin{cases} 1 & |n| \le N + 1 , \\ 2 - \frac{|n|}{N + 1} & N + 1 \le |n| \le 2N + 2 , \\ 0 & |n| \ge 2N + 2 . \end{cases} $$ {#eq:fwrk-vallee-poussin}
Demek ki $T_N * f = 2 \sigma_{2N+1} f - \sigma_N f$ olur; bu, $N + 1 \le k \le 2N + 1$ için $S_k f$ kısmi toplamlarının ortalamasıdır. Bu ortalama geç başlar, gecikmeli ortalama adı buradan gelir. @exr:fejr-vallee-poussin, $T_N$ negatif değerler almasına karşın $(T_N)$'nin $A = 3$ sınırıyla bir iyi çekirdekler dizisi olduğunu gösterdi. @fig:fwrk-vallee-poussin içindeki resim $T_5$'i $F_5$ ile ve $D_5$ Dirichlet çekirdeğiyle karşılaştırır.

::: figure fig:fwrk-vallee-poussin {fig=n8-fwrk-vallee-poussin panels=2 width=1.0}
(a)~$[-\pi, \pi]$ üzerinde $T_5$ (sürekli çizgi), $F_5$ (kesikli çizgi) ve $D_5$ (noktalı çizgi) çekirdekleri; tepe değerleri $T_5(0) = 18$, $F_5(0) = 6$ ve $D_5(0) = 11$'dir. (b)~Bunların $n$'ye göre katsayıları. $T_5$'in katsayıları $|n| \le 6$ için $1$'e eşittir ve $|n| = 12$'de $0$ olacak biçimde doğrusal olarak azalır.
:::

Sıradaki kestirim, gecikmeli ortalamaların, bir $\log N$ çarpanı farkıyla, $f$'nin bir noktadaki türevini gördüğünü söyler.

::: proposition prop:fwrk-vallee-poussin (Türevlenebilirlik noktasında gecikmeli ortalamalar) {lean="none: Mathlib has no de la Vallée Poussin kernel"}
$f$, $\mathbb{T}$ üzerinde sürekli ve $\theta_0$'da türevlenebilir olsun. Öyle bir $C$ sabiti vardır ki her $N \ge 0$ için şunlar olur:
$$ |(T_N * f)(\theta_0) - f(\theta_0)| \le C \, \frac{\log(N + 2)}{N + 1} , \qquad |(T_N * f)'(\theta_0)| \le C \log(N + 2) . $$
:::

::: proof
$(f(\theta_0 - t) - f(\theta_0))/t$ fark bölümlerinin $t \to 0$ iken bir limiti vardır, dolayısıyla bir $\delta > 0$ için $0 < |t| \le \delta$ iken sınırlıdırlar. $\delta \le |t| \le \pi$ için en çok $2 \max |f| / \delta$'dır. Demek ki $|t| \le \pi$ için $|f(\theta_0 - t) - f(\theta_0)| \le K |t|$ olan bir $K$ vardır.

Birinci sınır. $T_N$ için @def:fejr-good-kernel tanımının 1. özelliği gereğince
$$ (T_N * f)(\theta_0) - f(\theta_0) = \frac{1}{2\pi} \int_{-\pi}^{\pi} T_N(t) \big( f(\theta_0 - t) - f(\theta_0) \big) \, dt , $$
olur, dolayısıyla mutlak değeri en çok $K$ ile $\frac{1}{2\pi} \int |t| \, |T_N(t)| \, dt \le 2 m_{2N+1} + m_N$'nin çarpımıdır; burada $m_M = \frac{1}{2\pi} \int_{-\pi}^{\pi} |t| F_M(t) \, dt$'dir. İntegrali $|t| = \frac{1}{M + 1}$'de ayırın ve @prop:fejr-fejer-formula önermesinin 4. maddesini, yani $F_M \le M + 1$ ve $F_M(t) \le \pi^2/((M + 1) t^2)$ sınırlarını kullanın:
$$ m_M \le \frac{1}{\pi} \Big( \int_0^{1/(M+1)} (M + 1) t \, dt + \int_{1/(M+1)}^{\pi} \frac{\pi^2}{(M + 1) t} \, dt \Big) = \frac{1}{\pi (M + 1)} \Big( \frac12 + \pi^2 \log\big( \pi (M + 1) \big) \Big) . $$
$M = N$ ve $M = 2N + 1$ ile bu, birinci sınırı verir.

İkinci sınır. $T_N$ çekirdeği bir trigonometrik polinomdur, dolayısıyla $(T_N * f)(\theta) = \frac{1}{2\pi} \int T_N(\theta - \varphi) f(\varphi) \, d\varphi$'nin türevini integralin içinde alabiliriz. $T_N'$ fonksiyonunun periyodu $2\pi$ olduğundan integrali $0$'dır ve şu olur:
$$ (T_N * f)'(\theta_0) = \frac{1}{2\pi} \int_{-\pi}^{\pi} T_N'(t) \big( f(\theta_0 - t) - f(\theta_0) \big) \, dt . $$
Demek ki $|(T_N * f)'(\theta_0)| \le K (2 p_{2N+1} + p_N)$ olur; burada $p_M = \frac{1}{2\pi} \int_{-\pi}^{\pi} |t| \, |F_M'(t)| \, dt$'dir. @prop:fejr-fejer-formula önermesinin 2. maddesi gereğince $|F_M'| \le \sum_{|n| \le M} |n| = M (M + 1)$ olur. $s = \sin\frac t2$ ve $S = \sin\frac{(M + 1) t}{2}$ ile @prop:fejr-fejer-formula önermesinin 3. maddesinin türevi alınınca
$$ F_M'(t) = \frac{S \cos\frac{(M+1)t}{2}}{s^2} - \frac{S^2 \cos\frac t2}{(M + 1) s^3} , \qquad |F_M'(t)| \le \frac{1}{s^2} + \frac{1}{(M + 1) |s|^3} . $$
$|t| \le \pi$ için $|s| \ge |t|/\pi$, $|t| \ge \frac{1}{M + 1}$ için de $\frac{1}{(M + 1)|t|} \le 1$ olur. Demek ki orada $|F_M'(t)| \le (\pi^2 + \pi^3)/t^2 \le 2\pi^3/t^2$'dir. Önceki gibi $|t| = \frac{1}{M+1}$'de ayırınca
$$ p_M \le \frac{1}{\pi} \Big( \int_0^{1/(M+1)} M (M + 1) t \, dt + \int_{1/(M+1)}^{\pi} \frac{2\pi^3}{t} \, dt \Big) \le \frac{1}{2\pi} + 2\pi^2 \log\big( \pi (M + 1) \big) . $$
$M = N$ ve $M = 2N + 1$ ile bu, ikinci sınırı verir.
:::

## Teorem

$g(\theta) = W(\theta/\pi) = \sum_{k \ge 0} a^k \cos(b^k \theta)$ koyun. $b$ bir tam sayı iken $g$'nin periyodu $2\pi$'dir ve $W$'nin $x$'te türevi, ancak ve ancak $g$'nin $\pi x$'te türevi varsa vardır.

::: theorem thm:fwrk-nowhere (Hiçbir yerde türevlenemeyen fonksiyonlar) {lean="none: Mathlib has no Weierstrass function and no proof that it is nowhere differentiable"}
$0 < a < 1$ olsun, $b \ge 2$ bir tam sayı olsun ve $ab > 1$ olsun. O zaman $W$ Weierstrass fonksiyonunun hiçbir noktada sonlu türevi yoktur.
:::

::: proof
$g$'nin $\theta_0$'da türevi olduğunu varsayalım. $s_n = \sum_{k=0}^{n} a^k \cos(b^k \theta)$, $g$'nin serisinin kısmi toplamları olsun. $n \ge 0$ için $N = b^n - 1$ alın. @eq:fwrk-vallee-poussin gereğince $|m| \le b^n$ için $\hat T_N(m) = 1$ ve $|m| \ge 2b^n$ için $\hat T_N(m) = 0$'dır. $T_N * e^{im\theta} = \hat T_N(m) e^{im\theta}$ ve $\hat T_N$ çift olduğundan $T_N * \cos(m \theta) = \hat T_N(m) \cos(m\theta)$ olur. $g$'nin serisi düzgün yakınsar, dolayısıyla evrişimi terim terim alabiliriz. $k \le n$ için $b^k$ frekansı en çok $b^n$'dir, $k \ge n + 1$ için ise en az $b^{n+1} \ge 2 b^n$'dir. Böylece şu olur:
$$ T_{b^n - 1} * g = s_n . $$
Şimdi @prop:fwrk-vallee-poussin, $N + 1 = b^n$ ile, şu koşulları sağlayan bir $C$ sabiti verir:
$$ |s_n(\theta_0) - g(\theta_0)| \le C \, \frac{\log(b^n + 1)}{b^n} , \qquad |s_n'(\theta_0)| \le C \log(b^n + 1) . $$
$n \ge 1$ için $\log(b^n + 1) \le n \log(2b)$ olduğundan, öyle bir $C_1$ sabiti vardır ki bütün $n \ge 1$ için $|s_n(\theta_0) - g(\theta_0)| \le C_1 n b^{-n}$ ve $|s_n'(\theta_0)| \le C_1 n$ olur. Ardışık iki kısmi toplamın farkı tek bir terimdir:
$$ a^n \cos(b^n \theta_0) = s_n(\theta_0) - s_{n-1}(\theta_0) , \qquad -(ab)^n \sin(b^n \theta_0) = s_n'(\theta_0) - s_{n-1}'(\theta_0) . $$
$n \ge 2$ için birincisi $a^n |\cos(b^n \theta_0)| \le C_1 (n + b(n - 1)) b^{-n}$, dolayısıyla $|\cos(b^n \theta_0)| \le C_1 (1 + b) n (ab)^{-n}$ verir. İkincisi $|\sin(b^n \theta_0)| \le 2 C_1 n (ab)^{-n}$ verir. $ab > 1$ olduğundan $n \to \infty$ iken ikisi de $0$'a yakınsar ve bu, $\cos^2 + \sin^2 = 1$ ile çelişir.
:::

İspat yalnızca katsayıların biçimini kullanır: katsayılar seyrek $b^k$ frekanslarındadır ve $T_{b^n - 1}$ seriyi bunların ikisi arasında keser. Yöntem Stein ve Shakarchi'yi izler [@steinshakarchi2003a, Bölüm 4]. N3'ün $ab = \frac32$ olan $\sum 2^{-k} \cos(3^k \pi x)$ örneği de kapsanır. @fig:fwrk-weierstrass onu iki yakınlaştırmayla çizer.

::: figure fig:fwrk-weierstrass {fig=n8-fwrk-weierstrass panels=3 width=1.0}
$k = 14$'e kadar toplanmış $W(x) = \sum_{k \ge 0} 2^{-k} \cos(3^k \pi x)$ Weierstrass fonksiyonu. (a)~$[-1, 1]$ üzerinde. (b)~(a)'da işaretlenmiş, $x = 0.3$ çevresindeki, genişliği $\frac29$ olan kutu üzerinde. (c)~(b)'de işaretlenmiş, genişliği $\frac{2}{81}$ olan kutu üzerinde. Üç görünümün yükseklikleri $4.00$, $1.52$ ve $0.43$'tür. $9$ kat her yakınlaştırmada yükseklik $4$'ten küçük bir çarpana bölünür ve grafik önceki kadar pürüzlü kalır.
:::

$ab = 1$'de $n (ab)^{-n} = n$ sınırı artık $0$'a yakınsamaz ve @prop:fwrk-vallee-poussin içindeki $\log N$ çarpanı teoremin kaybına yol açar. Hardy 1916'da, daha ince bir akıl yürütmeyle, $ab \ge 1$ olan her gerçek $b > 1$ için $W$'nin hiçbir noktada sonlu türevi olmadığını ispatladı [@hardy1916].

::: check chk:fwrk-nowhere
1. Bütün $n$'ler için $\hat T_2(n)$'yi hesaplayın ve $T_2(0) = 2 F_5(0) - F_2(0)$ eşitliğini kontrol edin.
2. @thm:fwrk-nowhere teoreminin ispatında $T_{b^n - 1}$ hangi katsayıları kesin olarak $0$ ile $1$ arasında olan bir sayıyla çarpar ve bu neden önemli değildir?
3. $ab < 1$ iken @thm:fwrk-nowhere teoreminin ispatı nerede bozulur ve N3 o zaman ne olduğunu söyler?
:::
