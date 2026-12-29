---
title: "Özet"
source: content/N15-several-complex-variables/06-levi-problem/summary.md
source_hash: "650bc0c8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\Omega$ sözde dışbükey, $K \subset \Omega$ kompakt ve $a$ çoklu alt harmonik örtünün dışında olsun. O zaman her $\varepsilon > 0$ için bir $F \in \mathcal{O}(\Omega)$, $F(a) = 1$'i ve $K$ üzerinde $\lvert F \rvert \le \varepsilon$'u sağlar (@lem:lvpb-separate). Demek ki $K$'nin iki örtüsü eşittir (@cor:lvpb-hulls).
- $\mathbb{C}^n$'deki bir açık küme için holomorfluk bölgesi, holomorf dışbükey ya da sözde dışbükey olmak aynı şeydir. $C^2$ sınıfından bir sınır için Levi koşulu dördüncü bir biçimdir (@thm:lvpb-levi).
- Holomorfluk bölgesi olmak sınırın yerel bir özelliğidir (@cor:lvpb-local) ve artan birleşimlere geçer (@cor:lvpb-union).
- $K = \hat K_\Omega$ ise ve $\Omega$ sözde dışbükeyse, $K$ yakınında holomorf olan fonksiyonlar, $K$ üzerinde $\mathcal{O}(\Omega)$'daki fonksiyonların düzgün limitleridir (@thm:lvpb-runge). Düzlemde $K$ ancak ve ancak $\mathbb{C} \setminus K$ bağlantılıysa polinomlara göre dışbükeydir (@cor:lvpb-runge-plane). @prop:lvpb-runge-pair Runge çiftlerini örtülerle test eder.
- $\Omega$ üzerinde $\bar\partial u = f$ pürüzsüz kapalı $(0, 1)$-formlar için çözülebiliyorsa, holomorf fonksiyonlar $z_n = 0$ diliminden genişler (@thm:lvpb-hyperplane) ve her birinci Cousin probleminin bir çözümü vardır (@thm:lvpb-cousin-one). $n = 2$ için böyle bir $\Omega$ bir holomorfluk bölgesidir (@prop:lvpb-converse).
- $2(n + k) \log \lvert z - a \rvert$ kutbu olan bir ağırlık, $k$. mertebeye kadar bütün türevleri sıfır yapar (@lem:lvpb-jet). Demek ki $\Omega$'da yığılma noktası olmayan noktalarda değerleri ve türevleri önceden belirleyebiliriz (@thm:lvpb-interpolation).
- Sözde dışbükey bir $\Omega$ üzerinde bir ikinci Cousin probleminin ancak ve ancak sürekli fonksiyonlarla bir çözümü varsa bir çözümü vardır (@thm:lvpb-cousin-two). Oka'nın örneğinde çözüm yoktur (@ex:lvpb-oka).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\hat K_\Omega$ | $K$'nin $\mathcal{O}(\Omega)$'daki fonksiyonlarla olan örtüsü | @sec:lvpb-separate |
| $\hat K_\Omega^{\mathrm{psh}}$ | $K$'nin çoklu alt harmonik fonksiyonlarla olan örtüsü | @sec:lvpb-separate |
| $\varphi_t$ | $t$ parametreli ağırlık | @sec:lvpb-separate |
| $E_m(\alpha)$ | bir yay üzerinde $\frac1z$ ve derecesi en çok $m$ olan polinomlar için en küçük hata | @sec:lvpb-runge |
| $\omega$ | $\{ z' : (z', 0) \in \Omega \}$ dilimi | @sec:lvpb-cousin |
| $g_{ij}$ | $m_i - m_j$ farkı ya da $f_i / f_j$ oranı | @sec:lvpb-cousin, @sec:lvpb-cousin-two |
| $\phi_k$ | bir pürüzsüz birimin ayrışımı | @sec:lvpb-cousin |
| $n_h(\theta)$ | $h$'nin, simidin bir çemberi üzerindeki dolanım sayısı | @sec:lvpb-cousin-two |
