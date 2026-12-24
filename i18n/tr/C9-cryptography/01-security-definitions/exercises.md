---
title: Alıştırmalar
source: content/C9-cryptography/01-security-definitions/exercises.md
source_hash: "51018a41"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:secd-shift {level=1}
TLLATLHAAOLNHALHAUVVU şifreli metni, İngilizce bir metinden bir kaydırma şifresiyle elde edilmiştir. L ve A harflerinin her biri beş kez geçer ve başka hiçbir harf daha sık geçmez. E harfini L'ye ya da A'ya gönderen iki kaydırmayı deneyin, anahtarı ve metni bulun.
:::

::: exercise exr:secd-two-time {level=1}
Alice, sonlu bir $G$ grubu üzerindeki tek kullanımlık anahtarı iki mesaj için aynı anahtarla kullanıyor: $c_1 = m_1 k$ ve $c_2 = m_2 k$.

1. $c_1 c_2^{-1} = m_1 m_2^{-1}$ olduğunu, dolayısıyla her iki şifreli metni gören bir saldırganın bu elemanı öğrendiğini gösterin.
2. $G = \{0, 1\}^5$, $c_1 = 01101$ ve $c_2 = 11100$ olsun. Saldırgan başka bir yerden $m_1 = 00111$ olduğunu öğreniyor. $m_2$ ve $k$'yi bulun.
3. Bu neden @thm:secd-one-time-pad ile çelişmez?
:::

::: exercise exr:secd-negligible-six {level=1}
$\lambda$'nın şu fonksiyonlarından hangileri ihmal edilebilirdir?

1. $2^{-\lambda/100}$
2. $\lambda^{-100}$
3. $\lambda^{50}\, 2^{-\sqrt\lambda}$
4. $\lambda^{-\log_2 \lambda}$
5. $2^{-10 \log_2 \lambda}$
6. çift $\lambda$ için $2^{-\lambda}$, tek $\lambda$ için $\lambda^{-3}$ olan fonksiyon
:::

::: exercise exr:secd-two-forms {level=2}
@prop:secd-two-forms önermesini ispatlayın. İspat, $b$'nin hilesiz bir bit olduğunu nerede kullanır? $p_0 = p_1$ olan ve $\Pr[b = 1] = 0.9$ olduğunda $0.9$ olasılıkla doğru tahmin eden bir saldırgan verin.
:::

::: exercise exr:secd-tv-map {level=2}
@prop:secd-tv-map önermesini ayırt edicilerle ispatlayın. Sonra $f$ birebir olduğunda ve rastgele seçim kullanmadığında eşitliğin sağlandığını gösterin ve $\Delta(X, Y) = 1$ ile $\Delta(f(X), f(Y)) = 0$ olan bir örnek verin.
:::

::: exercise exr:secd-negligible-rules {level=2}
@prop:secd-negligible-rules içindeki üç kuralı ispatlayın. Her biri için $\lambda_0$'ı nasıl seçtiğinizi söyleyin.
:::

::: exercise exr:secd-five-messages {level=2}
$\mathcal{M} = \mathcal{Y} = \mathbb{Z}/5$ olsun, $k$, $\{0, 1, 2, 3\}$ üzerinde düzgün dağılsın ve $\mathrm{Enc}(k, m) = m + k$ olsun.

1. @prop:secd-perfect-forms içindeki biçim 3'ü bozan iki mesaj ve bir şifreli metin bulun.
2. Tek mesajlı oyunda bir saldırganın en büyük avantajını bulun.
:::

::: exercise exr:secd-difference {level=2}
@lem:secd-difference lemmasını ispatlayın. Sonra $\lvert \Pr[A] - \Pr[B] \rvert = \Pr[F] = 1/2$ olan olaylar bulun.
:::

::: exercise exr:secd-vigenere-game {level=2}
Vigenère şifresinin $t$ harfli düzgün dağılmış bir anahtarı vardır ve mesajlar $n$ harflidir.

1. $n \le t$ için şifrenin mükemmel gizli olduğunu gösterin.
2. $n = t + 1$ için tek mesajlı oyunda avantajı $1/2$ olan bir saldırgan verin.
:::

::: exercise exr:secd-runs {level=2}
1. @thm:secd-amplify, $\varepsilon = 0.01$ ve $\delta = 2^{-128}$ için, ayrıca $\varepsilon = 0.05$ ve $\delta = 2^{-40}$ için kaç çalıştırma gerektirir?
2. Bir algoritma her çalıştırmada gizli bir anahtarı $\varepsilon$ olasılıkla buluyor ve bir test, bir anahtarın doğru olup olmadığını söylüyor. $n \ge \log(1/\delta)/\varepsilon$ bağımsız çalıştırmanın, en çok $\delta$ olasılıklı bir durum dışında anahtarı bulduğunu gösterin. $\varepsilon = 0.1$ ve $\delta = 2^{-40}$ için sayıları 1387 ile karşılaştırın.
3. Oylama neden $1/\varepsilon^2$ çalıştırma gerektirir de arama yalnızca $1/\varepsilon$ çalıştırma gerektirir?
:::

::: exercise exr:secd-shannon-second {level=3}
@thm:secd-shannon teoreminin 2. maddesini ispatlayın. Şifreli metni sabit tutarak 1. maddenin ispatındaki $k_m$ anahtarlarını kullanın ve bu anahtarların olasılıklarını karşılaştırın.
:::

::: exercise exr:secd-indist-equivalence {level=3}
@prop:secd-indist-equivalence önermesini ispatlayın. Her iddia için kurduğunuz ayırt ediciyi, çalışma süresini ve avantajının sınırını belirtin. Sonra geçişliliğin ispatının neden $\lambda$ adımlı bir zinciri kapsamadığını söyleyin.
:::

::: exercise exr:secd-approximate-secrecy {level=3}
$0 \le \varepsilon < 1$ olsun. Bir şifrenin bütün $m, m'$ mesajları için, $\mathrm{Enc}(K, m)$ ile $\mathrm{Enc}(K, m')$ arasındaki her ayırt edicinin avantajının, süresine hiçbir sınır konmadan, en çok $\varepsilon$ olduğunu varsayın. $\lvert \mathcal{K} \rvert \ge (1 - \varepsilon) \lvert \mathcal{M} \rvert$ olduğunu ispatlayın. Bu, 128 bitlik anahtarlar ve 256 bitlik mesajlar için ne söyler?
:::

::: exercise exr:secd-one-not-two {level=3}
İki mesajlı oyunda $\mathcal{A}$, hepsi aynı uzunlukta olan mesajlardan oluşan iki ikili, $(m_0, m_0')$ ve $(m_1, m_1')$ gönderir. Tek bir anahtar altında $\mathrm{Enc}(k, m_b)$ ve $\mathrm{Enc}(k, m_b')$ şifreli metinlerini alır ve $b$'yi tahmin eder.

1. $\mathrm{Enc}$ algoritması rastgele seçim kullanmayan ve iki ya da daha fazla mesajı olan her şifrenin bu oyunu $1/2$ avantajla kaybettiğini gösterin.
2. Bir şifre tek mesaj için güvenli olsun ve anahtarları $\{0, 1\}^\kappa$ içinde bulunsun. Yeni şifre $k \leftarrow \mathrm{Gen}$ ve $r_0 \leftarrow \{0, 1\}^\kappa$ çeker ve $r_1 = r_0 \oplus k$ alır. Anahtarı $(k, r_0)$'dır. $m$'yi şifrelemek için $j \leftarrow \{0, 1\}$ çeker ve $(\mathrm{Enc}(k, m), j, r_j)$ gönderir. Bu şifrenin tek mesaj için güvenli olduğunu gösterin ve iki mesajlı oyunda avantajı en az $1/4$ olan bir saldırgan verin.
3. İki mesaj için güvenliği iki adımlı bir hibrit argümanla ispatlamayı deneyin. Hangi adım başarısız olur?
:::

::: exercise exr:secd-unicity {level=4 source=shannon1949c}
Bir yerine koyma şifresinin kaç harfi metni belirler? Shannon'ın kestirimi [@shannon1949c] iki varsayım kullanır. $n$ harfli $26^n$ kelimenin $2^{rn}$ tanesi anlamlı metindir. Yanlış bir anahtar, şifreli metni düzgün dağılmış bir kelimeye çözer.

1. Anlamlı bir metin veren yanlış anahtarların sayısının beklenen değerinin $(26! - 1)\, 2^{rn}/26^n$ olduğunu gösterin.
2. Bunun $n \ge n_0 = \log_2 26! / (\log_2 26 - r)$ için 1'in altında olduğunu gösterin. İngilizce için bir kestirim olan $r = 1.5$ için $n_0$'ı hesaplayın.
3. Bir saldırgan yalnızca tek tek harflerin sıklıklarını kullanıyor; bunların entropisi $r = 4.1758$ bittir. Şimdi $n_0$ kaçtır?
4. Kestirim, $n$ harfli kelimeler üzerindeki tek kullanımlık anahtar için ne verir? İkinci varsayımın yerine koyma şifresi için bir zayıflığını belirtin.
:::

::: exercise exr:secd-semantic-sampler {level=4 source=goldwassermicali1984}
Saldırgan mesaj hakkında bir şey bilsin; bu, Goldwasser ve Micali'nin tanımını [@goldwassermicali1984] güçlendirir. Bir $M(1^\lambda)$ örnekleyicisi verimli olsun ve $(m, h, y)$, yani bir $m \in \{0, 1\}^{\ell(\lambda)}$ mesajı, bir $h$ ipucu ve bir $y$ hedefi döndürsün. $\mathcal{A}$ saldırganı $1^\lambda$, $\mathrm{Enc}(k, m)$ ve $h$'yi alır, $\mathcal{A}'$ simülatörü $1^\lambda$ ve $h$'yi alır ve her ikisi de $y$'yi ister. Her verimli $\mathcal{A}$ için şu özelliği taşıyan verimli bir $\mathcal{A}'$ varsa şifre ipuçlarıyla anlamsal olarak güvenlidir: her örnekleyici için iki başarı olasılığının farkı ihmal edilebilir bir fonksiyondur.

1. Tek mesaj için güvenliğin ipuçlarıyla anlamsal güvenliği verdiğini gösterin.
2. Karşıtını gösterin. Örnekleyici, tek mesajlı oyunun bir saldırganının ilk kısmını çalıştırsın.
3. $m$'nin dağılımı ve $f$ fonksiyonu keyfi olsun, belki de polinom zamanda hesaplanamasın. @thm:secd-semantic içindeki simülatörle, @eq:secd-semantic ile verilen fark en az bir $\lambda$ için en az $\varepsilon$ olsun. Şu özelliği taşıyan bir $m$ mesajı ve bir $y$ kelimesi bulun: $\mathcal{A}$'nın $m$'nin ve $0^{\ell(\lambda)}$'nın şifrelemeleri üzerinde $y$ döndürme olasılıkları en az $\varepsilon$ kadar farklıdır.
:::

::: exercise exr:secd-compute {level=2 compute=true}
`games` paketinin `Ones` ve `Best` fonksiyonları, birlerin sayısının dağılımını ve en iyi ayırt ediciyi verir. $\Pr[1] = 0.6$ olan yanlı tek kullanımlık anahtarın düzgün dağılıma uzaklığını 10, 100 ve 200 bit için hesaplayın. Birlerin sayısını kullanmak neden yeterlidir? Uzaklık hangi uzunluktan itibaren $1/2$'nin üzerindedir?
:::

::: exercise exr:secd-lean {level=2 lean=true}
@thm:secd-one-time-pad teoreminin ispatı, her $m$ mesajı ve her $c$ şifreli metni için tek bir anahtar olduğunu söyler. Bunu Lean'de ispatlayın. Mathlib'de, `fun k => m * k` dönüşümünün birebir örten olduğunu söyleyen `Group.mulLeft_bijective m` vardır.

```lean
example {G : Type*} [Group G] (m c : G) : ∃! k : G, m * k = c := by
  sorry
```
:::
