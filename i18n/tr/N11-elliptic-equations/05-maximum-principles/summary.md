---
title: "Özet"
source: content/N11-elliptic-equations/05-maximum-principles/summary.md
source_hash: "5140fe4f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Zayıf maksimum ilkesi: $U$ sınırlı, $b$ sınırlı ve $Lu \le 0$ olsun. O zaman $c = 0$ için $\max u = \max_{\partial U} u$, $c \ge 0$ için $\max u \le \max_{\partial U} u_+$'dır (@thm:emx-weak). $c < 0$ için bu bozulabilir (@ex:emx-sine). Karşılaştırmayı, tekliği (@cor:emx-comparison) ve $|u| \le \max_{\partial U} |u| + C \sup |f|$ sınırını (@prop:emx-bound) verir.
- Hopf lemması: iç yuvarı olan bir sınır maksimumunda dışa doğru türev pozitiftir (@lem:emx-hopf). Maksimum $0$ ise $c$'nin işareti önemli değildir.
- Güçlü maksimum ilkesi: bağlantılı bir $U$'da bir iç noktadaki $M$ maksimumu, $c = 0$ için, $c \ge 0$ ve $M \ge 0$ için ya da $M = 0$ için, $u = M$ olmasını zorunlu kılar (@thm:emx-strong). Demek ki bir $u \ge 0$ üst çözümü pozitiftir ya da $0$'dır (@cor:emx-positive).
- $c$'nin işareti ne olursa olsun, $\bar U$ üzerinde pozitif bir üst çözüm ilkeyi verir (@prop:emx-supersolution). Dar bölgelerde böyle bir üst çözüm vardır (@prop:emx-narrow). $-\Delta + c$ için küçük bir hacim yeterlidir (@prop:emx-small-volume).
- Sınırlı katsayılı diverjans biçimi ve $c \ge 0$ için ilke $H^1(U)$'da geçerlidir (@thm:emx-weak-solutions). Demek ki her $\ell \in H^{-1}(U)$ için $Lu = \ell$'nin $H_0^1(U)$'da tek bir zayıf çözümü vardır (@cor:emx-solvability).
- $\zeta^2 |\nabla u|^2 + \lambda u^2$ için maksimum ilkesi bir yuvarın içinde gradyanı sınırlar (@prop:emx-bernstein).
- Küre üzerinde $u = 0$ ile, bir yuvarda $-\Delta u = f(u)$'nun pozitif bir çözümü, Lipschitz $f$ için, radyaldir ve azalır (@thm:emx-moving-planes). Bir dairesel halkada bu yanlıştır (@fig:emx-annulus).
- Doğru sıradaki bir alt çözüm ile bir üst çözüm arasında bir çözüm vardır ve bir yineleme en küçüğünü ve en büyüğünü bulur (@thm:emx-iteration). $\mu > 0$ için lojistik denklemin ancak ve ancak $\mu > \lambda_1$ ise pozitif bir çözümü vardır (@prop:emx-logistic).
- İşaretleri doğru olan bir matrisin bir maksimum ilkesi vardır (@prop:emx-discrete). Merkezi farklarda işaretler ancak ve ancak $|b| h \le 2$ ise doğrudur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $L_0$ | L operatörünün son cu terimi olmadan hâli, L_0 olarak | @sec:emx-weak |
| $C_n$ | hacimli Poincaré eşitsizliğinin sabiti, C_n olarak | @sec:emx-negative |
| $\Sigma_\lambda$ | bir yuvarın ya da bir bölgenin x_1'in lambda'dan büyük olduğu kapağı, Sigma_lambda olarak | @sec:emx-moving-planes |
| $x^\lambda$ | x'in x_1 = lambda düzlemindeki ayna görüntüsü, x^lambda olarak | @sec:emx-moving-planes |
| $w_\lambda$ | kapak üzerindeki u(x^lambda) - u(x) fonksiyonu, w_lambda olarak | @sec:emx-moving-planes |
| $\underline u$ | aradığımız çözümün altında kalan bir alt çözüm | @sec:emx-iteration |
| $\bar u$ | aradığımız çözümün üstünde kalan bir üst çözüm | @sec:emx-iteration |
| $L_h$ | h adımlı bir fark şemasının matrisi, L_h olarak | @sec:emx-computing |
