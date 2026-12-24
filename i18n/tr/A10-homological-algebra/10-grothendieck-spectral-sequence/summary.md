---
title: "Özet"
source: content/A10-homological-algebra/10-grothendieck-spectral-sequence/summary.md
source_hash: "caf8eca5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Hipertüretilmiş funktörler $R^nF$'yi alttan sınırlı komplekslere genişletir (@def:grss-hyperderived). Bir Cartan-Eilenberg çözülümü bir kompleksi kosınırları, koçevrimleri ve kohomolojisiyle birlikte çözer (@thm:grss-cartan-eilenberg).
- İki spektral dizi $R^{p+q}F(C)$'ye yakınsar. Biri $H^p(R^qF(C))$ ile, öteki $(R^pF)(H^q(C))$ ile başlar (@thm:grss-hyperderived).
- $F$ injektif nesneleri $G$-asiklik nesnelere gönderiyorsa $(R^pG)(R^qF(A)) \Rightarrow R^{p+q}(GF)(A)$'dır (@thm:grss-grothendieck). $F$'nin iki yandan tam bir sol adjointi varsa bu geçerlidir.
- Alt köşede $d_2$, iki bağlantı morfizmasının bileşkesidir (@prop:grss-edges).
- Bölüm grubu $Q$ olan bir $N$ normal alt grubu için $H^p(Q, H^q(N, A)) \Rightarrow H^{p+q}(G, A)$'dır (@thm:grss-lhs). Kenarlar şişirme ve kısıtlamadır (@cor:grss-inflation-restriction) ve $Q$, @eq:grss-action ile etki eder.
- Aralarında asal mertebeler için yalnızca iki kenar kalır (@prop:grss-coprime). Sınıfı $c$ olan ve çekirdeği değişmeli olan bir genişleme için transgresyon $\varphi \mapsto -\varphi_\ast c$'dir (@prop:grss-transgression).
- Hopf formülü $H_2(G, \mathbb{Z}) \cong (R \cap [F, F])/[F, R]$'dir (@thm:grss-hopf). $C_m \times C_n$ için bu grup $\mathbb{Z}/\gcd(m, n)$'dir (@ex:grss-hopf-product).
- Sürekli bir $f\colon X \to Y$ dönüşümü için $H^p(Y, R^qf_\ast\mathcal{F}) \Rightarrow H^{p+q}(X, \mathcal{F})$'dir (@thm:grss-leray).
- Bir açık örtü için $\check{H}^p(\mathcal{U}, \mathcal{H}^q(\mathcal{F})) \Rightarrow H^{p+q}(X, \mathcal{F})$'dir (@thm:grss-cech). Kesişimlerin pozitif derecelerde kohomolojisi yoksa Čech kompleksi $H^p(X, \mathcal{F})$'yi hesaplar (@cor:grss-leray-cover). $1$ derecesinde bütün örtüler üzerinden limit her zaman doğrudur (@prop:grss-cech-h1).
- Galois genişlemelerinin bir kulesinde, $L$ üzerindeki hangi Brauer sınıflarının $k$'den geldiğini transgresyon belirler (@prop:grss-brauer).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{inf}$ | bir bölüm grubundan gruba şişirme | @sec:grss-normal-subgroup |
| $[F, R]$ | $F$'nin ve $R$'nin elemanlarının komütatörlerinin ürettiği alt grup | @sec:grss-hopf |
| $U_{i_0 \dots i_p}$ | bir açık örtünün $p + 1$ kümesinin kesişimi | @sec:grss-leray |
| $\check{C}^p(\mathcal{U}, \mathcal{G})$ | bir açık örtünün, bir ön demette değerli $p$ dereceli Čech kozincirleri | @sec:grss-leray |
| $\check{H}^p(\mathcal{U}, \mathcal{G})$ | bir açık örtünün, bir ön demette değerli $p$ dereceli Čech kohomolojisi | @sec:grss-leray |
| $\mathcal{H}^q(\mathcal{F})$ | bir $\mathcal{F}$ demetinin $H^q(V, \mathcal{F})$ gruplarının ön demeti | @sec:grss-leray |
