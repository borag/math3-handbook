---
title: "Özet"
source: content/T2-algebraic-number-theory/08-quadratic-fields/summary.md
source_hash: "c898752b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir kuadratik cismi $d$ diskriminantı, yani bir temel diskriminant adlandırır (@def:qfld-fundamental). Böyle bir sayı tek bir biçimde asal diskriminantların çarpımıdır (@lem:qfld-prime-discriminants).
- $\chi_d$ karakteri bir asalın nasıl parçalandığını söyler: parçalanıyorsa $1$, atıl ise $-1$, dallanıyorsa $0$ (@def:qfld-character). Yalnızca $\lvert d \rvert$ modülündeki kalana bağlıdır (@thm:qfld-character).
- Tam olarak beş sanal kuadratik cisimde norma göre bölme vardır; bunlar $d = -3, -4, -7, -8, -11$ olanlardır (@thm:qfld-norm-euclidean). $d = -19$ olan cismin yalnızca esas idealleri vardır, ama hiçbir Öklid fonksiyonu yoktur.
- Yönlü bir tabanı olan bir ideal üzerindeki norm bir formdur ve ideallerin dar sınıfları form sınıflarına karşılık gelir (@thm:qfld-forms). Bir formun değerleri, sınıfındaki ideallerin normlarıdır (@lem:qfld-values).
- $d < 0$ için her sınıfta tam olarak bir indirgenmiş form vardır ve $h(d)$ bunların sayısıdır (@thm:qfld-reduced). Sınıfların çarpımının, katsayılarla yazılan bir formülü vardır (@prop:qfld-composition).
- $d > 0$ için birimler $\pm\varepsilon^k$'dir (@prop:qfld-units). İndirgenmiş formlar, her dar sınıf için bir tane olmak üzere devirlere ayrılır ve bir devrin çevresinde bir tur $\eta$ birimidir (@thm:qfld-cycles). $\operatorname{N}(\varepsilon) = -1$ ise $h^+(d) = h(d)$, değilse $h^+(d) = 2h(d)$'dir (@prop:qfld-narrow).
- Legendre koşulları $ax^2 + by^2 + cz^2 = 0$'ın bir çözümü için yeterlidir (@thm:qfld-legendre).
- $d$'yi $t$ asal bölüyorsa $2^{t-1}$ cins ve $2^{t-1}$ belirsiz sınıf vardır ve esas cins kareler grubudur (@thm:qfld-genus). Bir asalı alan formların cinsini denklikler belirler (@cor:qfld-genus-primes). $x^2 + 5y^2$ için bu her şeydir (@cor:qfld-five).
- Aynı cinsteki formlar her $N$ modülünde aynı kalanları alır (@prop:qfld-same-residues). Demek ki $x^2 + 14y^2$ denkliklerden fazlasını gerektirir.
- $n^2 + n + q$ polinomunun $0 \leq n \leq q - 2$ için değerleri ancak ve ancak $h(1 - 4q) = 1$ ise asaldır (@thm:qfld-rabinowitsch). Sınıf sayısı $1$ olan dokuz sanal kuadratik cisim vardır (@thm:qfld-class-number-one, ifade edildi).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $q^*$ | $(-1)^{(q-1)/2}$ işaretiyle $q$ asalı | @sec:qfld-character |
| $\chi_d$ | diskriminantı $d$ olan kuadratik cismin karakteri | @sec:qfld-character |
| $[a, b, c]$ | $ax^2 + bxy + cy^2$ formu | @sec:qfld-forms |
| $\operatorname{Cl}^+(K)$ | $K$'nin dar sınıf grubu | @sec:qfld-forms |
| $[\mathfrak{a}]^+$ | $\mathfrak{a}$ kesirli idealinin dar sınıfı | @sec:qfld-forms |
| $h(d)$ | diskriminantı $d$ olan kuadratik cismin sınıf sayısı | @sec:qfld-forms |
| $h^+(d)$ | dar sınıf grubunun mertebesi | @sec:qfld-forms |
| $\varepsilon$ | bir gerçek kuadratik cismin temel birimi | @sec:qfld-real |
| $\eta$ | $1$'den büyük olan, normu $1$ olan en küçük birim | @sec:qfld-real |
| $\psi_i$ | dar sınıfların cins karakterleri | @sec:qfld-genus |
