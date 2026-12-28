---
title: Alıştırmalar
source: content/P5-information-theory/12-multiuser-channels/exercises.md
source_hash: "115f21db"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mbch-loud-adder {level=1}
Toplayıcının iki göndericisi de $\mathbb{P}(1) = 0.9$ olan bağımsız bitler gönderiyor. $a$, $b$, $c$'yi ve iki üst köşeyi bulun. Bu beşgen bölgeye bir nokta ekler mi?
:::

::: exercise exr:mbch-both-letters {level=1}
Çıktı, $|\mathcal{X}_1| = 4$ ve $|\mathcal{X}_2| = 2$ ile $Y = (X_1, X_2)$ çiftidir. Verilen girdi dağılımları için iki üst köşeyi bulun. Bölge nedir?
:::

::: exercise exr:mbch-star {level=1}
1. $0.1 * 0.1$, $0.05 * 0.2$ ve $0.25 * 0.3$'ü hesaplayın.
2. Hangi $q$ için $0.1 * q = 0.34$'tür?
:::

::: exercise exr:mbch-erasure-degraded {level=1}
$Y$ ve $Z$'ye giden kanallar, gürültüleri 0.3 ve 0.5 olan silinti kanallarıdır. Çift bozunmuş mudur? Öyleyse $V$'yi bulun.
:::

::: exercise exr:mbch-xor {level=2}
Bit gönderen iki göndericinin çıktısı $Y = X_1 \oplus X_2$'dir. Kapasite bölgesini bulun. Zaman paylaşımı gerekir mi?
:::

::: exercise exr:mbch-equal-rates {level=2}
Gürültüleri 0.05 ve 0.2 olan iki ikili simetrik kanalı alın. İki alıcı aynı oranı alacaktır. Sırayla konuşmak hangi oranı, zamanın hangi payıyla verir? $\beta = 0.064$ olan bir süperpozisyon koduyla karşılaştırın.
:::

::: exercise exr:mbch-three-senders {level=2}
Üç göndericinin güçleri $P_1, P_2, P_3$'tür ve $N$ normal gürültüsü olan tek bir alıcı vardır. Alıcı mesajları birbiri ardınca, 1, 2, 3 sırasında bulur.

1. Bu hangi üç orana izin verir? Toplamlarının $C\big( \frac{P_1 + P_2 + P_3}N \big)$ olduğunu gösterin.
2. $P_1 = P_2 = P_3 = 10$ ve $N = 1$ için oranları hesaplayın.
:::

::: exercise exr:mbch-many-senders {level=2}
$k$ göndericinin her birinin gücü $P$ olsun ve alıcıda $N$ normal gürültüsü bulunsun.

1. @thm:mbch-gaussian-mac ispatındaki gibi, oranların toplamının en çok $C(\frac{kP}N)$ olduğunu gösterin. Sırayla konuşmanın bu toplama ulaştığını gösterin.
2. $\frac PN = 10$ ile $k = 10$ ve 100 için toplamı ve bir göndericinin oranını hesaplayın. $k \to \infty$ için ne olur?
:::

::: exercise exr:mbch-erasure-receivers {level=2}
$Y$ ve $Z$'ye giden kanallar, gürültüleri $\alpha_1 \le \alpha_2 < 1$ olan silinti kanallarıdır. Kapasite bölgesinin şu üçgen olduğunu gösterin:
$$ \frac{R_1}{1 - \alpha_1} + \frac{R_2}{1 - \alpha_2} \le 1 . $$
Demek ki burada bulutlar sırayla konuşmayı geçemez.
:::

::: exercise exr:mbch-common-message {level=2}
Bozunmuş bir yayın kanalında, iki alıcının da istediği, oranı $R_0$ olan üçüncü bir $m_0$ mesajı vardır. Üç mesajın hepsi bağımsızdır ve düzgün dağılır. $R_0, R_1, R_2 > 0$ olsun. $(R_0, R_1, R_2)$'nin ancak ve ancak $(R_1, R_0 + R_2)$ kanalın kapasite bölgesindeyse ulaşılabilir üçlülerin kapanışında olduğunu gösterin.
:::

::: exercise exr:mbch-feedback-degraded {level=2}
Kanal fiziksel olarak bozunmuş olsun ve gönderici her adımdan sonra $(Y_i, Z_i)$'yi görsün. Demek ki $x_i$; $m_1$, $m_2$ ve önceki çıktıların bir fonksiyonudur. $U_i = (m_2, Y^{i-1}, Z^{i-1})$ koyun.

1. $I(m_1; Y^n, Z^n \mid m_2) \le \sum_i I(X_i; Y_i \mid U_i)$ olduğunu gösterin.
2. $I(m_2; Z^n) \le \sum_i I(U_i; Z_i)$ olduğunu gösterin.
3. Geri beslemenin bölgeyi büyütmediği sonucuna varın.
:::

::: exercise exr:mbch-adder-zero-error {level=2}
1. Toplayıcı için, $n = 1$ olan ve hatasız bir kodda $M_1 M_2 \le 2$ olduğunu gösterin.
2. @sec:mbch-opening kısmındaki kodu tekrar tekrar kullanın. Çift $n$ için, hatasız olarak, hangi $(R_1, R_2)$ çiftini verir? Bu nokta @fig:mbch-pentagon içinde nerededir?
:::

::: exercise exr:mbch-power-target {level=2}
@ex:mbch-power-split içindeki gibi $P = 10$, $N_1 = 1$ ve $N_2 = 5$ olsun. Uzaktaki telefona $\frac12$ oranı gerekiyor. Yakındaki telefon için hangi $\alpha$ payı kalır ve o hangi oranı alır? Her adımda 10 gücünü kullanan sırayla konuşmayla karşılaştırın.
:::

::: exercise exr:mbch-slepian-wolf {level=3}
$(U_i, V_i)$, sonlu kümeler üzerinde dağılımı $p(u, v)$ olan bağımsız çiftler olsun. Anna $U^n$'yi görür ve $\{1, \ldots, M_1\}$'den bir $f_1(U^n)$ sayısı gönderir. Eren $V^n$'yi görür ve $\{1, \ldots, M_2\}$'den $f_2(V^n)$'yi gönderir. Alıcı $(U^n, V^n)$'yi iki sayıdan bulacaktır. $M_j = \lceil 2^{n R_j} \rceil$ olsun.

1. $v^n$'yi sabitleyin. En çok $2^{n (H(U \mid V) + 2 \varepsilon)}$ tane $u^n$ kelimesinin $v^n$ ile ortak tipik olduğunu gösterin.
2. $f_1$ ve $f_2$'nin bütün değerlerini bağımsız ve düzgün dağılımla çekin. $R_1 > H(U \mid V)$, $R_2 > H(V \mid U)$ ve $R_1 + R_2 > H(U, V)$ ise hatanın 0'a yakınsadığını gösterin.
3. Fano eşitsizliğiyle, 0'a yakınsayan hataların $R_1 \ge H(U \mid V)$, $R_2 \ge H(V \mid U)$ ve $R_1 + R_2 \ge H(U, V)$ gerektirdiğini gösterin.
4. $(0, 0)$, $(0, 1)$, $(1, 1)$ üzerinde düzgün dağılan çift için üç sınırı bulun.
:::

::: exercise exr:mbch-source-pair {level=3}
Anna ve Eren, @exr:mbch-slepian-wolf alıştırmasının 4. maddesindeki kaynağın $U^n$ ve $V^n$ kelimelerini görüyor. Bunları toplayıcı üzerinden $n$ adımda göndermek istiyorlar.

1. Hiç hatasız bir yol verin.
2. İki ayrı iş hâlindeki bir planın başarısız olduğunu gösterin: hiçbir $(R_1, R_2)$ çifti hem @exr:mbch-slepian-wolf sınırlarının üstünde hem de toplayıcının kapasite bölgesinde değildir.
3. Birinci maddedeki plan her adımda 1.585 bit getirir. Bu neden @thm:mbch-mac-converse ile çelişmez?
:::

::: exercise exr:mbch-gerber-words {level=4 source=wynerziv1973}
$U$'nun sonlu sayıda değeri olsun ve $Y^n$ bitlerden bir kelime olsun. $Z_i = Y_i \oplus B_i$ olsun; burada $B_i$'ler $\mathbb{P}(B_i = 1) = q \le \frac12$ olan bağımsız bitlerdir ve $(U, Y^n)$'den de bağımsızdır.

1. $H(Z_i \mid Z^{i-1}, U) \ge H(Z_i \mid Y^{i-1}, U)$ olduğunu gösterin.
2. $H(Z^n \mid U) \ge n \, f_q\big( \frac1n H(Y^n \mid U) \big)$ olduğunu gösterin.
3. $U$ sabit ve $0 < q < \frac12$ olsun. $\frac1n H(Y^n)$'nin $[0, 1]$ içindeki her değeri için eşitliği sağlayan $Y^n$ kelimeleri verin.
:::

::: exercise exr:mbch-z-search {level=3 compute=true}
Güçlü kanal 0'ı her zaman 0'a, 1'i ise $e$ olasılıkla 0'a gönderir. Zayıf kanal, gürültüsü 0.1 olan ikili simetrik kanaldır.

1. Çiftin, güçlü alıcısı bu olmak üzere, ancak ve ancak $e \le \frac19$ ise bozunmuş olduğunu gösterin.
2. $e = 0.1$ olsun. İki değerli $U$ harfleri ve bir ızgara üzerindeki $p(x \mid u)$ dağılımları arasında arama yapın. @eq:mbch-degraded-pairs içindeki çiftleri ve bunların dışbükey örtüsünü hesaplayın.
3. $R_2 = 0.1$, 0.2, 0.3 ve 0.4 için sırayla konuşmayla karşılaştırın. Sonucunuz kapasite bölgesi midir?
:::

::: exercise exr:mbch-lean-star {level=2 lean=true}
Arka arkaya üç gürültülü adım, önce ilk ikisi de birleştirilse son ikisi de birleştirilse aynı sonucu verir. $0 \le a, b \le \frac12$ için $a * b$ sayısı $\max(a, b)$ ile $\frac12$ arasındadır. İki olguyu da Lean'de ispatlayın:

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Tactic

def bstar (a b : ℝ) : ℝ := a * (1 - b) + (1 - a) * b

theorem bstar_assoc (a b p : ℝ) : bstar a (bstar b p) = bstar (bstar a b) p := by
  sorry

theorem bstar_bounds (a b : ℝ) (ha₀ : 0 ≤ a) (ha : a ≤ 1 / 2)
    (hb₀ : 0 ≤ b) (hb : b ≤ 1 / 2) :
    max a b ≤ bstar a b ∧ bstar a b ≤ 1 / 2 := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** İki arkadaş ve parmakların toplamıyla, iki kişinin her adımda neden bir bitten fazlasını gönderebildiğini açıklayın. Hangi toplamlar belirsizdir?
- **Tartışın.** Dolu bir odada birçok çift aynı anda konuşuyor. Bu bölümün hangi kanalı buna en yakındır? İnsanlar, göndericilerimizin yapamadığı neyi yapar?
- **Proje.** Büyük harflerle bir mesaj yazın ve çizgilerin içini küçük yazıyla doldurun. Büyük ve küçük yazının okunabildiği uzaklıkları bulun. Bulutun ve onun içindeki kelimenin ne olduğunu söyleyin.
