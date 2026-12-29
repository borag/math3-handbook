---
title: Özet
source: content/F8-model-theory/08-omitting-types/summary.md
source_hash: "335f2e92"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir formül tutarlıysa ve bir kısmi tipin her formülünü gerektiriyorsa o tipi yalıtır. Bir tam tip, ancak ve ancak uzayının yalıtılmış bir noktasıysa yalıtılmıştır (@def:omty-isolated, @prop:omty-isolated-point). Tam bir teorinin her modeli her yalıtılmış tipi gerçekler (@prop:omty-isolated-realized).
- Sayılabilir bir dilde, yalıtılmış olmayan sayılabilir çoklukta tipin hepsi aynı sayılabilir modelde atlanabilir (@thm:omty-omitting-types).
- Bir model her modelin içine elemanter olarak gömülüyorsa asaldır. Sayılabilir bir dilde tam bir teori için sayılabilir bir model ancak ve ancak atomikse asaldır ve iki asal model izomorftur (@thm:omty-prime-atomic). Bir asal model, ancak ve ancak yalıtılmış tipler yoğunsa vardır (@thm:omty-prime-exists). Asal model yoksa en az bir tip uzayının $2^{\aleph_0}$ noktası vardır (@cor:omty-no-prime-many).
- Sayılabilir bir dilde tam bir teori, her $S_n(T)$ sayılabilirse küçüktür. Ancak ve ancak küçükse sayılabilir doygun bir modeli vardır (@thm:omty-small). O zaman her sayılabilir model $\mathfrak{M}_{\mathrm{pr}}$ ile $\mathfrak{M}_{\mathrm{sat}}$ arasındadır.
- $T$, sayılabilir bir dilde, sonsuz modelleri olan tam bir teori olsun. Şunlar aynı şeyi söyler: $T$ $\aleph_0$-kategoriktir; her $S_n(T)$ sonludur; her tip yalıtılmıştır; denklik farkıyla, $n$ değişkenli sonlu sayıda formül vardır; sayılabilir bir modelde otomorfizmaların sıralı $n$-liler üzerinde sonlu sayıda yörüngesi vardır (@thm:omty-ryll-nardzewski). O zaman tipler örüntülerle sayılabilir (@alg:omty-count-types).
- Ehrenfeucht'un teorisinin üç sayılabilir modeli vardır (@prop:omty-ehrenfeucht). Sayılabilir bir dilde hiçbir tam teorinin tam olarak iki sayılabilir modeli yoktur (@thm:omty-never-two).
- Sayılabilir bir dilde her $S_n(T)$ sayılabilirdir ya da $2^{\aleph_0}$ noktası vardır (@thm:omty-number-of-types). Küçük olmayan bir tam teorinin $2^{\aleph_0}$ sayılabilir modeli vardır (@cor:omty-not-small). Morley: sayılabilir modellerin sayısı en çok $\aleph_1$'dir ya da $2^{\aleph_0}$'dır (@thm:omty-morley-aleph-one). Vaught sanısı bu sayının en çok $\aleph_0$ ya da $2^{\aleph_0}$ olduğunu söyler.
- $\mathsf{PA}$'nın her sayılabilir modelinin bir has elemanter uç genişlemesi vardır (@thm:omty-end-extension). Demek ki $\mathsf{PA}$'nın, $\aleph_1$ büyüklüğünde olan ve her elemanının altında sayılabilir çoklukta eleman bulunan bir modeli vardır (@cor:omty-omega-one-like). $\mathsf{PA} \cup \{\neg G_{\mathsf{PA}}\}$'nın bir modelinde standart olmayan bir eleman “$G_{\mathsf{PA}}$'nın bir ispatıdır” formülünü sağlar (@prop:omty-not-godel).

## Semboller

| Sembol | Anlam | Kısım |
|---|---|---|
| $\Sigma(x)$ | $x$ değişkenlerinde bir kısmi tip | 8.2 |
| $p_\infty$ | $(\mathbb{Z}, S)$ içinde $0$'dan uzak bir elemanın tipi | 8.2 |
| $\mathfrak{M}_{\mathrm{pr}}$ | tam bir teorinin asal modeli | 8.5 |
| $\mathfrak{M}_{\mathrm{sat}}$ | küçük bir teorinin sayılabilir doygun modeli | 8.5 |
| $S(n, k)$ | ikinci tür Stirling sayısı | 8.6 |
| $I(T, \aleph_0)$ | $T$'nin sayılabilir sonsuz modellerinin izomorfizma farkıyla sayısı | 8.7 |
| $T_a$ | bir modelin, bir $a$ sıralısı için yeni sabitlerle teorisi | 8.7 |
| $\Sigma_a$ | $a$'nın altında olan ve eski bir eleman olmayan bir elemanın tipi | 8.9 |
| $G$ | $\mathsf{PA}$'nın $G_{\mathsf{PA}}$ Gödel cümlesi | 8.9 |
