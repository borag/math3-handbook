---
title: Dönme sayısı
source: content/N10-dynamical-systems/06-circle-homeomorphisms/02-rotn-rotation-number.md
source_hash: "049d3813"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$R_\alpha$ dönmesi her noktayı $\alpha$ kadar kaydırır. Çember homeomorfizması farklı noktaları farklı miktarlarda kaydırır, ama Poincaré yine de onun bir ortalama dönmesi olduğunu buldu ve bu ortalama her yörünge için aynıdır. Bu kısım ortalamanın var olduğunu ispatlar, onu hata sınırıyla hesaplar ve eşleniklik altında değişmediğini, dönüşüme sürekli olarak bağlı olduğunu gösterir.

## Ortalama yer değiştirme

$F$, bir çember homeomorfizmasının yükseltmesi olsun. $x$ noktası $n$ adımda $F^n(x) - x$ kadar taşınır, bu yüzden $(F^n(x) - x)/n$ onun adım başına ortalama yer değiştirmesidir. İlk gözlem, iki noktanın birbirinden hiçbir zaman bir tam tur kadar uzaklaşmadığıdır.

::: lemma lem:rotn-displacement (Yer değiştirmeler birbirine yakın kalır)
Her $x, y \in \mathbb{R}$ ve $n \ge 0$ için
$$ \big| (F^n(x) - x) - (F^n(y) - y) \big| < 1 . $$
:::

::: proof
İki yer değiştirme de değişkenine göre $1$ periyotludur, bu yüzden $y \le x < y + 1$ alabiliriz. $F^n$ artan olduğundan $F^n(y) \le F^n(x) < F^n(y + 1) = F^n(y) + 1$ olur. Böylece $F^n(x) - F^n(y)$ ve $x - y$ sayıları ikisi de $[0, 1)$ aralığındadır ve farkları $(-1, 1)$ aralığındadır.
:::

::: theorem thm:rotn-rotation-number (Dönme sayısı vardır)
$F$, bir çember homeomorfizmasının yükseltmesi olsun. Şu limit
$$ \rho(F) = \lim_{n \to \infty} \frac{F^n(x) - x}{n} $$ {#eq:rotn-rotation-number}
her $x \in \mathbb{R}$ için vardır ve $x$'e bağlı değildir. Her $x$ ve her $n \ge 1$ için
$$ |F^n(x) - x - n \rho(F)| < 1 . $$ {#eq:rotn-error}
Ayrıca her $k$ tam sayısı için $\rho(F + k) = \rho(F) + k$ olur.
:::

::: proof
$M_n$ ve $m_n$, $F^n(x) - x$ yer değiştirmesinin en büyük ve en küçük değeri olsun. Yer değiştirme $1$ periyotlu ve sürekli olduğundan bu değerler vardır ve @lem:rotn-displacement gereğince $M_n - m_n < 1$ olur. $n, k \ge 1$ için
$$ F^{n + k}(x) - x = \big( F^n(F^k(x)) - F^k(x) \big) + \big( F^k(x) - x \big) , $$
olduğundan $M_{n + k} \le M_n + M_k$ ve $m_{n + k} \ge m_n + m_k$ bulunur. $(M_n)$ dizisi alttoplamsal, $(m_n)$ dizisi üsttoplamsaldır.

$M_n/n$ değerinin $\rho^+ = \inf_k M_k/k$ sayısına yakınsadığını gösterelim. İnfimum sonludur, çünkü $M_k \ge m_k \ge k m_1$. $k$'yi sabitleyin ve $n = jk + r$ yazın, burada $0 \le r < k$. Alttoplamsallık, $M_0 = 0$ ile, $M_n \le j M_k + M_r$ verir. $n$'ye bölün ve $n \to \infty$ alın. O zaman $j/n \to 1/k$ olur ve $M_r$ sonlu sayıda değer alır, bu yüzden $\limsup M_n/n \le M_k/k$ olur. $k$ keyfî olduğundan $\limsup M_n/n \le \rho^+ \le \liminf M_n/n$ bulunur. Aynı biçimde $m_n/n$ değeri $\rho^- = \sup_k m_k/k$ sayısına yakınsar.

$0 \le M_n - m_n < 1$ olduğundan iki limit eşittir; ortak değerlerine $\rho(F)$ deyin. O zaman infimum ve supremumun tanımı gereğince her $n$ için $m_n \le n\rho(F) \le M_n$ olur. $F^n(x) - x$ yer değiştirmesi de uzunluğu $1$'den küçük olan $[m_n, M_n]$ aralığındadır, bu da @eq:rotn-error eşitsizliğini ispatlar. @eq:rotn-error eşitsizliğini $n$'ye bölerek her $x$ için @eq:rotn-rotation-number limitini elde ederiz. Son olarak @lem:rotn-lift gereğince $(F + k)^n(x) = F^n(x) + nk$ olur ve bu $\rho(F + k) = \rho(F) + k$ sonucunu verir.
:::

$f$'nin yükseltmeleri birbirinden tam sayılarla farklıdır, limitleri de öyle. Bu yüzden $\rho(F)$ sayısının $1$ modülündeki sınıfı yalnızca $f$'ye bağlıdır.

::: definition def:rotn-rotation-number (Dönme sayısı)
Bir $f$ çember homeomorfizmasının **dönme sayısı** (rotation number), $\rho(f) = \pi(\rho(F)) \in \mathbb{S}$ noktasıdır; burada $F$, $f$'nin herhangi bir yükseltmesidir. $\rho(F)$ gerçek sayısı yükseltmenin *öteleme sayısı*dır (translation number).
:::

$\rho(f)$ değerini çoğu zaman onu temsil eden, $[0, 1)$ aralığındaki sayı olarak yazarız. $F(x) = x + \alpha$ yükseltmesi için $F^n(x) - x = n\alpha$ olduğundan $R_\alpha$ dönmesinin dönme sayısı $\rho(R_\alpha) = \alpha \bmod 1$ olur. @fig:rotn-lift içindeki $x + 0.2 + 0.1 \sin 2\pi x$ yükseltmesi için yer değiştirme her adımda $[0.1, 0.3]$ aralığındadır, bu yüzden $\rho$ da $[0.1, 0.3]$ aralığındadır. Bir $p$ sabit noktası olan çember homeomorfizması için $\rho(f) = 0$ olur: bir yükseltmede $F(p) = p + k$ olur, o zaman $F^n(p) = p + nk$ ve $\rho(F) = k$ bulunur.

@fig:rotn-subadditive içindeki resim, @eq:rotn-error ile verilen bandı gösteriyor. Üç noktanın yer değiştirmeleri aynı eğimle büyür ve $n\rho$ doğrusu çevresinde genişliği $2$ olan bir şeridin içinde kalır.

::: figure fig:rotn-subadditive {fig=n10-rotn-subadditive panels=2 width=1.0}
@eq:rotn-arnold içindeki $F_{\omega, K}$ yükseltmesinin $\omega = 0.3$ ve $K = 0.8$ için yer değiştirmeleri; dönme sayısı $\rho = 0.2813$'tür. (a) $x = 0$, $\frac13$ ve $\frac23$ için ve $0 \le n \le 30$ için $F^n(x) - x$ yer değiştirmesi, $|y - n\rho| < 1$ bandının (boyalı) içinde. (b) En büyük ve en küçük yer değiştirmenin $M_n/n$ ve $m_n/n$ oranları, $1 \le n \le 60$ için. Bunlar $\rho$'ya yukarıdan ve aşağıdan yakınsar ve $M_n - m_n < 1$ olur.
:::

## Dönme sayısını hesaplamak

@eq:rotn-error sınırı, tanımı hatası garantili bir algoritmaya dönüştürür. Tek bir yörünge yeter ve $F(y + j) = F(y) + j$ olduğundan $F^n(0)$ değerlerinin tam kısımları kesirli kısımlardan ayrı tutulabilir.

::: algorithm alg:rotn-number (Tek bir yörüngeden dönme sayısı)
1. girdi: bir çember homeomorfizmasının $F$ yükseltmesi ve $n \ge 1$ adım sayısı
2. $x \leftarrow 0$, $m \leftarrow 0$
3. $n$ kez tekrarlayın: $y \leftarrow F(x)$, $j \leftarrow \lfloor y \rfloor$, $m \leftarrow m + j$, $x \leftarrow y - j$
4. $r = (m + x)/n$ tahminini ve $1/n$ sınırını döndürün; $|r - \rho(F)| < 1/n$ olur
:::

Adım 3'ten sonra $m + x = F^n(0)$ olur, bu yüzden hata sınırı, $x = 0$ için @eq:rotn-error eşitsizliğidir. `rotation` Go paketinin `Number` fonksiyonu algoritmayı izler.

```go file=examples/N10/rotation/rotation.go region=number
x, m := 0.0, 0.0
for k := 0; k < n; k++ {
    y := f(x)
    j := math.Floor(y)
    m += j
    x = y - j
}
// Now F^n(0) = m + x, and |F^n(0) - n rho| < 1.
return (m + x) / float64(n), 1 / float64(n)
```

$1/n$ sınırı genel olarak iyileştirilemez, ama bir yörünge daha fazlasını söyleyebilir. Algoritma $F^q(x) = x + p$ olan bir $x$ noktasıyla karşılaşırsa, yukarıdaki sabit nokta örneğinde olduğu gibi kesin olarak $\rho(F) = p/q$ elde edilir. Kayan noktalı aritmetikle çalışan bir program böyle bir noktayı ancak yaklaşık olarak bulabilir; @sec:rotn-staircase kısmında periyodik yörüngesi olan parametreler başka bir yolla bulunur.

## Eşleniklik ve süreklilik

Dönme sayısı çember üzerindeki koordinat değişikliğini görmez.

::: proposition prop:rotn-conjugacy (Eşlenik dönüşümlerin dönme sayısı aynıdır)
$f$ ve $h$ çember homeomorfizmaları olsun. O zaman $\rho(h \circ f \circ h^{-1}) = \rho(f)$ olur.
:::

::: proof
$F$ ve $H$, $f$ ile $h$'nin yükseltmeleri olsun. O zaman $G = H \circ F \circ H^{-1}$, $g = h \circ f \circ h^{-1}$ dönüşümünün bir yükseltmesidir ve $G^n = H \circ F^n \circ H^{-1}$ olur. $H(x) - x$ ve $H^{-1}(x) - x$ fonksiyonları $1$ periyotlu ve sürekli olduğundan bir $C$ sabitiyle sınırlıdır. $y = H^{-1}(x)$ olsun. O zaman
$$ |G^n(x) - F^n(x)| \le |H(F^n(y)) - F^n(y)| + |F^n(y) - F^n(x)| \le C + |y - x| + 1 \le 2C + 1 , $$
olur; burada ortadaki adım @lem:rotn-displacement lemmasını $|F^n(y) - F^n(x)| < |y - x| + 1$ biçiminde kullanır. $n$'ye bölün ve $n \to \infty$ alın: $(G^n(x) - x)/n$ ve $(F^n(x) - x)/n$ ifadelerinin limitleri eşit olur.
:::

Demek ki dönme sayısı bir eşleniklik değişmezidir. $\alpha \not\equiv \beta$ olan iki dönme $R_\alpha$ ve $R_\beta$, hiçbir çember homeomorfizmasıyla eşlenik değildir. Bir yansımayla eşlenik olabilirler; yansıma $\rho$'yu $-\rho$'ya çevirir (@exr:rotn-rotations-conjugate). @sec:rotn-homeomorphisms kısmındaki Prüfer dönüşümünün, sıfırları sayan bir dönme sayısı vardır: periyodik denklemin bir çözümünün her periyotta ortalama $\rho(F)$ sıfırı vardır.

Dönme sayısı dönüşüm değiştiğinde de iyi davranır. İki yükseltmenin uzaklığını $\| F - G \| = \sup_x |F(x) - G(x)|$ ile ölçeriz; $F - G$ fonksiyonu $1$ periyotlu olduğundan bu sonludur.

::: proposition prop:rotn-continuity (Monotonluk ve süreklilik)
$F$ ve $G$, çember homeomorfizmalarının yükseltmeleri olsun.

1. Her $x$ için $F(x) \le G(x)$ ise $\rho(F) \le \rho(G)$ olur.
2. Her $\varepsilon > 0$ için öyle bir $\delta > 0$ vardır ki $\| F - G \| < \delta$ olması $|\rho(F) - \rho(G)| < \varepsilon$ sonucunu verir.
:::

::: proof
1. $F^k(x) \le G^k(x)$ ise, $F$ artan olduğundan $F^{k + 1}(x) = F(F^k(x)) \le F(G^k(x)) \le G(G^k(x))$ olur. Böylece her $n$ için $F^n \le G^n$ olur ve $x = 0$ için @eq:rotn-rotation-number limitleri $\rho(F) \le \rho(G)$ eşitsizliğini sağlar.
2. $3/n < \varepsilon$ olacak biçimde $n$ seçin. $F(x) - x$ fonksiyonu $1$ periyotlu ve sürekli olduğundan $F$, $\mathbb{R}$ üzerinde düzgün süreklidir. $j$ üzerinden tümevarımla gösteririz: her $\eta > 0$ için öyle bir $\delta > 0$ vardır ki $\| F - G \| < \delta$ olması $|G^j(0) - F^j(0)| < \eta$ sonucunu verir. $j = 0$ için gösterilecek bir şey yoktur. Adım için şunu yazın:
$$ |G^{j}(0) - F^{j}(0)| \le |G(G^{j-1}(0)) - F(G^{j-1}(0))| + |F(G^{j-1}(0)) - F(F^{j-1}(0))| . $$
İlk terim $\| F - G \|$ değerinden küçüktür. $|a - b| < \eta'$ olduğunda her zaman $|F(a) - F(b)| < \eta/2$ olacak biçimde bir $\eta' > 0$ seçin. $\delta \le \eta/2$ ise ve $\delta$ aynı zamanda $j - 1$ ve $\eta'$ için de işe yarıyorsa, iki terim de $\eta/2$ değerinden küçüktür. $\eta = 1$ ve $j = n$ alın. $F$ ve $G$ için @eq:rotn-error eşitsizliğiyle
$$ |n\rho(F) - n\rho(G)| \le |n\rho(F) - F^n(0)| + |F^n(0) - G^n(0)| + |G^n(0) - n\rho(G)| < 3 , $$
olur, bu yüzden $|\rho(F) - \rho(G)| < 3/n < \varepsilon$ bulunur.
:::

Arnold ailesinde $F_{\omega, K}$, $\omega$ ile artar ve $\| F_{\omega, K} - F_{\omega', K'} \| \le |\omega - \omega'| + |K - K'|/2\pi$ olur. Böylece $(\omega, K) \mapsto \rho(F_{\omega, K})$ fonksiyonu süreklidir ve $\omega$'ya göre azalmayandır. Mathlib, monoton bir yükseltmenin öteleme sayısını `CircleDeg1Lift.translationNumber` olarak tanımlar ve eşleniklik altında değişmezliğini `CircleDeg1Lift.translationNumber_conj_eq` olarak ispatlar.

::: check chk:rotn-rotation-number
1. $F(x) = x + 3.25$ yükseltmesi için $\rho(F)$ değerini ve onun tanımladığı çember dönüşümünün dönme sayısını bulun.
2. Bir yükseltmede $F^{100}(0) = 41.7$ olsun. $\rho(F)$ hangi aralıktadır?
3. Her $k \ge 1$ için $\rho(F^k) = k \rho(F)$ olduğunu gösterin.
:::
