---
title: "Doğrunun üzerindeki sıfırlar"
source: content/T3-analytic-number-theory/12-riemann-hypothesis/03-anrh-hardy.md
source_hash: "336c4868"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:gz-hardy-z içindeki gerçek $Z(t) = e^{i\vartheta(t)} \zeta(\frac12 + it)$ fonksiyonunun modülü, kritik doğru üzerinde $\zeta$'nınkiyle aynıdır. $Z$'nin sonsuz kez işaret değiştirdiğini nasıl ispatlayabiliriz? İki integrali karşılaştırırız.

| $T$ | $\int_T^{2T} Z(t) \, dt$ | $\int_T^{2T} \lvert Z(t) \rvert \, dt$ |
| --- | --- | --- |
| 100 | $-10.43$ | 159.89 |
| 200 | 17.01 | 329.65 |
| 400 | $-22.06$ | 683.31 |

$Z$'nin $[T, 2T]$ üzerinde işareti hep aynı olsaydı, bir satırdaki iki sayının mutlak değerleri eşit olurdu. Neden farklı olduklarını @fig:anrh-hardy gösteriyor: eksenin üstündeki ve altındaki alanlar neredeyse birbirini götürür.

::: figure fig:anrh-hardy {fig=t3-anrh-hardy width=0.95}
$100 \le t \le 120$ için $Z(t)$ fonksiyonu. Eksenin üstündeki alanların toplamı 22.615, altındakilerin toplamı 8.924'tür.
:::

::: theorem thm:anrh-hardy (Hardy)
$\zeta(s)$ fonksiyonunun, gerçek kısmı $\frac12$ olan sonsuz sayıda sıfırı vardır. Yeterince büyük bütün $T$'ler için $[T, 2T]$ aralığında, $Z(t)$'nin işaret değiştirdiği bir $t$ vardır.
:::

İspat, @thm:anex-second-derivative teoreminin integraller için olan karşılığını gerektirir.

::: lemma lem:anrh-oscillation (Bir dalganın integrali)
$F$, $[a, b]$ üzerinde $C^2$ sınıfından gerçek bir fonksiyon olsun ve $F'' \ge \lambda > 0$ ya da $F'' \le -\lambda < 0$ olsun. $G \ge 0$, $[a, b]$ üzerinde $C^1$ sınıfından ve azalmayan olsun. O zaman şu geçerlidir:
$$ \Big| \int_a^b G(t) \, e^{iF(t)} \, dt \Big| \le \frac{12 \, G(b)}{\sqrt\lambda} . $$ {#eq:anrh-oscillation}
:::

::: proof
Eşlenik almak $F$'nin işaretini değiştirir, öyleyse $F'' \ge \lambda$ olsun. O zaman $F'$ artar. $|F'| < \sqrt\lambda$ olan küme, uzunluğu en çok $\frac{2}{\sqrt\lambda}$ olan bir aralıktır ve $\int e^{iF}$'ye katkısı en çok bu sayıdır. Geriye, $|F'| \ge \sqrt\lambda$ olan en çok iki aralık, her yanda bir tane, kalır. Böyle bir $[c, d]$ aralığında şu geçerlidir:
$$ \int_c^d e^{iF} \, dt = \Big[ \frac{e^{iF}}{iF'} \Big]_c^d + \int_c^d \frac{F''}{i(F')^2} \, e^{iF} \, dt , $$
ve modül en çok $\frac{1}{|F'(c)|} + \frac{1}{|F'(d)|} + \big| \frac{1}{F'(c)} - \frac{1}{F'(d)} \big| \le \frac{2}{\sqrt\lambda}$'dır. Toplamda $I(x) = \int_a^x e^{iF} dt$, $[a, b]$ içindeki bütün $x$'ler için $|I(x)| \le \frac{6}{\sqrt\lambda}$ eşitsizliğini sağlar. Şimdi $\int_a^b G e^{iF} dt = G(b) I(b) - \int_a^b G'(x) I(x) \, dx$ ve $\int_a^b G' = G(b) - G(a) \le G(b)$'dir.
:::

::: proof (Hardy teoreminin ispatı)
$T \ge 2$ olsun. Bütün sabitler mutlaktır.

*Adım 1: $|Z|$'nin integrali büyüktür.* $\int_T^{2T} |Z| \, dt \ge \big| \int_T^{2T} \zeta(\frac12 + it) \, dt \big|$'dir. Yolu $\sigma = \frac12$'den $\sigma = 2$'ye kaydırırız. Yatay kenarlarda @thm:anzf-convexity ve @prop:anzf-near-one gereğince $\zeta(s) = O(T^{1/2})$'dir. $\sigma = 2$ üzerinde, $\zeta(2 + it) = 1 + \sum_{n \ge 2} n^{-2 - it}$'nin birincisi dışındaki bütün terimlerinin integralleri sınırlıdır ve bunların toplamı $O(1)$'dir. Dolayısıyla $\int_T^{2T} |Z(t)| \, dt \ge T - O(T^{1/2})$'dir.

*Adım 2: holomorf bir fonksiyon olarak Z.* $t > 0$ için şu tanımı yapalım:
$$ \Phi(s) = \exp\Big( -\tfrac12 \big( s - \tfrac12 \big) \log \pi - \tfrac12 \log \Gamma\big( \tfrac{1 - s}{2} \big) + \tfrac12 \log \Gamma\big( \tfrac s2 \big) \Big) $$
Burada $\log \Gamma$'nın dalı @thm:anzf-stirling içindeki daldır. @eq:anzf-factor-symmetric gereğince $\Phi(s)^{-2} = X(s)$, yani $\zeta(s) = X(s) \zeta(1 - s)$ içindeki çarpandır. Kritik doğru üzerinde $\log\Gamma$'nın iki değeri birbirinin eşleniğidir ve $\Phi(\frac12 + it) = e^{i\vartheta(t)}$'dir. Demek ki $\int_T^{2T} Z(t) \, dt$, $\frac1i \Phi(s) \zeta(s)$'nin $\frac12 + iT$'den $\frac12 + 2iT$'ye integralidir.

*Adım 3: yol $\sigma = \frac54$'e kayar.* @prop:anzf-factor-size gereğince $\frac12 \le \sigma \le \frac54$ için $|\Phi(s)| = O(t^{\frac12(\sigma - \frac12)})$'dir. $\sigma \le 1$ için $\zeta(s) = O_\varepsilon(t^{\frac12(1 - \sigma) + \varepsilon})$ ve $\sigma \ge 1$ için $O(\log t)$ ile birlikte, yatay kenarlar $O_\varepsilon(T^{\frac38 + \varepsilon})$ verir. Stirling formülü yeni doğru üzerinde şunu verir:
$$ \Phi\big( \tfrac54 + it \big) = e^{-\pi i/8} \Big( \frac{t}{2\pi} \Big)^{3/8} e^{\frac{it}{2} \log \frac{t}{2\pi e}} \Big( 1 + O\Big( \frac1t \Big) \Big) . $$ {#eq:anrh-phi}
Modül @prop:anzf-factor-size önermesinden, argüman ise $\sigma = \frac54$ ve $\sigma = -\frac14$ ile $\frac{\sigma + it}{2}$ için @thm:anzf-stirling teoreminden gelir.

*Adım 4: her n için bir dalga.* $\zeta(\frac54 + it)$ sınırlı olduğundan, @eq:anrh-phi içindeki hatanın katkısı $O(T^{3/8})$'dir. $t$'ye göre düzgün yakınsayan $\zeta(\frac54 + it) = \sum n^{-5/4 - it}$ açılımını yerine koyarız. $n$'nin terimi, $n^{-5/4}$ çarpı @lem:anrh-oscillation içindeki gibi bir integraldir; burada
$$ G(t) = \Big( \frac{t}{2\pi} \Big)^{3/8} , \qquad F(t) = \frac t2 \log \frac{t}{2\pi e} - t \log n , \qquad F''(t) = \frac{1}{2t} \ge \frac{1}{4T} . $$
Demek ki bu terim en çok $12 \, n^{-5/4} (\frac T\pi)^{3/8} \cdot 2 T^{1/2}$'dir. $n$ üzerinden toplam yakınsar ve şu bulunur:
$$ \int_T^{2T} Z(t) \, dt = O(T^{7/8}) . $$ {#eq:anrh-hardy-upper}

*Adım 5: sonuç.* $Z$'nin $[T, 2T]$ içinde işaret değişimi yoksa $T - O(T^{1/2}) \le O(T^{7/8})$'dir. Bu, yeterince büyük bütün $T$'ler için yanlıştır. Her işaret değişimi bir sıfırdır ve $[T, 2T]$, $[4T, 8T]$, $\dots$ aralıkları bunlardan sonsuz sayıda verir.
:::

Aynı yöntem çok daha kısa aralıklar için de işler (@exr:anrh-hardy-interval).

## Sıfırların ne kadarı?

$N_0(T)$, $\beta_\rho = \frac12$ ve $0 < \gamma_\rho \le T$ olan sıfırların sayısı olsun. Aşağıdaki sonuçları ispatsız ifade ediyoruz.

| Yıl | Büyük $T$ için sonuç | Kaynak |
| --- | --- | --- |
| 1921 | bir $K > 0$ için $N_0(T) > KT$ | Hardy ve Littlewood [@hardylittlewood1921] |
| 1942 | bir $c > 0$ için $N_0(T) > c \, N(T)$ | Selberg [@selberg1942] |
| 1974 | $N_0(T) > \frac13 N(T)$ | Levinson [@levinson1974] |
| 1989 | $N_0(T) \ge \frac25 N(T)$ | Conrey [@conrey1989] |
| 2020 | $N_0(T) > \frac{5}{12} N(T)$ | Pratt, Robles, Zaharescu, Zeindler [@prattetal2020] |

Levinson'dan itibaren ispatlar $\zeta$'yı, $\frac1\zeta$'ya yakın kısa bir Dirichlet polinomuyla çarpar. Sıradaki kısım bu düşünceyi doğrunun üzerinde olmayan sıfırlar için kullanır. $\%100$'lük bir oran bile hipotezi ispatlamazdı, çünkü bir limit tek tek sıfırları görmez.

::: check chk:anrh-hardy
1. @fig:anrh-hardy içindeki bilgilerden $\int_{100}^{120} |Z(t)| \, dt$'yi hesaplayın. Buradan $Z$'nin orada bir işaret değişimi olduğu neden çıkar?
2. İspat, $Z$'nin gerçek olduğunu nerede kullanır?
3. $F$ fazının $[T, 2T]$ içinde $F'(t) = 0$ olan bir noktası hangi $n^{-5/4 - it}$ terimleri için vardır?
:::
