---
title: "Özet"
source: content/T5-local-fields/03-hensels-lemma/summary.md
source_hash: "8b171cc6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $K$ tam ve $\bar f \neq 0$ olmak üzere $f \in \mathcal{O}[x]$ olsun. $\bar f$'nin aralarında asal çarpanlara bir ayrılışı, $\mathcal{O}$ üzerinde, $g$'nin derecesini koruduğu bir $f = gh$ çarpanlara ayrılışına yükselir (@thm:lhen-factorization). Değer grubu yoğun olabilir.
- $g$ monikse, her yerel halka üzerinde, yalnız bir yükseltme vardır (@cor:lhen-unique-factors). İndirgemelerin aralarında asal olması, $\operatorname{Res}(g, h)$'nin bir birim olması demektir (@lem:lhen-coprime).
- Tam bir cisim üzerindeki indirgenemez bir polinomun en büyük katsayısı ilk ya da son katsayıdır. Polinom monikse ve sabit terimi tamsa bütün katsayıları tamdır (@cor:lhen-ends).
- $\lvert f(a) \rvert < \lvert f'(a) \rvert^2$ ise $a$'ya $\lvert f'(a) \rvert$'dan daha yakın tam olarak bir kök vardır ve Newton yöntemi basamakları iki katına çıkarır (@prop:lhen-newton).
- Kalan sınıfı cisminde $q$ eleman bulunan bir yerel cisim, mertebesi $p$ ile aralarında asal olan tam olarak $q - 1$ birim kök içerir (@prop:lhen-roots-of-unity). $\lvert u - 1 \rvert < \lvert m \rvert^2$ ise $u$ bir $m$-inci kuvvettir (@prop:lhen-powers).
- $n$ bilinmeyenli $n$ denklem için türevlerin $J$ determinantı $f'$'nin yerini alır (@thm:lhen-several). Çarpanlar için bu, $\lVert f - g_0h_0 \rVert < \lvert \operatorname{Res}(g_0, h_0) \rvert^2$ koşulunu verir (@cor:lhen-resultant).
- Bir yerel cisim üzerinde polinomların $\mathcal{O}^n$'de ortak bir sıfırı ancak ve ancak her $\pi^m$ modülünde ortak bir sıfırları varsa vardır. Formlar için ilkel sıfırları kullanıyoruz (@prop:lhen-compactness).
- $\pi$ modülündeki pürüzsüz bir sıfır yükselir ve onun üstünde $\pi^m$ modülünde $q^{(n - 1)(m - 1)}$ sıfır vardır (@prop:lhen-smooth). Tekil bir sıfırın üstünde böyle bir kural yoktur (@ex:lhen-node).
- Bir yerel halka, basit kökler yükseliyorsa bir Hensel halkasıdır. Rankı bir olan değerleme halkaları için, aralarında asal çarpanların yükselmesi ve Newton'ın koşulu buna denktir (@thm:lhen-henselian). $\mathbb{Z}_p$'nin cebirsel elemanları, tam olmayan bir Hensel halkası oluşturur (@prop:lhen-algebraic).
- $f \in \mathbb{Z}[x]$'i çarpanlarına ayırmak için tek bir asal modülünde çarpanlarına ayırın, iki katına çıkan duyarlıkla yükseltin (@alg:lhen-lift) ve yükseltilmiş çarpanların çarpımlarını test edin. $(M + 2)^d$ sınırı kaç basamağın yettiğini söyler (@lem:lhen-coefficient-bound).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{O}$ | $K$'nin değerleme halkası, $\mathcal{O}_K$'nin kısa yazılışı | @sec:lhen-opening |
| $\bar f$ | bir $f$ polinomunun maksimal ideal modülündeki indirgemesi | @sec:lhen-factorization |
| $\lVert f \rVert$ | $f$'nin Gauss normu, katsayılarının mutlak değerlerinin en büyüğü | @sec:lhen-ends |
| $\operatorname{Res}(g, h)$ | resültant, $g$ modülünde $h$ ile çarpmanın determinantı | @sec:lhen-factorization |
| $J(x)$ | $n$ polinomun türevler matrisinin determinantı | @sec:lhen-several |
