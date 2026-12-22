---
title: "Özet"
source: content/N7-functional-analysis/12-schwartz-distributions/summary.md
source_hash: "234c9989"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir yarı norm, sıfırdan farklı vektörlerde sıfır olabilen bir normdur (@def:lcvx-seminorm). Ayırıcı bir yarı norm ailesi yerel dışbükey bir uzay verir (@def:lcvx-locally-convex). Bir doğrusal dönüşüm, ancak ve ancak hedefin her yarı normu kaynağın sonlu sayıda yarı normuyla sınırlanıyorsa süreklidir (@prop:lcvx-continuity) ve Hahn-Banach teoremi geçerlidir (@thm:lcvx-hahn-banach). $\mathbb{R}^{\mathbb{N}}$ üzerinde hiçbir norm sürekli değildir (@cor:lcvx-no-norm).
- Sayılabilir bir aile @eq:lcvx-metric metriğini verir (@thm:lcvx-frechet-metric). Bu türden tam bir uzay bir Fréchet uzayıdır (@def:lcvx-frechet) ve onda açık dönüşüm ve Banach-Steinhaus teoremleri geçerlidir (@thm:lcvx-frechet-baire).
- Tümsek fonksiyonu pürüzsüz ve kompakt desteklidir (@prop:lcvx-bump). $\mathcal{D}(\Omega)$ test fonksiyonlarının yakınsaması, desteklerin ortak bir kompakt kümede kalması ve bütün türevlerin düzgün yakınsaması demektir (@def:lcvx-test-function). Yumuşatıcılar fonksiyonları yumuşatır ve $C_c^\infty(\Omega)$'nın $L^p(\Omega)$ içinde yoğun olduğunu gösterir (@thm:lcvx-mollifier-density).
- Bir distribüsyon, $C_c^\infty(\Omega)$ üzerinde @eq:lcvx-distribution-bound sınırını sağlayan bir doğrusal fonksiyoneldir (@def:lcvx-distribution). Yerel integrallenebilir fonksiyonlar, ölçüler, $\delta_a$ ve $\operatorname{pv} \frac{1}{x}$ distribüsyondur (@prop:lcvx-function-determined, @prop:lcvx-principal-value). Mertebe sonsuz olabilir (@prop:lcvx-order) ve desteği bir nokta olan bir distribüsyon, $\delta$'nın türevlerinin sonlu bir toplamıdır (@prop:lcvx-point-support).
- Her distribüsyonun bütün türevleri vardır ve $\langle \partial^\alpha u, \varphi \rangle = (-1)^{|\alpha|} \langle u, \partial^\alpha \varphi \rangle$ olur (@def:lcvx-derivative). Demek ki $H' = \delta$ ve $(\log |x|)' = \operatorname{pv} \frac{1}{x}$'tir (@prop:lcvx-heaviside). Zayıf limitler $\sin(n x) \to 0$ ve $n \mathbf{1}_{[0, 1/n]} \to \delta$ verir (@prop:lcvx-limits).
- Bir temel çözüm $L E = \delta$ eşitliğini sağlar (@def:lcvx-fundamental). Düzlemde ve uzayda Laplace operatörü için bunlar $\frac{1}{2\pi} \log |x|$ ve $-\frac{1}{4 \pi |x|}$'tir (@thm:lcvx-fundamental-laplace). O zaman $u = E * f$, $L u = f$'yi çözer (@prop:lcvx-solve) ve sabit katsayılı her operatörün bir temel çözümü vardır (@thm:lcvx-malgrange-ehrenpreis).
- Boş olmayan açık bir $U$ kümesi üzerindeki $H(U)$ holomorf fonksiyonları, kapalı ve sınırlı kümelerin kompakt olduğu bir Fréchet uzayı oluşturur, dolayısıyla hiçbir norm onun topolojisini vermez (@prop:lcvx-holomorphic-frechet).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $X'$ | yerel dışbükey bir $X$ uzayı üzerindeki sürekli doğrusal fonksiyoneller | @sec:lcvx-seminorms |
| $C_c^\infty(\Omega)$ | $\Omega$'da kompakt destekli pürüzsüz fonksiyonlar | @sec:lcvx-test-functions |
| $\mathcal{D}_K$ | desteği kompakt bir $K$ kümesinde olan test fonksiyonları, $p_m$ normlarıyla | @sec:lcvx-test-functions |
| $\mathcal{D}(\Omega)$ | açık bir $\Omega$ kümesi üzerindeki test fonksiyonları uzayı | @sec:lcvx-test-functions |
| $\rho_\varepsilon$ | $\varepsilon^{-n} \rho(x / \varepsilon)$ yumuşatıcısı | @sec:lcvx-test-functions |
| $\mathcal{D}'(\Omega)$ | açık bir $\Omega$ kümesi üzerindeki distribüsyonların uzayı | @sec:lcvx-distributions |
| $\langle u, \varphi \rangle$ | bir $u$ distribüsyonunun bir $\varphi$ test fonksiyonundaki değeri | @sec:lcvx-distributions |
| $\delta_a$ | $a$'daki Dirac deltası, $\langle \delta_a, \varphi \rangle = \varphi(a)$ | @sec:lcvx-distributions |
| $\operatorname{pv} \frac{1}{x}$ | $1/x$'in esas değeri, $\mathbb{R}$ üzerinde bir distribüsyon | @sec:lcvx-distributions |
| $\operatorname{supp} u$ | bir $u$ distribüsyonunun desteği | @sec:lcvx-distributions |
| $\partial^\alpha u$ | bir $u$ distribüsyonunun türevi | @sec:lcvx-derivatives |
| $H$ | Heaviside fonksiyonu, $(0, \infty)$'un gösterge fonksiyonu | @sec:lcvx-derivatives |
| $u * f$ | bir distribüsyon ile bir test fonksiyonunun evrişimi | @sec:lcvx-fundamental |
| $H(U)$ | boş olmayan açık bir $U$ kümesi üzerindeki holomorf fonksiyonların uzayı | @sec:lcvx-link-n5 |
