---
title: Siklotomik kuleler
source: content/A5-galois-theory/12-infinite-galois/05-igal-cyclotomic.md
source_hash: "1065c7fc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 7'de her $n$ için $\operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q}) \cong (\mathbb{Z}/n)^\times$ olduğu bulundu. Düzeyleri bir araya getirmek, $\mathbb{Q}$ üzerindeki ilk sonsuz Galois gruplarını verir. Bunlar, @sec:igal-limits kısmındaki halkaların tersinir elemanlar gruplarıdır.

## Mertebesi p'nin kuvveti olan birim köklerin kulesi

Bir $p$ asalını sabitleyin ve $\zeta_{p^k} = e^{2\pi i/p^k}$ olsun. O zaman $\zeta_{p^{k+1}}^p = \zeta_{p^k}$ olur, dolayısıyla $\mathbb{Q}(\zeta_p) \subseteq \mathbb{Q}(\zeta_{p^2}) \subseteq \cdots$ cisimleri bir zincir oluşturur. Bu cisimlerin birleşimi $\mathbb{Q}(\zeta_{p^\infty})$, mertebesi $p$'nin kuvveti olan bütün birim kökler tarafından üretilir.

Aynı biçimde, $\mathbb{Q}^{\mathrm{ab}}$, $\mathbb{Q}$ üzerinde bütün birim kökler tarafından üretilen cisim, yani bütün $\mathbb{Q}(\zeta_n)$ cisimlerinin birleşimi olsun. Her iki cisim de $\mathbb{Q}$ üzerinde Galois'dır: her eleman, Galois olan bir $\mathbb{Q}(\zeta_n)$ içinde yer alır. İkisi de sayılabilirdir, bu yüzden @thm:igal-fundamental uygulanır.

::: theorem thm:igal-cyclotomic (Siklotomik kulelerin Galois grupları) {lean="none: Mathlib has no maximal abelian extension of Q and no Galois groups of infinite cyclotomic towers"}
1. $\sigma \in \operatorname{Gal}(\mathbb{Q}^{\mathrm{ab}}/\mathbb{Q})$ için $a_n \in (\mathbb{Z}/n)^\times$, $\sigma(\zeta_n) = \zeta_n^{a_n}$ koşulunu sağlayan sınıf olsun. O zaman $\sigma \mapsto (a_n)_n$ bir izomorfizmadır:
$$ \operatorname{Gal}(\mathbb{Q}^{\mathrm{ab}}/\mathbb{Q}) \to \widehat{\mathbb{Z}}^\times = \varprojlim (\mathbb{Z}/n)^\times . $$
2. Aynı biçimde $\sigma \mapsto (a_{p^k})_k$, $\operatorname{Gal}(\mathbb{Q}(\zeta_{p^\infty})/\mathbb{Q}) \to \mathbb{Z}_p^\times$ izomorfizmasıdır.
:::

::: proof
1. $\mathbb{Q}^{\mathrm{ab}}$'nin her sonlu alt genişlemesi sonlu sayıda eleman tarafından üretilir, bu yüzden bir $\mathbb{Q}(\zeta_n)$ içinde yer alır. $\mathbb{Q}(\zeta_n)$ cisimlerinde uyumlu olan bir aile, bu nedenle $\mathcal{E}$'nin tamamında da uyumludur. Dolayısıyla @thm:igal-galois-limit gereğince, $\sigma_n \in \operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q})$ olan $(\sigma_n)$ ailelerini tarif etmek yeterlidir.

@thm:cycl-galois-group gereğince, bir $a_n \in (\mathbb{Z}/n)^\times$ için $\sigma_n(\zeta_n) = \zeta_n^{a_n}$ olur. $m \mid n$ olsun. O zaman $\zeta_m = \zeta_n^{n/m}$, dolayısıyla $\sigma_n(\zeta_m) = \zeta_n^{a_n n/m} = \zeta_m^{a_n}$ olur. Yani $\sigma_n$, ancak ve ancak $a_n \equiv a_m \pmod m$ ise $\sigma_m$'ye kısıtlanır. Tersinir elemanlardan oluşan uyumlu aileler $\widehat{\mathbb{Z}}$'nin tersinir elemanlarıdır, çünkü tersler de uyumlu bir aile oluşturur.

2. Aynı ispat $\mathbb{Q}(\zeta_{p^k})$ zinciri üzerinde yürür.
:::

$\sigma \mapsto (a_n)$ dönüşümüne siklotomik karakter denir. Karmaşık eşlenik alma her $\zeta_n$'yi $\zeta_n^{-1}$'e gönderir, dolayısıyla bu $-1$ elemanıdır.

$\mathbb{Q}^{\mathrm{ab}}$ adı Kronecker-Weber teoreminden (@thm:cycl-kronecker-weber) gelir. $\mathbb{Q}$'nun $\mathbb{C}$ içindeki her sonlu Abel genişlemesi bir $\mathbb{Q}(\zeta_n)$ içinde yer alır. Böylece $\mathbb{Q}^{\mathrm{ab}}$, $\mathbb{Q}$'nun **maksimal Abel genişlemesi** (maximal abelian extension) olur: $\mathbb{Q}$'nun $\mathbb{C}$ içindeki bütün sonlu Abel genişlemelerinin birleşimi. Galois grubu $\widehat{\mathbb{Z}}^\times \cong \prod_\ell \mathbb{Z}_\ell^\times$ beklendiği gibi değişmelidir.

## p-adik tam sayıların tersinir elemanları

$(\mathbb{Z}/p^k)^\times$ yapısı A3'ten bilinir (@prop:fab-units-structure). Tek sayı olan bir $p$ asalı için bu grup, mertebesi $(p - 1)p^{k-1}$ olan devirli bir gruptur. $p = 3$ için 2 sayısı bu grubu her düzeyde üretir: $3^k$ modülünde mertebesi $2 \cdot 3^{k-1}$'dir ve test bunu $k = 8$'e kadar kontrol eder. Dolayısıyla $\sigma_2(\zeta_{3^k}) = \zeta_{3^k}^2$ olan $\sigma_2$'nin kuvvetleri $\operatorname{Gal}(\mathbb{Q}(\zeta_{3^\infty})/\mathbb{Q})$ içinde yoğundur.

$x \equiv 1 \pmod 3$ olan tersinir elemanlar, indeksi 2 olan kapalı bir $1 + 3\mathbb{Z}_3$ alt grubu oluşturur; bu, $(\mathbb{Z}/3)^\times$'e indirgemenin çekirdeğidir. $3^k$ modülünde bu grup, mertebesi $3^{k-1}$ olan $4 = 1 + 3$ tarafından üretilir. Böylece $\mathbb{Z}_3^\times = \{\pm 1\} \times (1 + 3\mathbb{Z}_3)$ olur. Kalan sınıfları üzerindeki $a \mapsto 4^a$ dönüşümü, $\mathbb{Z}_3 \to 1 + 3\mathbb{Z}_3$ izomorfizmasına genişler (@exr:igal-units-3).

$p = 2$ için $(\mathbb{Z}/2^k)^\times$ grubu, $k \geq 3$ olduğunda $\{\pm 1\} \times \langle 5\rangle$ olur ve 5'in mertebesi $2^{k-2}$'dir. Böylece $\mathbb{Z}_2^\times \cong \{\pm 1\} \times \mathbb{Z}_2$ olur (@exr:igal-units-2).

## Siklotomik Z_3-genişlemesi

@thm:igal-fundamental gereğince, $\mathbb{Z}_3^\times$'in kapalı alt grupları $\mathbb{Q}(\zeta_{3^\infty})$'in alt cisimlerini verir. $L = \mathbb{Q}(\zeta_{3^\infty})$ olsun. Karmaşık eşlenik alma tarafından üretilen $\{\pm 1\}$ alt grubu sonludur, dolayısıyla kapalıdır (@exr:igal-finite-closed). Sabit cismi, gerçek alt cisim $F = L \cap \mathbb{R}$'dir. Bu cisim, $\mathbb{Q}$ üzerinde derecesi $\varphi(3^k)/2 = 3^{k-1}$ olan $\mathbb{Q}(\cos(2\pi/3^k))$ cisimlerinin birleşimidir. Grubu şudur:
$$ \operatorname{Gal}(F/\mathbb{Q}) \cong \mathbb{Z}_3^\times/\{\pm 1\} \cong 1 + 3\mathbb{Z}_3 \cong \mathbb{Z}_3 . $$
$\mathbb{Z}_3$'e, $a \mapsto 4^a$ ile $\operatorname{Gal}(F/\mathbb{Q})$'den taşınan topolojiyi verin. Temel açık kümeleri $a + 3^k\mathbb{Z}_3$ yan kümeleridir. $\mathbb{Z}_3$'ün kapalı alt grupları $\{0\}$ ve $3^k\mathbb{Z}_3$ alt gruplarıdır (@exr:igal-units-3). Böylece $F$'nin alt cisimleri $F$ ile her $k$ için derecesi $3^k$ olan bir cisimden ibarettir; bunlar tek bir zincir oluşturur (@fig:igal-zeta3-tower). $F$ cismi, $\mathbb{Q}$'nun siklotomik $\mathbb{Z}_3$-genişlemesidir.

::: figure fig:igal-zeta3-tower {fig=a5-igal-zeta3-tower width=0.95}
$\mathbb{Q}(\zeta_{3^\infty})$ kulesi. Sağ sütun: $\mathbb{Q}$ üzerindeki dereceleri $2, 6, 18$ olan $\mathbb{Q}(\zeta_3) \subset \mathbb{Q}(\zeta_9) \subset \mathbb{Q}(\zeta_{27}) \subset \cdots$. Sol sütun: dereceleri $1, 3, 9$ olan gerçek alt cisimler $\mathbb{Q} \subset \mathbb{Q}(\cos\frac{2\pi}{9}) \subset \mathbb{Q}(\cos\frac{2\pi}{27}) \subset \cdots$. Bunların birleşimleri $F$ ve $\mathbb{Q}(\zeta_{3^\infty})$ en üstte yer alır. Dikey adımların derecesi 3, yatay adımların derecesi 2'dir. Sol sütun $\{\pm 1\}$'in sabit cismidir ve grubu $\mathbb{Z}_3$'tür.
:::

::: check chk:igal-cyclotomic
1. $\mathbb{Q}(\zeta_{5^\infty})$ üzerinde karmaşık eşlenik alma, $\mathbb{Z}_5^\times$'in hangi elemanıdır? Onu $5^3$ düzeyine kadar yazın.
2. 2'nin 9 modülünde ve 27 modülünde mertebesini bulun.
3. $\mathbb{Q}(\cos(2\pi/81))$'in $\mathbb{Q}$ üzerindeki derecesi kaçtır?
:::
