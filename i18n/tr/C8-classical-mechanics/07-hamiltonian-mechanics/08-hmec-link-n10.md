---
title: "N10'un alan koruyan dönüşümleri"
source: content/C8-classical-mechanics/07-hamiltonian-mechanics/08-hmec-link-n10.md
source_hash: "7df9d873"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N10, düzlemin alanı koruyan dönüşümlerini inceler. Bu kısım, bu bölümün akışlarının böyle dönüşümleri nasıl verdiğini gösterir.

## Alan koruyan dönüşümler {#sec:hmec-link-n10-maps link=N10}

Bir serbestlik derecesi için, belirli bir süredeki $\Phi_t$ akışı, @def:apm-area-preserving anlamında alan koruyan bir dönüşümdür. @lem:apm-flow-omega, $\mathbb{R}^{2n}$'de, içinde $t$ olmayan bir $H$ için @thm:hmec-liouville teoreminin 1. maddesidir. $X^{\mathsf T}JX = J$ olan $X$ matrisleri, @def:apm-symplectic-matrix tanımının [[symplectic-matrix|simplektik matrisleridir]]. $H$, $t$'ye bir $\tau$ periyoduyla bağlıysa $\Phi_{\tau,0}$ dönüşümü de alanı korur ve yinelemeleri her periyottan sonraki durumu verir.

Daha önemli bir kaynak, iki serbestlik dereceli bir sistemdir. Faz uzayının boyutu $4$, $H$'nin her düzeyinin boyutu $3$'tür. Bu düzeyde, hareketlerin kestiği bir yüzey bir dönüşüm verir: bir hareketi bir kesişten sonrakine kadar izleyin. @thm:apm-poincare-section gereğince bu dönüşüm $dq_2\,dp_2$ alanını korur. Demek ki düzlemdeki bir resim, bütün sistemi bir enerjide gösterir. Küresel sarkaç için $p_\varphi$ sabiti, bu dönüşümün noktalarını eğriler üzerine koyar. İki serbestlik dereceli sistemlerin çoğunda ikinci bir sabit yoktur ve noktalar bölgeleri doldurabilir.

N10 böyle dönüşümler için @thm:apm-recurrence teoremini, buradakiyle aynı yolla, ve @prop:apm-no-attractor önermesini ispatlar: hiçbir nokta komşularını çekemez. N10'un ortalamalar hakkındaki bölümü bir geri dönüşten fazlasını sorar. Bir durumun her bölgede zamanın hangi kısmını geçirdiğini sorar (@sec:erg-recurrence ve ondan önceki kısımlar). Bu soru istatistiksel mekaniğin başlangıcıdır.
