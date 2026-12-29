---
title: "Hilbert-Schmidt çekirdekleri ve özfonksiyon açılımları"
source: content/N24-integral-equations/03-hilbert-schmidt-kernels/index.md
source_hash: "6b54b917"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir karedeki $k(x, y)$ çekirdeği, 0'a inen $s_n$ sayılarıyla, $s_n \, a_n(x) \, b_n(y)$ çarpımlarının toplamı olarak yazılabilir. $10^{-6}$'lık bir hatada durursak $e^{-(x - y)^2}$ çekirdeğine 5 çarpım gerekir. $\min(x, y)$ çekirdeğine ise 1507 çarpım gerekir. Bunun nedenini @fig:hske-decay gösterir.

::: figure fig:hske-decay {fig=n24-hske-decay width=0.75}
$[0, 1]^2$ üzerindeki $\min(x, y)$ ve $e^{-(x - y)^2}$ çekirdeklerinin $s_n$ sayıları, logaritmik ölçekte. Kesikli çizgi $10^{-6}$ düzeyindedir.
:::

$s_n$ sayıları, çekirdeği $k$ olan $K$ integral operatörünün tekil değerleridir. Bu bölüm onlar hakkında iki soru sorar. Birincisi, ne kadar hızlı azaldıklarıdır. Cevap çekirdeğin pürüzsüzlüğündedir: her türev $\frac1n$'nin bir kuvvetini daha kazandırır, analitik bir çekirdek ise geometrik bir dizi verir.

İkinci soru, bu hızın, bilinmeyen fonksiyonu $f$ olan $K f = g$ denklemi için ne anlama geldiğidir. Burada hızlı azalma kötüdür. Verinin $n$ numaralı yöndeki küçük bir hatası $s_n$'ye bölünür, dolayısıyla çözümü bozabilir. Hangi $g$'ler için bir çözüm olduğunu bulur ve denklemin yerine kararlı bir denklem koyarız.

İki yarının arasında, Hermann Weyl'in simetrik olmayan çekirdekler için bir eşitsizliği yer alır. Bu eşitsizlik özdeğerleri tekil değerlerle sınırlar. Son kısım, değerleri pozitif olan çekirdekler hakkındadır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $L^2$ içindeki bir çekirdeği tekil fonksiyonların çarpımlarının bir serisi olarak yazmak ve seriyi bir kuadratür kuralıyla hesaplamak;
- bir çekirdeğe $N$ çarpımla ne kadar iyi yaklaşılabileceğini söylemek ve hiçbir şeyin bundan daha iyi olmadığını ispatlamak;
- bir çekirdeğin tekil değerlerini türevlerinden ya da analitik devamından yola çıkarak sınırlamak;
- genel bir kompakt operatörün özdeğerlerini tekil değerleriyle sınırlamak;
- birinci tür bir denklemin çözümü olup olmadığına Picard ölçütüyle karar vermek ve denklemin hatalara nasıl tepki verdiğini söylemek;
- Tikhonov yöntemiyle kararlı bir yedek hesaplamak ve yöntemin parametresini hataların büyüklüğünden seçmek;
- pozitif bir çekirdeğin en büyük özdeğerini ve pozitif özfonksiyonunu iki yandan sınırlarla bulmak.

## Ön koşullar

Bu bölüm, N7'nin kompakt operatörler üzerine bölümünden devam eder. Kompakt bir operatörün tekil değerleri ve Schmidt açılımı (@def:cst-singular-values, @thm:cst-schmidt) ile Hilbert-Schmidt operatörleri ve çekirdekleri (@prop:cst-hs-compact, @thm:cst-hilbert-schmidt-kernel) gerekir. Kompakt öz-eşlenik operatörler için spektral teorem ve min-max ilkesi de gerekir (@thm:cst-spectral, @thm:cst-min-max). İki örnek tekrar tekrar kullanılır: $\min(x, y)$ çekirdeği ve $V$ integral alma operatörü (@prop:cst-min-kernel, @prop:cst-volterra-norm).

@sec:hske-weyl kısmı, katlılıklarıyla birlikte özdeğerlerin Riesz teorisini (@prop:fred-chains, @thm:fred-spectrum) ve bir matrisin üçgensel biçimini (@thm:spec-schur, @thm:jor-decomposition) kullanır. @sec:hske-jentzsch kısmı Schauder sabit nokta teoremini (@thm:fred-schauder-fixed-point) ve Arzelà ile Ascoli'nin teoremini (@thm:asc-arzela-ascoli) kullanır. N3'ten Chebyshev polinomları (@def:sw-chebyshev-polynomial), N5'ten Laurent serileri (@thm:laur-laurent), N6'dan Tonelli ve Fubini teoremleri (@thm:fub-tonelli, @thm:fub-fubini) ile mutlak sürekli fonksiyonlar (@def:ldiff-absolutely-continuous, @thm:ldiff-ftc) gerekir.

Metin “gerçek” demiyorsa fonksiyonlar karmaşık değerlidir. $\langle f, g \rangle = \int \overline{f} g$ iç çarpımı ikinci yerde doğrusaldır. $L^2$ içinde, hemen her yerde eşit olan fonksiyonlar aynıdır. $\lambda$ harfi, $u - \lambda K u = g$ denkleminde olduğu gibi, operatörün önünde durur; $\mu$ ise $K$'nin bir özdeğeridir. Demek ki $u - \lambda K u = 0$ denkleminin bir $u \ne 0$ çözümünün olduğu bir $\lambda$ değerinde $\mu = \frac1\lambda$'dır.
