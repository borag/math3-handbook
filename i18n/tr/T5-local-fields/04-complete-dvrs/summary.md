---
title: "Özet"
source: content/T5-local-fields/04-complete-dvrs/summary.md
source_hash: "935be6b9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir tam ayrık değerleme halkası üzerinde, $M/\pi M$'nin üreteçlerinin yükseltmeleri her ayrılmış $M$ modülünü üretir (@lem:lcdv-generators). Demek ki $w_i\Pi^j$ çarpımları daha büyük bir halkanın bir tabanıdır (@prop:lcdv-larger-ring) ve karakteristiği $0$ olan bir yerel cisim, $\mathbb{Q}_p$'nin derecesi $e_Kf$ olan sonlu bir genişlemesidir (@prop:lcdv-over-qp).
- Karakteristiği $p$ olan mükemmel bir kalan sınıfı cismi için, temsilcilerin tam olarak bir çarpımsal seçimi vardır: $[a] = \lim x_n^{p^n}$ (@thm:lcdv-teichmuller). Sonlu bir cisim için bunlar $0$ ve mertebesi $p$ ile aralarında asal olan $q - 1$ birim köktür (@cor:lcdv-teichmuller-finite).
- $K$ ile $k$'nin karakteristikleri aynıysa ve $k$ mükemmelse $K \cong k((t))$'dir (@thm:lcdv-equal-characteristic). $p$ karakteristiğinde katsayı cismi biriciktir.
- $U_K/U_K^{(1)} \cong k^\times$ ve $n \geq 1$ için $U_K^{(n)}/U_K^{(n + 1)} \cong k$'dir (@prop:lcdv-filtration).
- $p$-inci kuvvet, $\frac{e_K}{p - 1}$ kritik düzeyi dışında, $n$ düzeyini $\min(pn, n + e_K)$'ye götürür (@lem:lcdv-p-power). Mertebesi $p$ olan birim kökler yalnızca orada ortaya çıkabilir (@cor:lcdv-p-roots).
- Karma karakteristikte $\log$, $U_K^{(1)}$ üzerinde bir homomorfizmadır. Çekirdeği, mertebesi $p$'nin bir kuvveti olan birim köklerin grubudur; logaritma, $n > \frac{e_K}{p - 1}$ için, tersi $\exp$ olan bir $U_K^{(n)} \to \mathfrak{m}_K^n$ izomorfizmasıdır (@thm:lcdv-log-exp).
- $0$ karakteristiğinde $d = [K : \mathbb{Q}_p]$ ile $U_K^{(1)} \cong \mu_{p^r} \times \mathbb{Z}_p^d$'dir (@thm:lcdv-units-zero). $p$ karakteristiğinde ise $\mathbb{Z}_p$'nin sayılabilir çoklukta kopyasının bir çarpımıdır (@thm:lcdv-units-p).
- Karakteristik $m$'yi bölmüyorsa $m$-inci kuvvetlerin $K^\times$'teki indeksi $m\lvert \mu_m(K) \rvert/\lvert m \rvert_K$'dir (@thm:lcdv-power-index). Tek sayı olan $q$ için $4$, $\mathbb{Q}_2$'nin derecesi $d$ olan bir genişlemesi için $2^{d + 2}$ kare sınıfı vardır.
- Bir yerel cisim, $\mathbb{Q}_p$'nin sonlu bir genişlemesi ya da bir $\mathbb{F}_q((t))$ cismidir (@thm:lcdv-classification).
- $T$ terimli $\log$ serisi, aşağı yuvarlanmış $\log_pT$ fazladan basamak gerektirir (@alg:lcdv-log).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $e_K$ | $K$'nin mutlak dallanma indeksi, $p$'nin değerlemesi | @sec:lcdv-modules |
| $[a]$ | kalan sınıfı cisminin bir $a$ elemanının Teichmüller temsilcisi | @sec:lcdv-teichmuller |
| $U_K^{(n)}$ | $n$-inci yüksek birim grubu, bir yerel üretecin $n$-inci kuvveti modülünde 1 olan birimler | @sec:lcdv-filtration |
| $\log u$ | bir $u$ esas biriminin $p$-adik logaritması | @sec:lcdv-logarithm |
| $\exp x$ | $p$-adik üstel fonksiyon, değerlemesi büyük olan $x$ için $x^n/n!$'lerin toplamı | @sec:lcdv-logarithm |
| $\mu_m(K)$ | $K$'nin $x^m = 1$ olan $x$ elemanlarının grubu | @sec:lcdv-powers |
