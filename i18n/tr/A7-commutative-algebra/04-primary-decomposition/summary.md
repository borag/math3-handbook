---
title: "Özet"
source: content/A7-commutative-algebra/04-primary-decomposition/summary.md
source_hash: "d5c3514d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Radikali maksimal olan bir ideal primerdir (@prop:pdec-maximal-radical). Bir asalın bir kuvveti primer olmayabilir: $xy = z^2$ konisi üzerinde $\mathfrak{p} = (x, z)$ için $\mathfrak{p}^2 = (x) \cap \mathfrak{m}^2$ olur (@prop:pdec-power-not-primary).
- $\mathfrak{p}^{(n)}$ sembolik kuvveti, $\mathfrak{p}^n$'yi içeren en küçük $\mathfrak{p}$-primer idealdir (@prop:pdec-symbolic).
- Minimal bir primer ayrışımın radikalleri birbirinden farklıdır ve fazlalık olan parçası yoktur. Bir Noether halkası üzerinde her $I \neq A$ idealinin böyle bir ayrışımı vardır (@prop:pdec-minimal-exists).
- Birinci teklik teoremi: $I$'nın minimal bir ayrışımının radikalleri, $\operatorname{rad}(I : x)$'ler arasındaki asallardır, dolayısıyla yalnızca $I$'ya bağlıdır (@thm:pdec-first-uniqueness).
- Bir Noether halkası üzerinde $\operatorname{Ass} M$, $M \neq 0$ için boş değildir, $M$ sonlu üreteçli olduğunda sonludur ve birleşimi $M$ üzerindeki sıfır bölenlerin kümesidir (@prop:pdec-ass-nonempty, @prop:pdec-ass-finite, @thm:pdec-zero-divisors).
- İlişkili asallar tam diziler ve yerelleştirmeler boyunca iyi davranır (@prop:pdec-ass-exact). $\operatorname{Ass} M$ ile $\operatorname{Supp} M$'nin minimal elemanları örtüşür (@thm:pdec-ass-supp).
- $I$'nın minimal bir ayrışımının radikalleri $\operatorname{Ass}(A/I)$'yı oluşturur (@prop:pdec-ass-decomposition). Yalıtılmış olanlar $I$'nın minimal asallarıdır (@prop:pdec-isolated-minimal).
- İkinci teklik teoremi: yalıtılmış bir $\mathfrak{p}$ asalındaki bileşen, $I A_{\mathfrak{p}}$'nin daraltılmışıdır (@thm:pdec-second-uniqueness). Gömülü asallardaki bileşenler, $(x^2, xy)$ için olduğu gibi hareket edebilir.
- Bir Noether modülünün her öz alt modülü, primer olan indirgenemez alt modüllerin bir kesişimidir (@prop:pdec-irreducible-primary). Demek ki alt modüllerin, radikalleri $\operatorname{Ass}(M/N)$ olan primer ayrışımları vardır (@cor:pdec-modules).
- Tek terimli bir ideal, ortak değişkeni olmayan $u$, $v$ tek terimlileri için $(I, uv) = (I, u) \cap (I, v)$ olarak ayrılır (@prop:pdec-monomial) ve @alg:pdec-monomial bunu minimal bir ayrışıma dönüştürür.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $(I : x)$ | ideal bölümü, $ax \in I$ olan $a$'lar | @sec:pdec-primary |
| $\mathfrak{p}^{(n)}$ | bir $\mathfrak{p}$ asalının $n$. sembolik kuvveti | @sec:pdec-primary |
| $\operatorname{Ass} M$ | bir $M$ modülünün ilişkili asallarının kümesi | @sec:pdec-associated |
