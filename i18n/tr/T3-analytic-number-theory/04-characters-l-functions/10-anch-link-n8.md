---
title: "Bağlantı: Sonlu değişmeli grupların karakterleri"
source: content/T3-analytic-number-theory/04-characters-l-functions/10-anch-link-n8.md
source_hash: "0e731864"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım N8 Fourier Analizi okurları içindir. Sonraki hiçbir bölümün ona ihtiyacı yoktur.

## Sonlu değişmeli grupların karakterleri {#sec:anch-n8-link link=N8}

N8, Bölüm 9, bir $G$ sonlu değişmeli grubunun karakterini, $|\chi| = 1$ olan ve $G$'nin işlemini bir çarpıma çeviren bir $\chi \colon G \to \mathbb{C}$ fonksiyonu olarak tanımlar (@def:fagr-character). $0$ ile genişletilmiş $G = (\mathbb{Z}/q\mathbb{Z})^\times$ için bunlar @def:anch-character tanımındaki fonksiyonlardır (@def:fagr-dirichlet-character).

| Burada | N8'de |
|---|---|
| $q$ modülünde $\varphi(q)$ karakter (@thm:anch-count) | $\hat G$'nin $G$ kadar elemanı vardır (@thm:fagr-dual-size) |
| aralarında asal modüller için çarpımlar | $G \times H$'nin karakterleri (@prop:fagr-product) |
| @eq:anch-orthogonality-n bağıntısı | @thm:fagr-orthogonality |
| bir ortalama olarak tek bir sınıf (@eq:anch-class-sum) | @prop:fagr-progression |

$n \mapsto e(\frac{an}{q})$ dalgaları, $\mathbb{Z}/q\mathbb{Z}$ toplamsal grubunun karakterleridir (@prop:fagr-cyclic-characters). Bu grup için @def:fagr-fourier tanımının gösterimiyle, ilkel bir $\chi$ karakterinin, numarası $a$ olan dalgadaki dönüşümü şudur:
$$ \hat\chi(a) = \frac1q \sum_{n \bmod q} \chi(n) \, e\Big( \frac{-an}{q} \Big) = \frac{\chi(-1) \, g(\chi)}{q} \, \overline{\chi(a)} , $$
son eşitlik @eq:anch-gauss-shift gereğincedir. @thm:fagr-inversion ters çevirme formülü, @eq:anch-chi-expansion eşitliğidir. Plancherel özdeşliği (@thm:fagr-plancherel) $\frac{\varphi(q)}{q} = \varphi(q) \frac{|g(\chi)|^2}{q^2}$ der ve bu, $|g(\chi)| = \sqrt q$'dur.

@eq:anch-index-form eşitliğindeki indekslerle, bütün $\chi$'ler için $\sum_a c_a \chi(a)$ toplamları, devirli grupların bir çarpımı üzerinde Fourier dönüşümleridir; dolayısıyla hızlı Fourier dönüşümünün düşüncesi (@thm:fagr-fft) hepsini birlikte bulur.

N8, Dirichlet teoremini tek bir nokta dışında ispatlar: $\chi \neq \chi_0$ için $L(1, \chi) \neq 0$ olması. İspatı bu kitabın Bölüm 5'i verir.
